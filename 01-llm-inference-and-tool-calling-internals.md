# 01 · LLM Inference, KV Cache & Tool-Calling Internals

> **An LLM agent is not a stateless function call over strings; it is a stateful distributed GPU memory workload governed by HBM bandwidth, prefix radix trees, logit bitmasks, and strict multi-turn wire state machines.**
> Every mysterious production failure in agentic systems—12-second time-to-first-token spikes on turn 6, runaway API bills, "strict" JSON outputs filled with fabricated IDs, and truncated tool arguments that crash parsers—traces directly to a violated invariant inside the inference engine.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[GPU inference, KV cache & prefix caching](#gpu-inference-physics-prefill-decode-kv-cache--prefix-caching) ·
[Structured outputs & constrained decoding](#structured-outputs--constrained-decoding-internals) ·
[Tool calling vs. ReAct vs. CodeAct & thinking](#action-protocols-native-tool-calling-vs-react-vs-codeact--interleaved-thinking) ·
[Design patterns](#-design-patterns-in-play) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Best practices checklist](#-best-practices-checklist)

**Previous:** [00 · Introduction ←](00-introduction.md) · **Index:** [README](README.md) · **Next:** [02 · Workflows vs. Autonomous Agents & Orchestration Patterns →](02-workflows-vs-agents-and-orchestration-patterns.md)

---

> ✅ **Canonical:** Every hardware, wire-protocol, and decoding claim in this chapter corresponds directly to vLLM/SGLang scheduler internals, `xgrammar`/`outlines` automaton masks, and Anthropic/OpenAI wire payloads.
> 🟠 **Depends:** Exact discount tiers, KV block sizes (`16`–`128` tokens), and minimum cacheable token thresholds (`1,024`–`4,096` tokens) vary by model provider and serving configuration—always verify via response `usage` telemetry.

```mermaid
flowchart LR
    P["Prompt Prefix<br/>(Tools + System + History)"] --> R{"Radix / Block<br/>KV Cache Hit?"}
    R -- "Prefix Hit (Skip Cached Blocks)" --> SF["Suffix Prefill<br/>(New Tail Tokens Only)"]
    R -- "Cold Miss (0 Cached Blocks)" --> PF["Full Prefill Pass<br/>(Parallel QKV GEMM)"]
    SF --> D["Decode Loop<br/>(HBM Bandwidth-Bound)"]
    PF --> D
    D --> M["Grammar FSM Mask<br/>(Disallowed Logits = -inf)"]
    M --> S["Softmax + Sample<br/>Next Token"]
    S --> SR{"Stop Reason?"}
    SR -- "Continue" --> D
    SR -- "tool_use / end_turn / max_tokens" --> OUT["Wire Response<br/>(thinking + tool_use)"]
```

| If you remember one thing from this chapter | It prevents |
|---|---|
| Injecting `datetime.now()` or unsorted JSON keys at the top of a prompt invalidates every downstream KV block | Losing 75–90% input-cost discounts and multiplying Time-to-First-Token (TTFT) on every agent turn |
| Constrained decoding sets `logits[invalid] = -inf`; it never verifies truth | Trusting `strict: true` JSON schemas to stop hallucinated UUIDs, SQL columns, or policy verdicts |
| Schema property order dictates autoregressive token generation order | Forcing the model to commit to `verdict: bool` *before* generating `reasoning_steps: list[str]` |
| `stop_reason == "max_tokens"` emits syntactically incomplete `tool_use` JSON on the wire | Unhandled JSON parse crashes or half-written file mutations in production tool runners |
| Reasoning models sign or encrypt `thinking` blocks across tool-call turns | Stripping `thinking` blocks during history replay and degrading multi-step tool accuracy (or getting `400` errors) |

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine hiring a **speed-reading legal clerk** working at a desk with **sticky-note binders**. When you hand the clerk a 50-page case file, reading all 50 pages at once and writing margin sticky notes on every paragraph is **Prefill** (fast per page because the clerk skims whole pages in parallel, yet heavy in total effort). Typing out a reply one word at a time while flipping back through every sticky note after *each word* is **Decode** (slow per word because the clerk spends almost all their time hauling binders across the desk, not thinking). **Prefix Caching** means keeping yesterday's binder of sticky notes on the shelf—unless you staple a fresh "Current Time: 12:10:35" cover sheet onto page 1, which shifts every page number and forces the clerk to throw out the entire binder and re-read all 50 pages from scratch.

### Compass: How to read this chapter if you are new

1. **Follow a single agent turn chronologically:** An agent turn enters the GPU as a token array (**Prefill**), reuses cached attention tensors (**Prefix Cache**), generates tokens one by one through a grammar stencil (**Constrained Decoding**), and yields control back to your host process via a typed wire frame (**`tool_use` + `stop_reason`**).
2. **Separate cost from latency:** Input tokens dominate *dollar cost* in deep 20-turn loops unless prefix-cached; output tokens dominate *wall-clock latency* because autoregressive decode is serialized one token per HBM memory sweep.
3. **Inspect raw HTTP payloads before trusting SDK wrappers:** Most agent framework bugs disappear once you log raw `usage`, `stop_reason`, `thinking`, and `tool_use` blocks.

| Question you want answered | Jump to | Core rule to remember |
|---|---|---|
| *"Why did turn 12 of my agent take 9 seconds before streaming a single character?"* | [GPU Inference Physics](#gpu-inference-physics-prefill-decode-kv-cache--prefix-caching) | A dynamic byte near token 0 busted the prefix KV cache, forcing full quadratic/linear prefill recomputation. |
| *"How does `strict: true` guarantee valid JSON without fine-tuning, and why did it still invent a fake user ID?"* | [Structured Outputs & Constrained Decoding](#structured-outputs--constrained-decoding-internals) | An FSM masks invalid syntax tokens to `-inf`, redistributing probability mass onto syntactically legal hallucinations. |
| *"Should my agent emit JSON `tool_use`, ReAct text, or executable Python (`CodeAct`)?"* | [Action Protocols & Interleaved Thinking](#action-protocols-native-tool-calling-vs-react-vs-codeact--interleaved-thinking) | Default to native `tool_use` for typed atomic APIs; add sandboxed `CodeAct` when composing loops/filters over many steps. |

---

## Precise definitions

Loose terminology hides architectural bugs. Pin down the exact runtime meaning of each term before designing an agent harness:

| Term | Plain-English + Formal runtime meaning | Senior FDE trap |
|---|---|---|
| **Prefill Phase** | **Plain English:** Processing the entire input prompt in one parallel pass to populate attention state and emit the first token. **Formal:** Parallel matrix-matrix (`GEMM`) forward pass over `N` prompt tokens computing `K` and `V` projections for every transformer layer. | Assuming long prompts are slow because of sequential loops—prefill is **compute-bound** on Tensor Cores and scales far better per token than generation, up until attention (`O(N²)`) saturates FLOPs. |
| **Decode Phase** | **Plain English:** Generating output tokens one at a time, feeding each newly sampled token back in to produce the next. **Formal:** Sequential matrix-vector (`GEMV`) steps where batch-1 token generation reads all model weights plus the growing KV cache from GPU High-Bandwidth Memory (HBM) per token. | Treating 1,000 input tokens and 1,000 output tokens as equal latency—1,000 output tokens require **1,000 full HBM weight sweeps**, making decode **memory-bandwidth-bound** and 3–5× more expensive per token. |
| **Arithmetic Intensity** | **Plain English:** How many math operations the GPU performs for every byte it hauls out of memory. **Formal:** Ratio `FLOPs / Bytes_Transferred` relative to a GPU's ridge point (`Peak_FLOPs / Peak_HBM_Bandwidth`, ~`295 FLOPs/byte` on an NVIDIA H100 SXM in BF16). | Optimizing model FLOPs when batch size is small—below ~295 tokens in flight, Tensor Cores sit idle waiting on HBM wires. |
| **KV Cache** | **Plain English:** Saved Key and Value vectors for all prior tokens so the model does not recompute past tokens' representations during decode. **Formal:** Per-layer GPU HBM tensor storing `K, V ∈ ℝ^(seq_len × kv_heads × head_dim)` across `L` layers (`2 × L × H_kv × D_head × bytes × seq_len`). | Forgetting KV cache HBM pressure—even with Grouped-Query Attention (GQA), 64 concurrent 100K-token agent sessions consume tens of gigabytes of HBM and trigger request preemption. |
| **PagedAttention & vLLM APC** | **Plain English:** Splitting KV memory into fixed-size virtual pages and indexing full pages by a chained prefix hash for cross-turn reuse. **Formal:** vLLM block-table indirection (`arXiv:2309.06180`) paired with **Automatic Prefix Caching (APC)** hashing `(parent_block_hash, block_token_ids, extra_keys)`. | Allocating contiguous `max_context` buffers (60–80% HBM waste) or mutating *any* early token, which changes every downstream chained block hash. |
| **RadixAttention** | **Plain English:** Storing variable-length token prefixes and their physical KV pages in an LRU radix tree (prefix trie) across requests—without fixed-block cryptographic hash chaining. **Formal:** SGLang tree-structured KV cache (`arXiv:2312.07104`) splitting/merging radix edges on token-ID sequences and evicting cold leaves via LRU. | Assuming non-matching middle tokens still share suffix KV pages—causal RoPE positions mean divergence at token `k` still forces recomputation from `k` onward. |
| **Constrained Decoding** | **Plain English:** Applying a live stencil over the model's 100K+ vocabulary at each step so syntactically illegal next tokens cannot be picked. **Formal:** Compiling a regular expression or Context-Free Grammar (CFG) into a Pushdown Automaton / FSM bitmask enforcing `logits[disallowed] = -∞` prior to `softmax`. | Confusing *schema compliance* with *factual grounding*—when the model wants to abstain or explain uncertainty, the mask forces it to pick the highest-logit valid JSON token instead. |
| **Stop Reason (`stop_reason`)** | **Plain English:** The explicit enum returned by the inference server explaining *why* decode halted. **Formal:** Terminal state transition (`end_turn`/`stop`, `tool_use`/`tool_calls`, `max_tokens`/`length`, `stop_sequence`, `refusal`/`content_filter`). | Checking `if response.tool_calls:` without checking `stop_reason == "max_tokens"` first—truncated tool calls silently pass partial arguments downstream. |
| **Interleaved Thinking** | **Plain English:** Dedicated scratchpad reasoning tokens emitted *between* tool results and subsequent tool calls inside a single user request. **Formal:** Distinct `thinking` content blocks (often accompanied by a cryptographic `signature` or encrypted reasoning state) interleaved into the assistant trajectory. | Dropping `thinking` blocks when appending `tool_result`—models trained with interleaved RL lose their latent plan and either degrade sharply on tool benchmarks or reject the request. |

---

## GPU Inference Physics: Prefill, Decode, KV Cache & Prefix Caching

### 1 · In one line
🟢 **Do this (`✅ Canonical`):** **Structure every agent prompt as an immutable, byte-identical prefix (`Canonical Sorted Tools -> Static System -> Append-Only History`) so multi-turn agent loops hit GPU prefix KV caches instead of paying full prefill compute and input-token billing on every turn.**

### 2 · 🌍 Real-world analogy
> Think of an assembly-line stamping press vs. a warehouse forklift. **Prefill** is feeding a stack of 64 steel sheets into a hydraulic press in a single stroke—the press works at 100% mechanical capacity. **Decode** is sending a forklift across a giant warehouse to fetch a 140-ton die, stamp **one** tiny washer, put the die back, and repeat 500 times for 500 washers. **Prefix caching** means keeping all completed sub-assemblies stacked on numbered pallets by exact part sequence; swap a single bolt on pallet #1 and every downstream pallet has to be melted down and re-stamped.

### 3 · The problem it solves
An autonomous coding or research agent rarely makes one LLM call—it executes 10 to 40 sequential turns where history grows monotonically (`10K -> 15K -> 22K -> ... -> 80K` tokens). Without KV prefix reuse, cumulative prefill tokens scale quadratically with turn count (`∑_{t=1}^{T} N_t ≈ O(T²)`):

| Naive agent prompt habit | Production cost in a 20-turn, 40K-token average loop |
|---|---|
| **Prepending `Current time: 2026-11-26T12:10:35.402Z` on line 1 of the system prompt** | Busts KV block `0` on **every single turn**; 0% prefix cache hit rate; ~800K uncached input tokens billed instead of ~80K fresh + ~720K cached (up to **5–8× higher API bill** and **4–10× worse TTFT**). |
| **Building `tools=[...]` from a Python `set` or un-sorted dynamic plugin registry** | Non-deterministic tool ordering invalidates KV cache from the tool-definition block (~token 500) onward across worker processes. |
| **Rewriting or summarizing Turn 2 while running Turn 14 ("rolling window truncation")** | Shifts token offsets for Turns 3–13, destroying the entire historical KV prefix on *every* step instead of compacting once at an 80% watermark. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint (Roofline Physics & Causal Attention):** An NVIDIA H100 SXM delivers ~`989 TFLOP/s` of BF16 matrix math over ~`3.35 TB/s` of HBM3 bandwidth—a ridge point of `989 × 10¹² / (3.35 × 10¹²) ≈ 295 FLOPs/byte`. A linear weight matrix `W ∈ ℝ^(d × d)` (`2d²` bytes in BF16) multiplied by `B` tokens performs `2 B d²` FLOPs, giving arithmetic intensity `2 B d² / (2 d²) = B` FLOPs/byte (ignoring KV reads). During **Prefill** (`B = 8,192` tokens), intensity exceeds `295` and saturates Tensor Cores. During single-stream **Decode** (`B = 1` token), intensity is ~`1 FLOP/byte`—the GPU spends >99% of wall time streaming weights and KV tensors out of HBM! Meanwhile, KV cache memory per token is:
  `bytes_per_token = 2 (K & V) × layers × kv_heads × head_dim × precision_bytes`
  For a Llama-3-70B-class GQA architecture (`80` layers, `8` KV heads, `128` head dim, `2` bytes BF16), each token occupies `2 × 80 × 8 × 128 × 2 = 327,680 bytes ≈ 320 KB`. A single 100K-token agent trajectory occupies **~30.5 GB of HBM**—nearly 40% of an 80 GB H100!
- **The invariant (Causal Prefix Equivalence):** **Under causal self-attention (`mask[i, j] = -∞` for `j > i`) with deterministic positional encodings (RoPE), the `K` and `V` tensors of block `b` (`tokens[0 : (b+1)·block_size]`) are a pure mathematical function of the exact token ID sequence `tokens[0 : (b+1)·block_size]` and model weights.**
- **Why prefix KV reuse is legal (two distinct engine architectures):** Because token `i` never attends to token `j > i`, appending new `tool_result` tokens at the tail of an agent conversation never alters the `K, V` projections of earlier positions. Production engines exploit this invariant in two distinct ways:
  1. **vLLM Automatic Prefix Caching (APC):** Slices KV memory into fixed-size **PagedAttention** blocks (`16` or `64` tokens) and indexes each full block in a hash table keyed by a chained hash `H_b = Hash(H_{b-1}, block_b_token_ids, extra_keys)`.
  2. **SGLang RadixAttention:** Maintains an explicit **radix tree (compressed trie)** directly over token-ID sequences pointing to physical KV pages (no SHA-256 block-hash chaining required), splitting tree edges where prompts diverge and evicting unreferenced leaf subtrees via LRU when HBM fills.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    T0["Prefix Layer 1: Sorted Tools<br/>Block/Edge 0 (CACHE HIT)"] --> T1["Prefix Layer 2: Static System<br/>Block/Edge 1 (CACHE HIT)"]
    T1 --> T2["Turn 1 User + Tool Call<br/>Block/Edge 2 (CACHE HIT)"]
    T2 --> T3["Turn 2 Tool Result (NEW)<br/>Uncached Suffix (MISS -> Prefill)"]
    T1 -. "Other Session (Edited System)" .-> T2B["Alt System + Session<br/>Reuses Tools Only!"]
    T3 --> DEC["Autoregressive Decode<br/>Reads Cached + New KV Pages"]
```

Inside modern serving engines and commercial APIs, four details govern whether your agent hits or misses the cache:
1. **Tokenization & Alignment:** Incoming messages + tool schemas render through a chat template into flat `token_ids`. In hash-based **vLLM APC**, only full `block_size` pages are hashed; in tree-based **SGLang RadixAttention**, edges match arbitrary token-prefix boundaries aligned to page granularity.
2. **Causal Position Disambiguation:** Chaining parent block hashes in vLLM APC (or walking from the radix root in SGLang) guarantees that an identical 64-token paragraph appearing at position `512` vs. position `1024`—which carries different RoPE rotary angles and different causal histories—never falsely aliases.
3. **Suffix-Only Prefill:** Matched prefix KV pages map straight into the request's block table in microseconds; **only the uncached suffix** `tokens[matched_len : total_len]` enters the compute-bound GPU prefill kernel before decode begins.
4. **Provider Render Order & Billing (`Tools → System → Messages`):** Anthropic renders prompt prefixes in strict **`tools` → `system` → `messages`** order (supporting up to 4 explicit `cache_control: {"type": "ephemeral"}` breakpoints or automatic caching; `cache_read` costs **0.10×** base input price, while 5-minute `cache_creation` writes cost **1.25×**). Consequently, **editing `system` preserves your cached `tools` prefix, whereas adding/reordering a single tool invalidates `tools`, `system`, AND all `messages`!** OpenAI caches prefixes automatically in `128`-token increments above `1,024` tokens, routing matching prefixes to sticky replicas.

### 6 · 💻 Concrete Example (`🔴 Naive Cache-Busting Prompt` vs. `🟢 Prefix-Stable Block Cache Simulator`)

```python
# fragment
# 🔴 Buggy / Naive: busts KV block 0 on every turn AND scrambles tool key order
def build_naive_agent_payload(user_goal: str, registered_tools: set, history: list) -> dict:
    # 1. Millisecond timestamp at byte 0 invalidates 100% of downstream KV blocks!
    system_text = f"Current UTC time: {datetime.utcnow().isoformat()}\nYou are a Staff SRE agent."
    # 2. Iterating over a set randomizes tool order across Python hash seeds / restarts
    tools_list = [tool.to_dict() for tool in registered_tools]
    return {"system": system_text, "tools": tools_list, "messages": history}
```

```python
# 🟢 Production-Grade & Complete: canonical serialization + chained KV block cache simulator
from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass, field
from typing import Any, Dict, List, Tuple


@dataclass(frozen=True)
class CacheTurnMetrics:
    turn_number: int
    total_blocks: int
    cached_blocks: int
    computed_blocks: int
    hit_rate_pct: float
    effective_cost_units: float


class ChainedKVBlockCache:
    """Simulates vLLM APC chained block-hash prefix caching over fixed-size token pages."""

    def __init__(self, chars_per_block: int = 64) -> None:
        self.chars_per_block = chars_per_block
        self.resident_block_hashes: set[str] = set()

    def _chunk_and_chain_hashes(self, serialized_prompt: str) -> List[str]:
        chained_hashes: List[str] = []
        parent_digest = "ROOT_SEED_V1"
        limit = (len(serialized_prompt) // self.chars_per_block) * self.chars_per_block
        for start_idx in range(0, limit, self.chars_per_block):
            block_slice = serialized_prompt[start_idx : start_idx + self.chars_per_block]
            digest_input = f"{parent_digest}|{block_slice}".encode("utf-8")
            current_digest = hashlib.sha256(digest_input).hexdigest()[:16]
            chained_hashes.append(current_digest)
            parent_digest = current_digest
        return chained_hashes

    def run_prefill(self, turn_number: int, serialized_prompt: str) -> CacheTurnMetrics:
        block_hashes = self._chunk_and_chain_hashes(serialized_prompt)
        cached_count = 0
        # Prefix cache must match contiguously from block 0; first miss invalidates suffix
        for block_digest in block_hashes:
            if block_digest in self.resident_block_hashes:
                cached_count += 1
            else:
                break
        for block_digest in block_hashes:
            self.resident_block_hashes.add(block_digest)

        total_count = len(block_hashes)
        computed_count = total_count - cached_count
        hit_pct = round((cached_count / total_count) * 100.0, 1) if total_count else 0.0
        # Anthropic 5-min ephemeral billing: cache_read = 0.10x, cache_creation write = 1.25x
        cost_units = round(cached_count * 0.10 + computed_count * 1.25, 2)
        return CacheTurnMetrics(
            turn_number=turn_number,
            total_blocks=total_count,
            cached_blocks=cached_count,
            computed_blocks=computed_count,
            hit_rate_pct=hit_pct,
            effective_cost_units=cost_units,
        )


def serialize_prefix_stable_prompt(
    static_system_prompt: str,
    tools_by_name: Dict[str, Dict[str, Any]],
    append_only_messages: List[Dict[str, Any]],
) -> str:
    sorted_tools = [tools_by_name[name] for name in sorted(tools_by_name.keys())]
    # Mirrors Anthropic's exact Tools -> System -> Messages wire cache hierarchy
    canonical_envelope = {
        "1_tools": sorted_tools,
        "2_system": static_system_prompt,
        "3_messages": append_only_messages,
    }
    # sort_keys=True + compact separators guarantee deterministic byte-for-byte prefixes
    return json.dumps(canonical_envelope, sort_keys=True, separators=(",", ":"))


if __name__ == "__main__":
    kv_cache = ChainedKVBlockCache(chars_per_block=64)
    system_rules = (
        "You are an SRE incident triage agent. Follow runbooks strictly and never "
        "mutate production state without explicit read-only verification first."
    )
    tool_registry = {
        "query_metrics": {"name": "query_metrics", "params": {"service": "string"}},
        "read_logs": {"name": "read_logs", "params": {"service": "string", "limit": "int"}},
    }
    trajectory: List[Dict[str, Any]] = [
        {"role": "user", "content": "Investigate elevated 502 errors on checkout-api. Current date: 2026-11-26."}
    ]

    turn1_metrics = kv_cache.run_prefill(
        1, serialize_prefix_stable_prompt(system_rules, tool_registry, trajectory)
    )
    trajectory.append({"role": "assistant", "tool_use": {"name": "query_metrics", "service": "checkout-api"}})
    trajectory.append({"role": "tool", "content": "p99_latency_ms=4200, error_rate=0.084, upstream_timeouts=91"})
    turn2_metrics = kv_cache.run_prefill(
        2, serialize_prefix_stable_prompt(system_rules, tool_registry, trajectory)
    )
    trajectory.append({"role": "assistant", "tool_use": {"name": "read_logs", "service": "checkout-api", "limit": 20}})
    trajectory.append({"role": "tool", "content": "PoolExhaustedError: max_connections=50 reached on RDS replica-2"})
    turn3_metrics = kv_cache.run_prefill(
        3, serialize_prefix_stable_prompt(system_rules, tool_registry, trajectory)
    )

    for metric in (turn1_metrics, turn2_metrics, turn3_metrics):
        print(metric)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

Notice where the dynamic date (`Current date: 2026-11-26`) was placed in the `🟢` code above: at the **tail** of the initial `user` message rather than inside `system_rules`, preserving cross-session reuse of `1_tools + 2_system` and 100% intra-session prefix reuse across Turns 1–3 (even accounting for the `1.25×` ephemeral cache-write fee):

| Turn | Appended Payload | `total_blocks` (`64 B`) | `cached_blocks` (`0.10×`) | `computed_blocks` (`1.25×`) | `hit_rate_pct` | `effective_cost_units` (vs. `1.0×` uncached) | Why this transition holds |
|---:|---|---:|---:|---:|---:|---|
| **1** | Sorted `1_tools` + `2_system` + initial `user` prompt | `6` | `0` | `6` | `0.0%` | `7.50` (vs. `6.0`) | Cold write pays `1.25×` once to populate chained hashes `0..5` (`384 B` of `408 B`). |
| **2** | Append `assistant(query_metrics)` + `tool` result | `9` | `6` | `3` | `66.7%` | `4.35` (vs. `9.0`) | All `6` full blocks (`0..5`) hit at `0.10×`; only `3` new suffix blocks (`6..8`) write at `1.25×`! |
| **3** | Append `assistant(read_logs)` + `tool` result | `11` | `9` | `2` | `81.8%` | `3.40` (vs. `11.0`) | Blocks `0..8` (`576 B`) read from HBM at `0.10×`; break-even passed on Turn 2 and approaches ~`75–85%` net savings by Turn 10! |

### 8 · ⚠️ Caveats & production gotchas
- **Dynamic MCP tool injection mid-session busts the whole history:** Because `tools` sits at layer `1_tools` (**ahead** of `system` and `messages`), dynamically adding or removing tool schemas on Turn 5 invalidates `tools`, `system`, **and** Turns 1–4! Keep the active tool list static per session, or use Anthropic's **Tool Search Tool (`defer_loading: true`)** / subagent delegation so deferred MCP schemas load on demand without busting the root tool prefix.
- **TTL eviction during human-in-the-loop pauses:** Ephemeral KV caches typically expire after **5 minutes** of inactivity (with optional 1-hour extended cache tiers on supported providers). If an agent pauses 8 minutes waiting for human approval, the next turn pays a full cache-write prefill again.
- **Load-balancer prefix affinity:** In self-hosted multi-replica vLLM/SGLang clusters, round-robin routing scatters turns across GPUs that do not share HBM. Use **prefix-aware consistent hashing** (e.g., SGLang Router / vLLM production-stack router or LMCache KV offloading) so sessions stick to warm replicas.

### 9 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Sending fewer input tokens by trimming old messages every turn saves money."* | Trimming Turn 1 on every step shifts every subsequent token index, turning 90%-discounted `cache_read` tokens into 100%-priced uncached tokens—costing **more** money and latency than append-only growth! |
| *"Batching speeds up a single user's token streaming speed."* | Continuous batching increases *cluster throughput* (tokens/sec across users) by amortizing HBM weight reads across `B` requests, slightly *increasing* per-token inter-token latency (ITL) once compute saturates. |
| *"Prefix caching is lossy or approximate like semantic caching."* | GPU KV prefix caching is **mathematically exact** (up to tiny floating-point GEMM tile non-determinism); semantic caching returns canned answers via embedding similarity and is completely unrelated. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use prefix-stable prompt engineering everywhere:** Multi-turn tool loops, coding harnesses, RAG pipelines with shared system corpora, and high-QPS batch evaluators sharing few-shot rubrics.
- **🚫 Avoid breaking prefix stability with:** Per-turn RAG injections jammed into `system` messages (append retrieved chunks as `tool_result` or late `user` context blocks instead) or per-turn tool-list pruning.
- **⚖️ What you pay:** Keeping the full static toolset in the prefix consumes a fixed baseline of cached tokens per turn (cheap at 0.1× read cost, provided tool count stays clean enough to avoid model tool-selection confusion—see `04-model-context-protocol-mcp-and-connectors.md`).

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it live:** Log `response.usage.cache_read_input_tokens` and `cache_creation_input_tokens` (Anthropic) or `usage.prompt_tokens_details.cached_tokens` (OpenAI) on every turn. Alert in OpenTelemetry whenever `turn_index >= 2` and `cached_tokens / input_tokens < 0.70`—you almost certainly introduced a non-deterministic field in your tool or system serializer. On self-hosted vLLM, scrape Prometheus `vllm:prefix_cache_hits` / `vllm:prefix_cache_queries` counters (note: metric names carry or omit `_total` depending on vLLM v0.x vs. v1 Prometheus exporter configuration).
- **Primary references:**
  - Kwon et al., [*Efficient Memory Management for Large Language Model Serving with PagedAttention* (`arXiv:2309.06180`)](https://arxiv.org/abs/2309.06180) — establishes virtual-memory block tables for KV caches in vLLM.
  - Zheng et al., [*SGLang: Efficient Execution of Structured Language Model Programs* (`arXiv:2312.07104`)](https://arxiv.org/abs/2312.07104) — introduces RadixAttention automatic tree-based KV reuse across multi-turn programs.
  - [Anthropic Prompt Caching Documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) & [OpenAI Prompt Caching Guide](https://platform.openai.com/docs/guides/prompt-caching) — breakpoint ordering, minimum token thresholds, and TTL rules.

---

## Structured Outputs & Constrained Decoding Internals

### 1 · In one line
🟢 **Do this (`✅ Canonical`):** **Use constrained decoding (`strict: true` / CFG token masks) to eliminate syntax parse errors at the wire boundary, while designing schemas with reasoning fields *first*, explicit nullable/abstention escape hatches, and zero reliance on grammar masks for factual truth.**

### 2 · 🌍 Real-world analogy
> Constrained decoding is like typing on an **ATM keypad while entering a 4-digit PIN**: the physical letter keys (`A–Z`) are electrically disconnected (`-∞`), so it is *mechanically impossible* to type `"HELLO"` instead of 4 digits. Yet disconnecting the letter keys does nothing to guarantee that the 4 digits you press are actually *your* PIN! Worse, if the ATM screen has no `"Cancel"` button (`null` / `"UNKNOWN"` enum), a confused user is forced to mash *some* 4-digit number just to exit the screen.

### 3 · The problem it solves
Before logit-level grammar masking, "JSON mode" meant begging the model in prose (*"Respond ONLY in valid JSON, no markdown backticks!"*) and running regex extraction + LLM-retry loops whenever a stray unescaped quote, trailing comma, or missing required field broke `json.loads`:

| Naive / unconstrained approach | Production failure mode |
|---|---|
| **Prompt-only JSON + `json.loads()` retry loop** | Tail-latency p99 explodes (`2–3×` decode time on retries); unescaped newlines inside code/SQL arguments still slip through under long-context distraction. |
| **Putting `is_approved: bool` as the first JSON key before `rationale: str`** | Autoregressive causal locking: once token `"true"` is sampled at index 4, the model spends the next 150 tokens *rationalizing* its premature boolean choice instead of reasoning toward a conclusion! |
| **Dynamic per-request JSON schemas with 400-branch `anyOf` unions** | Cold-start CFG-to-automaton compilation stalls the inference thread for hundreds of milliseconds to seconds before token `0` can be sampled. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint (Subword Tokenization vs. Character Grammars):** JSON Schema defines valid strings at the *character* level, whereas LLMs emit *subword BPE tokens* from a vocabulary `|V| ≈ 100,000–200,000` where a single token like `'": ['` advances multiple JSON parser states simultaneously, and whitespace/escaped Unicode sequences have dozens of valid tokenizations. Naively running a full CFG parser across all `128,000` vocabulary tokens at every `15 ms` decode step would stall the GPU!
- **The invariant (Prefix-Viable Automaton Masking):** **At every decode step `t` in parser state `S_t`, token `id ∈ V` is unmasked (`mask[id] = 0`) if and only if concatenating `detokenize(id)` to the generated byte buffer admits at least one valid completion reaching an accepting state of the compiled JSON Schema grammar; otherwise `logits[id] = -∞`.**
- **How `xgrammar` and `outlines` make this `< 50 μs` per step:** Context-independent tokens (whose validity depends only on the current FSM lexical state, not the full pushdown nesting stack) account for >99% of checks and are precomputed into compact **32-bit packed vocabulary bitmasks** ahead of time. During decode, only context-dependent boundary tokens (`}`, `]`) consult the runtime Pushdown Automaton (PDA) stack, and when only one structural continuation is legal (e.g., `{"user_id":`), engines can fast-forward ("jump-forward decoding") deterministic constant tokens without running extra choices.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    JS["JSON Schema<br/>(strict: true)"] --> CFG["CFG / Pushdown<br/>Automaton Compiler"]
    CFG --> BM["Packed Bitmask Cache<br/>(State -> Valid Token IDs)"]
    DEC["Transformer Forward<br/>Raw Logits (vocab = 128K)"] --> ADD["Apply Token Mask:<br/>Disallowed Logits = -inf"]
    BM --> ADD
    ADD --> SM["Softmax:<br/>Renormalize Remaining Mass"]
    SM --> ADV["Sample Token +<br/>Advance PDA State"]
```

Notice what happens mathematically inside `Softmax` (`P(t_i) = exp(z_i) / ∑_{j ∈ Valid} exp(z_j)`):
- Suppose unconstrained raw probabilities at a required `"customer_id": ` field are `0.85` for `"null"` (because no customer ID appeared in the source email!) and `0.001` for `"cust_12345"`.
- If your JSON Schema typed `customer_id` as non-nullable `{"type": "string", "pattern": "^cust_[0-9]{5}$"}`, `"null"` receives `z = -∞` (`exp(-∞) = 0`).
- Softmax **renormalizes** the tiny `0.001` mass across matching digit tokens until it sums to `1.00`, *guaranteeing* that the model fabricates a plausible-looking `"cust_12345"` with 100% syntactic validity!

### 6 · 💻 Concrete Example (`🔴 Schema-Induced Hallucination` vs. `🟢 FSM Logit-Mask Engine & Safe Schema`)

```python
# fragment
# 🔴 Buggy / Naive: verdict precedes reasoning + no null/UNKNOWN escape hatch
BAD_TRIAGE_SCHEMA = {
    "type": "object",
    "properties": {
        "escalate_immediately": {"type": "boolean"},       # Sampled BEFORE reading/citing evidence!
        "matched_cve_id": {"type": "string"},              # Forces hallucinated CVE when none exists!
        "supporting_quote": {"type": "string"},
    },
    "required": ["escalate_immediately", "matched_cve_id", "supporting_quote"],
    "additionalProperties": False,
}
```

```python
# 🟢 Production-Grade & Complete: deterministic FSM token-mask engine + probability trace
from __future__ import annotations

import math
from dataclasses import dataclass
from typing import Dict, List, Set, Tuple


@dataclass(frozen=True)
class MaskedDecodeStep:
    step_index: int
    parser_state: str
    top_unconstrained_token: str
    top_unconstrained_prob: float
    allowed_tokens: Tuple[str, ...]
    sampled_token: str
    post_mask_prob: float


def softmax_from_logits(logits_by_token: Dict[str, float]) -> Dict[str, float]:
    finite_vals = [score for score in logits_by_token.values() if math.isfinite(score)]
    max_logit = max(finite_vals)
    exps = {
        tok: (math.exp(score - max_logit) if math.isfinite(score) else 0.0)
        for tok, score in logits_by_token.items()
    }
    total_mass = sum(exps.values())
    return {tok: val / total_mass for tok, val in exps.items()}


class SchemaFSMDecoder:
    """Minimal FSM constrained decoder demonstrating logit masking and mass renormalization."""

    def __init__(self, vocabulary: List[str], transitions: Dict[str, Dict[str, str]]) -> None:
        self.vocabulary = vocabulary
        self.transitions = transitions

    def decode_greedy(
        self, start_state: str, terminal_state: str, step_raw_logits: List[Dict[str, float]]
    ) -> Tuple[str, List[MaskedDecodeStep]]:
        current_state = start_state
        output_pieces: List[str] = []
        trace: List[MaskedDecodeStep] = []

        for step_idx, raw_logits in enumerate(step_raw_logits):
            raw_probs = softmax_from_logits(raw_logits)
            best_raw_tok = max(raw_probs, key=lambda key: raw_probs[key])

            valid_map = self.transitions[current_state]
            masked_logits = {
                tok: (raw_logits[tok] if tok in valid_map else -math.inf)
                for tok in self.vocabulary
            }
            masked_probs = softmax_from_logits(masked_logits)
            chosen_tok = max(masked_probs, key=lambda key: masked_probs[key])

            trace.append(
                MaskedDecodeStep(
                    step_index=step_idx,
                    parser_state=current_state,
                    top_unconstrained_token=best_raw_tok,
                    top_unconstrained_prob=round(raw_probs[best_raw_tok], 3),
                    allowed_tokens=tuple(sorted(valid_map.keys())),
                    sampled_token=chosen_tok,
                    post_mask_prob=round(masked_probs[chosen_tok], 3),
                )
            )
            output_pieces.append(chosen_tok)
            current_state = valid_map[chosen_tok]
            if current_state == terminal_state:
                break

        return "".join(output_pieces), trace


if __name__ == "__main__":
    vocab = ["```json\n", '{"evidence":', '"timeout",', '"cve":', "null}", '"CVE-2026-9999"}', "UNKNOWN"]
    # Safe schema FSM: evidence FIRST, and cve explicitly permits null} when absent!
    safe_fsm = {
        "S0_START": {'{"evidence":': "S1_EVIDENCE_VAL"},
        "S1_EVIDENCE_VAL": {'"timeout",': "S2_CVE_KEY"},
        "S2_CVE_KEY": {'"cve":': "S3_CVE_VAL"},
        "S3_CVE_VAL": {"null}": "S4_ACCEPT", '"CVE-2026-9999"}': "S4_ACCEPT"},
    }
    # Step 0 model wants markdown fence; Step 3 model strongly prefers null} (logit 4.0) over fake CVE (logit 0.5)
    raw_step_scores = [
        {"```json\n": 5.0, '{"evidence":': 3.2, '"timeout",': -2.0, '"cve":': -3.0, "null}": -4.0, '"CVE-2026-9999"}': -5.0, "UNKNOWN": -3.0},
        {"```json\n": -4.0, '{"evidence":': -3.0, '"timeout",': 4.5, '"cve":': -1.0, "null}": -3.0, '"CVE-2026-9999"}': -4.0, "UNKNOWN": -2.0},
        {"```json\n": -4.0, '{"evidence":': -3.0, '"timeout",': -2.0, '"cve":': 4.8, "null}": -3.0, '"CVE-2026-9999"}': -4.0, "UNKNOWN": -3.0},
        {"```json\n": -4.0, '{"evidence":': -4.0, '"timeout",': -3.0, '"cve":': -3.0, "null}": 4.0, '"CVE-2026-9999"}': 0.5, "UNKNOWN": 2.0},
    ]

    decoder = SchemaFSMDecoder(vocab, safe_fsm)
    rendered_json, step_trace = decoder.decode_greedy("S0_START", "S4_ACCEPT", raw_step_scores)
    print("Decoded JSON:", rendered_json)
    for row in step_trace:
        print(row)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

Compare Step 0 (where masking rescues broken Markdown fences cleanly) and Step 3 (where allowing `null}` preserves honest abstention; if `null}` were removed from `S3_CVE_VAL`, `"CVE-2026-9999"}` would jump from `0.026` raw probability to **`1.000`** post-mask probability!):

| Step | `parser_state` | Top Unconstrained Token (`prob`) | Allowed Tokens by FSM | Sampled Token (`post_mask_prob`) | Why this transition is valid |
|---:|---|---|---|---|---|
| **0** | `S0_START` | `` ```json\n `` (`0.857`) | `('{"evidence":',)` | `'{"evidence":'` (`1.000`) | Strips conversational Markdown wrapper without retrying. |
| **1** | `S1_EVIDENCE_VAL` | `'"timeout",'` (`0.993`) | `('"timeout",',)` | `'"timeout",'` (`1.000`) | Evidence extracted *before* downstream classification keys. |
| **2** | `S2_CVE_KEY` | `'"cve":'` (`0.997`) | `('"cve":',)` | `'"cve":'` (`1.000`) | Deterministic structural transition (`jump-forward` candidate). |
| **3** | `S3_CVE_VAL` | `'null}'` (`0.856`) | `('"CVE-2026-9999"}', 'null}')` | `'null}'` (`0.971`) | `"UNKNOWN"` (`0.116` raw) is masked out; nullable schema prevents forced CVE fabrication. |

### 8 · ⚠️ Caveats & production gotchas
- **First-request grammar compilation latency:** Providers compile your `response_format` / `strict: true` tool schema into a cached automaton keyed by schema hash. The **first** call with a newly generated schema can incur `200 ms – 3 s` of compilation overhead; mutating enum lists per user (e.g., stuffing a user's 200 folder names into a JSON Schema `enum` on every request!) triggers cold grammar compilation on **every single call**. Pass dynamic entity lists in the prompt context and validate in application code instead.
- **Provider-specific JSON Schema subset limits:** Allowed validation keywords depend on each provider's grammar compiler: OpenAI Structured Outputs now supports string `pattern`/`format`, numeric `minimum`/`maximum`/`multipleOf`, and array `minItems`/`maxItems`, whereas Anthropic's `strict: true` grammar subset remains narrower (rejecting numeric/array range bounds, recursive references, and lookaround/backreference regexes). Under the hood, intersecting automata causes **multiplicative** (`M × N`) product-state growth that compounds rapidly when stacking multiple simultaneous pattern/length constraints—keep structural types in JSON Schema and complex cross-field/domain invariants (`amount > 0`, `start_date < end_date`) in Pydantic/application validators.
- **"JSON Tax" on reasoning when `thinking` is disabled:** Forcing token `0` into `{` forbids chain-of-thought unless either (a) the model uses native `thinking` / reasoning tokens prior to output, or (b) your schema places a `scratchpad_reasoning: str` field first (`Tam et al., arXiv:2408.02442`).

### 9 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"`strict: true` makes tool calls safe to execute directly against SQL/production."* | `strict: true` guarantees `{"user_id": "usr_99", "action": "delete"}` parses as typed JSON—it does **zero** authorization, ownership, or semantic correctness validation. |
| *"Adding `optional` fields in `strict: true` means omitting them from `required`."* | OpenAI's strict compiler requires **every** property to appear in `required`, modeling optionality via nullable union types `{"type": ["string", "null"]}` so key transition order stays deterministic. |
| *"Grammar masking slows down every token by 20%."* | With compiled bitmasks (`xgrammar`), per-token GPU mask application takes microseconds (<1% decode overhead), and skipping constant JSON punctuation can actually *speed up* structured decode. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use constrained decoding when:** Emitting typed API/DB payloads, routing classifications, UI component props, or strict `tool_use` parameter envelopes.
- **🚫 Avoid / relax strict grammar when:** Generating large code diffs or multi-file Markdown documents inside JSON string fields—escaping thousands of `\"` and `\n` characters inside a JSON string adds token bloat and increases escaping-induced syntax errors inside the embedded code! Prefer raw fenced code blocks or line-oriented patch formats (`apply_patch`) for heavy code edits.
- **⚖️ What you pay:** Static schema compilation constraints, verbose nullable-field boilerplate, and silent semantic coercion if you forget `"UNKNOWN"` / `null` variants.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it live:** Measure cold vs. warm TTFT latency when changing one property name in a `strict: true` schema to observe the first-call grammar-compilation delta directly. On self-hosted vLLM v0.8+/v1, select the backend explicitly via `--structured-outputs-config.backend xgrammar` (which superseded legacy `--guided-decoding-backend`) and compare first-request vs. cached-schema request latency in trace spans.
- **Primary references:**
  - Dong et al., [*XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models* (`arXiv:2411.15100`)](https://arxiv.org/abs/2411.15100) — pushdown automaton byte-level bitmask splitting between context-independent and context-dependent tokens.
  - Willard & Louf, [*Efficient Guided Generation for Large Language Models* (`arXiv:2307.09702`)](https://arxiv.org/abs/2307.09702) — foundational `Outlines` finite-state machine indexing over subword vocabularies.
  - Tam et al., [*Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models* (`arXiv:2408.02442`)](https://arxiv.org/abs/2408.02442) — empirical quantification of reasoning degradation when format constraints suppress intermediate deliberation.

---

## Action Protocols: Native Tool Calling vs. ReAct vs. CodeAct & Interleaved Thinking

### 1 · In one line
🟠 **Depends (`✅ Canonical` default + `CodeAct` upgrade):** **Use native wire-level `tool_use`/`tool_result` with strict `stop_reason` checks and preserved `thinking` blocks for atomic API operations, and graduate to sandboxed `CodeAct` (executable Python/JS) whenever a task requires loops, joins, or data filtering across multiple tool outputs.**

### 2 · 🌍 Real-world analogy
> **ReAct text parsing** is shouting orders over a crackly walkie-talkie and listening for the codeword `"Observation:"`—until someone quotes an email containing the word `"Observation:"` and cuts your sentence in half. **Native `tool_use`** is filling out a barcoded requisition slip with a unique tracking number (`tool_use_id`). **CodeAct** is handing an analyst a locked spreadsheet terminal so they can filter 10,000 rows in one script instead of mailing 10,000 individual requisition slips back and forth.

### 3 · The problem it solves
Early agent loops (`2022–2023` string-based ReAct) concatenated `"Thought: ... Action: search[foo]"` and set `stop=["Observation:"]`. Three production failure classes forced the migration to native wire framing and executable code actions:

| Action paradigm | How it works on the wire | Where it breaks or wins in production |
|---|---|---|
| **1. String ReAct (`Thought / Action / Observation`)** | Raw text prompt + regex parser + `stop=["Observation:"]` | **Fragile:** Prompt-injected `"Observation:"` strings in user data prematurely halt generation; multi-argument escaping fails constantly; no native parallel call IDs. |
| **2. Native JSON `tool_use` / `tool_result`** | Special control tokens (`<\|python_tag\|>`, `<tool_call>`) trained via RL + FSM schema masking + paired `tool_use_id` | **Reliable for 1–8 discrete calls:** Typed, parallelizable, cleanly separated from user text—but **chatty** when looping over 50 items (`50` round-trips polluting the context window). |
| **3. `CodeAct` (Executable Python / JS)** | Model emits executable code run inside an isolated container/V8 isolate exposing typed SDK bindings (`arXiv:2402.01030`) | **Compositional:** Loops, conditionals, retries, and `pandas`/`jq` aggregation execute in **1 LLM turn** without dumping intermediate 2 MB arrays into token RAM—at the cost of mandatory sandboxing. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint (Round-Trip Token & Latency Amplification):** If an agent must inspect 30 GitHub PRs and summarize the 3 with failing CI, JSON `tool_use` either fires 30 sequential turns (`30 × 2.5 s = 75 s` + 30 full context prefills) or dumps 30 raw PR payloads into the context window. `CodeAct` writes a 12-line `asyncio.gather` Python loop inside a sandbox and prints *only* the 3 failing PR summaries (`400` tokens) back to `stdout`.
- **The invariant (Bijective Tool-Turn Pairing & Cryptographic Thinking Continuity):** **Every `assistant` message ending with `stop_reason == "tool_use"` containing `K` `tool_use` blocks `(id_1, ..., id_K)` must be immediately followed by a `tool_result` frame supplying exactly `(id_1, ..., id_K)` before the next model invocation, and any preceding `thinking` block (plus its cryptographic `signature` / encrypted item) in that `assistant` turn must be replayed unmodified.**
- **Why `stop_reason` checking and `thinking` replay are non-negotiable:**
  1. **`max_tokens` truncation hazard:** When output generation hits `max_tokens` mid-tool-call, the wire response still contains partial `tool_use` metadata or half-streamed JSON, with `stop_reason == "max_tokens"` (Anthropic) or `finish_reason == "length"` (OpenAI). Executing that call runs corrupted or missing arguments!
  2. **Signed Interleaved Thinking:** Frontier reasoning models—specifically **Claude 4+** (introduced via beta header `interleaved-thinking-2025-05-14`; note that Claude 3.7 Sonnet supported pre-response extended thinking, *not* interleaved thinking across tool results) and OpenAI o-series / GPT-5 encrypted reasoning items—interleave `thinking` blocks *between* tool results (`User -> Thinking_1 -> ToolCall_1 -> ToolResult_1 -> Thinking_2 -> ToolCall_2`). Anthropic attaches a cryptographic `signature` to `thinking` blocks to verify nobody tampered with the model's latent chain-of-thought; stripping or altering `thinking` blocks mid-tool-loop discards the model's active hypothesis tree or triggers `400` signature validation errors.

### 5 · 🏗️ How it works internally

```mermaid
sequenceDiagram
    participant Host as "Agent Host Harness"
    participant LLM as "Inference Server"
    participant Tools as "Parallel Tool / Sandbox Pool"

    Host->>LLM: "messages: [User] + thinking_budget"
    LLM-->>Host: "stop_reason='tool_use'<br/>content=[thinking(sig), tool_use(id1), tool_use(id2)]"
    Host->>Host: "Guard: stop_reason != 'max_tokens'"
    Host->>Tools: "Parallel fan-out: exec id1 + exec id2"
    Tools-->>Host: "res1 (ok), res2 (is_error=True)"
    Host->>LLM: "Replay unmodified assistant: thinking + id1 + id2<br/>and user: tool_result id1 + tool_result id2"
    LLM-->>Host: "stop_reason='end_turn'<br/>content=[thinking(sig2), text(final_answer)]"
```

Notice three critical wire-level mechanics in that sequence:
1. **Parallel Fan-Out, Single Barrier Frame:** When the model emits `[tool_use(id1), tool_use(id2)]` in one assistant message, do **not** append `tool_result(id1)` followed by a new LLM turn before `id2` finishes! Both results must be coalesced into the **single** immediately following message (`role: "user"` list of `tool_result` blocks in Anthropic; contiguous `role: "tool"` messages matching `tool_call_id`s in OpenAI), or the API returns `400 Bad Request`.
2. **Domain Errors Stay Inside `tool_result` (`is_error: true`):** If `exec(id2)` hits a `404` or invalid SQL column, catch the exception in the harness and return a `tool_result` block with `is_error=True` and a concise diagnostic message so `Thinking_2` can self-correct on the next turn instead of crashing the worker process.
3. **`max_tokens` Includes `thinking` Budget:** If `max_tokens = 4,096` and the model spends `3,950` tokens inside its `thinking` block, only `146` tokens remain to serialize the `tool_use` JSON—causing instant truncation on large file edits! Size `max_tokens` strictly above `thinking_budget + max_expected_tool_payload`.

### 6 · 💻 Concrete Example (`🔴 Truncation & Replay Bugs` vs. `🟢 Production Wire-Protocol Loop`)

```python
# fragment
# 🔴 Buggy / Naive: three production-breaking protocol bugs in 9 lines
async def buggy_tool_turn(llm_client, history: list) -> list:
    response = await llm_client.generate(history, max_tokens=2048)
    # BUG 1: Never checks response.stop_reason == "max_tokens" (executes half-cut tool args!)
    # BUG 2: Strips `thinking` blocks when appending assistant message -> loses latent reasoning!
    only_calls = [blk for blk in response.content if blk["type"] == "tool_use"]
    history.append({"role": "assistant", "content": only_calls})
    for call in only_calls:
        # BUG 3: Sequential execution + uncaught tool exception aborts sibling tool_results!
        output = await dispatch_tool(call["name"], call["input"])
        history.append({"role": "user", "content": [{"type": "tool_result", "tool_use_id": call["id"], "content": output}]})
    return history
```

```python
# 🟢 Production-Grade & Complete: stop_reason guard + signed thinking replay + parallel barrier
from __future__ import annotations

import asyncio
from dataclasses import dataclass
from typing import Any, Callable, Coroutine, Dict, List


class TruncatedGenerationError(RuntimeError):
    """Raised when stop_reason=='max_tokens' cuts off a thinking or tool_use payload."""


@dataclass(frozen=True)
class LLMResponseFrame:
    stop_reason: str  # "tool_use" | "end_turn" | "max_tokens"
    content_blocks: List[Dict[str, Any]]


ToolCallable = Callable[[Dict[str, Any]], Coroutine[Any, Any, str]]


async def execute_single_tool_safely(
    tool_block: Dict[str, Any], registry: Dict[str, ToolCallable]
) -> Dict[str, Any]:
    tool_id = tool_block["id"]
    tool_name = tool_block["name"]
    handler = registry.get(tool_name)
    if handler is None:
        return {
            "type": "tool_result",
            "tool_use_id": tool_id,
            "is_error": True,
            "content": f"Unknown tool '{tool_name}'. Available: {sorted(registry.keys())}",
        }
    try:
        result_text = await handler(tool_block["input"])
        return {
            "type": "tool_result",
            "tool_use_id": tool_id,
            "is_error": False,
            "content": result_text,
        }
    except Exception as exc:  # Domain/runtime errors feed back to the model for self-repair
        return {
            "type": "tool_result",
            "tool_use_id": tool_id,
            "is_error": True,
            "content": f"{type(exc).__name__}: {exc}",
        }


async def run_protocol_safe_agent(
    mock_frames: List[LLMResponseFrame],
    tool_registry: Dict[str, ToolCallable],
    initial_user_prompt: str,
) -> List[Dict[str, Any]]:
    transcript: List[Dict[str, Any]] = [{"role": "user", "content": initial_user_prompt}]

    for turn_idx, frame in enumerate(mock_frames, start=1):
        if frame.stop_reason == "max_tokens":
            raise TruncatedGenerationError(
                f"Turn {turn_idx} hit max_tokens; refusing to execute potentially truncated tool_use."
            )

        # Replay FULL assistant content unmodified (preserving thinking + signature + tool_use)
        transcript.append({"role": "assistant", "content": frame.content_blocks})

        if frame.stop_reason == "end_turn":
            return transcript

        if frame.stop_reason == "tool_use":
            tool_calls = [blk for blk in frame.content_blocks if blk["type"] == "tool_use"]
            # Parallel fan-out, single coalesced tool_result frame preserving exact ID bijections
            tool_results = await asyncio.gather(
                *(execute_single_tool_safely(call, tool_registry) for call in tool_calls)
            )
            transcript.append({"role": "user", "content": list(tool_results)})

    return transcript


async def _demo_main() -> None:
    async def fetch_order(args: Dict[str, Any]) -> str:
        if args["order_id"] == "ORD-404":
            raise KeyError("Order ORD-404 not found in primary ledger")
        return f"Order {args['order_id']}: status=SHIPPED, total_usd=149.00"

    frames = [
        LLMResponseFrame(
            stop_reason="tool_use",
            content_blocks=[
                {"type": "thinking", "thinking": "Check both orders in parallel.", "signature": "sig_9f2a"},
                {"type": "tool_use", "id": "call_01", "name": "fetch_order", "input": {"order_id": "ORD-100"}},
                {"type": "tool_use", "id": "call_02", "name": "fetch_order", "input": {"order_id": "ORD-404"}},
            ],
        ),
        LLMResponseFrame(
            stop_reason="end_turn",
            content_blocks=[
                {"type": "thinking", "thinking": "ORD-100 shipped; ORD-404 missing. Report both.", "signature": "sig_7c4b"},
                {"type": "text", "text": "ORD-100 is SHIPPED ($149.00); ORD-404 was not found in the ledger."},
            ],
        ),
    ]

    final_history = await run_protocol_safe_agent(
        frames, {"fetch_order": fetch_order}, "Check status of ORD-100 and ORD-404."
    )
    for idx, msg in enumerate(final_history):
        print(f"Msg {idx} ({msg['role']}): {len(msg['content']) if isinstance(msg['content'], list) else 1} block(s)")


if __name__ == "__main__":
    asyncio.run(_demo_main())
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

Trace how `final_history` evolves across the two LLM frames above:

| `transcript` Index | Role | Wire Blocks Stored | Runtime Invariant Preserved |
|---:|---|---|---|
| **0** | `user` | `"Check status of ORD-100 and ORD-404."` | Clean session root. |
| **1** | `assistant` | `[thinking(sig_9f2a), tool_use(call_01), tool_use(call_02)]` | `stop_reason != "max_tokens"` verified first; `thinking` + `signature` kept intact. |
| **2** | `user` | `[tool_result(call_01, is_error=False), tool_result(call_02, is_error=True)]` | Both parallel calls settle into **one** message; `KeyError` on `ORD-404` converted to `is_error=True` instead of aborting `call_01`. |
| **3** | `assistant` | `[thinking(sig_7c4b), text("ORD-100 is SHIPPED...")]` | Interleaved `thinking` sees `sig_9f2a` + structured error and synthesizes accurate answer (`end_turn`). |

### 8 · ⚠️ Caveats & production gotchas
- **Parallel tool calls + stateful side effects:** Models sometimes emit two parallel mutations that conflict (e.g., two `edit_file` calls with overlapping line numbers on the same file, or `create_branch` + `commit_file` in parallel assuming sequential ordering). Either execute mutating tools sequentially in declaration order on the same resource lock, or disable parallel tool calls (`disable_parallel_tool_use=True` / `parallel_tool_calls=False`) for non-commutative state mutations.
- **`CodeAct` security boundary is hard isolation, never `exec()` in host Python:** Never run LLM-generated Python inside the orchestrator process (`restrictedpython` / AST blocklists are routinely bypassed via object-graph introspection). Always isolate `CodeAct` inside ephemeral microVMs (Firecracker / E2B / Modal), gVisor containers, or Wasm/Pyodide sandboxes with explicit network egress allowlists (covered in depth in `06-coding-agents-harnesses-and-sandboxes.md`).
- **Streaming partial `tool_use` JSON deltas:** During SSE streaming (`input_json_delta`), intermediate JSON fragments are incomplete (`{"query": "SEL`). Never trigger side-effecting tools on partial stream chunks—accumulate deltas until `content_block_stop` and `message_delta.stop_reason` confirm completion.

### 9 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"You should always strip `thinking` blocks after every step to save input tokens."* | **Hard rule inside a tool loop:** Stripping `thinking` blocks between `tool_use` and `tool_result` breaks interleaved reasoning continuity and violates assistant-turn integrity. **Across completed user turns (`🟠 Depends` on model version):** Earlier Claude 4 models automatically strip prior user-turn `thinking` blocks from active context, whereas **Claude Opus 4.5+** retains prior-turn `thinking` blocks in context by default to preserve KV prefix cache hits and multi-turn continuity! |
| *"`CodeAct` replaces native JSON `tool_use` completely."* | Production harnesses combine both: native `tool_use` exposes a small set of clean primitives (`bash`/`python_sandbox`, `view_file`, `edit_file`), and the model uses the sandbox tool when data-processing loops are needed. |
| *"Setting `temperature = 0` guarantees bit-for-bit identical tool calls."* | Floating-point non-associativity across dynamic GPU batch sizes and MoE expert routing means `temperature = 0` is *near*-deterministic, not cryptographically deterministic—harnesses must still handle variation cleanly. |

### 10 · ✅/❌ Pros, cons & when to use / avoid

| Action Mechanism | ✅ Choose when | 🚫 Avoid when |
|---|---|---|
| **Native `tool_use`** | Calling 1–10 typed external APIs, enforcing RBAC per tool name, or streaming structured UI cards. | Filtering/joining 500 records across 50 sequential pagination calls (causes context bloat). |
| **Sandboxed `CodeAct`** | Data analysis, CSV/SQL/JSON transformations, math verification, or batch API scripting (`Anthropic Programmatic Tool Calling` / `Code Execution`). | You have no container/microVM sandbox or need strict per-endpoint human approval before each call. |
| **String ReAct** | Tiny air-gapped base/open models lacking native tool-chat templates. | Any frontier model deployment—native `tool_use` strictly dominates reliability and security. |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it live:** Write an integration chaos test that forces `max_tokens=60` on a `write_file` tool call and verify your harness catches `stop_reason == "max_tokens"` (converting it into a retry or controlled error) rather than writing a half-truncated file to disk! Inspect OpenTelemetry `gen_ai.response.finish_reasons` histograms in production—any spike in `length`/`max_tokens` above `0.1%` indicates under-sized output/thinking budgets.
- **Primary references:**
  - Yao et al., [*ReAct: Synergizing Reasoning and Acting in Language Models* (`arXiv:2210.03629`)](https://arxiv.org/abs/2210.03629) — original interleaved reasoning + action trace formulation.
  - Wang et al., [*Executable Code Actions Elicit Better LLM Agents (CodeAct)* (`arXiv:2402.01030`)](https://arxiv.org/abs/2402.01030) — demonstrates higher success rates and up to 30% fewer turns using executable Python actions over JSON/text actions.
  - [Anthropic Extended & Interleaved Thinking Documentation](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking) & [Anthropic Code Execution / Programmatic Tool Use](https://www.anthropic.com/engineering/advanced-tool-use) — `thinking` block signatures, budget sizing, and code-orchestrated tool loops.

---

## 🧩 Design patterns in play

| Agentic Mechanism | Classic Systems / GoF Pattern | Honesty Badge & Why It Qualifies |
|---|---|---|
| **PagedAttention (`vLLM`)** | **OS Virtual Memory & Page Tables** ✅ | Maps contiguous logical sequence offsets onto non-contiguous fixed-size physical HBM frames, eliminating external fragmentation identically to `x86_64` MMU page tables. |
| **RadixAttention / Prefix Cache** | **Flyweight + Copy-on-Write Trie** ✅ | Immutable prefix KV blocks are shared read-only across concurrent sessions; diverging suffixes allocate fresh child blocks without copying shared ancestors. |
| **CFG Constrained Decoding** | **Compiler Lexer/PDA + Interceptor** ✅ | Intercepts the raw logit vector before sampling and intersects token transitions with a precompiled pushdown automaton bitmask. |
| **`tool_use` / `tool_result` Envelope** | **Command + Asynchronous RPC Correlation** ✅ | Reifies an action request into a serializable value carrying a correlation ID (`tool_use_id`), decoupling intent selection (LLM) from side-effect execution (Harness). |
| **Sandboxed `CodeAct`** | **Remote Code Evaluation / Mobile Code** 🟡 | Instead of shipping 50 RPC results to the client (context window), ships a compact imperative program to execute adjacent to the data inside an isolated runtime. |

```mermaid
flowchart LR
    CMD["LLM Emits Command<br/>tool_use(id, name, input)"] --> GUARD["Interceptor Guard<br/>stop_reason + Schema + RBAC"]
    GUARD --> EXEC["Invoker Pool<br/>Async / Sandbox Execution"]
    EXEC --> CORR["Correlation Barrier<br/>Match All tool_use_ids"]
    CORR --> KV["Append to Radix Prefix<br/>Reuse Blocks 0..K"]
```

---

## 🎤 Senior-level & FDE interview questions

1. **Why is LLM prefill compute-bound while autoregressive decode is memory-bandwidth-bound, and how does that dictate agent architecture?**
   During prefill, `N` prompt tokens multiply each weight matrix `W` simultaneously (`GEMM`), amortizing every byte fetched from HBM across `N` tokens (`Arithmetic Intensity ≈ N > 295 FLOPs/byte` on H100). During single-request decode, only `1` token enters per step (`GEMV`), forcing the GPU to stream every model weight plus the entire historical KV cache from HBM to emit *one* token (`Intensity ≈ 1 FLOP/byte`). Consequently, **verbose output tokens cost 3–5× more wall-clock latency and money than cached input tokens**—design tools so the model emits compact structured edits/queries rather than regenerating entire 500-line files.

2. **🔍 Diagnose: Your 15-turn customer-support agent averages 35K input tokens per turn, yet Anthropic `cache_read_input_tokens` is `0` on every turn despite `cache_control` breakpoints.**
   Three suspects account for almost every 0%-hit incident: (a) a per-turn volatile string (millisecond timestamp, `request_id`, or fluctuating user-presence metadata) injected *above* the `cache_control` breakpoint in the system prompt; (b) non-deterministic tool list or JSON key serialization order; or (c) prompt prefix length below the model's minimum cacheable threshold (`1,024`–`4,096` tokens depending on model tier). Diff the raw wire JSON of Turn 1 and Turn 2 byte-for-byte from index `0`—the first differing byte offset immediately pinpoints the cache buster.

3. **Calculate the KV cache HBM footprint of a 70B-parameter GQA model (`80` layers, `8` KV heads, `128` head dim, FP16) for a 64K-token agent session, and explain how FP8 KV quantization helps.**
   Per token: `2 (K, V) × 80 × 8 × 128 × 2 bytes = 327,680 bytes (320 KB)`. Across `65,536` tokens: `65,536 × 320 KB = 20.0 GiB` of HBM for **one** session! Quantizing KV cache entries from FP16 (`2` bytes) to FP8 (`1` byte) halves footprint to `10.0 GiB` and halves KV HBM read traffic during long-context decode with negligible perplexity loss when per-head scaling factors are calibrated.

4. **Why can `strict: true` structured outputs *increase* factual hallucination on extraction tasks if the schema is poorly designed?**
   Constrained decoding masks syntactically invalid tokens (`logits[invalid] = -∞`) and renormalizes the remaining probability mass via `softmax`. If a document contains *no* contract expiration date, an unconstrained model puts high probability on saying `"Not mentioned"`. If the schema requires `expiration_date: string` (`format: date`) with no `null` union, `"Not mentioned"` and `null` are masked to `-∞`, forcing the tiny residual probability over valid `YYYY-MM-DD` strings to renormalize to `1.0`—guaranteeing a fabricated date. Always make uncertain fields nullable (`["string", "null"]`) and place `evidence_quote` before derived fields.

5. **Why does putting `decision: bool` before `analysis: str` in a Pydantic / JSON Schema degrade accuracy even with the same model and prompt?**
   Transformers are strictly causal: when sampling the token for `decision` at byte offset 18, attention can only read the prompt, not future output tokens! Once `"false"` is sampled, `analysis` is conditioned on `decision == false` and rationalizes that commitment. Placing `analysis: str` *first* lets the model allocate `K` decode steps of serial compute before sampling `decision`.

6. **🔍 Diagnose: Occasionally on large code-refactoring tasks, your agent crashes with `json.decoder.JSONDecodeError: Unterminated string starting at...` inside a native `tool_use` call.**
   The turn hit `max_tokens` (`stop_reason == "max_tokens"` / `finish_reason == "length"`) while serializing a multi-kilobyte `new_str` argument inside `tool_use` (often exacerbated because `thinking` tokens consumed 80% of `max_tokens` first). Fix: check `stop_reason` *before* reading `tool_use` blocks; raise `max_tokens` headroom above `thinking_budget`; and design line-range surgical `edit` tools instead of whole-file `write_file` tools.

7. **What goes wrong if you strip `thinking` blocks from assistant messages when looping through `tool_use` / `tool_result` turns?**
   In interleaved-thinking architectures (**Claude 4+** via `interleaved-thinking-2025-05-14` and OpenAI o-series/GPT-5 reasoning items), the model stores intermediate subgoal eliminations and hypotheses across tool calls inside those blocks, verified by cryptographic signatures (`signature` field). Removing or editing them mid-tool-loop either triggers a `400` signature validation error or forces the model to re-derive its plan from raw tool outputs on every step. (Across completed user turns, retention `🟠 Depends` on model version: earlier Claude 4 models strip prior-turn thinking automatically, while Claude Opus 4.5+ retains prior-turn thinking blocks by default for prefix cache continuity.)

8. **When would you choose sandboxed `CodeAct` (programmatic tool execution) over native JSON `tool_use`?**
   Whenever the branching factor or loop count depends on runtime data volume—for example, paginating 20 API pages, cross-joining two CSV/SQL tables, computing exact aggregations, or filtering 500 log lines down to 3 anomalies. JSON `tool_use` pays `N` serial LLM round-trips and bloats KV RAM with intermediate payloads; `CodeAct` executes the loop in milliseconds inside an isolated sandbox and returns only the distilled result to the context window.

9. **Why is dynamic per-request `enum` generation inside `strict: true` JSON Schemas an anti-pattern at high QPS?**
   Inference engines cache compiled CFG/FSM bitmask tables by canonical schema hash. Injecting per-tenant IDs (`enum: ["doc_1", ..., "doc_850"]`) creates a unique schema on every request, causing 0% grammar-cache hits, spiking CPU grammar-compilation latency (`hundreds of ms`), and thrashing the engine's compiled-grammar LRU cache. Keep the schema static (`doc_id: string`) and validate membership in Python/TypeScript, returning `tool_result(is_error=True)` on rare misses.

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Keep `Canonical Sorted Tool Definitions -> Static System Prompt` (`Tools → System → Messages` on Anthropic) 100% static and byte-identical across every turn of a session; pass dynamic timestamps, user metadata, or retrieved snippets in late `user` / `tool_result` blocks.
- [ ] **Hard rule:** Sort all tool definitions and JSON schema keys deterministically (`sort_keys=True`) so Python/Node hash-seed randomization across workers never busts prefix KV caches.
- [ ] **Hard rule:** Check `stop_reason` / `finish_reason` **before** dispatching any `tool_use` block; treat `max_tokens` / `length` as a truncated-payload fault, never an executable action.
- [ ] **Hard rule:** Replay `assistant` turns containing `thinking` + `signature` (or encrypted reasoning items) + `tool_use` blocks **unmodified** when submitting `tool_result` frames.
- [ ] **Hard rule:** Coalesce all results from a parallel `tool_use` turn into a **single** matching barrier response supplying every `tool_use_id`—even if one tool failed (`is_error: true`).
- [ ] **Hard rule:** Never execute `CodeAct` LLM-generated scripts inside the host orchestrator process; enforce container/microVM/Wasm isolation with strict network egress controls.
- [ ] **Hard rule:** Treat `strict: true` / constrained decoding as a **syntax parser guarantee**, never a security, authorization, or factual-accuracy boundary.
- [ ] **Hard rule:** Size `max_tokens` generously above `thinking_budget_tokens + max_tool_argument_tokens` so extended reasoning never starves tool serialization.
- [ ] **Judgement call:** Order structured-output fields chronologically (`evidence_quotes` -> `reasoning_steps` -> `final_verdict`), especially when running non-thinking fast models (`Haiku` / `mini` / `flash`).
- [ ] **Judgement call:** Add explicit `null` unions or `"INSUFFICIENT_EVIDENCE"` enum variants on every extraction field that could legitimately be absent in source documents.
- [ ] **Judgement call:** Avoid injecting per-request dynamic `enum` arrays into `strict: true` schemas; keep schemas static to hit compiled-grammar caches and validate dynamic IDs in tool handlers.
- [ ] **Judgement call:** Disable parallel tool execution (or serialize on per-resource mutexes) for non-commutative mutating tools (`git commit`, overlapping file `edit`s, database migrations).
- [ ] **Judgement call:** Prefer raw text / unified-diff patch formats over deeply escaped JSON string fields when generating multi-hundred-line source code edits.
- [ ] **Judgement call:** Monitor `cached_tokens / input_tokens` and `stop_reason` distributions in OpenTelemetry per agent route—regressions in either metric catch prompt/budget bugs long before user complaints.

---

**Previous:** [00 · Introduction ←](00-introduction.md) · **Index:** [README](README.md) · **Next:** [02 · Workflows vs. Autonomous Agents & Orchestration Patterns →](02-workflows-vs-agents-and-orchestration-patterns.md)
