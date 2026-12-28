# $\Huge\color{#0D47A1}{\textsf{00 — LangChain Core Foundations for LangGraph}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-BRIDGE%20FOUNDATION-00897B?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Stack-LangChain%201.x%20%2B%20Core-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.1** · **Lesson 0 of 7 (Bridge)** · [← Prev: Phase 2 Capstone](../../Phase%202%20-%20RAG%20and%20Context%20Engineering/Phase%202%20Capstone%20-%20Enterprise%20Document%20Intelligence%20Platform.md) · [Phase 3 Index](../README.md) · [Next: 01 LangGraph Fundamentals →](01%20LangGraph%20Fundamentals.md)

> [!TIP]
> ### $\color{#1B5E20}{\textsf{Minimum Prerequisites (If You Only Know Plain Python)}}$
> Skip repeating fundamentals here — read these existing short lessons first (~2–3 hours total) if you have not covered Phases 0–1 yet:
> * $\color{#0288D1}\blacktriangleright$ **AI Mental Models (`Phase 0.0`):** [0.0.7 Core Vocabulary and Inference](../../Phase%200%20-%20Foundations/Phase%200.0%20-%20Conceptual%20Foundations/0.0.7%20Core%20Vocabulary%20and%20How%20Inference%20Works.md) · [0.0.10 Encoder vs Decoder](../../Phase%200%20-%20Foundations/Phase%200.0%20-%20Conceptual%20Foundations/0.0.10%20Encoder%20vs%20Decoder%20-%20The%20Split%20That%20Powers%20RAG.md) · [0.0.11 Model Lifecycle](../../Phase%200%20-%20Foundations/Phase%200.0%20-%20Conceptual%20Foundations/0.0.11%20The%20Model%20Lifecycle%20and%20Adaptation%20Ladder.md) · [0.0.12 Model Selection](../../Phase%200%20-%20Foundations/Phase%200.0%20-%20Conceptual%20Foundations/0.0.12%20The%20AI%20Landscape%20-%20Unified%20Model%20Selection%20Guide.md)
> * $\color{#0288D1}\blacktriangleright$ **Python Prerequisites (`Phase 0.1`):** [22 Type Hints and Pydantic](../../Phase%200%20-%20Foundations/Phase%200.1%20-%20Python/22%20Type%20Hints%20and%20Pydantic.md) (`BaseModel`, `Field`, `Literal`, `TypedDict`, `Annotated`) · [23 Concurrency](../../Phase%200%20-%20Foundations/Phase%200.1%20-%20Python/23%20Concurrency.md) (`async def`, `await`)
> * $\color{#0288D1}\blacktriangleright$ **Core AI Constructs (`Phase 0.3`):** [0.3.1 Tokenomics](../../Phase%200%20-%20Foundations/Phase%200.3%20-%20Core%20AI%20Constructs/0.3.1%20Tokenomics.md) · [0.3.2 Embedding Vectors](../../Phase%200%20-%20Foundations/Phase%200.3%20-%20Core%20AI%20Constructs/0.3.2%20Embedding%20Vectors.md) · [0.3.3 LLM API Fundamentals](../../Phase%200%20-%20Foundations/Phase%200.3%20-%20Core%20AI%20Constructs/0.3.3%20LLM%20API%20Fundamentals.md)
> * $\color{#757575}\blacktriangleright$ **Optional Deep Context (`Phase 1`):** [1.2.01 OpenAI SDK](../../Phase%201%20-%20AI%20API%20Mechanics/Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/01%20OpenAI%20SDK%20-%20Chat%20Completions%20and%20Responses.md) · [1.3.01 Structured Outputs](../../Phase%201%20-%20AI%20API%20Mechanics/Module%201.3%20-%20Programmatic%20Prompting/01%20Structured%20Outputs%20with%20Pydantic%20and%20Instructor.md)
> * $\color{#2E7D32}\bullet$ **No Paid API Key Needed in Module 3.1:** Every LangGraph lesson ahead starts with pure Python or a `$0.00` offline mock mode (`FakeListChatModel` / `GenericFakeChatModel`) before optional live `.env` cloud calls.

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Phase 1** and **Phase 2**, you called AI models directly using raw provider SDKs (`AsyncOpenAI`, `AsyncAnthropic`) and built your own Hybrid RAG pipeline. The moment you open **Phase 3 (`Lesson 01`)**, brand-new imports appear right on line 1: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, `ChatOpenAI`, `init_chat_model`, `.invoke()`, and `.with_structured_output()`. Jumping straight into LangGraph graphs without a quick plain-English tour of those **four shared building blocks** makes the code feel mysterious — and older courses still mix in retired 2023 names like `LLMChain` and `ConversationBufferMemory`. This quick bridge lesson gives you **only the clean modern pieces** you actually need for Phase 3.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Chat message roles (`Phase 0.3.3`), Pydantic models (`Phase 1.3`), and chunked RAG retrieval (`Phase 2`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Smooth, zero-confusion entry into **Lesson `01` (`StateGraph`)**, **Lesson `02` (`create_agent` & ReAct)**, **Lesson `03` (`Memory & Persistence`)**, and **Module `3.3` (`Tools`)**.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Every LangGraph workflow passes `langchain-core` messages and calls `Runnable` models underneath. Learning these four pieces cleanly keeps you fluent across modern 2026 agent codebases while knowing which outdated 2023 tutorials to ignore completely.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| `langchain-core` | The shared base package holding standard message classes, `Document`, prompts, `@tool`, and the `Runnable` plug. |
| `langchain-classic` | The archived compatibility package holding retired pre-1.0 code (`LLMChain`, `ConversationBufferMemory`, `RetrievalQA`, `initialize_agent`). |
| $\color{#0D47A1}\mathbf{Message\space Schema}$ | Typed Python objects for each turn (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`). |
| `Document` | A simple box holding one text passage (`page_content`) plus its source tags (`metadata`). |
| `Runnable` | The universal interface shared by models, prompts, parsers, and graphs — every one supports `.invoke()`, `.stream()`, `.batch()`, and async versions. |
| `init_chat_model` | One unified factory creating chat models for OpenAI, Anthropic, Google, or Ollama from a single `"provider:model"` string. |
| `ChatPromptTemplate` | A small prompt helper with `{variable}` slots that outputs typed chat messages. |
| $\color{#4A148C}\mathbf{LCEL\space (Pipe\space Operator)}$ | Snapping simple `Runnable` steps in a straight line using `\|` (for example, `prompt \| llm \| StrOutputParser()`). |
| `trim_messages` | Helper that cuts old turns to fit token limits **without** splitting tool requests from their tool replies. |
| `SummarizationMiddleware` | A modern `create_agent` hook that summarizes older turns automatically once history crosses a token limit. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: Standard Plugs vs. A Programmable Circuit Board}}$

Picture building electronics on your desk:
* **`langchain-core` is the Standard 3-Prong Plug (`Runnable` + Messages):** Every model, prompt, and parser uses the exact same plug. You always switch them on the same way (`.invoke()`, `.stream()`, `.batch()`), and for simple one-way tasks you can snap two or three together in a straight line using `|`.
* **LangGraph is the Programmable Circuit Board (`StateGraph`):** A straight extension cord (`prompt | model | parser`) cannot loop backward when an API returns partial info, cannot branch conditionally, cannot pause for a human manager, and cannot resume after a server crash. LangGraph mounts those same `langchain-core` plugs onto a stateful board with **loops, branches, and database memory**.

```mermaid
flowchart TB
    subgraph STACK["🧱 Modern 2026 Stack (Only 3 Active Layers)"]
        direction TB
        LG["🔵 <b>LangGraph 1.2+ (Stateful Orchestration)</b><br/><code>StateGraph · Checkpointers · Command · Send · interrupt()</code>"]:::lgBlue
        LC["🟢 <b>LangChain 1.x (Agents and Model Helpers)</b><br/><code>create_agent · init_chat_model · Middleware</code>"]:::lcGreen
        CORE["🟣 <b>langchain-core (Shared Plugs and Messages)</b><br/><code>System/Human/AI/ToolMessage · Document · Runnable · @tool</code>"]:::corePurple

        LG --> CORE
        LC --> CORE
    end

    classDef lgBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef lcGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef corePurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **`langchain-core` gives you the standard messages and model plug; LangGraph gives you the stateful workflows around them.** Everything you already mastered in Phase 1 (`.env` config, Pydantic) and Phase 2 (Hybrid RAG) plugs directly into Phase 3!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: The 4 Things You Actually Need}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (Used in Every Phase 3 Lesson):**
>   1. Typed Messages (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`) + `Document`.
>   2. Chat Models (`init_chat_model` / `ChatOpenAI`) + `.invoke()`, `.ainvoke()`, `.astream()`, `.bind_tools()`, `.with_structured_output()`.
>   3. Safe Context Trimming (`trim_messages` / `SummarizationMiddleware`).
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Simple 1-Step Helpers):** `ChatPromptTemplate`, `StrOutputParser`, and short `|` pipes (`prompt | llm | parser`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Schemas: Messages and}}$ `Document`

In `Phase 0.3.3`, you passed raw dictionaries (`{"role": "user", "content": "..."}`) to provider SDKs. `langchain-core` wraps turns in **typed Python objects** so OpenAI, Anthropic, Google, and local Ollama models all speak the exact same shape:

```python
# pip install langchain-core
from langchain_core.documents import Document
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage, ToolMessage

# 1) Typed Chat Messages (used directly inside LangGraph's MessagesState!)
conversation = [
    SystemMessage(content="You are a concise enterprise analyst."),
    HumanMessage(content="Check order 4419 status."),
    # When the model asks to run a tool, it emits an AIMessage carrying `tool_calls`:
    AIMessage(
        content="",
        tool_calls=[{"name": "check_order", "args": {"order_id": "4419"}, "id": "call_01"}],
    ),
    # A ToolMessage MUST copy back the exact matching `tool_call_id`!
    ToolMessage(content="Order 4419: Delayed 4 days.", tool_call_id="call_01"),
]

# Always read `.content` for the text (NEVER call `str(ai_message)`!)
print(conversation[1].type, "->", conversation[1].content)

# 2) RAG Document Schema (matches your Phase 2 extracted chunks!)
rag_chunk = Document(
    page_content="Policy §4.2: Delays over 3 business days qualify for a $40 credit.",
    metadata={"source": "sla_2026.pdf", "page": 4, "department": "support"},
)
print(rag_chunk.page_content, "| page:", rag_chunk.metadata["page"])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Chat Models and the}}$ `Runnable` $\color{#BF360C}{\textsf{Interface}}$

Every LangChain chat model (and every compiled LangGraph graph!) implements the **`Runnable`** interface. Learn these **three sync/async method pairs** once and you can run almost anything in Phase 3:

| $\color{#4A148C}\textsf{\textbf{Method (Sync / Async)}}$ | $\color{#00695C}\textsf{\textbf{What It Does}}$ | $\color{#BF360C}\textsf{\textbf{When to Pick}}$ |
| :--- | :--- | :--- |
| `.invoke(x)` / `await .ainvoke(x)` | Run once on one input and wait for full output | Scripts & tests (`invoke`), or FastAPI & async nodes (`ainvoke`) |
| `.stream(x)` / `async for .astream(x)` | Yield output tokens/chunks live as they arrive | Interactive chat UIs (fast Time-to-First-Token) |
| `.batch(xs)` / `await .abatch(xs)` | Run a list of inputs concurrently (`max_concurrency`) | Offline evaluation runs and batch enrichment |

#### Loading a Model Cleanly From `.env` (`init_chat_model` vs. `ChatOpenAI`)

```python
# pip install "langchain[openai]" pydantic python-dotenv
import os
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model
from pydantic import BaseModel

load_dotenv()  # Always load keys and model IDs from .env — NEVER hardcode secrets!

# 🟢 CORE (2026 Default): Swap OpenAI / Anthropic / Ollama purely by editing CHAT_MODEL in .env!
MODEL_ID = os.getenv("CHAT_MODEL", "openai:gpt-6-luna")
llm = init_chat_model(MODEL_ID, temperature=0)

# 1) Plain call -> returns an AIMessage
reply = llm.invoke("Define idempotency in one plain sentence.")
print(reply.content)

# 2) Validated Pydantic output (Phase 1.3 pattern — used heavily in Lesson 04 routing!)
class TicketTag(BaseModel):
    priority: str
    department: str

structured_llm = llm.with_structured_output(TicketTag)
tag: TicketTag = structured_llm.invoke("Production checkout API is returning HTTP 500!")
print(tag.priority, "|", tag.department)
```

* **`init_chat_model("provider:model")` (`🟢 Core Default`):** Cleanest way to stay model-agnostic via `.env` (`"openai:..."`, `"anthropic:..."`, `"ollama:..."`).
* **`ChatOpenAI(model=...)` (`🟡 Occasional`):** Direct provider class (`from langchain_openai import ChatOpenAI`) when passing OpenAI-specific options.
* **Offline `$0.00` Testing (`FakeListChatModel` / `GenericFakeChatModel`):** Built into `langchain_core.language_models.fake_chat_models` — used throughout Module 3.1's Stage A mock examples so you can run every graph with zero API key or cost!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Prompts, Short Pipes (}}$ `|` $\color{#BF360C}{\textsf{) vs. LangGraph}}$

If you just need a simple **1-step** helper (format a prompt $\rightarrow$ call LLM $\rightarrow$ extract plain text string), you can snap three `Runnable` objects together with Python's `|` pipe (**LCEL**):

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

# Tiny 1-step linear pipe (replaces retired 2023 LLMChain!)
prompt = ChatPromptTemplate.from_messages([
    ("system", "Explain AI concepts in one crisp sentence."),
    ("human", "Explain {topic} to a beginner."),
])
chain = prompt | llm | StrOutputParser()
answer: str = chain.invoke({"topic": "vector search"})
```

*(Note: When a template needs a slot to insert prior chat messages, you may see `MessagesPlaceholder("history")` inside `from_messages([...])`.)*

#### Clean Rule: When to Stop Using `|` Pipes and Use LangGraph Instead
* **Use `prompt | llm | StrOutputParser()`** only for tiny **1-step straight-line** formatting/summarizing helpers.
* **Use LangGraph `StateGraph` (`Lesson 01`)** the moment your workflow needs **branches, loops, tool calling, persistent memory, or human approvals**. Inside LangGraph nodes, plain Python `[SystemMessage(...), *state["messages"]]` + `await llm.ainvoke(...)` is cleaner and far easier to debug than giant nested `|` pipes!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Keeping Chats Short Safely:}}$ `trim_messages` $\color{#BF360C}{\textsf{and}}$ `SummarizationMiddleware`

In real conversations, message history eventually exceeds the model's context window. Never slice a list blindly with `messages[-6:]` — slice safely with `trim_messages` (for custom nodes) or `SummarizationMiddleware` (for `create_agent` in `Lesson 02`):

```python
from langchain_core.messages.utils import count_tokens_approximately, trim_messages

# Call-time safe trimming inside a custom node (preserves SystemMessage and ToolMessage pairs!)
def trim_for_model(messages: list) -> list:
    return trim_messages(
        messages,
        strategy="last",
        token_counter=count_tokens_approximately,
        max_tokens=3000,
        start_on="human",            # CRITICAL: never slice mid-way leaving an orphan ToolMessage!
        end_on=("human", "tool"),
        include_system=True,         # Keep SystemMessage pinned at index 0
    )

# Or inside create_agent (Lesson 02), SummarizationMiddleware condenses old turns automatically:
# SummarizationMiddleware(model=MODEL_ID, trigger=("tokens", 4000), keep=("messages", 12))
```

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Skip These Dead 2023 Terms If You See Them in Older Courses}}$
> Many older blog posts and recorded 2023 courses teach retired `langchain-classic` classes. **Do NOT study or write new code with them** — here is what replaced each one cleanly in our curriculum:
> * $\color{#B71C1C}\bullet$ **`LLMChain` / `SimpleSequentialChain` / `load_summarize_chain`** $\rightarrow$ Replaced by `prompt | llm | StrOutputParser()` (1-step) or **LangGraph `StateGraph`** (`Lessons 01 & 04`).
> * $\color{#B71C1C}\bullet$ **`RetrievalQA` / `PyPDFLoader` / `Chroma`** $\rightarrow$ Replaced by your much stronger **Phase 2 Hybrid RAG** pipeline (`PyMuPDF`/`Docling`, `pgvector`, RRF, Rerank).
> * $\color{#B71C1C}\bullet$ **`ConversationBufferMemory` / `ChatMessageHistory`** $\rightarrow$ Replaced by LangGraph **Checkpointers** (`AsyncPostgresSaver` in `Lesson 03`) + `trim_messages` / `SummarizationMiddleware`.
> * $\color{#B71C1C}\bullet$ **`initialize_agent("zero-shot-react-description")` / `AgentExecutor`** $\rightarrow$ Deleted in LangChain `1.0`! Replaced by **`create_agent`** & **`StateGraph` (`Lesson 02`)**.

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Everything Uses One}}$ `Runnable` $\color{#0D47A1}{\textsf{Interface}}$
> Because `ChatPromptTemplate`, `init_chat_model`, `StrOutputParser`, and even compiled LangGraph `StateGraph` apps all share the `Runnable` protocol, LangGraph streaming, batching, retries, and Phase 4 observability (`LangSmith`) plug straight into every step automatically with zero custom glue!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

You now recognize every building block that Lessons `01`–`06` immediately use:
* `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`, and `Document`
* `init_chat_model` / `ChatOpenAI` with `.invoke()`, `.ainvoke()`, `.bind_tools()`, and `.with_structured_output()`
* Short `|` pipes for tiny helpers vs. LangGraph for real stateful agents
* `trim_messages` / `SummarizationMiddleware` for safe context window budgets

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Directly Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Building Your First Stateful Workflow (`StateGraph`, Reducers, Conditional Edges):** Starts immediately next in **Lesson `01` (`01 LangGraph Fundamentals.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **ReAct Agent Loops, `create_agent`, Middleware and `ToolNode`:** Taught hands-on in **Lesson `02` (`02 Cyclical Agent Patterns.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Durable Checkpointers (`AsyncPostgresSaver`) and Cross-Session `Store`:** Taught in **Lesson `03` (`03 Memory and Persistence.md`)**.
> * $\color{#0288D1}\blacktriangleright$ **Deep Tool Creation (`@tool`, `StructuredTool`, `BaseTool`, `ToolRuntime`):** Covered in **Module `3.3` (`02 LangChain Tool Patterns.md`)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Option A vs Option B}}$ | $\color{#BF360C}\textsf{\textbf{Architect Rule of Thumb}}$ |
| :--- | :---: | :--- | :--- |
| **Model Creation** | `🟢 Core` | `init_chat_model` vs `ChatOpenAI` | `.env`-driven multi-provider swapping $\rightarrow$ `init_chat_model` · Provider-specific options $\rightarrow$ `ChatOpenAI`. |
| **Workflow Engine** | `🟢 Core` | LCEL `\|` pipe vs LangGraph `StateGraph` | Tiny 1-step linear prompt $\rightarrow$ LCEL `\|` · Branches, tools, loops, memory, HITL $\rightarrow$ `StateGraph` (`Lesson 01`). |
| **Context Trimming** | `🟢 Core` | `trim_messages` vs `SummarizationMiddleware` | Keep DB intact, trim call-time prompt $\rightarrow$ `trim_messages` · Condense older turns automatically $\rightarrow$ `SummarizationMiddleware`. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ImportError: cannot import name 'LLMChain'` / `'initialize_agent'` | Copied retired 2023 `langchain 0.x` imports into `langchain >= 1.0`. | Use LCEL `\|` (1 step) or LangGraph `StateGraph` / `create_agent` (`Lessons 01–02`). |
| `400 BadRequest: 'tool' messages must follow 'tool_calls'` | Sliced `messages[-6:]` directly, splitting an `AIMessage(tool_calls)` from its `ToolMessage`. | Always trim via `trim_messages(..., start_on="human", end_on=("human", "tool"))`! |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Output)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1: Using}$ `str(ai_message)` $\color{#B71C1C}\textsf{Instead of}$ `ai_message.content`
> Passing `str(llm.invoke("Hi"))` into downstream strings or databases throws **zero error** — yet saves `"content='Hello!' additional_kwargs={...}"` instead of `"Hello!"`! Always extract `.content` (or end LCEL chains with `StrOutputParser()`).

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 2: Expecting}$ `trim_messages` $\color{#B71C1C}\textsf{to Shrink Saved Checkpoints}$
> `trim_messages(...)` returns a **temporary shortened copy** for one LLM call — it does **not** shrink the history stored inside Postgres! Use `SummarizationMiddleware` or `RemoveMessage` when saved state itself needs compacting.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Blocking}$ `async def` $\color{#D84315}\textsf{Endpoints With Sync}$ `.invoke()`
> Calling synchronous `llm.invoke(...)` inside an `async def` FastAPI route or async LangGraph node works in single-user tests, then silently stalls the entire server for concurrent users! Always use **`await .ainvoke(...)`** and **`async for ... in .astream(...)`** inside async backends.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import os
from langchain.chat_models import init_chat_model
from langchain_core.documents import Document
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage, ToolMessage
from langchain_core.messages.utils import count_tokens_approximately, trim_messages
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

# 1. Env-driven Chat Model + Structured Output + Tools
llm = init_chat_model(os.getenv("CHAT_MODEL", "openai:gpt-6-luna"), temperature=0)
# llm.with_structured_output(MySchema)  |  llm.bind_tools([my_tool])

# 2. Tiny 1-step Pipe (for linear formatting -> LLM -> plain string)
chain = ChatPromptTemplate.from_messages([("system", "Brief."), ("human", "{q}")]) | llm | StrOutputParser()
# text = await chain.ainvoke({"q": "What is a Runnable?"})

# 3. Safe Context Trimming (preserves SystemMessage and ToolMessage pairing!)
safe_msgs = trim_messages(
    [SystemMessage("Rules"), HumanMessage("Hi"), AIMessage("Hello")],
    strategy="last", token_counter=count_tokens_approximately,
    max_tokens=3000, start_on="human", end_on=("human", "tool"), include_system=True,
)
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Messages + `Document`:** Always read `.content`; keep `ToolMessage.tool_call_id` matched.
* $\color{#2E7D32}\bullet$ **One `Runnable` Plug:** `.invoke()` / `.ainvoke()` / `.astream()` / `.abatch()`, `init_chat_model` via `.env`.
* $\color{#2E7D32}\bullet$ **Pipes vs. Graphs:** Use `|` only for tiny 1-step helpers; use **LangGraph `StateGraph` (`Lesson 01`)** for agents and multi-step flows.
* $\color{#2E7D32}\bullet$ **Skip Retired 2023 Code:** Ignore `LLMChain`, `RetrievalQA`, `ConversationBufferMemory`, and `initialize_agent`.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Spotting the Silent Tool-Trim Crash)}}$
To keep prompt tokens under control, a teammate writes `recent = state["messages"][-6:]` before calling `await llm.ainvoke(recent)`. It passes normal Q&A tests, then crashes with **`400 BadRequest`** whenever tools run! **Why did `[-6:]` break, and what helper + parameters prevent it?**

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 2 (Modern vs. Retired)}}$
You open a 2023 tutorial that builds `LLMChain` + `ConversationBufferMemory` + `initialize_agent`. **Should you learn those classes deeply for 2026 interviews, or what modern modules in Phase 3 replace them?**

<details>
<summary><b>🔍 Click to Reveal the Answers and Explanations</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Fixing Naive Slicing Around Tool Calls:}}$
* **Why `[-6:]` crashed:** Raw list indexing can slice right between an `AIMessage(tool_calls=[...])` and its paired `ToolMessage(tool_call_id=...)`. LLM APIs strictly reject an orphan `ToolMessage` whose matching `AIMessage(tool_calls)` was dropped!
* **The Fix:** Use **`trim_messages(..., strategy="last", token_counter=count_tokens_approximately, max_tokens=..., start_on="human", end_on=("human", "tool"), include_system=True)`** (or **`SummarizationMiddleware`** inside `create_agent`).

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Skipping Dead 2023 Code:}}$
* **Skip them!** All three belong to retired `langchain-classic`.
* **Modern replacements right ahead:** `StateGraph` (`Lesson 01`) replaces `LLMChain`, **`create_agent` + `ToolNode`** (`Lesson 02`) replaces `initialize_agent`, and **`AsyncPostgresSaver` + `trim_messages` / `Store`** (`Lesson 03`) replaces `ConversationBufferMemory`!

</details>

---

⏭️ **Bridge Complete — Ready for LangGraph!** Now that `SystemMessage`, `HumanMessage`, `AIMessage`, `Runnable.invoke()`, and `with_structured_output()` are crystal clear, continue to [01 — LangGraph Fundamentals →](01%20LangGraph%20Fundamentals.md).
