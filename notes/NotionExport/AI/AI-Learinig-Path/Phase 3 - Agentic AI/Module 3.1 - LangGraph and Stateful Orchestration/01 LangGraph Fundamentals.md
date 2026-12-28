# $\Huge\color{#0D47A1}{\textsf{01 — LangGraph Fundamentals: Graphs, State and Edges}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(75%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/LangGraph-v1.2%2B%20Core-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.1** · **Lesson 1 of 7** · [← Prev: 00 LangChain Core Foundations](00%20LangChain%20Core%20Foundations%20for%20LangGraph.md) · [Phase 3 Index](../README.md) · [Next: 02 Cyclical Agent Patterns →](02%20Cyclical%20Agent%20Patterns.md)
>
> *Skipped ahead?* Check the [Minimum Prerequisites list in Lesson 00 →](00%20LangChain%20Core%20Foundations%20for%20LangGraph.md) for the short `Phase 0.0 / 0.1 / 0.3` reading links before continuing.

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In Phase 1 and Phase 2, every AI workflow you built ran in a **straight line**. A prompt went in, maybe RAG fetched some document chunks, the model replied once, and the program ended. Real software tasks do not stay straight for long. An enterprise support assistant has to read a ticket, classify urgency, branch down *different* workflows for billing versus security bugs, loop back if data is missing, and remember what earlier steps found. If you try to build that using raw Python `while` loops and nested `if/else` blocks, you end up with spaghetti code that cannot pause, cannot recover from crashes, and cannot show users live step-by-step progress. **LangGraph** solves this by letting you build your AI workflow as an explicit **graph** (boxes and arrows) sharing one structured **state** object.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Python dictionaries and type hints (`TypedDict`, `Annotated`, `Literal`), async Python (`async def`, `await`), and LLM chat calls (`SystemMessage`, `HumanMessage`, `AIMessage`) from Phases 0 and 1.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Every topic in Phase 3 — cyclical tool-calling agents (`Lesson 02`), crash-proof database memory (`Lesson 03`), multi-agent teams (`Lesson 04`), and human approval gates (`Module 3.5`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** LangGraph appears in **~75% of agentic AI job descriptions** because enterprise teams refuse to ship opaque black-box loops. Building explicit graphs gives you guaranteed routing paths, step-level auditing, live UI streaming, and clean crash recovery.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Agent}$ | An AI system that runs in a loop, deciding what steps or tools to run next instead of answering once and stopping. |
| $\color{#0D47A1}\mathbf{Graph}$ | A flowchart of boxes (**nodes**) and arrows (**edges**) that defines every legal path your AI workflow can take. |
| $\color{#0D47A1}\mathbf{Node}$ | One single worker step in the graph — in Python, just a normal function that reads state and returns updates. |
| $\color{#0D47A1}\mathbf{Edge}$ | An arrow between two nodes saying "after finishing here, go there next." |
| $\color{#0D47A1}\mathbf{Conditional\space Edge}$ | A smart junction arrow where a tiny Python router function inspects state and picks which node runs next. |
| $\color{#0D47A1}\mathbf{State}$ | A shared data dictionary carrying the workflow's working memory from node to node throughout one run. |
| $\color{#4A148C}\mathbf{Reducer}$ | The merge rule deciding *how* a node's returned update combines with existing state (replace it, or append to it). |
| `TypedDict` | A Python type annotation declaring the exact key names and value types allowed inside a dictionary. |
| `StateGraph` | The LangGraph builder class you use to register your state shape, nodes, and edges before compiling. |
| `START` and `END` | Two special built-in markers pointing to where the workflow enters and where it safely terminates. |
| $\color{#00695C}\mathbf{Compile}$ | Locking your blueprint (`builder.compile()`) into a validated, runnable graph engine. |
| $\color{#BF360C}\mathbf{Super\text{-}step}$ | One synchronized "tick" of LangGraph's engine where all currently active nodes run and merge their updates together. |

> [!TIP]
> ### $\color{#1B5E20}{\textsf{Quick Python Syntax Refresher (30 Seconds)}}$
> Before writing your first graph, keep three Python building blocks clear:
> * $\color{#2E7D32}\bullet$ **`TypedDict`:** Looks like a class, acts like a plain dictionary at runtime (`state["ticket"]`), while telling LangGraph which fields exist.
> * $\color{#2E7D32}\bullet$ **`Annotated[list, my_rule]`:** Attaches metadata to a type hint. Python ignores `my_rule`, while LangGraph reads it as the **reducer** (merge instruction) for that field.
> * $\color{#2E7D32}\bullet$ **Dictionaries and Lists are Mutable:** Changing `state["items"].append("x")` edits memory directly *behind LangGraph's back*. Instead, always **return a new small dictionary** like `{"items": ["x"]}` so LangGraph merges it safely.

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: An Assembly Line with a Travelling Clipboard}}$

Imagine a modern support triage floor designed like an **assembly line**. A single **shared clipboard** rides down the conveyor belt from station to station:

1. At **Station 1 (Classifier)**, a worker reads the customer ticket at the top of the clipboard, decides whether it is `"URGENT"` or `"NORMAL"`, and writes `priority: "URGENT"` onto the clipboard.
2. Right after Station 1 sits a **Track Switch (Router)**. A dispatcher glances at the `priority` box on the clipboard. If it says `"URGENT"`, the switch sends the clipboard onto the **Escalation Track**. Otherwise, it sends it onto the **Standard Reply Track**.
3. At **Station 2**, the specialist reads the ticket and the priority, writes a draft reply onto the clipboard, and sends it to the **Finish Bin**.

Look closely at what makes this assembly line clean:
* The **Clipboard** is the **State** — the single source of truth carried through the run.
* Each **Station** is a **Node** — a small, focused Python function that does one job and hands back *only the lines it wrote*.
* The **Fixed Belts** are **Edges** (`add_edge`), and the **Track Switch** is a **Conditional Edge** (`add_conditional_edges`).

```mermaid
flowchart LR
    S(["🟢 <b>START</b>"]):::startNode --> N1["🏷️ <b>Node: classify_ticket</b><br/><code>Reads ticket → writes priority</code>"]:::nodeOrange
    N1 --> R{"🔀 <b>Conditional Edge</b><br/><code>route_by_priority(state)</code>"}:::routerPurple
    R -- "priority == 'URGENT'" --> N2["🚨 <b>Node: draft_escalation</b><br/><code>Writes urgent SLA draft</code>"]:::nodeRed
    R -- "priority == 'NORMAL'" --> N3["💬 <b>Node: draft_standard</b><br/><code>Writes helpful reply</code>"]:::nodeTeal
    N2 --> E(["🛑 <b>END</b>"]):::endNode
    N3 --> E

    classDef startNode fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef nodeOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef routerPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef nodeRed fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C
    classDef nodeTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef endNode fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> You do **not** write one giant function full of tangled loops and hidden state variables. You write **tiny, independent stations** and declare **how the clipboard moves between them**. Because LangGraph controls the transitions and clipboard merges, you get **live streaming**, **step-by-step inspection**, **crash recovery**, and **human pauses** practically for free in upcoming lessons.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Problem-First Contrast: Hand-Rolled Loops vs. Explicit Graphs}}$

Before LangGraph, engineers wired multi-step AI logic using raw Python loops and shared local variables. Here is why that breaks down the moment a prototype hits real traffic:

```diff
- ❌ THE FRAGILE DIY WAY: Hand-rolled control flow inside one giant function
- def handle_ticket(ticket_text: str) -> str:
-     history = [ticket_text]
-     step = 0
-     while step < 10:                        # Manual loop guard; easy to miss exit edge
-         priority = llm_classify(ticket_text)
-         if priority == "URGENT":
-             draft = llm_escalate(history)
-             # Crashes here? All progress lost! Want a human to approve? Impossible!
-             return draft
-         else:
-             return llm_reply(history)
-     raise RuntimeError("Stuck!")            # Zero trace of which branch ran or why

+ ✅ THE LANGGRAPH WAY: Declarative State, Nodes, and Edges
+ builder = StateGraph(TicketState)           # 1. Explicit shared State schema
+ builder.add_node("classify", classify_node) # 2. Isolated, testable worker stations
+ builder.add_node("escalate", escalate_node)
+ builder.add_node("standard", standard_node)
+ builder.add_edge(START, "classify")         # 3. Clear entry arrow
+ builder.add_conditional_edges("classify", route_by_priority)  # 4. Auditable branching
+ builder.add_edge("escalate", END)
+ builder.add_edge("standard", END)
+ graph = builder.compile()                   # 5. Ready for streaming, persistence & debugging
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Ground-Up Progression (Pure Python, Zero LLM,}}$ `$0.00` $\large\color{#BF360C}{\textsf{)}}$

Instead of throwing LLMs, reducers, messages, and routing at you all at once, let us snap **one LangGraph brick at a time** in plain Python — **no API key needed**:

#### Brick 1 — A 12-Line Linear Graph (`State`, `Node`, `add_edge`, `compile`, `invoke`)
```python
# pip install langgraph   (zero LLM packages, zero API key!)
from typing import TypedDict
from langgraph.graph import END, START, StateGraph

class CounterState(TypedDict):
    count: int

def add_one(state: CounterState) -> dict:
    return {"count": state["count"] + 1}     # Return ONLY the changed key!

builder = StateGraph(CounterState)
builder.add_node("add_one", add_one)
builder.add_edge(START, "add_one")
builder.add_edge("add_one", END)
graph = builder.compile()

print(graph.invoke({"count": 0}))            # -> {'count': 1}
```
Notice how clean that is: **a State dictionary, one Python function, two arrows, `compile()`, `invoke()`.**

#### Brick 2 — Add One Conditional Edge (Pure Python Branching)
```python
from typing import Literal, TypedDict
from langgraph.graph import END, START, StateGraph

class ScoreState(TypedDict):
    score: int
    tier: str

def route_by_score(state: ScoreState) -> Literal["vip", "standard"]:
    return "vip" if state["score"] >= 80 else "standard"

b = StateGraph(ScoreState)
b.add_node("vip", lambda s: {"tier": "VIP"})
b.add_node("standard", lambda s: {"tier": "STANDARD"})
b.add_conditional_edges(START, route_by_score)
b.add_edge("vip", END)
b.add_edge("standard", END)

print(b.compile().invoke({"score": 92, "tier": ""}))   # -> {'score': 92, 'tier': 'VIP'}
```

#### Brick 3 — Prove Why Parallel Writes Need a Reducer (`operator.add`)
Two branches run side-by-side in the same step. A plain `list[str]` crashes with `InvalidUpdateError`; adding `operator.add` merges both lists cleanly:
```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import END, START, StateGraph

class ParallelState(TypedDict):
    # ❌ Change to `notes: list[str]` to watch LangGraph raise InvalidUpdateError!
    notes: Annotated[list[str], operator.add]

p = StateGraph(ParallelState)
p.add_node("branch_a", lambda s: {"notes": ["from A"]})
p.add_node("branch_b", lambda s: {"notes": ["from B"]})
p.add_edge(START, "branch_a")
p.add_edge(START, "branch_b")
p.add_edge("branch_a", END)
p.add_edge("branch_b", END)

print(p.compile().invoke({"notes": []}))               # -> {'notes': ['from A', 'from B']}
```

Now that you have *felt* `State`, `Node`, `add_edge`, `add_conditional_edges`, and `operator.add` in plain Python, let us unpack all three building blocks thoroughly before adding an LLM in **Section 6**.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Deep Reference: State Reducers (How Updates Merge)}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Which Reducers You Use in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core (Daily AI Use — 90% of Fields):** **Overwrite (default)** for snapshot fields (`status`, `priority`, `final_answer`) and **`add_messages`** (or `MessagesState`) for conversation history.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Specialized Pipelines):** **`operator.add`** for combining search results or logs from multiple parallel nodes.
> * $\color{#757575}\blacktriangleright$ **Reference / Custom:** **Custom reducer function** `(old, new) -> merged` when you need list caps (sliding window) or deduplication.

#### (a) `🟢 Core` Overwrite Reducer (The Default — No `Annotated`)
* **What and why:** Replaces the old field value with whatever the node returns.
* **Key Features:**
  * Zero boilerplate — simply type the field normally inside `TypedDict`.
  * Ideal for "latest snapshot" values (`current_step`, `confidence_score`, `final_draft`).
* **Syntax:**
  ```python
  class State(TypedDict):
      retry_count: int      # Plain type -> last write wins
      final_draft: str
  ```
* **✅ Use when:** A field stores a single current value where previous values do not need to be stacked.
* **🚫 Avoid when $\rightarrow$ use `add_messages` or `operator.add`:** Multiple steps (or parallel nodes) contribute items to a growing history or list.
* **⚠️ Gotcha:** If two nodes run **in parallel** inside the same super-step and both write to an overwrite field, LangGraph cannot pick a winner and immediately raises `InvalidUpdateError`.

#### (b) `🟢 Core` `add_messages` (And the `MessagesState` Shortcut)
* **What and why:** LangGraph's smart chat-history reducer. It **appends** new messages, **updates an existing message in-place** if an incoming message carries the same `id`, and automatically converts plain `{"role": "user", "content": "..."}` dicts into LangChain message objects.
* **Key Features:**
  * Append-by-default while supporting safe message edits and streaming updates via `id`.
  * Supports `RemoveMessage(id=...)` deletions when trimming old context in longer agents.
  * Comes pre-packaged in LangGraph's **`MessagesState`** base class so you do not have to redeclare `messages` in every project.
* **Syntax:**
  ```python
  from langgraph.graph import MessagesState
  from langgraph.graph.message import add_messages

  # Option 1: Explicit field
  class ChatState(TypedDict):
      messages: Annotated[list, add_messages]

  # Option 2: Subclass prebuilt MessagesState (cleaner!)
  class SupportState(MessagesState):
      priority: str
  ```
* **✅ Use when:** Any chat or tool-calling workflow storing conversation turns (used in nearly every agent).
* **🚫 Avoid when $\rightarrow$ use `operator.add`:** Storing plain strings, numbers, or retrieved document chunks that are not chat messages.
* **⚠️ Gotcha:** Because `add_messages` deduplicates by `id`, manually creating duplicate fake messages with the same custom `id` silently overwrites earlier messages instead of appending them!

#### (c) `🟡 Occasional` `operator.add` (List Concatenation or Numeric Addition)
* **What and why:** Uses Python's `+` operator as the reducer: lists get concatenated (`old + new`), numbers get summed (`old + new`).
* **Key Features:**
  * Safe across parallel branches — if 3 nodes run simultaneously and return `["doc_a"]`, `["doc_b"]`, `["doc_c"]`, LangGraph cleanly combines all three without conflict.
  * Works identically for counters (`total_tokens: Annotated[int, operator.add]`).
* **Syntax:**
  ```python
  import operator
  from typing import Annotated, TypedDict

  class ResearchState(TypedDict):
      findings: Annotated[list[str], operator.add]
      total_cost_cents: Annotated[int, operator.add]
  ```
* **✅ Use when:** Multiple nodes (especially parallel workers in `Lesson 04`) each append non-message records or add numeric totals.
* **🚫 Avoid when $\rightarrow$ use `add_messages`:** Storing chat messages (you lose `id`-based updates and `RemoveMessage` support).
* **⚠️ Gotcha:** It grows **forever** unless cleared or capped. Always watch list size on looping graphs.

#### (d) `⚪ Reference` Custom Reducer Function (`(old, new) -> merged`)
* **What and why:** Any two-argument Python function you write becomes a reducer when placed inside `Annotated[type, your_fn]`. Gives you exact control over deduplication, sliding-window size caps, or dictionary merging.
* **Key Features:**
  * Solves unbounded list growth automatically by slicing (`[-10:]`) or deduplicating (`dict.fromkeys`).
  * Runs deterministically inside LangGraph's merge phase after every node execution.
* **Syntax:**
  ```python
  def keep_last_five_logs(existing: list[str] | None, update: list[str]) -> list[str]:
      combined = (existing or []) + update
      return combined[-5:]     # Hard sliding-window cap: never bloats state!

  class BoundedState(TypedDict):
      recent_logs: Annotated[list[str], keep_last_five_logs]
  ```
* **✅ Use when:** You need automatic deduplication, hard list caps, or custom dictionary deep-merging.
* **🚫 Avoid when $\rightarrow$ use built-ins:** Standard `add_messages` or `operator.add` already handles your merge cleanly.
* **⚠️ Gotcha:** On the very first super-step, `existing` might be empty (`[]` or `None` depending on defaults) — always guard with `(existing or [])`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Deep Reference: Graph Edges (Controlling Flow)}}$

#### (a) `🟢 Core` Fixed Edge (`add_edge`)
* **What and why:** Unconditional wiring from node `A` to node `B`.
* **Key Features:**
  * Connects `START` to your entry node, chains deterministic steps, and connects terminal nodes to `END`.
  * Supports fan-in (multiple edges pointing into one convergence node) and fan-out (`add_edge("start_node", "branch_a")` + `add_edge("start_node", "branch_b")` runs both branches in parallel!).
* **Syntax:**
  ```python
  builder.add_edge(START, "classify")
  builder.add_edge("draft_escalation", END)
  ```
* **✅ Use when:** The next destination never changes regardless of what happened inside the current node.
* **🚫 Avoid when $\rightarrow$ use `add_conditional_edges`:** Routing depends on a classification, score, error status, or LLM decision.
* **⚠️ Gotcha:** Every non-error path must eventually reach `END` (either directly or through a conditional branch), otherwise the graph stalls or loops forever.

#### (b) `🟢 Core` Conditional Edge (`add_conditional_edges`)
* **What and why:** Evaluates a Python router function after a node finishes and chooses which node (or `END`) runs next. Also enables **cycles** (looping back to an earlier node — the heart of `Lesson 02`).
* **Key Features:**
  * Supports returning exact destination names (`Literal["a", "b", "__end__"]`), **OR** returning abstract labels mapped via an optional third dictionary argument (`{"escalate": "draft_escalation", "done": END}`).
  * Can also return a **list** of node names to trigger parallel execution of multiple branches!
* **Syntax:**
  ```python
  # Style 1: Router returns the exact node name directly (cleanest)
  def route_direct(state: TicketState) -> Literal["draft_escalation", "draft_standard"]:
      return "draft_escalation" if state["priority"] == "URGENT" else "draft_standard"

  builder.add_conditional_edges("classify", route_direct)

  # Style 2: Router returns semantic label + explicit mapping dict (best for readable diagrams)
  def route_label(state: TicketState) -> str:
      return "high" if state["priority"] == "URGENT" else "low"

  builder.add_conditional_edges(
      "classify",
      route_label,
      {"high": "draft_escalation", "low": "draft_standard"},
  )
  ```
* **✅ Use when:** You need dynamic branching (`if/else` at graph level) or a loop back to an earlier step.
* **🚫 Avoid when $\rightarrow$ use `add_edge`:** There is only one possible destination (do not wrap a single fixed step in a dummy router).
* **⚠️ Gotcha:** If the router returns a string that is neither a registered node name nor a key in the mapping dictionary (nor `END`), LangGraph crashes at runtime! Always constrain the return signature with `Literal[...]` or a mapping dict.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5. Deep Reference: Execution and Streaming Modes}}$

#### (a) `🟢 Core` `invoke` and `ainvoke` (Run to Completion)
* **What and why:** Executes the entire graph from `START` to `END` and returns the final merged `State` dictionary.
* **Key Features:**
  * `graph.invoke(...)` runs synchronously (great for scripts and notebooks).
  * `await graph.ainvoke(...)` runs asynchronously without blocking other concurrent requests in FastAPI backends.
* **Syntax:**
  ```python
  # Sync (scripts / quick tests)
  result = graph.invoke(initial_input)

  # Async (production web APIs — Phase 1 FastAPI)
  result = await graph.ainvoke(initial_input)
  ```
* **✅ Use when:** Background batch jobs, automated tests, or fast workflows where the caller only needs the finished output.
* **🚫 Avoid when $\rightarrow$ use `stream` / `astream`:** Interactive chat UIs or multi-step workflows lasting more than ~2 seconds where silence feels broken.
* **⚠️ Gotcha:** Calling sync `graph.invoke()` inside an `async def` FastAPI endpoint blocks Python's entire event loop! Always use `await graph.ainvoke()` or `async for ... in graph.astream(...)` inside async services.

#### (b) `🟢 Core` `stream` and `astream` (Real-Time Step & Token Output)
* **What and why:** Yields updates continuously *as the graph executes*, controlled by the `stream_mode` parameter. You can even pass a list like `stream_mode=["updates", "messages"]` to receive multiple streams at once!
* **Key Features across `stream_mode` Options:**
  * `"updates"` (`🟢 Core Daily`): Yields **only the delta dictionary** returned by each node right as that node finishes (e.g., `{"classify": {"priority": "URGENT", ...}}`). Perfect for progress indicators (`"Step 1 finished..."`).
  * `"messages"` (`🟢 Core Daily`): Streams **LLM tokens live** as `(message_chunk, metadata)` tuples across nodes — giving users the real-time typing effect in chat interfaces.
  * `"values"` (`🟡 Occasional`): Yields the **complete snapshot of State** after every super-step. Helpful when debugging, though noisier than `"updates"`.
  * `"custom"` (`🟡 Occasional`): Emits custom progress payloads pushed from inside a node via `get_stream_writer()`.
  * `"debug"` (`⚪ Reference`): Emits detailed internal task-start and task-result trace payloads for low-level troubleshooting.
* **Syntax:**
  ```python
  # Watch node-by-node updates asynchronously
  async def watch_run():
      async for chunk in graph.astream(initial_input, stream_mode="updates"):
          for node_name, delta in chunk.items():
              print(f"✅ Node '{node_name}' wrote keys: {list(delta.keys())}")

      # Or stream live LLM tokens + know which node emitted each token!
      async for msg_chunk, meta in graph.astream(initial_input, stream_mode="messages"):
          if msg_chunk.content:
              print(msg_chunk.content, end="", flush=True)
  ```
* **✅ Use when:** Any user-facing application or long-running workflow needing live status or streaming tokens.
* **🚫 Avoid when $\rightarrow$ use `invoke` / `ainvoke`:** Simple batch pipelines where only the final dictionary matters.
* **⚠️ Gotcha:** Beginners often confuse `graph.astream(..., stream_mode=...)` (LangGraph's clean, structured state/token stream) with `graph.astream_events(..., version="v2")` (callback-style granular events such as `on_chain_start`, `on_chain_end`, `on_chat_model_stream`, `on_tool_start`). Note that in `astream_events`, LangGraph node lifecycles emit `on_chain_start` / `on_chain_end` (tagged with `langgraph_node`) rather than a literal `on_node_start` event name. We defer `astream_events` deep-dive UI wiring to `Lesson 05`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6. The 5-Step Build: Full Support Triage Graph (Stage A Mock + Stage B Live)}}$

Now let us combine **every brick from Sections 2–5** into our complete **Support Ticket Triage** workflow — following the exact **five-step recipe**:
1. **Define the State** (`TypedDict` + reducers)
2. **Write the Nodes** (functions taking `state` and returning partial `dict` updates)
3. **Wire the Graph** (`StateGraph`, `add_node`, `add_edge`, `add_conditional_edges`)
4. **Compile** (`builder.compile()`)
5. **Run** (`invoke` / `stream` / `ainvoke` / `astream`)

* **Stage A (`$0.00` Offline Mock — Default if no `OPENAI_API_KEY` or `USE_MOCK=1`):** Uses `FakeListChatModel` from `langchain_core.language_models.fake_chat_models` so you can run the entire graph offline right away!
* **Stage B (Live Cloud — `.env`):** Set `OPENAI_API_KEY` (and optional `CHAT_MODEL`, defaulting to `"openai:gpt-6-luna"` via `init_chat_model` from `Lesson 00`).

```python
# Stage A (offline $0.00): pip install langgraph langchain-core
# Stage B (live cloud):    pip install langgraph "langchain[openai]" python-dotenv
import operator
import os
from typing import Annotated, Literal, TypedDict

from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage, SystemMessage
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages


# --- LLM Factory: Stage A ($0.00 Offline) vs Stage B (Live .env) ---
def get_llm():
    if os.getenv("USE_MOCK") == "1" or not os.getenv("OPENAI_API_KEY"):
        print("Running Stage A: $0.00 Offline FakeListChatModel (set OPENAI_API_KEY for live mode)")
        return FakeListChatModel(
            responses=[
                "URGENT",
                "We are escalating this HTTP 500 outage right now; expect an update within 15 minutes.",
            ]
        )
    from langchain.chat_models import init_chat_model

    model_id = os.getenv("CHAT_MODEL", "openai:gpt-6-luna")
    return init_chat_model(model_id, temperature=0)


llm = get_llm()


# --- STEP 1: Define the State (the "Clipboard" schema) ---
class TicketState(TypedDict):
    # Append new chat messages safely using LangGraph's built-in message reducer
    messages: Annotated[list, add_messages]
    # Plain fields without Annotated use OVERWRITE (last write replaces old value)
    ticket_text: str
    priority: Literal["URGENT", "NORMAL", "UNSET"]
    # Accumulate audit notes across nodes using list concatenation (+)
    audit_trail: Annotated[list[str], operator.add]
    final_draft: str


# --- STEP 2: Write Nodes (each reads State and returns ONLY changed keys) ---
def classify_ticket(state: TicketState) -> dict:
    prompt = [
        SystemMessage(
            content="Classify this support ticket. Reply with ONLY one word: URGENT or NORMAL."
        ),
        HumanMessage(content=state["ticket_text"]),
    ]
    response = llm.invoke(prompt)
    # Normalize text defensively so routing never breaks on extra whitespace/casing
    label = "URGENT" if "URGENT" in response.content.upper() else "NORMAL"

    return {
        "priority": label,
        "messages": [response],
        "audit_trail": [f"Classified ticket as {label}"],
    }


def draft_escalation(state: TicketState) -> dict:
    reply = llm.invoke(
        [
            SystemMessage(content="Write a concise urgent SLA response promising 15-min triage."),
            HumanMessage(content=state["ticket_text"]),
        ]
    )
    return {
        "final_draft": reply.content,
        "messages": [reply],
        "audit_trail": ["Generated urgent escalation draft"],
    }


def draft_standard(state: TicketState) -> dict:
    reply = llm.invoke(
        [
            SystemMessage(content="Write a polite, helpful standard support reply."),
            HumanMessage(content=state["ticket_text"]),
        ]
    )
    return {
        "final_draft": reply.content,
        "messages": [reply],
        "audit_trail": ["Generated standard reply"],
    }


# --- STEP 3: Write the Conditional Router (State in -> Next Node Name out) ---
def route_by_priority(state: TicketState) -> Literal["draft_escalation", "draft_standard"]:
    if state["priority"] == "URGENT":
        return "draft_escalation"
    return "draft_standard"


# --- STEP 4: Assemble & Compile the Graph ---
builder = StateGraph(TicketState)

builder.add_node("classify", classify_ticket)
builder.add_node("draft_escalation", draft_escalation)
builder.add_node("draft_standard", draft_standard)

builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", route_by_priority)
builder.add_edge("draft_escalation", END)
builder.add_edge("draft_standard", END)

graph = builder.compile()


# --- STEP 5: Inspect and Run ---
if __name__ == "__main__":
    # Bonus: print an ASCII/Mermaid diagram of your compiled graph anytime!
    print(graph.get_graph().draw_mermaid())

    initial_input: TicketState = {
        "messages": [HumanMessage(content="Production checkout API is returning HTTP 500!")],
        "ticket_text": "Production checkout API is returning HTTP 500!",
        "priority": "UNSET",
        "audit_trail": ["Ticket received"],
        "final_draft": "",
    }

    final_state = graph.invoke(initial_input)
    print("Priority:", final_state["priority"])
    print("Audit Trail:", final_state["audit_trail"])
    print("Draft:\n", final_state["final_draft"])
```

#### Line-by-Line Walkthrough (What Each Part Does and Why)
* $\color{#D84315}\blacktriangleright$ **`get_llm()` (Stage A vs. Stage B):** Runs `FakeListChatModel` offline at `$0.00` by default when no `OPENAI_API_KEY` is set, and swaps seamlessly to `init_chat_model(os.getenv("CHAT_MODEL", "openai:gpt-6-luna"), temperature=0)` when your `.env` key is configured.
* $\color{#D84315}\blacktriangleright$ **`TicketState` (Step 1):** Declares every field on the shared clipboard. Notice how `messages` uses `add_messages` and `audit_trail` uses `operator.add`, while `priority` and `final_draft` have no `Annotated` wrapper (meaning new writes overwrite old values).
* $\color{#D84315}\blacktriangleright$ **`classify_ticket` (Step 2):** Notice the return dictionary! It does **not** return `ticket_text` or `final_draft`. In LangGraph, **nodes return partial updates (deltas)**, and the engine merges them for you.
* $\color{#D84315}\blacktriangleright$ **`route_by_priority` (Step 3):** A router function **never writes to state**; it only reads `state` and returns the string name of the destination node (or `END`). Using `Literal[...]` lets LangGraph validate destinations and draw arrows accurately in `draw_mermaid()`.
* $\color{#D84315}\blacktriangleright$ **`builder.compile()` (Step 4):** Locks the graph topology and verifies there are no dangling nodes before returning an executable `CompiledStateGraph`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{7. Under the Hood: Pregel Super-Steps and Channels}}$

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why LangGraph Works This Way}}$
> LangGraph compiles your graph into a **Pregel-inspired message-passing engine** (named after Google's bulk-synchronous parallel graph model). Execution runs in discrete **super-steps**:
>
> 1. **Activate:** All nodes scheduled for the current super-step start running simultaneously. Each reads the same frozen snapshot of State channels.
> 2. **Compute:** Each node runs its Python code (API calls, parsing, formatting) and produces a partial dictionary delta.
> 3. **Barrier and Merge:** The engine waits for every node in that super-step to finish, applies each field's **reducer** (`overwrite`, `add_messages`, `operator.add`, custom) atomically into the State channels, and evaluates outgoing edges to schedule the next super-step!

```mermaid
flowchart TB
    T1["⏱️ <b>Super-Step 1: Activate</b><br/><code>START → classify node</code>"]:::stepBlue --> T2["⚙️ <b>Compute</b><br/><code>Returns {priority: 'URGENT'}</code>"]:::stepOrange
    T2 --> T3["🔀 <b>Barrier and Reducer Merge</b><br/><code>Channels updated atomically; router picks next</code>"]:::stepPurple
    T3 --> T4["⏱️ <b>Super-Step 2: Activate</b><br/><code>draft_escalation node runs</code>"]:::stepBlue
    T4 --> T5["🛑 <b>Merge and Terminate</b><br/><code>final_draft merged → END reached</code>"]:::stepGreen

    classDef stepBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef stepOrange fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    classDef stepPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef stepGreen fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#1B5E20
```

This **super-step barrier** explains two critical rules you just learned:
* Why **two parallel nodes writing an overwrite field crash** (`InvalidUpdateError`): the barrier tries to merge both writes at the exact same instant and cannot decide which wins.
* Why **persistence and time-travel work seamlessly** (`Lesson 03`): LangGraph saves a snapshot right at each barrier!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In production AI architecture, you will see two ways teams use LangGraph:
* **Fast Standard Assistants:** Calling LangGraph's high-level `create_agent` helper (`Lesson 02`) when a standard tool-calling loop is enough.
* **Custom Production `StateGraph`s:** Dropping down to the exact `StateGraph` primitives from this lesson whenever the business demands **explicit guardrails, branching SLAs, audit trails, parallel worker fan-outs, or human approvals**.

Every production RAG assistant, SQL analyst, and automated operations pipeline you build in Phase 3 rests on getting your **State schema** and **Edge transitions** clean right here.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped to Later Lessons)}}$
> * $\color{#0288D1}\blacktriangleright$ **Agent Loops, Tools and `create_agent`:** Deferred to **Lesson 02** (`02 Cyclical Agent Patterns.md`), where a conditional edge loops backward from a tool node to an LLM node.
> * $\color{#0288D1}\blacktriangleright$ **Memory Across Turns (`builder.compile(checkpointer=...)`):** Passing a `checkpointer` into `.compile()` for multi-turn memory and durability modes is taught in **Lesson 03** (`03 Memory and Persistence.md`).
> * $\color{#0288D1}\blacktriangleright$ **Multi-Agent Routing (`Command` and `Send`):** Dynamic handoffs and parallel map-reduce fan-out are covered in **Lesson 04** (`04 Supervisor-Worker Multi-Agent.md`).
> * $\color{#0288D1}\blacktriangleright$ **Subgraphs and Granular `astream_events` (`on_chain_start` / `on_chain_end`):** Composing nested graphs and rich UI progress streams belong in **Lesson 05** (`05 Advanced LangGraph Patterns.md`).
> * $\color{#0288D1}\blacktriangleright$ **Production Observability and Tracing:** Full trace dashboards with LangSmith belong in **Phase 4 (Module 4.2)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision Axis}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Option A vs Option B}}$ | $\color{#BF360C}\textsf{\textbf{Architect Rule of Thumb}}$ |
| :--- | :---: | :--- | :--- |
| **State Base Schema** | `🟢 Core` | Custom `TypedDict` vs `MessagesState` | Subclass `MessagesState` for chat-first bots; write a clean `TypedDict` when non-chat structured fields dominate. |
| **Field Reducer** | `🟢 Core` | Overwrite vs `add_messages` vs `operator.add` vs Custom | Snapshot $\rightarrow$ Overwrite · Chat turns $\rightarrow$ `add_messages` · Parallel findings/sums $\rightarrow$ `operator.add` · Sliding window/dedup $\rightarrow$ Custom. |
| **Edge Type** | `🟢 Core` | `add_edge` vs `add_conditional_edges` | Always same next step $\rightarrow$ `add_edge` · Branching or looping $\rightarrow$ `add_conditional_edges`. |
| **Execution Method** | `🟢 Core` | `invoke`/`ainvoke` vs `stream`/`astream` | Batch/backend job $\rightarrow$ `ainvoke` · Interactive UI or long run $\rightarrow$ `astream`. |
| **Stream Granularity** | `🟢 Core` | `"updates"` vs `"messages"` vs `"values"` | Node step progress $\rightarrow$ `"updates"` · Live typing effect $\rightarrow$ `"messages"` · Full state snapshot debug $\rightarrow$ `"values"`. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `InvalidUpdateError: At key 'x': Can receive only one value per step` | Two parallel nodes wrote to a plain (overwrite) field during the same super-step. | Add an accumulating reducer (`Annotated[list, operator.add]` or custom reducer) to key `'x'`. |
| `GraphRecursionError` / infinite hang | A conditional edge looped without a valid path reaching `END`. | Ensure every loop branch can evaluate to `END` and pass `{"recursion_limit": 25}` in config. |
| `KeyError: 'priority'` inside a node | Node read a key that was never initialized in input or written by an earlier node. | Pass all initial keys at `invoke(...)` or define safe `.get("priority", "UNSET")` defaults. |
| `ValueError` / missing target on conditional edge | Router returned a string (e.g. `"urgent"` lowercase) that matches no registered node or mapping key. | Normalize router strings defensively and type-hint returns with `Literal[...]`. |
| Node returned data, but State stayed empty | Node returned a non-dict (e.g., raw string) or misspelled a State dictionary key. | Always return a `dict` whose keys match `TicketState` spelling identically. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Production)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: In-Place State Mutation Bypassing Reducers}}$
> Beginners often write `state["audit_trail"].append("done")` and return `{}` instead of returning `{"audit_trail": ["done"]}`. In a simple linear run, Python lets you mutate that list in memory without throwing an exception! **Why it destroys production:** it bypasses LangGraph's Pregel channel merge, corrupts time-travel snapshots (`Lesson 03`), loses updates in async/distributed workers, and causes unpredictable race conditions in parallel nodes. **Rule:** Treat `state` passed into a node as **strictly read-only** — always return new delta values!

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 2: Returning}}$ `{**state, ...}` $\color{#D84315}{\textsf{Instead of Partial Updates}}$
> Returning the entire `state` dictionary from a node feels safe, yet silently **breaks parallel execution** (because LangGraph thinks your node wrote to *every* key in `TicketState`, triggering `InvalidUpdateError` on unrelated keys) and causes **`add_messages` or `operator.add` fields to double-append** existing history! **Rule:** Return **only** the keys this specific node changed.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 3: Blocking Sync I/O Inside}}$ `async def` $\color{#D84315}{\textsf{Nodes}}$
> Defining `async def classify_ticket(state):` so you can run `graph.astream(...)`, then accidentally calling synchronous `llm.invoke(...)` or `requests.get(...)` inside it throws **zero errors** during testing — yet stalls Python's event loop so 100 concurrent users freeze behind one slow LLM call. **Rule:** Inside `async def` nodes, always use `await llm.ainvoke(...)` and `httpx.AsyncClient`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 4: Unbounded}}$ `add_messages` / `operator.add` $\color{#D84315}{\textsf{Growth}}$
> Accumulating reducers append indefinitely without error. Once multi-turn runs grow long, huge histories silently bloat token costs, trigger "Lost in the Middle" reasoning drops, and slow state serialization before finally hitting an unexpected provider context-length `400` error. **Rule:** Cap non-chat lists with a custom sliding-window reducer and manage chat history lengths deliberately (`Lesson 03`).

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import operator
from typing import Annotated, Literal, TypedDict
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages

class AppState(TypedDict):
    messages: Annotated[list, add_messages]       # 🟢 Chat history (append + id update)
    logs: Annotated[list[str], operator.add]       # 🟡 Accumulate parallel outputs
    decision: str                                  # 🟢 Plain type = overwrite

def step_one(state: AppState) -> dict:             # Read-only input -> partial delta dict!
    return {"decision": "go", "logs": ["step_one ok"]}

def router(state: AppState) -> Literal["step_two", "__end__"]:
    return "step_two" if state["decision"] == "go" else END

builder = StateGraph(AppState)
builder.add_node("step_one", step_one)
builder.add_node("step_two", lambda s: {"logs": ["step_two ok"]})
builder.add_edge(START, "step_one")
builder.add_conditional_edges("step_one", router)
builder.add_edge("step_two", END)

graph = builder.compile()
final = graph.invoke({"messages": [], "logs": [], "decision": ""})
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **5-Step Recipe:** State (`TypedDict` + reducers) $\rightarrow$ Nodes (partial deltas) $\rightarrow$ Edges (`add_edge` / `add_conditional_edges`) $\rightarrow$ `compile()` $\rightarrow$ `ainvoke` / `astream`.
* $\color{#2E7D32}\bullet$ **Read-Only In, Partial Delta Out:** Never mutate `state` in place and never return `{**state}`.
* $\color{#2E7D32}\bullet$ **Match Your Stream Mode:** Use `stream_mode="updates"` for step tracking and `stream_mode="messages"` for live token typing.
* $\color{#2E7D32}\bullet$ **Parallel Writes Need Reducers:** Any field updated simultaneously by two branches requires `add_messages`, `operator.add`, or a custom reducer.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Concurrency and State Design)}}$
You add two parallel enrichment nodes (`fetch_crm_profile` and `fetch_billing_status`) that both run right after `START`. Each node appends its findings to a field called `context_notes`, and each node also sets `last_checked_by` (declared as a plain `str` without `Annotated`). On the first run, the graph crashes with `InvalidUpdateError`. **Which field caused the crash, why, and how should you define both fields in `TypedDict`?**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Silent Failure Trap)}}$
A teammate writes a node like this and says *"All unit tests pass!"*:
```python
def log_step(state: AppState) -> dict:
    state["logs"].append("step_finished")
    return state
```
Identify **two silent production bugs** hiding inside those three lines.

<details>
<summary><b>🔍 Click to Reveal the Answers and Production Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Parallel Field Collision:}}$
* **What crashed:** `last_checked_by: str` caused `InvalidUpdateError` (and if `context_notes` also lacked a reducer, it crashed too!). Plain `TypedDict` fields use the **overwrite** reducer. When two parallel nodes run in the same Pregel super-step and both return a value for `last_checked_by`, LangGraph cannot pick a deterministic winner and halts immediately.
* **The Fix:**
  1. Give `context_notes` an accumulating reducer: `context_notes: Annotated[list[str], operator.add]`.
  2. Either remove `last_checked_by` from parallel branches (write it later in a single downstream merge node) **or** track a list of contributors with `operator.add` (`checked_by: Annotated[list[str], operator.add]`).

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Two Silent Production Traps:}}$
1. **In-place mutation (`state["logs"].append(...)`):** Mutating the input list directly bypasses LangGraph's Pregel reducer channels, breaks checkpoint snapshots and time-travel (`Lesson 03`), and loses entries under parallel branches.
2. **Returning the entire `state` dict (`return state`):** Telling LangGraph that this single node wrote to *every* field in `AppState` causes `operator.add` fields like `logs` to **duplicate their entire existing contents** (`old + old`) and crashes parallel siblings with `InvalidUpdateError`!
3. **The Fix:**
```python
def log_step(state: AppState) -> dict:
    return {"logs": ["step_finished"]}  # Read-only input, partial delta output!
```

</details>

---

⏭️ **Ready for the next step?** Right now your graph can branch once and exit — it still cannot **loop** to call tools, read results, and decide whether it needs another step. Continue to [02 — Cyclical Agent Patterns →](02%20Cyclical%20Agent%20Patterns.md) when you type **`Next`**!
