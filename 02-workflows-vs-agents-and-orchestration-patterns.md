# 02 · Workflows vs. Autonomous Agents & Orchestration Patterns

> **"Agent" is not a synonym for "multi-step LLM pipeline"—it is a specific control-flow commitment about *who owns the program counter*.**
> In a **Workflow**, deterministic application code owns the `if`/`for`/`try` graph and calls LLMs as bounded cognitive functions; in an **Autonomous Agent**, the LLM itself owns the `while` loop, picks the next edge at runtime, and decides when to halt. Confusing the two turns predictable 3-step business pipelines into fragile, un-auditable $4/request science projects.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[Workflows vs. autonomous agents & compound error](#workflows-vs-autonomous-agents--compound-error-arithmetic) ·
[The six composable orchestration patterns](#the-six-composable-orchestration-patterns) ·
[Orchestration runtimes: LangGraph, Temporal & thin SDKs](#orchestration-runtimes-under-the-hood-langgraph-temporal--thin-sdk-loops) ·
[Design patterns](#-design-patterns-in-play) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Best practices checklist](#-best-practices-checklist)

**Previous:** [01 · LLM Inference, KV Cache & Tool-Calling Internals ←](01-llm-inference-and-tool-calling-internals.md) · **Index:** [README](README.md) · **Next:** [03 · Context Engineering, Compaction & Memory Architectures →](03-context-engineering-and-memory-architectures.md)

---

> ✅ **Canonical:** Grounded directly in Anthropic's *Building Effective Agents* engineering taxonomy, Google Pregel Bulk Synchronous Parallel (BSP) semantics in LangGraph, and Temporal's deterministic event-sourced replay engine.
> 🟠 **Depends:** Start with the plain SDK + deterministic Workflow patterns first; graduate to autonomous `while` loops or durable graph/replay runtimes only when task topology is genuinely unknowable at compile time or spans crashes/human approvals.

```mermaid
flowchart LR
    REQ["Incoming Task"] --> Q1{"Are Steps & Tools<br/>Known Ahead of Time?"}
    Q1 -- "Yes (Fixed Topology)" --> WF["Deterministic Workflow<br/>(Chaining · Routing · Parallel)"]
    Q1 -- "Subtasks Depend on Input" --> OW["Dynamic Workflow<br/>(Orchestrator-Workers · Eval-Opt)"]
    Q1 -- "Open-Ended Exploration" --> AG["Bounded Autonomous Agent<br/>(LLM while-loop + Hard Budgets)"]
    WF --> RT{"Crash / HITL<br/>Durability Needed?"}
    OW --> RT
    AG --> RT
    RT -- "Seconds, Stateless" --> SDK["Thin SDK / PydanticAI"]
    RT -- "Minutes–Days, Stateful" --> DUR["LangGraph Checkpointer / Temporal"]
```

| If you remember one thing from this chapter | It prevents |
|---|---|
| `0.95^15 ≈ 0.463`—a 95%-accurate step repeated 15 times unverified fails more than half the time | Deploying unconstrained 15-step autonomous loops where a 3-step verified workflow reaches >99% reliability |
| Programmatic verification gates (`linters`, `SQL EXPLAIN`, deterministic assertions) reset compound error | Letting early LLM hallucinations snowball silently into downstream steps |
| LangGraph nodes execute in **Bulk Synchronous Parallel (BSP) supersteps** merged via explicit **reducers** | Parallel branches silently overwriting each other's state keys (`LastValue` clobber bugs) |
| Temporal replays Workflow code from event history; **LLM and tool calls must live inside Activities** | Re-billing $12 of LLM calls or double-refunding a customer when a worker pod restarts at step 9 |
| Frameworks add abstraction tax—a 40-line typed `while` loop beats a heavy graph until state persistence is needed | Debugging opaque framework internals instead of prompt, tool, and context quality |

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of the difference between a **commercial train line** and an **off-road search-and-rescue jeep**. A **Workflow** lays steel tracks between fixed stations (`Extract Invoice -> Validate Tax ID in SQL -> Route >$10K to Finance`): the locomotive (LLM) supplies heavy pulling power at each station, while the steel rails (Python/TypeScript code) guarantee the train can never wander into a river. An **Autonomous Agent** drops a skilled driver in a jeep at the edge of an unmapped forest (`"Find and fix why checkout p99 spiked after commit 8f3a"`): nobody knows beforehand whether step 2 requires `git bisect`, `grep`, or querying Redis, so the driver must steer dynamically—fenced in by a fuel gauge (`max_steps`), a radio check-in (`interrupt()`), and cliff guardrails.

### Compass: How to read this chapter if you are new

1. **Draw the control-flow owner first:** Ask *"Does an `if` statement in Python pick the next step, or does an LLM `tool_use` decision pick the next step?"* That single question cleanly separates Workflows from Agents.
2. **Memorize the complexity ladder:** Single LLM + good context → Prompt Chaining → Routing / Parallelization → Orchestrator-Workers / Evaluator-Optimizer → Bounded Autonomous Loop. Climb **one rung at a time** only when evals prove the simpler rung fails.
3. **Separate orchestration logic from durability infrastructure:** Choosing *Orchestrator-Workers* (an algorithmic pattern) is orthogonal to choosing *Temporal* or *LangGraph* (crash-recovery and state-checkpointing runtimes).

| Question you want answered | Jump to | Core rule to remember |
|---|---|---|
| *"Why does my demo agent work 95% of the time on 1 step and fail 54% of the time on 15 steps?"* | [Workflows vs. Agents & Compound Error](#workflows-vs-autonomous-agents--compound-error-arithmetic) | Unchecked step probabilities multiply (`p^N`); deterministic code gates clamp error growth. |
| *"Which of Anthropic's 6 patterns fits triage, code review, multi-file edits, or translation?"* | [The Six Composable Patterns](#the-six-composable-orchestration-patterns) | Match pattern to whether subtasks are fixed (Chain/Parallel), branched (Route), dynamic (Orchestrator), or iterative (Evaluator). |
| *"How do LangGraph `interrupt()` and Temporal deterministic replay actually work in memory?"* | [Orchestration Runtimes Under the Hood](#orchestration-runtimes-under-the-hood-langgraph-temporal--thin-sdk-loops) | LangGraph snapshots channel state per BSP superstep; Temporal logs Activity results and replays pure Workflow code on recovery. |

---

## Precise definitions

Establish crisp systems vocabulary before comparing patterns and runtimes:

| Term | Plain-English + Formal runtime meaning | Senior FDE trap |
|---|---|---|
| **Augmented LLM** | **Plain English:** A single LLM call equipped with search retrieval, callable tools, and short/long-term memory reads/writes. **Formal:** The atomic building block `(Prompt, Context, Tools, Memory) -> Response` from which both workflows and agents are composed. | Jumping straight to multi-agent swarms before verifying whether **one** well-prompted Augmented LLM solves the task cleanly. |
| **Workflow** | **Plain English:** A system where LLMs and tools are orchestrated through predefined code paths. **Formal:** A Directed Acyclic Graph (DAG) or bounded state machine where host-language control flow (`if`/`for`/`match`) determines transitions. | Calling a 4-step deterministic pipeline an "autonomous agent" and adding unnecessary dynamic planning latency. |
| **Autonomous Agent** | **Plain English:** A system where the LLM dynamically directs its own tool invocations, error recovery, and stopping point in an environment feedback loop. **Formal:** An open-ended policy loop `a_t = π_LLM(history_t); o_t = Env(a_t)` terminating on model-emitted `end_turn` or harness guardrails. | Running an autonomous loop with no `max_steps`, no USD/token budget cap, and no duplicate-call cycle breaker. |
| **Programmatic Gate** | **Plain English:** A fast deterministic code check (`schema`, `regex`, `SQL EXPLAIN`, compiler, unit test) inserted between two LLM steps. **Formal:** Boolean/diagnostic verifier `G(y_k) -> Pass | Retry(feedback) | Abort` preventing invalid state from entering step `k+1`. | Using a second expensive LLM ("LLM-as-judge") to check properties that 5 lines of deterministic Python can prove with 100% precision in `0.2 ms`. |
| **BSP Superstep** | **Plain English:** A synchronized "tick" in a graph runtime where all active parallel nodes run together, wait at a barrier, and merge their state updates atomically before the next tick starts. **Formal:** Google Pregel's *Bulk Synchronous Parallel* execution (`Plan -> Parallel Compute -> Barrier -> Channel Reduce`). | Mutating shared in-memory objects directly inside a LangGraph node instead of returning state deltas for the superstep reducer. |
| **State Reducer** | **Plain English:** A pure merge function (`old_val, new_delta -> merged_val`) attached to a state field so concurrent nodes can safely combine outputs. **Formal:** Associative channel combiner such as `Annotated[list[Finding], operator.add]` or custom ID-deduplicating merge. | Leaving a channel with the default unreduced `LastValue` semantics when fanning out parallel worker nodes—causing LangGraph to crash with `InvalidUpdateError` (or clobbering state in custom dicts)! |
| **Durable Checkpoint** | **Plain English:** Saving the full graph state to Postgres/SQLite/Redis after every step so a paused or crashed session can resume from that exact point. **Formal:** Versioned tuple `(thread_id, checkpoint_id, parent_id, channel_values, pending_writes)`. | Storing unserializable live sockets, DB connection pools, or lambdas inside graph state instead of injecting them via runtime context. |
| **Deterministic Replay** | **Plain English:** Reconstructing a crashed workflow's exact in-memory variables by re-running its code from line 1 while substituting recorded history results for completed external calls. **Formal:** Event-sourced execution (Temporal) where workflow code must be a deterministic function of its `EventHistory` log. | Calling `datetime.now()`, `uuid.uuid4()`, `random.random()`, or an HTTP LLM SDK *directly* inside a Temporal `@workflow.defn` body—causing a `NondeterminismError` on replay. |
| **Activity (Temporal)** | **Plain English:** The isolated wrapper around any side-effecting, network, or non-deterministic call (LLM inference, MCP tool, SQL write) whose output is persisted to the event log once complete. **Formal:** Retriable, heartbeating execution unit scheduled onto task queues with at-least-once delivery semantics. | Making an Activity non-idempotent (e.g., charging a credit card without an `idempotency_key`) when Temporal's default retry policy retries transient network timeouts automatically! |

---

## Workflows vs. Autonomous Agents & Compound Error Arithmetic

### 1 · In one line
🟢 **Do this (`✅ Canonical`):** **Default to deterministic code-driven Workflows with programmatic verification gates whenever the control-flow skeleton is known, and reserve LLM-driven Autonomous Loops—strictly wrapped in step, budget, and cycle breakers—for tasks where environment observations must dictate the next step.**

### 2 · 🌍 Real-world analogy
> Imagine assembling 15 precision watch gears. If an uninspected apprentice has a `95%` chance of seating each gear properly and seals the watch case without checking intermediate gears, only `0.95¹⁵ = 46.3%` of finished watches actually tick! Insert an optical laser gauge (**Programmatic Gate**) after *every* gear: with an idealized `100%`-recall gauge and 2 independent retries, `(1 - 0.05³)¹⁵ = 99.81%` pass; even with a realistic `90%`-recall gauge that misses `10%` of subtle defects, end-to-end yield still jumps from `46.3%` to **`~92.6%`**.

### 3 · The problem it solves
Teams routinely wrap a single giant system prompt and 25 tools inside `while True:` for tasks that have a fixed business SOP (e.g., onboarding compliance checks or invoice reconciliation), suffering three predictable production failures:

| Unconstrained Autonomous Loop symptom | Underlying mathematical / systems cause |
|---|---|
| **Accuracy collapses from 92% in 2-step demos to <40% in 12-step production runs** | **Compound error multiplication:** Without deterministic intermediate verification, per-step error rates compound exponentially (`P_all_valid = ∏ p_i`), because step `k+1` conditions on step `k`'s subtly wrong assumption. |
| **Runaway $18 single-user bills when an API returns `500` or ambiguous empty results** | **Retry spin-loops:** The model calls the same failing search query with trivial rephrasings 35 times in a row, paying quadratic/linear context prefill on every spin. |
| **Unpredictable p99 latency (`3 s` median, `95 s` p99) breaking synchronous UX SLAs** | **Unbounded path length:** When the LLM controls termination without explicit step budgets or early routing, outlier inputs trigger deep exploratory tangents. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint (Autoregressive Conditioning on Corrupt State):** Once a flawed intermediate deduction or invalid SQL filter enters an unverified trajectory at step `3`, steps `4..15` attend directly to that mistake as established ground truth. Even a `97%` per-step success rate drops to `0.97²⁰ = 54.4%` across 20 unverified steps. Adding a **Programmatic Gate** (type-checker, `pytest`, SQL `EXPLAIN`, schema validator) with defect-detection recall `r ∈ [0, 1]` and `R` independent repair retries reduces per-step failure from `ε = 1 - p` to:
  `fail_step = ε · (1 - r) + ε · r · ε^R`
  where `ε · (1 - r)` is the residual defect rate missed by an imperfect gate and `ε · r · ε^R` is the chance of failing initial generation plus `R` gated retries. For `p = 0.95` (`ε = 0.05`), `N = 15`, `R = 2`: an idealized `r = 1.00` gate reaches **`99.81%`** (`(1 - 0.05³)¹⁵`), while a realistic `r = 0.90` gate still lifts pipeline reliability from `46.33%` to **`92.60%`**!
- **The invariant (Bounded Monotonic Progress):** **Every autonomous loop iteration must strictly decrement a finite resource budget (`remaining_steps`, `remaining_usd`, `wall_clock_deadline_ms`) AND either advance verified environment state or trip a duplicate-action / max-retry circuit breaker.**
- **Why Anthropic's rule ("find the simplest solution possible") holds:** Workflows trade unneeded generality for **auditability, bounded latency, deterministic testability, and zero planning overhead**; autonomous agents pay planning latency and variance *specifically* to buy adaptability against unknown environments (like arbitrary user git repositories).

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    IN["Task + Budget Envelope<br/>(max_steps=8, max_usd=0.50)"] --> LOOP{"Step <= max_steps<br/>AND cost < max_usd?"}
    LOOP -- "No (Budget Exhausted)" --> HALT["Graceful Partial Return<br/>+ Escalate Telemetry"]
    LOOP -- "Yes" --> DECIDE["LLM Policy Step<br/>Propose Action / Final Answer"]
    DECIDE --> CYC{"Canonical Action Hash<br/>Seen >= 2 Times?"}
    CYC -- "Yes (Spin Loop!)" --> INJECT["Inject Circuit-Breaker Error:<br/>Forbid Repeated Call"]
    INJECT --> LOOP
    CYC -- "No" --> EXEC["Execute Tool +<br/>Run Programmatic Gate"]
    EXEC --> DONE{"stop_reason == end_turn<br/>AND Output Gate Passed?"}
    DONE -- "No" --> LOOP
    DONE -- "Yes" --> FINISH["Verified Result"]
```

Look closely at the three harness-enforced invariants surrounding `DECIDE`:
1. **Budget Envelope Enforcement:** Checked *before* every LLM prefill using cumulative `usage` cost math, returning structured partial findings rather than throwing an uncaught timeout exception at `60.0 s`.
2. **Canonical Action Cycle Detection:** Hashing `(tool_name, canonical_json(args))` detects when an agent calls `grep(pattern="auth_token", path="src/")` identically twice. Instead of re-running the tool, the harness injects a deterministic `tool_result(is_error=True)` instructing the model to pick a new hypothesis.
3. **Exit Gate Verification:** Even when `stop_reason == "end_turn"`, the harness runs a deterministic exit assertion (e.g., *"Did `pytest` pass on modified files? Are all cited URLs present in retrieved chunks?"*) and bounces control back into the loop if violated!

### 6 · 💻 Concrete Example (`🔴 Unbounded Spin Loop` vs. `🟢 Bounded Verified Agent Harness`)

```python
# fragment
# 🔴 Buggy / Naive: no step ceiling, no cost cap, no duplicate-call breaker, no exit gate!
async def run_unbounded_agent(llm, tools, prompt: str) -> str:
    messages = [{"role": "user", "content": prompt}]
    while True:  # One flaky tool or hallucinated assumption spins forever!
        reply = await llm.chat(messages)
        if not reply.tool_calls:
            return reply.text  # Trusts self-reported "Fixed and tested!" without running tests!
        for call in reply.tool_calls:
            messages.append(await tools.invoke(call))
```

```python
# 🟢 Production-Grade & Complete: budget ceiling + cycle breaker + programmatic exit gate + compound math
from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass, field
from typing import Any, Callable, Dict, List, Optional, Tuple


def effective_pipeline_reliability(
    step_accuracy: float, num_steps: int, gate_retries: int = 0, gate_recall: float = 1.0
) -> float:
    """Computes P(pipeline succeeds) = (1 - (eps*(1 - r) + eps*r*(eps^R)))^N."""
    eps = 1.0 - step_accuracy
    if gate_retries == 0 or gate_recall == 0.0:
        fail_step = eps
    else:
        fail_step = eps * (1.0 - gate_recall) + eps * gate_recall * (eps ** gate_retries)
    return round((1.0 - fail_step) ** num_steps, 4)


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
        SimulatedTurn(("run_sql", {"query": "SELECT status FROM invoices WHERE id=42"}), None, 0.03),  # Duplicate spin!
        SimulatedTurn(None, "Invoice 42 is PAID (verified: REF-999).", 0.03),  # Hallucinated REF-999!
        SimulatedTurn(None, "Invoice 42 is PAID (status=PAID).", 0.03),        # Grounded in observation!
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

First note the reliability progression printed on lines 1–3: **`0.4633`** (`46.3%` unverified) → **`0.926`** (`92.6%` with a realistic `90%`-recall gate and `R=2` retries) → **`0.9981`** (`99.8%` upper bound with an idealized `100%`-recall syntax/compiler gate). Now trace every step of `run_bounded_verified_loop`:

| Step | Event | `cumulative_usd` | Verdict / Harness Action | Why this transition protects production |
|---:|---|---:|---|---|
| **1** | `TOOL_OK:run_sql` | `$0.03` | `"row: id=42, status=PAID"` | Canonical SHA-256 action digest recorded (`count = 1`). |
| **2** | `CYCLE_BLOCKED:run_sql` | `$0.06` | `INJECT_CIRCUIT_BREAKER_ERROR` | Identical query detected (`count = 2`); skips DB hit and injects circuit-breaker error feedback. |
| **3** | `EXIT_GATE_REJECTED` | `$0.09` | `"Uncited REF code in answer"` | Model tried to `end_turn` citing fabricated `REF-999`; deterministic gate rejects completion! |
| **4** | `EXIT_GATE_PASSED` | `$0.12` | `"COMPLETED"` | Grounded answer passes gate well inside `$0.20` / `6`-step envelope. |

### 8 · ⚠️ Caveats & production gotchas
- **False-positive cycle detection on legitimate polling:** If a tool genuinely polls a changing external job (`check_build_status(run_id=88)`), identical arguments across steps are expected! Exempt explicitly tagged `read_volatile=True` polling tools from zero-tolerance duplicate blocking (or require a minimum sleep backoff between polls).
- **Soft warning before hard budget cutoff:** Cutting off an agent abruptly at `step == 10` throws away 9 steps of useful investigation. At `step == max_steps - 1`, inject a system nudge: *"Final step remaining: do not call new exploratory tools; synthesize verified findings and remaining open items now."*

### 9 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"More autonomous = more advanced architecture."* | Autonomy is a **liability** you accept only when problem structure cannot be specified in code; top FDE teams routinely replace brittle autonomous prototypes with 4-node workflows and double accuracy overnight. |
| *"LLM-as-a-Judge gates are just as good as code gates."* | An LLM judge has correlated blind spots with the generator and adds `500–2,000 ms` per check; deterministic parsers, compilers, test suites, and database constraints have `0%` hallucination and sub-millisecond speed. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Choose a Deterministic Workflow when:** Compliance/audit requires fixed steps, SLA latency is `< 3–5 s`, or steps map cleanly to a known SOP (support ticket routing, document extraction, PR lint autofix).
- **✅ Choose a Bounded Autonomous Agent when:** Input structure and required tool sequence vary wildly per request (debugging unknown stack traces across a monorepo, open-ended multi-source investigative research).
- **⚖️ What you pay for autonomy:** Non-deterministic cost/latency distributions, mandatory sandbox isolation, and substantially harder trajectory evaluation (covered in `09-evals-observability-and-continuous-reliability.md`).

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it live:** Plot histograms of `steps_per_run`, `duplicate_tool_calls_blocked`, and `exit_gate_rejections` by endpoint. Any bimodal distribution with a spike piling up right at `max_steps` means your agent is getting stuck and hitting the ceiling rather than converging cleanly.
- **Primary references:**
  - Schluntz & Zhang (Anthropic), [*Building Effective Agents*](https://www.anthropic.com/research/building-effective-agents) — canonical industry distinction between Workflows and Autonomous Agents and the simplicity-first engineering principle.
  - Dziri et al., [*Faith and Fate: Limits of Transformers on Compositionality* (`arXiv:2305.18654`)](https://arxiv.org/abs/2305.18654) — formal analysis of multi-step error propagation in autoregressive compositional reasoning.

---

## The Six Composable Orchestration Patterns

### 1 · In one line
🟢 **Do this (`✅ Canonical`):** **Compose systems from Anthropic's five workflow patterns—Prompt Chaining, Routing, Parallelization (Sectioning/Voting), Orchestrator-Workers, and Evaluator-Optimizer—plus Bounded Autonomous Agents, matching each stage's latency and dynamic-branching needs rather than forcing one pattern everywhere.**

### 2 · 🌍 Real-world analogy
> Think of a **hospital emergency department**: **Routing** is the triage nurse sending chest pain to Cardiology and a sprained ankle to Fast-Track Urgent Care. **Prompt Chaining** is `X-Ray -> Radiologist Report -> Orthopedic Cast`. **Parallelization (Sectioning)** runs bloodwork, ECG, and CT scan simultaneously; **Voting** asks three independent senior oncologists to read a borderline biopsy slide. **Orchestrator-Workers** is the trauma attending dynamically assigning specialists once the scan reveals which organs are injured. **Evaluator-Optimizer** is the pharmacist reviewing the resident's prescription dosage and sending it back for revision until zero drug interactions remain.

### 3 · The problem it solves
When engineers try to cram triage, multi-aspect analysis, dynamic subtask fan-out, and quality critique into **one** monolithic mega-prompt, instructions compete for attention, every trivial query pays frontier-model prices, and wall-clock latency equals the sum of all work:

| Pattern | Control-Flow Shape | Typical Latency & Cost Profile | Canonical Production Use Case |
|---|---|---|---|
| **1. Prompt Chaining** | `LLM_1 -> Code Gate -> LLM_2 -> LLM_3` | `O(K)` serial latency; narrow focused prompts | Generate SQL -> `EXPLAIN` check -> summarize result chart; outline -> verify -> translate. |
| **2. Routing** | `Classifier -> Branch_A \| Branch_B \| FastExit` | **Cuts p50 cost 60–85%** by sending easy queries to `Haiku`/`mini` | Customer support tiering (refund vs. technical bug vs. FAQ), model complexity cascading. |
| **3. Parallelization** | *Sectioning:* disjoint aspects in `gather()`<br/>*Voting:* `N` runs on same task + consensus | **`O(max branch)` wall latency**; `N×` tokens on Voting | *Sectioning:* run guardrail check in parallel with response draft.<br/>*Voting:* high-stakes vuln triage or code review consensus. |
| **4. Orchestrator-Workers** | `Lead Planner -> Dynamic [W_1..W_M] -> Synthesizer` | `2` lead turns + `1` parallel worker wave | Multi-file refactoring across `M` files discovered only after searching symbol references. |
| **5. Evaluator-Optimizer** | `Generator <-> Rubric Critic` (`<= 3` iterations) | `1–3×` round-trips; converges on subtle quality specs | Nuanced literary/legal translation, complex query optimization, synthesis with strict citation rubrics. |
| **6. Autonomous Loop** | `while not done: Act -> Observe -> Adapt` | Variable (`3–30+` turns); highest cost variance | SWE-bench issue resolution, interactive computer/browser troubleshooting. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint (Attention Dilution vs. Static vs. Dynamic Decomposition):** A single LLM call given 14 distinct rubric objectives drops constraints in the middle of the prompt. Splitting independent aspects into **Parallel Sectioning** gives each call 100% attention focus *without* adding wall-clock latency (`max(t_1, t_2, t_3)` instead of `t_1 + t_2 + t_3`). When subtasks cannot be enumerated until the input is analyzed (e.g., *"Update every microservice consuming `OrderCreatedV1`"*), static parallel branches cannot be written—forcing **Orchestrator-Workers**. When quality can be *verified* more easily than *generated* on pass 1, **Evaluator-Optimizer** closes the loop.
- **The invariant (Context Isolation Across Subtasks):** **In Orchestrator-Workers and Parallel Sectioning, each worker receives only its scoped subtask specification and relevant slice—never the noisy intermediate scratchpads of sibling workers—returning a compact typed summary to the synthesizer.**

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    TASK["Complex Spec / Repo Change"] --> ORCH["Orchestrator LLM<br/>Emit Dynamic Subtask Plan"]
    ORCH --> W1["Worker 1 (Async)<br/>Scoped Context Slice A"]
    ORCH --> W2["Worker 2 (Async)<br/>Scoped Context Slice B"]
    W1 --> SYN["Synthesizer LLM<br/>Merge Worker Artifacts"]
    W2 --> SYN
    SYN --> CRIT{"Evaluator Rubric Critic<br/>Score >= Threshold?"}
    CRIT -- "Fail + Actionable Diff<br/>(iter < max_iters)" --> OPT["Optimizer Pass<br/>Targeted Revision"]
    OPT --> CRIT
    CRIT -- "Pass (or max_iters)" --> OUT["Final Verified Artifact"]
```

Notice how **Orchestrator-Workers** and **Evaluator-Optimizer** compose cleanly in production:
- The **Orchestrator** outputs a structured JSON list `subtasks: list[WorkerSpec]` whose length `M` (`1..16`) is chosen at runtime.
- `asyncio.gather` ( bounded by `asyncio.Semaphore(max_concurrency)` so you do not trip provider `429` rate limits!) executes all `M` workers concurrently.
- The **Evaluator** grades the merged artifact against explicit boolean criteria (`citations_verified`, `zero_breaking_api_changes`), emitting **specific defect locations**—never a vague `7/10` float without repair instructions!

### 6 · 💻 Concrete Example (`🔴 Monolithic Mega-Prompt` vs. `🟢 Async Orchestrator-Workers + Evaluator-Optimizer`)

```python
# fragment
# 🔴 Buggy / Naive: one giant prompt asked to plan, edit N unknown modules, AND self-grade at once
async def monolithic_migration(llm, repo_snapshot: str) -> str:
    return await llm.complete(
        f"Find every service using AuthV1 in {repo_snapshot}, rewrite all of them to AuthV2, "
        "check for security bugs, and make sure zero deprecated imports remain."
    )  # Misses files in the middle, hits max_tokens, and rubber-stamps its own broken imports!
```

```python
# 🟢 Production-Grade & Complete: bounded async Orchestrator-Workers + Rubric Evaluator-Optimizer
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
    repo_files: Dict[str, str], max_parallel: int = 4, max_eval_rounds: int = 3
) -> Tuple[Dict[str, str], List[str]]:
    audit_log: List[str] = []
    subtasks = await orchestrator_plan("AuthV2", repo_files)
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

Follow how the pipeline handles `sample_repo` (`3` files, only `2` touching `AuthV1`):

| Stage | Active Component | State / Output | Why this step saves cost or raises quality |
|---:|---|---|---|
| **1** | `orchestrator_plan` | Emits `[billing.py, orders.py]`; skips `health.py` | Dynamic decomposition avoids wasting worker tokens on untouched modules. |
| **2** | `execute_worker` (`gather`) | Both workers run under `Semaphore(4)` concurrently | Wall-clock time equals **1** worker call instead of `2` sequential calls; workers stay isolated. |
| **3** | `EVALUATOR_ROUND_1` | `FAILED -> ['billing.py: leftover deprecated...', 'orders.py: leftover...']` | Pinpoints exact file + defect string rather than regenerating unaffected code. |
| **4** | `optimizer_repair` + `ROUND_2` | Replaces stale imports -> `EVALUATOR_ROUND_2: PASSED (0 defects)` | Converges in 2 bounded rounds; `health.py` was never touched or risked. |

### 8 · ⚠️ Caveats & production gotchas
- **Unbounded fan-out rate-limit storms:** If an Orchestrator plans `85` subtasks and fires `asyncio.gather` without an `asyncio.Semaphore`, all `85` requests hit your model endpoint simultaneously, triggering `429 Too Many Requests` cascading retries. Always cap in-flight concurrency (`Semaphore(8..16)`) and cap maximum planned subtasks (`<= 20` per wave).
- **Voting correlation blind spots:** Running the exact same model with the exact same prompt 5 times at `temperature = 0.2` does **not** give 5 independent votes—shared pretraining biases make all 5 voters fail on the same tricky edge case! True **Voting** requires diverse system personas (e.g., *Security Auditor* vs. *Performance Profiler* vs. *API Ergonomics Reviewer*) or distinct model families.
- **Evaluator-Optimizer oscillation:** Without passing *prior failed attempts* or explicit monotonic criteria, Round 2 fixes Defect A while re-introducing Defect B, and Round 3 flips back to Defect A. Keep previous round critiques visible to the Optimizer and cap iterations (`max_eval_rounds = 2..3`).

### 9 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Routing needs a heavy frontier model so it doesn't misroute."* | A fine-tuned or few-shot small fast model (`Haiku` / `GPT-4.1-mini` / `Flash`) with constrained enum output + confidence fallback routes in `< 300 ms` at ~1/20th frontier cost, escalating low-confidence cases safely. |
| *"Evaluator-Optimizer means asking the same model 'Are you sure?' in the same thread."* | Naive *"Are you sure?"* prompts cause sycophantic flip-flopping (`Huang et al., arXiv:2310.01798`). Effective Evaluator-Optimizer grades against **external ground truth or an explicit decomposed rubric** in a dedicated critic prompt. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Combine Routing + Sectioning** on latency-critical user-facing chat (route intent in `< 300 ms`; run safety guardrail check in parallel with streaming generation, aborting stream only if guardrail trips).
- **🚫 Avoid Orchestrator-Workers when** the decomposition is always the exact same 3 steps (`Fetch -> Summarize -> Format`)—use a static Prompt Chain or Parallel Sectioning and save the extra Orchestrator planning turn!
- **⚖️ What you pay:** Multi-call orchestration multiplies token envelopes; monitor total tokens per completed business outcome (`cost_per_resolved_ticket`), not cost per single API call.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it live:** Instrument parent-child OpenTelemetry spans (`orchestrator.plan`, `worker.execute[i]`, `evaluator.round[r]`). Measure critical-path wall time vs. sum-of-spans CPU/GPU time—healthy Parallelization / Orchestrator-Workers runs show `sum_of_worker_durations / wall_duration >= 2.5×`.
- **Primary references:**
  - Anthropic Engineering, [*Building Effective Agents*](https://www.anthropic.com/research/building-effective-agents) — defines the Augmented LLM + 5 workflow patterns + autonomous agents.
  - Madaan et al., [*Self-Refine: Iterative Refinement with Self-Feedback* (`arXiv:2303.17651`)](https://arxiv.org/abs/2303.17651) & Huang et al., [*Large Language Models Cannot Self-Correct Reasoning Yet* (`arXiv:2310.01798`)](https://arxiv.org/abs/2310.01798) — why iterative refinement succeeds *with* grounded rubric/external feedback and fails *without* it.

---

## Orchestration Runtimes Under the Hood: LangGraph, Temporal & Thin SDK Loops

### 1 · In one line
🟠 **Depends (`✅ Canonical` FDE selection rule):** **Start with a ~50-line typed SDK loop (or PydanticAI) for stateless synchronous agents, adopt LangGraph when you need stateful cyclic graphs with human-in-the-loop `interrupt()` checkpoints and time-travel debugging, and adopt Temporal when long-running multi-minute/multi-day executions must survive worker crashes with zero re-billed LLM calls or duplicate side effects.**

### 2 · 🌍 Real-world analogy
> A **Thin SDK loop** is cooking dinner from memory in one continuous session—fast and zero paperwork, though if the power goes out halfway through, you throw everything out and start over. **LangGraph** is saving a **video-game quicksave slot** at the end of every room (superstep): you can pause for 3 days while a manager approves a purchase (`interrupt()`), reload save slot #4, or fork save slot #3 with a different prompt (**time-travel**). **Temporal** is an **aircraft black-box flight recorder + autopilot**: every radio reply from Air Traffic Control (LLM / tool Activity) is written to indestructible tape; if the flight computer reboots mid-flight, the replacement computer replays the tape in `3 milliseconds` up to the exact interrupted instruction without radioing ATC twice.

### 3 · The problem it solves
Plain in-memory `asyncio` loops work cleanly until three distributed-systems realities hit production:

| Production failure scenario | What happens in a plain in-memory `while` loop | How durable runtimes solve it |
|---|---|---|
| **1. Human approval required before `drop_production_index` (takes 4 hours on Slack)** | Holding an open HTTP request or Python coroutine in RAM for 4 hours dies on Kubernetes rolling deploys! | **LangGraph `interrupt(payload)`** persists channel state to Postgres and exits the worker cleanly; `Command(resume=approved)` rehydrates from checkpoint hours later. |
| **2. Pod OOMs at Turn 11 after spending $3.40 on 10 LLM calls and charging Stripe once** | Restarting the job re-runs Turns 1–10 from scratch—paying another $3.40 and risking double-charging Stripe! | **Temporal Event-Sourced Replay** feeds recorded `ActivityTaskCompleted` payloads from history for Steps 1–10 (`0` network calls!) and schedules only Step 11. |
| **3. Two parallel graph branches both update `state["findings"]`** | Race condition or silent last-writer-wins overwrite drops half the research findings. | **LangGraph BSP Channel Reducers** (`Annotated[list, operator.add]`) collect sibling writes in isolation and apply a deterministic merge at the superstep barrier. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **LangGraph's forcing constraint & invariant (Pregel BSP Determinism):** Graphs with cycles (`Agent -> Tool -> Agent`) and parallel fan-out cannot use simple topological sort. LangGraph models execution after Google's **Pregel Bulk Synchronous Parallel (BSP)** engine. Each **Superstep** runs in three strict phases:
  1. **Plan:** Select all nodes triggered by channels updated in the previous superstep.
  2. **Execute (Isolated Reads):** Active nodes run concurrently against a **frozen read-only snapshot** of state—sibling nodes never see each other's mid-superstep mutations! If a node calls `interrupt(question)`, pending writes from completed siblings are saved into the checkpoint's `pending_writes` table before halting so completed sibling work is not repeated on resume (provided side-effecting sub-steps inside an interrupted node are placed in prior nodes or wrapped idempotently, because the `interrupt()`-calling node itself re-executes from its top on resume!).
  3. **Update (Barrier Reduce):** Once all active nodes finish, each channel applies its registered **Reducer** (`reducer(current_val, node_writes_ordered_by_graph_def)`) and writes an immutable checkpoint tuple `(thread_id, step_n)`.
- **Temporal's forcing constraint & invariant (Deterministic Replay Equivalence):** **A Temporal `@workflow.defn` coroutine must produce the exact same sequence of Commands (`ScheduleActivityTask`, `StartChildWorkflow`, `StartTimer`) when re-executed against a recorded `EventHistory` as it did during original execution.** Therefore, **all** non-determinism—LLM API calls, MCP tool execution, `time.time()`, `uuid4()`, filesystem reads—is strictly forbidden in Workflow code and **must** execute inside `@activity.defn` functions whose serialized inputs/outputs are durably appended to the Temporal Server's history log.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    subgraph LG["LangGraph BSP Superstep"]
        SNAP["Frozen State Snapshot S_k"] --> NA["Node A (Parallel)"]
        SNAP --> NB["Node B (Parallel)"]
        NA --> BAR["Barrier + Channel Reducer<br/>operator.add(S_k, dA + dB)"]
        NB --> BAR
        BAR --> CKP["Persist Checkpoint S_{k+1}<br/>(Supports interrupt / fork)"]
    end
    subgraph TMP["Temporal Replay Recovery"]
        HIST["Event History Log<br/>Act_1=Done, Act_2=Done"] --> WFC["Replay Workflow Code<br/>(Instant Cache Hit on Act 1..2)"]
        WFC --> ACT3["Schedule Activity 3<br/>(Live LLM / Tool Call)"]
    end
```

Compare the four pragmatic architectural tiers an FDE chooses among on client engagements:

| Dimension | 1. Thin SDK (`openai` / `anthropic` + `while`) | 2. Type-Safe Agent SDK (`PydanticAI` / `Agents SDK`) | 3. Stateful Graph (`LangGraph`) | 4. Durable Execution (`Temporal` / `Restate`) |
|---|---|---|---|---|
| **Control & Debuggability** | **Maximum**—zero hidden magic; stack traces are 10 lines deep. | **High**—typed `RunContext[Deps]` DI + schema-validated outputs. | **Medium**—requires understanding supersteps, reducers, and checkpointers. | **High operational rigor**—strict deterministic sandbox rules + worker fleets. |
| **Crash Recovery Mid-Turn** | ❌ None (restarts from Turn 0) | ❌ None out-of-the-box (pairs well *inside* Temporal!) | ✅ Superstep & `pending_writes` Postgres checkpointing | ✅ **Gold standard**—per-Activity event sourcing, retries, heartbeats, sagas |
| **Human-in-the-Loop (`days`)** | Manual DB state table | Manual DB state table | ✅ Native `interrupt()` + `Command(resume=...)` | ✅ Native `workflow.wait_condition` + Signals |
| **Time-Travel State Forking** | Manual transcript replay | Manual transcript replay | ✅ Native `update_state` from any `checkpoint_id` | Workflow Reset to event ID |
| **Best Fit** | `< 30 s` synchronous copilots, CLI agents, microservices | Typed structured enterprise services & unit-testable DI | Complex multi-actor cyclic flows, interactive UI state streaming + HITL | Mission-critical background agents, billing/infra workflows, `minutes–weeks` SLAs |

> 💡 **Staff FDE Pattern (`PydanticAI / Thin SDK` *inside* `Temporal`):** These are not mutually exclusive! Many high-reliability production deployments write clean typed Python SDK calls *inside* Temporal Activities while Temporal's `@workflow.defn` owns the durable `while` loop, Signal approvals, and retry policies—getting distributed durability with zero prompt-framework bloat.

### 6 · 💻 Concrete Example (`🔴 Shared-State Clobber & Non-Deterministic Crash` vs. `🟢 Mini BSP + Replay Engine`)

```python
# fragment
# 🔴 Buggy / Naive: parallel mutation clobber + non-idempotent re-execution on crash
async def fragile_orchestrator(state: dict) -> dict:
    async def branch_a():
        state["findings"] = [await call_paid_llm("audit auth")]  # Overwrites branch_b!
    async def branch_b():
        state["findings"] = [await call_paid_llm("audit sql")]   # Overwrites branch_a!
    await asyncio.gather(branch_a(), branch_b())
    await charge_customer_card(state["user_id"], 99.00)          # If next line crashes, restart charges TWICE!
    return await call_paid_llm(f"Summarize {state['findings']}")
```

```python
# 🟢 Production-Grade & Complete: BSP reducer superstep + Temporal-style deterministic Activity replay
from __future__ import annotations

import operator
from dataclasses import dataclass, field
from typing import Any, Callable, Dict, List, Optional


# ── Part A: LangGraph-style BSP Superstep with Isolated Snapshot & Channel Reducers ──
def run_bsp_superstep(
    frozen_state: Dict[str, Any],
    parallel_nodes: List[Callable[[Dict[str, Any]], Dict[str, Any]]],
    reducers: Dict[str, Callable[[Any, Any], Any]],
) -> Dict[str, Any]:
    # 1. Execute: each node receives a shallow copy so sibling writes cannot race
    deltas = [node_fn(dict(frozen_state)) for node_fn in parallel_nodes]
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

Observe how **both** runs of `durable_incident_workflow` together execute **`3`** total live external calls—not `5`—despite crashing right before Step 3:

| Execution Run | `sequence_cursor` | Operation | History State (`completed_activities`) | Live Network Calls Executed | Why this guarantees durability |
|---|---:|---|---|---:|---|
| **BSP Step** | — | Parallel `Node A` + `Node B` | `findings = ['init_check', 'auth_ok', 'sql_ok']` | — | `operator.add` merges `findings`; only `Node B` wrote unreduced `status` (`<=1` write -> no `InvalidUpdateError`). |
| **Run 1 (Crash)** | `1` | `execute_activity("triage_llm")` | `{1: ('triage_llm', 'RDS pool exhausted...')}` | `1` | Misses history -> executes live LLM call and logs `(name, output)`. |
| **Run 1 (Crash)** | `2` | `execute_activity("create_ticket")` | `{1: ..., 2: ('create_ticket', 'INC-701(...)')}` | `2` | Misses history -> creates `INC-701` once and logs event `2`, then pod crashes! |
| **Run 2 (Replay)** | `1 -> 2` | Replay `"triage_llm"` & `"create_ticket"` | Verifies `recorded_name == activity_name`; hits `1` & `2` in `0 ms` | `2` (**unchanged!**) | Zero re-billed LLM tokens; any reordered Activity name raises `NondeterminismError`. |
| **Run 2 (Live)** | `3` | `execute_activity("summarize_llm")` | `{1: ..., 2: ..., 3: ('summarize_llm', 'Resolved via INC-701(...)')}` | `3` | Resumes deterministically at the exact unexecuted boundary (`seq_id = 3`). |

### 8 · ⚠️ Caveats & production gotchas
- **LangGraph `interrupt()` re-runs the node from its top:** When `Command(resume=val)` wakes a paused LangGraph node, execution starts at **line 1 of that node function**, returning `val` when control reaches `interrupt()`. If you placed an uncached LLM call or database `INSERT` *above* `interrupt()` inside the same node, it **will execute twice**! Always isolate side effects into a preceding node before the `interrupt()` node (or wrap them in an idempotent cache).
- **Temporal Event History payload bloat (`50 MB` / `51,200` events hard limit):** Passing 5 MB base64 PDFs or 150K-token full message transcripts as arguments/return values on *every* Temporal Activity rapidly hits Temporal's `2 MB` gRPC blob limit and `50 MB` workflow history cap! Store large context blobs/artifacts in S3/Postgres (Claim-Check pattern) and pass lightweight content-addressed URI pointers across Activity boundaries, using `workflow.continue_as_new()` for ultra-long-lived sessions (`> 500` turns).
- **Versioning live durable workflows:** Deploying a code change that adds a new Activity *before* Step 2 while 1,000 workflows are sleeping at Step 2 causes `NondeterminismError` on replay (`expected create_ticket at seq 2, saw validate_user`) unless guarded with `workflow.patched("v2-validate-user")`!

### 9 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"LangGraph makes LLM calls deterministic on crash."* | LangGraph checkpoints *completed node outputs*—if a worker crashes *mid-way* inside a 4-call node, re-running that node re-invokes those LLM calls unless each call is its own node/task (`@task`). |
| *"Temporal is too heavy for Python AI engineers."* | Temporal's `temporalio` Python `asyncio` SDK lets you wrap existing OpenAI/Anthropic async functions with a single `@activity.defn` decorator while keeping normal Python `while`/`if` syntax. |
| *"Using a framework improves prompt reasoning quality."* | Models never see LangGraph or Temporal—they only see the **exact wire JSON tokens** discussed in Chapter 01! A messy prompt inside a sophisticated graph still produces messy outputs. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use a Thin SDK / PydanticAI when:** Shipping synchronous endpoints (`< 20 s`), CLI harnesses, or unit-tested microservices where retry-from-scratch on rare pod restarts is completely acceptable.
- **✅ Use LangGraph when:** Building interactive stateful assistants needing UI state streaming, branching cyclic flows, human-in-the-loop `interrupt()`, and checkpoint time-travel inspection.
- **✅ Use Temporal when:** Orchestrating multi-minute to multi-week background agents, enterprise financial/infra mutations, or multi-system sagas where pod restarts must never lose paid progress or duplicate side effects.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it live:** In LangGraph, call `graph.get_state_history(config)` to inspect every superstep's channel snapshot and `next` pending nodes, and test resuming from a historical `checkpoint_id`. In Temporal (`temporalio.worker`), run `await Replayer(workflows=[MyWorkflow]).replay_workflow(WorkflowHistory.from_json(wf_id, history_json))` inside CI unit tests so any accidental non-determinism fails PR builds before reaching staging!
- **Primary references:**
  - Malewicz et al. (Google), [*Pregel: A System for Large-Scale Graph Processing*](https://dl.acm.org/doi/10.1145/1807167.1807184) — Bulk Synchronous Parallel superstep & combiner foundations underlying LangGraph.
  - [LangGraph Persistence, Reducers & `interrupt()` Documentation](https://langchain-ai.github.io/langgraph/concepts/low_level/) — official channel reducer, superstep transaction, and human-in-the-loop execution model.
  - [Temporal Deterministic Workflow Constraints](https://docs.temporal.io/workflows#deterministic-constraints) & [Temporal Python SDK Core Application Guide](https://docs.temporal.io/develop/python/core-application) — event-sourced replay invariants, sandbox determinism rules, and `Replayer` testing.
  - [PydanticAI Documentation](https://ai.pydantic.dev/) — type-safe `RunContext` dependency injection and structured validation over thin model loops.

---

## 🧩 Design patterns in play

| Agentic Mechanism | Classic Systems / GoF Pattern | Honesty Badge & Why It Qualifies |
|---|---|---|
| **Prompt Chaining + Code Gates** | **Pipes and Filters + Design by Contract** ✅ | Each stage transforms typed input into typed output, guarded by deterministic postcondition assertions before advancing. |
| **Routing Workflow** | **Content-Based Router (Enterprise Integration)** ✅ | Inspects message intent/complexity once and dispatches to specialized downstream handlers or fast model tiers. |
| **LangGraph Checkpoints & Time-Travel** | **Memento + Bulk Synchronous Parallel** ✅ | Externalizes complete internal graph channel state into an immutable snapshot without violating node encapsulation, supporting restore and fork. |
| **Temporal Replay + Activities** | **Event Sourcing + Saga / Command Log** ✅ | Reconstructs live execution state purely by folding an append-only history of completed Activity events, enabling compensating rollbacks on failure. |
| **Claim-Check Payload Offloading** | **Claim Check (EIP)** ✅ | Stores heavy LLM artifacts in object/DB storage and passes lightweight reference keys through durable workflow event logs. |

```mermaid
flowchart LR
    IN["Input Event"] --> CBR["Content-Based Router<br/>(Fast Classifier)"]
    CBR --> PF["Pipes & Filters<br/>(LLM Step -> Code Gate)"]
    PF --> MEM["Memento Checkpoint<br/>(BSP State Snapshot)"]
    MEM --> ES["Event-Sourced Activity Log<br/>(Replay-Safe Side Effects)"]
```

---

## 🎤 Senior-level & FDE interview questions

1. **Draw the crisp architectural line between a Workflow and an Autonomous Agent. Why do Staff FDEs push teams toward Workflows first?**
   In a **Workflow**, deterministic host code owns the control-flow graph (`if`, `for`, fan-out, termination) and invokes LLMs for bounded cognitive steps. In an **Autonomous Agent**, the LLM owns the program counter inside a `while` loop—deciding which tools to run, how to recover from errors, and when to stop. Because unverified per-step error rates compound exponentially (`0.95¹⁵ ≈ 46.3%`) and autonomous loops introduce unbounded cost/latency tails, Workflows deliver dramatically higher predictability, auditability, and unit-testability whenever the process skeleton is known.

2. **Show mathematically how deterministic Programmatic Gates rescue multi-step reliability—both under idealized and imperfect verifier recall.**
   With raw step reliability `p = 0.95` (`ε = 0.05`) across `N = 15` steps, unverified reliability is `0.95¹⁵ = 46.33%`. A deterministic gate with defect-detection recall `r` and `R` independent repair retries yields per-step failure `fail_step = ε(1 - r) + ε·r·ε^R`. Under an idealized `r = 1.00` syntax/compiler check (`R = 2`), `fail_step = 0.05³ = 0.000125` (`(1 - 0.000125)¹⁵ = 99.81%`). Even with realistic imperfect recall `r = 0.90` (`R = 2`), `fail_step = 0.0051125`, achieving **`92.60%`** end-to-end reliability—nearly doubling the unverified loop without overclaiming perfection.

3. **When does Orchestrator-Workers beat Parallel Sectioning, and what is its main operational failure mode?**
   Use **Parallel Sectioning** when the parallel branches are statically known at design time (e.g., always run *Security Check*, *Style Check*, and *Summary* concurrently). Use **Orchestrator-Workers** when the *count and scope* of subtasks depend on runtime discovery (e.g., searching a repo and spawning `1..M` per-file migration workers). Its primary failure mode is **unbounded fan-out rate-limit storms** (`429` cascades) if `M` is uncapped or workers lack an `asyncio.Semaphore`.

4. **Why does naive "Ask the LLM if its answer is right" fail in Evaluator-Optimizer loops, and what makes Evaluator-Optimizer actually work?**
   Without new external information or decomposed criteria, self-critique prompts suffer from sycophantic drift—flipping correct answers to wrong ones as often as fixing wrong ones (`arXiv:2310.01798`). Evaluator-Optimizer works when **verification is strictly easier than single-pass generation** and the Evaluator checks against an explicit, decomposed boolean rubric or deterministic tool outputs (compiler diagnostics, retrieved source spans), emitting specific defect coordinates back to the Optimizer.

5. **🔍 Diagnose: In LangGraph, three parallel research nodes run concurrently and each returns `{"sources": [found_url]}`, yet the downstream synthesizer either crashes with `InvalidUpdateError` or sees only one URL.**
   By default, untyped or plain TypedDict channels use `LastValue` semantics (allowing at most one write per superstep, raising `InvalidUpdateError` on concurrent writes—or overwriting in naive custom dicts). Declare the state field with an explicit associative **Reducer**: `sources: Annotated[list[str], operator.add]` (or a custom set-union reducer) so the BSP barrier merges all three node writes deterministically.

6. **🔍 Diagnose: A developer puts `await send_slack_dm(user, "Approve deploy?")` right above `decision = interrupt("approve?")` inside a single LangGraph node. Users complain they get TWO identical Slack DMs!**
   When `Command(resume=True)` resumes a paused LangGraph execution, the node that called `interrupt()` **re-executes from its first line** (returning the resume value when it hits `interrupt()`). Any side effect placed *above* `interrupt()` in the same node runs once before pausing and a second time upon resuming! Move `send_slack_dm` into a dedicated prior node (or make it idempotent by message key).

7. **Explain how Temporal recovers an agent crashed at Turn 14 without re-running Turns 1–13 against OpenAI/Anthropic, and name three coding mistakes that break it.**
   Temporal persists every completed `@activity.defn` output in an append-only `EventHistory`. On worker recovery, a new worker replays the `@workflow.defn` function from line 1; whenever `execute_activity` reaches sequence `1..13`, the SDK intercepts the call and immediately returns the recorded payload from `EventHistory` in memory, only dispatching live network work at sequence `14`. Three mistakes break replay: (1) calling `datetime.now()` / `uuid4()` / `random` directly in workflow code instead of `workflow.now()` / `workflow.uuid4()`; (2) making direct HTTP/LLM calls outside Activities; and (3) deploying reordered Activity calls to running workflows without `workflow.patched()`.

8. **Why should Temporal Activities executing mutating agent tools ALWAYS carry an idempotency key?**
   Temporal guarantees **at-least-once** Activity execution: if a tool Activity charges Stripe or creates a Jira ticket and the worker pod dies `5 ms` before acknowledging completion to the Temporal Server, Temporal retries the Activity after `start_to_close_timeout`. Passing a deterministic idempotency key (`f"{workflow_id}-{activity_id}"`) ensures downstream APIs deduplicate the retry safely.

9. **A client asks whether to build their new coding assistant on a raw SDK `while` loop, PydanticAI, LangGraph, or Temporal. Walk through your FDE decision matrix.**
   Ask two orthogonal questions: (a) **Execution lifespan & failure cost**—if runs take `< 30 s` interactively and restarting on rare pod deploy is fine, skip distributed replay overhead and use a **Thin SDK loop** or **PydanticAI** (for clean dependency injection and schema validation); if runs span hours/days or touch billing/production infra, use **Temporal** (often calling PydanticAI/SDK helpers inside Activities). (b) **Graph & HITL topology**—if the product centers on interactive chat threads with UI state streaming, branching cycles, `interrupt()` approvals, and state forking, **LangGraph** provides native primitives out of the box.

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Climb the complexity ladder one rung at a time (`Single Augmented LLM -> Prompt Chain -> Routing/Parallel -> Orchestrator/Eval-Opt -> Autonomous Loop`), proving each upgrade against a held-out eval set.
- [ ] **Hard rule:** Wrap **every** autonomous `while` loop in three non-negotiable harness guards: `max_steps`, cumulative `max_cost_usd` / token ceiling, and canonical tool-argument cycle detection.
- [ ] **Hard rule:** Insert deterministic **Programmatic Gates** (`JSON Schema`, `SQL EXPLAIN`, AST/compiler checks, citation substring verification) between multi-step LLM calls rather than chaining unverified outputs.
- [ ] **Hard rule:** Bound every dynamic fan-out (`Orchestrator-Workers` / `Parallelization`) with both a maximum subtask count (`<= 20`) and an `asyncio.Semaphore` concurrency cap.
- [ ] **Hard rule:** In LangGraph, declare explicit **channel reducers** (`Annotated[list, operator.add]` or custom deduplicating reducers) on every state field written by parallel superstep branches.
- [ ] **Hard rule:** Never place non-idempotent side effects (`send_email`, `charge_card`, uncached LLM calls) *above* `interrupt()` inside the same LangGraph node—split them into a prior node.
- [ ] **Hard rule:** In Temporal, isolate **all** LLM calls, MCP tool calls, filesystem I/O, clocks, and UUID generation inside `@activity.defn` functions (or `workflow.now()` / `workflow.uuid4()`); enforce replay tests in CI.
- [ ] **Hard rule:** Attach deterministic idempotency keys (`workflow_id + step_seq`) to every mutating tool Activity so automatic retries never duplicate real-world side effects.
- [ ] **Judgement call:** Emit a "1 step remaining—synthesize partial results now" prompt injection right before hitting `max_steps` instead of hard-killing an exploratory agent with zero output.
- [ ] **Judgement call:** Route high-volume traffic through a fast, cheap classifier (`Haiku` / `mini` / `Flash`) first, reserving frontier reasoning models for complex or low-confidence branches.
- [ ] **Judgement call:** Use diverse critic personas or external tool ground truth in `Evaluator-Optimizer` loops (`max_rounds <= 3`), passing previous defects forward to prevent A/B oscillation.
- [ ] **Judgement call:** Offload multi-megabyte tool payloads and full transcripts via the **Claim-Check** pattern (S3/Postgres URI pointers) rather than stuffing raw blobs into Temporal Event History or LangGraph checkpoints.
- [ ] **Judgement call:** Keep framework surface thin—prefer plain typed Python/TypeScript functions inside Activities/nodes so prompt and tool payloads remain 100% transparent on the wire.
- [ ] **Judgement call:** Track **total tokens and wall-clock latency per verified task completion**, not per single LLM call—a 3-call workflow that succeeds 99% of the time beats a 1-call prompt that triggers human rework 30% of the time.

---

**Previous:** [01 · LLM Inference, KV Cache & Tool-Calling Internals ←](01-llm-inference-and-tool-calling-internals.md) · **Index:** [README](README.md) · **Next:** [03 · Context Engineering, Compaction & Memory Architectures →](03-context-engineering-and-memory-architectures.md)
