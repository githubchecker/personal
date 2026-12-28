# $\Huge\color{#0D47A1}{\textsf{01 — The 2026 Agent Framework Decision Matrix}}$

[![Mode](https://img.shields.io/badge/Mode-Architecture%20%26%20Decisions-3776AB?style=for-the-badge&logo=diagramsdotnet&logoColor=white)](#)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(70%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Landscape-Late%202026%20Verified-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.2** · **Lesson 1 of 4** · [← Prev: Module 3.1 Milestone](../Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/06%20Milestone%20-%20Multi-Agent%20Enterprise%20Assistant.md) · [Phase 3 Index](../README.md) · [Next: 02 CrewAI Crews and Flows →](02%20CrewAI%20Crews%20and%20Flows.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Module 3.1**, you built a complete stateful multi-agent assistant inside LangGraph. Seeing how strong LangGraph is, beginners often make one huge career mistake: they force *every* AI project into LangGraph — spending three weeks wiring states and graphs for a simple demo, or fighting enterprise identity integration from scratch when a client already runs a cloud-native stack. By 2026, the agentic framework landscape settled around **five distinct contenders** (**LangGraph**, **CrewAI**, **Microsoft Agent Framework**, **OpenAI Agents SDK**, and **Google ADK**). Picking the wrong framework wastes months of engineering time or blows up token budgets at scale.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Graph state machines, checkpoint durability, and multi-agent routing learned across `Module 3.1`.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Deep hands-on mastery in the remaining three lessons of `Module 3.2` (`CrewAI`, `Microsoft Agent Framework / Semantic Kernel`, and `OpenAI Agents SDK`) plus framework-agnostic tool portability via `MCP` (`Module 3.4`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** **"Framework landscape awareness"** appears in **~70% of AI Solutions Architect job postings**. Interviewers rarely ask *"Write LangGraph syntax from memory"* — they ask *"A regulated fintech team wants X in 2 weeks; a startup wants Y in 2 days. Which framework do you recommend and why?"*

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Control\space Flow}$ | How strictly *you* dictate the exact order of steps (explicit graphs) vs letting agents self-organize from role descriptions. |
| $\color{#0D47A1}\mathbf{Production\space Readiness}$ | Built-in durability, checkpoint rollback, observability traces, security hooks, and predictable error recovery at scale. |
| $\color{#0D47A1}\mathbf{Role\text{-}Based\space Agents}$ | Defining agents like job hires (*Role*, *Goal*, *Backstory*) instead of writing graph nodes — fast to demo, looser to steer. |
| $\color{#4A148C}\mathbf{Token\space Efficiency}$ | How few LLM tokens (money + latency) a framework consumes to finish a task without unnecessary chatter between agents. |
| $\color{#00695C}\mathbf{Provider\space Lock\text{-}In}$ | Relying on vendor-hosted tools or APIs so tightly that switching to another model provider (or local model) requires a rewrite. |
| $\color{#BF360C}\mathbf{2\text{-}AM\space Debuggability}$ | How quickly an on-call engineer can inspect *exactly* which step failed, inspect its state snapshot, and replay or fix it. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: Choosing the Right Vehicle for the Job}}$

Nobody uses one vehicle for every trip — you match the vehicle to the terrain, speed, and compliance rules:

* **LangGraph** is a **manual-transmission race car**: total precision on every corner, built-in telemetry and black-box flight recorder (`PostgresSaver` + LangSmith), unbeatable in heavy traffic or regulated circuits — though you shift every gear yourself.
* **CrewAI** is a **charter minibus**: pile a specialist crew inside by job title and hit the road in two hours flat — unmatched for showing investors a working demo *tomorrow*, though less fuel-efficient over a 1,000-mile precision haul (until you add `Flows`).
* **Microsoft Agent Framework** *(AutoGen + Semantic Kernel unified)* is the **corporate fleet truck**: pre-wired into company security badges, compliance logs, and telemetry depots out of the box — built for large regulated enterprises standardized on Azure and mixed Python/C# teams.
* **OpenAI Agents SDK** is a **sleek single-brand EV**: minimal buttons, instant autopilot, built-in charging map (`WebSearchTool`, `FileSearchTool`, Tracing) — effortless if your company lives inside OpenAI's ecosystem.
* **Google ADK** is a **bullet train tuned for Google's rail network**: native multimodal Gemini streaming and Vertex AI orchestration if your organization runs on Google Cloud.

```mermaid
flowchart TB
    Q{"🤔 <b>What Drives This Project?</b>"}:::qPurple

    Q -- "Need strict audit, rollback,\ncustom loops & multi-provider" --> LG["🔵 <b>LangGraph 1.2+</b><br/><i>Primary Production Backbone</i>"]:::lgBlue
    Q -- "Need multi-agent MVP demo\nin 2–4 hours by role" --> CR["🟢 <b>CrewAI 1.15+</b><br/><i>Crews for speed + Flows for control</i>"]:::crGreen
    Q -- "Azure-committed enterprise,\nEntra ID & compliance" --> MAF["🟣 <b>MS Agent Framework 1.0+</b><br/><i>AutoGen + Semantic Kernel Unified</i>"]:::mafPurple
    Q -- "GPT-centric, low complexity,\nwant fastest built-in tools" --> OAI["🟠 <b>OpenAI Agents SDK</b><br/><i>Handoffs + Hosted Tools + Sessions</i>"]:::oaiOrange
    Q -- "GCP / Vertex AI &\nGemini Multimodal native" --> ADK["⚪ <b>Google ADK 2.x</b><br/><i>GCP & Gemini Workflows</i>"]:::adkGrey

    LG --> PORT["🔌 <b>Portable Tools & Handoffs:</b> MCP (Module 3.4) + A2A v1.0"]:::portBar
    CR --> PORT
    MAF --> PORT
    OAI --> PORT
    ADK --> PORT

    classDef qPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef lgBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef crGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef mafPurple fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px,color:#4A148C
    classDef oaiOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef adkGrey fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
    classDef portBar fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Notice the bottom bar in the diagram: **all five frameworks converge on the exact same tool standard (`MCP`, Module 3.4) and inter-agent standard (`A2A`)**. Choosing a framework in 2026 no longer locks away your databases or tools — it is purely a trade-off between **Control vs. Speed-to-Demo vs. Cloud Ecosystem vs. Provider Simplicity**.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-FRAMEWORK%20DEEP%20COMPARISON-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How Each Contender Compares (Architect Reference)}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Where to Invest Your Hands-On Time}}$
> * $\color{#00C853}\blacktriangleright$ **Primary Deep Mastery (`~75% JD`):** **LangGraph** (`Module 3.1`) — your default production orchestrator.
> * $\color{#00C853}\blacktriangleright$ **Secondary Must-Know (`~55–65% JD`):** **CrewAI (Crews + Flows)** (`Lesson 02`) — frequently required in IT consulting & enterprise rapid-delivery JDs (TCS, Infosys, Accenture).
> * $\color{#FFB300}\blacktriangleright$ **Enterprise Specialist (`~48% JD`):** **Microsoft Agent Framework & Semantic Kernel** (`Lesson 03`) — crucial for Azure-native / regulated clients.
> * $\color{#757575}\blacktriangleright$ **Awareness (`~35% JD`):** **OpenAI Agents SDK** (`Lesson 04`) and **Google ADK** (covered right below).

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Per-Framework Reference Profiles}}$

#### (a) `🟢 Core` LangGraph (`1.2.x` + LangChain `1.x`) — Your Primary Backbone
* **What and why:** Explicit graph-based orchestration (`StateGraph`, `create_agent`, `Command`, `Send`) giving you deterministic edges, rollback checkpoints, and clean human pauses.
* **Key Features:**
  * Highest production readiness (`AsyncPostgresSaver`, durability modes `sync`/`async`/`exit`, time-travel replay).
  * Native streaming across nested subgraphs (`astream(..., subgraphs=True)`).
  * Tight integration with LangSmith Observability and Deployment (`Phase 4`).
* **Minimal Footprint:** `StateGraph(State)` + `add_node` / `add_conditional_edges` + `.compile(checkpointer=cp)`.
* **✅ Use when:** Complex multi-step or long-running agents; regulated industries needing exact audit trails, deterministic guardrails, or HITL approvals; multi-provider routing.
* **🚫 Avoid when $\rightarrow$ use CrewAI:** You need a quick role-based multi-agent prototype running in half a day for a stakeholder pitch.
* **⚠️ Gotcha:** Highest upfront graph/state wiring ceremony — overkill for simple linear prompt chains or quick demos.

#### (b) `🟢 Core` CrewAI (`1.15.x`) — Fastest Role-Based Prototyping + Flows
* **What and why:** Describe agents by job title (**Role, Goal, Backstory**), attach **Tasks**, and let a **Crew** collaborate — plus **Flows** (`@start`, `@listen`, `@router`) when you need deterministic orchestration around Crews.
* **Key Features:**
  * Fastest path from blank folder to multi-agent demo (2–4 hours).
  * Built-in `Process.sequential` and `Process.hierarchical` manager delegation.
  * Native MCP support (`mcps=` / `MCPServerAdapter` in `Lesson 02`) and A2A protocol interoperability (covered in `Module 3.4 Lesson 04`).
* **Minimal Footprint:** `Agent(role=..., goal=..., backstory=...)` + `Task(...)` + `Crew(...).kickoff()`.
* **✅ Use when:** Rapid PoCs, editorial/research/content pipelines, or consulting engagements where CrewAI is explicitly mandated in the JD.
* **🚫 Avoid when $\rightarrow$ use LangGraph:** High-volume production paths demanding tight token efficiency, fine-grained step-level time travel, or complex nested approval gates.
* **⚠️ Gotcha:** Pure autonomous Crews spend significantly more tokens chatting internally than a tight LangGraph graph — always introduce CrewAI **Flows** or port critical paths to LangGraph as volume scales!

#### (c) `🟡 Occasional` Microsoft Agent Framework (`1.0+ GA`) and Semantic Kernel
* **What and why:** Released GA in **April 2026**, **Microsoft Agent Framework (`agent-framework`)** unifies Microsoft's experimental **AutoGen** multi-agent research with **Semantic Kernel's** production plugin architecture (`Kernel`, `KernelPlugin`, `KernelFunction`). *(Note: standalone AutoGen is now archived/maintenance-only!)*
* **Key Features:**
  * Dual first-class SDK parity in **Python** (`agent-framework`) and **C#** (`Microsoft.Agents.AI`), allowing mixed-language engineering teams to share agent patterns.
  * Native Azure Entra ID (Azure AD) identity, Azure AI Foundry connectors (`FoundryChatClient`), OpenTelemetry tracing, and Durable Execution (`Durable Extension`).
  * Plugin-based dependency design (`@tool` / `@kernel_function`) that keeps AI skills modular and testable.
* **Minimal Footprint:** `Agent(client=FoundryChatClient(...), tools=[...])` or SK `Kernel()` + `KernelPlugin`.
* **✅ Use when:** Large regulated enterprises standardized on Azure, teams maintaining both Python and C# services, or strict corporate Entra ID / compliance mandates.
* **🚫 Avoid when $\rightarrow$ use LangGraph:** Cloud-agnostic startups or teams wanting the largest open-source community ecosystem.
* **⚠️ Gotcha:** Outside the Microsoft/Azure ecosystem, its cloud connectors add unnecessary weight; also always pin verified PyPI package versions (`agent-framework`) rather than pulling unpinned floating releases (`Lesson 03`).

#### (d) `⚪ Reference / Awareness` OpenAI Agents SDK (`0.24.x`)
* **What and why:** OpenAI's lightweight, low-boilerplate framework built around `Agent`, `Runner`, `handoffs`, `@function_tool`, `Sessions`, and built-in Guardrails + Dashboard Tracing (`Lesson 04`).
* **Key Features:**
  * Minimal code to launch handoffs (`agent_a` handing off to `agent_b`) and `agent.as_tool()`.
  * Zero-setup OpenAI Hosted Tools (`WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`, `HostedMCPTool`) plus `SandboxAgent` support.
  * Can call 100+ non-OpenAI models via LiteLLM adapter, though hosted tools & tracing shine brightest on OpenAI models.
* **Minimal Footprint:** `Agent(name=..., instructions=..., handoffs=[...])` + `await Runner.run(...)`.
* **✅ Use when:** Small-to-medium GPT-centric workflows wanting minimal boilerplate, built-in tracing, and instant OpenAI hosted tools.
* **🚫 Avoid when $\rightarrow$ use LangGraph:** Complex stateful control graphs, rich Postgres/Redis durability, or multi-provider fallback routing where OpenAI hosted tools cannot run on Anthropic/Ollama!
* **⚠️ Gotcha:** Lean heavily on `WebSearchTool` / `FileSearchTool` and your Phase 4 multi-provider fallback (`LiteLLM`) can no longer transparently swap providers without rewriting those tool integrations!

#### (e) `⚪ Reference / Awareness` Google ADK (`google-adk 2.x`)
* **What and why:** Google's modular agent toolkit offering `LlmAgent` alongside deterministic workflow agents (`SequentialAgent`, `ParallelAgent`, `LoopAgent`), tight Vertex AI deployment, and native A2A interoperability.
* **Key Features:**
  * First-class multimodal & real-time bidirectional audio/video streaming (`Gemini Live API`).
  * Multi-language SDKs (Python, TypeScript, Go, Java).
* **✅ Use when:** GCP-committed organizations running Gemini-first multimodal or Vertex AI Agent Engine workloads.
* **🚫 Avoid when $\rightarrow$ use LangGraph / CrewAI:** AWS, Azure, or multi-cloud open-source deployments.
* **⚠️ Gotcha:** Limited value outside GCP/Gemini-heavy teams.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. The Weighted Architect Scorecard (2026 Comparison)}}$

| $\color{#4A148C}\textsf{\textbf{Dimension}}$ | $\color{#0D47A1}\textsf{\textbf{LangGraph 1.2}}$ | $\color{#2E7D32}\textsf{\textbf{CrewAI 1.15}}$ | $\color{#4A148C}\textsf{\textbf{MS Agent Fwk}}$ | $\color{#BF360C}\textsf{\textbf{OpenAI SDK}}$ | $\color{#455A64}\textsf{\textbf{Google ADK}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Control Flow Precision** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ (⭐⭐⭐⭐ w/ Flows) | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Speed to First Demo** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ (2–4 hrs) | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Token Efficiency** | ⭐⭐⭐⭐⭐ | ⭐⭐ (Crews) / ⭐⭐⭐⭐ (Flows) | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Persistence & Rollback** | ⭐⭐⭐⭐⭐ (Postgres/Redis) | ⭐⭐⭐ (`@persist` Flows) | ⭐⭐⭐⭐ (Durable Ext) | ⭐⭐⭐ (Sessions) | ⭐⭐⭐ (Vertex) |
| **2-AM Debuggability** | ⭐⭐⭐⭐⭐ (Time Travel) | ⭐⭐⭐ | ⭐⭐⭐⭐ (OTel) | ⭐⭐⭐⭐ (Traces) | ⭐⭐⭐⭐ |
| **Enterprise Cloud Fit** | Cloud-Agnostic | Cloud-Agnostic | Azure / Mixed Python+C# | OpenAI-First | GCP / Vertex AI |
| **MCP and A2A Support** | Native (`MCPAdapter`) | Native (`mcps=` + A2A) | Native | Native (`HostedMCPTool`) | Native |

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle: The Winning Architect Answer}}$
> Never declare *"X is the best framework."* Instead, give the two-phase hybrid answer hiring managers love:
> *"For **rapid stakeholder discovery**, we prototype role-based flows in **CrewAI** in 48 hours using **MCP** for data tools so nothing gets thrown away. Once requirements stabilize and we need **strict audit trails, Postgres crash recovery, and tight token budgets**, we promote the core orchestration into **LangGraph** — or **Microsoft Agent Framework** if the client mandates Azure Entra ID compliance across mixed Python and C# teams."*

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In real organizations, framework selection is rarely permanent from day zero — it follows a **maturity curve** and increasingly a **composed architecture**:
* Your team might prototype a research team in **CrewAI** this Friday, keep low-risk internal helpers on **OpenAI Agents SDK**, and run mission-critical financial operations on **LangGraph** — while all of them connect to the exact same PostgreSQL and SharePoint **MCP servers** (`Module 3.4`) and coordinate via **A2A**.
* Remember from **Module 3.1 Lesson 06 (Portfolio Project 2)**: building the exact same Supervisor–Worker assistant in **LangGraph** and then benchmarking a quick **CrewAI** implementation (`Lesson 02` next) gives you empirical token-cost numbers you can quote straight in interviews!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Building Hands-On CrewAI Crews, Flows and Portfolio Benchmark:** Taught next in **Lesson 02** (`02 CrewAI Crews and Flows.md`).
> * $\color{#0288D1}\blacktriangleright$ **Hands-On Microsoft Agent Framework and Semantic Kernel Plugins:** Taught in **Lesson 03** (`03 Microsoft Agent Framework and Semantic Kernel.md`).
> * $\color{#0288D1}\blacktriangleright$ **Hands-On OpenAI Agents SDK (`WebSearchTool`, Guardrails, `Runner`):** Covered in **Lesson 04** (`04 OpenAI Agents SDK.md`).
> * $\color{#0288D1}\blacktriangleright$ **How All Five Frameworks Share Tools via MCP and Talk via A2A:** Covered in **Module 3.4**.
> * $\color{#0288D1}\blacktriangleright$ **Multi-Provider Failover Routing (`LiteLLM`) and Cost Dashboards:** Covered in **Phase 4 (Module 4.4)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-SCENARIO%20PLAYBOOK-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Decision Playbook: Scenario to Framework}}$

| $\color{#4A148C}\textsf{\textbf{Real-World Client Scenario}}$ | $\color{#00695C}\textsf{\textbf{Recommended Pick}}$ | $\color{#BF360C}\textsf{\textbf{Decisive Reasoning}}$ |
| :--- | :--- | :--- |
| Regulated fintech assistant needing human approval pauses, SQL audit logs & crash recovery | **LangGraph 1.2+** | Explicit graph control + `AsyncPostgresSaver` durability + time-travel inspection. |
| Consulting pitch needing 4 collaborative agents (Researcher, Analyst, Writer, Editor) by Friday | **CrewAI 1.15+** | Role/goal definitions yield a working demo in hours; harden later with Flows or LangGraph. |
| Global enterprise locked into Azure Entra ID, OpenTelemetry, and mixed Python + C# teams | **Microsoft Agent Framework** | Unifies AutoGen + SK with native Entra ID, OTel, and Python/C# parity out of the box. |
| Lean SaaS product deeply committed to GPT models needing web search + file search fast | **OpenAI Agents SDK** | Hosted tools + handoffs + built-in tracing deliver lowest setup overhead. |
| GCP media startup building real-time Gemini Live multimodal voice/video agents | **Google ADK 2.x** | Native Vertex AI deployment + Gemini Live bidirectional streaming support. |

---

![Errors](https://img.shields.io/badge/MYTH%20BUSTERS-COMMON%20MISCONCEPTIONS%20%26%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🧠 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Misconceptions and Silent Architectural Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Common Industry Misconceptions}}$

| $\color{#880E4F}\textsf{\textbf{Misconception}}$ | $\color{#1B5E20}\textsf{\textbf{Late-2026 Reality}}$ |
| :--- | :--- |
| *"One framework is objectively the best for everything."* | Every framework trades **control vs. speed vs. cloud gravity vs. lock-in**. Picking LangGraph for a 2-hour pitch or CrewAI for a banking ledger are both architectural errors. |
| *"AutoGen vs Semantic Kernel is still a split choice."* | **AutoGen was retired into maintenance mode** when Microsoft shipped **Microsoft Agent Framework 1.0 GA (April 2026)** unifying AutoGen + SK. |
| *"Picking CrewAI or OpenAI SDK permanently traps our tools."* | Standardizing tools behind **MCP servers (`Module 3.4`)** lets you swap orchestrators later while keeping 100% of your database/API integrations intact! |
| *"CrewAI can never handle deterministic branching."* | CrewAI added **Flows** (`@start`, `@listen`, `@router`, `@persist`) specifically to wrap Crews inside deterministic state machines. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Architectural Failure Modes (Zero Code Errors, Project Failure)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: The Demo-to-Production Token Multiplier}}$
> Teams spin up an autonomous CrewAI `Process.hierarchical` demo with 4 agents, love the demo, and deploy it straight to 20,000 daily users. Nothing throws an error — yet monthly LLM bills come back **4×–6× higher than projected** because autonomous role-based agents spend thousands of hidden tokens negotiating between manager and workers! **Rule:** Always benchmark token consumption per query before graduating a prototype, and switch high-volume paths to explicit `Flows` or `LangGraph`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 2: Hidden Lock-In via Hosted Provider Tools}}$
> Adopting OpenAI Agents SDK because *"it supports LiteLLM too!"* while building core workflows on `WebSearchTool` and `FileSearchTool` creates an invisible trap. The day an outage hits OpenAI or compliance demands switching to self-hosted Llama / Claude (`Phase 4.4`), those OpenAI-only hosted tools silently cease working! **Rule:** Keep critical enterprise tools inside portable **MCP servers** (`Module 3.4`) instead of vendor-proprietary hosted tools whenever provider portability matters.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 3: Resumé-Driven Over-Engineering (or Under-Engineering)}}$
> Spending 3 weeks hand-crafting a 12-node LangGraph system for a 2-day internal hack misses deadlines; conversely, putting a zero-persistence quickstart script behind a regulated enterprise workflow fails security review months later. Match **stakes and lifecycle** first!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

* $\color{#2E7D32}\bullet$ **LangGraph 1.2+:** Explicit graphs + Postgres/Redis durability + Time Travel $\rightarrow$ **complex, regulated, long-running production default**.
* $\color{#2E7D32}\bullet$ **CrewAI 1.15+:** Role/Goal/Backstory Crews + event-driven Flows $\rightarrow$ **fastest multi-agent prototyping + consulting JD staple**.
* $\color{#2E7D32}\bullet$ **Microsoft Agent Framework 1.0+:** AutoGen + SK unified (Python & C#) $\rightarrow$ **Azure / Entra ID / compliance enterprises**.
* $\color{#2E7D32}\bullet$ **OpenAI Agents SDK:** `Agent` + `Runner` + `handoff` + Hosted Tools $\rightarrow$ **GPT-centric, lowest friction**.
* $\color{#2E7D32}\bullet$ **Google ADK 2.x:** Gemini Live + Vertex AI workflows $\rightarrow$ **GCP-native multimodal stacks**.
* $\color{#2E7D32}\bullet$ **Portability Rule:** Put shared data tools inside **MCP servers** so changing your orchestrator later never forces rewriting your tools!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Enterprise Architect Interview Scenario)}}$
You are interviewing as Lead AI Architect and asked to pick the agent framework for **two completely different engagements**:
* **Engagement A:** A global healthcare enterprise running strictly on Azure with Entra ID governance, mixed Python AI services and C# core APIs, and strict OpenTelemetry compliance auditing.
* **Engagement B:** An independent logistics startup needing a custom multi-agent dispatch orchestrator with step-by-step PostgreSQL crash resumption, multi-provider failover (OpenAI $\rightarrow$ Anthropic $\rightarrow$ local Llama), and custom human approval gates.

**Which framework do you choose for each, and why would swapping them hurt both clients?**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 2 (Preventing Lock-In and Prototype Bloat)}$
A startup founder asks: *"Can we demo a 4-agent research team in CrewAI by Friday without locking ourselves out of migrating the heavy workflows to LangGraph later?"* **What two architectural rules do you give the team right now?**

<details>
<summary><b>🔍 Click to Reveal the Answers and Architect Playbook</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Matching Framework to Ecosystem and Stakes:}}$
* **Engagement A $\rightarrow$ Microsoft Agent Framework (with Semantic Kernel plugin patterns):** Native Azure Entra ID integration, built-in OpenTelemetry compliance telemetry, and dual Python/C# SDK parity eliminate months of custom auth/telemetry glue inside an Azure-committed enterprise.
* **Engagement B $\rightarrow$ LangGraph:** Cloud-agnostic and model-agnostic, delivering unmatched explicit `StateGraph` routing, `AsyncPostgresSaver` durability (`sync`/`async`/`exit`), and clean `interrupt()` HITL gates while integrating cleanly with multi-provider routers (`LiteLLM`).
* **Why swapping hurts:** Putting Engagement A on LangGraph forces the team to maintain custom Entra ID and C# bridges manually; putting Engagement B on Microsoft Agent Framework adds Azure-centric dependencies when the startup explicitly wants cloud/provider agility.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Fast Demo Without Future Regret:}}$
1. **Wrap external databases and APIs inside MCP servers (`Module 3.4`) from Day 1:** Because both CrewAI (`mcps=`) and LangGraph (`MCPAdapter`) speak MCP natively, moving orchestration to LangGraph later requires **zero changes to tool/data code**.
2. **Use CrewAI Flows (`@start`, `@listen`, `@router`) for deterministic gates** and benchmark tokens per run early so autonomous Crew chatter doesn't silently blow API spend once real users arrive.

</details>

---

⏭️ **Ready to build with contender #2?** Let's jump straight into hands-on **CrewAI** — learning both role-based **Crews** (`Agent`, `Task`, `Crew`, `BaseTool`, MCP, Task Guardrails) **and** event-driven **Flows**, and benchmarking it directly against our Module 3.1 LangGraph assistant! Continue to [02 — CrewAI: Crews and Flows →](02%20CrewAI%20Crews%20and%20Flows.md) when you type **`Next`**!
