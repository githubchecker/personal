# $\Huge\color{#0D47A1}{\textsf{01 — JSON Schema Tool Contracts and Function Calling}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(80%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Contracts-JSON%20Schema%20%2B%20Strict-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.3** · **Lesson 1 of 3** · [← Prev: Module 3.2 — OpenAI Agents SDK](../Module%203.2%20-%20Agent%20Framework%20Landscape/04%20OpenAI%20Agents%20SDK.md) · [Phase 3 Index](../README.md) · [Next: 02 LangChain Tool Patterns →](02%20LangChain%20Tool%20Patterns.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** Across **Modules 3.1 and 3.2**, you built agents in LangGraph, CrewAI, Microsoft Agent Framework, and the OpenAI Agents SDK using convenient decorators like `@tool`, `@kernel_function`, and `@function_tool`. Yet an LLM itself **can only read and emit text/JSON** — it can never reach into your PostgreSQL database, call a REST API, or edit a file. Whenever an agent "uses a tool," your Python framework actually translates your function into a **JSON Schema Contract**, sends that menu to the model API, parses the model's structured JSON request, runs your function locally, and sends back a tagged result. When that JSON contract has sloppy descriptions, loose argument types, or missing error/partial status messages, **every** framework fails — calling the wrong tool, inventing fake arguments, or silently hallucinating missing fields.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Chat `messages` arrays, OpenAI/Anthropic SDK function-calling basics (`Phase 0.3` / `Phase 1`), and ReAct loops (`Module 3.1.02`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** LangChain's typed tool abstractions (`Lesson 02`), real SQL/REST/Filesystem/Microsoft Graph tools (`Lesson 03`), and universal **MCP** tool servers (`Module 3.4`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** **"Tool definition and function calling"** sits in **~80% of agentic JDs** — the single highest-frequency practical skill in Phase 3. Understanding the raw JSON contract underneath makes debugging any agent trivial!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Function\space Calling}$ | An LLM capability where the model outputs structured JSON requesting one of your registered functions instead of plain prose. |
| $\color{#0D47A1}\mathbf{Tool\space Contract}$ | The exact specification (`name`, `description`, `parameters`) defining *when* to call a tool and *what data shape* it expects. |
| $\color{#0D47A1}\mathbf{JSON\space Schema}$ | A standard JSON specification declaring object properties, types (`string`, `integer`), `required` keys, `enum` lists, and `anyOf` unions. |
| `strict: True` | Provider mode guaranteeing the model's emitted tool arguments match your JSON Schema **100% deterministically** via constrained decoding. |
| `enum` / `anyOf` | JSON Schema constraints locking a field to exact allowed choices (`enum`) or accepting multiple valid input shapes (`anyOf`). |
| `tool_call_id` | The unique correlation token stamped on every model tool request that your returned `ToolMessage` **must echo back** identically. |
| $\color{#00695C}\mathbf{Parallel\space Tool\space Calling}$ | The model requesting 2+ independent tool calls inside **one single assistant message** so your app can execute them concurrently. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: A Restaurant Menu and Ticket Stubs}}$

Imagine dining at a well-run restaurant:
1. **The Tool Contract = The Menu:** Each item has a clear **Name** (`"Spicy Ramen"`), a **Description** explaining *when to order it and what's inside*, and exact **Options** (`"size": ["S", "M", "L"]`, `"noodle_type": required`). If the menu simply says *"Food Item #2 — does food stuff"*, diners order the wrong dish!
2. **A Tool Call = Placing an Order Ticket:** The diner (the LLM) never walks into the kitchen to cook. They write an **order ticket** stamped with a ticket number (`tool_call_id: "call_01"`). Often they hand over **two tickets at once** (`"Soup"` + `"Tea"`) — that is **Parallel Tool Calling**!
3. **The Tool Result (`ToolMessage`) = Serving the Dish with Its Stub:** The kitchen (your Python code) cooks both dishes (or prints a clear apology note if out of mint) and **must return a plate tagged with the exact ticket number** (`"call_01"` and `"call_02"`). Leave one ticket unanswered, and the front counter refuses to take the next order!

```mermaid
flowchart LR
    U["🧑 <b>User + Tool Menu</b><br/><code>name + description + JSON Schema</code>"]:::blueBox --> M["🧠 <b>LLM Inference</b><br/><code>Emits 2 parallel tool_calls:<br/>call_01 (order), call_02 (fx)</code>"]:::purpleBox
    M --> K1["⚙️ <b>Python Runs Tool 1</b><br/><code>id='call_01' -> Result / Error</code>"]:::orangeBox
    M --> K2["⚙️ <b>Python Runs Tool 2</b><br/><code>id='call_02' -> Partial / Full Data</code>"]:::orangeBox
    K1 --> TM["📦 <b>Append ALL ToolMessages</b><br/><code>Must match call_01 AND call_02!</code>"]:::tealBox
    K2 --> TM
    TM --> M2["🧠 <b>LLM Reads Observations</b><br/><code>Synthesizes Final Answer</code>"]:::greenBox

    classDef blueBox fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef purpleBox fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef orangeBox fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef tealBox fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef greenBox fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Agents rarely fail because "the LLM is dumb." They fail because **the menu description was ambiguous**, **loose schemas let invalid types sneak through**, or **tool error strings crashed the loop instead of guiding the LLM to self-correct**!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. Problem-First Contrast: Vague Loose Schema vs. Production Strict Contract}}$

```diff
- ❌ VAGUE, UNCONSTRAINED CONTRACT (LLM invents keys, wrong units, or picks wrong tool):
- {
-   "type": "function",
-   "function": {
-     "name": "search",
-     "description": "Search orders.",
-     "parameters": {"type": "object", "properties": {"q": {"type": "string"}, "status": {"type": "string"}}}
-   }
- }
- # Failure: model guesses status="cancelled_by_buyer" when DB only has "CANCELLED", or skips 'q'!

+ ✅ PRODUCTION STRICT CONTRACT (`strict: True`, clear WHEN/WHEN-NOT description, enum + anyOf):
+ {
+   "type": "function",
+   "function": {
+     "name": "lookup_customer_order",
+     "strict": True,
+     "description": (
+       "Fetch live order status and refund eligibility. "
+       "Use ONLY for order IDs ('ORD-1234') or customer emails. "
+       "Do NOT use for general refund policy questions (use search_policy_docs instead)."
+     ),
+     "parameters": {
+       "type": "object",
+       "additionalProperties": False,
+       "properties": {
+         "identifier": {
+           "anyOf": [
+             {"type": "string", "pattern": "^ORD-\\d+$"},
+             {"type": "object", "additionalProperties": False,
+              "properties": {"email": {"type": "string"}}, "required": ["email"]}
+           ],
+           "description": "Either order ID string ('ORD-4419') OR {'email': '...'} object."
+         },
+         "status_filter": {
+           "type": ["string", "null"],
+           "enum": ["PENDING", "DELAYED", "DELIVERED", "CANCELLED", None],
+           "description": "Optional status filter; pass null to include all statuses."
+         }
+       },
+       "required": ["identifier", "status_filter"]
+     }
+   }
+ }
```

*(Look closely at `"required"` in the strict schema above! Under OpenAI's `strict: True` mode, **ALL** properties must appear inside `"required"`, and `additionalProperties` must be `False`. You make a parameter optional by giving its `"type"` a null union like `["string", "null"]`!)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Deep Reference: Parameter Design and Contract Engineering}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Designing Reliable Contracts}}$
> * $\color{#00C853}\blacktriangleright$ **Core (Daily Must-Haves):** Clear **When + When-NOT** `description`, minimal `required` fields, **`enum`** for fixed categories, and **`strict: True`** with `"additionalProperties": False`.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Flexible Inputs):** **`anyOf`** union schemas and nested objects when one tool legitimately accepts multiple structured input shapes.
> * $\color{#757575}\blacktriangleright$ **Reference / Conditional Control:** **`parallel_tool_calls=False`** when step ordering is strictly sequential.

#### (a) `🟢 Core` Writing High-Signal Descriptions (The Tool Selection Trigger)
* **What and why:** LLMs treat the `description` (and parameter `description`s) as their primary routing signal.
* **Key Features of a Bulletproof Description:**
  * States **what** the tool does and **exact input format** (`"format: YYYY-MM-DD"`).
  * States **when to use it** AND **when NOT to use it** (pointing to sibling tools when domains sit close together).
  * Mentions **what it returns** so the model knows whether a follow-up call is needed.
* **✅ Use when:** Every single tool you ship — stronger descriptions beat larger models every time!
* **🚫 Avoid when:** Repeating the function name word-for-word (`"get_user: gets the user"` adds zero routing signal).
* **⚠️ Gotcha:** Never hide *prompt injections* or conflicting rules inside docstrings — keep contracts strictly declarative.

#### (b) `🟢 Core` `required` vs. Optional (Including `strict: True` Nullable Fields)
* **What and why:** Keeps the model from crashing tools by omitting vital parameters or inventing unverified defaults.
* **Syntax:**
  * Standard JSON Schema: list mandatory keys inside `"required": ["order_id"]` and omit optional ones.
  * Strict Mode (`"strict": True`): set `"additionalProperties": False`, list **every** key in `"required"`, and type optional fields as `"type": ["string", "null"]`.
* **✅ Use when:** Always separate truly mandatory inputs from optional filters.
* **🚫 Avoid when:** Making 10 optional filter fields `required` non-null — the model will start guessing fake defaults just to satisfy the schema!
* **⚠️ Gotcha:** Enabling `"strict": True` without `"additionalProperties": False` throws an immediate API `400 BadRequestError`!

#### (c) `🟢 Core` `enum` Constraints
* **What and why:** Restricts a string/int parameter to an explicit closed vocabulary (`["PENDING", "DELAYED", "CANCELLED"]`), wiping out casing and synonym bugs (`"canceled"` vs `"CANCELLED"`).
* **✅ Use when:** Categories, departments, currencies, sort orders, or SQL column allowlists.
* **🚫 Avoid when $\rightarrow$ use plain `"string"`:** Open-ended search queries, customer names, or free-form text.
* **⚠️ Gotcha:** When combining `enum` with nullable optional fields under `strict: True`, remember to include `None` (`null`) inside `enum` (`["USD", "EUR", None]`)!

#### (d) `🟡 Occasional` `anyOf` Union Types & Nested Objects
* **What and why:** Allows a single argument to accept two distinct shapes (e.g., either an integer `customer_id` OR a nested `{"email": "..."}` object).
* **✅ Use when:** Polymorphic lookup keys where forcing two separate tools would double schema bloat.
* **🚫 Avoid when $\rightarrow$ use simple flat strings:** Deeply nested 4-level `anyOf` trees confuse smaller models and increase token latency.
* **⚠️ Gotcha:** In `strict: True` mode, **every** object branch inside `anyOf` must independently declare `"additionalProperties": False` and `"required": [...]`!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Full Wire Execution Loop: Parallel Calling, Error Results and Partial Results}}$

Here is a complete, framework-free OpenAI Python SDK loop showing **all three production result patterns** (`success`, `error`, and `partial`) plus **1-to-1 parallel `tool_call_id` matching**:

```python
# pip install openai
import json
from openai import OpenAI

client = OpenAI()

# 1) Tool Schema Menu (sent to provider on every turn)
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "get_order_details",
            "strict": True,
            "description": "Get order status and shipping cost by exact order_id (e.g. 'ORD-4419').",
            "parameters": {
                "type": "object",
                "additionalProperties": False,
                "properties": {"order_id": {"type": "string"}},
                "required": ["order_id"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "get_fx_rate",
            "strict": True,
            "description": "Get currency conversion rate between two 3-letter ISO codes.",
            "parameters": {
                "type": "object",
                "additionalProperties": False,
                "properties": {
                    "base": {"type": "string", "enum": ["USD", "EUR", "INR"]},
                    "target": {"type": "string", "enum": ["USD", "EUR", "INR"]},
                },
                "required": ["base", "target"],
            },
        },
    },
]


# 2) Real Python Implementations Returning Explicit Structured Results (Success / Error / Partial)
def get_order_details(order_id: str) -> str:
    if not order_id.startswith("ORD-"):
        # ERROR RESULT: return actionable guidance instead of crashing Python!
        return json.dumps({
            "status": "error",
            "error": f"Invalid order_id '{order_id}'. Expected format 'ORD-1234'. Please fix and retry.",
        })
    if order_id == "ORD-4419":
        # PARTIAL RESULT: tell the model explicitly what is missing so it NEVER hallucinates!
        return json.dumps({
            "status": "partial",
            "data": {"order_id": "ORD-4419", "amount_usd": 240.0, "carrier": "DHL"},
            "missing_fields": ["delivery_eta"],
            "instruction": "Carrier tracking API timed out. State clearly that ETA is unavailable; do NOT guess.",
        })
    return json.dumps({"status": "ok", "data": {"order_id": order_id, "amount_usd": 95.0, "eta": "Tomorrow"}})


def get_fx_rate(base: str, target: str) -> str:
    return json.dumps({"status": "ok", "pair": f"{base}_{target}", "rate": 0.92})


TOOL_REGISTRY = {
    "get_order_details": get_order_details,
    "get_fx_rate": get_fx_rate,
}


# 3) Parallel-Safe Function-Calling Loop
def run_contract_loop(user_question: str) -> str:
    messages = [
        {"role": "system", "content": "You are a factual support assistant. Never invent missing fields."},
        {"role": "user", "content": user_question},
    ]

    for _turn in range(5):
        response = client.chat.completions.create(
            model="gpt-6-luna",         # Prefer os.getenv("CHAT_MODEL_NAME", "gpt-6-luna") in prod
            messages=messages,
            tools=TOOLS,
            parallel_tool_calls=True,   # Set False if tools must NEVER run simultaneously in 1 turn!
            temperature=0,
        )
        assistant_msg = response.choices[0].message
        messages.append(assistant_msg)

        # Exit condition: no tool calls requested -> final answer!
        if not assistant_msg.tool_calls:
            return assistant_msg.content or ""

        # CRITICAL: Execute EVERY requested tool_call and emit matching tool_call_id!
        for tc in assistant_msg.tool_calls:
            fn_name = tc.function.name
            try:
                args = json.loads(tc.function.arguments)
                fn = TOOL_REGISTRY[fn_name]
                result_str = fn(**args)
            except Exception as exc:
                # Never drop a ToolMessage on failure — send the error back with tc.id!
                result_str = json.dumps({"status": "error", "message": str(exc)})

            messages.append({
                "role": "tool",
                "tool_call_id": tc.id,
                "content": result_str,
            })

    return "Stopped after max tool turns."


if __name__ == "__main__":
    print(run_contract_loop("Check order ORD-4419 and get today's USD to EUR exchange rate."))
```

> [!NOTE]
> ### $\color{#0D47A1}\textsf{Under the Hood: Constrained Decoding (}$`strict: True`$\color{#0D47A1}\textsf{)}$
> Without `strict: True`, the model generates tool argument tokens using normal probability sampling — so an occasional `"amount": "two hundred"` slips out. When you set **`strict: True`**, the inference server compiles your JSON Schema into a **context-free grammar mask** during token generation: at every single character position, tokens that would violate `enum`, `required`, or `additionalProperties: False` have their probability mathematically forced to zero!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Every framework (`LangGraph`, `CrewAI`, `MAF`, `OpenAI Agents SDK`, and `MCP`) uses **this exact JSON Schema mechanism** beneath its Python decorators. When an interviewer asks *"Why did your agent fail to call the right database tool?"* or *"How do you prevent an agent from hallucinating fields when an API partially times out?"*, your answer comes straight from this lesson:
1. Tight **When / When-NOT** tool descriptions + `enum` constraints + `strict: True`.
2. Actionable JSON **error results** (letting the LLM fix arguments instead of crashing).
3. Explicit **partial status JSON** (`"missing_fields": [...]`) shutting down silent fabrication.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Auto-Generating These Contracts Cleanly in Python (`@tool`, `StructuredTool`, `BaseTool`, `InjectedToolArg`):** Covered next in **Lesson 02** (`02 LangChain Tool Patterns.md`).
> * $\color{#0288D1}\blacktriangleright$ **Hardening Real SQL, REST, Filesystem, Microsoft Graph and Code Tools:** Built in **Lesson 03** (`03 Practical Tool Implementations.md`).
> * $\color{#0288D1}\blacktriangleright$ **Solving 20+ Tool Schema Bloat Across Frameworks via MCP:** Covered in **Module 3.4**.
> * $\color{#0288D1}\blacktriangleright$ **Automated CI Evaluation of Tool Selection (`ToolCorrectnessMetric`):** Covered in **Phase 4 (Module 4.1)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Contract Lever}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This Option}}$ | $\color{#BF360C}\textsf{\textbf{Architect Rule}}$ |
| :--- | :---: | :--- | :--- |
| **Schema Validation** | `🟢 Core` | `strict: True` vs standard JSON Schema | Always use `strict: True` (`additionalProperties: False` + all keys in `required`) for critical/structured tools. |
| **Discrete Choices** | `🟢 Core` | `enum` vs plain `string` | Fixed categories (`["USD","EUR"]`) $\rightarrow$ `enum` · Open text queries $\rightarrow$ `string`. |
| **Multi-Shape Params** | `🟡 Occasional` | `anyOf` vs two separate tools | Same logical action accepting ID or `{email}` $\rightarrow$ `anyOf` · Completely distinct actions $\rightarrow$ two tools. |
| **Turn Execution** | `🟢 Core` | `parallel_tool_calls=True` vs `False` | Independent lookups (`order` + `FX rate`) $\rightarrow$ `True` · Mutating writes needing strict order $\rightarrow$ `False`. |
| **Failure / Partial Data** | `🟢 Core` | Actionable JSON `{"status": "error"/"partial"}` | Never raise unhandled exceptions or return blank `""` — give the model explicit recovery or stop clues! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `400 BadRequest: An assistant message with 'tool_calls' must be followed by tool messages` | Loop skipped one of the parallel `tool_calls` (e.g., broke out early on an exception). | Loop over **every** `tc` in `tool_calls` and append a `ToolMessage` matching `tc.id` even on errors! |
| `400 Invalid schema: 'additionalProperties' is required to be supplied and to be false` | Enabled `strict: True` without adding `"additionalProperties": False` and listing all properties in `required`. | Add `"additionalProperties": False` to every object (including nested `anyOf`) and include all keys in `required`. |
| `JSONDecodeError` parsing `tc.function.arguments` | Rare malformed JSON when `strict: True` is off, or hitting `max_tokens` truncation mid-JSON! | Enable `strict: True` AND leave generous `max_tokens` so tool arguments never truncate mid-string. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Broken Output)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 1: The 20+ Tool Schema Bloat Collapse}}$
> Registering 25–40 tool JSON Schemas inside `tools=[...]` raises **zero errors**. Yet silently, **every single turn wastes 4,000–15,000 input tokens** just re-sending menu descriptions — *and* LLM tool-selection accuracy plummets as similar descriptions collide! **Fix:** Keep active tools per agent tight (**3–7 tools max**, `Module 3.1.04`), or route through dynamic tool filtering / Tool Search (`Module 3.4.04`).

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}{\textsf{SILENT TRAP 2: Silent Partial-Result Hallucination}}$
> Suppose a shipping tool fails to retrieve the ETA from an upstream service and returns a bare string `"Order 4419 found, cost $240"`. Seeing nothing about ETA, a helpful LLM will often **confidently invent an ETA** (*"Expected tomorrow by 5 PM"*)! **Fix:** Return explicit structured fields noting what failed (`"missing_fields": ["delivery_eta"], "instruction": "Do NOT guess"`).

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Unsanitized}$ `enum` $\color{#D84315}\textsf{Gaps Letting Ambiguity Slip Through}$
> Leaving `status` as a bare `"string"` instead of `enum` lets the model pass `"canceled"` (US spelling) when your SQL query checks `"CANCELLED"` (uppercase), silently returning `0` matching rows!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# Strict JSON Schema Checklist:
# 1. "strict": True
# 2. "additionalProperties": False (on EVERY object, including nested anyOf objects)
# 3. ALL properties listed inside "required": [...]
# 4. Optional properties typed with null union: "type": ["string", "null"]
# 5. Clear description = WHAT + FORMAT + WHEN TO USE + WHEN NOT TO USE
# 6. Parallel calls = respond to EVERY tc.id in assistant_msg.tool_calls!
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Contract Anatomy:** `name` + clear **When/When-NOT** `description` + strict `parameters` (`enum`, `anyOf`, `additionalProperties: False`).
* $\color{#2E7D32}\bullet$ **Errors & Partials:** Never raise raw crashes or return empty strings — return actionable JSON `"status": "error"` / `"partial"` payloads.
* $\color{#2E7D32}\bullet$ **Parallel Handshake:** Answer **100%** of `tool_calls` with matching `tool_call_id`s, or set `parallel_tool_calls=False` when writes must serialize.
* $\color{#2E7D32}\bullet$ **Keep Tools Lean:** 3–7 focused tools per agent beat 30 bloated schemas every time.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 1 (Debugging a Broken}$ `strict: True` $\color{#D32F2F}\textsf{Schema + Parallel Loop)}$
An engineer enables `"strict": True` on this tool contract and deploys a parallel execution loop:
```python
schema = {
    "name": "filter_orders",
    "strict": True,
    "description": "Filter orders.",
    "parameters": {
        "type": "object",
        "properties": {
            "region": {"type": "string"},
            "min_amount": {"type": "number"},
        },
        "required": ["region"],
    },
}
```
And inside their loop, whenever the first of 2 parallel tool calls raises an exception, they `break` out early and re-call the LLM. **Name ALL THREE bugs that will blow up or break reliability here!**

<details>
<summary><b>🔍 Click to Reveal the Answers and Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Three Bugs Caught Immediately:}}$
1. **Invalid Strict Schema (`400 BadRequest`):** Under `"strict": True`, OpenAI/Azure requires `"additionalProperties": False` AND **every** key (`"region"` and `"min_amount"`) inside `"required"`. To make `min_amount` optional, change its type to `["number", "null"]` and add `"min_amount"` to `"required"`.
2. **Dropped `ToolMessage` on Early `break` (`400 BadRequest`):** When the LLM emits 2 parallel `tool_calls`, breaking after call #1 leaves `tool_call_id` #2 unanswered in `messages`, causing the API to reject the entire next turn! Always loop over **all** `tool_calls` and send an actionable `{"status": "error", ...}` `ToolMessage` for the failed call.
3. **Weak Description & Missing `enum`:** `"Filter orders."` gives zero hint on valid `region` formats (`"EMEA"` vs `"Europe"`) or when NOT to pick this tool — add an `enum` for `region` and a sharp **When / When-NOT** description!

</details>

---

⏭️ **Ready to make writing these strict contracts effortless in Python?** Writing nested JSON Schema dictionaries by hand gets tedious fast. In **Lesson 02**, you will master LangChain's three progressive Python tool abstractions — `@tool`, `StructuredTool.from_function()`, and stateful `BaseTool` subclasses — plus the critical **`InjectedToolArg`** pattern that stops prompt injections from forging `user_id` parameters! Continue to [02 — LangChain Tool Patterns →](02%20LangChain%20Tool%20Patterns.md) when you type **`Next`**!
