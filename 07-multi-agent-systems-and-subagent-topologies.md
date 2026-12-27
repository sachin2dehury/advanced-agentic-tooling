# 07 · Multi-Agent Systems, Subagent Topologies & Protocols

At three in the morning, 41 invoices fail with the same error. The cause is in one of three places: the rate service's log, the list of deployments, or the configuration history. Each is long and mostly noise. The retries that chapter 06 added did not help: when a service is overloaded, asking three times without a pause only adds to the queue. One agent could read all three. Or it could send three helpers, one to each file, and read only what they bring back.

This chapter is about when the second way is worth it. The short answer: when a helper can read a great deal and report very little. In most other cases several agents cost more, take longer to debug and do worse than one.

**In this chapter:**
[Three helpers and a bill](#beginner-mental-model--60-second-intuition) ·
[When to split the work](#context-isolation-vs-anthropomorphic-roleplay) ·
[Ways to arrange agents](#multi-agent-topologies--coordination-contracts) ·
[Agents in different organisations: A2A](#cross-boundary-agent-protocols-a2a-vs-mcp) ·
[Definitions](#precise-definitions) ·
[Interview questions](#senior-level--fde-interview-questions) ·
[Checklist](#best-practices-checklist)

**Previous:** [06 · Coding Agents, CLI Harnesses & Execution Sandboxes ←](06-coding-agents-harnesses-and-sandboxes.md) · **Index:** [README](README.md) · **Next:** [08 · Browser Automation, Computer Use (CUA) & Multimodal Voice Agents →](08-browser-computer-use-and-multimodal-agents.md)

---

## Beginner Mental Model & 60-Second Intuition

A **subagent** is a second conversation with a model, started by the first one. It has its own messages, its own tools and its own limits. It sees nothing of the conversation that started it. When it finishes, only its final answer goes back, and everything it read is thrown away.

From the outside, a subagent is a tool. The first agent, called the **lead** or *parent* (chapter 02 called it the *orchestrator*, and its helpers *workers*), calls `delegate` with some text and gets some text back. Inside that tool runs the same loop you wrote in chapter 00.

An Android comparison helps a little: you move slow work off the main thread so that the interface stays responsive, and post back only the result. Here you move noisy *reading* out of the main context so that the context stays small. The comparison breaks down in one respect. A thread shares memory with the rest of the app, while a subagent knows only what you wrote in its brief.

### Compass: How to read this chapter if you're new

Run stage 7 and study the bill at the end. Then read the first main section, which explains when splitting pays. The second section covers arrangements you will meet in products and frameworks. The third is for the day another company's agent has to talk to yours, and can wait until then.

### Stage 7 of the invoice agent: three helpers and a bill

Each of the three files has 1,200 lines, about 61,000 characters, and one line that matters. The program runs the investigation twice, once with helpers and once without, and adds up what each design costs at the prices from chapter 01. As before, the models are scripted, so it needs no key. Save it as `stage7_subagents.py` beside `invoice_agent.py`:

```python
"""Stage 7: one lead agent, three subagents, and a bill for each design."""
import json
from concurrent.futures import ThreadPoolExecutor, wait

from invoice_agent import run_agent

GOAL = "41 invoices failed with FX_TIMEOUT between 02:00 and 02:40 on 27 December. What changed?"
KEY_LINES = {                                              # the one useful line in each long file
    "rate-service.log": "02:01:12 WARN rate-service all 8 workers busy, 72 requests waiting",
    "deployments.log": "01:55:03 INFO deployed billing-worker 5.2.0: invoice batch size 10 -> 80",
    "config-history.log": "02:10:00 INFO snapshot fx.max_connections=8, unchanged since 2 March",
}


def make_file(key_line):
    lines = [f"{i // 60 % 24:02}:{i % 60:02}:00 INFO routine entry {i}, nothing to report" for i in range(1200)]
    lines[int(key_line[:2]) * 60 + int(key_line[3:5])] = key_line
    return "\n".join(lines)


FILES = {name: make_file(line) for name, line in KEY_LINES.items()}
PRICE = {"write": 2.50, "read": 0.10, "output": 10.00}     # Sonnet 5.6, USD per million tokens
SETUP = 3000                                               # instructions and tools, in tokens


class Meter:
    """Counts tokens (about 4 characters each) and prices them as if prompt caching works."""
    def __init__(self):
        self.context, self.output, self.calls, self.usd = 0, 0, 0, 0.0

    def call(self, context, output):
        written = context - self.context                   # only the new part is not in the cache
        self.usd += (self.context * PRICE["read"] + written * PRICE["write"] + output * PRICE["output"]) / 1e6
        self.context, self.output, self.calls = context, self.output + output, self.calls + 1

    def watch(self, model):
        def watched(messages, tools):
            reply = model(messages, tools)
            self.call(SETUP + len(json.dumps(messages)) // 4, len(json.dumps(reply["content"])) // 4)
            return reply
        return watched


def tool(description, field, kind, run):
    schema = {"type": "object", "properties": {field: kind}, "required": [field]}
    return {"description": description, "input_schema": schema, "changes_data": False, "run": run}


READ = {"read_file": tool("Read one log file.", "file", {"type": "string"}, lambda a: FILES[a["file"]])}


def use(*calls):
    return {"stop_reason": "tool_use", "cost_usd": 0.01, "content": [
        {"type": "tool_use", "id": f"call_{n}", "name": name, "input": args} for n, (name, args) in enumerate(calls, 1)]}


def say(text):
    return {"stop_reason": "end_turn", "cost_usd": 0.01, "content": [{"type": "text", "text": text}]}


def child_model(messages, tools):
    """Scripted: reads its file, then keeps the odd line, if the brief said when to look."""
    brief = messages[0]["content"]
    file = next(name for name in FILES if name in brief)
    if len(messages) == 1:
        return use(("read_file", {"file": file}))
    if "02:00" not in brief:
        return say(json.dumps({"file": file, "status": "no_finding", "quote": ""}))
    odd = next(line for line in messages[-1]["content"][0]["content"].splitlines() if "routine" not in line)
    return say(json.dumps({"file": file, "status": "found", "quote": odd}))


def check(answer, file):
    """Accept a finding only for the assigned file, and only if the quoted line is really there."""
    try:
        result = json.loads(answer)
        if result["file"] != file or result["status"] not in ("found", "no_finding"):
            raise ValueError("wrong file or status")
        if result["status"] == "found" and result["quote"] not in FILES[file].splitlines():
            raise ValueError("the quoted line is not in the file")
        return result
    except (ValueError, KeyError, TypeError) as exc:       # also a budget stop, or free text
        return {"file": file, "status": "failed", "quote": f"{type(exc).__name__}: {exc}"}


def run_child(job):
    meter = Meter()
    answer, messages = run_agent(job["brief"], meter.watch(child_model), READ, approve=lambda n, a: False, max_steps=4)
    return check(answer, job["file"]), meter, messages


child_runs = []


def delegate(args, deadline_s=60):
    if len(args["jobs"]) > 5:
        raise ValueError("at most 5 subagents")
    pool = ThreadPoolExecutor(max_workers=3)               # never more than 3 at once
    futures = [pool.submit(run_child, job) for job in args["jobs"]]
    wait(futures, timeout=deadline_s)
    pool.shutdown(wait=False, cancel_futures=True)         # stop waiting; a stuck thread may still run on
    results = []
    for job, future in zip(args["jobs"], futures):
        if future.done() and not future.cancelled() and future.exception() is None:
            child_runs.append(future.result())
            results.append(child_runs[-1][0])
        else:                                              # keep the others, and say what is missing
            results.append({"file": job["file"], "status": "failed", "quote": "no answer in time, or an error"})
    return json.dumps(results)


BRIEF = ("Incident: {goal} Your part: {file} only; others cover the rest. Find the entry in or just before "
         'that window that differs from routine ones. Reply only with JSON such as '
         '{{"file": "{file}", "status": "found", "quote": "<the exact line>"}}. '
         'If nothing differs, use status "no_finding" and an empty quote.')
ANSWER = ("billing-worker 5.2.0 raised the batch size from 10 to 80 at 01:55. The rate service has 8 workers, "
          "so requests queued and timed out.")


def lead_model(messages, tools):
    if len(messages) == 1:
        return use(("delegate", {"jobs": [{"file": f, "brief": BRIEF.format(goal=GOAL, file=f)} for f in FILES]}))
    return say(ANSWER)


def solo_model(messages, tools):
    return use(*[("read_file", {"file": f}) for f in FILES]) if len(messages) == 1 else say(ANSWER)


def later_cost(context, calls, new_tokens=400, output=150):
    """What the next calls in the same conversation cost, each adding a little."""
    meter = Meter()
    meter.context = context
    for _ in range(calls):
        meter.call(meter.context + new_tokens, output)
    return meter.usd


if __name__ == "__main__":
    lead = Meter()
    job = {"type": "object", "properties": {"file": {"type": "string"}, "brief": {"type": "string"}},
           "required": ["file", "brief"]}
    team = {"delegate": tool("Give up to 5 independent jobs to subagents.", "jobs",
                             {"type": "array", "items": job}, delegate)}
    answer, messages = run_agent(GOAL, lead.watch(lead_model), team, approve=lambda n, a: False)
    print("LEAD -> CHILD 1:", messages[1]["content"][0]["input"]["jobs"][0]["brief"])
    print("CHILD 1 READS:  ", len(child_runs[0][2][2]["content"][0]["content"]), "characters")
    print("ALL -> LEAD:    ", messages[2]["content"][0]["content"])
    print("LEAD ANSWERS:   ", answer)
    print("VAGUE BRIEF:    ", run_child({"file": "deployments.log", "brief": "Check deployments.log for problems."})[0])

    solo = Meter()
    run_agent(GOAL, solo.watch(solo_model), READ, approve=lambda n, a: False)
    children = [meter for _, meter, _ in child_runs]
    team_usd = lead.usd + sum(m.usd for m in children)
    print(f"\n{'':12}{'calls':>6}{'main context':>14}{'investigation':>15}{'+10 calls':>11}{'+40 calls':>11}")
    for name, calls, context, usd in (("one agent", solo.calls, solo.context, solo.usd),
                                      ("with team", lead.calls + sum(m.calls for m in children), lead.context, team_usd)):
        print(f"{name:12}{calls:>6}{context:>14,}{'$%.4f' % usd:>15}"
              f"{'$%.4f' % (usd + later_cost(context, 10)):>11}{'$%.4f' % (usd + later_cost(context, 40)):>11}")
```

`ThreadPoolExecutor` runs the helpers on up to three threads at once. The output, with long lines wrapped here:

```text
LEAD -> CHILD 1: Incident: 41 invoices failed with FX_TIMEOUT between 02:00 and 02:40 on 27 December. What changed?
                 Your part: rate-service.log only; others cover the rest. Find the entry in or just before that window
                 that differs from routine ones. Reply only with JSON such as {"file": "rate-service.log",
                 "status": "found", "quote": "<the exact line>"}. If nothing differs, use status "no_finding" and an
                 empty quote.
CHILD 1 READS:   61305 characters
ALL -> LEAD:     [{"file": "rate-service.log", "status": "found", "quote": "02:01:12 WARN rate-service all 8 workers busy, 72 requests waiting"},
                  {"file": "deployments.log", "status": "found", "quote": "01:55:03 INFO deployed billing-worker 5.2.0: invoice batch size 10 -> 80"},
                  {"file": "config-history.log", "status": "found", "quote": "02:10:00 INFO snapshot fx.max_connections=8, unchanged since 2 March"}]
LEAD ANSWERS:    billing-worker 5.2.0 raised the batch size from 10 to 80 at 01:55. The rate service has 8 workers, so requests queued and timed out.
VAGUE BRIEF:     {'file': 'deployments.log', 'status': 'no_finding', 'quote': ''}

             calls  main context  investigation  +10 calls  +40 calls
one agent        2        50,063        $0.1266    $0.2035    $0.4580
with team        8         3,540        $0.1572    $0.1875    $0.3025
```

**The messages.** The lead sent each helper a complete brief: the incident, the time window, which file, what others are doing, and the exact shape of the reply. Three files of 61,000 characters came back as three quoted lines. No single file explains the failure. Only when the quotes stand side by side is the cause clear: a new version sent eight times as many requests to a service with eight workers.

**The vague brief.** *"Check deployments.log for problems"* found nothing. The helper did not know about 02:00, so a normal-looking deployment was not worth mentioning. The lead knew. It forgot to say. This is the most common fault in real systems.

**The check.** `check` accepts a finding only if it is about the assigned file and the quoted line really stands in it. A helper that invents evidence is caught in code, before the lead builds on it. A quote proves that the line exists, not that the conclusion is right.

**The deadline.** `delegate` waits 60 seconds at most. Results that arrived are kept, and a missing one is reported as `failed`, so that the lead knows about the gap. The program stops *waiting*; it cannot stop a stuck thread in Python, and Python will not even exit until that thread ends. That is why each helper also has a step limit, and why its network calls need their own timeouts.

**The bill.** Read the last table slowly, because it contradicts a popular belief. The team made *more* calls and the investigation itself cost *more*, since every helper pays for its own instructions. What the team bought is the middle column: the main conversation is 3,540 tokens long and not 50,063. Each later call re-reads that history, so each later call is cheaper. Here the extra $0.031 is earned back after about seven more calls ($0.0047 saved on each). After forty, the team has saved a third.

So if the question ends with the answer, one agent is cheaper. If the lead now goes on to write a fix, run tests and answer questions, the helpers pay for themselves. The smaller context also makes mistakes less likely (chapter 03), which this scripted example cannot show.

Try two changes. Remove `{goal}` from `BRIEF` and see the helpers find nothing. (The scripted lead gives its prepared answer anyway; a real one would have to ask again.) Then set `SETUP = 12_000`, a realistic size for an agent with many tools, and see how much more later work the team needs to justify itself.

---

## Context isolation vs. anthropomorphic roleplay

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** start a subagent when a part of the work needs a lot of reading and a short answer, can run on its own beside others, or should be judged by fresh eyes. Never start one to imitate a job title.

### 2 · 🌍 Real-world analogy

Before a kitchen renovation you might send three people to three shops to compare prices. You would not have one person draw the left half of the plan and another the right half, passing notes.

### 3 · The problem it solves

Many early multi-agent demos copied an office: a "product manager" agent writes a summary for an "architect" agent, which writes a design for a "developer" agent, which hands over to a "tester". It looks convincing on a slide. In use it has a structural fault, often called the **telephone game** after the children's game of whispered messages. Each hand-over is a summary, and each summary drops something. The ticket said *"do not change the public API"*; the architect's document did not repeat it; the developer never knew.

The opposite mistake is just as common: one agent reads forty files itself, and then writes code with 120,000 tokens of half-relevant text in front of it.

A third one appears once agents may write. Two run at the same time. One renames `UserSession`; the other, unaware, adds new code that uses the old name. Both report success, and the build fails.

### 4 · Why it was designed this way (forcing constraint & invariant)

Two well-known articles from June 2025 seem to disagree, and the disagreement is instructive.

**Anthropic** described its research feature: a lead agent plans, starts several subagents that search in parallel, and combines their findings. On the company's internal research test, this beat a single agent by 90.2%. The article is equally open about the price. Agents typically used about 4 times as many tokens as a chat, and multi-agent systems about **15 times** as many.

**Cognition**, the maker of the coding agent Devin, published *Don't Build Multi-Agents*. Its argument: every action contains decisions nobody wrote down (a naming style, how an empty list is handled). Agents that work in parallel make different ones, and somebody must reconcile the results.

Both are right, about different work. Research is mostly *reading*: parts are independent, and a finding is easy to hand over. Coding is mostly *writing*, and each piece of code depends on the choices in the others. In April 2026 Cognition reported which designs had worked since: several agents may contribute knowledge or review, while **only one writes**.

That gives two rules:

1. **Isolate reading.** Split off a part if what it reads is much larger than its brief plus its answer, *and* it does not depend on what the others are finding.
2. **Keep writing in one place**, or give each writer files that no one else touches.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    LEAD["Lead: 3,000 tokens"] -->|"brief: goal, window,<br/>file, reply format"| A["Helper A reads<br/>15,000 tokens"]
    LEAD --> B["Helper B reads<br/>15,000 tokens"]
    LEAD --> C["Helper C reads<br/>15,000 tokens"]
    A -->|"one quoted line"| CHECK["Code checks each quote"]
    B --> CHECK
    C --> CHECK
    CHECK --> DONE["Lead: 3,500 tokens,<br/>writes the answer"]
```

**What a brief must contain.** The helper starts with an empty conversation. Imagine a capable contractor who joined five minutes ago. A good brief has six parts:

| Part | In stage 7 |
|---|---|
| The overall goal, in the user's words | *41 invoices failed … What changed?* |
| This helper's share, and what others cover | *rate-service.log only; others cover the rest* |
| Facts already known | the error name and the time window |
| Limits: where to look, what not to change, how long | read-only tools, `max_steps=4` |
| The shape of the answer | JSON with three fields |
| What to do if nothing is found | `no_finding` |

Leave out the last one and a helper that finds nothing will often report the least bad thing it saw, as search did in chapter 05.

**What a helper may do.** Give it fewer tools than the lead. In stage 7 it can only read. A helper that only needs to read should not be able to send email.

**Which model.** Helpers that search can often use a small, cheap model, while the lead uses a stronger one. Measure this: a weak helper that misses the key line spoils the lead's answer without anyone noticing.

**How it looks in products** (December 2026). In Claude Code a subagent has its own context, instructions, tools and permissions. The built-in *Explore* one is meant for searching: it has no tools for editing files, but it can still run shell commands, so your permission rules must stop the ones that change things. It also starts without the project's `CLAUDE.md`. By default subagents may start further ones up to three levels deep, and a setting turns that off. The same product also offers a **fork**, a helper that *inherits* the whole conversation. A fork is better when the background is hard to put into words, and it can reuse the parent's cached prompt. It gives up fresh eyes.

### 6 · 💻 Concrete Example (`🔴 Lossy Roleplay Chain` vs. `🟢 Context-Isolated Map-Reduce + Fresh Verifier`)

Stage 7 is the first half of the good version. **Map-reduce** is an old name for the same shape: *map* a job over independent parts, then *reduce* the results to one. The bad version looks like this:

```python
# fragment
# 🔴 Each agent sees only the previous agent's summary
summary = run_agent(system="You are a product manager.", prompt=ticket)
design = run_agent(system="You are an architect.", prompt=f"Design this: {summary}")
code = run_agent(system="You are a developer.", prompt=f"Implement this: {design}")
# The developer never saw the ticket, or the compiler error that would have changed the design.
```

The second half is a reviewer with fresh eyes. An agent that has spent forty turns on a change has those forty turns in its context, including every reason it gave itself. Ask *"are you sure?"* and it tends to agree with itself. A **fresh-context verifier** gets only the requirement, the change and the test results. Some teams call it a *rubber duck*, after the habit of explaining a bug aloud to a toy.

Look at what each reviewer would receive for the fix from chapter 06:

```text
REVIEW BY THE AUTHOR                          FRESH REVIEW
task                                          task: fetch_rate must retry after a timeout,
run_tests -> failed                                 at most `attempts` calls in total
view fx.py                                    diff: -            return None
edit "return" -> refused                            +            continue
edit "return None" -> ok                      tests: 1 passed
run_tests -> passed                           question: list concrete faults with file and line.
"I fixed the retry. Is it correct?"                     If there are none, say NONE.
```

A good fresh reviewer has a real chance of raising what the author stopped seeing: *there is no pause between attempts, so three calls hit a struggling service at once*; *only one test, and none for the case where all attempts fail*.

Three practical points. Pass the requirement word for word, not the author's summary of it. Ask for faults with locations, since "looks good" cannot be acted on. And let the lead, which knows what the user asked, decide which findings to accept, or the pair will argue about style for ever. Cognition reports that its separate review agent finds on average two bugs in each pull request written by its own coding agent, and that this works *best* when the two share no context beforehand. That is one company's figure about its own product, but it fits the reasoning above.

### 7 · 🔍 Step-by-Step Dry Run / State Trace

The same job, larger: prepare one change that touches three services. The numbers are invented.

| Step | Who | Reads | Hands over | Why it is done there |
|---:|---|---|---|---|
| 1 | Lead | goal and a map of the project, 10,000 tokens | three briefs, 400 tokens each | It knows the goal |
| 2 | Three helpers together | about 45,000 tokens each | 900 tokens each, with file and line | Reading is independent |
| 3 | Lead | 10,000 + 2,700 | one change across all services | One writer, consistent choices |
| 4 | Fresh reviewer | requirement, diff, test output: 4,200 | one missed case at `refund.py:88` | No memory of the author's reasons |
| 5 | Lead | the finding | corrected change, tests run again | It decides what to accept |

The three helpers together read 135,000 tokens. The lead saw 2,700 of them, a **compression ratio** of 50 to 1.

### 8 · ⚠️ Caveats & production gotchas

- **A helper's report is a claim.** It can be wrong, and it reads as confident prose. Ask for quotes, file names and line numbers, and check in code what can be checked.
- **Parallel writers need walls.** Give each its own Git worktree (chapter 06), agree shared interfaces *before* they start, and build everything together afterwards. A merge without text conflicts can still be broken.
- **Rate limits are shared.** Twelve helpers starting together use your account's tokens-per-minute allowance twelve times as fast. Limit how many run at once, as `max_workers=3` does.
- **One hung helper must not sink the rest.** Give each a step limit and a deadline, collect the results that arrived, and tell the lead which part is missing. A result list that silently omits one of three areas is worse than an error.
- **Injected instructions travel.** If a helper reads a hostile web page, its report may carry the instruction to the lead. A subagent is a filter for noise, not a security boundary (chapter 10).

### 9 · 🧠 Misconceptions

**"Subagents save tokens."** They keep the *main* conversation short. The total usually rises, as the bill showed.

**"A stronger persona gives better results."** "You are a world-class Rust expert" adds little to a capable model. Relevant files, clear limits and a real check add a lot. A role is useful when it changes something concrete: the tools, the permissions, or the criteria to judge by.

**"Three agents that agree must be right."** If they run the same model on the same text, they share its blind spots. Agreement means more when they saw different evidence.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| Situation | Choose |
|---|---|
| Following one bug through a few files | One agent |
| Many independent places to look, one short answer from each | Parallel read-only helpers |
| A change that would be costly if wrong | One author plus a fresh reviewer |
| Many independent changes, such as one per module | One writer per worktree, then a joint build |
| Steps that each depend on the last | One agent, or a workflow (chapter 02) |

If you can answer the question with four or five tool calls, do that. Writing a good brief takes about as long.

### 11 · 🔍 How to observe it & 📚 Primary references

Give each helper's trace the lead's trace as its parent (chapter 09), so that one request shows as one tree. Then watch three numbers per run: total tokens divided by what a single agent used on the same task; tokens read by a helper divided by tokens returned; and how often the lead repeats work a helper has done, which points to poor briefs.

- Anthropic, [*How we built our multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system) (June 2025) — source of the 90.2%, 4× and 15× figures.
- Cognition, [*Don't Build Multi-Agents*](https://cognition.ai/blog/dont-build-multi-agents) (June 2025) and [*Multi-Agents: What's Actually Working*](https://cognition.com/blog/multi-agents-working) (April 2026).
- Anthropic, [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents), and [Claude Code: subagents](https://code.claude.com/docs/en/sub-agents).

So far the lead has always stayed in charge. Some products need the opposite: passing the whole conversation to someone else.

---

## Multi-agent topologies & coordination contracts

### 1 · In one line

🟠 **Depends:** a lead with workers for jobs that split, a hand-over for customers who need a different specialist, an author with a reviewer for quality. Avoid agents that chat freely with each other.

### 2 · 🌍 Real-world analogy

A hospital has all three. A consultant orders tests and reads the results. A receptionist sends you to another department, and from then on you talk to them. A pharmacist checks what the doctor wrote. Nowhere do all the staff discuss your case in one group chat.

### 3 · The problem it solves

"Topology" just means who may talk to whom. Without a decision about it, familiar faults from distributed systems come back:

- **Everyone talks to everyone.** Five agents have 10 possible pairs, and ten agents have 45. Messages multiply, and nobody owns the result. Two polite agents can thank each other until the budget is gone.
- **Agents answer in free text.** The worker forgets a field, and the lead quietly invents a value for it.
- **Agents start agents without limit.** Each of five starts five more, and those start five more: 155 agents after three levels. Programmers know this as a *fork bomb*.

### 4 · Why it was designed this way (forcing constraint & invariant)

Every message between agents can lose information, and every loop between agents may fail to end. So the useful arrangements keep both small. Four rules, all enforced in code:

1. **Limit depth and number.** Usually a lead and one level of helpers, with a cap on how many.
2. **Return data with a fixed shape:** a status, the findings, the evidence, what is missing.
3. **Exactly one agent owns the answer to the user** at any moment.
4. **Count transfers**, and send the case to a person when the limit is reached.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    subgraph ONE["Lead and workers"]
        U1["User"] <--> L["Lead"]
        L <--> W1["Worker"]
        L <--> W2["Worker"]
    end
    subgraph TWO["Hand-over"]
        U2["User"] <--> T["Triage"]
        T -->|"transfer"| B["Billing: now talks<br/>to the user"]
    end
```

With **lead and workers**, the user speaks only to the lead. Workers are like function calls.

In a **hand-over** (often written *handoff*), the active agent changes and the new one answers the user directly. (The *handoff checkpoint* in chapter 03 was something else: a summary that lets the same work continue in a shorter context.) It is simpler than it sounds. The model calls a tool named something like `transfer_to_billing`, and the harness then changes two things for the next model call: the instructions and the list of tools. The conversation carries on. Triage might have access to one tool and billing to six; nobody has to see sixty.

What the specialist sees of the earlier conversation is a decision. The OpenAI Agents SDK passes the whole history by default, and lets you filter it. Passing everything keeps details. It also carries over tool results the specialist does not need or may not be allowed to see, and exposes it to any instruction hidden in them.

**Author and reviewer** is the evaluator pattern from chapter 02 with separate contexts, as in the last section.

A fourth arrangement avoids messages altogether. In the **blackboard** pattern agents read and write shared records: a task list, a table of findings, a Git repository. Each record has one owner and a version number, so that a stale write is refused, like the edit tool in chapter 06. It suits long jobs, because the records survive when an agent does not.

### 6 · 💻 Concrete Example (`🔴 Cyclic Handoff Loop` vs. `🟢 Bounded State-Machine Handoff Router`)

```python
# fragment
# 🔴 Nothing stops billing -> triage -> billing -> triage ...
def transfer_to_billing():
    return billing_agent
```

The repaired version keeps the rules in code. The model may *ask* for a transfer; this decides.

```python
"""Hand a conversation from one specialist to another, with limits in code."""
from dataclasses import dataclass, field

AGENTS = {
    "triage": {"tools": ["classify"], "may_transfer_to": {"billing", "technical"}},
    "billing": {"tools": ["get_invoice", "issue_credit"], "may_transfer_to": {"triage", "technical"}},
    "technical": {"tools": ["search_logs"], "may_transfer_to": {"triage", "billing"}},
}


@dataclass
class Conversation:
    active: str = "triage"
    seen_this_turn: list = field(default_factory=list)

    def new_user_message(self):
        self.seen_this_turn = [self.active]

    def transfer(self, target, limit=2):
        if target not in AGENTS[self.active]["may_transfer_to"]:
            return f"REFUSED: {self.active} may transfer to {sorted(AGENTS[self.active]['may_transfer_to'])}"
        if target in self.seen_this_turn:
            return f"REFUSED: {target} already had this question. Answer it, or ask for a person."
        if len(self.seen_this_turn) > limit:
            return "REFUSED: too many transfers. Send the customer to a person."
        self.active = target
        self.seen_this_turn.append(target)
        return f"now {target}, tools {AGENTS[target]['tools']}"


if __name__ == "__main__":
    talk = Conversation()
    talk.new_user_message()
    for target in ("billing", "triage", "technical", "billing"):
        print(f"{talk.active:9} -> {target:9}: {talk.transfer(target)}")
    talk.new_user_message()
    print(f"next message, {talk.active} -> triage: {talk.transfer('triage')}")
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

```text
triage    -> billing  : now billing, tools ['get_invoice', 'issue_credit']
billing   -> triage   : REFUSED: triage already had this question. Answer it, or ask for a person.
billing   -> technical: now technical, tools ['search_logs']
technical -> billing  : REFUSED: billing already had this question. Answer it, or ask for a person.
next message, technical -> triage: now triage, tools ['classify']
```

The customer started with triage and was passed to billing. Billing tried to pass the question back, which is how loops begin, and was refused with advice the model can act on. A second forward transfer was still allowed. The last attempt, back to billing, was refused as well.

When the customer sends a *new* message, the record starts again, because a new question may belong elsewhere. Without that reset, a long conversation could never return to triage.

### 8 · ⚠️ Caveats & production gotchas

- **The specialist inherits calls to tools it does not have.** The history contains triage's `classify` call, while billing's tool list does not. Test that your provider accepts this. If not, turn finished tool exchanges into a short text summary at the hand-over.
- **Changing instructions and tools breaks the prompt cache.** They come first in the prompt, so the first call after a transfer reads the whole history at the full price (chapter 01). Avoid passing a long conversation back and forth.
- **Results can be lost when one worker fails.** In Python, `asyncio.gather` raises the first error by default and you lose the other answers. Use `return_exceptions=True` and handle each result. `asyncio.TaskGroup` goes further and cancels the healthy workers as well.
- **The customer should notice a change of specialist, not a loss of memory.** Asking again for the invoice number is the usual sign of a badly filtered history.

### 9 · 🧠 Misconceptions

**"Agents that debate reach better answers."** Sometimes. They also tend to agree with whoever sounds sure, and a wrong majority stays wrong. A test, a source document or a rule they can check against helps more than another round.

**"Each agent should be its own service."** Usually an agent is a row in a table: instructions, tools, permissions. One process can run them all. Separate services make sense when different teams own or deploy them.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| Arrangement | Good for | Main weakness |
|---|---|---|
| Lead and workers | Research, broad code search, many similar items | The lead becomes the bottleneck, and an error in its plan affects everything |
| Hand-over | Support with several specialist areas | A wrong first choice wastes the customer's time |
| Author and reviewer | Code, SQL, policies | Extra time and cost on every item |
| Shared records | Long jobs, several teams | You have to design the records |

Before you add any of them, try the simpler repair: better tools, a shorter tool list, a clearer brief. Many multi-agent designs exist to work around a single agent with sixty badly described tools.

### 11 · 🔍 How to observe it & 📚 Primary references

Log every transfer with *from*, *to* and the reason. In your test set (chapter 09), check that each case ends with the right specialist and count the transfers it took. A growing share of refused transfers usually means that two specialists have overlapping descriptions.

- OpenAI Agents SDK, [handoffs](https://openai.github.io/openai-agents-python/handoffs/) and [multi-agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/).
- LangChain, [multi-agent patterns](https://docs.langchain.com/oss/python/langchain/multi-agent).

All of this assumed that you control every agent. The next section drops that assumption.

---

## Cross-boundary agent protocols: A2A vs. MCP

### 1 · In one line

🟠 **Depends (`🧪 Emerging`):** use MCP to give *your* agent tools; use **A2A** to hand a job to *somebody else's* agent, whose insides you cannot see and which may take hours.

### 2 · 🌍 Real-world analogy

MCP hands your mechanic a torque wrench: he decides every turn. A2A sends the gearbox to another workshop: you describe the fault, they may ring you with a question, and later a repaired gearbox arrives. How they did it stays their business.

### 3 · The problem it solves

Invoice INV-9042 has another problem: the supplier printed the wrong tax number. Only the supplier can reissue it, and the supplier has its own billing agent. It will not give you access to its database, nor show you its instructions. It may need to ask you something, or wait until a person approves.

An ordinary web API can carry this. But then you and every partner must invent the same things again: how to find out what the agent can do, how to start a job and follow it, how it asks a question in the middle, how a file comes back. The **Agent2Agent protocol (A2A)** settles those. Google started it in 2025 and later gave it to the Linux Foundation. Version 1.0 appeared in March 2026.

### 4 · Why it was designed this way (forcing constraint & invariant)

The two agents belong to different owners. They share no memory, no trace and no trust, and the work may outlast any network connection. So A2A is built around three ideas:

- **Say what, not how.** An agent publishes its skills. Its model, instructions and tools stay private.
- **The task is the shared object.** It has an ID and a state that both sides can ask about later.
- **A finished task stays finished.** Once a task is completed, failed, canceled or rejected, it accepts no more messages. A late retry therefore cannot restart it.

### 5 · 🏗️ How it works internally

**Finding the agent.** Its **Agent Card** is a JSON document, normally at `/.well-known/agent-card.json`. It gives the name, the addresses and protocol versions, how to sign in, whether it can stream, and a list of skills. A card can be signed, so that you can tell who wrote it. Its descriptions are still written by an outsider; treat them like any untrusted text.

**Sending a message.** The client calls `SendMessage`. The answer is a direct message for something simple, or a **task**. Messages and results are made of **parts**: text, a file or structured data. Finished products are called **artifacts**.

By default the call *waits* until the task is finished or needs something from you. For long jobs the client sets `returnImmediately`, gets the task at once, and follows it.

**Following the task.** Its state is one of these. In JSON the names are written in full, for example `TASK_STATE_WORKING`:

| State | Meaning | Can continue? |
|---|---|---|
| submitted, working | Accepted, in progress | Yes |
| input required | The agent has a question | Yes, after your message |
| auth required | You must sign in or grant access | Yes, once you have |
| completed, failed, canceled, rejected | Over | No |

For news, the client can ask again (`GetTask`), keep a stream open (`SendStreamingMessage`, using server-sent events as in chapter 04), or register a web address to be called, which suits jobs that take hours.

```mermaid
stateDiagram-v2
    [*] --> submitted
    submitted --> working
    working --> input_required: has a question
    input_required --> working: you answer
    working --> auth_required: needs access
    auth_required --> working: access granted
    working --> completed
    working --> failed
    submitted --> rejected
    working --> canceled
    completed --> [*]
```

(The diagram shows the usual paths. The specification does not forbid every other one; a task may also be rejected later, for instance.)

**A2A changed a good deal before 1.0**, and older articles show other names. Methods were `tasks/send` in the first version and then `message/send` and `message/stream`. States were lower-case, as in `input-required`, and the card once lived at `agent.json`. A client states its version in the `A2A-Version` header, and a server treats a missing header as 0.3.

A2A can use JSON-RPC, plain HTTP with JSON, or gRPC. The example below uses JSON-RPC, which you know from chapter 04.

### 6 · 💻 Concrete Example (`🔴 Exposing Internal DB Tool as Fake Agent` vs. `🟢 A2A Task State Machine Validator`)

The bad case needs no code. If the other side only looks up one row and answers at once, do not dress it up as an agent. A tool or an ordinary API is simpler, faster and easier to test.

The good case is the supplier. This program plays both companies on your own machine: a small web server for the supplier's agent, and a client for yours. The supplier's replies are scripted. It is a minimal `SendMessage` exchange with A2A 1.0 message shapes, not a complete server: a real one must also offer operations such as `GetTask` and `CancelTask`. Save it as `stage7_a2a.py`. It needs no libraries.

```python
"""Two agents in different companies: a minimal SendMessage exchange with A2A 1.0 message shapes.

Both sides run here, on 127.0.0.1. A real server also has to offer GetTask, CancelTask and more.
"""
import json
import threading
import urllib.request
import uuid
from http.server import BaseHTTPRequestHandler, HTTPServer

DONE = {"TASK_STATE_COMPLETED", "TASK_STATE_FAILED", "TASK_STATE_CANCELED", "TASK_STATE_REJECTED"}
TOKENS = {"token-acme": "acme-corp", "token-other": "other-corp"}     # stands in for OAuth
tasks, seen = {}, {}


def agent_text(text):
    return {"messageId": str(uuid.uuid4()), "role": "ROLE_AGENT", "parts": [{"text": text}]}


def supplier_agent(caller, message):
    """The remote agent. The caller sees tasks and messages, never what happens in here."""
    if (caller, message["messageId"]) in seen:
        return seen[caller, message["messageId"]]             # the same message again: same task
    text = message["parts"][0]["text"]
    if "taskId" not in message:
        task = {"id": str(uuid.uuid4()), "contextId": str(uuid.uuid4()),
                "status": {"state": "TASK_STATE_INPUT_REQUIRED",
                           "message": agent_text("Which purchase order is this for?")}}
        tasks[task["id"]] = {"owner": caller, "task": task}
    else:
        record = tasks.get(message["taskId"])
        if record is None or record["owner"] != caller:       # do not reveal that it exists
            raise LookupError(-32001, "Task not found")
        task = record["task"]
        if task["status"]["state"] in DONE:
            raise LookupError(-32004, "Task is finished and accepts no more messages")
        task["status"] = {"state": "TASK_STATE_COMPLETED"}
        task["artifacts"] = [{"artifactId": "a1", "name": "corrected-invoice",
                              "parts": [{"data": {"invoice": "INV-9042-R1", "purchase_order": text, "amount_eur": 1200}}]}]
    seen[caller, message["messageId"]] = json.loads(json.dumps(task))
    return task


class Handler(BaseHTTPRequestHandler):
    def reply(self, body):
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(json.dumps(body).encode())

    def do_GET(self):
        if self.path != "/.well-known/agent-card.json":
            return self.send_error(404)
        self.reply({
            "name": "Supplier billing agent", "version": "1.0.0",
            "description": "Corrects and reissues invoices sent by Example Supplies.",
            "supportedInterfaces": [{"url": f"http://127.0.0.1:{self.server.server_port}/a2a",
                                     "protocolBinding": "JSONRPC", "protocolVersion": "1.0"}],
            "capabilities": {"streaming": False, "pushNotifications": False},
            "securitySchemes": {"bearer": {"httpAuthSecurityScheme": {"scheme": "Bearer"}}},
            "securityRequirements": [{"schemes": {"bearer": {"list": []}}}],
            "defaultInputModes": ["text/plain"], "defaultOutputModes": ["application/json"],
            "skills": [{"id": "reissue-invoice", "name": "Reissue an invoice",
                        "description": "Send the invoice number and what is wrong.", "tags": ["billing"]}]})

    def do_POST(self):
        caller = TOKENS.get(self.headers.get("Authorization", "").removeprefix("Bearer "))
        if caller is None:
            return self.send_error(401)
        request = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        answer = {"jsonrpc": "2.0", "id": request["id"]}
        try:
            if self.headers.get("A2A-Version") != "1.0":
                raise LookupError(-32009, "This agent speaks A2A 1.0")
            if request["method"] != "SendMessage":
                raise LookupError(-32601, "Method not found")
            answer["result"] = {"task": supplier_agent(caller, request["params"]["message"])}
        except LookupError as exc:
            answer["error"] = {"code": exc.args[0], "message": exc.args[1]}
        self.reply(answer)

    def log_message(self, *args):
        pass


def send(url, text, task_id=None, token="token-acme", message_id=None):
    message = {"messageId": message_id or str(uuid.uuid4()), "role": "ROLE_USER", "parts": [{"text": text}]}
    if task_id:
        message["taskId"] = task_id
    body = {"jsonrpc": "2.0", "id": 1, "method": "SendMessage", "params": {"message": message}}
    request = urllib.request.Request(url, json.dumps(body).encode(), {
        "Content-Type": "application/json", "A2A-Version": "1.0", "Authorization": f"Bearer {token}"})
    answer = json.load(urllib.request.urlopen(request, timeout=5))
    shown = answer.get("error") or answer["result"]["task"]
    print("-->", text)
    print("<--", json.dumps(shown.get("status") or shown), json.dumps(shown.get("artifacts", "")))
    return shown


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 0), Handler)
    threading.Thread(target=server.serve_forever, daemon=True).start()
    base = f"http://127.0.0.1:{server.server_port}"
    card = json.load(urllib.request.urlopen(base + "/.well-known/agent-card.json", timeout=5))
    print("CARD", card["name"], "|", [skill["id"] for skill in card["skills"]])
    url = next(i["url"] for i in card["supportedInterfaces"] if i["protocolVersion"] == "1.0")

    first = send(url, "Invoice INV-9042 has the wrong tax number. Please reissue it.")
    second = send(url, "PO-7731", first["id"], message_id="m-2")
    repeat = send(url, "PO-7731", first["id"], message_id="m-2")        # a retry after a lost reply
    print("retry gives the same task:", repeat == second)
    send(url, "One more thing", first["id"])
    send(url, "Show me that task", first["id"], token="token-other")
    server.shutdown()
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

It prints this (your IDs will differ, and one long line is wrapped):

```text
CARD Supplier billing agent | ['reissue-invoice']
--> Invoice INV-9042 has the wrong tax number. Please reissue it.
<-- {"state": "TASK_STATE_INPUT_REQUIRED", "message": {"messageId": "ce0bd911-…", "role": "ROLE_AGENT",
     "parts": [{"text": "Which purchase order is this for?"}]}} ""
--> PO-7731
<-- {"state": "TASK_STATE_COMPLETED"} [{"artifactId": "a1", "name": "corrected-invoice", "parts": [{"data":
     {"invoice": "INV-9042-R1", "purchase_order": "PO-7731", "amount_eur": 1200}}]}]
--> PO-7731
<-- {"state": "TASK_STATE_COMPLETED"} [{"artifactId": "a1", …}]
retry gives the same task: True
--> One more thing
<-- {"code": -32004, "message": "Task is finished and accepts no more messages"} ""
--> Show me that task
<-- {"code": -32001, "message": "Task not found"} ""
```

1. **The card** told the client what the agent does and where to call.
2. **The supplier's agent asked a question** and did not guess. The task waits; it could wait a week. Your own agent might know the purchase order, or ask a person.
3. **The answer named the task ID**, so the supplier knew which job it belonged to. The task completed and carries the corrected invoice as structured data that your code can check.
4. **A retry was harmless.** The client pretended that the reply was lost and sent the same message again, with the same `messageId`. The server recognised it and did not issue a second invoice. This is the idempotency idea from chapter 02. A2A lets a server use the message ID like this but does not promise that it will, so ask your partner.
5. **A message to the finished task was refused**, and **another customer asking for the task was told it does not exist**. The server checks the owner on every call. An ID is a name, not a permission.

### 8 · ⚠️ Caveats & production gotchas

- **Say on whose behalf you are calling.** If your agent uses one fixed key for everything, the supplier cannot tell Alice's request from Bob's, and a trick on your agent gets the powers of both. Send a short-lived token for this user and this partner. Chapter 10 shows how.
- **Do not let the card choose where your token goes.** The card names the address to call. The demo follows it blindly, which is safe only because both sides are on one machine. In production use HTTPS, and send the token only to a host you agreed with the partner. In the other direction, a server that calls a web address given by a client must refuse internal addresses, or the client can use it to reach your private network (*server-side request forgery*).
- **Validate what comes back.** Check the artifact against a schema and your own data: right supplier, same amount? Its text may also contain instructions for your model.
- **Decide what happens when nobody answers.** A task in `input required` can be forgotten. Set a deadline, tell a person, and cancel.
- **Pass the trace ID along.** Send the standard `traceparent` header with each call, or your trace ends at the border. The partner may still not show you their side.
- **Agree on money and blame.** Who pays for a task that ran for an hour and failed? No protocol answers that; a contract does.

### 9 · 🧠 Misconceptions

**"A2A replaces MCP."** They sit side by side. The supplier's agent accepts work over A2A and may use MCP inside to reach its own database.

**"Use A2A between my own subagents."** Within one program a function call does the same with less to go wrong. A2A earns its place where owners differ.

**"With a protocol, the agents will understand each other."** It settles the envelope, not the meaning. Two companies can exchange perfect A2A messages and still disagree about what "net amount" includes.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| | Subagent in your program | MCP | A2A |
|---|---|---|---|
| Who is on the other side | Your own second conversation | A tool or data source | Another organisation's agent |
| Who decides the steps | You | Your agent | They do |
| Can it take hours and ask questions? | Your harness decides | Mostly short calls; a question to the user is possible | Yes, that is the design |
| What you can see inside | Everything | Inputs and outputs | Only the task |

Choose A2A when the other side is owned by someone else, really makes decisions, and may need time or answers. If one of those is missing, a tool will do.

### 11 · 🔍 How to observe it & 📚 Primary references

Fetch a partner's card with `curl -i https://partner.example/.well-known/agent-card.json` and check three things before anything else: the versions it offers, how it wants you to sign in, and whether the skill you need is described clearly enough for a stranger to use. Then follow one task from start to finish, including a question and a retry.

- [A2A specification](https://a2a-protocol.org/latest/specification/) (1.0; checked December 2026).
- [MCP specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28).
- [RFC 8693, *OAuth 2.0 Token Exchange*](https://datatracker.ietf.org/doc/html/rfc8693).

---

## Precise definitions

| Term | Meaning |
|---|---|
| **Single-agent harness** | One conversation and one loop; every step sees all earlier ones |
| **Subagent (child agent)** | A separate conversation started for one part of the work; only its answer returns |
| **Fork** | A subagent that starts with a copy of the parent's conversation |
| **Token amplification** | Total tokens used by a design divided by those of a simpler one |
| **Compression ratio** | Tokens a helper read divided by tokens it returned |
| **Telephone-game loss** | Details dropped as one agent summarises for the next |
| **Fresh-context verifier (rubber duck)** | A reviewer that sees the requirement and the result, not the author's history |
| **Handoff** | Changing which agent talks to the user, usually by swapping instructions and tools |
| **Blackboard pattern** | Coordination through shared, versioned records |
| **A2A** | A protocol for giving tasks to an agent owned by someone else |
| **Agent Card** | A JSON description of an agent's skills, addresses and sign-in |
| **Artifact** | A finished product of an A2A task |

---

## Design patterns in play

- **Parallel helpers are fork-join, or map-reduce.** ✅ Independent parts, one place where results meet.
- **Separate contexts are bulkheads.** ✅ As in a ship, a flooded compartment does not sink the rest: noise in one helper stays there.
- **A hand-over is the State pattern.** ✅ The conversation object stays; its behaviour changes with the active agent.
- **Shared records are a Blackboard.** ✅ Agents meet in the data and not in a chat.
- **Author and reviewer is dual control.** ✅ The person who writes the cheque does not also approve it.
- **An A2A task resembles an actor.** 🟡 Private state, reached only by messages. Unlike a pure actor, it also has public states that others can query.

---

## Senior-level & FDE interview questions

Answer aloud before you open each one.

1. **A vice president wants a "virtual software company": six agents named product manager, architect, front end, back end, tester and security, talking in one room. What do you say?**

   <details><summary>Answer</summary>

   Ask what the names change. If all six use the same model and tools, they add hand-overs and nothing else: details get lost, each hand-over costs tokens and time, and nobody owns the result. Offer one agent with good tools and real checks (compiler, tests), read-only helpers for broad searches, and one fresh reviewer for the finished change. Then propose a test: run both designs on the same twenty tasks and compare success, cost and time.

   </details>

2. **The parent and the subagent use the same model. What is gained?**

   <details><summary>Answer</summary>

   A smaller main context, parallel work, and in the case of a reviewer an unprejudiced look. If four investigations read 40,000 tokens each, doing them in the parent leaves 160,000 tokens in front of it for the rest of the job. Four helpers return about 1,000 each. The total number of tokens goes up; every later step in the parent gets cheaper and more reliable.

   </details>

3. **Using the prices in stage 7, when is a subagent the more expensive choice?**

   <details><summary>Answer</summary>

   When little follows the investigation. In stage 7 the team cost $0.031 more up front and saved $0.0047 per later call, because each call re-reads about 46,500 fewer tokens at the cached price of $0.10 per million. Break-even is about seven calls. It moves later when the helpers' own instructions and tool lists are large, and sooner when caching is not working, since the parent would then pay 20 times as much to re-read its history.

   </details>

4. **Helpers keep missing obvious project conventions. Why?**

   <details><summary>Answer</summary>

   They start with an empty conversation. Whatever the parent learned is unknown to them unless it is in the brief or in a file they load. Put stable rules in `AGENTS.md`, and make sure your harness gives it to subagents. This is not automatic: Claude Code's built-in *Explore* and *Plan* helpers skip `CLAUDE.md` on purpose, to stay fast and cheap. Put the goal, known facts, limits and reply format in the brief. To check, read the brief as if you had just joined: could you do the job?

   </details>

5. **Two coding agents must work on the same repository at once. How do you keep it safe?**

   <details><summary>Answer</summary>

   Separate worktrees and branches; separate ports and test databases. Agree the shared types or API first and commit them. Give each agent files the other does not touch. Merge one at a time, and build and test the combination, because two changes that merge cleanly can still contradict each other. If the parts depend on each other all the time, use one agent.

   </details>

6. **Why is a fresh reviewer better than asking the author "are you sure"?**

   <details><summary>Answer</summary>

   The author's context is full of its own justifications, so agreement is the likely continuation. A fresh reviewer sees the requirement and the diff, reasons backwards from the code, and works in a short context. It still shares the model's blind spots, so tests come first. The lead should filter its findings against what the user actually asked for.

   </details>

7. **🔍 Diagnose: customers are sometimes passed between billing and technical support four times.**

   <details><summary>Answer</summary>

   Nothing in code limits transfers, and the two specialists' descriptions probably overlap. Record who has seen the question in this turn, refuse a second visit, cap the number of transfers, and send the case to a person when the cap is reached. Then read the affected conversations. Often one frequent question, such as "my payment page shows an error", belongs clearly to neither, and needs an owner.

   </details>

8. **What is the difference between MCP and A2A, and where do they meet?**

   <details><summary>Answer</summary>

   With MCP your agent uses a tool and decides every step. With A2A you give a goal to another agent, which decides its own steps, may take long and may ask questions. MCP exposes functions, A2A exposes skills and tasks. An agent can offer A2A to the outside and use MCP inside.

   </details>

9. **🔍 Diagnose: a partner's A2A agent sometimes creates two purchase orders for one request.**

   <details><summary>Answer</summary>

   The likely cause is a lost reply followed by a retry with a new `messageId`, which the partner sees as a new request. Keep the message ID the same for retries and confirm that the partner uses it to recognise repeats. Send your own reference in the message data as well, and look up existing tasks before you resend. On the partner's side, the order system itself should refuse a second order with the same reference.

   </details>

10. **Monthly model cost rose elevenfold after a multi-agent release. Where do you look?**

    <details><summary>Answer</summary>

    Break the cost down by agent and by task. Look for helpers started for trivial questions, helpers starting helpers, large tool lists loaded into every helper, reports so long that they refill the parent, and the same file read by several helpers. Repairs in order: do not delegate small tasks, limit depth and number, shorten the helpers' setup, fix the briefs, and use a cheaper model for searching if the test set shows no loss. Judge by cost per solved task, not per call.

    </details>

---

## Best practices checklist

- [ ] **Hard rule:** Start a subagent for isolated reading, parallel independent work or fresh review. Never for a job title.
- [ ] **Hard rule:** Give each one a complete brief: goal, share, known facts, limits, reply format, and what to do when nothing is found.
- [ ] **Hard rule:** Never let two agents write to the same working folder at once.
- [ ] **Hard rule:** Limit depth, number and concurrency in code.
- [ ] **Hard rule:** Give each helper a deadline, keep the results that arrived, and report what is missing.
- [ ] **Hard rule:** Check a helper's evidence in code wherever that is possible.
- [ ] **Hard rule:** Refuse repeated transfers and send stuck conversations to a person.
- [ ] **Hard rule:** Across organisations, send a token for the particular user, check ownership on every call, and validate what comes back.
- [ ] **Judgement call:** Use a fresh reviewer for changes that would be expensive to get wrong.
- [ ] **Judgement call:** Use a smaller model for searching, if your test set agrees.
- [ ] **Judgement call:** Keep A2A for agents owned by someone else.
- [ ] **Judgement call:** Compare every multi-agent design with a single agent on the same tasks before you ship it.

You can now write a brief, price a design before building it, and say when one agent is enough. All these agents worked through text and tidy tools. Chapter 08 deals with systems that offer neither: web pages, desktops and telephone calls.

---

**Previous:** [06 · Coding Agents, CLI Harnesses & Execution Sandboxes ←](06-coding-agents-harnesses-and-sandboxes.md) · **Index:** [README](README.md) · **Next:** [08 · Browser Automation, Computer Use (CUA) & Multimodal Voice Agents →](08-browser-computer-use-and-multimodal-agents.md)
