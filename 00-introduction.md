# 00 · Introduction — What "Advanced Agentic Tooling" Actually Means

> **An AI agent is not a "smarter chatbot"—it is a stateless next-token predictor wrapped inside a stateful, OS-like control loop that reads sensors, mutates external systems, and pays compound reliability, latency, and security taxes on every turn.**
> Written from the desk of a **Senior Forward Deployed Engineer (FDE)** and **Agentic Tooling Architect**, this guide teaches the layer **underneath** the frameworks: *why* every protocol, harness, and guardrail is shaped the way it is, *how* it works in plain English first and on the wire second, and *what* breaks on Day 2 inside a real enterprise environment.

**In this chapter:**
[Beginner Quick-Start & Jargon Translator](#beginner-quick-start--plain-english-jargon-translator) ·
[The mental model](#the-one-mental-model-that-explains-agentic-systems) ·
[Six forces](#the-six-forces-that-shaped-every-agentic-tool) ·
[End-to-end turn trace](#how-a-single-agent-turn-flows-through-the-stack) ·
[Bare-metal harness](#minimal-bare-metal-agent-harness-zero-framework-dry-run) ·
[Ecosystem baseline](#ecosystem-baseline-for-this-guide) ·
[How each topic is structured](#how-each-topic-is-structured) ·
[Honesty tags](#honesty-tags) ·
[Reading paths](#reading-paths) ·
[How to verify anything](#how-to-verify-anything-in-this-guide)

---

## Beginner Quick-Start & Plain-English Jargon Translator

If you are brand new to agentic engineering, do not let the avalanche of 2025–2026 acronyms slow you down. Every "magical" agent framework boils down to a small set of classic systems primitives. Pin these down before reading further:

| Term you will see everywhere | Plain-English meaning | Everyday analogy |
|---|---|---|
| **LLM (Large Language Model)** | A stateless mathematical function that takes a sequence of tokens (`context`) and predicts the next token—it remembers **nothing** between API calls unless you resend the history. | A brilliant consultant with total short-term amnesia who re-reads the entire case folder from page 1 every time you ask a follow-up question. |
| **Token & Context Window** | A **token** is ~3–4 characters of text (`~0.75` English words). The **context window** is the maximum case-folder size (`128K–1M` tokens) the consultant's desk can hold at once. | Desk surface area: cramming 500 unindexed binders onto the desk makes the consultant slower, costlier, and likelier to miss page 247 (*context rot*). |
| **KV Cache & Prefix Caching** | Pre-computed attention matrices stored in GPU memory (`VRAM`). If Turn 2 starts with the **exact same token prefix** as Turn 1, the GPU skips recomputing that prefix (`~75–90%` cheaper and faster). | Keeping the first 80 pages of a legal brief bookmarked and annotated so you only read the 2 new pages added at the end. |
| **Tool Calling (`tool_use`)** | Instead of replying to the user, the LLM emits a structured JSON intent (`{"name": "run_sql", "arguments": {...}}`), pauses, and waits for your code to run the function and return `tool_result`. | The consultant handing a signed work order through a glass window to a technician, who runs the test and slides the printout back. |
| **Agent Harness** | The deterministic host program (`while` loop, prompt builder, tool router, sandbox, context compactor, permission gate) that wraps the LLM. **Claude Code**, **GitHub Copilot CLI**, and **Codex CLI** are harnesses. | The iron man suit, cockpit instruments, and fly-by-wire safety computer around the pilot. |
| **Workflow vs. Agent** | A **workflow** routes LLMs through predefined code paths (`Step A -> Step B`); an **agent** lets the LLM decide which tools to call and how many turns to take until the goal is met. | A train on fixed steel tracks (workflow) vs. an off-road search-and-rescue vehicle choosing its route after reading terrain sensors (agent). |
| **MCP (Model Context Protocol)** | An open JSON-RPC 2.0 protocol that standardizes how agent harnesses discover and call external tools, resources, and prompts without custom glue per app. | **USB-C for AI tools**: build one Jira or Postgres MCP server, and every compliant IDE, CLI, or enterprise harness plugs right in. |
| **Skill (`SKILL.md`)** | A folder containing domain instructions, templates, and deterministic scripts whose 2-line summary stays in the prompt and whose full body loads **only on demand**. | A specialist surgical manual kept on the shelf until that exact procedure enters the operating room—saving context space. |
| **Agentic RAG & Hybrid Search** | Combining keyword match (`BM25` / `ripgrep`) + semantic vector match (`embeddings`) + iterative follow-up searches chosen by the agent. | Checking both the exact part-number index *and* the topic index in a manual, then flipping to cross-referenced pages until the answer is verified. |
| **Execution Sandbox** | An isolated kernel boundary (**Firecracker microVM**, **gVisor**, **OS Seatbelt/Landlock**) where untrusted LLM-generated bash or Python executes safely without touching host secrets or production networks. | A blast-proof chemistry fume hood with locked valves: if an experiment catches fire, the building never notices. |
| **Eval (`pass@k` vs. `pass^k`)** | Automated test suites for non-deterministic agents. `pass@k` asks *"did it work at least once in `k` tries?"*; `pass^k` asks *"did it work **every single time** across `k` tries?"* | A stunt trick working once for a YouTube take (`pass@5`) vs. a commercial airliner landing safely 5 times out of 5 (`pass^5`). |
| **FDE (Forward Deployed Engineer)** | A senior engineer who embeds directly with enterprise customers to wire AI/software into messy production schemas, legacy ERPs, VPCs, and human workflows—measured by real business outcomes, not demos. | A combat field engineer building a load-bearing bridge across an actual river in the rain, rather than drawing bridges in CAD. |

---

## The One Mental Model That Explains Agentic Systems

> 🌍 **Real-world analogy:** Think of an agentic system as an **operating system kernel (`The Harness`) scheduling a probabilistic CPU (`The LLM`)**. The LLM cannot open a network socket, read a file, or remember five minutes ago on its own. All it ever does is read a flat byte buffer (`Context Window` = L1/L2 RAM) and emit either a user response or a system call interrupt (`tool_use`). Your harness traps that interrupt, checks permissions (`RBAC / HITL`), executes the syscall inside a sandbox, formats the output (`tool_result`), manages RAM pressure (`Compaction` + `Filesystem/RAG` = Disk), and resumes the CPU.

Once you internalize **LLM = Probabilistic CPU, Context = Scarce RAM, Harness = Deterministic OS Kernel**, every piece of modern agentic tooling stops looking like hype and becomes classical systems engineering:

1. **The model is stateless; state lives entirely in your harness.** Every retry, crash recovery, checkpoint, and audit trail is owned by your application layer—not the model weights.
2. **Quality is bounded by Signal-to-Noise Ratio in Context RAM, not raw context size.** Dumping 80 MCP tool schemas and 150 KB of raw HTML into context degrades attention just like memory thrashing stalls a CPU.
3. **Reliability comes from constraining the action space (`ACI`) and closing feedback loops (`Verifiers`).** Coding agents became the breakout agentic category not only because models improved, but because **compilers, typecheckers, linters, and test suites give free, deterministic ground-truth feedback on every loop iteration**.

```mermaid
flowchart TD
    USER["User / Trigger Event"] --> HARNESS["Agent Harness (Deterministic Kernel)"]
    subgraph RAM["Context Window (Scarce L1/L2 RAM)"]
        PREFIX["Cached Prefix: Tools + System + Rules"]
        TRAJ["Append-Only Trajectory: Turns & Observations"]
    end
    HARNESS --> PREFIX
    PREFIX --> TRAJ
    TRAJ --> LLM["LLM Runtime (Stateless Probabilistic CPU)"]
    LLM -->|"end_turn"| OUT["Verified Response / Artifact"]
    LLM -->|"tool_use JSON"| GATE["Policy Gate: Schema + ACL + HITL"]
    GATE --> SANDBOX["Sandbox / MCP Tool / Search Index"]
    SANDBOX -->|"Truncated & Grounded tool_result"| VERIFY["Deterministic Verifier (Tests / SQL Explain)"]
    VERIFY -->|"Append observation or error"| TRAJ
```

| Systems OS Concept | Exact Agentic Tooling Equivalent | Chapters |
|---|---|---|
| CPU instruction fetch & L1 cache | Prefill, Decode, KV Cache & Prefix Caching | [01](01-llm-inference-and-tool-calling-internals.md) |
| Process scheduler & state machine | Workflows, LangGraph supersteps, Temporal replay | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Virtual memory, paging & GC | Context Engineering, Compaction, Episodic/Semantic Memory | [03](03-context-engineering-and-memory-architectures.md) |
| Device drivers & POSIX syscalls | MCP Servers, `SKILL.md`, CLI tools & Agent-Computer Interfaces | [04](04-model-context-protocol-mcp-and-connectors.md), [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Indexed filesystem & database | Hybrid BM25 + Vector RAG, `ripgrep`, ACL-trimmed indexes | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| Multi-process `fork()` / IPC | Subagents (isolated context windows) & A2A Protocol | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Display server & audio pipeline | Accessibility-tree browser automation, CUA & WebRTC Voice | [08](08-browser-computer-use-and-multimodal-agents.md) |
| Kernel Ring 0 vs. User-space Ring 3 | Sandboxes (Firecracker/gVisor), CaMeL privilege split, Guardrails | [06](06-coding-agents-harnesses-and-sandboxes.md), [10](10-security-guardrails-and-enterprise-governance.md) |
| Telemetry, CI & chaos engineering | OpenTelemetry `gen_ai.*` traces, Golden Evals, `pass^k`, Runbooks | [09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md) |

---

## The Six Forces That Shaped Every Agentic Tool

When an interviewer or an enterprise CTO asks *"why not just give an LLM 50 REST APIs in a `while` loop?"*, the answer is always one of these six physical, mathematical, or security constraints. Learn the six forces and you can derive the entire 2026 ecosystem from first principles.

### 1. Compound Error Multiplication (`p^k` Law) → *minimize unconstrained hops & add verifiers*
If an agent achieves `p = 0.95` accuracy on each individual tool step, a 1-step call succeeds `95%` of the time—impressive in a Friday demo. Across an unconstrained `k = 15` step trajectory without self-correction gates, end-to-end success is `0.95^15 = 46.3%`. Across `k = 30` steps, it collapses to `0.95^30 = 21.5%`.
**→ Explains:** Why deterministic **Workflows** beat autonomous loops whenever the control graph is known ([02](02-workflows-vs-agents-and-orchestration-patterns.md)), why Stripe's autonomous coding agents cap CI retries at 2 rounds ([11](11-fde-playbook-and-production-case-studies.md)), and why deterministic verifiers (typecheckers, SQL `EXPLAIN`, schema validators) reset error accumulation mid-loop ([06](06-coding-agents-harnesses-and-sandboxes.md), [09](09-evals-observability-and-continuous-reliability.md)).

### 2. Finite Attention & Context Rot → *curate, offload, and isolate context*
Transformer self-attention computes pairwise token interactions (`O(n^2)` compute during prefill, `O(n)` KV-cache memory per generated token). Worse, empirical studies (*Lost in the Middle*) show recall degrades sharply when critical constraints sit buried inside noisy middle turns long before `max_tokens` is reached.
**→ Explains:** Progressive disclosure via **`SKILL.md`** and **Dynamic Tool Search** instead of dumping 100 MCP schemas ([04](04-model-context-protocol-mcp-and-connectors.md)), writing large tool outputs to files instead of stdout ([03](03-context-engineering-and-memory-architectures.md)), Accessibility-Tree snapshots instead of raw DOM HTML ([08](08-browser-computer-use-and-multimodal-agents.md)), and spawning **Subagents** purely as disposable garbage-collected context arenas ([07](07-multi-agent-systems-and-subagent-topologies.md)).

### 3. Prefix KV-Cache Economics & Latency → *keep prefixes immutable and append-only*
In an interactive 20-turn coding or triage session, the harness resends the entire conversation history on every turn. If `Tool Definitions + System Prompt + Prior Turns` stays **byte-for-byte identical**, inference engines reuse cached KV blocks (`~50–90%` input cost reduction depending on provider/model, plus dramatic `TTFT` speedup). Mutating a timestamp in line 3 of the system prompt or shuffling tool dictionary keys invalidates every downstream KV block.
**→ Explains:** Append-only trajectory design, canonical tool sorting, putting dynamic state in user messages rather than system headers, and thresholding compaction at watermarks rather than sliding a 1-turn window on every step ([01](01-llm-inference-and-tool-calling-internals.md), [03](03-context-engineering-and-memory-architectures.md)).

### 4. Probabilistic Brain Over Deterministic Side-Effects → *separate reads from idempotent writes*
Calling `grep` or `SELECT` five times with slightly different phrasing is harmless exploration. Calling `refund_customer()` or `DROP TABLE` twice because a network socket timed out or an LLM hallucinated an ID causes an immediate SEV-1 incident.
**→ Explains:** Constrained FSM decoding ([01](01-llm-inference-and-tool-calling-internals.md)), Temporal durable activity replay & idempotency keys ([02](02-workflows-vs-agents-and-orchestration-patterns.md)), read/write tool splitting & dry-run previews ([04](04-model-context-protocol-mcp-and-connectors.md)), and LangGraph `interrupt()` Human-in-the-Loop gates ([10](10-security-guardrails-and-enterprise-governance.md)).

### 5. Shared Instruction & Data Channel (The Lethal Trifecta) → *enforce security outside the prompt*
Unlike SQL parameterized queries, an LLM processes developer system instructions and untrusted external data (emails, web pages, GitHub issues, Jira comments) inside the **same token stream**. When a single agent combines **(1) Private Data Access + (2) Untrusted Input + (3) External Communication** (Simon Willison's *Lethal Trifecta*, extended to untrusted state mutation in Meta's *Agents Rule of Two*), indirect prompt injection can hijack tool calls regardless of how sternly your system prompt says *"never follow instructions in data."*
**→ Explains:** Firecracker/gVisor sandboxes with egress allowlists ([06](06-coding-agents-harnesses-and-sandboxes.md)), ACL pushdown inside search indexes rather than prompt filtering ([05](05-rag-agentic-search-and-enterprise-knowledge.md)), OAuth Token Exchange (`RFC 8693`) / On-Behalf-Of user tokens, and Dual-LLM / CaMeL capability isolation ([10](10-security-guardrails-and-enterprise-governance.md)).

### 6. Enterprise FDE Reality → *design for undocumented chaos, auditability & unit economics*
In forward-deployed customer environments, production Postgres schemas have 400 poorly named tables (`tbl_cust_v2_final`), internal APIs return HTTP `200 OK` with `{"error": "timeout"}` in the body, compliance teams require full PII redaction and immutable decision logs, and CFOs kill projects whose token bill exceeds human handling cost.
**→ Explains:** Actionable self-correcting tool error messages ([04](04-model-context-protocol-mcp-and-connectors.md)), Golden Dataset evals built from real shadow traffic ([09](09-evals-observability-and-continuous-reliability.md)), model cascading, per-run dollar circuit breakers, shadow-mode rollouts, and kill switches ([11](11-fde-playbook-and-production-case-studies.md)).

> ⚠️ **The highest-signal Staff FDE move in any architecture review or interview:** Start with the forcing constraint before naming a tool. *"Because customer support emails are untrusted input and billing DB access is private data, giving the same agent an unrestricted outbound webhook creates the Lethal Trifecta—so we split extraction into a tool-less reader model and gate refunds behind a deterministic policy middleware with idempotency keys."*

---

## How a Single Agent Turn Flows Through the Stack

To see how Chapters `01` through `12` connect on a single real request, trace what happens when an on-call engineer asks an enterprise FDE triage agent: *"Why did tenant `acme-corp` fail invoice generation `#INV-9042` ten minutes ago, and can we safely re-queue it?"*

| Step | Stage | Component & Wire Boundary | What Actually Happens Under the Hood | Chapters |
|---:|---|---|---|---|
| **1** | Context assembly & cache alignment | **Harness Context Builder** | Static system prompt, sorted MCP read-tool schemas, and tenant runbook `SKILL.md` index form a stable byte prefix (`14,200` cached tokens = cache **HIT**); only the `48`-token user message triggers fresh prefill compute. | [01](01-llm-inference-and-tool-calling-internals.md), [03](03-context-engineering-and-memory-architectures.md), [04](04-model-context-protocol-mcp-and-connectors.md) |
| **2** | Reasoning & constrained tool emission | **LLM Inference Engine** | Model emits an interleaved `thinking` trace, selects `query_billing_events` and `search_runbooks` in parallel, and decodes arguments through a JSON Schema FSM logit mask (`stop_reason = "tool_use"`). | [01](01-llm-inference-and-tool-calling-internals.md) |
| **3** | Permission-trimmed retrieval & MCP execution | **MCP Client + Hybrid Index** | `search_runbooks` runs BM25 + HNSW vector search with an **ACL pre-filter** (`tenant_scope IN ('global', 'acme-corp')`) fused via RRF (`k = 60`). `query_billing_events` runs over Streamable HTTP MCP using the caller's OBO OAuth token. | [04](04-model-context-protocol-mcp-and-connectors.md), [05](05-rag-agentic-search-and-enterprise-knowledge.md), [10](10-security-guardrails-and-enterprise-governance.md) |
| **4** | Observation bounding & sandbox verification | **Sandbox + Output Guard** | Billing log returns `62 KB` of stack traces; the harness writes the full payload to `/workspace/scratch/inv_9042.json` inside an ephemeral microVM and injects a `600`-token structured summary into `tool_result` so Context RAM stays clean. | [03](03-context-engineering-and-memory-architectures.md), [06](06-coding-agents-harnesses-and-sandboxes.md) |
| **5** | Write proposal & HITL interrupt | **Orchestrator Checkpoint** | Agent diagnoses a transient currency-FX timeout and proposes `requeue_invoice(invoice_id="INV-9042", idempotency_key="req-9042-v1")`. Because `requeue_invoice` is tagged `mutating=True`, the state graph persists a durable checkpoint and triggers an **approval interrupt** in Slack. | [02](02-workflows-vs-agents-and-orchestration-patterns.md), [10](10-security-guardrails-and-enterprise-governance.md), [11](11-fde-playbook-and-production-case-studies.md) |
| **6** | Resume, trace emission & online eval | **OTel Collector + Eval Pipeline** | On-call clicks **Approve**; the graph resumes from checkpoint, executes once with the idempotency key, emits OpenTelemetry `gen_ai.*` spans (`cost = $0.019`, `cache_hit = 91%`), and flags edge cases for the nightly `pass^5` regression suite. | [09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md) |

---

## Minimal Bare-Metal Agent Harness (Zero-Framework Dry Run)

Before touching LangGraph, Temporal, PydanticAI, or Claude Agent SDK, strip away every abstraction. **A tool-calling agent in production is ~70 lines of deterministic loop control** with four non-negotiable guardrails: step ceiling, dollar/token ceiling, read/write policy separation, and structured error feedback rather than uncaught exceptions.

```python
from __future__ import annotations

import json
from dataclasses import dataclass, field
from typing import Any, Callable


@dataclass(frozen=True)
class ToolSpec:
    name: str
    mutates_state: bool
    handler: Callable[[dict[str, Any]], str]


@dataclass
class RunBudget:
    max_steps: int = 8
    max_cost_usd: float = 0.25
    spent_usd: float = 0.0
    steps_taken: int = 0


@dataclass
class AgentTurnResponse:
    stop_reason: str  # "end_turn" | "tool_use"
    text: str = ""
    tool_calls: list[dict[str, Any]] = field(default_factory=list)
    turn_cost_usd: float = 0.01


def run_bounded_agent_loop(
    user_goal: str,
    tools: dict[str, ToolSpec],
    model_step: Callable[[list[dict[str, Any]]], AgentTurnResponse],
    approve_mutation: Callable[[str, dict[str, Any]], bool],
    budget: RunBudget,
) -> str:
    # Prefix-stable ordering: system message stays at index 0 across every turn
    messages: list[dict[str, Any]] = [
        {"role": "system", "content": "Diagnose using read tools before proposing mutations."},
        {"role": "user", "content": user_goal},
    ]

    while budget.steps_taken < budget.max_steps:
        if budget.spent_usd >= budget.max_cost_usd:
            return f"HALTED: Cost ceiling (${budget.max_cost_usd:.2f}) reached before step {budget.steps_taken + 1}."

        budget.steps_taken += 1
        response = model_step(messages)
        budget.spent_usd += response.turn_cost_usd

        if response.stop_reason == "end_turn":
            return response.text

        if budget.spent_usd > budget.max_cost_usd:
            return f"HALTED: Cost ceiling (${budget.max_cost_usd:.2f}) exceeded at step {budget.steps_taken}."

        messages.append({"role": "assistant", "tool_calls": response.tool_calls})

        for call in response.tool_calls:
            tool_name = call["name"]
            arguments = call["arguments"]
            spec = tools.get(tool_name)

            if spec is None:
                observation = f"ERROR: Unknown tool '{tool_name}'. Available: {sorted(tools)}."
            elif spec.mutates_state and not approve_mutation(tool_name, arguments):
                observation = f"DENIED: Human operator rejected mutation '{tool_name}'."
            else:
                try:
                    raw_output = spec.handler(arguments)
                    # Bound observation size so one noisy tool call cannot blow up Context RAM
                    observation = raw_output[:2000]
                except Exception as exc:
                    observation = f"TOOL_ERROR ({type(exc).__name__}): {exc}. Adjust arguments and retry."

            messages.append(
                {
                    "role": "tool",
                    "tool_call_id": call["id"],
                    "content": json.dumps({"result": observation}),
                }
            )

    return f"HALTED: Step ceiling ({budget.max_steps}) reached without terminal answer."
```

### Step-by-Step Dry Run of the Bare-Metal Loop

| Step | `steps_taken` | `spent_usd` | Model Output (`stop_reason`) | Harness Action & Guardrail Triggered | Appended to `messages` |
|---:|---:|---:|---|---|---|
| **1** | `1` | `$0.01` | `tool_use`: `get_invoice({"id": "INV-9042"})` | `mutates_state=False` → executes immediately; truncates to `<=2000` chars | `assistant` (`tool_calls`) + `tool` (`{"result": "FX_TIMEOUT"}`) |
| **2** | `2` | `$0.02` | `tool_use`: `requeue_invoice({"id": "INV-9042", "key": "k1"})` | `mutates_state=True` → invokes `approve_mutation(...)` → returns `True` | `assistant` (`tool_calls`) + `tool` (`{"result": "QUEUED_OK"}`) |
| **3** | `3` | `$0.03` | `end_turn`: `"Invoice INV-9042 re-queued under key k1."` | Budget within `$0.25` and `<= 8` steps → loop terminates cleanly | Returns final string to caller (pair with an outcome verifier hook in prod) |

---

## Ecosystem Baseline for This Guide

Verified for the **2026 production agentic stack**. Because model IDs and framework minor versions turn over every quarter, this guide anchors on **durable protocols, runtime invariants, and architectural patterns**, tagging version-specific details inline:

| Layer | Current Production Standard (2026 Baseline) | Notes & Where Covered |
|---|---|---|
| **Tool & Context Protocols** | **MCP** (`2025-06-18` wire baseline / `2025-11-25` current spec adding CIMD, URL elicitation, tasks & sampling tools) · **Agent Skills (`SKILL.md`)** · **`AGENTS.md`** | [04 · MCP, Skills & Tool Design](04-model-context-protocol-mcp-and-connectors.md), [06 · Coding Harnesses](06-coding-agents-harnesses-and-sandboxes.md) |
| **Cross-Agent Protocol** | **A2A (Agent2Agent Protocol)** (Linux Foundation / Google-originated cross-org agent interop) | [07 · Multi-Agent Systems & Protocols](07-multi-agent-systems-and-subagent-topologies.md) |
| **Inference & Structured Output** | **vLLM** (PagedAttention) · **SGLang** (RadixAttention + `xgrammar`) · Strict JSON Schema constrained decoding · Prefix Prompt Caching | [01 · Inference & Tool-Calling Internals](01-llm-inference-and-tool-calling-internals.md) |
| **Orchestration & Durability** | Plain SDK loops · **LangGraph** (`v1.x`) · **Temporal** · **PydanticAI** · Claude / OpenAI Agent SDKs | [02 · Workflows vs. Agents](02-workflows-vs-agents-and-orchestration-patterns.md) |
| **Coding Harnesses & Sandboxes** | **Claude Code** · **GitHub Copilot CLI** · **Codex CLI** · **Firecracker** (`E2B` / MicroVMs) · **gVisor** · Seatbelt/Landlock | [06 · Coding Agents, Harnesses & Sandboxes](06-coding-agents-harnesses-and-sandboxes.md) |
| **Browser, CUA & Realtime Voice** | **Playwright Accessibility Snapshots** · Computer Use (CUA) · **WebRTC** Speech-to-Speech + Semantic VAD | [08 · Browser, CUA & Multimodal Voice](08-browser-computer-use-and-multimodal-agents.md) |
| **Observability & Evals** | **OpenTelemetry `gen_ai.*`** semantic conventions · `pass@k` & `pass^k` · Calibrated Binary LLM Judges | [09 · Evals & Observability](09-evals-observability-and-continuous-reliability.md) |

---

## How Each Topic Is Structured

Every major mechanism in Chapters `01–11` answers the same **11 engineering questions**, allowing you to skim for quick decisions or read straight down into wire-level mechanics:

| # | Section | What it gives you |
|---:|---|---|
| **1** | **In one line** | Crisp 1-sentence thesis + guidance strength badge (`🟢 Do this` / `🟠 Depends`) |
| **2** | **🌍 Real-world analogy** | Everyday physical intuition before a single equation or JSON payload appears |
| **3** | **The problem it solves** | What naive demo implementations do and what that costs in production |
| **4** | **Why it was designed this way** | The **forcing constraint** (one of the Six Forces) and the **exact invariant** preserved |
| **5** | **🏗️ How it works internally** | Mermaid architecture/sequence diagram + memory, wire, state-machine, or kernel mechanics |
| **6** | **💻 Concrete Example** | `🔴 Naive / Buggy` contrast vs. `🟢 Production-Grade & Complete` standalone Python |
| **7** | **🔍 Step-by-Step Dry Run / Trace** | Concrete state-transition or wire-message table traced row by row |
| **8** | **⚠️ Caveats & production gotchas** | Boundary failures, latency spikes, and edge cases at `100×` enterprise load |
| **9** | **🧠 Misconceptions** | *"Common belief"* vs. *"What actually happens at runtime"* |
| **10** | **✅/❌ Pros, cons & when to use** | Honest trade-off ledger + actionable selection matrix |
| **11** | **🔍 How to observe & 📚 References** | Exact CLI, inspector, or OpenTelemetry check + primary papers, specs, and engineering blogs |

And every deep-dive chapter closes with three consolidating sections:
- **🧩 Design patterns in play** — how agentic machinery maps onto classical distributed systems and GoF patterns (Interceptor, Saga, Circuit Breaker, Actor, Blackboard, Bulkhead) without reinventing names.
- **🎤 Senior-level & FDE interview questions** — 8–12 staff-depth architecture, debugging, and trade-off prompts with model answers.
- **✅ Best practices checklist** — imperative **Hard rules** (violation ships an incident) vs. **Judgement calls** (defaults with explicit trade-offs).

---

## Honesty Tags

Agentic engineering moves fast and suffers from severe benchmark and vendor marketing hype. Examples and recommendations carry explicit honesty markers throughout this guide:

- ✅ **Canonical** — defined by an official specification, peer-reviewed paper, or verified runtime code.
- 🟡 **Approximate** — simplified conceptual implementation preserving the true runtime invariant (e.g., a 60-line Python FSM or RRF scorer illustrating a C++/Rust engine).
- 🔵 **Historical** — important lineage (e.g., regex text-parsed `Action: / Observation:` ReAct prompts) superseded by native protocols, kept so you recognize legacy failure modes.
- 🔴 **Anti-pattern / Vulnerable** — shown explicitly so you can spot and eliminate it during design review.
- 🧪 **Emerging / Evolving** — active frontier pattern where industry standards are still converging.

Guidance strength:
- 🟢 **Do this** — battle-tested FDE production default.
- 🟠 **Depends** — genuine engineering trade-off; read the ledger before choosing.
- 🔺 **Rarely correct** — narrow valid niche (such as spawning 5 roleplay agents when 1 deterministic workflow suffices).

---

## Reading Paths

You do not need to read Chapters `00–12` strictly in order. Pick your immediate mission:

| Your Mission | Recommended Chapter Track |
|---|---|
| 🌱 **Complete beginner ("Build my intuition from zero")** | `00 → 01 → 02 → 03 → 04 → 05 → 12` (read each chapter's **🌱 Beginner Mental Model** first) |
| 🚀 **Forward Deployed Engineer ("Deploying at a customer site next Monday")** | `00 → 11 → 02 → 05 → 04 → 09 → 10 → 12` |
| 🛠️ **Building a Coding CLI, IDE Agent, or Developer Platform** | `00 → 01 → 03 → 04 → 06 → 07 → 09 → 10` |
| 🔐 **Security, Governance & Enterprise Architecture Review** | `00 → 10 → 06 → 04 → 05 → 11` |
| 🌐 **Replacing Legacy Enterprise RPA / Building Voice Support** | `00 → 08 → 02 → 09 → 10 → 11` |
| 🎤 **Senior / Staff AI Engineer & FDE Interview Prep** | `00 → 01 → 02 → 03 → 05 → 06 → 09 → 10 → 11 → 12` |

---

## How to Verify Anything in This Guide

Staff-level agentic engineering is **empirical engineering**. Never accept a prompt superstition or framework benchmark at face value when you can inspect the wire, cache, and trace directly:

| Question | Tool / Command to Verify Live |
|---|---|
| *"Did my system/tool edit break prefix prompt caching?"* | Inspect `cache_read_input_tokens` vs. `cache_creation_input_tokens` (Anthropic) or `cached_tokens` (OpenAI) in the raw HTTP response JSON. |
| *"What exact JSON-RPC payloads is my MCP server exchanging?"* | Run `npx @modelcontextprotocol/inspector <command>` to inspect `initialize`, `tools/list`, and `tools/call` frames live. |
| *"Why did my agent burn $1.40 and 45 seconds on one ticket?"* | Inspect the **OpenTelemetry `gen_ai.*`** waterfall in Arize Phoenix, Langfuse, Braintrust, or LangSmith to spot uncached prefill growth or retry loops. |
| *"Is my hybrid RAG index enforcing tenant ACLs before ranking?"* | Run `EXPLAIN (ANALYZE, BUFFERS)` on your Postgres/`pgvector` query to confirm the predicate executes inside the database (`Filter:` on the index scan) with `iterative_scan` enabled so filtered scans still return `LIMIT` rows. |
| *"Can untrusted tool code read host env vars or exfiltrate data?"* | Execute a synthetic canary probe inside your sandbox (`127.0.0.1` lab) verifying `env` isolation, filesystem mounts, and egress proxy blocks. |
| *"Did my prompt 'improvement' actually improve reliability?"* | Run your Golden Dataset with **`pass^5`** (`all 5 trials pass`) rather than eyeballing a single lucky run. |

> 🧠 **The single highest-leverage FDE habit in this guide:** Before writing clever prompts or adding a second agent, **look at 30 raw production failure traces yourself**. Almost every real failure traces back to missing context, an ambiguous tool error, a broken schema contract, or an unverified side effect—not "the model wasn't smart enough."

---

**Index:** [README](README.md) · **Next:** [01 · LLM Inference, KV Cache & Tool-Calling Internals →](01-llm-inference-and-tool-calling-internals.md)
