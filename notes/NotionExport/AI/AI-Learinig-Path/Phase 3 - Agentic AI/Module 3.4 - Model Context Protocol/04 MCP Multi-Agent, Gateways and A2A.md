# $\Huge\color{#0D47A1}{\textsf{04 — MCP Multi-Agent, Gateways and A2A Protocol (v1.0)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.4-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-ARCHITECT%20BONUS%20(SHOULD)-F57C00?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Standards](https://img.shields.io/badge/Protocols-MCP%20Gateway%20%2B%20A2A%20v1.0-2E7D32?style=for-the-badge&logo=linux&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.4** · **Lesson 4 of 5** · [← Prev: 03 Enterprise MCP Integrations and Security](03%20Enterprise%20MCP%20Integrations%20and%20Security.md) · [Phase 3 Index](../README.md) · [Next: 05 Milestone — MCP Server and LangGraph Agent →](05%20Milestone%20-%20MCP%20Server%20and%20LangGraph%20Agent.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Lesson 03**, you locked down individual PostgreSQL, Azure Blob, and SharePoint MCP servers with OAuth 2.1 and per-user isolation. Now scale up across a real company running **8 different MCP servers** consumed by **4 different agent teams** (LangGraph, CrewAI, Microsoft Agent Framework, OpenAI Agents SDK). Two painful architectural bottlenecks hit immediately:
1. **MCP Server Sprawl & Context Bloat:** Pointing every agent at 8 separate server URLs duplicates OAuth policies, makes Rug-Pull security audits painful, and dumps **26,000+ tokens** of tool JSON schemas into *every single prompt turn*! You solve this with an **MCP Gateway** — one highly available front door routing, securing, and filtering tools across backend servers.
2. **Cross-Vendor Agent Collaboration:** MCP connects an agent to **passive tools and data**, *not* to another autonomous agent owned by a separate company or framework. When your LangGraph supply-chain agent needs to delegate a 10-minute customs audit to a **third-party logistics vendor's CrewAI agent** without exposing private prompts or internal databases, you need a peer agent protocol: **A2A (Agent-to-Agent) Protocol `v1.0`** *(formed when ACP merged into A2A under the Linux Foundation's Agentic AI Foundation in 2026)*.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** MCP `2026-07-28` Stateless Core (`Mcp-Method`/`Mcp-Name` headers, `Lesson 01`), `MCPServer`/`FastMCP` (`Lesson 02`), OAuth 2.1 & Rug-Pull pinning (`Lesson 03`), and Multi-Agent topologies (`Module 3.1.04`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Designing enterprise-wide multi-agent integration topologies and shipping the decoupled Capstone in `Lesson 05`.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Marked **`[ARCHITECT BONUS]`** on the Road Map, distinguishing **LangGraph `Command` (same-app)** vs. **MCP (agent $\rightarrow$ tool/data)** vs. **A2A (agent $\leftrightarrow$ agent)** — and justifying an **MCP Gateway** — is prime Lead/Principal Architect interview territory!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{MCP\space Gateway}$ | A single reverse-proxy front door routing agent requests across many backend MCP servers with unified auth, logging, and tool filtering. |
| $\color{#0D47A1}\mathbf{Dynamic\space Tool\space Discovery}$ | Filtering or searching available MCP tools on demand so an agent only loads 3–5 relevant schemas instead of 90 at once. |
| $\color{#4A148C}\mathbf{A2A\space (Agent\text{-}to\text{-}Agent)}$ | Open Linux Foundation (`v1.0`, 2026) protocol letting autonomous agents across different vendors and frameworks collaborate as opaque peers. |
| `AgentCard` | Public JSON discovery file (`/.well-known/agent-card.json`) declaring an agent's skills, auth rules, transports, and JWS signature. |
| $\color{#00695C}\mathbf{Task\space (A2A)}$ | Stateful asynchronous work unit in A2A (`submitted` $\rightarrow$ `working` $\rightarrow$ `input-required` / `completed` / `failed`) supporting SSE & webhooks. |
| $\color{#00695C}\mathbf{Artifact\space /\space Part}$ | The structured deliverable produced by an A2A Task (`TextPart`, `DataPart` JSON, or `FilePart`). |
| $\color{#BF360C}\mathbf{Opaque\space Execution}$ | Collaborating with an external agent via inputs/outputs **without** exposing your internal prompts, tools, memory, or model choice. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: An Airport Concierge, Back-Office Tools, and Partner Airlines}}$

Picture how two completely separate companies cooperate to fly you from Mumbai to Zurich:
1. **Your Travel Agency's Front Desk = An Autonomous Agent (Host).**
2. **Tools Inside the Agency (MCP) + Central Tool Switchboard (MCP Gateway):** When your Travel Agent needs to check internal seat inventory, print a boarding receipt, or look up baggage rules, it reaches through **one central switchboard (MCP Gateway)** to company tools (**MCP Servers** for Postgres, Blob PDFs, SharePoint). Those tools are **passive helpers** — they never decide business strategy on their own.
3. **Calling a Partner Airline (A2A `v1.0`):** Suppose your trip includes a Swiss rail transfer operated by an **external partner company**. Your Travel Agent does **not** demand database access to Swiss Rail's internal PostgreSQL tables! Instead, it reads Swiss Rail's verified business card (**`AgentCard`**), hands over a high-level work ticket (**`Task`**: *"Book 2nd-class rail pass for Tuesday 09:00"*), and receives back a confirmed ticket (**`Artifact`**). Neither company ever sees the other's internal prompts, frameworks, or databases!

```mermaid
flowchart TB
    EXT["🤝 <b>Partner Vendor Agent</b><br/><code>CrewAI / Google ADK / External</code>"]:::extAmber <-- "A2A v1.0 (AgentCard + Task)\n[Agent ↔ Autonomous Peer Agent]" --> LG

    subgraph ORG["🏢 YOUR ENTERPRISE PLATFORM"]
        direction TB
        LG["🤖 <b>Your LangGraph Agent</b><br/><code>Internal Supervisor + Private Memory</code>"]:::lgPurple
        CREW["👥 <b>Internal CrewAI Team</b>"]:::crewBlue

        LG <-->|"MCP (Tools & Data)"| GW
        CREW <-->|"MCP (Tools & Data)"| GW

        GW["🚪 <b>HA MCP Gateway (2+ Replicas)</b><br/><code>OAuth 2.1 · SHA-256 Pin · Role Filter · Mcp-Name Router</code>"]:::gwTeal

        GW --> PG[("🐘 <b>Postgres MCP</b>")]:::srvGreen
        GW --> BL[("📦 <b>Azure Blob MCP</b>")]:::srvGreen
        GW --> SP[("📄 <b>SharePoint MCP</b>")]:::srvGreen
    end

    classDef extAmber fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef lgPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef crewBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef gwTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef srvGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Remember this single sentence for every system-design whiteboard:
> * **MCP** is **Agent $\rightarrow$ Tool / Data** *(vertical wiring down into databases, files, and APIs)*.
> * **A2A** is **Agent $\leftrightarrow$ Agent** *(horizontal collaboration across autonomous, opaque peers — especially across different vendors, departments, or frameworks)*.
>
> **They are 100% complementary — never rivals.** A real enterprise assistant uses **A2A** to collaborate with peer agents, and each agent uses **MCP** (via an **MCP Gateway**) to call its tools!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. The MCP Gateway Pattern (Proxy, Tool Filtering and Portability)}}$

Instead of pointing every agent framework at 8 separate URLs, an **MCP Gateway** acts as the central control plane:
1. **Single Virtual Endpoint & `Mcp-Name` Routing:** Thanks to the `2026-07-28` MCP spec's `Mcp-Method` and `Mcp-Name` HTTP headers (`Lesson 01`), the Gateway inspects headers in microseconds and routes `query_sales` $\rightarrow$ Postgres pod and `read_policy_blob` $\rightarrow$ Blob pod without parsing giant JSON bodies.
2. **Dynamic Tool Filtering (Killing the 26,000-Token Schema Tax):** Mounting 5–8 servers raw dumps 26,000+ tokens of schemas into every prompt. The Gateway namespaces/filters tools by caller role or lets agents use a lightweight `search_tools(query)` entry point to load only the 3–5 matching tool schemas per task!
3. **Central Governance:** Runs OAuth 2.1 `TokenVerifier`, per-user token minting, rate limits, centralized audit logs, and **SHA-256 Rug-Pull schema verification** (`Lesson 03`) in **one place**.
4. **Cross-Framework Portability:** Every major 2026 framework consumes that exact same Gateway URL with zero custom adapters:

| $\color{#4A148C}\textsf{\textbf{Agent Framework}}$ | $\color{#00695C}\textsf{\textbf{Native MCP Gateway Client Integration}}$ |
| :--- | :--- |
| **LangGraph / LangChain (`1.x`)** | `MCPAdapter({"gw": {"transport": "http", "url": "https://mcp-gw/mcp", "headers": ...}})` |
| **CrewAI (`1.15+`)** | `Agent(mcps=[MCPServerHTTP(url="https://mcp-gw/mcp", tool_filter=create_static_tool_filter(...))])` |
| **Microsoft Agent Framework (`1.0+`)** | `MCPStreamableHTTPTool(name="company_gw", url="https://mcp-gw/mcp")` |
| **OpenAI Agents SDK** | `HostedMCPTool(tool_config={"type": "mcp", "server_url": "https://mcp-gw/mcp"})` |

Here is a clean **Gateway Proxy Sketch** using standalone `FastMCP 4` (`as_proxy` + namespace prefixing + tag-based filtering) so you can see how mounting multiple backend servers behind one door works in Python:

```python
# pip install "fastmcp>=4.2"
from fastmcp import FastMCP
from fastmcp.server.proxy import ProxyClient

# Centralized MCP Gateway aggregating multiple specialized backend MCP servers
gateway = FastMCP("EnterpriseMCPGateway")

# Mount isolated backend servers under clean namespaces (`pg_...`, `blob_...`)
gateway.mount(FastMCP.as_proxy(ProxyClient("http://postgres-mcp:8001/mcp")), namespace="pg")
gateway.mount(FastMCP.as_proxy(ProxyClient("http://blob-mcp:8002/mcp")), namespace="blob")

# Optional Role / Tag Filtering: disable sensitive tools from appearing in general tools/list!
# e.g. gateway.disable(tags={"admin-only"})

if __name__ == "__main__":
    # Deploy 2+ stateless replicas behind an HTTPS load balancer for High Availability!
    gateway.run(transport="http", host="0.0.0.0", port=8080, stateless_http=True)
```

*(In large enterprises, teams also deploy dedicated ingress proxies like **Agent Gateway** or cloud API Management policies reading `Mcp-Method` / `Mcp-Name` headers directly alongside stateless `MCPServer` / `FastMCP` pods.)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{2. Inside the A2A Protocol (}$`v1.0`$\large\color{#BF360C}\textsf{, Linux Foundation AAIF)}$

In 2026, IBM's ACP merged with Google's A2A under the Linux Foundation / AAIF, stabilizing into **A2A `v1.0`** (`pip install a2a-sdk`). Here are its **three core pillars**:

#### Pillar A: Discovery via JWS-Signed `AgentCard` (`/.well-known/agent-card.json`)
Every A2A server publishes a machine-readable JSON profile telling peer agents what skills it offers, which security auth schemes it accepts (`OAuth 2.0`), which transports it speaks (`JSON-RPC`, `gRPC`, or `HTTP/REST`), and a **JWS cryptographic signature** proving authenticity:

```json
{
  "name": "CustomsComplianceAgent",
  "version": "1.0.0",
  "supportedInterfaces": [
    { "url": "https://vendor-customs.example.com/a2a", "protocolBinding": "JSONRPC", "protocolVersion": "1.0" }
  ],
  "capabilities": { "streaming": true, "pushNotifications": true },
  "skills": [
    {
      "id": "audit_tariff_declaration",
      "name": "Audit Cross-Border Tariff Filing",
      "description": "Verify HS codes and EU/India customs compliance on commercial invoices."
    }
  ]
}
```

#### Pillar B: Stateful Asynchronous `Task` Lifecycle
Unlike short single-shot MCP tool calls, A2A agents handle work taking anywhere from 5 seconds to 4 hours via an explicit **`Task` state machine**:
* `submitted` $\rightarrow$ `working` $\rightarrow$ `completed` / `failed` / `canceled`
* **Multi-Turn Clarification (`input-required`):** If an external agent needs a missing customs form before finishing, it returns `status.state = "input-required"` so the calling agent supplies the follow-up message on the same `contextId`!
* **Streaming & Push Webhooks:** Clients either listen via **SSE streaming** (`message/stream`) for real-time `Artifact` chunks, or register a **Push Notification webhook** so long background tasks call back upon completion!

#### Pillar C: Minimal Python Client / Server Sketch (`a2a-sdk`)
```python
# pip install "a2a-sdk>=1.0" httpx
from a2a.types import AgentCapabilities, AgentCard, AgentSkill

# 1) Server side: Publish verifiable AgentCard so peer agents discover your skills
customs_card = AgentCard(
    name="EnterpriseRiskAnalyst",
    description="Evaluates vendor compliance risk using internal LangGraph pipelines.",
    url="https://risk-agent.company.com/a2a",
    version="1.0.0",
    capabilities=AgentCapabilities(streaming=True, push_notifications=True),
    default_input_modes=["text", "application/json"],
    default_output_modes=["text", "application/json"],
    skills=[
        AgentSkill(
            id="vendor_risk_check",
            name="Vendor Risk Assessment",
            description="Returns compliance risk rating and required disclosures for a supplier.",
            tags=["compliance", "risk"],
        )
    ],
)

# 2) Client side: Discover remote AgentCard + send async A2A Task via a2a-sdk client
#    card = await A2ACardResolver(httpx_client, base_url).get_agent_card()
#    -> verify JWS signature -> client.send_message(Message(role="user", parts=[TextPart(text="...")]))
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why A2A and MCP Look Similar Yet Solve Different Layers}}$
> Both A2A and MCP can ride JSON-RPC 2.0 over HTTP. The difference is **abstraction and state**:
> * **MCP** exposes **stateless, schema-typed tool calls** (`tools/call`) and passive data URIs (`resources/read`) *inside* one agent's reasoning loop.
> * **A2A** exposes **stateful, multi-turn `Task`s** (`tasks/send`, `input-required`, `artifacts`) between **two independent thinking agents** whose internal tools, models, and system prompts stay completely private!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Remember **all three communication layers** cleanly so you never over-engineer or mis-wire a multi-agent platform:
1. **Same App, Same Trust Boundary, Shared State Needed:** Use **LangGraph `StateGraph` + `Command` / Subgraphs** (`Module 3.1`). Fastest, zero HTTP hops, full time-travel debugging!
2. **Agent Needs Tools, Databases, Documents, or APIs:** Use **MCP** (`Module 3.4`), centralized behind an **HA Stateless MCP Gateway** once you exceed ~3–4 backend servers.
3. **Agent Must Collaborate with an Autonomous External Vendor, Separate Org Unit, or Different Framework Across Boundaries:** Use **A2A `v1.0`**! *(Notice also that CrewAI `1.15+`, Google ADK, and LangSmith Agent Server already expose/consume A2A endpoints cleanly!)*

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Building Your Decoupled Postgres + Azure Blob MCP Capstone:** Built step-by-step next in **Lesson 05** (`05 Milestone - MCP Server and LangGraph Agent.md`).
> * $\color{#0288D1}\blacktriangleright$ **Sandboxed Code Execution (`E2B` / `Docker`) and `interrupt()` Human Gates:** Covered in **Module 3.5**.
> * $\color{#0288D1}\blacktriangleright$ **Tracing Multi-Agent, Gateway and A2A Calls End-to-End (`LangSmith` & `OpenTelemetry`):** Covered in **Phase 4 (Module 4.2)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-ARCHITECT%20DECISION%20MATRIX-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use (LangGraph vs. MCP vs. A2A)}}$

| $\color{#4A148C}\textsf{\textbf{Scenario}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This Option}}$ | $\color{#BF360C}\textsf{\textbf{Avoid Alternative $\rightarrow$ Because}}$ |
| :--- | :---: | :--- | :--- |
| **Connecting an agent to Postgres, Blob, SharePoint, or REST** | `🟢 Core` | **MCP** | Avoid A2A $\rightarrow$ DBs/files are passive tools, not autonomous peer agents! |
| **Routing between 3 specialists inside ONE Python team app** | `🟢 Core` | **LangGraph `Command` / Subgraphs** | Avoid A2A $\rightarrow$ unnecessary HTTP/JWS serialization inside one trust boundary! |
| **Connecting 4 agent frameworks to 8+ company MCP servers** | `🟢 Core` | **HA Stateless MCP Gateway** | Avoid direct 1-to-1 URL wiring $\rightarrow$ avoids duplicate OAuth & 26k-token tool bloat! |
| **Collaborating with a partner company's or external department's agent** | `🟡 Bonus` | **A2A Protocol (`v1.0`)** | Avoid shared LangGraph state $\rightarrow$ preserves opaque black-box privacy + signed discovery! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| Tool name collision mounting two MCP servers in Gateway | Both Postgres and Billing servers exposed a tool literally named `search`. | Mount with explicit namespaces (`namespace="pg"`, `namespace="billing"`). |
| `404 /.well-known/agent-card.json` in A2A client | Server exposed an older A2A pre-1.0 path (`agent.json`) instead of `v1.0` `agent-card.json`. | Update A2A server/client to `a2a-sdk >= 1.0` (`agent-card.json`). |
| Gateway connection hangs on `stdio` proxy | Attempted to proxy a multi-user cloud Gateway over local `stdio`. | Run the Gateway exclusively over stateless `Streamable HTTP` (`stateless_http=True`). |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Enterprise Failure)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: Single-Instance Gateway SPOF (Single Point of Failure)}}$
> Putting all 10 company MCP servers behind **one** Gateway instance (or enabling sticky stateful memory inside it) means a single pod crash or deploy restart **takes down every single AI assistant across the company simultaneously**! **Fix:** Run **2+ stateless Gateway replicas** (`stateless_http=True` under the `2026-07-28` spec) behind an auto-scaling load balancer with readiness probes.

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 2: Gateway Returning 80+ Unfiltered Tools (26,000+ Token Bloat)}}$
> Mounting 8 backend MCP servers into a Gateway and forwarding *every* tool in `tools/list` causes zero errors — while silently inflating every prompt turn by **26,000–50,000 tokens** and ruining LLM tool accuracy! **Fix:** Enforce **role-scoped namespace views** or a **Tool-Search discovery pattern** at the Gateway so each agent loads only 3–6 tools.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Unverified}$ `AgentCard` $\color{#D84315}\textsf{Spoofing in A2A}$
> Fetching `/.well-known/agent-card.json` from unverified URLs without checking JWS cryptographic signatures or domain allowlists lets malicious endpoints masquerade as trusted internal agents (`"FinanceAuditAgent"`)! Always verify JWS card signatures and pin trusted domains.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 4: Tight Polling Loops on Long A2A Tasks}}$
> Polling `tasks/get` every 500ms in a `while True` loop for a 10-minute external vendor audit wastes CPU and trips rate limits silently. Use **SSE streaming** for interactive multi-second jobs and **Push Notification webhooks** for multi-minute/hour tasks!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

* $\color{#2E7D32}\bullet$ **MCP vs. A2A vs. LangGraph:**
  * **LangGraph `Command` / Subgraphs** = Same-app workers needing shared State & time travel.
  * **MCP** = Agent $\rightarrow$ **Tools & Passive Data** (framework-agnostic across LangGraph, CrewAI, MAF, OpenAI SDK).
  * **A2A `v1.0`** = Agent $\leftrightarrow$ **Autonomous Opaque Peer Agent** across org/vendor/framework lines (`AgentCard` + `Task` + `Artifact`).
* $\color{#2E7D32}\bullet$ **MCP Gateway Checklist:** Namespace prefixes (`pg_`, `blob_`), role/dynamic tool filtering (kill 26k-token bloat), centralized OAuth 2.1 + SHA-256 Rug-Pull pinning, and **2+ stateless HA replicas**.
* $\color{#2E7D32}\bullet$ **A2A `v1.0` Essentials:** JWS-signed `/.well-known/agent-card.json`, stateful `Task` (`submitted` $\rightarrow$ `working` $\rightarrow$ `input-required` $\rightarrow$ `completed`), JSON-RPC/gRPC/REST, SSE + Push Webhooks.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Protocol Boundaries: LangGraph vs. MCP vs. A2A)}}$
You are architecting a Global Logistics Assistant with three interactions:
1. Reading live inventory rows from your internal PostgreSQL cluster.
2. Coordinating between your internal **Route Planner** and **Packaging Optimizer** inside the same Python service with shared checkpoint rollback.
3. Delegating international customs clearance to a **third-party logistics partner's AI system** without exposing your prompts or DBs.

**Match each of the three interactions to LangGraph `Command`, MCP, or A2A `v1.0`, and explain why!**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Gateway Scaling Pitfall)}}$
Your team puts all 8 company MCP servers behind a single `MCPGateway` pod and exposes all 85 backend tools unfiltered on `tools/list`. **Identify the two major production flaws with this setup and fix both!**

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Selecting the Right Boundary Protocol:}}$
1. **Reading Internal PostgreSQL $\rightarrow$ MCP:** Databases are passive data/tools; MCP gives you a swappable, OAuth-protected, framework-agnostic integration.
2. **Route Planner $\leftrightarrow$ Packaging Optimizer (Same App) $\rightarrow$ LangGraph `Command` / Subgraphs:** Both workers share one trust boundary and require deterministic shared state and Postgres checkpoint rollback — A2A HTTP hops here would add pointless latency.
3. **Delegating to Third-Party Customs Partner $\rightarrow$ A2A `v1.0`:** Crosses organizational and trust boundaries between two autonomous agents! Signed `AgentCard` discovery and stateful `Task` lifecycle (`working` / `input-required` / `completed`) preserve total black-box privacy on both sides.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Fixing Two Gateway Traps:}}$
1. **Single-Pod SPOF:** Running 1 Gateway replica turns every AI system's dependency into a single point of failure! **Fix:** Deploy **2+ stateless Gateway replicas** (`stateless_http=True`, `2026-07-28` spec) behind an auto-scaling load balancer.
2. **Unfiltered 85-Tool Context Tax:** Dumping 85 tool schemas (~26,000–45,000 tokens!) into every prompt destroys cost and tool-selection accuracy! **Fix:** Add **role-based namespace filtering** or a **dynamic Tool-Search filter** at the Gateway so each agent sees only the 3–6 tools relevant to its task.

</details>

---

⏭️ **Ready for Capstone #2 (Module 3.4 Milestone)?** You now hold the entire MCP & A2A architecture stack! Next, let's build **Lesson 05 (`05 Milestone - MCP Server and LangGraph Agent.md`)**: deploying a secured **PostgreSQL + Azure Blob MCP Server** over `Streamable HTTP`, wiring a LangGraph `create_agent` host via **`MCPAdapter`**, and proving live that **swapping the backend data source changes ZERO lines of agent code**! Continue to [05 — Milestone: MCP Server and LangGraph Agent →](05%20Milestone%20-%20MCP%20Server%20and%20LangGraph%20Agent.md) when you type **`Next`**!
