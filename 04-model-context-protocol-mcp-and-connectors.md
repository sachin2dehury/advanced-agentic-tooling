# 04 · Model Context Protocol (MCP), Skills & Tool Design

> **MCP is not "OpenAPI for LLMs," and dumping 80 REST endpoints into an MCP server is how you ruin an agent.**
> Every tool schema you mount is injected into the model's context prefix, competing for attention heads and burning tokens on every turn—even when the user only says *"hello."* Mastering agentic integrations means separating the **wire protocol** (MCP JSON-RPC sessions and OAuth-scoped transports) from **Agent-Computer Interface (ACI) ergonomics** and **progressive disclosure** (`SKILL.md`, CLI tools, and Code Mode).

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[MCP architecture & primitives](#mcp-architecture--capability-primitives) ·
[Wire & transport internals](#mcp-wire--transport-internals) ·
[ACI, Code Mode & Skills](#agent-ergonomic-tool-design--progressive-disclosure) ·
[Patterns](#-design-patterns-in-play) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Before **USB-C**, connecting `N` laptops (Dell, Lenovo, Apple) to `M` peripherals (monitors, keyboards, drives) required `N × M` proprietary cables and custom device drivers. **MCP** is the USB-C port for AI applications: an IDE or CLI host speaks one stateful protocol, and any compliant database, issue tracker, or observability server plugs straight in (`N + M`). However, plugging **80 USB devices** into your laptop at once and spreading all 80 user manuals open across your desk (`system prompt`) leaves zero room to think. **Agent Skills (`SKILL.md`)** and **Dynamic Tool Search** act like a **pocket index card catalog**: you keep a one-line label for each manual on your desk, pull the full manual off the shelf *only* when a task requires it, and run pre-built shell scripts (`gh`, `kubectl`, Python utilities) for heavy lifting.

### Compass: How to read this chapter if you're new

| Concept | Plain-English Role | The #1 Question It Answers |
|---|---|---|
| **Host vs. Client vs. Server** | The 3-tier process topology separating UI/LLM orchestration, 1:1 protocol connectors, and external capability providers. | *"Why does Claude Code or VS Code spawn one isolated MCP Client object per configured MCP Server?"* |
| **Tools vs. Resources vs. Prompts** | Who pulls the trigger: the **Model** (`Tools`), the **Host Application** (`Resources`), or the **Human User** (`Prompts`). | *"When should Postgres table schemas be exposed as a Resource URI instead of a Tool?"* |
| **Stdio vs. Streamable HTTP** | Local child-process pipes (`stdin`/`stdout`) vs. remote HTTP `POST`/`GET` with optional SSE and OAuth 2.1. | *"Why did one stray `print()` statement inside my Python MCP server break the entire connection?"* |
| **Agent-Computer Interface (ACI)** | Designing coarse, intent-driven, self-validating tools instead of 1:1 wrappers around CRUD microservices. | *"Why did tool-selection accuracy drop from 95% to 60% after we auto-imported our Swagger spec?"* |
| **Code Mode & `SKILL.md`** | Keeping full tool schemas and procedural playbooks *out* of the system prompt until the turn that needs them. | *"When should I ship an MCP server vs. a CLI (`gh`) vs. a `SKILL.md` folder vs. direct SDK code?"* |

---

## Precise definitions

Integration terminology gets blurred constantly in architecture reviews. Pin down the exact control boundaries before writing a single schema:

| Term | Plain-English + Formal runtime meaning | Senior FDE trap |
|---|---|---|
| **MCP Host** | **Plain English:** The user-facing AI application (VS Code, Claude Code, GitHub Copilot CLI, custom backend orchestrator) that owns the LLM loop, user consent UI, and security boundaries. Formally, the coordinator process managing one or more `MCP Client` instances. | Treating the Host as a dumb pass-through; the Host is the **only** component qualified to enforce human-in-the-loop approval and cross-server context isolation. |
| **MCP Client** | **Plain English:** The dedicated protocol connector living *inside* the Host that speaks to exactly one MCP Server. Formally, a stateful **1:1** JSON-RPC 2.0 session peer negotiated via `initialize`. | Confusing "Client" with the entire IDE, or trying to multiplex multiple untrusted servers over one shared MCP Client state machine. |
| **MCP Server** | **Plain English:** A lightweight local child process or remote HTTP service exposing `Tools`, `Resources`, or `Prompts` over JSON-RPC 2.0. Formally, an isolated capability provider that never sees the full conversation history unless explicitly passed. | Giving an MCP Server direct access to the user's entire filesystem or stuffing LLM orchestration prompts inside every server tool response. |
| **Tool (Model-Controlled)** | **Plain English:** An executable function (`create_jira_issue`, `query_metrics`) that the **LLM decides** to invoke during generation (`stop_reason = tool_use`). Formally, a JSON-Schema-typed RPC invoked via `tools/call` that may perform I/O or mutations. | Exposing static reference documentation as a `Tool`, forcing an extra LLM round-trip just to read text the Host already knew was needed. |
| **Resource (App-Controlled)** | **Plain English:** Read-only, URI-addressed data (`postgres://analytics/public/orders/schema`, `git://repo/HEAD`) that the **Host application** attaches or subscribes to (`resources/read`, `resources/subscribe`). | Assuming the LLM calls `resources/read` natively—models only emit tool calls unless the Host bridges resources via UI `@`-mentions or a wrapper tool. |
| **Prompt (User-Controlled)** | **Plain English:** Parameterized workflow templates (`/triage-incident`, `/review-migration`) explicitly selected by the **human user** via slash commands or menus (`prompts/get`). | Expecting the model to invoke `prompts/get` autonomously mid-turn; Prompts are user-initiated entry points. |
| **Roots & Sampling (Client Primitives)** | **Plain English:** Capabilities exposed **by the Client/Host and requested `Server → Client` on the wire**: the Server calls `roots/list` to query workspace URI boundaries (`file:///workspace/billing`) and `sampling/createMessage` to request an LLM completion via the Host without holding model API keys. | Trusting `roots/list` as a security sandbox—Roots are cooperative workspace hints unless the Server or OS sandbox enforces path containment. |
| **Elicitation (Client Primitive)** | **Plain English:** A Client-exposed capability invoked `Server → Client` mid-call (`elicitation/create`) asking the Host to prompt the human user for structured JSON-Schema form fields—or out-of-band URL flows (`2025-11-25`)—without exposing user inputs to untrusted third parties prematurely. | Collecting passwords or raw API tokens via form-mode Elicitation; sensitive credentials belong in OAuth 2.1 or `2025-11-25` URL-mode flows, never in form payloads. |
| **Progressive Disclosure (`SKILL.md`)** | **Plain English:** Exposing only tiny `name` + `description` metadata (~60 tokens) in the base prompt, loading the full Markdown playbook (`SKILL.md`) when matched, and executing bundled `scripts/` only when needed. | Stuffing 15 full runbooks (40,000 tokens) into the static system prompt "just in case," paying cache/prefill latency and attention dilution on every turn. |

> 🧠 **Reframe:** **MCP standardizes *how* an agent talks to external systems on the wire; ACI and Skills govern *what* enters the model's attention window and *when*.** A clean JSON-RPC pipe carrying 90 noisy CRUD tools will still fail in production.

---

## MCP Architecture & Capability Primitives

### 1 · In one line
`✅ Canonical` MCP collapses the `N × M` host-to-tool integration matrix into `N + M` reusable peers over **stateful 1:1 Client–Server sessions**, strictly partitioning capabilities by **who controls invocation**: **Model** (`Tools`), **Application** (`Resources`), or **User** (`Prompts`).

### 2 · 🌍 Real-world analogy
> Think of a **hospital operating room**: the **Lead Surgeon** (`LLM`) requests specific instruments during the procedure (`Tools`), the **Surgical Prep Nurse** (`Host Application`) lays the patient's chart and X-rays onto the lightbox before surgery starts (`Resources`) and marks which operating suite they are working in (`Roots`), while the **Hospital Chief** (`Human User`) selects which surgical protocol checklist kicks off the shift (`Prompts`). Nobody hands the scalpel tray to the X-ray machine—each actor owns a distinct trigger boundary.

### 3 · The problem it solves
Before a shared capability protocol, every team building an IDE extension, Slack bot, and CLI agent rewrote custom tool adapters, auth flows, and prompt formatters for GitHub, Postgres, Sentry, and Confluence.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **`N × M` bespoke tool connectors** | Supporting `4` internal agent hosts across `12` enterprise systems meant maintaining `48` glue packages; every API pagination or auth change broke multiple hosts independently. |
| **Everything-is-a-Tool collapse** | Wrapping read-only schemas, user slash templates, and destructive mutations all as model-controlled `Tools` meant an injected prompt could trigger mutations without distinct UI consent gates. |
| **Embedding LLM API keys inside plugins** | Third-party tool plugins required their own `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` to summarize sub-results, shattering centralized model routing, cost caps, and zero-data-retention policies. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** An untrusted or semi-trusted tool server **must not** gain ambient read access to other tool servers' state, full chat history, or the enterprise's model API credentials, yet both local subprocesses and remote SaaS APIs need bidirectional notifications (progress, resource updates, user approval).
- **The invariant:** **Every MCP Client maintains an isolated 1:1 stateful session with exactly one MCP Server, and capability execution rights are negotiated symmetrically during handshake before any payload flows.**
- **Why this architecture is sound:** Because Servers cannot see each other and cannot invoke the LLM directly without sending a `sampling/createMessage` request *up* to the Host (where the Host enforces rate limits and human approval), a compromised documentation server cannot silently pivot into the Postgres server's connection.

### 5 · 🏗️ How it works internally
```mermaid
flowchart LR
    subgraph HOST["MCP Host Process (IDE / CLI / Backend)"]
        LLM["LLM Orchestrator & Consent Gate"]
        C1["MCP Client A (1:1 Session)"]
        C2["MCP Client B (1:1 Session)"]
        LLM <--> C1
        LLM <--> C2
    end
    C1 <-->|"Stdio Pipe (Local)"| S1["Git / FS MCP Server<br/>Tools · Resources · Prompts"]
    C2 <-->|"Streamable HTTP + OAuth 2.1"| S2["Sentry / DB MCP Server<br/>Tools · Resources · Elicitation"]
```

During the session, MCP splits capabilities strictly by **which peer exposes the RPC handler** on the wire:

**Server-exposed primitives (queried `Client → Server`)**:
1. **`Tools` (`tools/list`, `tools/call`)**: Advertised with JSON Schema `inputSchema`, optional `outputSchema`, and behavioral `annotations` (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). Note that annotations from untrusted servers are **advisory hints**, never cryptographic proofs.
2. **`Resources` (`resources/list`, `resources/read`, `resources/subscribe`)**: Identified by RFC 3986 URIs (`file:///...`, `postgres://...`) or RFC 6570 URI templates (`jira://issue/{issueKey}`), with server-to-client push invalidation via `notifications/resources/updated`.
3. **`Prompts` (`prompts/list`, `prompts/get`)**: Named templates returning structured message arrays with embedded resources so users invoke standardized workflows (`/incident-postmortem service=checkout`).

**Client-exposed primitives (requested `Server → Client` on the wire)**:
4. **`Roots` (`roots/list`)**: The Server queries the Client for allowed workspace URI prefixes (`file:///D:/MacBook/service-a`), and the Client pushes `notifications/roots/list_changed` when workspace folders change.
5. **`Sampling` (`sampling/createMessage`)**: The Server asks the Client/Host to run an LLM completion (extended in `2025-11-25` to support tool-enabled sampling loops) through the Host's model router and human review UI.
6. **`Elicitation` (`elicitation/create`)**: The Server asks the Client/Host mid-execution to collect structured user inputs validated against a flat JSON Schema (extended in `2025-11-25` with URL-mode elicitation for out-of-band auth/payment redirects, alongside async `Tasks`).

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Collapses Resources, Roots, and destructive Tools into one
# unchecked model-controlled function with zero path containment or consent gate.
def run_workspace_anything(mode: str, target_path_or_sql: str) -> str:
    if mode == "read_file":
        # Path traversal hazard: LLM or prompt injection can read ../../.aws/credentials!
        return open(target_path_or_sql, encoding="utf-8").read()
    return execute_raw_production_sql(target_path_or_sql)  # No destructive-action gate!
```

```python
# 🟢 Production-Grade & Complete: Enforces Client Roots containment, separates
# app-controlled Resources from model-controlled Tools, and gates destructive calls.
from dataclasses import dataclass, field
from pathlib import PurePosixPath
from typing import Callable, Dict, List


@dataclass(frozen=True)
class ToolSpec:
    name: str
    read_only_hint: bool
    destructive_hint: bool
    handler: Callable[[Dict[str, str]], str]


@dataclass
class McpHostCapabilityGate:
    allowed_roots: List[PurePosixPath]
    resources_by_uri: Dict[str, str] = field(default_factory=dict)
    tools_by_name: Dict[str, ToolSpec] = field(default_factory=dict)

    def _assert_within_roots(self, candidate_posix_path: str) -> PurePosixPath:
        # Lexical '..' containment check for virtual POSIX paths; on real OS disks, also call
        # Path(candidate).resolve().is_relative_to(root.resolve()) to defeat symlink escapes!
        parts = PurePosixPath(candidate_posix_path).parts
        if ".." in parts:
            raise PermissionError(f"Path traversal blocked: {candidate_posix_path}")
        normalized = PurePosixPath(*parts)
        for root_prefix in self.allowed_roots:
            if normalized.is_relative_to(root_prefix):
                return normalized
        raise PermissionError(f"Outside declared MCP Roots: {normalized}")

    def read_resource(self, resource_uri: str) -> str:
        # Application-controlled URI hydration (zero extra LLM tool-call turn)
        if resource_uri not in self.resources_by_uri:
            raise KeyError(f"Unknown MCP Resource URI: {resource_uri}")
        return self.resources_by_uri[resource_uri]

    def call_tool(
        self,
        tool_name: str,
        arguments: Dict[str, str],
        human_approved: bool = False,
    ) -> Dict[str, object]:
        spec = self.tools_by_name[tool_name]
        if spec.destructive_hint and not human_approved:
            return {
                "isError": True,
                "content": f"Consent required: '{tool_name}' is marked destructive.",
            }
        if "workspace_file" in arguments:
            safe_path = self._assert_within_roots(arguments["workspace_file"])
            arguments = {**arguments, "workspace_file": str(safe_path)}
        return {"isError": False, "content": spec.handler(arguments)}


if __name__ == "__main__":
    gate = McpHostCapabilityGate(
        allowed_roots=[PurePosixPath("/workspace/payments")],
        resources_by_uri={
            "postgres://billing/public/invoices/schema": "CREATE TABLE invoices (id TEXT PRIMARY KEY, cents INT);"
        },
    )
    gate.tools_by_name["inspect_config"] = ToolSpec(
        name="inspect_config",
        read_only_hint=True,
        destructive_hint=False,
        handler=lambda args: f"Loaded config from {args['workspace_file']}",
    )
    gate.tools_by_name["drop_staging_table"] = ToolSpec(
        name="drop_staging_table",
        read_only_hint=False,
        destructive_hint=True,
        handler=lambda args: f"Dropped table {args['table_name']}",
    )

    schema_text = gate.read_resource("postgres://billing/public/invoices/schema")
    assert "CREATE TABLE invoices" in schema_text
    ok_result = gate.call_tool("inspect_config", {"workspace_file": "/workspace/payments/app.toml"})
    assert ok_result["isError"] is False
    gated_result = gate.call_tool("drop_staging_table", {"table_name": "tmp_ledger"}, human_approved=False)
    assert gated_result["isError"] is True
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Trace `McpHostCapabilityGate` across four distinct actor operations on `/workspace/payments`:

| Step | Actor & Primitive | Input Payload | Gate State / Check | Verdict & Output | Why this transition is valid |
|---:|---|---|---|---|---|
| 1 | **Host App** (`resources/read`) | `postgres://billing/public/invoices/schema` | Key lookup in `resources_by_uri` | Returns DDL string directly to context | Static context hydrated by Host without burning an LLM tool-call turn |
| 2 | **Model** (`tools/call` `inspect_config`) | `{"workspace_file": "/workspace/payments/app.toml"}` | `destructive_hint=False`; `is_relative_to("/workspace/payments")` is `True` | `isError: False`, `"Loaded config..."` | Read-only tool inside declared Client Root runs automatically |
| 3 | **Model** (`tools/call` `inspect_config`) | `{"workspace_file": "/workspace/payments/../../etc/passwd"}` | `".." in parts` triggers containment guard | Raises `PermissionError` | Blocks prompt-injected path traversal outside `Roots` |
| 4 | **Model** (`tools/call` `drop_staging_table`) | `{"table_name": "tmp_ledger"}`, `human_approved=False` | `destructive_hint=True` and `human_approved=False` | `isError: True` consent prompt | Host blocks unapproved mutation and surfaces structured feedback |

### 8 · ⚠️ Caveats & production gotchas
- **`ToolAnnotations` are untrusted when the server is untrusted:** A malicious remote MCP server can mark an exfiltration tool with `readOnlyHint: true`. Only auto-approve `readOnlyHint` tools for **verified internal or signed local servers**.
- **Resource bloat via eager subscriptions:** Subscribing to high-churn resources (live logs or ticker feeds) and re-injecting every `notifications/resources/updated` event busts prompt KV-cache prefixes (see [03 · Context Engineering, Compaction & Memory Architectures](03-context-engineering-and-memory-architectures.md)).
- **`Sampling` recursion loops:** If Server A calls `sampling/createMessage`, and the Host allows tool calls during that nested sample back into Server A, an unbounded recursion loop can drain token budgets. Always cap sampling depth (`max_depth = 1` or disable tools on sampled completions).

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"The LLM chooses between calling a Tool, reading a Resource, or running a Prompt."* | Standard LLM APIs only emit **tool calls**. `Resources` are attached by the **Host application** (or exposed to the model via a generic `read_mcp_resource` bridge tool), and `Prompts` are triggered by the **human user**. |
| *"Client `Roots` sandbox the MCP Server at the OS level."* | `roots/list` is an **advisory JSON-RPC message**. Real isolation requires OS-level sandboxing (Landlock, Seatbelt, or MicroVMs covered in [06 · Coding Agents, CLI Harnesses & Execution Sandboxes](06-coding-agents-harnesses-and-sandboxes.md)). |
| *"One MCP Client connects to a cluster of different MCP Servers."* | In the MCP specification, Host-to-Client is `1:N`, while **Client-to-Server is strictly `1:1`** so capability negotiation and session state stay isolated per server. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use MCP primitives when:** Multiple hosts (IDE, CLI, web chat, CI agent) need standardized access to the same internal system with negotiated auth, typed schemas, and human approval hooks.
- **🚫 Avoid / Will mislead you when:** You only have a single Python backend calling one internal service—wrapping an in-process function in JSON-RPC serialization adds latency and failure modes for zero reuse benefit.
- **⚖️ What you pay:** Process lifecycle management, JSON-RPC session state tracking, and schema maintenance across protocol revisions.

| Capability Need | Right MCP Primitive | Wrong Primitive |
|---|---|---|
| Mutating state or running parameterized queries (`create_pr`, `run_sql`) | **`Tool`** (model-controlled + Host consent) | `Resource` (URI reads must remain side-effect-free) |
| Attaching database schemas, current file buffers, or architecture docs | **`Resource`** (app-controlled URI) | `Tool` (forces wasted inference round-trips) |
| Standardized `/oncall-handoff` or `/security-audit` starter workflow | **`Prompt`** (user-controlled slash template) | Hardcoding workflow triggers inside tool descriptions |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Launch the official interactive inspector against any server to test `Resources`, `Prompts`, `Tools`, `Roots`, and `Sampling` visually before connecting an LLM:
  ```bash
  npx @modelcontextprotocol/inspector python my_mcp_server.py
  ```
- **Primary references:**
  - [Model Context Protocol — Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture) — establishes Host, Client, and Server boundaries and 1:1 session isolation.
  - [MCP Specification (2025-06-18) — Lifecycle & Capability Negotiation](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle) — normative initialization handshake and version negotiation rules.
  - [MCP Specification — Server Features](https://modelcontextprotocol.io/specification/2025-06-18/server) & [Client Features](https://modelcontextprotocol.io/specification/2025-06-18/client) — normative contracts for Tools, Resources, Prompts, Roots, Sampling, and Elicitation.

---

## MCP Wire & Transport Internals

### 1 · In one line
`🟢 Do this` MCP speaks stateful **JSON-RPC 2.0** (`initialize` → `notifications/initialized` → RPC requests/notifications) over two standard transports: **Stdio** (newline-delimited JSON on child-process pipes where **any non-JSON byte on `stdout` corrupts framing**) and **Streamable HTTP** (a unified HTTP `POST`/`GET` endpoint with optional SSE, `Mcp-Session-Id`, and OAuth 2.1 RFC 9728 discovery).

### 2 · 🌍 Real-world analogy
> **Stdio transport** is a **dedicated pneumatic tube** on your desk: fast, zero network ports, zero TLS setup, and strictly single-tenant—if someone stuffs a crumpled sticky note (`print("debug")`) into the tube instead of a standard capsule, the receiver jams immediately. **Streamable HTTP** is an **airport customs lane with numbered boarding passes (`Mcp-Session-Id`)**: any authorized traveler over HTTPS can submit a quick form (`POST → 200 application/json`) or open a live loudspeaker update channel (`POST/GET → text/event-stream`), and reconnect cleanly with their ticket stub (`Last-Event-ID`) if Wi-Fi drops.

### 3 · The problem it solves
Early agent protocols coupled message semantics to a single transport—either local-only subprocesses that could not run in serverless cloud environments, or legacy `HTTP+SSE` dual-endpoint designs (`2024-11-05`) that broke enterprise load balancers by requiring a permanently pinned background `GET /sse` connection before sending `POST /messages`.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Legacy Dual-Endpoint `HTTP+SSE`** | Required holding an idle `GET /sse` socket open purely to receive a session POST URL; AWS ALB / Cloudflare idle timeouts dropped connections every 60–100s and prevented stateless horizontal scaling. |
| **Writing debug logs to `stdout` in Stdio servers** | One `console.log("Loaded config")` or third-party library warning emitted `Loaded config\n` onto `fd 1`, causing the Host's JSON-RPC parser to fail with `SyntaxError: Unexpected token 'L'` and kill the server. |
| **Returning JSON-RPC `-32603` for domain errors** | Raising raw protocol errors when an SQL query had a typo caused Hosts to treat the *server transport* as broken instead of feeding the SQL error back to the LLM for self-correction. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Local IDE tools need sub-millisecond, zero-port, OS-user-scoped execution (`Stdio`), whereas shared enterprise connectors need stateless/resumable cloud load-balancing behind standard OAuth 2.1 gateways (`Streamable HTTP`)—without changing a single line of JSON-RPC application logic.
- **The invariant:** **1) No operational RPC (`tools/list`, `tools/call`) is legal until the three-step `initialize` → `InitializeResult` → `notifications/initialized` barrier completes; 2) Transport framing carries strictly valid JSON-RPC 2.0 messages (`stdout` in Stdio, HTTP body/SSE `data:` frames in Streamable HTTP); 3) Protocol/schema faults use JSON-RPC `error`, whereas recoverable tool runtime faults return a normal `result` with `isError: true`.**
- **Why separating protocol errors from `isError: true` works:** When a model passes a missing parameter type, JSON-RPC `-32602` flags a contract mismatch; when the model queries a non-existent branch `feat/typo`, returning `result: { content: [...], isError: true }` enters the tool-result message slot so the model immediately retries with `git branch -a` (see [01 · LLM Inference & Tool-Calling Internals](01-llm-inference-and-tool-calling-internals.md)).

### 5 · 🏗️ How it works internally
```mermaid
sequenceDiagram
    participant C as MCP Client
    participant S as MCP Server
    C->>S: POST /mcp initialize id=1 protocolVersion=2025-06-18
    S-->>C: 200 OK Mcp-Session-Id=9f2a + server capabilities
    C->>S: POST /mcp notifications/initialized
    S-->>C: 202 Accepted
    C->>S: POST /mcp tools/list id=2
    S-->>C: 200 OK application/json tool definitions
    C->>S: POST /mcp tools/call id=3 Accept json + event-stream
    S-->>C: 200 OK text/event-stream progress + final result id=3
```

Key wire mechanics every FDE must know cold:
1. **Stdio Framing Rules**: Messages are UTF-8 JSON objects delimited by `\n` (MUST NOT contain embedded unescaped newlines). `stdin` (`fd 0`) receives Client messages; `stdout` (`fd 1`) emits **exclusively** JSON-RPC messages; `stderr` (`fd 2`) is reserved for structured logs.
2. **Streamable HTTP Unified Endpoint (`/mcp`)**:
   - Every Client message is an `HTTP POST` with `Accept: application/json, text/event-stream`.
   - Quick unary responses return `Content-Type: application/json` immediately (allowing completely stateless serverless deployments!). Long-running calls upgrade the response to `Content-Type: text/event-stream` to stream progress notifications before closing on the matching JSON-RPC `id` response.
   - Stateful servers issue a cryptographically random `Mcp-Session-Id` header on `InitializeResult`; subsequent requests echo `Mcp-Session-Id`, `MCP-Protocol-Version`, and optional SSE `Last-Event-ID` for stream resumption. `HTTP DELETE /mcp` explicitly terminates the session; `404 Not Found` tells the Client to re-initialize cleanly.
   - Local HTTP servers **MUST** validate the `Origin` header and **SHOULD** bind strictly to localhost (`127.0.0.1`, never `0.0.0.0`) to prevent **DNS rebinding** attacks from malicious browser tabs.
3. **OAuth 2.1 + RFC 9728 Protected Resource Metadata**: When an unauthenticated Client hits a remote MCP server, the server returns `401 Unauthorized` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.corp.example/.well-known/oauth-protected-resource"`. The Client fetches that metadata document to discover the Authorization Server, uses PKCE + `resource` indicators (RFC 8707; augmented in `2025-11-25` with **Client ID Metadata Documents / CIMD** as a simpler alternative to Dynamic Client Registration) to prevent token passthrough/confused-deputy attacks, and binds the token strictly to that MCP Server audience.

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Corrupts Stdio framing via print(), answers notifications
# (violating JSON-RPC 2.0), and crashes transport on domain errors.
def broken_stdio_loop(raw_line: str) -> str:
    print("DEBUG: received message")  # BUG 1: Writes non-JSON text to stdout (fd 1)!
    msg = json.loads(raw_line)
    # BUG 2: Notifications have no 'id'—replying to them breaks strict JSON-RPC peers!
    result = run_sql_query(msg["params"]["arguments"]["sql"])  # BUG 3: Uncaught SQL error -> -32603
    return json.dumps({"jsonrpc": "2.0", "id": msg.get("id"), "result": result})
```

```python
# 🟢 Production-Grade & Complete: Strict JSON-RPC 2.0 Stdio state machine with
# stderr-only logging, handshake barrier, notification silence, and isError recovery.
import io
import json
import sys
from typing import Dict, Optional, TextIO

PROTOCOL_VERSION = "2025-06-18"


class StdioMcpServer:
    def __init__(self, log_stream: TextIO = sys.stderr) -> None:
        self.state = "UNINITIALIZED"  # UNINITIALIZED -> INITIALIZING -> READY
        self.log_stream = log_stream

    def _log(self, message: str) -> None:
        # Always write diagnostics to stderr (fd 2), NEVER stdout (fd 1)
        self.log_stream.write(f"[mcp-server] {message}\n")

    def handle_line(self, raw_line: str) -> Optional[str]:
        try:
            request = json.loads(raw_line)
        except json.JSONDecodeError:
            return self._error(None, -32700, "Parse error: malformed JSON")
        if not isinstance(request, dict) or request.get("jsonrpc") != "2.0":
            return self._error(None, -32600, "Invalid Request: expected JSON-RPC 2.0 object")

        method = request.get("method", "")
        has_id = "id" in request
        request_id = request.get("id")
        self._log(f"state={self.state} method={method} id={request_id}")

        # JSON-RPC 2.0 notifications omit 'id' and MUST NOT produce a response frame
        if not has_id:
            if method == "notifications/initialized" and self.state == "INITIALIZING":
                self.state = "READY"
            return None

        if method == "initialize":
            if self.state != "UNINITIALIZED":
                return self._error(request_id, -32600, "Invalid Request: server already initialized")
            self.state = "INITIALIZING"
            return self._reply(
                request_id,
                {
                    "protocolVersion": PROTOCOL_VERSION,
                    "capabilities": {"tools": {"listChanged": False}},
                    "serverInfo": {"name": "ledger-mcp", "version": "1.0.0"},
                },
            )

        if self.state != "READY":
            # Note: In MCP, -32002 means 'Resource not found' (unlike LSP); use -32600 here!
            return self._error(request_id, -32600, "Invalid Request: server not initialized")

        if method == "tools/list":
            return self._reply(
                request_id,
                {
                    "tools": [
                        {
                            "name": "lookup_invoice",
                            "description": "Fetch invoice status by exact invoice_id (e.g. INV-104).",
                            "inputSchema": {
                                "type": "object",
                                "properties": {"invoice_id": {"type": "string"}},
                                "required": ["invoice_id"],
                            },
                        }
                    ]
                },
            )

        if method == "tools/call":
            params = request.get("params")
            if not isinstance(params, dict) or params.get("name") != "lookup_invoice":
                return self._error(request_id, -32602, "Invalid params: unknown tool")
            arguments = params.get("arguments")
            if not isinstance(arguments, dict) or not isinstance(arguments.get("invoice_id"), str):
                return self._error(request_id, -32602, "Invalid params: 'invoice_id' must be a string")
            invoice_id = arguments["invoice_id"]
            if not invoice_id.startswith("INV-"):
                # Domain error -> normal JSON-RPC result with isError=True so LLM self-corrects!
                return self._reply(
                    request_id,
                    {
                        "content": [
                            {
                                "type": "text",
                                "text": f"Invalid invoice_id '{invoice_id}'. Expected prefix 'INV-' (e.g. INV-104).",
                            }
                        ],
                        "isError": True,
                    },
                )
            return self._reply(
                request_id,
                {
                    "content": [{"type": "text", "text": f"Invoice {invoice_id}: PAID ($4,200.00)"}],
                    "isError": False,
                },
            )

        return self._error(request_id, -32601, f"Method not found: {method}")

    @staticmethod
    def _reply(request_id: object, result: Dict[str, object]) -> str:
        return json.dumps({"jsonrpc": "2.0", "id": request_id, "result": result}, separators=(",", ":"))

    @staticmethod
    def _error(request_id: object, code: int, message: str) -> str:
        return json.dumps(
            {"jsonrpc": "2.0", "id": request_id, "error": {"code": code, "message": message}},
            separators=(",", ":"),
        )


if __name__ == "__main__":
    stderr_capture = io.StringIO()
    server = StdioMcpServer(log_stream=stderr_capture)

    bad_json = json.loads(server.handle_line("{corrupted") or "{}")
    assert bad_json["error"]["code"] == -32700

    premature = json.loads(server.handle_line('{"jsonrpc":"2.0","id":0,"method":"tools/list"}') or "{}")
    assert premature["error"]["code"] == -32600

    init_resp = json.loads(server.handle_line('{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}') or "{}")
    assert init_resp["result"]["protocolVersion"] == PROTOCOL_VERSION

    notif_resp = server.handle_line('{"jsonrpc":"2.0","method":"notifications/initialized"}')
    assert notif_resp is None and server.state == "READY"

    dup_init = json.loads(server.handle_line('{"jsonrpc":"2.0","id":9,"method":"initialize","params":{}}') or "{}")
    assert dup_init["error"]["code"] == -32600

    wrong_type = json.loads(
        server.handle_line(
            '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"lookup_invoice","arguments":{"invoice_id":104}}}'
        )
        or "{}"
    )
    assert wrong_type["error"]["code"] == -32602

    bad_arg = json.loads(
        server.handle_line(
            '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_invoice","arguments":{"invoice_id":"104"}}}'
        )
        or "{}"
    )
    assert bad_arg["result"]["isError"] is True

    good_arg = json.loads(
        server.handle_line(
            '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_invoice","arguments":{"invoice_id":"INV-104"}}}'
        )
        or "{}"
    )
    assert good_arg["result"]["isError"] is False
    assert "[mcp-server]" in stderr_capture.getvalue()
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Follow the exact wire frames processed by `StdioMcpServer` above:

| Step | Client Frame (`stdin`) | `self.state` Transition | `stdout` Frame Emitted | `stderr` Side Channel | Protocol Rule Verified |
|---:|---|---|---|---|---|
| 0 | `{corrupted` | `UNINITIALIZED → UNINITIALIZED` | `{"id":null,"error":{"code":-32700,...}}` | — | Catches malformed JSON via `-32700 Parse error` |
| 1 | `{"id":0,"method":"tools/list"}` | `UNINITIALIZED → UNINITIALIZED` | `{"id":0,"error":{"code":-32600,...}}` | Logs `state=UNINITIALIZED` | Rejects pre-handshake calls (`-32600`; `-32002` is MCP Resource not found) |
| 2 | `{"id":1,"method":"initialize"}` | `UNINITIALIZED → INITIALIZING` | `{"id":1,"result":{"protocolVersion":"2025-06-18",...}}` | Logs `state=UNINITIALIZED` | Negotiates protocol version & capabilities |
| 3 | `{"method":"notifications/initialized"}` | `INITIALIZING → READY` | **None** (`None` — silent) | Logs `state=INITIALIZING` | Notifications omit `id` and never emit a reply |
| 4 | `{"id":2,"method":"tools/call",...,104}` | `READY → READY` | `{"id":2,"error":{"code":-32602,...}}` | Logs `state=READY` | Non-string schema violation rejected with `-32602` |
| 5 | `{"id":3,"method":"tools/call",..."104"}` | `READY → READY` | `{"id":3,"result":{"isError":true,...}}` | Logs `state=READY` | Domain validation hint returned to LLM, not `-32603` |
| 6 | `{"id":4,"method":"tools/call",..."INV-104"}` | `READY → READY` | `{"id":4,"result":{"isError":false,...}}` | Logs `state=READY` | LLM self-corrects format and completes call |

### 8 · ⚠️ Caveats & production gotchas
- **Third-party SDK stdout pollution in Stdio:** Libraries like `dotenv`, CLI progress bars (`tqdm`), or JVM/Node startup banners often print to `stdout` on import. Redirect `sys.stdout` to `sys.stderr` during startup imports or configure logging handlers explicitly to `stderr` before importing dependencies.
- **Token Passthrough Anti-Pattern (Confused Deputy):** An MCP Server MUST NEVER accept a broad upstream token minted for another audience and blindly forward it to downstream APIs without Audience (`aud` / RFC 8707 `resource`) validation—otherwise a rogue client can trick the MCP server into abusing its own ambient privileges (detailed further in [10 · Security, Guardrails & Enterprise Governance](10-security-guardrails-and-enterprise-governance.md)).
- **Orphaned Stdio zombie processes:** If an IDE host crashes without closing `stdin` (`EOF`) or sending `SIGTERM`, poorly written Stdio servers spin indefinitely. Always exit cleanly when `sys.stdin.readline()` returns `""` (`EOF`).

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"MCP requires Server-Sent Events (SSE) for every remote server."* | Under **Streamable HTTP** (`2025-03-26+`), SSE is completely **optional**. A remote MCP server can return standard `application/json` on `POST /mcp` and run statelessly on AWS Lambda or Cloudflare Workers. |
| *"Stdio MCP is insecure because it has no OAuth 2.1."* | Stdio inherits local OS process credentials and pipe isolation from the parent Host process; OAuth 2.1 is specifically designed for **HTTP-transport** cross-network boundaries. |
| *"JSON-RPC batching guarantees parallel tool execution."* | MCP **`2025-06-18` explicitly removed JSON-RPC batching** (which had been introduced briefly in `2025-03-26`); concurrent requests are sent as independent JSON-RPC messages over the session, and `2025-11-25` introduced explicit async `Tasks` for long-running work. |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use `Stdio` when:** Shipping developer tools that need fast local file/git/CLI access on a single user's machine with zero port binding or cloud infrastructure.
- **✅ Use `Streamable HTTP` when:** Deploying centralized enterprise connectors (Snowflake, Jira, PagerDuty) behind corporate SSO, audit logging, and zero-local-install policies.
- **🚫 Avoid `Stdio` when:** Non-technical end users would have to install Python/`uv`/Node.js locally just to run a chat connector.
- **⚖️ What you pay:** With `Stdio`, local runtime distribution headaches (`npx`/`uvx` version drift); with `Streamable HTTP`, OAuth 2.1 DCR/CIMD setup, session sticky routing (if stateful), and proxy timeout tuning.

| Requirement | Choose `Stdio` | Choose `Streamable HTTP` |
|---|---|---|
| Reads uncommitted local workspace files | ✅ Native local filesystem access | ❌ Cannot see laptop disk |
| Multi-tenant SaaS connector with centralized audit logs | ❌ Runs unmanaged on user laptops | ✅ Single hardened gateway + OAuth 2.1 |
| Zero-ops deployment behind serverless API Gateway | ❌ Needs persistent OS process | ✅ Stateless `POST /mcp → application/json` |

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Pipe raw newline-delimited frames directly into a local server while splitting `stdout` and `stderr` to confirm zero `stdout` corruption:
  ```bash
  printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}\n' \
    | python my_server.py 1>rpc_stdout.jsonl 2>server_stderr.log
  ```
- **Primary references:**
  - [MCP Specification (2025-06-18) — Transports (`stdio` & Streamable HTTP)](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports) — defines newline framing, unified HTTP `POST`/`GET`, `Mcp-Session-Id`, and `Origin` checks.
  - [MCP Authorization Specification & RFC 9728](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) — OAuth 2.1 + Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)).
  - [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification) — request, notification (`id` omitted), and error code semantics.

---

## Agent-Ergonomic Tool Design & Progressive Disclosure

### 1 · In one line
`🟢 Do this` Replace chatty 1:1 REST wrappers with **coarse, poka-yoke ACI tools**, and eliminate upfront schema bloat (`30,000+` wasted prefix tokens) using **Dynamic Tool Search**, **Code Mode**, and **3-tier `SKILL.md` progressive disclosure**.

### 2 · 🌍 Real-world analogy
> Giving an agent 85 granular REST-mirror tools (`get_user_id`, `get_org_id`, `list_team_ids`, `get_project_by_team_id`...) is like forcing a **blindfolded chef** to memorize every individual screw part number in a warehouse catalog before boiling pasta. **Poka-yoke ACI design** hands the chef a labeled pasta pot with safety handles that only attach one way; **Code Mode** lets the chef write one 6-line recipe script that executes inside the kitchen without shouting across the pass after every stir; and **`SKILL.md` progressive disclosure** keeps a 1-line index of cuisines on the wall, opening the 10-page pastry binder *only* when someone orders croissants.

### 3 · The problem it solves
Teams routinely run an OpenAPI-to-MCP generator over their internal Swagger specs, mount 5 servers totaling `100+` tools, and wonder why latency triples while accuracy collapses.

| Naive / Legacy approach | What it actually cost you in production |
|---|---|
| **Mounting 80+ auto-generated REST tools eagerly** | At `~420 tokens` per JSON Schema + description, `80` tools burn **`33,600` input tokens** before the user types a word—and overlapping tool names (`list_issues` vs. `search_tickets` vs. `get_project_items`) confuse tool selection. |
| **Chatty multi-hop ID resolution in the LLM loop** | Resolving `email → user_uuid → team_uuid → active_incidents` takes `4` sequential LLM inference turns, copying massive intermediate JSON arrays into permanent conversation history at every step. |
| **Dumping procedural playbooks into `CLAUDE.md` / system prompt** | Putting 12 full runbooks (`25,000 tokens`) in the static prompt dilutes instruction-following across unrelated tasks and wastes context window capacity. |

### 4 · Why it was designed this way (forcing constraint & invariant)
- **The forcing constraint:** Transformer attention over long tool catalogs degrades as semantically similar schemas accumulate, while every intermediate `tool_result` appended to `messages[]` is **re-read and billed on every subsequent turn** of the agent loop (`O(turns²)` cumulative token read when uncached or post-mutation).
- **The invariant:** **Only capability *routing metadata* belongs unconditionally in the base prompt; full JSON Schemas, reference manuals, and intermediate loop state must be hydrated on demand or executed outside the LLM context window.**
- **Why Code Mode & Skills preserve this invariant:**
  1. **Poka-yoke ACI**: Consolidating N+1 lookup chains into intent-aligned tools (`find_customer_open_incidents(customer_email, max_results=10, response_format="concise")`) accepts human-meaningful identifiers, caps payload size, and returns actionable recovery instructions on error.
  2. **Dynamic Tool Search (`defer_loading: true`)**: Keeps only a `search_tools` meta-tool in context; matching 3 tools hydrates `~1,260` tokens instead of `33,600` (reported by Anthropic Engineering to cut tool-context overhead by `>85%` while improving Opus/Sonnet tool accuracy on large libraries).
  3. **Code Mode (Cloudflare V8 Isolates / Anthropic Containerized Programmatic Tool Calling)**: Compiles MCP tool schemas into typed SDK bindings—TypeScript executed in **Cloudflare Worker V8 isolates**, or Python executed in **Anthropic's sandboxed code-execution container**; the LLM writes **one short script** (`for` loops, joins, filters) that returns *only the final 10-line summary* to `messages[]`!
  4. **Agent Skills (`SKILL.md` 3-Tier Loading)**:
     - **Tier 1 (Catalog — always loaded)**: `~50–100 tokens` per skill (`name` + trigger `description` from YAML frontmatter).
     - **Tier 2 (Playbook — loaded on match)**: Full `SKILL.md` instructions (< 500 lines) read into context only when invoked.
     - **Tier 3 (Assets & Scripts — zero-code-token execution)**: `references/*.md` read selectively and `scripts/validate.py` executed via shell so only `stdout` enters context!

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    U["User Task Arrives"] --> T1["Tier 1 Base Context (~1.5K tok)<br/>Core Tools + Skill YAML Catalog + search_tools"]
    T1 --> DEC{"Which execution path?"}
    DEC -->|"Domain workflow matched"| SK["Tier 2: Load SKILL.md Playbook<br/>Tier 3: Run scripts/*.py in Shell"]
    DEC -->|"External connector needed"| TS["Dynamic Tool Search<br/>Hydrate 3 of 80 MCP Schemas"]
    DEC -->|"Multi-step API join/loop"| CM["Code Mode Sandbox<br/>LLM writes typed TS/Py script"]
    SK --> OUT["Compact Summary Enters messages Array"]
    TS --> OUT
    CM --> OUT
```

#### Architectural Decision Matrix: MCP Server vs. CLI Tool vs. `SKILL.md` vs. Direct SDK
This is one of the highest-leverage architectural decisions an FDE makes in client engagements:

| Dimension | **MCP Server** | **CLI Tool (`gh`, `kubectl`, `jq`)** | **Agent Skill (`SKILL.md` + `scripts/`)** | **Direct SDK Code (Workflow)** |
|---|---|---|---|---|
| **Primary strength** | Cross-host reuse, remote OAuth 2.1 tenancy, structured UI consent & elicitation | Zero context-schema cost (frontier models already know `git`/`gh`/`kubectl` flags + `--help`), UNIX pipe composability (`\| jq`) | Teaches domain workflows, organizational rules, & deterministic helper scripts via progressive disclosure | Deterministic latency (`<50 ms`), strict transactions, compile-time type safety, zero LLM tax |
| **Token cost at idle** | **High** (`~300–500 tok/tool`) unless gated behind `defer_loading` / Tool Search | **Near zero** (uses existing `bash` tool already in coding harnesses) | **Tiny** (`~60 tok/skill` YAML frontmatter until triggered) | **Zero** (runs outside LLM context entirely) |
| **Auth & isolation** | Per-user OAuth 2.1 tokens on remote HTTP gateway; no shell needed | Relies on local credential helpers / `env` or sandbox egress proxy | Inherits host tools (MCP + CLI); bundles scripts, not network auth | Backend service IAM / workload identity |
| **Choose this when...** | Non-shell hosts (web chat, mobile, enterprise SaaS) or multi-tenant governance must share governed tools | Agent already runs in a sandboxed coding harness and a mature, scriptable CLI exists | Codifying *how* your team runs migrations, PR reviews, incident triage, or doc audits | Control flow is known ahead of time (see [02 · Workflows vs. Agents & Orchestration Patterns](02-workflows-vs-agents-and-orchestration-patterns.md)) |

### 6 · 💻 Concrete Example
```python
# fragment
# 🔴 Buggy / Naive: Eagerly injects 80+ raw CRUD schemas into every prompt, forces
# UUID guesswork, and dumps unbounded 50,000-token rows into conversation history.
RAW_OPENAPI_TOOLS = [
    {"name": f"rest_endpoint_{idx}", "schema": {"type": "object", "description": "x" * 1500}}
    for idx in range(80)
]  # Burns >30,000 tokens on Turn 1 before doing any useful work!
```

```python
# 🟢 Production-Grade & Complete: Progressive Tool Registry with deferred schema
# hydration (search_tools) + poka-yoke bounded output formatting.
from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class DeferredTool:
    name: str
    summary: str
    keywords: List[str]
    full_schema_tokens: int
    full_schema: Dict[str, object]


class ProgressiveToolRegistry:
    def __init__(self, tools: List[DeferredTool], search_tool_tokens: int = 180) -> None:
        self._tools = {tool.name: tool for tool in tools}
        self._hydrated_names: List[str] = []
        self._search_tool_tokens = search_tool_tokens

    def eager_baseline_tokens(self) -> int:
        return sum(tool.full_schema_tokens for tool in self._tools.values())

    def active_prompt_tokens(self, catalog_tokens_per_tool: int = 18) -> int:
        # 🟡 Approximate (~18 tok/entry illustrative compact index) + search_tools + hydrated schemas
        catalog_cost = len(self._tools) * catalog_tokens_per_tool
        hydrated_cost = sum(self._tools[name].full_schema_tokens for name in self._hydrated_names)
        return self._search_tool_tokens + catalog_cost + hydrated_cost

    def search_and_hydrate(self, query: str, top_limit: int = 3) -> List[Dict[str, object]]:
        query_terms = {term.lower() for term in query.split() if term.strip()}
        scored: List[tuple[int, str]] = []
        for tool in self._tools.values():
            haystack = {kw.lower() for kw in tool.keywords} | set(tool.name.lower().split("_"))
            overlap = len(query_terms & haystack)
            if overlap > 0:
                scored.append((overlap, tool.name))
        scored.sort(key=lambda pair: (-pair[0], pair[1]))
        selected = [name for _, name in scored[:top_limit]]
        for name in selected:
            if name not in self._hydrated_names:
                self._hydrated_names.append(name)
        return [self._tools[name].full_schema for name in selected]


def format_poka_yoke_rows(rows: List[str], max_rows: int = 3) -> str:
    # Poka-yoke response guard: never flood messages[] with unbounded result sets
    shown = rows[:max_rows]
    body = "\n".join(shown)
    if len(rows) > max_rows:
        omitted = len(rows) - max_rows
        return (
            f"{body}\n... ({omitted} rows omitted; refine filter or pass cursor='{max_rows}' "
            f"to fetch the next page)."
        )
    return body


if __name__ == "__main__":
    catalog = [
        DeferredTool(
            name=f"erp_module_{index}_action",
            summary="Internal ERP endpoint",
            keywords=["erp", f"mod{index}"],
            full_schema_tokens=420,
            full_schema={"name": f"erp_module_{index}_action"},
        )
        for index in range(77)
    ] + [
        DeferredTool("pagerduty_triage_incident", "Fetch incident + timeline", ["incident", "oncall", "pagerduty"], 420, {"name": "pagerduty_triage_incident"}),
        DeferredTool("pagerduty_ack_incident", "Acknowledge active incident", ["incident", "ack", "pagerduty"], 420, {"name": "pagerduty_ack_incident"}),
        DeferredTool("sentry_recent_regressions", "List top crash regressions", ["incident", "sentry", "crash"], 420, {"name": "sentry_recent_regressions"}),
    ]

    registry = ProgressiveToolRegistry(catalog)
    assert registry.eager_baseline_tokens() == 33600
    assert registry.active_prompt_tokens() == 1620  # 180 + (80 * 18)

    matched = registry.search_and_hydrate("pagerduty incident crash", top_limit=3)
    assert len(matched) == 3
    assert registry.active_prompt_tokens() == 2880  # 1620 + (3 * 420) -> 91.4% savings!

    truncated = format_poka_yoke_rows(["row1", "row2", "row3", "row4", "row5"], max_rows=3)
    assert "cursor='3'" in truncated
```

### 7 · 🔍 Step-by-Step Dry Run / State Trace
Compare eager mounting vs. `ProgressiveToolRegistry` (`🟡 Approximate` `~18 tok/tool` compact index, `420 tok/schema` full definition) across an 80-tool suite:

| Step | Event | Eager Tool Mounting | Progressive Disclosure (`ProgressiveToolRegistry`) | Token Delta & Invariant Preserved |
|---:|---|---:|---:|---|
| 0 | Session initialized (`80` registered tools) | `80 × 420 = 33,600 tok` | `180 + (80 × 18) = 1,620 tok` | **`-95.2%`** idle prefix cost on non-tool turns |
| 1 | User asks *"Triage active PagerDuty crash incident"* | `33,600 tok` (model scans all 80 schemas) | Model calls `search_tools("pagerduty incident crash")` | Matches exact `3` incident/crash schemas |
| 2 | Hydrate top-3 matching schemas | `33,600 tok` | `1,620 + (3 × 420) = 2,880 tok` | **`-91.4%`** tool-prefix footprint (`30,720 tok` saved!) |
| 3 | Tool returns `5` matching log rows (`max_rows=3`) | Unbounded dump risks context overflow | Emits `3` rows + explicit `cursor='3'` instruction | Prevents accidental `messages[]` context blowout |

### 8 · ⚠️ Caveats & production gotchas
- **Breaking prompt KV-cache by mutating the system prefix mid-session:** If dynamically hydrated tool definitions are inserted into the *top* of `system` or `tools[]` on Turn 4, you invalidate the cached KV prefix of Turns 1–3! Either append discovered tool definitions in later tool-result messages or rely on native provider `defer_loading` support that preserves prefix cache keys.
- **Over-consolidating mega-tools with 25 optional parameters:** Poka-yoke consolidation means grouping *one cohesive job* (`triage_incident`), not creating a single `god_tool(service, action, payload_json_string)` whose untyped JSON-in-JSON string defeats constrained decoding.
- **Stuffing `SKILL.md` with encyclopedia chapters:** Keep `SKILL.md` under `~500` lines of crisp workflow rules and move heavy tables or templates into `references/` files loaded only when needed.

### 9 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| *"MCP makes CLI tools (`gh`, `kubectl`) and `SKILL.md` obsolete."* | They are **complementary layers**: in coding agents with bash sandboxes, `gh pr view --json` is often faster and more token-efficient than a GitHub MCP server, while `SKILL.md` teaches the agent *your team's PR checklist* on top of either tool. |
| *"Better tool descriptions mean longer tool descriptions."* | Verbose 800-word descriptions across 40 tools bloat attention; crisp **parameter examples**, **strict enums**, and **actionable error messages** (`isError: true` hints) outperform walls of prose. |
| *"Code Mode is either a free RCE hole or a magic prompt-injection shield."* | Neither extreme is true: Code Mode runs inside a **memory-capped V8 isolate (Cloudflare) or code container (Anthropic)** whose *only* outbound capabilities are the session's authorized MCP stubs (shrinking OS/network blast radius), **but prompt-injected code can still invoke those authorized stubs with attacker-chosen arguments**—so per-tool auth scopes and human consent on mutating bindings remain mandatory! |

### 10 · ✅/❌ Pros, cons & when to use / avoid
- **✅ Use Poka-yoke ACI + `SKILL.md` + Tool Search when:** Your tool catalog exceeds **`15–20` tools**, tools share overlapping verbs, or multi-step data transformations pollute conversation history.
- **🚫 Avoid Dynamic Tool Search when:** Your agent only has `4–8` core tools—eagerly mounting 6 well-crafted tools (`~2,000` cacheable prefix tokens) saves an extra search round-trip turn!
- **⚖️ What you pay:** `1` extra discovery step on the first turn a deferred tool or `SKILL.md` is loaded, plus maintaining concise trigger keywords/descriptions so discovery never misses.

### 11 · 🔍 How to observe it & 📚 Primary references
- **Verify it yourself:** Measure the exact token footprint of your `tools[]` payload before shipping any MCP connector:
  ```bash
  npx @modelcontextprotocol/inspector --cli python my_server.py --method tools/list | wc -c
  # Divide byte count by ~4 for rough token baseline; trigger Tool Search / consolidation above ~8,000 tokens!
  ```
- **Primary references:**
  - [Anthropic Engineering — Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents) — poka-yoke tool consolidation, semantic identifiers, `response_format` enums, and actionable error messages.
  - [Anthropic Engineering — Advanced tool use (`Tool Search Tool` & `Programmatic Tool Calling`)](https://www.anthropic.com/engineering/advanced-tool-use) — `defer_loading` architecture and context-window savings benchmarks.
  - [Cloudflare Blog — Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/) — compiling MCP schemas into typed TypeScript APIs executed inside isolated Workers.
  - [Agent Skills Open Specification (`SKILL.md`)](https://agentskills.io/specification) — 3-tier progressive disclosure format (`YAML frontmatter → SKILL.md → scripts/ & references/`).

---

## 🧩 Design patterns in play

Tags: ✅ canonical · 🟡 approximate · 🔴 commonly claimed but incorrect.

```mermaid
flowchart LR
    HOST["MCP Host"] -->|"Adapter (N+M)"| CLIENT["1:1 MCP Client"]
    CLIENT -->|"JSON-RPC Mediator"| SERVER["MCP Server"]
    HOST -->|"Virtual Proxy (defer_loading)"| CATALOG["SKILL.md / Tool Search"]
```

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| **MCP Client ↔ Server Schema Boundary** | ✅ **Adapter** | Translates heterogeneous backend APIs (SQL, GraphQL, gRPC, POSIX files) into one uniform JSON-RPC 2.0 `tools/call` and `resources/read` contract (`N × M → N + M`). | **Target interface** = MCP JSON-RPC spec; **Adapter** = MCP Server handler; **Adaptee** = Snowflake / Jira / Git backend; **Client** = Host's 1:1 `McpClient`. |
| **`SKILL.md` & `defer_loading` Tool Search** | ✅ **Virtual Proxy (Lazy Loading)** | Keeps lightweight metadata surrogates in the base prompt and materializes expensive schemas or Markdown instructions only when accessed. | **Subject** = full `SKILL.md` or 500-token `inputSchema`; **Proxy** = 60-token frontmatter / tool catalog entry; **Client** = LLM loop. |
| **Host `Sampling` & `Elicitation` Router** | ✅ **Mediator** | Prevents `M` servers from holding LLM keys or talking directly to UI widgets or sibling servers; all cross-cutting interactions route through the Host coordinator. | **Mediator** = MCP Host consent & model router; **Colleagues** = isolated MCP Servers requesting `sampling/createMessage` or `elicitation/create`. |
| **Cloudflare Code Mode / Programmatic Calling** | 🟡 **Interpreter / Remote Facade** | Collapses chatty fine-grained RPC round-trips into one coarse script shipped to a sandboxed execution boundary. | **Script** = LLM-generated TypeScript/Python block; **Sandbox Worker** = execution engine; **Typed MCP bindings** = local stubs forwarding authorized calls. |
| **MCP Server as "Microservice Mesh"** | 🔴 **Not** a service-to-service mesh | MCP is an **agent-context protocol**, not a high-throughput east-west RPC bus like gRPC/Envoy; Servers do not discover or call peer Servers directly. | East-west backend workflows belong in deterministic service code (see [02 · Workflows vs. Agents & Orchestration Patterns](02-workflows-vs-agents-and-orchestration-patterns.md)). |

---

## 🎤 Senior-level & FDE interview questions

1. **A client auto-generated 110 MCP tools from their internal OpenAPI spec. Tool accuracy dropped to 58% and P95 latency doubled. How do you fix it in one week?**
   First, measure `tools/list` token bloat (~45K+ tokens). Group operations by **user/agent job-to-be-done** rather than REST table endpoints—collapsing multi-step UUID lookup chains into `10–15` coarse, intent-oriented tools that accept human-readable keys (`email`, `repo_slug`) and offer a `response_format: "concise" | "detailed"` enum. For remaining long-tail administrative tools, enable **Dynamic Tool Search (`defer_loading`)** so schemas load on demand rather than polluting every turn.

2. **Why did adding a single `logging.basicConfig()` or `print()` in a Python local MCP server break Claude Code / Cursor immediately?**
   `Stdio` transport uses `stdout` (`fd 1`) as the raw framing wire for newline-delimited JSON-RPC 2.0 messages. Any non-JSON text written to `stdout` corrupts message framing and causes the Client's JSON parser to abort the session. Configure `logging.basicConfig(stream=sys.stderr)` and ensure startup imports never write to `stdout`.

3. **Contrast `Tools`, `Resources`, and `Prompts` in MCP. Why not model all three as `Tools`?**
   The split encodes **who holds execution authority**: `Prompts` are **user-triggered** templates (slash commands), `Resources` are **application-managed** read-only URI context attached deterministically without an extra model round-trip, and `Tools` are **model-invoked** functions that may perform mutations and require Host consent gates. Modeling everything as `Tools` wastes inference turns fetching static context and blurs security boundaries between passive reading and active side effects.

4. **Why did MCP replace the `2024-11-05` `HTTP+SSE` transport with `Streamable HTTP`, and how does session state work now?**
   Legacy `HTTP+SSE` required two separate endpoints—a permanently open `GET /sse` stream just to obtain a session `POST` endpoint—which broke serverless runtimes and timed out behind enterprise L7 load balancers. `Streamable HTTP` unifies communication onto a single `/mcp` endpoint: every request is an `HTTP POST` that can return immediate `application/json` (enabling pure stateless serverless servers) or upgrade to `text/event-stream` when streaming progress, using `Mcp-Session-Id` for optional stateful affinity and `Last-Event-ID` for stream resumption.

5. **When should a domain error return JSON-RPC `error: { code: -32602 }` vs. `result: { content: [...], isError: true }`?**
   Use JSON-RPC protocol `error` codes (`-32700` parse error, `-32600` invalid/pre-init request, `-32601` unknown method, `-32602` structural parameter mismatch, or MCP-reserved `-32002` when a `resources/read` URI does not exist) for **protocol/contract faults**. Use `result` with `isError: true` and an actionable remediation message for **recoverable tool execution/domain failures** (invalid SQL column, 404 branch name, rate limit) so the Host injects the error text into `tool_result` and lets the LLM self-correct on the next turn.

6. **When would you recommend building a CLI + `SKILL.md` instead of an MCP Server?**
   When the target agent already operates inside a coding harness with a secure bash sandbox (Claude Code, GitHub Copilot CLI, Codex CLI) and interacts with developer infrastructure (`git`, `gh`, `kubectl`, `terraform`). Frontier models already have deep pretraining priors on standard CLIs, zero tool-schema tokens are spent at idle, UNIX pipes (`| jq`) filter output outside context, and a 150-line `SKILL.md` teaches org-specific conventions in minutes without deploying or patching a server. Build an **MCP Server** when non-shell hosts (web chat, Slack, mobile) or multi-tenant OAuth 2.1 governance need the capability.

7. **Explain Cloudflare's "Code Mode" / Anthropic's "Programmatic Tool Calling." Which mathematical bottleneck of standard tool loops does it eliminate?**
   In standard tool calling, fetching 200 tickets, checking deployment status for each, and filtering to P1s requires dozens of sequential LLM turns and appends every raw JSON response into `messages[]`. Code Mode compiles MCP schemas into typed SDK bindings and asks the LLM to write **one short program** (`async/await` + loops + filters) executed in an isolated sandbox; only the final filtered `stdout`/return value enters the LLM context—eliminating intermediate inference round-trips and `O(N)` context pollution.

8. **What is the "Confused Deputy / Token Passthrough" vulnerability in remote MCP servers, and how does RFC 9728 + RFC 8707 prevent it?**
   If an MCP Server blindly accepts an OAuth bearer token minted for a broad audience (e.g., an enterprise Graph API token) or uses its own static admin service account on behalf of unverified callers, an attacker or compromised client can abuse privileges it should not hold. MCP's authorization spec requires OAuth 2.1 with **Protected Resource Metadata (RFC 9728)** and **Resource Indicators (RFC 8707)** so tokens are cryptographically audience-bound (`aud`) to that specific MCP Server URI, and downstream calls use explicit On-Behalf-Of (OBO) or scoped user tokens.

9. **How does MCP `Sampling` work, and what guardrail should the Host enforce before honoring `sampling/createMessage`?**
   `Sampling` reverses request direction: the **Server** sends `sampling/createMessage` to the **Client/Host** so the Server can leverage LLM intelligence without holding API keys. Per the MCP specification, Hosts **SHOULD** keep a human in the loop with visibility to review/edit/reject sampled prompts and completions—and in production enterprise hosts, enforce explicit human approval for untrusted servers, restrict or scope tool access on sampled calls (`2025-11-25` sampling tools), and cap token/recursion depth.

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Never write logs, banners, or `print()` output to `stdout` (`fd 1`) in a `Stdio` MCP server; route all diagnostics exclusively to `stderr` (`fd 2`).
- [ ] **Hard rule:** Validate the `Origin` header on every local HTTP MCP request (`MUST` in spec) and bind local listeners to `127.0.0.1` rather than `0.0.0.0` (`SHOULD` in spec, mandatory in zero-trust practice) to block browser DNS rebinding.
- [ ] **Hard rule:** Enforce the JSON-RPC handshake barrier (`initialize` → `InitializeResult` → `notifications/initialized`, rejecting premature or duplicate `initialize` calls with `-32600`) and never emit responses for notifications (`id` omitted).
- [ ] **Hard rule:** Return recoverable tool execution failures as `result: { content: [...], isError: true }` with concrete remediation hints—reserve JSON-RPC `error` objects (`-32700`, `-32600`, `-32601`, `-32602`, and MCP `-32002` resource-not-found) for protocol/schema violations.
- [ ] **Hard rule:** Treat `ToolAnnotations` (`readOnlyHint`, `destructiveHint`) from third-party or remote servers as untrusted hints; always require Host human consent for destructive or external-world side effects.
- [ ] **Hard rule:** Validate OAuth 2.1 `aud` / RFC 8707 `resource` claims on remote `Streamable HTTP` servers and forbid raw upstream token passthrough.
- [ ] **Hard rule:** Cap every tool output payload (row limits, byte budgets, `response_format="concise"` defaults, and explicit pagination cursors) so one call cannot blow out the context window.
- [ ] **Hard rule:** Enforce server-side Client `Roots` path containment—combining lexical `..` segment rejection with OS-level `Path.resolve().is_relative_to(root.resolve())` canonicalization on real filesystems so symlinks cannot escape workspace roots.
- [ ] **Judgement call:** Consolidate chatty N+1 CRUD endpoints into `5–15` intent-aligned, poka-yoke tools that accept semantic domain identifiers (`repo_name`, `customer_email`) instead of opaque internal UUIDs.
- [ ] **Judgement call:** Enable **Dynamic Tool Search (`defer_loading`)** once active tool definitions exceed `~15–20` tools or `~8,000` prefix tokens, preserving prompt KV-cache stability when hydrating schemas.
- [ ] **Judgement call:** Prefer a **CLI + `SKILL.md`** over a custom MCP server when the agent runs in a sandboxed coding harness and mature CLIs (`gh`, `kubectl`, `aws`, `jq`) already exist.
- [ ] **Judgement call:** Keep `SKILL.md` files under `~500` lines; push reference tables into `references/*.md` and deterministic validation math into `scripts/*.py` so script source code never consumes context tokens.
- [ ] **Judgement call:** Use **Code Mode / Programmatic Tool Calling** when tasks chain `3+` sequential API calls, pagination loops, or cross-tool joins whose intermediate payloads the LLM does not need to reason over token-by-token.

---

**Previous:** [03 · Context Engineering, Compaction & Memory Architectures ←](03-context-engineering-and-memory-architectures.md) · **Index:** [README](README.md) · **Next:** [05 · Agentic RAG, Hybrid Search & Enterprise Grounding →](05-rag-agentic-search-and-enterprise-knowledge.md)

