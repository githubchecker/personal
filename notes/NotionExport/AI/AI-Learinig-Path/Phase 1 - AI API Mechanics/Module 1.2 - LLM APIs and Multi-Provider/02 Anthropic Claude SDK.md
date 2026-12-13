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
> In `01`, you upgraded OpenAI calls to async production code. Yet real enterprise AI teams never depend on a single vendor—**Anthropic's Claude** is named alongside OpenAI in **~90% of AI job postings**, prized for coding, long context (`200K+` tokens), and careful instruction following. Copy-pasting OpenAI code straight onto Anthropic breaks immediately because Claude uses a different "intake form," mixes **thinking blocks** ahead of **text blocks**, caps `temperature` at `1.0`, and bills prompt-cache writes at `1.25×`!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.3.3` (3 core Claude vs. OpenAI differences), `Module 1.1` (`Async` FastAPI + streaming), and `01 OpenAI SDK`.
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `04 LiteLLM` (which automatically translates between Claude and OpenAI formats!), `06 Tool Calling`, and `Phase 4.4.03` Token Optimization.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Knowing Claude's **`AsyncAnthropic`** streaming context manager, **Extended / Adaptive Thinking**, **Base64 Vision blocks**, and **Prompt Caching (`~90%` read discount)** lets you build dual-provider gateways with real resilience and massive cost savings!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`AsyncAnthropic`** | The async Anthropic client (`pip install anthropic`) used inside FastAPI for `await`-able Claude calls. |
| **`Messages API`** | Claude's core generation endpoint (`client.messages.create(...)`). |
| $\color{#0D47A1}\mathbf{Content\space Block}$ | Claude's reply is a **list of typed blocks** (e.g., `ThinkingBlock`, `TextBlock`, `ToolUseBlock`) instead of one flat string. |
| **`stop_reason`** | Why Claude stopped writing: `"end_turn"`, `"max_tokens"` (cut off!), `"stop_sequence"`, or `"tool_use"`. |
| $\color{#4A148C}\mathbf{Extended\space /\space Adaptive\space Thinking}$ | Mode letting Claude write hidden step-by-step reasoning inside a `ThinkingBlock` before answering hard problems. |
| $\color{#00695C}\mathbf{Base64\space Image}$ | Converting raw binary image bytes (`.png`/`.jpg`) into safe printable ASCII text letters so they fit inside JSON. |
| $\color{#2E7D32}\mathbf{Prompt\space Caching}$ | Marking a large, unchanging prompt prefix (`cache_control: ephemeral`) so repeat calls read it at **~90% off (`0.1×`)**. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain-English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Calling a Second Expert With a Slightly Different Intake Form}}$

Calling Claude uses the exact same core idea as calling OpenAI—send instructions + conversation turns, get text back—except Claude hands you a **slightly stricter intake form** and returns a **stack of labelled cards**:
1. **Strict length cap (`max_tokens`):** You *must* declare up front how long the answer is allowed to be.
2. **Separate rules box (`system=`):** Standing rules go in a dedicated top-level box, not mixed into the chat transcript.
3. **Stack of cards (`message.content`):** Instead of handing you one bare string, Claude hands you a list of cards—so a thinking card, a text answer card, and a tool-request card can arrive cleanly in one reply!

```mermaid
flowchart LR
    IN["📥 Request<br/>system= + max_tokens= (Required!)<br/>+ messages=[...]"] --> CL["🟣 Anthropic Messages API"]
    CL --> BL["🃏 List of Content Blocks (message.content)<br/>[ThinkingBlock? · TextBlock · ToolUseBlock?]"]
    BL --> STOP["🏷️ message.stop_reason<br/>end_turn | max_tokens | tool_use"]

    style IN fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style CL fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style BL fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style STOP fill:#FFF8E1,stroke:#F57F17,color:#E65100
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Same core LLM concept as OpenAI, three structural differences:** **`max_tokens` is required**, **`system=` sits at top level**, and **replies arrive as a list of typed `content` blocks**!

**The Old / Painful Way (Raw HTTP):** Without the SDK, you manually set `x-api-key` and `anthropic-version` headers on `POST /v1/messages` and parse mixed block arrays from raw JSON dictionaries by hand.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`AsyncAnthropic`**, remembering the **3 SDK shape differences**, streaming via **`client.messages.stream(...)`**, filtering `b.type == "text"` safely, and caching large static prefixes (`cache_control`).
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Specialized Tasks):** Enabling **Extended / Adaptive Thinking** for tough multi-step logic, passing **Base64 Vision blocks**, and handling `stop_reason == "tool_use"`.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Rarely Tuned):** `top_k` sampling and custom `stop_sequences`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 Setup and the 3 Key Differences vs. OpenAI}}$ (`🟢 Core`)

```powershell
pip install anthropic python-dotenv
```
Put `ANTHROPIC_API_KEY=sk-ant-...` in your `.env` file (`01` / `Phase 0.1` Lesson 15):

```python
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()
client = Anthropic()                               # Reads ANTHROPIC_API_KEY from env automatically

message = client.messages.create(
    model="claude-sonnet-4-20250514",              # Always verify current model IDs in Anthropic docs
    max_tokens=1024,                               # (1) REQUIRED by Anthropic!
    system="You are a concise AI tutor.",          # (2) Top-level argument — NOT a message!
    messages=[
        {"role": "user", "content": "Explain what an API is in one sentence."}
    ],
)

print(message.content[0].text)                     # (3) Reply is a LIST of blocks!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Full Parameters, Reading Blocks and}}$ `stop_reason` (`🟢 Core`)

```python
message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system="You are concise.",
    messages=[{"role": "user", "content": "Name 3 AI architectures."}],
    temperature=0.2,            # NOTE: Anthropic valid range is 0.0 to 1.0 (NOT 2.0 like OpenAI!)
    top_p=1.0,                  # Tune temperature OR top_p — never both!
    # top_k=40,                 # Optional (reference only): cap candidate pool at top K tokens
    # stop_sequences=["\n\nHuman:"],
)

# Inspect stop_reason + usage:
print("Stop reason  :", message.stop_reason)    # "end_turn" | "max_tokens" | "stop_sequence" | "tool_use"
print("Input tokens :", message.usage.input_tokens)
print("Output tokens:", message.usage.output_tokens)

# Safe text extraction (never crashes even if ThinkingBlock or ToolUseBlock came first!):
text_parts = [block.text for block in message.content if block.type == "text"]
print("\n".join(text_parts))
```

* If `message.stop_reason == "max_tokens"`, Claude hit your ceiling and chopped the reply short—raise `max_tokens`!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3}}$ `AsyncAnthropic` $\large\color{#BF360C}{\textsf{and Streaming With}}$ `.stream()` (`🟢 Core`)

Inside FastAPI (`Module 1.1`), always use **`AsyncAnthropic`** and its convenient **`.stream()`** context manager (which yields clean text strings via `stream.text_stream` AND builds the complete `final` message with exact `usage` counts at the end!):

```python
from anthropic import AsyncAnthropic

async_client = AsyncAnthropic()                    # Share via FastAPI `lifespan` (1.1.07)!

async def stream_claude(prompt: str):
    async with async_client.messages.stream(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        system="Be concise.",
        messages=[{"role": "user", "content": prompt}],
    ) as stream:
        async for text_chunk in stream.text_stream:
            yield text_chunk                       # Forward straight as SSE `data: {text_chunk}\n\n`!
        final = await stream.get_final_message()   # Full Message with final input/output token counts!
        print(f"\n[Claude Usage] in={final.usage.input_tokens}, out={final.usage.output_tokens}")
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4 Extended and Adaptive Thinking (Deep Reasoning)}}$ (`🟡 Occasional`)

For hard math, architecture debugging, or multi-step planning, Claude can write internal reasoning steps before answering:

```python
# Option A (Classic Extended Thinking — e.g., Claude 3.7 / 4.5 models):
msg = client.messages.create(
    model="claude-3-7-sonnet-latest",
    max_tokens=4096,                               # MUST be strictly GREATER than budget_tokens!
    thinking={"type": "enabled", "budget_tokens": 2000},
    messages=[{"role": "user", "content": "Compare HNSW vs. IVFFlat memory trade-offs."}],
)

# Option B (2026 Adaptive Thinking — newer Claude 4.6+ models deprecate fixed budget_tokens!):
# msg = client.messages.create(
#     model="claude-opus-4-6",
#     max_tokens=4096,
#     thinking={"type": "adaptive"},
#     output_config={"effort": "medium"},          # "low" | "medium" | "high"
#     messages=[...],
# )

# ✅ SAFE BLOCK FILTERING (CRITICAL!):
# When thinking is ON, msg.content[0] is a ThinkingBlock (has `.thinking`, NO `.text`!)
for block in msg.content:
    if block.type == "thinking":
        print("[Hidden Reasoning Preview]:", block.thinking[:80], "...")
    elif block.type == "text":
        print("[Final Answer]:", block.text)
```

> [!WARNING]
> ### $\color{#D84315}{\textsf{THINKING BLOCK TRAP: message.content[0].text CRASHES!}}$
> Whenever thinking is enabled, **`message.content[0]` is a `ThinkingBlock`, NOT a `TextBlock`!** Calling `message.content[0].text` raises `AttributeError: 'ThinkingBlock' object has no attribute 'text'`! Always filter by **`block.type == "text"`**! *(Also note: thinking mode requires default `temperature`—passing `temperature=0` raises a `400` error!)*

* **Thinking On vs. Off:** Turn **On** strictly for tough multi-step analysis where standard single-pass answers fail (remember: you pay output-token prices for thinking tokens too!); keep **Off** for simple chat/extraction!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Vision Inputs (Base64 Helper and URL Blocks)}}$ (`🟡 Occasional`)

To send a local image (`.png` / `.jpg` / scanned chart) to Claude, convert its raw file bytes into **Base64 text** and pass an `"image"` block alongside `"text"`:

```python
import base64
from pathlib import Path

def encode_image_base64(image_path: str | Path) -> str:
    """Turn raw image bytes into printable ASCII text so they fit inside JSON."""
    raw_bytes = Path(image_path).read_bytes()
    return base64.b64encode(raw_bytes).decode("utf-8")

# b64_img = encode_image_base64("q3_chart.png")
# vision_msg = client.messages.create(
#     model="claude-sonnet-4-20250514",
#     max_tokens=512,
#     messages=[{"role": "user", "content": [
#         {"type": "text", "text": "Extract the Q3 revenue figure from this chart."},
#         {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": b64_img}},
#         # Or via public HTTPS URL: {"type": "image", "source": {"type": "url", "url": "https://.../chart.png"}}
#     ]}],
# )
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Tool Use Preview (Claude Block Format)}}$ (`🟡 Occasional`)

Claude uses the exact same tool-calling handshake as OpenAI—your code defines the schema, Claude returns a request (`stop_reason == "tool_use"`), **your code runs the function**, and you send back a `tool_result` block *(full multi-round tool loops covered in `Lesson 06`)*:

```python
resp = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=[{
        "name": "get_weather",
        "description": "Get weather for a city.",
        "input_schema": {                          # Note: Anthropic names this `input_schema`!
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    }],
    messages=[{"role": "user", "content": "Weather in Paris?"}],
)

if resp.stop_reason == "tool_use":
    call = next(b for b in resp.content if b.type == "tool_use")
    result = f"18C and sunny in {call.input['city']}"   # YOU execute the function!
    follow = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        messages=[
            {"role": "user", "content": "Weather in Paris?"},
            {"role": "assistant", "content": resp.content},
            {"role": "user", "content": [
                {"type": "tool_result", "tool_use_id": call.id, "content": result}
            ]},
        ],
    )
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.7 Prompt Caching (90 Percent Read Discount vs. Write Trap)}}$ (`🟢 Core Cost Saver`)

If every user call sends the exact same **4,000-token system manual or few-shot guide**, mark that unchanging prefix with **`cache_control: {"type": "ephemeral"}`**:

```python
LONG_POLICY_MANUAL = "..." * 1000   # Must meet minimum cacheable length (~1,024–2,048 tokens!)

cached_msg = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=256,
    # Option 1: Mark a big system block (also supports top-level `cache_control={"type": "ephemeral"}`!)
    system=[{
        "type": "text",
        "text": LONG_POLICY_MANUAL,
        "cache_control": {"type": "ephemeral"},
    }],
    messages=[{"role": "user", "content": "What is our travel reimbursement limit?"}],
)

# Inspect exact cache hit metrics:
print("Cache write tokens (1.25x):", cached_msg.usage.cache_creation_input_tokens)
print("Cache read tokens  (0.10x):", cached_msg.usage.cache_read_input_tokens)
```

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{THE SILENT 1.25× CACHE-WRITE COST TRAP}}$
> * **Write premium:** Creating a cache entry costs **`1.25×`** normal input price (125%) for a 5-minute TTL, while cache **reads** cost only **`0.10×`** (**90% discount!**).
> * **Two silent traps:** (1) Slapping `cache_control` onto a **1-time unique prompt** charges you **25% MORE** with zero savings! (2) Prompts shorter than the model's minimum threshold (**~1,024–2,048 tokens**) silently **skip caching completely** (`cache_read_input_tokens == 0`), and changing even **one character** before the marker invalidates the cache!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Claude Uses Content Blocks}}$
> Returning `content` as a list of typed blocks (`thinking`, `text`, `tool_use`) lets one single Claude turn seamlessly stream reasoning, explanatory prose, and parallel tool calls in exact order without mixing formats. Prompt caching stores the already-processed KV prefix state on Anthropic's servers keyed by exact byte prefix, skipping 90% of input prefill compute on cache hits.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Multi-Provider Resilience (`04 LiteLLM`):** Knowing both OpenAI and Claude means an OpenAI `429` or outage never takes your FastAPI gateway offline.
* $\color{#00897B}\bullet$ **90% Prefill Savings (`Prompt Caching`):** Caching big static system manuals or document contexts cuts both latency and token spend dramatically across multi-turn chats and RAG agents (`Phase 2–3`).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Enterprise Azure OpenAI (`AzureOpenAI`, Entra ID & Content Filters)** → next lesson (`03 Azure OpenAI`)
> * $\color{#0288D1}\bullet$ **Unifying OpenAI + Anthropic behind one OpenAI-format router (`LiteLLM`)** → `04 LiteLLM Multi-Provider Router`
> * $\color{#0288D1}\bullet$ **Full multi-round tool loops & JSON schema validation** → `06 Tool and Function Calling`
> * $\color{#0288D1}\bullet$ **Anthropic structured outputs via tool-use** → `Module 1.3 (01)`
> * $\color{#0288D1}\bullet$ **Anthropic Message Batches API (50% async bulk discount)** → `Phase 4` (`4.4.03`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Feature}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :--- | :--- |
| **Provider Pick** | **Claude** vs. **OpenAI** | **Claude** for strong coding/prose, 200K context, or cross-provider failover · **OpenAI** for Responses API state & ecosystem. Production gateways support **both (`Lesson 04`)**! |
| **Thinking Mode** | Off *(default)* vs. **Extended / Adaptive** | **Off** for everyday fast chat/extraction · **On** for hard multi-step logic/code audits (pay thinking tokens!). |
| **Prompt Caching** | Off vs. **`cache_control: ephemeral`** | **On** when reusing a **>1,024–2,048-token** static prefix across many calls (**90% off reads**) · **Off** on short/unique prompts (avoids `1.25×` write tax!). |
| **Streaming** | `stream=True` vs. **`client.messages.stream()`** | Always prefer **`.stream()` context manager** (`text_stream` + `get_final_message()` captures final usage cleanly!). |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`AttributeError: 'ThinkingBlock' object has no attribute 'text'`** | Accessed `msg.content[0].text` while Thinking mode was enabled! | Filter blocks safely: **`[b.text for b in msg.content if b.type == "text"]`**. |
| **Prompt caching actually INCREASED input bill by 25%!** *(Silent Trap!)* | Marked unique/one-off prompts with `cache_control` (`1.25×` write price, 0 reads!). | Cache **only** large static prefixes (`>= 1,024–2,048` tokens) reused across multiple calls! |
| **`cache_read_input_tokens` stays `0` on repeats** *(Silent Trap!)* | Prefix was below minimum cacheable tokens, or changed 1 character before the marker! | Put unchanging rules first, keep length above model threshold. |
| `TypeError: Messages.create() missing 1 required keyword-only argument: 'max_tokens'` | Copied OpenAI call omitting **`max_tokens`**. | Always pass `max_tokens=...` to Anthropic! |
| `BadRequestError: temperature must be <= 1.0` | Passed OpenAI-style `temperature=1.5` (or custom temp with thinking enabled). | Keep Anthropic `temperature` within **`0.0–1.0`** (and omit during thinking mode). |
| System instructions ignored / `400` role error | Placed `{"role": "system", ...}` inside `messages`. | Move instructions to the top-level **`system=`** parameter! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from anthropic import AsyncAnthropic

client = AsyncAnthropic()
msg = await client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,                               # 1. REQUIRED!
    system="You are concise.",                     # 2. Top-level (NOT in messages!)
    messages=[{"role": "user", "content": "..."}],
    temperature=0.2,                               # Range: 0.0 to 1.0
)
reply = "".join(b.text for b in msg.content if b.type == "text")   # 3. Safe block extraction!

# Stream:   async with client.messages.stream(...) as s: async for t in s.text_stream: ...
# Caching:  system=[{"type":"text", "text": BIG_TEXT, "cache_control":{"type":"ephemeral"}}]
# Tools:    input_schema={...} -> check msg.stop_reason == "tool_use"
```

* $\color{#2E7D32}\bullet$ **3 Differences vs. OpenAI:** `max_tokens` **required** · `system=` **top-level** · reply is **typed `content` blocks**.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"What are the three main differences between the OpenAI and Anthropic SDKs—and when does Anthropic Prompt Caching lose money instead of saving it?"* → Same messages concept, except Anthropic **requires `max_tokens`**, takes **`system=` at top level** rather than inside `messages`, and returns a **list of typed `content` blocks** (always filter `b.type == "text"` so Thinking or ToolUse blocks don't crash `.content[0].text`!). Prompt caching saves **~90%** on repeat reads (`0.1×`), **but costs `1.25×` on cache writes**—so caching unique, non-repeated prompts actually costs 25% more, and prefixes under ~1,024–2,048 tokens silently skip caching.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Migration Check:** You copy a working OpenAI call into `Anthropic().messages.create(...)`, passing `system` inside `messages`, omitting `max_tokens`, and reading `resp.choices[0].message.content`. **Name the three things that break!**
2. **Thinking-Mode Bug Spotter:** After enabling Claude's thinking mode, your code runs `reply = msg.content[0].text` and crashes with `AttributeError`. **Why did it crash, and what safe 1-liner fixes it?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Three Breaking Differences Moving From OpenAI to Anthropic}}$
1. **Missing `max_tokens`:** Anthropic requires `max_tokens=` on every `.messages.create()` call—omitting it immediately fails.
2. **`system` inside `messages`:** Anthropic rejects `"role": "system"` inside `messages`; standing instructions must be passed as the top-level **`system=`** argument.
3. **Wrong reply accessor:** Anthropic has no `.choices[0].message.content`—output lives in the list **`msg.content`** of typed blocks!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Fixing the ThinkingBlock Crash}}$
* $\color{#D32F2F}\bullet$ When thinking mode is enabled, **`msg.content[0]` is a `ThinkingBlock`** (which has `.thinking`, not `.text`), while the actual answer sits in a later `TextBlock`!
* $\color{#2E7D32}\bullet$ **Safe 1-liner fix:**
  ```python
  reply = "".join(b.text for b in msg.content if b.type == "text")
  ```

---

🎉 **Lesson Complete!** You now speak both **OpenAI** (`01`) and **Anthropic Claude** (`02`). Next, how do large enterprises run OpenAI's models *inside their own compliant cloud network with zero API keys in code*? Continue to [03 Azure OpenAI →](03%20Azure%20OpenAI.md)

</details>
