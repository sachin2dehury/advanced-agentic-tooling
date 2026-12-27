# 01 · LLM Inference, KV Cache & Tool-Calling Internals

In chapter 00 a scripted function played the part of the model. This chapter opens the real thing. We follow one short question, *"Why did invoice INV-9042 fail?"*, from the characters you type to the tool call that comes back, and stop at each place where something can go wrong or cost money.

The first half needs no background beyond programming and a little arithmetic. The second half goes into the machinery professionals tune: why long prompts are slow to start, why an innocent timestamp can multiply a bill, how a server can force valid JSON and still return a false fact, and what must be sent back to a model between tool calls.

**In this chapter:**
[From text to a tool call](#-beginner-mental-model--60-second-intuition) ·
[Speed, memory and prompt caching](#gpu-inference-physics-prefill-decode-kv-cache--prefix-caching) ·
[Forcing valid JSON](#structured-outputs--constrained-decoding-internals) ·
[Tool calls, code as action, and thinking](#action-protocols-native-tool-calling-vs-react-vs-codeact--interleaved-thinking) ·
[Definitions](#precise-definitions) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

**Previous:** [00 · Introduction ←](00-introduction.md) · **Index:** [README](README.md) · **Next:** [02 · Workflows vs. Autonomous Agents & Orchestration Patterns →](02-workflows-vs-agents-and-orchestration-patterns.md)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Here is the whole journey in one paragraph. Your text is cut into pieces and each piece becomes a number. Each number is looked up to get a list of numbers that carries some meaning. The model lets every piece look at the pieces before it and mix in what is relevant, many times over. At the end it gives every possible next piece a score. One is chosen, added to the text, and the process repeats. A tool call is simply text produced this way, in a format your program recognises.

The next steps take that paragraph apart.

### Step 1: text becomes tokens

A model does not see letters or words. A **tokenizer** cuts the text into **tokens** from a fixed list, called the vocabulary, and replaces each with its position in the list. This is the real output of `o200k_base`, a public OpenAI tokenizer with about 200,000 entries:

| Piece | `Why` | ` did` | ` invoice` | ` INV` | `-` | `904` | `2` | ` fail` | `?` |
|---|---|---|---|---|---|---|---|---|---|
| ID | 13903 | 2242 | 36161 | 67688 | 12 | 42415 | 17 | 7111 | 30 |

Nine tokens. Two details explain a lot of later trouble.

The space belongs to the word that follows, so ` invoice` (36161) and `invoice` (48401) are different tokens. To the model they start out as unrelated numbers whose similarity it had to learn.

And `INV-9042` is not one thing. It is four pieces: ` INV`, `-`, `904`, `2`. `INV-9043` differs only in the last piece. When a model writes an ID it assembles it from fragments, so a wrong ID can look perfectly natural. That is why IDs should come from tool results and be checked by code.

Every model family has its own tokenizer. The same text can be noticeably more tokens on another model: Anthropic says the tokenizer used since Claude Opus 4.7 produces about 30% more tokens than its older one. Languages differ too. The Hindi question *चालान INV-9042 क्यों विफल हुआ?* takes 13 tokens with `o200k_base`. Count with the provider's own token counter before you estimate a cost.

### Step 2: each token becomes a list of numbers

The number 36161 says nothing about invoices. So the model keeps a table with one row per vocabulary entry, and each row is a list of numbers, typically several thousand of them. The row for a token is its **embedding**. Programmers can think of an array lookup: `embedding = table[36161]`.

Nobody fills in the table by hand. During training its numbers are adjusted until they help predict text, and as a side effect, tokens used in similar ways end up with similar rows. ` invoice` and ` receipt` land near each other, ` banana` further away.

A list of numbers like this is also called a **vector**, and you can picture it as a point on a map, except with thousands of directions instead of two. Chapter 05 uses the same idea to search documents by meaning.

### Step 3: tokens look back at each other

At this point ` INV` has the same embedding whether the sentence is about a failure or a refund. The model has to work out what each token means *here*. The mechanism is called **attention**.

For each token the model computes three vectors from its current one, by multiplying with tables of numbers learned in training:

- a **query**: what this token is looking for;
- a **key**: what this token offers to others looking;
- a **value**: the information it passes on if it is chosen.

Every token compares its query with the keys of the tokens before it (and its own). A good match means it takes more of that token's value.

Let us do one by hand. Suppose the model has written `{"invoice_id":"` and must decide what comes next. The newest token's query means, roughly, "I need an identifier connected with billing". Real vectors have thousands of numbers whose meaning nobody assigned. We use two invented ones: *how much like a billing word* and *how much like an identifier*. To keep the example small, treat `INV-9042` as one token, and use the same vector as key and value.

The query is (1, 2). To compare it with a key, multiply matching positions and add. This is the **dot product**. Then divide by the square root of how many numbers each vector has (two here, so √2 ≈ 1.41), which keeps the numbers in a manageable range.

| Token | Key | Dot product | ÷ √2 | Share of attention |
|---|---|---|---:|---:|
| Why | (0.1, 0.0) | 0.1 + 0.0 = 0.1 | 0.07 | 0.007 |
| did | (0.0, 0.1) | 0.0 + 0.2 = 0.2 | 0.14 | 0.007 |
| invoice | (2.0, 0.5) | 2.0 + 1.0 = 3.0 | 2.12 | 0.054 |
| INV-9042 | (1.0, 3.0) | 1.0 + 6.0 = 7.0 | 4.95 | **0.918** |
| fail | (1.0, 0.0) | 1.0 + 0.0 = 1.0 | 0.71 | 0.013 |

The last column comes from **softmax**, a function that turns any list of scores into positive shares that add up to 1. It raises *e* (about 2.718) to each score, then divides each result by the total. For `INV-9042`, *e*^4.95 is about 141 and the five results add up to about 154, so its share is 141 ÷ 154 ≈ 0.92. Larger scores win by a wide margin.

The new vector is the values mixed in these shares: about (1.04, 2.78), nearly the vector of `INV-9042` itself. The empty slot now "knows" that the ID in the question belongs here. Copying a value from the prompt into a tool call works through many such steps.

You can already see the weakness. The shares must add up to 1. Fill the prompt with a hundred other identifiers and each takes a slice. That is one reason a crowded context lowers accuracy, and chapter 03 returns to it.

### Step 4: many layers

A model does this many times in parallel, each time with different learned tables, so that one **head** can follow grammar while another tracks names. After attention, each token's vector passes through a small network by itself, which transforms what it has gathered. Attention plus that network is one **layer**. Large models stack dozens of layers, each working on the output of the previous one. Attention alone ignores word order, so position is built into the calculation as well.

The learned numbers in all these tables are the model's **parameters** or **weights**. "A 70-billion-parameter model" has 70 billion of them. They are fixed when you use the model. Your prompt does not change them, which is why the model remembers nothing afterwards.

This design is called a **transformer**. In the models we use here, a token may look only at itself and earlier tokens, never later ones. That rule, **causal attention**, will explain both caching and a surprising fact about JSON field order.

### Step 5: scores for the next token

After the last layer, the final token's vector is turned into one score for every entry in the vocabulary. These scores are called **logits**. Softmax turns them into probabilities.

To keep the sum short, pretend the vocabulary has only three entries. After `{"invoice_id":"` they score like this:

| Next token | Logit | *e*^logit | Probability |
|---|---:|---:|---:|
| `INV` | 5.0 | 148.4 | 148.4 ÷ 158.5 = 0.936 |
| `inv` | 2.0 | 7.4 | 0.047 |
| `1` | 1.0 | 2.7 | 0.017 |

The server then picks one, a step called **sampling**. Picking at random according to the probabilities gives `INV` about 94 times in 100. Always picking the largest is called greedy choice.

**Temperature** adjusts how adventurous the pick is, by dividing every logit before softmax. At temperature 0.5 the scores become 10, 4 and 2, and `INV` rises to 0.997. At temperature 2 they become 2.5, 1 and 0.5, and `INV` falls to 0.74. A low temperature makes output more predictable, not more truthful: if the best-scoring token is wrong, you get the wrong token more consistently. Several current reasoning models do not accept a temperature setting at all, so check your model's documentation.

Even with greedy choice, the same request can occasionally give a different answer. Servers process many requests together, and tiny rounding differences can swap two nearly equal scores. Design for small variation.

### Step 6: repeat, one token at a time

The chosen token is appended to the text and the model runs again to choose the following one. The arguments `{"invoice_id":"INV-9042"}` are nine tokens in `o200k_base`, so they need nine rounds. Nothing goes back to fix an earlier token. The model can only continue from what it has already written, right or wrong.

Two different kinds of work are hiding here:

- **Prefill** reads the prompt. All its tokens are known, so they can be processed together.
- **Decode** writes the answer. Each token depends on the one before, so they must be produced in turn.

This is why a long prompt delays the *first* token, while a long answer keeps you waiting *throughout*.

### Step 7: keep the work you have done

When token 10 is being chosen, tokens 1 to 9 need keys and values again. Because a token can only look backwards, adding token 10 cannot change the keys and values of tokens 1 to 9. So the server stores them. This store is the **KV cache** (K for key, V for value).

This program does the hand calculation above, then writes three more tokens with and without a cache, counting how often it computes a key and value. Save it as `attention_demo.py`:

```python
"""One attention step, then the same generation with and without a KV cache."""
import math

# Invented 2-number vectors: (looks like a billing word, looks like an identifier).
VECTORS = {
    "Why": (0.1, 0.0), "did": (0.0, 0.1), "invoice": (2.0, 0.5),
    "INV-9042": (1.0, 3.0), "fail": (1.0, 0.0), '"invoice_id":"': (1.0, 2.0),
}
work = 0


def key_and_value(token):
    """A real model multiplies by learned matrices here. We count the work instead."""
    global work
    work += 1
    vector = VECTORS.get(token, (0.5, 0.5))
    return vector, vector


def softmax(scores):
    biggest = max(scores)
    powers = [math.exp(s - biggest) for s in scores]
    return [p / sum(powers) for p in powers]


def attend(query, keys, values):
    scores = [sum(q * k for q, k in zip(query, key)) / math.sqrt(2) for key in keys]
    weights = softmax(scores)
    mixed = [sum(w * v[d] for w, v in zip(weights, values)) for d in range(2)]
    return scores, weights, mixed


prompt = ["Why", "did", "invoice", "INV-9042", "fail"]
query = VECTORS['"invoice_id":"']
pairs = [key_and_value(t) for t in prompt]
scores, weights, mixed = attend(query, [k for k, _ in pairs], [v for _, v in pairs])
for token, score, weight in zip(prompt, scores, weights):
    print(f"{token:10} score {score:5.2f}  weight {weight:.3f}")
print("mixed:", [round(x, 2) for x in mixed])

written = ['{"', "invoice_id", '":"']


def generate(use_cache):
    global work
    work, cache, outputs = 0, [], []
    for step in range(3):
        seen = prompt + written[:step]
        if use_cache:
            cache += [key_and_value(t) for t in seen[len(cache):]]
        else:
            cache = [key_and_value(t) for t in seen]
        outputs.append(attend(query, [k for k, _ in cache], [v for _, v in cache])[2])
    return outputs, work


plain, plain_work = generate(use_cache=False)
cached, cached_work = generate(use_cache=True)
print("same result:", plain == cached, "| work without cache:", plain_work, "| with cache:", cached_work)
```

```text
Why        score  0.07  weight 0.007
did        score  0.14  weight 0.007
invoice    score  2.12  weight 0.054
INV-9042   score  4.95  weight 0.918
fail       score  0.71  weight 0.013
mixed: [1.04, 2.78]
same result: True | work without cache: 18 | with cache: 7
```

Without the cache, the three rounds handle 5, 6 and 7 tokens: 18 in total. With it, five tokens are handled once and then one per round: 7. The results are identical. The cache costs memory and saves repeated work, much like keeping a decoded bitmap instead of decoding the same file for every frame.

Now recall that an agent resends its whole history on every call. If the provider keeps the KV cache from the previous call, and the new request begins with the same tokens, it can skip straight to the new part. This is **prompt caching**, and it is what makes long agent runs affordable.

### Step 8: why the model writes a tool call

Nothing in steps 1 to 7 mentions tools. The behaviour comes from training and from formatting.

Training has stages. First the model learns to predict the next token over a huge collection of text. Then it is trained on examples and feedback for conversations, instructions and tool use, until producing a well-formed tool request in the right situation becomes a likely continuation.

At run time, the server turns your JSON request into one long piece of text, with special marker tokens separating the parts. The exact markers differ by model and are often not published. With invented markers, it looks something like this:

```text
[TOOLS]
get_invoice(invoice_id: string) - Read one invoice by its ID, for example INV-9042.
requeue_invoice(invoice_id: string) - Put a failed invoice back in the processing queue.
[SYSTEM]
You help an on-call engineer with invoices. Read an invoice before you change it.
[USER]
Why did invoice INV-9042 fail? Re-queue it if that is safe.
[ASSISTANT]
```

The model continues after `[ASSISTANT]`. It might write a sentence. It might write a tool-call marker, a tool name and some JSON. The server recognises the second case and returns it to you as structured data.

This view answers several beginner questions at once. Tool descriptions are prompt text, so you pay for them on every call and their wording affects which tool is chosen. The model "knows" your function exists only because its description is in the text. And a tool result, once added, is just more text, which is why a malicious one can influence what comes next.

**System** instructions are the part written by the developer and meant to apply to the whole conversation. Models are trained to give them more weight than user text, but that is a tendency and not a lock.

### Step 9: the real messages

Here is that exchange in the format of Anthropic's Messages API. The first request (shortened to one tool):

```json
{
  "model": "claude-sonnet-5-6",
  "max_tokens": 16000,
  "system": "You help an on-call engineer with invoices. Read an invoice before you change it.",
  "tools": [{
    "name": "get_invoice",
    "description": "Read one invoice by its ID, for example INV-9042.",
    "input_schema": {
      "type": "object",
      "properties": {"invoice_id": {"type": "string"}},
      "required": ["invoice_id"]
    }
  }],
  "messages": [{"role": "user", "content": "Why did invoice INV-9042 fail?"}]
}
```

`max_tokens` is the most the model may write in this one reply. `input_schema` describes the arguments using **JSON Schema**, a standard way to describe the shape of JSON data: here, an object with one required text field.

The reply has this shape (the values are illustrative, not a recorded response):

```json
{
  "stop_reason": "tool_use",
  "content": [
    {"type": "thinking", "thinking": "", "signature": "EosnCkYICxIM..."},
    {"type": "tool_use", "id": "toolu_01A", "name": "get_invoice", "input": {"invoice_id": "INV-9042"}}
  ],
  "usage": {"input_tokens": 640, "cache_creation_input_tokens": 0, "cache_read_input_tokens": 0, "output_tokens": 85}
}
```

**`stop_reason`** says why the model stopped writing. `tool_use` means it wants a tool. `end_turn` means it has finished. `max_tokens` means it was cut off, and whatever it wrote may be incomplete. Your loop should look at this field before anything else.

The `thinking` block is private reasoning the model wrote before acting. On current Claude models the text is hidden by default, and the `signature` holds it in encrypted form. You must send the block back unchanged; a later section explains why.

The next request repeats everything and adds two messages: the assistant's reply exactly as received, and the result.

```json
{"role": "user", "content": [
  {"type": "tool_result", "tool_use_id": "toolu_01A", "is_error": false,
   "content": "{\"status\": \"FAILED\", \"error\": \"FX_TIMEOUT\"}"}
]}
```

Other providers use the same idea with different names. In the widely copied OpenAI Chat Completions format, the assistant message has a `tool_calls` list whose arguments are a JSON *string*, each result is its own message with `role: "tool"` and a `tool_call_id`, and the stop field is `finish_reason` with values such as `tool_calls`, `stop` and `length`. You will see both shapes in this guide.

### Step 10: a real model in the same loop

The loop from chapter 00 does not care who chooses the next step. This file, `stage1_real_model.py`, replaces the scripted function with a real API call and asks you before any change:

```python
"""Stage 1: the same loop, with a real model behind it. Needs: pip install anthropic"""
import json
import os

import anthropic

from invoice_agent import TOOLS, run_agent

MODEL = "claude-sonnet-5-6"
# US dollars per million tokens, from Anthropic's price page on 27 December 2026.
PRICE = {"fresh": 2.00, "cache_write": 2.50, "cache_read": 0.10, "output": 10.00}
SYSTEM = "You help an on-call engineer with invoices. Read an invoice before you change it."


def cost_usd(usage):
    return (usage.input_tokens * PRICE["fresh"]
            + (usage.cache_creation_input_tokens or 0) * PRICE["cache_write"]
            + (usage.cache_read_input_tokens or 0) * PRICE["cache_read"]
            + usage.output_tokens * PRICE["output"]) / 1_000_000


def make_real_model(client):
    def real_model(messages, tools):
        response = client.messages.create(
            model=MODEL,
            max_tokens=16_000,
            cache_control={"type": "ephemeral"},
            system=SYSTEM,
            tools=[{"name": name, "description": tool["description"],
                    "input_schema": tool["input_schema"]} for name, tool in sorted(tools.items())],
            messages=messages,
        )
        return {
            "stop_reason": response.stop_reason,
            "content": [block.model_dump(exclude_none=True) for block in response.content],
            "cost_usd": cost_usd(response.usage),
        }
    return real_model


if __name__ == "__main__":
    client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
    ask = lambda name, args: input(f"Allow {name} {json.dumps(args)}? [y/N] ").lower() == "y"
    answer, messages = run_agent("Why did invoice INV-9042 fail? Re-queue it if that is safe.",
                                 make_real_model(client), TOOLS, approve=ask)
    print(answer)
```

It needs an Anthropic account, `pip install anthropic`, and your key in the `ANTHROPIC_API_KEY` environment variable. A short run like the one priced below costs about a cent. That is an estimate and not a cap: one reply that used all 16,000 permitted tokens would cost $0.16. For this guide it was tested with the current SDK against a simulated server, not a live account, so your model's wording and number of steps will differ from the script's. Everything later in the guide also runs without a key.

Notice `sorted(tools.items())` and the fixed `SYSTEM` text. They keep the beginning of each request identical so that prompt caching can work.

### What did that cost?

Providers charge separately for tokens you send and tokens the model writes. Prices per million tokens (MTok) on 27 December 2026, from the [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) and [OpenAI](https://developers.openai.com/api/docs/pricing) price pages:

| Model | Input | Cache write | Cache read | Output |
|---|---:|---:|---:|---:|
| Claude Haiku 5.5 (prompt ≤ 100K) | $0.10 | $0.125 | $0.01 | $0.50 |
| Claude Sonnet 5.6 | $2.00 | $2.50 | $0.10 | $10.00 |
| Claude Opus 5.6 | $4.00 | $5.00 | $0.20 | $20.00 |
| GPT-6 Luna (prompt ≤ 272K) | $0.10 | $0.125 | $0.01 | $0.50 |
| GPT-6.2 Sol (prompt ≤ 272K) | $2.00 | $2.50 | $0.10 | $10.00 |

*Cache write* is the price of processing a token and storing the work; *cache read* is the price of reusing it. The Claude write prices are for a five-minute lifetime, the OpenAI ones for thirty minutes.

Suppose the instructions, tools and question are 2,000 tokens and the run takes three calls on Claude Sonnet 5.6:

| Call | Reused from cache | Newly written to cache | Output |
|---:|---:|---:|---:|
| 1 | 0 | 2,000 | 80 |
| 2 | 2,000 | 150 | 80 |
| 3 | 2,150 | 100 | 40 |
| Total | 4,150 | 2,250 | 200 |

The cost is 4,150 × $0.10 + 2,250 × $2.50 + 200 × $10, all divided by a million: **$0.0080**. Without caching, 6,400 input tokens at $2 plus the same output come to **$0.0148**. The difference is small here and grows quickly with the length of the run, because each call resends everything before it.

You now have the complete picture at the first level: text → tokens → vectors → attention → scores → one token at a time → a tool call → your code → more text. If this was new, it is a fine place to pause. You can go on to chapter 02 and return for the rest of this chapter when speed, cost or malformed output becomes your problem.

| If you want to know | Go to |
|---|---|
| Why the first word took nine seconds, or why the bill jumped | [GPU inference physics](#gpu-inference-physics-prefill-decode-kv-cache--prefix-caching) |
| How `strict: true` guarantees JSON, and why the ID was still invented | [Structured outputs](#structured-outputs--constrained-decoding-internals) |
| How parallel tool calls, code execution and thinking blocks work | [Action protocols](#action-protocols-native-tool-calling-vs-react-vs-codeact--interleaved-thinking) |

---

## GPU Inference Physics: Prefill, Decode, KV Cache & Prefix Caching

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** keep the beginning of every request identical, byte for byte, and add new material only at the end, so each call reuses the work of the one before.

### 2 · 🌍 Real-world analogy

Prefill is like a printing press: it takes a while to set up, then prints many sheets at once. Decode is like sending someone to a warehouse to fetch the entire machine for each single sheet. Most of the time goes on carrying. The comparison ends there, because a KV cache can be *shared* between requests, and a printed sheet cannot.

### 3 · The problem it solves

An agent's history grows, and all of it is sent every time. If a run makes *T* calls and each adds about the same amount, the total sent grows with *T*²: twice as many calls means about four times as many input tokens.

Take a coding run of 20 calls that averages 40,000 input tokens per call: 800,000 tokens in total. If the beginning never changes, about 80,000 of those are new and 720,000 are repeats. On Claude Sonnet 5.6:

- caching works: 80,000 × $2.50 + 720,000 × $0.10, per million = **$0.27**
- caching broken: 800,000 × $2.00, per million = **$1.60**

About six times the price, for the same answers. The usual causes are small and innocent:

- **A timestamp or request ID near the top.** Everything after it is different on every call.
- **Tools listed in an unstable order**, for example taken from a Python `set`. The tool list normally comes first, so a changed order spoils everything.
- **Trimming or rewriting old messages on every call.** Each edit changes the text from that point on. Compress rarely and in one go instead (chapter 03).

### 4 · Why it was designed this way (forcing constraint & invariant)

To see why reading and writing cost so differently, you need two facts about the hardware. A **GPU** is a processor built to do the same arithmetic on many numbers at once. It keeps the model in its own fast memory, called **HBM** (high-bandwidth memory). Its speed is limited either by how fast it can calculate or by how fast it can fetch numbers from memory, whichever runs out first.

NVIDIA's H100, a common data-centre GPU, can do about 989 trillion 16-bit operations per second and read about 3.35 trillion bytes per second. Divide the two: it must do roughly 295 operations on every byte it fetches to keep its calculators busy.

- **In prefill**, thousands of tokens pass through together. Each weight is fetched once and used for every token, so there is plenty to calculate per byte. Prefill is limited by calculation. (In papers: a matrix-times-matrix operation, GEMM, which is *compute-bound*.)
- **In decode for one user**, one token passes through. Each weight is fetched, used once and put away. The calculators sit idle waiting for memory. Decode is limited by memory speed. (A matrix-times-vector operation, GEMV, which is *memory-bandwidth-bound*.)

Here is a rough estimate for a 70-billion-parameter model stored at one byte per parameter, 70 GB:

- *Writing one token* must read all 70 GB: 70 ÷ 3,350 ≈ 0.021 seconds, so at most about 48 tokens per second for one user.
- *Reading a 10,000-token prompt* takes about 2 operations per parameter per token: 2 × 70 billion × 10,000 = 1.4 × 10¹⁵ operations, or 1.4 seconds at the full 989 trillion per second.

Real servers do not reach these limits. The ratio is what matters: about 0.14 ms per token read against 21 ms per token written. That is one reason output tokens are priced several times higher than input tokens (five times, for the models in the table above).

**The rule that makes caching safe.** With causal attention, the keys and values of the first *n* tokens depend only on those *n* tokens and the model. Anything added later cannot change them. So any two requests with the same first *n* tokens can share the work. The rule also shows the limit: change token 5, and everything from token 5 onward must be recomputed, even if the text after it is the same. The same paragraph at a different position cannot be reused either, because its position and everything before it went into its keys and values.

**The price is memory.** Each token's keys and values must be kept for every layer:

`bytes per token = 2 × layers × KV heads × head size × bytes per number`

The 2 is for key plus value. For a model shaped like Llama 3 70B (80 layers, 8 KV heads, 128 numbers per head, 2 bytes each) that is 2 × 80 × 8 × 128 × 2 = 327,680 bytes, or 320 KiB *per token*. A 100,000-token conversation needs about 30.5 GiB. Sixty-four of them would need nearly 2 TiB. This is why servers share and evict caches, move them out to ordinary memory or disk (*KV offloading*, for example with LMCache), pause some requests when memory runs out (*preemption*), and let cached prompts expire.

(That model already saves memory: several query heads share one key and value head, a design called **grouped-query attention**.)

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    A["Request arrives as tokens"] --> B{"Does its beginning<br/>match saved work?"}
    B -->|"yes"| C["Reuse saved keys and values"]
    B -->|"no"| D["Read the whole prompt"]
    C --> E["Read only the new part"]
    D --> F["Write one token at a time"]
    E --> F
```

Servers need to store caches of unpredictable length and find a matching beginning quickly. There are two well-known designs.

**vLLM** borrows an idea from operating systems. Its **PagedAttention** splits the cache into small fixed blocks that can live anywhere in memory, with a table to find them, as virtual memory does with pages. That avoids reserving a huge continuous area for each request. For reuse, it gives each full block a fingerprint (a **hash**) computed from the block's tokens *and the previous block's fingerprint*. Because the fingerprints are chained, a block matches only if everything before it matches too. vLLM calls this **automatic prefix caching** (APC). Only full blocks are saved, so a few tokens at the end of a match are always processed again.

**SGLang** uses **RadixAttention**: a tree in which each path from the root is a sequence of tokens. Requests that begin alike share a path and branch where they differ. When memory fills up, the least recently used branches are dropped.

If you call a hosted API, you see the results of this and not the mechanism. The rules that matter there, as of December 2026:

- **Anthropic** builds the prompt in the order tools, system, messages. A change to tools invalidates everything; a change to the system text keeps only the tools, provided a cache point was saved there. You turn caching on with `cache_control`, either once for the whole request (it follows the conversation) or at up to four chosen points. Entries live for five minutes from the last use, or one hour at a higher write price.
- **Reads** cost 10% of the input price on many Claude models, 5% on Opus and Sonnet 5.5 and 5.6, and 2.5% on Fable 5.1 and 5.2. Writes cost 125% for five minutes and 200% for an hour.
- **OpenAI** caches automatically. On GPT-5.6 and later you can also mark points explicitly; writes cost 125% for at least 30 minutes and reads 5% or 10%, depending on the model. Older models have no separate write charge.
- **Short prompts are not cached at all.** The minimum on recent Claude models is 512 tokens and on GPT-5.6 and later 1,024. Some older Claude models need up to 4,096. You get no error, only zeros in the usage numbers.
- **Anthropic looks back at most 20 positions** from a cache point for earlier saved work. If one turn adds many separate blocks, place a second cache point.

A cached write is a bet. At 125% to write and 10% to read, using a prompt twice costs 135% instead of 200%, so it pays off on the first reuse. A prompt used only once costs 25% more than it needed to.

### 6 · 💻 Concrete Example (`🔴 Naive Cache-Busting Prompt` vs. `🟢 Prefix-Stable Block Cache Simulator`)

```python
# fragment
# 🔴 Wrong: a new timestamp at the start, and tools in no fixed order
def build_naive_agent_payload(user_goal: str, registered_tools: set, history: list) -> dict:
    system_text = f"Current UTC time: {datetime.utcnow().isoformat()}\nYou are a Staff SRE agent."
    tools_list = [tool.to_dict() for tool in registered_tools]
    return {"system": system_text, "tools": tools_list, "messages": history}
```

The repaired version sorts the tools, keeps the instructions fixed, and puts the date in the first user message. It also simulates a block cache so you can watch reuse happen. For simplicity its blocks are 64 characters, where a real server uses tokens.

```python
# 🟢 Stable serialization, plus a simulated block cache with chained fingerprints
from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass, field
from typing import Any, Dict, List, Tuple


@dataclass(frozen=True)
class CacheTurnMetrics:
    turn_number: int
    total_blocks: int
    cached_blocks: int
    computed_blocks: int
    hit_rate_pct: float
    effective_cost_units: float


class ChainedKVBlockCache:
    """Simulates vLLM APC chained block-hash prefix caching over fixed-size token pages."""

    def __init__(self, chars_per_block: int = 64) -> None:
        self.chars_per_block = chars_per_block
        self.resident_block_hashes: set[str] = set()

    def _chunk_and_chain_hashes(self, serialized_prompt: str) -> List[str]:
        chained_hashes: List[str] = []
        parent_digest = "ROOT_SEED_V1"
        limit = (len(serialized_prompt) // self.chars_per_block) * self.chars_per_block
        for start_idx in range(0, limit, self.chars_per_block):
            block_slice = serialized_prompt[start_idx : start_idx + self.chars_per_block]
            digest_input = f"{parent_digest}|{block_slice}".encode("utf-8")
            current_digest = hashlib.sha256(digest_input).hexdigest()[:16]
            chained_hashes.append(current_digest)
            parent_digest = current_digest
        return chained_hashes

    def run_prefill(self, turn_number: int, serialized_prompt: str) -> CacheTurnMetrics:
        block_hashes = self._chunk_and_chain_hashes(serialized_prompt)
        cached_count = 0
        # Prefix cache must match contiguously from block 0; first miss invalidates suffix
        for block_digest in block_hashes:
            if block_digest in self.resident_block_hashes:
                cached_count += 1
            else:
                break
        for block_digest in block_hashes:
            self.resident_block_hashes.add(block_digest)

        total_count = len(block_hashes)
        computed_count = total_count - cached_count
        hit_pct = round((cached_count / total_count) * 100.0, 1) if total_count else 0.0
        # 0.10 and 1.25 are common read and write multipliers; newer models may read at 0.05 or 0.025
        cost_units = round(cached_count * 0.10 + computed_count * 1.25, 2)
        return CacheTurnMetrics(
            turn_number=turn_number,
            total_blocks=total_count,
            cached_blocks=cached_count,
            computed_blocks=computed_count,
            hit_rate_pct=hit_pct,
            effective_cost_units=cost_units,
        )


def serialize_prefix_stable_prompt(
    static_system_prompt: str,
    tools_by_name: Dict[str, Dict[str, Any]],
    append_only_messages: List[Dict[str, Any]],
) -> str:
    sorted_tools = [tools_by_name[name] for name in sorted(tools_by_name.keys())]
    # Mirrors Anthropic's exact Tools -> System -> Messages wire cache hierarchy
    canonical_envelope = {
        "1_tools": sorted_tools,
        "2_system": static_system_prompt,
        "3_messages": append_only_messages,
    }
    # sort_keys=True + compact separators guarantee deterministic byte-for-byte prefixes
    return json.dumps(canonical_envelope, sort_keys=True, separators=(",", ":"))


if __name__ == "__main__":
    kv_cache = ChainedKVBlockCache(chars_per_block=64)
    system_rules = (
        "You are an SRE incident triage agent. Follow runbooks strictly and never "
        "mutate production state without explicit read-only verification first."
    )
    tool_registry = {
        "query_metrics": {"name": "query_metrics", "params": {"service": "string"}},
        "read_logs": {"name": "read_logs", "params": {"service": "string", "limit": "int"}},
    }
    trajectory: List[Dict[str, Any]] = [
        {"role": "user", "content": "Investigate elevated 502 errors on checkout-api. Current date: 2026-12-27."}
    ]

    turn1_metrics = kv_cache.run_prefill(
        1, serialize_prefix_stable_prompt(system_rules, tool_registry, trajectory)
    )
    trajectory.append({"role": "assistant", "tool_use": {"name": "query_metrics", "service": "checkout-api"}})
    trajectory.append({"role": "tool", "content": "p99_latency_ms=4200, error_rate=0.084, upstream_timeouts=91"})
    turn2_metrics = kv_cache.run_prefill(
        2, serialize_prefix_stable_prompt(system_rules, tool_registry, trajectory)
    )
    trajectory.append({"role": "assistant", "tool_use": {"name": "read_logs", "service": "checkout-api", "limit": 20}})
    trajectory.append({"role": "tool", "content": "PoolExhaustedError: max_connections=50 reached on RDS replica-2"})
    turn3_metrics = kv_cache.run_prefill(
        3, serialize_prefix_stable_prompt(system_rules, tool_registry, trajectory)
    )

    for metric in (turn1_metrics, turn2_metrics, turn3_metrics):
        print(metric)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Call | Added | Full blocks | Reused | New | Hit rate | Cost in block units |
|---:|---|---:|---:|---:|---:|---|
| 1 | Tools, instructions, question | 6 | 0 | 6 | 0% | 6 × 1.25 = 7.50 (6.00 without caching) |
| 2 | First tool call and result | 9 | 6 | 3 | 66.7% | 6 × 0.10 + 3 × 1.25 = 4.35 (9.00) |
| 3 | Second tool call and result | 11 | 9 | 2 | 81.8% | 9 × 0.10 + 2 × 1.25 = 3.40 (11.00) |

The first call is dearer than having no cache. By the end of the second you are ahead: 11.85 against 15.00. After three the totals are 15.25 against 26.00. Characters that do not fill a whole block are left out of this simulation; a real bill charges for them too.

To see the failure, add `import time` and replace `system_rules` with `str(time.time()) + system_rules` in the three calls. Reuse drops to 2 blocks on calls 2 and 3. Those two hold the tool list, which comes before the changed text; everything after it is processed again.

### 8 · ⚠️ Caveats & production gotchas

- **Adding a tool mid-conversation changes the very start of the prompt.** Keep the tool list fixed during a run, or use a provider's tool search feature, which adds definitions later without disturbing the beginning (chapter 04).
- **Waiting for a person outlasts the cache.** If approval takes eight minutes and the lifetime is five, the next call pays the full write price again. Use a longer lifetime for steps you expect to be slow.
- **Changing settings can count as changing the prompt.** On some models, switching the thinking mode, effort level or output format alters the hidden prompt text and causes a miss.
- **Editing history can now fail outright.** On recent Claude models a thinking block is tied to everything before it. Change an earlier message and the request may be rejected with a 400 error, not merely cost more.
- **On your own servers, send a conversation back to the same machine.** A cache lives on one GPU server. Ordinary round-robin load balancing scatters a conversation across machines that do not have it. Use a router that takes the prompt's beginning into account.
- **Start parallel requests after the first reply begins.** Saved work becomes available only then. Ten identical requests fired together all pay for the write.

### 9 · 🧠 Misconceptions

**"Trimming old messages every turn saves money."** It depends on the sizes. Suppose a 40,000-token history is fully cached at 5% of the input price: reading it costs the same as 2,000 fresh tokens. Cutting it to 30,000 by removing an early message means everything after the cut, perhaps 28,000 tokens, is processed again at full price or more. Cutting a lot, rarely, is worthwhile. Cutting a little, often, is not.

**"Processing users together makes each answer faster."** **Batching** lets one pass over the weights serve many users, so the server's total output rises. Each individual user may see tokens arrive slightly more slowly.

**"Prompt caching is approximate, like semantic caching."** Prompt caching reuses exact intermediate results for exactly matching text; the model still generates a fresh answer. A *semantic cache* returns a stored answer to a merely similar question. That is a different technique with different risks.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Stable beginnings help any repeated prompt: tool loops, document question-answering, or a grader applying the same rubric to a thousand answers. They cost you a little flexibility, since you cannot tailor the tool list or instructions on every turn.

When per-request material is needed, such as search results or the date, put it in the latest message or a tool result. Skip caching for a prompt you will send once.

Speed has other levers, worth recognising when you talk to an infrastructure team. **Quantisation** stores weights or caches with fewer bits, which halves the reading at some risk to quality. **Speculative decoding** has a small model guess several tokens that the large one checks in a single pass; good guesses save time and bad ones are discarded, so the output is unaffected in principle. **Continuous batching** lets new requests join and finished ones leave at every step instead of waiting for a whole group.

### 11 · 🔍 How to observe it & 📚 Primary references

Record four numbers per call: tokens read from cache, tokens written, tokens processed fresh, and tokens output. Record two times: **time to first token** (TTFT), which reflects prefill and queueing, and the time between tokens, which reflects decode.

Be careful with names. In Anthropic's response, `input_tokens` counts only the part *not* covered by the cache, so the hit rate is `cache_read ÷ (cache_read + cache_creation + input)`. In OpenAI's Responses API the cached count, `input_tokens_details.cached_tokens`, is *included* in the total, with `cache_write_tokens` beside it on newer models. Chat Completions calls it `prompt_tokens_details.cached_tokens`. After the second call of a conversation, a hit rate below about 70% deserves a look: save two consecutive requests and find the first byte where they differ.

If you run vLLM yourself, compare its `prefix_cache_hits` and `prefix_cache_queries` metrics (the exact names vary a little by version).

- [Anthropic: prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) and [OpenAI: prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) — current rules and prices.
- Kwon et al., [*Efficient Memory Management for Large Language Model Serving with PagedAttention*](https://arxiv.org/abs/2309.06180) — the vLLM paper.
- Zheng et al., [*SGLang: Efficient Execution of Structured Language Model Programs*](https://arxiv.org/abs/2312.07104) — RadixAttention.

So far the model has been free to write any token it likes. The next question is what happens when your program needs the output in an exact shape.

---

## Structured Outputs & Constrained Decoding Internals

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** let the server enforce the *shape* of the output, give the model an honest way to say "not known", and check the *facts* yourself.

### 2 · 🌍 Real-world analogy

A date picker in an Android form makes it impossible to type "next Tuesday-ish". It does not make the date correct. And if the form has no "I don't know" option, a hurried user picks any date to get past it. Constrained output behaves the same way.

### 3 · The problem it solves

The early approach was to plead: *"Reply only with valid JSON."* Usually it worked. Sometimes the model added a friendly sentence, wrapped the JSON in Markdown, or left out a field. Teams wrote clean-up code and retried, and each retry cost another full generation.

Step 5 showed that the model scores every token before one is picked. That is the moment to step in: remove the tokens that would break the format, and pick from the rest.

### 4 · Why it was designed this way (forcing constraint & invariant)

The rule is simple to state. **A token is allowed only if, after adding it, the text could still be completed into something valid.** Every other token's logit is set to minus infinity. Since *e* to minus infinity is zero, softmax gives it no chance at all.

The difficulty is speed. JSON rules are written in characters, while the model writes tokens, and one token such as `": ["` can cross several JSON positions at once. Checking 200,000 tokens against a grammar for every token written would be far too slow.

Engines therefore do most of the work ahead of time. They compile the schema into a machine with **states** ("inside a string", "expecting a comma"). For each state they store a **mask**: one bit per vocabulary token saying allowed or not. A simple state machine cannot count nested brackets, so a small stack keeps track of which brackets are open. In the XGrammar paper, fewer than 1% of tokens in a JSON grammar needed that stack at run time; the rest could be decided in advance.

When only one continuation is possible, such as the fixed text `"invoice_id":`, some engines insert it without asking the model at all. This is called **jump-forward decoding**.

In papers you will meet the terms **context-free grammar** (CFG) for rules that allow nesting, as JSON does, and **pushdown automaton** (PDA) for a state machine with a stack.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    JS["JSON Schema"] --> CMP["Compile once:<br/>states and masks"]
    CMP --> MASK["Mask for the<br/>current state"]
    MODEL["Model scores<br/>every token"] --> ADD["Disallowed scores<br/>become minus infinity"]
    MASK --> ADD
    ADD --> SM["Softmax over<br/>what is left"]
    SM --> NEXT["Pick a token,<br/>move to the next state"]
    NEXT --> MASK
```

Now for the trap. Suppose an email mentions no customer number, and your schema requires one matching `cust_` and five digits. Left to itself, the model would give 85% to `null` and 0.1% to starting a number. `null` is not allowed, so its share becomes zero. Softmax then stretches what remains to add up to 100%. That 0.1% might become 99%, and the model writes `cust_12345`. The format is perfect and the number is invented. The schema did not merely fail to prevent this. It *caused* it.

The repair is to make "unknown" a legal value: `{"type": ["string", "null"]}`, or an extra option such as `"INSUFFICIENT_EVIDENCE"`.

**Field order matters as well**, because of causal attention. The model writes fields from first to last and cannot look ahead. If `escalate` comes before `evidence`, it commits to true or false first, and then writes evidence that fits. Put evidence first and the conclusion after it. A model that thinks before answering suffers less from this, but the order costs nothing.

### 6 · 💻 Concrete Example (`🔴 Schema-Induced Hallucination` vs. `🟢 FSM Logit-Mask Engine & Safe Schema`)

A **CVE** is a public ID for a known security flaw, such as `CVE-2026-9999`. This schema demands one even when there is none, and asks for the decision before the evidence:

```python
# fragment
# 🔴 Wrong: the decision comes first, and "no CVE" cannot be expressed
BAD_TRIAGE_SCHEMA = {
    "type": "object",
    "properties": {
        "escalate_immediately": {"type": "boolean"},
        "matched_cve_id": {"type": "string"},
        "supporting_quote": {"type": "string"},
    },
    "required": ["escalate_immediately", "matched_cve_id", "supporting_quote"],
    "additionalProperties": False,
}
```

The next program is a tiny constrained decoder with a seven-token vocabulary and invented logits. "FSM" stands for finite-state machine, the machine with states described above. Its schema allows `null`.

```python
# 🟢 Complete example: deterministic FSM token-mask engine + probability trace
from __future__ import annotations

import math
from dataclasses import dataclass
from typing import Dict, List, Set, Tuple


@dataclass(frozen=True)
class MaskedDecodeStep:
    step_index: int
    parser_state: str
    top_unconstrained_token: str
    top_unconstrained_prob: float
    allowed_tokens: Tuple[str, ...]
    sampled_token: str
    post_mask_prob: float


def softmax_from_logits(logits_by_token: Dict[str, float]) -> Dict[str, float]:
    finite_vals = [score for score in logits_by_token.values() if math.isfinite(score)]
    max_logit = max(finite_vals)
    exps = {
        tok: (math.exp(score - max_logit) if math.isfinite(score) else 0.0)
        for tok, score in logits_by_token.items()
    }
    total_mass = sum(exps.values())
    return {tok: val / total_mass for tok, val in exps.items()}


class SchemaFSMDecoder:
    """Minimal FSM constrained decoder demonstrating logit masking and mass renormalization."""

    def __init__(self, vocabulary: List[str], transitions: Dict[str, Dict[str, str]]) -> None:
        self.vocabulary = vocabulary
        self.transitions = transitions

    def decode_greedy(
        self, start_state: str, terminal_state: str, step_raw_logits: List[Dict[str, float]]
    ) -> Tuple[str, List[MaskedDecodeStep]]:
        current_state = start_state
        output_pieces: List[str] = []
        trace: List[MaskedDecodeStep] = []

        for step_idx, raw_logits in enumerate(step_raw_logits):
            raw_probs = softmax_from_logits(raw_logits)
            best_raw_tok = max(raw_probs, key=lambda key: raw_probs[key])

            valid_map = self.transitions[current_state]
            masked_logits = {
                tok: (raw_logits[tok] if tok in valid_map else -math.inf)
                for tok in self.vocabulary
            }
            masked_probs = softmax_from_logits(masked_logits)
            chosen_tok = max(masked_probs, key=lambda key: masked_probs[key])

            trace.append(
                MaskedDecodeStep(
                    step_index=step_idx,
                    parser_state=current_state,
                    top_unconstrained_token=best_raw_tok,
                    top_unconstrained_prob=round(raw_probs[best_raw_tok], 3),
                    allowed_tokens=tuple(sorted(valid_map.keys())),
                    sampled_token=chosen_tok,
                    post_mask_prob=round(masked_probs[chosen_tok], 3),
                )
            )
            output_pieces.append(chosen_tok)
            current_state = valid_map[chosen_tok]
            if current_state == terminal_state:
                break

        return "".join(output_pieces), trace


if __name__ == "__main__":
    vocab = ["```json\n", '{"evidence":', '"timeout",', '"cve":', "null}", '"CVE-2026-9999"}', "UNKNOWN"]
    # Safe schema FSM: evidence FIRST, and cve explicitly permits null} when absent!
    safe_fsm = {
        "S0_START": {'{"evidence":': "S1_EVIDENCE_VAL"},
        "S1_EVIDENCE_VAL": {'"timeout",': "S2_CVE_KEY"},
        "S2_CVE_KEY": {'"cve":': "S3_CVE_VAL"},
        "S3_CVE_VAL": {"null}": "S4_ACCEPT", '"CVE-2026-9999"}': "S4_ACCEPT"},
    }
    # Step 0 model wants markdown fence; Step 3 model strongly prefers null} (logit 4.0) over fake CVE (logit 0.5)
    raw_step_scores = [
        {"```json\n": 5.0, '{"evidence":': 3.2, '"timeout",': -2.0, '"cve":': -3.0, "null}": -4.0, '"CVE-2026-9999"}': -5.0, "UNKNOWN": -3.0},
        {"```json\n": -4.0, '{"evidence":': -3.0, '"timeout",': 4.5, '"cve":': -1.0, "null}": -3.0, '"CVE-2026-9999"}': -4.0, "UNKNOWN": -2.0},
        {"```json\n": -4.0, '{"evidence":': -3.0, '"timeout",': -2.0, '"cve":': 4.8, "null}": -3.0, '"CVE-2026-9999"}': -4.0, "UNKNOWN": -3.0},
        {"```json\n": -4.0, '{"evidence":': -4.0, '"timeout",': -3.0, '"cve":': -3.0, "null}": 4.0, '"CVE-2026-9999"}': 0.5, "UNKNOWN": 2.0},
    ]

    decoder = SchemaFSMDecoder(vocab, safe_fsm)
    rendered_json, step_trace = decoder.decode_greedy("S0_START", "S4_ACCEPT", raw_step_scores)
    print("Decoded JSON:", rendered_json)
    for row in step_trace:
        print(row)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

The program prints `{"evidence":"timeout","cve":null}`. At each step the model has a favourite, and the mask may overrule it:

| Step | Model's favourite | Allowed here | Chosen |
|---:|---|---|---|
| 0 | a Markdown fence (0.857) | only `{"evidence":` | `{"evidence":` (1.000) |
| 1 | `"timeout",` (0.993) | only `"timeout",` | `"timeout",` (1.000) |
| 2 | `"cve":` (0.997) | only `"cve":` | `"cve":` (1.000) |
| 3 | `null}` (0.856) | `null}` or the CVE | `null}` (0.971) |

At step 0 the mask does what you want: it removes a chatty wrapper. At step 3 the model wanted `null` and was free to say so.

Now delete `"null}": "S4_ACCEPT"` from the state `S3_CVE_VAL` and run it again. The output becomes `{"evidence":"timeout","cve":"CVE-2026-9999"}`. A token the model gave 2.6% now gets 100%, and nothing in the output warns you.

### 8 · ⚠️ Caveats & production gotchas

- **The first request with a new schema is slower**, because it has to be compiled. Later ones reuse the result. If you put each customer's 200 folder names into the schema as a list of options, every customer needs a new compilation. Keep the schema fixed, ask for plain text, and check it against the list in your code.
- **Providers accept different subsets of JSON Schema.** As of December 2026, OpenAI enforces number ranges, array lengths and text patterns. Anthropic rejects number ranges and recursive schemas, supports `minItems` only for 0 and 1, and accepts `minLength` and `maxLength` *without enforcing them*. Check important limits yourself whichever provider you use.
- **Stacked constraints get expensive.** Combining two rules on the same text can need up to one state for every *pair* of their states, so sizes multiply. A long pattern plus a length limit can compile slowly or be refused. Keep the schema to structure, and check business rules such as `start_date < end_date` in code.
- **Optional fields work differently.** OpenAI's strict mode wants every property listed as required and expresses "optional" as "may be null".
- **A guarantee has exceptions.** A refusal, or a reply cut off at `max_tokens`, need not match the schema. Anthropic also documents a rare stop reason, `schema_enforcement_failed`, for output that broke the schema: discard that reply and do not run its tool calls. Look at the stop reason first.
- **Strict formats can hurt reasoning.** If the very first token must be `{`, a model without a separate thinking phase has nowhere to work the problem out. Tam et al. measured lower reasoning scores under strict formats. Use a thinking model, or make the first field a place to reason.

### 9 · 🧠 Misconceptions

**"`strict: true` makes a tool call safe to run."** It ensures `{"user_id": "usr_99", "action": "delete"}` is well formed. Whether this person may delete that user is for your code to decide.

**"Masking makes generation slow."** With compiled masks, the check per token is tiny beside the model's own work, and inserting fixed text can even save time.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Use it whenever a program reads the output: tool arguments, classifications, extracted fields.

Avoid putting large pieces of code inside JSON strings. Every quote and line break must be escaped, which adds tokens and mistakes. For code changes, prefer a tool that takes a small old text and new text (chapter 06), or a plain-text patch format such as Codex CLI's `apply_patch`.

### 11 · 🔍 How to observe it & 📚 Primary references

Compare the time to first token for the first and second request with a new schema to see the compilation cost. Track two error rates separately: output that does not parse, which should be near zero, and output that parses but is wrong, which the schema cannot show you. Only checked examples reveal the second (chapter 09).

- Dong et al., [*XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models*](https://arxiv.org/abs/2411.15100).
- Willard & Louf, [*Efficient Guided Generation for Large Language Models*](https://arxiv.org/abs/2307.09702) — the state-machine approach behind Outlines.
- Tam et al., [*Let Me Speak Freely?*](https://arxiv.org/abs/2408.02442) — the effect of strict formats on reasoning.
- [Anthropic: structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) and [OpenAI: structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) — current schema rules.

Valid arguments are one half of a good tool call. The other half is the exchange around it.

---

## Action Protocols: Native Tool Calling vs. ReAct vs. CodeAct & Interleaved Thinking

### 1 · In one line

🟠 **Depends:** use the provider's built-in tool calls by default, let the model write code in a sandbox when a task needs loops over many results, and always return the assistant's message unchanged.

### 2 · 🌍 Real-world analogy

Early agents shouted orders across a room and hoped nobody in the room used the same words. Built-in tool calls are numbered order slips. Letting the model write code is giving an analyst access to a spreadsheet, so that they can filter ten thousand rows themselves instead of sending ten thousand slips.

### 3 · The problem it solves

There have been three main ways for a model to act.

🔵 **ReAct as plain text (2022).** The model was asked to write `Thought:`, then `Action: search[...]`, and the program searched the text for those words and pasted the result after `Observation:`. The idea of alternating reasoning and action was influential and is still the heart of agents. The text format was fragile: an email containing the word "Observation:" could confuse the program, and arguments with quotes broke the parsing.

**Built-in tool calls.** The model is trained to emit a separate, structured request with an ID, as you saw in step 9. Inside, special tokens mark it, such as Llama's `<|python_tag|>`. The boundaries are reliable, arguments can be typed, and several calls can be made at once. The weakness is volume. Checking 50 orders one at a time takes many trips and puts 50 results into the context.

**Code as action**, often called **CodeAct** after the paper that studied it. The model writes a short program, your sandbox runs it, and only what the program prints goes back. Imagine finding 3 failing pull requests among 30. With separate calls, all 30 descriptions enter the context. With code, a ten-line loop reads all 30 and prints three lines. The CodeAct authors reported up to 30% fewer steps than JSON or text actions on their benchmarks. The price is that you are now running code written by a model, so you need a real sandbox.

### 4 · Why it was designed this way (forcing constraint & invariant)

The conversation is a sequence of text the model must be able to follow, so requests and results have to pair up. **If the assistant's message contains several tool calls, the next message must contain exactly one result for each of them.** Miss one, or add one with an unknown ID, and the API rejects the request.

The second rule concerns **thinking**. Many current models write reasoning tokens before they act, and may think again after each tool result, which is called **interleaved thinking**. After a tool returns "timeout", the model can reconsider its plan instead of following the one it started with. The model remembers nothing between calls, so that reasoning survives only if you send it back.

Providers do not want this text altered, so they protect it. Anthropic returns thinking blocks with a `signature`; OpenAI returns reasoning items with encrypted content when you do not store the conversation on their side. Treat both as sealed envelopes.

As of December 2026 the details on Claude are:

- Models from Opus 4.7 on use **adaptive thinking**: the model decides how much to think, and you steer it with an **effort** setting. The older `budget_tokens` setting is rejected with a 400 error. You will still find it in older code and articles.
- Interleaving comes with adaptive thinking. The old beta header is needed only for a few older models.
- From Opus 4.5 and Sonnet 4.6 on, thinking from earlier turns stays in the conversation by default. Some older models dropped it when a new user message arrived.
- On the newest models each block is tied to everything before it, so editing the system prompt, tools or earlier messages can make the request fail.

### 5 · 🏗️ How it works internally

```mermaid
sequenceDiagram
    participant H as Harness
    participant M as Model
    participant T as Tools
    H->>M: question
    M-->>H: thinking + tool call 1 + tool call 2
    H->>H: check the stop reason
    par
        H->>T: run call 1
    and
        H->>T: run call 2
    end
    T-->>H: result 1 is fine, result 2 failed
    H->>M: same assistant message + both results
    M-->>H: thinking + answer
```

Three details of that exchange matter in practice.

**Return all results together.** Two calls in one message need both results in the next one. In Anthropic's format they are two blocks in a single `user` message. In the Chat Completions format they are two `tool` messages in a row. Do not call the model again while one is still running.

**A failed tool is still a result.** Report it with `is_error: true` and a message that helps: "Order ORD-404 not found. Check the ID or search by email." The model can often recover. If you throw an exception instead, the other result is lost too.

**Thinking uses the same allowance as the answer.** `max_tokens` covers both. If it is 4,096 and the model thinks for 3,950 tokens, 146 remain for the tool call, and a long argument will be cut in the middle. The reply then has `stop_reason: "max_tokens"`. Never run a tool call from a reply that was cut off.

### 6 · 💻 Concrete Example (`🔴 Truncation & Replay Bugs` vs. `🟢 Production Wire-Protocol Loop`)

```python
# fragment
# 🔴 Three bugs in one small function
async def buggy_tool_turn(llm_client, history: list) -> list:
    response = await llm_client.generate(history, max_tokens=2048)
    # Bug 1: never checks whether the reply was cut off
    # Bug 2: drops the thinking blocks from the history
    only_calls = [blk for blk in response.content if blk["type"] == "tool_use"]
    history.append({"role": "assistant", "content": only_calls})
    for call in only_calls:
        # Bug 3: one failure stops the loop, and results arrive in separate messages
        output = await dispatch_tool(call["name"], call["input"])
        history.append({"role": "user", "content": [{"type": "tool_result", "tool_use_id": call["id"], "content": output}]})
    return history
```

The repaired version uses prepared model replies, so it runs without an API key. `asyncio.gather` runs several operations at once and waits for all of them, like `awaitAll` on a list of Kotlin `async` jobs.

```python
# 🟢 Checks the stop reason, keeps thinking blocks, and returns all results together
from __future__ import annotations

import asyncio
from dataclasses import dataclass
from typing import Any, Callable, Coroutine, Dict, List


class TruncatedGenerationError(RuntimeError):
    """Raised when stop_reason=='max_tokens' cuts off a thinking or tool_use payload."""


@dataclass(frozen=True)
class LLMResponseFrame:
    stop_reason: str  # "tool_use" | "end_turn" | "max_tokens"
    content_blocks: List[Dict[str, Any]]


ToolCallable = Callable[[Dict[str, Any]], Coroutine[Any, Any, str]]


async def execute_single_tool_safely(
    tool_block: Dict[str, Any], registry: Dict[str, ToolCallable]
) -> Dict[str, Any]:
    tool_id = tool_block["id"]
    tool_name = tool_block["name"]
    handler = registry.get(tool_name)
    if handler is None:
        return {
            "type": "tool_result",
            "tool_use_id": tool_id,
            "is_error": True,
            "content": f"Unknown tool '{tool_name}'. Available: {sorted(registry.keys())}",
        }
    try:
        result_text = await handler(tool_block["input"])
        return {
            "type": "tool_result",
            "tool_use_id": tool_id,
            "is_error": False,
            "content": result_text,
        }
    except Exception as exc:  # Domain/runtime errors feed back to the model for self-repair
        return {
            "type": "tool_result",
            "tool_use_id": tool_id,
            "is_error": True,
            "content": f"{type(exc).__name__}: {exc}",
        }


async def run_protocol_safe_agent(
    mock_frames: List[LLMResponseFrame],
    tool_registry: Dict[str, ToolCallable],
    initial_user_prompt: str,
) -> List[Dict[str, Any]]:
    transcript: List[Dict[str, Any]] = [{"role": "user", "content": initial_user_prompt}]

    for turn_idx, frame in enumerate(mock_frames, start=1):
        if frame.stop_reason == "max_tokens":
            raise TruncatedGenerationError(
                f"Turn {turn_idx} hit max_tokens; refusing to execute potentially truncated tool_use."
            )

        # Replay FULL assistant content unmodified (preserving thinking + signature + tool_use)
        transcript.append({"role": "assistant", "content": frame.content_blocks})

        if frame.stop_reason == "end_turn":
            return transcript

        if frame.stop_reason == "tool_use":
            tool_calls = [blk for blk in frame.content_blocks if blk["type"] == "tool_use"]
            # Parallel fan-out, single coalesced tool_result frame preserving exact ID bijections
            tool_results = await asyncio.gather(
                *(execute_single_tool_safely(call, tool_registry) for call in tool_calls)
            )
            transcript.append({"role": "user", "content": list(tool_results)})
            continue

        raise RuntimeError(f"Turn {turn_idx}: unhandled stop reason '{frame.stop_reason}'")

    return transcript


async def _demo_main() -> None:
    async def fetch_order(args: Dict[str, Any]) -> str:
        if args["order_id"] == "ORD-404":
            raise KeyError("Order ORD-404 not found in primary ledger")
        return f"Order {args['order_id']}: status=SHIPPED, total_usd=149.00"

    frames = [
        LLMResponseFrame(
            stop_reason="tool_use",
            content_blocks=[
                {"type": "thinking", "thinking": "Check both orders in parallel.", "signature": "sig_9f2a"},
                {"type": "tool_use", "id": "call_01", "name": "fetch_order", "input": {"order_id": "ORD-100"}},
                {"type": "tool_use", "id": "call_02", "name": "fetch_order", "input": {"order_id": "ORD-404"}},
            ],
        ),
        LLMResponseFrame(
            stop_reason="end_turn",
            content_blocks=[
                {"type": "thinking", "thinking": "ORD-100 shipped; ORD-404 missing. Report both.", "signature": "sig_7c4b"},
                {"type": "text", "text": "ORD-100 is SHIPPED ($149.00); ORD-404 was not found in the ledger."},
            ],
        ),
    ]

    final_history = await run_protocol_safe_agent(
        frames, {"fetch_order": fetch_order}, "Check status of ORD-100 and ORD-404."
    )
    for idx, msg in enumerate(final_history):
        print(f"Msg {idx} ({msg['role']}): {len(msg['content']) if isinstance(msg['content'], list) else 1} block(s)")


if __name__ == "__main__":
    asyncio.run(_demo_main())
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

It prints four lines, one per message in the final history:

| Message | Role | What it holds |
|---:|---|---|
| 0 | user | The question |
| 1 | assistant | One thinking block and two tool calls, kept exactly as received |
| 2 | user | Two results in one message: ORD-100 is fine, ORD-404 is an error |
| 3 | assistant | One thinking block and the final answer, which reports both |

The failure of `ORD-404` did not affect `ORD-100`, and the model could mention it to the user. A cut-off reply, or any stop reason the loop does not know, raises an error instead of being ignored.

### 8 · ⚠️ Caveats & production gotchas

- **Parallel calls that change things can collide.** Two edits to the same file, or "create branch" and "commit to that branch", need an order. Run changing tools one after another, or turn parallel calls off for them.
- **Do not act on half-received arguments.** When you stream a reply, arguments arrive in fragments such as `{"query": "SEL`. In Anthropic's stream these are `input_json_delta` events. Collect them until `content_block_stop`, then check the stop reason in the `message_delta` event before running anything.
- **Handle every stop reason, not just three.** You may also see `stop_sequence` (a stop text you configured), a refusal (`refusal`, or `content_filter` elsewhere), or `model_context_window_exceeded`, which means the reply was cut off. If you use tools that Anthropic runs for you, such as web search, you may see `pause_turn`: the turn is not finished, so send the assistant's message back unchanged to let it continue, and count that as a step. Give unknown values a safe default: stop and report.
- **Never run model-written code in your own process.** Filtering "dangerous" Python with a blocklist does not work, because the language offers too many ways around it. Use the sandboxes from chapter 06.

### 9 · 🧠 Misconceptions

**"Remove thinking to save tokens."** Inside a tool loop, removing it throws away the model's plan and may be rejected. Between separate tasks, use the provider's own clearing feature if you need the room.

**"Code replaces tool calls."** Most harnesses combine them. Running code *is* a tool, next to a few others for reading and editing files.

**"Temperature 0 gives identical tool calls every time."** Nearly, but not always, for the reason in step 5.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| Approach | Good for | Avoid when |
|---|---|---|
| Built-in tool calls | A handful of distinct actions; permissions per tool; approval of each action | One task needs dozens of similar calls |
| Code in a sandbox | Filtering, joining, counting, many similar lookups | You have no sandbox, or each action needs its own approval |
| ReAct as text | Models with no tool support | Any model that has built-in tool calls |

A useful question: *does the model need to read the intermediate results, or only the final one?* If only the final one, code keeps the rest out of the context.

### 11 · 🔍 How to observe it & 📚 Primary references

Test the cut-off case on purpose. Set `max_tokens` very low on a task that writes a file, and confirm that your harness stops instead of saving half a file. In production, count the stop reasons; OpenTelemetry has a standard field for them, `gen_ai.response.finish_reasons`. A rise in cut-off replies usually means that `max_tokens` is too small for the amount of thinking.

- Yao et al., [*ReAct: Synergizing Reasoning and Acting in Language Models*](https://arxiv.org/abs/2210.03629).
- Wang et al., [*Executable Code Actions Elicit Better LLM Agents*](https://arxiv.org/abs/2402.01030) — CodeAct.
- [Anthropic: thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) and [preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking); [OpenAI: reasoning](https://developers.openai.com/api/docs/guides/reasoning).
- [Anthropic: advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use) — calling tools from code.

---

## Precise definitions

A compact reference for the terms used above, with the more technical wording you will meet in papers and interviews.

| Term | Meaning |
|---|---|
| **Token** | One entry of the model's vocabulary; the unit of billing and generation |
| **Embedding** | The learned vector a token starts with |
| **Attention** | For each token, a weighted mix of earlier tokens' values, weighted by how well its query matches their keys |
| **Logit** | The raw score for a possible next token, before softmax |
| **Prefill** | Processing the whole prompt in parallel; limited by calculation speed |
| **Decode** | Producing one token per pass; for a single user, limited by memory speed |
| **Arithmetic intensity** | Operations done per byte fetched; about 295 per byte keeps an H100 busy with 16-bit numbers |
| **KV cache** | Stored keys and values of earlier tokens, for every layer |
| **Prompt (prefix) caching** | Reusing a KV cache across requests that begin with the same tokens |
| **PagedAttention** | vLLM's storage of the KV cache in fixed-size blocks, like virtual-memory pages |
| **RadixAttention** | SGLang's tree of shared token prefixes |
| **Constrained decoding** | Setting the logits of format-breaking tokens to minus infinity |
| **Stop reason** | Why generation ended: finished, wants a tool, cut off, or refused |
| **Interleaved thinking** | Reasoning written between tool results within one turn |

---

## 🧩 Design patterns in play

If you know classic software patterns, these links may help the ideas stick.

- **PagedAttention is virtual memory.** ✅ A table maps a continuous sequence to scattered fixed-size blocks.
- **A shared prefix is copy-on-write data.** ✅ Many conversations share the same read-only beginning, and each adds its own ending.
- **Constrained decoding is an interceptor.** ✅ It sits between the model's scores and the choice, and filters.
- **A tool call is a Command with a correlation ID.** ✅ The model describes an action as data; your code decides whether and how to run it, then matches the reply by ID.
- **Code as action moves the program to the data.** 🟡 Like a database stored procedure, it sends a small program to where the data is instead of bringing all the data back.

---

## 🎤 Senior-level & FDE interview questions

Try to answer aloud before opening each one.

1. **Why is reading a prompt fast per token and writing an answer slow, and how should that shape an agent?**

   <details><summary>Answer</summary>

   Prompt tokens are processed together, so each weight fetched from memory is used thousands of times, and the GPU is limited by calculation. While writing, one token at a time passes through, so all the weights are fetched for a single token, and memory speed is the limit. Output is therefore slower and priced higher (five times input on many December 2026 models). Design tools so that the model writes little: a small edit instead of a whole file, a query instead of a table.

   </details>

2. **🔍 Diagnose: a 15-call support agent averages 35,000 input tokens per call. Caching is on, but `cache_read_input_tokens` is always 0.**

   <details><summary>Answer</summary>

   Something before the cache point changes on every call, or nothing is being saved. Compare the raw JSON of calls 1 and 2 from the first byte; the first difference is the culprit. Usual suspects: a timestamp or request ID in the system prompt, tools in a varying order, unstable JSON key order, a changed thinking or effort setting, or a cache point placed *on* the block that changes. Also check that calls are less than the cache lifetime apart. At 35,000 tokens the minimum length is not the problem, though it would be for a very short prompt.

   </details>

3. **Work out the KV cache for a 64K-token session on a model with 80 layers, 8 KV heads, head size 128 and 16-bit numbers. What does storing it in 8 bits change?**

   <details><summary>Answer</summary>

   Per token: 2 × 80 × 8 × 128 × 2 bytes = 327,680 bytes = 320 KiB. For 65,536 tokens: 65,536 × 320 KiB = 20 GiB, for one session. Eight-bit storage halves it to 10 GiB and halves the cache traffic during decode. Measure quality on your own tasks before relying on it.

   </details>

4. **How can a strict schema *increase* invented facts?**

   <details><summary>Answer</summary>

   Constrained decoding removes tokens that do not fit and spreads the probability over the rest. If a contract has no expiry date and the schema requires one, every honest answer is removed and some date becomes certain. Allow `null` or an explicit "not found" value, ask for a supporting quote before the value, and check in code that the quote occurs in the document.

   </details>

5. **Why does `decision` before `analysis` in a schema lower accuracy?**

   <details><summary>Answer</summary>

   The model writes left to right and each token can see only what came before. When it writes `decision`, the analysis does not exist yet. Afterwards the analysis is written to agree with it. Reversing the order gives the model room to work first. A model with a separate thinking phase is affected less.

   </details>

6. **🔍 Diagnose: on large refactoring tasks the agent sometimes crashes with `JSONDecodeError: Unterminated string`.**

   <details><summary>Answer</summary>

   The reply hit `max_tokens` in the middle of a long argument, often because thinking used most of the allowance. Check the stop reason before parsing. Raise the limit. Best of all, change the tool so that it takes a small replacement instead of a whole file.

   </details>

7. **What goes wrong if you remove thinking blocks between tool calls?**

   <details><summary>Answer</summary>

   The model loses its working notes and must rebuild its plan from raw results, which lowers quality on long tasks. Depending on the provider and model, the request may also be rejected. Send the assistant's message back exactly as you received it. On recent Claude models, also leave the system prompt, tools and earlier messages alone, because the blocks are tied to them.

   </details>

8. **When would you let the model write code instead of calling tools one by one?**

   <details><summary>Answer</summary>

   When the number of operations depends on the data and the model needs only the result: paging through an API, joining two tables, filtering 500 log lines to 3. It saves round trips and keeps intermediate data out of the context. You need a sandbox, limited network access and permission checks inside the functions the code can reach.

   </details>

9. **Why is it a mistake to put each tenant's document IDs into the schema as an `enum`?**

   <details><summary>Answer</summary>

   The provider compiles and caches each distinct schema. A different list per tenant means a new compilation each time and little reuse. If the schema is part of a tool definition, it also changes the start of the prompt and breaks prompt caching. Accept a plain string, validate it in your code, and return a helpful error result when it is wrong.

   </details>

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Keep tools and system text identical during a conversation. Put dates, user details and search results in later messages.
- [ ] **Hard rule:** Serialise tools and JSON keys in a fixed order.
- [ ] **Hard rule:** Check the stop reason before reading tool calls. Treat a cut-off reply as a failure, never as an instruction.
- [ ] **Hard rule:** Return the assistant's message unchanged, including thinking blocks and signatures.
- [ ] **Hard rule:** Answer every tool call in a message together, including the ones that failed.
- [ ] **Hard rule:** Never run model-written code inside your own process.
- [ ] **Hard rule:** Treat a schema as a guarantee of shape only, never of truth or permission.
- [ ] **Hard rule:** Set `max_tokens` high enough for thinking *and* the longest argument you expect.
- [ ] **Judgement call:** Order fields as evidence, reasoning, conclusion.
- [ ] **Judgement call:** Give every field that might be missing a legal "unknown" value.
- [ ] **Judgement call:** Keep schemas fixed and check changing lists in your own code.
- [ ] **Judgement call:** Run tools that change things one after another.
- [ ] **Judgement call:** Use a text patch or a replace tool for code, not whole files inside JSON.
- [ ] **Judgement call:** Chart cache hit rate and stop reasons per feature; both show problems before users do.

You can now explain what happens between a question and a tool call, estimate what a run costs, and recognise the common faults on the wire. The next question is one level up: should the model be choosing the steps at all?

---

**Previous:** [00 · Introduction ←](00-introduction.md) · **Index:** [README](README.md) · **Next:** [02 · Workflows vs. Autonomous Agents & Orchestration Patterns →](02-workflows-vs-agents-and-orchestration-patterns.md)
