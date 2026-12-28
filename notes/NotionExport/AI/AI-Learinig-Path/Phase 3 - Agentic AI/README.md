# $\Huge\color{#0D47A1}{\textsf{Phase 3 — Agentic AI and Stateful Multi-Agent Systems}}$

[![Track](https://img.shields.io/badge/Course-Phase%203%20(22%20Lessons)-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Priority](https://img.shields.io/badge/Signal-HIGHEST%20FOR%20LEAD%20%2F%20ARCHITECT-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../AI%20Engineer%20Architect%20Road%20Map.md)
[![Timeline](https://img.shields.io/badge/Fast%20Track-Weeks%2014--19-0288D1?style=for-the-badge&logo=clockify&logoColor=white)](../AI%20Engineer%20Architect%20Road%20Map.md)
[![Currency](https://img.shields.io/badge/Standards-Late%202026%20Verified-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3 Index** · [AI Engineer Architect Road Map](../AI%20Engineer%20Architect%20Road%20Map.md) · [Plain-English Glossary](../AI%20Terms%20-%20Plain%20English%20Glossary.md) · [Start Lesson 0: LangChain Core Foundations →](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/00%20LangChain%20Core%20Foundations%20for%20LangGraph.md)

---

> [!IMPORTANT]
> ### 🔥 $\color{#512DA8}{\textsf{Why Phase 3 Is Where Hiring Decisions Happen}}$
> In Phases 1 and 2, your AI systems answered single questions from retrieved documents. In **Phase 3**, an LLM stops being a passive Q&A responder and becomes a **stateful worker** that plans multi-step paths, calls real databases and APIs safely, recovers from crashes, remembers users across weeks, collaborates with specialist agents, and pauses cleanly for human approvals. Every lesson follows one continuous storyline leading straight into **Portfolio Project 2 (Stateful Multi-Agent Business Analyst)**.

---

![Course Arc](https://img.shields.io/badge/CURRICULUM%20ARC-UDEMY%20STORYLINE-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{How Phase 3 Flows (6 Modules, 22 Continuous Lessons)}}$

```mermaid
flowchart LR
    M1["🔵 <b>3.1 LangGraph</b><br/><code>Graphs · ReAct · Memory · Teams</code><br/><i>Lessons 0–6 (Capstone 1)</i>"]:::mBlue --> M2["🟢 <b>3.2 Frameworks</b><br/><code>Matrix · CrewAI · MAF/SK · OAI</code><br/><i>Lessons 7–10</i>"]:::mGreen
    M2 --> M3["🟠 <b>3.3 Tools & Contracts</b><br/><code>JSON Schema · ToolRuntime · 5 Tools</code><br/><i>Lessons 11–13</i>"]:::mOrange
    M3 --> M4["🟣 <b>3.4 MCP & A2A</b><br/><code>2026-07-28 · OAuth · Gateway · A2A</code><br/><i>Lessons 14–18 (Capstone 2)</i>"]:::mPurple
    M4 --> M5["🔴 <b>3.5 Safety & HITL</b><br/><code>E2B/Docker · interrupt() · Audits</code><br/><i>Lessons 19–20</i>"]:::mRed
    M5 --> M6["⚪ <b>3.6 Automation</b><br/><code>n8n vs LangGraph · HMAC Webhooks</code><br/><i>Lesson 21 → Phase 4</i>"]:::mGrey

    classDef mBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef mGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef mOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef mPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef mRed fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C
    classDef mGrey fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
```

> [!NOTE]
> ### 🔬 $\color{#0D47A1}{\textsf{Late-2026 Ecosystem Currency Verified Across All Lessons}}$
> * $\color{#0288D1}\blacktriangleright$ **LangGraph `1.2+` & LangChain `1.x`:** Uses `from langchain.agents import create_agent` + middleware (replacing deprecated `create_react_agent`), Subagents-as-Tools / explicit `Command` + `Send()` (replacing archived `langgraph-supervisor`), durability modes (`sync`/`async`/`exit`), and **LangSmith Deployment** (formerly LangGraph Platform).
> * $\color{#0288D1}\blacktriangleright$ **Framework Landscape (`2026`):** Covers **CrewAI `1.15+`** (Crews + Flows + native `mcps=`), **Microsoft Agent Framework `1.0+ GA`** (unifying retired AutoGen + Semantic Kernel across Python and C#), **OpenAI Agents SDK `0.24+`**, and **Google ADK `2.x`**.
> * $\color{#0288D1}\blacktriangleright$ **MCP & A2A (`2026`):** Covers the **`2026-07-28` Stateless Core** spec (Linux Foundation AAIF), official **`mcp>=2` `MCPServer`** & standalone **`FastMCP 4`**, **`langchain.mcp.MCPAdapter`** (`list_tools()`), OAuth 2.1 audience security (`CVE-2026-116684`), and **A2A `v1.0`**.
> * $\color{#0288D1}\blacktriangleright$ **Model Rotation & Offline Mode Note:** Phase 3 scripts default to `CHAT_MODEL` (`"openai:gpt-6-luna"`, or `"gpt-6-luna"` for raw provider SDKs) matching Phase 2's rotation policy ahead of OpenAI's Jan 14, 2027 `gpt-4o` retirement. **`Module 3.1` starts with pure Python plus a `$0.00` offline mock mode (`FakeListChatModel` / `GenericFakeChatModel`)** so you can run every LangGraph lesson without a paid API key.

---

![Explorer](https://img.shields.io/badge/SYLLABUS-COMPLETE%20LESSON%20INDEX-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔭 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{Complete Phase 3 Syllabus (JD-Verified)}}$

* **Track Legend:** `🔴 MUST` (build hands-on — core interview requirement) · `🟡 SHOULD` (architect depth + targeted build) · `🟢 OPTIONAL / AWARENESS` (read thoroughly for architecture decisions; Fast Track skips deep implementation).

| $\color{#4A148C}\textsf{\textbf{Lesson}}$ | $\color{#0D47A1}\textsf{\textbf{Title and Direct Link}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#546E7A}\textsf{\textbf{What You Master}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **3.1.00** | [LangChain Core Foundations for LangGraph](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/00%20LangChain%20Core%20Foundations%20for%20LangGraph.md) | `🔴 MUST` | Bridge | Min prereq links, `langchain-core`, `Runnable`/LCEL, `init_chat_model`, `trim_messages`, `$0` fakes |
| **3.1.01** | [LangGraph Fundamentals](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/01%20LangGraph%20Fundamentals.md) | `🔴 MUST` | ~75% | `StateGraph`, `TypedDict`, reducers, edges, streaming modes |
| **3.1.02** | [Cyclical Agent Patterns](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/02%20Cyclical%20Agent%20Patterns.md) | `🔴 MUST` | ~75% | `create_agent` + middleware, ReAct, Reflection, Plan-Execute |
| **3.1.03** | [Memory and Persistence](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/03%20Memory%20and%20Persistence.md) | `🔴 MUST` | ~60% | `PostgresSaver`/`RedisSaver`, `durability`, Time Travel, `Store` |
| **3.1.04** | [Supervisor-Worker Multi-Agent](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/04%20Supervisor-Worker%20Multi-Agent.md) | `🔴 MUST` | ~65% | Subagents-as-Tools, `Command` handoffs, `Send()` map-reduce |
| **3.1.05** | [Advanced LangGraph Patterns](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/05%20Advanced%20LangGraph%20Patterns.md) | `🟡 SHOULD` | Bonus | Subgraphs, dynamic graphs, `astream`, LangSmith Deployment |
| **3.1.06** | [Milestone — Multi-Agent Enterprise Assistant](Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/06%20Milestone%20-%20Multi-Agent%20Enterprise%20Assistant.md) | `🔴 MUST` | Capstone 1 | Portfolio Project 2 core orchestrator + Postgres persistence |
| **3.2.01** | [Framework Decision Matrix](Module%203.2%20-%20Agent%20Framework%20Landscape/01%20Framework%20Decision%20Matrix.md) | `🔴 MUST` | ~70% | Weighted scorecard across all 5 major 2026 frameworks |
| **3.2.02** | [CrewAI: Crews and Flows](Module%203.2%20-%20Agent%20Framework%20Landscape/02%20CrewAI%20Crews%20and%20Flows.md) | `🔴 MUST` | ~55–65% | Role Crews, `Flows`, guardrails, native `mcps=`, token audit |
| **3.2.03** | [Microsoft Agent Framework and Semantic Kernel](Module%203.2%20-%20Agent%20Framework%20Landscape/03%20Microsoft%20Agent%20Framework%20and%20Semantic%20Kernel.md) | `🟡 SHOULD` | ~48% | SK `Kernel`/`Plugins` + MAF GA (`Agent`, Foundry, OTel, Entra ID) |
| **3.2.04** | [OpenAI Agents SDK](Module%203.2%20-%20Agent%20Framework%20Landscape/04%20OpenAI%20Agents%20SDK.md) | `🟢 AWARENESS` | ~35% | `Agent`, `Runner`, `handoffs`/`as_tool`, Hosted Tools, Guardrails |
| **3.3.01** | [JSON Schema Tool Contracts](Module%203.3%20-%20Tools%20and%20Function%20Calling/01%20JSON%20Schema%20Tool%20Contracts.md) | `🔴 MUST` | ~80% | `strict: True`, `enum`, `anyOf`, parallel `tool_call_id`, errors |
| **3.3.02** | [LangChain Tool Patterns](Module%203.3%20-%20Tools%20and%20Function%20Calling/02%20LangChain%20Tool%20Patterns.md) | `🔴 MUST` | ~80% | `@tool`, `StructuredTool`, `BaseTool`, `ToolRuntime` / `InjectedToolArg` |
| **3.3.03** | [Practical Enterprise Tools](Module%203.3%20-%20Tools%20and%20Function%20Calling/03%20Practical%20Tool%20Implementations.md) | `🟡 SHOULD` | High | Hardened SQL, REST (anti-SSRF), Files, Microsoft Graph, Code |
| **3.4.01** | [MCP Architecture](Module%203.4%20-%20Model%20Context%20Protocol/01%20MCP%20Architecture.md) | `🔴 MUST` | ~58% | Host/Client/Server, `2026-07-28` Stateless HTTP, Primitives |
| **3.4.02** | [Building MCP Servers and Clients](Module%203.4%20-%20Model%20Context%20Protocol/02%20Building%20MCP%20Servers%20and%20Clients.md) | `🔴 MUST` | ~58% | SDK v2 `MCPServer`, `FastMCP 4`, FastAPI mount, `MCPAdapter` |
| **3.4.03** | [Enterprise MCP Integrations and Security](Module%203.4%20-%20Model%20Context%20Protocol/03%20Enterprise%20MCP%20Integrations%20and%20Security.md) | `🟡 SHOULD` | ~58% | Postgres/Blob/SharePoint MCP, OAuth 2.1, Poisoning/Rug-Pulls |
| **3.4.04** | [MCP Multi-Agent, Gateways and A2A](Module%203.4%20-%20Model%20Context%20Protocol/04%20MCP%20Multi-Agent%2C%20Gateways%20and%20A2A.md) | `🟡 SHOULD` | Bonus | HA MCP Gateways, tool filtering vs bloat, A2A `v1.0` |
| **3.4.05** | [Milestone — Decoupled MCP Server and LangGraph](Module%203.4%20-%20Model%20Context%20Protocol/05%20Milestone%20-%20MCP%20Server%20and%20LangGraph%20Agent.md) | `🔴 MUST` | Capstone 2 | OAuth Postgres+Blob MCP Server + zero-edit backend swap test |
| **3.5.01** | [Sandboxed Code Execution](Module%203.5%20-%20Sandboxed%20Execution%20and%20Governance/01%20Sandboxed%20Code%20Execution.md) | `🟢 OPTIONAL` | ~35% | E2B Firecracker microVMs vs Hardened Docker `--network none` |
| **3.5.02** | [Human-in-the-Loop Governance Design](Module%203.5%20-%20Sandboxed%20Execution%20and%20Governance/02%20Human-in-the-Loop%20Design.md) | `🔴 MUST` | ~50%+ | `interrupt()`, webhooks, audit logs, replay idempotency |
| **3.6.01** | [n8n for AI Workflow Orchestration](Module%203.6%20-%20Workflow%20Automation%20Context/01%20n8n%20for%20AI%20Workflow%20Orchestration.md) | `🟢 OPTIONAL` | ~40% | n8n vs LangGraph, Event Grid / SharePoint, HMAC webhooks |

---

![Portfolio](https://img.shields.io/badge/PORTFOLIO%202-ITERATIVE%20BUILD-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)

## 🏆 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Portfolio Project 2: Stateful Multi-Agent Business Analyst}}$

Instead of building two disconnected toys, Phase 3 evolves **one portfolio-grade flagship system** iteratively across modules:
* $\color{#2E7D32}\bullet$ **Step 1 (`3.1.06`):** Wire Supervisor + SQL/RAG/API workers with `AsyncPostgresSaver` durability and live streaming.
* $\color{#2E7D32}\bullet$ **Step 2 (`3.2.02`):** Re-implement the same team in CrewAI and capture a token-spend & latency comparison table.
* $\color{#2E7D32}\bullet$ **Step 3 (`3.3.03`):** Harden SQL queries, REST SSRF guards, file jails, and Microsoft Graph limits.
* $\color{#2E7D32}\bullet$ **Step 4 (`3.4.05`):** Move PostgreSQL & Azure Blob Storage behind an OAuth 2.1 Streamable HTTP MCP Server consumed via `MCPAdapter`.
* $\color{#2E7D32}\bullet$ **Step 5 (`3.5.02`):** Wire `interrupt()` + async Slack/UI webhook approval onto database writes and outbound emails.

---

⏭️ **Phase 3 Complete — Ready for Phase 4?** Once your agents are built and governed, move straight into [Phase 4 — LLMOps, Security and Production Engineering →](../Phase%204%20-%20LLMOps%20and%20Production/README.md) to master **LLM-as-a-Judge, Ragas, DeepEval, LangSmith, Guardrails, Presidio DLP, Semantic Caching, Circuit Breakers, and QLoRA Fine-Tuning**!
