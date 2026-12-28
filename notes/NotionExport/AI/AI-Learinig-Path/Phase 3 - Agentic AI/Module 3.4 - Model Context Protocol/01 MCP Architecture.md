# $\Huge\color{#0D47A1}{\textsf{01 — MCP Architecture: Host, Client, Server and Primitives}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.4-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(58%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Spec](https://img.shields.io/badge/Spec-MCP%202026--07--28%20(SDK%20v2)-2E7D32?style=for-the-badge&logo=linux&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.4** · **Lesson 1 of 5** · [← Prev: Module 3.3 — Practical Enterprise Tools](../Module%203.3%20-%20Tools%20and%20Function%20Calling/03%20Practical%20Tool%20Implementations.md) · [Phase 3 Index](../README.md) · [Next: 02 Building MCP Servers and Clients →](02%20Building%20MCP%20Servers%20and%20Clients.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Module 3.3**, you hardened five vital enterprise tools (SQL, REST, Filesystem, Microsoft Graph, and Code Execution). Yet every single one of those tools was written specifically as a Python LangChain `@tool`. Now picture a growing company running **5 AI applications** (LangGraph, CrewAI, Microsoft Agent Framework, OpenAI Agents SDK, and desktop IDE copilots) that all need **5 enterprise data systems** (PostgreSQL, Object Storage, SharePoint, Jira, and Billing). Without a universal standard, your engineering team has to write and maintain **$5 \times 5 = 25$ brittle custom integrations** — and every time a database API changes, all 5 agent repositories break at once. **Model Context Protocol (MCP)** eliminates that $M \times N$ integration explosion with **one open USB-C connector** (`M + N`).

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** JSON Schema tool contracts (`Module 3.3.01`), framework diversity (`Module 3.2`), and Streamable HTTP / JSON-RPC fundamentals (`Phase 1`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Building servers & LangGraph clients (`Lesson 02`), OAuth 2.1 enterprise security (`Lesson 03`), MCP Gateways & A2A (`Lesson 04`), and the decoupled Portfolio Project 2 Capstone (`Lesson 05`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** With hundreds of production servers and governance under the Linux Foundation's **Agentic AI Foundation (AAIF)**, MCP appears in **~58%+ of AI job descriptions** as table stakes. Knowing the Host/Client/Server split, the **`2026-07-28` Stateless HTTP** model, and the **3 Primitives** lets you design portable tools that survive every framework migration!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{MCP}$ | *Model Context Protocol* — an open standard defining how AI applications discover and invoke external tools, read-only data, and prompt templates. |
| $\color{#0D47A1}\mathbf{MCP\space Host}$ | The top-level AI application the user interacts with (your LangGraph service, CrewAI app, or desktop IDE). |
| $\color{#0D47A1}\mathbf{MCP\space Client}$ | The protocol connector living *inside* the Host — maintains an isolated **1-to-1** connection to one specific MCP Server. |
| $\color{#0D47A1}\mathbf{MCP\space Server}$ | A lightweight standalone program exposing tools, data resources, and prompts over MCP (`MCPServer` / `FastMCP`). |
| $\color{#00695C}\mathbf{Transport}$ | The wire channel carrying messages between Client and Server: **`stdio`** (local pipes), **`Streamable HTTP`** (modern remote default), or legacy **`SSE`**. |
| `JSON-RPC 2.0` | The lightweight structured JSON message envelope (`method`, `params`, `id`, `result`) underneath every MCP call. |
| `Mcp-Method` / `Mcp-Name` | New `2026-07-28` HTTP request headers stamping the JSON-RPC method and target tool name on HTTP calls so stateless Gateways route instantly. |
| $\color{#4A148C}\mathbf{Server\space Primitives}$ | What a Server offers: **Tools** (model-triggered actions), **Resources** (app-fetched data), and **Prompts** (user-selected templates). |
| $\color{#4A148C}\mathbf{Elicitation}$ | Active stateless interaction mechanism allowing a Server to pause mid-tool and request missing confirmation or input from the user via the Host. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: The USB-C Port for AI Tools and Data}}$

Remember electronics before USB-C? Every phone, camera, laptop, and monitor required its own proprietary charger cable. Changing laptops meant throwing away every accessory on your desk.

* **Pre-MCP Agents ($M \times N$ Mess):** LangGraph had `@tool`, CrewAI had `BaseTool`, Microsoft Agent Framework had `KernelPlugin`, OpenAI SDK had `@function_tool`. Connecting 5 agent apps to 5 enterprise data stores meant **25 custom glue implementations**.
* **MCP ($M + N$ Clean Plug):** Every data owner builds **1 USB-C MCP Server** (1 for Postgres, 1 for Blob Storage, 1 for SharePoint). Every AI Host speaks **1 USB-C MCP Client** (`MCPAdapter`, `mcps=`, etc.). Now **5 Servers + 5 Hosts = 10 cleanly decoupled pieces** — and swapping out your database or your agent framework touches **zero** code on the other side!

```mermaid
flowchart TB
    subgraph HOST["🏠 MCP HOST (Your AI Application: LangGraph / CrewAI / Desktop IDE)"]
        direction LR
        ORCH["🧠 <b>LLM and Orchestrator</b>"]:::hostPurp
        C1["🔌 <b>MCP Client 1</b><br/><code>1-to-1 Session</code>"]:::cliBlue
        C2["🔌 <b>MCP Client 2</b><br/><code>1-to-1 Session</code>"]:::cliBlue
        ORCH --- C1
        ORCH --- C2
    end

    C1 <-- "stdio (Local Process Pipes)" --> S1["📁 <b>Local Files MCP Server</b><br/><code>Same-machine developer tools</code>"]:::srvTeal
    C2 <-- "Streamable HTTP (POST /mcp)\nJSON-RPC 2.0 + Mcp-Method/Mcp-Name" --> S2["🐘 <b>Enterprise Postgres MCP Server</b><br/><code>Stateless · Load-Balanced · OAuth 2.1</code>"]:::srvGreen

    S2 --> P1["🔧 <b>Tools</b><br/><i>Model-controlled</i>"]:::primAmber
    S2 --> P2["📄 <b>Resources</b><br/><i>App-controlled</i>"]:::primAmber
    S2 --> P3["💬 <b>Prompts</b><br/><i>User-controlled</i>"]:::primAmber

    classDef hostPurp fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef cliBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef srvTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef srvGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef primAmber fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Notice the **three-role split** inside every MCP diagram: the **Host** owns the LLM, memory, and user; each **Client** inside the Host connects strictly **1-to-1** to a **Server**; and **Servers never see your system prompt or other servers**. Standardizing the *wire contract* makes both ends cleanly swappable!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core (Daily MCP Architecture):** **Host vs. Client vs. Server**, **`Streamable HTTP` (Stateless `2026-07-28` default)** for cloud services vs **`stdio`** for local CLI/desktop tools, and **Tools vs. Resources vs. Prompts**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Gateways & Interactive Agents):** **`Mcp-Method` / `Mcp-Name`** HTTP routing headers and **Elicitation** (pausing for human/client input).
> * $\color{#757575}\blacktriangleright$ **Legacy / Deprecated:** Old dual-endpoint **`SSE`** transport, **SDK v1** `mcp.server.fastmcp` imports, and `SEP-2577`-deprecated server-initiated `Roots`/`Sampling` calls.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Host, Client and Server Responsibilities (Why 1-to-1 Clients Matter)}}$

```diff
- ❌ COMMON MISCONCEPTION ("Host = Client"):
- Thinking your agent app IS the MCP client, talking directly to 5 servers over one shared pipe.
- Mixing servers inside one session leaks state, confuses tool names, and mixes auth tokens!

+ ✅ TRUE MCP ARCHITECTURE:
+    • Host (1 per app): Manages the LLM, conversation history, security permissions & multiple Clients.
+    • Client (1 per Server): Isolates capability handshake, auth token, and JSON-RPC request IDs.
+    • Server (1 per capability domain): Exposes Tools, Resources, and Prompts cleanly over Transport.
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{2. Deep Reference: MCP Transports (}$`2026-07-28` $\large\color{#BF360C}\textsf{Spec)}$

#### (a) `🟢 Core` `stdio` Transport (Local Same-Machine Processes)
* **What and why:** The Host spawns the MCP server as a local child subprocess and exchanges newline-delimited JSON-RPC messages over **`stdin` and `stdout`**.
* **Key Features:** Zero network ports, zero firewall rules, automatic lifecycle tied to the Host process.
* **✅ Use when:** Desktop coding assistants, IDE plugins, local laptop CLI utilities accessing local files/git.
* **🚫 Avoid when $\rightarrow$ use Streamable HTTP:** Multi-user web APIs, containers, Kubernetes, or separate microservices.
* **⚠️ Gotcha:** Because `stdout` carries raw JSON-RPC frames, writing even a single `print("debug")` or noisy library banner to `stdout` breaks the wire protocol immediately! Always route server logs strictly to `sys.stderr`.

#### (b) `🟢 Core` `Streamable HTTP` Transport (Remote / Production Default — `2026-07-28` Stateless Core)
* **What and why:** Replaces legacy SSE with a **single unified HTTP endpoint** (e.g., `POST /mcp`). Clients send JSON-RPC requests via standard HTTP `POST`; the server responds either with a single `application/json` payload **or** upgrades that response to an `SSE` stream only when streaming progress updates!
* **Key Features (Including `2026-07-28` Spec Upgrades):**
  * **Stateless-by-Default (`stateless_http=True`):** Removes sticky-session requirements so Kubernetes, cloud container apps, and serverless auto-scalers can load-balance across N replicas cleanly!
  * **`Mcp-Method` & `Mcp-Name` Headers:** Clients stamp the JSON-RPC method (`tools/call`) and tool name directly in HTTP headers, enabling **MCP Gateways (`Lesson 04`)**, rate limiters, and firewalls to inspect and route traffic without parsing the JSON body!
* **✅ Use when:** Every new remote, containerized, multi-user, or cloud MCP deployment.
* **🚫 Avoid when $\rightarrow$ use `stdio`:** Simple single-user local desktop tools on the same machine.
* **⚠️ Gotcha:** Mounting `mcp.streamable_http_app()` inside FastAPI requires running `mcp.session_manager.run()` inside FastAPI's `lifespan` (`Lesson 02`), and remote HTTP endpoints **must** enforce OAuth 2.1 authentication (`Lesson 03`).

#### (c) `⚪ Legacy` `SSE` Transport (Deprecated Dual-Endpoint)
* **What and why:** The older 2024–2025 remote transport requiring **two** coupled endpoints: a long-lived `GET /sse` stream paired with separate `POST /messages?session_id=...` requests.
* **✅ Use when:** Connecting to an older un-migrated third-party server only.
* **🚫 Avoid when $\rightarrow$ use Streamable HTTP:** Any new build (`Streamable HTTP` handles both instant JSON and streaming in one stateless endpoint).
* **⚠️ Gotcha:** Stateful long-lived `GET /sse` connections break behind serverless autoscaling and standard round-robin load balancers!

#### (d) `⚪ Optional / Non-Core` `WebSocket` Transport (Custom Bidirectional Note)
* **What and why:** You will occasionally see `WebSocket` mentioned in early MCP discussions for persistent full-duplex connections. The core MCP specification (`2026-07-28`) standardizes on **`stdio`** (local) and **`Streamable HTTP`** (remote) rather than WebSockets, because stateless HTTP works cleanly through enterprise firewalls, OAuth 2.1 proxies, and Kubernetes load balancers.
* **✅ Use when:** Only inside custom internal real-time bridges where both client and server agree on a non-standard WebSocket adapter — prefer `Streamable HTTP` for all interoperable MCP deployments.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Deep Reference: Server Primitives and Stateless Interaction (}}}$ `SEP-2577` $\color{#BF360C}{\textsf{)}}$

Notice the **control model** separating MCP's three active server primitives — interviewers test this distinction constantly:

| $\color{#4A148C}\textsf{\textbf{Primitive}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Who Controls It?}}$ | $\color{#00695C}\textsf{\textbf{HTTP Mental Equivalent}}$ | $\color{#BF360C}\textsf{\textbf{Concrete Example}}$ |
| :--- | :---: | :--- | :---: | :--- |
| **Tools** (`tools/list`, `tools/call`) | `🟢 Core` | **Model-controlled** *(LLM decides when to call)* | `POST` (Compute / Side effect) | `find_tenant_orders(status="DELAYED")` |
| **Resources** (`resources/list`, `resources/read`) | `🟢 Core` | **Application-controlled** *(Host app fetches & injects)* | `GET` (Read-only URI data) | `postgres://orders/schema`, `blob://policies/sla.md` |
| **Prompts** (`prompts/list`, `prompts/get`) | `🟡 Occasional` | **User-controlled** *(User picks from slash menu)* | Reusable Template | `/audit_delayed_order(order_id="ORD-4419")` |

#### What Changed Under `2026-07-28` (`SEP-2577` Stateless Core)
1. **`Elicitation` / Multi-Round-Trip `Resolve` (`🟡 Active Stateless Pattern`):** When a Server tool needs extra user confirmation or missing input mid-execution, it emits an **Elicitation** pause payload back to the Host — which LangChain's `MCPAdapter` translates cleanly into a LangGraph `interrupt()` (`Module 3.5.02`)!
2. **`Roots`, `Sampling`, and Server-Initiated `Logging` (`⚪ Deprecated in 2026-07-28 / SEP-2577`):** Earlier stateful MCP v1 drafts let Servers send spontaneous reverse requests back up to Clients (`roots/list` to ask local folders, or `sampling/createMessage` to call the Host's LLM). Because persistent reverse back-channels break stateless HTTP load balancing, **`SEP-2577` deprecated `Roots`, `Sampling`, and reverse `Logging`** in the `2026-07-28` Stateless Core revision (implemented in official SDK v2!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Under the Hood: JSON-RPC 2.0 Wire Anatomy (40-Second Trace)}}$

Every MCP action — whether over `stdio` pipes or `Streamable HTTP` `POST /mcp` — is simply a standard **JSON-RPC 2.0** request/response pair:

```json
// 1) CLIENT -> SERVER (POST /mcp | Headers: Mcp-Method: tools/call, Mcp-Name: find_tenant_orders)
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "find_tenant_orders",
    "arguments": { "status": "DELAYED", "limit": 5 }
  }
}

// 2) SERVER -> CLIENT (Matches id: 7!)
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "content": [
      { "type": "text", "text": "Tenant 'acme': [('ORD-4419', 240.0, 'DELAYED')]" }
    ],
    "isError": false
  }
}
```

Notice `"isError": false` (or `"isError": true` when a recoverable tool hint is returned) — keeping failures cleanly inside the LLM reasoning loop instead of crashing the transport socket!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Standardizing on **MCP (`2026-07-28` Stateless HTTP)** completely changes how enterprise AI teams scale:
* **Zero Framework Rewrites:** Your PostgreSQL and Blob Storage teams ship **one** hardened MCP server (`Lesson 03`), and LangGraph (`3.1`), CrewAI (`3.2`), Microsoft Agent Framework (`3.2.03`), and OpenAI SDK (`3.2.04`) all plug right into it!
* **Clean Cloud Scaling:** Stateless Streamable HTTP + `Mcp-Method`/`Mcp-Name` headers let standard load balancers and **MCP Gateways (`Lesson 04`)** route, auth-check, and rate-limit traffic horizontally without sticky-session headaches.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Directly Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Building Your First SDK v2 `MCPServer` / `FastMCP 4` Server, FastAPI Mount and `MCPAdapter` Client:** Built hands-on right next in **Lesson 02 (`02 Building MCP Servers and Clients.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Securing Postgres, Azure Blob and SharePoint Servers With OAuth 2.1 + Schema Pinning:** Taught in **Lesson 03 (`03 Enterprise MCP Integrations and Security.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Routing Multiple Servers Through an HA MCP Gateway + A2A `v1.0` Collaboration:** Covered in **Lesson 04 (`04 MCP Multi-Agent, Gateways and A2A.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Full Decoupled Capstone With Live Backend Swap Proof:** Built in **Lesson 05 (`05 Milestone - MCP Server and LangGraph Agent.md`)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This Option}}$ | $\color{#BF360C}\textsf{\textbf{Avoid Alternative $\rightarrow$ Because}}$ |
| :--- | :---: | :--- | :--- |
| **Transport** | `🟢 Core` | `stdio` (local) vs `Streamable HTTP` (remote) | Avoid legacy `SSE` on new servers (dual endpoints break stateless scaling!). |
| **Server Primitive** | `🟢 Core` | `Tools` vs `Resources` vs `Prompts` | LLM action $\rightarrow$ `Tools` · Read-only schema/doc preload $\rightarrow$ `Resources` · User slash menu $\rightarrow$ `Prompts`. |
| **Python SDK** | `🟢 Core` | Official `mcp>=2` `MCPServer` vs `FastMCP 4` | Lean `2026-07-28` core $\rightarrow$ `MCPServer` · Rich middleware/auth/proxies $\rightarrow$ `FastMCP 4`. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| JSON parse crash on `stdio` client launch | Server printed logs or banners to `stdout` instead of `stderr`. | Configure logging strictly to `sys.stderr`; remove all `print()` statements in `stdio` servers. |
| Client fails connecting to remote `stdio` command | Tried pointing a cloud service at a `stdio` local script on another container. | Deploy the remote server using **`Streamable HTTP`** (`POST /mcp`). |
| `404` or `405` on `/sse` | Older client targeted legacy `SSE` path against a modern `Streamable HTTP` `/mcp` endpoint. | Update client transport to `Streamable HTTP` pointing at `/mcp`. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Architecture)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1: Building New Cloud Servers on Legacy Dual-Endpoint}$ `SSE`
> Legacy `SSE` keeps persistent stateful `GET /sse` streams pinned in server RAM. The moment you deploy 2 replicas behind a cloud load balancer without sticky sessions, `POST /messages?session_id=...` lands on Pod B while the open SSE stream lives on Pod A — dropping replies silently! **Rule:** Always build remote servers on **Stateless `Streamable HTTP` (`2026-07-28`)**.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 2: Mixing Up}$ `Tools` $\color{#D84315}\textsf{and}$ `Resources`
> Exposing a static 12-line database schema as a `@tool` wastes an extra LLM round-trip on every single query (`+500ms` latency); conversely, mutating records inside an app-fetched `@resource` violates read-only assumptions and skips model tool-approval gates! Keep read-only preloads in **`Resources`** and side effects/dynamic queries in **`Tools`**.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Relying on Deprecated Reverse}$ `Sampling` $\color{#D84315}\textsf{or}$ `Roots`
> Designing a stateless cloud MCP server that expects `sampling/createMessage` or `roots/list` from clients fails silently or throws unsupported-capability errors under the `2026-07-28` (`SEP-2577`) stateless core. Keep LLM calls inside the Host orchestrator and use **Elicitation** when user confirmation is needed!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

* $\color{#2E7D32}\bullet$ **Core Math:** $M$ agents $\times$ $N$ data sources = $M \times N$ custom integrations $\xrightarrow{\text{MCP}}$ **$M + N$** portable endpoints.
* $\color{#2E7D32}\bullet$ **Topology:** **Host** (owns LLM + users) $\rightarrow$ **Client** (1-to-1 isolated session) $\rightarrow$ **Server** (exposes capabilities).
* $\color{#2E7D32}\bullet$ **2026 Transports:** **`stdio`** (local subprocess; logs on `stderr`!) · **`Streamable HTTP`** (stateless `POST /mcp` + `Mcp-Method`/`Mcp-Name` headers; cloud default) · **`SSE`** (legacy; migrate off).
* $\color{#2E7D32}\bullet$ **Primitives:** **Tools** (Model calls, actions) · **Resources** (App reads, URIs) · **Prompts** (User invokes, templates) · **Elicitation** (Stateless mid-tool pause); note `Roots`/`Sampling` deprecated in `2026-07-28`.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 1 (Protocol Decoupling and Transport Selection)}$
You have **5 AI applications** (LangGraph, CrewAI, Microsoft Agent Framework, OpenAI SDK, and a desktop IDE) that all need the **same 5 internal systems** (Postgres, Blob Storage, SharePoint, Jira, Billing), deployed on auto-scaling Kubernetes pods.
1. Why does MCP reduce **25** integrations down to **10**?
2. Which **transport** (`stdio`, `Streamable HTTP`, or `SSE`) should your Kubernetes MCP servers use, and why would legacy `SSE` fail behind a standard load balancer?

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Picking the Right Primitive)}}$
On a single Order Management MCP Server, classify each capability as a **`Tool`**, **`Resource`**, or **`Prompt`**:
* **(A)** Reading the static `CREATE TABLE orders (...)` SQL schema before an agent writes queries.
* **(B)** Cancelling or querying an order (`cancel_order(order_id)`).
* **(C)** A standardized `/refund_audit_template` slash template a support lead selects in the chat UI.

<details>
<summary><b>🔍 Click to Reveal the Answers and Explanations</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}\textsf{Answer 1 — Decoupling Math and Stateless Transport:}$
1. **5 + 5 = 10 Instead of 25:** You build **5 MCP Servers** (one per backend system) and use **1 MCP Client adapter** in each of the 5 agent hosts. Because every host and server speaks the exact same JSON-RPC contract, any agent talks to any data server with zero bespoke per-pair glue!
2. **Use `Streamable HTTP` (`2026-07-28` Stateless Core):** Single `POST /mcp` endpoint supporting `stateless_http=True` + `Mcp-Method`/`Mcp-Name` routing headers, scaling cleanly across any replica count. Legacy `SSE` relies on sticky stateful `GET /sse` streams paired with `POST /messages` calls — which silently break whenever round-robin load balancers route the `POST` to a different pod!

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Matching Primitives by Control Model:}}$
* **(A) Static SQL Schema $\rightarrow$ `Resource`** (`postgres://orders/schema`) — **Application-controlled** read-only context preloaded by the Host without wasting an LLM tool round-trip.
* **(B) Querying / Cancelling Orders $\rightarrow$ `Tool`** — **Model-controlled** parameterized action invoked dynamically by the LLM.
* **(C) `/refund_audit_template` $\rightarrow$ `Prompt`** — **User-controlled** reusable template triggered directly in the UI.

</details>

---

⏭️ **Next:** Put this architecture into runnable Python code (`MCPServer` / `FastMCP 4`, FastAPI mount, MCP Inspector, and LangGraph `MCPAdapter`) in [02 — Building MCP Servers and Clients →](02%20Building%20MCP%20Servers%20and%20Clients.md)!
