# $\Huge\color{#0D47A1}{\textsf{03 — Memory and Persistence: Checkpointers, Stores and Threads}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(60%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/LangGraph-v1.2%2B%20Durable-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.1** · **Lesson 3 of 7** · [← Prev: 02 Cyclical Agent Patterns](02%20Cyclical%20Agent%20Patterns.md) · [Phase 3 Index](../README.md) · [Next: 04 Supervisor-Worker Multi-Agent →](04%20Supervisor-Worker%20Multi-Agent.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Lesson 02**, you built a ReAct agent that reasons, calls tools, and loops cleanly during a single run. Then ask a real follow-up: *"Wait — what about that same order tomorrow?"* Your Lesson-02 agent replies with complete amnesia. Worse, if a server restarts during step 4 of an expensive research job, every prior tool output vanishes and the entire workflow has to start over from zero. Real production assistants need two distinct kinds of memory: **short-term memory** (continuing *this* conversation and recovering if a step crashes) and **long-term entity memory** (recalling user preferences and facts *weeks later* across brand-new chat sessions). LangGraph delivers both through **Checkpointers** and **Stores**.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Graph `State`, `add_messages` reducer, and `compile()` from `Lesson 01`, plus the ReAct tool loop from `Lesson 02`.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Multi-agent shared context (`Lesson 04`), subgraph persistence (`Lesson 05`), and Human-in-the-Loop approval gates (`Module 3.5 Lesson 02` — which physically *cannot exist* without checkpoints!).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** "PostgreSQL / Redis checkpointing" appears in **~60% of agentic AI job postings**. Knowing how to separate thread state from cross-session entity memory, pick the right database backend, and tune durability modes (`sync`, `async`, `exit`) separates production architects from notebook tinkerers.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Checkpointer}$ | A storage adapter that automatically snapshots your graph's `State` at every super-step boundary. |
| $\color{#0D47A1}\mathbf{Checkpoint}$ | One frozen snapshot of graph `State` at a specific step, stamped with a unique monotonic `checkpoint_id`. |
| $\color{#0D47A1}\mathbf{Thread}$ | One ongoing conversation or workflow run, identified by a string key called `thread_id`. |
| `thread_id` | The lookup label passed inside `config["configurable"]` telling LangGraph *which* conversation snapshot to load and update. |
| $\color{#00695C}\mathbf{Short\text{-}Term\space Memory}$ | Thread-scoped conversation state managed by a **Checkpointer** (remembers turns inside one chat). |
| $\color{#4A148C}\mathbf{Long\text{-}Term\space Memory}$ | User-scoped facts, preferences, and entity profiles kept *across* separate threads inside a **Store**. |
| $\color{#4A148C}\mathbf{Store}$ | A namespaced JSON key-value (and optional semantic vector search) database shared across all conversations (`BaseStore`). |
| $\color{#4A148C}\mathbf{Entity\space Memory}$ | Structured facts remembered about specific people, accounts, or preferences across sessions (e.g., `"user_123"` prefers `"bullet summaries"`). |
| `InMemorySaver` / `MemorySaver` | Built-in RAM-only checkpointer for local tests (wipes completely on process restart). |
| `PostgresSaver` / `RedisSaver` | Production database checkpointers (`langgraph-checkpoint-postgres` and `langgraph-checkpoint-redis`) with sync and async drivers. |
| $\color{#BF360C}\mathbf{Durability\space Mode}$ | A per-run setting (`"sync"`, `"async"`, or `"exit"`) controlling *when* checkpoints flush to the database. |
| $\color{#BF360C}\mathbf{Durable\space Execution}$ | Resuming a crashed run right from its last saved checkpoint via `graph.invoke(None, config)` instead of restarting from scratch. |
| $\color{#BF360C}\mathbf{Time\space Travel}$ | Inspecting past checkpoints (`get_state_history`), editing state (`update_state`), or replaying/forking from an earlier step. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: The Auto-Saving Notepad and the Filing Cabinet}}$

Imagine working as a customer support specialist handling dozens of calls a day:

1. **The Auto-Saving Notepad (Checkpointer + `thread_id` = Short-Term Memory):**
   Every time a customer opens a live ticket, you grab a fresh notepad stamped with their ticket number (`thread_id = "ticket-902"`). Even better, imagine a photocopier snaps a picture of your notepad **after every single line you write**. If the power goes out mid-call, you reboot, grab photocopy #4 for `"ticket-902"`, and keep talking without asking the customer to repeat anything.
2. **The Client Filing Cabinet (Store + Namespace = Long-Term Entity Memory):**
   When that ticket closes, you do **not** read every past 50-page transcript forever. Instead, you save key facts inside a permanent client folder (`("users", "sam_88")`): `"prefers_concise_replies": true`, `"plan": "Enterprise"`. Six months later, Sam starts a **brand-new** ticket (`thread_id = "ticket-4105"`). Your agent pulls Sam's folder from the filing cabinet and instantly respects Sam's preferences on message #1!

```mermaid
flowchart TB
    U["👤 <b>Incoming Request</b><br/><code>user_id: sam_88 | thread_id: ticket-4105</code>"]:::userBlue --> G{"⚙️ <b>Compiled LangGraph Agent</b>"}:::graphPurple

    G <-->|"Load / Save State per step<br/>Keyed by thread_id"| CP[("📝 <b>Checkpointer (Short-Term)</b><br/><code>PostgresSaver / RedisSaver</code><br/><i>Turns, tool calls, crash recovery</i>")]:::cpTeal
    G <-->|"Read / Search / Put Entity Facts<br/>Keyed by (namespace, key)"| ST[("🗄️ <b>Store (Long-Term)</b><br/><code>PostgresStore + pgvector</code><br/><i>User preferences across ALL threads</i>")]:::storeOrange

    classDef userBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef graphPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef cpTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef storeOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> You never build "memory logic" inside your prompts or manually glue chat histories together in Python. **Short-term memory is automatic state persistence** (Checkpointer + `thread_id`), and **long-term entity memory is a separate cross-thread lookup box** (Store + user namespace). One saves *where this run is*; the other saves *what this agent learned forever*.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#BF360C}\blacktriangleright\space\color{#BF360C}{\textsf{1. Problem-First Contrast: Stateless Amnesia vs. Thread Checkpointing}}$

Look at why a stateless agent breaks on turn 2, and how **two lines** fix it:

```diff
- ❌ STATELESS AGENT (Amnesia on every request):
- graph = builder.compile()
- graph.invoke({"messages": [{"role": "user", "content": "My order ID is 4419."}]})
- graph.invoke({"messages": [{"role": "user", "content": "What was my order ID?"}]})
- # -> "I don't have any order ID in our conversation." (Each call starts blank!)

+ ✅ CHECKPOINTED AGENT (Short-Term Memory + Crash Recovery):
+ from langgraph.checkpoint.memory import InMemorySaver  # Swap for PostgresSaver in prod!
+ graph = builder.compile(checkpointer=InMemorySaver())
+
+ config = {"configurable": {"thread_id": "conv-sam-01"}}
+ graph.invoke({"messages": [{"role": "user", "content": "My order ID is 4419."}]}, config)
+ graph.invoke({"messages": [{"role": "user", "content": "What was my order ID?"}]}, config)
+ # -> "Your order ID is 4419." (Checkpointer loaded step history for "conv-sam-01"!)
```

*(Note: `MemorySaver` is kept as an alias in LangGraph `1.2+`, though `InMemorySaver` is the modern canonical name.)*

#### 12-Line Runnable Starter (`InMemorySaver` — `$0.00`, Zero LLM, Zero Database)
Feel `thread_id` persistence in plain Python before comparing database backends below:
```python
from typing import TypedDict
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph

class Counter(TypedDict):
    total: int

b = StateGraph(Counter)
b.add_node("add", lambda s: {"total": s["total"] + 1})
b.add_edge(START, "add"); b.add_edge("add", END)
g = b.compile(checkpointer=InMemorySaver())

cfg_a = {"configurable": {"thread_id": "user-a"}}
print(g.invoke({"total": 0}, cfg_a)["total"])     # -> 1
print(g.get_state(cfg_a).values["total"])         # -> 1 (saved under thread "user-a"!)
```

---

### $\large\color{#BF360C}\blacktriangleright\space\color{#BF360C}{\textsf{2. Deep Reference: Choosing Your Checkpointer Backend}}$

Because every checkpointer shares the exact same `compile(checkpointer=...)` contract, you prototype in RAM and swap to PostgreSQL or Redis without touching a single graph node.

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Which Checkpointer to Pick}}$
> * $\color{#00C853}\blacktriangleright$ **Core (Local Dev & Unit Tests):** **`InMemorySaver`** — zero setup, wipes on exit.
> * $\color{#00C853}\blacktriangleright$ **Core (Production Default):** **`PostgresSaver` / `AsyncPostgresSaver`** — full checkpoint history, SQL durability, works across scaled containers.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Low-Latency / Expiring Sessions):** **`RedisSaver` / `ShallowRedisSaver`** — fast TTL expiry on Redis 8.0+ / Redis Stack.
> * $\color{#757575}\blacktriangleright$ **Reference / Single-Process Local Tool:** **`SqliteSaver`** — single disk file; not for multi-server web apps.

#### (a) `🟢 Core` `InMemorySaver` (Development and Tests)
* **What and why:** Keeps checkpoints in a Python `defaultdict` inside process RAM.
* **Key Features:**
  * Zero external dependencies; instant execution in tests and scripts.
  * Supports both sync (`invoke`) and async (`ainvoke`) methods out of the box.
* **Syntax:**
  ```python
  from langgraph.checkpoint.memory import InMemorySaver

  checkpointer = InMemorySaver()
  graph = builder.compile(checkpointer=checkpointer)
  ```
* **✅ Use when:** Local notebooks, pytest suites, and quick prototypes.
* **🚫 Avoid when $\rightarrow$ use `PostgresSaver` / `RedisSaver`:** Staging or production deployments (any restart or multiple worker replicas wipes or splits memory!).
* **⚠️ Gotcha:** Never forget to swap this out before deploying — nothing throws an error in dev, yet users silently lose their sessions the moment a server container restarts!

#### (b) `🟢 Core` `PostgresSaver` and `AsyncPostgresSaver` (Production Default)
* **What and why:** Stores every thread checkpoint durably inside PostgreSQL (`langgraph-checkpoint-postgres`). The industry default for enterprise assistants, HITL approvals, and audit trails.
* **Key Features:**
  * Full multi-worker concurrency and transactional crash recovery.
  * Pairs cleanly with PostgreSQL `pgvector` (Phase 2) inside a single database cluster.
  * Supports dedicated sync (`PostgresSaver`) and async (`AsyncPostgresSaver`) connection pools via `psycopg_pool`.
* **Syntax (Production Async FastAPI-Ready Setup):**
  ```python
  # pip install langgraph-checkpoint-postgres "psycopg[binary]" psycopg_pool
  from psycopg_pool import AsyncConnectionPool
  from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

  DB_URI = "postgresql://postgres:postgres@localhost:5432/agent_db?sslmode=disable"

  async def run_with_postgres():
      # CRITICAL: autocommit=True & prepare_threshold=0 prevent index/setup transaction deadlocks!
      async with AsyncConnectionPool(
          conninfo=DB_URI,
          max_size=20,
          kwargs={"autocommit": True, "prepare_threshold": 0},
      ) as pool:
          checkpointer = AsyncPostgresSaver(pool)
          await checkpointer.setup()          # Run once (or during startup migration) to create tables

          graph = builder.compile(checkpointer=checkpointer)
          config = {"configurable": {"thread_id": "order-thread-4419"}}
          result = await graph.ainvoke(
              {"messages": [{"role": "user", "content": "Track order 4419"}]},
              config=config,
          )
          return result
  ```
* **✅ Use when:** Production backends, horizontally scaled APIs, HITL approval workflows, and regulated systems needing step history.
* **🚫 Avoid when $\rightarrow$ use `RedisSaver` / `ShallowRedisSaver`:** You already run Redis for ultra-low-latency short-lived chat sessions where automatic TTL expiration is preferred over permanent SQL audit logs.
* **⚠️ Gotchas:**
  1. Call `setup()` / `asetup()` on first launch so checkpoint tables exist.
  2. Never use sync `PostgresSaver` inside `async def` FastAPI routes — always use `AsyncPostgresSaver`.
  3. Keep `thread_id` under **255 characters** (use UUIDs/hashes, not concatenated user prompts).

#### (c) `🟡 Occasional` `RedisSaver`, `AsyncRedisSaver` and `ShallowRedisSaver`
* **What and why:** Stores checkpoints in Redis (`langgraph-checkpoint-redis`) with optional **TTL (Time-To-Live)** so inactive sessions auto-expire instead of piling up forever.
* **Key Features:**
  * Ultra-low read/write latency per super-step.
  * Native **`ttl` expiration** (`default_ttl`, `refresh_on_read`) for automatic session cleanup.
  * **`ShallowRedisSaver`:** Keeps *only the latest checkpoint* per thread rather than every historical step — cutting RAM usage dramatically when you do not need Time Travel!
* **Syntax:**
  ```python
  # pip install langgraph-checkpoint-redis (requires Redis 8.0+ or Redis Stack with JSON + Search!)
  from langgraph.checkpoint.redis.aio import AsyncRedisSaver

  async def run_with_redis():
      ttl_cfg = {"default_ttl": 60 * 24, "refresh_on_read": True}   # Expire after 24h idle
      async with AsyncRedisSaver.from_conn_string("redis://localhost:6379", ttl=ttl_cfg) as cp:
          await cp.asetup()
          graph = builder.compile(checkpointer=cp)
          # Use ShallowRedisSaver if you only need latest state and zero Time Travel history!
  ```
* **✅ Use when:** High-throughput chat services with thousands of short-lived threads and existing Redis infrastructure.
* **🚫 Avoid when $\rightarrow$ use `PostgresSaver`:** You require long-term durable audit logs, complex SQL retention rules, or run standard Redis without `RedisJSON` + `RediSearch`.
* **⚠️ Gotcha:** Plain vanilla Redis *without* Redis 8.0+ / Redis Stack (`RedisJSON` + `RediSearch`) fails! Also ensure `langgraph-checkpoint-redis` is kept updated past **`CVE-2026-27022`** (a patched filter-injection vulnerability in older releases).

#### (d) `⚪ Reference` `SqliteSaver` (Single-File Disk Persistence)
* **What and why:** Saves checkpoints to a local `.db` SQLite file (`langgraph-checkpoint-sqlite`).
* **Key Features:** Zero database server; survives local restarts cleanly.
* **Syntax:**
  ```python
  from langgraph.checkpoint.sqlite import SqliteSaver
  with SqliteSaver.from_conn_string("checkpoints.db") as checkpointer:
      graph = builder.compile(checkpointer=checkpointer)
  ```
* **✅ Use when:** Desktop CLI agents, single-process internal scripts, or local demos needing restart survival.
* **🚫 Avoid when $\rightarrow$ use `PostgresSaver`:** Multi-worker web servers (`AsyncSqliteSaver` is also explicitly discouraged for multi-user production due to write-lock contention).
* **⚠️ Gotcha:** Concurrent writes across multiple threads can hit `database is locked` errors under heavy web load.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Managed Hosting Note (LangSmith Deployment / Agent Server)}}$
> If you deploy your graph onto **LangSmith Deployment** (`Lesson 05`), do **not** wire `InMemorySaver` or a manual `PostgresSaver` inside `builder.compile()` — the managed Agent Server injects its own production PostgreSQL checkpointer and Store automatically!

---

### $\large\color{#BF360C}\blacktriangleright\space\color{#BF360C}\textsf{3. Durability Modes (}$`sync` $\large\color{#BF360C}\textsf{vs}$ `async` $\large\color{#BF360C}\textsf{vs}$ `exit`$\large\color{#BF360C}\textsf{) and Crash Recovery}$

In LangGraph `1.2+`, you control **when** checkpoints hit your database using the `durability` argument on `invoke`, `ainvoke`, `stream`, or `astream`:

```mermaid
flowchart LR
    subgraph M1["🔒 durability='sync' (Zero Step Loss)"]
        direction LR
        S1["Node 1"]:::bBlue --> W1["💾 Wait for DB Write"]:::bGreen --> S2["Node 2"]:::bBlue
    end
    subgraph M2["⚡ durability='async' (Default Balance)"]
        direction LR
        A1["Node 1"]:::bBlue --> A2["Node 2 + 💾 Background Write"]:::bOrange
    end
    subgraph M3["🚀 durability='exit' (Max Speed)"]
        direction LR
        E1["Node 1"]:::bBlue --> E2["Node 2"]:::bBlue --> W3["💾 Single Write at END"]:::bTeal
    end

    classDef bBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef bGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef bOrange fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef bTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
```

| $\color{#4A148C}\textsf{\textbf{Durability Mode}}$ | $\color{#00695C}\textsf{\textbf{When It Writes to DB}}$ | $\color{#0D47A1}\textsf{\textbf{Crash Risk vs Speed}}$ | $\color{#BF360C}\textsf{\textbf{Use When}}$ |
| :--- | :--- | :--- | :--- |
| **`"sync"`** | Blocks after *every* super-step until persisted | **Zero step loss**; adds DB write latency per step | Payments, legal workflows, slow expensive multi-step agents |
| **`"async"`** *(default)* | Writes in background while *next* step starts | High throughput; crash mid-step could lose latest step | Standard chatbots and general multi-turn assistants |
| **`"exit"`** | Writes **only** when graph exits, errors, or pauses | Fastest; process crash mid-run loses intermediate steps | Short, cheap, easily replayable pipelines |

#### Durable Crash Recovery (`invoke(None, config)`)
Because LangGraph saves completed node outputs (`pending_writes`) per super-step, recovering after a worker crash is one line:
```python
# Suppose worker died during Step 3 (after Step 1 & Step 2 finished and saved!)
# Passing `None` as input tells LangGraph: "Do NOT restart — resume from last checkpoint!"
recovered = await graph.ainvoke(None, config=config, durability="sync")
```
Steps 1 and 2 are **not re-executed** — execution resumes cleanly right at the failed step!

---

### $\large\color{#BF360C}\blacktriangleright\space\color{#BF360C}\textsf{4. Inspecting History and Time Travel (}$`get_state`$\large\color{#BF360C}\textsf{,}$ `update_state`$\large\color{#BF360C}\textsf{)}$

Every checkpoint forms an immutable linked chain (`thread_id` $\rightarrow$ `checkpoint_id`), letting you inspect live state, rewind to an earlier turn, edit a corrupted field, and branch forward:

```python
config = {"configurable": {"thread_id": "conv-sam-01"}}

# 1) Inspect the latest saved snapshot for this thread
current = graph.get_state(config)
print("Next node to run:", current.next)
print("Current messages:", len(current.values["messages"]))

# 2) Walk full checkpoint history (newest snapshot first)
history = list(graph.get_state_history(config))
for snap in history:
    print(snap.config["configurable"]["checkpoint_id"], "| next:", snap.next)

# 3) Time Travel: fork from an earlier checkpoint (e.g., history[2]) and inject a fix!
older_cfg = history[2].config          # Carries BOTH thread_id AND exact checkpoint_id
branched_cfg = graph.update_state(
    older_cfg,
    {"priority": "URGENT"},            # Patch state before replaying
    as_node="classify",                # Pretend the 'classify' node made this update
)
# Resume forward from the patched historical checkpoint!
replayed = graph.invoke(None, branched_cfg)
```

---

### $\large\color{#BF360C}\blacktriangleright\space\color{#BF360C}\textsf{5. Long-Term Cross-Thread Memory:}$ `Store` $\large\color{#BF360C}\textsf{and Entity Memory}$

A Checkpointer only knows **this thread**. What if Sam tells your agent in Thread #1: *"Always format reports as 3 bullet points, and I manage the EMEA region"* — and returns next week in Thread #99? That requires a **Store** (`InMemoryStore` locally, **`PostgresStore`** in production) organized by `(namespace, key)`.

```python
# Stage A (offline $0.00): pip install langgraph langchain-core
# Stage B (live cloud):    pip install langgraph "langchain[openai]" langgraph-store-postgres
import os
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langchain_core.runnables import RunnableConfig
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.store.base import BaseStore
from langgraph.store.memory import InMemoryStore
# Production drop-in replacement:
# from langgraph.store.postgres import PostgresStore

# Standalone LLM & Store init: Stage A ($0.00 offline) vs Stage B (live .env + semantic index)
if os.getenv("USE_MOCK") == "1" or not os.getenv("OPENAI_API_KEY"):
    llm = FakeListChatModel(
        responses=["Got it — I saved your preference for 3-bullet summaries!"]
    )
    store = InMemoryStore()
    HAS_VECTOR_INDEX = False
else:
    from langchain.chat_models import init_chat_model
    from langchain.embeddings import init_embeddings

    llm = init_chat_model(os.getenv("CHAT_MODEL", "openai:gpt-6-luna"), temperature=0)
    store = InMemoryStore(
        index={
            "dims": 1536,
            "embed": init_embeddings("openai:text-embedding-3-small"),
            "fields": ["fact"],
        }
    )
    HAS_VECTOR_INDEX = True

def personalized_agent(state: MessagesState, config: RunnableConfig, *, store: BaseStore) -> dict:
    user_id = config["configurable"]["user_id"]
    namespace = ("entity_profiles", user_id)         # Namespace isolates each user cleanly!

    # 1) READ Entity Memory relevant to the current message across ALL past threads
    latest_text = state["messages"][-1].content
    recalled = (
        store.search(namespace, query=latest_text, limit=3)
        if HAS_VECTOR_INDEX
        else store.search(namespace, limit=3)
    )
    profile_notes = "\n".join(f"- {item.value['fact']}" for item in recalled) or "None yet."

    # 2) USE recalled entity facts in your LLM prompt
    system_prompt = f"User profile facts from past sessions:\n{profile_notes}"
    reply = llm.invoke([{"role": "system", "content": system_prompt}, *state["messages"]])

    # 3) WRITE new durable entity preference if user stated one (e.g., extracted via structured LLM)
    if "bullet" in latest_text.lower():
        store.put(namespace, "formatting_pref", {"fact": "User prefers 3-bullet summaries."})

    return {"messages": [reply]}

# Assemble standalone graph & compile with BOTH layers: Checkpointer + Store!
store_builder = StateGraph(MessagesState)
store_builder.add_node("agent", personalized_agent)
store_builder.add_edge(START, "agent")
store_builder.add_edge("agent", END)
app = store_builder.compile(checkpointer=InMemorySaver(), store=store)

# Call with BOTH thread_id (conversation) and user_id (long-term identity):
cfg = {"configurable": {"thread_id": "new-week-thread-99", "user_id": "sam_88"}}
res = app.invoke({"messages": [HumanMessage(content="Please always use bullet points.")]}, config=cfg)
print(res["messages"][-1].content)
print("Saved entity items:", [x.value for x in store.search(("entity_profiles", "sam_88"))])
```

> [!TIP]
> ### $\color{#1B5E20}{\textsf{GDPR / Right-to-Delete Rule for Entity Stores}}$
> Persistent stores retain user details indefinitely across conversations. Always expose an account cleanup hook calling `store.delete(("entity_profiles", user_id), key)` (and pruning `thread_id` checkpoints) so users can genuinely erase their data!

---

### $\large\color{#BF360C}\blacktriangleright\space\color{#BF360C}{\textsf{6. Under the Hood: Channel Serialization and Pending Writes}}$

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Checkpoints Support Replay Without Redoing Work}}$
> At every super-step barrier (`Lesson 01`), LangGraph serializes all State channels using `JsonPlusSerializer` into a checkpoint row containing:
> * **`channel_values`:** Exact current State values.
> * **`channel_versions`:** Monotonic counters tracking which node last updated which channel.
> * **`pending_writes`:** Intermediate outputs from sibling nodes that *succeeded* even if another parallel branch crashed!
>
> When you call `ainvoke(None, config)`, LangGraph loads the latest checkpoint row, restores all completed sibling writes from `pending_writes`, and executes **only** the incomplete node. Notice also that keeping full step snapshots means a 30-step conversation generates **30+ rows** — which is why retention pruning matters in production!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In real AI architectures, **Checkpointers** and **Stores** solve two totally separate engineering problems:
* **Checkpointer (`PostgresSaver` / `RedisSaver`):** Gives your agent conversational continuity, horizontal multi-server scale, crash resumption, and time-travel debugging per `thread_id`.
* **Store (`PostgresStore` + `pgvector`):** Gives your agent cross-session **entity memory** — remembering user preferences, roles, and learned guidelines months later on completely new `thread_id`s.

Most importantly, **Human-in-the-Loop approvals** (`Module 3.5`) only work because the graph can safely save a checkpoint, sleep for 4 hours while a manager reviews an email, and wake back up inside a different container!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped to Later Lessons)}}$
> * $\color{#0288D1}\blacktriangleright$ **Multi-Agent Shared State and Subgraph Checkpointing (`checkpointer=True` vs `False`):** Covered in **Lesson 04** (`04 Supervisor-Worker Multi-Agent.md`) and **Lesson 05** (`05 Advanced LangGraph Patterns.md`).
> * $\color{#0288D1}\blacktriangleright$ **Managed Persistence in LangSmith Deployment:** Covered in **Lesson 05** (`05 Advanced LangGraph Patterns.md`).
> * $\color{#0288D1}\blacktriangleright$ **Pausing Checkpoints for Human Approval (`interrupt()` + `Command(resume=...)`):** Taught with strict idempotency protections in **Module 3.5 Lesson 02**.
> * $\color{#0288D1}\blacktriangleright$ **Production Observability and Context Window Compression:** Covered in **Phase 4 (Modules 4.2 and 4.4)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Need / Dimension}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This Option}}$ | $\color{#BF360C}\textsf{\textbf{Because (Trade-Off)}}$ |
| :--- | :---: | :--- | :--- |
| **Memory Scope** | `🟢 Core` | **Checkpointer** (`thread_id`) vs **Store** (`namespace`) | Same chat or crash resume $\rightarrow$ Checkpointer · Across chats/weeks (user preferences) $\rightarrow$ Store. |
| **Local Dev Checkpointer** | `🟢 Core` | `InMemorySaver` (or `SqliteSaver` for restart test) | Zero infra in tests (`InMemorySaver`); wipes on exit! |
| **Production Checkpointer** | `🟢 Core` | `AsyncPostgresSaver` (`psycopg_pool`) | Durable full history, ACID guarantees, scaled multi-container web APIs. |
| **Expiring / Low-Latency Checkpointer** | `🟡 Occasional` | `AsyncRedisSaver` / `ShallowRedisSaver` | Built-in TTL expiry; `ShallowRedisSaver` saves RAM by dropping history. Needs Redis 8.0+ / Stack. |
| **Durability Mode** | `🟢 Core` | `"sync"` vs `"async"` vs `"exit"` | Financial/critical steps $\rightarrow$ `"sync"` · Standard chat $\rightarrow$ `"async"` · Cheap short batch $\rightarrow$ `"exit"`. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ValueError: Checkpointer requires configurable['thread_id']` | Compiled with a checkpointer, then called `invoke(inp)` without `config`. | Always pass `config={"configurable": {"thread_id": "..."}}`. |
| `relation "checkpoints" does not exist` | Connected `PostgresSaver` / `AsyncPostgresSaver` to a fresh DB without initializing tables. | Call `checkpointer.setup()` (or `await checkpointer.asetup()`) once on boot. |
| `CREATE INDEX CONCURRENTLY cannot run inside a transaction block` | Passed a `psycopg_pool` without `autocommit=True` during `setup()`. | Configure `kwargs={"autocommit": True, "prepare_threshold": 0}` on the pool. |
| `StringDataRightTruncation` on `thread_id` in Postgres | Passed an unhashed raw prompt or composite label > **255 chars** as `thread_id`. | Use UUIDs (`uuid7()`) or SHA-256 hashes under 255 characters. |
| `unknown command 'JSON.SET'` / `'FT.SEARCH'` in Redis | Connected `RedisSaver` to plain Redis < 8.0 instead of Redis 8.0+ or Redis Stack. | Deploy Redis 8.0+ or Redis Stack (with `RedisJSON` and `RediSearch` modules enabled). |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Production)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: Unbounded Checkpoint Table and Context Window Bloat}}$
> LangGraph **never auto-deletes PostgreSQL checkpoints**, and `add_messages` appends every user message and verbose tool JSON forever. Over weeks of active use, Postgres storage silently mushrooms to tens of gigabytes while loading a 50-turn thread silently exceeds your LLM context window or tanks latency! **Fix:** Pair `trim_messages` / summarization inside your agent node with a scheduled Postgres checkpoint pruning job (or `AsyncRedisSaver` with TTL / `ShallowRedisSaver`).

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 2:}$ `InMemorySaver` $\color{#B71C1C}\textsf{Split-Brain in Multi-Worker Deployments}$
> Locally with 1 worker, `InMemorySaver` works flawlessly. Deploy behind a load balancer with 4 Uvicorn workers and turn 1 lands on Worker A while turn 2 lands on Worker B — users experience mysterious random amnesia with **zero error logs**! **Fix:** Always use `AsyncPostgresSaver` or `AsyncRedisSaver` in any multi-worker or containerized environment.

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 3: Missing Security Patch on}$ `RedisSaver` $\color{#B71C1C}\textsf{(}$`CVE-2026-27022`$\color{#B71C1C}\textsf{)}$
> Unpatched versions of `langgraph-checkpoint-redis` allowed RediSearch filter-query injection via unsanitized metadata filters inside `.list()` calls, letting attackers read checkpoints belonging to **other `thread_id`s** without raising an error! **Fix:** Keep `langgraph-checkpoint-redis` patched to latest, and **never** pass raw user strings straight into checkpointer search filters.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 4: Store Missing}$ `index={...}` $\color{#D84315}\textsf{Silently Disables Semantic Search}$
> Calling `InMemoryStore()` or `PostgresStore` without the `index={"dims": ..., "embed": ...}` dictionary raises **no error** when you call `store.search(ns, query="...")` — semantic matching is simply skipped! **Fix:** Always configure `index` when semantic recall is needed, and verify `pgvector` is installed in PostgreSQL.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# 1. Short-Term Persistence (This Conversation + Crash Recovery)
from langgraph.checkpoint.memory import InMemorySaver          # Dev only
# Prod: from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

# 2. Long-Term Entity Memory (Cross-Session User Facts)
from langgraph.store.memory import InMemoryStore               # Prod: PostgresStore

graph = builder.compile(checkpointer=InMemorySaver(), store=InMemoryStore())

# 3. Call with BOTH thread_id (conversation) + user_id (long-term namespace)
cfg = {"configurable": {"thread_id": "conv-123", "user_id": "sam_88"}}
out = await graph.ainvoke({"messages": [...]}, config=cfg, durability="sync")

# 4. Recover after crash OR fork from history
await graph.ainvoke(None, config=cfg)                          # Resume from checkpoint
history = list(graph.get_state_history(cfg))                   # Time travel snapshots
patched = graph.update_state(history[1].config, {"k": "v"}, as_node="my_node")
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Checkpointer = Short-Term (per `thread_id`); Store = Long-Term (per `user_id` namespace).**
* $\color{#2E7D32}\bullet$ **Dev $\rightarrow$ Prod:** Prototype with `InMemorySaver`/`InMemoryStore`; deploy with `AsyncPostgresSaver` (`autocommit=True` pool + `.asetup()`) + `PostgresStore` (skip manual checkpointer only on LangSmith Deployment).
* $\color{#2E7D32}\bullet$ **Pick Durability Deliberately:** `"sync"` for critical/expensive writes, `"async"` for standard interactive agents, `"exit"` for cheap replayable jobs.
* $\color{#2E7D32}\bullet$ **Prune & Trim:** Never let `add_messages` or Postgres checkpoints grow unboundedly.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Checkpointer vs. Store Architecture)}}$
You deploy an enterprise assistant behind 3 FastAPI containers using `InMemorySaver`. Users report **two separate problems**:
1. Half the time, Turn 2 forgets what they just said in Turn 1.
2. Even when Turn 2 works, returning users opening a *brand-new chat next week* still have to re-tell the bot their preferred report language and department.

**Identify both root causes and the exact two production components required to fix them.**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 2 (Durability and Crash Recovery)}$
Your agent runs a 5-step financial reconciliation graph (`fetch_ledger -> check_taxes -> compute_payout -> send_alert -> finalize`) with `durability="exit"`. Midway through `compute_payout`, the Python worker container gets killed by an out-of-memory restart. What happens when you call `await graph.ainvoke(None, config)` after the container boots back up — and what single parameter change prevents losing Steps 1 and 2 next time?

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Fixing Split-Brain Short-Term and Missing Long-Term Memory:}}$
1. **Why Turn 2 randomly forgets Turn 1:** `InMemorySaver` stores checkpoints in **process RAM** inside a single container. When Turn 1 hits Container #1 and Turn 2 routes to Container #2 (or after a container restart), Container #2 has an empty dictionary! **Fix:** Switch to a shared, durable **`AsyncPostgresSaver`** (with `psycopg_pool`, `autocommit=True`, and `asetup()`), reusing the same `thread_id` per conversation.
2. **Why new chats next week forget preferences:** A checkpointer is strictly scoped to a single `thread_id`. A new chat next week gets a fresh `thread_id`, so it naturally starts clean! **Fix:** Add a **`PostgresStore`** (`store=...`) namespaced by `("entity_profiles", user_id)` to persist durable user preferences across all threads.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}\textsf{Answer 2 — Durability}$ `"exit"` $\color{#1B5E20}\textsf{vs}$ `"sync"` $\color{#1B5E20}\textsf{Trap:}$
* **What happens on recovery:** With `durability="exit"`, LangGraph **never wrote checkpoints during Steps 1 and 2** — it only writes when a run finishes, errors gracefully, or pauses on an interrupt. Because the container was hard-killed mid-run, **nothing was persisted**, so `ainvoke(None, config)` finds no saved intermediate steps (all work from Step 1 onward is lost)!
* **The Fix:** Switch critical, expensive, or financial runs to **`durability="sync"`** (`await graph.ainvoke(..., config=cfg, durability="sync")`), guaranteeing every completed super-step is durably flushed to Postgres *before* the next step starts.

</details>

---

⏭️ **Ready for the next step?** Your single agent now loops cleanly, recovers from crashes, and remembers users across weeks. Now imagine loading **20 different tools** (SQL, RAG docs, Billing API, Email, CRM) onto that one agent — suddenly its prompt balloons and accuracy collapses. Time to promote our single agent into a coordinated team! Continue to [04 — Supervisor-Worker Multi-Agent →](04%20Supervisor-Worker%20Multi-Agent.md) when you type **`Next`**!
