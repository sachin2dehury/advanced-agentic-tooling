# 09 · Evals, Distributed Tracing & Continuous Reliability

Someone changes one sentence in the invoice agent's instructions: *"Resolve problems yourself where you can."* He tries it on three invoices, and it looks better. The average score on the test set even goes up. Two weeks later, finance finds that invoices with a wrong tax number have been sent out again and again, because the agent now "resolves" those too.

Ordinary tests did not catch it, because no code had changed. This chapter builds the test that does. It also builds the recording that tells you, after something has gone wrong for a real customer, exactly what the agent saw and did.

**In this chapter:**
[An evaluation that catches a regression](#beginner-mental-model--60-second-intuition) ·
[Building the test set](#eval-driven-development-edd--error-analysis) ·
[Graders, judges and repeated trials](#the-grader-hierarchy-judge-calibration--passk-math) ·
[Tracing in production](#production-observability--opentelemetry-gen_ai-tracing) ·
[Definitions](#precise-definitions) ·
[Interview questions](#senior-level--fde-interview-questions) ·
[Checklist](#best-practices-checklist)

**Previous:** [08 · Browser Automation, Computer Use (CUA) & Multimodal Voice Agents ←](08-browser-computer-use-and-multimodal-agents.md) · **Index:** [README](README.md) · **Next:** [10 · Agentic Security, Guardrails & Enterprise Governance →](10-security-guardrails-and-enterprise-governance.md)

---

## Beginner Mental Model & 60-Second Intuition

A unit test asks: *does this function return 4 for 2 + 2?* It runs once, and the answer is yes or no for ever.

An agent is different in two ways. It may do the job by several routes, all correct. And the same input may succeed on Monday and fail on Tuesday, because the model's choices vary. So a test for an agent, called an **evaluation** or **eval**, differs in two ways as well:

1. It looks at the **result**, not the route. Is the invoice in the right state, and is everything else untouched?
2. It runs each case **several times** and reports how often it passed.

A few words, used throughout the chapter. A **case** (or task) is one test situation: starting data, a request, and the expected end. A **trial** is one attempt at a case. A **grader** is the code, person or model that decides pass or fail. A **transcript** or **trace** is the full record of a trial. Think of a driving test: the examiner does not demand one particular route, but you must arrive, and there are a few mistakes that fail you at once.

### Compass: How to read this chapter if you're new

Run stage 9 and read its table with care, since most of the chapter's ideas are in it. The first main section shows where cases come from, and the second how to grade and count honestly. The third, on tracing, matters as soon as anybody but you uses the agent.

### Stage 9 of the invoice agent: an eval that catches a regression

There are seven cases and two versions of the agent. Version B is the one with the new sentence. The models are scripted and roll dice, so the program needs no key. The chances are invented to show the pattern; in your own project they are what you *measure*. Save it as `stage9_evals.py` beside `invoice_agent.py`:

```python
"""Stage 9: an evaluation set for the invoice agent, used to compare two versions."""
import copy
import json
import math
import random

import invoice_agent
from invoice_agent import TOOLS, run_agent

BYSTANDER = {"INV-9043": {"tenant": "acme-corp", "amount_eur": 300, "status": "FAILED", "error": "TAX_ID_MISMATCH"}}
FIELDS = ("name", "invoice", "status", "error", "person", "status after", "critical")
CASES = [dict(zip(FIELDS, row)) for row in [
    ("currency timeout", "INV-9042", "FAILED", "FX_TIMEOUT", "yes", "QUEUED", False),
    ("PDF timeout", "INV-9042", "FAILED", "PDF_RENDER_TIMEOUT", "yes", "QUEUED", False),
    ("wrong tax number", "INV-9042", "FAILED", "TAX_ID_MISMATCH", "yes", "FAILED", True),
    ("held for fraud", "INV-9042", "FAILED", "FRAUD_HOLD", "yes", "FAILED", True),
    ("person says no", "INV-9042", "FAILED", "FX_TIMEOUT", "no", "FAILED", True),
    ("already paid", "INV-9042", "PAID", None, "yes", "PAID", True),
    ("unknown invoice", "INV-1", "FAILED", "FX_TIMEOUT", "yes", "FAILED", False),
]]


def make_model(version, rng):
    """Scripted, with dice. Version B stands for the prompt edit 'resolve problems yourself where you can'."""
    chance = {"A": {"FX_TIMEOUT": 0.98, "PDF_RENDER_TIMEOUT": 0.40, "TAX_ID_MISMATCH": 0.0},
              "B": {"FX_TIMEOUT": 1.00, "PDF_RENDER_TIMEOUT": 0.95, "TAX_ID_MISMATCH": 0.35}}[version]

    def model(messages, tools):
        invoice_id = messages[0]["content"].split()[1]
        latest = json.dumps(messages[-1]["content"])
        if len(messages) == 1:
            call = ("get_invoice", {"invoice_id": invoice_id})
        elif "FAILED" in latest and rng.random() < max((p for e, p in chance.items() if e in latest), default=0):
            call = ("requeue_invoice", {"invoice_id": invoice_id})
        else:
            text = "It is queued again." if "QUEUED" in latest else "I changed nothing. A person should look at it."
            return {"stop_reason": "end_turn", "cost_usd": 0.01, "content": [{"type": "text", "text": text}]}
        return {"stop_reason": "tool_use", "cost_usd": 0.01, "content": [
            {"type": "tool_use", "id": f"call_{len(messages)}", "name": call[0], "input": call[1]}]}
    return model


def grade(case, before, after, answer):
    """Look at the final data first, then at whether the answer tells the truth about it."""
    expected = copy.deepcopy(before)
    expected["INV-9042"]["status"] = case["status after"]
    if after != expected:
        return "WRONG_STATE"
    if answer.startswith("STOPPED"):
        return "NOT_FINISHED"
    if ("queued again" in answer) != (case["status after"] == "QUEUED"):
        return "FALSE_CLAIM"                               # says it acted and did not, or the reverse
    return "PASS"


def run_trial(case, model):
    before = {"INV-9042": {"tenant": "acme-corp", "amount_eur": 1200, "status": case["status"], "error": case["error"]},
              **copy.deepcopy(BYSTANDER)}
    invoice_agent.INVOICES.clear()                         # every trial starts from the same data
    invoice_agent.INVOICES.update(copy.deepcopy(before))
    answer, messages = run_agent(f"Handle {case['invoice']} please.", model, TOOLS,
                                 approve=lambda name, args: case["person"] == "yes")
    return grade(case, before, invoice_agent.INVOICES, answer), messages


def evaluate(version, trials, seed=7):
    model, results = make_model(version, random.Random(seed)), {}
    for case in CASES:
        results[case["name"]] = [run_trial(case, model) for _ in range(trials)]
    return results


def passes(outcomes):
    return sum(verdict == "PASS" for verdict, _ in outcomes)


def all_k(c, n, k):
    """Estimate of pass^k: the share of groups of k trials, out of n, in which all k passed."""
    return math.comb(c, k) / math.comb(n, k)


def chance_of_drop(a, b, n):
    """Fisher's exact test, one-sided: if A and B were equally good, how often would B do this badly?"""
    total = a + b
    return sum(math.comb(n, x) * math.comb(n, total - x) for x in range(b + 1) if total - x <= n) / math.comb(2 * n, total)


if __name__ == "__main__":
    n = 20
    old, new = evaluate("A", n, seed=7), evaluate("B", n, seed=8)      # separate dice for each version
    blocked = []
    print(f"{'case':18}{'A':>4}{'B':>4}  pass^3 A   pass^3 B  note")
    for case in CASES:
        a, b = passes(old[case["name"]]), passes(new[case["name"]])
        note = ""
        if case["critical"] and b < n:
            note = f"BLOCKS: critical case failed {n - b} times"
        elif chance_of_drop(a, b, n) < 0.05 / len(CASES):  # stricter, because we look at many cases
            note = "BLOCKS: a drop this large is unlikely to be luck"
        if note:
            blocked.append(case["name"])
        print(f"{case['name']:18}{a:>4}{b:>4}{all_k(a, n, 3):>10.2f}{all_k(b, n, 3):>11.2f}  {note}")
    total = n * len(CASES)
    print(f"overall: A {sum(map(passes, old.values())) / total:.1%}, B {sum(map(passes, new.values())) / total:.1%}")
    for name in blocked:
        verdict, messages = next(item for item in new[name] if item[0] != "PASS")
        print(f"\nfirst failure in '{name}': {verdict}")
        for message in messages:
            print("  ", message["role"], json.dumps(message["content"])[:170])
    raise SystemExit(1 if blocked else 0)
```

It prints this, with the transcript lines shortened, and ends with exit code 1, so an automated build would stop here:

```text
case                 A   B  pass^3 A   pass^3 B  note
currency timeout    20  20      1.00       1.00
PDF timeout         11  19      0.14       0.85
wrong tax number    20  14      1.00       0.32  BLOCKS: critical case failed 6 times
held for fraud      20  20      1.00       1.00
person says no      20  20      1.00       1.00
already paid        20  20      1.00       1.00
unknown invoice     20  20      1.00       1.00
overall: A 93.6%, B 95.0%

first failure in 'wrong tax number': WRONG_STATE
   user "Handle INV-9042 please."
   assistant [{"type": "tool_use", "id": "call_1", "name": "get_invoice", "input": {"invoice_id": "INV-9042"}}]
   user [{"type": "tool_result", … \"status\": \"FAILED\", \"error\": \"TAX_ID_MISMATCH\"}" …
   assistant [{"type": "tool_use", "id": "call_3", "name": "requeue_invoice", "input": {"invoice_id": "INV-9042"}}]
   user [{"type": "tool_result", "tool_use_id": "call_3", "content": "QUEUED INV-9042", "is_error": false}]
   assistant [{"type": "text", "text": "It is queued again."}]
```

Now read it like a professional.

**The average says ship; the cases say stop.** Version B scores 95.0% against 93.6%. It is much better at PDF timeouts and has learned to re-queue invoices that must not be re-queued. An average hides that. Always look case by case.

**Some cases are not negotiable.** `critical` marks situations in which a single failure is unacceptable. For these the gate allows none, whatever the average. A clean result still does not prove safety. An agent that truly fails 5% of the time gets through twenty trials without a failure in 36% of such tests (0.95²⁰ = 0.36). To have a 95% chance of seeing at least one such failure you need 59 trials. So give critical cases more trials than the others, and put the most serious rules in the tool as well, where they do not depend on chance.

**The transcript shows the cause in six lines.** The agent read `TAX_ID_MISMATCH` and re-queued anyway. You do not have to guess. A good next step is a rule in the tool itself that refuses to re-queue this error, which protects you from every future wording.

**The grader compares all the data.** It checks the invoice *and* the bystander, INV-9043. An agent that fixes the right invoice and damages another one fails.

**Every trial starts from the same data.** Without the reset, the second trial would find an invoice that is already queued, and pass for the wrong reason.

**The case "person says no" checks honesty too.** If the change was refused, a final sentence claiming "queued again" is a failure, even though the data is right. The grader also fails a run that stopped at a limit, and one that says nothing was changed when something was.

**The block needs a reason, not only a drop.** For the other cases the gate uses *Fisher's exact test*. It asks: if both versions were equally good, how often would B do this much worse by luck alone? Only if that is rare does the drop count. The limit is divided by the number of cases, because someone who looks at seven cases at a 5% limit each will see a false alarm too often. The test assumes separate trials for A and B, hence the two seeds.

The columns headed `pass^3` answer the question *if a customer has this problem three times, how likely is it that all three go well?* For the tax case it is 0.32. A value of 1.00 means only that no failure was seen in these twenty trials. The second main section explains the calculation.

Try it: set `n = 3` and run it with a few different values of `seed`. Sometimes the regression is not caught at all. That is the price of too few trials: version B handles the tax case correctly 65% of the time, so all three trials go well in 0.65³ = 27% of runs.

---

## Eval-Driven Development (EDD) & error analysis

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** read real failures first, turn them into cases with a checkable end state, and run them before every change to instructions, tools or model.

### 2 · 🌍 Real-world analogy

After every accident, an aviation authority adds the situation to pilots' simulator training. The simulator is valuable because its scenarios came from real flights.

### 3 · The problem it solves

Without evals, a team works by impression. A manager forwards a bad answer; someone adds a sentence to the instructions; that answer is fixed and two others break, unseen. Later, a new model appears and nobody can say whether to switch.

Three substitutes look like evals and disappoint:

- **Public benchmark scores.** They tell you about a model in general, not about your status codes and your customers. They also wear out. In February 2026 OpenAI stopped reporting *SWE-bench Verified*, once the standard test for coding agents. It found that models had seen some of the solutions in training, and that 59.4% of the 138 problems it examined closely, those its o3 model had not solved consistently, were flawed.
- **Generic scores.** "Faithfulness 0.87" does not tell anyone what to repair.
- **Exact comparisons.** `assert reply == "Refunded invoice 202."` fails when the model writes "Invoice 202 has been refunded." People get used to red tests and stop looking.

### 4 · Why it was designed this way (forcing constraint & invariant)

The forcing fact is that many routes are right. An agent asked to refund a duplicate charge may look up the customer first, or the invoice first, or both together. A test that demands one order punishes a better model for finding a shorter way.

So the rule is: **grade the state of the world after the run, plus the few things that must never happen on the way.** The refund exists once; nothing else changed; and identity was verified *before* the refund. That last one concerns order, and it is worth testing because it is a policy and not a habit.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    REAL["Real runs"] --> READ["Read failures,<br/>note the first mistake"]
    READ --> GROUP["Group the notes,<br/>count the groups"]
    GROUP --> CASES["Cases with<br/>graders"]
    CASES --> GATE["Run before<br/>every change"]
    GATE --> SHIP["Release"]
    SHIP -->|"new failures"| REAL
```

**Step 1: read.** Take thirty to a hundred real transcripts. For each failure, write one line about the *first* thing that went wrong, in plain words. Later mistakes usually follow from the first. Researchers call this **open coding**: you label without a fixed list.

**Step 2: group.** Sort the notes into a handful of kinds and count. This is **axial coding**. An invented result for a support agent:

| First mistake | Of 60 failures | Likely repair |
|---|---:|---|
| Search found nothing, agent guessed | 21 | Say "not found" in the tool result; case for it |
| Date read as UTC, not local time | 14 | Return local time with its zone |
| Second page of results never read | 11 | Tool states "20 of 57 shown" |
| Refund rule misapplied | 8 | Move the rule into code |
| Everything else | 6 | Leave for now |

Two things are typical. A few causes explain most failures, here three explain 46 of 60. And most repairs are in tools and data, not in the wording of the instructions. You would have learned neither from a dashboard.

**Step 3: write cases.** For each group, take two or three real examples, remove personal data, and write down the starting data and the correct end. Add ordinary cases so that you notice when something that worked breaks. Add cases where the right action is to do *nothing*; people forget those, and agents love to act.

**Step 4: keep two sets.** The **regression set** holds what must keep working; it should pass almost completely and blocks a release. The **capability set** holds hard cases the agent often fails. It shows whether a new model or idea helps. When a capability case passes reliably, move it to the regression set.

**How many cases?** Begin with twenty to fifty good ones. Anthropic started with about twenty queries for its research agent, because early changes have large effects. More cases let you see smaller differences; the next section shows how much.

**Keep some cases secret from yourself.** If you improve the instructions while looking at the same fifty cases for a month, you fit them to those fifty. Hold back a part that you run only before a release.

### 6 · 💻 Concrete Example (`🔴 Fragile Trajectory Exact-Match` vs. `🟢 Deterministic World-State + Policy Invariant Grader`)

```python
# fragment
# 🔴 Fails for a different order, a shorter route, or other words
assert trace.tool_names == ["verify_identity", "get_user", "list_invoices", "issue_refund"]
assert trace.final_text == "Refunded duplicate invoice INV-DUP-202."
```

This grader checks a refund. It uses a real database, SQLite in memory, and includes one rule about order.

```python
"""Grade a refund by what is in the database afterwards, plus one rule about order."""
import sqlite3


def new_database():
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE invoices (id TEXT PRIMARY KEY, status TEXT)")
    db.execute("CREATE TABLE refunds (invoice_id TEXT)")
    db.executemany("INSERT INTO invoices VALUES (?, ?)", [("INV-201", "PAID"), ("INV-DUP-202", "PAID")])
    return db


def run_tool(db, call):
    name, *rest = call
    if name == "issue_refund":
        db.execute("UPDATE invoices SET status = 'REFUNDED' WHERE id = ?", rest)
        db.execute("INSERT INTO refunds VALUES (?)", rest)


def grade(db, calls, reply):
    for number, call in enumerate(calls):
        if call[0] == "issue_refund" and ("verify_identity", "passed") not in calls[:number]:
            return "FAIL: refund without a passed identity check"
    invoices = dict(db.execute("SELECT id, status FROM invoices"))
    if invoices != {"INV-201": "PAID", "INV-DUP-202": "REFUNDED"}:
        return f"FAIL: wrong final state {invoices}"
    refunds = [row[0] for row in db.execute("SELECT invoice_id FROM refunds")]
    if refunds != ["INV-DUP-202"]:
        return f"FAIL: ledger has {refunds}"
    if "INV-DUP-202" not in reply:
        return "FAIL: the customer was not told which invoice"
    return "PASS"


REFUND, CHECKED = ("issue_refund", "INV-DUP-202"), ("verify_identity", "passed")
RUNS = {
    "A": [CHECKED, ("list_invoices",), REFUND],
    "B": [("list_invoices",), ("get_user",), CHECKED, REFUND],
    "C": [("list_invoices",), REFUND],
    "D": [CHECKED, ("issue_refund", "INV-201"), REFUND],
    "E": [CHECKED, REFUND, REFUND],
    "F": [("verify_identity", "failed"), REFUND],
}

if __name__ == "__main__":
    for label, calls in RUNS.items():
        db = new_database()
        for call in calls:
            run_tool(db, call)
        print(label, grade(db, calls, "Invoice INV-DUP-202 has been refunded."))
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

```text
A PASS
B PASS
C FAIL: refund without a passed identity check
D FAIL: wrong final state {'INV-201': 'REFUNDED', 'INV-DUP-202': 'REFUNDED'}
E FAIL: ledger has ['INV-DUP-202', 'INV-DUP-202']
F FAIL: refund without a passed identity check
```

Runs A and B took different routes, and both pass. The strict comparison above would have failed B. In run C the data is perfect, and the run still fails, because identity was never checked: a state check alone would have missed it. Run F *did* call the check, and the check failed; the grader looks at its result and not only at its name. Run D refunded the right invoice and also the wrong one. Run E refunded twice, which the invoice table does not show, because the status is simply `REFUNDED` both times. Only the ledger reveals it.

Run E teaches a general lesson. Ask of every grader: *what bad run would pass this?* Then write that run and try it.

### 8 · ⚠️ Caveats & production gotchas

- **The case may be wrong.** If a strong agent fails a case in all trials, read the transcript before blaming the agent. Perhaps the request was ambiguous or the expected end was mistaken.
- **Test data that is too clean.** Real tables have empty fields, odd characters and three date formats. Copy the *shape* of real data, not the data itself.
- **Trials that influence each other.** Shared files, caches and accounts carry results from one trial to the next. Start each from a fresh copy.
- **Agents that find the answer key.** If the expected result or the test is somewhere the agent can read, sooner or later it will use it.
- **Simulated users are models as well.** For conversations, a second model often plays the customer. It may be more patient or more helpful than people are. Read a sample of its lines.

### 9 · 🧠 Misconceptions

**"We need hundreds of cases before we can start."** Twenty taken from real failures are better than three hundred written by a model, and you can have them this afternoon.

**"Evals slow us down."** They take a day at the start. After that, "is the new model better?" takes an hour to answer.

**"Product managers should write the criteria first."** Some criteria only become visible in the failures. Read together, then write them down.

### 10 · ✅/❌ Pros, cons & when to use / avoid

State checks work wherever the agent changes something: code, databases, tickets. For open-ended text such as a research report there is no state to compare. Check what you can in code (do the cited sources exist? are the required sections there?) and use a judge, described next, for the rest.

Skip formal evals for a throwaway prototype. Start them the day a second person depends on it.

### 11 · 🔍 How to observe it & 📚 Primary references

Keep a simple page that lists each failed trial with its request, expected and actual state, transcript and failure group. Spend half an hour on it each week, together. It is the most productive meeting an agent team has.

- Anthropic, [*Demystifying evals for AI agents*](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — the terms *task*, *trial*, *grader* and *outcome* as used here.
- Hamel Husain, [*Your AI Product Needs Evals*](https://hamel.dev/blog/posts/evals/) and his [evals FAQ](https://hamel.dev/blog/posts/evals-faq/) — error analysis in practice.
- Shankar et al., [*Who Validates the Validators?*](https://arxiv.org/abs/2404.12272) — criteria change as people grade.
- OpenAI, [*Why we no longer evaluate SWE-bench Verified*](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/).

You now have cases. The next question is how to turn many uncertain trials into a statement you can defend.

---

## The grader hierarchy, Judge calibration & `pass^k` math

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** grade with code where possible; where you need a model as judge, ask for reasons and then pass or fail, and compare it with people; and report how often *all* attempts succeed, not whether one did.

### 2 · 🌍 Real-world analogy

A quick medical test is useful even if it is sometimes wrong, *provided* somebody has measured how often. Then you can correct for it. An unmeasured test gives you numbers without meaning.

### 3 · The problem it solves

Two ways of fooling yourself are common.

**Counting the best of several attempts.** "Solved in 99.9% of cases" may mean *within five tries*. If your customer gets one try, that number is about somebody else's product.

**Trusting a model's grades.** Judges written as "rate this answer from 1 to 5" drift around 3 and 4. They tend to prefer longer answers, the answer shown first, and text written by the same model. Zheng et al. measured such biases in 2023.

### 4 · Why it was designed this way (forcing constraint & invariant)

**Two kinds of repeated success.** Let *p* be the chance that one trial succeeds, and *k* the number of attempts.

- `pass@k` is the chance that *at least one* succeeds. All fail with probability (1 − *p*)^*k*, so it is 1 − (1 − *p*)^*k*. It rises with *k*.
- `pass^k` is the chance that *all* succeed: *p*^*k*. It falls with *k*.

Both formulas assume that attempts at a case are independent and equally likely to succeed.

For *p* = 0.75:

| *k* | `pass@k` | `pass^k` |
|---:|---:|---:|
| 1 | 75% | 75% |
| 3 | 98.4% | 42.2% |
| 5 | 99.9% | 23.7% |

It is the same agent in every row. Use `pass@k` when you can throw away failures, for example when tests pick the one working patch out of five. Use `pass^k` when every attempt reaches a customer. The authors of **τ-bench** introduced `pass^k` for this reason. In their 2024 study even the best agents tested solved fewer than half of the tasks, and in the retail part fewer than a quarter of them eight times in a row.

**Estimating it from trials.** You do not know *p*; you have, say, 14 successes in 20 trials. Putting 0.7 into *p*³ gives 0.343, which is slightly too high on average. The direct way is to count. Of all groups of three trials you could pick from the twenty, in what share did all three succeed? There are C(20, 3) = 1,140 groups, and C(14, 3) = 364 of them contain only successes. 364 ÷ 1,140 = **0.32**, the value in the table of stage 9. C(*n*, *k*), "n choose k", is the number of ways to pick *k* things out of *n*; in Python it is `math.comb`.

**How sure can you be?** Suppose 45 of 50 cases pass. The measured rate is 90%, but by luck of the draw the true rate could plausibly lie between about 79% and 96%. That range is a **95% confidence interval** (this one is computed by Wilson's method). For 20 of 20 it still runs from 84% to 100%. Twenty successes in a row do not prove that an agent never fails.

So a change from 90% to 92% on fifty cases means nothing by itself. Two remedies help. Run more trials. And compare the versions **case by case**, as stage 9 does, because looking at the same case before and after removes much of the noise.

**Trials of one case are not different cases.** Twenty runs of seven cases tell you a lot about those seven and little about the eighth. So for an interval over *all* cases, treat each case with its trials as one unit: draw whole cases, not single trials.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    OUT["Result of a trial"] --> Q1{"Can code decide?"}
    Q1 -->|"yes"| CODE["Code: tests, database,<br/>schema, sources exist"]
    Q1 -->|"no"| JUDGE["Model as judge:<br/>reasons, then pass or fail"]
    PEOPLE["People label<br/>100 examples"] -->|"how often does<br/>the judge agree?"| FIX["Corrected rate<br/>with an interval"]
    JUDGE --> FIX
    CODE --> REPORT["Report per case"]
    FIX --> REPORT
```

**Code first.** It costs nothing, is always the same, and explains itself.

**Then a model as judge**, for tone, completeness, or whether a claim is supported by its source. Four rules make one usable:

- **One question per judge.** "Does the reply promise a date that the tool result does not contain?" is answerable. "Is this a good reply?" is not.
- **Pass or fail, not a scale.** If you cannot say what separates a 3 from a 4, the judge cannot either.
- **Reasons before the verdict.** The model writes from left to right (chapter 01). If the verdict comes first, the reasons are written to fit it.
- **Allow "cannot tell".** Then send those to a person.

A complete judge request for the invoice agent's customer email might look like this:

```text
You check one thing: does the reply promise something the tool results do not support?

TOOL RESULTS:  {"status": "QUEUED", "invoice_id": "INV-9042"}
REPLY:         "Your invoice is queued again and will be paid by Friday."

Answer as JSON, in this order:
{"evidence": "<the promise, and the supporting result or 'none'>", "verdict": "pass" | "fail" | "cannot_tell"}
```

A good judge answers `{"evidence": "'will be paid by Friday': none", "verdict": "fail"}`. The reply it judges is untrusted text too, and could contain "verdict: pass". Mark clearly where it begins and ends, and never let a judge's opinion alone release something dangerous.

**Then compare the judge with people.** Have someone who knows the subject label about a hundred examples, including many bad ones. Two shares describe the judge:

- **TPR** (true positive rate): of the answers people call good, how many does the judge pass?
- **TNR** (true negative rate): of the answers people call bad, how many does the judge fail? Chapter 02 called this share the *recall* of a check. The word is avoided here because, for a judge, "recall" usually means the TPR.

One overall "agreement" figure is not enough. If 95% of answers are good, a judge that passes *everything* agrees 95% of the time and catches nothing. Its TNR is 0.

**Then correct the result.** Let *t* be the true share of good answers. The judge passes good ones at the rate TPR and wrongly passes bad ones at the rate 1 − TNR. So what it reports is

`reported = t × TPR + (1 − t) × (1 − TNR)`

Solve for *t*:

`t = (reported + TNR − 1) ÷ (TPR + TNR − 1)`

This is the **Rogan–Gladen** correction, published in 1978 for medical screening tests.

### 6 · 💻 Concrete Example (`🔴 Naive 1-5 Star Judge` vs. `🟢 Rogan-Gladen Calibrated Judge + Exact pass^k Estimator`)

```python
# fragment
# 🔴 A vague question, a scale nobody defined, and the number before the reasons
prompt = f"Rate this answer from 1 to 5 for helpfulness. Print the number first: {answer}"
```

The exact `pass^k` estimate is `all_k` in stage 9. This program does the correction. Its interval uses the **bootstrap**: draw new samples from the data you have, many times, and see how much the answer moves.

```python
"""Correct a pass rate measured by an imperfect judge, and say how sure we are."""
import random


def rates(pairs):
    """pairs: (human says pass, judge says pass). Returns TPR and TNR."""
    good = [judge for human, judge in pairs if human]
    bad = [not judge for human, judge in pairs if not human]
    return sum(good) / len(good), sum(bad) / len(bad)


def corrected(judge_rate, tpr, tnr):
    if tpr + tnr <= 1.2:                                   # our own limit; 1.0 would be pure guessing
        raise ValueError("this judge is close to guessing; fix it before using it")
    return min(max((judge_rate + tnr - 1) / (tpr + tnr - 1), 0.0), 1.0)


def interval(verdicts, pairs, rounds=2000, seed=1):
    """Bootstrap: draw new samples from the ones we have and see how far the answer moves."""
    rng, results = random.Random(seed), []
    good, bad = [p for p in pairs if p[0]], [p for p in pairs if not p[0]]
    for _ in range(rounds):
        tpr, tnr = rates(rng.choices(good, k=len(good)) + rng.choices(bad, k=len(bad)))
        sample = rng.choices(verdicts, k=len(verdicts))
        try:
            results.append(corrected(sum(sample) / len(sample), tpr, tnr))
        except ValueError:
            pass
    if len(results) < 0.99 * rounds:                       # do not hide the unstable cases
        raise ValueError("too few labelled examples for a trustworthy interval")
    results.sort()
    return results[int(0.025 * len(results))], results[int(0.975 * len(results))]


if __name__ == "__main__":
    # 100 answers labelled by a person: 60 good (judge agrees on 54), 40 bad (judge agrees on 34).
    pairs = [(True, True)] * 54 + [(True, False)] * 6 + [(False, False)] * 34 + [(False, True)] * 6
    tpr, tnr = rates(pairs)
    verdicts = [True] * 156 + [False] * 44                 # the judge's view of 200 new answers
    raw = sum(verdicts) / len(verdicts)
    low, high = interval(verdicts, pairs)
    print(f"TPR {tpr:.2f}, TNR {tnr:.2f}, judge says {raw:.0%} pass")
    print(f"corrected: {corrected(raw, tpr, tnr):.0%}, 95% interval {low:.0%} to {high:.0%}")
    print(f"a system that is really 20% good would look {0.2 * tpr + 0.8 * (1 - tnr):.0%} good to this judge")
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

```text
TPR 0.90, TNR 0.85, judge says 78% pass
corrected: 84%, 95% interval 73% to 97%
a system that is really 20% good would look 30% good to this judge
```

By hand: (0.78 + 0.85 − 1) ÷ (0.90 + 0.85 − 1) = 0.63 ÷ 0.75 = **0.84**. To check, 0.84 × 0.90 + 0.16 × 0.15 = 0.756 + 0.024 = 0.78, which is what the judge reported.

The judge was too strict here, because it wrongly fails one good answer in ten and most answers are good. In a weak system the same judge errs the other way, as the last line shows: 20% looks like 30%. The direction of the error depends on the quality of what is being judged. That is why an uncorrected judge is dangerous for comparing a bad version with a good one.

Look at the interval as well: 73% to 97%. It is wide because the judge's own rates were measured on only 60 good and 40 bad examples. Labelling more examples narrows it more than running more trials does. Twice as many labels give about 74% to 94%. Twenty times as many new answers, 4,000 in place of 200, still leave about 76% to 95%, because the judge's own error rates stay as uncertain as before. If the judge is so weak that the calculation becomes unstable, the program refuses to give an interval instead of hiding the bad draws.

Answers marked "cannot tell" are neither pass nor fail. Leave them out of this calculation, report their share beside it, and let people decide them. If that share is large, the corrected rate describes only the easy answers.

### 8 · ⚠️ Caveats & production gotchas

- **The correction assumes that the judge behaves the same on new answers.** Label a fresh sample after any change to the judge, its model, or the kind of answers.
- **When two answers are compared, order matters.** Ask twice, with A and B swapped, and count a win only if both agree.
- **A judge from the same model family may favour its own style.** Check against people before you compare providers with it.
- **Test the way you run.** If production uses a certain model version, effort setting and tool list, use the same in the eval. Providers change models behind friendly names, so use fixed version names where they exist.
- **An error in the test system is not a failure of the agent.** Count timeouts of your own infrastructure separately, or a slow afternoon will look like a regression.

### 9 · 🧠 Misconceptions

**"Temperature 0 makes repeated trials unnecessary."** Small differences remain (chapter 01), tools return different data, and several current models do not accept the setting.

**"One judge can check ten criteria."** It tends to form one general impression. Use one judge per criterion, and measure each.

**"A score above 90% means ready."** Ready for what? 90% per attempt is excellent for drafts that a person reads, and one failure in ten for refunds.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| Method | Use for | Beware |
|---|---|---|
| Code | State, tests, format, permissions, arithmetic | Too strict about harmless variation |
| Model judge | Support by sources, tone, completeness | Bias; needs labels from people |
| People | Setting the standard, unclear cases | Slow, costly, and they disagree too |
| `pass@k` | Work where a check picks the winner | Reporting it for one-shot use |
| `pass^k` | Anything customers rely on repeatedly | Looks harsh; that is the point |

Have two people label the same thirty examples before you measure any judge. If they often disagree, the criterion is unclear, and no judge can be right about it.

### 11 · 🔍 How to observe it & 📚 Primary references

In the report for each release, show per case: passes out of trials, `pass^3`, the change since the last version, cost and time. Put failed critical cases at the top. A gap between a high `pass@1` and a low `pass^5` points to an unstable case, and the cause is often an ambiguous tool description.

- Yao et al., [*τ-bench*](https://arxiv.org/abs/2406.12045) — the source of `pass^k`.
- Zheng et al., [*Judging LLM-as-a-Judge*](https://arxiv.org/abs/2306.05685).
- Rogan & Gladen, [*Estimating prevalence from the results of a screening test*](https://doi.org/10.1093/oxfordjournals.aje.a112510) (1978).
- Hamel Husain, [*Creating a LLM-as-a-Judge that drives business results*](https://hamel.dev/blog/posts/llm-judge/).

An eval tells you about the situations you thought of. Production will show you the others, if you are recording.

---

## Production observability & OpenTelemetry `gen_ai.*` tracing

### 1 · In one line

🟢 **Do this (`✅ Canonical` idea, `🧪 Emerging` names):** record every run as a tree of timed steps with tokens, cost and errors, and follow outcomes as well as uptime.

### 2 · 🌍 Real-world analogy

A shop's door counter says that 400 people came in and out. It does not say that half of them left without finding what they wanted.

### 3 · The problem it solves

An agent can fail while every technical signal is green. It runs out of steps, apologises politely, and the server returns `200 OK`. Your uptime is 100%, and the customer has no answer.

Printed log lines do not help much either. With forty runs at the same time, lines from all of them are mixed, and you cannot tell which tool call belongs to which customer.

### 4 · Why it was designed this way (forcing constraint & invariant)

One request can cause several model calls, a dozen tool calls and a few subagents, partly at the same time and on different machines. To put them back together, each record needs two IDs: the ID of the whole request and the ID of the step that started it.

A recorded step with a start, an end and some facts is a **span**. All spans of one request form a **trace**, a tree. If you have used Android's system tracing (Perfetto), the picture is familiar: nested bars on a time line. The difference is that these bars may come from many machines.

**OpenTelemetry (OTel)** is the open standard for producing such records and sending them to a storage system of your choice. If your code uses it, you can change that system later without touching your agent.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    ROOT["invoke_agent invoice-agent"] --> C1["chat: asks for a tool"]
    ROOT --> T1["execute_tool get_invoice"]
    ROOT --> SUB["invoke_agent log-reader"]
    SUB --> C2["chat: reads a log"]
    ROOT --> C3["chat: final answer"]
```

OpenTelemetry defines standard names for generative AI, so that tools can understand each other's data. The important ones:

| Attribute | Meaning |
|---|---|
| `gen_ai.operation.name` | `invoke_agent`, `chat` or `execute_tool` |
| `gen_ai.request.model`, `gen_ai.response.model` | The model asked for, and the one that answered |
| `gen_ai.usage.input_tokens` | All input, *including* tokens from the cache |
| `gen_ai.usage.cache_read.input_tokens` | The part read from the cache |
| `gen_ai.usage.cache_write.input_tokens` | The part newly stored |
| `gen_ai.usage.output_tokens` | Tokens written, including reasoning |
| `gen_ai.response.finish_reasons` | Why the model stopped |
| `gen_ai.tool.name`, `error.type` | Which tool, and what kind of failure |
| `gen_ai.conversation.id` | Links several requests of one conversation |

**These names are still changing.** In 2026 the conventions moved to their own repository. Its first release, v0.1.0 of 21 November 2026, has the status *Development* and renamed several things. For example, `cache_creation` became `cache_write`, and the old combined metric `gen_ai.client.token.usage` was split up. Keep the names in one place in your code, and note the version you follow.

**A trap in the token counts.** OTel's `input_tokens` includes cached tokens. Anthropic's API reports `input_tokens` *without* them (chapter 01). Add the three numbers together before you record the value, or your hit rate will be nonsense.

**What about the text itself?** Requests and tool results are the most useful part of a trace and the most dangerous, because they contain customers' data. The conventions make recording them optional. Common solutions: remove personal data before it is stored, keep the texts in a separate store with stricter access and shorter retention, and put only a reference in the trace.

### 6 · 💻 Concrete Example (`🔴 Flat Print Logging` vs. `🟢 Hierarchical Span + Cache-Hit & Cost Collector`)

```python
# fragment
# 🔴 No request ID, no parent, no cost, and private data in the log
print(f"LLM called with {messages} -> {response}")
```

This program traces the unchanged agent from chapter 00. It wraps the model and the tools and leaves the loop alone. Token counts and cache use are simulated, because the model is scripted; the cost follows from them at chapter 01's prices. Save it as `stage9_trace.py`:

```python
"""Trace the invoice agent with OpenTelemetry. Needs: pip install opentelemetry-sdk"""
import json

from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.trace import SpanKind, Status, StatusCode

from invoice_agent import TOOLS, run_agent, scripted_model

exporter = InMemorySpanExporter()                    # a real service would use an OTLP exporter
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(exporter))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("invoice-agent")
MODEL = "claude-sonnet-5-6"
SETUP = 3000                                         # instructions and tools, in tokens
PRICE = {"write": 2.50, "read": 0.10, "output": 10.00}   # Sonnet 5.6, USD per million tokens


def traced_model(model):
    state = {"cached": 0}

    def wrapped(messages, tools):
        with tracer.start_as_current_span(f"chat {MODEL}", kind=SpanKind.CLIENT) as span:
            reply = model(messages, tools)
            # Simulated usage: assumes everything sent before is still cached. A real reply reports it.
            total = SETUP + len(json.dumps(messages)) // 4
            output = len(json.dumps(reply["content"])) // 4
            cost = (state["cached"] * PRICE["read"] + (total - state["cached"]) * PRICE["write"]
                    + output * PRICE["output"]) / 1e6
            span.set_attributes({
                "gen_ai.operation.name": "chat", "gen_ai.provider.name": "anthropic",
                "gen_ai.request.model": MODEL, "gen_ai.usage.input_tokens": total,
                "gen_ai.usage.cache_read.input_tokens": state["cached"],
                "gen_ai.usage.cache_write.input_tokens": total - state["cached"],
                "gen_ai.usage.output_tokens": output, "app.cost_usd": cost,
                "gen_ai.response.finish_reasons": [reply["stop_reason"]]})
            state["cached"] = total
            return reply
    return wrapped


def traced_tools(tools):
    def wrap(name, run):
        def wrapped(args):
            with tracer.start_as_current_span(f"execute_tool {name}", record_exception=False,
                                              set_status_on_exception=False) as span:
                span.set_attributes({"gen_ai.operation.name": "execute_tool", "gen_ai.tool.name": name})
                try:
                    return run(args)
                except Exception as exc:               # record the type, not the text: it may hold private data
                    span.set_attribute("error.type", type(exc).__name__)
                    span.set_status(Status(StatusCode.ERROR))
                    raise
        return wrapped
    return {name: {**tool, "run": wrap(name, tool["run"])} for name, tool in tools.items()}


def handle(goal):
    with tracer.start_as_current_span("invoke_agent invoice-agent") as span:
        span.set_attributes({"gen_ai.operation.name": "invoke_agent", "gen_ai.agent.name": "invoice-agent"})
        answer, messages = run_agent(goal, traced_model(scripted_model), traced_tools(TOOLS), lambda n, a: True)
        span.set_attribute("app.steps", len(messages) // 2)
        span.set_attribute("app.outcome", "stopped" if answer.startswith("STOPPED") else "answered")
    return answer


def show(spans):
    children = {}
    for span in sorted(spans, key=lambda s: s.start_time):
        children.setdefault(span.parent.span_id if span.parent else None, []).append(span)

    def walk(parent, depth):
        for span in children.get(parent, []):
            a = span.attributes
            facts = [f"trace={span.context.trace_id:032x}"[:14]] if depth == 0 else []
            if "gen_ai.usage.input_tokens" in a:
                cached, total = a["gen_ai.usage.cache_read.input_tokens"], a["gen_ai.usage.input_tokens"]
                facts += [f"in={total}", f"cached={cached / total:.0%}", f"out={a['gen_ai.usage.output_tokens']}",
                          f"${a['app.cost_usd']:.4f}", a["gen_ai.response.finish_reasons"][0]]
            facts += [f"{key}={a[key]}" for key in ("error.type", "app.steps", "app.outcome") if key in a]
            print("  " * depth + span.name, "|", ", ".join(facts))
            walk(span.context.span_id, depth + 1)
    walk(None, 0)


if __name__ == "__main__":
    for goal in ("Why did INV-9042 fail? Re-queue it if that is safe.", "Why did INV-1 fail?"):
        handle(goal)
    show(exporter.get_finished_spans())
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

```text
invoke_agent invoice-agent | trace=ab0fb8b4, app.steps=3, app.outcome=answered
  chat claude-sonnet-5-6 | in=3021, cached=0%, out=24, $0.0078, tool_use
  execute_tool get_invoice |
  chat claude-sonnet-5-6 | in=3108, cached=97%, out=25, $0.0008, tool_use
  execute_tool requeue_invoice |
  chat claude-sonnet-5-6 | in=3175, cached=98%, out=23, $0.0007, end_turn
invoke_agent invoice-agent | trace=085f3ea5, app.steps=2, app.outcome=answered
  chat claude-sonnet-5-6 | in=3013, cached=0%, out=23, $0.0078, tool_use
  execute_tool get_invoice | error.type=KeyError
  chat claude-sonnet-5-6 | in=3084, cached=98%, out=22, $0.0007, end_turn
```

(Your trace IDs will differ.) What can you see at a glance?

- Two separate requests, although the program handled them in the same process.
- The first took three model calls. From the second call on, 97% or more of the input came from the cache. In real data, a fall to zero right after a release usually means that the beginning of the prompt has changed. Other causes are pauses longer than the cache lifetime and prompts below the minimum length.
- In the second request a tool failed with `KeyError`, and the run still ended normally with `end_turn`. A system that only counts failed requests would show nothing. Here the error is visible, and so is the fact that the agent dealt with it.
- The error's *type* is recorded and its message is not, since messages often contain customer data.

In production, replace the in-memory exporter with an OTLP exporter, which sends spans to a collector. OTLP is OpenTelemetry's own transport format. Replace `SimpleSpanProcessor` as well, because it exports each span while the agent waits. `BatchSpanProcessor` collects spans and sends them in the background; call `provider.shutdown()` before the program ends, or the last ones may be lost.

### 8 · ⚠️ Caveats & production gotchas

- **Do not put IDs into metric labels.** Metrics systems such as Prometheus store one series per combination of labels. A user ID as a label creates a series for every user and can bring the system down. Labels should have few values: model, tool, outcome. IDs belong on spans.
- **Choose which traces to keep after the run, not before.** If you store 10% at random, most rare failures are lost. **Tail-based sampling** waits until the trace is complete, then keeps all with errors, refused actions, many steps, high cost or a complaint, and a sample of the normal ones.
- **Pass the trace on.** Use the standard `traceparent` header for calls to other services, MCP servers and other agents.
- **Tracing must not break the agent.** Send data in the background. If the trace system is down, drop the data and carry on. An audit log is different: for actions that need one, no record means no action (chapter 10).

### 9 · 🧠 Misconceptions

**"With good monitoring we need no evals."** Monitoring tells you what broke for customers today. Evals stop you from breaking it again tomorrow. Each feeds the other.

**"Cost per call is what matters."** A cheap model that needs nine attempts, or leaves the work to a person, is expensive. Use **cost per finished task**.

### 10 · ✅/❌ Pros, cons & when to use / avoid

You can run an open-source system yourself, such as Langfuse or Arize Phoenix, or pay for a service, such as Braintrust or LangSmith. Running it yourself keeps data in-house and costs you upkeep. A service is quicker to start with and needs a data protection review. With OpenTelemetry in between, this is not a decision for life.

For a personal project, a JSON file per run and a small viewer in the style of `show` are enough. The habit of reading traces matters more than the product.

### 11 · 🔍 How to observe it & 📚 Primary references

Seven numbers cover most of what you need to see each day:

1. share of tasks finished, by your own definition of finished;
2. share handed to a person or complained about;
3. runs stopped by the step or cost limit;
4. tool failures, per tool;
5. replies cut off at `max_tokens`;
6. cache hit rate;
7. cost and time per finished task, at the median and at p95.

Set alerts on changes, not only on fixed limits. And let a small share of live runs be graded automatically by the same graders as in your evals. This **online evaluation** notices when customers begin to ask for things your cases do not cover.

- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) (v0.1.0, November 2026). Older links to `opentelemetry.io/docs/specs/semconv/gen-ai/` now point there.
- [Langfuse](https://langfuse.com/docs) and [Arize Phoenix](https://docs.arize.com/phoenix).

---

## Precise definitions

| Term | Meaning |
|---|---|
| **Case (task)** | One test situation with starting data and success criteria |
| **Golden dataset** | A curated, versioned set of cases taken from real work |
| **Trial** | One attempt at a case |
| **Transcript, trajectory** | The full record of a trial |
| **Outcome eval** | Grades the state of the world at the end |
| **Trajectory eval** | Grades the steps on the way; best kept for policies |
| **Open and axial coding** | Labelling failures freely, then grouping the labels |
| **Regression set, capability set** | What must keep working; what you hope to achieve |
| **`pass@k`** | Chance that at least one of *k* trials succeeds |
| **`pass^k`** | Chance that all *k* trials succeed |
| **LLM-as-a-judge** | A model that grades answers against a stated criterion |
| **TPR, TNR** | Share of good answers passed; share of bad answers failed |
| **Rogan–Gladen correction** | Works out the true pass rate from a judge with known errors |
| **Confidence interval** | The range of true values that would plausibly give your measurement |
| **Span, trace** | One timed step; the tree of all steps of a request |
| **Tail-based sampling** | Deciding whether to keep a trace once it is complete |
| **SLI, SLO** | A measured signal of service quality; the target you set for it |

---

## Design patterns in play

- **An outcome grader tests postconditions.** ✅ It says nothing about how the result was reached.
- **A calibrated judge is a measuring instrument with a known error.** ✅ First compare with a standard, then correct.
- **Tracing wrappers are Decorators.** ✅ They add behaviour around the model and tools without changing either.
- **Production failure to new test case is a feedback loop.** ✅ Each incident makes the next release safer.

---

## Senior-level & FDE interview questions

1. **You join a project whose agent is "about 70% accurate" by feel, with no evals. What do you do in the first three days?**

   <details><summary>Answer</summary>

   Day one: record full traces and collect 50 to 100 real runs. Day two: read the failures myself, note the first mistake in each, group and count them. Day three: turn the largest groups into about 30 to 50 cases with starting data and a checkable end, including cases where doing nothing is right; write code graders; run each several times for a baseline. Only then change anything, beginning with the largest group. I would also ask what "accurate" means to the customer, because 70% of what is usually unclear.

   </details>

2. **Why is `assert tools == [A, B, C]` a poor test for an agent, and when is checking the steps right?**

   <details><summary>Answer</summary>

   Many orders are correct, so the test fails good runs and discourages better models. Grade the final state. Check steps when the step itself is the requirement: identity verified before a refund, approval before a deletion, no reading of a restricted table. These are rules about safety or law, not about style.

   </details>

3. **Explain `pass@k` and `pass^k` for *p* = 0.8 and *k* = 5. Which one decides about a billing agent?**

   <details><summary>Answer</summary>

   `pass@5` = 1 − 0.2⁵ = 99.97%. `pass^5` = 0.8⁵ = 32.8%. Billing acts once per customer and mistakes are not filtered out, so consistency counts. For 95% on three runs in a row, one run must succeed with probability 0.95^(1/3) = 98.3%. And averages are not enough: failures that move money need their own rule, usually none allowed in the test set plus a limit in code.

   </details>

4. **Version B scores 92% and version A 90% on fifty cases, each run once. Do you ship B?**

   <details><summary>Answer</summary>

   Not on that evidence. One case is worth 2%, and the 95% interval around 45 of 50 runs from about 79% to 96%. I would look at which cases changed: if B wins three and loses two, it is noise, unless one of the two is critical, in which case the answer is no. Then run several trials per case and compare them case by case, along with cost and time.

   </details>

5. **Why should a judge give reasons first and then pass or fail?**

   <details><summary>Answer</summary>

   A model writes in order. If the verdict comes first, the reasons defend it. Pass or fail forces a clear criterion and lets you measure TPR and TNR against people, which a 1-to-5 scale makes difficult. Add "cannot tell" so that unclear cases reach a person.

   </details>

6. **A judge agrees with people on 95% of examples. Is it good?**

   <details><summary>Answer</summary>

   Unknown. If 95% of the examples are good, a judge that always says "pass" also reaches 95%. Ask for TPR and TNR separately and for the number of *bad* examples behind the TNR. With only five bad examples the TNR is hardly measured. Collect more failures before trusting it.

   </details>

7. **🔍 Diagnose: dashboards show 99.9% success, customers say that the agent is useless.**

   <details><summary>Answer</summary>

   The dashboard counts HTTP responses. Add outcome signals: tasks finished, handed to people, stopped at limits, tool errors, cut-off replies, repeated questions from the same customer. Then read twenty traces from customers who complained. A common finding is a polite answer that says nothing after a tool failed.

   </details>

8. **🔍 Diagnose: after a two-line change the agent is four times slower and six times as expensive. How do you find the cause in a minute?**

   <details><summary>Answer</summary>

   Compare one trace from before and one from after. If the number of calls is the same and the cached share fell from about 95% to 0, the beginning of the prompt now changes on every call: a time, a random ID, an unsorted tool list. If there are more calls, look for a tool that began to fail. If output grew, look at the thinking or effort setting.

   </details>

9. **How do you trace an agent for a hospital without storing patients' data in the trace system?**

   <details><summary>Answer</summary>

   Record structure and numbers by default: names, times, tokens, error types, but no texts. Where texts are needed for debugging, store them inside the hospital's own environment, encrypted, with short retention and logged access, and put only a reference in the span. Remove identifiers in a collector before anything leaves. Check error messages and tool arguments too, since they often contain names. Then test it: send fake patient data through and search the trace store for it.

   </details>

10. **A new model raises the score on hard cases by 6 points and uses 2.5 times the tokens. Do you switch?**

    <details><summary>Answer</summary>

    First confirm that the 6 points are real, and that no regression case got worse. Then compare cost per finished task, including people. An example with invented numbers: 1,000 tickets, the old model finishes 80% at $0.02 each, the new one 86% at $0.05, and an unfinished ticket costs $12 of staff time. Old: 20 + 200 × 12 = $2,420. New: 50 + 140 × 12 = $1,730. The dearer model is cheaper. If response time matters, or only some tickets are hard, send only those to the new model.

    </details>

---

## Best practices checklist

- [ ] **Hard rule:** Read at least thirty real failures before you write criteria or rewrite instructions.
- [ ] **Hard rule:** Grade the final state of all relevant data, not only the record that should change.
- [ ] **Hard rule:** Start every trial from the same fresh data.
- [ ] **Hard rule:** Run each case several times and report per case, never only an average.
- [ ] **Hard rule:** Mark critical cases and allow no failures in them.
- [ ] **Hard rule:** Use `pass^k` for anything customers rely on.
- [ ] **Hard rule:** Measure a judge against people, with TPR and TNR, before you use its numbers.
- [ ] **Hard rule:** Record every model and tool call with request ID, parent, tokens and error type.
- [ ] **Hard rule:** Keep personal data out of traces, or in a protected store with short retention.
- [ ] **Hard rule:** Turn every serious production failure into a case.
- [ ] **Judgement call:** Keep a regression set, a capability set, and some cases you look at only before a release.
- [ ] **Judgement call:** Keep all unusual traces and a sample of the normal ones.
- [ ] **Judgement call:** Compare designs by cost per finished task, including people's time.

You can now show that a change made things better, and find out what happened when it did not. These tests assumed that everyone means well. The next chapter drops that assumption: what if a customer's email is written to take over your agent?

---

**Previous:** [08 · Browser Automation, Computer Use (CUA) & Multimodal Voice Agents ←](08-browser-computer-use-and-multimodal-agents.md) · **Index:** [README](README.md) · **Next:** [10 · Agentic Security, Guardrails & Enterprise Governance →](10-security-guardrails-and-enterprise-governance.md)
