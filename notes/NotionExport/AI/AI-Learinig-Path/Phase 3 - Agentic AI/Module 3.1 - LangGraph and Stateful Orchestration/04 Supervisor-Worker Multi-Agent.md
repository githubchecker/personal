# $\Huge\color{#0D47A1}{\textsf{04 — Supervisor-Worker Multi-Agent Topologies}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(65%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/LangGraph-v1.2%2B%20Multi--Agent-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.1** · **Lesson 4 of 7** · [← Prev: 03 Memory and Persistence](03%20Memory%20and%20Persistence.md) · [Phase 3 Index](../README.md) · [Next: 05 Advanced LangGraph Patterns →](05%20Advanced%20LangGraph%20Patterns.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Lesson 03**, you gave a single ReAct agent durable PostgreSQL memory and long-term entity recall. Now scale up the business requirements: your enterprise assistant must query SQL databases, search 10,000 internal PDFs via RAG, trigger billing REST APIs, and summarize 50 quarterly reports at once. If you dump **20 different tools** and a 4-page instruction manual onto **one** agent, accuracy collapses. The prompt bloats, the LLM confuses similar tool names, SQL debug chatter pollutes RAG reasoning, and one slow task blocks everything else. The solution matches how real engineering teams scale: **specialize and delegate**. You split the work across focused **Worker Agents** (SQL, Docs, API) coordinated by a **Supervisor Agent**, and fan out heavy batch work in parallel using `Send()`.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `StateGraph`, `operator.add` reducer (`Lesson 01`), ReAct `create_agent` + tool loops (`Lesson 02`), and `PostgresSaver` thread persistence (`Lesson 03`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Composable subgraphs and production deployment (`Lesson 05`), the Module 3.1 Enterprise Assistant Capstone (`Lesson 06`), and multi-agent framework comparisons (`Module 3.2`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** "Multi-agent supervisor patterns" appears in **~65% of Lead / Architect JDs**. Choosing the *topology* — when to isolate subagents as tools, when to wire explicit `Command` handoffs, and when to fan out with `Send()` — is one of the primary system-design questions in senior interviews.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Multi\text{-}Agent\space System}$ | An architecture where several focused AI agents collaborate, each owning a narrow slice of tools and expertise. |
| $\color{#0D47A1}\mathbf{Topology}$ | The communication map deciding which agents can route tasks or hand off context to which other agents. |
| $\color{#0D47A1}\mathbf{Supervisor\space Agent}$ | The central coordinator that reads the user goal, delegates subtasks to specialists, and combines their answers. |
| $\color{#0D47A1}\mathbf{Worker\space Agent}$ | A domain specialist (SQL Analyst, Document RAG, External API) with tight instructions and only 2–4 relevant tools. |
| $\color{#4A148C}\mathbf{Handoff}$ | Passing active execution control (along with shared context) from one agent to another. |
| `Command` | A LangGraph return object letting a node **update State AND pick the next destination node in one atomic move** (`Command(goto=..., update=...)`). |
| `Command.PARENT` | A flag inside `Command(..., graph=Command.PARENT)` telling a nested subgraph to route directly back to a node in its *parent* graph. |
| `Send` | A dynamic fan-out object spawning **N parallel copies** of a worker node in the next super-step, each receiving its own custom input payload. |
| $\color{#00695C}\mathbf{Map\text{-}Reduce}$ | Splitting one big list into parallel worker tasks (**Map** via `Send`), then combining all outputs inside a single **Aggregation Node** (**Reduce**). |
| $\color{#00695C}\mathbf{Aggregation\space Node}$ | The convergence node positioned after parallel `Send()` branches that merges all collected worker outputs into one coherent summary. |
| $\color{#BF360C}\mathbf{Subagents\text{-}as\text{-}Tools}$ | Wrapping specialist `create_agent` workers inside `@tool` functions so a Supervisor calls teammates just like normal tools. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: A Project Manager vs. An Overworked Solo Freelancer}}$

Imagine hiring one person to investigate a customer dispute that involves checking accounting databases, reading a 200-page legal contract, and filing an insurance claim. One overloaded worker juggling 20 manuals keeps flipping to the wrong page.

Instead, you hire an **Engineering Lead (Supervisor)** with three crisp specialists:
1. **The SQL Analyst (`sql_agent`):** Only touches database schemas and SQL. Ignores legal contracts.
2. **The Document Researcher (`doc_agent`):** Only searches policy PDFs via RAG. Ignores live APIs.
3. **The External API Clerk (`api_agent`):** Only calls shipping and billing APIs.

When a complex request arrives (*"Find what our policy says about storm delays, check order 4419 in SQL, and check live carrier status"*), the **Supervisor** reads the request, delegates Step 1 to the **Document Researcher**, reads the clean summary returned, delegates Step 2 to the **SQL Analyst**, and finally synthesizes one clean answer for the user!

And what if the user asks *"Summarize all 25 vendor contracts attached here"*? Instead of reading them one by one, the Supervisor launches **25 parallel clones (`Send`)** of a contract reader simultaneously, lets them drop summaries into a shared bin (`operator.add`), and has one **Aggregation Node** combine the final report!

```mermaid
flowchart TB
    subgraph HUB["🟣 Pattern A/B: Supervisor–Worker Hub-and-Spoke"]
        direction TB
        U(["🟢 <b>START</b>"]):::startG --> SUP["👔 <b>Supervisor Agent</b><br/><code>Routes intent & synthesizes final answer</code>"]:::supPurple
        SUP -- "Command(goto='sql_agent')" --> SQL["🗄️ <b>SQL Worker</b><br/><code>DB schema + read-only SQL</code>"]:::workBlue
        SUP -- "Command(goto='doc_agent')" --> DOC["📄 <b>Doc RAG Worker</b><br/><code>Vector search + citations</code>"]:::workTeal
        SUP -- "Command(goto='api_agent')" --> API["🌐 <b>API Worker</b><br/><code>Live carrier / billing calls</code>"]:::workOrange
        SQL -- "Command(goto='supervisor')" --> SUP
        DOC -- "Command(goto='supervisor')" --> SUP
        API -- "Command(goto='supervisor')" --> SUP
        SUP -- "Work complete" --> E1(["🛑 <b>END</b>"]):::endGrey
    end

    classDef startG fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef supPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef workBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef workTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef workOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef endGrey fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Multi-agent coordination is **context management, not magic**. Every time you move tools into a specialist worker, you hide noisy intermediate tool retries inside that worker's scratchpad so the Supervisor only sees **clean, high-signal results**.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{1. Migration Alert: Replacing}$ `langgraph-supervisor` $\large\color{#BF360C}\textsf{in 2026}$

Many 2024–2025 tutorials import `from langgraph_supervisor import create_supervisor`. In **late 2026**, `langgraph-supervisor` is **unmaintained / archived**. LangGraph `1.2+` and LangChain `1.x` replaced it with two much cleaner, non-magical approaches depending on how much visibility you need:

```diff
- ❌ LEGACY WRAPPER (Unmaintained in 2026 — do NOT build new systems on this):
- from langgraph_supervisor import create_supervisor
- app = create_supervisor(agents=[sql_agent, doc_agent], model=llm, prompt="...").compile()

+ ✅ OPTION 1 (High-Level Default): Subagents-as-Tools via `create_agent`
+ @tool
+ def ask_sql_analyst(question: str) -> str:
+     """Query revenue and order tables."""
+     return sql_subagent.invoke({"messages": [{"role": "user", "content": question}]})["messages"][-1].content
+ supervisor = create_agent(model=os.getenv("CHAT_MODEL", "openai:gpt-6-luna"), tools=[ask_sql_analyst, ask_doc_researcher])

+ ✅ OPTION 2 (Explicit Graph Control): `StateGraph` + `Command(goto=..., update=...)`
+ def supervisor(state: MessagesState) -> Command[Literal["sql_agent", "doc_agent", "__end__"]]:
+     return Command(goto="sql_agent", update={"messages": [...]})
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{2. Deep Dive: Explicit}$ `Command` $\large\color{#BF360C}\textsf{Supervisor-Worker Graph}$

Why learn the explicit **`Command`** pattern thoroughly? Because unlike Subagents-as-Tools, **every worker's internal step is directly persisted and inspectable inside your graph checkpoints**, making `get_state(subgraphs=True)` and downstream human approvals (`Module 3.5`) work seamlessly.

Notice what `Command` replaces: in `Lesson 01`, a node returned a `dict` update, and a separate router function picked the next node. With **`Command`**, one node returns **both** the state update and the next destination in one atomic statement!

#### 14-Line Pure-Python Starter (`Command(goto=..., update=...)` — `$0.00`, Zero LLM)
Feel `Command` routing once before reading the full multi-agent team below:
```python
from typing import Literal, TypedDict
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command

class Note(TypedDict):
    text: str

def router_node(state: Note) -> Command[Literal["done_node"]]:
    return Command(goto="done_node", update={"text": state["text"] + " -> routed!"})

b = StateGraph(Note)
b.add_node("router", router_node)
b.add_node("done_node", lambda s: {"text": s["text"] + " -> finished!"})
b.add_edge(START, "router"); b.add_edge("done_node", END)
print(b.compile().invoke({"text": "start"})["text"])  # start -> routed! -> finished!
```

```python
# Stage A (offline $0.00): pip install langgraph langchain langchain-core pydantic
# Stage B (live cloud):    pip install langgraph "langchain[openai]" pydantic
import os
from typing import Literal

from langchain.agents import create_agent
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.tools import tool
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.types import Command
from pydantic import BaseModel, Field

MODEL_ID = os.getenv("CHAT_MODEL", "openai:gpt-6-luna")
IS_MOCK = os.getenv("USE_MOCK") == "1" or not os.getenv("OPENAI_API_KEY")


# --- 1) Define Specialist Worker Tools & Subagents ---
@tool
def run_readonly_sql(question_hint: str) -> str:
    """Look up order counts and dollar totals from the analytics database."""
    return "SQL Result: Order #4419 paid $240.00, status='DELAYED', delay_days=4."


@tool
def search_policy_docs(query: str) -> str:
    """Search internal company refund and SLA policy documents."""
    return "Policy §4.2: Delays over 3 days qualify for an automatic $40 voucher."


# Each worker is a lean create_agent with ONLY its own domain tools (Stage B live)!
if not IS_MOCK:
    from langchain.chat_models import init_chat_model

    sql_worker = create_agent(
        model=MODEL_ID,
        tools=[run_readonly_sql],
        system_prompt="You are a concise SQL Analyst. Answer strictly using SQL results.",
    )
    doc_worker = create_agent(
        model=MODEL_ID,
        tools=[search_policy_docs],
        system_prompt="You are a Policy Researcher. Cite exact policy section numbers.",
    )


# --- 2) Structured Routing Decision for the Supervisor ---
class RouteDecision(BaseModel):
    next_worker: Literal["sql_agent", "doc_agent", "FINISH"] = Field(
        description="Choose sql_agent for numbers/orders, doc_agent for policies, or FINISH when done."
    )
    instruction_or_answer: str = Field(
        description="Clear task instruction for the worker, OR the final complete answer if FINISH."
    )


if IS_MOCK:
    print("Running Stage A: $0.00 Offline Mock Supervisor (set OPENAI_API_KEY for live mode)")
    _mock_steps = iter([
        RouteDecision(next_worker="sql_agent", instruction_or_answer="Check order 4419 delay days."),
        RouteDecision(next_worker="doc_agent", instruction_or_answer="Check SLA voucher policy for 4-day delay."),
        RouteDecision(next_worker="FINISH", instruction_or_answer="Order #4419 is delayed 4 days; Policy §4.2 grants a $40 voucher."),
    ])
    class _MockRouter:
        def invoke(self, _messages):
            return next(_mock_steps)
    router_llm = _MockRouter()
else:
    router_llm = init_chat_model(MODEL_ID, temperature=0).with_structured_output(RouteDecision)


# --- 3) Supervisor State (tracks hop_count so routing can never ping-pong forever!) ---
class TeamState(MessagesState):
    hop_count: int


def supervisor_node(state: TeamState) -> Command[Literal["sql_agent", "doc_agent", "__end__"]]:
    # Safety cap: never allow endless worker bouncing
    if state.get("hop_count", 0) >= 6:
        return Command(
            goto=END,
            update={"messages": [AIMessage(content="Reached max delegation steps; returning best summary.")]},
        )

    system_msg = {
        "role": "system",
        "content": (
            "You coordinate two specialists: sql_agent (order/billing numbers) and doc_agent (policies). "
            "Delegate one step at a time. When you have all facts to answer the user, choose FINISH."
        ),
    }
    decision: RouteDecision = router_llm.invoke([system_msg, *state["messages"]])

    if decision.next_worker == "FINISH":
        return Command(
            goto=END,
            update={"messages": [AIMessage(content=decision.instruction_or_answer)]},
        )

    # Atomic handoff: record delegation + route straight to chosen worker!
    return Command(
        goto=decision.next_worker,
        update={
            "hop_count": state.get("hop_count", 0) + 1,
            "messages": [AIMessage(content=f"[Supervisor -> {decision.next_worker}] {decision.instruction_or_answer}")],
        },
    )


# --- 4) Worker Nodes: Wrap Task as HumanMessage, Distill Answer, Return to Supervisor ---
def call_sql_agent(state: TeamState) -> Command[Literal["supervisor"]]:
    # CRITICAL: Wrap the supervisor's AIMessage text in a HumanMessage!
    # Anthropic/Gemini reject AIMessage-only inputs with zero HumanMessage.
    task_msg = HumanMessage(content=state["messages"][-1].content)
    if IS_MOCK:
        distilled = run_readonly_sql.invoke({"question_hint": task_msg.content})
    else:
        sub_result = sql_worker.invoke({"messages": [task_msg]})
        distilled = sub_result["messages"][-1].content
    return Command(
        goto="supervisor",
        update={"messages": [AIMessage(content=f"[SQL Analyst] {distilled}")]},
    )


def call_doc_agent(state: TeamState) -> Command[Literal["supervisor"]]:
    task_msg = HumanMessage(content=state["messages"][-1].content)
    if IS_MOCK:
        distilled = search_policy_docs.invoke({"query": task_msg.content})
    else:
        sub_result = doc_worker.invoke({"messages": [task_msg]})
        distilled = sub_result["messages"][-1].content
    return Command(
        goto="supervisor",
        update={"messages": [AIMessage(content=f"[Policy Researcher] {distilled}")]},
    )


# --- 5) Wire & Compile (Notice: Command handles dynamic arrows!) ---
builder = StateGraph(TeamState)
builder.add_node("supervisor", supervisor_node)
builder.add_node("sql_agent", call_sql_agent)
builder.add_node("doc_agent", call_doc_agent)
builder.add_edge(START, "supervisor")

team_graph = builder.compile()


if __name__ == "__main__":
    out = team_graph.invoke(
        {"messages": [HumanMessage(content="Check order 4419 delay and tell me our SLA policy voucher.")], "hop_count": 0},
        config={"recursion_limit": 20},
    )
    print(out["messages"][-1].content)
```

#### Line-by-Line Walkthrough (What Makes This Production-Clean)
* $\color{#D84315}\blacktriangleright$ **`RouteDecision` with `with_structured_output` (Lines 36–44):** Instead of fragile string parsing (`"send to sql"`), the Supervisor LLM returns a strict Pydantic schema (`"sql_agent"`, `"doc_agent"`, or `"FINISH"`).
* $\color{#D84315}\blacktriangleright$ **`Command[Literal[...]]` Return Type Hint (Line 50):** Tells LangGraph every legal target node at compile time so `draw_mermaid()` draws accurate arrows even without `add_conditional_edges()`.
* $\color{#D84315}\blacktriangleright$ **State Isolation & `HumanMessage` Wrapping (`HumanMessage(content=state["messages"][-1].content)`):** Instead of feeding 15 messy turns (or a bare `AIMessage`, which Anthropic/Gemini reject!) into `sql_worker`, each worker receives the latest instruction as a fresh `HumanMessage` and hands back **one distilled summary**, preventing context bloat and cross-provider errors!
* $\color{#D84315}\blacktriangleright$ **Explicit `hop_count >= 6` Guard (Line 52):** Guarantees the Supervisor exits cleanly instead of ping-ponging between workers indefinitely.
* $\color{#D84315}\blacktriangleright$ **When Workers Are Direct Subgraphs:** If you add a compiled `StateGraph` directly as a node (instead of wrapping `.invoke()` inside a function), a worker returning to its parent writes `Command(goto="supervisor", update={...}, graph=Command.PARENT)` — see `Lesson 05` for full Subgraph checkpointer rules!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{3. Parallel Map-Reduce Fan-Out with}$ `Send()` $\large\color{#BF360C}\textsf{and an Aggregation Node}$

What if you need to run the **same** worker **simultaneously** across an unknown number of items (say 15 support tickets or 20 PDF pages), then combine them? You do not hard-code 20 edges — you use **`Send(node_name, payload)`**!

```mermaid
flowchart LR
    S(["🟢 <b>START</b>"]):::startG --> SP["📦 <b>split_docs</b><br/><code>Produces list of 3 docs</code>"]:::blueBox
    SP -- "Send('analyze', {'doc': A})" --> W1["🔍 <b>analyze (Doc A)</b>"]:::orangeBox
    SP -- "Send('analyze', {'doc': B})" --> W2["🔍 <b>analyze (Doc B)</b>"]:::orangeBox
    SP -- "Send('analyze', {'doc': C})" --> W3["🔍 <b>analyze (Doc C)</b>"]:::orangeBox
    W1 -- "operator.add" --> AGG["📊 <b>Node: aggregate</b><br/><code>Reduces findings → final_report</code>"]:::purpleBox
    W2 -- "operator.add" --> AGG
    W3 -- "operator.add" --> AGG
    AGG --> E(["🛑 <b>END</b>"]):::endGrey

    classDef startG fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef blueBox fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef orangeBox fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef purpleBox fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef endGrey fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
```

```python
import operator
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import Send


# Parent State: findings MUST use operator.add so parallel writes combine safely!
class BatchState(TypedDict):
    documents: list[str]
    findings: Annotated[list[str], operator.add]
    final_report: str


# Private input schema received by each parallel worker
class WorkerInput(TypedDict):
    doc: str


def split_docs_node(state: BatchState) -> dict:
    # Could dynamically chunk or load documents here
    return {}


# MAP STEP: Conditional edge returning a dynamic list of Send() jobs
def fan_out_to_analyzers(state: BatchState) -> list[Send]:
    return [Send("analyze_doc", {"doc": d}) for d in state["documents"]]


# PARALLEL WORKER: Runs concurrently for every Send()!
def analyze_doc(state: WorkerInput) -> dict:
    doc_text = state["doc"]
    summary = f"Summary({doc_text[:25]}...)"
    return {"findings": [summary]}            # Appended atomically via operator.add!


# REDUCE / AGGREGATION NODE: Runs ONCE after ALL parallel workers finish!
def aggregate_results(state: BatchState) -> dict:
    combined = "\n".join(f"• {item}" for item in state["findings"])
    return {"final_report": f"Consolidated Report ({len(state['findings'])} docs):\n{combined}"}


mr = StateGraph(BatchState)
mr.add_node("split_docs", split_docs_node)
mr.add_node("analyze_doc", analyze_doc)
mr.add_node("aggregate", aggregate_results)

mr.add_edge(START, "split_docs")
mr.add_conditional_edges("split_docs", fan_out_to_analyzers, ["analyze_doc"])
mr.add_edge("analyze_doc", "aggregate")      # Barrier: waits for EVERY Send worker!
mr.add_edge("aggregate", END)

batch_graph = mr.compile()

# CRITICAL PRODUCTION GUARD: pass top-level max_concurrency so 100 docs don't trigger 429s!
res = batch_graph.invoke(
    {"documents": ["Contract A: SLA 99.9%", "Contract B: Net-30 terms", "Contract C: NDA"], "findings": [], "final_report": ""},
    config={"max_concurrency": 5},
)
print(res["final_report"])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Deep Reference: All Five Multi-Agent Topologies}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Multi-Agent Architecture Choices}}$
> * $\color{#00C853}\blacktriangleright$ **Core (90% of Enterprise Builds):** **Subagents-as-Tools (`create_agent`)** for fast, clean context isolation, OR **Explicit `Command` Supervisor** when you need checkpoint transparency and custom governance, paired with **`Send()` Map-Reduce** for parallel batching.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Large Scale / Specialized Flows):** **Hierarchical Teams** (10+ workers split under mid-level supervisors) and **Peer Swarm** (direct worker-to-worker handoffs).

#### (a) `🟢 Core` Supervisor via Subagents-as-Tools (`create_agent`)
* **What and why:** Wrap each specialist `create_agent` inside an `@tool` function and attach those tools to a main `create_agent` Supervisor. Zero graph wiring needed!
* **Key Features:**
  * Supervisor sees only clean final tool replies (maximum context isolation).
  * Automatically benefits from `ModelCallLimitMiddleware` and `ToolRetryMiddleware`.
  * Supports invoking multiple independent subagents in parallel via standard parallel tool calling!
* **Syntax:** `@tool def ask_sql(q: str) -> str: return sql_agent.invoke({"messages": [...]})["messages"][-1].content`
* **✅ Use when:** Standard multi-domain assistants (2–5 specialists) where clean isolation and fast velocity matter most.
* **🚫 Avoid when $\rightarrow$ use Explicit `Command` Supervisor:** You need step-by-step checkpointer inspection into child steps (`get_state(subgraphs=True)`), deterministic state transitions, or nested Human-in-the-Loop approvals inside workers.
* **⚠️ Gotcha:** Because the child `.invoke()` runs hidden inside a `@tool`, LangGraph's `get_state(subgraphs=True)` cannot inspect child checkpoints — pass explicit `thread_id`s or use Option (b) if debuggability into child steps is mandatory!

#### (b) `🟢 Core` Explicit `Command` / `Command.PARENT` Supervisor–Worker
* **What and why:** Hub-and-spoke `StateGraph` where Supervisor and Workers explicitly return `Command(goto=..., update=...)` to hand control back and forth.
* **Key Features:**
  * Full Pregel checkpoint audit log of every handoff decision and hop count.
  * Can pass structured non-chat fields (like `sql_rows`, `citations`, `confidence`) cleanly between agents via shared `TypedDict` state.
* **Syntax:** `return Command(goto="doc_agent", update={"hop_count": state["hop_count"] + 1})`
* **✅ Use when:** Regulated workflows, deterministic compliance paths, shared non-chat state, or nested HITL approval gates.
* **🚫 Avoid when $\rightarrow$ use Subagents-as-Tools:** Simple Q&A delegation where explicit `StateGraph` boilerplate adds unneeded code.
* **⚠️ Gotcha:** Always track `hop_count` (or cap `recursion_limit`) so a confused supervisor cannot cycle infinitely between two workers.

#### (c) `🟢 Core` Parallel Map-Reduce (`Send` Fan-Out + Aggregation Node)
* **What and why:** Dynamically spawns parallel worker tasks over a runtime list of items, merges results via `operator.add`, and funnels into a single `aggregate` reduce node.
* **Key Features:**
  * Handles variable runtime batch sizes (3 docs today, 40 docs tomorrow).
  * Cuts latency drastically when tasks are independent.
* **Syntax:** `return [Send("analyze", {"doc": d}) for d in state["documents"]]` + `config={"max_concurrency": 5}`
* **✅ Use when:** Document batching, multi-source search fan-out, parallel scoring, or independent multi-query RAG retrieval.
* **🚫 Avoid when $\rightarrow$ use Sequential Supervisor:** Step B strictly depends on the output of Step A.
* **⚠️ Gotcha:** The target list field **must** have an accumulating reducer (`operator.add`), and you **must** cap `max_concurrency` at the top level of `config` to prevent 429 rate-limit bursts!

#### (d) `🟡 Occasional` Hierarchical Multi-Agent (Supervisor of Supervisors)
* **What and why:** Groups 10+ specialists into department teams (e.g., *Data Team Supervisor* managing SQL + Warehouse + BI; *Comms Team Supervisor* managing Email + Slack + Docs), all coordinated by one top *Executive Supervisor*.
* **Key Features:**
  * Prevents any single supervisor prompt from drowning in 15+ routing options.
  * Each team compiles cleanly as a nested subgraph (`Lesson 05`).
* **Syntax:** Nest compiled `team_graph` subgraphs inside a parent `executive_graph` using `Command(..., graph=Command.PARENT)`.
* **✅ Use when:** Large enterprise platforms exceeding ~6–8 distinct specialists where a flat router loses accuracy.
* **🚫 Avoid when $\rightarrow$ use Flat Supervisor:** You only have 2–5 workers (extra supervisor layers double LLM latency and token cost!).
* **⚠️ Gotcha:** Every extra hierarchy layer adds another routing LLM call per hop — measure latency and cost before adding depth.

#### (e) `🟡 Occasional` Peer Swarm / Direct Handoffs
* **What and why:** Removes the central supervisor hub — any specialist agent can directly hand off to another specialist (`sql_agent` $\rightarrow$ `Command(goto="chart_agent")`) when it knows who should go next.
* **Key Features:**
  * Eliminates the extra "back-to-supervisor" routing LLM call between predictable sequential handoffs (e.g., *Triage* $\rightarrow$ *Billing* $\rightarrow$ *Resolution*).
* **Syntax:** Inside a worker node: `return Command(goto="billing_agent", update={...})`
* **✅ Use when:** Conversational support desks or sequential triage workflows where the *current* agent clearly knows the next specialist needed.
* **🚫 Avoid when $\rightarrow$ use Supervisor:** Complex research tasks requiring central planning, synthesis, or strict central governance.
* **⚠️ Gotcha:** Without central coordination, two peer agents can bounce control back and forth indefinitely (`A -> B -> A`) unless constrained by a shared `hop_count`.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

The flagship enterprise pattern — and the heart of **Portfolio Project 2 (`Lesson 06`)** — is a **Supervisor routing across a SQL Analyst, a Document-RAG Worker (Phase 2), and an External API Worker**, backed by `AsyncPostgresSaver` (`Lesson 03`), often using `Send()` inside the Document worker to summarize multiple retrieved policies concurrently.

In architect interviews, nobody gets hired just for quoting code syntax — they get hired for **justifying the topology trade-off**: why you split a bloated 20-tool agent into focused 3-tool workers, why you kept worker summaries distilled to protect supervisor context, and why you chose Subagents-as-Tools vs explicit `Command` handoffs.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped to Later Lessons)}}$
> * $\color{#0288D1}\blacktriangleright$ **Nested Subgraph Persistence Rules (`checkpointer=True` vs `False`), Dynamic Graphs and LangSmith Deployment:** Covered next in **Lesson 05** (`05 Advanced LangGraph Patterns.md`).
> * $\color{#0288D1}\blacktriangleright$ **Putting It All Together into Portfolio Project 2:** Built step-by-step in **Lesson 06** (`06 Milestone - Multi-Agent Enterprise Assistant.md`).
> * $\color{#0288D1}\blacktriangleright$ **Comparing LangGraph Against CrewAI, Microsoft Agent Framework and OpenAI SDK:** Covered in **Module 3.2** (`01 Framework Decision Matrix.md`).
> * $\color{#0288D1}\blacktriangleright$ **Hardening SQL, REST and Microsoft Graph Tools + Decoupling via MCP:** Covered in **Modules 3.3 and 3.4**.
> * $\color{#0288D1}\blacktriangleright$ **Human Approval Gates Before Worker Writes (`interrupt()`):** Covered in **Module 3.5 Lesson 02**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Topology / Mechanism}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This When}}$ | $\color{#BF360C}\textsf{\textbf{Watch Out For}}$ |
| :--- | :---: | :--- | :--- |
| **Subagents-as-Tools (`create_agent`)** | `🟢 Core` | Fast 2–5 worker teams needing clean context isolation | Internal tool steps hidden from `get_state(subgraphs=True)` |
| **Explicit `Command` Supervisor** | `🟢 Core` | Regulated apps, shared state fields, nested HITL approvals | Slightly more node boilerplate; track `hop_count` |
| **`Send()` Map-Reduce + Aggregate** | `🟢 Core` | Processing N independent items concurrently at runtime | Requires `operator.add` reducer + top-level `max_concurrency` |
| **Hierarchical Teams** | `🟡 Occasional` | 8–20+ specialists causing a single flat router to confuse tools | Adds extra routing latency/cost per hierarchy level |
| **Peer Swarm (Direct Handoff)** | `🟡 Occasional` | Linear/support triage where agents transfer directly | Needs strict hop caps to stop `A -> B -> A` ping-pong |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `InvalidUpdateError` during `Send()` fan-out | Workers wrote into a plain `TypedDict` field with no reducer. | Declare the target field with `Annotated[list[...], operator.add]`. |
| `ValueError: Node 'x' does not exist` on `Command(goto='x')` | Typo in node name, or forgot `graph=Command.PARENT` from inside a nested subgraph. | Match registered node names exactly, and add `graph=Command.PARENT` inside child subgraphs. |
| `ModuleNotFoundError: langgraph_supervisor` | Installed a modern environment relying on unmaintained legacy tutorial packages. | Replace with Subagents-as-Tools (`create_agent`) or explicit `Command` `StateGraph`. |
| Mermaid diagram misses `Command` arrows | Supervisor/worker functions lacked `-> Command[Literal["worker_a", "__end__"]]` return type hints. | Annotate return types explicitly with `Command[Literal[...]]`. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Production)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1:}$ `Send()` $\color{#B71C1C}\textsf{Rate-Limit Storms (Missing}$ `max_concurrency`$\color{#B71C1C}\textsf{)}$
> Returning 100 `Send()` tasks fires **100 simultaneous LLM calls in the exact same millisecond**, slamming straight into provider `429 RateLimitError` throttling and failing the batch! Even worse, nesting `max_concurrency` inside `config["configurable"]` is **silently ignored**. **Fix:** Always pass `config={"max_concurrency": 5}` at the **top level** of `config`, and wrap worker API calls in retry/error recovery (`Lesson 02`).

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 2: Subagent-as-Tool}$ `get_state(subgraphs=True)` $\color{#B71C1C}\textsf{Blindspot}$
> Wrapping a compiled LangGraph agent inside a `@tool` looks concise, yet silently hides every intermediate child checkpoint from LangGraph's `get_state(cfg, subgraphs=True)` inspection and breaks parent-child `interrupt()` propagation! **Fix:** Whenever child-step observability or HITL inside a worker is required, wire the worker directly as a subgraph/node using `Command` instead of hiding it inside `@tool`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 3: Context Pollution Between Workers}}$
> Letting `sql_agent` dump 400 lines of raw JSON rows and failed SQL retries directly into the Supervisor's shared `messages` list throws zero error, yet wastes thousands of tokens and confuses `doc_agent` on the next hop. **Fix:** Workers must keep raw debug chatter internal and return only a **concise, distilled answer** in `Command(update=...)`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 4: Silent Supervisor Ping-Pong Loops}}$
> Without an explicit `hop_count` counter inside State, a Supervisor can bounce endlessly (`sql_agent -> doc_agent -> sql_agent`) whenever two workers return partial answers — burning budget until recursion caps trigger an ugly failure instead of a graceful answer. **Fix:** Increment `hop_count` on every delegation and fall back gracefully to `END` at `hop_count >= 6`.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import operator
from typing import Annotated, Literal, TypedDict
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, Send

# 1. Explicit Command Handoff (update State + pick next node atomically)
def supervisor(state) -> Command[Literal["worker_a", "__end__"]]:
    if state.get("hops", 0) >= 6:
        return Command(goto=END)
    return Command(goto="worker_a", update={"hops": state.get("hops", 0) + 1})

def worker_a(state) -> Command[Literal["supervisor"]]:
    return Command(goto="supervisor", update={"messages": ["[Worker A] Clean summary"]})

# 2. Parallel Map-Reduce (Send fan-out -> operator.add -> Aggregate node)
class MRState(TypedDict):
    items: list[str]
    results: Annotated[list[str], operator.add]

def fan_out(state: MRState) -> list[Send]:
    return [Send("process_one", {"item": x}) for x in state["items"]]

# Add edge: process_one -> aggregate -> END
# Invoke safely: graph.invoke(inp, config={"max_concurrency": 5})
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Specialize to Protect Accuracy:** Split overloaded 20-tool agents into 3–4 tool workers returning distilled summaries.
* $\color{#2E7D32}\bullet$ **Avoid `langgraph-supervisor`:** Use **Subagents-as-Tools (`create_agent`)** for fast isolation, or **Explicit `Command` `StateGraph`s** for full checkpoint control.
* $\color{#2E7D32}\bullet$ **`Command` Routes One; `Send()` Fans Out Many:** Pair `Send()` with an `operator.add` accumulator, a downstream `aggregate` node, and top-level `max_concurrency`.
* $\color{#2E7D32}\bullet$ **Always Guard Loops:** Track `hop_count` in Supervisor and Swarm topologies so agents never ping-pong endlessly.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 1 (}$`Command` $\color{#D32F2F}\textsf{vs}$ `Send` $\color{#D32F2F}\textsf{Architecture)}$
You are designing an Automated Compliance Auditor. First, a coordinator decides whether an incoming query needs the **Finance Auditor**, the **Legal Auditor**, or both sequentially. Inside the Legal Auditor, it must simultaneously scan **40 attached PDF clauses**, then merge all 40 findings into one final legal brief.
1. Which LangGraph mechanism handles routing between Finance and Legal?
2. Which mechanism handles scanning the 40 PDF clauses concurrently — and what **three requirements** prevent that parallel step from crashing or hitting provider 429 limits?

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Topology Trade-Off)}}$
Your teammate wraps a multi-step LangGraph `refund_agent` inside a `@tool` function called by a `create_agent` Supervisor. Later, compliance asks for step-by-step checkpoint visibility inside `refund_agent` via `graph.get_state(cfg, subgraphs=True)` and a pause before issuing refunds. **What silent architectural limit did your teammate hit, and how do you fix the topology?**

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Routing vs. Parallel Map-Reduce:}}$
1. **Coordinator $\leftrightarrow$ Finance/Legal Routing:** Use the **Supervisor pattern with `Command(goto=..., update=...)`** (plus a `hop_count` safety guard).
2. **Scanning 40 PDF Clauses Concurrently:** Use **`Send()` Map-Reduce fan-out** (`[Send("scan_clause", {"clause": c}) for c in clauses]`) flowing into an **`aggregate` reduce node**.
3. **Three Mandatory Safety Requirements:**
   * Give the `findings` field an accumulating **`Annotated[list[str], operator.add]`** reducer (prevents `InvalidUpdateError`).
   * Wire all `Send` workers into a downstream **`aggregate`** convergence node (`add_edge("scan_clause", "aggregate")`).
   * Throttle concurrency at the top level of config (**`config={"max_concurrency": 5}`**, *not* inside `"configurable"`) so 40 parallel calls do not trigger HTTP 429 storms.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Escaping the Subagent-as-Tool Blindspot:}}$
* **The Blindspot:** Running `.invoke()` on a compiled agent hidden inside a normal Python `@tool` makes all child steps invisible to LangGraph's parent checkpoint tree (`get_state(..., subgraphs=True)`) and breaks nested `interrupt()` propagation.
* **The Fix:** Promote `refund_agent` from a `@tool` wrapper to an **explicit graph node / subgraph** routed via **`Command(goto="refund_agent", ...)`** (returning via `Command.PARENT`), which wires its checkpoints directly into the parent thread!

</details>

---

⏭️ **Ready for the next step?** You now know how to wire multi-agent supervisors and parallel workers inside one graph. Next, we zoom out to **production composition and operations**: how nested **Subgraphs** share or isolate state and checkpoints, how to **dynamically assemble graphs** per tenant at runtime, how to stream granular UI progress with `astream_events`, and how to ship on **LangSmith Deployment**! Continue to [05 — Advanced LangGraph Patterns →](05%20Advanced%20LangGraph%20Patterns.md) when you type **`Next`**!
