# $\Huge\color{#0D47A1}{\textsf{02 — Building MCP Servers and Clients (SDK v2 and FastMCP)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.4-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(58%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/SDK-MCP%20v2%20%7C%20FastMCP%204%20%7C%20MCPAdapter-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.4** · **Lesson 2 of 5** · [← Prev: 01 MCP Architecture](01%20MCP%20Architecture.md) · [Phase 3 Index](../README.md) · [Next: 03 Enterprise MCP Integrations and Security →](03%20Enterprise%20MCP%20Integrations%20and%20Security.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Lesson 01**, you saw why MCP turns $M \times N$ messy custom integrations into $M + N$ universal USB-C ports. Now it is time to write the Python code — and immediately beginners hit a **2026 package trap**: hundreds of older tutorials import `from mcp.server.fastmcp import FastMCP`, which throws an instant `ModuleNotFoundError` under the **official `mcp` Python SDK v2 (`2.x`)**! Today, you choose cleanly between the official minimal **SDK v2 `MCPServer`** (`from mcp.server import MCPServer`) or the batteries-included standalone **`FastMCP 4`** (`from fastmcp import FastMCP`) — build `@tool`, `@resource`, and `@prompt` handlers in decorators, test them in the **MCP Inspector**, mount them inside **FastAPI** over Streamable HTTP, and plug them straight into LangGraph using **`MCPAdapter` (`langchain[mcp]`)**.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Host/Client/Server architecture, `stdio` vs `Streamable HTTP`, and Tools/Resources/Prompts (`Lesson 01`), plus JSON Schema contracts (`Module 3.3.01`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Hardened Postgres/Azure Blob/SharePoint servers with OAuth 2.1 (`Lesson 03`), MCP Gateways (`Lesson 04`), and the Module 3.4 Decoupled Capstone (`Lesson 05`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** **"Build and deploy an MCP server"** is the #1 hands-on MCP interview task. Knowing *both* server flavors, how to mount inside FastAPI safely, and how to consume MCP from LangGraph proves end-to-end command!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| `MCPServer` (`mcp` v2) | Official MCP Python SDK v2 server class (`from mcp.server import MCPServer`) targeting the `2026-07-28` Stateless spec. |
| `FastMCP` (`fastmcp` 4.x) | Standalone production framework (`from fastmcp import FastMCP`) built atop SDK v2 adding middleware, auth, and proxies. |
| `@mcp.tool()` | Decorator exposing a Python function as a model-invoked MCP action (auto-generates JSON Schema from types + docstring). |
| `@mcp.resource()` | Decorator exposing read-only context behind a URI pattern (`"policy://{doc_id}"`) for the Host app to fetch. |
| `@mcp.prompt()` | Decorator exposing a reusable, parameterized prompt template users can pick in the UI. |
| `Context` | Special typed parameter (`ctx: Context`) injected into tools/resources for `await ctx.info(...)` logs and progress reporting. |
| `MCPAdapter` | LangChain 1.4+ client adapter (`from langchain.mcp import MCPAdapter`) connecting MCP servers directly to `create_agent`. |
| $\color{#00695C}\mathbf{MCP\space Inspector}$ | Interactive browser UI (`uv run mcp dev server.py`) for testing tools, resources, and prompts visually before writing agent code. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: Labelling Aisles Inside a Warehouse}}$

Think of turning your Python backend into a clean **self-service warehouse**:
1. You hang three kinds of signs (`decorators`) over your Python functions:
   * **Action Counters (`@mcp.tool`)** — clerks who *do* work or run calculations when requested.
   * **Reference Shelves (`@mcp.resource`)** — read-only documents and schemas labeled by address (`policy://sla`).
   * **Order Forms (`@mcp.prompt`)** — pre-filled checklist templates customers can grab anytime.
2. You stick an intercom button (`ctx: Context`) next to each counter so clerks can announce *"Scanning 400 rows — 50% done!"* without disrupting the customer.
3. Finally, you test every counter with a warehouse walk-through (**MCP Inspector**), then open either a local back door (**`stdio`**) or a public loading dock (**FastAPI + `Streamable HTTP`**) so **LangGraph (`MCPAdapter`)** walks right in and shops!

```mermaid
flowchart TB
    subgraph PKG["📦 2026 Python MCP Ecosystem (Pick One Cleanly!)"]
        direction LR
        V1["🗄️ <b>Legacy SDK v1 (mcp &lt; 2)</b><br/><code>mcp.server.fastmcp</code><br/><i>Removed in v2!</i>"]:::oldRed
        V2["🔵 <b>Official SDK v2 (mcp &gt;= 2)</b><br/><code>from mcp.server import MCPServer</code><br/><i>Minimal, 2026-07-28 Spec Core</i>"]:::v2Blue
        FM4["🟢 <b>Standalone FastMCP 4</b><br/><code>from fastmcp import FastMCP</code><br/><i>Batteries-included middleware & auth</i>"]:::fmGreen
    end

    V2 --> RUN["🌐 <b>FastAPI + Streamable HTTP</b><br/><code>POST /mcp (with lifespan!)</code>"]:::runTeal
    FM4 --> RUN
    RUN <-- "JSON-RPC 2.0" --> LG["🤖 <b>LangGraph Host</b><br/><code>langchain.mcp.MCPAdapter</code>"]:::lgPurple

    classDef oldRed fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C
    classDef v2Blue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef fmGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef runTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef lgPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> You write your `@tool`, `@resource`, and `@prompt` Python functions **once**. Switching between local testing (`stdio`), the browser **MCP Inspector**, or multi-user **FastAPI + Streamable HTTP** only changes the final `run(...)` / mount line — never your core business logic!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{1. Migration Alert: SDK v1 vs. SDK v2 (}$`MCPServer`$\large\color{#BF360C}\textsf{) vs. Standalone}$ `FastMCP 4`

Look at the exact import evolution so you never get tripped up by outdated blog code:

```diff
- ❌ LEGACY SDK v1 (Throws ModuleNotFoundError when `mcp >= 2.0` is installed!):
- from mcp.server.fastmcp import FastMCP, Context
- from mcp.server.fastmcp.server import get_context   # REMOVED in v2!
- mcp = FastMCP("Orders")

+ ✅ OPTION A — Official MCP Python SDK v2 (`pip install "mcp[cli]>=2.0"`):
+ from mcp.server import MCPServer, Context
+ mcp = MCPServer("Orders")
+ # Declare `ctx: Context` directly in your function signature (no get_context()!)

+ ✅ OPTION B — Standalone FastMCP 4 (`pip install fastmcp` — built on SDK v2):
+ from fastmcp import FastMCP, Context
+ mcp = FastMCP("Orders")    # Adds enterprise middleware, auth providers & proxying!
```

*(Note: Both SDK v2 `MCPServer` and standalone `FastMCP 4` use nearly identical `@mcp.tool()`, `@mcp.resource()`, and `@mcp.prompt()` decorators! Let's build with official SDK v2 `MCPServer` first and show standalone `FastMCP 4` right alongside it.)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Complete MCP Server: Tools, Resources, Prompts and Context}}$

#### 9-Line Minimal Server Brick (Feel `@mcp.tool()` First)
```python
from mcp.server import MCPServer

mcp = MCPServer("TinyMath")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two integers together."""
    return a + b

if __name__ == "__main__":
    mcp.run()  # Starts local stdio MCP server — test with `uv run mcp dev file.py`!
```

*(Quick refresher for Section 3 below: FastAPI's **`@asynccontextmanager lifespan`** runs setup code before `yield` on startup and cleanup after `yield` on shutdown — `Phase 1.1.07`.)*

Save this full server file as `server.py`. Notice how clean Python type hints (`order_id: str`, `limit: int = 5`), docstrings, and typed `ctx: Context` generate rich JSON Schemas automatically:

```python
# server.py — Official MCP Python SDK v2 (`pip install "mcp[cli]"`)
import logging
import sys
from typing import Literal

from mcp.server import Context, MCPServer

# CRITICAL FOR STDIO: Always route logs to stderr — NEVER write plain print() to stdout!
logging.basicConfig(stream=sys.stderr, level=logging.INFO)

mcp = MCPServer("EnterpriseOrdersServer")

SAMPLE_POLICIES = {
    "sla": "Policy §4.2: Delays over 3 business days qualify for a 15% SLA rebate.",
    "refunds": "Policy §7.1: Full refunds allowed within 30 days of delivery.",
}


# 1) TOOL (Model-Controlled Action — auto-generates JSON Schema!)
@mcp.tool()
async def check_order_rebate(
    order_id: str,
    tier: Literal["STANDARD", "ENTERPRISE"] = "STANDARD",
    ctx: Context | None = None,
) -> str:
    """Check shipping delay and calculate SLA rebate for an order ID (e.g. 'ORD-4419').

    Use ONLY for existing orders. Do NOT use for general policy definitions.
    """
    if ctx:
        await ctx.info(f"Checking order {order_id} for tier={tier}")
        await ctx.report_progress(progress=50, total=100)

    if not order_id.startswith("ORD-"):
        return f"Error: Invalid order_id '{order_id}'. Expected format 'ORD-1234'."

    if ctx:
        await ctx.report_progress(progress=100, total=100)

    rebate = "20%" if tier == "ENTERPRISE" else "15%"
    return f"Order {order_id}: Delayed 4 days. Eligible rebate = {rebate}."


# 2) RESOURCE (Application-Controlled Read-Only Data via URI!)
@mcp.resource("policy://{topic}")
def read_company_policy(topic: str) -> str:
    """Read an official company policy document by topic ('sla' or 'refunds')."""
    return SAMPLE_POLICIES.get(topic, f"Unknown policy topic '{topic}'.")


# 3) PROMPT (User-Controlled Reusable Template!)
@mcp.prompt()
def draft_escalation_audit(order_id: str) -> str:
    """Generate a standardized executive audit prompt for a delayed order."""
    return (
        f"Audit delayed order {order_id}. Check SLA policy first, verify rebate "
        "eligibility using check_order_rebate, and output 3 bullet points."
    )


if __name__ == "__main__":
    # Local desktop/dev default: stdio transport
    # Remote container default: mcp.run(transport="streamable-http")
    mcp.run()
```

#### Testing Interactively Before Writing Any Agent Code (`MCP Inspector`)
Run this command in your terminal to launch an interactive web playground over your `server.py`:
```bash
uv run mcp dev server.py
# Opens http://localhost:6274 — inspect raw generated JSON Schemas, invoke Tools, fetch Resources, test Prompts!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{3. Mounting Your MCP Server Inside FastAPI (}$`Streamable HTTP`$\large\color{#BF360C}\textsf{)}$

For multi-user cloud deployments, you rarely run `mcp.run()` bare — you mount your MCP server directly inside **FastAPI** alongside existing `/health` and REST endpoints!

```python
# remote_app.py — Run with: uvicorn remote_app:app --host 0.0.0.0 --port 8000
from contextlib import asynccontextmanager
from fastapi import FastAPI
from server import mcp   # Imports MCPServer("EnterpriseOrdersServer")

# Build the ASGI Streamable HTTP app (supports stateless horizontal scaling!)
# (In standalone FastMCP 4: mcp_asgi = mcp.http_app(path="/"))
mcp_asgi = mcp.streamable_http_app()


# CRITICAL: Forward lifespan to initialize MCP's internal async task manager!
@asynccontextmanager
async def lifespan(app: FastAPI):
    async with mcp.session_manager.run():
        yield


app = FastAPI(title="Enterprise Agent API + MCP", lifespan=lifespan)

@app.get("/health")
async def health():
    return {"status": "ok"}

# Expose MCP endpoint at http://localhost:8000/mcp
app.mount("/mcp", mcp_asgi)
```

> [!TIP]
> ### $\color{#1B5E20}\textsf{Choosing Between Official}$ `MCPServer` $\color{#1B5E20}\textsf{vs. Standalone}$ `FastMCP 4`
> * $\color{#00C853}\blacktriangleright$ **Official `MCPServer` (`mcp>=2`):** Pick when you want zero extra abstractions, strict adherence to the latest `2026-07-28` core protocol, and minimal dependencies.
> * $\color{#FFB300}\blacktriangleright$ **Standalone `FastMCP 4` (`fastmcp`):** Pick when you want built-in **middleware**, server **mounting/proxying**, turnkey **OAuth / JWT providers**, and `OpenAPI`-to-MCP conversion out of the box!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{4. Consuming MCP Inside LangGraph (}$`langchain[mcp]` `MCPAdapter`$\large\color{#BF360C}\textsf{)}$

Now connect your LangGraph agent (`Module 3.1.02`) directly to your running FastAPI MCP server — **with zero hard-coded Python imports of `check_order_rebate`**!

```mermaid
sequenceDiagram
    autonumber
    participant A as LangGraph create_agent
    participant C as MCPAdapter (Client)
    participant S as FastAPI POST /mcp (MCPServer)
    A->>C: startup: await adapter.list_tools()
    C->>S: JSON-RPC tools/list
    S-->>C: Tool JSON Schemas (no ctx param)
    C-->>A: Wrapped async StructuredTools
    A->>C: Invoke check_order_rebate("ORD-4419")
    C->>S: JSON-RPC tools/call (Mcp-Name header)
    S-->>C: {"result": "Eligible rebate = 20%"}
    C-->>A: ToolMessage observation
```

```diff
- ❌ DEPRECATED / UNMAINTAINED CLIENT (Archived Sept 2026):
- from langchain_mcp_adapters.client import MultiServerMCPClient
- client = MultiServerMCPClient({...})

+ ✅ MODERN 2026 LANGCHAIN STANDARD (`pip install "langchain[mcp]>=1.4"`):
+ from langchain.mcp import MCPAdapter
```

```python
# client_agent.py — LangGraph + create_agent consuming Streamable HTTP & stdio MCP servers
import asyncio
import os
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def run_mcp_agent():
    # Option 1 (Single Streamable HTTP server): pass URL string (or authenticated fastmcp.Client)
    # Option 2 (Multiple servers): wrap connections inside {"mcpServers": {...}}!
    server_connections = {
        "mcpServers": {
            "orders_remote": {
                "url": "http://localhost:8000/mcp",   # MCPAdapter infers Streamable HTTP from URL!
                # Pass per-user headers / auth via fastmcp.Client in production (Lesson 03 & 05!)
            },
            # Mix remote HTTP + local stdio seamlessly in ONE adapter:
            # "local_files": {"command": "python", "args": ["files_mcp.py"]},
        }
    }

    async with MCPAdapter(server_connections) as adapter:
        # Pull tools across connected servers via list_tools() (replaces deprecated get_tools()!)
        mcp_tools = await adapter.list_tools()

        agent = create_agent(
            model=os.getenv("CHAT_MODEL", "openai:gpt-6-luna"),
            tools=mcp_tools,
            system_prompt="You are a concise support agent using live MCP tools.",
        )

        result = await agent.ainvoke(
            {"messages": [{"role": "user", "content": "Check SLA rebate for order ORD-4419 (ENTERPRISE)."}]}
        )
        print("Agent Reply:", result["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(run_mcp_agent())
```

*(Note: `langchain.mcp.MCPAdapter` converts MCP **Tools** via `await adapter.list_tools()` and translates MCP server **Elicitation** prompts cleanly into LangGraph **`interrupt()`** pauses. To read MCP **Resources** or **Prompts**, pass an authenticated `fastmcp.Client` into `MCPAdapter(client)` and call `await client.read_resource(...)` / `await client.get_prompt(...)` directly, as demonstrated in Lesson 05!)*

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: From Type Hints to Wire JSON-RPC}}$
> When Python evaluates `@mcp.tool()`, the SDK inspects `inspect.signature()` + Pydantic's `TypeAdapter` + your function docstring (stripping out the injected `ctx: Context` parameter automatically!) to build the exact JSON Schema from `Module 3.3.01`. When `MCPAdapter.list_tools()` connects, it calls `tools/list` over JSON-RPC 2.0 and dynamically synthesizes async LangChain `StructuredTool` wrappers around every remote MCP tool — making remote tools indistinguishable from local `@tool` functions to `create_agent`!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Right now you hold the full **server-to-agent decoupling loop**:
1. Build domain capabilities once inside `MCPServer` / `FastMCP` (`@tool`, `@resource`, `@prompt`).
2. Test every schema visually in `uv run mcp dev`.
3. Deploy behind FastAPI over `Streamable HTTP`, and consume dynamically via `MCPAdapter` inside LangGraph (or `mcps=` inside CrewAI!).

Notice **what is still missing before touching live production data**: right now `http://localhost:8000/mcp` accepts **anonymous callers** with zero OAuth 2.1 checks and zero protection against untrusted MCP tool poisoning. Locking down enterprise PostgreSQL, Azure Blob, and SharePoint MCP servers is **Lesson 03**!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **PostgreSQL, Azure Blob & SharePoint Servers + OAuth 2.1 & Per-User Token Security:** Built next in **Lesson 03** (`03 Enterprise MCP Integrations and Security.md`).
> * $\color{#0288D1}\blacktriangleright$ **Routing Many Servers Behind an MCP Gateway + A2A v1.0:** Covered in **Lesson 04** (`04 MCP Multi-Agent, Gateways and A2A.md`).
> * $\color{#0288D1}\blacktriangleright$ **Building the Complete Decoupled Milestone Project:** Built in **Lesson 05**.
> * $\color{#0288D1}\blacktriangleright$ **Guardrails and Prompt Injection Monitoring on MCP Inputs:** Covered in **Phase 4 (Module 4.3)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Option A vs Option B}}$ | $\color{#BF360C}\textsf{\textbf{Architect Rule}}$ |
| :--- | :---: | :--- | :--- |
| **Server SDK** | `🟢 Core` | Official `MCPServer` (`mcp>=2`) vs `FastMCP 4` | Lean 2026-07-28 spec server $\rightarrow$ `MCPServer` · Rich auth/middleware/proxies $\rightarrow$ `FastMCP 4`. |
| **MCP Decorator** | `🟢 Core` | `@mcp.tool()` vs `@mcp.resource()` vs `@mcp.prompt()` | LLM action $\rightarrow$ `@tool` · App read data $\rightarrow$ `@resource` · User template $\rightarrow$ `@prompt`. |
| **Server Run Mode** | `🟢 Core` | `stdio` vs FastAPI + `Streamable HTTP` | Desktop / local IDE $\rightarrow$ `stdio` · Shared cloud service $\rightarrow$ FastAPI + `Streamable HTTP`. |
| **LangChain MCP Client** | `🟢 Core` | `langchain.mcp.MCPAdapter` vs `langchain-mcp-adapters` | Always use **`langchain[mcp]` `MCPAdapter`** on new builds (old `MultiServerMCPClient` is unmaintained). |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ModuleNotFoundError: No module named 'mcp.server.fastmcp'` | Installed official `mcp>=2.0` while running legacy v1 tutorial imports. | Import `from mcp.server import MCPServer, Context` (or install standalone `fastmcp`). |
| `ImportError: cannot import name 'get_context'` | Used removed SDK v1 helper in `mcp>=2.0`. | Declare `ctx: Context` directly in the tool/resource function parameters! |
| `RuntimeError: Task group is not initialized` inside FastAPI | Mounted `mcp.streamable_http_app()` into FastAPI without wiring `lifespan`. | Pass `lifespan=lifespan` running `async with mcp.session_manager.run(): yield`. |
| `TypeError: object NoneType can't be used in 'await'` on `ctx.info` | Forgot `await` on `ctx.info(...)` / `ctx.report_progress(...)` in `async def`. | Always `await ctx.info(...)` and `await ctx.report_progress(...)` inside async handlers. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Runtime)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1: Noisy Libraries or}$ `print()` $\color{#B71C1C}\textsf{Corrupting}$ `stdio` $\color{#B71C1C}\textsf{Wire Framing}$
> Even if *your* code never calls `print()`, importing a third-party analytics or PDF library that writes warnings/banners to `stdout` silently corrupts `stdio` JSON-RPC framing! **Rule:** Configure logging to `sys.stderr` first, redirect or silence noisy library stdout on import, and prefer `Streamable HTTP` for server workloads.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 2: Synchronous Blocking I/O Inside}$ `async def @mcp.tool()`
> Putting `requests.get()` or synchronous `psycopg.connect()` inside an `async def` MCP tool freezes **every** concurrent agent connected to your FastAPI Streamable HTTP server while that single call waits! **Rule:** Use `async def` + `httpx.AsyncClient` / `psycopg` async pools inside remote servers.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 3: Missing Type Hints or Docstrings Degrading Tool Calls}}$
> Writing `@mcp.tool() def lookup(x):` succeeds with zero startup errors — yet produces an untyped JSON schema with zero guidance, causing LangGraph and Claude agents to guess parameter shapes wrong repeatedly! Verify every generated schema inside `uv run mcp dev`.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# 1. Server (SDK v2: `from mcp.server import MCPServer, Context` | or `from fastmcp import FastMCP, Context`)
from mcp.server import Context, MCPServer
mcp = MCPServer("Svc")

@mcp.tool()
async def act(x: int, ctx: Context | None = None) -> int:
    """Action doc."""
    if ctx: await ctx.info("working...")
    return x * 2

@mcp.resource("item://{id}")
def read(id: str) -> str: return f"data:{id}"

@mcp.prompt()
def tmpl(q: str) -> str: return f"Review: {q}"

# 2. Local Inspect & Serve:
#    uv run mcp dev server.py             # Browser Inspector
#    mcp.run()                            # stdio
#    app.mount("/mcp", mcp.streamable_http_app())  # FastAPI (wire lifespan!)

# 3. LangGraph Client (`pip install "langchain[mcp]"`):
# async with MCPAdapter({"mcpServers": {"svc": {"url": "http://localhost:8000/mcp"}}}) as adapter:
#     tools = await adapter.list_tools()
#     agent = create_agent(model=os.getenv("CHAT_MODEL", "openai:gpt-6-luna"), tools=tools)
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **2026 Imports:** Use **`from mcp.server import MCPServer, Context`** (`mcp>=2`) or **`from fastmcp import FastMCP`** (`fastmcp>=4`) — never removed `mcp.server.fastmcp`!
* $\color{#2E7D32}\bullet$ **Three Decorators:** `@tool` (LLM acts) · `@resource` (Host reads) · `@prompt` (User templates); inject `ctx: Context` directly.
* $\color{#2E7D32}\bullet$ **FastAPI Remote Mount:** Always forward `lifespan` (`mcp.session_manager.run()`).
* $\color{#2E7D32}\bullet$ **LangGraph Integration:** Use **`from langchain.mcp import MCPAdapter`** (`langchain[mcp]`), not unmaintained `langchain-mcp-adapters`.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 1 (Migrating Broken Code and FastAPI Lifespan)}$
A teammate follows an older tutorial, installs the latest `mcp` and `langchain`, writes:
```python
from mcp.server.fastmcp import FastMCP
from langchain_mcp_adapters.client import MultiServerMCPClient
```
Then they mount `mcp.streamable_http_app()` onto a plain `FastAPI()` without a `lifespan` handler. **Spot all three problems and write the exact 2026 fixes!**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Tool vs. Resource Design)}}$
You want to expose two capabilities from an MCP server: **(A)** Fetching the read-only SQLite schema (`CREATE TABLE ...`) for context, and **(B)** Running a live read-only parameterized lookup (`find_customer_invoices`). Which decorator belongs on **(A)** and which on **(B)**, and why?

<details>
<summary><b>🔍 Click to Reveal the Answers and Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Three 2026 Fixes:}}$
1. **Removed `mcp.server.fastmcp`:** In `mcp>=2.0`, replace with **`from mcp.server import MCPServer, Context`** (or `pip install fastmcp` and `from fastmcp import FastMCP, Context`).
2. **Unmaintained `langchain-mcp-adapters`:** Replace with **`from langchain.mcp import MCPAdapter`** (`pip install "langchain[mcp]"`).
3. **Missing FastAPI `lifespan`:** Pass a `@asynccontextmanager` `lifespan` running `async with mcp.session_manager.run(): yield` to `FastAPI(..., lifespan=lifespan)`, otherwise MCP's background task group is uninitialized at runtime!

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Tool vs. Resource Split:}}$
* **(A) Database Schema $\rightarrow$ `@mcp.resource("db://orders/schema")`:** Static/read-only metadata with zero side effects controlled by the Host application so context can be preloaded cleanly without extra tool turns.
* **(B) Parameterized Invoice Lookup $\rightarrow$ `@mcp.tool()`:** Dynamic parameterized lookup driven by the LLM based on the user's question.

</details>

---

⏭️ **Ready to lock down live enterprise servers?** Your MCP server works — and right now **any stranger on the network can call it anonymously** and potentially poison your agent! Next, let's build **PostgreSQL, Azure Blob Storage, and SharePoint / Microsoft Graph MCP Servers** hardened with **OAuth 2.1 `TokenVerifier`**, **per-user token minting**, and defenses against **Tool Poisoning** and **Command Injection**! Continue to [03 — Enterprise MCP Integrations and Security →](03%20Enterprise%20MCP%20Integrations%20and%20Security.md) when you type **`Next`**!
