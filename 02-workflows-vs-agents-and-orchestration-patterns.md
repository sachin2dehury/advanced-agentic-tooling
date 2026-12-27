# 02 · Workflows vs. Autonomous Agents & Orchestration Patterns

Chapter 01 ended with a model that can choose a tool. This chapter asks whether it *should* be the one choosing.

If you already know that every timed-out invoice gets the same three steps, writing those steps in code is cheaper, faster and easier to test than asking a model to rediscover them each time. If you are chasing an unknown bug through a large codebase, nobody can write the steps in advance, and letting the model choose is the point. Most real systems mix the two, and the skill lies in deciding where the line goes.

**In this chapter:**
[The same job done two ways](#-beginner-mental-model--60-second-intuition) ·
[Workflows vs. agents, and compound error](#workflows-vs-autonomous-agents--compound-error-arithmetic) ·
[Six patterns](#the-six-composable-orchestration-patterns) ·
[Surviving crashes and waiting for people](#orchestration-runtimes-under-the-hood-langgraph-temporal--thin-sdk-loops) ·
[Definitions](#precise-definitions) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

**Previous:** [01 · LLM Inference, KV Cache & Tool-Calling Internals ←](01-llm-inference-and-tool-calling-internals.md) · **Index:** [README](README.md) · **Next:** [03 · Context Engineering, Compaction & Memory Architectures →](03-context-engineering-and-memory-architectures.md)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Ask one question about any system that uses a model: **who picks the next step, your code or the model?**

- Your code picks it: this is a **workflow**. The model does a job inside a step, such as classifying a message or writing a paragraph.
- The model picks it: this is an **agent**. Your code supplies the tools and the limits.

A workflow is like a train on rails and an agent like a car with a driver. The train cannot leave its route, which is a strength when the route is known and useless when it is not.

### Compass: How to read this chapter if you are new

Run the example below, then read the section on compound error and the six patterns. The last main section, on LangGraph and Temporal, matters once a job must survive a crash or wait hours for a person. You can leave it until then.

### Stage 2 of the invoice agent: put the known part on rails

In chapter 00 the agent made three model calls to handle a timeout. But we understand that case completely. So we write it as a workflow, and keep the agent for failures we have not seen before. Save this next to `invoice_agent.py` as `stage2_workflow.py`:

```python
"""Stage 2: the same job as a fixed workflow, falling back to the agent when it is unsure."""
from invoice_agent import INVOICES, TOOLS, get_invoice, requeue_invoice, run_agent, scripted_model

SAFE_TO_RETRY = {"FX_TIMEOUT", "PDF_RENDER_TIMEOUT"}
model_calls = 0


def write_reply(invoice_id, error):
    """The only step that needs a language model: turn a code into a sentence."""
    global model_calls
    model_calls += 1
    return f"{invoice_id} failed with {error}, a temporary fault. It has been queued again."


def counted_model(messages, tools):
    global model_calls
    model_calls += 1
    return scripted_model(messages, tools)


def handle(invoice_id, approve):
    invoice = INVOICES[invoice_id]
    if invoice["status"] != "FAILED":
        return "workflow", f"{invoice_id} is {invoice['status']}; nothing to do."
    if invoice["error"] in SAFE_TO_RETRY:                      # the branch is ordinary code
        if not approve("requeue_invoice", {"invoice_id": invoice_id}):
            return "workflow", "A person declined the re-queue."
        requeue_invoice({"invoice_id": invoice_id})
        if INVOICES[invoice_id]["status"] != "QUEUED":         # check the result, not the claim
            return "workflow", "Re-queue did not take effect; escalate."
        return "workflow", write_reply(invoice_id, invoice["error"])
    answer, _ = run_agent(f"Why did {invoice_id} fail?", counted_model, TOOLS, approve)
    return "agent", answer


if __name__ == "__main__":
    for error in ("FX_TIMEOUT", "TAX_ID_MISMATCH"):
        INVOICES["INV-9042"].update(status="FAILED", error=error)
        model_calls = 0
        route, answer = handle("INV-9042", approve=lambda name, args: True)
        print(f"{error}: route={route} model_calls={model_calls} -> {answer}")
```

```text
FX_TIMEOUT: route=workflow model_calls=1 -> INV-9042 failed with FX_TIMEOUT, a temporary fault. It has been queued again.
TAX_ID_MISMATCH: route=agent model_calls=2 -> This failure is not a timeout, so a person should look at it.
```

The timeout now takes one model call instead of three, and only to write a sentence. (A fixed template would do; the call stands for any small language task.) It cannot forget to look at the invoice, because looking is a line of code. It checks the status after the change instead of trusting a claim. And you can test every branch with ordinary unit tests.

The tax problem is one the workflow does not recognise, so it hands over to the agent, which reads the invoice and passes it to a person. In the real system you would watch what the agent does with unfamiliar cases. When the same one keeps returning, you move it onto the rails too. That is how many good systems grow: the agent explores, and the workflow absorbs what it learns.

Try removing `"FX_TIMEOUT"` from `SAFE_TO_RETRY`. The timeout then goes to the agent, which reaches the same result in three model calls.

---

## Workflows vs. Autonomous Agents & Compound Error Arithmetic

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** use a workflow with checks when you know the steps. Use an agent when each step depends on what the last one found, and give it limits on steps, money and repetition.

### 2 · 🌍 Real-world analogy

A watchmaker's apprentice fits each of 15 gears correctly 95% of the time. If nobody looks until the case is closed, fewer than half the watches run. If someone inspects after each gear and faulty ones are refitted, nearly all of them do. The apprentice did not improve. The process did.

### 3 · The problem it solves

A common first design is one large prompt, 25 tools and a loop that runs until the model says it is done. On a task with a fixed procedure, three things go wrong:

- **It looks better in demos than in use.** Demos are short. Real runs have more steps, and each unchecked step is another chance to go wrong.
- **It can spin.** A tool returns an unclear error, and the model tries nearly the same call again and again, paying for the whole conversation each time.
- **Its response time is unpredictable.** Most requests take three seconds, and one in a hundred takes ninety. Users notice the ninety.

### 4 · Why it was designed this way (forcing constraint & invariant)

A mistake early in a run is not just one mistake. The wrong value goes into the context, and every later step reads it as fact.

Let us put numbers on that and see what a check buys you. Suppose each step is right with probability *p* = 0.95, so it is wrong with probability 0.05. After each step, a check notices a share *r* of the mistakes and lets the model try again, up to two more times. (The share of real problems a check notices is called its **recall**.)

For one step with a check that notices 90% of mistakes:

- right on the first try: 0.95
- wrong but noticed: 0.05 × 0.9 = 0.045, so we try again
- right on the second try: 0.045 × 0.95 = 0.0428
- noticed twice, right on the third try: 0.045 × 0.045 × 0.95 = 0.0019

Together that is 0.9947 per step. Over 15 steps:

| Design | One step right | All 15 right |
|---|---:|---:|
| No checks | 0.95 | 0.95¹⁵ = 46.3% |
| Check notices 90% of mistakes, two retries | 0.9947 | 92.3% |
| Check notices every mistake, two retries | 0.999875 | 99.8% |

The first check you add does most of the work, even though it is imperfect. The formula is `step = p × (1 + εr + (εr)²)`, where ε = 1 − *p*.

It assumes that mistakes are independent and that a retry has the same chance as the first try. In practice a model often repeats the same mistake, so give it the check's error message and not just "try again". Checks can also reject correct work, which costs retries.

What makes a good check? Something that can decide without a model: a compiler, a test, a schema, a database constraint, or asking the database to plan a query without running it (`EXPLAIN`). Each is fast and gives the same answer every time. Using a second model as judge is slower, and it may share the first model's blind spots. Keep it for qualities no program can test, such as tone.

**The rule for loops:** every round must use up part of a fixed budget *and* either make progress or be stopped. Without that rule a loop has no guaranteed end.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    IN["Task and budget"] --> LOOP{"Steps and money left?"}
    LOOP -->|"no"| HALT["Return what is known<br/>and tell a person"]
    LOOP -->|"yes"| DECIDE["Model proposes a tool call<br/>or an answer"]
    DECIDE -->|"tool call"| REP{"Same call made before?"}
    REP -->|"yes"| WARN["Refuse and say why"]
    WARN --> LOOP
    REP -->|"no"| RUN["Run it, add the result"]
    RUN --> LOOP
    DECIDE -->|"answer"| CHECK{"Does the answer<br/>pass the check?"}
    CHECK -->|"no"| LOOP
    CHECK -->|"yes"| DONE["Finished"]
```

The loop from chapter 00 had a budget. Two parts are new.

The **repeat detector** remembers each tool name with its arguments. To compare reliably, it writes the arguments as JSON with sorted keys and takes a fingerprint (a hash), so `{"a":1,"b":2}` and `{"b":2,"a":1}` count as the same call. A repeat gets an error result telling the model to try something else.

The **exit check** runs when the model says it is finished. Are the tests passing? Does every source quoted in the answer exist? Is the invoice really queued? If not, the reason goes back into the conversation and the loop continues.

### 6 · 💻 Concrete Example (`🔴 Unbounded Spin Loop` vs. `🟢 Bounded Verified Agent Harness`)

```python
# fragment
# 🔴 No step limit, no cost limit, no repeat detector, and it believes "done"
async def run_unbounded_agent(llm, tools, prompt: str) -> str:
    messages = [{"role": "user", "content": prompt}]
    while True:
        reply = await llm.chat(messages)
        if not reply.tool_calls:
            return reply.text
        for call in reply.tool_calls:
            messages.append(await tools.invoke(call))
```

The repaired version uses four prepared turns, so you can see each protection act. In the second turn the "model" repeats itself; in the third it invents a reference number.

```python
# 🟢 Budget limit, repeat detector and exit check, plus the reliability arithmetic
from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass, field
from typing import Any, Callable, Dict, List, Optional, Tuple


def effective_pipeline_reliability(
    step_accuracy: float, num_steps: int, gate_retries: int = 0, gate_recall: float = 1.0
) -> float:
    """P(all steps right) when a check catches a share of mistakes and allows retries."""
    caught = (1.0 - step_accuracy) * gate_recall      # wrong, noticed, so tried again
    step_ok = step_accuracy * sum(caught ** attempt for attempt in range(gate_retries + 1))
    return round(step_ok ** num_steps, 4)


@dataclass
class LoopBudget:
    max_steps: int = 6
    max_cost_usd: float = 0.25
    spent_steps: int = 0
    spent_cost_usd: float = 0.00


@dataclass(frozen=True)
class SimulatedTurn:
    proposed_tool: Optional[Tuple[str, Dict[str, Any]]]
    final_answer: Optional[str]
    turn_cost_usd: float


@dataclass(frozen=True)
class HarnessTraceRow:
    step: int
    event: str
    cumulative_usd: float
    verdict: str


def canonical_action_digest(tool_name: str, tool_args: Dict[str, Any]) -> str:
    payload = json.dumps({"tool": tool_name, "args": tool_args}, sort_keys=True)
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()[:12]


def run_bounded_verified_loop(
    scripted_turns: List[SimulatedTurn],
    tool_fn: Callable[[str, Dict[str, Any]], str],
    exit_gate_fn: Callable[[str, List[str]], Optional[str]],
    budget: LoopBudget,
) -> Tuple[str, List[HarnessTraceRow]]:
    seen_action_counts: Dict[str, int] = {}
    verified_observations: List[str] = []
    trace_rows: List[HarnessTraceRow] = []

    for turn in scripted_turns:
        if budget.spent_steps >= budget.max_steps or (budget.spent_cost_usd + turn.turn_cost_usd) > budget.max_cost_usd:
            trace_rows.append(HarnessTraceRow(budget.spent_steps, "BUDGET_TRIPPED", budget.spent_cost_usd, "HALTS_SAFELY"))
            return "PARTIAL_ESCALATION: Budget ceiling reached", trace_rows

        budget.spent_steps += 1
        budget.spent_cost_usd = round(budget.spent_cost_usd + turn.turn_cost_usd, 4)

        if turn.proposed_tool is not None:
            t_name, t_args = turn.proposed_tool
            digest = canonical_action_digest(t_name, t_args)
            seen_action_counts[digest] = seen_action_counts.get(digest, 0) + 1
            if seen_action_counts[digest] >= 2:
                trace_rows.append(
                    HarnessTraceRow(budget.spent_steps, f"CYCLE_BLOCKED:{t_name}", budget.spent_cost_usd, "INJECT_CIRCUIT_BREAKER_ERROR")
                )
                continue
            obs = tool_fn(t_name, t_args)
            verified_observations.append(obs)
            trace_rows.append(HarnessTraceRow(budget.spent_steps, f"TOOL_OK:{t_name}", budget.spent_cost_usd, obs))
            continue

        candidate_answer = turn.final_answer or ""
        gate_failure = exit_gate_fn(candidate_answer, verified_observations)
        if gate_failure is not None:
            trace_rows.append(HarnessTraceRow(budget.spent_steps, "EXIT_GATE_REJECTED", budget.spent_cost_usd, gate_failure))
            continue

        trace_rows.append(HarnessTraceRow(budget.spent_steps, "EXIT_GATE_PASSED", budget.spent_cost_usd, "COMPLETED"))
        return candidate_answer, trace_rows

    return "EXHAUSTED_SCRIPT", trace_rows


if __name__ == "__main__":
    print("Unverified 15-step @ 95%:", effective_pipeline_reliability(0.95, 15, gate_retries=0))
    print("Gated (R=2, recall=90%) 15-step @ 95%:", effective_pipeline_reliability(0.95, 15, gate_retries=2, gate_recall=0.90))
    print("Gated (R=2, recall=100%) 15-step @ 95%:", effective_pipeline_reliability(0.95, 15, gate_retries=2, gate_recall=1.00))

    turns = [
        SimulatedTurn(("run_sql", {"query": "SELECT status FROM invoices WHERE id=42"}), None, 0.03),
        SimulatedTurn(("run_sql", {"query": "SELECT status FROM invoices WHERE id=42"}), None, 0.03),  # same call again
        SimulatedTurn(None, "Invoice 42 is PAID (verified: REF-999).", 0.03),  # REF-999 is invented
        SimulatedTurn(None, "Invoice 42 is PAID (status=PAID).", 0.03),        # supported by the row
    ]
    final_out, trace = run_bounded_verified_loop(
        scripted_turns=turns,
        tool_fn=lambda name, args: "row: id=42, status=PAID",
        exit_gate_fn=lambda ans, obs_list: (
            "Uncited REF code in answer" if "REF-" in ans and not any("REF-" in item for item in obs_list) else None
        ),
        budget=LoopBudget(max_steps=6, max_cost_usd=0.20),
    )
    print("Result:", final_out)
    for row in trace:
        print(row)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

The first three lines print 0.4633, 0.923 and 0.9981, matching the table above. Then:

| Step | What the model did | What the harness did | Spent |
|---:|---|---|---:|
| 1 | Asked for the invoice row | Ran the query | $0.03 |
| 2 | Asked for exactly the same row | Refused: repeated call | $0.06 |
| 3 | Answered, citing `REF-999` | Rejected: no result contains that reference | $0.09 |
| 4 | Answered from the row it had read | Accepted | $0.12 |

In a real loop, the refusals in steps 2 and 3 go back to the model as messages. The script leaves that out to stay short. Its exit check is also weak: it only asks whether a reference was seen at all. A real one would compare the reference and the status in the answer with the row itself.

### 8 · ⚠️ Caveats & production gotchas

- **Some repeats are legitimate.** Asking "is the build finished?" every minute uses identical arguments. Mark such tools as pollable, and set a minimum wait between calls. The same goes for running the tests again after an edit, or reading an invoice again after changing it: the arguments are the same but the world is not. Clear the list of seen calls whenever a tool changes something.
- **Stopping abruptly wastes the work.** One step before the limit, tell the model: *"This is your last step. Report what you found and what is still open."*
- **Limit the clock as well.** Steps and money do not catch a tool that hangs. Give every tool a timeout and the whole run a deadline.
- **A budget needs an owner.** Decide who is told when a run stops early. A silent partial result is worse than a visible failure.

### 9 · 🧠 Misconceptions

**"More autonomy is more advanced."** Autonomy is something you pay for in cost, delay and testing effort. It is worth it when you cannot describe the steps in advance.

**"A second model can check just as well as a test."** It can check things a test cannot, but it is slower, costs money and can be wrong in the same way. Use real tests wherever they exist.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Choose a **workflow** when the procedure is known, when an auditor must see fixed steps, or when users are waiting and you need a predictable response time. Choose an **agent** when inputs vary so much that you cannot list the steps, as in debugging or open research, *and* you have a way to check the result.

If you are unsure, build the workflow first. Its failures will show you exactly which decision needs a model.

### 11 · 🔍 How to observe it & 📚 Primary references

Chart the number of steps per run. A healthy agent has a spread with most runs well under the limit. A second peak exactly *at* the limit means runs are getting stuck and being cut off. Also count refused repeats and rejected answers.

- Anthropic, [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents) — the source of the workflow and agent distinction used here.
- Dziri et al., [*Faith and Fate: Limits of Transformers on Compositionality*](https://arxiv.org/abs/2305.18654) — how accuracy falls as problems need more combined steps.

"Use a workflow" still leaves open which kind. Six shapes cover most of what people build.

---

## The Six Composable Orchestration Patterns

### 1 · In one line

🟢 **Do this (`✅ Canonical`):** pick the simplest pattern that fits each part of the job. Anthropic's essay describes five workflow patterns and the agent loop; most systems combine two or three.

### 2 · 🌍 Real-world analogy

A hospital uses all of them. A triage nurse sends you to the right department (*routing*). An X-ray is followed by a report and then a cast (*chaining*). Blood tests and a scan run at the same time (*parallel*). A lead surgeon decides which specialists are needed once the scan is in (*orchestrator and workers*). A pharmacist sends a prescription back until the dose is right (*evaluator and optimiser*).

### 3 · The problem it solves

One enormous prompt that sorts, analyses, writes and reviews has to hold all its instructions in attention at once. Every request pays for the most capable model, and everything happens one step at a time. Splitting the job lets each part have a short prompt, a suitable model and its own test.

Here are the six, using work you might meet around invoices and code.

**1. Prompt chaining.** Fixed steps in order, with checks between them. *Write a database query, have the database validate it, run it, then summarise the result.* The total time is the sum of the steps. Use it when a task divides cleanly into stages.

**2. Routing.** A quick first step sorts the request, and each kind gets its own handling. *Refund questions go one way, bug reports another, and simple questions to a small, cheap model.*

The saving can be large. Take 100 requests of 1,000 input and 300 output tokens, at the December 2026 prices from chapter 01. Sending all of them to Claude Opus 5.6 costs 100 × $0.0100 = **$1.00**. Now let Haiku 5.5 sort them (about $0.0001 each), and suppose it can answer 70 of them itself ($0.00025 each). The total is $0.011 + $0.018 + 30 × $0.01 = **$0.33**. But if the router sends hard questions to the small model, you save money by giving bad answers. Measure the routing separately, and send uncertain cases to the stronger model.

**3. Parallelisation.** Independent parts run at the same time. In *sectioning* the parts differ: one call checks security, another checks style. In *voting* the same task runs several times and you compare the answers. The time is that of the slowest part; the cost is the sum of all parts. A common use in chat is to run a safety check alongside the reply. If the content could be harmful, hold the reply back until the check passes; running them together still saves time. Showing the text at once and stopping if the check objects is faster, but nothing already on the screen can be taken back.

**4. Orchestrator and workers.** A lead model looks at the task and decides what the parts are, workers do them, and the results are merged. *Find every file that uses the old login function, then update each one.* This differs from sectioning in one respect: you cannot list the parts until the task arrives.

**5. Evaluator and optimiser.** One step produces, another judges against clear criteria, and the first revises. It suits work where judging is easier than getting it right first time, such as a translation with strict terminology.

**6. The agent loop.** The model chooses each step until done, as in chapter 00. It is the most flexible, and its cost varies most.

### 4 · Why it was designed this way (forcing constraint & invariant)

The first two choices, chaining and routing, follow from knowing the steps. The step from sectioning to orchestrator depends on *when* you learn what the parts are: before the request, or after looking at it. The evaluator depends on whether you can state what "good" means.

One rule keeps the parallel patterns healthy: **each worker receives only its own part of the job and returns a short, structured result.** It does not see the other workers' notes. That keeps every context small, and it stops one worker's confusion from spreading. The cost is that workers cannot coordinate, so tasks whose parts depend on each other are a poor fit.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    TASK["Task"] --> ORCH["Lead model lists the parts"]
    ORCH --> W1["Worker: part A"]
    ORCH --> W2["Worker: part B"]
    W1 --> SYN["Merge the results"]
    W2 --> SYN
    SYN --> CRIT{"Meets the criteria?"}
    CRIT -->|"no: list of defects"| OPT["Revise those defects"]
    OPT --> CRIT
    CRIT -->|"yes, or out of rounds"| OUT["Result"]
```

The diagram joins patterns 4 and 5. Three details decide whether it works:

- **Limit how many workers run at once.** A **semaphore** is a counter that lets at most *n* tasks proceed; Kotlin's coroutines library has one too. Without it, 85 workers send 85 requests at the same moment and the provider answers `429 Too Many Requests`.
- **Limit how many parts the lead may create.** Otherwise one odd input can produce hundreds.
- **Ask the judge for defects, not a score.** "Score: 7/10" gives the reviser nothing to act on. "`billing.py`: still imports the old library" does.

### 6 · 💻 Concrete Example (`🔴 Monolithic Mega-Prompt` vs. `🟢 Async Orchestrator-Workers + Evaluator-Optimizer`)

```python
# fragment
# 🔴 One prompt has to find, rewrite and review everything
async def monolithic_migration(llm, repo_snapshot: str) -> str:
    return await llm.complete(
        f"Find every service using AuthV1 in {repo_snapshot}, rewrite all of them to AuthV2, "
        "check for security bugs, and make sure zero deprecated imports remain."
    )
```

This program moves three small files from `AuthV1` to `AuthV2`. Ordinary functions stand in for the models. The worker leaves an old import behind on purpose, so the judge has something to find.

```python
# 🟢 A lead lists the parts, workers run together, a checker sends defects back
from __future__ import annotations

import asyncio
from dataclasses import dataclass
from typing import Dict, List, Tuple


@dataclass(frozen=True)
class SubtaskSpec:
    module_name: str
    migration_goal: str


@dataclass(frozen=True)
class RubricEvaluation:
    passed: bool
    defects: List[str]


async def orchestrator_plan(changed_api: str, repo_files: Dict[str, str]) -> List[SubtaskSpec]:
    """Dynamically discovers only modules referencing the deprecated symbol."""
    return [
        SubtaskSpec(module_name=mod, migration_goal=f"Migrate {mod} to {changed_api}")
        for mod, source in sorted(repo_files.items())
        if "AuthV1" in source
    ]


async def execute_worker(
    spec: SubtaskSpec, source_code: str, semaphore: asyncio.Semaphore
) -> Tuple[str, str]:
    async with semaphore:
        await asyncio.sleep(0.001)  # Simulates parallel network I/O to worker model
        # Pass 1 worker upgrades call site, intentionally leaving legacy import to test Evaluator!
        migrated = source_code.replace("AuthV1.verify(", "AuthV2.verify_token(")
        return spec.module_name, migrated


def evaluate_against_rubric(merged_patches: Dict[str, str]) -> RubricEvaluation:
    defects: List[str] = []
    for mod, code in sorted(merged_patches.items()):
        if "import AuthV1" in code:
            defects.append(f"{mod}: leftover deprecated 'import AuthV1'")
        if "AuthV2.verify_token(" not in code:
            defects.append(f"{mod}: missing 'AuthV2.verify_token(' call")
    return RubricEvaluation(passed=(len(defects) == 0), defects=defects)


def optimizer_repair(merged_patches: Dict[str, str], defects: List[str]) -> Dict[str, str]:
    repaired = dict(merged_patches)
    for defect in defects:
        target_mod = defect.split(":")[0]
        repaired[target_mod] = repaired[target_mod].replace("import AuthV1", "import AuthV2")
    return repaired


async def run_orchestrated_migration(
    repo_files: Dict[str, str], max_parallel: int = 4, max_eval_rounds: int = 3, max_subtasks: int = 20
) -> Tuple[Dict[str, str], List[str]]:
    audit_log: List[str] = []
    subtasks = await orchestrator_plan("AuthV2", repo_files)
    if len(subtasks) > max_subtasks:
        raise RuntimeError(f"{len(subtasks)} parts planned, limit is {max_subtasks}")
    audit_log.append(f"ORCHESTRATOR: planned {len(subtasks)} dynamic worker(s): {[s.module_name for s in subtasks]}")

    sem = asyncio.Semaphore(max_parallel)
    worker_pairs = await asyncio.gather(
        *(execute_worker(spec, repo_files[spec.module_name], sem) for spec in subtasks)
    )
    patches: Dict[str, str] = dict(worker_pairs)

    for round_idx in range(1, max_eval_rounds + 1):
        verdict = evaluate_against_rubric(patches)
        if verdict.passed:
            audit_log.append(f"EVALUATOR_ROUND_{round_idx}: PASSED (0 defects)")
            break
        audit_log.append(f"EVALUATOR_ROUND_{round_idx}: FAILED -> {verdict.defects}")
        if round_idx == max_eval_rounds:
            raise RuntimeError(f"Not accepted after {round_idx} round(s): {verdict.defects}")
        patches = optimizer_repair(patches, verdict.defects)

    return patches, audit_log


if __name__ == "__main__":
    sample_repo = {
        "billing.py": "import AuthV1\ndef charge(tok): return AuthV1.verify(tok)",
        "health.py": "def ping(): return 'ok'",
        "orders.py": "import AuthV1\ndef place(tok): return AuthV1.verify(tok)",
    }
    final_patches, log_entries = asyncio.run(run_orchestrated_migration(sample_repo))
    for entry in log_entries:
        print(entry)
    print("Patched modules:", sorted(final_patches.keys()))
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

```text
ORCHESTRATOR: planned 2 dynamic worker(s): ['billing.py', 'orders.py']
EVALUATOR_ROUND_1: FAILED -> ["billing.py: leftover deprecated 'import AuthV1'", "orders.py: leftover deprecated 'import AuthV1'"]
EVALUATOR_ROUND_2: PASSED (0 defects)
Patched modules: ['billing.py', 'orders.py']
```

The lead found that only two of the three files use the old library, so `health.py` was never touched. The two workers ran together. The judge named the file and the fault, the reviser fixed just that, and the second round passed. If the last permitted round still finds defects, the program raises an error and does not hand back patches as if they were finished. Try `max_eval_rounds=1`. It also refuses a plan with more than `max_subtasks` parts; the semaphore alone limits only how many run at once.

### 8 · ⚠️ Caveats & production gotchas

- **Votes from the same model are not independent.** Ask one model the same question five times and it tends to make the same mistake five times. Different instructions, different information or different models give votes that mean more.
- **Revision can go in circles.** Round two fixes A and breaks B; round three fixes B and breaks A. Give the reviser the earlier defects as well, and stop after two or three rounds.
- **The merge step is where facts get lost.** Ask workers for fixed fields with sources, so the merger does not have to interpret prose.

### 9 · 🧠 Misconceptions

**"Routing needs the best model, or it will misroute."** Choosing from a fixed list is an easy task. Small models usually do it well. Check that on your own examples.

**"Evaluate means asking 'are you sure?'"** Huang et al. found that models asked to reconsider without any new information often do not improve, and sometimes change right answers to wrong ones. Improvement needs outside evidence: a test result, a rule list, a source document.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| What you know about the task | Pattern |
|---|---|
| The stages, always the same | Chaining |
| A few distinct kinds of request | Routing |
| Independent parts, known in advance | Parallel sectioning |
| Parts that depend on the input | Orchestrator and workers |
| Clear criteria, hard to meet first time | Evaluator and optimiser |
| Very little; each step depends on the last | Agent loop |

More calls mean more tokens. Compare designs by **cost per finished task**, not cost per call. Three calls that succeed 99% of the time beat one that needs a person to redo a third of its work.

### 11 · 🔍 How to observe it & 📚 Primary references

Record a start and end time for every worker, as a trace with one entry (a *span*) per step. Add up the workers' times and divide by the elapsed time: with four workers, a result near 4 means they really ran together, and near 1 means something is making them queue.

- Anthropic, [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents).
- Madaan et al., [*Self-Refine*](https://arxiv.org/abs/2303.17651), and Huang et al., [*Large Language Models Cannot Self-Correct Reasoning Yet*](https://arxiv.org/abs/2310.01798) — read together, they show when revision helps and when it does not.

All of this assumed that the program keeps running until the job is done. Long jobs do not get that luxury.

---

## Orchestration Runtimes Under the Hood: LangGraph, Temporal & Thin SDK Loops

### 1 · In one line

🟠 **Depends:** a plain loop is enough for short jobs. Add saved state (LangGraph) when a run must pause for people or be resumed, and durable execution (Temporal) when it must survive crashes without repeating paid or risky work.

### 2 · 🌍 Real-world analogy

A plain loop is a phone call: if the line drops, you start again. LangGraph is a game that saves at the end of each room. Temporal is a ship's log: a new captain reads what has already happened and continues from the last entry.

If you know Android's **WorkManager**, you know the need. Work that must finish even if the process dies has to be recorded somewhere outside the process. One warning about words: Temporal's *Activity* means "one unit of work with side effects". It has nothing to do with an Android `Activity`.

### 3 · The problem it solves

Three things break a loop that lives only in memory:

1. **Waiting for a person.** Approval takes four hours. Your server restarts for a new release after one. The conversation is gone.
2. **A crash halfway.** Ten model calls cost $3.40 and one of them charged a card. The process runs out of memory at step 11. If you start again, you pay again and may charge the card twice.
3. **Two parallel steps writing the same field.** Each replaces a shared list with its own version, and one result disappears.

### 4 · Why it was designed this way (forcing constraint & invariant)

**LangGraph** describes your program as a graph. **Nodes** are functions, **edges** say what runs next, and a shared **state** object is passed along. It runs in rounds called **supersteps**, an idea from Google's Pregel system:

1. Find the nodes that are ready.
2. Run them together. Each sees the same *unchanged* copy of the state and returns only its changes.
3. When all have finished, merge the changes and save a **checkpoint**, a copy of the state under a conversation ID.

Merging raises a question: if two nodes both return `notes`, which one wins? You answer it by attaching a **reducer** to the field, a function that combines the old and new values. `operator.add` joins lists. Without a reducer, two writes to one field in the same round raise `InvalidUpdateError` instead of quietly losing one.

**Temporal** separates your program into two kinds of code. A **Workflow** decides what happens next. **Activities** do things: call a model, run a tool, write to a database. Temporal's server records each finished Activity and its result in an **event history**.

After a crash, a new worker runs the Workflow function *again from its first line*. Whenever it reaches an Activity that already finished, Temporal returns the recorded result instead of running it. Within moments the function is back where it stopped, with all its variables restored. This is **replay**.

Replay works only if the Workflow makes the same decisions every time it runs with the same history. That is the rule everyone meets first: **no clocks, random numbers, file access or network calls directly in Workflow code.** They belong in Activities, or in Temporal's own replacements, such as `workflow.now()` and `workflow.uuid4()`. On replay Temporal compares the *sequence of requests* the Workflow makes (start this Activity, set this timer) with the history, and stops with a non-determinism error if they differ. A clock that merely changes a local variable may go unnoticed until the day it changes a branch, so do not rely on the error to find every mistake.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    subgraph LG["LangGraph: save after each round"]
        SNAP["State"] --> NA["Node A"]
        SNAP --> NB["Node B"]
        NA --> BAR["Merge with reducers,<br/>save a checkpoint"]
        NB --> BAR
    end
    subgraph TMP["Temporal: replay from history"]
        HIST["History: Activity 1 done,<br/>Activity 2 done"] --> WFC["Run the Workflow again;<br/>1 and 2 return saved results"]
        WFC --> ACT3["Activity 3 really runs"]
    end
```

| | Plain loop | Typed SDK (PydanticAI, Agents SDKs) | LangGraph | Temporal |
|---|---|---|---|---|
| After a crash | Start again | Start again, unless you add storage | Continue after the last saved round | Continue after the last finished Activity |
| Waiting for a person | Build it yourself | Mostly build it yourself | `interrupt()` and resume | Signals with `workflow.wait_condition` |
| Going back to an earlier state | Build it yourself | Build it yourself | Built in | Reset to an earlier event |
| Main effort | None | Learning the library | Thinking in rounds and reducers | Running a service and obeying replay rules |

PydanticAI's particular strength is testing: database clients and settings are passed to tools through a typed `RunContext`, so a test can pass fakes. Restate is another durable-execution system with goals similar to Temporal's.

They can be combined. A common design uses Temporal for the long job and a plain SDK call inside each Activity.

### 6 · 💻 Concrete Example (`🔴 Shared-State Clobber & Non-Deterministic Crash` vs. `🟢 Mini BSP + Replay Engine`)

```python
# fragment
# 🔴 Both branches replace the same list, and a restart charges the card again
async def fragile_orchestrator(state: dict) -> dict:
    async def branch_a():
        state["findings"] = [await call_paid_llm("audit auth")]
    async def branch_b():
        state["findings"] = [await call_paid_llm("audit sql")]
    await asyncio.gather(branch_a(), branch_b())
    await charge_customer_card(state["user_id"], 99.00)
    return await call_paid_llm(f"Summarize {state['findings']}")
```

Before using the real libraries, look at both ideas in about a hundred lines with no dependencies. Part A is one superstep with reducers. Part B is a replay engine that numbers each piece of work and remembers its result. ("BSP" stands for bulk synchronous parallel, the formal name for working in rounds.)

```python
# 🟢 A miniature superstep with reducers, and a miniature replay engine
from __future__ import annotations

import copy
import operator
from dataclasses import dataclass, field
from typing import Any, Callable, Dict, List, Tuple


# ── Part A: LangGraph-style BSP Superstep with Isolated Snapshot & Channel Reducers ──
def run_bsp_superstep(
    frozen_state: Dict[str, Any],
    parallel_nodes: List[Callable[[Dict[str, Any]], Dict[str, Any]]],
    reducers: Dict[str, Callable[[Any, Any], Any]],
) -> Dict[str, Any]:
    # 1. Each node gets its own deep copy, so it cannot change what the others see.
    #    (Run one after another here; a real runtime would run them at the same time.)
    deltas = [node_fn(copy.deepcopy(frozen_state)) for node_fn in parallel_nodes]
    # 2. Update Barrier: guard unreduced LastValue channels, then apply reducers in node order
    next_state = dict(frozen_state)
    write_counts: Dict[str, int] = {}
    for delta in deltas:
        for channel, update_val in delta.items():
            write_counts[channel] = write_counts.get(channel, 0) + 1
            if channel in reducers and channel in next_state:
                next_state[channel] = reducers[channel](next_state[channel], update_val)
            else:
                if write_counts[channel] > 1:
                    raise RuntimeError(
                        f"InvalidUpdateError: concurrent writes to channel '{channel}' without a reducer"
                    )
                next_state[channel] = update_val  # Single-writer LastValue semantics
    return next_state


# ── Part B: Temporal-style Deterministic Event-Sourced Activity Replay Engine ──
class SimulatedWorkerCrash(RuntimeError):
    """Simulates a Kubernetes pod OOM / eviction mid-workflow."""


class NondeterminismError(RuntimeError):
    """Raised when replayed workflow code schedules a different Activity than EventHistory recorded."""


@dataclass
class DurableEventLog:
    completed_activities: Dict[int, Tuple[str, Any]] = field(default_factory=dict)
    live_network_calls: int = 0


class ReplayWorkflowContext:
    def __init__(self, event_log: DurableEventLog) -> None:
        self.event_log = event_log
        self.sequence_cursor = 0

    def execute_activity(
        self, activity_name: str, activity_fn: Callable[..., Any], *args: Any
    ) -> Any:
        self.sequence_cursor += 1
        seq_id = self.sequence_cursor
        if seq_id in self.event_log.completed_activities:
            recorded_name, recorded_val = self.event_log.completed_activities[seq_id]
            if recorded_name != activity_name:
                raise NondeterminismError(
                    f"Seq {seq_id}: EventHistory recorded '{recorded_name}', saw '{activity_name}'"
                )
            # Replay hit! Return persisted output from EventHistory with ZERO external execution
            return recorded_val
        result = activity_fn(*args)
        self.event_log.live_network_calls += 1
        self.event_log.completed_activities[seq_id] = (activity_name, result)
        return result


def durable_incident_workflow(ctx: ReplayWorkflowContext, crash_before_step_3: bool) -> str:
    # Step 1: Paid LLM triage Activity
    root_cause = ctx.execute_activity(
        "triage_llm", lambda svc: f"RDS pool exhausted on {svc}", "checkout-api"
    )
    # Step 2: Side-effecting remediation ticket Activity
    ticket_id = ctx.execute_activity("create_ticket", lambda msg: f"INC-701({msg})", root_cause)
    if crash_before_step_3:
        raise SimulatedWorkerCrash("Pod evicted after Step 2 committed to EventHistory!")
    # Step 3: Final customer summary Activity
    return ctx.execute_activity("summarize_llm", lambda inc: f"Resolved via {inc}", ticket_id)


if __name__ == "__main__":
    # Verify Part A: BSP parallel branches combine via operator.add without clobbering
    initial_graph_state = {"findings": ["init_check"], "status": "running"}
    merged_state = run_bsp_superstep(
        frozen_state=initial_graph_state,
        parallel_nodes=[
            lambda st: {"findings": ["auth_ok"]},
            lambda st: {"findings": ["sql_ok"], "status": "verified"},
        ],
        reducers={"findings": operator.add},
    )
    print("BSP Merged State:", merged_state)

    # Verify Part B: Crash after Step 2, then recover via deterministic replay
    history_store = DurableEventLog()
    try:
        durable_incident_workflow(ReplayWorkflowContext(history_store), crash_before_step_3=True)
    except SimulatedWorkerCrash as crash:
        print("Caught expected crash:", crash, "| Live calls so far:", history_store.live_network_calls)

    recovered_output = durable_incident_workflow(
        ReplayWorkflowContext(history_store), crash_before_step_3=False
    )
    print("Recovered Output:", recovered_output, "| Total live calls across BOTH runs:", history_store.live_network_calls)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

```text
BSP Merged State: {'findings': ['init_check', 'auth_ok', 'sql_ok'], 'status': 'verified'}
Caught expected crash: Pod evicted after Step 2 committed to EventHistory! | Live calls so far: 2
Recovered Output: Resolved via INC-701(RDS pool exhausted on checkout-api) | Total live calls across BOTH runs: 3
```

Both findings survived, because the reducer joined them. In part B the first run did steps 1 and 2, then crashed. The second run began at line one, received the saved results for 1 and 2, and really executed only step 3. Three live calls in total, not five.

Now the same ideas in the real libraries. First LangGraph (tested with version 1.3): two nodes run in one round, then the graph waits for a person.

```python
"""Pause for a person's approval and continue later. Needs: pip install langgraph"""
import operator
from typing import Annotated, TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class State(TypedDict):
    invoice_id: str
    notes: Annotated[list[str], operator.add]   # reducer: join lists instead of replacing


def read_invoice(state):
    print("running read_invoice")
    return {"notes": [f"{state['invoice_id']} failed with FX_TIMEOUT"]}


def check_rate_service(state):
    print("running check_rate_service")
    return {"notes": ["rate service is healthy now"]}


def ask_person(state):
    print("running ask_person")
    approved = interrupt({"question": f"Re-queue {state['invoice_id']}?", "notes": state["notes"]})
    return {"notes": ["approved" if approved else "declined"]}


graph = StateGraph(State)
for node in (read_invoice, check_rate_service, ask_person):
    graph.add_node(node.__name__, node)
graph.add_edge(START, "read_invoice")
graph.add_edge(START, "check_rate_service")
graph.add_edge(["read_invoice", "check_rate_service"], "ask_person")
graph.add_edge("ask_person", END)
app = graph.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "ticket-7"}}
paused = app.invoke({"invoice_id": "INV-9042", "notes": []}, config)
print("PAUSED:", paused["__interrupt__"][0].value["question"])
print("--- hours later ---")
print("DONE:", app.invoke(Command(resume=True), config)["notes"])
```

```text
running check_rate_service
running read_invoice
running ask_person
PAUSED: Re-queue INV-9042?
--- hours later ---
running ask_person
DONE: ['rate service is healthy now', 'INV-9042 failed with FX_TIMEOUT', 'approved']
```

`ask_person` ran **twice**. On resume, LangGraph starts the paused node again from its first line, and this time `interrupt()` returns the answer. Anything placed above `interrupt()` in that node happens twice. The example keeps its checkpoints in memory; in production you would use a database, or the pause would not survive a restart.

Next, Temporal. This starts a small local test server (downloaded on first use) and makes the second Activity fail once:

```python
"""A crash in the middle of a job, survived. Needs: pip install temporalio"""
import asyncio
from datetime import timedelta

from temporalio import activity, workflow
from temporalio.common import RetryPolicy
from temporalio.testing import WorkflowEnvironment
from temporalio.worker import Worker

attempts = {"diagnose": 0, "requeue": 0}


@activity.defn
async def diagnose(invoice_id: str) -> str:
    attempts["diagnose"] += 1                 # imagine a paid model call here
    return "FX_TIMEOUT"


@activity.defn
async def requeue(invoice_id: str, key: str) -> str:
    attempts["requeue"] += 1
    if attempts["requeue"] == 1:
        raise ConnectionError("the reply was lost")
    return f"queued {invoice_id} once, using key {key}"


@workflow.defn
class FixInvoice:
    @workflow.run
    async def run(self, invoice_id: str) -> str:
        options = {"start_to_close_timeout": timedelta(seconds=30),
                   "retry_policy": RetryPolicy(maximum_attempts=3)}
        error = await workflow.execute_activity(diagnose, invoice_id, **options)
        if error != "FX_TIMEOUT":
            return "needs a person"
        key = f"{workflow.info().workflow_id}-requeue"
        return await workflow.execute_activity(requeue, args=[invoice_id, key], **options)


async def main():
    async with await WorkflowEnvironment.start_local() as env:
        # max_cached_workflows=0 forces a replay from history at every step.
        async with Worker(env.client, task_queue="invoices", workflows=[FixInvoice],
                          activities=[diagnose, requeue], max_cached_workflows=0):
            print(await env.client.execute_workflow(
                FixInvoice.run, "INV-9042", id="fix-INV-9042", task_queue="invoices"))
    print(attempts)


if __name__ == "__main__":
    asyncio.run(main())
```

After a logged warning about the lost reply, it ends with:

```text
queued INV-9042 once, using key fix-INV-9042-requeue
{'diagnose': 1, 'requeue': 2}
```

`max_cached_workflows=0` forces Temporal to rebuild the Workflow from history at every step, so the function really is replayed. Even so, `diagnose`, our imagined paid model call, ran once. `requeue` ran twice, because the first reply was lost. Think about what that means: the first attempt *may have worked*. That is why it sends the same key both times, so the receiving system can recognise the repeat. The key comes from the workflow ID, so give each *job* its own ID. If `fix-INV-9042` were used again when the invoice fails next month, that new and legitimate request would look like a repeat and be ignored.

### 8 · ⚠️ Caveats & production gotchas

- **LangGraph: keep side effects away from `interrupt()`.** Send the "please approve" message in an earlier node, or give it a unique key so that a second send is ignored.
- **LangGraph saves between nodes, not inside them.** If one node makes four model calls and crashes after the third, all four run again. Use smaller nodes, or wrap each call in LangGraph's `@task` so that its result is saved. Across a round it does better: if one parallel node pauses or fails, the finished results of its siblings are kept as *pending writes* and those nodes are not run again.
- **Keep state plain.** Checkpoints are serialised, so open sockets, database connections and functions do not belong in state. Pass them in when the graph runs.
- **Long Activities should send heartbeats.** A heartbeat tells Temporal that the worker is alive. With a `heartbeat_timeout` of, say, 30 seconds, a dead worker is noticed after 30 seconds and not after the full time allowed for the Activity. It can also carry progress for the next attempt.
- **Temporal retries failed Activities automatically**, with no limit on attempts unless you set one, as `maximum_attempts=3` does above. That is useful for reads and dangerous for payments without a unique key. Temporal promises that an Activity runs *at least* once, not exactly once.
- **Temporal's history has limits.** A single argument or result may be up to 2 MB, and a Workflow's history up to 51,200 events or 50 MB. Store large documents elsewhere and pass a reference. This is the *claim check* pattern, named after the ticket you get for a coat. For very long jobs, `continue_as_new` starts a fresh history.
- **Changing a Workflow while old ones are running can break them.** If you add an Activity before step 2, a job that is replaying finds a history that no longer matches, and fails. Use Temporal's `workflow.patched()` to keep old jobs on the old path.

### 9 · 🧠 Misconceptions

**"A framework makes the model smarter."** The model sees only the tokens in the request. A framework helps your program recover, pause and show what it is doing. A confusing prompt inside a well-designed graph is still a confusing prompt.

**"With replay, nothing ever runs twice."** Finished work is not repeated. Work whose result was lost is.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Ask what happens if the process dies right now. If the answer is "the user presses the button again", a plain loop is right, and you avoid a lot of machinery. If a run waits for people and users want to see or rewind its state, LangGraph fits. If a run lasts hours, moves money or changes infrastructure, durable execution is worth its operating cost.

Do not adopt a framework to get tidier code. Adopt it for a guarantee you can name.

### 11 · 🔍 How to observe it & 📚 Primary references

In LangGraph, `app.get_state_history(config)` lists every saved state for a conversation. Each has a `checkpoint_id`; you can run again from an old one, or change it with `update_state` and explore a different branch, which is known as *time travel*. In Temporal, keep a few recorded histories and replay them in your automated tests with `Replayer`; a change that breaks running jobs then fails the build and not production.

- Malewicz et al., [*Pregel: A System for Large-Scale Graph Processing*](https://dl.acm.org/doi/10.1145/1807167.1807184).
- [LangGraph: interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts).
- [Temporal: workflows and determinism](https://docs.temporal.io/workflows), [Python guide](https://docs.temporal.io/develop/python/core-application) and [execution limits](https://docs.temporal.io/workflow-execution/limits).
- [PydanticAI documentation](https://ai.pydantic.dev/).

---

## Precise definitions

| Term | Meaning |
|---|---|
| **Augmented LLM** | One model call with access to tools, search or memory; the building block of everything here |
| **Workflow** | Model calls and tools arranged by code that decides each transition |
| **Autonomous agent** | A loop in which the model chooses actions and decides when to stop, within limits set by the harness |
| **Programmatic gate** | A check in code between steps: pass, retry with a reason, or stop |
| **Superstep** | One round: ready nodes run on the same snapshot, then their changes are merged |
| **Reducer** | A function that combines an existing value with a new one for the same field |
| **Checkpoint** | Saved state from which a run can continue |
| **Deterministic replay** | Rebuilding a program's position by running it again with recorded results |
| **Activity (Temporal)** | One retryable unit of outside work whose result is recorded |
| **Idempotency key** | A unique value sent with a change so that a repeat is recognised and ignored |

---

## 🧩 Design patterns in play

- **Chaining with checks is Pipes and Filters.** ✅ Each stage takes a defined input and produces a defined output.
- **Routing is a Content-Based Router.** ✅ Look at the message once, then send it to the right handler.
- **Checkpoints are the Memento pattern.** ✅ State is saved outside the object so that it can be restored.
- **Replay is Event Sourcing.** ✅ The current state is rebuilt from a list of what happened.
- **Undoing finished steps after a later failure is a Saga.** ✅ Each action has a matching compensating action, such as a refund for a charge.

---

## 🎤 Senior-level & FDE interview questions

1. **What separates a workflow from an agent, and why start with a workflow?**

   <details><summary>Answer</summary>

   Who chooses the next step. In a workflow code does; in an agent the model does. A workflow has predictable cost and time, can be unit tested, and its steps can be audited. Unchecked mistakes also multiply: at 95% per step, 15 steps succeed about 46% of the time. Move to an agent when you cannot list the steps, and only for the part where that is true.

   </details>

2. **Show how a check changes the reliability of 15 steps at 95% each, including a check that misses 10% of mistakes.**

   <details><summary>Answer</summary>

   Without checks: 0.95¹⁵ = 46.3%. With a perfect check and two retries, a step fails only if three tries fail: 0.05³ = 0.000125, so 0.999875¹⁵ = 99.8%. With 90% recall, a mistake is noticed with probability 0.05 × 0.9 = 0.045, so a step succeeds with 0.95 × (1 + 0.045 + 0.045²) = 0.99467, and 15 steps with 92.3%. Then say what the model leaves out: retries are not independent, and checks sometimes reject good work.

   </details>

3. **When do orchestrator and workers beat plain parallel sections, and how does the pattern fail in production?**

   <details><summary>Answer</summary>

   When the number and content of the parts are known only after looking at the input, for example one part per file that uses a symbol. The typical failure is too many workers at once, giving 429 errors and a wave of retries. Cap both the number of parts and the number running together. The second typical failure is a merge step that drops or blurs facts.

   </details>

4. **Why does "check your answer" often fail, and what makes an evaluator useful?**

   <details><summary>Answer</summary>

   The model has no new information, so it may defend a wrong answer or abandon a right one. An evaluator helps when it brings evidence (test output, a source text, explicit rules) and reports specific defects. It also helps when judging is truly easier than producing.

   </details>

5. **🔍 Diagnose: three LangGraph nodes run in parallel and each returns `{"sources": [url]}`. The run fails with `InvalidUpdateError`.**

   <details><summary>Answer</summary>

   Three writes to one field in the same round, and no rule for combining them. Declare the field as `Annotated[list[str], operator.add]`, or use a reducer that also removes duplicates.

   </details>

6. **🔍 Diagnose: approvers get two identical chat messages for each request. The node sends the message and then calls `interrupt()`.**

   <details><summary>Answer</summary>

   On resume the node runs again from its first line, so the message is sent again. Move the sending into an earlier node, or send it with a unique key that the chat service or your own table uses to drop repeats.

   </details>

7. **How does Temporal recover a run that crashed at step 14 without repeating steps 1 to 13? Name three mistakes that break this.**

   <details><summary>Answer</summary>

   Results of finished Activities are in the event history. A worker runs the Workflow function from the start; calls 1 to 13 return recorded results and call 14 is executed. It breaks if Workflow code (1) reads the clock or random numbers directly, (2) makes network or model calls outside an Activity, or (3) is changed so that running jobs meet a different sequence of Activities.

   </details>

8. **Why must an Activity that changes something carry an idempotency key?**

   <details><summary>Answer</summary>

   The worker can die after the payment succeeds and before the result is recorded. Temporal sees no result and tries again. A key derived from the workflow ID and the step is the same on both attempts, so the payment service can return the first result instead of charging twice. A random key made inside the Activity would differ on each attempt and protect nothing.

   </details>

9. **A client asks which to use for a new coding assistant: a plain loop, PydanticAI, LangGraph or Temporal.**

   <details><summary>Answer</summary>

   Ask two things. What happens if the process dies in the middle? And does the product need pausing, approval or going back to earlier states? A short interactive session that can simply be repeated needs only a loop, perhaps with a typed SDK for validated output. Approvals and visible, resumable state point to LangGraph. Long background jobs, or jobs that touch billing or infrastructure, point to Temporal, with ordinary SDK calls inside Activities. Start with the least that gives the guarantee you need.

   </details>

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Start with one good model call, then a chain, then routing or parallel parts, then dynamic patterns, then an agent. Move up only when test results show the simpler design failing.
- [ ] **Hard rule:** Give every agent loop a step limit, a cost limit and a repeat detector.
- [ ] **Hard rule:** Put a check in code between steps wherever one is possible.
- [ ] **Hard rule:** Limit both the number of parallel parts and how many run at once.
- [ ] **Hard rule:** In LangGraph, give a reducer to every field that parallel nodes write.
- [ ] **Hard rule:** Do not place unrepeatable actions above `interrupt()` in the same node.
- [ ] **Hard rule:** In Temporal, put model calls, tools, files, clocks and random values in Activities, and replay recorded histories in your tests.
- [ ] **Hard rule:** Send a stable idempotency key with every change.
- [ ] **Judgement call:** Warn the model one step before the limit so that it can report partial findings.
- [ ] **Judgement call:** Send easy, frequent requests to a small model, and uncertain ones to a stronger model.
- [ ] **Judgement call:** Stop revising after two or three rounds, and carry earlier defects forward.
- [ ] **Judgement call:** Keep large files out of checkpoints and histories; store a reference.
- [ ] **Judgement call:** Keep nodes and Activities as plain functions, so that you can always see the exact prompt.
- [ ] **Judgement call:** Compare designs by cost and time per finished, verified task.

You can now decide who should choose the steps, add checks where they count, and say which jobs need saved progress. Whichever design you pick, long runs share one problem: the conversation keeps growing. That is chapter 03.

---

**Previous:** [01 · LLM Inference, KV Cache & Tool-Calling Internals ←](01-llm-inference-and-tool-calling-internals.md) · **Index:** [README](README.md) · **Next:** [03 · Context Engineering, Compaction & Memory Architectures →](03-context-engineering-and-memory-architectures.md)
