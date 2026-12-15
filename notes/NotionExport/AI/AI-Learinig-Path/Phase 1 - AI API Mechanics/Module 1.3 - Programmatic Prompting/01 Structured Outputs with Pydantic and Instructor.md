# $\Huge\color{#0D47A1}{\textsf{01 — Structured Outputs With Pydantic and Instructor}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(70%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.3** · **Lesson 1 of 6** · [← Prev: 1.2 Milestone — Multi-Provider LLM Router](../Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/08%20Milestone%20-%20Multi-Provider%20LLM%20Router.md) · [Phase 1 Index](../README.md) · [Next: 02 Prompt Templates and Versioning →](02%20Prompt%20Templates%20and%20Versioning.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Across `Module 1.2`, every LLM call returned **free-form text** (`"Sure! The user is John, age 30."`). Free text is great for human chat, but **useless for downstream code** that needs a typed `float` price, an exact department `Enum`, or a list of invoice line items! Writing brittle regexes to scrape prose breaks the second the model adds a polite sentence. **Structured Outputs** force any LLM to return **validated Pydantic objects**—automatically retrying if a business rule fails!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `Phase 0.1` Lesson 22 (Pydantic `BaseModel` + `@field_validator`), `1.1.01` (`response_model`), and `1.2.06` (Tool Calling `tool_choice`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `03 Reasoning Patterns` (reasoning-first Pydantic fields!), `06 Milestone — Support Ticket Classifier`, and reliable JSON extraction pipelines in `Phases 2–4`.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **`instructor` / Structured Outputs appear in ~70% of AI job postings.** Combining FastAPI's input `BaseModel` with `instructor`'s output `BaseModel` gives you end-to-end typed AI services!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Structured\space Output}$ | Forcing an LLM to emit JSON conforming strictly to a Pydantic schema instead of free prose. |
| $\color{#0D47A1}\mathbf{Constrained\space Decoding}$ | Masking the model's next-token probabilities so it is physically unable to emit tokens that break your `json_schema`. |
| **`.parse()` / `response_format`** | OpenAI's built-in method that forces `json_schema` output and parses it directly into a Pydantic instance. |
| **`instructor`** | Multi-provider library returning validated Pydantic objects (`response_model=...`) with automatic **re-ask retries**! |
| $\color{#00695C}\mathbf{Re\text{-}Ask\space Retry}$ | When a Pydantic `@field_validator` fails (e.g., `age = -5`), `instructor` sends the error message back to the LLM to self-correct. |
| **`Field(description=...)`** | Per-field instructions injected into JSON Schema—the model reads them to fill fields accurately. |
| **`Literal` / `Enum`** | Locks a field to a fixed list of legal values so the model can never invent an off-list category. |
| **`Partial[Model]`** | Streams a Pydantic object progressively to a live UI as fields fill in one by one. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Fill-in-the-Blank Form vs. A Free Essay}}$

Asking a normal LLM for data gets you a **free essay**—readable by humans, miserable for code to parse. **Structured Outputs** hand the LLM a **strict fill-in-the-blank form** (your Pydantic class) with checkboxes (`Literal`/`Enum`) and a validator clerk (`instructor`) standing beside the desk: if the model writes `-5` in the `Age` box, the clerk hands the form back saying *"Age must be positive—fix it!"* before your application ever sees it!

```mermaid
flowchart LR
    P["📝 Prompt + Pydantic Schema"] --> LLM["🤖 LLM (Constrained JSON / Tool)"]
    LLM --> VAL{"🛡️ Pydantic Validation<br/>Types + @field_validator"}
    VAL -->|"Valid!"| OBJ["✅ Typed Python Object<br/>(User / Invoice / Ticket)"]
    VAL -->|"ValidationError & retries left"| RETRY["🔁 instructor Re-Asks LLM<br/>Feeds Exact Error Message Back!"] --> LLM

    style P fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style LLM fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style VAL fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style OBJ fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style RETRY fill:#FFF3E0,stroke:#E65100,color:#BF360C
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Stop **parsing prose** and start **declaring schemas**. Your Pydantic class is simultaneously the prompt's output instructions, the provider's JSON Schema constraint, and your runtime validator!

```diff
- ❌ BRITTLE OLD WAY (Regex scraping free prose):
- reply = "Sure! The user is John, who is thirty years old."
- # Breaks the moment the model writes "30" vs "thirty" or adds extra commentary!

+ ✅ MODERN STRUCTURED OUTPUT (Typed Pydantic object directly from the LLM!):
+ user = await client.chat.completions.create(response_model=User, messages=[...], max_retries=3)
+ print(user.name, user.age)   # "John", 30 (guaranteed int!)
```

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`instructor`** (`from_provider` or `patch`) with **`max_retries=3`**, OpenAI native **`.parse(response_format=Model)`**, nested Pydantic schemas (`Invoice`), **`Literal`/`Enum`**, **`Field(description=...)`**, **`str | None`** for uncertain fields, and **reasoning-first field order**!
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Native Anthropic & Streaming UIs):** Native **Anthropic tool-use-as-structured-output** (`tool_choice`), streaming **`Partial[Model]`**, and extracting **`list[Model]`**.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Avoid When Strict Schema Exists):** Legacy JSON mode (`response_format={"type": "json_object"}` — syntax only, no field guarantee!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.1 OpenAI Native Structured Outputs}}$ (`.parse()` / `json_schema`) (`🟢 Core`)

```python
from openai import AsyncOpenAI
from pydantic import BaseModel

client = AsyncOpenAI()

class User(BaseModel):
    name: str
    age: int

async def extract_user_native(text: str) -> User:
    # `.parse()` enforces OpenAI strict `json_schema` (constrained decoding!)
    completion = await client.chat.completions.parse(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": f"Extract user: {text}"}],
        response_format=User,
        temperature=0,
    )
    return completion.choices[0].message.parsed    # Guaranteed `User` instance!
```

*(Note: On OpenAI's newer Responses API from `1.2.01`, the exact equivalent is `client.responses.parse(model="gpt-4.1", input=..., text_format=User)` → `resp.output_parsed`!)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.2}}$ `instructor` $\large\color{#BF360C}{\textsf{— Multi-Provider + Validation Re-Ask Retries}}$ (`🟢 Core`)

`instructor` works across **15+ providers** (OpenAI, Anthropic, Azure, LiteLLM, Ollama) and **automatically re-asks the model** whenever a custom Pydantic `@field_validator` fails:

```python
# pip install instructor pydantic
import instructor
from openai import AsyncOpenAI
from pydantic import BaseModel, field_validator

# Modern multi-provider setup (works for "openai/...", "anthropic/...", "ollama/..."):
client = instructor.from_provider("openai/gpt-4o-mini", async_client=True)

# Classic patch pattern (also widely seen in JDs & existing codebases — wraps any SDK client!):
# patched_client = instructor.patch(AsyncOpenAI())

class ValidatedUser(BaseModel):
    name: str
    age: int

    @field_validator("age")
    @classmethod
    def must_be_positive(cls, v: int) -> int:
        if v <= 0:
            raise ValueError("age must be strictly positive")   # Triggers instructor re-ask!
        return v

async def extract_user(text: str) -> ValidatedUser:
    return await client.chat.completions.create(
        response_model=ValidatedUser,
        messages=[{"role": "user", "content": text}],
        max_retries=3,                            # Feeds ValidationError back up to 3 times!
        temperature=0,
    )
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.3 Anthropic Native Tool-Use-as-Structured-Output Pattern}}$ (`🟡 Occasional`)

Under the hood, how does `instructor` (or native Anthropic code) force valid JSON out of Claude? By defining your Pydantic schema as a **single tool** (`1.2.06`) and forcing Claude to call it via **`tool_choice={"type": "tool", "name": "..."}`**:

```python
from anthropic import AsyncAnthropic
from pydantic import BaseModel

claude = AsyncAnthropic()

class User(BaseModel):
    name: str
    age: int

async def extract_with_claude(text: str) -> User:
    resp = await claude.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=256,
        tools=[{
            "name": "record_user",
            "description": "Record extracted user information.",
            "input_schema": User.model_json_schema(),
        }],
        tool_choice={"type": "tool", "name": "record_user"},   # FORCES structured JSON output!
        messages=[{"role": "user", "content": text}],
    )
    tool_block = next(b for b in resp.content if b.type == "tool_use")
    return User(**tool_block.input)                            # Validated Pydantic object!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.4 Nested Schemas, Reasoning-First Ordering, Streaming Partials and Lists}}$ (`🟢 Core`)

Pydantic models nest cleanly for complex document extraction and built-in Chain-of-Thought (`03 Reasoning Patterns`):

```python
from typing import Literal
from instructor import Partial
from pydantic import BaseModel, Field

# 1. Complex Nested Extraction Pipeline (Invoice -> list[LineItem])
class LineItem(BaseModel):
    description: str
    amount: float = Field(ge=0)

class Invoice(BaseModel):
    vendor: str
    items: list[LineItem]
    total: float

# 2. Reasoning-First Classification Schema (ALWAYS put `reasoning` BEFORE `priority`!)
class SupportTicket(BaseModel):
    reasoning: str = Field(description="Brief 1-sentence justification BEFORE choosing priority")
    priority: Literal["low", "medium", "high"]
    order_id: str | None = Field(None, description="Order ID if present, otherwise null")

# 3. Streaming partial objects to a live UI (and extracting lists of records):
# async for partial in await client.chat.completions.create(response_model=Partial[Invoice], stream=True, ...): ...
# users = await client.chat.completions.create(response_model=list[User], messages=[...])
```

> [!WARNING]
> ### $\color{#D84315}{\textsf{TWO SILENT SCHEMA DESIGN TRAPS}}$
> 1. **Field-Order Trap:** LLMs generate JSON keys strictly **top-to-bottom**. Putting `priority` *above* `reasoning` forces the model to guess the label first and rationalize afterward! Always put **`reasoning` FIRST**!
> 2. **Hallucinated-Required Trap:** If `order_id: str` is required on a ticket with no order number, the model will **invent a fake `"ORD-12345"`**! Always allow **`str | None = None`** for optional real-world fields!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.5 Three Enforcement Modes Under the Hood (Mini-Reference)}}$

1. **Strict `json_schema` (Constrained Decoding)** — `🟢 Core`
   * **✅ Use when:** Supported (OpenAI `gpt-4o` / `gpt-4.1`)—physically guarantees schema match at token decode time.
   * **⚠️ Gotcha:** Strict mode requires `additionalProperties: False` on every object and **rejects arbitrary `dict[str, Any]`** fields—always define explicit Pydantic sub-models!
2. **Tool-Calling Extraction** — `🟢 Core`
   * **✅ Use when:** Anthropic Claude or models supporting tools without strict `json_schema`. (`instructor` selects this automatically!)
3. **Plain JSON Mode (`response_format={"type": "json_object"}`)** — `⚪ Reference Only`
   * **⚠️ Silent Trap:** Guarantees valid JSON *syntax* only—**does NOT guarantee your keys or types exist!** Always prefer strict `json_schema` or `instructor`.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **End-to-End Typed AI APIs:** FastAPI validates incoming JSON with a Pydantic `BaseModel` (`1.1.01`), `instructor` forces the LLM to output a validated Pydantic `BaseModel` (`1.3.01`), and FastAPI returns that exact object via `response_model`—zero fragile string parsing anywhere!
* $\color{#00897B}\bullet$ **Milestone Ready (`1.3.06`):** Your Support Ticket Classifier milestone uses `instructor` + `Enum` + `max_retries=3` to guarantee 1-of-5 department routing every time.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Templating, versioning, and hardening the prompts paired with these schemas** → next lesson (`02 Prompt Templates and Versioning`)
> * $\color{#0288D1}\bullet$ **Combining `reasoning`-first schemas with Few-Shot & CoT** → `03 Reasoning Patterns` & `06 Milestone`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Library** | `🟢 Core (Daily)` | **`instructor`** vs. OpenAI native `.parse()` | **`instructor`** for multi-provider portability, automatic validation retries (`max_retries`), & `Partial` streaming · **Native `.parse()`** for tiny zero-dep OpenAI-only scripts. |
| **Enforcement** | `🟢 Core (Daily)` | **Strict `json_schema`** vs. Tool-Use vs. `json_object` | **Strict `json_schema`** (or `instructor`'s per-provider default) · **avoid `json_object`** alone (syntax-only!). |
| **Categories** | `🟢 Core (Daily)` | Free `str` vs. **`Literal` / `Enum`** | Always **`Literal` / `Enum`** for routing/labels—prevents off-list outputs! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`json_object` mode returns `{}` or wrong field names!** *(Silent Trap!)* | Used `response_format={"type": "json_object"}` expecting schema enforcement. | Use **`instructor`** or OpenAI **`.parse(response_format=Model)`**! |
| **`400 BadRequestError: additionalProperties must be false`** | Used `dict[str, Any]` inside an OpenAI strict `json_schema` model. | Replace generic `dict` fields with explicit typed Pydantic sub-models! |
| **Model invents fake IDs when info is absent** *(Silent Trap!)* | Made an optional field (`order_id: str`) required instead of nullable. | Use **`order_id: str | None = None`** and tell the model to return `null` when unknown. |
| **CoT `reasoning` just justifies a bad label** *(Silent Trap!)* | Put `label` *above* `reasoning` in the Pydantic class! | Declare **`reasoning: str` FIRST**, *before* `label`! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}

```python
# 1. instructor (multi-provider + auto validation retries):
import instructor
client = instructor.from_provider("openai/gpt-4o-mini", async_client=True)
obj = await client.chat.completions.create(response_model=MyModel, messages=[...], max_retries=3)

# 2. OpenAI native strict json_schema:
obj = (await openai_client.chat.completions.parse(model="gpt-4o-mini", messages=[...], response_format=MyModel)).choices[0].message.parsed

# 3. Anthropic native tool-use structured output:
# tools=[{"name":"rec","input_schema":MyModel.model_json_schema()}], tool_choice={"type":"tool","name":"rec"}
```

* $\color{#2E7D32}\bullet$ **Schema Design Rules:** `Field(description=...)` guides accuracy · `Literal`/`Enum` locks labels · `T | None = None` prevents hallucination · put `reasoning` **first**!

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you guarantee reliable, validated JSON from an LLM across providers?"* → Define a **Pydantic `BaseModel`** (with `Literal`/`Enum` constraints, `Field(description=...)`, and nullable `T | None` fields) and use **`instructor`** with `max_retries=3`—which uses **strict `json_schema` constrained decoding** on OpenAI and **forced tool-use** on Anthropic, automatically feeding any Pydantic `ValidationError` back to the model to self-correct.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Validator Retry Check:** Your prompt extracts a user's `age`, but the LLM occasionally returns `-5` or `"thirty"`. How does **`instructor`** with a Pydantic `@field_validator` and `max_retries=3` guarantee your application only ever receives a valid positive integer?
2. **Schema Order & Nullability Check:** In a `SupportTicket` extraction model, why should `reasoning: str` be declared **above** `department: Literal[...]`, and why should `order_id` be typed as **`str | None = None`** instead of `str`?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. How instructor Re-Ask Retries Guarantee Valid Objects}}$
* $\color{#2E7D32}\bullet$ `"thirty"` fails the `int` type check and `-5` fails your `@field_validator` (`must_be_positive`). Instead of returning broken data, **`instructor` catches the `ValidationError`**, appends the exact error message back to the LLM, and **re-asks up to `max_retries=3` times**—so your code only ever receives a validated `User` object!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Reasoning-First Ordering and Nullable Fields}}$
* $\color{#0288D1}\bullet$ **`reasoning` first:** LLMs generate JSON keys sequentially top-to-bottom—putting `reasoning` first lets the model think through the ticket *before* committing to `department`!
* $\color{#2E7D32}\bullet$ **`str | None = None`:** When a ticket doesn't mention an order number, a required `str` field forces the model to **hallucinate** a fake ID; making it nullable lets the model cleanly return `None`!

---

🎉 **Lesson Complete!** Your outputs are now strongly typed and validated. Next, how do you stop scattering messy prompt f-strings across files—and **template, version, and harden your prompts against prompt injection**? Continue to [02 Prompt Templates and Versioning →](02%20Prompt%20Templates%20and%20Versioning.md)

</details>