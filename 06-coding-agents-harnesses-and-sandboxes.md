# 06 · Coding Agents, CLI Harnesses & Execution Sandboxes

The invoice agent found out *why* INV-9042 failed: the currency lookup timed out, on *attempt 1 of 1*. Re-queueing helped once. The real fault is a function that promises three attempts and makes one. In this chapter the agent fixes it.

An agent that changes code needs two things the earlier ones did not. It needs tools for editing that make mistakes visible at once, because one wrong character can break a program. And it needs walls, because running a project's tests means running whatever that project contains.

**In this chapter:**
[An agent that fixes a bug](#-beginner-mental-model--60-second-intuition) ·
[Inside a coding harness](#anatomy-of-a-production-coding-agent-harness) ·
[Project rules and parallel work](#repository-instruction-hierarchy--git-worktrees) ·
[Sandboxes and secrets](#code-execution-sandboxes--kernel-isolation-internals) ·
[Definitions](#precise-definitions) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

**Previous:** [05 · Agentic RAG, Hybrid Search & Enterprise Grounding ←](05-rag-agentic-search-and-enterprise-knowledge.md) · **Index:** [README](README.md) · **Next:** [07 · Multi-Agent Systems, Subagent Topologies & Protocols →](07-multi-agent-systems-and-subagent-topologies.md)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

You already know how you fix a bug: run the failing test, read the code, make a small change, run the test again. A coding agent does the same, with the loop from chapter 00 and three or four tools. What makes it work well is that the *test* decides when the job is finished, and not the model.

A coding harness is therefore mostly good tools plus honest feedback. A sandbox limits the damage when something goes wrong, by accident or because somebody planted an instruction in the code.

### Compass: How to read this chapter if you're new

Run stage 6. Then read the first main section for how real harnesses do the same thing at scale, and the third before you let an agent run commands on a computer you care about. The middle section matters once several agents, or an agent and you, work on one project.

### Stage 6 of the invoice agent: fix the cause

This program creates a small project in a folder called `demo_repo`, with the faulty function and a test that fails. Then it gives the agent three tools: run the tests, view a file, and replace a piece of text. As before, a script stands in for the model, but the tools and the tests are real. One of the scripted steps is a careless edit, so you can see what the tool does with it. Save it as `stage6_coding_agent.py`:

```python
"""Stage 6: the agent fixes the code that made the invoice fail, and a test decides when it is done."""
import json
import subprocess
import sys
from pathlib import Path

from invoice_agent import id_schema, run_agent

REPO = Path("demo_repo")
FX = '''def fetch_rate(call, attempts=3):
    for attempt in range(attempts):
        try:
            return call()
        except TimeoutError:
            return None
    raise TimeoutError("rate service did not answer")
'''
TEST = '''import unittest
from fx import fetch_rate


class FetchRateTest(unittest.TestCase):
    def test_retries_after_a_timeout(self):
        replies = iter([TimeoutError(), 1.10])

        def call():
            reply = next(replies)
            if isinstance(reply, Exception):
                raise reply
            return reply

        self.assertEqual(fetch_rate(call), 1.10)


if __name__ == "__main__":
    unittest.main()
'''
viewed = {}


def inside(name):
    path = (REPO / name).resolve()
    if not path.is_relative_to(REPO.resolve()):
        raise PermissionError(f"{name} is outside the project")
    return path


def test_process():
    return subprocess.run([sys.executable, "-B", "test_fx.py"], cwd=REPO, capture_output=True,
                          text=True, timeout=20)


def run_tests(args):
    done = test_process()
    return f"exit code {done.returncode}\n" + "\n".join(done.stderr.splitlines()[-6:])


def view_file(args):
    text = inside(args["path"]).read_text(encoding="utf-8")
    viewed[args["path"]] = text
    return "\n".join(f"{n}| {line}" for n, line in enumerate(text.splitlines(), 1))


def edit_file(args):
    path = inside(args["path"])
    if path.name.startswith("test_"):
        raise PermissionError("tests are read-only for this task")
    text = path.read_text(encoding="utf-8")
    if viewed.get(args["path"]) != text:
        raise RuntimeError("view the file first; it is unread or has changed")
    count = text.count(args["old"])
    if count != 1:
        raise ValueError(f"old text found {count} times; it must match exactly once")
    updated = text.replace(args["old"], args["new"])
    compile(updated, args["path"], "exec")          # refuse an edit that breaks the syntax
    path.write_text(updated, encoding="utf-8")
    viewed[args["path"]] = updated
    return "edited " + args["path"]


def fields(*names):
    return {"type": "object", "properties": {n: {"type": "string"} for n in names}, "required": list(names)}


TOOLS = {
    "run_tests": {"description": "Run the project's tests.", "input_schema": fields(),
                  "changes_data": False, "run": run_tests},
    "view_file": {"description": "Show a file with line numbers.", "input_schema": id_schema("path"),
                  "changes_data": False, "run": view_file},
    "edit_file": {"description": "Replace old text, which must occur exactly once, with new text.",
                  "input_schema": fields("path", "old", "new"), "changes_data": True, "run": edit_file},
}

SCRIPT = [
    ("run_tests", {}),
    ("view_file", {"path": "fx.py"}),
    ("edit_file", {"path": "fx.py", "old": "return", "new": "continue"}),
    ("edit_file", {"path": "fx.py", "old": "            return None", "new": "            continue"}),
    ("run_tests", {}),
]


def scripted_model(messages, tools):
    step = (len(messages) - 1) // 2
    if step == len(SCRIPT):
        return {"stop_reason": "end_turn", "cost_usd": 0.01, "content": [{"type": "text", "text":
                "fetch_rate gave up after the first timeout. It now retries, and the test passes."}]}
    name, arguments = SCRIPT[step]
    return {"stop_reason": "tool_use", "cost_usd": 0.01, "content": [
        {"type": "tool_use", "id": f"call_{step}", "name": name, "input": arguments}]}


if __name__ == "__main__":
    if REPO.exists():
        raise SystemExit(f"Delete the folder {REPO} from the last run first.")
    REPO.mkdir()
    (REPO / "fx.py").write_text(FX, encoding="utf-8")
    (REPO / "test_fx.py").write_text(TEST, encoding="utf-8")
    answer, messages = run_agent("The test in demo_repo fails. Fix the code, not the test.",
                                 scripted_model, TOOLS, approve=lambda name, args: True)
    for message in messages[1:]:
        for block in message["content"]:
            if block["type"] == "tool_use":
                print("CALL  ", block["name"], json.dumps(block["input"]))
            elif block["type"] == "tool_result":
                print("RESULT", block["content"].replace("\n", "\n       "))
    if test_process().returncode != 0:              # the program decides, not the model
        raise SystemExit("REJECTED: the model stopped, but the tests still fail")
    print("ANSWER", answer)
```

```text
CALL   run_tests {}
RESULT exit code 1
       AssertionError: None != 1.1
       
       ----------------------------------------------------------------------
       Ran 1 test in 0.001s
       
       FAILED (failures=1)
CALL   view_file {"path": "fx.py"}
RESULT 1| def fetch_rate(call, attempts=3):
       2|     for attempt in range(attempts):
       3|         try:
       4|             return call()
       5|         except TimeoutError:
       6|             return None
       7|     raise TimeoutError("rate service did not answer")
CALL   edit_file {"path": "fx.py", "old": "return", "new": "continue"}
RESULT ERROR: ValueError: old text found 2 times; it must match exactly once
CALL   edit_file {"path": "fx.py", "old": "            return None", "new": "            continue"}
RESULT edited fx.py
CALL   run_tests {}
RESULT exit code 0
       .
       ----------------------------------------------------------------------
       Ran 1 test in 0.000s
       
       OK
ANSWER fetch_rate gave up after the first timeout. It now retries, and the test passes.
```

The bug is on line 6. After the first timeout the function returns `None`, so the loop never reaches a second attempt.

Look at the careless edit. The word `return` occurs twice. A simple "replace all" would have changed line 4 as well and broken the function. The tool refused and explained why, and the next try was precise.

The tools contain a few more protections. The file must have been viewed, and be unchanged since. A result that is not valid Python is refused. Files that start with `test_` cannot be edited, because the easiest way to make a test pass is to weaken it. And after the agent says it is done, the program runs the tests once more itself, and prints the answer only if they pass. Remove the fourth step from `SCRIPT` to see a false claim rejected.

One protection is missing: `run_tests` runs on your own computer, with all your permissions. That is acceptable here, because the program wrote every file itself. It refuses to start if `demo_repo` already exists, so delete that folder before running it again. For a project from somewhere else, you need the last part of this chapter.

---

## Anatomy of a Production Coding Agent Harness

### 1 · In one line

`✅ Canonical` Give the model small, bounded views of the code, edits that must match exactly one place, and quick, objective feedback after each change.

### 2 · 🌍 Real-world analogy

To change one clause in a 40-page contract, you do not retype the contract. You also do not say "change the 3,410th word". You quote the clause and write the new one next to it.

### 3 · The problem it solves

You might expect a capable model to do well with just a shell. In 2024 the authors of **SWE-agent** tested that. They used SWE-bench, a collection of real GitHub issues with tests that show whether a fix works. With the *same* model (GPT-4 Turbo), on the smaller SWE-bench Lite set:

- with only a shell: 11.0% of issues solved
- with purpose-built viewing, searching and editing tools: **18.0%**

On the full set their agent solved 12.5%, against 3.8% for the best earlier system, which searched for code and did not interact with it. They called the design of such tools the **agent-computer interface (ACI)**.

The percentages are historical. Later models score far higher, and public scores have become hard to interpret: OpenAI stopped reporting the *SWE-bench Verified* subset because flawed tests and leaked solutions distort it. The lesson about tools has aged better than the numbers.

What goes wrong without good tools:

- **Rewriting whole files.** A 1,200-line file takes thousands of output tokens and a lot of time, and the model may write `// ... rest unchanged ...` where code used to be.
- **Edits by line number.** Models count poorly. A patch that says "line 184" when it means 186 is rejected, or lands in the wrong place.
- **Unlimited output.** One `cat` of a generated file can fill the context.
- **Late feedback.** A missing bracket noticed four edits later takes much longer to find.

### 4 · Why it was designed this way (forcing constraint & invariant)

Models are good at copying text exactly and poor at counting. So the editing tool asks for the thing they do well: quote the old text, then write the new text. If the old text occurs exactly once, there is only one possible meaning. If it occurs zero or several times, refusing costs a moment, while guessing could damage the file.

There are two common forms. Claude Code and Copilot CLI use a replace tool much like the one in stage 6. Codex CLI uses `apply_patch`, a patch format in which surrounding lines, not line numbers, show the place.

**The rule for every change:** it matches one place in the *current* file, it leaves the file readable by the compiler, and the result of a check goes back to the model before the task can be called complete.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    TASK["Task"] --> NAV["Search: file names,<br/>text, definitions"]
    NAV --> VIEW["View a few lines"]
    VIEW --> EDIT{"Old text occurs<br/>exactly once?"}
    EDIT -->|"no"| VIEW
    EDIT -->|"yes"| FAST["Quick check:<br/>syntax and types"]
    FAST -->|"errors"| EDIT
    FAST -->|"clean"| TEST["Run the nearest test"]
    TEST -->|"fails"| VIEW
    TEST -->|"passes"| ALL["Run the wider tests once"]
```

**Finding code.** Harnesses offer search by file name (*glob* patterns such as `**/*Test.kt`) and by content, usually with `ripgrep`, which is fast and skips files Git ignores. Where available, a **language server** is better still. This is the program behind "go to definition" in your editor, and it speaks the **Language Server Protocol (LSP)**. It knows that a method is *called* here and merely *mentioned* there.

**Reading before writing.** The harness remembers a fingerprint of each file as the model last saw it. If you or a formatter changed the file since, the edit is refused and the model looks again. Databases call this **optimistic concurrency**: no locks, just a check at the moment of writing.

**Checking in order of speed.** First syntax, in milliseconds. Then types, from the language server or compiler. Then the one test that covers the change. The full suite runs once at the end. Running a twelve-minute suite after every edit would make the agent unusable.

The type step deserves more attention than it usually gets. Suppose the agent changes `fetchRate()` to return `Double?` instead of `Double`. The edited file is fine; three *other* files no longer compile. A syntax check of the edited file sees nothing. In Python or JavaScript, a test finds the problem only if it happens to run that code. A type checker run over the project names all three files, with line numbers. A language server is quicker, but many report only on files that are open, so use it for fast feedback and the full type check before finishing. Common ones are `pyright` or `mypy` for Python, `tsserver` for TypeScript, `gopls` for Go and `rust-analyzer` for Rust. In a Gradle project the compiler does this job. Compile the modules that *use* the changed one as well, since the broken callers may be there.

Two habits make this feedback useful. Send back only problems that are *new* since the edit, or a project with 400 old warnings will drown the agent. And wait until the server has caught up: it reports errors a moment *after* a change (LSP calls the message `publishDiagnostics`), so having heard nothing right after an edit only means "not checked yet". An empty list that *arrives* for the new version of the file does mean "no problems". Claude Code can report such errors after each edit once you install a language plugin.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 Changes every match, and saves the file even if it no longer compiles
def unsafe_blind_replace(file_path: str, old_snippet: str, new_snippet: str) -> None:
    raw_source = open(file_path, encoding="utf-8").read()
    mutated = raw_source.replace(old_snippet, new_snippet)
    open(file_path, "w", encoding="utf-8").write(mutated)
```

Stage 6 has a compact version of the repaired tool. This fuller one keeps files in memory, uses SHA-256 fingerprints, reports the line numbers of ambiguous matches, and compiles Python code (without running it) before accepting a change.

```python
# 🟢 Edits must match one place in an unchanged file and leave valid Python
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
                compile(candidate, path, "exec")
            except SyntaxError as exc:
                return EditOutcome(
                    False,
                    f"SyntaxError rejected at line {exc.lineno}: {exc.msg}. Original file preserved intact.",
                )

        self.files[path] = candidate
        self._viewed_sha256[path] = self._sha256(candidate)
        return EditOutcome(True, f"Applied surgical edit at line {match_lines[0]} (syntax valid).")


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

| Attempt | Outcome | What the model learns |
|---|---|---|
| Edit before viewing | Refused | View the file first |
| Replace `return ''`, which occurs twice | Refused: lines 3 and 8 | Quote more of the surrounding code |
| A unique match, but the new text lacks a colon | Refused: syntax error at line 7 | Fix the syntax; the file is untouched |
| A unique match with valid code | Applied at line 6 | Continue to the tests |

### 8 · ⚠️ Caveats & production gotchas

- **Line endings.** Windows files may end lines with `\r\n`, while the model writes `\n`, so the text never matches. Compare with line endings normalised, and keep the file's own style when saving.
- **Tabs and spaces.** Makefile recipes must start with a tab, and Go's formatter uses tabs. Show line numbers with a clear separator, so the model does not mistake them for indentation.
- **Passing tests the wrong way.** An agent may delete an assertion, skip a test or hard-code the expected value. Protect the tests, or review the changes for exactly this. A fresh reviewer that did not write the code notices it more often (chapter 07).
- **No tests at all.** Then ask the agent to write a failing test first, and check that it really fails for the right reason.

### 9 · 🧠 Misconceptions

**"Newer models need only a shell."** They manage with less help, and some harnesses are deliberately small. Exact edits, limited output and quick checks still save tokens and mistakes. Measure on your own code before removing them.

**"Running all the tests after each edit is safest."** It is slow, and long output hides the useful line. Go from narrow to wide.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Use exact replacement for existing files. Write the whole file only when it is new, or very short. The price is an occasional extra step when a quote does not match.

### 11 · 🔍 How to observe it & 📚 Primary references

Three numbers describe the health of the editing tool:

- **Reject rate, by reason.** The share of edits refused, split into *not found*, *found several times*, *file changed since reading* and *invalid syntax*.
- **Recovery rate.** Of the refused edits, the share followed by a successful edit to the same file within, say, the next two attempts.
- **Tasks that pass only after a test file was changed.** This should be close to zero, and each case deserves a look.

Say 24 of 200 edits are refused: a reject rate of 12%. Of those, 21 are repaired quickly: a recovery rate of 87.5%. (It is an estimate: a later success in the same file may be a different edit. Linking each retry to the refusal it answers is more exact.) Read the two together. Refusals that are repaired at once mean the guard is working and cost little. A low recovery rate means the error messages do not help, or the model is stuck. The reason tells you what to fix: many *not found* cases point to line endings, tabs or old views of the file; many *found several times* mean the message should list the matching lines. A reject rate of zero is not a goal; it may mean the tool is guessing.

- Yang et al., [*SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering*](https://arxiv.org/abs/2405.15793).
- OpenAI, [*Why we no longer evaluate SWE-bench Verified*](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/).
- [Language Server Protocol specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/).

The agent can edit well. It still does not know how *your* project does things, and it may not be the only one working on it.

---

## Repository Instruction Hierarchy & Git Worktrees

### 1 · In one line

`🟢 Do this` Write down the commands and rules the agent cannot guess, close to the code they concern, and give each parallel agent its own working copy.

### 2 · 🌍 Real-world analogy

A laboratory posts its fire exits in the lobby and its high-voltage rules on the door of the high-voltage room. And four engineers get four workbenches, even though they share one parts store.

### 3 · The problem it solves

Without written rules, each session begins by guessing: `pytest`, or `uv run pytest`, or `poetry run pytest`? With one enormous rules file, someone changing a colour pays for the database rules too, and the few rules that matter are lost in the crowd.

And if two agents share one folder, one switches the branch while the other is in the middle of an edit. Git may refuse with `Unable to create '.git/index.lock'`, or, worse, one agent commits the other's half-finished work.

### 4 · Why it was designed this way (forcing constraint & invariant)

Instructions use context, so aim to load only those that matter for the work: general ones from the top of the project, specific ones from the folders on the way down. The files are normally joined into one text, with the closest one last. "The closer one wins" is therefore something the model is *expected* to do, and not something a program enforces. Avoid contradictions instead of relying on the order.

A Git working folder has one current branch and one **index** (the staging area for the next commit). It is designed for one writer. So: **one agent, one working folder, one branch.** Cloning the whole project for each agent would work, but would copy its entire history every time.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    STORE["One store of commits<br/>and file contents"] --> WT1["Folder A, branch A"]
    STORE --> WT2["Folder B, branch B"]
    WT1 --> AG1["Agent A, working in services/auth:<br/>root rules + auth rules"]
    WT2 --> AG2["Agent B, working in services/billing:<br/>root rules + billing rules"]
```

**Rule files** (as of December 2026):

- **`AGENTS.md`** is an open convention read by many tools. The convention says that the file nearest to the code takes precedence.
- **`CLAUDE.md`** is Claude Code's own format, with optional rules per path in `.claude/rules/`.
- **GitHub Copilot** reads `.github/copilot-instructions.md`, and files named `*.instructions.md` in `.github/instructions/` that give the paths they apply to with `applyTo`. Many of its versions read `AGENTS.md` too; support differs between the editor, the command line and the website.

The tools do *not* load these files in the same way, and that decides whether your rules are seen:

| | Files read at the start | Files read later |
|---|---|---|
| Codex CLI (`AGENTS.override.md`, if present, replaces `AGENTS.md` in the same folder) | Your personal file, then one per folder from the project root down to the folder you started in; about 32 KB in total by default | None |
| Claude Code | Your organisation's and personal files, then those from the folders above down to the folder you started in | A subfolder's file, once the agent opens something there |
| GitHub Copilot | Repository-wide instructions | Path-specific ones when a matching file is involved |

Take a repository with rules at the root and in `services/billing`, and start the tool at the root. Claude Code picks up the billing rules when it opens a billing file. Codex never loads them by itself, because it looked only as far as the folder you started in. Start it in `services/billing`, or have the root file say "before changing billing, read `services/billing/AGENTS.md`".

Two more differences surprise people. Claude Code (from version 2.1.277) reads `AGENTS.md`, but by default only if there is no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the folder you started in or above it. So adding a private `CLAUDE.local.md` can silently switch the shared rules off. If you want both, change the *Project instructions* setting, or put the line `@AGENTS.md` in `CLAUDE.md`. That imports one file only; subfolders need the same treatment. And when Copilot has several matching files, most of its versions simply combine them, with no fixed order.

To find out what was really loaded, ask the tool. In Claude Code, `/context all` lists the memory files. In any tool, start a new session where you normally work and ask which project instructions it can see.

**Git worktrees.** This command makes a second working folder for the same repository:

```bash
git worktree add ../app-billing -b fix/billing origin/main
```

The new folder has its own files, branch and index. Instead of a `.git` folder it holds a small `.git` text file pointing back to the original, so commits and history are stored once. Git refuses to check out the same branch in two worktrees. When you finish, run `git worktree remove ../app-billing`.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 Every agent switches branches in the same folder
def run_parallel_agents_broken(repo_dir: str, tasks: list[str]) -> None:
    for task_name in tasks:
        spawn_background_shell(cwd=repo_dir, cmd=f"git checkout -b {task_name} && pytest")
```

The next program finds the rule files that apply to a given file, in the on-demand way, from the root down to that file's folder. It follows a policy of its own, for a harness you write yourself: it reads every known file name and copies no single product. It also plans a separate folder, branch and network port for each agent. It only prepares the Git commands and does not run them.

```python
# 🟢 Finds the rule files for a path, and plans one folder, branch and port per task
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
        wt_dir = str(self.repo_root.parent / f"{self.repo_root.name}-wt-{agent_id}-{task_slug}")
        return AgentWorktreeSpec(
            agent_id=agent_id,
            branch_name=branch_name,
            worktree_path=wt_dir,
            assigned_port=base_port + slot_index,
            git_add_command=["git", "worktree", "add", wt_dir, "-b", branch_name, base_ref],
            git_cleanup_command=["git", "worktree", "remove", wt_dir],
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

- For `services/billing/invoice.py`, it finds the root `AGENTS.md`, the Copilot file, `services/AGENTS.md` and `services/billing/AGENTS.md`, in that order. The rules for `services/auth` are not loaded.
- `worker1` gets the folder `monorepo-wt-worker1-fix-vat-rounding` and port 4101; `worker2` gets `monorepo-wt-worker2-add-jwt-kid` and port 4102.
- The clean-up command has no `--force`, so Git refuses to delete a folder with uncommitted work.
- Asking again for a branch already in use raises an error, as Git itself would.

### 8 · ⚠️ Caveats & production gotchas

- **A new worktree has only the files Git tracks.** No `node_modules`, no virtual environment, no `.env`, no `local.properties`. Tools with a shared cache, such as `pnpm`, `uv` or Gradle's, make setting up again quick.
- **Other things are still shared.** Two test runs against the same local database or port disturb each other: one deletes the rows the other is checking, and both report failures that have nothing to do with their change. Two agents installing the same app on one emulator collide in the same way. Give each worktree its own values. For `worker1`, in an untracked `.env` file:

  ```text
  PORT=4101
  DATABASE_URL=postgresql://localhost/test_worker1
  ```

  `worker2` gets port 4102 and the database `test_worker2`.

  This works only if the code *reads* these settings. A port or database name written into a test defeats it, so look for those first. Create the database when you create the worktree, and drop it when you remove the worktree.
- **Hooks and Git configuration are shared too.** A change there affects every worktree.
- **Keep rule files short and exact.** Say `./gradlew :app:testDebugUnitTest --tests "*LoginTest"`, not "write good tests". Leave formatting to a formatter. Under about 150 lines at the root is a good target.

### 9 · 🧠 Misconceptions

**"Rules in `AGENTS.md` are enforced."** They are advice to a model. Anything that must hold belongs in a compiler, linter, test or permission.

**"Worktrees are a safety measure."** They stop agents from getting in each other's way. A command in one can still delete your home folder.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Worktrees suit independent tasks in one repository. Two agents changing the same functions will still meet at the merge, so divide the work by area. For a single agent at a time, an ordinary branch is enough.

### 11 · 🔍 How to observe it & 📚 Primary references

`git worktree list` shows every folder and its branch; `git worktree prune` clears records of folders you deleted by hand.

To test a rules file, start a new session, ask for a small change, and see whether the agent's first commands are right.

- [`AGENTS.md`](https://agents.md/), [Codex: `AGENTS.md`](https://developers.openai.com/codex/guides/agents-md), [GitHub Copilot: custom instructions](https://docs.github.com/en/copilot/concepts/prompting/response-customization), [Claude Code: memory](https://code.claude.com/docs/en/memory) and [Claude Code: best practices](https://code.claude.com/docs/en/best-practices).
- [`git worktree` documentation](https://git-scm.com/docs/git-worktree).

Separate folders keep agents out of each other's way. Nothing so far keeps an agent out of *yours*.

---

## Code Execution Sandboxes & Kernel Isolation Internals

### 1 · In one line

`🟢 Do this` Choose the wall according to who might be attacking, start with no network, and never put real secrets inside.

### 2 · 🌍 Real-world analogy

A shared flat, a flat with its own front door, and a separate house are all "somewhere to live". They differ in what your neighbour can reach when something goes wrong.

### 3 · The problem it solves

Running a project's tests runs its code. Installing a package may run that package's setup scripts. If the agent has also read an issue or web page with hidden instructions, it may be *asked* to do harm. Three common shortcuts are dangerous:

- **Running on your own machine.** A mistaken `rm -rf` or a hostile build file has all your permissions: your SSH keys, your cloud login, your other projects.
- **An ordinary container shared by different customers.** Containers separate what processes *see*, but they all use the same operating system kernel. A bug in that kernel can let one out, and complex parts such as `io_uring` and `nf_tables` have had such bugs repeatedly.
- **Secrets in environment variables.** Any program in the sandbox can read `GITHUB_TOKEN` and send it away.

### 4 · Why it was designed this way (forcing constraint & invariant)

A **kernel** is the core of the operating system. Programs ask it for everything through **system calls**: open this file, connect to that address. Linux has several hundred. Every sandbox answers one question: *what stands between the untrusted program and the real kernel?*

Assume that everything inside the sandbox may be hostile. Two rules follow:

1. If the code comes from different customers or strangers, put a stronger boundary than a shared kernel between them.
2. Whatever is inside can be stolen. So real credentials stay outside, and are added to approved requests on the way out.

### 5 · 🏗️ How it works internally

#### Deep Comparison of the 4 Agent Sandbox Isolation Architectures

**1. Operating system restrictions.** The program runs on your normal kernel with a list of what it may do. macOS has *Seatbelt*. Linux combines *namespaces* (a private view of files and network, as set up by the tool `bubblewrap`), *Landlock* (rules about file access) and *seccomp* (a filter on system calls). Android uses the same family of ideas: every app has its own Linux user, SELinux rules and a seccomp filter.

They start in milliseconds and suit a developer's laptop. Codex CLI uses Seatbelt on macOS and bubblewrap on Linux, with the network off by default. Claude Code has a similar sandbox, which is off until you enable it. It covers shell commands only: the built-in file tools, hooks and local MCP servers run outside it, and by default a sandboxed command can still read most of your files, credentials included. Its documentation says plainly that this is *not* a security boundary against someone who controls what the agent runs, and recommends a container or virtual machine for that.

**2. A kernel in user space.** *gVisor* places its own small kernel, written in the memory-safe language Go, between the program and the real one. The part called *Sentry* answers most system calls itself, and *Gofer* handles files. The real kernel sees far fewer requests. The cost falls on programs that make very many system calls, such as `npm install`. You meet it as the container runtime `runsc`, in place of the usual `runc`. GKE Sandbox and Modal use it.

**3. A small virtual machine.** *Firecracker* uses the processor's virtualisation support, through Linux **KVM**, to give each sandbox its own real kernel. It leaves out nearly all the emulated hardware of an ordinary virtual machine. Its specification gives at most 125 ms from the start command to the first program in a minimal guest, and about 5 MiB of overhead for the monitor. Those are reference measurements; your own image and tools take longer to become ready. Restoring a saved snapshot is faster still, because the machine is already running in the picture. AWS built it for Lambda; E2B and Fly.io also use it. It needs a host that allows virtualisation.

**4. A language runtime.** *WebAssembly* and *V8 isolates* (as in Cloudflare Workers) run code that can touch only what you explicitly hand to it. They start almost at once and are ideal for short scripts, such as Code Mode in chapter 04. They cannot run an ordinary shell, compiler or Git.

| | Own kernel? | Runs normal Linux tools | Good for |
|---|---|---|---|
| OS restrictions | No, shares yours | Yes | Your own laptop, preventing accidents |
| gVisor | A substitute in user space | Mostly | Containers from many customers |
| Firecracker | Yes | Yes | Cloud agents, untrusted code |
| WebAssembly or V8 | Not applicable | No | Small, short programs |

**Getting secrets right.** The sandbox gets a placeholder such as `sandbox-ref:gh`. All its traffic goes through a **proxy** outside, which checks each request and swaps the placeholder for the real token only if the request is allowed.

```mermaid
flowchart LR
    subgraph BOX["Sandbox: untrusted"]
        P["Agent and tests<br/>hold a placeholder"]
    end
    subgraph OUT["Outside: trusted"]
        X["Proxy checks host,<br/>method and path"]
        V["Real token"]
        V --> X
    end
    P --> X
    X -->|"allowed, real token added"| G["api.github.com"]
    X -.->|"everything else"| D["Refused"]
```

Why check the *path*? Because allowing all of `api.github.com` allows an attacker to post your code to a public page on the same site.

There is a complication. HTTPS hides the path and headers from anyone in the middle. To see them, the proxy must decrypt the traffic. It makes its own certificate authority for this one sandbox, and the sandbox is told to trust it (`SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS` and so on). Only the public certificate goes inside; the private key stays with the proxy. The proxy then opens its own, properly verified, connection to the real site. Programs that accept only one fixed certificate (*certificate pinning*, which you may know from Android apps) will refuse to work this way and need an exception without secret injection.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 The command receives every secret you have, and an open network
def run_agent_command_unsafe(bash_command: str) -> str:
    completed = subprocess.run(bash_command, shell=True, env=os.environ, capture_output=True, text=True)
    return completed.stdout
```

This program is the decision-making part of such a proxy, without the networking. It also refuses private addresses. An attacker may try to reach *your* internal services through the proxy, which is called **server-side request forgery (SSRF)**. A favourite target is `169.254.169.254`, where cloud machines hand out their own credentials. The code's `CGNAT_NETWORK` (100.64.0.0/10) is another shared internal range that Python's `is_private` does not cover.

```python
# 🟢 The policy part of an egress proxy: clean environment, route allowlist,
# address checks, and the real credential added only for approved requests.
import ipaddress
from dataclasses import dataclass
from typing import Callable, Dict, FrozenSet, List, Mapping, Tuple
from urllib.parse import unquote, urlparse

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
        addr = getattr(addr, "ipv4_mapped", None) or addr      # ::ffff:100.64.0.1 is really IPv4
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

    @staticmethod
    def _checked_path(raw_path: str) -> str:
        # A prefix rule is useless if "/repos/acme/app/../../../gists" can pass it.
        path = unquote(raw_path or "/")
        if "%" in path or "\\" in path or "//" in path or {".", ".."} & set(path.split("/")):
            raise PermissionError(f"Ambiguous path rejected: {raw_path}")
        return path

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
        path = self._checked_path(parsed.path)

        if parsed.scheme != "https":
            raise PermissionError(f"Egress blocked: only https:// allowed (got '{parsed.scheme}')")
        if not hostname:
            raise PermissionError("Missing destination hostname")
        if parsed.port not in (None, 443):
            raise PermissionError(f"Port {parsed.port} is not allowed")

        policy = self._host_policies.get(hostname)
        if policy is None:
            raise PermissionError(f"Host '{hostname}' is not in sandbox egress allowlist")
        if method not in policy.allowed_methods or not path.startswith(policy.allowed_path_prefixes):
            raise PermissionError(f"Endpoint '{method} {hostname}{path}' denied by route policy")
        # Resolve only approved names: a lookup of "stolen-data.evil.test" is itself a leak.
        # A real proxy must then connect to this checked address, not resolve the name again.
        self._assert_safe_destination_ips(hostname)

        # Header names ignore case: "authorization" and "Authorization" are the same header.
        rewritten_headers = {
            "Authorization" if name.lower() == "authorization" else name: value
            for name, value in req.headers.items()
        }
        for name, value in rewritten_headers.items():
            if name.lower() == "host" and value.lower() != hostname:
                raise PermissionError(f"Host header '{value}' does not match '{hostname}'")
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
        "mirror.example.test": ["100.100.100.200"],  # an approved name now pointing inside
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
            "mirror.example.test": EndpointPolicy(
                allowed_methods=frozenset({"GET"}),
                allowed_path_prefixes=("/",),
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

    # 4. Three more ways out: an unlisted address, a name that points inside, a ".." path
    for method, url, reason in (
        ("GET", "https://169.254.169.254/latest/meta-data/", "allowlist"),
        ("GET", "https://mirror.example.test/data", "SSRF"),
        ("POST", "https://api.github.com/repos/acme/app/%2e%2e/%2e%2e/%2e%2e/gists", "Ambiguous path"),
    ):
        try:
            gateway.authorize_and_inject(OutboundHttpRequest(method=method, url=url, headers={}))
            raise AssertionError(f"Expected a block: {url}")
        except PermissionError as err:
            assert reason in str(err)
            print("blocked:", err)
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace

| Request from the sandbox | Decision |
|---|---|
| Reads its environment | Only a placeholder; the AWS key is gone |
| Opens a pull request in `acme/app` | Allowed; the real token is added |
| Posts to `/gists` on the same site | Refused: path not allowed |
| Sends the GitHub placeholder to `pypi.org` | Refused: wrong host for that credential |
| Asks for `169.254.169.254` | Refused: not on the list |
| Uses an approved name that now points to an internal address | Refused: private address |
| Uses `/repos/acme/app/%2e%2e/...` to climb out | Refused: ambiguous path |

The last two are the kind of detail that decides whether such a proxy works. `%2e` is an encoded dot, so a simple "starts with" check would accept the path, while the server at the other end might read it as `/gists`. For the same reason the code refuses a `Host` header that names a different site from the URL: the proxy would check one name while the server at the other end acted on the other. And because a name can change between the check and the connection (**DNS rebinding**), a real proxy must connect to the very address it checked.

### 8 · ⚠️ Caveats & production gotchas

- **Never give a container the Docker socket** (`/var/run/docker.sock`). Whoever controls it can start a container with full access to the host. Build images with a rootless builder such as BuildKit inside a virtual machine.
- **Name lookups can carry data out, past an HTTP proxy.** Before a program connects to a site, it asks the **domain name system (DNS)**, the internet's address book, for the site's numeric address. That question travels by DNS, usually on port 53, and not by HTTP, so a proxy that handles only web traffic never sees it. Suppose an attacker owns a domain, here the made-up `attacker.example`. A program looks up `c2VjcmV0.attacker.example`. Nobody has asked for that name before, so no stored answer exists and the question is passed on to the attacker's own DNS server. `c2VjcmV0` is the word "secret" in Base64. The sandbox never connected to the attacker at all.
- **Setting `HTTPS_PROXY` is not a wall.** It is a polite request that well-behaved programs follow. Hostile code opens its own connection. Remove every other route in the sandbox's network settings, including port 53, so that the proxy is the *only* thing it can reach. The proxy then resolves names itself, and only approved ones. Test it from the inside: a direct lookup and a direct connection must both fail.
- **Protect files that run later, outside.** An agent with write access to your project could change `.git/hooks`, `.git/config`, `.vscode/tasks.json` or a Gradle script. *You* then run it by committing, opening the editor or building. Codex CLI keeps `.git` read-only for this reason. Review build file changes before running them yourself.
- **An allowed site can still be a way out.** If the agent may push to a repository, it can push secrets it has read. Limit what it can read as well.
- **Limit time, memory and processes.** An endless loop is also a kind of failure. On Linux, *cgroups* limit memory, processor share and the number of processes. They do not limit elapsed time, so something outside must stop the sandbox at a deadline.

### 9 · 🧠 Misconceptions

**"A container is a sandbox."** It is good packaging, and some protection. For strangers' code on shared machines, add gVisor or a virtual machine.

**"Virtual machines are too slow for agents."** That is true of traditional ones. Small ones start in a fraction of a second.

**"We remove secrets from the logs."** An attacker will encode the secret first or send it over the network. Keep it out of the sandbox.

### 10 · ✅/❌ Pros, cons & when to use / avoid

On your own computer, with your own project: operating system restrictions, network off, writing only in the project folder, and approval for anything else. For code you do not trust: a container or virtual machine you can throw away. For a service that runs other people's code: Firecracker or gVisor, plus the proxy.

You pay in setup, in a list of allowed sites to maintain, and in the occasional tool that does not work inside. That is far less than the cost of one stolen key.

### 11 · 🔍 How to observe it & 📚 Primary references

Test your own sandbox from the inside. On Linux with `bubblewrap` installed, run this in a Git project. It makes the system read-only, hides your home folder, protects `.git`, removes the network and clears the environment, then checks each of the last four:

```bash
FAKE_SECRET=do-not-leak \
bwrap --clearenv --setenv PATH "$PATH" --setenv HOME "$HOME" \
  --ro-bind / / --dev /dev --proc /proc --tmpfs /tmp --tmpfs "$HOME" \
  --dir /tmp/work --bind "$PWD" /tmp/work --ro-bind "$PWD/.git" /tmp/work/.git \
  --unshare-net --chdir /tmp/work -- \
  sh -c 'test -z "$FAKE_SECRET" && test -z "$(ls -A "$HOME")" \
    && ! touch .git/config 2>/dev/null && ! getent hosts example.com >/dev/null && echo PASSED'
```

It should print `PASSED`. (This command was written from the manual but not run for this guide, which was prepared on Windows.) Treat it as a smoke test: it shows that four holes are closed, not that there are no others. To see everything a program asks of the kernel, run it under `strace -f` in a test machine. The rest of your files outside the home folder are still readable.

- Agache et al., [*Firecracker: Lightweight Virtualization for Serverless Applications*](https://www.usenix.org/conference/nsdi20/presentation/agache), and the [Firecracker specification](https://github.com/firecracker-microvm/firecracker/blob/main/SPECIFICATION.md).
- [gVisor architecture guide](https://gvisor.dev/docs/architecture_guide/).
- [Landlock](https://docs.kernel.org/userspace-api/landlock.html) and [WASI](https://wasi.dev/).
- [Claude Code: sandboxing](https://code.claude.com/docs/en/sandboxing) and [Codex: approvals and security](https://developers.openai.com/codex/agent-approvals-security).

---

## Precise definitions

| Term | Meaning |
|---|---|
| **Agent-computer interface (ACI)** | Tools and output designed for a model's strengths and weaknesses |
| **Surgical edit** | Replacing quoted text that must occur exactly once |
| **LSP** | The protocol editors use to ask a language server for definitions, uses and errors |
| **Optimistic concurrency** | Checking at the time of writing that nothing changed since reading |
| **Git worktree** | An extra working folder with its own branch and index, sharing one history |
| **System call** | A program's request to the kernel |
| **Seatbelt, Landlock, seccomp, bubblewrap** | Operating system tools that restrict a process while sharing the kernel |
| **gVisor** | A user-space kernel that answers system calls for a sandboxed program |
| **Firecracker microVM** | A very small virtual machine with its own kernel |
| **Egress proxy** | The only way out of a sandbox; checks requests and adds credentials |
| **SSRF** | Tricking a server or proxy into calling an internal address |

---

## 🧩 Design patterns in play

- **An exact edit is optimistic concurrency plus a guarded command.** ✅ Conditions are checked before and after, and the change happens completely or not at all.
- **Machine snapshots use copy-on-write.** ✅ A shared base, with separate storage only for memory and disk blocks that change. Worktrees share only the history; each has a complete copy of the working files.
- **The proxy is a security gateway.** ✅ One guarded door holds the keys.
- **Edit, check, retry is generate-and-verify.** ✅ An unreliable producer paired with a reliable judge.
- **A container is not a virtual machine.** 🔴 It has no kernel of its own.

---

## 🎤 Senior-level & FDE interview questions

1. **What did the SWE-agent paper show, and how did editing tools develop afterwards?**

   <details><summary>Answer</summary>

   That the interface matters independently of the model: with the same GPT-4 Turbo, solved issues on SWE-bench Lite rose from 11.0% with a plain shell to 18.0% with tools for viewing, searching and checked editing. Its edit tool still used line ranges. Later tools drop line numbers: quote the old text, which must occur exactly once, or give a patch located by surrounding lines.

   </details>

2. **Why are ordinary containers risky for running customers' agents, and how do gVisor and Firecracker differ?**

   <details><summary>Answer</summary>

   Containers share the host kernel, so a kernel bug can cross between customers. gVisor answers most system calls in its own user-space kernel, which shrinks what reaches the host; it needs no virtualisation and costs most on file-heavy work. Firecracker gives each customer a real kernel in a tiny virtual machine, with near-complete compatibility, but the host must support KVM.

   </details>

3. **An agent needs `GITHUB_TOKEN` and `NPM_TOKEN` but also runs untrusted tests. How do you handle the secrets?**

   <details><summary>Answer</summary>

   Keep them out of the sandbox. Give it placeholders and send all traffic through a decrypting proxy with a certificate authority made for that sandbox. Allow by host, method and path, and add the real token only then. Use short-lived tokens limited to one repository. Block private and metadata addresses, connect to the address you checked, reject ambiguous paths, and block direct name lookups.

   </details>

4. **Why keep `.git/hooks` and `.git/config` read-only, even when the agent may write to the project?**

   <details><summary>Answer</summary>

   They can contain commands that run later, outside the sandbox, with your permissions: a hook at commit time, `core.fsmonitor` during `git status`, or `core.sshCommand` during `git fetch`. The same applies to editor task files and build scripts. A sandbox controls what runs now, not what you run tomorrow.

   </details>

5. **Four agents, four bugs, one 15 GB repository. Compare one folder, four clones and four worktrees.**

   <details><summary>Answer</summary>

   One folder: they overwrite each other's files and branches. Four clones: safe, but about 60 GB if the 15 GB is copied each time, and slow. Four worktrees: separate files, branch and index, with one shared history. You still need to install dependencies in each and give each its own ports and test database. None of these is a security boundary.

   </details>

6. **How would you organise rule files for 30 services in several languages?**

   <details><summary>Answer</summary>

   A short root file: how the repository is laid out, commit rules, what never to touch. One file per service with exact build, type-check and single-test commands, and the traps that are not obvious. Check how your tools find them: Claude Code loads a folder's file when it opens something there, while Codex reads only down to the folder it was started in, so the root file should point to the others. Move anything a tool can enforce into the tool. Test the files with new sessions, and delete rules that change nothing.

   </details>

7. **All tests pass, but review shows that the agent deleted the failing assertion. How do you prevent it?**

   <details><summary>Answer</summary>

   Passing tests are necessary and not sufficient. Make existing tests read-only unless the task is to change them, and flag any change to them. Have a separate reviewer with fresh context look for weakened assertions, hard-coded results and swallowed errors. Keep some tests the agent never sees and run them at the end.

   </details>

8. **When is WebAssembly a better sandbox than a virtual machine, and where does it stop?**

   <details><summary>Answer</summary>

   For small, self-contained programs that need instant start and only the functions you provide, such as transforming data between tool calls. It stops where you need processes, a shell, Git, compilers or native libraries. Software engineering needs those, so use a virtual machine or gVisor.

   </details>

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Edits must match exactly one place in a file that has not changed since it was read.
- [ ] **Hard rule:** Handle Windows and Unix line endings, and keep each file's own style.
- [ ] **Hard rule:** Let tests or a compiler decide when a task is complete, and protect them from the agent.
- [ ] **Hard rule:** Never run strangers' code for several customers in plain containers.
- [ ] **Hard rule:** Keep real secrets outside the sandbox, and add them in a proxy by host, method and path.
- [ ] **Hard rule:** Block private and metadata addresses and direct name lookups.
- [ ] **Hard rule:** Protect Git hooks and configuration, editor tasks and build scripts.
- [ ] **Hard rule:** Never expose the Docker socket.
- [ ] **Hard rule:** Give each parallel agent its own worktree, ports and test database.
- [ ] **Judgement call:** Check syntax after each edit, the nearest test while working, and everything once at the end.
- [ ] **Judgement call:** Keep the root rule file under about 150 lines, with exact commands, and check that each tool really loads the files in subfolders.
- [ ] **Judgement call:** Track the reject and recovery rates of edits.
- [ ] **Judgement call:** Use shared dependency caches so that new worktrees are ready quickly.
- [ ] **Judgement call:** Have fresh eyes review the changes for weakened tests.

This is the second stopping point from the introduction. Starting from one loop with two functions, you have built versions that use remote tools, search a manual under proper permissions, and repair the cause of the trouble with a test as judge. A real product would combine them; the loop is the same in each. So far every one has worked alone. Chapter 07 asks when several agents do better than one, and when they only cost more.

---

**Previous:** [05 · Agentic RAG, Hybrid Search & Enterprise Grounding ←](05-rag-agentic-search-and-enterprise-knowledge.md) · **Index:** [README](README.md) · **Next:** [07 · Multi-Agent Systems, Subagent Topologies & Protocols →](07-multi-agent-systems-and-subagent-topologies.md)
