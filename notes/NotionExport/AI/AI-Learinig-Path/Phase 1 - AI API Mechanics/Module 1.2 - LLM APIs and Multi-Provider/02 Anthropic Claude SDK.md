# $\Huge\color{#0D47A1}{\textsf{02 — Anthropic Claude SDK}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(90%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 2 of 8** · [← Prev: 01 OpenAI SDK](01%20OpenAI%20SDK%20-%20Chat%20Completions%20and%20Responses.md) · [Phase 1 Index](../README.md) · [Next: 03 Azure OpenAI →](03%20Azure%20OpenAI.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `01`, you wired real OpenAI calls (`AsyncOpenAI`) into your async FastAPI gateway. Yet production AI teams never gamble uptime on a single vendor—**Anthropic's Claude** appears alongside OpenAI in **~90% of AI job postings**, prized for coding, careful instruction following, and a 200K-token context window. Copy-pasting OpenAI code straight onto Anthropic crashes immediately: Claude requires **`max_tokens`**, moves **`system=`** out of `messages`, caps `temperature` at **`1.0`**, mixes **`ThinkingBlock`** items ahead of **`TextBlock`** items, and bills prompt-cache writes at **`1.25×`**!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.3.3` (3 core Claude vs. OpenAI differences), `Module 1.1` (async FastAPI + SSE streaming), and `01 OpenAI SDK`.
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `04 LiteLLM Router` (automatic failover between OpenAI & Claude), `06 Tool Calling`, `Module 1.3 (01)` (Anthropic tool-use structured outputs), and `Phase 4.4` Token Optimisation.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Mastering **`AsyncAnthropic`**, **`.stream()`**, **Extended / Adaptive Thinking**, **Base64 Vision**, **Tool Use**, and **Prompt Caching (~90% read discount)** lets you build resilient multi-provider gateways and slash long-system-prompt bills!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`AsyncAnthropic`** | Anthropic's official **async** Python client (`pip install anthropic`) built for `await` inside FastAPI. |
| $\color{#0D47A1}\mathbf{Messages\space API}$ | Claude's core generation endpoint (`client.messages.create(...)` and `client.messages.stream(...)`). |
| $\color{#0D47A1}\mathbf{Content\space Block}$ | Claude's reply is a **list of typed blocks** (`ThinkingBlock`, `TextBlock`, `ToolUseBlock`), not one flat string. |
| **`stop_reason`** | Why Claude stopped writing: `"end_turn"`, `"max_tokens"` (cut off!), `"stop_sequence"`, or `"tool_use"`. |
| $\color{#4A148C}\mathbf{Extended\space /\space Adaptive\space Thinking}$ | Reasoning modes letting Claude emit internal thinking steps inside a `ThinkingBlock` before answering hard problems. |
| $\color{#00695C}\mathbf{Base64\space Image}$ | Converting raw binary image bytes (`.png`/`.jpg`) into printable ASCII text so they travel cleanly inside JSON. |
| $\color{#2E7D32}\mathbf{Prompt\space Caching}$ | Marking a large, unchanging prompt prefix (`cache_control: {"type": "ephemeral"}`) so repeat calls read it at **~90% off (`0.10×`)**. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Second Specialist With a Stricter Intake Form}}$

Calling Claude uses the exact same core idea as OpenAI—send rules + conversation turns, receive tokens back—except Claude enforces a **slightly stricter intake form** and returns a **stack of labelled index cards**:
1. **Mandatory length cap (`max_tokens`):** You *must* declare up front how long the reply may be.
2. **Dedicated rules box (`system=`):** Standing instructions go in a top-level argument, never mixed into `messages`.
3. **Stack of typed cards (`message.content`):** Instead of one flat string, Claude returns a list of cards—so a hidden thinking card, a text answer card, and a tool-call card stay cleanly separated!

```mermaid
flowchart LR
    IN["📥 Request<br/>system= + max_tokens= (Required!)<br/>+ messages=[...]"] --> CL["🟣 Anthropic Messages API<br/>(AsyncAnthropic)"]
    CL --> BL["🃏 Typed Content Blocks (message.content)<br/>[ThinkingBlock? · TextBlock · ToolUseBlock?]"]
    BL --> STOP["🏷️ message.stop_reason<br/>end_turn | max_tokens | tool_use"]

    style IN fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style CL fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style BL fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style STOP fill:#FFF8E1,stroke:#F57F17,color:#E65100
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Same async LLM concept as OpenAI, three structural differences:** **`max_tokens` is required**, **`system=` sits at top level**, and **replies arrive as a list of typed `content` blocks**!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`AsyncAnthropic`** inside `lifespan`, mastering the **3 differences vs. OpenAI**, filtering **`block.type == "text"`**, streaming cleanly via **`.stream()`** (`text_stream` + `get_final_message()`), and applying **Prompt Caching** on large static prefixes.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Specialized Workloads):** Enabling **Extended / Adaptive Thinking** for hard logic, passing **Base64 Vision blocks**, and wiring native **Anthropic Tool Use** (`input_schema` + `tool_result`).
> * $\color{#757575}\blacktriangleright$ **Reference Only (Rarely Tuned):** `top_k` sampling and custom `stop_sequences`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 Setup and the 3 Key Differences vs. OpenAI}}$ (`🟢 Core`)

Install inside your `.venv` and store `ANTHROPIC_API_KEY=sk-ant-...` in `.env` (`1.1.07`):
```powershell
pip install anthropic httpx python-dotenv
```

```python
import httpx
from dotenv import load_dotenv
from anthropic import AsyncAnthropic

load_dotenv()                                   # Reads ANTHROPIC_API_KEY automatically

# Share ONE client in FastAPI lifespan (1.1.07); set max_retries=0 when LiteLLM/tenacity retries!
client = AsyncAnthropic(
    max_retries=2,
    timeout=httpx.Timeout(30.0, connect=5.0),
)

async def ask_claude(prompt: str) -> str:
    msg = await client.messages.create(
        model="claude-sonnet-4-20250514",       # Always verify current IDs in Anthropic docs
        max_tokens=1024,                        # (1) REQUIRED by Anthropic!
        system="You are a concise AI tutor.",   # (2) Top-level param — NOT in `messages`!
        messages=[{"role": "user", "content": prompt}],
    )
    # (3) Reply is a list of typed blocks — filter cleanly for text!
    return "".join(b.text for b in msg.content if b.type == "text")
```

| $\color{#4A148C}\textsf{\textbf{Feature}}$ | $\color{#2E7D32}\textsf{\textbf{OpenAI Chat Completions (01)}}$ | $\color{#512DA8}\textsf{\textbf{Anthropic Messages API (02)}}$ |
| :--- | :--- | :--- |
| **`max_tokens`** | Optional | **REQUIRED** on every call |
| **System Prompt** | Inside `messages` (`role="developer"` / `"system"`) | **Top-level `system=`** argument |
| **Reply Location** | `resp.choices[0].message.content` (flat `str`) | **`msg.content`** (list of typed blocks) |
| **`temperature` Range** | `0.0` to `2.0` | **`0.0` to `1.0`** *(passing `1.5` raises `400`!)* |

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Parameters, Safe Block Extraction and}}$ `stop_reason` (`🟢 Core`)

```python
async def inspect_claude_reply(prompt: str) -> None:
    msg = await client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        system="Be concise.",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.2,                        # Valid Anthropic range: 0.0 to 1.0!
        # top_p=1.0,                            # Tune temperature OR top_p — never both!
        # top_k=40,                             # Reference only: rarely tuned
        # stop_sequences=["\n\nHuman:"],
    )

    if msg.stop_reason == "max_tokens":         # "end_turn" | "max_tokens" | "stop_sequence" | "tool_use"
        print("[Warning] Reply cut off at max_tokens!")

    reply = "".join(block.text for block in msg.content if block.type == "text")
    print("Reply        :", reply)
    print("Input tokens :", msg.usage.input_tokens)
    print("Output tokens:", msg.usage.output_tokens)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3}}$ `AsyncAnthropic` $\large\color{#BF360C}{\textsf{and Streaming With}}$ `.stream()` (`🟢 Core`)

Anthropic's **`client.messages.stream(...)`** context manager is the cleanest way to plug Claude into FastAPI SSE (`1.1.04`): `stream.text_stream` automatically yields **only visible text deltas** (ignoring `ThinkingBlock` deltas safely!), and **`await stream.get_final_message()`** hands you the complete final `Message` with **both `input_tokens` and `output_tokens`**!

```python
async def stream_claude(prompt: str):
    async with client.messages.stream(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        system="Be concise.",
        messages=[{"role": "user", "content": prompt}],
    ) as stream:
        async for text_chunk in stream.text_stream:
            yield text_chunk                    # Forward straight to FastAPI SSE `data: ...\n\n`!

        final = await stream.get_final_message()
        print(f"\n[Claude Usage] in={final.usage.input_tokens}, out={final.usage.output_tokens}")
```

*(Note: If you ever use low-level `messages.create(..., stream=True)` instead of `.stream()`, always check `if event.type == "content_block_delta" and event.delta.type == "text_delta": yield event.delta.text`—never access `event.delta.text` blindly because `thinking_delta` chunks have no `.text` attribute!)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4 Extended Thinking and Adaptive Thinking}}$ (`🟡 Occasional`)

For hard debugging, math, or architecture trade-offs, Claude can emit internal step-by-step reasoning inside a **`ThinkingBlock`** before writing the final answer:

```python
# Option A — Extended Thinking (classic explicit token budget, e.g. Claude 3.7 / 4.x):
msg = await client.messages.create(
    model="claude-3-7-sonnet-latest",
    max_tokens=4096,                            # MUST be strictly GREATER than budget_tokens!
    thinking={"type": "enabled", "budget_tokens": 2000},
    messages=[{"role": "user", "content": "Compare HNSW vs. IVFFlat memory trade-offs."}],
)

# Option B — 2026 Adaptive Thinking (newer Claude 4.6+ models let Claude size thinking dynamically!):
# msg = await client.messages.create(
#     model="claude-opus-4-6",
#     max_tokens=4096,
#     thinking={"type": "adaptive"},
#     output_config={"effort": "medium"},       # "low" | "medium" | "high"
#     messages=[...],
# )

# ✅ SAFE BLOCK FILTERING (Mandatory whenever thinking is enabled!):
for block in msg.content:
    if block.type == "thinking":
        print("[Hidden Thinking Preview]:", block.thinking[:80], "...")
    elif block.type == "text":
        print("[Final Answer]:", block.text)
```

> [!WARNING]
> ### $\color{#D84315}{\textsf{THINKING BLOCK TRAP:}}$ `message.content[0].text` $\color{#D84315}{\textsf{CRASHES!}}$
> Whenever thinking mode is enabled, **`msg.content[0]` is a `ThinkingBlock` (has `.thinking`, NO `.text`)**, while the actual answer lives in a later `TextBlock`! Calling `msg.content[0].text` immediately crashes with `AttributeError`. Also note: thinking mode requires default `temperature` (passing `temperature=0` raises `400`), and thinking tokens are billed at **output-token prices**!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Vision Inputs (Base64 and URL Image Blocks)}}$ (`🟡 Occasional`)

To send a local chart or scanned page (`.png`/`.jpg`) to Claude, encode its raw bytes as **Base64 text** and place an `"image"` block beside your `"text"` question:

```python
import base64
from pathlib import Path

def encode_image_base64(image_path: str | Path) -> str:
    """Convert raw image bytes into printable ASCII text so they fit inside JSON."""
    return base64.b64encode(Path(image_path).read_bytes()).decode("utf-8")

async def analyze_chart_image(image_path: str) -> str:
    b64_img = encode_image_base64(image_path)
    msg = await client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": [
                {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": b64_img}},
                # Or via public HTTPS URL: {"type": "image", "source": {"type": "url", "url": "https://.../chart.png"}}
                {"type": "text",  "text": "Extract the Q3 revenue figure from this chart."},
            ],
        }],
    )
    return "".join(b.text for b in msg.content if b.type == "text")
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Tool Use With Anthropic (Function Calling Equivalent)}}$ (`🟢 Core`)

> **First time seeing tool calling?** Read [06 Tool and Function Calling](06%20Tool%20and%20Function%20Calling.md) first for the gentle glass-room analogy and handshake loop, then return here for Anthropic's `input_schema` / `tool_result` dialect!

Anthropic follows the exact same tool-calling handshake as OpenAI (`06 Tool Calling`): your code defines schemas using **`input_schema`**, Claude responds with **`stop_reason == "tool_use"`** and a `ToolUseBlock`, **your Python code runs the function**, and you send back a **`tool_result`** block:

```python
async def claude_weather_demo(city_question: str) -> str:
    tools = [{
        "name": "get_weather",
        "description": "Get current weather for a city. Call whenever asked about weather.",
        "input_schema": {                       # Note: Anthropic names this `input_schema`!
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    }]

    resp = await client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        tools=tools,
        messages=[{"role": "user", "content": city_question}],
    )

    if resp.stop_reason == "tool_use":
        call = next(b for b in resp.content if b.type == "tool_use")
        tool_result = f"18C and sunny in {call.input['city']}"   # YOU execute the real function!

        follow_up = await client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=512,
            tools=tools,
            messages=[
                {"role": "user",      "content": city_question},
                {"role": "assistant", "content": resp.content},  # Preserve Claude's tool_use turn!
                {"role": "user",      "content": [
                    {"type": "tool_result", "tool_use_id": call.id, "content": tool_result}
                ]},
            ],
        )
        return "".join(b.text for b in follow_up.content if b.type == "text")

    return "".join(b.text for b in resp.content if b.type == "text")
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.7 System Prompt Caching (90 Percent Read Discount vs. Write Trap)}}$ (`🟢 Core Cost Saver`)

If every user call sends the exact same **long unchanging system manual or policy guide**, mark that static prefix with **`cache_control: {"type": "ephemeral"}`**:

```python
LONG_POLICY_MANUAL = "Company policy details... " * 600   # Must meet minimum cacheable length (~1,024–2,048 tokens!)

async def ask_with_prompt_cache(question: str) -> str:
    msg = await client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=256,
        system=[{
            "type": "text",
            "text": LONG_POLICY_MANUAL,
            "cache_control": {"type": "ephemeral"},       # 5-minute TTL cache!
        }],
        messages=[{"role": "user", "content": question}],
    )
    print("Cache write tokens (1.25x):", msg.usage.cache_creation_input_tokens)
    print("Cache read tokens  (0.10x):", msg.usage.cache_read_input_tokens)
    return "".join(b.text for b in msg.content if b.type == "text")
```

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{THE SILENT 1.25x CACHE-WRITE COST TRAP}}$
> * **Exact Economics:** Writing a cache entry costs **`1.25×`** normal input price (5-minute TTL), while every repeat **cache read** costs **`0.10×`** (**90% discount!**). Two calls within 5 minutes already save money (`1.25 + 0.10 = 1.35×` vs. `2.00×`), and 20 calls slash input spend by **~84%**!
> * **Two Silent Failure Modes:** (1) Tagging a **unique 1-time prompt** charges you **25% MORE** with zero cache hits! (2) Prefixes shorter than the model's minimum threshold (**~1,024–2,048 tokens**) or changing even **1 character** before the marker silently skip caching (`cache_read_input_tokens == 0`)!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Claude Uses Content Blocks}}$
> Returning `content` as a typed list (`thinking`, `text`, `tool_use`) lets one Claude turn cleanly combine internal reasoning, user prose, and parallel tool calls without mixing schemas. Prompt caching saves the already-computed KV prefix state keyed by exact byte prefix, skipping ~90% of input prefill compute on cache hits.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Dual-Vendor Resilience (`04 LiteLLM`):** Knowing both OpenAI (`01`) and Claude (`02`) lets your gateway fail over seamlessly when either vendor hits an outage or `429` spike.
* $\color{#00897B}\bullet$ **Massive Prefill Savings:** Pairing a stable system manual (`1.3.04`) with Anthropic Prompt Caching cuts repeated RAG and agent prefill costs by up to 90%.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Enterprise Azure OpenAI (`AsyncAzureOpenAI`, Entra ID & Content Filters)** → next lesson (`03 Azure OpenAI`)
> * $\color{#0288D1}\bullet$ **Unifying OpenAI + Anthropic + Azure behind one failover router (`LiteLLM`)** → `04 LiteLLM Multi-Provider Router`
> * $\color{#0288D1}\bullet$ **Full multi-round tool loops & forcing Anthropic structured JSON via `instructor`** → `06 Tool Calling` & `Module 1.3 (01)`
> * $\color{#0288D1}\bullet$ **Anthropic Message Batches API (50% async bulk discount)** → `Phase 4` (`4.4.03`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Streaming API** | `🟢 Core (Daily)` | **`client.messages.stream()`** vs. raw `stream=True` | Always prefer **`.stream()`** (`text_stream` skips thinking blocks cleanly + `get_final_message()` gives full `usage`!). |
| **Prompt Caching** | `🟢 Core (Daily)` | Off vs. **`cache_control: ephemeral`** | **On** for repeated static prefixes (`>= 1,024–2,048` tokens, reused `2+` times in 5 min) · **Off** for unique/short prompts (avoids `1.25×` write tax!). |
| **Thinking Mode** | `🟡 Occasional` | Off *(default)* vs. **Extended / Adaptive** | **Off** for fast routine chat/extraction · **On** strictly for tough multi-step logic/code audits where standard passes fail. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`AttributeError: 'ThinkingBlock' object has no attribute 'text'`** | Indexed `msg.content[0].text` or read raw `delta.text` while thinking was on! | Filter **`[b.text for b in msg.content if b.type == "text"]`** and use **`stream.text_stream`**. |
| **Prompt caching INCREASED input spend by 25%!** *(Silent Trap!)* | Marked unique/one-off prompts with `cache_control` (`1.25×` write, `0` reads). | Cache **only** static prefixes reused multiple times within 5 minutes! |
| **`cache_read_input_tokens` stays `0`** *(Silent Trap!)* | Prefix was below ~1,024–2,048 tokens OR mutated 1 character before the marker! | Keep prefix byte-identical and above the model's minimum cache threshold. |
| `TypeError: missing 1 required keyword-only argument: 'max_tokens'` | Omitted mandatory **`max_tokens`** on `.messages.create(...)`. | Always pass explicit `max_tokens` (and ensure `max_tokens > budget_tokens` for Extended Thinking!). |
| `400 BadRequestError` on `temperature` or `role="system"` | Passed `temperature > 1.0` (or custom temp in thinking mode) or put `"system"` in `messages`. | Keep `temperature` in **`0.0–1.0`**, omit during thinking, and pass top-level **`system=`**! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import httpx
from anthropic import AsyncAnthropic

client = AsyncAnthropic(max_retries=2, timeout=httpx.Timeout(30.0, connect=5.0))

# 1. Core async call (max_tokens REQUIRED, system= TOP-LEVEL, safe block filter!):
msg = await client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system="You are concise.",
    messages=[{"role": "user", "content": "..."}],
    temperature=0.2,                            # Range: 0.0 to 1.0
)
reply = "".join(b.text for b in msg.content if b.type == "text")

# 2. Streaming + full usage:
# async with client.messages.stream(...) as s:
#     async for chunk in s.text_stream: yield chunk
#     final = await s.get_final_message()       # final.usage.input_tokens + output_tokens

# 3. Prompt Caching: system=[{"type":"text", "text": BIG_STATIC_TEXT, "cache_control":{"type":"ephemeral"}}]
# 4. Tool Use:       tools=[{"name":..., "input_schema":{...}}] -> stop_reason == "tool_use" -> "tool_result"
```

* $\color{#2E7D32}\bullet$ **3 Differences vs. OpenAI:** `max_tokens` **required** · `system=` **top-level** · **`content`** is a list of typed blocks.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"What are the three code differences between OpenAI and Anthropic—and how do you avoid getting burned by Thinking blocks or Prompt Caching?"* → Anthropic **requires `max_tokens`**, takes **`system=` at top level** (never in `messages`), caps `temperature` at `1.0`, and returns **typed `content` blocks**—so always filter `b.type == "text"` and stream via **`.stream().text_stream`** so `ThinkingBlock` never crashes `.content[0].text`. With **Prompt Caching**, reads get **~90% off (`0.10×`)**, but writes cost **`1.25×`** and require a minimum ~1,024–2,048 token static prefix—so never attach `cache_control` to unique one-off prompts.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Migration & Thinking Trap:** You switch a FastAPI call from OpenAI to Anthropic with Extended Thinking enabled, leaving `"role": "system"` in `messages`, omitting `max_tokens`, and reading `msg.content[0].text`. **Name all three failures that happen immediately!**
2. **Prompt Caching Economics:** A team adds `cache_control: {"type": "ephemeral"}` to a 3,000-token prompt that contains a **unique customer invoice** sent only **once**. Does their bill go up or down—and by roughly how much?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Three Immediate Failures Moving to Anthropic + Thinking}}$
1. **Missing `max_tokens`:** Raises `TypeError` because Anthropic requires `max_tokens` (and `max_tokens > budget_tokens` for Extended Thinking).
2. **`"role": "system"` inside `messages`:** Raises `400 BadRequestError`—Anthropic requires top-level **`system="..."`**.
3. **`msg.content[0].text`:** Crashes with `AttributeError` because with thinking enabled, **`msg.content[0]` is a `ThinkingBlock`** (no `.text`)! Fix: `"".join(b.text for b in msg.content if b.type == "text")`.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Why Caching a Unique One-Off Invoice Loses Money}}$
* $\color{#D32F2F}\bullet$ **Their input bill goes UP by ~25%!** Because creating an ephemeral cache entry costs **`1.25×`** normal input price and that unique invoice is **never read a second time** within the 5-minute TTL, they pay the write surcharge with zero `0.10×` cache reads!
* $\color{#2E7D32}\bullet$ **Fix:** Apply `cache_control` strictly to **shared, static prefixes** (like a 3,000-token system policy manual) reused across multiple calls!

---

🎉 **Lesson Complete!** You now command both **OpenAI (`01`)** and **Anthropic Claude (`02`)**. Next, see how enterprises host OpenAI's models inside their own compliant cloud network with zero static API keys: continue to [03 Azure OpenAI →](03%20Azure%20OpenAI.md)

</details>
