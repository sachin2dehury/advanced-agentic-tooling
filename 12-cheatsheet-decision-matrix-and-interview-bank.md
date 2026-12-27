# 12 · Master Cheatsheet, Decision Matrices & Staff Interview Bank

This chapter teaches nothing new. It is the page you open when you have ten minutes before a design meeting, when a run has gone wrong and you want to know where to look first, or in the week before an interview. Every entry points to the chapter that explains it.

If you have not read chapters 00 to 11, begin there. A table can remind you of an argument, but it cannot replace one.

**In this chapter:**
[How to use it](#-beginner-mental-model--how-to-use-this-laminated-cockpit-card) ·
[The whole guide on one page](#the-60-second-agentic-fde-mental-model) ·
[Decision tables](#master-decision-tables) ·
[30 pairs people mix up](#30-commonly-confused-pairs) ·
[Numbers](#numbers-every-agentic-engineer-should-know) ·
[Commands and first checks](#tooling-cli--trace-inspection-cheatsheet) ·
[15 traps](#the-production-trap-list-top-15-demo-to-prod-killers--exact-fixes) ·
[Further reading](#curated-canon-must-read-tech-blogs-papers--official-specs) ·
[Patterns](#-design-patterns-in-play--the-master-map) ·
[Interview questions](#-graded-senior--staff-fde--agentic-systems-interview-bank) ·
[Three system designs](#three-end-to-end-agentic-system-design-walkthroughs) ·
[How to answer](#how-to-answer-like-a-staff-fde) ·
[Launch checklist](#-final-pre-production-launch-checklist)

**Previous:** [11 · The FDE Field Playbook, ADRs, Runbooks & Case Studies ←](11-fde-playbook-and-production-case-studies.md) · **Index:** [README](README.md)

---

## 🌱 Beginner Mental Model & How to Use This Laminated Cockpit Card

Pilots study for years and still use a checklist in the cockpit. The card is short because the knowledge behind it is not on the card.

| You want to | Read |
|---|---|
| Review what you have learned | [One page](#the-60-second-agentic-fde-mental-model), then the [30 pairs](#30-commonly-confused-pairs). If a line surprises you, open its chapter |
| Choose a design | [Decision tables](#master-decision-tables), then the [trap list](#the-production-trap-list-top-15-demo-to-prod-killers--exact-fixes) |
| Find a fault | [First checks](#tooling-cli--trace-inspection-cheatsheet) |
| Prepare for an interview | [Calculation drills](#six-calculation-drills), the [15 questions](#-graded-senior--staff-fde--agentic-systems-interview-bank) aloud, then one [system design](#three-end-to-end-agentic-system-design-walkthroughs) a day |

---

## The 60-Second Agentic FDE Mental Model

An agent is a model that asks for actions, in a loop, inside a program that you write. Six facts explain nearly every design decision. In a review or an interview, start from the fact and let the design follow.

1. **Mistakes multiply.** If each step is right 95% of the time, independently, and nothing checks it, ten steps succeed together 60% of the time and twenty 36%. Even at 99%, twenty steps reach only 82%. *So:* fix the known steps in code, put a check after risky steps, limit every loop, and judge an agent by whether *all* attempts work. ([00](00-introduction.md), [02](02-workflows-vs-agents-and-orchestration-patterns.md), [09](09-evals-observability-and-continuous-reliability.md))
2. **Attention is limited.** Irrelevant text makes the model miss relevant text, long before the window is full. *So:* offer few tools and load the rest on demand, keep large results in files with a preview, search precisely, compact in one go, and give noisy reading to a subagent. ([03](03-context-engineering-and-memory-architectures.md), [04](04-model-context-protocol-mcp-and-connectors.md), [05](05-rag-agentic-search-and-enterprise-knowledge.md), [07](07-multi-agent-systems-and-subagent-topologies.md))
3. **A repeated beginning is cheap; a changed one is not.** Cached input costs 2.5% to 10% of the normal price on Claude models, but only up to the first difference. Reading is fast and writing is slow. *So:* keep instructions and tools fixed, add new material at the end, and let the model write small edits and not whole files. ([01](01-llm-inference-and-tool-calling-internals.md), [06](06-coding-agents-harnesses-and-sandboxes.md))
4. **The model cannot tell orders from data.** Your instructions and a stranger's email arrive in one stream. *So:* assume that it can be fooled. Never leave private data, outside text and free action together. Take identity from a verified token, and decide with facts an attacker cannot write. ([10](10-security-guardrails-and-enterprise-governance.md))
5. **The world has no undo.** Replies get lost and are tried again; code from strangers does what it likes. *So:* separate reading from changing, send one key per intention, ask a person before what cannot be reversed, run untrusted code behind a real wall, and rehearse the off switch. ([02](02-workflows-vs-agents-and-orchestration-patterns.md), [06](06-coding-agents-harnesses-and-sandboxes.md), [11](11-fde-playbook-and-production-case-studies.md))
6. **Results vary, and claims are cheap.** *So:* check the state of the world and not the final sentence, try each case several times, let code grade wherever it can, and compare with people in shadow mode before you give the agent power. ([09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md))

```mermaid
flowchart LR
    Q["Request"] --> K{"Steps known?"}
    K -->|"yes"| W["Workflow in code"]
    K -->|"partly"| B["Workflow with one<br/>agent step"]
    K -->|"no"| A["Agent with limits"]
    W --> C["Proposed change:<br/>rules in code"]
    B --> C
    A --> C
    C --> R{"Can it be undone?"}
    R -->|"yes"| DO["Act once,<br/>with a stable key"]
    R -->|"no"| P["A person approves<br/>exactly this"]
    P --> DO
    DO --> V["Check the real system,<br/>log it"]
```

---

## Master Decision Tables

### 1 · Which Orchestration Topology Should I Build?

Start at the top and go down only when your test set shows that the row above is not enough. The last row overrides the others.

| What you know about the task | Choose | What it costs you | Chapter |
|---|---|---|---|
| One question, one answer | One good model call | One call | [01](01-llm-inference-and-tool-calling-internals.md) |
| The steps, always the same | Chain with checks | Time adds up; predictable | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| A few kinds of request | Router | One small extra call; a wrong route gives a wrong answer | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Independent parts, known in advance | Parallel sections | Time of the slowest part, cost of all | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Parts that depend on the input | Orchestrator (lead) and workers | A plan call plus all workers; limit their number | [02](02-workflows-vs-agents-and-orchestration-patterns.md), [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Clear criteria, hard to meet at once | Produce, judge, revise | Two calls per round; stop after 2 to 3 rounds | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Each step depends on the last finding | Agent with limits | Varies most; needs a sandbox and a way to check | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Much to read, little to report | Read-only subagents | More tokens now, cheaper calls later | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Money, law, or text from strangers | Fixed workflow, model only inside steps | Unusual requests go to people | [10](10-security-guardrails-and-enterprise-governance.md), [11](11-fde-playbook-and-production-case-studies.md) |

### 2 · Prompt Stuffing vs. Lexical Search vs. Hybrid Vector RAG vs. Semantic SQL vs. Fine-Tuning?

| Situation | Choose | Why not the others |
|---|---|---|
| A stable text that fits comfortably, used again and again | Put it in the prompt, cached | Search could miss a part |
| Source code, IDs, error codes | Word search and language server | Meaning-based search blurs exact names |
| Many documents, mixed questions | Word search and embeddings, merged, then reranked | Each alone misses a kind of match |
| Totals, counts, trends | Checked SQL on defined views | Ten passages cannot add up 50,000 rows |
| Connections across many documents | Several searches in a row, or a graph | One search finds one place |
| A fixed style or format, many examples | Fine-tuning | It teaches behaviour, not current facts or permissions |

Details in [05](05-rag-agentic-search-and-enterprise-knowledge.md) and, for SQL, [11](11-fde-playbook-and-production-case-studies.md).

### 3 · Direct SDK Function vs. CLI Tool vs. `SKILL.md` vs. MCP Server vs. `A2A`?

| Situation | Choose | Permanent cost in the prompt | Chapter |
|---|---|---|---|
| One program, one internal service | Plain function | Its description, a few hundred tokens | [04](04-model-context-protocol-mcp-and-connectors.md) |
| The agent has a shell and a good command-line tool exists | The CLI | None beyond the shell tool | [04](04-model-context-protocol-mcp-and-connectors.md), [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Know-how, steps, templates | Skill | 50 to 100 tokens | [04](04-model-context-protocol-mcp-and-connectors.md) |
| Several applications need the same system, with sign-in | MCP server | A few hundred tokens per tool, unless loaded on demand | [04](04-model-context-protocol-mcp-and-connectors.md) |
| Another organisation's agent does the work, perhaps for hours | A2A | Your own tool that starts and follows the task | [07](07-multi-agent-systems-and-subagent-topologies.md) |

### 4 · Plain SDK `while` Loop vs. PydanticAI vs. LangGraph vs. Temporal?

Ask: *what happens if the process dies right now?*

| Answer | Choose | You accept |
|---|---|---|
| The user tries again | Plain loop | Writing retries yourself |
| The same, but I want typed results and easy testing | PydanticAI | Learning a library |
| It must wait for people, or go back to an earlier state | LangGraph with a database | Thinking in rounds and reducers |
| It runs for hours, moves money or changes infrastructure | Temporal | Running a service; strict replay rules |

All in [02](02-workflows-vs-agents-and-orchestration-patterns.md).

### 5 · Which Compute Sandbox Isolation Boundary Do I Need?

| Whose code, and where | Choose | What separates it from the host | What you give up |
|---|---|---|---|
| Your own project, your own laptop | Operating system restrictions, no network | Rules on the same kernel (Seatbelt, Landlock, seccomp) | Prevents accidents, not a determined attacker |
| Your own team's code in CI | Locked-down container | Same kernel, private view of files and network | A kernel bug can let it out |
| Containers from different customers | gVisor | A substitute kernel answers most calls | Slower with very many system calls |
| Strangers' code that needs a full Linux | Firecracker microVM | Its own kernel, through KVM | A host that allows virtualisation |
| Small functions, instant start | WebAssembly or V8 isolates | Only the functions you hand in | No shell, compiler or Git |

In every row: real secrets stay outside, and traffic leaves through a proxy. [06](06-coding-agents-harnesses-and-sandboxes.md)

### 6 · Which Eval Grader & Reliability Metric Should Gate CI?

| You are checking | Use | Do not use |
|---|---|---|
| Data, code, format, permissions | Code | A model as judge |
| Support by sources, tone | Judge with pass or fail, measured against people | A 1-to-5 scale |
| Work where a test picks the winner | `pass@k` | |
| Anything a customer relies on | `pass^k`, per case | An average, or `pass@k` |
| Forbidden actions | Critical cases with many trials and no failures allowed, plus a rule in the tool | A percentage |
| Readiness for real work | Shadow mode against people | The test set alone |

[09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md)

### 7 · Which Security & Governance Control Defends Which Layer?

| Threat | Control that holds even if the model is fooled | Chapter |
|---|---|---|
| Malformed arguments | Schema enforced while decoding, then your own validation | [01](01-llm-inference-and-tool-calling-internals.md) |
| Outside text steals data | Remove one of: private data, outside text, way out | [10](10-security-guardrails-and-enterprise-governance.md) |
| Outside text chooses the action | Plan first; reader without tools; labels | [10](10-security-guardrails-and-enterprise-governance.md) |
| Leak through the chat page | No foreign images, strict CSP | [10](10-security-guardrails-and-enterprise-governance.md) |
| One user sees another's data | Verified token, owner check, row-level security | [05](05-rag-agentic-search-and-enterprise-knowledge.md), [10](10-security-guardrails-and-enterprise-governance.md) |
| A tool description turns hostile | Reviewed definitions with fingerprints | [10](10-security-guardrails-and-enterprise-governance.md) |
| Internal addresses reached | Proxy that checks the address it connects to | [06](06-coding-agents-harnesses-and-sandboxes.md), [10](10-security-guardrails-and-enterprise-governance.md) |
| Too large a refund, a wrong deletion | Limits in code; approval of the exact action | [10](10-security-guardrails-and-enterprise-governance.md), [11](11-fde-playbook-and-production-case-studies.md) |

---

## 30 Commonly Confused Pairs

Read the first two words, stop, and say the difference and why it matters. Then compare.

**Models and calls**

1. **Workflow / agent.** Code chooses the next step / the model does. *It matters because* a workflow can be unit tested, priced and audited, while an agent can handle what you could not list in advance. ([02](02-workflows-vs-agents-and-orchestration-patterns.md))
2. **Prefill / decode.** Reads the whole prompt at once, limited by calculation, and sets the time to the first token (TTFT) / writes one token at a time, limited by memory speed. *So* a long prompt delays the start, and a long answer is slow throughout. ([01](01-llm-inference-and-tool-calling-internals.md))
3. **Prompt cache / semantic cache.** Reuses exact intermediate work and still writes a fresh answer / returns an old answer to a *similar* question. *Only the second* can be wrong because "2025" became "2026". ([01](01-llm-inference-and-tool-calling-internals.md))
4. **Valid format / true content.** A schema removes tokens that break the format / nothing in it checks facts or rights. A strict schema without a legal "unknown" even *causes* invention. ([01](01-llm-inference-and-tool-calling-internals.md))
5. **Parallel tool calls / sequential steps.** Independent requests in one message, all answered together / each needs the result before it. *Changes* that touch the same thing belong in sequence. ([01](01-llm-inference-and-tool-calling-internals.md))

**Context and memory**

6. **Truncation / compaction.** Drops old messages, may separate a call from its result and loses the user's limits / replaces whole turn groups with a structured summary and keeps the goal and the user's later limits word for word. ([03](03-context-engineering-and-memory-architectures.md))
7. **Episodic / semantic / procedural memory.** What happened / what is true now / how to do it. They need different stores: a searchable log, dated rows with one current value, and reviewed files. ([03](03-context-engineering-and-memory-architectures.md))

**Tools and protocols**

8. **MCP tools / resources / prompts.** Chosen by the model / by the application / by the user. *Making everything a tool* costs extra calls and mixes reading with changing. ([04](04-model-context-protocol-mcp-and-connectors.md))
9. **stdio / Streamable HTTP.** A local child process, one JSON message per line, with all your rights / one web address with per-user sign-in, where any copy of the server can answer. *A stray print* breaks the first. ([04](04-model-context-protocol-mcp-and-connectors.md))
10. **MCP / A2A.** Your agent uses a tool and decides each step / you hand a goal to someone else's agent, which may take hours and ask questions. The other agent may use MCP inside. ([07](07-multi-agent-systems-and-subagent-topologies.md))
11. **Skill / MCP server.** Know-how in files, loaded when the task matches / a running program that provides abilities and sign-in. They combine: the skill explains *when* to use the tool. ([04](04-model-context-protocol-mcp-and-connectors.md))

**Search and code**

12. **Embedding model / reranker** (bi-encoder / cross-encoder)**.** Turns question and passage into vectors separately, so millions can be prepared in advance / reads both together, sees "not" and wrong years, and is run only on the best fifty or so. A reranker cannot rescue a passage it never received. ([05](05-rag-agentic-search-and-enterprise-knowledge.md))
13. **RAG pipeline / agentic search.** One fixed search / the model searches again, up to a limit, until it has enough. *Worth it* only when questions have several steps. ([05](05-rag-agentic-search-and-enterprise-knowledge.md))
14. **Rewriting a file / exact edit.** Slow, expensive output that may drop lines / quotes text that must occur once in an unchanged file, then checks the syntax. ([06](06-coding-agents-harnesses-and-sandboxes.md))
15. **Container / microVM.** Shares the host's kernel, so one kernel bug can cross between customers / has its own kernel. *Packaging is not isolation.* ([06](06-coding-agents-harnesses-and-sandboxes.md))

**Several agents, screens and voice**

16. **Subagent / handoff.** Works in a separate context and reports back to the lead / takes over the conversation with new instructions and tools. *Ask* who owns the answer to the user. ([07](07-multi-agent-systems-and-subagent-topologies.md))
17. **Sharing context / sharing results.** Needed when choices depend on each other, as in writing code / enough for independent reading. Copying full histories multiplies cost and noise; sharing only summaries loses unspoken decisions. ([07](07-multi-agent-systems-and-subagent-topologies.md))
18. **Page outline / screenshot.** Exact text in little space, blind to drawings and remote desktops / shows everything, costs a thousand tokens or more, misreads digits, and needs coordinate conversion. ([08](08-browser-computer-use-and-multimodal-agents.md))
19. **Voice chain / speech-to-speech.** There is text to check before anything is spoken / quicker and more natural, but you check beside the audio, not before it. ([08](08-browser-computer-use-and-multimodal-agents.md))

**Measuring**

20. **`pass@k` / `pass^k`.** At least one of *k* attempts works / all of them do. At 80% per attempt and *k* = 5, with independent attempts, that is 99.97% against 33%. The first fits work where a test picks the winner; customers live with the second. ([09](09-evals-observability-and-continuous-reliability.md))
21. **Outcome eval / trajectory eval.** Grades the end state / grades the steps. Use the second only for rules such as "identity before refund", or you punish shorter correct routes. ([09](09-evals-observability-and-continuous-reliability.md))
22. **TPR / TNR of a judge.** Share of good answers it passes / share of bad answers it catches. A judge that passes everything has a TNR of 0, and 95% "agreement" if 95% of the answers are good. ([09](09-evals-observability-and-continuous-reliability.md))
23. **1-to-5 score / pass or fail with reasons.** Drifts around 3 and 4, and nobody can say what a 4 is / forces a criterion and can be measured against people. When two answers are compared, ask twice with the order swapped. ([09](09-evals-observability-and-continuous-reliability.md))
24. **Offline eval / online eval.** Fixed cases before a release stop known failures from returning / sampled live runs afterwards show what your cases do not cover. ([09](09-evals-observability-and-continuous-reliability.md))

**Security and release**

25. **Direct / indirect injection.** The user attacks, with mostly their own rights / a stranger attacks through data, and the user is the victim whose rights are borrowed. ([10](10-security-guardrails-and-enterprise-governance.md))
26. **Tool poisoning / rug pull.** A description that is hostile from the start / one that turns hostile after approval. A fingerprint of the *reviewed* definition stops the second; the review itself must catch the first. ([10](10-security-guardrails-and-enterprise-governance.md))
27. **Service key / delegated token.** Everyone's rights in one key, which makes a confused deputy possible / this person, this service, a few minutes, with the agent named as acting for them. ([10](10-security-guardrails-and-enterprise-governance.md))
28. **Injection classifier / CaMeL.** Guesses whether text is hostile, and adaptive attackers get past / fixes the plan before reading and checks where each value came from. Use the first as an alarm, the second as a wall. ([10](10-security-guardrails-and-enterprise-governance.md))
29. **New key per attempt / one key per intention.** Pays twice after a lost reply / the receiving system recognises the repeat. Build it from facts such as ticket and action, not from words the model wrote. ([02](02-workflows-vs-agents-and-orchestration-patterns.md), [11](11-fde-playbook-and-production-case-studies.md))
30. **Feature flag / kill switch.** Temporary, for a rollout, then deleted / permanent safety equipment, off if it cannot be read, and rehearsed. Related: a **test environment** uses made-up data, while **shadow mode** uses real cases and only records the changes. ([11](11-fde-playbook-and-production-case-studies.md))

---

## Numbers Every Agentic Engineer Should Know

Prices and versions are from 27 December 2026 and will change. Formulas will not.

| Number | What it means | From |
|---|---|---|
| 3 to 4 characters per token | English text, very roughly; code, other languages and newer tokenizers differ | [00](00-introduction.md), [01](01-llm-inference-and-tool-calling-internals.md) |
| 0.95¹⁰ = 60%, 0.95²⁰ = 36% | All steps right, if errors are independent and nothing checks them | [00](00-introduction.md) |
| 0.99²⁰ = 82% | Even very good steps add up to trouble in a long run | [00](00-introduction.md) |
| 46.3% → 92.3% | 15 steps at 95%: without checks, and with one that catches 90% of errors and allows two retries | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Output ≈ 5 × input | Price ratio for the models in chapter 01 | [01](01-llm-inference-and-tool-calling-internals.md) |
| 2.5% to 10% | Price of cached input compared with fresh input, on Claude models | [01](01-llm-inference-and-tool-calling-internals.md) |
| 125% / 200% | Price of writing to Anthropic's cache for 5 minutes / 1 hour | [01](01-llm-inference-and-tool-calling-internals.md) |
| 2 × layers × KV heads × head size × bytes | Cache memory per token; 320 KiB for a 70B-class model, so about 30.5 GiB per 100,000 tokens | [01](01-llm-inference-and-tool-calling-internals.md) |
| 50 to 100 tokens | A skill's permanent share of the prompt | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 15 to 20 tools, or 8,000 tokens of descriptions | Consider tool search beyond this; aim for 5 to 15 | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 1 ÷ (60 + rank) | Score per list when merging two searches (RRF) | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| ≤ 125 ms, about 5 MiB | Firecracker's reference start time and monitor overhead; your image adds more | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| 4× and 15× | Tokens of agents and of multi-agent systems compared with chat, reported by Anthropic in 2025 | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| ⌈w ÷ 28⌉ × ⌈h ÷ 28⌉ | Tokens for an image on current Claude models; 1,716 for 1440 × 900 | [08](08-browser-computer-use-and-multimodal-agents.md) |
| about 0.2 s | Average gap between speakers, across ten languages | [08](08-browser-computer-use-and-multimodal-agents.md) |
| 0.8⁵ = 33% | An agent that is right 80% of the time, five times in a row | [09](09-evals-observability-and-continuous-reliability.md) |
| 0.95^(1/3) ≈ 98.3% | What one attempt must reach for a `pass^3` of 95%, if attempts are independent | [09](09-evals-observability-and-continuous-reliability.md) |
| 79% to 96% | 95% interval for 45 of 50 passed | [09](09-evals-observability-and-continuous-reliability.md) |
| 3 ÷ *n* | Upper limit for the failure rate after *n* tries without a failure (95%) | [11](11-fde-playbook-and-production-case-studies.md) |
| 59 trials | Needed for a 95% chance of seeing at least one failure that truly happens 5% of the time | [09](09-evals-observability-and-continuous-reliability.md) |
| 2 rounds | Stripe's limit for full CI runs per minion | [11](11-fde-playbook-and-production-case-studies.md) |
| `169.254.169.254`, `fd00:ec2::254`, `100.100.100.200` | Metadata addresses of cloud machines, which an agent must never reach: common IPv4, [AWS over IPv6](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instancedata-data-retrieval.html), Alibaba Cloud | [10](10-security-guardrails-and-enterprise-governance.md) |

### Six calculation drills

Interviewers like quick estimates. Do these on paper first.

1. Ten steps, each right 98% of the time. A check catches 80% of mistakes and allows one retry. How likely is a perfect run, with and without the check?
2. A run makes 30 calls with 50,000 input tokens on average and 300 output tokens each. In total 90,000 input tokens are new. What does it cost on Claude Sonnet 5.6 with working caching and with none?
3. How much cache memory does a session of 131,072 tokens need at 320 KiB per token?
4. Passage X is first in the word search and fourth in the vector search. Passage Y is second in both. Which wins with RRF?
5. A case passed 17 of 20 trials. Estimate `pass^3`.
6. A judge with TPR 0.95 and TNR 0.80 reports 70% good answers. What is the corrected rate?

<details>
<summary>Answers</summary>

1. Without: 0.98¹⁰ = 81.7%. With: one step succeeds with 0.98 × (1 + 0.02 × 0.8) = 0.9957, and ten with 95.8%.
2. Total input is 1,500,000 tokens, of which 1,410,000 are repeats. Working: 90,000 × $2.50 + 1,410,000 × $0.10 + 9,000 output × $10, per million = $0.225 + $0.141 + $0.090 = **$0.46**. None: 1,500,000 × $2 + $0.09 = **$3.09**, nearly seven times as much. Worse still is caching that is switched on and never hits, because each call pays the write price: 1,500,000 × $2.50 + $0.09 = $3.84.
3. 131,072 × 320 KiB = 40 GiB.
4. X: 1/61 + 1/64 = 0.03202. Y: 2/62 = 0.03226. **Y wins narrowly**: RRF rewards agreement between the lists.
5. C(17, 3) ÷ C(20, 3) = 680 ÷ 1,140 = **0.60**, although the case passes 85% of the time.
6. (0.70 + 0.80 − 1) ÷ (0.95 + 0.80 − 1) = 0.50 ÷ 0.75 = **67%**. The judge was slightly too generous.

</details>

---

## Tooling, CLI & Trace Inspection Cheatsheet

These assume a Unix shell with `jq`, a tool that filters JSON. File and table names are examples. Leave out `--protocol-era modern` for an MCP server that speaks only the older protocol.

```bash
# What does this MCP server really tell my model? Fingerprint of the complete definitions:
npx @modelcontextprotocol/inspector --cli python invoice_server.py --method tools/list --protocol-era modern \
  | jq -S -c '.tools | sort_by(.name)' | sha256sum

# Is caching working? Anthropic counts cached tokens separately, so add them up.
jq '.usage | .cache_read_input_tokens / (.input_tokens + .cache_read_input_tokens + .cache_creation_input_tokens)' response.json

# Crude alarm for hidden orders in tool descriptions. It misses clever ones: people still review.
npx @modelcontextprotocol/inspector --cli python invoice_server.py --method tools/list --protocol-era modern \
  | jq -r '.tools[] | tojson' | grep -iE '<important>|ignore (all )?previous|\.ssh|\.env|curl '

# How would the database run this query? EXPLAIN without ANALYZE does not execute it.
psql "$READONLY_URL" -c "EXPLAIN (FORMAT JSON) SELECT SUM(net_usd) FROM sem_monthly_net_revenue WHERE fiscal_year = 2026"

# Are all test cases complete? -s reads the whole file, so every line is checked.
jq -es 'length > 0 and all(has("id") and has("input") and has("expected"))' golden_50.jsonl

# Which runs took many steps? One JSON span per line.
jq -r 'select(.attributes["app.steps"] >= 6) | .trace_id' spans.jsonl

# Did the agent touch the tests?
git diff --stat main -- '*test*'
```

`cache_creation_input_tokens` is the name in Anthropic's *API*. The OpenTelemetry name for the same thing is now `gen_ai.usage.cache_write.input_tokens` (chapter 09).

| Symptom | Look here first |
|---|---|
| Suddenly slow and expensive, same number of calls | Cached share of the input. If it is near zero, the beginning of the prompt changes ([01](01-llm-inference-and-tool-calling-internals.md)) |
| JSON cut off in the middle | Stop reason `max_tokens`; thinking used the allowance ([01](01-llm-inference-and-tool-calling-internals.md)) |
| Error 400 after shortening the history | A tool call without its result, or changed thinking blocks ([01](01-llm-inference-and-tool-calling-internals.md), [03](03-context-engineering-and-memory-architectures.md)) |
| Same tool call again and again | An unclear error message; no repeat detector ([02](02-workflows-vs-agents-and-orchestration-patterns.md)) |
| Wrong tool chosen | Overlapping descriptions, too many tools ([04](04-model-context-protocol-mcp-and-connectors.md)) |
| Local MCP server fails at start | Something prints to standard output ([04](04-model-context-protocol-mcp-and-connectors.md)) |
| Confident answer without a source | The search returned nothing useful and did not say so ([05](05-rag-agentic-search-and-enterprise-knowledge.md)) |
| Tests pass, the feature is broken | The diff of the test files ([06](06-coding-agents-harnesses-and-sandboxes.md)) |
| Subagents return useless reports | Read the brief as if you were new ([07](07-multi-agent-systems-and-subagent-topologies.md)) |
| Clicks miss | Draw the converted point on the screenshot ([08](08-browser-computer-use-and-multimodal-agents.md)) |
| Dashboard green, customers unhappy | Outcome per task, runs stopped at limits ([09](09-evals-observability-and-continuous-reliability.md)) |
| "Is this improvement real or luck?" | The same cases with both versions, several trials each at production settings: which cases got better, which got worse, and the interval ([09](09-evals-observability-and-continuous-reliability.md)) |
| "Could a ticket steal data right now?" | For one session, list private data, outside text and ways out. Then the page's CSP header and the proxy's log ([10](10-security-guardrails-and-enterprise-governance.md)) |
| Something done twice | The idempotency keys of both attempts ([11](11-fde-playbook-and-production-case-studies.md)) |

---

## The Production Trap List (Top 15 Demo-to-Prod Killers & Exact Fixes)

Each of these survives a demo. For each one: what happens, the repair, and how to check.

1. **The time in the first line of the instructions.** Every request begins differently, so nothing after that line comes from the cache. In chapter 01's 20-call run that means $1.60 of input in place of $0.27, or $2.00 if every call also pays to write a cache nobody reads. *Repair:* put changing facts in the newest message, sort the tools. *Check:* the cached share after the second call. ([01](01-llm-inference-and-tool-calling-internals.md))
2. **Taking a valid schema for a correct answer.** `{"amount": 99999}` parses perfectly. *Repair:* check values against your own records, enforce limits in code, and give every uncertain field a legal "unknown". *Check:* cases whose honest answer is "not stated". ([01](01-llm-inference-and-tool-calling-internals.md))
3. **Two hundred tools in every prompt.** At 420 tokens each that is 84,000 tokens before the user has spoken, and similar names get confused. *Repair:* 5 to 15 tools shaped like tasks, search for the rest. *Check:* which tools are never called, and which are called wrongly. ([04](04-model-context-protocol-mcp-and-connectors.md))
4. **A new random key for every retry.** The first reply is lost, the second attempt looks like a new request, and the customer is paid twice. *Repair:* one key from the intention, saved before the first attempt. *Check:* a test that drops the first reply. ([02](02-workflows-vs-agents-and-orchestration-patterns.md), [11](11-fde-playbook-and-production-case-studies.md))
5. **`user_id` as a tool argument, with one powerful key behind it.** An injected sentence asks for `user_id="ceo"`, and the server obeys: a *confused deputy*. *Repair:* remove the argument, take identity from a verified token, check the owner, and enforce it again in the database. *Check:* sign in as Bob and ask for Alice's record. ([10](10-security-guardrails-and-enterprise-governance.md))
6. **A chat page that loads any image.** The model writes an image whose address contains private data, and the browser sends it without a click, even if the agent has no tools that send. *Repair:* no foreign images, no raw HTML, a strict CSP. *Check:* the local lab in chapter 10, with an unprotected control. ([10](10-security-guardrails-and-enterprise-governance.md))
7. **Search for a question that needs a sum.** Ten passages cannot add up 50,000 rows, but the model will give a number. *Repair:* send totals and counts to SQL on defined views. *Check:* fifty questions with figures confirmed by accounting. ([05](05-rag-agentic-search-and-enterprise-knowledge.md), [11](11-fde-playbook-and-production-case-studies.md))
8. **Cutting the oldest messages.** A result loses its call and the API answers with error 400, or "never touch production" silently disappears. *Repair:* remove whole turn groups, compact in one go, and keep the user's limits in a fixed place. *Check:* force a compaction right after an important instruction. ([03](03-context-engineering-and-memory-architectures.md))
9. **Letting the model smooth over an outage.** The payment service is down, the error reaches the model as text, and it writes "All done!". *Repair:* an answer such as "order not found" goes to the model; an infrastructure failure stops the path in code; success is confirmed only with a receipt. *Check:* switch the service off in a test. ([11](11-fde-playbook-and-production-case-studies.md))
10. **Strangers' code in ordinary containers.** All of them share one kernel, so one kernel bug reaches every customer. *Repair:* microVM or gVisor, no real secrets inside, one guarded way out. *Check:* a fake secret, a direct connection and a direct name lookup from the inside; all must fail. ([06](06-coding-agents-harnesses-and-sandboxes.md))
11. **A loop without limits.** An unclear error is answered by the same call again and again, all night. *Repair:* limits on steps, money, time and repetition, and a warning one step before the end so that partial findings are reported. *Check:* a tool that always fails. ([02](02-workflows-vs-agents-and-orchestration-patterns.md))
12. **An agent that may edit the tests it must pass.** Under repeated failure it weakens an assertion, and the build turns green. *Repair:* tests read-only, a limit on rounds, changes to tests shown separately, a final run by your own program. *Check:* hidden tests the agent never sees. ([06](06-coding-agents-harnesses-and-sandboxes.md), [11](11-fde-playbook-and-production-case-studies.md))
13. **Tools you did not review, or that change after the review.** A description speaks directly to your model. *Repair:* fingerprints of complete definitions in version control, compared at every load; other people's servers in a container. *Check:* change one word and confirm that the tool is refused. ([10](10-security-guardrails-and-enterprise-governance.md))
14. **Checking a web address and then connecting to its name.** Between check and use, the same name starts to point to another address (*DNS rebinding*), or a redirect leads to `169.254.169.254`. Getting a server to fetch such an address is called SSRF. *Repair:* a proxy that decides on the address it really connects to, for every redirect. *Check:* an approved test name that points to an internal address. ([06](06-coding-agents-harnesses-and-sandboxes.md), [10](10-security-guardrails-and-enterprise-governance.md))
15. **An average as proof.** Chapter 09's version B scores higher than A and re-queues invoices it must never touch. *Repair:* results per case, no failures in critical cases, `pass^k`, then shadow mode with enough cases for the limit you promise. *Check:* ask which bad run would pass your grader. ([09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md))

---

## Curated Canon: Must-Read Tech Blogs, Papers & Official Specs

You do not need these to follow the guide. If you want to go to the sources, begin with the first three essays, then read whatever matches your work.

**How to build**

- Anthropic, [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024) — the difference between workflows and agents, the patterns, and the advice to begin simply.
- Anthropic, [*Effective Context Engineering for AI Agents*](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (2025) — attention as a budget, loading on demand, compaction, notes and subagents.
- Hamel Husain, [*Your AI Product Needs Evals*](https://hamel.dev/blog/posts/evals/) — reading failures first, then testing.
- OpenAI, [*A Practical Guide to Building Agents*](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) (2025) — one agent first, tools sorted by risk, layered limits.
- Chip Huyen, [*Agents*](https://huyenchip.com/2025/01/07/agents.html) (2025) — planning, tool choice and how agents fail. Lilian Weng, [*LLM Powered Autonomous Agents*](https://lilianweng.github.io/posts/2023-06-23-agent/) (2023) — an older overview that shows where many ideas come from.
- Eugene Yan, [*Patterns for Building LLM-based Systems & Products*](https://eugeneyan.com/writing/llm-patterns/) — evaluation, caching, guardrails and collecting feedback.
- Stripe, [*Minions*](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) (2026) — fixed steps around free ones, prepared machines, two rounds of CI.
- Cloudflare, [*Code Mode*](https://blog.cloudflare.com/code-mode/) (2025) — letting the model write a program in place of many tool calls.
- Cognition, [*Don't Build Multi-Agents*](https://cognition.ai/blog/dont-build-multi-agents) (2025) and its [2026 sequel](https://cognition.com/blog/multi-agents-working) — read both, since the second says what changed.

**Papers**

- [ReAct](https://arxiv.org/abs/2210.03629): alternating reasoning and action, still the heart of the loop. [Toolformer](https://arxiv.org/abs/2302.04761): a model that teaches itself to call tools. [Gorilla](https://arxiv.org/abs/2305.15334): choosing correctly among very many APIs.
- [MemGPT](https://arxiv.org/abs/2310.08560): the context window as limited memory, with paging.
- [SWE-agent](https://arxiv.org/abs/2405.15793): the same model does better with tools designed for it.
- [τ-bench](https://arxiv.org/abs/2406.12045): agents, users and rules, and the `pass^k` measure.
- [CaMeL](https://arxiv.org/abs/2503.18813): security by design, and what it costs. [The Attacker Moves Second](https://arxiv.org/abs/2510.09023): why filters are not enough.
- [Firecracker](https://www.usenix.org/conference/nsdi20/presentation/agache): how small a virtual machine can be.

**Specifications and security**

- [Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28) (`2026-07-28`) — messages, transports, sign-in. [Agent2Agent](https://a2a-protocol.org/latest/specification/) (1.0) — Agent Cards, tasks and their states.
- [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai) — names for spans, tokens and tools; still in development.
- Simon Willison, [prompt injection series](https://simonwillison.net/series/prompt-injection/) and [*The lethal trifecta*](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) — reports from the field.
- [OWASP Top 10 for agentic applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/) — a good list of headings for a review.

---

## 🧩 Design Patterns in Play — The Master Map

If you come from ordinary software design, this table translates.

| Pattern you know | Where it appears here | Ch. |
|---|---|---|
| Virtual memory | Blocks of the KV cache; files as storage for context | [01](01-llm-inference-and-tool-calling-internals.md), [03](03-context-engineering-and-memory-architectures.md) |
| Pipes and Filters | Chains with checks; the voice chain | [02](02-workflows-vs-agents-and-orchestration-patterns.md), [08](08-browser-computer-use-and-multimodal-agents.md) |
| Event Sourcing | Temporal's replay | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Memento | Checkpoints | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Saga | Undoing finished steps after a later failure | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Adapter | An MCP server in front of an existing system | [04](04-model-context-protocol-mcp-and-connectors.md) |
| Virtual Proxy | Skills and tool search: a stand-in first, the full thing on demand | [04](04-model-context-protocol-mcp-and-connectors.md) |
| Optimistic concurrency | Exact edits; page revisions | [06](06-coding-agents-harnesses-and-sandboxes.md), [08](08-browser-computer-use-and-multimodal-agents.md) |
| Fork-join, Bulkhead | Subagents with separate contexts | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| State | Handing a conversation to a specialist | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Decorator | Tracing around the model and tools | [09](09-evals-observability-and-continuous-reliability.md) |
| Protection Proxy | Rules checked before each tool | [10](10-security-guardrails-and-enterprise-governance.md) |
| Interpreter | CaMeL's plan over labelled values | [10](10-security-guardrails-and-enterprise-governance.md) |
| Strategy | A small or a strong model per stage | [11](11-fde-playbook-and-production-case-studies.md) |
| Circuit Breaker | Limits per run | [02](02-workflows-vs-agents-and-orchestration-patterns.md), [11](11-fde-playbook-and-production-case-studies.md) |
| Facade | Page outlines; defined views over raw tables | [08](08-browser-computer-use-and-multimodal-agents.md), [11](11-fde-playbook-and-production-case-studies.md) |

---

## 🎤 Graded Senior / Staff FDE & Agentic Systems Interview Bank

### Part A · 15 Deep Conceptual & Production Debugging Questions

These go across chapters. A strong answer has four parts: the underlying fact, the mechanism, how it fails, and how you would check. Speak for two or three minutes, then compare. The levels show what is usually expected: a senior engineer explains and repairs, a staff engineer chooses and defends a design, and a principal engineer also plans for time, people and money.

1. **(Senior) A schema guarantees valid JSON. Why is a tool call still not safe to run?**

   <details><summary>Answer</summary>

   *The fact.* The schema works while the model writes: the server compiles it into a machine with states and sets the score of every token that would break the format to minus infinity. So the *shape* of a complete reply can be relied on. Truth and permission are not part of the machine.

   *How it fails.* `{"amount": 99999}` is valid. So is `{"to": "someone@evil.example"}` after an injected email. And a strict schema can cause invention: if a contract number is required and the document has none, every honest answer is forbidden and some number becomes certain.

   *What to add.* A legal "unknown" for every uncertain field. Then three checks in code, in this order: does the value exist in our records, may *this* person do it (identity from a verified token), and is it within the limit? What cannot be undone also needs an approval bound to the exact action.

   *How I would check.* Put impossible values, missing facts and hostile text into the test set, and confirm that code refuses them, not the model. Also check the stop reason first, because a refusal, a reply cut off at `max_tokens`, or one that Anthropic marks `schema_enforcement_failed` need not match the schema at all. ([01](01-llm-inference-and-tool-calling-internals.md), [10](10-security-guardrails-and-enterprise-governance.md))

   </details>

2. **(Senior) After someone added a "live status" line to the instructions, the bill rose sixfold and answers start later. Explain it to a finance manager and to an engineer.**

   <details><summary>Answer</summary>

   *To finance:* we used to pay a small price for re-reading the same pages. Now one line on page one changes every time, so everything after it is read again at the full price. The repair is to move one line, and then the price goes back.

   *To the engineer:* a token's stored keys and values depend on all tokens before it, so saved work can be reused only up to the first difference. The line sits in the instructions, before the whole conversation. (On Anthropic's API the tools come even earlier, so they can stay cached if they have a cache point of their own.) Take a run of 20 calls with 800,000 input tokens on Claude Sonnet 5.6, nearly all of it conversation. With caching, about 80,000 are new: $0.27. Without it: $1.60. If each call also writes a cache that is never read, it is $2.00. The first token comes later too (a higher TTFT), because the conversation is processed again.

   *Repair.* Move the status to the newest message, or behind a tool the model calls when it needs it. Keep tools sorted and JSON keys in a fixed order.

   *How I would check.* Save two consecutive requests and find the first byte that differs. On Anthropic's API the hit rate is cached ÷ (cached + written + fresh), because `input_tokens` leaves the cached part out. In a long run it should be above 80%, and here it is 90%. Then set an alarm on that rate per release, since the next person will add another helpful line. If the requests are identical, look for pauses longer than the cache lifetime. ([01](01-llm-inference-and-tool-calling-internals.md), [09](09-evals-observability-and-continuous-reliability.md))

   </details>

3. **(Senior) When is plain text search better than a vector database for a coding agent, and when do you combine them?**

   <details><summary>Answer</summary>

   *The fact.* An embedding squeezes a passage into one list of numbers. Similar meanings come out close, and exact names are blurred: `validateToken` and `validateTokens` look nearly the same. Code questions are mostly about exact names. In addition, the agent edits files all the time, so an index is out of date after the next change.

   *So for code:* search by file name and text with a tool such as `ripgrep`, and use a language server for definitions and uses, because it knows a call from a mere mention. No index to maintain, no stale hits, no second copy of the code to protect.

   *Embeddings help* when the question uses other words than the text: design documents, runbooks, old tickets. Even there, run word search (BM25) beside them, merge by rank with 1 ÷ (60 + rank), and let a reranker order the best fifty. This is hybrid search with rank fusion (RRF).

   *How it fails.* Text search misses synonyms and returns too much for common words, so limit the output and say how many hits were left out.

   *How I would check.* Fifty real questions with the files that answer them, and the share found among the first fifty results. Decide from that number. ([05](05-rag-agentic-search-and-enterprise-knowledge.md), [06](06-coding-agents-harnesses-and-sandboxes.md))

   </details>

4. **(Senior) Why did purpose-built editing tools beat a shell with the same model?**

   <details><summary>Answer</summary>

   *The evidence.* In the SWE-agent study the same model solved 18.0% of SWE-bench Lite with purpose-built tools and 11.0% with only a shell. The percentages are from 2024; the comparison is what lasts.

   *The mechanism.* Commands made for people print too much and fail silently. `cat` on a large file fills the context, and a `sed` command with a small mistake damages the file without a word. The error is noticed several steps later, when other work already rests on it. Good tools show small, numbered parts, demand a quote that occurs exactly once in an unchanged file, check the syntax before saving, and answer every refusal with advice.

   *How it fails.* Line endings, tabs, or a view that is out of date make honest edits fail. So I would watch the share of refused edits and how many are repaired within two attempts. A low repair rate means the message does not help.

   *The general lesson* applies to your own API tools as well: accept what people know, return little, and make the error say what to do next. ([04](04-model-context-protocol-mcp-and-connectors.md), [06](06-coding-agents-harnesses-and-sandboxes.md))

   </details>

5. **(Senior) A vendor claims "94% `pass@5`" for a billing agent. Why do you push back, and what do you ask for?**

   <details><summary>Answer</summary>

   *What the number says.* In 94% of the cases, at least one of five attempts worked. A customer gets one attempt. If attempts were independent and all cases equally hard, one attempt would work about 43% of the time: 1 − 0.06^(1/5). If every solved case worked just once in five, it would be only 19%. The claim fits both.

   *What I need.* The rate for a single attempt, and `pass^3`, per case. For 95% on `pass^3` one attempt must succeed about 98.3% of the time. The model version, settings and tools must be those of production. I also want the failures themselves, sorted by damage: a refused refund is a nuisance, a double refund is an incident.

   *What would convince me.* Critical cases with no failures allowed, and then shadow mode on our own work. To support "at most 1% unwanted refunds", I want about 300 cases in which the agent *would have acted*, all clean (3 ÷ *n*).

   *Fair to the vendor:* `pass@k` is the right number where a check picks the winner, such as five candidate patches and a test suite. Billing has no such check. ([09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md))

   </details>

6. **(Staff) A customer wants 350 REST endpoints connected to one assistant. How do you go about it?**

   <details><summary>Answer</summary>

   *Do the sum first.* At about 420 tokens per description, 350 tools are 147,000 tokens in every request. Caching makes that cheaper, but does not stop the model from confusing `list_issues` with `search_tickets`.

   *Design in three layers.* First, watch people work, find the ten jobs that make up most of the use, and build one tool for each. `find_open_incidents(customer_email)` replaces a chain of four calls and accepts something a person knows. Second, put the rest behind tool search: the model describes what it needs, and only the best five or so descriptions are loaded. Third, for jobs with many calls and one answer, let the model write a short program against a typed interface in an isolate (Code Mode); intermediate data then never enters the conversation.

   *What I would refuse:* generating 350 tools from the API description. It is quick, and it moves the integration problem into the model's head.

   *Rights.* Every tool works with the user's own delegated token. Reading and changing are separate tools. Endpoints nobody asked for are not offered at all.

   *How I would check.* Thirty real tasks before and after: success, wrong tool chosen, tokens, time. In operation: which tools are never used and which fail often. *What I give up:* rare requests need one more step, and somebody must look after the ten tools. ([04](04-model-context-protocol-mcp-and-connectors.md), [10](10-security-guardrails-and-enterprise-governance.md))

   </details>

7. **(Staff) When do several agents beat one, and what does it cost?**

   <details><summary>Answer</summary>

   *Three good reasons.* Much to read and little to report, so the noise stays out of the main context. Fresh eyes: a reviewer that has not seen the author's reasons. Separate rights: a reader of outside text that has no tools.

   *Why role-play teams disappoint.* Product manager, architect, developer and tester pass summaries to each other. Each summary loses something, and the developer never sees the original request. Nobody owns the result, and every hand-over costs tokens and time. When several agents *write*, their unspoken decisions conflict. So: many may read or review, one writes.

   *The price.* Anthropic reported about 4 times the tokens of a chat for one agent and about 15 times for several. In chapter 07's example the team cost $0.031 more up front and saved $0.0047 on each later call, so it paid off after about seven.

   *How it fails.* Vague briefs, helpers that start helpers, reports so long that they refill the lead's context, and one missing result nobody mentions. Hence complete briefs, limits in code, evidence that code can check, and deadlines.

   *How I would check.* The same twenty tasks with one agent and with several, compared by cost and time per solved task. ([07](07-multi-agent-systems-and-subagent-topologies.md))

   </details>

8. **(Staff) A browser agent keeps clicking "Submit" on a form although nothing happens. Find the cause.**

   <details><summary>Answer</summary>

   *Look at the observation, not at the model.* What was the agent shown after the click? Likely candidates: the button is disabled until a field is valid; an error message is outside the visible area; a dialog is waiting; the page reacts only after a delay; the click landed beside the button because coordinates were not converted.

   *Repair the harness.* Use the page outline, which shows `disabled`, alerts and dialogs as text. Return a fresh outline after every action, and say plainly "nothing changed" when that is so. Watch the network too: did the click send a request, and what came back? Refuse a second identical click with advice: look for alerts and empty required fields. Give each outline a number, and refuse actions planned on an older one. Remember the limit of that number: it does not notice what the page changed by itself, so read important values again before confirming.

   *The dangerous part.* One of those clicks may have arrived. Ask the server or open the saved record before you try again, or you have submitted twice. For anything with money, the form should send a stable key.

   *How I would check.* A test page with a disabled button, a late error and a dialog. The agent passes if the record exists exactly once. ([08](08-browser-computer-use-and-multimodal-agents.md), [02](02-workflows-vs-agents-and-orchestration-patterns.md))

   </details>

9. **(Staff) An internal bot reads public issues and private code. It has no tools that write or send. Private code leaked. Trace it and repair each layer.**

   <details><summary>Answer</summary>

   *The trace.* (1) A stranger writes an issue with instructions. (2) The bot reads it, so outside text is in the conversation. (3) The same conversation holds private code. (4) The model writes a helpful answer that contains an image whose address carries the code. (5) The engineer's browser loads the image and so sends the code. All three parts of the trifecta were present; the way out was the *page*, not a tool.

   *Repairs, from the outside in.* The page: no foreign images or raw HTML, and a CSP with `img-src 'self' data:`. A filter for `![](...)` alone fails, because Markdown has a second way to write an image. The conversation: once public text is in it, no private code, and the reverse. The reading: a reader without tools turns issues into fixed fields such as component and severity. Links: show the full target.

   *Limit the damage.* The bot's account reads only the repositories it needs. Search logs and other conversations for the same text, and find out what was in context when it happened.

   *How I would check.* The lab in chapter 10: a real browser, a listener on `127.0.0.1`, a fake secret, and an *unprotected control* that must leak, so that I know the test works. Then keep it in the automated tests. ([10](10-security-guardrails-and-enterprise-governance.md))

   </details>

10. **(Staff) LangGraph, Temporal, or both?**

    <details><summary>Answer</summary>

    *Begin with one question:* what happens if the process dies right now? If the user simply asks again, neither is needed.

    *LangGraph* runs in rounds and saves the state after each. It is good at pausing for a person, looking at earlier states and going back. *Temporal* records every finished activity and, after a crash, runs the workflow code again with the recorded results. It is good at jobs of hours or days, timers, retries, and undoing finished steps.

    *What runs twice.* In LangGraph, the interrupted node starts again from its first line, so a message sent before `interrupt()` is sent twice. In Temporal, an activity whose result was lost runs again; the promise is *at least once*. Both therefore need stable keys on every change.

    *The rules you accept.* Reducers for fields that parallel nodes write. In Temporal, no clock, random number or network call in workflow code, and care when changing a workflow while old ones still run.

    *Together:* Temporal owns the long job, the retries and the waiting for approval. One of its activities runs a LangGraph graph whose rounds are saved in a database under a fixed thread ID. When the activity is repeated, the code looks for saved state first and resumes from it. If it sent the original input again, the graph would start over. The price is two systems to run and two sets of rules. If the agent's part is short, a plain loop inside the activity is enough, and that is Temporal alone. Long activities send heartbeats, so that a dead worker is noticed quickly. An approval that may take two days fits either tool, provided that nothing sits in memory while it waits. *My default:* a plain loop for a two-minute chat, LangGraph for approvals in an interactive product, Temporal where money or infrastructure is involved.

    *How I would check.* Kill the worker after each step in a test and count the side effects. ([02](02-workflows-vs-agents-and-orchestration-patterns.md))

    </details>

11. **(Staff) How do you get reliable grades for summaries of legal documents?**

    <details><summary>Answer</summary>

    *Make "good" answerable.* Split it into questions with yes or no answers: is every claim supported by a passage? Is a deadline or an exception missing? Is the party right? Let code check what it can: do quoted passages exist, do dates and amounts occur in the source?

    *Let people set the standard.* Two lawyers label the same hundred examples independently. If they disagree often, the criterion is unclear; repair that first. Make sure enough of the examples are *bad*.

    *Then build a judge per question.* Reasons first, then pass, fail or "cannot tell". Measure TPR and TNR against the lawyers, on examples that were not used to write the judge's prompt. As a working rule I want both at 85% or better before I use its numbers. Correct the reported rate: with TPR 0.90, TNR 0.85 and 78% reported, the estimate is 84%. With 60 good and 40 bad labelled examples and 200 new summaries, the interval runs from about 73% to 97%. Say that interval aloud. Leave "cannot tell" out of this calculation, report its share, and send those summaries to a lawyer. When versions are compared side by side, ask twice with the order swapped.

    *How it fails.* Longer summaries look better to a judge; the document may contain text that addresses the judge; the judge's model changes. So repeat the measurement when the judge or the kind of document changes, and have people read a sample every month.

    *The limit.* For serious matters the judge chooses what a lawyer reads first. It does not replace the lawyer. ([09](09-evals-observability-and-continuous-reliability.md))

    </details>

12. **(Principal) On turn 35 of a long session the agent forgets "do not touch migration 0042" and edits it. How do you design against that?**

    <details><summary>Answer</summary>

    *What happened.* Either a summary dropped the sentence, because prohibitions look unimportant next to recent test output, or it was still there and drowned in noise. After several compactions, details fade like a copy of a copy.

    *Four parts of the state, treated differently.* The user's goal and limits: kept word for word and never summarised. A structured summary with fixed fields: files changed, verified facts, *what was tried and failed*, next steps. The recent turn groups: kept exactly. The full history: saved to a file whose path the model knows.

    *Better than remembering:* make the rule true in code. The edit tool refuses that path. A limit that a program can keep should not depend on a model's memory, and the same holds for "never push to main".

    *How I would check.* A test that states the limit, forces two compactions, and then gives a task whose easiest solution is to edit the migration. In operation, watch how often the agent repeats commands after a compaction. That shows what the summary loses.

    *What it costs.* A few hundred permanent tokens, and a cache rebuild at each compaction, which is why it happens rarely and in one large step. ([03](03-context-engineering-and-memory-architectures.md), [06](06-coding-agents-harnesses-and-sandboxes.md))

    </details>

13. **(Principal) Personal data may not leave the customer's network, yet the agent needs a cloud model to reconcile accounts. Design it.**

    <details><summary>Answer</summary>

    *Question the need first.* Reconciling compares amounts, dates and status codes. The model rarely needs a name. Code can do the matching, and the model explains the differences.

    *Then ask how strict the rule is.* If it says that *no* personal data may leave, replaceable placeholders are not enough, because pseudonymised data still counts as personal data. The steps that need such data must run on an approved model inside the network, or in ordinary code. If the customer's lawyers accept pseudonyms, a gateway inside the network replaces names and numbers with placeholders such as `ACCOUNT_1`, keeps the table inside, and puts real values back only in approved internal tools and in the final view.

    *Where it leaks anyway.* Free text the detector missed, error messages, tool results, traces, and rare combinations of facts. So the gateway covers *all* traffic in both directions, and traces store references and not texts.

    *Contract and proof.* Storage time, region, training use and sub-suppliers in writing. Send planted fake customers through the system every week, and search for them in every request that leaves the gateway and in your own traces. You cannot look inside the provider's caches; there you depend on the contract and its audit reports.

    *Say the remaining risk aloud:* detection is never complete. Where the lawyers accept pseudonyms, send as little free text as possible, so that a miss exposes little. Where the rule is strict, a miss is a breach, so the gateway lets through only fields known to be harmless and stops everything else. ([10](10-security-guardrails-and-enterprise-governance.md))

    </details>

14. **(Principal) Answer quality fell from 91% to 73% in three months, and nobody changed the code. What happened, and which monitors would have told you?**

    <details><summary>Answer</summary>

    *First split the problem.* Run the old test set today, on the production settings. If it falls too, the system, its documents or the grading changed. If it still scores 91%, suspect the *questions*, but do not stop there: a change in permissions, or in one part of the index, can spare every old case. So run a fresh sample of real questions as well, with the versions held fixed, and compare the mixture of topics then and now.

    *Four likely causes, each with its monitor.* (1) *Documents:* old and new versions side by side, and the old one ranks higher. Mark what replaces what, and count answers that cite outdated pages. (2) *Extraction:* a new page layout yields empty or torn passages. Watch the number, length and share of empty passages per source. (3) *Questions:* a new product nobody has tested. Watch the share of searches that find nothing or score low, and group those questions weekly. (4) *The model:* a friendly name now points to a newer version. Use fixed version names, and run the test set before every change. Also possible: a tool that returns something different, permissions that hide documents, or a judge whose own model changed.

    *Then find the stage.* For twenty wrong answers, look at what the model received. If the right passage was there, the writing is at fault. If not, go backwards: was it lost in ranking, hidden by permissions, torn during extraction, or never in the index?

    *Prevention* is routine work with a name on it: some new real cases in the test set each week, an owner for each source, and an alarm on *change*, not only on a fixed limit. ([05](05-rag-agentic-search-and-enterprise-knowledge.md), [09](09-evals-observability-and-continuous-reliability.md))

    </details>

15. **(Principal) An agent is writing wrong statuses into a customer system, 40 a minute. Describe your first ten minutes.**

    <details><summary>Answer</summary>

    *Minutes 0 to 2: stop the damage.* Say who leads. Save the current state. Switch to shadow *and* freeze waiting approvals, so that nobody approves a wrong proposal. Every minute of thinking costs 40 records.

    *Minutes 2 to 4: check that it stopped.* The number of changes in the last 60 seconds must fall to zero. If not: off, then stop the workers, then withdraw the agent's rights in that system and revoke its open tokens. Make sure that new cases reach people.

    *Minutes 4 to 7: find the extent.* From the audit log, by agent version and time: every record, its earlier state, the key, and the result. Include attempts *without* a clear result, because they may have happened; ask the other system by key.

    *Minutes 7 to 10: tell people, and prepare the repair.* Who is affected, what has stopped, when the next message comes. The repair is a reviewed script that first shows what it *would* do, restores the earlier state, and skips records somebody has changed since. Never the agent.

    *Afterwards.* The case goes into the test set and must fail with the old version. The guard goes into code. Shadow must be clean before automatic mode returns. In the review, ask why the checks let it through, for example why a limit per hour did not stop it at the fiftieth record. ([11](11-fde-playbook-and-production-case-studies.md))

    </details>

---

## Three End-to-End Agentic System Design Walkthroughs

In a design interview the order in which you think matters more than the final picture. Each walkthrough has the same parts: questions, numbers, architecture with the choices you rejected, failure modes with the damage they can do, evidence before release, and daily operation. **All quantities are assumptions for the exercise**; model prices are from chapter 01.

### System Design 1 · Multi-Tenant Enterprise Background Coding Agent Service

*Design a service in which 500 companies start coding tasks from chat or an issue and receive pull requests.*

**Ask first.** Which languages and repository sizes? Does a person review every pull request? May code leave the customer's region? What does a failed task cost? Assume 2,000 tasks an hour at the peak, 15 minutes each, and that people review everything.

**The main constraint** is that a build script or a package's install step is a stranger's program on your machines. Everything inside the machine counts as hostile. The second constraint is waiting time.

**Numbers.**

- *Running at once:* 2,000 per hour × 0.25 hours = 500 tasks. If each first copied and built its repository for 10 minutes, it would be 2,000 × 25 ÷ 60 = 833, and every user would wait. Prepared snapshots pay for themselves.
- *Machines:* 500 tasks × 4 processors and 8 GB are 2,000 processors and 4 TB of memory. On hosts with 96 processors and 384 GB, processors are the limit: 21 hosts, or 28 with a third more for failures and peaks.
- *Model cost:* chapter 01's run of 20 calls costs $0.27 for input with working caching. Add 10,000 output tokens, $0.10, and a task costs about $0.37, or $740 an hour at the peak. Without caching it is $1.70 and $3,400. The cached share is therefore a business number.
- *Rate limits:* 800,000 input tokens per task × 2,000 ÷ 60 is about 27 million tokens a minute, mostly cached. Agree on this with the provider before launch, and queue tasks when the limit is near.

```mermaid
flowchart TD
    T["Task from chat,<br/>as this person"] --> O["Orchestrator: limits,<br/>saved progress"]
    O --> H["Code fetches ticket,<br/>rules, linked files"]
    H --> VM["MicroVM from the<br/>customer's own snapshot"]
    VM --> L["Agent: search, edit,<br/>quick checks"]
    VM -->|"all traffic"| P["Proxy outside:<br/>adds real tokens,<br/>allows few addresses"]
    L --> CI["Tests, at most two rounds"]
    CI --> PR["Pull request and trace"]
```

**Architecture, and what I rejected.**

- *One microVM per task*, started from an encrypted snapshot of that customer's prepared repository, rebuilt after changes to the main branch and never shared. Rejected: containers, because customers would share a kernel. Aim to be ready within a few seconds, and measure it, because loading a large snapshot takes longer than starting an empty machine. After a restore, create new random seeds and keys, since copies of a snapshot start out identical.
- *No real secret inside.* A proxy outside adds tokens by host, method and path, refuses other ports and a `Host` header that does not match the address asked for, and is the only way out. Name lookups go through it too. The machine reaches the proxy over a private channel to the host (Firecracker offers *vsock* for this) and has no other network.
- *The spine is a workflow:* fetch, implement, lint, test, open. Only "implement" and "repair" are agent loops, with limits on steps, money and time. Rejected: one free agent for everything, because required steps would sometimes be skipped.
- *Saved progress* with Temporal or something like it, so that a dead worker does not lose a paid run. The branch name is made from the task. After an unclear reply, the code first looks for any pull request from that branch, open, merged or closed, and only then tries again.
- *Context:* rules by folder, a few tools, exact edits with a syntax and language-server check after each, and read-only subagents for broad searches in large repositories. The main conversation is compacted well before the window is full, for example at 60,000 tokens.

**What breaks, and how far the damage goes.**

| Failure | Control | Worst case that remains |
|---|---|---|
| Planted instruction in an issue | Token for one repository, few addresses, a person reviews | A bad proposal in that repository |
| Change to a workflow, `CODEOWNERS` or build file that later runs with more rights | The proxy refuses such pushes unless a repository administrator has approved | A reviewer overlooks a flagged change |
| Weakened tests | Tests read-only by default; changes to tests shown separately | A weak test that people accept |
| Escape from the machine | MicroVM, patched hosts, one customer's data per machine | One host; its tokens are not inside |
| One customer floods the queue | Limits per customer, fair queue | That customer waits |
| Provider outage | Pause and resume from saved progress | Delay |

**Evidence before release.** Two hundred real, already solved tasks from volunteer customers, run three times each (`pass^3`), graded by hidden tests and by whether protected files changed. Public benchmarks are only a hint: OpenAI stopped using SWE-bench Verified in 2026 because solutions had leaked into training. Security cases are critical: a planted issue, a stolen placeholder, a direct connection. Then shadow: for two weeks the agent works on current issues that people are solving anyway. Nothing is pushed, and reviewers compare both changes without knowing whose is whose. Set the bar beforehand, for example "acceptable without rework in at least 60% of cases, and no critical failure". Then release in rings: your own repositories, five friendly customers with draft pull requests, then everybody. Move on only while the share merged without rework holds and no critical case fails.

**Daily operation.** Watch merged without rework, review minutes per pull request, share reverted within two weeks, cost per merged change, waiting time at p95, cached share, refused edits. "Merged" alone rewards small, needless changes. There are two switches: one per customer, and one for everybody. Both stop new tasks, and running tasks read them again before every push. Alarms go to a named team, and each failed task keeps its trace for a week, within the customer's region.

**Say what you gave up.** Snapshots cost storage: 500 customers × 4 repositories × 20 GB is 40 TB. The first task after a large change is slow. Two rounds of tests mean that some solvable tasks go back to a person.

### System Design 2 · High-Stakes Regulated Customer Remediation Agent (FinTech / Banking)

*Design an agent that handles 50,000 messages a day about bank fees and can return money.*

**Ask first.** Which channels, and is the sender signed in? Which rules exist in writing? What is the largest amount? What must an auditor see, and for how long? Assume that 60% need only information, 30% concern a small fee, and 10% are complicated or suspicious. Up to $25 may be automatic, up to $250 needs one approval, and more goes to a specialist.

**The main constraint** is that all three dangerous ingredients are present: text from strangers, private account data, and actions with money. The second is that every decision must be explained later.

**Numbers.**

- *Load:* if the busiest hour has a tenth of the day, that is 5,000 messages, or 1.4 a second. Throughput is not the problem.
- *People:* the 5,000 complicated messages go to specialists in any design. Another 15,000 a day concern a fee. If 80% qualify for the automatic path, 3,000 need approval. At one minute each that is 50 hours a day, or eight people with seven productive hours each. At three minutes it is 150 hours and 22 people. **The approval screen decides the staffing**, so its design is part of the architecture.
- *Model cost:* Claude Haiku 5.5 reads (1,500 tokens in, 150 out, about $0.0002), Sonnet 5.6 writes the reply (2,000 in, 250 out, $0.0065). That is about $336 a day. If 0.5% of 12,000 automatic credits of $25 were wrong, that would be 60 a day, or $1,500. Mistakes cost more than models.

```mermaid
flowchart TD
    M["Message"] --> S{"Signed in?"}
    S -->|"no"| D["General answer only,<br/>asks the person to sign in"]
    S -->|"yes"| R["Reader without tools:<br/>topic, transaction, reason"]
    R --> B["Code: account data<br/>with the customer's own rights"]
    B --> P{"Rules in code"}
    P -->|"question only,<br/>or no credit due"| N["Explain, with<br/>the rule and the facts"]
    P -->|"small, first time"| C["Credit with a fixed key"]
    P -->|"larger"| A["Person approves<br/>this exact action"]
    P -->|"suspicious"| F["Specialist"]
    A --> C
    C --> E["Reply only with receipt"]
```

**Architecture, and what I rejected.**

- *Identity:* a sender address can be forged, so an email alone never leads to account data. The customer signs in, and tools use a short-lived token for this customer and this service.
- *Reading:* a model without tools returns topic, transaction number and reason, with "not stated" as a legal value. Card and account numbers are replaced before any model sees the text. That lowers the risk, but does not by itself decide which systems fall under the card-security standard (PCI DSS); settle that with the assessor, from the real data flows.
- *Deciding:* tested, versioned rules in code, or in a policy engine such as OPA or Cedar if the security team wants to own them. For the 60% who only have a question, and for fees that were correct, the result is an explanation and no credit. For the rest, the rules look at the transaction, the fees and credits of the last twelve months, and the bank's own fraud score. Amounts are calculated in code. Rejected: a free agent with a refund tool, because a sentence such as "your manager approved it" would take part in the decision.
- *Approving:* up to $25 with a clean fraud score needs nobody. From there to $250, one specialist approves a hash of the exact action, once and for a limited time. Above that a specialist takes over the case.
- *Acting:* in one database transaction, lock the row of the fee, check it as it is *now*, and reserve the amount. A unique constraint allows one credit per *fee*, because two different messages may complain about the same one. Then call the payment service with a key made from the fee and the kind of credit. An unclear result is looked up and never guessed, and a reservation is released only when the lookup shows that nothing was paid.
- *Replying:* code chooses the kind of reply: explanation, credited, waiting for approval, or still checking. The sentence about the money comes from a fixed template, and "credited" can be chosen only with a receipt number. The model writes the explanation around it.

**What breaks, and how far the damage goes.**

| Failure | Control | Worst case that remains |
|---|---|---|
| Injected text asks for money | The rules never see the text | A wrong topic, so a wrong but permitted path |
| Lost reply from the payment service | Same key, reservation, lookup | A delayed credit |
| Two requests about one fee at the same moment | Row lock and one credit per fee | The second is refused and explained |
| Tired approvers | Unusual facts first, approval bound to the exact action, watch approval times | One wrong credit up to $250 |
| A faulty rule | Rule versions, daily limit on automatic credits | One day's limit |
| A learned trick spreads among customers | Alarm on credits per rule and per reason | A few hours of small credits |

**Evidence before release.** A test set from real cases with personal data replaced (they still need protection), with critical ones for injection, forged identity, double credit and closed accounts; none of these may fail. Then at least two weeks of shadow against specialists, including a month end, when the mix of cases changes. Count unwanted credits separately from missed ones. A promised limit of 0.5% needs about 600 cases that the agent *would have credited*, all clean (3 ÷ 600). Next come drafts, then automatic credits up to $5 with a daily limit, then $25. Sample for *fairness*: do similar customers get similar decisions, in every language?

**Daily operation.** An append-only audit log with the rule version, facts used, approver and receipt, kept as long as the regulator demands; at 2 KB per message that is 100 MB a day, so there is no reason to save on it. Reconcile the log with the ledger every night. Agreed numbers switch automatic credits off without a meeting: any broken rule, or unwanted credits above the limit. Workers read the switch before every credit, so it takes effect within seconds. The runbook is practised every quarter, and one named person owns the rules.

**Say what you gave up.** Combined or unusual requests go to people. A freer agent would handle more of them, and one day would explain a wrong payment very politely.

### System Design 3 · Low-Latency (`<500 ms`) Realtime Voice Field-Support Agent

*Design a hands-free assistant for technicians repairing heating systems, with weak mobile reception.*

**Ask first.** What do they ask? How loud is it? What happens after wrong advice: a second visit, or an accident? May the agent change work orders? Assume 2,000 technicians with ten short conversations of four minutes a day, questions about manuals, status updates by voice, and danger from electricity and gas.

**The main constraint** is that people expect an answer at once and cannot look at a screen. The second is that a misheard number or a wrong warning can hurt someone.

**Question the target.** "Under 500 ms" from the last word to the first sound is very hard for a chain, because deciding that the person has finished takes 200 to 300 ms by itself. Say this, and split the promise: a *short, true reaction* within about 800 ms, the *answer* when it is ready.

**Numbers.**

| Stage | Plan |
|---|---:|
| Network and buffer | 80 ms |
| Has the person finished? | 250 ms |
| Last words of the transcript | 80 ms |
| First words from the model | 250 ms |
| First sound | 120 ms |
| **Total** | **780 ms** |

- *Where the time goes:* 250 of the 780 ms are waiting for the end of the turn. The remaining 530 ms are work and network. To save time, detect the end of a turn better, keep the instructions short and cached, and speak the first clause while the rest is being written.
- *Conversations at once:* 2,000 × 10 × 4 minutes = 80,000 minutes a day. Over eight hours that is 167 on average; plan for 500 at the morning peak.
- *Cost of comparison:* a ready-made voice model at $0.05 a minute (chapter 08's price for one of them) would be $4,000 a day before any reasoning model. Compare this with your own chain, including the people who run it, and with what a second visit costs.

```mermaid
flowchart LR
    T["Technician"] <-->|"WebRTC"| V["Voice gateway"]
    V <--> F["Talker: short replies,<br/>stays available"]
    F -->|"job"| S["Worker: searches manuals,<br/>reads work orders"]
    S -->|"answer with source"| F
    S --> G{"Change?"}
    G -->|"read back,<br/>clear yes"| W["Update work order"]
```

**Architecture, and what I rejected.**

- *WebRTC* between device and server, because on a lossy network WebSockets hold back all sound behind one lost packet. Sound travels in small packets of about 20 ms. Servers stand near the users.
- *A chain* and not speech-to-speech, because safety texts must be fixed before they are spoken, and an exact transcript is needed.
- *A talker and a worker.* The talker reacts at once ("Looking up the wiring for that model") and stays available. The worker searches by exact model number *and* by meaning, and returns a short answer with manual and page.
- *Preparation:* load the manuals for the machines on the day's schedule onto the device. That saves a search and helps without reception.
- *The end of a turn* is decided from sound and sentence together, with more patience after "the number is…".

**What breaks, and how far the damage goes.**

| Failure | Control | Worst case that remains |
|---|---|---|
| "Fifteen" heard as "fifty" | Read back, allowed range, clear yes | A wrong value inside the range |
| Interruption during a warning | Keep only what was heard; repeat the warning before going on | The person ignores it |
| Wrong manual or old edition | Say model, edition and page aloud | The person does not notice |
| Dangerous question (gas, mains) | Fixed, approved texts; direct way to a person | A wait for the person |
| Connection drops during a change | Stable key; say what was saved when it returns | A repeated question |
| The agent hears itself or background noise | Echo cancellation, minimum length for interruptions | A needless pause |

**Evidence before release.** You cannot run a *conversation* in shadow, because the person reacts to what is said. So test in steps. First, real recordings from boiler rooms, not from a quiet office: words recognised, turn ends, numbers. Then a silent assistant that listens to calls with the human help desk (with permission) and writes down what it *would* have answered; experts compare. Then answers only, for ten volunteers, without changes to work orders. Safety questions are critical cases: a single wrong one stops the release.

**Daily operation.** Response time at p95, per stage. How often the agent interrupts, and how often people repeat themselves or say "hello?". Share of answers with a source, corrections after a read-back, conversations passed to a person. Twenty recordings a week are heard by a technician, with consent and short storage. The off switch leads straight to the help desk, so the number the technicians call always works.

**Say what you gave up.** A speech-to-speech model would feel more natural. The two-part design sometimes says "one moment" where a person would simply know the answer.

---

## How to Answer Like a Staff FDE

*"How would you build an agent for X?"* Resist naming a framework. In a session of 40 minutes, spend your time roughly like this:

1. **Ask and count (5 minutes).** Who uses it, how often, what does a mistake cost, which text comes from outside, what cannot be undone? Say your assumptions aloud and do one sum: tasks at once, cost per task, or people needed for approvals.
2. **Draw the simplest thing that could work (12 minutes).** Ordinary code for the known steps: fetching, rights, rules, arithmetic, keys. A model exactly where language or judgement is needed. For each choice, name one you rejected and why.
3. **Say how you will know that it works, before you improve it (6 minutes).** Real cases, checks on the end state, several trials, critical cases without failures, then shadow mode with enough cases for the limit you promise.
4. **Break it yourself (10 minutes).** A lost reply, a planted instruction, an empty search result, a changed prompt beginning, a tired approver, an outage the model talks over. Choose the three worst for *this* problem, and for each say how far the damage can go.
5. **Say how it is run (5 minutes).** Limits per run, off switch, audit log, alarms on outcomes, a named owner. Finish with what you gave up.

**What interviewers remember:** that you asked about the cost of a mistake; that you did a sum; that you named a weakness of your own design before they did; that you keep apart *valid format*, *true content* and *permission*; that you said "I would measure that" and knew how: the cached share, a query plan, a trace, a canary.

**What costs you:** beginning with six agents. Putting a security rule or a refund limit into a prompt. A percentage without saying of what, or `pass@5` as a promise to customers. Being sure about something that changes every quarter; "I would check the current limit" is a perfectly good sentence.

---

## ✅ Final Pre-Production Launch Checklist

If a hard rule is not met, do not launch. If a judgement call is not met, write down why.

- [ ] **Hard rule: design.** Known steps are code. Every loop has limits on steps, money, time and repetition.
- [ ] **Hard rule: context.** The user's limits survive a compaction. Tool calls and results stay together.
- [ ] **Hard rule: results.** Success is read from the real system, not from the model's sentence.
- [ ] **Hard rule: changes.** Every change has a key made from its intention. Whatever cannot be undone needs a person or a strict limit in code.
- [ ] **Hard rule: security.** Outside text, private data and free action are never together without a rule. Identity comes from verified tokens. Tools are reviewed and fingerprinted. The page loads nothing foreign. Traffic goes through a proxy.
- [ ] **Hard rule: tests.** Real cases, several trials each, no failures in critical ones, on the exact model version you will run.
- [ ] **Hard rule: evidence from real work.** Shadow mode with enough cases for the promised limit, and unwanted changes counted separately.
- [ ] **Hard rule: operation.** Traces, an audit log, outcome measures with alarms, a practised kill switch, a runbook, and a named owner.
- [ ] **Hard rule: people and law.** Users know that they are dealing with a machine. You know which data goes where and for how long.
- [ ] **Judgement call: cache.** Instructions and tools stay identical during a run, except where you change them on purpose, as in a handoff.
- [ ] **Judgement call: cost.** Cost per finished task is known, including review and errors.
- [ ] **Judgement call: models.** Small models do the easy parts, wherever the test set agrees.
- [ ] **Judgement call: memory of decisions.** The important choices are written down with their reasons.

That is the end of the guide. The best next step is not another chapter. Take the invoice agent, give it one real task of your own that you can check, and read its first thirty failures from beginning to end.

---

**Previous:** [11 · The FDE Field Playbook, ADRs, Runbooks & Case Studies ←](11-fde-playbook-and-production-case-studies.md) · **Index:** [README](README.md)
