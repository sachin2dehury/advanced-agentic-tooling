# 07 · Multi-Agent Systems, Subagent Topologies & Protocols

> **Do not spawn multiple agents to play corporate dress-up ("Product Manager Agent talking to QA Agent"). Spawn subagents for one physical systems reason: Context Isolation—burning 50,000 noisy search tokens inside a disposable child arena so the parent orchestrator receives a clean 800-token artifact.**
> Multi-agent architectures multiply capability on parallelizable, read-heavy problems, and multiply failure rates, token bills, and state-synchronization bugs everywhere else. This chapter shows where the boundary lies, how orchestration topologies work internally, and how cross-boundary protocols (`A2A` vs. `MCP`) wire heterogeneous agents together.

**In this chapter:**
[Beginner Mental Model](#beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[Context isolation vs roleplay](#context-isolation-vs-anthropomorphic-roleplay) ·
[Subagent topologies & contracts](#multi-agent-topologies--coordination-contracts) ·
[Cross-agent protocols: A2A vs MCP](#cross-boundary-agent-protocols-a2a-vs-mcp) ·
[Design patterns](#design-patterns-in-play) ·
[Senior interview questions](#senior-level--fde-interview-questions) ·
[Best practices checklist](#best-practices-checklist)

---

## Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine an incident commander coordinating a power-grid outage.
> - **Bad Multi-Agent (Roleplay Telephone Game):** Putting five managers in a conference room where Manager A whispers a rumor to Manager B, who rewrites it for Manager C, before anyone inspects a transformer. Every handoff drops vital details, and nobody holds the full schematic.
> - **Good Multi-Agent (Context-Isolated Field Scouts):** Sending four field technicians simultaneously to four separate substations. Each technician digs through 200 pages of local wiring logs (`isolated child context window`) and radios back a crisp 3-line status report (`distilled artifact`) to the commander's whiteboard (`clean parent context`).

### Compass: How to read this chapter if you're new
1. **Kill the roleplay instinct first:** Read [Context isolation vs. anthropomorphic roleplay](#context-isolation-vs-anthropomorphic-roleplay) to understand why sharing full context beats fragmenting sequential reasoning across personas.
2. **Pick the simplest topology that fits:** Read [Multi-agent topologies & coordination contracts](#multi-agent-topologies--coordination-contracts) to choose between **Map-Reduce Fan-Out**, **Fresh-Context Verification (`rubber-duck`)**, and **State-Machine Handoffs**.
3. **Separate vertical tools from horizontal peers:** Read [Cross-boundary agent protocols: A2A vs. MCP](#cross-boundary-agent-protocols-a2a-vs-mcp) to learn why **MCP** connects an agent to tools while **A2A** connects opaque agents across organizational trust boundaries.

---

## Precise definitions

| Term | Precise definition | Senior FDE trap |
|---|---|---|
| **Single-Agent Harness** | **Plain English:** One context window, one system prompt, and one tool-calling loop executing end-to-end. Formally, a single sequential state trajectory `T = (m_0, a_1, o_1, ..., a_k, o_k)` where every step sees all prior steps. | Abandoning single-agent too early when better tool ergonomics ([04](04-model-context-protocol-mcp-and-connectors.md)) would have solved the failure at `1/5` the cost. |
| **Subagent (Child Agent)** | **Plain English:** A helper agent launched in its own fresh, isolated context window with a bounded prompt and tool subset, returning only its final summary to the parent. Formally, an isolated child execution `f(task_spec) -> artifact` whose intermediate `(a_i, o_i)` tokens are garbage-collected on return. | Giving the subagent a vague 1-line prompt without background context—remember, its context window starts completely blank! |
| **Token Amplification Multiplier** | **Plain English:** How many more total tokens an agentic run burns compared to a single chat completion. Formally, `Tokens_system / Tokens_chat`—empirically `~4x` for single-agent tool loops and `~15x` for fan-out multi-agent research systems (Anthropic). | Deploying a `15x`-multiplier multi-agent architecture on a `$0.02`-margin high-volume customer support queue. |
| **Telephone-Game Loss** | **Plain English:** Critical constraints, edge cases, or exact error strings getting summarized away as Agent A paraphrases for Agent B. Formally, lossy compression across natural-language inter-agent boundaries without shared ground-truth artifacts. | Passing prose summaries of code changes instead of exact file paths, git diffs, and compiler outputs. |
| **Fresh-Context Verifier (`rubber-duck`)** | **Plain English:** A separate reviewer agent given **only** the spec and the final diff/output—never the author agent's messy failed attempts—so it catches bugs without sunk-cost bias. Formally, an independent verification pass conditioned on `(spec, candidate)` rather than `(spec, trajectory, candidate)`. | Having the same agent review its own 40-turn trajectory—it routinely rationalizes its own earlier assumptions. |
| **Handoff** | **Plain English:** Transferring active control of the user conversation from a triage agent to a specialist agent (switching system prompt and allowed tools while preserving message history). Formally, a state-machine edge `Agent_A -> Agent_B` represented as a tool call (`transfer_to_billing()`). | Allowing cyclic `A -> B -> A` handoffs without a cycle counter, trapping the user in an infinite transfer loop. |
| **Blackboard Pattern** | **Plain English:** Agents coordinating by reading and writing structured records in a shared database or git repo rather than chatting back and forth. Formally, shared-state coordination over typed, versioned artifacts with optimistic concurrency or disjoint ownership. | Letting two parallel coding subagents edit the same file in the same working directory simultaneously. |
| **A2A (Agent2Agent Protocol)** | **Plain English:** An open HTTP/JSON-RPC standard for one autonomous agent to discover capabilities (`Agent Card`) and delegate asynchronous tasks to another opaque agent across team or company boundaries. | Using A2A inside a single Python process where a 10-line async function call (`asyncio.gather`) has zero protocol overhead. |

---

## Context isolation vs. anthropomorphic roleplay

### 1 · In one line
🟢 **Do this:** Spawn a subagent **only** when a subtask requires burning large volumes of intermediate context, parallel independent exploration, or unbiased fresh-context review—never to mimic human org charts. (✅ Canonical)

### 2 · 🌍 Real-world analogy
> Imagine writing a 500-line database migration. You would never hire one person exclusively to type `CREATE TABLE`, a second person to type `CREATE INDEX`, and force them to communicate only through sticky notes without looking at the same screen. Yet you *would* gladly ask three teammates to each audit a separate 40-service microservice repo in parallel and bring back a table of callers before you run the migration.

### 3 · The problem it solves
Early 2023–2024 multi-agent frameworks encouraged splitting sequential coding or writing tasks into roleplay personas (*PM -> Architect -> Coder -> QA*). In enterprise FDE deployments, that pattern consistently underperformed a single strong model with good tools:

| Naive Multi-Agent Pattern | What It Actually Cost You in Production |
|---|---|
| **Sequential Roleplay Personas (`PM -> Architect -> Dev`)** | Architect invents interfaces without seeing actual repo constraints; Dev hits a real compiler error and cannot renegotiate the spec without expensive ping-pong loops. |
| **Parallel Mutating Workers on Shared Files** | Subagent 1 renames `UserSession` in `auth.py` while Subagent 2 imports the old `UserSession` in `billing.py`—both claim "task complete," and `main` fails to compile. |
| **Dumping All Exploration in One Parent Context** | Reading 35 files (`~120K` tokens) directly inside the main agent pollutes its attention window (`context rot`), inflating prefill cost on every subsequent edit turn. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraints:** **Finite Attention & Context Rot** (Force #2) versus **Coordination & Shared-Context Coherence** (Cognition's core thesis in *"Don't Build Multi-Agents"*). Sequential decisions that depend tightly on subtle implicit choices made 3 steps ago require **full shared trace visibility**. Independent read-heavy investigations require **garbage-collected scratchpads**.
- **The subagent isolation invariant:** **A subagent contract is worthwhile if and only if `Tokens(intermediate_work) >> Tokens(task_spec + distilled_result)` AND the subtask has zero unstated write dependencies on sibling subtasks.**
- **Why Anthropic's Research System succeeded while roleplay swarms failed:** In Anthropic's multi-agent research architecture, a Lead Researcher decomposes a broad query into **orthogonal search facets**. Each subagent executes multiple web/corpus searches (`~30K–60K` raw tokens, illustrative order of magnitude) inside its own window and returns condensed, cited findings (`~1K–2K` tokens, illustrative). The parent functions as a **Map-Reduce coordinator over context memory**.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    PARENT["Lead Orchestrator (Clean 12K Context)"] -->|"Comprehensive Spec A"| SUB1["Subagent 1: Auth Repo Audit (48K Scratch Tokens)"]
    PARENT -->|"Comprehensive Spec B"| SUB2["Subagent 2: Billing Logs Audit (55K Scratch Tokens)"]
    PARENT -->|"Comprehensive Spec C"| SUB3["Subagent 3: Docs & Runbook Search (32K Scratch Tokens)"]
    SUB1 -->|"1.2K Cited Summary (48K GC'd)"| MERGE["Artifact Merger & Conflict Check"]
    SUB2 -->|"1.5K Cited Summary (55K GC'd)"| MERGE
    SUB3 -->|"0.9K Cited Summary (32K GC'd)"| MERGE
    MERGE --> SYNTH["Parent Synthesizes Plan in 15.6K Total Context"]
```

Notice the memory arithmetic in the diagram above:
- **Without subagents (Single Context):** Reading all three areas sequentially pushes the parent context to `12K + 48K + 55K + 32K = 147K` tokens. Every subsequent reasoning turn pays prefill/KV-cache bandwidth across all `147K` tokens, and early constraints get buried.
- **With context-isolated subagents:** Each child allocates a temporary `32K–55K` arena concurrently (`wall-clock latency = max(t_1, t_2, t_3)` rather than `t_1 + t_2 + t_3`), then **frees its entire scratchpad on exit**. The parent grows from `12K` to only `15.6K` tokens!

### 6 · 💻 Concrete Example (`🔴 Lossy Roleplay Chain` vs. `🟢 Context-Isolated Map-Reduce + Fresh Verifier`)

```python
# fragment
# 🔴 Anti-pattern: Sequential roleplay chain with 1-line lossy prompts and no shared ground truth
pm_summary = run_agent(system="You are a PM.", prompt=user_ticket)
arch_doc = run_agent(system="You are an Architect.", prompt=f"Design this: {pm_summary}")
code_diff = run_agent(system="You are a Junior Dev.", prompt=f"Implement: {arch_doc}")
# Result: Junior Dev never saw the original user_ticket constraints or actual repo types!
```

```python
from __future__ import annotations

import asyncio
from dataclasses import dataclass
from typing import Callable, Awaitable


@dataclass(frozen=True)
class SubagentTask:
    facet_id: str
    objective: str
    target_paths: tuple[str, ...]
    max_output_chars: int = 2400


@dataclass(frozen=True)
class SubagentArtifact:
    facet_id: str
    citations: tuple[str, ...]
    distilled_findings: str
    scratch_tokens_burned: int


async def run_isolated_exploration_wave(
    global_problem_statement: str,
    facets: list[SubagentTask],
    spawn_subagent: Callable[[str], Awaitable[SubagentArtifact]],
    max_concurrency: int = 3,
    per_worker_timeout_sec: float = 45.0,
) -> dict[str, SubagentArtifact | Exception]:
    semaphore = asyncio.Semaphore(max_concurrency)

    async def _run_single(task: SubagentTask) -> SubagentArtifact:
        # CRITICAL: Subagents start with ZERO parent memory; pass complete self-contained context!
        full_brief = (
            f"GLOBAL CONTEXT:\n{global_problem_statement}\n\n"
            f"YOUR BOUNDED OBJECTIVE ({task.facet_id}):\n{task.objective}\n"
            f"SCOPE PATHS ONLY: {', '.join(task.target_paths)}\n"
            f"RETURN CONTRACT: Cite exact path:line locations in <= {task.max_output_chars} chars."
        )
        async with semaphore:
            return await asyncio.wait_for(spawn_subagent(full_brief), timeout=per_worker_timeout_sec)

    outcomes = await asyncio.gather(
        *(_run_single(facet) for facet in facets),
        return_exceptions=True,
    )
    # Key by caller-owned task.facet_id so a child echoing a wrong ID never overwrites siblings
    return {task.facet_id: outcome for task, outcome in zip(facets, outcomes)}
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Step | Actor | Context Window State | Tokens Burned | Output / State Transition | Why Valid |
|---:|---|---|---:|---|---|
| **1** | `Parent` | `10,000` tokens (`Goal + Repo Map`) | `10,000` | Emits 3 disjoint `SubagentTask` specs (`auth`, `billing`, `db`) | Tasks are read-only & path-disjoint |
| **2** | `Subagents 1..3` (parallel) | Fresh `0 -> ~45K` each (`semaphore=3`) | `135,000` (parallel) | Each greps/views 15 files, distills `path:line` report (`~900` tokens) | Parallel wall-clock speedup; zero write races |
| **3** | `Parent` | `10,000 + 2,700 = 12,700` tokens | `12,700` | `135K` raw search noise freed; parent authors cohesive multi-file edit | Single writer preserves cross-file type invariants |
| **4** | `Verifier Subagent` (`rubber-duck`) | Fresh `4,200` tokens (`Goal + git diff + test output` only) | `4,200` | Flags 1 missed null edge case in `billing/refund.py:88` | Zero sunk-cost bias from authoring history |

### 8 · ⚠️ Caveats & production gotchas
- **Starving subagents of context:** Because a subagent begins with an empty conversation, passing `"Check how auth works"` produces generic guesses. Always pass the global problem statement, exact constraints, target directories, and required output schema.
- **Parallel write collisions:** Never let two background coding subagents mutate the same working tree concurrently unless either **(a)** their file ownership sets are provably disjoint and share a pre-agreed interface contract, or **(b)** each runs in its own isolated **`git worktree`** ([06](06-coding-agents-harnesses-and-sandboxes.md)).
- **Rate-limit thundering herds:** Spawning 12 subagents simultaneously multiplies your organization's `TPM` (tokens-per-minute) burst by `12x`, triggering HTTP `429` cascades unless bounded by an explicit `asyncio.Semaphore(max_concurrency)`.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"More specialized persona prompts (`You are a 10x Rust Ninja`) improve accuracy."* | Frontier models already contain the domain knowledge; performance comes from **context curation, tool quality, and verification**, not dramatic persona backstories. |
| *"Subagents save total tokens."* | Subagents **reduce parent context bloat**, not total billing tokens—each child pays to prefill its own instructions and tool schemas. They trade **higher total token spend** for **higher reasoning ceiling and lower wall-clock latency**. |
| *"Every coding task should fan out to subagents."* | A single continuous trace across 3–5 files is faster, cheaper, and more coherent when read directly by the parent agent. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
| Pattern | ✅ Use When | 🚫 Avoid When | ⚖️ Cost Accepted |
|---|---|---|---|
| **Single Agent** | Tightly coupled edits, `<5` direct tool calls, continuous stack-trace debugging | Exploring 100+ files or auditing 10 independent repos simultaneously | Context grows linearly with exploration |
| **Read Fan-Out Subagents** | Broad codebase discovery, multi-source enterprise research, batch log triage | Steps depend sequentially on the previous step's findings | `~3–15x` total token spend |
| **Fresh-Context Verifier** | High-stakes code diffs, security reviews, complex ADRs/specs before merge | Trivial formatting or changes already 100% covered by deterministic unit tests | 1 extra model pass on `(spec + diff)` |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Instrument every subagent span with a `parent_span_id` in OpenTelemetry ([09](09-evals-observability-and-continuous-reliability.md)) and compute two ratios per run: **Compression Ratio** (`child_scratch_tokens / returned_summary_tokens`—aim for `>= 10:1`) and **Fan-Out Overhead Ratio** (`sum(all_agent_tokens) / parent_tokens`). If Compression Ratio is `< 2:1`, you paid subagent overhead without gaining context isolation.
- **Primary references:**
  - 📚 Anthropic Engineering — *How we built our multi-agent research system*: <https://www.anthropic.com/engineering/multi-agent-research-system>
  - 📚 Cognition AI — *Don't Build Multi-Agents (Principles of Context-Sharing)*: <https://cognition.ai/blog/dont-build-multi-agents>
  - 📚 Anthropic Engineering — *Building Effective Agents*: <https://www.anthropic.com/engineering/building-effective-agents>

---

## Multi-agent topologies & coordination contracts

### 1 · In one line
🟠 **Depends:** Choose **Orchestrator-Worker** for dynamic parallel decomposition, **Explicit State-Machine Handoffs** for multi-domain customer routing, and **Generator-Verifier** for quality-critical synthesis—never an unconstrained all-to-all mesh. (✅ Canonical)

### 2 · 🌍 Real-world analogy
> Air traffic control uses **hub-and-spoke topology**: every pilot talks to the tower controller, and sector handoffs follow a rigid radio protocol (`"Contact approach on 124.35"`). If 40 pilots negotiated runway order peer-to-peer in an open group chat, nobody would ever land.

### 3 · The problem it solves
When teams adopt "multi-agent swarms" without topological invariants, they rediscover classic distributed-systems bugs:

| Naive Topology | Production Failure Mode |
|---|---|
| **All-to-All Group Chat Mesh** | `O(N^2)` message chatter, polite infinite loops (*"Great point, Agent B! Over to you!"*), and diffused responsibility where no single agent owns completion. |
| **Untyped Natural-Language Delegation** | Worker returns prose missing 3 required fields; orchestrator hallucinates defaults instead of failing schema validation. |
| **Unbounded Recursive Spawning** | Subagent spawns sub-subagents recursively until hitting org quota limits (`fork bomb`). |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** **Compound Error Multiplication (`p^k`)** + **Termination Guarantees**. Every inter-agent hop introduces serialization loss and loop risk.
- **The topological invariants:**
  1. **Bounded Depth (`max_depth <= 2`):** Root orchestrator → Leaf subagents; leaf subagents should almost never spawn deeper subagents.
  2. **Typed Return Schemas:** Every worker returns a validated Pydantic/JSON structure (`status`, `evidence_citations`, `blocking_errors`), never unstructured prose alone.
  3. **Monotonic Handoff Counters:** Customer-facing handoff graphs track `handoff_count <= 2` per user turn (resetting on each new user turn) and escalate to a human queue on cycle detection.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    subgraph TOPO1["1. Orchestrator-Workers (Internal Research / Coding)"]
        ORCH["Orchestrator"] --> W1["Worker 1 (Read-Only)"]
        ORCH --> W2["Worker 2 (Worktree B)"]
        W1 --> ORCH
        W2 --> ORCH
    end
    subgraph TOPO2["2. Explicit Handoff Graph (Customer Triage)"]
        TRIAGE["Triage Agent"] -->|"transfer_to_billing()"| BILL["Billing Specialist + Billing Tools"]
        TRIAGE -->|"transfer_to_tech()"| TECH["Tech Support + Log Tools"]
    end
```

Notice the crucial architectural difference between these two canonical patterns:
- In **Orchestrator-Workers**, the user only ever speaks to the Orchestrator; workers are ephemeral subroutines whose transcripts stay hidden.
- In **Explicit Handoffs** (popularized by OpenAI Swarm / Agents SDK), `transfer_to_billing()` mutates the `active_agent` pointer in session state—swapping the system prompt and narrowing the active `tools` list from 60 enterprise tools down to the 6 billing tools needed for the next user turn!

### 6 · 💻 Concrete Example (`🔴 Cyclic Handoff Loop` vs. `🟢 Bounded State-Machine Handoff Router`)

```python
# fragment
# 🔴 Buggy: Unbounded peer handoffs allow Triage <-> Billing ping-pong forever
def transfer_to_billing():
    return billing_agent  # If billing_agent calls transfer_to_triage(), loop never terminates!
```

```python
from __future__ import annotations

from dataclasses import dataclass, field


@dataclass(frozen=True)
class SpecialistNode:
    name: str
    system_prompt: str
    allowed_tools: tuple[str, ...]
    allowed_handoffs: tuple[str, ...]


@dataclass
class HandoffSession:
    active_agent: str
    max_handoffs_per_turn: int = 2
    visited_this_turn: list[str] = field(default_factory=list)

    def start_new_user_turn(self) -> None:
        self.visited_this_turn.clear()


def execute_validated_handoff(
    session: HandoffSession,
    target_agent: str,
    registry: dict[str, SpecialistNode],
) -> tuple[bool, str]:
    current_node = registry[session.active_agent]

    if target_agent not in current_node.allowed_handoffs:
        return False, (
            f"HANDOFF_BLOCKED: '{session.active_agent}' may only transfer to "
            f"{current_node.allowed_handoffs}, not '{target_agent}'."
        )

    if target_agent in session.visited_this_turn:
        return False, f"CYCLE_DETECTED: Already visited '{target_agent}' in this turn ({session.visited_this_turn})."

    if len(session.visited_this_turn) >= session.max_handoffs_per_turn:
        return False, f"ESCALATE_HUMAN: Max handoff hop count ({session.max_handoffs_per_turn}) reached."

    session.visited_this_turn.append(session.active_agent)
    session.active_agent = target_agent
    next_node = registry[target_agent]
    return True, f"ACTIVE_AGENT={next_node.name}; TOOLS={next_node.allowed_tools}"
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Step | Current `active_agent` | Requested Target | `visited_this_turn` | Router Verdict | Resulting State |
|---:|---|---|---|---|---|
| **0** | `triage` | — | `[]` | Initial turn start | Tools = `("classify_intent",)` |
| **1** | `triage` | `billing` | `["triage"]` | `True` (valid edge) | `active_agent = "billing"`, Tools = `("get_invoice", "issue_credit")` |
| **2** | `billing` | `triage` | `["triage"]` | `False` (`CYCLE_DETECTED`) | Stays on `billing`; error returned so model answers or escalates cleanly |

### 8 · ⚠️ Caveats & production gotchas
- **History sanitization across handoffs:** When `triage` transfers to `billing`, prior `tool_use` blocks in conversation history refer to tools `billing` may not have in its current `tools` array. Ensure your model provider accepts historical tool calls not present in the active tool list, or normalize completed handoff turns cleanly.
- **Partial failure in Map-Reduce waves:** Default `asyncio.gather()` raises the first exception immediately so you lose sibling results while orphaned tasks keep running; `asyncio.TaskGroup` cancels healthy siblings on first error. Wrap each worker in `asyncio.wait_for(..., timeout)` and pass `return_exceptions=True` to `gather` so the orchestrator retains all 4 healthy results and can retry or disclose the 1 failed shard.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"Autonomous peer-to-peer debates always beat a single model."* | Unstructured multi-agent debate frequently suffers from **sycophantic conformity** (majority wrong consensus) unless grounded by an external deterministic verifier or rubric judge. |
| *"Handoffs require spinning up separate microservices."* | Most production handoff routers are a single stateless Python/TS process swapping `(system_prompt, tool_subset)` pointers over one shared session row. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
| Topology | ✅ Best Suited For | ❌ Weaknesses |
|---|---|---|
| **Orchestrator-Workers** | Codebase-wide refactors, multi-doc due diligence, deep research | Orchestrator becomes a synthesis bottleneck if workers return verbose dumps |
| **State-Machine Handoffs** | Multi-product enterprise support where each domain owns 10–15 distinct tools | Bad intent routing on Turn 1 adds an extra hop of user-visible latency |
| **Generator + Fresh Critic** | SQL generation, security policy synthesis, technical documentation QA | Doubles latency unless gated to high-complexity tasks |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Log every state transition `(from_agent, to_agent, reason)` and assert in your eval suite ([09](09-evals-observability-and-continuous-reliability.md)) that `handoff_count <= 2` across 99% of golden tickets.
- **Primary references:**
  - 📚 OpenAI Agents SDK — *Multi-agent orchestration & Handoffs*: <https://openai.github.io/openai-agents-python/multi_agent/>
  - 📚 LangChain / LangGraph — *Multi-Agent Supervisor & Swarm Architectures*: <https://docs.langchain.com/oss/python/langchain/multi-agent>

---

## Cross-boundary agent protocols: A2A vs. MCP

### 1 · In one line
🟠 **Depends:** Use **MCP** vertically to give an agent deterministic tools and data resources; use **A2A (Agent2Agent Protocol)** horizontally only when delegating goals to an **opaque remote agent owned by another team, vendor, or security domain**. (🧪 Emerging / Canonical Spec)

### 2 · 🌍 Real-world analogy
> - **MCP** is a mechanic's **torque wrench and diagnostic scanner**: the mechanic's brain decides every bolt turn.
> - **A2A** is **subcontracting the transmission rebuild to a certified external shop**: you send a work order (`Task`), they use their own proprietary tools and internal mechanics without showing you their shop floor, ask clarifying questions if stuck (`input-required`), and deliver the finished transmission (`Artifact`).

### 3 · The problem it solves
Inside a large enterprise, the SAP Finance team runs an agent in Java on Vertex AI, the Security Ops team runs an agent in Python on Bedrock, and the IT Helpdesk runs ServiceNow agents. Neither team can share internal system prompts, raw database credentials, or internal MCP tools across VPC/vendor boundaries:

| Without Cross-Agent Protocol | Production Cost in Enterprise Silos |
|---|---|
| **Exposing Raw DB Tools Across Org Boundaries** | Violates least-privilege governance; external callers don't know internal domain invariants. |
| **Bespoke Webhook Glue Per Partner Agent** | Every pair of teams invents custom polling endpoints, auth headers, streaming formats, and human-input callbacks. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** **Organizational Opacity & Long-Running Asynchronous Execution**. Cross-org agents cannot share memory/KV-caches and may take minutes or hours (e.g., waiting for a procurement manager's approval).
- **The opacity invariant:** **An A2A server advertises *what* skills it can accomplish (`Agent Card`), never *how* its internal prompts, model weights, or private tools are implemented.**

### 5 · 🏗️ How it works internally

```mermaid
sequenceDiagram
    participant Client as "Client Agent (IT Helpdesk)"
    participant Server as "Remote A2A Agent (Procurement)"
    Client->>Server: "GET /.well-known/agent-card.json"
    Server-->>Client: "AgentCard: skills, securitySchemes, capabilities.streaming=true"
    Client->>Server: "POST /a2a message/stream (no taskId on initial request)"
    Server-->>Client: "SSE Task: id=t-42, state=working"
    Server-->>Client: "SSE TaskStatusUpdate: taskId=t-42, state=input-required, prompt=Cost center?"
    Client->>Server: "POST /a2a message/stream, taskId=t-42, CC-901"
    Server-->>Client: "SSE Task: id=t-42, state=completed, artifact=PO-8831.pdf"
```

Under the hood, A2A standardizes four wire primitives over HTTPS + JSON-RPC 2.0 + Server-Sent Events (SSE) (note spec evolution: v0.1 `tasks/send` + `/.well-known/agent.json` → v0.2/v0.3 `message/send` & `message/stream` + `/.well-known/agent-card.json` → v1.0 `SendMessage` / `SendStreamingMessage`; we trace the widely deployed `message/stream` + `agent-card.json` wire shape here):
1. **Discovery (`/.well-known/agent-card.json`):** Static or authenticated JSON **Agent Card** declaring endpoint URL, version, supported modalities, `securitySchemes` (OAuth2/OIDC), `capabilities.streaming`, and high-level `skills`.
2. **Task State Machine:** Server-assigned `taskId` with explicit lifecycle states (`submitted` → `working` → `input-required` / `auth-required` → `completed` | `failed` | `canceled` | `rejected`).
3. **Messages & Parts:** Multi-part payloads (`TextPart`, `FilePart`, `DataPart` for typed JSON) supporting mixed prose, files, and structured forms without base64-stuffing everything into strings.
4. **Streaming & Push Notifications:** SSE (`message/stream` / `SendStreamingMessage`) for interactive status updates, plus webhook push notifications for multi-hour enterprise workflows.

### 6 · 💻 Concrete Example (`🔴 Exposing Internal DB Tool as Fake Agent` vs. `🟢 A2A Task State Machine Validator`)

```python
# fragment
# 🔴 Anti-pattern: Wrapping a simple synchronous SQL lookup in a heavyweight A2A server
# If the caller just needs a deterministic row lookup, expose an MCP Tool or REST endpoint!
```

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from typing import Any


class TaskState(str, Enum):
    SUBMITTED = "submitted"
    WORKING = "working"
    INPUT_REQUIRED = "input-required"
    AUTH_REQUIRED = "auth-required"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELED = "canceled"
    REJECTED = "rejected"


TERMINAL_STATES: frozenset[TaskState] = frozenset(
    {TaskState.COMPLETED, TaskState.FAILED, TaskState.CANCELED, TaskState.REJECTED}
)

VALID_TRANSITIONS: dict[TaskState, frozenset[TaskState]] = {
    TaskState.SUBMITTED: frozenset(
        {TaskState.WORKING, TaskState.REJECTED, TaskState.FAILED, TaskState.CANCELED}
    ),
    TaskState.WORKING: frozenset(
        {
            TaskState.INPUT_REQUIRED,
            TaskState.AUTH_REQUIRED,
            TaskState.COMPLETED,
            TaskState.FAILED,
            TaskState.CANCELED,
        }
    ),
    TaskState.INPUT_REQUIRED: frozenset({TaskState.WORKING, TaskState.CANCELED, TaskState.FAILED}),
    TaskState.AUTH_REQUIRED: frozenset({TaskState.WORKING, TaskState.CANCELED, TaskState.FAILED}),
    TaskState.COMPLETED: frozenset(),
    TaskState.FAILED: frozenset(),
    TaskState.CANCELED: frozenset(),
    TaskState.REJECTED: frozenset(),
}


@dataclass
class A2ATaskRecord:
    task_id: str
    caller_subject: str
    state: TaskState = TaskState.SUBMITTED
    artifacts: list[dict[str, Any]] = field(default_factory=list)

    def transition_to(self, next_state: TaskState) -> None:
        if next_state not in VALID_TRANSITIONS[self.state]:
            raise ValueError(
                f"Illegal A2A state transition for {self.task_id}: {self.state.value} -> {next_state.value}"
            )
        self.state = next_state
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Step | JSON-RPC Call / SSE Event | `task.state` Before -> After | Valid? | Why Transition Holds |
|---:|---|---|---|---|
| **1** | `message/stream` (server creates `id="t-42"`) | `submitted -> working` | ✅ Yes | Remote procurement agent starts vendor check |
| **2** | Missing cost center detected (SSE update) | `working -> input-required` | ✅ Yes | Remote agent pauses & yields structured prompt to caller |
| **3** | Caller sends `message/stream` (`taskId="t-42"`, `CC-901`) | `input-required -> working` | ✅ Yes | Resumes execution in same `task_id` context |
| **4** | PO generated (SSE terminal event) | `working -> completed` | ✅ Yes | Terminal state; attaches `PO-8831` artifact |
| **5** | Duplicate late retry arrives | `completed -> working` | ❌ Raises `ValueError` | Terminal states are immutable; prevents double PO creation |

### 8 · ⚠️ Caveats & production gotchas
- **Identity propagation across hops (Confused Deputy):** When `Client Agent` calls `Procurement A2A Agent` on behalf of `alice@corp.com`, never authenticate solely with a static service-to-service API key. Exchange a scoped **OAuth 2.0 On-Behalf-Of (OBO) / Token Exchange (RFC 8693)** JWT so Procurement enforces Alice's exact spending limit ([10](10-security-guardrails-and-enterprise-governance.md)).
- **Distributed tracing blindness:** Propagate W3C `traceparent` headers across every A2A HTTP request; otherwise a 3-agent cross-team call splits into three disconnected orphans in your observability backend.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"A2A replaces MCP."* | They are orthogonal layers: an A2A Procurement Agent uses **A2A** to accept tasks from peer agents and uses **MCP** internally to query its own SAP/Postgres databases. |
| *"Use A2A for all subagents inside your own repo."* | Inside one codebase and trust domain, in-process subagent calls (`asyncio` / SDK `task` tool / LangGraph subgraphs) are `10x` simpler to type-check, trace, and debug. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
| Protocol / Mechanism | Direction | Statefulness | ✅ Best Suited When |
|---|---|---|---|
| **In-Process Subagent** | Parent → Child | Ephemeral scratchpad | Same codebase, same trust boundary, parallel exploration or `rubber-duck` review |
| **MCP** ([04](04-model-context-protocol-mcp-and-connectors.md)) | Agent → Tool/Data | Deterministic tool calls | Exposing structured functions, schemas, and data resources to an LLM brain |
| **A2A Protocol** | Agent ↔ Peer Agent | Multi-turn async `Task` | Cross-vendor, cross-VPC, or cross-org delegation to an opaque autonomous system |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Fetch a remote agent's `/.well-known/agent-card.json` with `curl -i`, verify TLS + OAuth `securitySchemes`, and inject W3C `traceparent` headers to confirm end-to-end span linkage across both agents.
- **Primary references:**
  - 📚 Agent2Agent (A2A) Protocol Official Specification: <https://a2a-protocol.org/latest/specification/>
  - 📚 Model Context Protocol (MCP) Architecture Introduction: <https://modelcontextprotocol.io/introduction>
  - 📚 RFC 8693 — *OAuth 2.0 Token Exchange (for cross-service delegation)*: <https://datatracker.ietf.org/doc/html/rfc8693>

---

## Design patterns in play

| Multi-Agent Mechanism | Classical Pattern | Honesty | How Participants Map |
|---|---|---|---|
| **Context-Isolated Subagents** | **Fork-Join / Map-Reduce** + **Bulkhead** | ✅ Canonical | Parent (`Mapper/Coordinator`) dispatches orthogonal inputs to isolated arenas (`Bulkheads`) and reduces compact outputs. |
| **Explicit Handoff Router** | **State Pattern** | ✅ Canonical | `HandoffSession` delegates next-turn handling to the current `SpecialistNode` (`State`), swapping prompt + tool surface cleanly. |
| **Shared Artifact Coordination** | **Blackboard** | ✅ Canonical | Agents read/write typed state records in SQLite/Git rather than coupling directly via unstructured chat streams. |
| **Fresh-Context Verifier (`rubber-duck`)** | **Independent Audit / Dual Control** | ✅ Canonical | Separates maker (`Author Agent`) from checker (`Fresh Reviewer`) so trajectory rationalization cannot leak into verification. |
| **A2A Remote Task** | **Actor Model / Async Saga Step** | 🟡 Approximate | Encapsulates private state behind asynchronous message passing (`message/send` / `SendMessage`) with explicit lifecycle status transitions. |

```mermaid
flowchart TD
    COORD["Coordinator (Fork-Join)"] -->|"Isolated Arena"| BULK1["Subagent Bulkhead 1"]
    COORD -->|"Isolated Arena"| BULK2["Subagent Bulkhead 2"]
    BULK1 -->|"Typed Artifact"| BOARD["Shared Artifact Store (Blackboard)"]
    BULK2 -->|"Typed Artifact"| BOARD
    BOARD --> AUDIT["Fresh-Context Verifier (Maker-Checker)"]
```

---

## Senior-level & FDE interview questions

| Question | Staff / FDE Model Answer |
|---|---|
| **1. An engineering VP asks to build a 6-agent "Virtual Software Company" (PM, Architect, Frontend, Backend, QA, Security chatting in a room). How do you respond?** | Push back with forcing constraints. Sequential roleplay fragments shared context (**telephone-game loss**) and multiplies latency and errors (`p^k`). Propose a **single cohesive orchestrator** with strong tools + deterministic CI verifiers, using **isolated subagents** only for parallel codebase search and a **fresh-context security/code-review pass** on the final diff. |
| **2. What is the real architectural reason to spawn a subagent if the parent uses the exact same LLM?** | **Garbage-collected context memory** and **parallel wall-clock latency**. If investigating 4 subsystems burns `40K` tokens each, doing it in the parent permanently bloats the parent's KV cache by `160K` tokens. Four subagents run concurrently and return `4 x 1K` cited summaries—keeping the parent sharp at `16K` tokens. |
| **3. Why do subagents frequently hallucinate or miss obvious repo conventions?** | Because subagents start with a **blank context window**. Engineers mistakenly pass terse 1-sentence follow-ups (`"Fix the auth tests"`) assuming the child sees parent history. Every subagent prompt must be a self-contained brief containing constraints, paths, conventions, and output format. |
| **4. How do you safely allow two coding subagents to implement features in parallel on the same repository?** | Never in the same working directory. Provision separate **Git worktrees** (`git worktree add ../wt-feat-a -b feat-a`), freeze the shared interface/protobuf/types contract *before* fan-out, and run a deterministic integration build after merging both branches. |
| **5. Why is a Fresh-Context Verifier (`rubber-duck`) superior to asking the main agent `"Are you sure your code has no bugs?"`** | Self-review inside the authoring trajectory suffers from **conditioning bias**—the model sees 30 turns of its own justifications and agrees with itself. A fresh-context verifier sees *only* `(user requirements, git diff, test results)` and catches missing edge cases objectively. |
| **6. Explain the exact difference between MCP and A2A.** | **MCP is vertical** (connects an agent brain to deterministic tools, schemas, and data resources where the caller controls invocation). **A2A is horizontal** (connects two autonomous, opaque agents across team/vendor boundaries via Agent Cards and stateful async `Tasks`, hiding internal prompts and tools). |
| **7. Your customer triage handoff system occasionally hits infinite transfer loops (`Billing -> Tech -> Billing`). How do you fix it deterministically?** | Enforce invariants in harness code, not prompts: maintain `visited_agents_this_turn` (rejecting cycles immediately), cap `max_handoffs_per_turn <= 2`, and route cycle/cap violations to a deterministic human escalation queue. |
| **8. Multi-agent runs spiked your monthly LLM spend `11x`. How do you diagnose and optimize without losing quality?** | Measure **Compression Ratio** (`scratch_tokens / summary_tokens`) per subagent call in OpenTelemetry, cap concurrency, route read-only exploration subagents to faster/cheaper frontier-lite models while keeping the lead synthesizer on the top reasoning model, and block subagent spawning for tasks solvable in `<= 5` direct `grep`/`view` calls. |

---

## Best practices checklist

- [ ] **Hard rule:** Spawn subagents for **context isolation, parallel read fan-out, or fresh-context verification**—never to simulate organizational roleplay titles.
- [ ] **Hard rule:** Give every subagent a **complete, self-contained specification** (goal, constraints, allowed paths, expected return schema); assume it knows zero parent history.
- [ ] **Hard rule:** Never allow concurrent subagents to write to overlapping files in the same working tree; enforce disjoint file sets or isolated **Git worktrees**.
- [ ] **Hard rule:** Cap subagent recursion depth (`max_depth <= 2`) and bound parallel fan-out with a concurrency semaphore (`max_concurrency`) to prevent rate-limit cascades and fork bombs.
- [ ] **Hard rule:** Enforce cycle detection (`visited_this_turn`) and hop ceilings (`max_handoffs <= 2`) in code on every agent handoff state machine.
- [ ] **Hard rule:** Propagate user-scoped identity (**OAuth OBO / RFC 8693**) and W3C `traceparent` spans across every cross-agent (`A2A`) boundary.
- [ ] **Judgement call:** Use a **Fresh-Context Verifier (`rubber-duck`)** on high-blast-radius plans, security boundaries, and multi-file diffs before merging.
- [ ] **Judgement call:** Route bounded, read-only exploration subagents to high-speed cost-efficient models while reserving heavyweight reasoning models for orchestration synthesis and final verification.
- [ ] **Judgement call:** Prefer in-process orchestrator/subgraph calls inside a single repo and reserve **A2A** for true cross-team, cross-cloud, or cross-vendor opacity boundaries.
- [ ] **Hard rule:** Handle partial subagent failures (`return_exceptions=True` + per-worker timeouts) so one hung network call does not destroy work completed by healthy siblings.
- [ ] **Hard rule:** Measure `Compression Ratio` and `Token Amplification` in OpenTelemetry traces before promoting any multi-agent workflow to high-volume production traffic.

---

**Previous:** [06 · Coding Agents, CLI Harnesses & Execution Sandboxes ←](06-coding-agents-harnesses-and-sandboxes.md) · **Index:** [README](README.md) · **Next:** [08 · Browser Automation, Computer Use (CUA) & Multimodal Voice Agents →](08-browser-computer-use-and-multimodal-agents.md)
