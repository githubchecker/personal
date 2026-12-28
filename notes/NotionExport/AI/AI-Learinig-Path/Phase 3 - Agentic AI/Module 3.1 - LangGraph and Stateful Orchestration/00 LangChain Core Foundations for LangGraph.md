# $\Huge\color{#0D47A1}{\textsf{00 — LangChain Core Foundations for LangGraph}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-BRIDGE%20FOUNDATION-00897B?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Stack-LangChain%201.x%20%2B%20Core-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.1** · **Lesson 0 of 7 (Bridge)** · [← Prev: Phase 2 Capstone](../../Phase%202%20-%20RAG%20and%20Context%20Engineering/Phase%202%20Capstone%20-%20Enterprise%20Document%20Intelligence%20Platform.md) · [Phase 3 Index](../README.md) · [Next: 01 LangGraph Fundamentals →](01%20LangGraph%20Fundamentals.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Phase 1** and **Phase 2**, you talked directly to AI providers using raw SDKs (`AsyncOpenAI`, `AsyncAnthropic`, Jinja2 templates, and your own RAG pipeline). The moment you start **Phase 3** — or watch an external LangGraph course — a wall of brand-new LangChain objects suddenly hits you: `SystemMessage`, `HumanMessage`, `AIMessage`, `Document`, `init_chat_model`, `Runnable`, `ChatPromptTemplate`, `prompt | model | parser`, `trim_messages`, plus older course terms like `LLMChain`, `RetrievalQA`, `ConversationBufferMemory`, and *"single-action vs. multi-action agents."* Jumping straight into LangGraph graphs without knowing which pieces are the **modern foundation (`langchain-core`)** and which pieces are **retired legacy baggage (`langchain-classic`)** leaves beginners guessing and breaks continuity.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Chat `messages` roles (`Phase 0.3.3`), Pydantic structured outputs (`Phase 1.3`), and chunked RAG retrieval (`Phase 2`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Every single lesson in Phase 3 (`3.1.01` `StateGraph`, `3.1.02` ReAct & `create_agent`, `3.1.03` Memory, `3.3` Tools) — with zero unexplained imports.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Every LangGraph codebase runs on top of `langchain-core` message objects and the `Runnable` interface. Understanding this clean 4-layer map keeps you fluent when reading both modern 2026 repositories and older tutorials — and stops you from accidentally building new production systems on retired `langchain-classic` classes.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| `langchain-core` | The lightweight base library defining universal message schemas, prompts, parsers, tools, and the `Runnable` interface. |
| `langchain-classic` | The archived legacy package holding retired pre-1.0 abstractions (`LLMChain`, `RetrievalQA`, `ConversationBufferMemory`, `AgentExecutor`). |
| $\color{#0D47A1}\mathbf{Message\space Schema}$ | Typed Python objects representing each speaker turn (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`). |
| `Document` | A lightweight data container holding one retrieved text chunk (`page_content`) plus its source tags (`metadata`). |
| `Runnable` | The universal "plug" shared by LangChain models, prompts, and parsers — every one supports `.invoke()`, `.stream()`, `.batch()`, and async equivalents. |
| `init_chat_model` | One unified factory function that creates a chat model for OpenAI, Anthropic, Google, or Ollama from a single `"provider:model"` string. |
| `ChatPromptTemplate` | A reusable template with named slots (`{topic}`) and optional `MessagesPlaceholder` history blocks that emits a list of typed messages. |
| $\color{#4A148C}\mathbf{LCEL\space (Pipe\space Operator)}$ | *LangChain Expression Language* — snapping `Runnable` blocks together sequentially with `\|` (e.g., `prompt \| model \| parser`). |
| `trim_messages` | A helper that slices old turns to fit a token budget at call time **without** splitting paired tool calls and tool replies. |
| `SummarizationMiddleware` | A modern agent middleware hook that condenses older chat turns into a brief summary automatically once a token or message count limit is crossed. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: Standard Electrical Plugs vs. Wiring the Power Grid}}$

Picture building with modular electronics:
* **`langchain-core` is the Standard Wall Plug (`Runnable` + Schemas):** Every component — a prompt formatter, an LLM chat model, a text parser, or an entire agent — uses the exact same 3-prong plug. Because they all share that plug, you always turn them on the same way (`.invoke()`, `.stream()`, `.batch()`) and can snap simple straight-line gadgets together with a `|` connector (**LCEL**).
* **LangGraph is the Programmable Circuit Board (`StateGraph`):** A straight power cord (`prompt | model | parser`) cannot loop backward, branch dynamically, pause for human approval, or recover from a power outage mid-run. LangGraph mounts those same `langchain-core` plugs onto a real **circuit board with loops, switches, and memory chips**.
* **`langchain-classic` is the Box of 2023 Adapters in the Attic:** Older tutorials spent whole chapters on `LLMChain`, `ConversationBufferMemory`, and `AgentExecutor`. You recognize them when watching older videos — and leave them in the attic because LangGraph replaced them cleanly.

```mermaid
flowchart TB
    subgraph STACK["🧱 How the Modern 2026 Ecosystem Stacks Together"]
        direction TB
        LG["🔵 <b>LangGraph 1.2+ (Stateful Orchestration)</b><br/><code>StateGraph · Checkpointers · Command · Send · interrupt()</code>"]:::lgBlue
        LC["🟢 <b>LangChain 1.x (High-Level Agents and Middleware)</b><br/><code>create_agent · init_chat_model · SummarizationMiddleware</code>"]:::lcGreen
        CORE["🟣 <b>langchain-core (Universal Plugs and Schemas)</b><br/><code>Messages · Document · Runnable (invoke/stream/batch/|) · @tool</code>"]:::corePurple
        OLD["⚪ <b>langchain-classic (Legacy Pre-1.0 Attic — Do Not Build New)</b><br/><code>LLMChain · RetrievalQA · ConversationBufferMemory · AgentExecutor</code>"]:::oldGrey

        LG --> CORE
        LC --> CORE
        OLD -. "Replaced by LangGraph + Phase 2 + create_agent" .-> LG
    end

    classDef lgBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef lcGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef corePurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef oldGrey fill:#ECEFF1,stroke:#607D8B,stroke-width:1px,stroke-dasharray: 4 4,color:#455A64
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **LangChain `langchain-core` gives you the standard pieces (`Messages`, `ChatModels`, `Runnables`, `@tool`); LangGraph gives you the loops, state, and durable memory.** You do **not** have to throw away what you learned in Phases 1 and 2 — your Jinja2 prompts, Pydantic schemas, and Hybrid RAG pipelines plug directly inside LangGraph nodes!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (Used in Every LangGraph Lesson Ahead):** Message schemas (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`), `Document`, chat models (`init_chat_model` / `ChatOpenAI`), `.invoke()` / `.ainvoke()` / `.astream()`, `.bind_tools()`, `.with_structured_output()`, and safe context trimming (`trim_messages`, `SummarizationMiddleware`).
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Linear Pipelines & Reading Existing Code):** `ChatPromptTemplate`, `MessagesPlaceholder`, `StrOutputParser`, and short LCEL pipes (`prompt | model | parser`).
> * $\color{#757575}\blacktriangleright$ **Legacy / Retired (`langchain-classic` — Awareness Only):** `LLMChain`, `SequentialChain`, `RetrievalQA`, `ConversationBufferMemory`, and `AgentExecutor` ("single-action vs. multi-action"). Know their names for older courses; never put them into new builds.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Schemas: Messages and}}$ `Document` $\color{#BF360C}{\textsf{(What Everything Passes Around)}}$

Back in `Phase 0.3.3`, you sent raw dictionaries like `{"role": "user", "content": "Hi"}` to OpenAI. `langchain-core` wraps those turns into **typed Message classes** so every provider (OpenAI, Anthropic, Gemini, Ollama) accepts the exact same list!

```python
# pip install langchain-core langchain-openai
from langchain_core.documents import Document
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage, ToolMessage

# 1) Typed Chat Messages (all inherit from BaseMessage)
conversation = [
    SystemMessage(content="You are a concise finance analyst."),
    HumanMessage(content="What is order 4419's status?"),
    # When the model requests a tool, it emits an AIMessage carrying `tool_calls`:
    AIMessage(
        content="",
        tool_calls=[{"name": "check_order", "args": {"order_id": "4419"}, "id": "call_01"}],
    ),
    # ToolMessage MUST echo back the exact matching `tool_call_id`!
    ToolMessage(content="Order 4419: Delayed 4 days.", tool_call_id="call_01"),
]

# Accessing plain text from ANY message object: ALWAYS use .content (never str(msg)!)
print(conversation[1].type, "->", conversation[1].content)   # human -> What is order 4419's status?

# 2) RAG Document Schema (matches your Phase 2 chunk structure!)
rag_chunk = Document(
    page_content="Policy §4.2: Delays over 3 days qualify for a $40 credit.",
    metadata={"source": "sla_2026.pdf", "page": 4, "department": "support"},
)
print(rag_chunk.page_content, "| page:", rag_chunk.metadata["page"])
```

* **Notice the continuity link:** In `Module 3.1.01`, `add_messages` (and `MessagesState`) works directly on these exact `SystemMessage`, `HumanMessage`, `AIMessage`, and `ToolMessage` objects — and automatically converts `{"role": "user", "content": "..."}` dicts into them behind the scenes!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Language Models and the}}$ `Runnable` $\color{#BF360C}{\textsf{Contract}}$

Every LangChain chat model, prompt template, parser, and compiled LangGraph graph implements the **`Runnable`** contract. Once you learn **four method pairs**, you know how to run *any* component in the ecosystem:

| $\color{#4A148C}\textsf{\textbf{Method (Sync / Async)}}$ | $\color{#00695C}\textsf{\textbf{What It Does}}$ | $\color{#BF360C}\textsf{\textbf{When to Pick}}$ |
| :--- | :--- | :--- |
| `.invoke(x)` / `await .ainvoke(x)` | Run once on one input and wait for full output | Scripts, unit tests (`invoke`), or FastAPI async nodes (`ainvoke`) |
| `.stream(x)` / `async for .astream(x)` | Yield output chunks/tokens as they arrive | Interactive chat UIs (low Time-to-First-Token) |
| `.batch(xs)` / `await .abatch(xs)` | Run a list of inputs concurrently (respecting `max_concurrency`) | Offline evaluation benchmarks and document enrichment |

#### Two Ways to Create a Chat Model (`ChatOpenAI` vs. `init_chat_model`)

* **`ChatOpenAI(...)` (Direct Provider Class — Used in Explicit Provider Configs):**
  * **What & why:** Direct constructor from `langchain-openai` (siblings: `ChatAnthropic`, `ChatOllama`).
  * **Syntax:** `llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)`
  * **✅ Use when:** You need provider-specific constructor flags (custom OpenAI-compatible `base_url`, reasoning flags).
  * **🚫 Avoid when $\rightarrow$ use `init_chat_model`:** You want to swap between OpenAI, Anthropic, and Ollama purely from a `.env` config string!
  * **⚠️ Gotcha:** Importing `ChatOpenAI` directly couples your file to `langchain_openai`.

* **`init_chat_model(...)` (Unified 2026 Factory — Modern Default):**
  * **What & why:** Reads `"provider:model"` (such as `"openai:gpt-4o-mini"`, `"anthropic:claude-sonnet-4-6"`, or `"ollama:llama3.2"`) and instantiates the matching chat model automatically.
  * **Syntax:**
    ```python
    import os
    from langchain.chat_models import init_chat_model
    from pydantic import BaseModel

    # Load model string cleanly from .env so rotating models never requires code edits!
    model_id = os.getenv("CHAT_MODEL", "openai:gpt-4o-mini")
    llm = init_chat_model(model_id, temperature=0)

    # 1) Plain call -> returns an AIMessage
    reply = llm.invoke("Define idempotency in 1 sentence.")
    print(reply.content)

    # 2) Structured output -> returns a validated Pydantic object (Phase 1.3 pattern!)
    class TicketTag(BaseModel):
        priority: str
        department: str

    structured_llm = llm.with_structured_output(TicketTag)
    tag: TicketTag = structured_llm.invoke("Production checkout API is down!")
    print(tag.priority, tag.department)
    ```
  * **✅ Use when:** New multi-provider projects and `create_agent(model=...)` workflows (`3.1.02`).
  * **🚫 Avoid when $\rightarrow$ use `ChatOpenAI` / `ChatOllama`:** Provider-specific client overrides that the unified wrapper does not expose cleanly.
  * **⚠️ Gotcha:** You still need the underlying provider package installed (`pip install "langchain[openai]"` or `langchain-anthropic`) and its API key set in `.env`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Prompts, Output Parsers, Chains and LCEL (}}$ `|` $\color{#BF360C}{\textsf{) vs. LangGraph}}$

Your course mentions **"Chains"** — e.g., `PromptTemplate -> Language Model -> OutputParser`. Here is what that actually looks like in Python, **and** when you should skip it inside LangGraph:

```diff
- ❌ RETIRED LANGCHAIN 0.x (Moved to `langchain-classic` — Do NOT write new code like this):
- from langchain.chains import LLMChain
- chain = LLMChain(llm=llm, prompt=prompt)
- output = chain.run(topic="RAG")   # Deprecated; zero streaming/type safety!

+ ✅ MODERN LCEL PIPE (For simple linear 1-step formatting -> model -> string/JSON):
+ from langchain_core.output_parsers import StrOutputParser
+ from langchain_core.prompts import ChatPromptTemplate
+
+ prompt = ChatPromptTemplate.from_messages([
+     ("system", "You explain AI concepts in one crisp sentence."),
+     ("human", "Explain {topic} to a software engineer."),
+ ])
+ chain = prompt | llm | StrOutputParser()   # Every component is a Runnable!
+ answer: str = chain.invoke({"topic": "vector search"})
```

#### Line-by-Line Walkthrough of the LCEL Pipe (`|`)
* **`ChatPromptTemplate.from_messages(...)`:** Builds a `Runnable` that accepts a dictionary (`{"topic": "vector search"}`) and outputs `[SystemMessage(...), HumanMessage(...)]`. When an older course shows `MessagesPlaceholder("history")`, that is simply a slot where you insert a list of prior chat messages!
* **`prompt | llm | StrOutputParser()`:** Python's `|` operator wires three `Runnable`s into a single pipeline (`RunnableSequence`). Calling `chain.invoke(...)` passes the messages from `prompt` into `llm`, then `StrOutputParser()` extracts `ai_message.content` into a plain Python `str`.

#### Crucial Decision Rule: LCEL Chains vs. Direct Python Inside LangGraph Nodes
* **Use a short LCEL pipe (`prompt | model | StrOutputParser()`)** for tiny **single-turn linear helpers** (translating one string, summarizing one chunk, formatting one prompt).
* **Use plain Python + `StateGraph` (`3.1.01`–`3.1.06`)** inside agents! Why? Real agents need **loops (`while`/cycles), conditional branching, parallel workers, persistent database memory, and human pauses**. Trying to cram branches and loops into giant nested `RunnableBranch` / `RunnableLambda` LCEL chains turns unreadable fast — inside a LangGraph node, writing clear Python `[SystemMessage(...), *state["messages"]]` + `await llm.ainvoke(...)` is cleaner, easier to debug, and much easier to test.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Indexes and Memory: Why Your Course Looks Different From Phases 2 and 3}}$

Your course lists **"Indexes"** and **"Memory"** as LangChain components. Watch why our curriculum intentionally replaced the old LangChain 0.x wrappers for both:

#### (a) Indexes (RAG) $\rightarrow$ Already Mastered Properly in Phase 2!
* Older LangChain tutorials teach `TextLoader` + `Chroma` + `RetrievalQA.from_chain_type(...)`.
* In real production systems, `RetrievalQA` hides your prompt, lacks hybrid BM25 + RRF, cannot run cross-encoder reranking or vision PDF checks cleanly, and was officially moved to `langchain-classic`. Everything you built in **Phase 2 (`PyMuPDF`/`Docling`, token chunking, `pgvector`/Pinecone/Qdrant, Hybrid RRF, Cross-Encoder Reranking, `Recall@5`)** is the production upgrade—and in `3.1.06` you simply wrap that Phase 2 retriever inside a `@tool` or LangGraph node!

#### (b) Memory $\rightarrow$ Context Trimming, Summarization and LangGraph Persistence
* Older courses teach `ConversationBufferMemory`, `ConversationBufferWindowMemory`, `ConversationSummaryMemory`, and `ConversationEntityMemory` — **all deprecated since LangChain `0.3.1` and moved into `langchain-classic` (maintenance ends Dec 2026)**.
* Modern LangChain `1.x` + LangGraph `1.2+` splits "Memory" into **two clean jobs**:
  1. **Saving history across turns/sessions** $\rightarrow$ LangGraph **Checkpointers** (`AsyncPostgresSaver`) and **Stores** (`Lesson 3.1.03`).
  2. **Preventing saved history from overflowing the LLM's context window** $\rightarrow$ **`trim_messages`** (slices safely at call time without breaking `ToolMessage` pairs!), **`RemoveMessage`** (deletes from state), or **`SummarizationMiddleware`** (auto-summarizes old turns):

```python
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware
from langchain_core.messages.utils import count_tokens_approximately, trim_messages

# Pattern 1: Call-time safe trimming inside a custom StateGraph node (keeps saved checkpoint intact!)
def safe_model_call(messages: list) -> list:
    return trim_messages(
        messages,
        strategy="last",
        token_counter=count_tokens_approximately,
        max_tokens=3000,
        start_on="human",            # NEVER start on an orphan ToolMessage!
        end_on=("human", "tool"),
        include_system=True,         # Keep SystemMessage pinned at index 0
    )

# Pattern 2: Automatic conversation summarization inside create_agent (replaces ConversationSummaryMemory!)
# agent = create_agent(
#     model="openai:gpt-4o-mini",
#     tools=[...],
#     middleware=[
#         SummarizationMiddleware(
#             model="openai:gpt-4o-mini",
#             trigger=("tokens", 4000),  # Summarize once history exceeds 4K tokens
#             keep=("messages", 12),     # Keep latest 12 messages verbatim
#         )
#     ],
#     checkpointer=checkpointer,
# )
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5. Legacy Course Rosetta Stone (1-to-1 Translation Table)}}$

Keep this bookmark open whenever your external course uses 2023–2024 LangChain terms:

| $\color{#880E4F}\textsf{\textbf{What the Older Course Says}}$ | $\color{#BF360C}\textsf{\textbf{Status in 2026}}$ | $\color{#1B5E20}\textsf{\textbf{Modern Equivalent in Our Notes}}$ | $\color{#0D47A1}\textsf{\textbf{Exact Lesson}}$ |
| :--- | :---: | :--- | :---: |
| `LLMChain` / `SequentialChain` | `⚪ Retired` (`classic`) | `prompt \| model` (1 step) or `StateGraph` (multi-step) | `00` & `3.1.01` |
| `RetrievalQA` / `VectorstoreIndexCreator` | `⚪ Retired` (`classic`) | Phase 2 Hybrid RAG wrapped in `@tool` / node | `Phase 2` & `3.1.06` |
| `ConversationBufferMemory` | `⚪ Retired` (`classic`) | `AsyncPostgresSaver` + `thread_id` | `3.1.03` |
| `ConversationBufferWindowMemory` | `⚪ Retired` (`classic`) | `trim_messages(..., strategy="last")` / `RemoveMessage` | `00` & `3.1.03` |
| `ConversationSummaryMemory` | `⚪ Retired` (`classic`) | `SummarizationMiddleware` | `00` |
| `ConversationEntityMemory` | `⚪ Retired` (`classic`) | LangGraph `Store` (`PostgresStore` + namespace) | `3.1.03` |
| `AgentExecutor` ("single- vs. multi-action") | `⚪ Retired` (`classic`) | `create_agent` / `StateGraph` (`ToolNode` + `parallel_tool_calls`) | `3.1.02` & `3.3.01` |
| `create_react_agent` (LangGraph `0.x`) | `🟡 Deprecated` | `from langchain.agents import create_agent` + middleware | `3.1.02` |

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why LangChain Split Into Core vs. Classic vs. LangGraph}}$
> Early LangChain (`0.1`–`0.2`) stuffed prompts, vector stores, chains, agents, and memory loops into one tangled package. When engineers tried running those chains in production, loops were hidden inside `AgentExecutor`, memory couldn't persist across server restarts, and graphs couldn't branch or pause for humans. In **LangChain `1.x`**, the team extracted clean, stable primitives into **`langchain-core`**, quarantined legacy `0.x` abstractions into **`langchain-classic`** (scheduled for removal in `v2.0`), and standardized **every stateful agent and multi-step workflow on LangGraph**.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

You now have the exact mental bridge between **raw LLM APIs (Phase 1 / Phase 2)** and **LangGraph orchestration (`3.1.01` onward)**:
* Every node you write in `3.1.01` reads/writes **`SystemMessage`, `HumanMessage`, `AIMessage`, and `ToolMessage`** objects.
* Every model you call uses **`init_chat_model` or `ChatOpenAI`** exposing `.invoke()` / `.ainvoke()`, `.bind_tools()`, and `.with_structured_output()`.
* And whenever an external tutorial drops words like `LLMChain`, `RetrievalQA`, or `ConversationBufferMemory`, you immediately know *both* what it means and the clean modern replacement you will build in Lessons `01`–`06`.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Directly Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Building Multi-Step Workflows (`StateGraph`, Reducers, Conditional Edges):** Starts immediately next in **Lesson 01 (`01 LangGraph Fundamentals.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Cyclical Agent Loops, `create_agent`, Middleware and Tool Execution (`ToolNode`):** Taught hands-on in **Lesson 02 (`02 Cyclical Agent Patterns.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Durable Multi-Turn Checkpointers (`AsyncPostgresSaver`) and Cross-Session Entity `Store`:** Taught in **Lesson 03 (`03 Memory and Persistence.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Deep Dive Into `@tool`, `StructuredTool`, `BaseTool` and `ToolRuntime`:** Covered in **Module 3.3 (`02 LangChain Tool Patterns.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Observability (`LangSmith`) and Automated Evals (`Ragas` / `DeepEval`):** Covered in **Phase 4**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Option A vs Option B}}$ | $\color{#BF360C}\textsf{\textbf{Architect Rule of Thumb}}$ |
| :--- | :---: | :--- | :--- |
| **Model Setup** | `🟢 Core` | `init_chat_model("openai:...")` vs `ChatOpenAI(...)` | Multi-provider `.env` swapping $\rightarrow$ `init_chat_model` · Custom vendor flags $\rightarrow$ `ChatOpenAI`. |
| **Workflow Engine** | `🟢 Core` | LCEL `prompt \| model` vs LangGraph `StateGraph` | Simple 1-step formatting/parsing $\rightarrow$ LCEL pipe · Branches, tools, loops, or memory $\rightarrow$ `StateGraph`. |
| **Prompt Style** | `🟡 Occasional` | `ChatPromptTemplate` vs `[SystemMessage(...), *msgs]` | Standalone LCEL chain $\rightarrow$ `ChatPromptTemplate` · Inside LangGraph node $\rightarrow$ clean Python message list. |
| **Bounding History** | `🟢 Core` | `trim_messages` vs `RemoveMessage` vs `SummarizationMiddleware` | Keep DB intact, trim prompt $\rightarrow$ `trim_messages` · Delete from DB $\rightarrow$ `RemoveMessage` · Preserve old context $\rightarrow$ `SummarizationMiddleware`. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ImportError: cannot import name 'LLMChain'` / `'ConversationBufferMemory'` | Installed `langchain>=1.0` while copying pre-1.0 course imports. | Replace with `prompt \| llm` / LangGraph `PostgresSaver` (or install `langchain-classic` strictly for temporary migration). |
| `400 BadRequest: 'tool' messages must follow 'tool_calls'` | Sliced `messages[-6:]` directly, cutting an `AIMessage(tool_calls)` away from its `ToolMessage`. | Always use `trim_messages(..., start_on="human", end_on=("human", "tool"))`! |
| `ImportError: cannot import name 'trim_messages' from 'langchain_core.messages'` | Outdated/split import expectations on strict installs. | Import `from langchain_core.messages.utils import trim_messages, count_tokens_approximately`. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Output)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: Using `str(ai_message)` Instead of `ai_message.content`}}$
> Writing `str(llm.invoke("Hi"))` throws **zero error** — yet returns `"content='Hello!' additional_kwargs={...} response_metadata={'token_usage': ...}"` directly into your UI or database! **Rule:** Always read `.content` (or append `StrOutputParser()` at the end of an LCEL chain).

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 2: Calling `trim_messages` and Expecting Checkpoints to Shrink}}$
> `trim_messages(state["messages"], ...)` returns a **shortened temporary copy** for the next LLM call — it does **not** shrink the persisted list saved inside your checkpointer! Even worse, if you forget `start_on="human"`, trimming cuts mid-tool-pair and crashes later. Use `SummarizationMiddleware` or `RemoveMessage` when you want persisted history condensed.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 3: Blocking `async def` Routes With Sync `.invoke()`}}$
> Calling `chain.invoke(...)` or `llm.invoke(...)` inside an `async def` FastAPI endpoint or async LangGraph node runs cleanly in single-user dev tests, yet silently stalls the event loop for all concurrent users under load! Always use **`await .ainvoke(...)`** / **`async for ... in .astream(...)`** in async backends.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from langchain.chat_models import init_chat_model
from langchain_core.documents import Document
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage, ToolMessage
from langchain_core.messages.utils import count_tokens_approximately, trim_messages
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

# 1. Unified Model + Structured Output + Tools
llm = init_chat_model("openai:gpt-4o-mini", temperature=0)
# llm.with_structured_output(MySchema)  |  llm.bind_tools([my_tool])

# 2. Short 1-Step LCEL Chain (For linear formatting -> LLM -> text)
chain = ChatPromptTemplate.from_messages([("system", "Brief."), ("human", "{q}")]) | llm | StrOutputParser()
# text = await chain.ainvoke({"q": "What is a Runnable?"})

# 3. Safe Context Trimming (Never breaks ToolMessage pairs!)
safe_msgs = trim_messages(
    [SystemMessage("Rules"), HumanMessage("Hi"), AIMessage("Hello")],
    strategy="last", token_counter=count_tokens_approximately,
    max_tokens=3000, start_on="human", end_on=("human", "tool"), include_system=True,
)
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Layer Split:** `langchain-core` = Schemas & `Runnable` plug · `langchain 1.x` = `create_agent` & middleware · `LangGraph` = stateful graphs & durable memory · `langchain-classic` = retired `0.x` attic.
* $\color{#2E7D32}\bullet$ **Read Text Properly:** Always extract `.content` (or `StrOutputParser()`); use `await .ainvoke()` inside async endpoints.
* $\color{#2E7D32}\bullet$ **LCEL vs. LangGraph:** Use `|` for 1-step linear pipes; use `StateGraph` (`3.1.01`) the moment you need loops, branches, or persistence.
* $\color{#2E7D32}\bullet$ **Course Translation:** Ignore legacy `LLMChain`, `RetrievalQA`, `ConversationBufferMemory`, and `AgentExecutor` — you will build their superior modern replacements right ahead!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Course Translator & Modern Architecture)}}$
While watching an older LangGraph course, the instructor writes:
*"First build an `LLMChain` with `ConversationBufferMemory`, then add a `RetrievalQA` chain and a multi-action `AgentExecutor`."*
Translate each of those **four retired `langchain-classic` concepts** into the exact **modern 2026 replacement** in our curriculum!

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Silent Context-Trimming Crash)}}$
To stop a long chat history from overflowing tokens, a developer writes `trimmed = state["messages"][-6:]` right before calling `llm.invoke(trimmed)`. It works fine during normal Q&A, then suddenly crashes with **`400 BadRequest`** whenever the agent uses tools! **Why did naive `[-6:]` crash, and what helper + parameters prevent it?**

<details>
<summary><b>🔍 Click to Reveal the Answers and Explanations</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Legacy Course to Modern 2026 Rosetta Stone:}}$
1. **`LLMChain` $\rightarrow$** `prompt | llm | parser` (LCEL for simple 1-step tasks) or a **LangGraph `StateGraph`** (`3.1.01`) for multi-step workflows.
2. **`ConversationBufferMemory` $\rightarrow$** LangGraph **Checkpointers** (`AsyncPostgresSaver` + `thread_id`, `3.1.03`) paired with **`trim_messages`** or **`SummarizationMiddleware`** to cap window size.
3. **`RetrievalQA` $\rightarrow$** Your **Phase 2 Hybrid RAG + Reranking pipeline** wrapped cleanly inside a `@tool` or LangGraph node (`3.1.06`).
4. **Multi-action `AgentExecutor` $\rightarrow$** **`create_agent`** (or `StateGraph` + `ToolNode` + `parallel_tool_calls=True`) in `3.1.02` & `3.3.01`.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Fixing Naive List Slicing Around Tool Calls:}}$
* **Why `[-6:]` crashed:** Slicing by raw index can cut right between an `AIMessage(tool_calls=[...])` and its matching `ToolMessage(tool_call_id=...)`! LLM APIs strictly reject an orphan `ToolMessage` whose preceding `AIMessage(tool_calls)` was sliced off.
* **The Fix:** Use **`trim_messages(..., strategy="last", token_counter=count_tokens_approximately, max_tokens=..., start_on="human", end_on=("human", "tool"), include_system=True)`** (or **`SummarizationMiddleware`** in `create_agent`) so message boundaries always stay valid!

</details>

---

⏭️ **Bridge Complete — Ready for LangGraph!** Now that `SystemMessage`, `HumanMessage`, `AIMessage`, `Runnable.invoke()`, and `with_structured_output()` are crystal clear, continue to [01 — LangGraph Fundamentals →](01%20LangGraph%20Fundamentals.md).
