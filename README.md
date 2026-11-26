# 🤖 Advanced Agentic Tooling & FDE Playbook — The Deep Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A **beginner-accessible, staff-depth, internals-first** guide to **AI Agents, Agentic Tooling, Protocols, Runtimes, and Forward Deployed Engineering (FDE)**. Modeled as the agentic systems sibling to [`advanced-android`](https://github.com/sachin2dehury/advanced-android/blob/main/README.md), this repository goes beneath surface-level SDK tutorials to teach **how modern agentic harnesses actually work under the hood, why every protocol and pattern exists, when NOT to use an autonomous agent, and how Forward Deployed Engineers ship >98%-reliable systems inside messy enterprise environments**.

> **Every major mechanism answers the same 11 engineering questions** (paired with 🌍 plain-English analogies, Mermaid internals diagrams, runnable Python implementations, and 🔍 step-by-step state/wire traces): one-line summary · everyday intuition · the problem it solves · **why it was designed this way (forcing constraint & invariant)** · **🏗️ how it works internally** · 💻 buggy vs. production code · dry-run trace · ⚠️ caveats · 🧠 misconceptions · ✅❌ trade-off ledger · 🔍 live verification tools & 📚 primary references (papers, specs, and engineering blogs).

> **New here? Start with [00 · Introduction](00-introduction.md)** — it gives you the **Plain-English Jargon Translator**, a 70-line zero-framework agent harness dry run, and the **Six Forcing Constraints** that make the entire 2026 agentic stack derivable from first principles rather than memorisable.

> ⚠️ **Security & Enterprise Lab Notice:** Security simulations and prompt-injection tests in [10 · Agentic Security](10-security-guardrails-and-enterprise-governance.md) and [06 · Harnesses & Sandboxes](06-coding-agents-harnesses-and-sandboxes.md) must be executed **only** against local `127.0.0.1` labs, synthetic accounts (`Alice`/`Bob`), or environments where you hold explicit written authorization.

---

## 🧭 Choose Your Path (Start in 2 Minutes)

| Who you are / What you want right now | Start here | Recommended follow-up track |
|---|---|---|
| 🌱 **New to AI Agents & Tooling** (*"Explain LLMs, MCP, RAG, Skills, and Agents from zero without jargon"*) | [00 · Introduction & Jargon Translator](00-introduction.md#beginner-quick-start--plain-english-jargon-translator) | `00 → 01 → 02 → 03 → 04 → 05 → 12` (read each chapter's **🌱 Beginner Mental Model** first) |
| 🚀 **Forward Deployed Engineer (FDE)** (*"I'm embedding with an enterprise customer to ship a reliable production system"*) | [11 · The FDE Field Playbook, ADRs & Case Studies](11-fde-playbook-and-production-case-studies.md) | `11 → 02 → 05 → 04 → 09 → 10 → 12` |
| 🛠️ **Harness, CLI, or Platform Builder** (*"I'm building coding agents, MCP servers, sandboxes, or context engines"*) | [06 · Coding Agents, Harnesses & Sandboxes](06-coding-agents-harnesses-and-sandboxes.md) | `01 → 03 → 04 → 06 → 07 → 09 → 10` |
| ⚡ **Need a Fast Architecture Decision** (*"Workflow vs. Agent? MCP vs. CLI vs. Skill? LangGraph vs. Temporal? Docker vs. Firecracker?"*) | [12 · Master Cheatsheet & Decision Matrices](12-cheatsheet-decision-matrix-and-interview-bank.md) | Jump from any decision row directly to the linked deep-dive chapter |
| 🎤 **Preparing for Senior / Staff AI & FDE Interviews** (*"I need internals, failure modes, math, and end-to-end system designs"*) | [12 · Cheatsheet & Staff Interview Bank](12-cheatsheet-decision-matrix-and-interview-bank.md) | `00 → 01 → 02 → 03 → 05 → 06 → 09 → 10 → 11 → 12` |

---

## 🗺️ How the 13 Chapters Fit Together

```mermaid
flowchart TD
    FOUND["1. Runtime & Control Foundations<br/>00 Intro · 01 KV Cache & Tool Decoding · 02 Workflows vs Agents"] --> CTX["2. Context, Protocols & Knowledge<br/>03 Context & Memory · 04 MCP & Skills · 05 Hybrid/Agentic RAG"]
    CTX --> EXEC["3. Execution Surfaces & Topologies<br/>06 Coding Harnesses & Sandboxes · 07 Multi-Agent & A2A · 08 Browser, CUA & Voice"]
    EXEC --> PROD["4. Production Engineering & FDE Delivery<br/>09 Evals & OTel Tracing · 10 Security & CaMeL · 11 FDE Playbook, ADRs & Runbooks"]
    PROD --> MASTERY["5. Synthesis & Fast Decisions<br/>12 Master Cheatsheet, Reading Canon & Staff Interview Bank"]
```

---

## 📐 Ecosystem Baseline (2026 Stack)

See [00 · Introduction](00-introduction.md#ecosystem-baseline-for-this-guide) for full architectural notes.

| Layer | Production Standards Covered |
|---|---|
| **Inference & Decoding** | Prefill vs. Decode · **PagedAttention (vLLM)** · **RadixAttention (SGLang)** · Prefix Prompt Caching · CFG/FSM Constrained Decoding (`xgrammar` / `strict: true`) · Interleaved Reasoning |
| **Control & Durability** | Anthropic Composable Workflows · **LangGraph** (Pregel supersteps, reducers, `interrupt()`) · **Temporal** (event-sourced Activity replay) · **PydanticAI** · Bare-metal SDK loops |
| **Tools, Skills & Interop** | **MCP** (JSON-RPC 2.0, Stdio vs. Streamable HTTP, OAuth 2.1) · **Agent Skills (`SKILL.md`)** · **`AGENTS.md` / `CLAUDE.md`** · CLI ergonomics · **Code Mode** · **A2A Protocol** |
| **Retrieval & Memory** | **BM25 + HNSW Vector + RRF (`k=60`)** · Contextual Retrieval · Cross-Encoder Reranking · Agentic `ripgrep`/SQL Search · Zanzibar/ACL Pre-Filtering · Episodic/Semantic/Procedural Memory · MemGPT Paging |
| **Harnesses, Sandboxes & UI** | **SWE-agent ACI** · Git Worktrees · **Firecracker MicroVMs** (`E2B`) · **gVisor** · Seatbelt/Landlock · Egress Secret Proxies · **Playwright `a11y` Trees** · Pixel CUA · **WebRTC** Voice + Barge-In |
| **Reliability, Security & FDE** | **Eval-Driven Development** · **`pass@k` vs. `pass^k` (τ-bench)** · Calibrated Binary Judges · **OpenTelemetry `gen_ai.*`** · **Lethal Trifecta** · **CaMeL Privilege Split** · Shadow Rollouts · ADRs & SEV-1 Runbooks |

---

## 📚 The 13 Chapters

### Part I — Runtime, Orchestration & Context Foundations
| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | Plain-English Jargon Translator · **LLM = CPU, Context = RAM, Harness = Kernel** · the **Six Forcing Constraints** (`p^k` error math, context rot, KV-cache economics, side effects, Lethal Trifecta, FDE chaos) · 70-line bare-metal agent loop |
| 01 | [LLM Inference, KV Cache & Tool-Calling Internals](01-llm-inference-and-tool-calling-internals.md) | Compute-bound **Prefill** vs. bandwidth-bound **Decode** · **PagedAttention & RadixAttention** · prefix prompt-caching invariants · **FSM/CFG logit-masked structured outputs** · native `tool_use` vs. ReAct vs. **CodeAct** · extended thinking |
| 02 | [Workflows vs. Autonomous Agents & Orchestration Patterns](02-workflows-vs-agents-and-orchestration-patterns.md) | Deterministic **Workflows** vs. open-ended **Agents** · the 6 composable patterns (Chaining, Routing, Parallelization, Orchestrator-Workers, Evaluator-Optimizer, Autonomous Loop) · **LangGraph** BSP supersteps & `interrupt()` · **Temporal** deterministic replay · framework selection |
| 03 | [Context Engineering, Compaction & Memory Architectures](03-context-engineering-and-memory-architectures.md) | Why **Context Engineering** replaced prompt tuning · *Lost in the Middle* attention U-curve · cache-aligned prompt layering · **filesystem observation offloading** · watermark compaction & orphaned `tool_result` traps · Working / Episodic / Semantic / Procedural memory & **MemGPT** paging |

### Part II — Protocols, Enterprise Grounding & Execution Harnesses
| # | Chapter | What's inside |
|---|---------|---------------|
| 04 | [Model Context Protocol (MCP), Skills & Tool Design](04-model-context-protocol-mcp-and-connectors.md) | Host–Client–Server topology · Tools vs. Resources vs. Prompts vs. Sampling/Elicitation · **JSON-RPC 2.0 wire trace** · Stdio (`stdout` corruption trap) vs. **Streamable HTTP + OAuth 2.1** · Poka-yoke **ACI** schemas · **Code Mode** & **`SKILL.md`** progressive disclosure · **MCP vs. CLI vs. Skill decision matrix** |
| 05 | [Agentic RAG, Hybrid Search & Enterprise Grounding](05-rag-agentic-search-and-enterprise-knowledge.md) | Why naive Top-K vector chunking fails in production · **BM25 + HNSW + Reciprocal Rank Fusion (`RRF`)** math trace · **Contextual Retrieval** & Cross-Encoder reranking · **Agentic Search (`ripgrep`/SQL/CRAG/GraphRAG)** · **ACL-trimmed retrieval** (security pushdown inside the index) |
| 06 | [Coding Agents, CLI Harnesses & Execution Sandboxes](06-coding-agents-harnesses-and-sandboxes.md) | Inside **Claude Code, Copilot CLI, Codex CLI & SWE-agent** · **ACI** surgical string-replace vs. whole-file rewrites · compiler/test feedback loops · `AGENTS.md` hierarchy & **Git worktree** parallelism · **Docker vs. Seatbelt/Landlock vs. gVisor vs. Firecracker MicroVMs** · MITM secret-injecting egress proxies |

### Part III — Multi-Agent Topologies, Multimodal Surfaces & Evals
| # | Chapter | What's inside |
|---|---------|---------------|
| 07 | [Multi-Agent Systems, Subagent Topologies & Protocols](07-multi-agent-systems-and-subagent-topologies.md) | **Context isolation vs. roleplay anti-patterns** · token amplification math (`~4–15×`) · Orchestrator-Worker Map-Reduce · **Fresh-Context Verification (`rubber-duck`)** · handoff state machines · **A2A (Agent2Agent Protocol)** Agent Cards & Task lifecycles vs. MCP |
| 08 | [Browser Automation, Computer Use (CUA) & Multimodal Voice Agents](08-browser-computer-use-and-multimodal-agents.md) | **CDP Accessibility (`a11y`) snapshots (`@e12`)** vs. raw DOM vs. Set-of-Marks · pixel **Computer Use (CUA)** coordinate-scaling math & enterprise RPA replacement · **WebRTC Voice Agents**, `<500 ms` mouth-to-ear latency budgets, Semantic VAD & **barge-in transcript truncation** |
| 09 | [Evals, Distributed Tracing & Continuous Reliability](09-evals-observability-and-continuous-reliability.md) | **Eval-Driven Development (EDD)** & Open/Axial failure taxonomy · outcome-state grading vs. trajectory lock-in · **Calibrated Binary LLM-as-a-Judge** (TPR/TNR bias correction) · **`pass@k` vs. `pass^k` (`τ-bench`)** · **OpenTelemetry `gen_ai.*`** distributed traces & online guardrails |

### Part IV — Security, Forward Deployed Playbook & Master Reference
| # | Chapter | What's inside |
|---|---------|---------------|
| 10 | [Agentic Security, Guardrails & Enterprise Governance](10-security-guardrails-and-enterprise-governance.md) | **Simon Willison's Lethal Trifecta** · Direct & Indirect Prompt Injection · Markdown exfiltration · **MCP Tool Poisoning, Rug Pulls & Confused Deputy OBO** · **CaMeL / Dual-LLM capability isolation** · OPA/middleware gates · `127.0.0.1` Control-vs-Variant security lab |
| 11 | [The FDE Field Playbook, ADRs, Runbooks & Case Studies](11-fde-playbook-and-production-case-studies.md) | **The 30-Day Enterprise FDE Playbook** (Shadow → Walking Skeleton + Golden 50 → Draft Co-Pilot → Graduated Autonomy & Kill Switches) · model cascading & unit economics · **3 Production Case Studies** (Stripe-style one-shot coding minions, Enterprise Text-to-SQL semantic layer, Stateful Support Remediation) · **ADR-001** & **SEV-1 Runaway Agent Runbook** |
| 12 | [Master Cheatsheet, Decision Matrices & Staff Interview Bank](12-cheatsheet-decision-matrix-and-interview-bank.md) | 60-second cockpit card · **7 Master Decision Tables** · **30 Commonly Confused Pairs** · **Numbers Every Agentic Engineer Should Know** · Top 15 Demo-to-Prod Traps · **Curated Canon of Tech Blogs, Papers & Specs** · **15 Staff Interview Q&As + 3 Full System Design Walkthroughs** |

---

## 🔎 Quick Topic Index

### Runtime, Models & Orchestration
[CodeAct](01-llm-inference-and-tool-calling-internals.md) ·
[Compound Error (`p^k`)](00-introduction.md) ·
[Constrained Decoding / CFG / FSM](01-llm-inference-and-tool-calling-internals.md) ·
[Evaluator-Optimizer](02-workflows-vs-agents-and-orchestration-patterns.md) ·
[Extended / Interleaved Thinking](01-llm-inference-and-tool-calling-internals.md) ·
[KV Cache & Prefix Caching](01-llm-inference-and-tool-calling-internals.md) ·
[LangGraph & Pregel Supersteps](02-workflows-vs-agents-and-orchestration-patterns.md) ·
[Model Cascading & Routing](11-fde-playbook-and-production-case-studies.md) ·
[PagedAttention & RadixAttention](01-llm-inference-and-tool-calling-internals.md) ·
[PydanticAI](02-workflows-vs-agents-and-orchestration-patterns.md) ·
[Temporal Durable Replay](02-workflows-vs-agents-and-orchestration-patterns.md) ·
[Workflows vs. Agents](02-workflows-vs-agents-and-orchestration-patterns.md)

### Context, Memory, Protocols & Search
[A2A (Agent2Agent Protocol)](07-multi-agent-systems-and-subagent-topologies.md) ·
[ACL-Trimmed Enterprise Search](05-rag-agentic-search-and-enterprise-knowledge.md) ·
[`AGENTS.md` / `CLAUDE.md`](06-coding-agents-harnesses-and-sandboxes.md) ·
[Agentic Search vs. Vector RAG](05-rag-agentic-search-and-enterprise-knowledge.md) ·
[BM25 + HNSW + RRF](05-rag-agentic-search-and-enterprise-knowledge.md) ·
[Code Mode & Dynamic Tool Search](04-model-context-protocol-mcp-and-connectors.md) ·
[Context Compaction & Checkpoints](03-context-engineering-and-memory-architectures.md) ·
[Contextual Retrieval](05-rag-agentic-search-and-enterprise-knowledge.md) ·
[Cross-Encoder Reranking](05-rag-agentic-search-and-enterprise-knowledge.md) ·
[Episodic / Semantic / Procedural Memory](03-context-engineering-and-memory-architectures.md) ·
[Lost in the Middle / Context Rot](03-context-engineering-and-memory-architectures.md) ·
[MCP (Stdio & Streamable HTTP)](04-model-context-protocol-mcp-and-connectors.md) ·
[MemGPT / Virtual Context Paging](03-context-engineering-and-memory-architectures.md) ·
[Skills (`SKILL.md`)](04-model-context-protocol-mcp-and-connectors.md)

### Harnesses, Sandboxes, Security, Evals & FDE
[Accessibility (`a11y`) Browser Trees](08-browser-computer-use-and-multimodal-agents.md) ·
[ADR & SEV-1 Runbook Templates](11-fde-playbook-and-production-case-studies.md) ·
[Agent-Computer Interface (ACI)](06-coding-agents-harnesses-and-sandboxes.md) ·
[Barge-In & WebRTC Voice Agents](08-browser-computer-use-and-multimodal-agents.md) ·
[CaMeL / Dual-LLM Privilege Separation](10-security-guardrails-and-enterprise-governance.md) ·
[Computer Use (CUA) Coordinate Math](08-browser-computer-use-and-multimodal-agents.md) ·
[Confused Deputy & OBO OAuth](10-security-guardrails-and-enterprise-governance.md) ·
[Eval-Driven Development (EDD)](09-evals-observability-and-continuous-reliability.md) ·
[Firecracker MicroVMs vs. gVisor vs. Docker](06-coding-agents-harnesses-and-sandboxes.md) ·
[Forward Deployed Engineering (30-Day Plan)](11-fde-playbook-and-production-case-studies.md) ·
[Fresh-Context Verification (`rubber-duck`)](07-multi-agent-systems-and-subagent-topologies.md) ·
[Git Worktrees for Parallel Agents](06-coding-agents-harnesses-and-sandboxes.md) ·
[Lethal Trifecta & Prompt Injection](10-security-guardrails-and-enterprise-governance.md) ·
[LLM-as-a-Judge Calibration](09-evals-observability-and-continuous-reliability.md) ·
[MCP Tool Poisoning & Rug Pulls](10-security-guardrails-and-enterprise-governance.md) ·
[OpenTelemetry `gen_ai.*` Tracing](09-evals-observability-and-continuous-reliability.md) ·
[`pass@k` vs. `pass^k` (`τ-bench`)](09-evals-observability-and-continuous-reliability.md) ·
[Shadow Mode & Kill Switches](11-fde-playbook-and-production-case-studies.md)
