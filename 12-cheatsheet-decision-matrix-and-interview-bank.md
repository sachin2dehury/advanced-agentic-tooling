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

An agent is a model that asks for actions, in a loop, inside a program that you write. Six facts explain nearly every design decision:

1. **Mistakes multiply.** Ten steps at 95% succeed together only 60% of the time. So fix the known steps in code, put a check after risky steps, and limit every loop. ([00](00-introduction.md), [02](02-workflows-vs-agents-and-orchestration-patterns.md))
2. **Attention is limited.** Irrelevant text makes the model miss relevant text, long before the window is full. So select, shorten, keep large results in files, and give noisy reading to a subagent. ([03](03-context-engineering-and-memory-architectures.md), [07](07-multi-agent-systems-and-subagent-topologies.md))
3. **A repeated beginning is cheap; a changed one is not.** So keep instructions and tools fixed, and add new material at the end. ([01](01-llm-inference-and-tool-calling-internals.md))
4. **The model cannot tell orders from data.** So assume that it can be fooled, and limit in code what may follow. ([10](10-security-guardrails-and-enterprise-governance.md))
5. **The world has no undo.** Replies get lost and are tried again. So separate reading from changing, use idempotency keys, and ask a person before what cannot be reversed. ([02](02-workflows-vs-agents-and-orchestration-patterns.md), [11](11-fde-playbook-and-production-case-studies.md))
6. **Results vary, and claims are cheap.** So check the state of the world, not the final sentence, and try each case several times. ([09](09-evals-observability-and-continuous-reliability.md))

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

Start at the top and go down only when your test set shows that the row above is not enough.

| What you know about the task | Choose | Chapter |
|---|---|---|
| One question, one answer | One good model call | [01](01-llm-inference-and-tool-calling-internals.md) |
| The steps, always the same | Chain with checks | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| A few kinds of request | Router | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Independent parts, known in advance | Parallel sections | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Parts that depend on the input | Lead and workers | [02](02-workflows-vs-agents-and-orchestration-patterns.md), [07](07-multi-agent-systems-and-subagent-topologies.md) |
| Clear criteria, hard to meet at once | Produce, judge, revise (2 to 3 rounds) | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Each step depends on the last finding | Agent with limits | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| Much to read, little to report | Read-only subagents | [07](07-multi-agent-systems-and-subagent-topologies.md) |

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

| Situation | Choose | Chapter |
|---|---|---|
| One program, one internal service | Plain function | [04](04-model-context-protocol-mcp-and-connectors.md) |
| The agent has a shell and a good command-line tool exists | The CLI | [04](04-model-context-protocol-mcp-and-connectors.md), [06](06-coding-agents-harnesses-and-sandboxes.md) |
| Know-how, steps, templates | Skill | [04](04-model-context-protocol-mcp-and-connectors.md) |
| Several applications need the same system, with sign-in | MCP server | [04](04-model-context-protocol-mcp-and-connectors.md) |
| Another organisation's agent does the work, perhaps for hours | A2A | [07](07-multi-agent-systems-and-subagent-topologies.md) |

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

| Whose code, and where | Choose | Shares the host kernel? |
|---|---|---|
| Your own project, your own laptop | Operating system restrictions, no network | Yes |
| Your own team's code in CI | Locked-down container | Yes |
| Containers from different customers | gVisor | Mostly shielded |
| Strangers' code that needs a full Linux | Firecracker microVM | No |
| Small functions, instant start | WebAssembly or V8 isolates | Not applicable |

In every row: real secrets stay outside, and traffic leaves through a proxy. [06](06-coding-agents-harnesses-and-sandboxes.md)

### 6 · Which Eval Grader & Reliability Metric Should Gate CI?

| You are checking | Use | Do not use |
|---|---|---|
| Data, code, format, permissions | Code | A model as judge |
| Support by sources, tone | Judge with pass or fail, measured against people | A 1-to-5 scale |
| Work where a test picks the winner | `pass@k` | |
| Anything a customer relies on | `pass^k`, per case | An average, or `pass@k` |
| Forbidden actions | Critical cases with no failures allowed | A percentage |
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

Cover the right-hand column and try to state the difference in one sentence.

| # | Pair | The difference | Ch. |
|---:|---|---|---|
| 1 | Workflow / agent | Code chooses the next step / the model does | [02](02-workflows-vs-agents-and-orchestration-patterns.md) |
| 2 | Prefill / decode | Reads the prompt all at once, limited by calculation / writes one token at a time, limited by memory speed | [01](01-llm-inference-and-tool-calling-internals.md) |
| 3 | Prompt cache / semantic cache | Reuses exact work, new answer / returns an old answer to a similar question, which may be wrong | [01](01-llm-inference-and-tool-calling-internals.md) |
| 4 | Valid format / true content | A schema guarantees the first and never the second | [01](01-llm-inference-and-tool-calling-internals.md) |
| 5 | Parallel tool calls / sequential steps | Independent requests in one message / each needs the result before it | [01](01-llm-inference-and-tool-calling-internals.md) |
| 6 | Truncation / compaction | Drops old messages / replaces them with a structured summary | [03](03-context-engineering-and-memory-architectures.md) |
| 7 | Episodic / semantic / procedural memory | What happened / what is true / how to do it | [03](03-context-engineering-and-memory-architectures.md) |
| 8 | MCP tools / resources / prompts | Chosen by the model / by the application / by the user | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 9 | stdio / Streamable HTTP | Local child process with your rights / one web address with sign-in | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 10 | MCP / A2A | Your agent uses a tool / you give a job to someone else's agent | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| 11 | Skill / MCP server | Instructions in files / a running program with functions | [04](04-model-context-protocol-mcp-and-connectors.md) |
| 12 | Embedding model / reranker | Compares prepared vectors, fast / reads question and passage together, slower and more exact | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| 13 | RAG pipeline / agentic search | One fixed search / the model searches again until it has enough | [05](05-rag-agentic-search-and-enterprise-knowledge.md) |
| 14 | Rewriting a file / exact edit | Slow and may lose lines / quotes text that must occur once | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| 15 | Container / microVM | Shares the host's kernel / has its own | [06](06-coding-agents-harnesses-and-sandboxes.md) |
| 16 | Subagent / handoff | Reports back to the lead / takes over the conversation | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| 17 | Sharing context / sharing results | Needed when choices depend on each other / enough for independent reading | [07](07-multi-agent-systems-and-subagent-topologies.md) |
| 18 | Page outline / screenshot | Exact text, blind to drawings / sees everything, misreads digits | [08](08-browser-computer-use-and-multimodal-agents.md) |
| 19 | Voice chain / speech-to-speech | Text can be checked before it is spoken / more natural, harder to check | [08](08-browser-computer-use-and-multimodal-agents.md) |
| 20 | `pass@k` / `pass^k` | At least one of *k* works / all *k* work | [09](09-evals-observability-and-continuous-reliability.md) |
| 21 | Outcome eval / trajectory eval | Grades the end state / grades the steps; only for policies | [09](09-evals-observability-and-continuous-reliability.md) |
| 22 | TPR / TNR of a judge | Good answers it passes / bad answers it catches | [09](09-evals-observability-and-continuous-reliability.md) |
| 23 | Offline eval / online eval | Fixed cases before release / sampled live runs after it | [09](09-evals-observability-and-continuous-reliability.md) |
| 24 | Direct / indirect injection | The user attacks / a stranger attacks through data, and the user is the victim | [10](10-security-guardrails-and-enterprise-governance.md) |
| 25 | Tool poisoning / rug pull | Hostile description / description that turns hostile after approval | [10](10-security-guardrails-and-enterprise-governance.md) |
| 26 | Service key / delegated token | Everyone's rights in one key / this person, this service, a few minutes | [10](10-security-guardrails-and-enterprise-governance.md) |
| 27 | Injection classifier / CaMeL | Guesses whether text is hostile / makes it matter less | [10](10-security-guardrails-and-enterprise-governance.md) |
| 28 | Test environment / shadow mode | Made-up data / real cases, changes only recorded | [11](11-fde-playbook-and-production-case-studies.md) |
| 29 | New key per attempt / one key per intention | Pays twice after a lost reply / recognised as a repeat | [02](02-workflows-vs-agents-and-orchestration-patterns.md), [11](11-fde-playbook-and-production-case-studies.md) |
| 30 | Feature flag / kill switch | Temporary, for rollout / permanent, for emergencies | [11](11-fde-playbook-and-production-case-studies.md) |

---

## Numbers Every Agentic Engineer Should Know

Prices and versions are from 27 December 2026 and will change. Formulas will not.

| Number | What it means | From |
|---|---|---|
| 3 to 4 characters per token | English text, very roughly; code, other languages and newer tokenizers differ | [00](00-introduction.md), [01](01-llm-inference-and-tool-calling-internals.md) |
| 0.95¹⁰ = 60%, 0.95²⁰ = 36% | All steps right, if errors are independent and nothing checks them | [00](00-introduction.md) |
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
| 79% to 96% | 95% interval for 45 of 50 passed | [09](09-evals-observability-and-continuous-reliability.md) |
| 3 ÷ *n* | Upper limit for the failure rate after *n* tries without a failure (95%) | [11](11-fde-playbook-and-production-case-studies.md) |
| 2 rounds | Stripe's limit for full CI runs per minion | [11](11-fde-playbook-and-production-case-studies.md) |
| `169.254.169.254`, `fd00:ec2::254`, `100.100.100.200` | Cloud metadata addresses that an agent must never reach | [10](10-security-guardrails-and-enterprise-governance.md) |

### Six calculation drills

Interviewers like quick estimates. Do these on paper first.

1. Ten steps, each right 98% of the time. A check catches 80% of mistakes and allows one retry. How likely is a perfect run, with and without the check?
2. A run makes 30 calls with 50,000 input tokens on average and 300 output tokens each. In total 90,000 input tokens are new. What does it cost on Claude Sonnet 5.6 with working and with broken caching?
3. How much cache memory does a session of 131,072 tokens need at 320 KiB per token?
4. Passage X is first in the word search and fourth in the vector search. Passage Y is second in both. Which wins with RRF?
5. A case passed 17 of 20 trials. Estimate `pass^3`.
6. A judge with TPR 0.95 and TNR 0.80 reports 70% good answers. What is the corrected rate?

<details>
<summary>Answers</summary>

1. Without: 0.98¹⁰ = 81.7%. With: one step succeeds with 0.98 × (1 + 0.02 × 0.8) = 0.9957, and ten with 95.8%.
2. Total input is 1,500,000 tokens, of which 1,410,000 are repeats. Working: 90,000 × $2.50 + 1,410,000 × $0.10 + 9,000 output × $10, per million = $0.225 + $0.141 + $0.090 = **$0.46**. Broken: 1,500,000 × $2 + $0.09 = **$3.09**, nearly seven times as much.
3. 131,072 × 320 KiB = 40 GiB.
4. X: 1/61 + 1/64 = 0.03202. Y: 2/62 = 0.03226. **Y wins narrowly**: RRF rewards agreement between the lists.
5. C(17, 3) ÷ C(20, 3) = 680 ÷ 1,140 = **0.60**, although the case passes 85% of the time.
6. (0.70 + 0.80 − 1) ÷ (0.95 + 0.80 − 1) = 0.50 ÷ 0.75 = **67%**. The judge was slightly too generous.

</details>

---

## Tooling, CLI & Trace Inspection Cheatsheet

These assume a Unix shell with `jq`, a tool that filters JSON. File and table names are examples.

```bash
# What does this MCP server really tell my model? Fingerprint of the complete definitions:
npx @modelcontextprotocol/inspector --cli python invoice_server.py --method tools/list \
  | jq -S -c '.tools | sort_by(.name)' | sha256sum

# Is caching working? Anthropic counts cached tokens separately, so add them up.
jq '.usage | .cache_read_input_tokens / (.input_tokens + .cache_read_input_tokens + .cache_creation_input_tokens)' response.json

# How would the database run this query? Nothing is executed.
psql "$READONLY_URL" -c "EXPLAIN (FORMAT JSON) SELECT SUM(net_usd) FROM sem_monthly_net_revenue WHERE fiscal_year = 2026"

# Are all test cases complete? -s reads the whole file, so every line is checked.
jq -es 'all(has("id") and has("input") and has("expected"))' golden_50.jsonl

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
| Something done twice | The idempotency keys of both attempts ([11](11-fde-playbook-and-production-case-studies.md)) |

---

## The Production Trap List (Top 15 Demo-to-Prod Killers & Exact Fixes)

Each of these survives a demo.

1. **The time in the first line of the instructions.** Nothing after it can be reused from the cache. Put it in the newest message. ([01](01-llm-inference-and-tool-calling-internals.md))
2. **Taking a valid schema for a correct answer.** Check values and rights in code, and give the model a legal way to say "unknown". ([01](01-llm-inference-and-tool-calling-internals.md))
3. **Two hundred tools in every prompt.** Shape tools like tasks, load a few, search for the rest. ([04](04-model-context-protocol-mcp-and-connectors.md))
4. **A new random key for every retry.** Create the key once, from the intention. ([02](02-workflows-vs-agents-and-orchestration-patterns.md), [11](11-fde-playbook-and-production-case-studies.md))
5. **`user_id` as a tool argument, with one powerful key behind it.** Identity comes from a verified token. ([10](10-security-guardrails-and-enterprise-governance.md))
6. **A chat page that loads any image.** Allow none from outside, and add a CSP. ([10](10-security-guardrails-and-enterprise-governance.md))
7. **Search for a question that needs a sum.** Send totals and counts to SQL. ([05](05-rag-agentic-search-and-enterprise-knowledge.md), [11](11-fde-playbook-and-production-case-studies.md))
8. **Cutting the oldest messages.** Calls lose their results, and the user's limits disappear. Remove complete pairs and keep the limits in a fixed place. ([03](03-context-engineering-and-memory-architectures.md))
9. **Letting the model smooth over an outage.** Infrastructure failures stop the path in code, and success is confirmed only with a receipt. ([11](11-fde-playbook-and-production-case-studies.md))
10. **Strangers' code in ordinary containers.** Use a microVM or gVisor. ([06](06-coding-agents-harnesses-and-sandboxes.md))
11. **A loop without limits.** Steps, money, time and repetition. ([02](02-workflows-vs-agents-and-orchestration-patterns.md))
12. **An agent that may edit the tests it must pass.** Make them read-only and run them yourself at the end. ([06](06-coding-agents-harnesses-and-sandboxes.md))
13. **Tools you did not review, or that change after the review.** Fingerprints in version control. ([10](10-security-guardrails-and-enterprise-governance.md))
14. **Checking a web address and then connecting to its name.** Connect to the address you checked, and check redirects. ([06](06-coding-agents-harnesses-and-sandboxes.md), [10](10-security-guardrails-and-enterprise-governance.md))
15. **An average as proof.** Look at each case, at `pass^k`, and at real work in shadow mode. ([09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md))

---

## Curated Canon: Must-Read Tech Blogs, Papers & Official Specs

You do not need these to follow the guide. If you want to go to the sources, this is a sensible order: the first three essays, then whatever matches your work.

**How to build**

- Anthropic, [*Building Effective Agents*](https://www.anthropic.com/engineering/building-effective-agents) (2024) — workflows, agents, and beginning simply.
- Anthropic, [*Effective Context Engineering for AI Agents*](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (2025).
- Hamel Husain, [*Your AI Product Needs Evals*](https://hamel.dev/blog/posts/evals/).
- OpenAI, [*A Practical Guide to Building Agents*](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) (2025).
- Chip Huyen, [*Agents*](https://huyenchip.com/2025/01/07/agents.html) (2025), and Lilian Weng, [*LLM Powered Autonomous Agents*](https://lilianweng.github.io/posts/2023-06-23-agent/) (2023), an older overview that explains where many ideas come from.
- Eugene Yan, [*Patterns for Building LLM-based Systems & Products*](https://eugeneyan.com/writing/llm-patterns/).
- Stripe, [*Minions*](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) (2026), and Cloudflare, [*Code Mode*](https://blog.cloudflare.com/code-mode/) (2025).
- Cognition, [*Don't Build Multi-Agents*](https://cognition.ai/blog/dont-build-multi-agents) (2025) and its [2026 sequel](https://cognition.com/blog/multi-agents-working).

**Papers**

- [ReAct](https://arxiv.org/abs/2210.03629): alternating reasoning and action. [Toolformer](https://arxiv.org/abs/2302.04761) and [Gorilla](https://arxiv.org/abs/2305.15334): models that learn to call functions.
- [MemGPT](https://arxiv.org/abs/2310.08560): the context window as limited memory.
- [SWE-agent](https://arxiv.org/abs/2405.15793): why tools designed for models matter.
- [τ-bench](https://arxiv.org/abs/2406.12045): `pass^k`.
- [CaMeL](https://arxiv.org/abs/2503.18813): security by design. [The Attacker Moves Second](https://arxiv.org/abs/2510.09023): why filters are not enough.
- [Firecracker](https://www.usenix.org/conference/nsdi20/presentation/agache): small virtual machines.

**Specifications and security**

- [Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28) (`2026-07-28`) and [Agent2Agent](https://a2a-protocol.org/latest/specification/) (1.0).
- [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai).
- Simon Willison, [prompt injection series](https://simonwillison.net/series/prompt-injection/) and [*The lethal trifecta*](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/).
- [OWASP Top 10 for agentic applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/).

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

These go across chapters. A strong answer names the underlying fact, the mechanism, how it fails, and how you would check. Speak for two minutes, then compare.

1. **(Senior) A schema guarantees valid JSON. Why is a tool call still not safe to run?**

   <details><summary>Answer</summary>

   The schema works by removing tokens that would break the format; it says nothing about truth or permission. `{"amount": 99999}` is valid. A strict schema can even cause invention, when a required field has no honest answer. So validate values against your own records, check rights with the caller's verified identity, and apply limits in code. To verify: put hostile and impossible values into the test set and confirm that code, not the model, refuses them. ([01](01-llm-inference-and-tool-calling-internals.md), [10](10-security-guardrails-and-enterprise-governance.md))

   </details>

2. **(Senior) After someone added a "live status" line to the instructions, the bill rose sixfold. Explain it to a finance manager and to an engineer.**

   <details><summary>Answer</summary>

   To finance: we used to pay a small price for re-reading the same pages; now one line on page one changes every time, so everything is read again at full price. To the engineer: cached work can be reused only up to the first different token, and the line comes before 40,000 tokens of tools and history. Move it to the newest message. Then watch the cached share, which should return to its old level, and add an alarm on it. ([01](01-llm-inference-and-tool-calling-internals.md), [09](09-evals-observability-and-continuous-reliability.md))

   </details>

3. **(Senior) When is plain text search better than a vector database for a coding agent?**

   <details><summary>Answer</summary>

   For most code navigation. Names are exact, files change by the minute, and an index of embeddings is out of date after the next edit. Search by text and file name, plus a language server for definitions and uses. Embeddings help with questions phrased in other words, over documents and old tickets. Even there, combine them with word search. Decide with a set of real questions and measure whether the needed passage is found. ([05](05-rag-agentic-search-and-enterprise-knowledge.md), [06](06-coding-agents-harnesses-and-sandboxes.md))

   </details>

4. **(Senior) Why did purpose-built editing tools beat a shell with the same model?**

   <details><summary>Answer</summary>

   In the SWE-agent study the same model solved 18.0% of SWE-bench Lite with purpose-built tools and 11.0% with only a shell. People's tools print too much and fail silently. Tools for a model show small, numbered parts, refuse unclear edits, and report mistakes at once, so that errors do not build on each other. The percentages are old; the lesson holds, and it applies to your own API tools too. ([06](06-coding-agents-harnesses-and-sandboxes.md))

   </details>

5. **(Senior) A vendor claims "94% `pass@5`" for a billing agent. What do you ask?**

   <details><summary>Answer</summary>

   What happens with one attempt. If attempts were independent and all cases equally hard, 94% in five tries would mean about 43% in one: 1 − 0.06^(1/5). For billing I want results per case, `pass^3` or higher, and the list of failures that move money, with the settings used in production. Then a week in shadow mode on our own cases. ([09](09-evals-observability-and-continuous-reliability.md), [11](11-fde-playbook-and-production-case-studies.md))

   </details>

6. **(Staff) A customer wants 350 REST endpoints connected to one assistant. How do you go about it?**

   <details><summary>Answer</summary>

   At roughly 450 tokens each, the descriptions alone would be about 157,000 tokens. Do not wrap endpoints one by one. Find the ten jobs people really do, and build one tool for each, taking names people know and returning only what is needed. Put the rest behind tool search. For jobs that combine many calls, let the model write a short program against a typed interface in an isolate. Use the user's own rights behind every tool. Compare on thirty real tasks before and after. ([04](04-model-context-protocol-mcp-and-connectors.md), [10](10-security-guardrails-and-enterprise-governance.md))

   </details>

7. **(Staff) When do several agents beat one, and what does it cost?**

   <details><summary>Answer</summary>

   When parts can be read independently and reported briefly, when fresh eyes should judge, or when rights must be kept apart, as with a reader that has no tools. They cost more tokens in total: Anthropic reported about 15 times a chat, against 4 times for a single agent. They lose when parts depend on each other, because unspoken decisions conflict; so let one agent write. Price it: the extra cost of the helpers against the saving on every later call of the lead. ([07](07-multi-agent-systems-and-subagent-topologies.md))

   </details>

8. **(Staff) A browser agent keeps clicking "Submit" although nothing happens. Find the cause.**

   <details><summary>Answer</summary>

   Look at what the agent was shown after each click. Perhaps the button is disabled, a message about a missing field is outside the visible area, or a dialog is waiting. Return a fresh outline after each action, including alerts, and say plainly when nothing has changed. Refuse a second identical click with the advice to look for errors. And ask the server whether one of the clicks did in fact arrive, or you may have submitted twice. ([08](08-browser-computer-use-and-multimodal-agents.md), [02](02-workflows-vs-agents-and-orchestration-patterns.md))

   </details>

9. **(Staff) An internal bot reads public issues and private code. It has no tools that write. Private code leaked. Trace it and repair each layer.**

   <details><summary>Answer</summary>

   An issue contained instructions. The model, holding private code in the same conversation, wrote an answer with an image whose address contained that code. The engineer's browser loaded it. Repair the page: no foreign images, strict CSP. Repair the conversation: once public text is in it, no private code, or the reverse. Repair the reading: a reader without tools turns issues into fixed fields. Then test with a canary and an unprotected control, so that you know the test itself works. ([10](10-security-guardrails-and-enterprise-governance.md))

   </details>

10. **(Staff) LangGraph, Temporal, or both?**

    <details><summary>Answer</summary>

    LangGraph saves state between nodes and is built for pausing, inspecting and going back. Temporal records each finished activity and replays the workflow after a crash; it suits long jobs and side effects. Together: Temporal for the long job, an ordinary agent call inside an activity. In both, know what may run twice: the interrupted node in LangGraph, an activity whose result was lost in Temporal. So send stable keys with every change. For a two-minute chat, use neither. ([02](02-workflows-vs-agents-and-orchestration-patterns.md))

    </details>

11. **(Staff) How do you get reliable grades for summaries of legal documents?**

    <details><summary>Answer</summary>

    Split "good" into questions with yes or no answers: is each claim supported by a passage? Is a deadline missing? Check in code that quoted passages exist. Have two lawyers label the same examples first; if they disagree, repair the criteria. Then measure a judge per question, with TPR and TNR, including enough *bad* summaries. Correct the reported rate and give an interval. Send "cannot tell" to a person, and repeat the measurement when the judge or the documents change. ([09](09-evals-observability-and-continuous-reliability.md))

    </details>

12. **(Principal) In a long session the agent forgets "do not touch migration 0042" and edits it. How do you design against that?**

    <details><summary>Answer</summary>

    The sentence was lost in a summary, or drowned in noise. Keep the user's limits in a separate list that is copied word for word at every compaction and never summarised. Better still, enforce this one in the edit tool: that path is read-only. A rule that code can keep should not depend on memory. Test it by forcing a compaction right after the instruction and then giving a task that tempts the agent. ([03](03-context-engineering-and-memory-architectures.md), [06](06-coding-agents-harnesses-and-sandboxes.md))

    </details>

13. **(Principal) Personal data may not leave the customer's network, yet the agent needs a cloud model. Design it.**

    <details><summary>Answer</summary>

    First ask whether the task needs the data at all; often a status and an error code are enough. If the rule is strict, the parts that need personal data must run on an approved model inside the network, because replaceable pseudonyms still count as personal data. If the customer's lawyers accept pseudonyms, a gateway inside the network replaces names and numbers with stable placeholders, keeps the table inside, and puts real values back only in internal tools and in the final view. Check tool results and error messages too. Remaining risks: combinations of facts can identify a person, and free text slips through detection. So measure with planted fake data, and have the contract cover storage and region. ([10](10-security-guardrails-and-enterprise-governance.md))

    </details>

14. **(Principal) Quality fell from 91% to 73% in three months, and nobody changed the code. What happened?**

    <details><summary>Answer</summary>

    Something around the code changed. Candidates: the documents (new versions beside old ones, or a changed page layout that breaks splitting); the questions (a new product nobody had tested); the model behind a friendly name; a tool or API that returns something else; or the grading itself. Run the old test set today. If it also falls, the system changed; if not, the questions did. Then compare traces from both months. Prevent it with fixed model versions, alarms on "nothing found" and on passage length, and new real cases in the set every week. ([05](05-rag-agentic-search-and-enterprise-knowledge.md), [09](09-evals-observability-and-continuous-reliability.md))

    </details>

15. **(Principal) An agent is writing wrong statuses into a customer system, 40 a minute. Describe your first ten minutes.**

    <details><summary>Answer</summary>

    Say who leads. Save the current state. Switch to shadow and freeze waiting approvals. *Check* that changes have stopped; if not, off, then stop the workers, then withdraw the agent's rights. Make sure new cases reach people. Tell those affected what you know and when they will hear more. Then list the changed records from the audit log by version and time. Only now look for the cause. Repair with a reviewed script using the saved earlier state, never with the agent. Turn it on again after the case is in the test set and shadow has been clean. ([11](11-fde-playbook-and-production-case-studies.md))

    </details>

---

## Three End-to-End Agentic System Design Walkthroughs

In a design interview the order in which you think matters more than the final picture. Each walkthrough follows it: questions, numbers, simplest design, what breaks, how you would know. The numbers are assumptions for the exercise.

### System Design 1 · Multi-Tenant Enterprise Background Coding Agent Service

*Design a service in which 500 companies start coding tasks from chat and receive pull requests.*

**Ask first.** Which languages and repository sizes? Does a person review every pull request? May code leave the customer's region? What does a failed task cost? Assume 2,000 tasks an hour at the peak, 15 minutes each, and that people review everything.

**Numbers.** 2,000 tasks × 0.25 hours = 500 running at once. If a cold start takes 10 minutes, two fifths of the time would be waiting, so prepared machines are essential.

**The main constraint** is that every customer's build scripts are strangers' code on your machines.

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

**Design.** One microVM per task, started from a snapshot of that customer's prepared repository and never shared between customers. After a restore, create new random seeds and keys, because copies of a snapshot start out identical. No real secret inside; a proxy adds tokens by host, method and path. The spine is a workflow: fetch, implement, lint, test, open. Only "implement" and "repair" are agent loops. Temporal, or something like it, keeps progress if a worker dies.

**What breaks.** An issue text with planted instructions: the agent can reach only this repository, and a person reviews. A changed build or workflow file that would run later with more rights: reject or flag such paths. Weakened tests: show changes to tests separately. A noisy customer: limits per customer.

**How you would know.** An evaluation set of real, already solved tasks from volunteers. Public benchmarks may be contaminated: OpenAI stopped using SWE-bench Verified for this reason in 2026. In operation: share of pull requests merged without rework, review minutes per pull request, and share reverted within two weeks. "Merged" alone rewards small, needless changes.

**Say what you gave up.** Snapshots cost storage, and the first task after a large change is slow. Two rounds of tests mean that some solvable tasks go back to a person.

### System Design 2 · High-Stakes Regulated Customer Remediation Agent (FinTech / Banking)

*Design an agent that handles 50,000 messages a day about bank fees and can return money.*

**Ask first.** Which channels, and is the sender signed in? Which rules exist in writing? What is the largest amount? What must an auditor see? Assume that 60% need only information, 30% concern a small fee, and 10% are complicated or suspicious.

**The main constraint** is that all three dangerous ingredients are present: text from strangers, private account data, and actions with money.

```mermaid
flowchart TD
    M["Message"] --> S{"Signed in?"}
    S -->|"no"| D["General answer only,<br/>asks the person to sign in"]
    S -->|"yes"| R["Reader without tools:<br/>topic, transaction, reason"]
    R --> B["Code: account data<br/>with the customer's own rights"]
    B --> P{"Rules in code"}
    P -->|"small, first time"| C["Credit with a fixed key"]
    P -->|"larger"| A["Person approves<br/>this exact action"]
    P -->|"suspicious"| F["Specialist"]
    A --> C
    C --> E["Reply only with receipt"]
```

**Design.** An email address can be forged, so an email alone never leads to account data. A reader without tools turns the message into fixed fields. Code compares them with the ledger, decides by written and tested rules, and creates the key from the case number and the kind of credit. A model writes the reply around the receipt number.

**What breaks.** *"Your manager approved it"*: the rule never sees the sentence. A lost reply from the ledger: same key, same credit. An approval used twice or for another amount: bound to the exact action and used up. Tired approvers: show the unusual facts first and watch approval times.

**How you would know.** Critical cases in the test set with no failures allowed. Two weeks of shadow against specialists, counting unwanted credits separately from missed ones. For a promised limit of 0.5% you need about 600 cases *that the agent would have credited*, all of them clean (3 ÷ 600). Every action in an audit log with the rule version. Sampling for *fairness*: do similar customers get similar decisions?

**Say what you gave up.** Combined or unusual requests go to people. A freer agent would handle more of them, and one day would explain a wrong payment very politely.

### System Design 3 · Low-Latency (`<500 ms`) Realtime Voice Field-Support Agent

*Design a hands-free assistant for technicians repairing heating systems, with weak mobile reception.*

**Ask first.** What do they ask? How loud is it? What happens after wrong advice: a second visit, or an accident? May the agent change work orders? Assume: questions about manuals, status updates by voice, and danger from electricity and gas.

**Question the target.** "Under 500 ms" from the last word to the first sound is very hard for a chain, because deciding that the person has finished takes 200 to 300 ms by itself. Say this, and split the promise: a *short, true reaction* within about 800 ms, the *answer* when it is ready.

| Stage | Plan |
|---|---:|
| Network and buffer | 80 ms |
| Has the person finished? | 250 ms |
| Last words of the transcript | 80 ms |
| First words from the model | 250 ms |
| First sound | 120 ms |
| **Total** | **780 ms** |

```mermaid
flowchart LR
    T["Technician"] <-->|"WebRTC"| V["Voice gateway"]
    V <--> F["Talker: short replies,<br/>stays available"]
    F -->|"job"| S["Worker: searches manuals,<br/>reads work orders"]
    S -->|"answer with source"| F
    S --> G{"Change?"}
    G -->|"read back,<br/>clear yes"| W["Update work order"]
```

**Design.** WebRTC between device and server. A talker that reacts at once ("Looking up the wiring for that model") and a worker that searches by exact model number *and* by meaning. Before a visit, load the manuals for the machines on the schedule: that saves a search and helps without reception.

**What breaks.** Noise turns "fifteen" into "fifty": read back every value, check it against the allowed range, and wait for a clear yes. An interruption: keep only what was heard, above all if the unheard part was a *warning*. A wrong manual: name the model and page aloud. For gas and mains electricity: fixed, approved safety texts, not generated ones, and a direct way to a person. A dropped connection: say so, and never leave a half-made change.

**How you would know.** Response time at p95, per stage. How often the agent interrupts, and how often people repeat themselves. Recordings from real boiler rooms, not from a quiet office, as test cases. Safety questions as critical cases.

**Say what you gave up.** A speech-to-speech model would feel more natural. The chain was chosen because safety texts must be fixed before they are spoken.

---

## How to Answer Like a Staff FDE

*"How would you build an agent for X?"* Resist naming a framework. Spend your time roughly like this:

1. **Ask and count (a minute or two).** Who uses it, how often, what does a mistake cost, which text comes from outside, what cannot be undone? Say your assumptions aloud.
2. **Draw the simplest thing that could work.** Ordinary code for the known steps, and a model exactly where language or judgement is needed. Say why not simpler, and why not more.
3. **Say how you will know that it works, before you improve it.** Real cases, checks on the end state, shadow mode.
4. **Break it yourself.** A lost reply, a planted instruction, an empty search result, a changed prompt beginning, a tired approver. Choose the three worst for *this* problem.
5. **Say how it is run.** Limits, off switch, audit log, owner. Finish with what you gave up.

What interviewers remember: that you asked about the cost of a mistake; that you did a sum; that you named a weakness of your own design before they did; that you said "I would measure that" and knew how.

What costs you: beginning with six agents. Putting a security rule into a prompt. A percentage without saying of what. Being sure about something that changes every quarter; "I would check the current limit" is a perfectly good sentence.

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
