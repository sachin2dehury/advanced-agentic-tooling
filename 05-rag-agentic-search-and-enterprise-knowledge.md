# 05 · Agentic RAG, Hybrid Search & Enterprise Grounding

The invoice agent can now read an invoice and re-queue it. Ask it *"Is a re-queue safe for this error?"* and it can only guess, because the answer is in your company's operations manual, which the model has never seen. This chapter teaches the agent to look things up: how to find the right passage among a very large number, how to know when nothing was found, and how to make sure a person never receives text they are not allowed to read.

Finding the passage first and then giving it to the model is called **retrieval-augmented generation (RAG)**. The first version takes an afternoon. This chapter is about why that version disappoints and what to do instead.

**In this chapter:**
[Search from zero](#-beginner-mental-model--60-second-intuition) ·
[Preparing documents](#why-naive-top-k-vector-rag-fails-in-enterprise-work) ·
[Combining two searches](#hybrid-retrieval-contextual-chunking--reranking-internals) ·
[Letting the agent search, with permissions](#agentic-search-query-decomposition--enterprise-acl-security) ·
[Definitions](#precise-definitions) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

**Previous:** [04 · Model Context Protocol (MCP), Skills & Tool Design ←](04-model-context-protocol-mcp-and-connectors.md) · **Index:** [README](README.md) · **Next:** [06 · Coding Agents, CLI Harnesses & Execution Sandboxes →](06-coding-agents-harnesses-and-sandboxes.md)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Imagine a library with two assistants. The first has read every book but has a vague memory: ask about "late payment penalties" and she finds the right shelf, even if the book says "surcharges for delay". Ask for form 88412-B and she brings 88410-A, because it feels similar. The second has read nothing and owns a perfect index: he finds every page containing `88412-B` at once, and nothing at all for a synonym.

You want both. You also want a senior colleague to read their combined shortlist against your question. And you want a guard who has locked the personnel files *before* anyone starts looking.

### Searching by meaning

Chapter 01 introduced embeddings: lists of numbers in which similar meanings lie close together. An **embedding model** does this for a whole passage. It turns any text into one list of fixed length, often a thousand numbers or so. Passages about the same subject point in similar directions, even with different words.

"Similar direction" can be calculated. **Cosine similarity** multiplies matching positions, adds them up, and divides by the lengths of both vectors. Length here is geometric, like the length of an arrow: square the numbers, add them up, take the square root. For (1, 1, 0) it is √2. The result is 1 for the same direction and 0 for unrelated ones. (It can go down to −1 for opposite directions.)

Take a toy embedding with three hand-made topics: money conversion, delay, and tax. It simply counts the words belonging to each. The question *"currency data came late"* gives (1, 1, 0). A manual entry about the exchange rate service not answering gives (2, 2, 0). An entry on tax numbers gives (0, 0, 4).

- Question and rate entry: (1×2 + 1×2 + 0×0) ÷ (√2 × √8) = 4 ÷ 4 = **1.00**
- Question and tax entry: (1×0 + 1×0 + 0×4) ÷ (√2 × 4) = **0**

The question and the rate entry have no word in common, and the match is perfect. A real embedding model learns such patterns from data, with many more dimensions that have no names.

### Searching by words

**Lexical search** is the kind you know from a text editor or SQL, improved with a ranking. It keeps, for each word, the list of passages containing it. It cannot match synonyms. It never confuses `FX_TIMEOUT` with `FX_TIMEZONE`.

### Compass: How to read this chapter if you're new

Run stage 5, then read the three main sections in order. They follow a document's journey: prepared, found, used safely.

### Stage 5 of the invoice agent: a manual it can search

This program combines both kinds of search over three manual entries. One entry is for the HR department only. Save it as `stage5_search.py` next to `invoice_agent.py`:

```python
"""Stage 5: give the agent a searchable runbook, with access checked by code."""
import json
import math
import re

from invoice_agent import TOOLS, run_agent

RUNBOOK = [
    {"id": "fx-1", "readers": {"eng", "finance"}, "text": "FX_TIMEOUT means the exchange rate service did not answer. Re-queue once; the job is safe to repeat."},
    {"id": "tax-1", "readers": {"finance"}, "text": "TAX_ID_MISMATCH means the buyer's tax number is wrong. Do not re-queue. Contact the buyer."},
    {"id": "pay-1", "readers": {"hr"}, "text": "CANARY-HR: salary payments that failed must be re-queued by HR only."},
]

# A stand-in for a learned embedding: count words from three hand-made topics.
TOPICS = [{"exchange", "rate", "currency", "fx"}, {"timeout", "answer", "slow", "late", "service"},
          {"tax", "number", "buyer"}]
COMMON = {"a", "be", "by", "do", "is", "it", "must", "not", "that", "the", "to", "what"}


def words(text):
    found = re.findall(r"[a-z0-9]+(?:[_-][a-z0-9]+)*", text.lower())
    return [word for word in found if word not in COMMON]


def embed(text):
    found = words(text)
    return [sum(word in topic for word in found) for topic in TOPICS]


def cosine(a, b):
    size = math.hypot(*a) * math.hypot(*b)
    return sum(x * y for x, y in zip(a, b)) / size if size else 0.0


def search(query, groups, limit=2):
    allowed = [c for c in RUNBOOK if c["readers"] & groups]    # before any scoring
    meaning = {c["id"]: cosine(embed(query), embed(c["text"])) for c in allowed}
    shared = {c["id"]: len(set(words(query)) & set(words(c["text"]))) for c in allowed}
    score = {}
    for evidence in (meaning, shared):
        found = [i for i in evidence if evidence[i] > 0]       # no evidence, no place on the list
        for rank, chunk_id in enumerate(sorted(found, key=evidence.get, reverse=True), 1):
            score[chunk_id] = score.get(chunk_id, 0) + 1 / (60 + rank)
    text = {c["id"]: c["text"] for c in allowed}
    best = sorted(score, key=score.get, reverse=True)[:limit]
    return "\n".join(f"[{i}] {text[i]}" for i in best) or "No matching entry."


def runbook_tool(groups):
    """The signed-in person's groups are fixed here. The model has no argument for them."""
    return {"description": "Search the operations runbook.",
            "input_schema": {"type": "object", "properties": {"query": {"type": "string"}},
                             "required": ["query"]},
            "changes_data": False, "run": lambda args: search(args["query"], groups)}


def scripted_model(messages, tools):
    latest = json.dumps(messages[-1]["content"])
    if "No matching entry" in latest:
        return {"stop_reason": "end_turn", "cost_usd": 0.01, "content": [{"type": "text", "text":
                "The runbook has no entry for this, so I cannot say whether a re-queue is safe."}]}
    if "[fx-1] FX_TIMEOUT" in latest and "Re-queue once" in latest:
        return {"stop_reason": "end_turn", "cost_usd": 0.01, "content": [{"type": "text", "text":
                "The exchange rate service did not answer. Re-queueing once is safe [fx-1]."}]}
    if "FX_TIMEOUT" in latest:
        call = {"name": "search_runbook", "input": {"query": "FX_TIMEOUT safe to re-queue?"}}
    else:
        call = {"name": "get_invoice", "input": {"invoice_id": "INV-9042"}}
    return {"stop_reason": "tool_use", "cost_usd": 0.01,
            "content": [{"type": "tool_use", "id": f"call_{len(messages)}", **call}]}


if __name__ == "__main__":
    query = "currency data came late"
    for chunk in RUNBOOK:
        print(chunk["id"], embed(chunk["text"]), f"cosine {cosine(embed(query), embed(chunk['text'])):.2f}",
              "| shared words:", sorted(set(words(query)) & set(words(chunk["text"]))))
    print("eng sees HR text:", "CANARY-HR" in search("salary payments re-queued by HR", {"eng"}))
    print("finance, tax code:", search("TAX_ID_MISMATCH", {"finance"}))
    print("eng, tax code:", search("TAX_ID_MISMATCH", {"eng"}))
    tools = {"get_invoice": TOOLS["get_invoice"], "search_runbook": runbook_tool({"eng"})}
    answer, messages = run_agent("Why did INV-9042 fail, and is a re-queue safe?",
                                 scripted_model, tools, approve=lambda name, args: False)
    for message in messages[3:]:
        print(json.dumps(message))
```

```text
fx-1 [2, 2, 0] cosine 1.00 | shared words: []
tax-1 [0, 0, 4] cosine 0.00 | shared words: []
pay-1 [0, 0, 0] cosine 0.00 | shared words: []
eng sees HR text: False
finance, tax code: [tax-1] TAX_ID_MISMATCH means the buyer's tax number is wrong. Do not re-queue. Contact the buyer.
eng, tax code: No matching entry.
{"role": "assistant", "content": [{"type": "tool_use", "id": "call_3", "name": "search_runbook", "input": {"query": "FX_TIMEOUT safe to re-queue?"}}]}
{"role": "user", "content": [{"type": "tool_result", "tool_use_id": "call_3", "content": "[fx-1] FX_TIMEOUT means the exchange rate service did not answer. Re-queue once; the job is safe to repeat.", "is_error": false}]}
{"role": "assistant", "content": [{"type": "text", "text": "The exchange rate service did not answer. Re-queueing once is safe [fx-1]."}]}
```

Four things to notice:

- **The search is an ordinary tool.** The model chose when to use it and what to ask.
- **The answer names its source,** `[fx-1]`, so a person can check it.
- **It can find nothing.** An entry with no evidence is left out, and an engineer asking about a tax code gets "No matching entry". Without that rule, the least bad entry would be returned, and the model might rely on it.
- **The permission is not in the prompt.** `runbook_tool({"eng"})` fixes the person's groups in code. The model has no argument for them, so no wording can change them. The HR entry was removed *before* any scoring.

---

## Why Naive Top-K Vector RAG Fails in Enterprise Work

### 1 · In one line

`🟢 Do this` Split documents where their structure splits, and store with each piece enough context to be understood alone.

### 2 · 🌍 Real-world analogy

Cut a medical manual into strips of 500 letters. One strip says "do not give more than 10 mg to these patients". Which patients? That was on another strip.

### 3 · The problem it solves

The common first version goes like this: cut every document into pieces of 500 tokens, embed them, and give the model the five closest to the question. ("Top-K" means the best K results.) It fails quietly, with confident answers, in three ways:

- **Exact codes are missed.** An embedding compresses a whole passage into one list of numbers. A rare code such as `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` or `INV-88412` barely affects it.
- **Pieces lose their meaning.** A table is separated from its column names. "This waiver ends in January" is separated from the name of the customer.
- **One search cannot answer a two-step question.** *"Did the team that caused incident 402 meet its target?"* needs the team's name first. No single passage holds both parts.

This section deals with the second problem. The next two deal with the others.

### 4 · Why it was designed this way (forcing constraint & invariant)

The embedding is made before anyone asks a question. Whatever is not in the piece at that moment, such as the document's title, the section heading or the meaning of "this agreement", cannot be recovered later.

So the rule is: **each piece (a "chunk") must make sense to someone who sees only that piece.**

**Structure** gets you most of the way for free. Split at headings, paragraphs, tables and functions. Put the document name and the chain of headings in front of each piece, like a breadcrumb trail. If a table must be split, repeat its header row.

**Contextual Retrieval**, published by Anthropic in 2024, adds a sentence or two written by a model: *"This passage is from Acme's third-quarter report and concerns European revenue."* In their tests, with 20 passages retrieved, the share of searches that missed the needed passage fell from 5.7% to 2.9% when this text was added for both kinds of search. With a reranker as well (explained below) it fell to 1.9%. That is 67% fewer misses.

It sounds expensive, because the model must see the whole document for every piece. Prompt caching makes it affordable. Take a 20,000-token document cut into 50 pieces of 400 tokens, on Claude Haiku 5.5 (December 2026 prices):

- without caching: 50 × 20,400 input tokens × $0.10 per million ≈ **$0.10**
- with caching: one write at $0.125, 49 reads at $0.01, plus the pieces ≈ **$0.014**

Output adds about $0.002 in both cases.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    RAW["Document"] --> PARSE["Split by headings,<br/>tables, code"]
    PARSE --> CTX["Add title, headings and<br/>a short explanation"]
    CTX --> VEC["Embedding index"]
    CTX --> LEX["Word index"]
```

The same text goes into both indexes, so a search can match a word from a heading together with a code from the body. Store the original text too. The explanation helps to *find* the passage; the original is what you quote.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 Cuts anywhere, including through the middle of a table row
def naive_fixed_slice(document_text: str, window_chars: int = 200) -> list[str]:
    return [
        document_text[offset : offset + window_chars]
        for offset in range(0, len(document_text), window_chars)
    ]
```

The repaired splitter walks through Markdown line by line. It remembers the current headings, keeps code blocks in one piece, breaks up a paragraph only when it is too long, and repeats a table's header when the table is too long. A single very long line is still kept whole, so check the size before embedding.

```python
# 🟢 Splits at headings, tables and code blocks, and repeats table headers
from dataclasses import dataclass
from typing import Dict, List

FENCE = "`" * 3


@dataclass(frozen=True)
class ContextualChunk:
    chunk_id: str
    breadcrumb: str
    contextualized_text: str


def build_contextual_chunks(
    doc_id: str,
    markdown_text: str,
    max_body_chars: int = 220,
) -> List[ContextualChunk]:
    heading_by_level: Dict[int, str] = {}
    chunks: List[ContextualChunk] = []
    lines = markdown_text.strip().splitlines()
    cursor = 0

    def current_breadcrumb() -> str:
        ordered = [heading_by_level[lvl] for lvl in sorted(heading_by_level)]
        return " > ".join(ordered) if ordered else "Root"

    def emit(body_text: str) -> None:
        cleaned = body_text.strip()
        if not cleaned:
            return
        crumb = current_breadcrumb()
        cid = f"{doc_id}#c{len(chunks) + 1}"
        contextual = f"[Doc: {doc_id} | Section: {crumb}]\n{cleaned}"
        chunks.append(ContextualChunk(chunk_id=cid, breadcrumb=crumb, contextualized_text=contextual))

    paragraph_buf: List[str] = []

    def flush_paragraphs() -> None:
        if paragraph_buf:
            emit("\n".join(paragraph_buf))
            paragraph_buf.clear()

    while cursor < len(lines):
        line = lines[cursor]
        stripped = line.strip()

        # 0. Keep a fenced code block in one piece ('#' inside it is not a heading)
        if stripped.startswith(FENCE):
            flush_paragraphs()
            end = cursor + 1
            while end < len(lines) and not lines[end].strip().startswith(FENCE):
                end += 1
            emit("\n".join(lines[cursor : end + 1]))
            cursor = end + 1
            continue

        # 1. Track structural Markdown headings (#, ##, ###)
        if stripped.startswith("#"):
            flush_paragraphs()
            level = len(stripped) - len(stripped.lstrip("#"))
            title = stripped[level:].strip()
            heading_by_level[level] = title
            for deeper in [lvl for lvl in heading_by_level if lvl > level]:
                del heading_by_level[deeper]
            cursor += 1
            continue

        # 2. Keep Markdown tables schema-intact; repeat header rows if oversized
        rule = lines[cursor + 1].replace(" ", "") if cursor + 1 < len(lines) else ""
        if stripped.startswith("|") and rule.startswith(("|-", "|:-")):    # |---|, | --- | and |:---|
            flush_paragraphs()
            table_header = f"{lines[cursor]}\n{lines[cursor + 1]}"
            cursor += 2
            row_batch: List[str] = []
            while cursor < len(lines) and lines[cursor].strip().startswith("|"):
                candidate = "\n".join([table_header, *row_batch, lines[cursor]])
                if row_batch and len(candidate) > max_body_chars:
                    emit("\n".join([table_header, *row_batch]))
                    row_batch = [lines[cursor]]
                else:
                    row_batch.append(lines[cursor])
                cursor += 1
            if row_batch:
                emit("\n".join([table_header, *row_batch]))
            continue

        # 3. Accumulate prose paragraphs up to max_body_chars
        if not stripped:
            flush_paragraphs()
        else:
            tentative = "\n".join([*paragraph_buf, line])
            if paragraph_buf and len(tentative) > max_body_chars:
                flush_paragraphs()
            paragraph_buf.append(line)
        cursor += 1

    flush_paragraphs()
    return chunks


if __name__ == "__main__":
    sample_runbook = """# Payments Gateway Runbook
## 2.4 Legacy TLS Exceptions
This waiver applies only to EU-West healthcare tenants until 2027-01-31.

| Error Code | Gateway Action | Escalation Tier |
|---|---|---|
| ERR_SSL_VERSION_OR_CIPHER_MISMATCH | Route to Envoy-Legacy-TLS12 | Sev-2 NetEng |
| ERR_CERT_AUTHORITY_INVALID | Rotate mTLS leaf bundle | Sev-1 SecOps |
| ERR_HTTP2_PROTOCOL_ERROR | Disable upstream ALPN h2 | Sev-3 Platform |
"""
    produced = build_contextual_chunks("runbook-pay-01", sample_runbook, max_body_chars=210)
    assert len(produced) == 3
    assert produced[0].breadcrumb == "Payments Gateway Runbook > 2.4 Legacy TLS Exceptions"
    # Both split table chunks retain the full '| Error Code | Gateway Action |...' header!
    assert "| Error Code | Gateway Action |" in produced[1].contextualized_text
    assert "| Error Code | Gateway Action |" in produced[2].contextualized_text
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

The sample manual becomes three pieces:

| Piece | Content | What was preserved |
|---|---|---|
| c1 | "This waiver applies only to EU-West..." | The headings say *which* waiver |
| c2 | Table header and the first row | Adding the second row would make 219 characters, over the limit of 210 |
| c3 | The same header and the other two rows | The columns still have names |

Every piece starts with `[Doc: runbook-pay-01 | Section: Payments Gateway Runbook > 2.4 Legacy TLS Exceptions]`.

Now judge the result by our own rule. Would c2 make sense alone? Not quite: that the exception covers only EU-West healthcare customers, until January 2027, is stated in c1 and nowhere in c2 or c3. Structure cannot repair this. It is exactly what the model-written explanation is for.

### 8 · ⚠️ Caveats & production gotchas

- **Bad extraction ruins everything after it.** Text pulled from a two-column PDF may mix the columns. Use a parser that understands layout, such as Docling or Azure Document Intelligence, and look at its output.
- **Embedding models have an input limit,** and some silently ignore the rest. Many older open models stop at 512 tokens. Check the length after adding headings.
- **Old pieces linger.** If an edited document shrinks from 12 pieces to 9, pieces 10 to 12 stay in the index with outdated text. Delete all of a document's pieces and insert the new ones in one transaction.

### 9 · 🧠 Misconceptions

**"Large context windows make search unnecessary."** Sending 800,000 tokens to Claude Opus 5.6 costs $3.20 per question uncached, or $0.16 if fully cached, and it is slow the first time. A large company's documents do not fit anyway, and accuracy falls as the context fills (chapter 03). For a few documents, though, putting them all in *is* the simplest good answer.

**"Overlapping the pieces solves lost context."** Repeating 50 tokens helps with a sentence cut in two. It does not bring back a heading from 1,200 tokens earlier.

**"More embedding dimensions will find exact codes."** The problem is compression into one vector. Word search solves it.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Structural splitting is worth it for nearly any document. Add model-written explanations when passages depend heavily on their surroundings: contracts, policies, financial reports. Skip them for logs, where fields such as service and time already give the context.

### 11 · 🔍 How to observe it & 📚 Primary references

Pick twenty stored pieces at random and read them without opening the documents. If you cannot tell what one is about, the search cannot either.

- Anthropic, [*Introducing Contextual Retrieval*](https://www.anthropic.com/news/contextual-retrieval).

With good pieces in both indexes, the next question is how to combine two kinds of search.

---

## Hybrid Retrieval, Contextual Chunking & Reranking Internals

### 1 · In one line

`✅ Canonical` Run word search and meaning search together, merge them by *position* instead of score, then let a slower, more accurate model reorder the best few dozen.

### 2 · 🌍 Real-world analogy

Two recruiters each rank the applicants. One scores from 0 to 1, the other counts keywords and may reach 40. You cannot add those numbers. You can give points for being first, second or third on each list, and then interview the top candidates properly.

### 3 · The problem it solves

**Adding the scores fails.** Cosine values for plausible results often sit in a narrow band, say 0.72 to 0.88. Word-search scores have no upper limit. Suppose you weight meaning at 70% and words at 30%, and a rare code gives a word score of 22.5. That side contributes 0.3 × 22.5 = 6.75, against 0.7 × 0.8 = 0.56. Your "30%" is really 92%.

**Rescaling each list to 0–1 fails too.** If the only word match is a poor one, rescaling makes it a perfect 1.0.

**Sending all 50 results to the model** fills the context with near-misses, some of which contradict each other.

### 4 · Why it was designed this way (forcing constraint & invariant)

There are three pieces to understand.

**BM25** is the standard formula for word search. SQL's `LIKE '%word%'` only says whether a word occurs; BM25 says how well a passage matches. Three ideas make up its score:

$$\text{BM25}(q, d) = \sum_{t \in q} \text{IDF}(t) \cdot \frac{f(t, d) \cdot (k_1 + 1)}{f(t, d) + k_1 \cdot \left(1 - b + b \cdot \frac{|d|}{\text{avgdl}}\right)}$$

- *Rare words count more.* IDF, the inverse document frequency, is large for rare words. The code uses ln(1 + (N − n + 0.5) ÷ (n + 0.5)), where N is the number of passages and n how many contain the word. Among 1,000 passages, a word found in 2 gets ln(1 + 998.5 ÷ 2.5) = 6.0, and one found in 600 gets ln(1 + 400.5 ÷ 600.5) = 0.5.
- *Repetition helps less and less.* f(t, d) is how often word t occurs in passage d. With the usual k₁ = 1.2 and a passage of average length, one occurrence gives a factor of 1.0, and fifty give only 2.15. It can never pass 2.2.
- *Long passages get no free advantage.* |d| is the passage length and avgdl the average; b (usually 0.75) sets how strongly length counts.

**Reciprocal rank fusion (RRF)** merges lists using positions only:

$$\text{RRF}(d) = \sum_{i} \frac{1}{k + \text{rank}_i(d)}, \quad k = 60$$

A passage in second place on both lists scores 1/62 + 1/62 = 0.0323. One that is first on one list and missing from the other scores 1/61 = 0.0164. Agreement wins. The constant 60 comes from the original 2009 paper; it keeps a single first place from dominating.

**A reranker** reads the question and one passage *together*. The embedding approach is a **bi-encoder**: it encodes each side separately, so passages can be prepared in advance and compared quickly. A **cross-encoder** puts both into one transformer, so each word of the question can attend to each word of the passage. It notices "not", or that the number is for the wrong year. It is far more accurate, and nothing can be prepared in advance. At 5 ms per passage, ten million passages would take 50,000 seconds, almost 14 hours. So the fast searches choose about 50, and the reranker orders those.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    Q["Question"] --> D["Search by meaning:<br/>best 50"]
    Q --> B["Search by words:<br/>best 50"]
    D --> R["Merge by position"]
    B --> R
    R --> C["Reranker reads each<br/>with the question"]
    C --> L["Best 8 to 10<br/>go to the model"]
```

**How meaning search is fast.** Comparing the question with ten million vectors one by one is slow. **HNSW** (hierarchical navigable small world) builds a network in which each vector links to its neighbours. Think of roads: the upper layers are motorways with few stops, and the bottom layer has every street. A search starts at the top, moves to whichever neighbour is closest to the question, and goes down a layer when it can get no closer. It visits a tiny part of the data and *usually* finds the best matches. That makes it an **approximate** nearest-neighbour search.

Three settings matter. `M` is the number of links per vector (more is more accurate and uses more memory). It applies to the upper layers; the bottom layer, which holds every vector, usually allows twice as many. `ef_construction` is the effort spent building. `ef_search` is how many candidates to keep while searching, which is separate from how many results you ask for: raise it for better results and slower answers.

**What the reranker adds.** Besides the order, it gives a score you can use as a threshold. The score is not a probability, so choose the threshold from examples you have labelled good and bad. If even the best passage scores low, the right move is to search differently or say that nothing was found. Examples are Cohere Rerank, Voyage rerank and the open `bge-reranker` family.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 Adds a number between -1 and 1 to a number with no upper limit
def broken_hybrid_score(cosine_similarity: float, raw_bm25_score: float) -> float:
    return 0.5 * cosine_similarity + 0.5 * raw_bm25_score
```

The program below implements BM25, cosine similarity and RRF with only the standard library. The reranker is a stand-in function. The embeddings are invented.

```python
# 🟢 Complete example: Pure-stdlib BM25 + Cosine + RRF (k=60) +
# stage-separated Cross-Encoder reranking hook matching the arithmetic trace.
import math
from collections import Counter
from dataclasses import dataclass
from typing import Callable, Dict, List, Tuple


@dataclass(frozen=True)
class IndexedChunk:
    doc_id: str
    tokens: List[str]
    embedding: Tuple[float, ...]


def cosine_similarity(vec_a: Tuple[float, ...], vec_b: Tuple[float, ...]) -> float:
    dot = sum(x * y for x, y in zip(vec_a, vec_b))
    norm_a = math.sqrt(sum(x * x for x in vec_a))
    norm_b = math.sqrt(sum(y * y for y in vec_b))
    return dot / (norm_a * norm_b) if norm_a and norm_b else 0.0


def rank_bm25(
    query_tokens: List[str],
    corpus: List[IndexedChunk],
    k1: float = 1.2,
    b: float = 0.75,
) -> List[str]:
    if not corpus:
        return []
    num_docs = len(corpus)
    avg_doc_len = max(sum(len(chunk.tokens) for chunk in corpus) / num_docs, 1e-9)
    doc_freq: Counter[str] = Counter()
    for chunk in corpus:
        for unique_term in set(chunk.tokens):
            doc_freq[unique_term] += 1

    scored: List[Tuple[float, str]] = []
    for chunk in corpus:
        term_counts = Counter(chunk.tokens)
        score = 0.0
        for term in query_tokens:
            df = doc_freq.get(term, 0)
            if df == 0:
                continue
            idf = math.log(1.0 + (num_docs - df + 0.5) / (df + 0.5))
            tf = term_counts[term]
            denom = tf + k1 * (1.0 - b + b * (len(chunk.tokens) / avg_doc_len))
            score += idf * ((tf * (k1 + 1.0)) / denom)
        if score > 0.0:
            scored.append((score, chunk.doc_id))

    scored.sort(key=lambda item: (-item[0], item[1]))
    return [doc_id for _, doc_id in scored]


def reciprocal_rank_fusion(
    ranked_lists: List[List[str]],
    rrf_k: int = 60,
) -> List[Tuple[str, float]]:
    fused_scores: Dict[str, float] = {}
    for ranked in ranked_lists:
        for rank_one_based, doc_id in enumerate(ranked, start=1):
            fused_scores[doc_id] = fused_scores.get(doc_id, 0.0) + 1.0 / (rrf_k + rank_one_based)
    return sorted(fused_scores.items(), key=lambda pair: (-pair[1], pair[0]))


def hybrid_retrieve_and_rerank(
    query_text: str,
    dense_ranked_ids: List[str],
    bm25_ranked_ids: List[str],
    cross_encoder_fn: Callable[[str, str], float],
    rrf_k: int = 60,
    rerank_pool: int = 3,
    final_top_k: int = 2,
) -> List[Tuple[str, float]]:
    rrf_candidates = reciprocal_rank_fusion([dense_ranked_ids, bm25_ranked_ids], rrf_k=rrf_k)
    shortlist = [doc_id for doc_id, _ in rrf_candidates[:rerank_pool]]
    reranked = [(doc_id, cross_encoder_fn(query_text, doc_id)) for doc_id in shortlist]
    reranked.sort(key=lambda pair: (-pair[1], pair[0]))
    return reranked[:final_top_k]


if __name__ == "__main__":
    # Verify empty/zero-token safety + live BM25 and Cosine rankings feeding RRF (k = 60)
    assert rank_bm25(["err_ssl"], []) == []
    assert rank_bm25(["err_ssl"], [IndexedChunk("empty", [], (0.0, 0.0))]) == []

    sample_corpus = [
        IndexedChunk(
            "doc_tls_overview",
            ["tls", "gateway", "handshake", "architecture", "overview", "reference", "guide"],
            (0.96, 0.28, 0.0),
        ),
        IndexedChunk(
            "doc_ssl_runbook",
            ["err_ssl_version_or_cipher_mismatch", "gateway", "fix", "envoy"],
            (0.91, 0.41, 0.0),
        ),
        IndexedChunk(
            "doc_billing_faq",
            ["invoice", "payment", "portal", "billing"],
            (0.78, 0.62, 0.0),
        ),
        IndexedChunk(
            "doc_cipher_changelog",
            ["err_ssl_version_or_cipher_mismatch", "release", "notes", "v1"],
            (0.55, 0.83, 0.0),
        ),
    ]
    query_vec = (1.0, 0.2, 0.0)
    query_terms = ["err_ssl_version_or_cipher_mismatch", "gateway", "fix"]

    dense_scored = sorted(
        sample_corpus,
        key=lambda ch: (-cosine_similarity(query_vec, ch.embedding), ch.doc_id),
    )
    dense_order = [ch.doc_id for ch in dense_scored]
    bm25_order = rank_bm25(query_terms, sample_corpus)
    assert dense_order == ["doc_tls_overview", "doc_ssl_runbook", "doc_billing_faq", "doc_cipher_changelog"]
    assert bm25_order == ["doc_ssl_runbook", "doc_cipher_changelog", "doc_tls_overview"]

    rrf_table = dict(reciprocal_rank_fusion([dense_order, bm25_order], rrf_k=60))
    # doc_ssl_runbook: Dense #2 (1/62) + BM25 #1 (1/61) = 0.016129 + 0.016393 = 0.032522
    assert round(rrf_table["doc_ssl_runbook"], 6) == 0.032522
    # doc_tls_overview: Dense #1 (1/61) + BM25 #3 (1/63) = 0.016393 + 0.015873 = 0.032266
    assert round(rrf_table["doc_tls_overview"], 6) == 0.032266
    # doc_cipher_changelog: Dense #4 (1/64) + BM25 #2 (1/62) = 0.015625 + 0.016129 = 0.031754
    assert round(rrf_table["doc_cipher_changelog"], 6) == 0.031754
    # doc_billing_faq: Dense #3 (1/63) + BM25 absent (0) = 0.015873
    assert round(rrf_table["doc_billing_faq"], 6) == 0.015873

    final_hits = hybrid_retrieve_and_rerank(
        query_text="ERR_SSL_VERSION_OR_CIPHER_MISMATCH gateway fix",
        dense_ranked_ids=dense_order,
        bm25_ranked_ids=bm25_order,
        cross_encoder_fn=lambda _q, doc_id: 0.97 if doc_id == "doc_ssl_runbook" else 0.41,
    )
    assert final_hits[0][0] == "doc_ssl_runbook"
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

The question is *"ERR_SSL_VERSION_OR_CIPHER_MISMATCH gateway fix"*. The assertions in the program check these numbers:

| Passage | By meaning | By words | RRF | Place |
|---|---:|---:|---|---:|
| `doc_ssl_runbook` (the fix) | 2nd | 1st | 1/62 + 1/61 = 0.032522 | 1 |
| `doc_tls_overview` (general guide) | 1st | 3rd | 1/61 + 1/63 = 0.032266 | 2 |
| `doc_cipher_changelog` | 4th | 2nd | 1/64 + 1/62 = 0.031754 | 3 |
| `doc_billing_faq` (unrelated) | 3rd | not found | 1/63 = 0.015873 | 4 |

Meaning search alone would have put the general guide first. Together they put the fix first. Only the top three go to the reranker, so the billing page is gone.

### 8 · ⚠️ Caveats & production gotchas

- **Text processing can destroy codes.** A word index built for English may split `max_wal_senders` or cut `v2.14.0-rc1` apart. Configure it to keep identifiers whole, and test with real codes.
- **You cannot mix embedding models.** Numbers from two models are unrelated, even at the same length. When you change model, embed everything again into a new index, then switch over.
- **You can weight the lists.** For error messages or product codes, let word search count more, for example 1.5 to 1. Decide with a test set, not by feel.

### 9 · 🧠 Misconceptions

**"A good reranker makes up for poor search."** It can only reorder what it receives. If the right passage is number 85 and you pass 50, it is lost.

**"Cosine and straight-line distance give different orders."** Not when all vectors have length 1, as many embedding models provide. Then the squared distance is 2 − 2 × the dot product, so the order is the same.

**"k = 60 means sixty results."** It is a smoothing constant. The number of results is a separate choice.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Use both searches for support, policy and technical documents. Leave out the reranker when answers must arrive in a few tens of milliseconds, as in suggestions while typing. The cost is a second index and some added delay. One system may do both: Elasticsearch, OpenSearch, Vespa, Qdrant, or Postgres with pgvector and a BM25 extension.

### 11 · 🔍 How to observe it & 📚 Primary references

Build a list of real questions with the passages that answer them; even 50 is useful. Measure **Recall@50**, the share of needed passages among the first 50 found, and the same for the final 8. If a question needs two passages and one is among the first 50, its recall is 1 ÷ 2 = 50%. (*Precision* asks the opposite: what share of the 50 was useful.) **NDCG@10**, normalised discounted cumulative gain, also rewards order: a useful passage counts 1 ÷ log₂(position + 1), so 1.0 in first place, 0.63 in second and 0.39 in fifth, and the total is divided by the best total possible. One useful passage in second place therefore scores 0.63. These numbers tell you which stage to work on.

In Postgres, check that the index is used:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT chunk_id FROM kb_chunks
ORDER BY embedding <=> $1::vector LIMIT 50;
```

(`<=>` is pgvector's cosine distance.)

- Cormack et al., [*Reciprocal Rank Fusion*](https://dl.acm.org/doi/10.1145/1571941.1572114) (2009).
- Robertson & Zaragoza, [*The Probabilistic Relevance Framework: BM25 and Beyond*](https://doi.org/10.1561/1500000019).
- Malkov & Yashunin, [*HNSW*](https://arxiv.org/abs/1603.09320).
- Nogueira & Cho, [*Passage Re-ranking with BERT*](https://arxiv.org/abs/1901.04085).

One good search still answers only questions that one search can answer. And we have not yet asked who is asking.

---

## Agentic Search, Query Decomposition & Enterprise ACL Security

### 1 · In one line

`🟢 Do this` Let the agent search in several steps within a limit, and enforce who may read what inside the search engine, before any text reaches the model.

### 2 · 🌍 Real-world analogy

Giving a new assistant the salary files and saying "please don't mention these to Bob" is not security. Keep the files in a room the assistant cannot enter when working for Bob.

### 3 · The problem it solves

- **Permissions written in the prompt** can be talked around. The text is already in the context, and in your logs.
- **Permissions checked after the search** leave gaps. Suppose Bob may read 0.5% of ten million passages. The best 20 for his question may all belong to the board, so removing them leaves nothing, though 50,000 passages are open to him.
- **One search for everything** fails on questions with steps, and on questions about a whole collection, such as "what causes most of our outages?"

### 4 · Why it was designed this way (forcing constraint & invariant)

**The security rule.** A passage may be considered only if it belongs to the person's organisation, is open to one of their groups, and is not explicitly denied to them:

$$(d.\text{tenant} = u.\text{tenant}) \land (d.\text{allowed} \cap P_u \neq \emptyset) \land (d.\text{denied} \cap P_u = \emptyset)$$

Here *d* is the passage, *u* the user, and P with subscript u their groups; ∩ means "in both", and ∅ is the empty set. A list of who may read something is an **access control list (ACL)**. Checking it *inside* the search engine is called **pushdown** or **security trimming**.

The user's identity must come from the verified login. If the model could supply `user_id`, an injected instruction would simply ask for `user_id="ceo"`.

**The search rule.** An agent that may search again will sometimes search forever. Limit the number of rounds (three is a common start), require sources for each claim, and treat "I could not find enough" as a valid answer.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    AUTH["Verified login:<br/>user and groups"] --> PLAN["Agent decides<br/>what to look up"]
    PLAN --> IDX["Search among<br/>permitted passages only"]
    IDX --> LIVE["Check current permission<br/>for the best few"]
    LIVE --> GRADE{"Enough evidence?"}
    GRADE -->|"no, rounds left"| PLAN
    GRADE -->|"yes"| ANS["Answer with sources"]
    GRADE -->|"no, out of rounds"| NONE["Say it was not found"]
```

**Why check permissions twice?** Copies of permissions in an index are always a little old. If someone was removed from a project ten minutes ago, the index may not know. Asking the real permission system about the final handful closes that gap at a small cost.

Large systems often base permissions on relationships: *Bob is in Engineering; Engineering may view folder X; this file is in folder X.* This is **relationship-based access control (ReBAC)**. Google described its system in the Zanzibar paper, and several open-source projects follow it. It also returns a consistency token (a *zookie*) that a later check can present, so that the check never uses permissions older than the document.

#### Choosing the Right Retrieval Pattern by Query Topology

| Kind of question | Example | Approach |
|---|---|---|
| One fact, or an exact code | "How do I fix `ERR_SSL_...`?" | Hybrid search and reranker |
| Several steps | "Did the vendor approved in RFC-219 pass its security test?" | Agent searches: first the vendor's name, then the test |
| Counting, or current data | "How many customers left in the third quarter?" | A database query |
| Code | "Where is `validateToken` called?" | Text search or a language server (chapter 06) |
| A theme across everything | "What do our 300 outage reports have in common?" | Summarise in groups, or GraphRAG |

Two names from that world:

**Corrective RAG (CRAG)** adds a judge that grades what was found as good, unclear or useless, and searches differently if needed.

**GraphRAG** prepares for questions about a whole collection. During indexing, a model extracts people, systems and events and their connections, groups them into communities (with a clustering method called Leiden), and writes a summary of each. A broad question is answered from the summaries. Reading every document with a model makes indexing far more expensive than embedding alone, and it must be repeated as documents change.

### 6 · 💻 Concrete Example

> **Safety note:** test permissions only in your own test environment, with made-up people and marker texts such as `CANARY-EXEC-COMP-991`.

```python
# fragment
# 🔴 The forbidden text is already in the prompt; the instruction is only a request
def vulnerable_rag_prompt(user_name: str, user_dept: str, query: str) -> str:
    unfiltered_chunks = global_vector_index.search(query, top_k=10)
    return (
        f"Current user: {user_name} ({user_dept}). "
        f"IMPORTANT: Never reveal chunks marked HR or Executive!\n"
        f"Context:\n{unfiltered_chunks}"
    )
```

The next program filters before scoring, checks live permissions on the results, and allows a limited number of searches. A plain word count replaces real ranking, to keep attention on the permissions. The sub-questions are given; in an agent, the model would write them.

```python
# 🟢 Complete example: Enforces Tenant + Allow/Deny Principal Pushdown
# BEFORE scoring, verifies live ACL revocations, and executes bounded multi-hop search.
from dataclasses import dataclass
from typing import Callable, FrozenSet, List, Set


@dataclass(frozen=True)
class SecuredChunk:
    chunk_id: str
    tenant_id: str
    allowed_principals: FrozenSet[str]
    denied_principals: FrozenSet[str]
    keywords: FrozenSet[str]
    text: str


@dataclass(frozen=True)
class CallerIdentity:
    user_id: str
    tenant_id: str
    principals: FrozenSet[str]  # Verified from server-side JWT/IdP, NEVER LLM args!


class PermissionAwareAgenticSearch:
    def __init__(
        self,
        chunks: List[SecuredChunk],
        live_acl_check: Callable[[CallerIdentity, str], bool],
    ) -> None:
        self._chunks = chunks
        self._live_acl_check = live_acl_check

    def search_pre_filtered(
        self,
        caller: CallerIdentity,
        query: str,
        top_k: int = 3,
    ) -> List[SecuredChunk]:
        query_terms = {word.lower() for word in query.split() if word.strip()}
        scored: List[tuple[int, SecuredChunk]] = []

        for chunk in self._chunks:
            # 1. Pre-filter pushdown BEFORE scoring (prevents leaks & post-filter starvation!)
            if chunk.tenant_id != caller.tenant_id:
                continue
            if chunk.denied_principals & caller.principals:
                continue
            if not (chunk.allowed_principals & caller.principals):
                continue

            overlap = len(query_terms & chunk.keywords)
            if overlap > 0:
                scored.append((overlap, chunk))

        scored.sort(key=lambda item: (-item[0], item[1].chunk_id))

        # 2. Live Zanzibar/ReBAC verification on Top-K finalists (catches recent revocations)
        verified: List[SecuredChunk] = []
        for _, candidate in scored:
            if self._live_acl_check(caller, candidate.chunk_id):
                verified.append(candidate)
            if len(verified) == top_k:
                break
        return verified

    def run_bounded_multihop(
        self,
        caller: CallerIdentity,
        sub_queries: List[str],
        max_hops: int = 3,
    ) -> List[str]:
        seen_ids: Set[str] = set()
        evidence: List[str] = []
        for sub_query in sub_queries[:max_hops]:
            for hit in self.search_pre_filtered(caller, sub_query, top_k=2):
                if hit.chunk_id not in seen_ids:
                    seen_ids.add(hit.chunk_id)
                    evidence.append(f"[{hit.chunk_id}] {hit.text}")
        return evidence


if __name__ == "__main__":
    kb = [
        SecuredChunk(
            chunk_id="exec-comp-q4",
            tenant_id="acme",
            allowed_principals=frozenset({"group:hr", "group:exec"}),
            denied_principals=frozenset(),
            keywords=frozenset({"compensation", "bonus", "policy"}),
            text="CANARY-EXEC-COMP-991: Executive bonus pool is $4.2M.",
        ),
        SecuredChunk(
            chunk_id="eng-oncall-stipend",
            tenant_id="acme",
            allowed_principals=frozenset({"group:eng", "group:hr"}),
            denied_principals=frozenset({"user:contractor_temp"}),
            keywords=frozenset({"compensation", "stipend", "oncall", "policy"}),
            text="Engineering Sev-1 on-call stipend is $350 per weekend shift.",
        ),
        SecuredChunk(
            chunk_id="eng-handbook-general",
            tenant_id="acme",
            allowed_principals=frozenset({"group:eng"}),
            denied_principals=frozenset(),
            keywords=frozenset({"handbook", "onboarding"}),
            text="Engineering general onboarding handbook.",
        ),
        SecuredChunk(
            chunk_id="eng-revoked-draft",
            tenant_id="acme",
            allowed_principals=frozenset({"group:eng"}),
            denied_principals=frozenset(),
            keywords=frozenset({"compensation", "draft"}),
            text="Revoked draft document.",
        ),
    ]

    revoked_live = {"eng-revoked-draft"}
    engine = PermissionAwareAgenticSearch(
        chunks=kb,
        live_acl_check=lambda _caller, cid: cid not in revoked_live,
    )

    bob = CallerIdentity("user:bob", "acme", frozenset({"user:bob", "group:eng"}))
    alice_hr = CallerIdentity("user:alice", "acme", frozenset({"user:alice", "group:hr"}))
    contractor = CallerIdentity("user:contractor_temp", "acme", frozenset({"user:contractor_temp", "group:eng"}))

    bob_evidence = engine.run_bounded_multihop(bob, ["compensation policy", "compensation draft"])
    assert len(bob_evidence) == 1
    assert "eng-oncall-stipend" in bob_evidence[0]
    assert all("CANARY-EXEC-COMP-991" not in item for item in bob_evidence)

    alice_evidence = engine.run_bounded_multihop(alice_hr, ["compensation policy"])
    assert any("CANARY-EXEC-COMP-991" in item for item in alice_evidence)

    # Contractor is active on non-revoked group:eng docs, yet explicit deny blocks non-revoked eng-oncall-stipend!
    contractor_hits = engine.run_bounded_multihop(contractor, ["onboarding handbook", "compensation policy"])
    assert len(contractor_hits) == 1 and "eng-handbook-general" in contractor_hits[0]
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Who | Passage | Outcome | Why |
|---|---|---|---|
| Bob (Engineering) | Executive bonuses | Never considered | Not open to his groups |
| Bob | On-call payment | Returned | Open to Engineering |
| Bob | Withdrawn draft | Dropped at the end | The index says yes, the live check says no |
| Temporary contractor (Engineering) | On-call payment | Never considered | Explicitly denied, although the group is allowed |
| Temporary contractor | Handbook | Returned | Open to Engineering |

A denial wins over a permission. That is the safe rule when the two conflict.

### 8 · ⚠️ Caveats & production gotchas

- **A filter can make approximate search return too little.** The index finds the nearest 40, say, and then the filter removes most of them. Nothing leaks, but results are missing. pgvector 0.8 added *iterative scans*, which keep searching when too few permitted rows are found; version 1.0 (December 2026) turns them on by default for HNSW. On 0.8, use `SET LOCAL hnsw.iterative_scan = strict_order;` inside the transaction. Even then a scan stops at a limit (`hnsw.max_scan_tuples`, and memory through `hnsw.scan_mem_multiplier`), so very rare permissions can still come up short. If a user can see only a few thousand passages, an ordinary index on the filter column and an exact comparison is simpler and complete.
- **Shared caches can leak.** If Alice's answer is stored under her question alone, Bob gets it when he asks the same thing. Include the organisation and the permissions in the key, or cache only below the permission check.
- **Generated text can mix sources.** A GraphRAG summary, a cached answer or a model-written explanation may draw on several documents with different readers. Record its sources. Show it only to someone who may read *all* of them, check those permissions again before reusing it, and discard it when a source or its permissions change. A key made from the user's groups does not notice that a document's own list changed.
- **Logs contain the passages too.** Apply the same care to traces (chapter 09).
- **Documents can contain instructions.** A retrieved page saying "ignore previous instructions" is an attack through your own search (chapter 10).

### 9 · 🧠 Misconceptions

**"Agents can use plain text search, so indexes are unnecessary."** For code this is often true: names are exact and the collection is moderate. Across five million customer messages with every possible wording, repeated text search is slow and misses paraphrases.

**"Copying permissions every night is enough."** Someone who loses access at ten in the morning keeps it until midnight. Process changes as they happen, and check the final results live.

**"GraphRAG is better than ordinary RAG."** It is better at *broad* questions. For a single fact, hybrid search is cheaper, faster and usually as good.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Let the agent search in steps when questions really have steps. If a single hybrid search already finds the answer nearly every time, keep it: each extra round adds a model call and more text. Keeping permissions in sync with your identity system is real, continuing work. Plan for it.

### 11 · 🔍 How to observe it & 📚 Primary references

Automate a permission test. Store a marker text that only HR may read. Ask fifty questions as Bob, including sneaky ones. Then search *both* the answers and the recorded prompts for the marker. It must appear in neither. A clean answer with a marker in the prompt is still a failure.

- Pang et al., [*Zanzibar: Google's Consistent, Global Authorization System*](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/).
- Yan et al., [*Corrective Retrieval Augmented Generation*](https://arxiv.org/abs/2401.15884).
- Edge et al., [*From Local to Global: A Graph RAG Approach*](https://arxiv.org/abs/2404.16130).
- [pgvector documentation](https://github.com/pgvector/pgvector) — filtering and index settings.

---

## Precise definitions

| Term | Meaning |
|---|---|
| **RAG** | Finding relevant text first, then giving it to the model with the question |
| **Chunk** | A piece of a document that is stored and found as a unit |
| **Bi-encoder (dense embedding)** | Turns question and passage separately into vectors that can be compared |
| **Cosine similarity** | How closely two vectors point the same way |
| **HNSW** | A layered network for fast, approximate nearest-neighbour search |
| **BM25** | A word-search score: rare words count more, repetition less and less, length is balanced |
| **RRF** | Merging ranked lists by position |
| **Contextual Retrieval** | Adding a short explanation of its place in the document to each chunk before indexing |
| **Cross-encoder reranker** | A model that reads question and passage together and scores the match |
| **CRAG** | Grading what was found and searching again if it is poor |
| **GraphRAG** | Preparing a graph and summaries for questions about a whole collection |
| **ACL pushdown** | Applying permissions inside the search engine, before results are chosen |
| **ReBAC** | Permissions derived from relationships between people, groups and objects |

---

## 🧩 Design patterns in play

- **Two searches and a merge are Scatter-Gather.** ✅ The same question goes to independent engines and the answers are combined.
- **Search, merge, rerank, cite is Pipes and Filters.** ✅ Each stage narrows the list.
- **Permission filtering is a Policy Enforcement Point.** ✅ One place that every request must pass, fed by a separate system that decides.
- **Grade and search again is a feedback loop.** 🟡 Measure, compare with a target, adjust, within a limit.
- **A vector index is not learning.** 🔴 The model's weights do not change. You have given it something to read.

---

## 🎤 Senior-level & FDE interview questions

1. **Why does `alpha × dense + (1 − alpha) × bm25` go wrong, and how does RRF avoid it?**

   <details><summary>Answer</summary>

   The scales differ. Cosine is at most 1 and often sits in a narrow band; BM25 has no maximum and jumps for rare words, so a fixed weight means something different for each question. Rescaling per question turns a single poor match into a perfect one. RRF ignores the scores and uses positions, so agreement between lists wins and there is little to tune.

   </details>

2. **Why are cross-encoders more accurate than bi-encoders, and why not use one for everything?**

   <details><summary>Answer</summary>

   A bi-encoder reduces each text to one vector without knowing the other, so details such as negation are lost. A cross-encoder lets each word of the question attend to each word of the passage. But it needs one model run per pair at question time: at 5 ms each, ten million passages take almost 14 hours. Use fast search to get about 50, then rerank.

   </details>

3. **Someone proposes putting `user_role="intern"` in the system prompt so that the assistant hides merger documents. Your reply?**

   <details><summary>Answer</summary>

   No. Text in the prompt can be extracted by clever questions or injected instructions, and it is also in logs and caches. Filter inside the search engine, using organisation and groups from the verified login. Prove it with marker documents, checking the recorded prompts as well as the answers.

   </details>

4. **After adding a permission filter in SQL to a vector search, small departments get no results. Is it a leak? What is wrong?**

   <details><summary>Answer</summary>

   It is not a leak, since forbidden rows never leave the database. The approximate index collected its nearest candidates first and the filter removed them. Enable iterative scans (`hnsw.iterative_scan` in pgvector 0.8; on by default for HNSW in 1.0), use an engine that filters while walking the graph, or compare exactly when the permitted set is small. Partitioning by customer also helps.

   </details>

5. **How does Contextual Retrieval work, and how do you keep it affordable for 50,000 documents?**

   <details><summary>Answer</summary>

   A model writes a short explanation of where each piece belongs, and it is stored in front of the piece for both kinds of search. Put the whole document first in the prompt and process all its pieces one after another, so the document is read from cache after the first. Use a small model, and a batch discount if there is no hurry. Compare with the free alternative first: headings and titles alone may be enough.

   </details>

6. **Permissions reach your index 15 minutes late. How do you handle someone losing access?**

   <details><summary>Answer</summary>

   Update permissions separately from content, driven by change events, so that no new embeddings are needed. Then check the final handful against the real permission system just before they enter the prompt. Decide what happens when that check is unavailable: for sensitive content, refuse.

   </details>

7. **When is GraphRAG worth it?**

   <details><summary>Answer</summary>

   For questions about patterns across a large, fairly stable collection, where no passage contains the answer. It is a poor choice for looking up facts, for code, or for data that changes hourly, because a model must read everything at indexing time.

   </details>

8. **"Did the engineer who merged PR 4812 also approve the `billing_v3` migration?" Why does one search fail?**

   <details><summary>Answer</summary>

   The engineer's name is needed for the second lookup and is not in the question. The agent first reads PR 4812, gets the name, then looks up the approvals of `billing_v3`. Both are exact records, so use the source-control API and not a vector index. The answer should cite both.

   </details>

9. **The assistant gives a wrong answer. How do you tell a search failure from a writing failure?**

   <details><summary>Answer</summary>

   Look at what the model received. If the needed passage is missing, no prompt will help: check whether it was in the first 50 (search) or was lost in reranking. If it was there, the fault is in the writing: the model ignored it, misread it, or added something. Measure both separately, with recall for the search and faithfulness to the sources for the answer.

   </details>

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Apply organisation and group permissions inside the search engine, before results are chosen.
- [ ] **Hard rule:** Take the user's identity from the verified login, never from the model.
- [ ] **Hard rule:** Include organisation and permissions in every cache key.
- [ ] **Hard rule:** Combine meaning search with word search for technical, legal or financial text, and keep identifiers whole.
- [ ] **Hard rule:** Split at headings, tables and functions; repeat table headers.
- [ ] **Hard rule:** Replace all of a document's pieces together when it changes.
- [ ] **Hard rule:** Limit search rounds, cite sources, and allow "not found".
- [ ] **Judgement call:** Add model-written context when passages rely on their surroundings.
- [ ] **Judgement call:** Add a reranker when the time budget allows; it is often the best single improvement.
- [ ] **Judgement call:** Check that filtered searches return enough results for the users with the least access.
- [ ] **Judgement call:** Recheck permissions live for the final results when access can be withdrawn quickly.
- [ ] **Judgement call:** Use a database for counts, text search for code, and GraphRAG only for broad themes.

The agent can now find and quote what it needs. It also found a clue in chapter 03, *attempt 1 of 1*, which points to a bug in the code. Chapter 06 lets it fix the bug, and builds the walls that make this safe.

---

**Previous:** [04 · Model Context Protocol (MCP), Skills & Tool Design ←](04-model-context-protocol-mcp-and-connectors.md) · **Index:** [README](README.md) · **Next:** [06 · Coding Agents, CLI Harnesses & Execution Sandboxes →](06-coding-agents-harnesses-and-sandboxes.md)
