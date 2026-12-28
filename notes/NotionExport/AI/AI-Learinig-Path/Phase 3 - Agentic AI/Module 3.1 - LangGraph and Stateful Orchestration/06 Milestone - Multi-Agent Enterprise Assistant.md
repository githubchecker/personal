# $\Huge\color{#0D47A1}{\textsf{06 — Milestone: Multi-Agent Enterprise Assistant}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.1%20Capstone-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20BUILD%20(Portfolio%202)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/LangGraph-v1.2%2B%20Stateful%20Team-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.1** · **Lesson 6 of 7 (Capstone)** · [← Prev: 05 Advanced LangGraph Patterns](05%20Advanced%20LangGraph%20Patterns.md) · [Phase 3 Index](../README.md) · [Next: Module 3.2 — Framework Decision Matrix →](../Module%203.2%20-%20Agent%20Framework%20Landscape/01%20Framework%20Decision%20Matrix.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** Across **Lessons 01 through 05**, you mastered every single building block of LangGraph individually — `StateGraph` and reducers (`01`), `create_agent` + ReAct loops (`02`), PostgreSQL checkpointing (`03`), `Command` / `Send()` multi-agent teams (`04`), and Subgraphs + live UI streaming (`05`). Knowing isolated pieces is never enough in an interview or on the job: you have to assemble them into **one working, stateful, multi-agent backend**. This capstone builds the **Orchestration Skeleton of Portfolio Project 2 (Stateful Multi-Agent Business Analyst)**: one Supervisor coordinating three distinct specialists (**SQL Analyst**, **Document-RAG Researcher**, and **External REST API Worker**) with PostgreSQL durability and live progress streaming.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Every single lesson in Module 3.1 (`01`–`05`) plus your Phase 2 RAG Retriever pipeline.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** An iterative **Portfolio Project 2** codebase that we will benchmark in CrewAI (`Module 3.2`), harden with secure SQL/REST/Graph tools (`Module 3.3`), decouple over MCP (`Module 3.4`), and guard with human approval gates (`Module 3.5`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Being able to demo a live multi-agent assistant — showing real PostgreSQL checkpoint threads surviving container restarts and multi-step `Command` traces — proves **75%+ of the Phase 3 Lead / Architect bar** on its own.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-PROJECT%20SPECS-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{Architecture Specs and Project Layout}}$

Every component uses terminology from Modules `3.1.01`–`3.1.05` and the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Component}}$ | $\color{#00695C}\textsf{\textbf{Role in This Milestone}}$ | $\color{#0D47A1}\textsf{\textbf{Origin Lesson}}$ |
| :--- | :--- | :---: |
| **`TeamState`** | Tracks `messages` (`add_messages`), `hop_count`, and distilled findings safely. | `3.1.01` |
| **3 Specialist Workers** | Isolated `create_agent` workers with `ModelCallLimitMiddleware` + `ToolRetryMiddleware`. | `3.1.02` |
| **PostgreSQL Persistence** | `AsyncPostgresSaver` (`psycopg_pool` + `asetup()`) saving every super-step per `thread_id`. | `3.1.03` |
| **Supervisor Routing** | Structured `Command(goto=..., update=...)` hub-and-spoke delegation + `hop_count` guard. | `3.1.04` |
| **Live Progress UI** | `get_stream_writer()` + `astream(..., stream_mode=["updates", "messages", "custom"])`. | `3.1.05` |

### 📁 Recommended Project Directory Tree
```text
📁 enterprise-assistant/
├── 📄 pyproject.toml         # langgraph, langchain, langchain-openai, langgraph-checkpoint-postgres
├── 📄 .env                   # OPENAI_API_KEY, DATABASE_URL
├── 📄 langgraph.json         # Deployment manifest (optional Agent Server run via `langgraph dev`)
└── 📁 src/
    ├── 📄 tools.py           # Read-only starter tools for SQL, RAG, and REST API
    ├── 📄 workers.py         # Three focused create_agent workers
    ├── 📄 graph.py           # Supervisor StateGraph + Command routing + stream writer
    └── 📄 main.py            # Async runner with AsyncPostgresSaver + multi-turn demo + tests
```

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20BLUEPRINT-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — System Architecture and Upgrade Roadmap}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{How Requests Flow Through Your Team}}$

```mermaid
flowchart TB
    U(["👤 <b>User Query</b><br/><code>thread_id + durability='sync'</code>"]):::userBlue --> SUP{"👔 <b>Supervisor Node</b><br/><code>Structured RouteDecision + hop_count</code>"}:::supPurple

    SUP -- "Command(goto='sql_analyst')" --> SQL["🗄️ <b>SQL Analyst</b><br/><code>create_agent + query_sales_sql</code>"]:::sqlBlue
    SUP -- "Command(goto='doc_rag')" --> DOC["📄 <b>Document RAG</b><br/><code>create_agent + search_policies</code>"]:::docTeal
    SUP -- "Command(goto='api_worker')" --> API["🌐 <b>External API Worker</b><br/><code>create_agent + fetch_fx_rate</code>"]:::apiOrange

    SQL -- "Command(goto='supervisor')\n[distilled summary]" --> SUP
    DOC -- "Command(goto='supervisor')\n[distilled citations]" --> SUP
    API -- "Command(goto='supervisor')\n[distilled API facts]" --> SUP

    SUP -- "FINISH / hop_count >= 6" --> E(["🛑 <b>END — Grounded Reply</b>"]):::endGrey
    SUP <-. "Save / Load checkpoints per step" .-> PG[("🐘 <b>AsyncPostgresSaver</b><br/><code>PostgreSQL Durable State</code>")]:::pgGreen

    classDef userBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef supPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef sqlBlue fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1
    classDef docTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef apiOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef pgGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef endGrey fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
```

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{How Portfolio Project 2 Grows Across Phase 3}}$

Instead of trying to cram every Phase 3 topic before learning it, you build **Portfolio Project 2 iteratively** cleanly across the remaining modules:

```mermaid
flowchart LR
    M1["✅ <b>Module 3.1 (NOW)</b><br/><code>Supervisor + 3 Workers + Postgres</code>"]:::nowGreen --> M2["📊 <b>Module 3.2</b><br/><code>Compare vs CrewAI token cost</code>"]:::nextBlue
    M2 --> M3["🔒 <b>Module 3.3</b><br/><code>Harden SQL, REST and Graph tools</code>"]:::nextBlue
    M3 --> M4["🔌 <b>Module 3.4</b><br/><code>Decouple DB/Docs via MCP Server</code>"]:::nextBlue
    M4 --> M5["✋ <b>Module 3.5</b><br/><code>Add HITL interrupt() on writes</code>"]:::nextPurple

    classDef nowGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef nextBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef nextPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{Scope Discipline for Right Now}}$
> In this Milestone, keep the starter tools **strictly read-only and safe** (mocked/local SQLite or read-only sample tables + Phase 2 RAG hook). You will harden live SQL/REST authentication in **Module 3.3**, replace direct tool coupling with an **MCP Server** in **Module 3.4**, and add `interrupt()` human approvals for database writes in **Module 3.5**!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-STEP%20BY%20STEP%20BUILD-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — Complete Reference Implementation}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Step-by-Step Build Blueprint (Complete Runnable Assistant)}}$

Below is a clean, self-contained async script combining **Lessons 01–05** into a single working assistant:
* **Stage A (`$0.00` Offline Mock — default when `OPENAI_API_KEY` is unset or `USE_MOCK=1`):** Scripted supervisor & mock workers let you verify multi-hop routing, `hop_count` resets, and live streaming with **zero API key**.
* **Stage B (Live Cloud + Durable Postgres):** Set `OPENAI_API_KEY` (optional `CHAT_MODEL`, default `"openai:gpt-6-luna"`) and `DATABASE_URL`!

```python
# Stage A (offline $0.00): pip install langgraph langchain langchain-core pydantic
# Stage B (live cloud):    pip install langgraph "langchain[openai]" pydantic langgraph-checkpoint-postgres "psycopg[binary]" psycopg_pool
import asyncio
import os
from typing import Literal

from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware, ToolRetryMiddleware
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.tools import tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.config import get_stream_writer
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.types import Command
from pydantic import BaseModel, Field

MODEL_ID = os.getenv("CHAT_MODEL", "openai:gpt-6-luna")
IS_MOCK = os.getenv("USE_MOCK") == "1" or not os.getenv("OPENAI_API_KEY")


# =====================================================================
# STEP 1: Safe Read-Only Starter Tools (Hardened further in Module 3.3)
# =====================================================================
@tool
def query_sales_sql(metric_request: str) -> str:
    """Query read-only quarterly revenue and customer order figures."""
    # Starter dataset — in Module 3.3 you wire real parameterized SQL; in 3.4, MCP!
    return "SQL Result: ACME Corp Q3 spend = $128,400 across 14 enterprise invoices (EUR billing)."


@tool
def search_company_docs(topic: str) -> str:
    """Search company contracts, SLA rules, and refund policies via RAG."""
    # Plug your Phase 2 Hybrid RAG retriever function right here!
    return "RAG Citation [Contract_ACME_2026.pdf §8]: EUR clients receive a 5% volume rebate over $100k."


@tool
def fetch_fx_rate(currency_pair: str) -> str:
    """Call external REST currency API to fetch live exchange rate (e.g. 'USD_EUR')."""
    # Starter mock — Module 3.3 adds async httpx + retries + SSRF protection
    rates = {"USD_EUR": "0.92", "EUR_USD": "1.09"}
    return f"Live FX API: {currency_pair} = {rates.get(currency_pair.upper(), '1.00')}."


# =====================================================================
# STEP 2: Three Isolated Specialist Workers (Stage B Live vs Stage A Mock)
# =====================================================================
worker_guardrails = [
    ModelCallLimitMiddleware(run_limit=5, exit_behavior="end"),
    ToolRetryMiddleware(max_retries=2, tools=["query_sales_sql", "search_company_docs", "fetch_fx_rate"]),  # Always scope retries strictly to read-only/idempotent tools!
]

if IS_MOCK:
    sql_worker, doc_worker, api_worker = query_sales_sql, search_company_docs, fetch_fx_rate
else:
    from langchain.chat_models import init_chat_model

    sql_worker = create_agent(
        model=MODEL_ID,
        tools=[query_sales_sql],
        system_prompt="You are a concise SQL Analyst. Return exact numbers in 1-2 sentences.",
        middleware=worker_guardrails,
    )

    doc_worker = create_agent(
        model=MODEL_ID,
        tools=[search_company_docs],
        system_prompt="You are a Policy Researcher. Cite the exact document name and section.",
        middleware=worker_guardrails,
    )

    api_worker = create_agent(
        model=MODEL_ID,
        tools=[fetch_fx_rate],
        system_prompt="You are an External API Specialist. Report exact live values returned.",
        middleware=worker_guardrails,
    )


# =====================================================================
# STEP 3: Shared Team State & Structured Supervisor Routing
# =====================================================================
class EnterpriseState(MessagesState):
    hop_count: int


class SupervisorRoute(BaseModel):
    next_agent: Literal["sql_analyst", "doc_rag", "api_worker", "FINISH"] = Field(
        description="Choose next specialist or FINISH once all parts of the user question are answered."
    )
    task_instruction: str = Field(
        description="Focused single-step instruction for the chosen specialist, OR the final complete reply if FINISH."
    )


if IS_MOCK:
    print("Running Stage A: $0.00 Offline Mock Mode (set OPENAI_API_KEY for live mode)")
    _mock_routes = iter([
        SupervisorRoute(next_agent="sql_analyst", task_instruction="Look up ACME Corp Q3 spend."),
        SupervisorRoute(next_agent="doc_rag", task_instruction="Check ACME Corp contract rebate rule."),
        SupervisorRoute(next_agent="api_worker", task_instruction="Fetch USD_EUR FX rate."),
        SupervisorRoute(
            next_agent="FINISH",
            task_instruction="ACME Q3 spend: $128,400. Rebate (5% per Contract_ACME_2026.pdf §8): $6,420 (~€5,906.40 at 0.92).",
        ),
        SupervisorRoute(
            next_agent="FINISH",
            task_instruction="That 5% rebate comes from Contract_ACME_2026.pdf §8.",
        ),
    ])

    class _MockRouter:
        async def ainvoke(self, _messages):
            return next(_mock_routes)

    router_llm = _MockRouter()
else:
    router_llm = init_chat_model(MODEL_ID, temperature=0).with_structured_output(SupervisorRoute)


async def supervisor_node(
    state: EnterpriseState,
) -> Command[Literal["sql_analyst", "doc_rag", "api_worker", "__end__"]]:
    writer = get_stream_writer()
    hops = state.get("hop_count", 0)

    # Hard infinite-loop guard
    if hops >= 6:
        writer({"badge": "⚠️ Hop limit reached — finalizing answer..."})
        return Command(
            goto=END,
            update={"messages": [AIMessage(content="Max delegation hops reached; summarizing collected findings.")]},
        )

    writer({"badge": f"👔 Supervisor evaluating step {hops + 1}..."})
    system_prompt = {
        "role": "system",
        "content": (
            "You manage 3 specialists:\n"
            "- sql_analyst: customer revenue, invoices, numbers\n"
            "- doc_rag: contract terms, SLA rules, rebates, policy PDFs\n"
            "- api_worker: live FX conversion rates or external REST lookups\n"
            "Delegate one missing fact at a time. Choose FINISH only when you have every fact needed."
        ),
    }
    decision: SupervisorRoute = await router_llm.ainvoke([system_prompt, *state["messages"]])

    if decision.next_agent == "FINISH":
        writer({"badge": "✅ Supervisor synthesized final answer."})
        return Command(
            goto=END,
            update={"messages": [AIMessage(content=decision.task_instruction)]},
        )

    writer({"badge": f"🔀 Delegating to {decision.next_agent}..."})
    return Command(
        goto=decision.next_agent,
        update={
            "hop_count": hops + 1,
            "messages": [AIMessage(content=f"[Task for {decision.next_agent}] {decision.task_instruction}")],
        },
    )


# Helper invoking any async specialist cleanly and distilling context
async def _run_worker(worker, label: str, state: EnterpriseState) -> Command[Literal["supervisor"]]:
    writer = get_stream_writer()
    writer({"badge": f"⚙️ {label} working..."})
    # CRITICAL: Wrap the supervisor's AIMessage instruction as a HumanMessage!
    # Passing a bare AIMessage with zero HumanMessage is rejected by Anthropic/Gemini
    # and handled inconsistently by OpenAI.
    task_msg = HumanMessage(content=state["messages"][-1].content)
    if IS_MOCK:
        arg_name = next(iter(worker.args))
        summary = worker.invoke({arg_name: "USD_EUR" if arg_name == "currency_pair" else task_msg.content})
    else:
        res = await worker.ainvoke({"messages": [task_msg]})
        summary = res["messages"][-1].content
    return Command(
        goto="supervisor",
        update={"messages": [AIMessage(content=f"[{label}] {summary}")]},
    )


async def sql_node(state: EnterpriseState) -> Command[Literal["supervisor"]]:
    return await _run_worker(sql_worker, "SQL Analyst", state)


async def doc_node(state: EnterpriseState) -> Command[Literal["supervisor"]]:
    return await _run_worker(doc_worker, "Document RAG", state)


async def api_node(state: EnterpriseState) -> Command[Literal["supervisor"]]:
    return await _run_worker(api_worker, "External API", state)


# =====================================================================
# STEP 4: Build Builder Factory (Compiled with Checkpointer in main)
# =====================================================================
def build_assistant_builder() -> StateGraph:
    b = StateGraph(EnterpriseState)
    b.add_node("supervisor", supervisor_node)
    b.add_node("sql_analyst", sql_node)
    b.add_node("doc_rag", doc_node)
    b.add_node("api_worker", api_node)
    b.add_edge(START, "supervisor")
    return b


# =====================================================================
# STEP 5: Run Multi-Turn Stateful Session with Postgres or InMemory Fallback
# =====================================================================
async def run_demo():
    builder = build_assistant_builder()
    db_url = os.getenv("DATABASE_URL")

    if db_url:
        from psycopg_pool import AsyncConnectionPool
        from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

        async with AsyncConnectionPool(
            conninfo=db_url, max_size=10, kwargs={"autocommit": True, "prepare_threshold": 0}
        ) as pool:
            cp = AsyncPostgresSaver(pool)
            await cp.asetup()
            app = builder.compile(checkpointer=cp)
            await _execute_turns(app)
    else:
        print("⚠️ DATABASE_URL not set — running with InMemorySaver (set DATABASE_URL for Postgres!)")
        app = builder.compile(checkpointer=InMemorySaver())
        await _execute_turns(app)


async def _execute_turns(app):
    cfg = {
        "configurable": {"thread_id": "portfolio2-acme-audit"},
        "recursion_limit": 25,
    }

    # TURN 1: Multi-worker question requiring SQL + RAG + Live FX API!
    q1 = "Look up ACME Corp's Q3 spend, check their contract rebate rule, and convert the rebate to EUR."
    print(f"\n🧑 TURN 1: {q1}")
    async for mode, data in app.astream(
        {"messages": [HumanMessage(content=q1)], "hop_count": 0},
        config=cfg,
        stream_mode=["updates", "custom"],
        durability="sync",
    ):
        if mode == "custom":
            print("  ", data["badge"])
        elif mode == "updates":
            for node, delta in data.items():
                if "messages" in delta:
                    print(f"   [{node}] -> {delta['messages'][-1].content[:120]}...")

    # TURN 2: Follow-up relying on persisted memory (NO repeat of "ACME Corp"!)
    q2 = "Remind me which PDF clause gave them that rebate?"
    print(f"\n🧑 TURN 2: {q2}")
    # Reset hop_count=0 for every NEW user turn (NEVER pass hop_count=0 when resuming via None / Command!)
    res2 = await app.ainvoke({"messages": [HumanMessage(content=q2)], "hop_count": 0}, config=cfg)
    print("🤖 Answer:", res2["messages"][-1].content)

    # Inspect saved checkpoint audit trail!
    snap = await app.aget_state(cfg)
    print("\n🧾 Persisted Thread Messages:", len(snap.values["messages"]), "| Hops used:", snap.values["hop_count"])


if __name__ == "__main__":
    asyncio.run(run_demo())
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Production Verification Checklist (Definition of Done)}}$

Test every single acceptance check below before marking Module 3.1 complete:

1. **Single-Worker Routing Accuracy:**
   - [ ] Ask *"What was Q3 spend?"* $\rightarrow$ routes **only** to `sql_analyst`, then `FINISH`.
   - [ ] Ask *"What is our refund policy?"* $\rightarrow$ routes **only** to `doc_rag`, then `FINISH`.
   - [ ] Ask *"What is today's USD to EUR rate?"* $\rightarrow$ routes **only** to `api_worker`, then `FINISH`.
2. **Multi-Hop Composition:**
   - [ ] Turn 1 (`ACME Q3 spend` + `contract rebate` + `convert to EUR`) triggers **all three workers** cleanly across consecutive hops before synthesizing one unified answer.
3. **Cross-Turn Memory & Crash Survival:**
   - [ ] Turn 2 (*"Which PDF clause gave them that rebate?"*) resolves `"them"` from persisted state under the same `thread_id`.
   - [ ] With `DATABASE_URL` pointing to PostgreSQL, **kill and restart the Python script**, then send Turn 3 under the same `thread_id="portfolio2-acme-audit"` — confirm the assistant remembers Turns 1 & 2!
4. **Live Progress Streaming & Graceful Recovery:**
   - [ ] Live `custom` + `updates` stream events print step-by-step progress as workers execute (no 20-second silent freeze).
   - [ ] Temporarily force `fetch_fx_rate` to raise an error once $\rightarrow$ verify `ToolRetryMiddleware` catches/retries without crashing the Supervisor!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-PORTFOLIO%20DELIVERABLES-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — Portfolio Polish and What Comes Next}}$

To turn this repository into a standout **Portfolio Project 2 (`Stateful Multi-Agent Business Analyst`)**, make sure your GitHub repo ships with:
* **Architecture Diagram:** Export your Mermaid state diagram (`graph.get_graph().draw_mermaid()`) straight into `README.md`.
* **Checkpoint Audit Screenshot:** Capture `aget_state_history` output proving step-by-step delegation durability in PostgreSQL.
* **Stretch Upgrades as You Progress Through Phase 3:**
  * `Module 3.2.02`: Implement the exact same 3-worker workflow in **CrewAI** and publish a token-efficiency + dev-speed comparison table!
  * `Module 3.3.03`: Swap mock SQL/API helpers for real parameterized PostgreSQL, resilient `httpx` REST, and Microsoft Graph tools.
  * `Module 3.4.05`: Move PostgreSQL and Document Storage behind a standalone **MCP Server** (`Streamable HTTP`) so the agent has zero hard-coded DB imports.
  * `Module 3.5.02`: Add a Human-in-the-Loop **`interrupt()`** gate before any database write or customer email!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Comparing LangGraph vs CrewAI, Microsoft Agent Framework and OpenAI Agents SDK:** Covered immediately next in **Module 3.2**.
> * $\color{#0288D1}\blacktriangleright$ **Hardened SQL, REST, Filesystem, Microsoft Graph and Code-Exec Tools:** Built in **Module 3.3**.
> * $\color{#0288D1}\blacktriangleright$ **Decoupling Data Layers with Model Context Protocol (MCP) and A2A:** Built in **Module 3.4**.
> * $\color{#0288D1}\blacktriangleright$ **Sandboxed Execution and `interrupt()` Human Approval Gates:** Built in **Module 3.5**.
> * $\color{#0288D1}\blacktriangleright$ **Automated CI Evaluation (Ragas/DeepEval), LangSmith Traces, DLP & Cost Dashboards:** Built in **Phase 4**.

---

![Errors](https://img.shields.io/badge/DEBUGGING-MILESTONE%20TROUBLESHOOTING-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Milestone Troubleshooting and Silent Traps}}$

| $\color{#880E4F}\textsf{\textbf{Trap / Mistake}}$ | $\color{#BF360C}\textsf{\textbf{Why It Silently Breaks}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Resetting `hop_count: 0` on Turn 2?** | Wait — passing `{"messages": [q2]}` on Turn 2 leaves `hop_count` at whatever Turn 1 ended on (`3`)! Next turn hits `hop_count >= 6` early after just 3 more hops! | Reset `"hop_count": 0` on each **new user question** (`{"messages": [HumanMessage(content=q2)], "hop_count": 0}`)! |
| **Forgot `DATABASE_URL` in production** | Falls back quietly to `InMemorySaver`, losing sessions across containers/restarts. | Fail fast on startup in `ENV=prod` if `DATABASE_URL` is missing rather than falling back to RAM. |
| **Passing full `state["messages"]` (or bare `AIMessage`) into workers** | Floods every worker's prompt with noise, while an `AIMessage`-only slice is rejected by Anthropic/Gemini. | Wrap the latest instruction as `[HumanMessage(content=state["messages"][-1].content)]`! |
| **Using sync `PostgresSaver` inside `async def`** | Freezes Python's async event loop during DB checkpoint writes. | Always use `AsyncPostgresSaver` + `AsyncConnectionPool` with `await app.ainvoke` / `app.astream`. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-CAPSTONE%20CHECKLIST-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference — Milestone Smoke-Test Commands}}$

```bash
# 1. Stage A — $0.00 offline mock smoke test (zero API key, zero Postgres needed!)
python src/main.py

# 2. Start a local PostgreSQL instance quickly with Docker
docker run -d --name pg-agent -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=agent_db -p 5432:5432 postgres:16

# 3. Stage B — Run live with durable PostgreSQL checkpointing
export OPENAI_API_KEY="sk-..."
export CHAT_MODEL="openai:gpt-6-luna"
export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/agent_db?sslmode=disable"
python src/main.py
```

### $\color{#1B5E20}{\textsf{Module 3.1 Mastery Verified When You Can:}}$
* $\color{#2E7D32}\bullet$ Sketch the exact **Pregel super-step cycle** (`StateGraph`, reducers, `Command`, `Send()`) on a whiteboard.
* $\color{#2E7D32}\bullet$ Explain why **Checkpointer (`thread_id`)** and **Store (`namespace`)** solve separate memory problems.
* $\color{#2E7D32}\bullet$ Run and demonstrate live **multi-agent streaming** backed by **PostgreSQL durability**.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

Suppose a teammate deletes `"hop_count": 0` from **Turn 2** inside `_execute_turns(app)`:
```python
res2 = await app.ainvoke({"messages": [HumanMessage(content=q2)]}, config=cfg)
```
Suppose Turn 1 took **4 supervisor hops** (`hop_count = 4`), and then the user asks **3 more short follow-up questions** on that same `thread_id`. **Why did our real code explicitly pass `"hop_count": 0` when starting Turn 2 inside `_execute_turns`, what silent bug happens if you omit it on Turn 3, AND why must you NOT pass `"hop_count": 0` when resuming from a crash or HITL pause?**

<details>
<summary><b>🔍 Click to Reveal the Answer and Fix</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{The Per-Turn Counter Reset Bug:}}$
* **What happens:** Because `hop_count` is an **overwrite** field stored inside the `AsyncPostgresSaver` checkpoint for that `thread_id`, omitting `"hop_count": 0` when starting Turn 2 leaves `hop_count` sitting at `4`! Turn 2 bumps it to `5`, and Turn 3 hits `if hops >= 6:` **on its very first delegation** — cutting off a legitimate question prematurely!
* **The One-Line Fix:** Whenever a **new user message** enters the graph, explicitly reset the per-turn hop counter in the input dictionary:
```python
res2 = await app.ainvoke(
    {"messages": [HumanMessage(content=q2)], "hop_count": 0},
    config=cfg,
)
```
*(Important note: never pass `"hop_count": 0` when resuming after a crash or human pause via `ainvoke(None, config)` — only when starting a fresh user turn!)*

</details>

---

🎉 **Module 3.1 Complete!** You now master LangGraph inside and out. Before locking into LangGraph for every project, an AI Architect must answer one critical question: **When is LangGraph overkill, and when should you pick CrewAI, Microsoft Agent Framework, or the OpenAI Agents SDK instead?** Continue to [Module 3.2 — 01 Framework Decision Matrix →](../Module%203.2%20-%20Agent%20Framework%20Landscape/01%20Framework%20Decision%20Matrix.md) when you type **`Next`**!
