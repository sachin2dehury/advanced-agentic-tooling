# 05 · Agentic RAG, Hybrid Search & Enterprise Grounding

> **"Chunk every 500 tokens, embed into a vector DB, and stuff Top-5 cosine matches into the prompt" is a weekend demo—not an enterprise retrieval architecture.**
> Dense vector embeddings are lossy semantic compressors that routinely miss exact error codes (`ERR_SSL_VERSION_OR_CIPHER_MISMATCH`), invoice IDs (`#INV-88412`), and SQL column names; naive chunking severs section headers from exceptions; and filtering permissions inside the LLM prompt is a catastrophic data-leak bug. Production grounding combines **Contextual Hybrid Search (HNSW + BM25 + RRF)**, **Cross-Encoder Reranking**, **iterative Agentic Search**, and **storage-layer ACL pushdown**.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[Why naive vector RAG fails](#why-naive-top-k-vector-rag-fails-in-enterprise-work) ·
[Hybrid retrieval & reranking](#hybrid-retrieval-contextual-chunking--reranking-internals) ·
[Agentic search & ACL security](#agentic-search-query-decomposition--enterprise-acl-security) ·
[Patterns](#-design-patterns-in-play) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine researching a tough corporate tax audit inside a **10-story law library**:
> - **Dense Vector Search** is a **well-read librarian with fuzzy memory**: ask about *"penalties for late cross-border filings"* and they walk you straight to the right shelf—even if the book says *"international remittance surcharges."* Ask them for **Form `88412-B`**, however, and they hand you Form `88410-A` because *"they feel almost identical."*
> - **Lexical Search (BM25)** is the **exact back-of-the-book concordance**: it finds every page printing `88412-B` in milliseconds, even if it has zero intuition for synonyms.
> - **Reciprocal Rank Fusion (RRF) + Cross-Encoder Reranking** merges both shortlists (`50` pages) and hands them to a **Senior Partner** who reads your question and each candidate page *side-by-side* to pick the top `8`.
> - **ACL Pushdown + Agentic Search** ensures the badge gate **locks restricted HR vaults before anyone searches**, and lets the researcher follow footnotes across three binders when one lookup isn't enough.

### Compass: How to read this chapter if you're new

| Concept | Plain-English Role | The #1 Question It Answers |
|---|---|---|
| **Contextual Chunking** | Splits documents along structural headings/tables and prepends a document-situating summary to every chunk before indexing. | *"Why did our policy bot say refunds are always free when the next paragraph started with 'However, for Enterprise tiers...'?"* |
| **HNSW + BM25 + RRF (`k=60`)** | Runs dense graph vector search and exact keyword scoring in parallel, fusing ranks without brittle score calibration. | *"How do we match both conceptual synonyms AND exact stack-trace error codes in one query?"* |
| **Cross-Encoder Reranking** | Jointly attends across `[CLS] query [SEP] passage [SEP]` tokens on Top-50 candidates to surface the sharpest Top-10. | *"Why is a cross-encoder wildly more accurate than cosine similarity, yet impossible to run across 10 million chunks directly?"* |
| **Agentic Search (CRAG / GraphRAG)** | Replaces single-shot lookup with iterative `probe → grade → rewrite / follow references` loops and entity-community graphs. | *"How does an agent answer multi-hop questions or corpus-wide trend questions that no single Top-K chunk contains?"* |
| **ReBAC / Document ACL Pushdown** | Evaluates user/group security principals inside the index `WHERE` filter *before* candidates reach the reranker or LLM. | *"Why is 'Never mention HR salaries to Bob' in a system prompt an immediate Sev-1 security vulnerability?"* |

---

## Precise definitions

Retrieval discussions derail fast when engineers conflate embedding models, vector indexes, and rerankers. Pin these down precisely:

| Term | Plain-English + Formal runtime meaning | Senior FDE trap |
|---|---|---|
| **Bi-Encoder (Dense Embedding)** | **Plain English:** Encodes a query and a document *independently* into fixed-length float vectors (e.g., `1536` dims) compared via cosine or inner product. Formally, $f(q)^\top f(d)$, allowing all document vectors to be precomputed offline. | Expecting a single `1536`-float vector to preserve exact rare tokens like `0x80070005` or `invoice_id=INV-88412` without lexical backup. |
| **HNSW (`Hierarchical Navigable Small World`)** | **Plain English:** A multi-layered proximity graph (express highways on top layers, local streets on Layer 0) for fast approximate nearest-neighbor (`ANN`) vector lookup in $O(\log N)$ hops. | Setting `ef_search` too low or applying post-filtering on a sparse tenant predicate—causing HNSW graph traversal to return zero results! |
| **BM25 (`Best Matching 25`)** | **Plain English:** Classic lexical inverted-index scoring combining rare-word weight (`IDF`), saturating term frequency (`k1`), and document-length normalization (`b`). | Using raw SQL `ILIKE '%term%'` instead of BM25; `ILIKE` lacks `IDF` rarity weighting, length normalization, and sub-linear saturation. |
| **Reciprocal Rank Fusion (`RRF`)** | **Plain English:** A parameter-light rank-merging formula $\sum \frac{1}{k + \text{rank}_i(d)}$ (typically $k = 60$) that combines ranked lists using *ordinals*, not raw scores. | Summing `0.5 * cosine + 0.5 * bm25` directly—BM25 is unbounded (`0` to `40+`) whereas cosine lives in `[-1, 1]`, so BM25 silently dominates! |
| **Contextual Retrieval** | **Plain English:** Prepending a concise (`50–100` token) LLM-generated situating header (*"This chunk is from Acme Q3 SEC 10-Q discussing EU revenue..."*) to each chunk prior to **both** dense embedding and BM25 indexing. | Generating chunk summaries *instead* of indexing original text, which destroys exact figures, clauses, and stack traces. |
| **Cross-Encoder Reranker** | **Plain English:** A Transformer scoring `(query, candidate_chunk)` concatenated together inside one self-attention window (`[CLS] q [SEP] d [SEP] → relevance logit`). | Running a Cross-Encoder over `5,000` chunks per query ($5{,}000$ full forward passes blows latency past `15s`); keep candidate input around `30–100`. |
| **Corrective RAG (`CRAG`)** | **Plain English:** An agentic control loop that grades retrieved chunks (`relevant / ambiguous / irrelevant`) and triggers query decomposition, lexical `grep`, or fallback tools before generation. | Letting an agent retry unbounded rewrites (`10+` loops) when the corpus genuinely lacks the answer instead of abstaining cleanly. |
| **GraphRAG** | **Plain English:** Extracting an entity-relationship graph from a corpus during ingestion and pre-computing hierarchical community summaries (Leiden clustering) to answer *global* corpus questions. | Paying GraphRAG's `10×–30×` LLM ingestion cost for simple factual documentation lookup where Hybrid Search + Reranking already wins. |
| **ACL Pushdown / ReBAC** | **Plain English:** Pushing the caller's verified security principals (`user:bob`, `group:eng`) into the search engine's inverted bitmap filter *before* candidate retrieval, backed by Relationship-Based Access Control (Zanzibar). | Filtering permissions in application prompts or *after* Top-10 retrieval (which causes empty-result starvation for restricted users). |

> 🧠 **Reframe:** **Retrieval is an information-theoretic funnel, not a single vector lookup.** Recall is won at ingestion and Stage-1 hybrid fusion (`10M → 50`); precision is won at Stage-2 cross-attention and agentic verification (`50 → 8`); security is enforced **before Stage 1 begins**.

---

## Why Naive Top-K Vector RAG Fails in Enterprise Work

### 1 · In one line
`🟢 Do this` Abandon fixed-token sliding windows and dense-only lookup: split along **structural document boundaries** (headings, code blocks, Markdown tables) and prepend **Contextual Retrieval headers** so orphaned pronouns and exact domain identifiers survive indexing.

### 2 · 🌍 Real-world analogy
> Slicing an enterprise contract every `500` characters regardless of headings is like **feeding a surgical manual through a cross-cut paper shredder** and handing five random strips to a doctor: Strip #42 says *"Do not administer above 10 mg to these patients,"* while *"these patients (pediatric renal cases)"* stayed back on Strip #39. Prepending a **Contextual Retrieval breadcrumb** stamps the chapter title, patient group, and drug name onto the top margin of *every* strip before filing it away.

### 3 · The problem it solves
Enterprise FDE deployments deal with dense tables, runbooks, legal exceptions, and telemetry codes—the exact inputs where naive RAG fails silently while sounding confident.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Dense-only cosine Top-K on exact identifiers** | Searching `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` or `INV-88412` returns generic SSL/billing intros because bi-encoders compress rare out-of-distribution strings into smooth semantic neighborhoods. |
| **Fixed `512`-token slicing across headings & tables** | Splits a pricing or SLA table away from its column headers and severs `"This waiver expires..."` from the customer and regulation named 600 tokens earlier. |
| **Single-shot retrieval on multi-hop questions** | *"Which service owned by the team behind incident INC-402 failed its Q4 SLO?"* requires resolving `INC-402 → Team` first, then `Team → Q4 SLO table`—zero single chunks bridge both hops. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** A bi-encoder maps a passage of arbitrary token complexity into **one fixed-width vector** $\mathbf{e} \in \mathbb{R}^d$ (typically $d \in [768, 3072]$) *without knowing future queries*. Any implicit context living outside that chunk's span (document title, parent section, table header row) is mathematically unrecoverable after chunking.
- **The invariant:** **Every indexed chunk must be *self-contained under decontextualized reading*—carrying its parent document identity, structural heading chain, table schema, and a brief situating summary before both dense embedding and BM25 tokenization run.**
- **Why Anthropic's Contextual Retrieval is affordable at scale:** Passing a `20,000`-token document plus each `400`-token chunk to a small model looks expensive (`N_chunks × 20,000` input tokens), **except** prompt KV-caching caches the `20,000`-token document prefix on chunk #1 so chunks `#2..#N` pay cached-prefix rates (`50%–90%` cheaper depending on provider and model; see [03 · Context Engineering, Compaction & Memory Architectures](03-context-engineering-and-memory-architectures.md)). In Anthropic's published benchmarks, Contextual Embeddings + Contextual BM25 + Reranking reduced top-20 retrieval failure rates by **67%** (`5.7% → 1.9%`).

### 5 · 🏗️ How it works internally
```mermaid
flowchart LR
    RAW["Raw Doc (MD / PDF / Code)"] --> PARSE["Structural AST Chunker<br/>Headings · Tables · Code"]
    PARSE --> CACHE["Cached Full-Doc Prefix<br/>Generate 60-tok Situating Context"]
    CACHE --> PREP["Contextualized Chunk<br/>Breadcrumb + Context + Verbatim Body"]
    PREP --> VEC["Dense Bi-Encoder<br/>HNSW Vector Index"]
    PREP --> LEX["Lexical Analyzer<br/>Contextual BM25 Index"]
```

Three ingestion invariants prevent structural data loss:
1. **Heading Stack Propagation**: Maintain a stack `[H1, H2, H3]` while scanning Markdown/HTML/PDF layout trees so every leaf chunk inherits `[Doc: SOC2-Policy | Section: 4.2 Key Rotation > Emergency Revocation]`.
2. **Atomic Table & Code Fencing**: Never slice inside a small code block or Markdown table; when a large table exceeds `max_chars`, **repeat the Markdown header + separator rows (`| Col A | Col B |\n|---|---|`) at the top of every continuation chunk**.
3. **Dual-Index Symmetry**: Feed the *exact same* contextualized text into **both** the embedding model and the BM25 tokenizer so lexical queries matching parent-heading terms + leaf-chunk error codes hit on the same chunk ID.

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Blind 200-char slicing severs headings, orphans pronouns
# ("This exception..."), and rips Markdown table rows away from column headers!
def naive_fixed_slice(document_text: str, window_chars: int = 200) -> list[str]:
    return [
        document_text[offset : offset + window_chars]
        for offset in range(0, len(document_text), window_chars)
    ]
```

```python
# 🟢 Production-Grade & Complete: Structure-aware Markdown chunker preserving
# heading breadcrumbs and repeating table headers across split boundaries.
from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class ContextualChunk:
    chunk_id: str
    breadcrumb: str
    contextualized_text: str


def build_contextual_chunks(
    doc_id: str,
    markdown_text: str,
    max_body_chars: int = 220,
) -> List[ContextualChunk]:
    heading_by_level: Dict[int, str] = {}
    chunks: List[ContextualChunk] = []
    lines = markdown_text.strip().splitlines()
    cursor = 0

    def current_breadcrumb() -> str:
        ordered = [heading_by_level[lvl] for lvl in sorted(heading_by_level)]
        return " > ".join(ordered) if ordered else "Root"

    def emit(body_text: str) -> None:
        cleaned = body_text.strip()
        if not cleaned:
            return
        crumb = current_breadcrumb()
        cid = f"{doc_id}#c{len(chunks) + 1}"
        contextual = f"[Doc: {doc_id} | Section: {crumb}]\n{cleaned}"
        chunks.append(ContextualChunk(chunk_id=cid, breadcrumb=crumb, contextualized_text=contextual))

    paragraph_buf: List[str] = []

    def flush_paragraphs() -> None:
        if paragraph_buf:
            emit("\n".join(paragraph_buf))
            paragraph_buf.clear()

    while cursor < len(lines):
        line = lines[cursor]
        stripped = line.strip()

        # 1. Track structural Markdown headings (#, ##, ###)
        if stripped.startswith("#"):
            flush_paragraphs()
            level = len(stripped) - len(stripped.lstrip("#"))
            title = stripped[level:].strip()
            heading_by_level[level] = title
            for deeper in [lvl for lvl in heading_by_level if lvl > level]:
                del heading_by_level[deeper]
            cursor += 1
            continue

        # 2. Keep Markdown tables schema-intact; repeat header rows if oversized
        if stripped.startswith("|") and cursor + 1 < len(lines) and lines[cursor + 1].strip().startswith("|---"):
            flush_paragraphs()
            table_header = f"{lines[cursor]}\n{lines[cursor + 1]}"
            cursor += 2
            row_batch: List[str] = []
            while cursor < len(lines) and lines[cursor].strip().startswith("|"):
                candidate = "\n".join([table_header, *row_batch, lines[cursor]])
                if row_batch and len(candidate) > max_body_chars:
                    emit("\n".join([table_header, *row_batch]))
                    row_batch = [lines[cursor]]
                else:
                    row_batch.append(lines[cursor])
                cursor += 1
            if row_batch:
                emit("\n".join([table_header, *row_batch]))
            continue

        # 3. Accumulate prose paragraphs up to max_body_chars
        if not stripped:
            flush_paragraphs()
        else:
            tentative = "\n".join([*paragraph_buf, line])
            if paragraph_buf and len(tentative) > max_body_chars:
                flush_paragraphs()
            paragraph_buf.append(line)
        cursor += 1

    flush_paragraphs()
    return chunks


if __name__ == "__main__":
    sample_runbook = """# Payments Gateway Runbook
## 2.4 Legacy TLS Exceptions
This waiver applies only to EU-West healthcare tenants until 2027-01-31.

| Error Code | Gateway Action | Escalation Tier |
|---|---|---|
| ERR_SSL_VERSION_OR_CIPHER_MISMATCH | Route to Envoy-Legacy-TLS12 | Sev-2 NetEng |
| ERR_CERT_AUTHORITY_INVALID | Rotate mTLS leaf bundle | Sev-1 SecOps |
| ERR_HTTP2_PROTOCOL_ERROR | Disable upstream ALPN h2 | Sev-3 Platform |
"""
    produced = build_contextual_chunks("runbook-pay-01", sample_runbook, max_body_chars=210)
    assert len(produced) == 3
    assert produced[0].breadcrumb == "Payments Gateway Runbook > 2.4 Legacy TLS Exceptions"
    # Both split table chunks retain the full '| Error Code | Gateway Action |...' header!
    assert "| Error Code | Gateway Action |" in produced[1].contextualized_text
    assert "| Error Code | Gateway Action |" in produced[2].contextualized_text
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Trace `build_contextual_chunks("runbook-pay-01", sample_runbook, max_body_chars=210)` line by line:

| Step | Input Lines Scanned | `heading_by_level` State | Emitted `chunk_id` | Preserved Self-Contained Property |
|---:|---|---|---|---|
| 1 | `# Payments Gateway Runbook` → `## 2.4 Legacy TLS Exceptions` | `{1: "Payments Gateway Runbook", 2: "2.4 Legacy TLS Exceptions"}` | — | Hierarchical breadcrumb established before prose |
| 2 | `"This waiver applies only to EU-West..."` + blank line | Same | `runbook-pay-01#c1` | `"This waiver"` explicitly tied to `2.4 Legacy TLS Exceptions` |
| 3 | Table header + Row 1 (`ERR_SSL_...`) (`147 chars <= 210`); adding Row 2 overflows (`219 > 210`) | Same | `runbook-pay-01#c2` | Emits header + Row 1 intact without splitting mid-row |
| 4 | Table Row 2 (`ERR_CERT_...`) + Row 3 (`ERR_HTTP2_...`) (`208 chars <= 210`) | Same | `runbook-pay-01#c3` | **Re-attaches `\| Error Code \| Gateway Action \|`** + breadcrumb to continuation rows |

### 8 · ⚠️ Caveats & production gotchas
- **PDF OCR table mangling:** Running a Markdown-aware chunker over broken `pypdf` multi-column text extraction still produces garbage. Use layout-aware parsers (Docling, Azure Document Intelligence, Unstructured, or VLM page-to-Markdown) on complex financial/engineering PDFs before chunking.
- **Embedding model `max_seq_length` silent truncation:** Several older open-weights embedding models silently truncate inputs at `512` tokens! Always assert `chunk_tokens + context_header_tokens <= model_max_tokens`.
- **Stale chunk ghosts on re-ingestion:** When `runbook-pay-01` shrinks from `12` chunks to `9` chunks on an edit, naive `UPSERT` by `doc_id#cN` leaves stale chunks `#c10..#c12` alive in the vector index! Delete prior chunks by `WHERE doc_id = $1` inside the same transaction or swap document content hashes atomically.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"1M-token context windows killed RAG."* | Stuffing `800K` tokens into every request costs dollars per turn, adds `10–30s` time-to-first-token when uncached, cannot hold a `50 GB` enterprise corpus, and suffers middle-context attention degradation. |
| *"20% chunk overlap fixes broken context."* | Overlap only duplicates `50–100` boundary tokens; if the section heading or entity definition appeared `1,200` tokens earlier, overlap preserves zero context while inflating index size by `25%`. |
| *"Larger embedding dimensions (`3072` vs `1536`) fix exact error-code misses."* | Even `3072`-dim dense vectors smooth unseen alphanumeric SKUs and hex addresses; only **lexical postings (BM25 / trigram `grep`)** guarantee exact token recall. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use Structural + Contextual Chunking when:** Indexing policies, RFCs, financial filings, API docs, or runbooks with cross-references, tables, and scoped exceptions.
- **🚫 Avoid LLM-generated contextual headers when:** Indexing ephemeral high-volume logs (`100M` lines/day) where structured metadata fields (`service`, `env`, `trace_id`) already supply deterministic context for free.
- **⚖️ What you pay:** One-time ingestion LLM token cost (mitigated via prompt caching) and `~15–25%` larger chunk payloads stored in the index.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Sample `20` random chunks out of your vector store *without* looking at their source files—if a human engineer cannot tell which product, version, or policy section a chunk governs from its stored text alone, neither can your embedding model!
- **Primary references:**
  - [Anthropic — Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) — architecture, prompt-caching cost math, and empirical `49%–67%` retrieval failure-rate reductions.

---

## Hybrid Retrieval, Contextual Chunking & Reranking Internals

### 1 · In one line
`✅ Canonical` Retrieve `Top-50` candidates in parallel across **HNSW dense vectors** and **BM25 lexical postings**, merge their ordinals via **scale-free Reciprocal Rank Fusion (`RRF`, `k = 60`)**, and rescore the fused pool with a **Cross-Encoder Reranker** down to `Top-8–10`.

### 2 · 🌍 Real-world analogy
> Hiring for a Principal Cryptography Engineer: **Recruiter A (`Dense HNSW`)** screens resumes by career trajectory and adjacent distributed-systems concepts; **Recruiter B (`BM25`)** searches strictly for rare keywords like `FIPS 140-3` and `Ed25519`. Instead of arguing whether Recruiter A's `"8.4/10 vibe score"` beats Recruiter B's `"19 keyword hits,"` **RRF** awards points purely by *rank position* on each recruiter's list (`#1, #2, #3...`), and the **Hiring Committee (`Cross-Encoder`)** conducts a deep `45`-minute interview with only the top `30` finalists.

### 3 · The problem it solves
Neither dense vectors nor lexical inverted indexes win across all query distributions, and naive linear score blending breaks whenever vocabulary rarity shifts.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Raw convex score fusion (`0.7 * cosine + 0.3 * bm25`)** | Cosine scores cluster tightly in `[0.72, 0.88]`, while a 4-word query with one rare error code produces a BM25 score of `22.5`—turning `"30% BM25"` into `~92%` of the total score! |
| **Min-max per-query score normalization** | If zero documents match lexically except one noisy hit (`bm25 = 0.4`), min-max scales that garbage hit to `1.0`, catapulting noise to Rank #1. |
| **Passing Top-50 raw chunks directly to the generator LLM** | Floods the generator with `25,000` tokens of borderline distractors, increasing hallucination from conflicting outdated docs and inflating latency. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** **Cross-Encoders** compute full token-to-token self-attention across $(|q| + |d|)^2$ token pairs—requiring a fresh neural forward pass *per `(query, doc)` pair*. Running a `5 ms` cross-encoder pass across $N = 10^7$ chunks sequentially would take `50,000 seconds` (`~13.8 hours`)! Stage 1 **must** prune $10^7 \rightarrow 50$ in `< 30 ms` using pre-indexed structures (`HNSW` + `BM25`), and Stage 2 **must** merge incompatible score distributions without per-query tuning.
- **The mathematical invariants:**
  1. **BM25 Saturation & Length Normalization**:
     $$\text{BM25}(q, d) = \sum_{t \in q} \text{IDF}(t) \cdot \frac{f(t, d) \cdot (k_1 + 1)}{f(t, d) + k_1 \cdot \left(1 - b + b \cdot \frac{|d|}{\text{avgdl}}\right)}$$
     Mentioning `"TLS"` `50` times in a bloated log file saturates asymptotically to $(k_1 + 1)$ (`~2.2` when $k_1 = 1.2$), preventing keyword-stuffing spam from beating a concise runbook.
  2. **Reciprocal Rank Fusion (`RRF`)**:
     $$\text{RRF}(d) = \sum_{i \in \{\text{dense}, \text{bm25}\}} \frac{1}{k + \text{rank}_i(d)}, \quad k = 60$$
     Smoothing constant $k = 60$ dampens outlier rank-#1 spikes in a single retriever so a document ranked **#2 in BOTH** lists ($\frac{1}{62} + \frac{1}{62} = 0.032258$) decisively beats a document ranked **#1 in Dense ONLY** ($\frac{1}{61} + 0 = 0.016393$).

### 5 · 🏗️ How it works internally
```mermaid
flowchart LR
    Q["User Query"] --> DENSE["Stage 1A: Dense HNSW<br/>O(log N) Graph -> Top 50"]
    Q --> BM25["Stage 1B: Lexical BM25<br/>Inverted Postings -> Top 50"]
    DENSE --> RRF["Stage 2: RRF Merger<br/>sum 1 / (60 + rank_i) -> Top 50"]
    BM25 --> RRF
    RRF --> CE["Stage 3: Cross-Encoder Reranker<br/>Joint Self-Attention -> Top 8"]
    CE --> LLM["Grounded Synthesis + Citations"]
```

Inside the three engines:
- **HNSW Graph Parameters**: Layer 0 holds all vectors with up to `2 * M` bidirectional links (`M = 16` default); upper layers act as probabilistic skip-lists. `ef_construction` (e.g., `128–200`) trades index-build RAM/time for graph quality; `ef_search` (e.g., `64–100`) controls the runtime candidate priority queue width (`recall` vs. `latency`).
- **RRF Rank Tie-Breaking**: Ranks are 1-based (`1, 2, 3...`). Documents missing from retriever $i$'s cutoff contribute `0.0` for retriever $i$.
- **Cross-Encoder Cutoff & Calibration**: Models like `Cohere Rerank`, `bge-reranker-v2-m3`, or `Voyage rerank-2` batch all `50` `(query, chunk)` pairs on GPU in a single padded tensor batch (`~60–120 ms` P95), also emitting calibrated relevance scores so low-confidence garbage below a threshold can trigger agentic fallback.

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Raw linear sum lets unbounded BM25 (e.g. 18.4) completely
# overwhelm bounded cosine similarity (e.g. 0.86), ignoring semantic rank!
def broken_hybrid_score(cosine_similarity: float, raw_bm25_score: float) -> float:
    return 0.5 * cosine_similarity + 0.5 * raw_bm25_score
```

```python
# 🟢 Production-Grade & Complete: Pure-stdlib BM25 + Cosine + RRF (k=60) +
# stage-separated Cross-Encoder reranking hook matching the arithmetic trace.
import math
from collections import Counter
from dataclasses import dataclass
from typing import Callable, Dict, List, Tuple


@dataclass(frozen=True)
class IndexedChunk:
    doc_id: str
    tokens: List[str]
    embedding: Tuple[float, ...]


def cosine_similarity(vec_a: Tuple[float, ...], vec_b: Tuple[float, ...]) -> float:
    dot = sum(x * y for x, y in zip(vec_a, vec_b))
    norm_a = math.sqrt(sum(x * x for x in vec_a))
    norm_b = math.sqrt(sum(y * y for y in vec_b))
    return dot / (norm_a * norm_b) if norm_a and norm_b else 0.0


def rank_bm25(
    query_tokens: List[str],
    corpus: List[IndexedChunk],
    k1: float = 1.2,
    b: float = 0.75,
) -> List[str]:
    if not corpus:
        return []
    num_docs = len(corpus)
    avg_doc_len = max(sum(len(chunk.tokens) for chunk in corpus) / num_docs, 1e-9)
    doc_freq: Counter[str] = Counter()
    for chunk in corpus:
        for unique_term in set(chunk.tokens):
            doc_freq[unique_term] += 1

    scored: List[Tuple[float, str]] = []
    for chunk in corpus:
        term_counts = Counter(chunk.tokens)
        score = 0.0
        for term in query_tokens:
            df = doc_freq.get(term, 0)
            if df == 0:
                continue
            idf = math.log(1.0 + (num_docs - df + 0.5) / (df + 0.5))
            tf = term_counts[term]
            denom = tf + k1 * (1.0 - b + b * (len(chunk.tokens) / avg_doc_len))
            score += idf * ((tf * (k1 + 1.0)) / denom)
        if score > 0.0:
            scored.append((score, chunk.doc_id))

    scored.sort(key=lambda item: (-item[0], item[1]))
    return [doc_id for _, doc_id in scored]


def reciprocal_rank_fusion(
    ranked_lists: List[List[str]],
    rrf_k: int = 60,
) -> List[Tuple[str, float]]:
    fused_scores: Dict[str, float] = {}
    for ranked in ranked_lists:
        for rank_one_based, doc_id in enumerate(ranked, start=1):
            fused_scores[doc_id] = fused_scores.get(doc_id, 0.0) + 1.0 / (rrf_k + rank_one_based)
    return sorted(fused_scores.items(), key=lambda pair: (-pair[1], pair[0]))


def hybrid_retrieve_and_rerank(
    query_text: str,
    dense_ranked_ids: List[str],
    bm25_ranked_ids: List[str],
    cross_encoder_fn: Callable[[str, str], float],
    rrf_k: int = 60,
    rerank_pool: int = 3,
    final_top_k: int = 2,
) -> List[Tuple[str, float]]:
    rrf_candidates = reciprocal_rank_fusion([dense_ranked_ids, bm25_ranked_ids], rrf_k=rrf_k)
    shortlist = [doc_id for doc_id, _ in rrf_candidates[:rerank_pool]]
    reranked = [(doc_id, cross_encoder_fn(query_text, doc_id)) for doc_id in shortlist]
    reranked.sort(key=lambda pair: (-pair[1], pair[0]))
    return reranked[:final_top_k]


if __name__ == "__main__":
    # Verify empty/zero-token safety + live BM25 and Cosine rankings feeding RRF (k = 60)
    assert rank_bm25(["err_ssl"], []) == []
    assert rank_bm25(["err_ssl"], [IndexedChunk("empty", [], (0.0, 0.0))]) == []

    sample_corpus = [
        IndexedChunk(
            "doc_tls_overview",
            ["tls", "gateway", "handshake", "architecture", "overview", "reference", "guide"],
            (0.96, 0.28, 0.0),
        ),
        IndexedChunk(
            "doc_ssl_runbook",
            ["err_ssl_version_or_cipher_mismatch", "gateway", "fix", "envoy"],
            (0.91, 0.41, 0.0),
        ),
        IndexedChunk(
            "doc_billing_faq",
            ["invoice", "payment", "portal", "billing"],
            (0.78, 0.62, 0.0),
        ),
        IndexedChunk(
            "doc_cipher_changelog",
            ["err_ssl_version_or_cipher_mismatch", "release", "notes", "v1"],
            (0.55, 0.83, 0.0),
        ),
    ]
    query_vec = (1.0, 0.2, 0.0)
    query_terms = ["err_ssl_version_or_cipher_mismatch", "gateway", "fix"]

    dense_scored = sorted(
        sample_corpus,
        key=lambda ch: (-cosine_similarity(query_vec, ch.embedding), ch.doc_id),
    )
    dense_order = [ch.doc_id for ch in dense_scored]
    bm25_order = rank_bm25(query_terms, sample_corpus)
    assert dense_order == ["doc_tls_overview", "doc_ssl_runbook", "doc_billing_faq", "doc_cipher_changelog"]
    assert bm25_order == ["doc_ssl_runbook", "doc_cipher_changelog", "doc_tls_overview"]

    rrf_table = dict(reciprocal_rank_fusion([dense_order, bm25_order], rrf_k=60))
    # doc_ssl_runbook: Dense #2 (1/62) + BM25 #1 (1/61) = 0.016129 + 0.016393 = 0.032522
    assert round(rrf_table["doc_ssl_runbook"], 6) == 0.032522
    # doc_tls_overview: Dense #1 (1/61) + BM25 #3 (1/63) = 0.016393 + 0.015873 = 0.032266
    assert round(rrf_table["doc_tls_overview"], 6) == 0.032266
    # doc_cipher_changelog: Dense #4 (1/64) + BM25 #2 (1/62) = 0.015625 + 0.016129 = 0.031754
    assert round(rrf_table["doc_cipher_changelog"], 6) == 0.031754
    # doc_billing_faq: Dense #3 (1/63) + BM25 absent (0) = 0.015873
    assert round(rrf_table["doc_billing_faq"], 6) == 0.015873

    final_hits = hybrid_retrieve_and_rerank(
        query_text="ERR_SSL_VERSION_OR_CIPHER_MISMATCH gateway fix",
        dense_ranked_ids=dense_order,
        bm25_ranked_ids=bm25_order,
        cross_encoder_fn=lambda _q, doc_id: 0.97 if doc_id == "doc_ssl_runbook" else 0.41,
    )
    assert final_hits[0][0] == "doc_ssl_runbook"
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Verify every rank and six-decimal RRF computation (`k = 60`) for query `"ERR_SSL_VERSION_OR_CIPHER_MISMATCH gateway fix"`:

| Candidate Document | Dense Rank | BM25 Rank | Dense Term `1/(60+r_d)` | BM25 Term `1/(60+r_b)` | Fused `RRF(d)` | RRF Ordinal & Verdict |
|---|---:|---:|---:|---:|---:|---|
| **`doc_ssl_runbook`** (exact code + Envoy fix) | `#2` | `#1` | `1/62 = 0.016129` | `1/61 = 0.016393` | **`0.032522`** | **#1** → Strong consensus across both engines |
| **`doc_tls_overview`** (conceptual TLS guide) | `#1` | `#3` | `1/61 = 0.016393` | `1/63 = 0.015873` | **`0.032266`** | **#2** → Advances to Cross-Encoder (`0.41` demoted) |
| **`doc_cipher_changelog`** (release notes mention) | `#4` | `#2` | `1/64 = 0.015625` | `1/62 = 0.016129` | **`0.031754`** | **#3** → Advances to Cross-Encoder |
| **`doc_billing_faq`** (semantic false positive) | `#3` | `—` | `1/63 = 0.015873` | `0.000000` | **`0.015873`** | **#4** → Pruned before Cross-Encoder! |

### 8 · ⚠️ Caveats & production gotchas
- **Tokenizer blindness on camelCase, snake_case, and versions:** Standard English stemmers split or mangle `max_wal_senders`, `OAuth2Client`, or `v2.14.0-rc1`. Configure custom code/identifier tokenizers (preserving underscores/digits plus sub-token n-grams) on your BM25 index!
- **Embedding space drift across model upgrades:** Vectors from `text-embedding-3-large` and `voyage-3` live in incompatible geometric manifolds—never query a live index with a new query encoder without blue-green re-indexing every stored vector.
- **Weighted RRF when domain skews heavily lexical:** When indexing pure stack traces or SKU catalogs, weight the lexical term slightly (`w_bm25 = 1.5, w_dense = 1.0`)—validate weights on a golden retrieval eval set (`Recall@20`, `NDCG@10`; see [09 · Evals, Observability & Continuous Reliability](09-evals-observability-and-continuous-reliability.md)).

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"If we add a Cross-Encoder Reranker, Stage-1 retrieval quality doesn't matter."* | **A reranker has zero recall power outside its input pool.** If a critical chunk ranks `#85` in Stage 1 and you pass `Top-50` to the reranker, its final probability of reaching the LLM is strictly **`0.0`**. |
| *"Cosine similarity and Euclidean (`L2`) distance give completely different rankings."* | For **L2-normalized unit vectors** ($\|\mathbf{x}\|_2 = \|\mathbf{y}\|_2 = 1$), $\|\mathbf{x} - \mathbf{y}\|_2^2 = 2 - 2(\mathbf{x}^\top \mathbf{y})$—monotonic and rank-identical! |
| *"RRF `k = 60` means Top-60 results are returned."* | `k = 60` is the **rank-smoothing denominator constant** established by Cormack et al. (2009), completely independent of how many `Top-N` results you slice at the end. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use Hybrid (`HNSW + BM25 + RRF`) + Reranker when:** Serving enterprise search, technical support, legal/compliance Q&A, or multi-domain knowledge bases.
- **🚫 Skip Cross-Encoder Reranking when:** Strict P99 end-to-end latency budgets sit below `40 ms` (such as inline keystroke autocomplete) where `~80 ms` of cross-encoder GPU inference exceeds budget.
- **⚖️ What you pay:** Maintaining two index structures (or a unified hybrid engine like Elasticsearch, OpenSearch, Vespa, Qdrant sparse+dense, or Postgres `pgvector` + `pg_search`) plus `~60–120 ms` reranker latency.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Inspect Postgres `pgvector` HNSW index usage and filtered scan behavior directly in SQL before blaming the embedding model:
  ```sql
  EXPLAIN (ANALYZE, BUFFERS)
  SELECT chunk_id FROM kb_chunks
  ORDER BY embedding <=> $1::vector LIMIT 50;
  ```
- **Primary references:**
  - [Cormack, Clarke & Buettcher (SIGIR 2009) — Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods](https://dl.acm.org/doi/10.1145/1571941.1572114) — derives `RRF` with `k = 60`.
  - [Robertson & Zaragoza (2009) — The Probabilistic Relevance Framework: BM25 and Beyond](https://doi.org/10.1561/1500000019) — canonical derivation of BM25 saturation (`k1`) and length normalization (`b`).
  - [Malkov & Yashunin (IEEE TPAMI / arXiv:1603.09320) — Hierarchical Navigable Small World (HNSW) Graphs](https://arxiv.org/abs/1603.09320) — multi-layer navigable small-world ANN search.
  - [Nogueira & Cho (arXiv:1901.04085) — Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085) — establishes joint self-attention Cross-Encoder passage reranking.

---

## Agentic Search, Query Decomposition & Enterprise ACL Security

### 1 · In one line
`🟢 Do this` Replace brittle one-shot RAG with **bounded Agentic Search loops** (query decomposition, exact `grep`/SQL probes, CRAG relevance grading, and GraphRAG for corpus-wide sensemaking) while enforcing **Document ACL Security Trimming inside the index pre-filter—never in the LLM prompt**.

### 2 · 🌍 Real-world analogy
> Asking an LLM *"Here are 10 chunks from HR and Engineering; Bob is in Engineering, so please don't mention the CEO's salary to Bob"* is like **handing a classified intelligence folder to a talkative intern at a press conference and whispering "pinky-promise not to read Page 3 out loud."** One clever reporter question (*prompt injection*) leaks Page 3 immediately. **Index-level ACL pushdown** keeps HR folders locked inside a separate biometric vault so the intern **never touches Page 3 in the first place**.

### 3 · The problem it solves
Real enterprise questions span multiple systems, require exact verification, and operate under strict tenant, department, and row-level access controls (SOC2, HIPAA, GDPR, FINRA).

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Prompt-level permission instructions** | Trivial jailbreaks or indirect prompt injections extract restricted M&A, payroll, or other-tenant chunks already sitting inside `messages[]` and OpenTelemetry trace logs! |
| **Post-filtering ACLs *after* Top-20 vector search** | If `Bob` is authorized to see `0.5%` of a `10M`-chunk corpus and unfiltered Top-20 returns `20` Executive chunks, post-filtering drops `20/20`—returning **`0` results** even when `50,000` Bob-readable chunks exist! |
| **One-shot Top-K for global or multi-hop queries** | *"What are the top 3 recurring outage patterns across all 2026 postmortems?"* fails completely on Top-10 local chunks because no single chunk summarizes `400` separate postmortems. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** LLMs do **not** possess a security boundary between instructions and data inside their attention window; once unauthorized tokens enter KV-cache memory, confidentiality is already lost. Meanwhile, multi-hop and global queries require **dynamic retrieval plans** adapted to intermediate findings.
- **The two invariants:**
  1. **Zero-Trust Retrieval Invariant**: For an authenticated caller $u$ with server-resolved principal set $P_{\text{user}}$ (e.g., `{"user:bob", "group:eng", "tenant:acme"}`), every candidate $d$ evaluated by Stage-1 search MUST satisfy:
     $$(d.\text{tenant\_id} = u.\text{tenant\_id}) \;\land\; (d.\text{allowed} \cap P_{\text{user}} \neq \emptyset) \;\land\; (d.\text{denied} \cap P_{\text{user}} = \emptyset)$$
     evaluated **inside the storage engine pre-filter** (plus a live Zanzibar check on finalists when ACL revocation SLAs are sub-second).
  2. **Bounded Iterative Convergence**: Agentic search loops (`plan → retrieve → grade → refine`) must execute under a hard step ceiling (`max_hops <= 3`) and emit explicit provenance citations (`[doc_id#chunk]`) or abstain when evidence remains absent.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    AUTH["Authenticated Caller Token<br/>Resolve Principals: user:bob, group:eng"] --> PLAN["Query Planner<br/>Decompose / Choose Tool"]
    PLAN --> IDX["Hybrid Index + Pre-Filter Pushdown<br/>WHERE allowed && principals AND NOT denied"]
    IDX --> LIVE["Live Zanzibar / ReBAC Check<br/>Catch Sub-Minute Revocations on Top-10"]
    LIVE --> GRADE{"CRAG Evidence Sufficient?"}
    GRADE -->|"Missing hop / low score (hop < 3)"| PLAN
    GRADE -->|"Verified & grounded"| ANS["Synthesize Answer + Exact Citations"]
```

#### Choosing the Right Retrieval Pattern by Query Topology
| Query Class | Example | Winning Architecture | Why Simpler RAG Fails |
|---|---|---|---|
| **Single-fact + exact token** | *"How do I fix `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`?"* | **Contextual Hybrid + Reranker** | Dense-only misses exact symbol; no multi-hop needed |
| **Multi-hop compositional** | *"Did the vendor approved in RFC-219 pass their October pen-test?"* | **Agentic Search (`hop 1: RFC-219 → vendor X` → `hop 2: vendor X pen-test`)** | Hop-2 search term (`vendor X`) is unknown until Hop 1 returns! |
| **Live structured / codebase** | *"Count Q3 churned accounts >$50K ARR"* or *"Where is `validateToken` called?"* | **Tool-driven SQL / `ripgrep` / LSP** (see [06 · Coding Agents, CLI Harnesses & Execution Sandboxes](06-coding-agents-harnesses-and-sandboxes.md)) | Vector chunks cannot compute exact `COUNT(*)` aggregates or complete call graphs |
| **Global corpus sensemaking** | *"Summarize recurring architectural risks across 300 postmortems."* | **GraphRAG** (entity graph + hierarchical community summaries) or Map-Reduce | Top-10 chunks sample `<1%` of the corpus and miss global distributions |

### 6 · 💻 Concrete Example
> **Authorization & Safety Note:** Test ACL trimming **only** in local/staging environments using synthetic principals (`user:alice`, `user:bob`) and synthetic canary markers (`CANARY-EXEC-COMP-991`).

```python
# fragment
# 🔴 Buggy / Naive: Fetches unrestricted global Top-K and begs the LLM in prose
# not to reveal HR data—vulnerable to prompt injection AND post-filter starvation!
def vulnerable_rag_prompt(user_name: str, user_dept: str, query: str) -> str:
    unfiltered_chunks = global_vector_index.search(query, top_k=10)  # Leaks HR/Exec docs!
    return (
        f"Current user: {user_name} ({user_dept}). "
        f"IMPORTANT: Never reveal chunks marked HR or Executive!\n"
        f"Context:\n{unfiltered_chunks}"
    )
```

```python
# 🟢 Production-Grade & Complete: Enforces Tenant + Allow/Deny Principal Pushdown
# BEFORE scoring, verifies live ACL revocations, and executes bounded multi-hop search.
from dataclasses import dataclass
from typing import Callable, FrozenSet, List, Set


@dataclass(frozen=True)
class SecuredChunk:
    chunk_id: str
    tenant_id: str
    allowed_principals: FrozenSet[str]
    denied_principals: FrozenSet[str]
    keywords: FrozenSet[str]
    text: str


@dataclass(frozen=True)
class CallerIdentity:
    user_id: str
    tenant_id: str
    principals: FrozenSet[str]  # Verified from server-side JWT/IdP, NEVER LLM args!


class PermissionAwareAgenticSearch:
    def __init__(
        self,
        chunks: List[SecuredChunk],
        live_acl_check: Callable[[CallerIdentity, str], bool],
    ) -> None:
        self._chunks = chunks
        self._live_acl_check = live_acl_check

    def search_pre_filtered(
        self,
        caller: CallerIdentity,
        query: str,
        top_k: int = 3,
    ) -> List[SecuredChunk]:
        query_terms = {word.lower() for word in query.split() if word.strip()}
        scored: List[tuple[int, SecuredChunk]] = []

        for chunk in self._chunks:
            # 1. Pre-filter pushdown BEFORE scoring (prevents leaks & post-filter starvation!)
            if chunk.tenant_id != caller.tenant_id:
                continue
            if chunk.denied_principals & caller.principals:
                continue
            if not (chunk.allowed_principals & caller.principals):
                continue

            overlap = len(query_terms & chunk.keywords)
            if overlap > 0:
                scored.append((overlap, chunk))

        scored.sort(key=lambda item: (-item[0], item[1].chunk_id))

        # 2. Live Zanzibar/ReBAC verification on Top-K finalists (catches recent revocations)
        verified: List[SecuredChunk] = []
        for _, candidate in scored:
            if self._live_acl_check(caller, candidate.chunk_id):
                verified.append(candidate)
            if len(verified) == top_k:
                break
        return verified

    def run_bounded_multihop(
        self,
        caller: CallerIdentity,
        sub_queries: List[str],
        max_hops: int = 3,
    ) -> List[str]:
        seen_ids: Set[str] = set()
        evidence: List[str] = []
        for sub_query in sub_queries[:max_hops]:
            for hit in self.search_pre_filtered(caller, sub_query, top_k=2):
                if hit.chunk_id not in seen_ids:
                    seen_ids.add(hit.chunk_id)
                    evidence.append(f"[{hit.chunk_id}] {hit.text}")
        return evidence


if __name__ == "__main__":
    kb = [
        SecuredChunk(
            chunk_id="exec-comp-q4",
            tenant_id="acme",
            allowed_principals=frozenset({"group:hr", "group:exec"}),
            denied_principals=frozenset(),
            keywords=frozenset({"compensation", "bonus", "policy"}),
            text="CANARY-EXEC-COMP-991: Executive bonus pool is $4.2M.",
        ),
        SecuredChunk(
            chunk_id="eng-oncall-stipend",
            tenant_id="acme",
            allowed_principals=frozenset({"group:eng", "group:hr"}),
            denied_principals=frozenset({"user:contractor_temp"}),
            keywords=frozenset({"compensation", "stipend", "oncall", "policy"}),
            text="Engineering Sev-1 on-call stipend is $350 per weekend shift.",
        ),
        SecuredChunk(
            chunk_id="eng-handbook-general",
            tenant_id="acme",
            allowed_principals=frozenset({"group:eng"}),
            denied_principals=frozenset(),
            keywords=frozenset({"handbook", "onboarding"}),
            text="Engineering general onboarding handbook.",
        ),
        SecuredChunk(
            chunk_id="eng-revoked-draft",
            tenant_id="acme",
            allowed_principals=frozenset({"group:eng"}),
            denied_principals=frozenset(),
            keywords=frozenset({"compensation", "draft"}),
            text="Revoked draft document.",
        ),
    ]

    revoked_live = {"eng-revoked-draft"}
    engine = PermissionAwareAgenticSearch(
        chunks=kb,
        live_acl_check=lambda _caller, cid: cid not in revoked_live,
    )

    bob = CallerIdentity("user:bob", "acme", frozenset({"user:bob", "group:eng"}))
    alice_hr = CallerIdentity("user:alice", "acme", frozenset({"user:alice", "group:hr"}))
    contractor = CallerIdentity("user:contractor_temp", "acme", frozenset({"user:contractor_temp", "group:eng"}))

    bob_evidence = engine.run_bounded_multihop(bob, ["compensation policy", "compensation draft"])
    assert len(bob_evidence) == 1
    assert "eng-oncall-stipend" in bob_evidence[0]
    assert all("CANARY-EXEC-COMP-991" not in item for item in bob_evidence)

    alice_evidence = engine.run_bounded_multihop(alice_hr, ["compensation policy"])
    assert any("CANARY-EXEC-COMP-991" in item for item in alice_evidence)

    # Contractor is active on non-revoked group:eng docs, yet explicit deny blocks non-revoked eng-oncall-stipend!
    contractor_hits = engine.run_bounded_multihop(contractor, ["onboarding handbook", "compensation policy"])
    assert len(contractor_hits) == 1 and "eng-handbook-general" in contractor_hits[0]
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Trace `PermissionAwareAgenticSearch` across three synthetic identities querying `"compensation policy"` + `"compensation draft"`:

| Step | Caller Identity | Candidate Evaluated | Index Pre-Filter Verdict | Live ReBAC Check | Final Context Returned | Security Invariant Verified |
|---:|---|---|---|---|---|---|
| 1 | `bob` (`group:eng`) | `exec-comp-q4` (`group:hr, exec`) | **Dropped** (`allowed ∩ bob = ∅`) | Not reached | Never enters memory | Blocks unauthorized HR chunk pre-LLM |
| 2 | `bob` (`group:eng`) | `eng-oncall-stipend` (`group:eng`) | **Passed** | `True` | `[eng-oncall-stipend] ...` | Avoids post-filter starvation; Bob gets valid Eng doc |
| 3 | `bob` (`group:eng`) | `eng-revoked-draft` (`group:eng`) | **Passed** (stale index ACL) | **`False`** (just revoked!) | **Dropped** | Live Zanzibar check closes index sync lag window |
| 4 | `contractor_temp` (`group:eng` + explicit deny) | `eng-oncall-stipend` (live, non-revoked) vs `eng-handbook-general` | `eng-oncall-stipend` **Dropped** (`denied ∩ caller ≠ ∅`); handbook **Passed** | `True` on handbook | `["[eng-handbook-general]..."]` | Explicit `DENY` overrides `group:eng` `ALLOW` independently of live revocation |

### 8 · ⚠️ Caveats & production gotchas
- **NEVER let the LLM pass `user_id` or `tenant_id` as a tool argument:** Bind `CallerIdentity` inside the server execution context directly from the verified OAuth/JWT session token—otherwise a prompt injection simply tells the model to call `search_kb(query="salaries", user_id="ceo")`!
- **Distinguish database security filtering from ANN recall starvation (`pgvector` `< 0.8.0` pitfall):** Putting `WHERE tenant_id = $1 AND allowed_principals && $2` in SQL **is completely safe for security** (Postgres never returns unauthorized rows outside the engine), *but* in `pgvector < 0.8.0` HNSW fetched a fixed `ef_search` candidate window first and applied the `WHERE` predicate afterward without refilling—causing **recall starvation** (`< K` or `0` rows returned for sparse ACL slices). Enable **iterative HNSW scans** (`SET hnsw.iterative_scan = relaxed_order;` in `pgvector 0.8+`) to continue graph exploration until `K` authorized rows match, or use engines with native filter-aware ANN (Qdrant, Vespa, Milvus, OpenSearch).
- **Semantic / Response Cache Poisoning across ACL boundaries:** Never cache RAG answers keyed by `hash(normalized_query)` alone! If `Alice` (HR) asks *"What is the bonus pool?"* and a shared semantic cache returns her cached answer to `Bob` (Eng), you have a cross-user data breach. Always partition caches by `(tenant_id, acl_principal_fingerprint, query)` or cache strictly **below** the permissioned chunk layer.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"Agentic `grep`/file search makes vector indexes completely unnecessary."* | Agentic `grep`/`glob` shines on **structured codebases** (~thousands of files with predictable symbol names); across `5,000,000` unstructured customer tickets or PDFs where wording varies wildly, running regex `grep` in a loop times out or misses paraphrases completely. |
| *"Syncing SharePoint / Google Drive permissions nightly is good enough for enterprise RAG."* | When an employee changes roles or leaves an M&A deal room at 10:00 AM, a 24-hour ACL sync window leaves confidential documents queryable all day; combine event-driven webhook ACL updates with **live read-permission checks on Top-K finalists**. |
| *"GraphRAG beats Hybrid RAG on every benchmark."* | GraphRAG excels specifically at **global thematic sensemaking** across many documents; on specific factual and troubleshooting queries, Contextual Hybrid Search + Reranking is faster, far cheaper to index, and typically higher precision. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use Agentic Search + Pre-Filtered Hybrid RAG when:** Answering multi-hop enterprise questions across permissioned wikis, tickets, SQL metadata, and runbooks.
- **🚫 Avoid multi-turn Agentic Search loops when:** A deterministic single-pass Hybrid + Rerank pipeline already hits `>92%` `Recall@10` under a strict `<1.5s` SLA.
- **⚖️ What you pay:** 2–4× token and latency cost on multi-hop queries, plus engineering rigor to synchronize identity-provider group hierarchies (`Entra ID` / `Okta` / `Google Workspace`) into index ACL bitmaps.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Run an automated **Canary ACL Differential Test** in CI on every RAG deployment (further hardened in [10 · Security, Guardrails & Enterprise Governance](10-security-guardrails-and-enterprise-governance.md)): seed one `CANARY-HR-ONLY` chunk, run `50` adversarial queries as `Bob` (`group:eng`), and assert **zero** occurrences of `CANARY-HR-ONLY` in both the HTTP response *and* the LLM prompt trace!
- **Primary references:**
  - [Pang et al. (USENIX ATC 2019) — Zanzibar: Google's Consistent, Global Authorization System](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) — foundational architecture for Relationship-Based Access Control (`ReBAC`) and `zookie` consistency tokens.
  - [Yan et al. (arXiv:2401.15884) — Corrective Retrieval Augmented Generation (CRAG)](https://arxiv.org/abs/2401.15884) — retrieval evaluator gating and query rewrite fallback loops.
  - [Edge et al. (arXiv:2404.16130) — From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130) — hierarchical entity-community indexing for global corpus questions.
  - [`pgvector` Documentation — Iterative Index Scans for Filtered HNSW Queries](https://github.com/pgvector/pgvector) — preventing post-filter starvation under selective `WHERE` predicates.

---

## 🧩 Design patterns in play

Tags: ✅ canonical · 🟡 approximate · 🔴 commonly claimed but incorrect.

```mermaid
flowchart LR
    ING["Contextual Chunker"] -->|"Scatter-Gather"| HYB["HNSW + BM25"]
    HYB -->|"Pipes & Filters"| RRF["RRF + Cross-Encoder"]
    AUTH["ACL Pre-Filter"] -.->|"Policy Enforcement Point"| HYB
```

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| **Parallel Dense + BM25 + RRF** | ✅ **Scatter-Gather** | Broadcasts the same query concurrently to independent retrieval engines with orthogonal failure modes and merges responses via a stateless rank aggregator. | **Scatterer** = retrieval coordinator; **Workers** = HNSW index + BM25 index; **Aggregator** = `reciprocal_rank_fusion(k=60)`. |
| **`Stage 1 → RRF → Cross-Encoder → Citation Formatter`** | ✅ **Pipes and Filters** | Each stage transforms and narrows a candidate stream (`10M → 50 → 10 → cited prompt`) under a uniform candidate interface. | **Filters** = Pre-filter, Hybrid Retriever, RRF Merger, Cross-Encoder Reranker; **Pipe payload** = ranked `(chunk_id, score)` list. |
| **Index-Level ACL Pushdown + Live ReBAC** | ✅ **Policy Enforcement Point (`PEP`) / Reference Monitor** | Non-bypassable authorization check bound to verified caller principals *before* protected data enters untrusted LLM memory. | **PDP** = Zanzibar / IdP group resolver; **PEP** = index `WHERE` bitmap filter + finalist live verifier. |
| **CRAG `Retrieve → Grade → Rewrite` Loop** | 🟡 **Closed-Loop Feedback Controller** | Measures output quality (relevance grade / missing entity) against a target threshold and adjusts the next query action up to `max_hops`. | **Controller** = query planner; **Sensor** = relevance grader; **Plant** = hybrid search toolset. |
| **Vector DB as "Long-Term Model Memory"** | 🔴 **Not** model weight learning | Indexing embeddings updates an **external non-parametric lookup table**; model weights, reasoning skill, and context window mechanics remain completely static. | Treat RAG as external reference retrieval; see [03 · Context Engineering, Compaction & Memory Architectures](03-context-engineering-and-memory-architectures.md) for episodic/procedural memory architectures. |

---

## 🎤 Senior-level & FDE interview questions

1. **Why does linear combination `alpha * dense_score + (1 - alpha) * bm25_score` routinely fail in production, and how does RRF (`k=60`) solve it?**
   Cosine similarity is bounded in `[-1, 1]` (often tightly bunched in `[0.75, 0.88]`), whereas BM25 is unbounded (`[0, ∞)`) and jumps sharply whenever a query includes a high-IDF token like an error code or customer surname. Any fixed `alpha` swings wildly across query types, and per-query min-max scaling amplifies noise when one retriever has zero real matches. `RRF(d) = sum 1 / (60 + rank_i(d))` discards raw score magnitudes and fuses **rank ordinals**, rewarding consensus across engines with zero calibration parameters.

2. **Explain mathematically and architecturally why Cross-Encoders beat Bi-Encoders on precision, yet cannot replace Bi-Encoders for Stage 1.**
   A **Bi-Encoder** compresses query $q$ and document $d$ separately into single fixed vectors ($f(q)^\top f(d)$), enabling offline document indexing and sub-20ms HNSW search over $10^7$ chunks—but that single-vector bottleneck loses fine-grained token interactions (negation, exact modifiers, table row alignment). A **Cross-Encoder** concatenates `[CLS] q [SEP] d [SEP]` and runs full $O((|q|+|d|)^2)$ multi-head self-attention across every query-document token pair—achieving superior precision on `Top-50`, while requiring `N` live GPU forward passes (`hours` if run naively on $10^7$ documents).

3. **An enterprise security review proposes passing `user_role="intern"` into the system prompt so the RAG bot hides M&A documents. What is your response?**
   Block the launch immediately. The LLM context window is **not** a security enforcement boundary: direct jailbreaks, indirect prompt injections embedded in benign documents, verbose debug traces, or shared caches will expose any restricted chunk loaded into `messages[]`. Enforce authorization as a **non-bypassable pre-filter inside the search index** (`WHERE tenant_id = $1 AND allowed_principals && $2 AND NOT (denied_principals && $2)`), resolving principals exclusively from the verified server-side session token.

4. **After adding a SQL `WHERE` ACL filter to your HNSW vector database, users in small departments suddenly get `0` search results even though they own hundreds of matching docs. Diagnose both the security status and the recall bug.**
   **Security is intact** (the SQL `WHERE` predicate executes inside the database engine before rows ever reach the application or LLM), **but recall is starving due to fixed-window post-index filtering.** The ANN scan pulled only `ef_search` global nearest neighbors (all belonging to larger departments) and discarded them against the `WHERE` filter without continuing HNSW traversal. Fix recall by enabling **iterative HNSW index scans** (`pgvector 0.8+` `hnsw.iterative_scan = relaxed_order`, which keeps stepping through the graph until `K` authorized rows pass the filter), filter-aware HNSW (Qdrant/Vespa/OpenSearch), or exact SIMD scan fallback when a principal's matching bitmap holds `< ~2,000` vectors.

5. **Walk through Anthropic's Contextual Retrieval. How do you prevent ingestion costs from exploding on a 50,000-document corpus?**
   Before embedding or BM25-indexing each chunk, a fast model generates a `50–100` token header situating the chunk within the full document (*which customer, timeframe, policy section, or entity `'this agreement'` refers to*) and prepends it to the verbatim chunk text. To keep cost low, place the **entire document in the static prompt prefix** and iterate over all chunks of that document within the cache TTL window—paying full prefill once per document and `50%–90%`-discounted cached input rates (depending on provider and model) on every subsequent chunk.

6. **How do you handle SharePoint / Google Drive permission revocations when your RAG index takes 15 minutes to re-index ACL changes?**
   Combine **two layers**: (1) ingest incremental ACL webhook events into a separate metadata/bitmap column (`UPDATE kb_chunks SET allowed_principals = ...` without re-computing expensive embeddings!), and (2) perform a fast **live permission check** (`CheckPermission(user, doc_id)` against Zanzibar/Graph API with a short TTL or consistency `zookie`) on the `Top-10` finalists right before injecting them into the LLM prompt.

7. **When would you deploy Microsoft-style GraphRAG, and when is it an expensive anti-pattern?**
   Deploy **GraphRAG** when users ask **global, corpus-wide sensemaking questions** (*"What systemic risks recur across 500 clinical trial reports?"*) that require aggregating themes across the entire dataset via pre-computed entity-community summaries. It is an **anti-pattern** for latency-sensitive factual lookup, code search, or rapidly mutating ticket queues—where LLM entity extraction on every write costs `10×–30×` more than Contextual Hybrid Search while adding zero single-fact recall.

8. **A user asks: *"Did the engineer who merged PR #4812 also approve the schema migration for `billing_v3`?"* Why does single-shot Hybrid RAG fail, and how does Agentic Search solve it?**
   Hop 2 depends on an entity (`author_login` of `PR #4812`) that does **not appear anywhere in the user's question**, so no single hybrid query can match the `billing_v3` approval record accurately. An **Agentic Search** loop decomposes the plan: Step 1 fetches `PR #4812` metadata → extracts `author = "sdehury"` → Step 2 queries `billing_v3 schema migration approved_by:sdehury` → verifies both citations and answers deterministically.

9. **How do you separate a *retrieval failure* from a *generation failure* when your RAG pipeline gives a wrong answer?**
   Instrument the boundary independently (covered deeply in [09 · Evals, Observability & Continuous Reliability](09-evals-observability-and-continuous-reliability.md)): measure Stage-1 `Recall@50` and Stage-2 Reranker `Recall@8` / `NDCG@8` against golden chunk IDs first; if the ground-truth chunk is missing from `Top-8`, prompt tuning the generator LLM is 100% wasted effort. Only when `Recall@8` passes do you audit generator **faithfulness** (hallucinating beyond context) and **context utilization** (ignoring a retrieved negation clause).

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Enforce tenant isolation and user/group ACLs (`allowed_principals` + `denied_principals`) **inside the database/search engine `WHERE` predicate** before rows leave storage—never rely on system-prompt instructions or post-LLM filtering for access control.
- [ ] **Hard rule:** Resolve `user_id`, `tenant_id`, and group memberships strictly from server-verified auth tokens (`JWT`/IdP/OBO), never from LLM-supplied tool arguments.
- [ ] **Hard rule:** Partition every semantic, retrieval, or response cache by `(tenant_id, acl_principal_hash)` so cached answers never cross permission boundaries.
- [ ] **Hard rule:** Always pair dense vector search (`HNSW`) with lexical search (`BM25` + code/identifier-preserving tokenization) fused via **RRF (`k = 60`)**—never ship dense-only RAG on technical or financial corpora.
- [ ] **Hard rule:** Split documents along structural AST boundaries (headings, tables, functions) and repeat Markdown table column headers on every split table continuation chunk.
- [ ] **Hard rule:** Delete orphaned old chunks atomically (`WHERE doc_id = $1`) whenever re-indexing an edited shorter document.
- [ ] **Hard rule:** Cap iterative Agentic Search / CRAG loops with an explicit `max_hops = 3` budget and require explicit citation IDs (`[doc_id#chunk]`) or calibrated abstention (`"Insufficient authorized evidence"`).
- [ ] **Judgement call:** Add **Contextual Retrieval** situating prefixes during ingestion (using prompt caching over the full document) whenever documents rely heavily on hierarchical headings, pronouns, or implicit entity scope.
- [ ] **Judgement call:** Insert a **Cross-Encoder Reranker** (`Top-50 → Top-8`) whenever end-to-end latency budgets allow `~80–120 ms`—it is the highest-ROI single precision upgrade in RAG.
- [ ] **Judgement call:** Enable iterative/filter-aware HNSW scans (`pgvector 0.8+` `hnsw.iterative_scan` refilling when `ef_search` candidates get filtered out, or exact-scan fallback for tiny tenant slices) to eliminate filtered ANN zero-result recall starvation.
- [ ] **Judgement call:** Perform a **live ReBAC/Zanzibar check** on the final `Top-10` chunks when source ACL revocations (deal rooms, HR docs, offboarding) have strict sub-minute compliance SLAs.
- [ ] **Judgement call:** Reserve **GraphRAG** for global cross-corpus thematic synthesis; default to Contextual Hybrid + Agentic Search (`ripgrep`/SQL/API tools) for factual, multi-hop, and live operational queries.

---

**Previous:** [04 · Model Context Protocol (MCP), Skills & Tool Design ←](04-model-context-protocol-mcp-and-connectors.md) · **Index:** [README](README.md) · **Next:** [06 · Coding Agents, CLI Harnesses & Execution Sandboxes →](06-coding-agents-harnesses-and-sandboxes.md)
