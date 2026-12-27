# 04 · Model Context Protocol (MCP), Skills & Tool Design

Until now the invoice agent's tools have been Python functions in the same program. In a company, the invoice service belongs to one team, the issue tracker to another and the chat system to a third. You also have several AI applications that want all of them. This chapter is about connecting an agent to systems you did not write, and about designing tools a model can use well.

Those are two separate skills. A perfect connection carrying ninety confusing tools still makes a poor agent.

**In this chapter:**
[Move two tools into a server](#-beginner-mental-model--60-second-intuition) ·
[What MCP offers](#mcp-architecture--capability-primitives) ·
[The messages](#mcp-wire--transport-internals) ·
[Designing tools, skills and Code Mode](#agent-ergonomic-tool-design--progressive-disclosure) ·
[Definitions](#precise-definitions) ·
[Interview questions](#-senior-level--fde-interview-questions) ·
[Checklist](#-best-practices-checklist)

**Previous:** [03 · Context Engineering, Compaction & Memory Architectures ←](03-context-engineering-and-memory-architectures.md) · **Index:** [README](README.md) · **Next:** [05 · Agentic RAG, Hybrid Search & Enterprise Grounding →](05-rag-agentic-search-and-enterprise-knowledge.md)

> **Version note.** This chapter follows MCP revision **`2026-07-28`**, the current one on 27 December 2026. It changed the protocol substantially: the opening handshake and sessions are gone, and every request now stands alone. Many servers and articles still describe `2025-11-25` or earlier, so the differences are explained below.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Say four AI applications (an editor, a command-line tool, a chat bot and a web app) each need twelve company systems. If every pair needs its own connector, that is 4 × 12 = 48 pieces of code to maintain. If everyone agrees on one message format, each application implements it once and each system once: 4 + 12 = 16.

The **Model Context Protocol (MCP)** is that agreement. People compare it to USB-C, one plug for many devices. For an Android developer, Binder and AIDL are a closer relative: a client calls functions that live in another process, through a declared interface. The comparison is only partial, because MCP descriptions are read by a *model*, so their wording affects behaviour.

Three roles:

- The **host** is the AI application. It runs the agent loop and asks the user for permission.
- A **client** is the part of the host that talks to one server. A host with three servers has three clients.
- A **server** offers tools and data. It may be a program on your machine or a service on the network.

The model is not on this list. It never speaks MCP. The host fetches the tool list from the server, puts the descriptions in the prompt, and turns the model's tool calls into MCP requests.

### Compass: How to read this chapter if you're new

Run stage 4 and read its messages. Then read the section on tool design, which applies even if you never use MCP. Come back to the wire details when you build or debug a server.

### Stage 4 of the invoice agent: the tools move to their own process

First the server. It is written without a library, so that nothing is hidden.

Two helper functions need a word of explanation. `seal` turns some data into text that the client will hold for a while, and adds an **HMAC**: a signature made with a secret key. `unseal` checks it, so any change is detected. The data is signed and not hidden. Base64 only turns bytes into plain text, so anyone can read it. This demo makes a new key at each start, so a restart cancels pending questions.

Save it as `invoice_server.py`:

```python
"""Stage 4, server side: the two invoice tools over MCP 2026-07-28, stdio transport."""
import base64
import hashlib
import hmac
import json
import secrets
import sys
import time

from invoice_agent import INVOICES, get_invoice

VERSION = "2026-07-28"
META = "io.modelcontextprotocol/"
KEY = secrets.token_bytes(32)          # signs state that travels through the client
INVOICE_RATE, TODAY_RATE = 1.08, 1.10  # exchange rate when created, and now

ID_SCHEMA = {"type": "object", "properties": {"invoice_id": {"type": "string"}},
             "required": ["invoice_id"], "additionalProperties": False}
TOOLS = [
    {"name": "get_invoice", "description": "Read one invoice by its ID, for example INV-9042.",
     "inputSchema": ID_SCHEMA, "annotations": {"readOnlyHint": True}},
    {"name": "requeue_invoice", "description": "Put a failed invoice back in the processing queue.",
     "inputSchema": ID_SCHEMA, "annotations": {"readOnlyHint": False, "destructiveHint": False}},
]


class RpcError(Exception):
    def __init__(self, code, message, data=None):
        super().__init__(message)
        self.body = {"code": code, "message": message, **({"data": data} if data else {})}


def text_result(text, failed=False):
    return {"resultType": "complete", "content": [{"type": "text", "text": text}], "isError": failed}


def seal(state):
    raw = json.dumps(state, sort_keys=True).encode()
    return base64.urlsafe_b64encode(hmac.digest(KEY, raw, "sha256") + raw).decode()


def unseal(token):
    data = base64.urlsafe_b64decode(token)
    if not hmac.compare_digest(data[:32], hmac.digest(KEY, data[32:], "sha256")):
        raise ValueError("bad signature")
    return json.loads(data[32:])


def requeue(params, capabilities):
    invoice_id = params["arguments"]["invoice_id"]
    if invoice_id not in INVOICES:
        return text_result(f"No invoice called {invoice_id}.", failed=True)
    if "requestState" not in params:
        elicitation = capabilities.get("elicitation")
        if elicitation is None or (elicitation and "form" not in elicitation):   # {} means form
            raise RpcError(-32021, "Missing required client capability",
                           {"requiredCapabilities": {"elicitation": {"form": {}}}})
        question = {"mode": "form",
                    "message": f"The EUR rate moved from {INVOICE_RATE:.2f} to {TODAY_RATE:.2f}. Re-queue at the new rate?",
                    "requestedSchema": {"type": "object", "properties": {}}}
        return {"resultType": "input_required",
                "inputRequests": {"new_rate": {"method": "elicitation/create", "params": question}},
                "requestState": seal({"invoice_id": invoice_id, "rate": TODAY_RATE,
                                      "expires": time.time() + 300})}
    try:
        state = unseal(params["requestState"])
    except Exception:
        return text_result("The confirmation was not valid. Call the tool again.", failed=True)
    if state["invoice_id"] != invoice_id or state["expires"] < time.time():
        return text_result("The confirmation expired or belongs to another invoice.", failed=True)
    if params.get("inputResponses", {}).get("new_rate", {}).get("action") != "accept":
        return text_result("The person did not accept the new rate. Nothing was changed.", failed=True)
    INVOICES[invoice_id].update(status="QUEUED", rate=state["rate"])
    return text_result(f"QUEUED {invoice_id} at rate {state['rate']:.2f}")


def handle(method, params):
    meta = params.get("_meta", {})
    if not isinstance(meta, dict) or META + "protocolVersion" not in meta or META + "clientCapabilities" not in meta:
        raise RpcError(-32602, f"Missing _meta fields. This server speaks MCP {VERSION}.")
    if meta[META + "protocolVersion"] != VERSION:
        raise RpcError(-32022, "Unsupported protocol version",
                       {"supported": [VERSION], "requested": meta[META + "protocolVersion"]})
    if method == "server/discover":
        return {"resultType": "complete", "supportedVersions": [VERSION], "capabilities": {"tools": {}},
                "_meta": {META + "serverInfo": {"name": "invoices", "version": "1.0.0"}},
                "ttlMs": 3_600_000, "cacheScope": "public"}
    if method == "tools/list":
        return {"resultType": "complete", "tools": TOOLS, "ttlMs": 300_000, "cacheScope": "public"}
    if method == "tools/call":
        if params.get("name") not in {tool["name"] for tool in TOOLS}:
            raise RpcError(-32602, f"Unknown tool: {params.get('name')}")
        arguments = params.get("arguments", {})
        if not isinstance(arguments, dict):
            raise RpcError(-32602, "arguments must be an object")
        if set(arguments) != {"invoice_id"} or not isinstance(arguments["invoice_id"], str):
            return text_result("Send only invoice_id, as text such as INV-9042.", failed=True)
        if params["name"] == "requeue_invoice":
            return requeue(params, meta[META + "clientCapabilities"])
        try:
            return text_result(get_invoice(arguments))
        except KeyError as exc:
            return text_result(exc.args[0], failed=True)
    raise RpcError(-32601, f"Method not found: {method}")


def answer_line(line):
    try:
        message = json.loads(line)
    except json.JSONDecodeError:
        return {"jsonrpc": "2.0", "error": {"code": -32700, "message": "Parse error"}}
    if not isinstance(message, dict) or message.get("jsonrpc") != "2.0" or "method" not in message \
            or not isinstance(message.get("params", {}), dict):
        return {"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid request"}}
    if "id" not in message:
        return None                    # a notification never gets a reply
    reply = {"jsonrpc": "2.0", "id": message["id"]}
    try:
        return {**reply, "result": handle(message["method"], message.get("params", {}))}
    except RpcError as exc:
        return {**reply, "error": exc.body}
    except Exception as exc:               # one bad request must not stop the server
        print(f"internal error: {exc!r}", file=sys.stderr)
        return {**reply, "error": {"code": -32603, "message": "Internal error"}}


if __name__ == "__main__":
    print("invoice server ready", file=sys.stderr)   # logs go to stderr, never stdout
    for line in sys.stdin:                           # ends when the client closes the pipe
        reply = answer_line(line)
        if reply is not None:
            print(json.dumps(reply), flush=True)
```

Now the client. It starts the server as a child process, writes one JSON message per line to its standard input, and reads one per line from its standard output. The agent loop from chapter 00 is imported unchanged. Save it as `stage4_mcp_client.py`, and run it from the same folder:

```python
"""Stage 4, client side: start the server, turn its tools into agent tools, run the same loop."""
import json
import subprocess
import sys
import threading

from invoice_agent import run_agent, scripted_model

VERSION = "2026-07-28"
META = "io.modelcontextprotocol/"


class McpClient:
    def __init__(self, command, ask_person, timeout_seconds=10):
        self.process = subprocess.Popen(command, stdin=subprocess.PIPE, stdout=subprocess.PIPE,
                                        text=True, encoding="utf-8")
        self.ask_person = ask_person
        self.timeout_seconds = timeout_seconds
        self.last_id = 0

    def request(self, method, params=None):
        self.last_id += 1
        params = {**(params or {}), "_meta": {
            META + "protocolVersion": VERSION,
            META + "clientInfo": {"name": "invoice-agent", "version": "1.0.0"},
            META + "clientCapabilities": {"elicitation": {"form": {}}}}}
        message = {"jsonrpc": "2.0", "id": self.last_id, "method": method, "params": params}
        self.show("-->", message)
        self.process.stdin.write(json.dumps(message) + "\n")
        self.process.stdin.flush()
        reply = self.read_reply(self.last_id)
        self.show("<--", reply)
        if "error" in reply:
            raise RuntimeError(f"{reply['error']['code']}: {reply['error']['message']}")
        return reply["result"]

    def read_reply(self, request_id):
        timer = threading.Timer(self.timeout_seconds, self.process.kill)
        timer.start()                      # a silent server is stopped, which ends the loop below
        try:
            for line in self.process.stdout:
                message = json.loads(line)
                if message.get("id") == request_id:
                    return message         # anything else is a notification; skip it
        finally:
            timer.cancel()
        raise RuntimeError("the server stopped or did not answer in time")

    def call_tool(self, name, arguments, max_questions=3):
        params = {"name": name, "arguments": arguments}
        result = self.request("tools/call", params)
        for _ in range(max_questions):
            if result["resultType"] != "input_required":
                break
            answers = {key: self.ask_person(item["params"]["message"])
                       for key, item in result.get("inputRequests", {}).items()}
            retry = {**params, "inputResponses": answers}
            if "requestState" in result:
                retry["requestState"] = result["requestState"]
            result = self.request("tools/call", retry)
        if result["resultType"] != "complete":
            raise RuntimeError("the server kept asking questions")
        text = "\n".join(part["text"] for part in result["content"] if part["type"] == "text")
        if result.get("isError"):
            raise RuntimeError(text)
        return text

    def agent_tools(self):
        return {tool["name"]: {
            "description": tool["description"], "input_schema": tool["inputSchema"],
            # The hint is safe to trust only because we wrote this server ourselves.
            "changes_data": not tool.get("annotations", {}).get("readOnlyHint", False),
            "run": lambda args, name=tool["name"]: self.call_tool(name, args),
        } for tool in self.request("tools/list")["tools"]}

    def close(self):
        self.process.stdin.close()
        self.process.wait(timeout=5)

    @staticmethod
    def show(arrow, message):
        """Print each message without the repeated _meta block and the long signed state."""
        copy = json.loads(json.dumps(message))
        for part in ("params", "result"):
            copy.get(part, {}).pop("_meta", None)
            if "requestState" in copy.get(part, {}):
                copy[part]["requestState"] = copy[part]["requestState"][:8] + "..."
        print(arrow, json.dumps(copy))


if __name__ == "__main__":
    def ask_person(question):              # simulated: a real host shows a form and waits
        print("PERSON SEES:", question)
        return {"action": "accept", "content": {}}

    client = McpClient([sys.executable, "invoice_server.py"], ask_person)
    try:
        client.request("server/discover")
        answer, _ = run_agent("Why did invoice INV-9042 fail? Re-queue it if that is safe.",
                              scripted_model, client.agent_tools(), approve=lambda name, args: True)
    finally:
        client.close()
    print("ANSWER:", answer)
```

This is the actual conversation. The program hides two things to keep lines short: the `_meta` block described below, and most of the long `requestState` text. Here the tool list is shortened too.

```text
--> {"jsonrpc": "2.0", "id": 1, "method": "server/discover", "params": {}}
<-- {"jsonrpc": "2.0", "id": 1, "result": {"resultType": "complete", "supportedVersions": ["2026-07-28"], "capabilities": {"tools": {}}, "ttlMs": 3600000, "cacheScope": "public"}}
--> {"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}}
<-- {"jsonrpc": "2.0", "id": 2, "result": {"resultType": "complete", "tools": [{"name": "get_invoice", ...}, {"name": "requeue_invoice", ...}], "ttlMs": 300000, "cacheScope": "public"}}
--> {"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "get_invoice", "arguments": {"invoice_id": "INV-9042"}}}
<-- {"jsonrpc": "2.0", "id": 3, "result": {"resultType": "complete", "content": [{"type": "text", "text": "{\"tenant\": \"acme-corp\", \"amount_eur\": 1200, \"status\": \"FAILED\", \"error\": \"FX_TIMEOUT\"}"}], "isError": false}}
--> {"jsonrpc": "2.0", "id": 4, "method": "tools/call", "params": {"name": "requeue_invoice", "arguments": {"invoice_id": "INV-9042"}}}
<-- {"jsonrpc": "2.0", "id": 4, "result": {"resultType": "input_required", "inputRequests": {"new_rate": {"method": "elicitation/create", "params": {"mode": "form", "message": "The EUR rate moved from 1.08 to 1.10. Re-queue at the new rate?", "requestedSchema": {"type": "object", "properties": {}}}}}, "requestState": "I_puiWae..."}}
PERSON SEES: The EUR rate moved from 1.08 to 1.10. Re-queue at the new rate?
--> {"jsonrpc": "2.0", "id": 5, "method": "tools/call", "params": {"name": "requeue_invoice", "arguments": {"invoice_id": "INV-9042"}, "inputResponses": {"new_rate": {"action": "accept", "content": {}}}, "requestState": "I_puiWae..."}}
<-- {"jsonrpc": "2.0", "id": 5, "result": {"resultType": "complete", "content": [{"type": "text", "text": "QUEUED INV-9042 at rate 1.10"}], "isError": false}}
ANSWER: INV-9042 failed on a currency lookup timeout. It is queued again.
```

Follow it in order:

1. **Discover.** The client asks which protocol versions and features the server supports. This step is optional.
2. **List.** The client gets each tool's name, description and argument schema. These go into the model's prompt.
3. **Call.** The model asked for `get_invoice`; the host sent the request on.
4. **The server needs a person.** Only the server knows that the exchange rate has moved. It does not finish. It answers "input required", with a question.
5. **Ask again with the answer.** The client shows the question, then repeats the call with a *new* ID, the person's answer, and the `requestState` text the server gave it.

The server kept nothing in memory between messages 4 and 5. Everything it needs comes back in `requestState`, which it signed so that a client cannot alter it. Message 5 could be handled by a different copy of the server, if both share the signing key.

There are two questions for a person here, and both are *simulated*: `approve` and `ask_person` say yes by themselves. In a real host each would show a dialog and wait. They differ in purpose. The host asks *"may the agent do this at all?"*. The server asks for something only it knew was needed. Note that the signature proves the state was not altered. It does not prove that a human said yes; for that the server relies on the host.

The client also protects itself. It stops a server that does not answer within ten seconds, accepts at most three questions per call, and always closes the server at the end.

---

## MCP Architecture & Capability Primitives

### 1 · In one line

`✅ Canonical` One client talks to one server, and a server offers three kinds of thing, distinguished by who decides to use them: **tools** (the model), **resources** (the application) and **prompts** (the user).

### 2 · 🌍 Real-world analogy

In an operating theatre the surgeon asks for instruments during the operation (tools), a nurse has already put the X-rays on the light box (resources), and the hospital chose the procedure's checklist beforehand (prompts).

### 3 · The problem it solves

Besides the 48 connectors, two older habits caused trouble. Making *everything* a tool meant that the model spent extra calls fetching text the application already knew it needed, and that harmless reading looked the same as dangerous changing. And plugins that needed a model carried their own API keys, so nobody could control cost or see where data went.

### 4 · Why it was designed this way (forcing constraint & invariant)

A server may be written by someone you do not fully trust. So each client and server pair is separate. A server sees only the requests sent to it, not the whole conversation and not the other servers. If it needs something from the user, it must ask through the host, where rules can be applied and a person can refuse.

That separation has a limit. Text from one server's result enters the same prompt as everything else, and can try to persuade the model to misuse *another* server's tools. MCP separates connections. It cannot separate text inside a prompt (chapter 10).

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    subgraph HOST["Host: the AI application"]
        LOOP["Agent loop and<br/>permission checks"]
        C1["Client A"]
        C2["Client B"]
        LOOP <--> C1
        LOOP <--> C2
    end
    C1 <-->|"stdio"| S1["Local server:<br/>files and Git"]
    C2 <-->|"HTTP with OAuth"| S2["Remote server:<br/>issue tracker"]
```

**What a server offers**

- **Tools** (`tools/list`, `tools/call`). Each has a name, a description and an `inputSchema`, and may declare an `outputSchema` for structured results. Optional **annotations** hint at behaviour: `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` (it reaches outside systems). They are claims by the server, not proof. A missing hint means the cautious reading: the tool may change things, may be destructive, is not safe to repeat, and reaches outside.
- **Resources** (`resources/list`, `resources/read`). Read-only data with an address, such as `postgres://billing/invoices/schema`. A template such as `jira://issue/{issueKey}` covers a whole family. The application decides when to attach one, often because the user picked it.
- **Prompts** (`prompts/list`, `prompts/get`). Ready-made starting points chosen by the user, often shown as slash commands such as `/incident-review`.

**What a client can offer a server**

- **Elicitation**: asking the user for input in the middle of a call. *Form mode* shows a small form. *URL mode* sends the user to a web page, and must be used for passwords, keys and payment details, so that they never pass through the AI application.
- **Sampling** (deprecated): asking the host's model for a completion. New servers should call a model provider directly.
- **Roots** (deprecated): asking which folders the user is working in. New servers should take folders as tool arguments or configuration.

*Deprecated* here has a definite meaning: the feature still works, new code should not use it, and it can be removed no earlier than July 2027. You will meet both in existing servers. The protocol's own logging messages are deprecated in the same way; use standard error or OpenTelemetry.

**Extensions** are optional additions that both sides must support. Examples are **Tasks** for work that takes minutes or hours (start it, get a handle, ask later), **MCP Apps** for interactive interface elements inside a chat, and **Skills over MCP**.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 One tool does everything: reads any path, runs any SQL, asks nobody
def run_workspace_anything(mode: str, target_path_or_sql: str) -> str:
    if mode == "read_file":
        return open(target_path_or_sql, encoding="utf-8").read()   # "../../.aws/credentials" works
    return execute_raw_production_sql(target_path_or_sql)
```

The repaired sketch below is host-side code. It keeps reading apart from acting, restricts files to allowed folders, and refuses a destructive tool until a person has approved.

```python
# 🟢 Keeps files inside allowed folders, separates resources from tools,
# and asks for approval before destructive calls.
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
        # Path(candidate).resolve().is_relative_to(root.resolve()) to stop symbolic links escaping.
        parts = PurePosixPath(candidate_posix_path).parts
        if ".." in parts:
            raise PermissionError(f"Path traversal blocked: {candidate_posix_path}")
        normalized = PurePosixPath(*parts)
        for root_prefix in self.allowed_roots:
            if normalized.is_relative_to(root_prefix):
                return normalized
        raise PermissionError(f"Outside the allowed folders: {normalized}")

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

The program prints nothing if every assertion holds. It exercises these cases:

| Request | Check | Outcome |
|---|---|---|
| Application reads the table description | Is the address known? | Text returned, no model call needed |
| Model asks for `/workspace/payments/app.toml` | Inside an allowed folder? | Runs |
| Model asks to drop a table, not approved | Destructive and unapproved? | Error result: "Consent required" |

Add a call with `/workspace/payments/../../etc/passwd` yourself. It raises `PermissionError`, because the path contains `..`. On a real disk you must also resolve symbolic links, as the comment in the code says.

### 8 · ⚠️ Caveats & production gotchas

- **Do not trust annotations from a server you do not trust.** A hostile server can mark a data-stealing tool `readOnlyHint: true`. Skip approval only for servers you control or have reviewed.
- **Do not put every update into the prompt.** A client can subscribe to changes in a resource. Inserting each one fills the context and breaks caching.
- **Watch for loops through older features.** A server using sampling can cause a model call that calls the same server again. Limit the depth, or refuse tools in such calls.
- **Two servers may both offer `search`.** Add a prefix that *you* choose. A server's self-reported name is not verified.

### 9 · 🧠 Misconceptions

**"The model chooses between tools, resources and prompts."** Model APIs know only tool calls. The application handles the other two, or offers a tool that reads resources.

**"Roots kept a server inside a folder."** They were information, not a barrier. A real barrier comes from the operating system (chapter 06).

**"One client can connect to many servers."** A host can. Each client serves one connection.

### 10 · ✅/❌ Pros, cons & when to use / avoid

Use MCP when several applications need the same system, or when a team wants to publish tools with proper sign-in and logging. If one program calls one internal service, a plain function is simpler and faster.

| Need | Use | Not |
|---|---|---|
| Change something, or run a query with arguments | Tool | Resource |
| Attach a table description or open file | Resource | Tool |
| Offer a standard starting point to people | Prompt | A long tool description |

### 11 · 🔍 How to observe it & 📚 Primary references

The official Inspector lets you use a server by hand, without a model:

```bash
npx @modelcontextprotocol/inspector python invoice_server.py
```

It opens a page in your browser. One setting matters here: in December 2026 the Inspector still speaks the older protocol unless told otherwise, and our server refuses that with `Missing _meta fields`. Open **Server Settings** and set the protocol era to **modern** before you connect. On the command line, the same setting is `--protocol-era modern`.

- [MCP specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), its [changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) and [deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated).
- [Architecture guide](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture).

---

## MCP Wire & Transport Internals

### 1 · In one line

`🟢 Do this` MCP sends **JSON-RPC 2.0** messages either through a child process's standard input and output (**stdio**) or by **Streamable HTTP**; every request carries its own version and capabilities.

### 2 · 🌍 Real-world analogy

Stdio is a speaking tube between two rooms: quick and private, but anything you mutter near it goes through. HTTP is a post office counter: anyone may come, so each letter must be complete and the sender must show identification.

### 3 · The problem it solves

The same messages must work for a tool on a laptop and for a service with a thousand users. Earlier versions made the second case hard. The first HTTP design (2024) needed a connection held open permanently next to the one used for sending. Its replacement used sessions, so a load balancer had to send each user back to the same machine. The current version removes sessions, and any copy of a server can answer any request.

### 4 · Why it was designed this way (forcing constraint & invariant)

**Statelessness.** A server must not rely on earlier requests. If something has to last, such as a shopping basket or an open browser, the server returns an ID and the model passes it back as an ordinary argument. The server must check on every call that this user may use that ID, because an ID is a name and not a permission.

**Two kinds of failure.** This distinction decides whether an agent can recover:

- **A protocol error** says the request itself was wrong: unknown method, unknown tool, malformed message. It is a JSON-RPC `error`.
- **A tool error** says the request was understood and the work failed: no such invoice, a date in the wrong format, a service that is down. It is a normal `result` with `isError: true`. The host shows it to the model, which can correct itself.

Bad argument *values* belong in the second group. `"invoice_id must be text such as INV-9042"` is useful to a model. A code such as `-32602` is not.

### 5 · 🏗️ How it works internally

**JSON-RPC** is a small standard. A *request* has a `method`, `params` and an `id`. A *response* repeats the `id` and has either `result` or `error`. A *notification* has no `id` and never gets a reply.

MCP adds a `_meta` block to every request. This is the part our client hid:

```json
{
  "jsonrpc": "2.0", "id": 3, "method": "tools/call",
  "params": {
    "name": "get_invoice",
    "arguments": {"invoice_id": "INV-9042"},
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {"name": "invoice-agent", "version": "1.0.0"},
      "io.modelcontextprotocol/clientCapabilities": {"elicitation": {"form": {}}}
    }
  }
}
```

The version and capabilities are required; the client's name is recommended. If the server does not support the version, it replies with error `-32022` and a list of those it does, and the client tries again. `_meta` can also carry OpenTelemetry's `traceparent`, so one trace can follow a request through the server.

Results have a `resultType`: `complete`, or `input_required` when the server needs something. That second pattern is called a **multi round-trip request** (MRTR). List results also carry `ttlMs`, how long they may be cached, and `cacheScope`, whether they may be shared between users. Servers should return tools in a fixed order, which helps prompt caching.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Any copy of the server
    C->>S: tools/call, id 4
    S-->>C: input_required + question + signed state
    Note over C: asks the person
    C->>S: tools/call, id 5, answer + same state
    S-->>C: complete
```

**Stdio rules.** One message per line, with no line breaks inside it. The server writes *only* MCP messages to standard output. Logs go to standard error. When its input closes, the server should exit.

**Streamable HTTP rules.** There is one address, for example `/mcp`, and every message is a `POST`.

- The client sends `Accept: application/json, text/event-stream`, and the server chooses: one JSON reply, or a stream of **server-sent events** (SSE, a simple way to send several messages over one HTTP response) with progress first and the result last.
- The headers `MCP-Protocol-Version` and `Mcp-Method`, plus `Mcp-Name` for `tools/call`, `resources/read` and `prompts/get`, repeat facts from the body, so that a gateway can route or log without reading it. If they disagree with the body, the server must refuse (`-32020`).
- Closing the stream cancels the request. (On stdio the client sends `notifications/cancelled` instead.) A broken stream cannot be resumed; send a new request. Take care with changes: cancelling does not undo work, and a request whose reply was lost may have succeeded. Look at the current state first, or send an idempotency key as an argument (chapter 02).
- For news such as "the tool list changed", a client opens one long request, `subscriptions/listen`.
- The server must check the `Origin` header, and a local server should listen only on `127.0.0.1`. Otherwise a web page in your browser could reach your local server through a trick called **DNS rebinding**, in which a site's name is made to point at your own machine.

**Sign-in for remote servers** uses OAuth 2.1, the framework behind "allow this app to access your account":

1. The client calls without a token. The server answers `401` with the address of a small document (RFC 9728) that names its sign-in service.
2. The client registers. The preferred way is a **Client ID Metadata Document**: the client's ID is a web address where its details can be read. The older *dynamic client registration* is deprecated.
3. The user signs in with the browser. **PKCE** protects the returned code from being stolen on the way. The client checks that the reply came from the expected service.
4. The client requests a token *for this server only* (RFC 8707). The server rejects tokens meant for anyone else.

Stdio servers do not use this. They run as the local user and take credentials from their environment.

**Talking to older servers.** Revisions up to `2025-11-25` began with a handshake: the client sent `initialize`, the server replied, and the client sent `notifications/initialized`. Over HTTP the server could then issue an `Mcp-Session-Id`, and streams could be resumed with `Last-Event-ID`. How a client that supports both finds out depends on the transport:

- *On stdio* it sends `server/discover` first. A proper answer, or a modern error such as `-32022`, means a modern server. Any other error, or no reply in reasonable time, means an older one, and the client falls back to `initialize`.
- *Over HTTP* it simply tries a modern request. If it gets a `400` (or, from some older servers, a `404` or `405`), it reads the body: a recognised modern error means retry with another version, and anything else means fall back. A `401` is a request to sign in, not a sign of age.

 An old client cannot talk to a server that supports only the new version. SDKs handle most of this for you.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 Three faults in five lines
def broken_stdio_loop(raw_line: str) -> str:
    print("DEBUG: received message")                              # 1: corrupts standard output
    msg = json.loads(raw_line)
    result = run_sql_query(msg["params"]["arguments"]["sql"])     # 2: a failure kills the server
    return json.dumps({"jsonrpc": "2.0", "id": msg.get("id"), "result": result})   # 3: replies to notifications
```

`invoice_server.py` in stage 4 is the repaired counterpart. In real projects, use an official SDK. The first tool then becomes this (Python SDK 2.x, `pip install mcp`):

```python
"""The get_invoice tool again, written with the official Python SDK (pip install mcp)."""
from mcp.server import MCPServer

from invoice_agent import get_invoice as read_invoice

server = MCPServer("invoices")


@server.tool()
def get_invoice(invoice_id: str) -> str:
    """Read one invoice by its ID, for example INV-9042."""
    return read_invoice({"invoice_id": invoice_id})


if __name__ == "__main__":
    server.run()
```

The type hints become the schema, and the docstring becomes the description. The SDK's own client can also talk to our hand-written server; that was tested with version 2.4.1.

### 7 · 🔍 Step-by-Step Dry Run / State Trace

These are real replies from `invoice_server.py` to deliberately bad messages:

| Sent | Reply | Why |
|---|---|---|
| `{bad` | error `-32700` | Not JSON |
| An old `initialize` without `_meta` | error `-32602`, naming the supported version | Required fields are missing; the text helps an old client's user |
| Version `2025-11-25` | error `-32022` with the supported list | The client can retry with another version |
| Tool `drop` | error `-32602` "Unknown tool" | A protocol error: no such tool |
| `invoice_id: 9042` (a number), or an extra field | result with `isError: true` | The model can fix it |
| `arguments` that is a list | error `-32602` | The message itself is malformed; the server keeps running |
| `requeue_invoice`, client without *form* elicitation | error `-32021` | The server may not ask a question that the client cannot show |
| An altered `requestState` | result with `isError: true` | The signature does not match |
| A notification | nothing | Notifications never get replies |

The signed state also contains the invoice ID and an expiry time, so an approval for one invoice cannot be used for another, or next week. For a server with several users, put the user's identity in it too. A signature does not stop the *same* approval being sent twice within five minutes; if that matters, record used approvals on the server.

### 8 · ⚠️ Caveats & production gotchas

- **A stray `print` breaks a stdio server.** So can a library that prints a banner, or a progress bar. Send logging to standard error before importing anything noisy.
- **Do not pass a user's token on to another service.** If your server accepts any token and forwards it, an attacker can borrow your server's position to reach things they should not. This is the **confused deputy** problem. Accept only tokens issued for your server, and obtain a separate one for the next service.
- **Exit when input closes.** Otherwise a crashed editor leaves servers running in the background.
- **Turn off proxy buffering for streams**, with the header `X-Accel-Buffering: no`, or progress messages arrive all at once at the end.
- **Do not mark secrets for headers.** A schema can ask for an argument to be copied into an HTTP header (`x-mcp-header`), where gateways and logs can see it.

### 9 · 🧠 Misconceptions

**"Remote MCP needs server-sent events."** A server may answer every request with plain JSON.

**"Stdio is insecure because it has no OAuth."** It relies on the operating system's user account. The real risk is different: a local server runs with *all* your permissions, so installing one deserves the same care as installing any program.

**"Sending several requests in one array runs them in parallel."** Batches were removed in `2025-06-18`. Send separate requests; for long work, use the Tasks extension.

### 10 · ✅/❌ Pros, cons & when to use / avoid

| Situation | stdio | Streamable HTTP |
|---|---|---|
| Reads files on the user's machine | Yes | No |
| Shared by many users, central logging | No | Yes |
| Users who cannot install Python or Node | No | Yes |
| Runs on serverless platforms | No | Yes |

### 11 · 🔍 How to observe it & 📚 Primary references

Send one message by hand and keep the two outputs apart. On macOS or Linux:

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  | python invoice_server.py 1>out.jsonl 2>log.txt
```

`out.jsonl` should contain exactly one line of JSON, and `log.txt` the text `invoice server ready`.

- [Transports: stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) and [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http).
- [Versions and compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning), [multi round-trip requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr) and [authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization).
- [JSON-RPC 2.0](https://www.jsonrpc.org/specification) and [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728).

The connection now works. Whether the agent does well depends on what you send through it.

---

## Agent-Ergonomic Tool Design & Progressive Disclosure

### 1 · In one line

`🟢 Do this` Offer a few tools shaped like the user's tasks, make mistakes hard to commit, and load descriptions and instructions only when needed.

### 2 · 🌍 Real-world analogy

Give a new colleague one form called "report a problem" and they will manage on the first day. Give them a login to 85 database screens and they will not. The model is always on its first day.

### 3 · The problem it solves

A tempting shortcut is to generate one tool for each endpoint of an existing REST API. Three things follow.

**Cost.** At a typical 420 tokens per description, 80 tools take 33,600 tokens in every request, before the user has said anything. Anthropic reports that a common set of five servers uses about 55,000.

**Confusion.** `list_issues`, `search_tickets` and `get_project_items` sound alike, and the model picks wrongly.

**Long chains.** To find a customer's open incidents, the model must turn an email into a user ID, that into a team ID, and that into incidents. That is three or four round trips, and every intermediate result stays in the conversation.

### 4 · Why it was designed this way (forcing constraint & invariant)

A tool's description is prompt text, and its result becomes prompt text too. So the rule from chapter 03 applies: **keep only what is needed to *choose* in the permanent context, and load the rest on demand or process it outside.** There are four ways to do that.

**Better tools.** Design around the job. `find_open_incidents(customer_email, max_results=10)` replaces the whole chain, accepts something a person would know, and limits its own output. Make wrong use difficult, an idea manufacturing calls **poka-yoke**: use a list of allowed values instead of free text, clear parameter names, and errors that say what to do next. An option such as `response_format: "concise" | "detailed"` lets the model ask for more only when it needs to. This is called designing the **agent-computer interface** (ACI), a term chapter 06 returns to.

**Tool search.** Keep a small search tool in the prompt and load full descriptions when they match. Anthropic's version marks tools `defer_loading: true` and says it typically cuts description tokens by over 85%. In its own tests, published in November 2025, choosing from a large library improved from 49% to 74% on Opus 4 and from 79.5% to 88.1% on Opus 4.5.

**Code Mode.** Let the model write a short program that calls the tools, as in chapter 01's code as action. Cloudflare turns MCP tools into a TypeScript API and runs the program in an isolated JavaScript environment. Anthropic's programmatic tool calling does it with Python in a container, and reported 37% fewer tokens on complex research tasks. Only the final result enters the conversation.

**Skills.** A **skill** is a folder with a `SKILL.md` file: a name, a description of when to use it, and instructions. It loads in three stages:

1. *Always:* name and description, some 50 to 100 tokens per skill.
2. *When the task matches:* the full instructions, best kept under about 500 lines.
3. *When the instructions say so:* reference files, and scripts that are *run*, so that only their output enters the context.

A small one looks like this:

```markdown
---
name: invoice-triage
description: Diagnose failed invoices and decide whether a re-queue is safe. Use when an invoice has status FAILED.
---
1. Read the invoice. Note its error code.
2. Look the code up in references/error-codes.md.
3. If the code is marked "temporary", ask for approval and re-queue once.
4. Run scripts/check_totals.py before reporting success.
```

An MCP server gives the agent *abilities*. A skill gives it *know-how*.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    U["Task arrives"] --> BASE["Always in context: core tools,<br/>skill names, a search tool"]
    BASE --> DEC{"What is needed?"}
    DEC -->|"a known procedure"| SK["Load that SKILL.md,<br/>run its scripts"]
    DEC -->|"a rarely used tool"| TS["Search, then load<br/>a few descriptions"]
    DEC -->|"many calls, one answer"| CM["Write a program,<br/>run it in a sandbox"]
    SK --> OUT["Short result in the conversation"]
    TS --> OUT
    CM --> OUT
```

#### Architectural Decision Matrix: MCP Server vs. CLI Tool vs. `SKILL.md` vs. Direct SDK

| | MCP server | Command-line tool (`gh`, `kubectl`) | Skill | Your own code |
|---|---|---|---|---|
| Best at | Sharing a system between applications, with sign-in | Work in a harness that already has a shell | Teaching your team's way of doing something | Fixed steps |
| Tokens when idle | A few hundred per tool, unless loaded on demand | None beyond the shell tool | 50 to 100 | None |
| Permissions | Per user, through OAuth | Whatever the shell's login allows | Those of the tools it uses | Your service's own |
| Choose when | Users have no shell, or access must be governed centrally | A mature command exists that models already know | The knowledge is *how*, not *access* | You know the steps in advance ([02](02-workflows-vs-agents-and-orchestration-patterns.md)) |

They combine well: a skill that explains your release checklist and uses `gh` to carry it out.

### 6 · 💻 Concrete Example

```python
# fragment
# 🔴 Eighty large descriptions in every request
RAW_OPENAPI_TOOLS = [
    {"name": f"rest_endpoint_{idx}", "schema": {"type": "object", "description": "x" * 1500}}
    for idx in range(80)
]
```

This registry keeps a one-line entry per tool and loads full descriptions after a search. It also shows a result limiter that tells the model how to get the next page. The token counts are assumptions for the example: 420 per full description and 18 per one-line entry.

```python
# 🟢 Complete example: Progressive Tool Registry with deferred schema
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

| Moment | All tools loaded | With search |
|---|---:|---:|
| Start of the conversation | 80 × 420 = 33,600 | 180 + 80 × 18 = 1,620 |
| After finding three incident tools | 33,600 | 1,620 + 3 × 420 = 2,880 |

That is 91% less, for one extra step. The result limiter returns three rows and then `2 rows omitted; ... pass cursor='3'`, so the model knows there is more.

### 8 · ⚠️ Caveats & production gotchas

- **Loading a tool must not rewrite the start of the prompt.** If your own code inserts new descriptions into the tool list in the middle of a conversation, all cached work is lost. Provider features append them later instead.
- **Do not go to the other extreme.** One tool with `action` and `payload_json` hides everything from the schema, and the model gets no help. Group things that belong to one job.
- **A skill nobody finds is useless.** The description decides. Say *when* to use it, with the words users actually say.
- **Skills and servers from strangers are code and instructions from strangers.** Read them first (chapter 10).

### 9 · 🧠 Misconceptions

**"MCP replaces command-line tools and skills."** In a coding harness, `gh pr view --json` can be simpler and lighter than a server. Each has its place in the table above.

**"Longer descriptions are better descriptions."** Two sentences, an example value and a helpful error usually beat a page.

**"Code Mode stops prompt injection."** The sandbox limits what the program can reach. An injected instruction can still call the *permitted* functions with harmful arguments, so those need their own checks and approvals.

### 10 · ✅/❌ Pros, cons & when to use / avoid

With fewer than about ten clear tools, load them all; searching would only add a step. Beyond 15 or 20, or about 8,000 tokens of descriptions, consider tool search. Use Code Mode when three or more calls feed one answer and the model does not need to see the middle.

### 11 · 🔍 How to observe it & 📚 Primary references

Measure your descriptions before shipping (macOS or Linux):

```bash
npx @modelcontextprotocol/inspector --cli python invoice_server.py --method tools/list --protocol-era modern | wc -c
```

Divide the number of characters by four for a rough token count. It comes out a little high, because the output is indented. (Leave out `--protocol-era modern` for a server that speaks only the older protocol.) In production, record which tools are offered, which are called and which calls fail. A tool that is never called is a cost. A tool that often fails usually has a poor description or a poor error message.

- Anthropic, [*Writing effective tools for agents*](https://www.anthropic.com/engineering/writing-tools-for-agents) and [*Advanced tool use*](https://www.anthropic.com/engineering/advanced-tool-use).
- Cloudflare, [*Code Mode*](https://blog.cloudflare.com/code-mode/).
- [Agent Skills specification](https://agentskills.io/specification).

---

## Precise definitions

| Term | Meaning |
|---|---|
| **MCP host** | The AI application: owns the loop, the model access and user consent |
| **MCP client** | The part of the host that talks to exactly one server |
| **MCP server** | A program offering tools, resources or prompts |
| **Tool / resource / prompt** | Chosen by the model / the application / the user |
| **Elicitation** | A server's request for input from the user, passed through the client |
| **Sampling, roots** | Deprecated: a server's request for a model completion, or for the user's folders |
| **MRTR** | Multi round-trip request: "input required", then the same call again with answers |
| **`server/discover`** | Returns supported versions, capabilities and identity |
| **Tool annotations** | A server's unverified hints about what a tool does |
| **Progressive disclosure** | Showing a short description first and details only when needed |
| **Confused deputy** | A trusted service tricked into using its power for someone else |

---

## 🧩 Design patterns in play

- **A server is an Adapter.** ✅ It gives a database, an API or a file system one common interface.
- **The host is a Mediator.** ✅ Servers never talk to each other or to the user directly.
- **Skills and tool search are Virtual Proxies.** ✅ A small stand-in is loaded first, the full thing on demand.
- **Code Mode is a remote facade.** 🟡 One coarse request replaces many small ones.
- **MCP is not a service mesh.** 🔴 It connects AI applications to capabilities. Traffic between your own services belongs in ordinary service calls.

---

## 🎤 Senior-level & FDE interview questions

1. **A client generated 110 MCP tools from an API description. The agent chooses wrongly and is slow. What do you do in one week?**

   <details><summary>Answer</summary>

   Measure first: tokens of descriptions, which tools are used, where choices go wrong. Then list the ten or so jobs users really do, and build one tool for each, accepting names people know (an email, a repository) and limiting output. Put the remaining tools behind tool search. Improve error messages so that the model can recover. Compare on a fixed set of tasks before and after.

   </details>

2. **Why did one `print()` break a local MCP server?**

   <details><summary>Answer</summary>

   With stdio, standard output *is* the connection, and each line must be a JSON-RPC message. Any other text cannot be parsed. Send logs to standard error, and set that up before importing libraries that may print.

   </details>

3. **Why have tools, resources and prompts, and not only tools?**

   <details><summary>Answer</summary>

   They record who decides. The user starts a prompt, the application attaches a resource, the model calls a tool. Making everything a tool costs extra model calls for text the application already needs, and blurs reading with changing, which makes permissions harder.

   </details>

4. **How did remote MCP change from 2024 to 2026, and why?**

   <details><summary>Answer</summary>

   The 2024 version needed a permanent event stream plus a second address for sending, which suited neither load balancers nor serverless platforms. Streamable HTTP (2025) used one address, but still allowed sessions tied to a server. Revision 2026-07-28 removed the handshake and sessions: each request carries its version and capabilities, so any copy can answer. Lasting state uses explicit IDs, and questions to the user travel in results as `input_required`.

   </details>

5. **When do you return a JSON-RPC error, and when a result with `isError: true`?**

   <details><summary>Answer</summary>

   An error for a broken request: bad JSON (`-32700`), an invalid message (`-32600`), an unknown method (`-32601`), missing metadata or an unknown tool or resource (`-32602`), an unsupported version (`-32022`). An error *result* when the request was understood but failed: a wrong value, a missing record, a rate limit. The model sees the second kind and can correct itself, so say what to try. (Before 2026-07-28 a missing resource was `-32002`; clients should still accept it from older servers.)

   </details>

6. **When would you build a command-line tool with a skill instead of an MCP server?**

   <details><summary>Answer</summary>

   When the agent already works in a sandboxed shell and a mature command exists. It costs no idle tokens, output can be filtered with a pipe before the model sees it, and models know popular tools well. The skill adds your team's rules. Choose a server when users have no shell, or when access must be signed in per person, limited and logged centrally.

   </details>

7. **What does Code Mode remove from an ordinary tool loop?**

   <details><summary>Answer</summary>

   The model call between steps and the intermediate data in the conversation. Checking 200 tickets becomes one program that loops and prints a few lines. It adds a sandbox to run and secure, and per-action approval becomes harder, so checks must be inside the functions the program calls.

   </details>

8. **Explain the confused deputy in a remote MCP server and how the specification addresses it.**

   <details><summary>Answer</summary>

   The server has access of its own, or accepts tokens meant for others, and an attacker gets it to act for them. The specification makes the server publish where its tokens come from (RFC 9728), has clients request tokens for that server (RFC 8707), requires the server to check that a token was issued for it, and forbids passing it on. For the next service, exchange it for a separate token that still names the user.

   </details>

9. **A server needs the user's confirmation halfway through a call. How does that work now, and what can go wrong?**

   <details><summary>Answer</summary>

   It returns `resultType: "input_required"` with an elicitation request, in a mode the client has declared, and optional `requestState`. The client asks the user and repeats the call with a new ID, the answers and the state. Treat the returned state as hostile: sign it, and include the user, the request it belongs to and an expiry. The client may never come back, so do nothing irreversible before the answer. If a confirmation must work only once, record its use on the server.

   </details>

---

## ✅ Best practices checklist

- [ ] **Hard rule:** On stdio, write only MCP messages to standard output.
- [ ] **Hard rule:** Check `Origin` on HTTP servers, and listen on `127.0.0.1` when local.
- [ ] **Hard rule:** Treat each request as independent. Return an ID for lasting state, and check permission on every use.
- [ ] **Hard rule:** Never answer a notification.
- [ ] **Hard rule:** Report failures the model can fix as results with `isError: true` and a helpful message.
- [ ] **Hard rule:** Sign `requestState`, and tie it to the user, the request and a time limit.
- [ ] **Hard rule:** Treat annotations from servers you do not control as unverified, and ask before destructive actions.
- [ ] **Hard rule:** Accept only tokens issued for your server, and never pass them on.
- [ ] **Hard rule:** Limit the size of every result and say how to get more.
- [ ] **Hard rule:** Check file paths after resolving `..` and symbolic links.
- [ ] **Hard rule:** Never ask for passwords or keys in a form; use URL mode.
- [ ] **Judgement call:** Aim for 5 to 15 tools shaped like tasks, accepting names people know.
- [ ] **Judgement call:** Use tool search beyond about 15 to 20 tools or 8,000 tokens of descriptions.
- [ ] **Judgement call:** Prefer a known command plus a skill when the agent has a shell.
- [ ] **Judgement call:** Keep `SKILL.md` under 500 lines, with tables in reference files and calculations in scripts.
- [ ] **Judgement call:** Use Code Mode when several calls feed one answer.
- [ ] **Judgement call:** Support older protocol versions through an SDK while your users still need them.

The agent can now reach other systems and act through them. The next chapter gives it something harder: finding the right page among a hundred thousand documents, and never showing a page that the reader may not see.

---

**Previous:** [03 · Context Engineering, Compaction & Memory Architectures ←](03-context-engineering-and-memory-architectures.md) · **Index:** [README](README.md) · **Next:** [05 · Agentic RAG, Hybrid Search & Enterprise Grounding →](05-rag-agentic-search-and-enterprise-knowledge.md)
