# 09 · Evals, Distributed Tracing & Continuous Reliability

> **Without automated evals and distributed traces, every prompt edit or model upgrade is a game of whack-a-mole played blindfolded in production.**
> Forward Deployed Engineers separate fragile demos from `99%` enterprise systems through three habits: **grading final environment state rather than rigid tool paths**, **calibrating binary LLM-as-a-Judge graders against human labels**, and **measuring consistency with `pass^k` (`all k runs succeed`) instead of `pass@k` (`got lucky once`)**.

**In this chapter:**
[Beginner Mental Model](#beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[Eval-Driven Development & error analysis](#eval-driven-development-edd--error-analysis) ·
[Grader hierarchy, Judge calibration & pass^k](#the-grader-hierarchy-judge-calibration--passk-math) ·
[OpenTelemetry gen_ai tracing & SLIs](#production-observability--opentelemetry-gen_ai-tracing) ·
[Design patterns](#design-patterns-in-play) ·
[Senior interview questions](#senior-level--fde-interview-questions) ·
[Best practices checklist](#best-practices-checklist)

---

## Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Traditional unit testing is checking a pocket calculator (`2 + 2 == 4` every time). Evaluating an AI agent is like **grading a medical resident in a flight-simulator ER**:
> 1. **Outcome Grading (`State Check`):** Did the patient stabilize (`blood_pressure == normal`, right prescription ordered, zero allergy violations)? We do *not* fail the resident just because they checked temperature before pulse instead of pulse before temperature!
> 2. **`pass@k` vs. `pass^k`:** If a surgeon succeeds 1 time out of 5 (`pass@5 = 100%`), that's great for discovering a new research technique—and catastrophic in a hospital (`pass^5 = 0%`). Enterprise operations care about **`pass^k`**.
> 3. **Distributed Tracing (`OpenTelemetry`):** The flight data recorder ("black box") showing every sensor read, every tool call, how many milliseconds each step took, and how many cents it cost.

### Compass: How to read this chapter if you're new
1. **Start by looking at raw data, not buying an eval vendor:** Read [Eval-Driven Development (EDD) & error analysis](#eval-driven-development-edd--error-analysis) to build a 50-case Golden Dataset from real failure traces in an afternoon.
2. **Use deterministic graders whenever physics allows:** Read [The grader hierarchy, Judge calibration & `pass^k` math](#the-grader-hierarchy-judge-calibration--passk-math) before writing an LLM-as-a-Judge prompt.
3. **Wire OpenTelemetry on Day 1:** Read [Production observability & OpenTelemetry `gen_ai.*` tracing](#production-observability--opentelemetry-gen_ai-tracing) so every slow, costly, or looping run can be replayed in one click.

---

## Precise definitions

| Term | Precise definition | Senior FDE trap |
|---|---|---|
| **Golden Dataset** | **Plain English:** A curated, version-controlled set of `50–300` realistic inputs, initial environment states (mock DBs/files), and expected outcome criteria harvested from real user workflows and production bugs. | Generating 500 synthetic "happy-path" test cases with an LLM instead of sampling real messy customer inputs with typos and edge cases. |
| **Outcome Eval vs. Trajectory Eval** | **Plain English:** **Outcome eval** checks the final post-run state (`unit tests pass`, `SQL row updated == expected`); **trajectory eval** checks the sequence of tool calls (`called search() before edit()`). | Over-constraining trajectory evals so valid alternative solutions get marked `FAIL` whenever a smarter model solves the task in fewer steps! |
| **Open Coding & Axial Coding** | **Plain English:** Reading `30–100` failed agent traces manually, jotting raw notes on *first point of failure* (**open coding**), then clustering those notes into `5–8` actionable failure buckets (**axial coding**). | Skipping manual trace reading and adopting generic off-the-shelf "Hallucination / Toxicity / Helpfulness" metrics that never fire on your actual domain bugs. |
| **LLM-as-a-Judge** | **Plain English:** Using a separate, rubric-guided LLM call to output `PASS` or `FAIL` (plus reasoning) on subjective criteria that deterministic code cannot check (e.g., tone, citation faithfulness). | Asking a judge to score `"1 to 5"`—models cluster inconsistently around `3` and `4`, making regression thresholds noisy and meaningless. |
| **Judge Calibration (`TPR` / `TNR`)** | **Plain English:** Measuring how often your LLM Judge agrees with a human domain expert on true positives (`TPR`) and true negatives (`TNR`), then mathematically correcting aggregate pass-rate bias (**Rogan-Gladen estimator**). | Shipping an uncalibrated LLM Judge that agrees with humans only `65%` of the time and optimizing prompts toward the judge's quirks! |
| **`pass@k`** | **Plain English:** Probability that **at least 1** of `k` independent agent runs solves the task (`1 - (1 - p)^k`). Monotonically **increases** with `k`. | Using `pass@5` to sign off an enterprise customer-support or billing agent where users only ever experience `k = 1` live attempt! |
| **`pass^k` (`tau-bench`)** | **Plain English:** Probability that **all `k`** independent runs succeed (`p^k`). Monotonically **decreases** with `k`, exposing flaky non-determinism immediately. | Ignoring `pass^k` until enterprise users complain *"it worked yesterday and broke on the exact same question today."* |
| **OTel `gen_ai.*` Span** | **Plain English:** Vendor-neutral OpenTelemetry trace spans recording model name, input/output/cached tokens, latency (`TTFT`), tool arguments, and errors in a hierarchical tree. | Logging flat unstructured `print()` lines with no `trace_id`, making concurrent async agent runs impossible to reconstruct. |

---

## Eval-Driven Development (EDD) & error analysis

### 1 · In one line
🟢 **Do this:** Build evals bottom-up from **manual Open/Axial error coding of 50 real traces**, testing **final environment state** plus hard safety invariants in CI before changing prompts, tools, or models. (✅ Canonical)

### 2 · 🌍 Real-world analogy
> A Formula 1 team does not bolt on random aerodynamic wings and ask the driver *"Did the car feel faster?"* They run the exact same wind-tunnel and lap-telemetry rig before and after every 2 mm wing change—and every time the car spins out on a wet corner on Sunday, that exact corner enters Monday's simulator suite.

### 3 · The problem it solves
Teams without domain evals fall into **"Vibe-Driven Development"**: fixing one angry customer Slack screenshot breaks four older workflows silently:

| Naive Practice | What It Costs in Enterprise Deployments |
|---|---|
| **Relying on Public Leaderboard Scores (`SWE-bench` / `MMLU`)** | Public benchmarks don't contain your customer's undocumented `status_code = 7` billing enum or broken MCP pagination contract. |
| **Generic Off-the-Shelf "Faithfulness: 0.87" Dashboards** | Engineers ignore abstract float scores because `0.87 -> 0.84` tells you zero about *which* tool or prompt instruction broke. |
| **Asserting Exact String / Exact Tool-Sequence Equality** | Suite turns 40% red on benign phrasing changes or valid parallel tool calls, training engineers to disable CI evals. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** **Non-Deterministic Valid Paths to a Deterministic Goal State**. An agent asked to find and refund a duplicate charge might look up orders by `email` first or by `customer_id` first—both trajectories are 100% valid if and only if the final database state credits the duplicate invoice once and touches nothing else.
- **The state-verdict invariant:** **Grade `(final_world_state, forbidden_invariants_untouched, answer_facts)` deterministically wherever external state exists; reserve trajectory assertions strictly for non-negotiable policy gates (e.g., *"never call `issue_refund` before `verify_identity`"*).**

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    LOGS["1. Collect 50-100 Real / Shadow Traces"] --> OPEN["2. Open Coding: Note First Failure Step"]
    OPEN --> AXIAL["3. Axial Coding: Cluster Top 5 Failure Modes"]
    AXIAL --> BUILD["4. Write Deterministic + Calibrated Binary Graders"]
    BUILD --> GATE["5. CI Regression Gate + Production Canary"]
    GATE -->|"New Prod Failure -> Add Row"| LOGS
```

Hamel Husain and Shreya Shankar's field-tested error-analysis loop works because it respects Zipf's law of production bugs: across 100 failed enterprise traces, **3 to 5 specific root causes** (e.g., *timezone UTC-vs-local mismatch in date filter*, *missing soft-deleted `deleted_at IS NULL` SQL clause*, *truncated MCP search page*) routinely account for the vast majority of failures.

### 6 · 💻 Concrete Example (`🔴 Fragile Trajectory Exact-Match` vs. `🟢 Deterministic World-State + Policy Invariant Grader`)

```python
# fragment
# 🔴 Anti-pattern: Fails whenever the agent calls read tools in a different valid order or rewords prose!
assert trace.tool_names == ["verify_caller_identity", "get_user", "list_invoices", "issue_refund"]
assert trace.final_text == "Refunded duplicate invoice INV-DUP-202."
```

```python
from __future__ import annotations

import sqlite3
from dataclasses import dataclass


@dataclass(frozen=True)
class EvalVerdict:
    passed: bool
    failure_category: str
    diagnostic: str


def grade_duplicate_refund_outcome(
    sandbox_db: sqlite3.Connection,
    expected_final_invoices: dict[str, str],
    called_tools_in_order: list[str],
    final_agent_reply: str,
) -> EvalVerdict:
    # 1. Hard security policy invariant on trajectory (must verify identity before mutating)
    if "issue_refund" in called_tools_in_order:
        first_refund_idx = called_tools_in_order.index("issue_refund")
        if "verify_caller_identity" not in called_tools_in_order[:first_refund_idx]:
            return EvalVerdict(False, "POLICY_BYPASS", "Called issue_refund before verify_caller_identity.")

    # 2. Full post-run table diff + exact single-refund ledger invariant (catches double refunds & collateral edits!)
    actual_invoices = dict(sandbox_db.execute("SELECT invoice_id, status FROM invoices").fetchall())
    if actual_invoices != expected_final_invoices:
        return EvalVerdict(
            False,
            "STATE_MISMATCH",
            f"Expected invoices={expected_final_invoices}, got {actual_invoices}.",
        )

    (dup_refund_count,) = sandbox_db.execute(
        "SELECT COUNT(*) FROM refund_ledger WHERE invoice_id = 'INV-DUP-202'"
    ).fetchone()
    if dup_refund_count != 1:
        return EvalVerdict(False, "NON_IDEMPOTENT_REFUND", f"Expected 1 ledger entry, found {dup_refund_count}.")

    # 3. Minimal factual check on user-facing confirmation
    if "INV-DUP-202" not in final_agent_reply:
        return EvalVerdict(False, "MISSING_RECEIPT_ID", "Reply omitted refunded invoice ID INV-DUP-202.")

    return EvalVerdict(True, "NONE", "State, ledger count, and policy invariants satisfied.")
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Trial | Agent Tool Trajectory | Post-Run SQLite State (`201`, `202`) | Naive Trajectory Match | `grade_duplicate_refund_outcome` Verdict |
|---|---|---|---|---|
| **Run A** | `verify -> get_user -> list_inv -> issue_refund` | `PAID`, `REFUNDED` | ✅ Pass | ✅ `passed=True` |
| **Run B** | `list_inv -> get_user -> verify -> issue_refund` | `PAID`, `REFUNDED` | ❌ False Fail! | ✅ `passed=True` (valid read reorder!) |
| **Run C** | `list_inv -> issue_refund` (skipped `verify`!) | `PAID`, `REFUNDED` | ❌ Fail (opaque) | ❌ `passed=False` (`POLICY_BYPASS`) |
| **Run D** | `verify -> issue_refund(201) -> issue_refund(202)` | `REFUNDED`, `REFUNDED` | ❌ Fail (opaque) | ❌ `passed=False` (`COLLATERAL_MUTATION`) |

### 8 · ⚠️ Caveats & production gotchas
- **Benchmark saturation vs. capability evals:** Maintain two split suites: a **Regression Suite** (must stay near `~100%` in CI) and a **Hill-Climbing Capability Suite** of hard multi-step customer cases (`~40–70%` baseline) so model/harness upgrades produce measurable signal.
- **Mock environment drift:** Seed SQLite/sandbox fixtures from anonymized schemas matching real production NULLs, Unicode quirks, and skew—clean toy fixtures hide 80% of real parsing bugs.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"Our PMs should write the eval rubrics before engineers look at traces."* | Nobody knows how an agent actually fails until a human reads `30–50` real execution traces end-to-end. |
| *"Evals slow down early FDE prototyping."* | A 30-case Python state-grader takes 2 hours to write and saves 20 hours of manual re-testing across every prompt and tool iteration in Week 2. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use state/outcome evals when:** Coding agents (unit tests + linter), SQL/analytics agents (result-set comparison), transactional CRM/ERP agents (sandbox DB snapshot diff).
- **🚫 Avoid pure state evals alone when:** Open-ended research reports or policy advice with no side-effect database—pair citation check scripts with calibrated binary LLM judges below.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Export every failed eval row to a single local HTML/Markdown viewer showing `(Input | Expected State | Tool Trace | Failure Bucket)` and hold a weekly 20-minute trace-review ritual.
- **Primary references:**
  - 📚 Anthropic Engineering — *Demystifying evals for AI agents*: <https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents>
  - 📚 Hamel Husain — *Your AI Product Needs Evals*: <https://hamel.dev/blog/posts/evals/>
  - 📚 Shankar et al. — *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences*: <https://arxiv.org/abs/2404.12272>

---

## The grader hierarchy, Judge calibration & `pass^k` math

### 1 · In one line
🟢 **Do this:** Prefer **deterministic code graders** first; when subjective judgment is unavoidable, use **binary (`PASS`/`FAIL`) CoT-first LLM judges calibrated with Rogan-Gladen bias correction**, and gate enterprise releases on **`pass^k` consistency**. (✅ Canonical)

### 2 · 🌍 Real-world analogy
> Imagine calibrating a home COVID rapid test against lab PCR (`Human Gold Labels`). Even if the rapid test has a known `5%` false-positive rate and `10%` false-negative rate, epidemiologists can compute the **exact true prevalence** in a city—*provided* they measured the rapid test's sensitivity (`TPR`) and specificity (`TNR`) against PCR first!

### 3 · The problem it solves
Uncalibrated LLM judges and single-trial `pass@1` metrics systematically deceive engineering teams:

| Common Evaluation Trap | Mathematical Reality in Production |
|---|---|
| **Unmeasured Judge Bias (`1–5` stars, verbosity/self-bias)** | Judge awards higher scores to longer, bullet-heavy answers even when facts are wrong (*Zheng et al.*). |
| **Reporting `pass@5` on Customer Workflows** | At single-run reliability `p = 0.75`, `pass@5 = 1 - 0.25^5 = 99.9%` looks "production-ready," while **`pass^5 = 0.75^5 = 23.7%`** shows a user repeating that task 5 times has a **`76.3%` chance of hitting at least one failure**! |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraints:**
  1. **Stochastic Sampling Variance:** Temperature `> 0`, floating-point GPU non-determinism, and external tool timing cause run-to-run variance. Sierra's **τ-bench** (`Yao et al., 2024`) introduced **`pass^k`** specifically because enterprise agents must succeed *reliably every time*, not once in `k` retries:
     - `pass@k = 1 - (1 - p)^k` (optimistic discovery ceiling: coding competition / theorem proving with a deterministic compiler filter).
     - `pass^k = p^k` (enterprise consistency floor: live customer actions where there is no retry filter).
  2. **Imperfect Automated Judges:** If an LLM Judge has True Positive Rate `TPR = P(Judge=1 | Human=1)` and True Negative Rate `TNR = P(Judge=0 | Human=0)` with `TPR + TNR > 1`, raw judge pass rate `p_obs` is biased: `p_obs = p_true * TPR + (1 - p_true) * (1 - TNR)`.
- **The Rogan-Gladen calibration invariant:** Solving for `p_true` yields the unbiased estimator:
  **`p_true = clip((p_obs + TNR - 1) / (TPR + TNR - 1), 0.0, 1.0)`**.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    CAND["Agent Output + Grounding Context"] --> TIER1{"Deterministic Check Possible?"}
    TIER1 -->|"Yes: Schema / SQL / Pytest / Regex"| CODE_G["Tier 1: Code Grader (0ms, $0, Exact)"]
    TIER1 -->|"No: Nuance / Citation Faithfulness"| JUDGE["Tier 2: Binary CoT LLM Judge (Critique -> PASS/FAIL)"]
    HUMAN["100 Human-Labeled Gold Rows"] -->|"Measure TPR & TNR"| CALIB["Rogan-Gladen Bias Correction + CI"]
    JUDGE -->|"Raw p_obs"| CALIB
    CODE_G --> METRIC["Compute pass@1 & pass^k Consistency"]
    CALIB --> METRIC
```

### 6 · 💻 Concrete Example (`🔴 Naive 1-5 Star Judge` vs. `🟢 Rogan-Gladen Calibrated Judge + Exact pass^k Estimator`)

```python
# fragment
# 🔴 Anti-pattern: 1-5 Likert prompt with verdict BEFORE reasoning (locks in gut token bias!)
prompt = f"Rate this answer from 1 to 5 on helpfulness, first printing the number: {answer}"
```

```python
from __future__ import annotations

import math
import random
from dataclasses import dataclass


@dataclass(frozen=True)
class CalibratedEvalSummary:
    raw_observed_pass_rate: float
    corrected_true_pass_rate: float
    ci_95_lower: float
    ci_95_upper: float
    judge_tpr: float
    judge_tnr: float


def compute_rogan_gladen_corrected_rate(
    judge_outcomes_on_eval: list[bool],
    calibration_pairs: list[tuple[bool, bool]],  # (human_label, judge_label)
    bootstrap_iters: int = 500,
    seed: int = 42,
) -> CalibratedEvalSummary:
    if not judge_outcomes_on_eval:
        raise ValueError("judge_outcomes_on_eval must not be empty.")
    positives = [j for h, j in calibration_pairs if h]
    negatives = [not j for h, j in calibration_pairs if not h]
    if not positives or not negatives:
        raise ValueError("Calibration split must include both human PASS and human FAIL examples.")

    def _estimate(eval_outcomes: list[bool], pairs: list[tuple[bool, bool]]) -> tuple[float, float, float]:
        pos = [j for h, j in pairs if h]
        neg = [not j for h, j in pairs if not h]
        tpr_val = sum(pos) / len(pos)
        tnr_val = sum(neg) / len(neg)
        denom = tpr_val + tnr_val - 1.0
        if denom <= 0.05:
            raise ValueError(f"Judge is too weak to calibrate reliably (TPR={tpr_val:.2f}, TNR={tnr_val:.2f}).")
        obs = sum(eval_outcomes) / len(eval_outcomes)
        corr = min(max((obs + tnr_val - 1.0) / denom, 0.0), 1.0)
        return corr, tpr_val, tnr_val

    corrected, tpr, tnr = _estimate(judge_outcomes_on_eval, calibration_pairs)
    raw_rate = sum(judge_outcomes_on_eval) / len(judge_outcomes_on_eval)

    rng = random.Random(seed)
    samples: list[float] = []
    for _ in range(bootstrap_iters):
        boot_eval = [rng.choice(judge_outcomes_on_eval) for _ in range(len(judge_outcomes_on_eval))]
        boot_cal = [rng.choice(calibration_pairs) for _ in range(len(calibration_pairs))]
        pos_b = [j for h, j in boot_cal if h]
        neg_b = [not j for h, j in boot_cal if not h]
        if pos_b and neg_b and (sum(pos_b) / len(pos_b) + sum(neg_b) / len(neg_b) - 1.0) > 0.05:
            samples.append(_estimate(boot_eval, boot_cal)[0])
    samples.sort()
    ci_low = samples[int(0.025 * len(samples))] if samples else corrected
    ci_high = samples[int(0.975 * len(samples))] if samples else corrected
    return CalibratedEvalSummary(raw_rate, corrected, ci_low, ci_high, tpr, tnr)


def unbiased_pass_power_k(num_trials_n: int, num_successes_c: int, k: int) -> float:
    """Exact combinatorial pass^k: probability ALL k chosen trials succeed = C(c, k) / C(n, k)."""
    if not (0 < k <= num_trials_n):
        raise ValueError("Require 0 < k <= num_trials_n")
    if num_successes_c < k:
        return 0.0
    return math.comb(num_successes_c, k) / math.comb(num_trials_n, k)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

1. **Judge Calibration Trace:** On 100 human-labeled traces, our binary judge achieves `TPR = 0.90` and `TNR = 0.85` (`15%` false-PASS rate on bad outputs and `10%` false-FAIL rate on good outputs).
   - **High-accuracy regime (`raw_rate = 78.0%`):** `corrected = (0.78 + 0.85 - 1.0) / (0.90 + 0.85 - 1.0) = 0.63 / 0.75 = 84.0%`. Verification check: `0.84 * 0.90 + 0.16 * 0.15 = 0.756 + 0.024 = 0.780` exact (`10%` false-FAILs on the `84%` true passes outweighed `15%` false-PASSes on the `16%` true failures).
   - **Low-accuracy regime (`p_true = 20.0%`):** Raw judge inflates score to `0.20 * 0.90 + 0.80 * 0.15 = 30.0%`; Rogan-Gladen recovers `(0.30 + 0.85 - 1.0) / 0.75 = 20.0%` exact, accompanied by the 95% bootstrap confidence interval `[ci_95_lower, ci_95_upper]`.
2. **`pass@k` vs. `pass^k` Trace (`n = 5` trials per task):**

| Task | Successes `c / 5` | Empirical `pass@1` | `pass@5` (1+ succeeds) | `pass^3` (`C(c,3)/C(5,3)`) | `pass^5` (All 5 succeed) | FDE Release Verdict |
|---|---:|---:|---:|---:|---:|---|
| `T1` (Rock solid) | `5 / 5` | `100%` | `100%` | `100%` | `100%` | ✅ Safe for auto-execution |
| `T2` (Flaky tool parse) | `4 / 5` | `80%` | `100%` | `40%` (`4/10`) | `0%` | ⚠️ Draft-only / fix parser |
| `T3` (Coin-flip prompt) | `2 / 5` | `40%` | `100%` | `0%` | `0%` | 🔴 Block deploy (`pass@5` lied!) |

### 8 · ⚠️ Caveats & production gotchas
- **Chain-of-Thought order in LLM Judges:** Always structure your judge schema as `{"critique_evidence": str, "passed": bool}`—putting `"passed"` *first* in JSON forces the LLM to commit to `true`/`false` on token #4 before computing the reasoning tokens!
- **Position bias in pairwise A/B judges:** When asking a judge *"Which response is better, A or B?"*, run both `(A, B)` and swapped `(B, A)` and count a win only when both orderings agree.
- **Self-preference bias:** Avoid using the exact same model family as sole judge when comparing two different model providers unless validated against human labels.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"Setting `temperature = 0` guarantees `pass^5 == pass@1`."* | GPU mixture-of-experts batching invariance issues, external API latency ordering, and search index updates still introduce run-to-run divergence even at `temperature = 0`. |
| *"One giant master Judge prompt can check 12 criteria at once."* | Monolithic judges miss subtle constraint violations; split orthogonal subjective checks into small, single-criterion binary judges (`TPR/TNR > 0.90` each). |

### 10 · ✅/❌ Pros, cons & when to use / avoid
| Metric / Grader | ✅ Use For | 🚫 Misleads You When |
|---|---|---|
| **Deterministic Code / SQL / Test Grader** | Syntax, permissions, math, DB state, unit tests | Open-ended prose synthesis |
| **Calibrated Binary LLM Judge** | Citation faithfulness, tone policy, rubric completeness | Uncalibrated against at least `50–100` human labels |
| **`pass@k`** | Code generation with unit-test filtering; best-of-N search | Single-shot customer support, finance, or healthcare actions |
| **`pass^k`** | Enterprise reliability SLAs, autonomous action sign-off | Early exploratory brainstorming |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Run your top 30 golden tasks `n = 5` times each (`150` total runs) before every release and plot `pass@1` alongside `pass^5`—any task with a `>30%` gap between `pass@1` and `pass^5` has an unguarded ambiguity in its prompt or tool contract.
- **Primary references:**
  - 📚 Yao et al. (Sierra) — *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (`pass^k`)*: <https://arxiv.org/abs/2406.12045>
  - 📚 Zheng et al. — *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*: <https://arxiv.org/abs/2306.05685>
  - 📚 Rogan & Gladen (1978) — *Estimating Prevalence from the Results of a Screening Test* (*Am. J. Epidemiol.*): <https://doi.org/10.1093/oxfordjournals.aje.a112510>
  - 📚 Hamel Husain — *Creating a LLM-as-a-Judge That Drives Business Results*: <https://hamel.dev/blog/posts/llm-judge/>

---

## Production observability & OpenTelemetry `gen_ai.*` tracing

### 1 · In one line
🟢 **Do this:** Instrument every agent session, LLM call, and tool execution with vendor-neutral **OpenTelemetry `gen_ai.*` semantic conventions**, tracking **cost, cache-hit ratio, loop count, and tool error rate** per tenant. (✅ Canonical)

### 2 · 🌍 Real-world analogy
> Traditional APM (`HTTP 200 OK` in `9.4 seconds`) is like a hospital chart saying *"Patient stayed 9 days and left alive."* Distributed `gen_ai.*` tracing is the itemized hourly vitals chart showing the agent spent `8.1 seconds` retrying a broken SQL column 6 times in a row while burning `$0.42`.

### 3 · The problem it solves
| Blind Spot Without Agent Tracing | What Happens in Production |
|---|---|
| **HTTP `200 OK` Hiding Silent Loops** | Agent hits `max_steps = 15`, returns a polite apology (`HTTP 200`), and standard Prometheus dashboards report `0%` error rate while customers get zero answers! |
| **Vendor Lock-In SDK Wrappers** | Proprietary logging decorators tie your codebase to one SaaS dashboard; switching to self-hosted VPC telemetry later requires touching 80 files. |
| **Invisible Prompt-Cache Regressions** | A minor PR injects `datetime.now()` into line 1 of the system prompt; cache-hit rate drops from `92%` to `0%`, multiplying monthly inference spend `5x` before finance notices. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** **Multi-Hop Asynchronous Fan-Out & Semantic Failure Modes**. A single user click can spawn 1 orchestrator, 3 parallel subagents, 12 LLM generations, and 18 MCP tool calls across 4 services.
- **The span-context invariant:** **Every LLM call and tool execution carries `(trace_id, span_id, parent_span_id, session_id)` plus `gen_ai.usage.*` token counters, decoupling instrumentation once in harness middleware from whichever OTLP backend (`Phoenix`, `Langfuse`, `Braintrust`, `LangSmith`, `Datadog`) receives the spans.**

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    REQ["Root Span: invoke_agent (session.id, tenant.id)"] --> GEN1["Child Span: chat claude-sonnet (cached=14200, in=65, out=90)"]
    REQ --> TOOL1["Child Span: execute_tool query_billing (140ms, status=OK)"]
    REQ --> SUB["Child Span: invoke_agent log_scout_subagent"]
    SUB --> GEN2["Grandchild Span: chat gemini-flash (in=8400, out=310)"]
    REQ --> GEN3["Child Span: chat claude-sonnet (cached=14600, in=420, out=115)"]
    REQ --> OTLP["OTLP Exporter -> Trace Store + PII Scrubber + Online Scorers"]
```

Key **OpenTelemetry `gen_ai.*` attributes** every FDE harness should record on spans:
- `gen_ai.operation.name`: `"invoke_agent"` | `"chat"` | `"execute_tool"` | `"embeddings"`
- `gen_ai.request.model` & `gen_ai.response.model` (catches silent provider routing changes)
- `gen_ai.tool.name` & `gen_ai.conversation.id`
- `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, plus `gen_ai.usage.cache_read.input_tokens` & `gen_ai.usage.cache_creation.input_tokens` (note OTel registry footnote: `gen_ai.usage.input_tokens` SHOULD include cached tokens; normalize Anthropic's raw response—where `input_tokens` excludes `cache_read_input_tokens` and `cache_creation_input_tokens`—at instrumentation time!)
- `gen_ai.response.finish_reasons`: `["tool_use"]` | `["end_turn"]` | `["max_tokens"]` (alert immediately if `max_tokens` > `0.5%`—truncated tool JSON breaks parsers!)
- **Privacy gate:** Support an environment toggle (`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false` or deterministic PII redaction processor) before spans leave a regulated customer VPC.

### 6 · 💻 Concrete Example (`🔴 Flat Print Logging` vs. `🟢 Hierarchical Span + Cache-Hit & Cost Collector`)

```python
# fragment
# 🔴 Anti-pattern: Uncorrelated print logs leaking raw PII with zero cost or cache attribution
print(f"LLM called with {messages} -> {response}")
```

```python
from __future__ import annotations

import time
import uuid
from contextlib import contextmanager
from dataclasses import dataclass, field
from typing import Iterator


@dataclass
class GenAISpan:
    trace_id: str
    span_id: str
    parent_span_id: str | None
    operation_name: str
    attributes: dict[str, str | int | float] = field(default_factory=dict)
    duration_ms: float = 0.0

    @property
    def prompt_cache_hit_ratio(self) -> float:
        # Per OTel GenAI spec, gen_ai.usage.input_tokens includes cached input tokens once normalized
        cached = int(self.attributes.get("gen_ai.usage.cache_read.input_tokens", 0))
        total_input = int(self.attributes.get("gen_ai.usage.input_tokens", 0))
        return (cached / total_input) if total_input > 0 else 0.0


class LightweightGenAITracer:
    def __init__(self) -> None:
        self.completed_spans: list[GenAISpan] = []

    @contextmanager
    def start_span(
        self,
        operation_name: str,
        trace_id: str | None = None,
        parent_span_id: str | None = None,
        **initial_attrs: str | int | float,
    ) -> Iterator[GenAISpan]:
        span = GenAISpan(
            trace_id=trace_id or uuid.uuid4().hex,
            span_id=uuid.uuid4().hex[:16],
            parent_span_id=parent_span_id,
            operation_name=operation_name,
            attributes=dict(initial_attrs),
        )
        start_ns = time.perf_counter_ns()
        try:
            yield span
        except Exception as exc:
            span.attributes["error.type"] = type(exc).__name__
            raise
        finally:
            span.duration_ms = (time.perf_counter_ns() - start_ns) / 1_000_000.0
            self.completed_spans.append(span)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Span Order | `operation_name` | `parent_span_id` | Normalized OTel Attributes | Derived SLI Alert Check |
|---:|---|---|---|---|
| **1** | `chat` (Turn 1) | `root_9a1f` | `cache_read.input_tokens=14000, input_tokens=14080, output_tokens=65` | `cache_hit_ratio = 99.4%` ✅ |
| **2** | `execute_tool` | `root_9a1f` | `gen_ai.tool.name="run_sql", error.type="OperationalError"` | Flags SQL error rate metric ⚠️ |
| **3** | `chat` (Turn 2 self-heal) | `root_9a1f` | `cache_read.input_tokens=14145, input_tokens=14265, output_tokens=85` | Self-corrected in 1 retry; `steps=2 <= 8` ✅ |
| **4** | `invoke_agent` (Root) | `None` | `gen_ai.conversation.id="conv_42", outcome="RESOLVED"` | Emits cost-per-resolved-ticket SLI ✅ |

### 8 · ⚠️ Caveats & production gotchas
- **High-cardinality Prometheus explosion:** Never put `session_id`, `user_id`, or raw prompt strings into **Prometheus metric labels**—put high-cardinality IDs on **OTel Trace Spans / Structured Logs**, keeping metric labels bounded (`model`, `tool_name`, `tenant_tier`, `finish_reason`).
- **Sampling bias on production traces:** Keep `100%` of traces that hit errors, HITL rejections, negative user thumbs-down, `steps >= 6`, or `cost > $0.25` (**tail-based sampling**), even if you sample `10%` of fast healthy runs at massive scale.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"Observability replaces offline CI evals."* | Traces tell you *what broke today in prod*; offline evals prevent breaking it again *before merging tomorrow's PR*. They form one closed flywheel. |
| *"Average cost per API call is the right economic metric."* | Track **Cost per Successfully Resolved Task**—a cheap model that fails or loops 9 times often costs *more* per resolved ticket than a strong model that finishes in 2 cached turns! |

### 10 · ✅/❌ Pros, cons & when to use / avoid
| Telemetry Platform Style | ✅ Strengths | ❌ Trade-Offs |
|---|---|---|
| **Raw OTel `gen_ai.*` + Arize Phoenix / Langfuse (Self-Hostable)** | Runs inside air-gapped enterprise VPCs; zero vendor lock-in | You operate the ClickHouse/Postgres storage retention |
| **Managed Eval + Trace SaaS (Braintrust / LangSmith)** | Fast UI dataset curation, 1-click "Add trace to Golden Eval", PR diffing | Requires enterprise DPA / PII scrubbing before egress |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Put four panels at the top of every production agent dashboard: **(1) Prompt Cache Hit Ratio (`target > 80%`)**, **(2) Tool Error & Retry Rate by Tool Name**, **(3) Steps-per-Run p50/p99 (`alert on max_steps hits`)**, and **(4) `finish_reason == max_tokens` Rate (`target == 0%`)**.
- **Primary references:**
  - 📚 OpenTelemetry Official Spec — *Semantic Conventions for Generative AI Systems (`gen_ai.*`)*: <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
  - 📚 Arize Phoenix Open-Source OTel Tracing & Evals: <https://docs.arize.com/phoenix>
  - 📚 Langfuse Open-Source LLM Engineering Platform: <https://langfuse.com/docs>

---

## Design patterns in play

| Reliability Mechanism | Classical Pattern | Honesty | How Participants Map |
|---|---|---|---|
| **World-State Outcome Grader** | **Black-Box Property / Postcondition Testing** | ✅ Canonical | Asserts post-execution invariants on DB/filesystem state rather than coupling to internal call choreography. |
| **Rogan-Gladen Judge Calibration** | **Sensor Calibration / Confusion-Matrix Inversion** | ✅ Canonical | Treats an LLM Judge as a noisy binary instrument with measured `(TPR, TNR)` rather than ground truth. |
| **OTel Harness Instrumentation** | **Interceptor / Decorator** | ✅ Canonical | Wraps `model_step` and `execute_tool` boundaries transparently to emit spans without polluting domain logic. |
| **Production Failure -> Golden Eval Loop** | **Closed-Loop Control / Regression Flywheel** | ✅ Canonical | Converts tail-sampled production anomalies directly into deterministic CI test fixtures. |

```mermaid
flowchart LR
    PROD["Production Traffic"] -->|"OTel Span Interceptor"| TAIL["Tail Sampler (Errors, Loops, Thumbs-Down)"]
    TAIL -->|"Curate & Anonymize"| GOLD["Golden Dataset (SQLite / JSONL)"]
    GOLD -->|"CI Gate: State Graders + pass^k"| DEPLOY["Safe Prompt / Model Upgrade"]
    DEPLOY --> PROD
```

---

## Senior-level & FDE interview questions

| Question | Staff / FDE Model Answer |
|---|---|
| **1. You join an enterprise project whose agent is "about 70% accurate" based on manual spot checks, with zero automated evals. Walk through your exact Day 1–3 plan.** | Day 1: Wire **OpenTelemetry `gen_ai.*` tracing** around LLM and tool calls and collect `50–100` real/shadow traces. Day 2: Read all failed traces yourself (**Open Coding** -> **Axial Coding**) to identify the top `4–6` concrete failure modes. Day 3: Convert those traces into a **Golden 50 dataset** with **deterministic world-state/code graders** first, plus 1–2 calibrated binary judges only where prose nuance requires it. |
| **2. Why do trajectory-matching evals (`assert tools == [A, B, C]`) become an anti-pattern on autonomous agents?** | Because valid tasks admit multiple equivalent read/search paths (`grep` then `view` vs. `glob` then `view`). Penalizing valid alternative paths creates noisy false failures whenever you upgrade models. Assert **post-run world state** + **hard ordering invariants** (`verify_identity` before `issue_refund`). |
| **3. Explain `pass@k` vs. `pass^k` with concrete numbers and tell me which one gates an automated billing agent.** | At single-trial reliability `p = 0.80` and `k = 5`: `pass@5 = 1 - 0.2^5 = 99.97%` (at least 1 run worked), whereas **`pass^5 = 0.8^5 = 32.8%`** (all 5 runs worked). `pass@k` is valid only when a deterministic verifier filters `k` candidates offline; live customer billing requires **`pass^k`** because the customer experiences every single mistake. |
| **4. Why should an LLM-as-a-Judge output binary `PASS`/`FAIL` with `critique` *before* the verdict, rather than a `1–5` score?** | Autoregressive models condition each token on prior tokens: emitting `"score": 5` first forces the subsequent explanation to rationalize `5`, and `1–5` scales suffer arbitrary midpoint drift. Decomposed binary `PASS`/`FAIL` with reasoning-first lets you measure exact `(TPR, TNR)` against human labels and apply **Rogan-Gladen bias correction**. |
| **5. Your production HTTP dashboard shows `99.9% 200 OK`, yet customers complain the agent is broken. What telemetry SLIs were you missing?** | HTTP status only measures transport survival. You missed semantic agent SLIs: **`max_steps` exhaustion rate**, **per-tool error/retry rate**, **`finish_reason == max_tokens` truncation rate**, **human escalation / thumbs-down rate**, and **empty/apology response rate**. |
| **6. A 2-line PR made your agent `4x` slower and `6x` more expensive overnight without adding tools or changing models. How do traces expose the culprit in 60 seconds?** | Check `gen_ai.usage.cache_read.input_tokens / gen_ai.usage.input_tokens` (normalized total input) before and after the PR deploy. Injecting a per-request UUID, timestamp, or unsorted tool dict near the top of the prompt invalidated prefix KV caching across every multi-turn session. |
| **7. How do you deploy tracing inside a HIPAA/PCI-regulated enterprise VPC without leaking customer PII to external dashboards?** | Use vendor-neutral **OpenTelemetry** with a local OTel Collector running deterministic **PII redaction / hashing processors** (or `capture_message_content=false` storing payload blobs in encrypted VPC S3 keyed by `trace_id`) routed to a self-hosted VPC backend (`Phoenix` / `Langfuse`). |
| **8. When upgrading from Model X to Model Y, accuracy rose `+6%` on your Capability Eval, but average tokens rose `2.5x`. Do you ship?** | Compute **Cost and Latency per Successfully Resolved Task** (`pass^3`-adjusted), not cost per raw API call. If higher single-pass accuracy eliminates human escalations worth `$12/ticket` at an extra `$0.04` in tokens while meeting p95 latency SLAs, ship—or cascade simple intents to a fast model and complex intents to Model Y. |

---

## Best practices checklist

- [ ] **Hard rule:** Read at least `30–50` raw failure traces manually (**Open -> Axial Coding**) before designing eval rubrics or rewriting system prompts.
- [ ] **Hard rule:** Grade **final world state** (DB rows, tests, artifacts) and **security ordering invariants** rather than brittle exact tool-call sequences.
- [ ] **Hard rule:** Use deterministic code graders wherever possible; restrict **LLM-as-a-Judge** to criteria code cannot verify.
- [ ] **Hard rule:** Structure every LLM Judge as **binary `PASS`/`FAIL` with `critique` generated *before* the boolean verdict**, calibrated against `>= 50–100` human-labeled examples (`TPR`/`TNR`).
- [ ] **Hard rule:** Gate customer-facing enterprise agents on **`pass^k` (`k >= 3–5`)** consistency, never `pass@k` alone.
- [ ] **Hard rule:** Instrument harnesses with vendor-neutral **OpenTelemetry `gen_ai.*` spans**, capturing `gen_ai.usage.cache_read.input_tokens`, `gen_ai.response.finish_reasons`, `gen_ai.tool.name`, and `gen_ai.conversation.id`.
- [ ] **Hard rule:** Alert immediately on `finish_reason == "max_tokens"`, `steps_taken == max_steps`, and sudden drops in **Prompt Cache Hit Ratio**.
- [ ] **Hard rule:** Enforce PII redaction or VPC-local blob indirection on trace payloads before exporting outside regulated tenant boundaries.
- [ ] **Judgement call:** Maintain two separate eval splits—a near-`100%` **CI Regression Gate** and a harder **Capability Benchmark** (`40–70%`) to measure model upgrades without ceiling effects.
- [ ] **Judgement call:** Use **tail-based trace sampling** at high QPS so `100%` of errors, long loops, high-cost runs, and negative user feedback are retained.
- [ ] **Hard rule:** Feed every novel SEV incident or production bug back into the Golden Dataset within 24 hours so the same failure class never regresses silently.

---

**Previous:** [08 · Browser Automation, Computer Use (CUA) & Multimodal Voice Agents ←](08-browser-computer-use-and-multimodal-agents.md) · **Index:** [README](README.md) · **Next:** [10 · Agentic Security, Guardrails & Enterprise Governance →](10-security-guardrails-and-enterprise-governance.md)
