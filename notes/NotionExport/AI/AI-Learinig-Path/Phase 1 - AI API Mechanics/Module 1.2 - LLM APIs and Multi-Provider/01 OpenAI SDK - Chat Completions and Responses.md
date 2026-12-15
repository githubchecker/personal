# $\Huge\color{#0D47A1}{\textsf{01 — OpenAI SDK: Chat Completions and Responses API}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(90%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 1 of 8** · [← Prev: 1.1 Milestone — Streaming AI Gateway](../Module%201.1%20-%20AI%20Service%20Layer/11%20Milestone%20-%20Streaming%20AI%20Gateway.md) · [Phase 1 Index](../README.md) · [Next: 02 Anthropic Claude SDK →](02%20Anthropic%20Claude%20SDK.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `1.1.11 Milestone`, you built a tested, rate-limited, Dockerized FastAPI Streaming AI Gateway—powered by a **mock** LLM (`MockStreamingLLM`). Now you need to plug in real OpenAI models! Engineers immediately hit five production traps here: OpenAI exposes **two** distinct APIs (**Responses API** vs. **Chat Completions**) with slightly different parameter names (`text_format` vs. `response_format`), synchronous calls freeze your entire FastAPI event loop, streaming drops billing `usage` unless configured properly, reasoning models (`o3`) reject `temperature=0`, and running 50,000 bulk prompts in real time wastes half your budget!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.3.1` (Tokenomics), `0.3.3` (basic sync OpenAI call), and `Module 1.1` (`async def`, `lifespan`, `tenacity` retries, SSE `StreamingResponse`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `02 Anthropic Claude SDK`, `03 Azure OpenAI`, `04 LiteLLM Router` (which normalizes 100+ providers to Chat Completions format), `06 Tool Calling`, and `Module 1.3` Structured Outputs.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** The OpenAI Python SDK appears in **~90% of AI engineer job postings**. Mastering **`AsyncOpenAI`**, **Responses API vs. Chat Completions**, **crash-free streaming with exact `usage`**, **`o3` rules**, and the **50%-off Batch API** is core daily skill.

> **Model Currency Note:** Model IDs evolve quickly (`gpt-4.1`, `gpt-4o-mini`, `o3-mini` are solid Road Map examples—always verify live IDs in OpenAI's docs and keep your active model name in `.env`!).

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`AsyncOpenAI`** | OpenAI's official **async** Python client (`pip install openai`)—built for `await` inside FastAPI so slow calls never block your event loop. |
| $\color{#0D47A1}\mathbf{Responses\space API}$ | OpenAI's primary modern endpoint (`client.responses.create`) with `instructions=`, `.output_text`, native multimodal blocks, and optional server state. |
| $\color{#00695C}\mathbf{Chat\space Completions\space API}$ | OpenAI's classic `messages`-based endpoint (`client.chat.completions.create`)—still supported and copied by Azure, Ollama, vLLM, and LiteLLM. |
| **`previous_response_id`** | A Responses API parameter letting OpenAI remember earlier turns server-side (`store=False` turns retention off for strict privacy). |
| **`stream_options`** | Chat Completions flag `{"include_usage": True}` that appends one final usage chunk at the end of a stream for accurate billing. |
| **`finish_reason`** | Tells you *why* generation stopped: `"stop"` (finished naturally), `"length"` (cut off at token cap!), or `"tool_calls"`. |
| $\color{#E65100}\mathbf{Reasoning\space Models\space (o3)}$ | OpenAI's deep-thinking models (`o3`, `o3-mini`)—ignore/reject custom `temperature` and bill hidden thinking tokens inside output caps. |
| $\color{#2E7D32}\mathbf{Batch\space API\space (JSONL)}$ | Uploading a file with one JSON request per line (**JSONL**) for async processing within 24 hours at **~50% lower cost**. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Two Phone Lines to the Exact Same Expert}}$

Swapping `MockStreamingLLM` (`1.1.11`) for OpenAI's real SDK plugs your FastAPI gateway into live GPU clusters—and OpenAI gives you **two phone lines** to reach the exact same models:
* **Responses API (`client.responses.create`):** The newer **smart line**—cleanest inputs (`instructions` + `input`), direct `.output_text` reply, built-in `usage` on streamed completion, and an optional server-side notepad (`previous_response_id`).
* **Chat Completions (`client.chat.completions.create`):** The **universal classic line**—you manage the `messages` transcript yourself, and nearly every other provider (Azure OpenAI, Ollama, vLLM, LiteLLM) speaks this exact wire format!

```mermaid
flowchart LR
    GW["🚀 FastAPI Gateway<br/>(Shared AsyncOpenAI in lifespan)"] --> PICK{"Which OpenAI Endpoint?"}
    PICK -->|"OpenAI-Native Apps"| RESP["✨ Responses API<br/>responses.create(instructions, input)<br/>→ resp.output_text"]
    PICK -->|"Portable Across Vendors"| CHAT["🌐 Chat Completions<br/>chat.completions.create(messages)<br/>→ c.choices[0].message.content"]

    style GW fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style PICK fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style RESP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style CHAT fill:#EDE7F6,stroke:#512DA8,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Both endpoints talk to the **exact same models**. Pick **Responses API** for clean OpenAI-native apps; pick **Chat Completions** whenever cross-provider portability (`LiteLLM`, `Ollama`, `Azure`) is your priority!

**The Old / Painful Way (Raw `requests`):** Posting raw JSON with `requests.post("https://api.openai.com/v1/responses", ...)` forces you to hand-parse nested JSON dictionaries, manage TLS pooling manually, and write raw SSE line parsers from scratch.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Sharing one **`AsyncOpenAI`** client via `lifespan`, choosing **Responses API vs. Chat Completions**, streaming deltas cleanly **with exact token usage**, setting `store=False` for private prompts, handling **`o3` parameter limits**, and catching typed SDK errors.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Cost & Vision):** Sending multimodal **`input_image`** blocks, chaining server-side threads via `previous_response_id`, and saving ~50% on overnight bulk work with the **Batch API**.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Niche / Legacy):** Sync `OpenAI()` (only for tiny CLI scripts), `seed` (best-effort repeatability), `stop` sequences, and deprecated `functions=` (replaced by `tools=`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.1 Setup and Sharing One}}$ `AsyncOpenAI` $\large\color{#BF360C}{\textsf{Client}}$ (`🟢 Core`)

Install inside your activated `.venv` and store `OPENAI_API_KEY=sk-...` in `.env` (`1.1.07`):
```powershell
pip install openai httpx python-dotenv
```

```python
import httpx
from dotenv import load_dotenv
from openai import AsyncOpenAI

load_dotenv()                                   # Reads OPENAI_API_KEY automatically

# Create ONCE inside FastAPI lifespan (1.1.07) — reuses warm TLS sockets across requests!
# Set max_retries=0 whenever tenacity (1.1.03) or LiteLLM Router (1.2.04) owns retries!
client = AsyncOpenAI(
    max_retries=2,                              # Default=2 (3 total tries); set 0 if outer retry exists!
    timeout=httpx.Timeout(30.0, connect=5.0),   # Explicit connect + read timeouts
)
# On FastAPI shutdown: await client.close()
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.2 The Responses API (Primary OpenAI Interface)}}$ (`🟢 Core`)

```python
from pydantic import BaseModel

async def ask_responses(prompt: str) -> tuple[str, int]:
    resp = await client.responses.create(
        model="gpt-4.1",                        # Or "gpt-4o-mini" for fast, low-cost tasks
        instructions="You are a concise AI tutor.",
        input=prompt,
        temperature=0.2,                        # 0.0 (repeatable) ... 2.0 (very creative)
        max_output_tokens=200,                  # Hard output cap (cost & latency brake!)
        store=False,                            # Privacy: don't retain prompt on OpenAI servers
    )
    return resp.output_text, resp.usage.total_tokens

# 1. Native Structured Outputs on Responses API (NOTE param name: `text_format=`!)
class UserProfile(BaseModel):
    name: str
    age: int

async def parse_profile_responses(text: str) -> UserProfile:
    parsed = await client.responses.parse(
        model="gpt-4o-mini",
        instructions="Extract the user's name and age.",
        input=text,
        text_format=UserProfile,                # ✅ Responses API uses `text_format=` (NOT response_format!)
        temperature=0,
        store=False,
    )
    return parsed.output_parsed                 # Validated `UserProfile` instance!

# 2. Multimodal Vision Input (image URL or `data:image/png;base64,...`):
# vision = await client.responses.create(
#     model="gpt-4.1",
#     input=[{"role": "user", "content": [
#         {"type": "input_text",  "text": "What Q3 trend does this chart show?"},
#         {"type": "input_image", "image_url": "https://example.com/chart.png"},
#     ]}],
# )

# 3. Optional Server-Side Thread Memory (requires store=True):
# turn2 = await client.responses.create(model="gpt-4.1", previous_response_id=resp.id, input="Give an example.")
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.3 The Chat Completions API (Universal Portable Format)}}$ (`🟢 Core`)

Still fully supported—and the **exact format spoken by Azure OpenAI (`03`), LiteLLM (`04`), Ollama (`05`), and vLLM (`07`)**:

```python
async def ask_chat_completions(prompt: str) -> tuple[str, int]:
    comp = await client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "developer", "content": "You are a concise AI tutor."},  # "developer" = modern "system"
            {"role": "user",      "content": prompt},
        ],
        temperature=0.2,
        max_tokens=200,                         # NOTE name: `max_tokens` (vs `max_output_tokens`!)
        seed=42,                                # Best-effort repeatability
    )
    choice = comp.choices[0]
    if choice.finish_reason == "length":        # Catch silent truncation at max_tokens!
        print("[Warning] Reply truncated at max_tokens!")
    return choice.message.content or "", comp.usage.total_tokens

# Native Structured Outputs on Chat Completions uses `response_format=`:
# parsed = await client.chat.completions.parse(model="gpt-4o-mini", messages=[...], response_format=UserProfile)
# profile = parsed.choices[0].message.parsed
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.4 Streaming Tokens Live and Tracking Exact Usage}}$ (`🟢 Core`)

Notice the **two critical streaming differences** between Responses API and Chat Completions so you never crash or miss billing tokens:

```python
# 1. Responses API streaming (NO stream_options needed — usage arrives natively on response.completed!)
async def stream_responses(prompt: str):
    stream = await client.responses.create(
        model="gpt-4o-mini",
        input=prompt,
        stream=True,                            # Do NOT pass stream_options= here (Raises TypeError!)
    )
    async for event in stream:
        if event.type == "response.output_text.delta":   # Safely ignores non-text metadata events!
            yield event.delta
        elif event.type == "response.completed":
            usage = event.response.usage                 # Exact input + output + total tokens!
            print(f"\n[Responses Usage] total={usage.total_tokens}")

# 2. Chat Completions streaming (MUST pass stream_options AND guard for empty trailing `chunk.choices`!)
async def stream_chat_completions(messages: list[dict]):
    stream = await client.chat.completions.create(
        model="gpt-4o-mini",
        messages=messages,
        stream=True,
        stream_options={"include_usage": True},          # REQUIRED for usage during Chat Completions stream!
    )
    async for chunk in stream:
        # ✅ CRITICAL GUARD: the final usage chunk has `chunk.choices == []` (empty list)!
        if chunk.choices and chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content
        if chunk.usage:                                  # Arrives on that trailing chunk!
            print(f"\n[Chat Completions Usage] total={chunk.usage.total_tokens}")
```

```diff
- ❌ TWO CRASHING STREAMING BUGS:
- # Bug 1: Passing Chat Completions `stream_options` to `responses.create(...)` -> TypeError!
- # Bug 2: Reading `chunk.choices[0]` unconditionally with `include_usage=True` -> IndexError on final chunk!

+ ✅ CRASH-FREE STREAMING + EXACT BILLING:
+ # Responses API:    no stream_options; read `event.response.usage` on `event.type == "response.completed"`
+ # Chat Completions: `stream_options={"include_usage": True}` + guard `if chunk.choices:` before `[0]`!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.5 Reasoning Models (o3 and o3-mini) Parameter Rules}}$ (`🟡 Occasional`)

Dedicated reasoning models (`o3`, `o3-mini`) spend hidden thinking tokens before writing visible text (`0.0.12`, `1.3.04`) and reject classic sampling dials:
* **Omit `temperature` and `top_p`** (passing `temperature=0` raises `400 BadRequestError`!).
* Use **`max_completion_tokens`** (Chat Completions) or **`max_output_tokens`** (Responses API) with generous headroom (`2048–8192`) so hidden thinking tokens don't starve visible output!
* Control depth with **`reasoning_effort="low" | "medium" | "high"`** (Chat Completions) or **`reasoning={"effort": "medium"}`** (Responses API).

```python
async def ask_reasoning(prompt: str) -> str:
    comp = await client.chat.completions.create(
        model="o3-mini",
        messages=[{"role": "user", "content": prompt}],
        max_completion_tokens=4096,             # Covers hidden thinking + visible answer!
        reasoning_effort="medium",              # Omit `temperature`!
    )
    return comp.choices[0].message.content or ""
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.6 The Batch API (50 Percent Cost Reduction for Bulk Jobs)}}$ (`🟡 Occasional`)

Processing 50,000 support tickets or product descriptions overnight? Upload a **JSONL** file (one JSON request per line) to the **Batch API** for ~24-hour asynchronous execution at **~50% lower cost** with separate high rate limits:

```python
import json
from openai import OpenAI

sync_client = OpenAI()

# 1. Write bulk requests into a .jsonl file (1 complete JSON object per line)
rows = [
    {
        "custom_id": f"ticket-{i}",
        "method": "POST",
        "url": "/v1/chat/completions",
        "body": {"model": "gpt-4o-mini", "messages": [{"role": "user", "content": f"Classify #{i}"}]},
    }
    for i in range(1, 4)
]
with open("bulk_jobs.jsonl", "w", encoding="utf-8") as f:
    for row in rows:
        f.write(json.dumps(row) + "\n")

# 2. Upload file and submit 50%-off async batch job (poll batch.status later!)
with open("bulk_jobs.jsonl", "rb") as f:
    uploaded = sync_client.files.create(file=f, purpose="batch")

batch = sync_client.batches.create(
    input_file_id=uploaded.id,
    endpoint="/v1/chat/completions",
    completion_window="24h",
)
print("Batch ID:", batch.id, "| Status:", batch.status)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.7 Built-In SDK Retries and Typed Errors}}$ (`🟢 Core`)

```python
import openai

try:
    reply, tokens = await ask_responses("Hello!")
except openai.RateLimitError:                   # HTTP 429 -> route to backup provider (Lesson 04!)
    pass
except openai.APITimeoutError:                  # Exceeded httpx timeout -> return clean 504/503 (1.1.03)
    pass
except openai.AuthenticationError:              # HTTP 401 -> bad/missing OPENAI_API_KEY
    pass
except openai.APIStatusError as err:            # Any other HTTP 4xx/5xx error
    print("Provider HTTP status:", err.status_code)
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: What the SDK Manages for You}}$
> Every `.create()` / `.parse()` call validates arguments, serializes JSON, attaches `Authorization: Bearer <key>`, sends requests through an internal pooled **`httpx`** client (reusing warm TCP/TLS connections), deserializes responses into typed **Pydantic models**, and switches cleanly into an async SSE parser when `stream=True`.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Drop-In Upgrade for `1.1.11 Milestone`:** Replace `MockStreamingLLM.stream_reply()` with `stream_responses()` inside `lifespan`—your FastAPI SSE gateway immediately streams real OpenAI tokens with exact per-user billing!
* $\color{#00897B}\bullet$ **Half-Price Nightly Workloads:** Real teams run interactive user chat via `AsyncOpenAI` + streaming while sending overnight bulk classification/evals through the **Batch API (50% off)**.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Anthropic Claude (`AsyncAnthropic`, Thinking blocks, Vision & Prompt Caching)** → next lesson (`02 Anthropic Claude SDK`)
> * $\color{#0288D1}\bullet$ **Azure OpenAI (`AsyncAzureOpenAI`, deployments & Entra ID)** → `03 Azure OpenAI`
> * $\color{#0288D1}\bullet$ **Multi-provider failover routing (`LiteLLM`)** → `04 LiteLLM Multi-Provider Router`
> * $\color{#0288D1}\bullet$ **Full multi-round tool loops & multi-provider `instructor` structured outputs** → `06 Tool Calling` & `Module 1.3 (01)`
> * $\color{#0288D1}\bullet$ **OpenAI Embeddings API (`embeddings.create`) & Vector Search** → `Phase 2` (`2.1.04`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **API Surface** | `🟢 Core (Daily)` | **Responses API** vs. **Chat Completions** | **Responses API** for new OpenAI-native apps (`.output_text`, `text_format=`, native streaming usage) · **Chat Completions** for cross-provider portability (`LiteLLM`, `Azure`, `Ollama`). |
| **Client Class** | `🟢 Core (Daily)` | **`AsyncOpenAI`** vs. `OpenAI` | Always **`AsyncOpenAI`** inside FastAPI (`await`); sync `OpenAI` only for short batch/CLI scripts. |
| **Execution Tier** | `🟡 Occasional` | **Real-Time API** vs. **Batch API** | **Real-Time** for interactive UX · **Batch API (JSONL)** for non-urgent bulk jobs (~24h turnaround, **~50% cheaper**!). |
| **Retry Owner** | `🟢 Core (Daily)` | SDK `max_retries=2` vs. **`max_retries=0`** | Keep default `2` when calling OpenAI directly; set **`max_retries=0`** whenever `tenacity` or LiteLLM Router owns retries (`1.1.03`)! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`TypeError: unexpected keyword argument 'response_format'` / `'stream_options'`** | Passed Chat Completions parameters into `client.responses.parse()` or `responses.create()`! | Responses API uses **`text_format=`** and returns `event.response.usage` natively (no `stream_options`!). |
| **`IndexError: list index out of range` at end of Chat Completions stream** | Accessed `chunk.choices[0]` unconditionally when `include_usage=True` sent a final chunk with `choices == []`! | Guard with **`if chunk.choices and chunk.choices[0].delta.content:`** and check `if chunk.usage:` separately! |
| **Streamed Chat Completions log `0` tokens everywhere!** *(Silent Trap!)* | Omitted `stream_options={"include_usage": True}` on `stream=True`. | Always pass `stream_options={"include_usage": True}` on Chat Completions streams. |
| **`400 BadRequestError` on `o3` / `o3-mini`** | Passed `temperature=0` or `max_tokens` to a reasoning model. | Omit `temperature`, use **`max_completion_tokens`** (`>= 2048`) and `reasoning_effort`. |
| **Sensitive prompts stored on OpenAI servers unexpectedly** *(Privacy Trap!)* | Left Responses API default `store=True` enabled on regulated data. | Pass **`store=False`** (or use Azure OpenAI / Ollama) when zero retention is required! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import httpx
from openai import AsyncOpenAI

client = AsyncOpenAI(max_retries=2, timeout=httpx.Timeout(30.0, connect=5.0))

# 1. Responses API (OpenAI primary — `.output_text`, `text_format=`, `store=False`):
r = await client.responses.create(model="gpt-4.1", instructions="...", input="...", max_output_tokens=200, store=False)
# Parse: await client.responses.parse(model="gpt-4o-mini", input="...", text_format=MyModel)
# Stream: event.type == "response.output_text.delta" -> event.delta | "response.completed" -> event.response.usage

# 2. Chat Completions (universal portable format):
stream = await client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "developer", "content": "..."}, {"role": "user", "content": "..."}],
    stream=True, stream_options={"include_usage": True},
)
# async for chunk in stream:
#     if chunk.choices and chunk.choices[0].delta.content: yield chunk.choices[0].delta.content
#     if chunk.usage: log(chunk.usage.total_tokens)
```

* $\color{#2E7D32}\bullet$ **Responses** = `instructions` / `input` / `max_output_tokens` / `text_format` → `.output_text` · **Chat Completions** = `messages` / `max_tokens` / `response_format` → `.choices[0].message.content`.
* $\color{#2E7D32}\bullet$ **Bulk overnight jobs?** Upload JSONL to **Batch API** for **~50% savings**!

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"Compare OpenAI's Responses API vs. Chat Completions API—and how do you safely capture token usage while streaming?"* → **Responses API** is OpenAI's newer primary endpoint with cleaner `instructions`/`input`/`.output_text`, `text_format=` structured parsing, multimodal blocks, and optional server-side `previous_response_id` state (set `store=False` for zero retention). **Chat Completions** remains the portable format shared across Azure, LiteLLM, Ollama, and vLLM. While streaming, Responses emits `event.response.usage` natively on `response.completed`, whereas Chat Completions requires **`stream_options={"include_usage": True}`** and guarding `if chunk.choices:` because the trailing usage chunk has an empty `choices` list.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Streaming Crash Spotter:** You enable `stream_options={"include_usage": True}` on `client.chat.completions.create(..., stream=True)`. Your loop writes `delta = chunk.choices[0].delta.content` and crashes on the very last chunk with **`IndexError: list index out of range`**! **Why did it crash, and what 1-line guard fixes it?**
2. **API Comparison Check:** You migrate a structured extraction call from `client.chat.completions.parse(..., response_format=User)` to `client.responses.parse(...)`, and also route a hard reasoning step to `o3-mini` with `temperature=0`. **What two parameter errors occur immediately?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Fixing the Trailing Usage Chunk IndexError}}$
* $\color{#D32F2F}\bullet$ When `stream_options={"include_usage": True}` is set, OpenAI sends one extra **trailing chunk** after text finishes carrying `chunk.usage`—and that final chunk has **`chunk.choices == []` (empty list)**, so indexing `chunk.choices[0]` crashes!
* $\color{#2E7D32}\bullet$ **Fix:** Always guard with **`if chunk.choices and chunk.choices[0].delta.content:`** and read **`if chunk.usage:`** separately!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Parameter Fixes for Responses Parse and o3-mini}}$
* $\color{#0288D1}\bullet$ **`responses.parse`:** Change `response_format=User` to **`text_format=User`** (and read `resp.output_parsed`).
* $\color{#2E7D32}\bullet$ **`o3-mini`:** Omit `temperature=0` (reasoning models reject custom temperature!), pass generous **`max_completion_tokens`** (e.g., `4096`), and control depth with **`reasoning_effort`**!

---

🎉 **Lesson Complete!** You now master production **OpenAI** calls—next, let's examine OpenAI's biggest competitor (**Anthropic Claude**), including `.stream()`, **Extended/Adaptive Thinking**, **Base64 Vision**, **Tool Use**, and **Prompt Caching**: continue to [02 Anthropic Claude SDK →](02%20Anthropic%20Claude%20SDK.md)

</details>
