# $\Huge\color{#0D47A1}{\textsf{02 — CrewAI: Role-Based Crews and Event-Driven Flows}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(55--65%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/CrewAI-1.15%2B%20Crews%20%2B%20Flows-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.2** · **Lesson 2 of 4** · [← Prev: 01 Framework Decision Matrix](01%20Framework%20Decision%20Matrix.md) · [Phase 3 Index](../README.md) · [Next: 03 Microsoft Agent Framework and Semantic Kernel →](03%20Microsoft%20Agent%20Framework%20and%20Semantic%20Kernel.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Module 3.1**, LangGraph gave you surgical control over every state field, edge, and checkpoint — at the cost of explicitly designing `TypedDict` schemas, nodes, and routing functions. Now imagine a stakeholder walks in on Wednesday morning and says: *"I need a Researcher, a Financial Analyst, and an Executive Writer collaborating on market briefs by Thursday afternoon."* Writing explicit state machines for a fast exploratory prototype slows discovery down. **CrewAI** solves this by flipping the abstraction: you hire agents by **role, goal, and backstory**, assign **tasks** with strict **guardrails** and native **MCP** tools, and let a **Crew** collaborate — while pairing **Flows** (`@start`, `@listen`, `@router`) whenever you need deterministic branching and persistent state around those Crews.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Framework trade-offs (`Lesson 01`), explicit LangGraph supervisors (`Module 3.1.04` & `3.1.06`), and Pydantic validation (`Phase 0.1.22`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Delivering the **Portfolio Project 2 Bonus** (re-implementing your `3.1.06` Business Analyst in CrewAI and auditing real token spend vs. LangGraph) and connecting shared **MCP** servers (`Module 3.4`) straight into CrewAI agents.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** CrewAI appears explicitly in **~55–65% of AI engineering JDs** (especially across major consulting and fast-delivery enterprise practices). Knowing **both Crews and Flows** — plus empirical token efficiency numbers — proves you can prototype fast without letting autonomous agent chatter wreck production budgets!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| `Agent` (CrewAI) | A worker defined by `role`, `goal`, and `backstory` (its persona steers prompt behavior), equipped with tools and `mcps=`. |
| `Task` | A concrete work assignment with `description`, `expected_output`, optional Pydantic schema, and optional `guardrail=`. |
| `Crew` | A collaborative team bundling `agents` + `tasks` + a `Process` execution strategy. |
| `Process` | Team workflow mode: `sequential` (linear assembly line) or `hierarchical` (a manager LLM delegates dynamically). |
| `guardrail` | A validation check running on a `Task`'s output before the next agent sees it, returning feedback for automatic retry on failure. |
| `mcps=` | Native CrewAI `1.15+` `Agent` parameter connecting directly to MCP servers (`MCPServerHTTP` / `MCPServerStdio`) with optional tool filters. |
| `Flow` | CrewAI's event-driven orchestration layer (`@start`, `@listen`, `@router`) adding deterministic branching and `@persist` state around Crews. |
| `kickoff()` | The execution trigger (`crew.kickoff(inputs={...})` or `flow.kickoff()`) returning output plus `result.token_usage`. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: A Film Crew (Autonomy) vs. The Shooting Schedule (Control)}}$

Think about how a real film production operates:
1. **A Crew = Hiring Talent for Scenes:** You do not micromanage every single camera zoom. You cast a **Senior Researcher**, a **Data Analyst**, and an **Executive Writer** (`Agent` with role, goal, and backstory), hand each person a scene card (`Task` with what the finished output must look like), add a quality script supervisor (**Task Guardrail**), and shout *"Action!"* (`kickoff()`).
2. **A Flow = The Studio Shooting Schedule:** If Scene 1 fails a budget check, do not even call the film crew — branch straight to Finance (`@router`)! **Flows** give you explicit deterministic Python checkpoints (`@start`, `@listen`, `@router`, `@persist`), launching whole **Crews** only on the specific creative scenes where collaboration shines.

```mermaid
flowchart TB
    subgraph FLOW["🟢 Event-Driven Flow (Deterministic Control + @persist State)"]
        direction LR
        ST(["@start() fetch_request"]):::fBlue --> RT{"@router() classify_complexity"}:::fPurp
        RT -- "simple_faq" --> FAST["⚡ Direct Fast Reply<br/><i>Skips expensive Crew!</i>"]:::fTeal
        RT -- "deep_analysis" --> CREW
    end

    subgraph CREW["🟠 Role-Based Crew (Collaborative Autonomy via Process)"]
        direction LR
        A1["🔍 <b>Researcher Agent</b><br/><code>Task 1 + guardrail</code><br/><i>mcps=[MCPServerHTTP]</i>"]:::cAmber --> A2["📊 <b>Analyst Agent</b><br/><code>Task 2 + output_pydantic</code><br/><i>BaseTool</i>"]:::cAmber
        A2 --> A3["✍️ <b>Writer Agent</b><br/><code>Task 3 -> output_file</code>"]:::cGreen
    end

    classDef fBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef fPurp fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef fTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef cAmber fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef cGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Crews optimize for fast role-based collaboration; Flows optimize for deterministic control and cost efficiency.** Putting a **Flow** on the outside and **Crews** inside specific steps stops autonomous agents from wasting tokens on simple routing decisions!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core (Daily CrewAI Work):** `Agent`, `Task` (with `output_pydantic` + `guardrail=`), `Crew` (`Process.sequential`), custom `BaseTool`, native `mcps=`, and inspecting `result.token_usage`.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Production Hardening):** **Flows** (`@start`, `@listen`, `@router`, `@persist`) around Crews, and **`Process.hierarchical`** when delegation genuinely depends on intermediate findings.
> * $\color{#757575}\blacktriangleright$ **Legacy / Replace:** Older `crewai-tools[mcp]` `MCPServerAdapter` boilerplate (superseded by native `Agent(mcps=[...])` in CrewAI `1.15+`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{0. 15-Line Starter Brick: Plain Agent, Task and Crew}}$

Before adding custom tools, guardrails, or MCP servers, feel CrewAI's core triad (`Agent → Task → Crew`) in 15 lines:

```python
# pip install "crewai>=1.15.0" python-dotenv
import os
from crewai import Agent, Crew, Process, Task

MODEL_ID = os.getenv("CHAT_MODEL", "openai:gpt-6-luna")

researcher = Agent(
    role="SLA Researcher",
    goal="Summarize shipping delay policy for {topic}",
    backstory="Concise analyst who sticks strictly to facts.",
    llm=MODEL_ID,
    allow_delegation=False,
)
task = Task(
    description="Write a 2-bullet brief explaining {topic}.",
    expected_output="Two crisp plain-English bullet points.",
    agent=researcher,
)
result = Crew(agents=[researcher], tasks=[task], process=Process.sequential).kickoff(
    inputs={"topic": "4-day delivery delay refunds"}
)
print(result.raw)
print("Tokens used:", result.token_usage)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Building a Guardrailed Crew With Custom}}$ `BaseTool` $\large\color{#BF360C}{\textsf{and Optional MCP Preview}}$

Notice how clean CrewAI `1.15+` is when combining a typed **`BaseTool`**, a **Task `guardrail=`** (preventing hallucinations before the next agent reads the result!), **Pydantic structured output**, and an **optional `mcps=` preview** *(MCP servers themselves are built step-by-step in `Module 3.4` — leave the `mcps=` lines commented out until then!)*:

```python
# pip install "crewai>=1.15.0" pydantic python-dotenv
import os
from typing import Type

from crewai import Agent, Crew, Process, Task
from crewai.tools import BaseTool
from dotenv import load_dotenv
from pydantic import BaseModel, Field

load_dotenv()
MODEL_ID = os.getenv("CHAT_MODEL", "openai:gpt-6-luna")


# --- 1) Custom CrewAI BaseTool (Typed Pydantic Schema) ---
class OrderInput(BaseModel):
    order_id: str = Field(description="Customer order ID like ORD-4419")


class LookupOrderTool(BaseTool):
    name: str = "lookup_order_metrics"
    description: str = "Fetch read-only order total and shipping delay days by order ID."
    args_schema: Type[BaseModel] = OrderInput

    def _run(self, order_id: str) -> str:
        # In production, call parameterized DB or MCP server!
        return f"Order {order_id}: $240.00 total, delayed 4 business days."


# --- 2) Optional Forward-Preview: Native CrewAI 1.15+ MCP (Taught in Module 3.4) ---
# Uncomment once you build your Streamable HTTP MCP server in Module 3.4:
# from crewai.mcp import MCPServerHTTP
# from crewai.mcp.filters import create_static_tool_filter
# policies_mcp = MCPServerHTTP(
#     url="http://localhost:8000/mcp",
#     headers={"Authorization": "Bearer dev-acme-jwt"},
#     tool_filter=create_static_tool_filter(allowed_tool_names=["list_policy_docs"]),
# )


# --- 3) Task Guardrail (Validates Task Output BEFORE Passing Downstream!) ---
def verify_citations_and_numbers(task_output) -> tuple[bool, str]:
    """Programmatic guardrail: reject vague summaries lacking concrete numbers."""
    text = task_output.raw
    if "$" not in text and "ORD-" not in text:
        return (False, "Output must cite the exact order ID and dollar figure. Retry accurately.")
    return (True, text)


# --- 4) Define Role-Based Agents ---
investigator = Agent(
    role="Senior Support Investigator",
    goal="Gather exact order figures and SLA policy facts for {customer_request}",
    backstory="Meticulous enterprise analyst who never guesses numbers without tool proof.",
    llm=MODEL_ID,
    tools=[LookupOrderTool()],
    # mcps=[policies_mcp],     # Uncomment when Module 3.4 local MCP server is running on :8000!
    max_iter=5,                # Safety loop limit so agent cannot spin endlessly
    allow_delegation=False,    # Prevent wasteful chatter in sequential crews!
    verbose=True,
)

writer = Agent(
    role="Customer Communications Lead",
    goal="Turn verified facts into a crisp 3-bullet customer update.",
    backstory="Clear, empathetic executive communicator.",
    llm=MODEL_ID,
    allow_delegation=False,
    verbose=True,
)


# --- 5) Define Tasks + Guardrail + Structured Output ---
class ClientBrief(BaseModel):
    headline: str
    bullet_points: list[str]
    recommended_credit_usd: float


t_investigate = Task(
    description="Investigate this request using tools: {customer_request}",
    expected_output="Exact order status, delay days, and dollar amount.",
    agent=investigator,
    guardrail=verify_citations_and_numbers,
    guardrail_max_retries=2,
)

t_draft = Task(
    description="Draft a concise client response from the verified investigation facts.",
    expected_output="Structured ClientBrief with headline, bullets, and credit USD.",
    agent=writer,
    context=[t_investigate],   # Explicitly feeds t_investigate output into t_draft
    output_pydantic=ClientBrief,
)


# --- 6) Assemble Crew & Inspect Token Usage ---
crew = Crew(
    agents=[investigator, writer],
    tasks=[t_investigate, t_draft],
    process=Process.sequential,
    verbose=True,
)

if __name__ == "__main__":
    result = crew.kickoff(inputs={"customer_request": "Check order ORD-4419 delay and SLA impact."})
    print("\nStructured Output:", result.pydantic)
    print("Token Audit:", result.token_usage)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Deep Reference: Process Sequential vs. Hierarchical (Real Trade-Offs)}}$

#### (a) `🟢 Core` `Process.sequential`
* **What and why:** Tasks execute strictly top-to-bottom in the list order (`t_investigate` $\rightarrow$ `t_draft`), passing outputs automatically via `context=[...]`.
* **Key Features:** Predictable step count, lowest token overhead, easiest to debug and attach per-task guardrails.
* **Syntax:** `Crew(agents=[...], tasks=[t1, t2], process=Process.sequential)`
* **✅ Use when:** Fixed multi-step pipelines (research $\rightarrow$ analyze $\rightarrow$ draft $\rightarrow$ review) — **90% of CrewAI builds**.
* **🚫 Avoid when $\rightarrow$ use `Process.hierarchical` or `Flow`:** The next specialist depends unpredictably on what Task 1 uncovers.
* **⚠️ Gotcha:** Leaving `allow_delegation=True` or forgetting explicit `context=[t1]` makes tasks skip upstream findings or bounce back unexpectedly.

#### (b) `🟡 Occasional` `Process.hierarchical`
* **What and why:** Creates an overarching **Manager** LLM (`manager_llm=` or custom `manager_agent=`) that reads all tasks, picks which worker executes what, reviews their drafts, and delegates follow-ups dynamically.
* **Key Features:** Mirrors a LangGraph Supervisor (`Module 3.1.04`) with minimal setup code.
* **Syntax:** `Crew(agents=[sql_agent, doc_agent, api_agent], tasks=[main_task], process=Process.hierarchical, manager_llm=MODEL_ID)`
* **✅ Use when:** Open-ended investigations where you cannot pre-determine which specialist goes first.
* **🚫 Avoid when $\rightarrow$ use `Process.sequential` or LangGraph:** Cost-sensitive production workloads or strict deterministic workflows!
* **⚠️ Gotcha:** The Manager LLM re-reads worker descriptions and intermediate outputs on *every* delegation cycle — routinely burning **`2×–4×` more tokens** than sequential crews or an explicit LangGraph `Command` supervisor!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Event-Driven Flows: Deterministic Control +}}$ `@persist`

When you need `if/else` routing, parallel event fans, or persistent state **without** paying an LLM manager to route simple rules, wrap Crews inside a **`Flow`**:

```python
from crewai.flow.flow import Flow, listen, router, start
from crewai.flow.persistence import persist
from pydantic import BaseModel


class TriageFlowState(BaseModel):
    ticket_text: str = ""
    urgency: str = "LOW"
    final_response: str = ""


@persist()   # Automatically saves SQLite state snapshot after each Flow step!
class SupportFlow(Flow[TriageFlowState]):

    @start()
    def classify_ticket(self):
        # Deterministic keyword / fast classifier — costs $0 before spinning up a Crew!
        if "500" in self.state.ticket_text or "outage" in self.state.ticket_text.lower():
            self.state.urgency = "HIGH"
        else:
            self.state.urgency = "LOW"

    @router(classify_ticket)
    def route_by_urgency(self):
        return "run_crew_path" if self.state.urgency == "HIGH" else "fast_faq_path"

    @listen("fast_faq_path")
    def answer_fast(self):
        self.state.final_response = "Please check status.company.com for standard updates."

    @listen("run_crew_path")
    def escalate_with_crew(self):
        # Summon the full CrewAI Crew ONLY for complex high-urgency tickets!
        out = crew.kickoff(inputs={"customer_request": self.state.ticket_text})
        self.state.final_response = out.raw
```

* **✅ Use when:** Real-world CrewAI apps needing deterministic routing (`@router`), input validation before burning Crew tokens, or durable `@persist()` checkpoints.
* **🚫 Avoid when $\rightarrow$ use LangGraph (`3.1`):** Complex cyclical tool loops requiring per-step `AsyncPostgresSaver` time-travel replay and nested `interrupt()` approval webhooks (`3.5.02`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Portfolio Project 2 Benchmark: CrewAI vs. LangGraph Token Audit}}$

Remember the **Portfolio Project 2 Bonus** from your Road Map and `Module 3.1.06` (`"Implement the same supervisor pattern in CrewAI and compare token usage & development time"`). When you recreate your 3-worker Enterprise Business Analyst (`SQL`, `Document RAG`, `FX API`) in CrewAI `Process.hierarchical` vs. **Module `3.1.06` LangGraph (`Command` + Structured Routing)**, here is the exact trade-off your portfolio README should capture:

```diff
- ❌ CREWAI PROCESS.HIERARCHICAL (Fastest Setup, Higher Token Burn):
-    • Dev time: ~1–2 hours (role/goal/backstory + manager_llm).
-    • Token usage on 3-worker query: typically ~5,500–9,000 tokens
-      (manager prompts + worker backstories + internal delegation chatter repeated each hop!).
-    • Checkpointing: Flow-level @persist(), coarser step replay than LangGraph.

+ ✅ LANGGRAPH 1.2 COMMAND SUPERVISOR (Module 3.1.06 — Tightest Token Efficiency):
+    • Dev time: ~4–6 hours (explicit StateGraph + RouteDecision + AsyncPostgresSaver).
+    • Token usage on exact same 3-worker query: typically ~2,200–3,800 tokens
+      (zero role-backstory padding; workers get only `messages[-1:]` and return 1-line summaries!).
+    • Checkpointing: Every super-step persisted in Postgres with time travel & interrupt().
```

> **How to Run the Live Benchmark Yourself:** Call `res_crew = hier_crew.kickoff(...)` and print `res_crew.token_usage` (`total_tokens`, `prompt_tokens`, `completion_tokens`), then compare against LangGraph's `usage_metadata` token counts on the exact same question (`"Look up ACME Corp's Q3 spend, check contract rebate, convert to EUR"`). Publishing that real table in your GitHub `README.md` is a **massive Senior Architect differentiator**!

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Role-Based Crews Cost More Tokens}}$
> Every CrewAI `Agent` injects its full **`role` + `goal` + `backstory` + task `expected_output` + delegation instructions** into the system prompt on every iteration — and in `Process.hierarchical`, a separate Manager agent conducts natural-language back-and-forth with workers. By contrast, a hand-tuned **LangGraph** graph isolates worker prompts (`state["messages"][-1:]`) and uses a compact structured enum (`RouteDecision`) with zero persona padding — trading a bit more upfront Python code for **~40–60% lower token spend** at scale!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Your battle-tested architect workflow for CrewAI:
1. **Use `Crew` (`Process.sequential`) + `guardrail=` + `mcps=`** when spinning up fast 2-to-4-hour stakeholder demos or editorial/research pipelines.
2. **Always wrap production Crews inside a `Flow`** (`@start` $\rightarrow$ `@router` $\rightarrow$ `@listen`) so simple queries skip Crew startup completely.
3. **Measure `result.token_usage`** early — if autonomous `Process.hierarchical` chatter inflates token bills at production volume, migrate the hot path into **LangGraph (`Module 3.1`)** while keeping the exact same **MCP servers (`Module 3.4`)** untouched!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Directly Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Azure-Native Multi-Agent Framework (AutoGen + Semantic Kernel Unified):** Covered next in **Lesson 03 (`03 Microsoft Agent Framework and Semantic Kernel.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Deep Tool Hardening (Parameterized SQL, Anti-SSRF REST, Filesystem Jail):** Covered in **Module 3.3 (`03 Practical Tool Implementations.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Building Your Standalone OAuth 2.1 Streamable HTTP MCP Server:** Covered in **Module 3.4**.
> * $\color{#0288D1}\blacktriangleright$ **Production Cost Dashboards and Trace Evaluation Across Frameworks:** Covered in **Phase 4**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This Option}}$ | $\color{#BF360C}\textsf{\textbf{Because (Trade-Off)}}$ |
| :--- | :---: | :--- | :--- |
| **Process Mode** | `🟢 Core` | `Process.sequential` vs `Process.hierarchical` | Fixed pipeline, lowest token cost $\rightarrow$ `sequential` · Dynamic delegation $\rightarrow$ `hierarchical` (+ monitor tokens!). |
| **Control Layer** | `🟢 Core` | Raw `Crew` vs `Flow` + `Crew` | Quick 1-off demo $\rightarrow$ Raw `Crew` · Deterministic routing, pre-checks & `@persist` $\rightarrow$ `Flow`. |
| **MCP Wiring** | `🟢 Core` | Native `Agent(mcps=[...])` vs `crewai-tools` `MCPServerAdapter` | CrewAI `1.15+` builds $\rightarrow$ native `mcps=` (`MCPServerHTTP` + filter) · Older repos $\rightarrow$ `MCPServerAdapter`. |
| **Output Enforcement** | `🟢 Core` | `output_pydantic` + `guardrail=` vs raw text | Always attach `guardrail=` + `output_pydantic` when feeding downstream apps or APIs. |
| **CrewAI vs. LangGraph** | `🟢 Core` | **CrewAI** vs **LangGraph** | 2–4 hr role-based demo / CrewAI JD $\rightarrow$ CrewAI · High-QPS token efficiency, time travel & HITL $\rightarrow$ LangGraph. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ValidationError: manager_llm or manager_agent required` | Enabled `process=Process.hierarchical` without providing `manager_llm`. | Pass `manager_llm=MODEL_ID` (or a custom `manager_agent`) to `Crew(...)`. |
| `ImportError: cannot import name 'create_static_tool_filter'` | Tried importing `create_static_tool_filter` directly from `crewai.mcp`. | Import `from crewai.mcp.filters import create_static_tool_filter`. |
| `KeyError` or literal `{topic}` left inside output | Task description used `{topic}`, yet `kickoff(inputs={...})` omitted `"topic"`. | Match every `{placeholder}` key inside `kickoff(inputs={"topic": ...})`. |
| `Guardrail` stops failing silently / crashes on bad return type | Guardrail function returned a bare `bool` or string instead of a `(bool, Any)` tuple. | Always return `(True, validated_output)` or `(False, "Clear retry feedback")`. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{2. Silent Production Failure Modes (Zero Exceptions, Budget and Quality Damage)}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1: Unbounded}$ `Process.hierarchical` $\color{#B71C1C}\textsf{Token Multipliers}$
> Deploying a 4-agent `Process.hierarchical` Crew with `allow_delegation=True` and no `max_iter` runs cleanly in dev — yet under real traffic, manager + worker delegation loops quietly consume **`2×–4×` more tokens** per query than an explicit LangGraph `Command` graph! **Fix:** Set `allow_delegation=False` on `sequential` workers, cap `max_iter=5`, inspect `result.token_usage` in CI, and wrap Crews inside deterministic `Flows`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 2: Missing}$ `guardrail=` $\color{#D84315}\textsf{Letting Bad Intermediate Drafts Cascade}$
> In a 3-task sequential Crew, if Task 1 (`Researcher`) fails to find real numbers and writes an apologetic guess, Task 2 and Task 3 cheerfully polish that fabricated guess into a sleek executive memo! **Fix:** Attach a deterministic `guardrail=` function on Task 1 verifying required IDs, citations, or schema fields *before* Task 2 ever starts.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Leaving}$ `mcps=` $\color{#D84315}\textsf{Unfiltered Across Multi-Server Connects}$
> Connecting an `Agent(mcps=[server])` without `tool_filter=create_static_tool_filter(...)` exposes every administrative or destructive tool on that MCP server directly to an autonomous role-playing agent! Always whitelist only the exact read/safe tool names each agent's role requires.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from crewai import Agent, Crew, Process, Task
from crewai.flow.flow import Flow, listen, router, start
from crewai.mcp import MCPServerHTTP
from crewai.mcp.filters import create_static_tool_filter

# 1. Agent + Native Filtered MCP + Bounded Iterations
a = Agent(role="Analyst", goal="...", backstory="...", max_iter=5, allow_delegation=False,
          mcps=[MCPServerHTTP(url="http://localhost:8000/mcp",
                              tool_filter=create_static_tool_filter(allowed_tool_names=["find_orders"]))])

# 2. Task + Guardrail + Structured Pydantic Output
t = Task(description="Analyze {q}", expected_output="...", agent=a,
         guardrail=lambda out: (True, out.raw) if "$" in out.raw else (False, "Include $ amount"),
         output_pydantic=MySchema)

# 3. Crew + Token Audit
res = Crew(agents=[a], tasks=[t], process=Process.sequential).kickoff(inputs={"q": "ORD-4419"})
# Inspect: res.raw | res.pydantic | res.token_usage
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Crews = Autonomy (`role`/`goal`/`backstory`); Flows = Control (`@start`, `@router`, `@listen`, `@persist`).**
* $\color{#2E7D32}\bullet$ **Default to `Process.sequential` + `allow_delegation=False`:** Reserve `Process.hierarchical` for genuinely dynamic delegation and monitor `result.token_usage`.
* $\color{#2E7D32}\bullet$ **Gate Every Critical Task:** Attach `guardrail=` + `output_pydantic` so hallucinations fail early before downstream agents polish them.
* $\color{#2E7D32}\bullet$ **Modern MCP:** Prefer native `Agent(mcps=[MCPServerHTTP(..., tool_filter=...)])` in `1.15+` (importing filters from `crewai.mcp.filters`).

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Crews vs. Flows + Token Optimization)}}$
You built a 3-agent `Process.hierarchical` Crew for a support portal that handles both simple password-reset FAQs (70% of traffic) and complex multi-step order+SLA audits (30% of traffic). After launch, `result.token_usage` shows average cost per ticket is `4×` higher than expected. **How do you redesign this inside CrewAI (or across CrewAI + LangGraph) without rewriting your tools?**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 2 (Task Guardrails and MCP Filtering)}$
Inside a 2-step sequential Crew (`Investigator` $\rightarrow$ `Writer`), `Investigator` sometimes outputs `"I couldn't reach the tool, assuming standard $50 refund"` — and `Writer` happily mails that fake `$50` guess to the customer! Meanwhile, `Investigator` sees all 15 tools on a shared MCP server including `delete_order`. **What exact two CrewAI parameters fix both issues?**

<details>
<summary><b>🔍 Click to Reveal the Answers and Fixes</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Cutting the 4× Token Spike Without Losing Tool Code:}}$
1. **Wrap inside a CrewAI `Flow` (`@start` + `@router`):** Run a cheap deterministic/small classifier first so the 70% simple FAQs take a direct single-step path and **never spin up the multi-agent Crew**.
2. **Switch the Crew from `Process.hierarchical` to `Process.sequential`** (with `allow_delegation=False` and `max_iter=5`) if the steps follow a known order — or port the core orchestration to **LangGraph `Command`** (`Module 3.1.06`) for minimal context bloat.
3. **Zero Tool Rewrites:** Because tools live behind **MCP (`mcps=` / `MCPAdapter`)**, moving between CrewAI and LangGraph reuses 100% of your backend integrations!

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}\textsf{Answer 2 — Stopping Hallucinated Cascades and Over-Privileged MCP Tools:}$
1. **Add `guardrail=` (and `guardrail_max_retries=2`) on the `Investigator` `Task`:** Validate that the output contains verified tool facts/IDs and no uncertainty phrases before `Writer` is ever allowed to run.
2. **Add `tool_filter=create_static_tool_filter(allowed_tool_names=[...])` inside `MCPServerHTTP(...)`:** Whitelist strictly read-only lookup tools inside `mcps=[...]` so `delete_order` never enters the agent's prompt!

</details>

---

⏭️ **Next:** Lesson 03 — [Microsoft Agent Framework and Semantic Kernel →](03%20Microsoft%20Agent%20Framework%20and%20Semantic%20Kernel.md) *(for Azure-committed enterprises and mixed Python/C# teams)*.
