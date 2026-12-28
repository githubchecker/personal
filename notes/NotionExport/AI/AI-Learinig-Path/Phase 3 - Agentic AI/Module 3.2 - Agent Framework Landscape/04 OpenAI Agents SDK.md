# $\Huge\color{#0D47A1}{\textsf{04 — OpenAI Agents SDK (Architect Awareness)}}$

[![Mode](https://img.shields.io/badge/Priority-ARCHITECT%20AWARENESS-7B1FA2?style=for-the-badge&logo=bookstack&logoColor=white)](#)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![JD Frequency](https://img.shields.io/badge/JD%20Signal-~35%25%20(Mandatory%20Awareness)-F57C00?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/SDK-openai--agents%20v0.24%2B-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.2** · **Lesson 4 of 4** · [← Prev: 03 Microsoft Agent Framework and Semantic Kernel](03%20Microsoft%20Agent%20Framework%20and%20Semantic%20Kernel.md) · [Phase 3 Index](../README.md) · [Next: Module 3.3 — 01 JSON Schema Tool Contracts →](../Module%203.3%20-%20Tools%20and%20Function%20Calling/01%20JSON%20Schema%20Tool%20Contracts.md)

---

> [!NOTE]
> ### 📖 $\color{#0D47A1}\textsf{Scope Badge:}$ `[ARCHITECT AWARENESS]` $\color{#0D47A1}\textsf{— Read Well, Build Lightly}$
> On the Fast Track, this lesson is **mandatory awareness** (`~35%` JD signal, rising alongside LangGraph). Know all four core primitives, its built-in hosted tools, its **exact limitations compared to LangGraph**, and when to recommend it. Only invest in deep hands-on coding here if your target company builds exclusively on OpenAI APIs!

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** Across **Lessons 01–03**, you learned three heavy-duty frameworks: **LangGraph** (graph state machines), **CrewAI** (role teams and flows), and **Microsoft Agent Framework** (Azure enterprise governance). What if a lean startup already runs 100% on OpenAI's Responses API and just wants an agent that searches the web, queries uploaded PDFs, runs Python snippets in the cloud, validates input safety, and delegates to a specialist — **without designing a graph schema or maintaining cloud infrastructure?** That exact lightweight gap is why OpenAI built the **OpenAI Agents SDK** *(the production successor to OpenAI's earlier experimental `Swarm` project)*.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** ReAct loops (`Module 3.1.02`), multi-agent delegation (`Module 3.1.04`), and the Framework Decision Matrix (`Lesson 01`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Completing the 2026 Framework Landscape before zooming deep into universal **JSON-Schema Tool Contracts (`Module 3.3`)** shared across every framework.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Appearing alongside LangGraph in JDs, this SDK is your textbook recommendation for *"GPT-centric, fast-to-ship, low-to-medium workflow complexity"* — **and** knowing where its OpenAI lock-in breaks down prevents costly rewrites later!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| `Agent` | Core object bundling an LLM (`model`), `instructions`, `tools`, `handoffs`, and `input_guardrails` / `output_guardrails`. |
| `Runner` | The execution loop driver (`Runner.run()`, `Runner.run_sync()`, `Runner.run_streamed()`) capped by `max_turns`. |
| $\color{#0D47A1}\mathbf{Handoff}$ | Transferring the live conversation control permanently from Agent A to specialist Agent B (`handoffs=[...]`). |
| `agent.as_tool()` | Wrapping a specialist Agent like a sub-tool so the **parent Agent keeps control** and merges the result. |
| $\color{#00695C}\mathbf{Hosted\space Tools}$ | Pre-built tools running inside OpenAI's cloud (`WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`). |
| `@function_tool` | Decorator converting any Python function + docstring into a validated tool automatically. |
| $\color{#4A148C}\mathbf{Guardrail}$ | An input (`@input_guardrail`) or output (`@output_guardrail`) validation gate that halts unsafe/off-topic requests fast. |
| `Session` | Built-in memory adapter (`SQLiteSession`, Redis, SQLAlchemy) storing turn history automatically between `Runner` runs. |
| `SandboxAgent` | Newer 2026 agent class attaching isolated file/shell workspace sandboxes (E2B, Modal, Cloudflare, Docker) for long coding runs. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: A Hotel Concierge Desk}}$

Think of walking into a luxury single-brand hotel:
* You speak first to the **Front Concierge (`Triage Agent`)**.
* **Two ways they handle tricky requests:**
  1. **`handoffs=[billing_agent]` (Transfer the Call):** *"Hold on, I'll transfer you directly to our Billing Desk — they'll handle the rest of your conversation!"* Control moves permanently to the specialist.
  2. **`specialist.as_tool()` (Ask Behind the Desk):** The Concierge steps to the back room, asks the Legal Desk one quick question, comes back, and answers you personally. **The Concierge stays in charge!**
* Meanwhile, **Security Guardrails** check requests at the door, the **Hotel Ledger (`Session`)** remembers what you asked earlier today, and the **Phone Switchboard (`OpenAI Tracing`)** records every call automatically on your OpenAI dashboard.

```mermaid
flowchart LR
    subgraph H1["🔄 Style A: handoffs=[billing] (Control Transfers)"]
        direction LR
        U1["👤 User"]:::uBlue --> TR["🛎️ <b>Triage Agent</b>"]:::aPurple
        TR -- "handoff()" --> BL["💳 <b>Billing Agent</b><br/><code>Replies directly to User</code>"]:::bOrange
    end

    subgraph H2["🔧 Style B: specialist.as_tool() (Parent Retains Control)"]
        direction LR
        U2["👤 User"]:::uBlue --> ORCH["👔 <b>Orchestrator Agent</b>"]:::aPurple
        ORCH -- "calls as tool" --> SPEC["🔍 <b>Search Agent</b><br/><code>Returns summary back</code>"]:::cTeal
        SPEC --> ORCH
    end

    classDef uBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef aPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef bOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef cTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> The OpenAI Agents SDK trades LangGraph's explicit graph control and multi-cloud checkpoint power for **radical simplicity**: `Agent`, `Runner`, `handoff`/`as_tool`, `Guardrails`, and `Hosted Tools` — playable in under 30 lines of Python!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. All Four Core Primitives + Hosted Tools in Action}}$

Notice the exact Python SDK syntax (unlike pseudocode calling `agent_a.handoff_to(...)`, the real SDK passes `handoffs=[...]` or wraps with `handoff(...)` / `as_tool(...)`):

```python
# pip install openai-agents pydantic
import asyncio
from agents import (
    Agent,
    CodeInterpreterTool,
    FileSearchTool,
    GuardrailFunctionOutput,
    Runner,
    SQLiteSession,
    WebSearchTool,
    function_tool,
    handoff,
    input_guardrail,
    trace,
)
from pydantic import BaseModel


# --- 1) Custom Python Tool via @function_tool ---
@function_tool
def lookup_order(order_id: str) -> str:
    """Look up internal shipping status for an order ID."""
    return f"Order {order_id}: Delivered 3 days late."


# --- 2) Input Guardrail (blocks off-topic or abusive prompts BEFORE wasting main agent tokens!) ---
class SafetyDecision(BaseModel):
    is_blocked: bool
    reason: str


import os
MODEL_NAME = os.getenv("CHAT_MODEL_NAME", "gpt-6-luna")

guardrail_checker = Agent(
    name="SafetyGate",
    model=MODEL_NAME,
    instructions="Set is_blocked=True if the user asks for private passwords or illegal tasks.",
    output_type=SafetyDecision,
)


@input_guardrail(run_in_parallel=True)   # Runs concurrently to save latency!
async def safety_guardrail(ctx, agent, user_input):
    res = await Runner.run(guardrail_checker, user_input, context=ctx.context)
    return GuardrailFunctionOutput(
        output_info=res.final_output,
        tripwire_triggered=res.final_output.is_blocked,
    )


# --- 3) Specialist Agents + OpenAI Hosted Tools ---
research_agent = Agent(
    name="WebAndFileResearcher",
    model=MODEL_NAME,
    instructions="Research live web updates or uploaded corporate policies. Cite sources.",
    tools=[
        WebSearchTool(),                                     # Hosted live internet search
        FileSearchTool(vector_store_ids=["vs_policy_123"]),  # Hosted OpenAI vector store search
        CodeInterpreterTool(),                               # Hosted Python sandbox
    ],
)

orders_agent = Agent(
    name="OrdersSpecialist",
    model=MODEL_NAME,
    instructions="Help customers inspect delayed orders accurately.",
    tools=[lookup_order],
)


# --- 4) Triage Agent Using Handoffs + Manager-Style `as_tool()` + Guardrail ---
triage_agent = Agent(
    name="FrontDeskTriage",
    model=MODEL_NAME,
    instructions="Route order issues to OrdersSpecialist, or consult the Research tool for policies.",
    handoffs=[handoff(orders_agent)],        # Control transfers to OrdersSpecialist
    tools=[
        research_agent.as_tool(              # Parent KEEPS control and reads research summary
            tool_name="consult_policy_researcher",
            tool_description="Search company policies or live web updates.",
        )
    ],
    input_guardrails=[safety_guardrail],
)


# --- 5) Run with Sessions + Built-In OpenAI Dashboard Tracing ---
async def main():
    session = SQLiteSession("user_sam_thread_01")
    with trace(workflow_name="SupportDeskRun"):     # Auto-streams spans to OpenAI Traces Dashboard!
        result = await Runner.run(
            triage_agent,
            "Please check order 4419.",
            session=session,
            max_turns=8,                            # Always cap turns to avoid MaxTurnsExceeded surprises!
        )
        print("Final Output:", result.final_output)


if __name__ == "__main__":
    asyncio.run(main())
```

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Built-In Tool Types and 2026 Additions (Quick Reference)}}$

* $\color{#00C853}\blacktriangleright$ **Hosted OpenAI Tools (`🟢 OpenAI Responses API Only`):**
  * `WebSearchTool(search_context_size="medium")`: Live internet search managed on OpenAI servers.
  * `FileSearchTool(vector_store_ids=[...])`: Managed vector RAG over OpenAI Vector Stores.
  * `CodeInterpreterTool()`: OpenAI-hosted Python math/data analysis sandbox.
  * `HostedMCPTool(...)`: Lets OpenAI's server invoke remote MCP endpoints directly.
* $\color{#FFB300}\blacktriangleright$ **Multi-Provider Support (`🟡 Via LiteLLM`):** You *can* pass `model="litellm/anthropic/claude-sonnet-4"` or Ollama models — **but** OpenAI Hosted Tools (`WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`) stop working on non-OpenAI models because they execute inside OpenAI's Responses API!
* $\color{#757575}\blacktriangleright$ **2026 `SandboxAgent` (`⚪ Awareness`):** Added in 2026 to mount persistent workspace sandboxes (E2B, Modal, Cloudflare, Docker) for long multi-hour coding runs with file edits and shell commands.

> [!NOTE]
> ### $\color{#0D47A1}\textsf{Under the Hood: The}$ `Runner` $\color{#0D47A1}\textsf{Loop}$
> `Runner.run()` executes a clean ReAct loop automatically:
> 1. Run `input_guardrails` (in parallel when `run_in_parallel=True`) and call the current `Agent`'s model.
> 2. If the model returns final structured/text output and zero tool/handoff calls $\rightarrow$ run `output_guardrails`, save `Session`, and exit with `RunResult.final_output`.
> 3. If it requests a handoff $\rightarrow$ swap `current_agent = target_agent` and loop.
> 4. If it calls `@function_tool` or `agent.as_tool()` $\rightarrow$ execute, append observations, and loop up to `max_turns`.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Remember the architectural boundary so you ace interviews cleanly:
* **Recommend OpenAI Agents SDK When:** A team builds **GPT-centric** internal tools, customer triage bots, or research helpers of low-to-medium complexity, wants zero-setup OpenAI Tracing, and loves managed `WebSearchTool` / `FileSearchTool`.
* **Switch to LangGraph When:** You need **multi-provider failover** (`Azure OpenAI` $\rightarrow$ `Anthropic` $\rightarrow$ `Ollama`), **PostgreSQL step-level time travel**, **parallel `Send()` fan-out**, or **explicit deterministic compliance workflows** that cannot risk pure prompt-driven routing!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **How `@function_tool` JSON Schemas Work Under Every Framework:** Taught deeply next in **Module 3.3 (`01 JSON Schema Tool Contracts.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Universal MCP Servers Replacing Vendor-Locked Hosted Tools:** Built in **Module 3.4**.
> * $\color{#0288D1}\blacktriangleright$ **Running Sandboxed Code Outside OpenAI (E2B & Docker):** Covered in **Module 3.5 Lesson 01**.
> * $\color{#0288D1}\blacktriangleright$ **Multi-Provider Failover Routing (`LiteLLM Router`) and Guardrail Evaluation:** Covered in **Phase 4**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Option A vs Option B}}$ | $\color{#BF360C}\textsf{\textbf{Architect Rule of Thumb}}$ |
| :--- | :---: | :--- | :--- |
| **Delegation Style** | `🟢 Core` | `handoffs=[...]` vs `agent.as_tool()` | Customer talks directly to specialist $\rightarrow$ `handoffs` · Main agent stays in control & synthesizes $\rightarrow$ `as_tool()`. |
| **Search & Code Tools** | `🟡 Aware` | Hosted Tools (`WebSearchTool`) vs MCP Servers | OpenAI-only speed $\rightarrow$ Hosted Tools · Multi-provider portability (`Phase 4`) $\rightarrow$ MCP Servers (`Module 3.4`). |
| **SDK vs LangGraph** | `🟢 Core` | **OpenAI Agents SDK** vs **LangGraph** | Lean GPT-only apps $\rightarrow$ OpenAI SDK · Complex branching, multi-provider routing & Postgres time travel $\rightarrow$ LangGraph. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `MaxTurnsExceeded` exception | Agent exceeded default/configured `max_turns` looping on unclear tool errors. | Set explicit `max_turns=10` + handle failure gracefully or improve tool docstrings. |
| `InputGuardrailTripwireTriggered` | An `@input_guardrail` flagged `tripwire_triggered=True` on unsafe input. | Catch `InputGuardrailTripwireTriggered` around `Runner.run()` and return a polite policy refusal. |
| Hosted tool fails with non-OpenAI LiteLLM model | Used `WebSearchTool` / `FileSearchTool` while swapping `model="litellm/claude-..."`. | Hosted tools require OpenAI's Responses API; swap to `@function_tool` or MCP for other providers. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{2. Silent Production Failure Modes (Zero Exceptions, Latency and Lock-In Traps)}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: Output Guardrail Latency Stacking (No Parallel Flag)}}$
> Unlike `@input_guardrail(run_in_parallel=True)` (which checks user input *concurrently* alongside the model call), **output guardrails execute strictly sequentially** after the answer finishes! Stacking 3 LLM-based `@output_guardrail` checks silently **adds 3× extra LLM latency** to every user response. Keep output guardrails lean and deterministic wherever possible!

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 2: Silent Lock-In Behind}$ `WebSearchTool` $\color{#D84315}\textsf{and}$ `FileSearchTool`
> Teams adopt OpenAI Agents SDK thinking *"we can always flip models via LiteLLM later."* Six months later, `Phase 4` demands an Anthropic fallback during an OpenAI outage — only to discover core flows depend on `FileSearchTool` and `CodeInterpreterTool`, which **cannot run on non-OpenAI models**!

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Leaving}$ `max_turns=None` $\color{#D84315}\textsf{on Open Loops}$
> Disabling `max_turns` removes your safety brake — a stuck tool loop burns budget indefinitely with zero circuit breaker. Always keep `max_turns` tightly bounded!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from agents import Agent, Runner, WebSearchTool, FileSearchTool, CodeInterpreterTool, function_tool, handoff, trace

@function_tool
def ping(x: str) -> str:
    """Short tool description."""
    return x

sub = Agent(name="Sub", instructions="...", tools=[WebSearchTool()])
main = Agent(name="Main", instructions="...", handoffs=[handoff(sub)], tools=[ping])
# with trace("MyRun"):
#     res = Runner.run_sync(main, "Hi", max_turns=8)
#     print(res.final_output)
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **4 Primitives:** `Agent` + `Runner` + `handoffs` / `as_tool()` + `@function_tool` (+ `Guardrails`, `Sessions`, `trace()`).
* $\color{#2E7D32}\bullet$ **Hosted Tools:** `WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool` — super fast on OpenAI, unavailable when routing to other providers.
* $\color{#2E7D32}\bullet$ **Decision Rule:** GPT-centric + straightforward loop $\rightarrow$ OpenAI Agents SDK · Stateful control + multi-provider fallback $\rightarrow$ LangGraph.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (OpenAI SDK vs. LangGraph)}}$
A fast-moving B2B startup asks: *"We are 100% committed to GPT-4o, need web search + PDF search working by tomorrow, and only need simple triage into 2 specialists. Should we use LangGraph or OpenAI Agents SDK — and what single architectural condition would flip that recommendation later?"*

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 2 (}$`handoffs` $\color{#D32F2F}\textsf{vs}$ `as_tool()`$\color{#D32F2F}\textsf{)}$
You want your `FrontDesk` agent to query a `ComplianceChecker` agent, review its answer alongside billing numbers, and **write the final blended response itself**. Should you register `ComplianceChecker` via `handoffs=[ComplianceChecker]` or `ComplianceChecker.as_tool()`?

<details>
<summary><b>🔍 Click to Reveal the Answers and Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Matching Simplicity vs. Future Portability:}}$
* **Right Now $\rightarrow$ OpenAI Agents SDK:** `WebSearchTool`, `FileSearchTool`, `handoffs`, and built-in `trace()` get the startup live in hours with near-zero boilerplate.
* **What Flips It to LangGraph Later:** Requiring **multi-provider failover** (e.g., failing over to Anthropic/local models — which breaks OpenAI Hosted Tools), **strict PostgreSQL step-level time travel**, or **complex non-linear branching / HITL approval graphs**.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Keeping Orchestrator Control:}}$
* Use **`ComplianceChecker.as_tool()`**! Calling `handoffs=[ComplianceChecker]` transfers conversation control permanently to `ComplianceChecker`, meaning it replies straight to the user without returning control to `FrontDesk` to blend with billing data. Wrapping via `.as_tool()` keeps `FrontDesk` firmly in the driver's seat!

</details>

---

🎉 **Module 3.2 Complete!** You now command the entire 2026 agent framework landscape (**LangGraph**, **CrewAI**, **Microsoft Agent Framework / Semantic Kernel**, **OpenAI Agents SDK**, and **Google ADK**). Notice one universal truth across **every single framework**: an agent is only as reliable as its **Tool Contracts**. Next, let's zoom into how LLMs actually call your Python functions safely! Continue to [Module 3.3 — 01 JSON Schema Tool Contracts →](../Module%203.3%20-%20Tools%20and%20Function%20Calling/01%20JSON%20Schema%20Tool%20Contracts.md) when you type **`Next`**!
