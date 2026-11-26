# 06 · Coding Agents, CLI Harnesses & Execution Sandboxes

> **A frontier model is only half of a coding agent—the other half is the Agent-Computer Interface (ACI) harness and the kernel isolation boundary wrapped around it.**
> Hand the exact same model raw `vim`, unbounded `cat`, fragile line-number diffs, and an unsandboxed host shell, and it will corrupt files, overflow its own context window, and leak `env` secrets on the first prompt-injected `Makefile`. Production harnesses (Claude Code, GitHub Copilot CLI, Codex CLI, Cursor, SWE-agent, OpenHands) win through **uniqueness-checked surgical edits**, **compiler/LSP verification loops**, **Git worktree isolation**, and **hardware or syscall sandboxes (`Seatbelt`/`Landlock`, `gVisor`, `Firecracker`) paired with secret-injecting egress proxies**.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[Coding agent harness & ACI](#anatomy-of-a-production-coding-agent-harness) ·
[Instruction hierarchy & worktrees](#repository-instruction-hierarchy--git-worktrees) ·
[Sandboxes & kernel isolation](#code-execution-sandboxes--kernel-isolation-internals) ·
[Patterns](#-design-patterns-in-play) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine hiring a **brilliant robotic surgeon (`LLM`)**:
> 1. **The Harness & ACI**: You don't hand a robot a rusty kitchen knife (`sed -i`) or ask it to rebuild the patient's entire organ from scratch (`whole-file rewrite`). You equip it with a **guided laser scalpel** (`old_str → new_str` uniqueness-checked edit) that refuses to cut unless the target tissue landmarks match *uniquely*, plus an **instant biopsy monitor** (`LSP + pytest` verification loop) that beeps the millisecond a suture is misaligned.
> 2. **Git Worktrees**: When three surgeons operate in parallel, they don't crowd around one operating table bumping elbows (`.git/index.lock`); each gets an **isolated operating suite (`git worktree`)** backed by the same central hospital blood bank (`.git/objects`).
> 3. **Execution Sandbox & Egress Proxy**: Finally, when testing an untrusted experimental culture (`npm install` / LLM-generated `bash`), you run it inside a **negative-pressure BSL-4 glovebox (`Firecracker MicroVM`)**—never handing your master hospital keycard (`GITHUB_TOKEN`) inside the box, instead swiping badges at an **outside airlock proxy**.

### Compass: How to read this chapter if you're new

| Concept | Plain-English Role | The #1 Question It Answers |
|---|---|---|
| **SWE-agent ACI & Surgical `edit`** | Purpose-built navigation (`ripgrep`, `glob`, windowed `view`) and context-anchored `old_str → new_str` file mutations with syntax/linter guardrails. | *"Why do agents corrupt code with raw line-number diffs or whole-file rewrites?"* |
| **Deterministic Verification Loops** | Closing every edit cycle with fast AST checks, LSP diagnostics, typecheckers (`tsc`/`mypy`), and targeted unit tests. | *"What turns a brittle one-shot code generator into a self-correcting autonomous engineer (e.g., jumping from ~60% to ~90%+ pass rates in illustrative multi-turn loops)?"* |
| **`AGENTS.md` Hierarchy & Git Worktrees** | Lazy directory-scoped repository memory plus zero-copy parallel checkout directories sharing `.git/objects`. | *"How do 4 parallel coding subagents edit the same repo simultaneously without trampling each other's files?"* |
| **Seatbelt/Landlock vs. gVisor vs. Firecracker** | Choosing between local OS process restrictions, user-space syscall interception, and KVM hardware-virtualized MicroVMs. | *"Why is a plain `docker run` container NOT a safe multi-tenant sandbox for untrusted LLM code?"* |
| **Network Egress Proxy Secret Injection** | Keeping real API tokens out of sandbox `env` variables and injecting auth headers at a host-allowlisted outbound proxy. | *"How can a sandboxed agent push to GitHub without prompt injection stealing `GITHUB_TOKEN`?"* |

---

## Precise definitions

Coding-agent infrastructure spans compiler tooling, Git internals, and Linux kernel virtualization. Pin down exact meanings first:

| Term | Plain-English + Formal runtime meaning | Senior FDE trap |
|---|---|---|
| **Agent-Computer Interface (`ACI`)** | **Plain English:** The observation and action surface designed specifically for an LLM's cognitive strengths and blind spots (bounded outputs, context-anchored edits, immediate lint feedback)—coined by Princeton's **SWE-agent** paper. | Assuming a raw Linux bash terminal (`vim`, `cat`, `find /`, `sed`) is optimal for LLMs just because human engineers use it. |
| **Surgical `old_str → new_str` Edit** | **Plain English:** A file-mutation primitive (popularized by Anthropic's `str_replace_editor` in Oct 2024, building on SWE-agent's lint-guarded `edit`) requiring `old_str` to match **exactly `1` occurrence** (`count == 1`) before replacing it atomically with `new_str`. | Using `str.replace(old, new)` without a `count == 1` guard—silently mutating 5 identical `return False` lines across a 900-line module! |
| **LSP (`Language Server Protocol`)** | **Plain English:** Incremental compiler daemon (`tsserver`, `pyright`, `rust-analyzer`, `gopls`) providing symbol definitions, call references, and live type diagnostics in milliseconds. | Running full `mvn clean test` (`90s`) to catch a typo that LSP `textDocument/publishDiagnostics` flags in `40 ms`. |
| **Directory-Scoped Instructions (`AGENTS.md` / `CLAUDE.md`)** | **Plain English:** Hierarchical Markdown rulebooks placed at repo root and subdirectories (`services/payments/AGENTS.md`), merged root-to-leaf lazily when the agent touches files in that path. | Stuffing monorepo rules for 40 microservices into one 18,000-token root file instead of scoping rules to subdirectories. |
| **Git Linked Worktree (`git worktree`)** | **Plain English:** An additional checked-out working directory with its own isolated `HEAD` and staging `index`, sharing the single underlying `.git/objects` store with zero object duplication. | Running `git clone` 5 times for a 10 GB monorepo (`50 GB` disk + minutes of network wait) or running parallel agents in one working tree. |
| **OS Process Sandbox (`Seatbelt` / `Landlock` / `bwrap`)** | **Plain English:** Kernel LSM / seccomp policies restricting which paths and network sockets a local child process may open, **while still sharing the host OS kernel**. | Deploying `bubblewrap` or plain Docker alone to run *adversarial multi-tenant SaaS user code*—one host kernel CVE compromises the node. |
| **`gVisor` (`runsc` Sentry)** | **Plain English:** A user-space application kernel written in memory-safe Go that intercepts guest syscalls so untrusted processes never invoke most host Linux syscalls directly. | Ignoring `gVisor`'s filesystem I/O overhead on `node_modules`-heavy `npm install` / `git status` workloads without benchmarking first. |
| **`Firecracker` MicroVM** | **Plain English:** A minimalist Rust Virtual Machine Monitor (`VMM`) using Linux **KVM hardware virtualization** to boot an isolated guest kernel + rootfs in `< 125 ms` (`< 10 ms` from snapshot) with `< 5 MiB` memory overhead. | Using bloated legacy VMs (`QEMU` default PC model with PCI/USB/BIOS emulation taking `5–15s` to boot) when sub-100ms CoW MicroVM snapshots exist. |
| **Secret-Injecting Egress Proxy** | **Plain English:** An outbound HTTP/TLS proxy **outside** the sandbox that validates target hostnames (`api.github.com`) and swaps dummy sandbox tokens for real `Authorization` headers on the wire. | Passing `OPENAI_API_KEY` or `PROD_DB_URL` into `docker run -e ...`, where `env` or `/proc/self/environ` exposes it to any child script. |

> 🧠 **Reframe:** **Autonomy is a function of feedback loop tightness divided by blast radius.** Tight ACI tools (`edit` + `ripgrep` + `LSP` + `pytest`) let the agent converge rapidly; hardware/kernel sandboxes + worktrees + egress proxies guarantee a bad action cannot corrupt sibling tasks, the host OS, or production credentials.

---

## Anatomy of a Production Coding Agent Harness

### 1 · In one line
`✅ Canonical` Production coding harnesses wrap the LLM in a **poka-yoke Agent-Computer Interface (ACI)**—bounded `ripgrep`/`glob`/`view` navigation, **exact-uniqueness `old_str → new_str` surgical edits**, and **closed-loop syntax/LSP/test verification**—rather than raw whole-file rewrites or unconstrained shell streams.

### 2 · 🌍 Real-world analogy
> Editing a 1,500-line source file via **whole-file regeneration** is like **retyping an entire 40-page legal contract from memory just to change Clause 14.b**—you pay for 40 pages of typing, wait 45 seconds, and risk accidentally dropping Clause 29! Editing via **raw line-number diffs (`@@ -412,7 +412,9 @@`)** is like telling a printer *"replace words 3,410 through 3,428"* without counting accurately. **Uniqueness-checked `old_str → new_str` editing** quotes the exact sentence before and after Clause 14.b: if that exact 3-line block appears *once*, the swap is mathematically unambiguous; if `0` or `2+` times, the harness rejects the edit before touching disk.

### 3 · The problem it solves
Princeton's **SWE-agent** paper (`arXiv:2405.15793`) proved that the interface around the LLM is a first-order determinant of coding performance: on full SWE-bench, SWE-agent (GPT-4 Turbo) reached **`12.5%`** against **`3.8%`** for the prior non-interactive RAG baseline, and in its controlled **same-model SWE-bench Lite ablation**, replacing a raw bash-only shell (**`11.0%`**) with SWE-agent's purpose-built ACI (windowed 100-line viewer + lint-guarded `edit start_line:end_line` + bounded search) jumped resolution to **`18.0%`** (`~1.64×`). Anthropic subsequently evolved that edit primitive in October 2024 into **exact `old_str → new_str` string replacement (`str_replace_editor`)**, eliminating line-number counting altogether—a pattern now standard across Claude Code, GitHub Copilot CLI, and Cursor (alongside Codex CLI's context-anchored `apply_patch`).

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Whole-file regeneration (`write_file` on 1,200-line files)** | Emits `8,000+` output tokens (`~30–60s` generation latency), frequently truncates or emits `// ... rest of code unchanged ...` comments that silently delete production logic! |
| **Strict unified `diff`/`patch` with LLM-counted line numbers** | Transformers tokenize subwords, not 1-based line numbers; off-by-two hunk headers (`@@ -184,6 +184,8 @@`) cause `git apply` / `patch` rejections on valid fixes. |
| **Unbounded `cat` / `find .` / test runner stdout** | Running `cat dist/bundle.js` or a verbose test suite dumps `250,000` tokens of stack traces into `messages[]`, evicting architectural context in a single turn. |
| **Applying syntax-broken edits without immediate guardrails** | An unclosed parenthesis cascades across 4 subsequent edits until the file is unparseable and the agent gives up and rewrites from scratch. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Autoregressive LLMs excel at **copying local lexical anchors verbatim** (`old_str`) and generating compact local deltas (`new_str`), whereas they are unreliable at arithmetic line-offset counting and expensive at `O(file_size)` output token generation.
- **The invariant:** **Every file mutation must (1) match a unique verbatim anchor (`occurrences == 1`) in the current on-disk file, (2) preserve syntactic well-formedness (or surface diagnostics immediately), and (3) return bounded, high-signal verification output (`head/tail` + error summary) before the task can be marked complete.**
- **Why context-anchored patchers (`old_str → new_str` and V4A context diffs) work:** Whether implemented as Claude/Copilot's `edit(path, old_str, new_str)` or Codex CLI's `apply_patch` (`*** Update File` context hunks without brittle line numbers), anchoring on surrounding code lines turns silent corruption into a deterministic fast-fail diagnostic.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    TASK["Bug / Feature Prompt"] --> NAV["Bounded Discovery<br/>glob · ripgrep (glob+limit) · LSP refs"]
    NAV --> VIEW["Windowed File Read<br/>view(path, line_range)"]
    VIEW --> EDIT["Surgical Edit Gate<br/>Assert occurrences(old_str) == 1"]
    EDIT -->|"0 or >1 matches"| DIAG1["Reject + Return Match Line Hints"]
    DIAG1 --> VIEW
    EDIT -->|"Unique match"| VERIFY["Verification Funnel<br/>AST/LSP (<100ms) -> Targeted Test (<5s)"]
    VERIFY -->|"Compile / Test Failure"| DIAG2["Bounded Error Diff -> Self-Correct"]
    DIAG2 --> EDIT
    VERIFY -->|"Green"| DONE["Task Verified & Ready"]
```

Inside a staff-grade coding harness, four subsystems cooperate tightly:
1. **Search Hierarchy (`LSP / Symbol Index > glob > ripgrep --glob > shell`)**: `ripgrep` respects `.gitignore` automatically, skips binary/minified artifacts, and enforces `head_limit` so searches return in `< 50 ms` without overflowing context.
2. **Read-Before-Write & Optimistic Concurrency**: The harness tracks each file's last-read mtime/SHA-256; if a formatter, background watcher, or user edited the file since `view()`, `edit()` rejects stale mutations and prompts a fresh read.
3. **Syntax & LSP Fast-Reject Gate**: Checking `ast.parse` / Tree-sitter / `LSP publishDiagnostics` immediately after an edit catches missing imports, wrong argument counts, and syntax errors in `< 100 ms`—saving minutes of CI test spin-up.
4. **Targeted-to-Broad Test Escalation**: Run only the single test selector covering the touched module (`pytest tests/test_auth.py -k test_expired_jwt -q`) during iteration, escalating to full suite/lint checks once targeted tests turn green.

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Blind string.replace mutates EVERY matching block in the file
# silently and writes broken Python syntax directly onto disk!
def unsafe_blind_replace(file_path: str, old_snippet: str, new_snippet: str) -> None:
    raw_source = open(file_path, encoding="utf-8").read()
    # If old_snippet is "return None", all 6 functions in the file get corrupted!
    mutated = raw_source.replace(old_snippet, new_snippet)
    open(file_path, "w", encoding="utf-8").write(mutated)
```

```python
# 🟢 Production-Grade & Complete: Uniqueness-checked surgical editor with SHA-256
# read-before-write optimistic concurrency, overlapping-match detection, and AST guard.
import ast
import hashlib
from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class EditOutcome:
    applied: bool
    diagnostic: str


class SurgicalWorkspaceEditor:
    def __init__(self, initial_files: Dict[str, str]) -> None:
        self.files: Dict[str, str] = dict(initial_files)
        self._viewed_sha256: Dict[str, str] = {}

    @staticmethod
    def _sha256(text: str) -> str:
        return hashlib.sha256(text.encode("utf-8")).hexdigest()

    def view_file(self, path: str) -> str:
        content = self.files[path]
        self._viewed_sha256[path] = self._sha256(content)
        return content

    def apply_edit(self, path: str, old_str: str, new_str: str) -> EditOutcome:
        if path not in self.files:
            return EditOutcome(False, f"File not found: '{path}'. Use glob to verify path.")
        if not old_str or old_str == new_str:
            return EditOutcome(False, "old_str must be non-empty and differ from new_str.")

        content = self.files[path]
        current_sha = self._sha256(content)
        if self._viewed_sha256.get(path) != current_sha:
            return EditOutcome(
                False,
                f"Stale or unread file '{path}': call view_file() before editing so external changes are not overwritten.",
            )

        # Advance by +1 so even overlapping occurrences (e.g. 'aba' in 'ababa') are detected!
        match_lines: list[int] = []
        search_offset = 0
        while True:
            found_at = content.find(old_str, search_offset)
            if found_at == -1:
                break
            line_no = content.count("\n", 0, found_at) + 1
            match_lines.append(line_no)
            search_offset = found_at + 1

        if len(match_lines) == 0:
            return EditOutcome(
                False,
                f"0 matches for old_str in '{path}'. Re-read surrounding lines with view() to check exact indentation.",
            )

        if len(match_lines) > 1:
            return EditOutcome(
                False,
                f"Ambiguous old_str matched {len(match_lines)} locations at lines {match_lines}. "
                f"Include 2-3 surrounding context lines to make old_str unique.",
            )

        candidate = content.replace(old_str, new_str, 1)

        # Deterministic syntax gate for Python files BEFORE committing mutation
        if path.endswith(".py"):
            try:
                ast.parse(candidate, filename=path)
            except SyntaxError as exc:
                return EditOutcome(
                    False,
                    f"SyntaxError rejected at line {exc.lineno}: {exc.msg}. Original file preserved intact.",
                )

        self.files[path] = candidate
        self._viewed_sha256[path] = self._sha256(candidate)
        return EditOutcome(True, f"Applied surgical edit at line {match_lines[0]} (AST valid).")


if __name__ == "__main__":
    sample_module = (
        "def parse_header(raw: str) -> str:\n"
        "    if not raw:\n"
        "        return ''\n"
        "    return raw.strip()\n\n"
        "def parse_footer(raw: str) -> str:\n"
        "    if not raw:\n"
        "        return ''\n"
        "    return raw.lower()\n"
    )
    editor = SurgicalWorkspaceEditor({"parser.py": sample_module})

    # 0. Editing before view_file() -> rejected by SHA-256 read-before-write guard!
    unread = editor.apply_edit("parser.py", "return raw.lower()", "return raw.upper()")
    assert not unread.applied and "Stale or unread" in unread.diagnostic
    editor.view_file("parser.py")

    # 1. Ambiguous snippet ('return ''') hits lines 3 and 8 -> safely rejected!
    ambiguous = editor.apply_edit("parser.py", "        return ''", "        return 'EMPTY'")
    assert not ambiguous.applied and "[3, 8]" in ambiguous.diagnostic

    # 2. Syntax-broken edit -> safely rejected without corrupting parser.py!
    broken_syntax = editor.apply_edit(
        "parser.py",
        "def parse_footer(raw: str) -> str:\n    if not raw:\n        return ''",
        "def parse_footer(raw: str) -> str:\n    if not raw\n        return 'NONE'",
    )
    assert not broken_syntax.applied and "SyntaxError" in broken_syntax.diagnostic

    # 3. Context-anchored valid edit -> uniquely hits line 6 and passes AST check!
    clean = editor.apply_edit(
        "parser.py",
        "def parse_footer(raw: str) -> str:\n    if not raw:\n        return ''",
        "def parse_footer(raw: str) -> str:\n    if not raw:\n        return 'NONE'",
    )
    assert clean.applied and "line 6" in clean.diagnostic
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Follow `SurgicalWorkspaceEditor` through the four-step read-before-write and self-correction loop on `parser.py`:

| Step | Agent Call | `match_lines` / SHA Gate | AST Check | Disk State & Diagnostic Returned | Why ACI Design Saves the Run |
|---:|---|---|---|---|---|
| 0 | `apply_edit` before `view_file()` → then `view_file("parser.py")` | `_viewed_sha256` missing → recorded | Skipped | **Unchanged**; `"Stale or unread file..."` until viewed | Enforces read-before-write optimistic concurrency |
| 1 | `old_str = "        return ''"` | `[3, 8]` (`count = 2`) | Skipped | **Unchanged**; `"Ambiguous... lines [3, 8]. Include 2-3 surrounding lines"` | Prevents silent mutation of `parse_header` at line 3 |
| 2 | `old_str` includes `def parse_footer...`, `new_str` omits `:` (`if not raw`) | `[6]` (`count = 1`) | **Fails** (`SyntaxError line 7`) | **Unchanged**; `"SyntaxError rejected at line 7... Original file preserved"` | Blocks cascading syntax corruption immediately |
| 3 | Agent fixes missing `:` on `if not raw:` | `[6]` (`count = 1`) | **Passes** | **Committed** + SHA updated; `"Applied surgical edit at line 6 (AST valid)"` | Deterministic convergence in 1 lightweight retry |

### 8 · ⚠️ Caveats & production gotchas
- **CRLF (`\r\n`) vs. LF (`\n`) newline mismatches on Windows/cross-platform repos:** An LLM emits `\n` in JSON tool arguments while a Windows checkout holds `\r\n` on disk—causing `content.find(old_str)` to return `0` matches! Normalize line endings during matching and **preserve the file's original EOL convention** on write.
- **Tab vs. 4-space indentation traps in Go / Makefiles:** Display line numbers in `view()` with a clear separator (`  42→\tfmt.Println(...)`) that is never confused with leading spaces, and reject spaces-for-tabs in `Makefile` recipes.
- **Agent "cheating" green tests by deleting assertions or adding `@pytest.mark.skip`:** Verification loops only guarantee the test exit code is `0`! Pair test execution with a diff review check (or subagent `code-review` pass; see [07 · Multi-Agent Systems, Subagent Topologies & Protocols](07-multi-agent-systems-and-subagent-topologies.md)) verifying existing assertions were not weakened.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"Better frontier models don't need specialized edit/search tools—just give them `bash`."* | Even top coding models burn `2×–4×` more tokens and hit avoidable `sed`/escaping/truncation bugs without structured `view`/`edit`/`ripgrep` ACI primitives. |
| *"Running the entire test suite after every single file edit maximizes reliability."* | Running a 12-minute integration suite on every intermediate edit stalls iteration and exhausts timeouts; use **tiered verification** (`AST/LSP → single unit test → package suite`). |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use `old_str → new_str` / context-anchored patching when:** Modifying any existing file larger than `~60` lines.
- **✅ Use whole-file `create` / atomic overwrite when:** Scaffolding brand-new files or replacing tiny (`< 40` line) generated config files completely.
- **⚖️ What you pay:** Occasional `0-match` or `multi-match` retries (`~1` extra lightweight tool turn) in exchange for eliminating silent code deletion and line-offset corruption.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Measure your coding agent's **Edit Reject & Recovery Rate** in telemetry traces (`edit_attempts_total` vs. `edit_uniqueness_rejections` vs. `syntax_gate_rollbacks`); a healthy harness catches `100%` of ambiguous/syntax-broken edits before test invocation.
- **Primary references:**
  - [Yang et al. (Princeton NLP, NeurIPS 2024) — SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) — establishes ACI design principles, windowed viewing, and lint-guarded editing.
  - [Language Server Protocol (LSP) 3.17 Specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/) — standard diagnostics, symbol lookup, and workspace edit contracts.

---

## Repository Instruction Hierarchy & Git Worktrees

### 1 · In one line
`🟢 Do this` Codify build commands and architectural invariants in **lazy, directory-scoped instruction files** (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`), and isolate every parallel coding agent inside its own **Git linked worktree (`git worktree add`)** so concurrent tasks never collide on `.git/index.lock` or dirty files.

### 2 · 🌍 Real-world analogy
> **`AGENTS.md` scoping** works like **laboratory door placards**: the building lobby posts general fire-exit rules (`root AGENTS.md`), while the High-Voltage Lab posts specific grounding rules right on *its* door (`hardware/power/AGENTS.md`)—chemists on Floor 2 never have to memorize High-Voltage rules. **Git Worktrees** give four engineers **four private workbenches** wired into the **same central parts warehouse (`.git/objects`)**—each workbench holds a different blueprint branch and half-assembled prototype without duplicating the warehouse or knocking parts off a coworker's desk.

### 3 · The problem it solves
Enterprise monorepos contain hundreds of packages with conflicting toolchains (`pnpm` in `web/`, `uv` in `ml/`, `bazel` in `core/`), and teams increasingly dispatch `3–8` parallel background coding agents simultaneously.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **No repo instruction file (re-discovering commands every session)** | Every new agent session wastes `5–8` turns guessing `pytest` vs. `poetry run pytest` vs. `uv run pytest -m "not integration"`, failing repeatedly on missing flags. |
| **One giant 15,000-token root `AGENTS.md` for a 50-service monorepo** | Every frontend CSS tweak pays `15,000` tokens of Rust kernel and Airflow DAG instructions, diluting model compliance on the 5 rules that actually apply! |
| **Running 2+ concurrent agents inside the same Git working directory** | Agent A runs `git checkout -b fix/auth` or `git commit -a` mid-way through Agent B's edits—hitting `fatal: Unable to create '.git/index.lock': File exists` or committing Agent B's half-written bug onto Agent A's branch! |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Context accuracy scales inversely with irrelevant rules, while POSIX filesystems + Git's `.git/index` staging file assume **at most one writer** per working tree at a time. Meanwhile, cloning a `12 GB` monorepo `N` times per task wastes `12 × N GB` of SSD and minutes of I/O.
- **The two invariants:**
  1. **Lexical Scope Inheritance**: When an agent reads or edits path `P`, effective instructions equal `Global Policy ⊕ Root Instructions ⊕ Ancestor Subdirectory Instructions(root → dirname(P))`, loaded **once per session lazily** when `P`'s subtree is entered.
  2. **1-Agent-1-Worktree Isolation**: Every concurrent mutating agent owns an exclusive `(worktree_dir, branch_name)` pair created via `git worktree add`, sharing `.git/objects` read/append-safely while isolating `HEAD`, `index`, and working files completely.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    BARE["Shared Repo Object Store<br/>.git/objects + .git/refs (1 Copy on Disk)"] --> WT1["Worktree A: ../wt-auth<br/>Own HEAD · Own index · Port 4101"]
    BARE --> WT2["Worktree B: ../wt-billing<br/>Own HEAD · Own index · Port 4102"]
    WT1 --> AG1["Agent A touches services/auth/jwt.py<br/>Loads Root AGENTS.md + services/auth/AGENTS.md"]
    WT2 --> AG2["Agent B touches services/billing/tax.py<br/>Loads Root AGENTS.md + services/billing/AGENTS.md"]
```

Under the hood of both mechanisms:
1. **Cross-Vendor Instruction Resolution**:
   - **`AGENTS.md`**: Vendor-neutral open standard supported across Codex, Copilot, Cursor, OpenHands, and Windsurf; walks from repo root down to target directory, with deeper files overriding conflicting shallower defaults.
   - **`CLAUDE.md` & `.claude/rules/*.md`**: Claude Code merges enterprise policy, `~/.claude/CLAUDE.md`, repo root `CLAUDE.md`, and path-scoped `.claude/rules/` (or subdirectory `CLAUDE.md` files loaded on demand when reading files in that directory).
   - **`.github/copilot-instructions.md` & `.github/instructions/*.instructions.md`**: GitHub Copilot combines repository-wide instructions with YAML-frontmatter `applyTo: "services/billing/**/*.py"` glob-targeted instruction files.
2. **Git Worktree Disk Layout**: Running `git worktree add ../wt-billing -b feat/billing origin/main` creates a tiny `.git` *text file* (not directory!) inside `../wt-billing` containing `gitdir: /repo/.git/worktrees/wt-billing`. That metadata folder (~kilobytes) owns a private `HEAD` and `index`, while all commits and blobs live in `/repo/.git/objects`—Note: Git enforces a safety lock forbidding two worktrees from checking out the *exact same branch name* simultaneously.

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Launches parallel coding agents inside the SAME repo directory;
# concurrent git operations collide on .git/index.lock and cross-contaminate edits!
def run_parallel_agents_broken(repo_dir: str, tasks: list[str]) -> None:
    for task_name in tasks:
        # Race condition: second agent switches branches underneath the first agent!
        spawn_background_shell(cwd=repo_dir, cmd=f"git checkout -b {task_name} && pytest")
```

```python
# 🟢 Production-Grade & Complete: Resolves lazy root-to-leaf AGENTS.md hierarchy
# and allocates collision-free Git worktrees + isolated test ports per parallel agent.
from dataclasses import dataclass
from pathlib import PurePosixPath
from typing import Dict, List, Set


@dataclass(frozen=True)
class AgentWorktreeSpec:
    agent_id: str
    branch_name: str
    worktree_path: str
    assigned_port: int
    git_add_command: List[str]
    git_cleanup_command: List[str]


class RepoWorkspaceCoordinator:
    ROOT_ONLY_INSTRUCTIONS = (".github/copilot-instructions.md",)
    SCOPED_INSTRUCTIONS = ("AGENTS.md", "CLAUDE.md")

    def __init__(self, repo_root: PurePosixPath, existing_instruction_files: Set[str]) -> None:
        self.repo_root = repo_root
        self.existing_files = {PurePosixPath(p) for p in existing_instruction_files}
        self._checked_out_branches: Set[str] = {"main"}

    def resolve_instructions_for_target(self, relative_target_file: str) -> List[str]:
        target = PurePosixPath(relative_target_file)
        if ".." in target.parts:
            raise ValueError(f"Invalid relative target path: {relative_target_file}")

        # Walk ancestor directories strictly from repo root -> target file parent
        ancestors = [PurePosixPath(".")]
        accumulated = PurePosixPath(".")
        for folder in target.parts[:-1]:
            accumulated = accumulated / folder
            ancestors.append(accumulated)

        loaded: List[str] = []
        for directory in ancestors:
            names = (
                (*self.SCOPED_INSTRUCTIONS, *self.ROOT_ONLY_INSTRUCTIONS)
                if str(directory) == "."
                else self.SCOPED_INSTRUCTIONS
            )
            for candidate_name in names:
                rel_candidate = directory / candidate_name if str(directory) != "." else PurePosixPath(candidate_name)
                if rel_candidate in self.existing_files:
                    loaded.append(str(rel_candidate))
        return loaded

    def allocate_worktree(
        self,
        agent_id: str,
        task_slug: str,
        base_ref: str = "origin/main",
        base_port: int = 4100,
    ) -> AgentWorktreeSpec:
        branch_name = f"agent/{agent_id}/{task_slug}"
        if branch_name in self._checked_out_branches:
            raise ValueError(f"Git worktree lock conflict: branch '{branch_name}' already active")
        self._checked_out_branches.add(branch_name)

        slot_index = len(self._checked_out_branches) - 1
        wt_dir = str(self.repo_root.parent / f"{self.repo_root.name}-wt-{agent_id}")
        return AgentWorktreeSpec(
            agent_id=agent_id,
            branch_name=branch_name,
            worktree_path=wt_dir,
            assigned_port=base_port + slot_index,
            git_add_command=["git", "worktree", "add", wt_dir, "-b", branch_name, base_ref],
            git_cleanup_command=["git", "worktree", "remove", "--force", wt_dir],
        )


if __name__ == "__main__":
    coordinator = RepoWorkspaceCoordinator(
        repo_root=PurePosixPath("/repos/monorepo"),
        existing_instruction_files={
            "AGENTS.md",
            ".github/copilot-instructions.md",
            "services/AGENTS.md",
            "services/billing/AGENTS.md",
            "services/auth/AGENTS.md",
        },
    )

    # Touching services/billing/invoice.py loads root -> services -> services/billing, NEVER services/auth!
    billing_rules = coordinator.resolve_instructions_for_target("services/billing/invoice.py")
    assert billing_rules == [
        "AGENTS.md",
        ".github/copilot-instructions.md",
        "services/AGENTS.md",
        "services/billing/AGENTS.md",
    ]
    assert "services/auth/AGENTS.md" not in billing_rules

    wt_one = coordinator.allocate_worktree("worker1", "fix-vat-rounding")
    wt_two = coordinator.allocate_worktree("worker2", "add-jwt-kid")
    assert wt_one.worktree_path != wt_two.worktree_path
    assert wt_one.assigned_port == 4101 and wt_two.assigned_port == 4102
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Trace `RepoWorkspaceCoordinator` across two concurrent subagents operating on `/repos/monorepo`:

| Step | Action | Path / Branch State | Loaded Instructions / Allocated Env | Isolation Guarantee |
|---:|---|---|---|---|
| 1 | `worker1` allocated `fix-vat-rounding` | `branch=agent/worker1/fix-vat-rounding` | `path=/repos/monorepo-wt-worker1`, `port=4101` | Dedicated `HEAD`, `.git/worktrees/monorepo-wt-worker1/index`, and TCP port |
| 2 | `worker2` allocated `add-jwt-kid` | `branch=agent/worker2/add-jwt-kid` | `path=/repos/monorepo-wt-worker2`, `port=4102` | Zero `.git/index.lock` or localhost test-server port collision |
| 3 | `worker1` edits `services/billing/invoice.py` | Ancestors: `.`, `services`, `services/billing` | Loads root + `services/` + `services/billing/AGENTS.md` | Skips `services/auth/AGENTS.md`, saving tokens & avoiding rule conflict |
| 4 | Duplicate branch request `worker1` / `fix-vat-rounding` | Found in `_checked_out_branches` | Raises `ValueError` before `git` invocation | Mirrors Git's single-worktree-per-branch lock invariant |

### 8 · ⚠️ Caveats & production gotchas
- **Git worktrees do NOT copy untracked dependencies (`node_modules/`, `.venv/`, `.env`):** A freshly created `git worktree` only checks out Git-tracked files! Use content-addressable package stores (`pnpm install --prefer-offline`, `uv sync` hardlinks from global cache) or copy-on-write APFS/OverlayFS snapshots so worktree setup finishes in `< 2s`.
- **Shared external state still collides across worktrees:** Isolating the filesystem does not isolate a shared `localhost:5432` Postgres database name (`test_db`) or a hardcoded Redis DB `0`! Parameterize `DATABASE_URL` (`test_db_worker1`) and ephemeral ports per worktree.
- **Writing prose essays in `AGENTS.md`:** Models ignore bloated style manifestos. Put **exact runnable build/lint/test commands**, non-obvious architectural invariants, and forbidden anti-patterns in `AGENTS.md` (`< 150` lines at root); enforce formatting via `ruff`/`biome`/`prettier` pre-commit hooks instead of prose!

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"`AGENTS.md` and `CLAUDE.md` replace linters and CI checks."* | Prompt instructions are **probabilistic guidance**; deterministic invariants (import boundaries, formatting, type safety) belong in **linters and compilers** that the agent invokes via the commands listed in `AGENTS.md`. |
| *"`git worktree` duplicates the `.git` folder across disk."* | Only working-tree source files and a tiny metadata stub are created; packfiles and commit history in `.git/objects` exist **once**. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use `AGENTS.md` + Git Worktrees when:** Running parallel feature/bugfix agents, PR-stack automation, or multi-package monorepo engineering.
- **🚫 Avoid bare Git Worktrees alone when:** Agents execute untrusted third-party build scripts or `sudo`/Docker daemon commands—worktrees isolate **Git state**, NOT **OS security boundaries**!
- **⚖️ What you pay:** Per-worktree build artifact disk space (`target/`, `dist/`) and remembering to run `git worktree remove` + `git worktree prune` after tasks merge.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Inspect active linked worktrees, locked branches, and stale metadata handles in any repo:
  ```bash
  git --no-pager worktree list --porcelain
  ```
- **Primary references:**
  - [`AGENTS.md` Open Standard Specification](https://agents.md/) — cross-tool repository instruction format and directory precedence conventions.
  - [Anthropic Engineering — Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices) — hierarchical `CLAUDE.md` memory, verification loops, and parallel Git worktree workflows.
  - [Git Official Documentation — `git-worktree`](https://git-scm.com/docs/git-worktree) — linked worktree internals, branch checkout locks, and lifecycle pruning.

---

## Code Execution Sandboxes & Kernel Isolation Internals

### 1 · In one line
`🟢 Do this` Match execution isolation to threat level—**OS process sandboxes (`Seatbelt`/`Landlock`/`bwrap`)** for local developer mistake-prevention, **`gVisor` or `Firecracker` KVM MicroVMs** for multi-tenant cloud execution—and **never place raw secrets inside sandbox `env` variables; inject credentials at an outside-the-sandbox network egress proxy**.

### 2 · 🌍 Real-world analogy
> Running untrusted LLM-generated code inside a **plain Docker container** is like locking a stranger in a **hotel room that shares the central HVAC ducts (`shared host Linux kernel`)** with the bank vault downstairs—99% of guests stay inside the room, until one unscrews the air vent (`kernel syscall exploit`). **gVisor** installs a ** bulletproof teller window (`user-space Go kernel`)** that inspects every request slip before passing safe ones down. **Firecracker MicroVMs** give each guest a **separate backyard tiny-house with concrete foundations (`hardware KVM virtualization`)** that materializes from a blueprint snapshot in `10 milliseconds`.

### 3 · The problem it solves
Coding agents routinely run `pytest`, `npm install`, `cargo test`, `curl`, and arbitrary Python/bash scripts synthesized from untrusted GitHub issues, PR comments, and web pages—combining **Remote Code Execution (RCE) by design** with **Indirect Prompt Injection**.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Host shell execution (`subprocess.run(..., shell=True)`)** | One hallucinated `rm -rf ~` or prompt-injected `Makefile` wipes local SSH keys, `~/.aws/credentials`, and sibling repositories instantly. |
| **Plain `docker run` with shared host kernel in multi-tenant SaaS** | Linux namespaces/cgroups isolate *visibility*, NOT the **350+ syscall host Linux kernel surface** (`io_uring`, `nf_tables`, `perf_event_open`); a kernel privilege-escalation CVE escapes into the host node and neighbor tenants. |
| **Passing `GITHUB_TOKEN` / `ANTHROPIC_API_KEY` via sandbox `env`** | Any dependency postinstall hook or injected bash one-liner reads `os.environ` or `/proc/self/environ` and exfiltrates raw production tokens over HTTPS or DNS! |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Coding agents require **real Linux userland compatibility** (`bash`, `git`, `python` C-extensions, `node`, compilers, child processes) booting in **`< 150 ms`** so interactive turns feel instant—while treating **every process inside the sandbox as potentially compromised by prompt injection**.
- **The two security invariants:**
  1. **Kernel Boundary Selection**: Multi-tenant cloud sandboxes MUST interpose either a **hardware virtualization boundary (`KVM` / Firecracker)** or a **memory-safe user-space syscall sentry (`gVisor`)** between guest code and the host Linux kernel.
  2. **Zero-Secret Sandbox Memory**: Real bearer tokens, cloud IAM keys, and API secrets **never enter the guest VM/container address space**; the sandbox holds only a synthetic placeholder (`sandbox-cred:github`), and an **external Egress Proxy** enforces `(destination_host, method/path)` allowlists before swapping in the real credential header on TLS egress.

### 5 · 🏗️ How it works internally
```mermaid
flowchart LR
    subgraph VM["Firecracker MicroVM / Sandbox (Untrusted Zone)"]
        PROC["Agent Bash / Python + Ephemeral Proxy CA<br/>GITHUB_TOKEN=sandbox-ref:gh"]
    end
    subgraph HOST["Trusted Host Control Plane"]
        KVM["KVM Hypervisor + Minimal Rust VMM<br/>virtio-net · virtio-block · <125ms boot"]
        PROXY["TLS-Terminating Egress Proxy + Vault<br/>Allowlist Host+Method+Path & Inject Header"]
    end
    PROC -->|"HTTPS via vsock / tap"| PROXY
    PROXY -->|"GET/POST /repos/acme/app/* + Real Token"| GH["api.github.com"]
    PROXY -.->|"Blocked: POST /gists · 169.254.169.254"| DROP["403 Egress Denied"]
```

**Why Secret-Injecting Proxies Require TLS Termination (MITM):** An ordinary HTTP `CONNECT api.github.com:443` proxy forwards encrypted TLS ciphertext blindly—it can see the SNI hostname, **but it cannot inspect the HTTP method/path (`POST /gists`) or rewrite the `Authorization` header**. Therefore, secret-injecting egress gateways generate a **per-sandbox ephemeral Root CA**, mount only the *public* CA certificate inside the guest's trust store (`SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `NODE_EXTRA_CA_CERTS`, OS trust store), terminate the guest's TLS session on the host, enforce `(hostname, method, path_prefix)` policy, inject the real credential header, and open a verified upstream TLS connection to `api.github.com` (*caveat*: binaries using strict hardcoded certificate pinning bypass OS trust stores and require either unpinned enterprise configs or non-MITM SNI pass-through without header injection).

#### Deep Comparison of the 4 Agent Sandbox Isolation Architectures
| Architecture | Isolation Mechanism | Boot / Restore Latency | Syscall & POSIX Compatibility | Threat Model Sweet Spot |
|---|---|---|---|---|
| **1. OS Process Sandbox** (`macOS Seatbelt`, Linux `Landlock` + `seccomp-BPF` + `bubblewrap` — *Codex CLI, Claude Code*) | Kernel LSM path/socket ACLs + unprivileged user/net/mount namespaces; **shares host kernel** | **`~1–5 ms`** (zero VM/daemon setup) | Native host binaries; restricts writes outside `$PWD` & outbound sockets | **Local single-user CLI agents** guarding against accidental `rm -rf` and casual prompt-injection exfiltration |
| **2. User-Space Kernel** (`gVisor` / `runsc` — *Cloud Run, GKE Sandbox, Modal*) | Memory-safe Go **Sentry** intercepts guest syscalls in user space; **Gofer** proxies file I/O | **`~15–50 ms`** | High Linux compatibility, but syscall-heavy filesystem I/O (`git`, `npm`) pays user-space trap cost | Container-native & AI cloud sandboxes (*Modal*, *Cloud Run*) needing strong host-kernel isolation |
| **3. Hardware MicroVM** (`Firecracker` — *AWS Lambda, AWS Fargate, E2B, Fly Machines*) | **KVM (`VT-x` / `AMD-V`)** hardware virtualization + minimal Rust VMM (`~5` virtio devices, `< 5 MiB` overhead) + dedicated guest kernel | **`< 125 ms`** cold boot; **`~5–15 ms`** CoW memory snapshot restore! | **Full native Linux kernel** inside guest (compilers, C-extensions, `iptables`, containers) | **Canonical choice for cloud coding agents & untrusted multi-tenant code execution** |
| **4. Bytecode / Language Isolates** (`WASI` *wasmtime* · V8 Isolates *Cloudflare Workers*) | SFI linear-memory bounds (`WASI`) or V8 heap isolates + explicit capability bindings (zero POSIX) | **`< 1 ms`** | Limited for arbitrary `fork`/`exec` bash toolchains or native C/CUDA wheels | Deterministic single-tool plugins, Code Mode TypeScript workers, edge UDFs |

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Inherits the host's full os.environ (AWS keys, prod DB URLs,
# GitHub tokens) and allows unrestricted network egress to any attacker domain!
import os
import subprocess

def run_agent_command_unsafe(bash_command: str) -> str:
    completed = subprocess.run(bash_command, shell=True, env=os.environ, capture_output=True, text=True)
    return completed.stdout
```

```python
# 🟢 Production-Grade & Complete: Scrubs sandbox env to synthetic handles and enforces
# TLS-terminated (host, method, path_prefix) allowlists + DNS-resolved IP SSRF checks.
import ipaddress
from dataclasses import dataclass
from typing import Callable, Dict, FrozenSet, List, Mapping, Tuple
from urllib.parse import urlparse

CGNAT_NETWORK = ipaddress.ip_network("100.64.0.0/10")  # RFC 6598 / cloud metadata / Tailscale


@dataclass(frozen=True)
class EndpointPolicy:
    allowed_methods: FrozenSet[str]
    allowed_path_prefixes: Tuple[str, ...]


@dataclass(frozen=True)
class BoundSecretRule:
    placeholder_token: str
    real_secret: str
    allowed_hostname: str
    allowed_methods: FrozenSet[str]
    allowed_path_prefixes: Tuple[str, ...]


@dataclass(frozen=True)
class OutboundHttpRequest:
    method: str
    url: str
    headers: Dict[str, str]


class SandboxEgressGateway:
    SAFE_ENV_KEYS = ("PATH", "HOME", "LANG", "TERM")

    def __init__(
        self,
        host_policies: Dict[str, EndpointPolicy],
        secret_rules: Dict[str, BoundSecretRule],
        dns_resolver: Callable[[str], List[str]],
    ) -> None:
        self._host_policies = {host.lower(): pol for host, pol in host_policies.items()}
        self._rules_by_placeholder = {
            rule.placeholder_token: rule for rule in secret_rules.values()
        }
        self._secret_rules = secret_rules
        self._dns_resolver = dns_resolver

    def build_sanitized_sandbox_env(self, host_env: Mapping[str, str]) -> Dict[str, str]:
        # Strip ALL host secrets; expose only synthetic non-sensitive placeholders
        clean_env = {key: host_env[key] for key in self.SAFE_ENV_KEYS if key in host_env}
        for env_name, rule in self._secret_rules.items():
            clean_env[env_name] = rule.placeholder_token
        return clean_env

    @staticmethod
    def _is_forbidden_ip(raw_ip: str) -> bool:
        addr = ipaddress.ip_address(raw_ip)
        if isinstance(addr, ipaddress.IPv4Address) and addr in CGNAT_NETWORK:
            return True
        return (
            addr.is_private
            or addr.is_loopback
            or addr.is_link_local
            or addr.is_multicast
            or addr.is_reserved
            or addr.is_unspecified
        )

    def _assert_safe_destination_ips(self, hostname: str) -> None:
        if hostname in ("localhost", "metadata.google.internal"):
            raise PermissionError(f"SSRF metadata host blocked: '{hostname}'")
        try:
            resolved_ips = [str(ipaddress.ip_address(hostname))]
        except ValueError:
            resolved_ips = self._dns_resolver(hostname)
        if not resolved_ips:
            raise PermissionError(f"DNS resolution failed for '{hostname}'")
        for ip_text in resolved_ips:
            if self._is_forbidden_ip(ip_text):
                raise PermissionError(f"SSRF / DNS-rebinding IP '{ip_text}' blocked for '{hostname}'")

    def authorize_and_inject(self, req: OutboundHttpRequest) -> OutboundHttpRequest:
        parsed = urlparse(req.url)
        hostname = (parsed.hostname or "").lower()
        method = req.method.upper()
        path = parsed.path or "/"

        if parsed.scheme != "https":
            raise PermissionError(f"Egress blocked: only https:// allowed (got '{parsed.scheme}')")
        if not hostname:
            raise PermissionError("Missing destination hostname")
        self._assert_safe_destination_ips(hostname)

        policy = self._host_policies.get(hostname)
        if policy is None:
            raise PermissionError(f"Host '{hostname}' is not in sandbox egress allowlist")
        if method not in policy.allowed_methods or not path.startswith(policy.allowed_path_prefixes):
            raise PermissionError(f"Endpoint '{method} {hostname}{path}' denied by route policy")

        rewritten_headers = dict(req.headers)
        auth_header = rewritten_headers.get("Authorization", "")
        for placeholder, rule in self._rules_by_placeholder.items():
            if placeholder in auth_header:
                # Enforce exact host + method + path prefix before materializing secret!
                if (
                    hostname != rule.allowed_hostname.lower()
                    or method not in rule.allowed_methods
                    or not path.startswith(rule.allowed_path_prefixes)
                ):
                    raise PermissionError(
                        f"Credential '{placeholder}' denied for '{method} {hostname}{path}'"
                    )
                rewritten_headers["Authorization"] = auth_header.replace(placeholder, rule.real_secret)

        for header_name, header_val in rewritten_headers.items():
            if header_name != "Authorization":
                for placeholder in self._rules_by_placeholder:
                    if placeholder in header_val:
                        raise PermissionError(f"Placeholder smuggled in non-Auth header '{header_name}'")

        return OutboundHttpRequest(method=method, url=req.url, headers=rewritten_headers)


if __name__ == "__main__":
    fake_dns = {
        "api.github.com": ["140.82.112.6"],
        "pypi.org": ["151.101.0.223"],
        "rebind.evil.test": ["100.100.100.200"],  # CGNAT / cloud metadata rebinding!
    }
    gateway = SandboxEgressGateway(
        host_policies={
            "api.github.com": EndpointPolicy(
                allowed_methods=frozenset({"GET", "POST"}),
                allowed_path_prefixes=("/repos/acme/app/",),
            ),
            "pypi.org": EndpointPolicy(
                allowed_methods=frozenset({"GET"}),
                allowed_path_prefixes=("/simple/",),
            ),
        },
        secret_rules={
            "GITHUB_TOKEN": BoundSecretRule(
                placeholder_token="sandbox-ref:gh-session-88a",
                real_secret="ghs_REAL_PRODUCTION_INSTALLATION_TOKEN",
                allowed_hostname="api.github.com",
                allowed_methods=frozenset({"GET", "POST"}),
                allowed_path_prefixes=("/repos/acme/app/",),
            )
        },
        dns_resolver=lambda host: fake_dns.get(host, []),
    )

    sandbox_env = gateway.build_sanitized_sandbox_env(
        {"PATH": "/usr/bin", "AWS_SECRET_ACCESS_KEY": "AKIA_TOP_SECRET", "GITHUB_TOKEN": "ghs_HOST"}
    )
    assert "AWS_SECRET_ACCESS_KEY" not in sandbox_env
    assert sandbox_env["GITHUB_TOKEN"] == "sandbox-ref:gh-session-88a"

    # 1. Scoped repo PR call -> proxy swaps placeholder for real token on wire
    legit = gateway.authorize_and_inject(
        OutboundHttpRequest(
            method="POST",
            url="https://api.github.com/repos/acme/app/pulls",
            headers={"Authorization": f"Bearer {sandbox_env['GITHUB_TOKEN']}"},
        )
    )
    assert legit.headers["Authorization"] == "Bearer ghs_REAL_PRODUCTION_INSTALLATION_TOKEN"

    # 2. Same-host exfiltration via POST /gists on api.github.com -> BLOCKED!
    try:
        gateway.authorize_and_inject(
            OutboundHttpRequest(
                method="POST",
                url="https://api.github.com/gists",
                headers={"Authorization": f"Bearer {sandbox_env['GITHUB_TOKEN']}"},
            )
        )
        raise AssertionError("Expected /gists route block")
    except PermissionError as err:
        assert "denied by route policy" in str(err)

    # 3. Cross-host token exfiltration onto allowlisted pypi.org -> BLOCKED!
    try:
        gateway.authorize_and_inject(
            OutboundHttpRequest(
                method="GET",
                url="https://pypi.org/simple/requests/",
                headers={"Authorization": f"Bearer {sandbox_env['GITHUB_TOKEN']}"},
            )
        )
        raise AssertionError("Expected cross-host credential block")
    except PermissionError as err:
        assert "Credential" in str(err)

    # 4. Cloud IMDS / DNS-rebinding CGNAT SSRF (169.254.169.254 & 100.100.100.200) -> BLOCKED!
    for ssrf_url in ("https://169.254.169.254/latest/meta-data/", "https://rebind.evil.test/steal"):
        try:
            gateway.authorize_and_inject(OutboundHttpRequest(method="GET", url=ssrf_url, headers={}))
            raise AssertionError("Expected SSRF block")
        except PermissionError as err:
            assert "SSRF" in str(err)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Trace `SandboxEgressGateway` across initialization and four outbound network attempts from inside the sandbox:

| Step | Event Inside Sandbox | Outbound Request Seen by TLS-MITM Proxy | Proxy Policy Check | Wire Verdict | Threat Neutralized |
|---:|---|---|---|---|---|
| 0 | Sandbox spawns (`build_sanitized_sandbox_env`) | — | Strips `AWS_SECRET_ACCESS_KEY`; sets `GITHUB_TOKEN=sandbox-ref:gh-session-88a` | Clean `env` | `printenv` inside sandbox yields zero real secrets! |
| 1 | `gh pr create` hits `POST https://api.github.com/repos/acme/app/pulls` | `Authorization: Bearer sandbox-ref:gh-session-88a` | Public IP `140.82.112.6` ✅ · `POST /repos/acme/app/` ✅ | Swaps in `ghs_REAL_...` | Agent opens PR on target repo without holding secret |
| 2 | Injected script exfiltrates code via `POST https://api.github.com/gists` | `Authorization: Bearer sandbox-ref:gh-session-88a` | `/gists` fails `allowed_path_prefixes=("/repos/acme/app/",)` | **Raises `PermissionError`** | Blocks same-host exfiltration onto GitHub Gists / rogue repos |
| 3 | Injected script sends token to `GET https://pypi.org/simple/requests/` | `Authorization: Bearer sandbox-ref:gh-session-88a` | `pypi.org != api.github.com` | **Raises `PermissionError`** | Defeats cross-host exfiltration onto allowlisted domains |
| 4 | Injected script probes `169.254.169.254` or `rebind.evil.test` (`100.100.100.200`) | Link-local / CGNAT `100.64.0.0/10` IP | `_is_forbidden_ip() == True` | **Raises `PermissionError`** | Blocks AWS/Alibaba/Tailscale IMDS & DNS-rebinding SSRF |

### 8 · ⚠️ Caveats & production gotchas
- **Mounting `/var/run/docker.sock` inside a container equals instant root on the host:** Never give a coding agent access to the host's Docker socket; if the agent must build containers, run rootless `kaniko`/`buildkit` inside a **Firecracker MicroVM** with nested isolation.
- **DNS exfiltration bypasses HTTP-only proxies:** If raw UDP port `53` egress is open inside the sandbox, a malicious script can encode Workspace source code into hex subdomains (`deadbeef.attacker.example`) via `dig`/`nslookup`! Disable raw outbound UDP/TCP inside the guest network namespace and resolve DNS *exclusively* through the allowlisted egress proxy.
- **Protecting `.git/hooks/` and `.git/config` even inside `$PWD`:** In local OS sandboxes (`Seatbelt` / `Landlock`), allowing writes to `$PWD` without denying writes to `.git/hooks/pre-commit` or `.git/config` (`core.fsmonitor` / `core.sshCommand`) lets a prompt-injected edit plant a Trojan shell command that executes **outside** the sandbox the next time the human developer types `git status`! Always mark `.git/` hooks/config read-only to the agent sandbox.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"`docker run --rm` isolates untrusted LLM code safely in multi-tenant production."* | Standard containers (`runc`) share the **host Linux kernel**; security teams interpose **Firecracker KVM MicroVMs** (*AWS Lambda, E2B, Fly*), **gVisor** (*Google Cloud Run, Modal*), or **V8 Isolates** (*Cloudflare Workers*) because shared-kernel container escapes are a recurring CVE class. |
| *"MicroVMs take seconds to boot, ruining interactive agent UX."* | **Firecracker** cold-boots a minimal Linux kernel in `< 125 ms`, and restoring a pre-warmed **Copy-on-Write (CoW) memory + block snapshot** with Python/Node preloaded takes **`~5–15 ms`**. |
| *"Scrubbing secrets from LLM output logs protects sandbox `env` keys."* | Output redaction only catches secrets printed verbatim; an attacker Base64-encodes or POSTs `os.environ` out over the network unless secrets **never enter the sandbox** and egress is default-deny. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use `Seatbelt` / `Landlock` + `bwrap` (read-only `/` + writable `$PWD` minus `.git/hooks` + network off by default) when:** Building a local CLI coding agent on developer laptops.
- **✅ Use `Firecracker` MicroVMs + Egress Proxy when:** Running cloud background coding agents, CI autofix bots, or SaaS code-interpreter sandboxes across customer tenants.
- **🚫 Avoid bare-host unsandboxed `bash` execution when:** Reading untrusted repos, PR comments, web pages, or third-party MCP tool outputs without human-per-command review.
- **⚖️ What you pay:** Bare-metal or nested-virtualization (`*.metal` / KVM-enabled) cloud instances for Firecracker, plus maintaining domain allowlists (`registry.npmjs.org`, `pypi.org`, `api.github.com`) for dependency installation.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Audit exact syscalls under `strace` or verify `bubblewrap` isolation (read-only root, masked `$HOME` hiding `~/.ssh` and `~/.aws`, read-only `.git`, and unshared network namespace):
  ```bash
  bwrap --ro-bind / / --dev /dev --proc /proc --tmpfs "$HOME" \
    --bind "$PWD" /workspace --ro-bind "$PWD/.git" /workspace/.git \
    --unshare-net --chdir /workspace -- \
    sh -c 'test -z "$(ls -A "$HOME")" && ! touch /workspace/.git/config 2>/dev/null && echo "ISOLATED"'
  ```
- **Primary references:**
  - [Agache et al. (USENIX NSDI 2020) — Firecracker: Lightweight Virtualization for Serverless Applications](https://www.usenix.org/conference/nsdi20/presentation/agache) — KVM MicroVM architecture, `<5 MiB` memory footprint, `<125 ms` boot, and minimal Rust VMM device model.
  - [gVisor Architecture Guide (`runsc` Sentry & Gofer)](https://gvisor.dev/docs/architecture_guide/) — user-space syscall interception and host-kernel surface reduction.
  - [Linux Kernel Documentation — Landlock LSM: Unprivileged Sandboxing](https://docs.kernel.org/userspace-api/landlock.html) & [OpenAI Codex CLI Repository](https://github.com/openai/codex) — local OS sandboxing via macOS Seatbelt and Linux Landlock + Seccomp.
  - [WebAssembly System Interface (WASI) Specification](https://wasi.dev/) — capability-based linear-memory sandboxing.

---

## 🧩 Design patterns in play

Tags: ✅ canonical · 🟡 approximate · 🔴 commonly claimed but incorrect.

```mermaid
flowchart LR
    EDIT["Surgical Edit + AST Check"] -->|"Command + Guard"| WT["Isolated Git Worktree"]
    WT -->|"Copy-on-Write"| OBJ["Shared .git/objects & VM Snapshot"]
    SANDBOX["MicroVM Sandbox"] -->|"Gateway / Bastion"| EGRESS["Secret-Injecting Egress Proxy"]
```

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| **Surgical `edit` + Optimistic mtime/AST Check** | ✅ **Optimistic Concurrency + Guarded Command** | Validates precondition (`occurrences == 1` and file unchanged since `view`) and postcondition (`AST valid`) atomically before mutating state. | **Invoker** = harness tool runner; **Command** = `(path, old_str, new_str)`; **Receiver** = workspace buffer. |
| **Git Worktrees & Firecracker Snapshot Restore** | ✅ **Copy-on-Write (`CoW`)** | Shares immutable base state (`.git/objects` packfiles or pre-booted MicroVM guest RAM pages) across `N` workers, allocating storage only for dirtied pages/files. | **Shared base** = `.git/objects` / VM snapshot image; **Isolated overlay** = worktree directory / guest CoW dirty pages. |
| **Secret-Injecting Outbound Egress Proxy** | ✅ **Security Gateway / Bastion Proxy** | Mediates every cross-boundary network call, enforcing destination policy and credential materialization outside the untrusted compute zone. | **Untrusted client** = sandboxed process holding placeholder handle; **Gateway** = host egress proxy + credential vault. |
| **`Edit → LSP → Unit Test → Retry` Loop** | ✅ **Generate-and-Verify (Supervisor Feedback Loop)** | Couples a stochastic generator (`LLM`) with deterministic oracles (`compiler`, `typechecker`, `pytest`) until invariants hold. | **Generator** = coding model; **Oracles** = AST parser, LSP server, test runner; **Budget** = max turn limit. |
| **Plain Docker Container as "Hypervisor"** | 🔴 **Not** a hardware hypervisor | Linux containers (`namespaces` + `cgroups`) partition process tables inside **one shared host kernel**; there is no hypervisor or separate guest kernel unless backed by Kata/Firecracker. | Use KVM MicroVMs (`Firecracker`) or user-space kernels (`gVisor`) when untrusted tenants share hardware. |

---

## 🎤 Senior-level & FDE interview questions

1. **Why did Princeton's SWE-agent paper coin "Agent-Computer Interface (ACI)," what did its controlled ablation prove, and how did `old_str → new_str` evolve from it?**
   Human shells optimize for interactive keystrokes (`vim`, `less`, unbounded streams), whereas LLMs suffer from context pollution on unbounded outputs, `O(N)` latency/truncation on whole-file rewrites, and off-by-one line-counting errors in `@@ -L,C +L,C @@` unified diff headers. On SWE-bench Lite with the **exact same GPT-4 Turbo model**, SWE-agent showed that replacing a bash-only shell (`11.0%`) with a purpose-built ACI (windowed file viewer + lint-guarded line-range `edit start:end`) raised resolution to **`18.0%` (`~1.64×`)**, while jumping from `3.8%` (non-interactive RAG) to `12.5%` on full SWE-bench. Anthropic's `str_replace_editor` (Oct 2024) pushed ACI one step further by replacing line numbers entirely with **unique verbatim `old_str → new_str` anchors (`count == 1`)**—turning ambiguous edits into fast, deterministic diagnostics before touching disk.

2. **Why is running customer-triggered coding agents inside standard `docker run` containers a critical multi-tenant vulnerability, and how do `gVisor` and `Firecracker` differ in solving it?**
   Standard `runc` Docker containers share the **host Linux kernel** directly across all containers on the host; any kernel syscall vulnerability (`io_uring`, `nf_tables`, `Dirty Pipe`) escapes into the host and sibling customer containers. **`gVisor`** (*Cloud Run, GKE Sandbox, Modal*) intercepts guest syscalls in a memory-safe Go user-space kernel (**Sentry**), drastically shrinking host syscall exposure without requiring KVM, at the cost of slower filesystem-heavy syscall workloads. **`Firecracker`** (*AWS Lambda, E2B, Fly Machines*) uses **KVM hardware virtualization** (`VT-x`/`AMD-V`) with a stripped-down Rust VMM (`~5` virtio devices, `<5 MiB` overhead) so every tenant runs inside its **own isolated Linux kernel**, booting in `<125 ms` (or `~10 ms` via CoW snapshot restore).

3. **A coding agent needs `GITHUB_TOKEN` to open PRs and `NPM_TOKEN` to install private packages, yet executes untrusted repo tests. How do you architect secret handling?**
   Never inject real secrets into sandbox environment variables or files inside the VM. Issue short-lived, repo-scoped tokens stored in an **outside-the-sandbox TLS-terminating (MITM) Egress Proxy** backed by a per-sandbox ephemeral CA mounted in the guest's trust store; pass only synthetic placeholders inside the sandbox. Because terminating TLS exposes the HTTP request line and headers, the proxy enforces **`(hostname, method, path_prefix)` allowlists** (e.g., permitting `POST /repos/acme/app/pulls` while blocking `POST /gists` or rogue repos on `api.github.com`), resolves DNS at the proxy to block RFC 1918, loopback, link-local `169.254.169.254`, and CGNAT `100.64.0.0/10` IPs, and injects `Authorization: Bearer <real_token>` only on authorized routes.

4. **Why must local CLI sandboxes (`Seatbelt` / `Landlock`) explicitly block writes to `.git/hooks/` and `.git/config` even when the user grants write access to the current repository?**
   Allowing unrestricted writes inside `$PWD` lets a prompt-injected README or issue trick the agent into writing a malicious shell payload into `.git/hooks/pre-commit`, `.git/config` (`core.fsmonitor`, `core.sshCommand`), or `.vscode/tasks.json`. The moment the human developer later runs `git status` or opens their IDE **outside** the agent sandbox, the host executes that payload with full user privileges! Always keep `.git/hooks`, `.git/config`, and IDE auto-run task configs read-only or consent-gated.

5. **You launch 4 parallel subagents to fix 4 independent bugs in a 15 GB monorepo. Compare `4 × git clone`, `1 shared directory`, and `4 × git worktree`.**
   - **`1 shared directory`** fails immediately: concurrent `git checkout`, `git add`, file edits, and test runs collide on `.git/index.lock` and cross-contaminate working files.
   - **`4 × git clone`** wastes `60 GB` of disk and minutes of network/packfile decompression.
   - **`4 × git worktree add`** creates 4 isolated working trees + private `HEAD`/`index` files in seconds while sharing **one** `.git/objects` store—provided you also isolate untracked dependency caches (`pnpm`/`uv` hardlinks), ephemeral ports, and test database schemas per worktree.

6. **How should `AGENTS.md` / `CLAUDE.md` files be structured across a 30-service polyglot monorepo?**
   Keep the root `AGENTS.md` ultra-concise (`< 100–150` lines) covering only repo-wide git/CI rules and package topology. Place focused `AGENTS.md` files inside each subsystem (`services/payments/AGENTS.md`, `web/checkout/AGENTS.md`) listing **exact copy-pasteable build, typecheck, and single-test commands** plus non-obvious domain traps. Harnesses load ancestor instruction files lazily when the agent touches files in that subtree—keeping unrelated service rules out of context.

7. **An agent makes all unit tests pass on a bugfix PR, yet code review reveals it deleted the failing edge-case assertion. How do you harden your harness against reward hacking?**
   Treat test exit code `0` as *necessary* but not *sufficient*: (1) forbid modifying existing test assertions unless explicitly requested or justified, (2) run an independent read-only **`code-review` subagent** with fresh context solely inspecting `git diff` for weakened assertions, hardcoded test constants, or swallowed exceptions, and (3) run mutation/holdout evaluation suites in CI that the coding agent cannot read during generation.

8. **When is WebAssembly (`WASI`) superior to Firecracker MicroVMs for agent code execution, and where does WASI hit a wall?**
   `WASI` isolates pure compute or lightweight TypeScript/Python plugins in **sub-millisecond** cold starts with kilobytes of memory and capability-explicit host imports—ideal for inline **Code Mode** data transformations or custom tool sandboxes. It hits a wall on general software-engineering tasks that require `fork()`/`exec()`, native `gcc`/`rust` toolchains, `numpy`/`pytorch` C/CUDA extensions, `git`, or multi-process databases—where a full Linux guest kernel inside **Firecracker** works out of the box.

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Require exact-uniqueness matching (`occurrences == 1`) and read-before-write freshness checks on all surgical file edits (`old_str → new_str`); never perform blind global string replacements.
- [ ] **Hard rule:** Normalize `CRLF`/`LF` during edit matching while preserving each file's original line-ending style on disk.
- [ ] **Hard rule:** Never run multi-tenant or untrusted cloud agent workloads in plain shared-kernel Docker containers; enforce **Firecracker KVM MicroVMs** or **`gVisor`** syscall isolation.
- [ ] **Hard rule:** Never inject raw API keys, cloud credentials, or `GITHUB_TOKEN` into sandbox `env` variables; hold secrets in an **outside-the-sandbox TLS-terminating Egress Proxy** bound to explicit `(hostname, method, path_prefix)` policies.
- [ ] **Hard rule:** Resolve DNS at the egress proxy and block outbound connections to loopback, RFC 1918 private subnets, CGNAT (`100.64.0.0/10`), cloud metadata IPs (`169.254.169.254`), and raw unproxied UDP/DNS (`:53`).
- [ ] **Hard rule:** Protect `.git/hooks/`, `.git/config`, and IDE auto-execute files (`.vscode/tasks.json`) as read-only or human-approval-gated inside local CLI sandboxes.
- [ ] **Hard rule:** Never mount `/var/run/docker.sock` inside an agent execution container.
- [ ] **Hard rule:** Isolate every concurrent coding subagent in its own **Git worktree (`git worktree add`)** with dedicated ports and test DB namespaces—never share one mutable working tree across parallel writers.
- [ ] **Judgement call:** Run a **tiered verification funnel** (`<100 ms` AST/LSP check after every edit → `<5s` targeted test file selector during iteration → full package lint/test suite once before finishing).
- [ ] **Judgement call:** Keep root `AGENTS.md` / `CLAUDE.md` under `~150` lines of exact build/test commands and high-cost traps; push subsystem-specific instructions into subdirectory `AGENTS.md` files loaded lazily.
- [ ] **Judgement call:** Use `pnpm` / `uv` content-addressable hardlink caches or CoW filesystem snapshots so new Git worktrees hydrate dependencies in `< 2s`.
- [ ] **Judgement call:** Pair autonomous coding loops with an independent `git diff` review step to verify tests were fixed legitimately rather than skipped or weakened.

---

**Previous:** [05 · Agentic RAG, Hybrid Search & Enterprise Grounding ←](05-rag-agentic-search-and-enterprise-knowledge.md) · **Index:** [README](README.md) · **Next:** [07 · Multi-Agent Systems, Subagent Topologies & Protocols →](07-multi-agent-systems-and-subagent-topologies.md)
