# Advanced Agentic Tooling & FDE Playbook — The Deep Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A guide to building AI agents that work outside a demo: how a language model turns text into an action, how to put dependable software around it, and how to test, secure and deliver the result. It starts from zero and goes to the depth expected of a senior engineer.

You need to be able to program. The examples are in Python and explained as they appear. You do **not** need to know what a token, an embedding or an agent is. It is a companion to [`advanced-android`](https://github.com/sachin2dehury/advanced-android/blob/main/README.md).

**Start with [00 · Introduction](00-introduction.md).** Within its first few pages you run a complete agent on your own machine, with no account and no libraries. Chapters 01 to 06 each extend that small agent, which looks after a failed invoice, in one direction: a real model, a workflow, a way to handle large results, remote tools, a searchable manual, and repairing the code that caused the failure. Each version is a separate short program you can run, and you see the messages it exchanges.

> ⚠️ **Security notice:** the security exercises in [06](06-coding-agents-harnesses-and-sandboxes.md) and [10](10-security-guardrails-and-enterprise-governance.md) are for local test environments, made-up accounts, or systems you have written permission to test.

---

## Choose Your Path

**New to this? Read 00 to 12 in order.** Each chapter depends only on earlier ones. There are natural stopping points after [03](03-context-engineering-and-memory-architectures.md), when you can build a useful agent, and after [06](06-coding-agents-harnesses-and-sandboxes.md), when you can connect it to real systems safely. In each chapter, the opening lesson and its code come first; definitions, interview questions and checklists are for later.

If you already build agents:

| Your task | Suggested route |
|---|---|
| A coding agent, CLI or developer platform | 01 → 03 → 04 → 06 → 07 → 09 → 10 |
| Shipping to an enterprise customer | 11 → 02 → 05 → 04 → 09 → 10 |
| A security or architecture review | 10 → 06 → 04 → 05 → 11 |
| A quick decision (workflow or agent? MCP, CLI or skill?) | [12 · Cheatsheet](12-cheatsheet-decision-matrix-and-interview-bank.md) |
| Senior or staff interviews | 01 → 02 → 03 → 05 → 06 → 09 → 10 → 11 → 12 |

---

## How the 13 Chapters Fit Together

```mermaid
flowchart TD
    A["Foundations<br/>00 First agent · 01 How a model works<br/>02 Workflow or agent · 03 Context and memory"]
    A --> B["Connecting and acting<br/>04 Tools and MCP · 05 Search<br/>06 Coding agents and sandboxes"]
    B --> C["Going further<br/>07 Several agents · 08 Browser, desktop, voice"]
    C --> D["Making it dependable<br/>09 Testing and tracing · 10 Security<br/>11 Delivery to customers"]
    D --> E["12 Reference and interview revision"]
```

---

## The 13 Chapters

### Part I — Runtime, Orchestration & Context Foundations
| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | Six ideas you need first · a complete agent in one file and its messages · six forces that shape every tool · reading paths |
| 01 | [LLM Inference, KV Cache & Tool-Calling Internals](01-llm-inference-and-tool-calling-internals.md) | One question followed from tokens through embeddings, attention and sampling to a tool call · what a run costs · prefill and decode · PagedAttention and RadixAttention · prompt caching · constrained JSON · ReAct, tool calls and CodeAct · thinking blocks |
| 02 | [Workflows vs. Autonomous Agents & Orchestration Patterns](02-workflows-vs-agents-and-orchestration-patterns.md) | Who chooses the next step · how errors multiply and what checks buy you · six patterns · LangGraph rounds and `interrupt()` · Temporal replay, both with runnable examples |
| 03 | [Context Engineering, Compaction & Memory Architectures](03-context-engineering-and-memory-architectures.md) | Why crowded contexts fail · ordering for the cache · keeping large results in files · compaction without broken tool calls · episodic, semantic and procedural memory · MemGPT paging |

### Part II — Protocols, Enterprise Grounding & Execution Harnesses
| # | Chapter | What's inside |
|---|---------|---------------|
| 04 | [Model Context Protocol (MCP), Skills & Tool Design](04-model-context-protocol-mcp-and-connectors.md) | A server and client written from scratch, with real messages · MCP `2026-07-28` and how it differs from older versions · stdio, Streamable HTTP and OAuth · tools shaped like tasks · tool search, Code Mode and `SKILL.md` · when to use MCP, a CLI, a skill or plain code |
| 05 | [Agentic RAG, Hybrid Search & Enterprise Grounding](05-rag-agentic-search-and-enterprise-knowledge.md) | Search by meaning, worked by hand · splitting documents · BM25, HNSW and rank fusion · rerankers · multi-step search, CRAG and GraphRAG · permissions inside the search engine |
| 06 | [Coding Agents, CLI Harnesses & Execution Sandboxes](06-coding-agents-harnesses-and-sandboxes.md) | An agent that fixes a real bug · exact edits and quick checks · `AGENTS.md` and Git worktrees · OS restrictions, gVisor, Firecracker and WebAssembly · keeping secrets outside with a proxy |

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

## Versions

Chapters 00 to 06 were checked against primary sources on 27 December 2026. Prices, versions and benchmark scores in them carry a date, because they will change; [the baseline table](00-introduction.md#ecosystem-baseline-for-this-guide) lists what was used.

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
