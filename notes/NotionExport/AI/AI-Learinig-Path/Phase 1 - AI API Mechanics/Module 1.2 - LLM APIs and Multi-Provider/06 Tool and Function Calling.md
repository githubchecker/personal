# $\Huge\color{#0D47A1}{\textsf{06 — Tool and Function Calling}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(80%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 6 of 8** · [← Prev: 05 Ollama Local Models](05%20Ollama%20Local%20Models.md) · [Phase 1 Index](../README.md) · [Next: 07 Optional — vLLM →](07%20Optional%20-%20vLLM.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Across `01`–`05`, every model could only **talk**—trapped inside frozen training weights with zero access to live weather, your PostgreSQL database, or internal REST APIs. In `0.3.3`, you saw a tiny 1-turn tool schema preview; now you need the **complete production multi-round tool loop**—validating hallucinated arguments safely with Pydantic, handling parallel tool calls without breaking the conversation thread, and capping loops so a confused model never runs forever!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.3.3` (1-turn tool JSON preview), `01`–`04` (OpenAI, Anthropic, LiteLLM), and `Phase 0.1` Lesson 22 (Pydantic validation).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `Module 1.3` (`01 Structured Outputs` via Anthropic tool-use & `03 ReAct` reasoning), and **all of Phase 3** (LangGraph agents, `ToolNode`, and MCP servers!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Tool calling appears in ~80% of agentic AI job descriptions**—it is the single mechanism that turns a chatbot into an autonomous worker, and interviewers love testing the misconception *"Does the LLM execute your function?"* (**No—your code does!**).

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Tool\space /\space Function\space Calling}$ | Giving an LLM a menu of functions it may *request*; your app executes them and feeds the results back. |
| $\color{#0D47A1}\mathbf{Tool\space Schema}$ | A JSON Schema description of a tool (`name`, `description`, `parameters`) that tells the model *when* and *how* to call it. |
| $\color{#00695C}\mathbf{Tool\space Call}$ | The model's structured JSON request (`get_weather({"city": "Paris"})`)—**never** direct code execution! |
| **`tool_call_id`** | A unique tracking ID linking each model tool request to your matching `role="tool"` result message. |
| $\color{#4A148C}\mathbf{Parallel\space Tool\space Calls}$ | When the model requests 2+ independent tools in a single turn (e.g., weather in Paris AND Tokyo at once). |
| **`tool_choice`** | Control switch telling the model whether it *may* (`auto`), *must* (`required`), *cannot* (`none`), or *must call one specific* tool. |
| **`model_json_schema()`** | Pydantic method that auto-generates clean JSON Schema directly from a `BaseModel` class. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Brilliant Assistant Locked Inside a Glass Room}}$

Picture a brilliant analyst sitting behind glass who cannot touch your filing cabinet or phone. When a customer asks *"What's the weather in Paris?"*, instead of guessing, the analyst slips a neat **request slip** under the glass: **`call get_weather(city="Paris")`**. **You** walk to the weather service, run the real lookup, and slip the answer (`"18°C, sunny"`) back under the glass. Now the analyst writes the polished final answer!

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant M as 🤖 LLM (Locked Behind Glass)
    participant Y as 🐍 Your Python App
    U->>Y: "Weather in the capital of France?"
    Y->>M: messages + tool schemas
    M-->>Y: tool_calls: [get_weather(city="Paris"), id="call_1"]
    Note over Y: 1. Pydantic-validate args<br/>2. YOU run get_weather("Paris")
    Y->>M: role="tool", tool_call_id="call_1", content="18°C sunny"
    M-->>Y: Final text answer (tool_calls=None)
    Y-->>U: "It is currently 18°C and sunny in Paris."
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> The LLM **never executes your code**—it only emits structured JSON *requesting* a function call. **Your Python loop** validates the arguments, executes the function, returns the result tagged with `tool_call_id`, and lets the model continue!

**The Old / Painful Way:** Asking an LLM in plain English *"Reply with CALL: get_weather(Paris)"* and writing brittle regexes to parse free prose—breaking the moment the model adds polite commentary.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Generating schemas cleanly from **Pydantic (`model_json_schema()`)**, running a **capped multi-round async tool loop** (`for _ in range(5):`), replying to **every** `tool_call_id`, validating arguments before running, and feeding JSON/validation errors back as `role="tool"` so the model self-corrects!
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Fine Control):** Controlling **`tool_choice`** (`auto` / `required` / `none` / specific), toggling **`parallel_tool_calls`**, and spotting schema differences across **Responses API** vs. **Chat Completions** vs. **Anthropic**.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Higher-Level Frameworks):** Automatic tool orchestration (`@tool` + `ToolNode` in LangGraph — built in `Phase 3.1` & `3.3`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.1 Defining Tool Schemas With Pydantic (No Hand-Typed JSON!)}}$ (`🟢 Core`)

Hand-writing nested JSON Schema dictionaries gets typo-prone fast. Define a tiny **Pydantic `BaseModel`**—it simultaneously **generates the schema** AND **validates the LLM's arguments** before your code runs!

```python
from pydantic import BaseModel, Field

class WeatherArgs(BaseModel):
    city: str = Field(min_length=1, description="City name, e.g. 'Paris'")
    unit: str = Field("celsius", description="Temperature unit: 'celsius' or 'fahrenheit'")

# Portable Chat Completions / LiteLLM tool schema:
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get live current weather for a city. Call whenever asked about weather.",
        "parameters": WeatherArgs.model_json_schema(),
    },
}]
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.2 The Capped Multi-Round Tool Loop (With Pydantic Validation and Self-Correction)}}$ (`🟢 Core`)

One turn handles one tool; real questions often chain multiple lookups (e.g., find the capital → check its weather). Always wrap the loop in a **hard round cap** (`max_rounds=5`) and catch invalid JSON/arguments cleanly:

```python
import json
from openai import AsyncOpenAI
from pydantic import ValidationError

client = AsyncOpenAI()

def get_weather(city: str, unit: str = "celsius") -> str:
    return f"18° {unit} and sunny in {city}"

TOOL_DISPATCH = {"get_weather": (WeatherArgs, get_weather)}

async def run_tool_agent(user_question: str, max_rounds: int = 5) -> str:
    messages = [{"role": "user", "content": user_question}]

    for _ in range(max_rounds):                       # 1. HARD CAP: never allow an infinite loop!
        resp = await client.chat.completions.create(
            model="gpt-4o-mini",
            messages=messages,
            tools=tools,
            temperature=0,
        )
        msg = resp.choices[0].message

        if not msg.tool_calls:                        # 2. No tools requested -> final text answer!
            return msg.content or ""

        messages.append(msg)                          # 3. Keep the model's tool_calls turn in history!

        # 4. Execute EVERY requested tool (supports parallel calls!) and match EVERY tool_call_id!
        for call in msg.tool_calls:
            name = call.function.name
            if name not in TOOL_DISPATCH:
                tool_output = f"Error: unknown tool '{name}'"
            else:
                schema_cls, fn = TOOL_DISPATCH[name]
                try:
                    raw_args = json.loads(call.function.arguments)   # Args arrive as a JSON string!
                    validated = schema_cls(**raw_args)               # Validate BEFORE executing!
                    tool_output = fn(**validated.model_dump())
                except (json.JSONDecodeError, ValidationError) as err:
                    # Feed error BACK to the LLM so it can self-correct on the next round!
                    tool_output = f"Invalid arguments: {err}"

            messages.append({
                "role": "tool",
                "tool_call_id": call.id,              # MUST match call.id for EVERY call!
                "content": str(tool_output),
            })

    raise RuntimeError(f"Agent exceeded max_rounds={max_rounds} without a final answer.")
```

**This 35-line capped loop IS a minimal AI Agent (`Phase 3`)!** Notice how returning `"Invalid arguments: ..."` as a `role="tool"` message lets the model fix its own typo instead of crashing your API.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.3 Controlling Tool Use:}}$ `tool_choice` $\large\color{#BF360C}{\textsf{and}}$ `parallel_tool_calls` (`🟡 Occasional`)

1. **`tool_choice="auto"`** *(Default — `🟢 Core`)*: Model decides whether to reply with text or call a tool. *Gotcha:* occasionally answers from memory instead of calling your lookup tool.
2. **`tool_choice="required"`** (`🟡 Occasional`): Model **must** call at least one tool (great for *"always search first"* pipelines).
3. **`tool_choice="none"`** (`🟡 Occasional`): Blocks tool calls for this turn (text-only summary), though tool schemas are still sent & billed in the prompt.
4. **Specific Tool** (`{"type": "function", "function": {"name": "get_weather"}}`) (`🟡 Occasional`): Forces one exact tool (used for structured extraction on Anthropic in `Module 1.3` Lesson 01!).
5. **`parallel_tool_calls=True` vs. `False`:** Keep **`True`** (default) for independent lookups (Paris + Tokyo in 1 round); set **`False`** when Step 2 strictly depends on Step 1's output!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.4 Cross-Provider Tool Shapes (OpenAI Responses vs. Chat Completions vs. Anthropic)}}$ (`🟡 Architect`)

| $\color{#4A148C}\textsf{\textbf{API / Provider}}$ | $\color{#0D47A1}\textsf{\textbf{Schema Wrapper}}$ | $\color{#00695C}\textsf{\textbf{Signal That Tool Is Requested}}$ | $\color{#1B5E20}\textsf{\textbf{How You Return Result}}$ |
| :--- | :--- | :--- | :--- |
| **OpenAI Chat Completions & LiteLLM** | `{"type":"function","function":{name,description,parameters}}` | `msg.tool_calls` (`finish_reason=="tool_calls"`) | `{"role":"tool","tool_call_id":id,"content":...}` |
| **OpenAI Responses API (`01`)** | **Flat:** `{"type":"function","name":...,"parameters":...}` | Item with `type == "function_call"` in `resp.output` | `{"type":"function_call_output","call_id":id,"output":...}` |
| **Anthropic Claude (`02`)** | `{"name":...,"description":...,"input_schema":{...}}` | `stop_reason == "tool_use"` (`ToolUseBlock`) | `user` message with `{"type":"tool_result","tool_use_id":id,"content":...}` |

> **Portability Tip:** Calling through **LiteLLM (`04`)** lets you write the **Chat Completions** loop once and run it across OpenAI, Azure, Claude, and Ollama!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.5 Tool Security Guardrails (Non-Negotiable!)}}$ (`🟢 Core`)

```diff
- ❌ DANGEROUS TOOL EXECUTION (Prompt Injection -> Remote Code Execution!):
- result = eval(call.function.arguments)              # NEVER eval() untrusted LLM strings!
- run_sql(f"DELETE FROM users WHERE id = {args['id']}")  # Unvalidated destructive write!

+ ✅ DEFENSIVE TOOL EXECUTION:
+ args = WeatherArgs(**json.loads(call.function.arguments))  # 1. Strict Pydantic validation
+ # 2. Least-privilege read-only tools by default; require Human-in-the-Loop for writes (Phase 3.5)!
+ # 3. Always cap loop iterations (`max_rounds=5`)!
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: How Models Decide to Call Tools}}$
> Providers inject your tool JSON schemas into the model's hidden system prompt. Modern LLMs are fine-tuned to recognize when a question matches a tool's `description` and emit structured tool-call tokens instead of prose—stopping immediately with `finish_reason="tool_calls"`. Clear, specific tool **`description`** text is the #1 lever for reliable tool selection!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Foundation of Agents & MCP (`Phase 3`):** LangGraph's `ToolNode`, CrewAI tools, and MCP servers (`Phase 3.4`) all run this **exact** 5-step request/execute/observe handshake under the hood!
* $\color{#00897B}\bullet$ **Foundation of Anthropic Structured Outputs (`Module 1.3` Lesson 01):** Forcing a single schema tool call (`tool_choice`) is how `instructor` extracts validated Pydantic objects from Claude.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **High-throughput self-hosting (`vLLM`)** → next lesson (`07 Optional — vLLM`)
> * $\color{#0288D1}\bullet$ **Using tools for structured Pydantic extraction (`instructor`) & ReAct reasoning** → `Module 1.3` (`01` & `03`)
> * $\color{#0288D1}\bullet$ **Stateful LangGraph `ToolNode`, `@tool` decorators, MCP servers & Human-in-the-Loop approvals** → `Phase 3` (`Modules 3.1`–`3.5`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Schema Source** | `🟢 Core (Daily)` | Hand-written JSON vs. **Pydantic `model_json_schema()`** | **Pydantic**—single source of truth that generates the schema AND validates args at runtime! |
| **`tool_choice`** | `🟢 Core (Daily)` | **`auto`** / `required` / `none` / specific | **`auto`** default · `required` to force a lookup · `none` for text-only · specific to force one tool. |
| **Parallel Tools** | `🟡 Occasional` | `parallel_tool_calls=True` vs. `False` | **`True`** for independent lookups · **`False`** when tools must execute in strict sequence. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`AttributeError: 'NoneType' object has no attribute 'strip'`** | Read `msg.content` when `msg.tool_calls` was returned (`content` is `None`!). | Check **`if not msg.tool_calls:`** *before* reading `msg.content`! |
| **`400 BadRequestError: An assistant message with 'tool_calls' must be followed by tool messages`** | Model called 2 tools in parallel, and your code only replied to `tool_calls[0]`! | Loop over **every** `call in msg.tool_calls` and append a matching `tool_call_id`! |
| **Model keeps requesting the same tool in an infinite loop** | Forgot to append the `role="tool"` result (or omitted `max_rounds`). | Append both `msg` and every `role="tool"` reply, and cap **`max_rounds=5`**. |
| `JSONDecodeError` / bad argument crash | LLM hallucinated malformed JSON or wrong argument type. | Catch `(JSONDecodeError, ValidationError)` and return the error string as `role="tool"` so the model self-corrects! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}

```python
# 1. Schema from Pydantic:  parameters = WeatherArgs.model_json_schema()
# 2. Capped loop:
for _ in range(5):
    resp = await client.chat.completions.create(model="gpt-4o-mini", messages=msgs, tools=tools, temperature=0)
    msg = resp.choices[0].message
    if not msg.tool_calls: return msg.content or ""
    msgs.append(msg)
    for call in msg.tool_calls:                  # Handle EVERY parallel call!
        args = WeatherArgs(**json.loads(call.function.arguments))
        msgs.append({"role": "tool", "tool_call_id": call.id, "content": run_tool(args)})
```

* $\color{#2E7D32}\bullet$ **5-Step Handshake:** Offer schemas → Model emits `tool_calls` → **You validate & execute** → Append `role="tool"` + `tool_call_id` → Model answers!

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How does LLM function/tool calling work, and how do you make a tool-calling loop production-safe?"* → You pass JSON tool schemas (generated from Pydantic); the model **never runs code**—it emits a structured `tool_calls` request. Your code parses and **Pydantic-validates** arguments, executes least-privilege functions, appends a `role="tool"` message for **every** `tool_call_id` (returning validation errors as text so the model self-corrects), and enforces a strict **`max_rounds`** cap to prevent infinite loops.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Core Misconception Check:** A teammate says *"Tool calling lets GPT-4o execute our `get_weather` Python function directly."* Correct them—and name what happens if the model requests **2 tools in parallel** and your code only sends back the result for the first one!
2. **Self-Correction Check:** Suppose the LLM emits invalid arguments `{"city": ""}` that fail your `WeatherArgs` Pydantic validator. Should your loop crash immediately, or what is the cleaner resilient move?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}\textsf{1. Who Executes Tools and the Parallel}$ `tool_call_id` $\large\color{#2E7D32}\textsf{Rule}$
* $\color{#2E7D32}\bullet$ **Your Python app executes `get_weather`—never the LLM!** The model only emits structured JSON requesting the call.
* $\color{#D32F2F}\bullet$ **Skipping 1 of 2 parallel results:** The API immediately rejects the next request with **`400 BadRequestError`** because every `tool_call_id` in the assistant's `tool_calls` list *must* have a matching `role="tool"` response!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Letting the LLM Self-Correct Validation Errors}}$
* $\color{#2E7D32}\bullet$ **Catch `ValidationError` and return the error message as the `role="tool"` content** (e.g., `"Invalid arguments: city must be non-empty"`). On the next loop round (bounded by `max_rounds`), the model reads the error and fixes its own arguments cleanly!

---

🎉 **Lesson Complete!** You now master cloud SDKs, multi-provider routing, local Ollama, and production tool calling. Before our `Module 1.2` Milestone, let's take a crisp `[OPTIONAL]` look at how companies self-host open-weight LLMs for **thousands of concurrent users**: continue to [07 Optional — vLLM →](07%20Optional%20-%20vLLM.md)

</details>