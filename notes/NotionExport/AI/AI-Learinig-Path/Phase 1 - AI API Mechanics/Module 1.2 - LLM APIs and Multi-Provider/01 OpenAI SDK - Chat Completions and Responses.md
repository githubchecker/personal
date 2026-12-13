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
> In `0.3.3`, you made your first tiny synchronous LLM call, and in `Module 1.1` you built an async FastAPI streaming gateway powered by a **mock** LLM. Now it's time to swap in real production OpenAI calls! Here is where engineers get tripped up: OpenAI now has **two** overlapping APIs (**Responses API** vs. **Chat Completions**), streaming hides token usage unless you ask for it explicitly, reasoning models (`o3`) reject `temperature`, and synchronous calls freeze your entire FastAPI event loop!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.3.1` (Tokenomics), `0.3.3` (basic `messages` + dials), and `Module 1.1` (`async` FastAPI + SSE streaming + `tenacity`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `02 Anthropic SDK`, `03 Azure OpenAI`, `04 LiteLLM Router` (which copies the Chat Completions shape across 100+ providers!), `06 Tool Calling`, and `Module 1.3` Structured Outputs.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** The OpenAI Python SDK appears in **~90% of AI engineer job postings**. Knowing **Responses API vs. Chat Completions**, **`AsyncOpenAI`**, **streaming delta extraction**, and the **50%-cheaper Batch API** is non-negotiable day-one knowledge.

> **Model Currency Note:** Model IDs evolve quickly (`gpt-4.1`, `gpt-4o-mini`, `o3-mini` are solid Road Map examples—always verify current names in OpenAI's live model docs and store your chosen model ID in `.env`!).

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{SDK\space (OpenAI\space Library)}$ | Official Python package (`pip install openai`) wrapping HTTPS requests, JSON conversion, retries, and typed outputs. |
| $\color{#0D47A1}\mathbf{Responses\space API}$ | OpenAI's primary modern endpoint (`client.responses.create(...)`) featuring `instructions=`, `output_text`, and optional built-in thread state. |
| $\color{#00695C}\mathbf{Chat\space Completions\space API}$ | OpenAI's classic `messages`-based call (`client.chat.completions.create(...)`)—still supported and copied as the standard across other providers. |
| **`AsyncOpenAI`** | The async (`await`-able) client built for FastAPI so one worker handles hundreds of slow LLM calls at once. |
| $\color{#4A148C}\mathbf{previous\space response\space id}$ | A Responses API parameter letting OpenAI remember prior turns server-side without you resending chat history (`store=False` turns retention off!). |
| **`finish_reason`** | Tells you *why* generation stopped: `"stop"` (finished naturally), `"length"` (hit `max_tokens`—cut off!), or `"tool_calls"`. |
| $\color{#2E7D32}\mathbf{Batch\space API\space (JSONL)}$ | Uploading a file of one-JSON-per-line (**JSONL**) requests for asynchronous processing within 24 hours at **~50% lower cost**. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain-English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Two Phone Lines to the Same Expert}}$

Calling an LLM API is like phoning an expert—the SDK simply gives you two different phone lines to reach the exact same OpenAI models:
* **Responses API (`client.responses.create`):** The newer **smart line**—cleaner inputs (`instructions` + `input`), simplest `.output_text` answer, and an optional built-in notepad (`previous_response_id`).
* **Chat Completions (`client.chat.completions.create`):** The **universal classic line**—you manage the `messages` transcript yourself, and nearly every other provider (LiteLLM, Ollama, vLLM, Azure) speaks this exact format!

```mermaid
flowchart LR
    APP["🚀 Your Async FastAPI App"] --> PICK{"Which OpenAI Interface?"}
    PICK -->|"OpenAI-Native Apps"| RESP["✨ Responses API<br/>responses.create(instructions, input)<br/>→ resp.output_text"]
    PICK -->|"Portable / Multi-Provider"| CHAT["🌐 Chat Completions<br/>chat.completions.create(messages)<br/>→ c.choices[0].message.content"]

    style APP fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style PICK fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style RESP fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style CHAT fill:#EDE7F6,stroke:#512DA8,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Whether you use **Responses** or **Chat Completions**, every SDK call simply **serializes** (turns into JSON) your parameters, handles auth + retries over `httpx`, and hands back clean typed Python objects—so you never dig through raw HTTP JSON by hand!

**The Old / Painful Way (Raw `requests`):** Writing raw `requests.post("https://api.openai.com/v1/responses", headers=..., json=...)` forces you to manually dig into `r.json()["output"][0]["content"][0]["text"]`, hand-code retry backoff loops, and manually parse SSE `data:` chunks!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`AsyncOpenAI`** inside FastAPI, knowing **Responses API** vs. **Chat Completions**, streaming text deltas safely, logging **`usage`** tokens (including `stream_options`!), and catching typed **`RateLimitError` / `APITimeoutError`**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Cost & Privacy):** Multimodal **`input_image`** inputs, `store=False` on sensitive Responses API calls, and the **50%-off Batch API** for overnight bulk jobs.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Niche):** `seed` (best-effort reproducibility) and `stop` sequences.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.1 Setup and Environment Keys}}$ (`🟢 Core`)

```powershell
pip install openai python-dotenv
```

Store `OPENAI_API_KEY=sk-...` inside `.env` (gitignored, loaded via `load_dotenv()` or `BaseSettings` from `Module 1.1` Lesson 07).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.2 The Responses API (Primary OpenAI Interface)}}$ (`🟢 Core`)

```python
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI()                               # Reads OPENAI_API_KEY automatically

response = client.responses.create(
    model="gpt-4.1",                            # Or "gpt-4o-mini" for fast/cheap tasks
    instructions="You are a concise AI tutor.", # Standing system-level guidance
    input="Explain what an API is in one sentence.",
    temperature=0.2,                            # 0 = deterministic ... 2.0 = very creative
    max_output_tokens=200,                      # Cap reply length (cost & latency brake!)
    store=False,                                # Privacy: don't retain prompt on OpenAI servers
)
print(response.output_text)                     # Clean convenience accessor (~90% of uses!)
```

* **Three ways to read the result:** `response.output_text` (plain answer string), `response.output` (full structured list of text & tool-call items), and `response.usage` (token counts).
* **Multimodal (Vision) Input:** Pass a list containing typed `input_text` and `input_image` (image URL or `data:image/jpeg;base64,...` bytes encoded as text) instead of a plain string:
  ```python
  vision_resp = client.responses.create(
      model="gpt-4.1",
      input=[{"role": "user", "content": [
          {"type": "input_text",  "text": "What chart trend is shown here?"},
          {"type": "input_image", "image_url": "https://example.com/chart.png"},
      ]}],
  )
  ```
* **Built-In Thread Memory (`previous_response_id`):** When `store=True` (default), continue a conversation **without manually resending history** by passing `previous_response_id=response.id`! *(Remember: for strict zero-retention privacy, set `store=False` and manage conversation history in your own database instead!)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.3 The Chat Completions API (Portable Industry Format)}}$ (`🟢 Core`)

Still fully supported and the **exact format copied by Azure OpenAI, Ollama, vLLM, and LiteLLM**:

```python
completion = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "developer", "content": "You are a concise AI tutor."},  # "developer" = modern "system"
        {"role": "user",      "content": "Explain what an API is in one sentence."},
    ],
    temperature=0.2,
    max_tokens=200,                             # Note name: `max_tokens` (vs. `max_output_tokens`)!
    stop=["\n\n"],                              # Optional: halt immediately if two newlines appear
    seed=42,                                    # Best-effort repeatability on identical requests
)

msg = completion.choices[0].message
print("Reply :", msg.content)
print("Reason:", completion.choices[0].finish_reason)  # "stop" | "length" (cut off!) | "tool_calls"
```

* **⚠️ Silent Truncation Check:** If `finish_reason == "length"`, the model hit `max_tokens` and chopped off mid-sentence—raise your limit or summarize!
* **⚠️ Reasoning Model Trap (`o3` / `o3-mini`):** Reasoning models spend hidden internal thinking tokens (`0.0.12`) and **reject `temperature` and `top_p`** with a `400 BadRequestError`—omit sampling dials when calling `o3` models!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Mini-Reference: Responses API vs. Chat Completions}}$
* **Responses API (`client.responses.create`)**: Use for **new OpenAI-only code** wanting `output_text`, cleaner `instructions=`, multimodal simplicity, or server-side `previous_response_id` state. *(Gotcha: OpenAI-specific—other providers don't support it natively!)*
* **Chat Completions (`client.chat.completions.create`)**: Use whenever **portability across providers (`LiteLLM`, `Ollama`, `Azure`)** matters or you manage conversation state in your own DB! *(Gotcha: `max_tokens` vs. `max_output_tokens`, and `.choices[0].message.content` nesting.)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.4}}$ `AsyncOpenAI` $\large\color{#BF360C}{\textsf{Inside FastAPI}}$ (`🟢 Core`)

Never call synchronous `OpenAI()` inside an `async def` FastAPI endpoint (`Module 1.1` Lesson 01—it freezes the entire event loop!). Use **`AsyncOpenAI`** and **`await`**:

```python
import asyncio
from openai import AsyncOpenAI

async_client = AsyncOpenAI()                    # Share ONE instance via `lifespan` (1.1.07)!

async def ask_concurrent(prompts: list[str]) -> list[str]:
    tasks = [
        async_client.responses.create(model="gpt-4o-mini", input=p, max_output_tokens=100)
        for p in prompts
    ]
    responses = await asyncio.gather(*tasks)    # Overlaps all waits concurrently!
    return [r.output_text for r in responses]
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.5 Streaming Deltas (Plugging Into SSE)}}$ (`🟢 Core`)

Each API formats streamed events slightly differently—always check the **event type** or guard for `None` before forwarding chunks to FastAPI's `StreamingResponse` (`1.1.04` & `1.1.11`):

```python
# 1. Responses API streaming (check event.type explicitly!)
stream = await async_client.responses.create(
    model="gpt-4o-mini", input="Write a haiku about Python.", stream=True
)
async for event in stream:
    if event.type == "response.output_text.delta":   # Ignores non-text metadata events cleanly!
        print(event.delta, end="", flush=True)       # In FastAPI: yield f"data: {event.delta}\n\n"

# 2. Chat Completions streaming (also requests final usage count!)
cc_stream = await async_client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Write a haiku about Python."}],
    stream=True,
    stream_options={"include_usage": True},          # Without this, usage is None while streaming!
)
async for chunk in cc_stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
    if chunk.usage:                                  # Arrives on the final trailing chunk!
        print(f"\n[Tokens billed: {chunk.usage.total_tokens}]")
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.6 Token Usage Tracking (Including Streaming Usage!)}}$ (`🟢 Core`)

```python
# Non-streaming Responses API usage:
# response.usage.input_tokens, response.usage.output_tokens, response.usage.total_tokens

# Non-streaming Chat Completions usage:
# completion.usage.prompt_tokens, completion.usage.completion_tokens, completion.usage.total_tokens
```

> **⚠️ Silent Cost-Blindness Trap:** In Chat Completions with `stream=True`, `chunk.usage` is **`None` on every chunk** unless you explicitly pass **`stream_options={"include_usage": True}`**—leaving your gateway's `/usage` ledger silently logging `0` tokens on streamed requests!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.7 The Batch API (50 Percent Cost Reduction for Bulk Work)}}$ (`🟡 Occasional`)

Processing **50,000 support tickets or product descriptions overnight**? Don't fire 50,000 real-time calls at full price! OpenAI's **Batch API** executes asynchronous jobs within ~24 hours at a **~50% discount** with separate high rate limits.

Write requests to a **`JSONL` (JSON Lines)** file—plain text with **one complete JSON request per line**:

```python
import json
from openai import OpenAI

client = OpenAI()

# 1. Write bulk requests into a .jsonl file (one JSON object per line)
batch_rows = [
    {
        "custom_id": f"ticket-{i}",
        "method": "POST",
        "url": "/v1/chat/completions",
        "body": {"model": "gpt-4o-mini", "messages": [{"role": "user", "content": f"Classify #{i}"}]},
    }
    for i in range(1, 4)
]
with open("bulk_jobs.jsonl", "w", encoding="utf-8") as f:
    for row in batch_rows:
        f.write(json.dumps(row) + "\n")

# 2. Upload file and launch async 50%-off batch job (poll batch.status later!)
uploaded = client.files.create(file=open("bulk_jobs.jsonl", "rb"), purpose="batch")
batch_job = client.batches.create(
    input_file_id=uploaded.id,
    endpoint="/v1/chat/completions",
    completion_window="24h",
)
print("Batch ID:", batch_job.id, "| Status:", batch_job.status)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1.8 Built-In SDK Retries and Typed Errors}}$ (`🟢 Core`)

The OpenAI SDK automatically retries `429`, `5xx`, and timeouts **twice** by default (`max_retries=2`), and raises clean typed exceptions you can catch directly in your FastAPI handlers (`1.1.03`):

```python
import openai

try:
    resp = await async_client.responses.create(model="gpt-4o-mini", input="Hello", timeout=15.0)
except openai.RateLimitError:            # HTTP 429 — trigger backup provider (Lesson 04!)
    pass
except openai.APITimeoutError:           # Exceeded 15s timeout
    pass
except openai.AuthenticationError:       # HTTP 401 — wrong/missing OPENAI_API_KEY
    pass
except openai.APIStatusError as err:     # Any other HTTP 4xx/5xx error
    print("Status:", err.status_code)
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: What the SDK Builds for You}}$
> Every `.create()` call validates parameters, serializes JSON, attaches your `Bearer` auth header, POSTs over an internal **`httpx`** connection pool (reusing TCP/TLS connections cleanly across calls!), parses the reply into typed **Pydantic objects** (giving you full IDE autocomplete!), and switches seamlessly to an async SSE parser when `stream=True`.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Drop-In Upgrade for `1.1.11`:** Replacing `MockStreamingLLM` inside your FastAPI gateway (`lifespan` + `StreamingResponse`) takes 5 lines of `AsyncOpenAI` code—immediately supporting real user traffic concurrently!
* $\color{#00897B}\bullet$ **Half-Price Nightly Pipelines:** Architects routinely split workloads into **real-time interactive** (`AsyncOpenAI` + streaming) vs. **overnight bulk indexing/evaluation** (`Batch API` at 50% off!).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Anthropic Claude (`AsyncAnthropic`, Adaptive Thinking & Prompt Caching)** → next lesson (`02 Anthropic Claude SDK`)
> * $\color{#0288D1}\bullet$ **Enterprise Azure OpenAI (`AsyncAzureOpenAI`, Entra ID & Content Filters)** → `03 Azure OpenAI`
> * $\color{#0288D1}\bullet$ **Multi-provider failover routers (`LiteLLM`)** → `04 LiteLLM Multi-Provider Router`
> * $\color{#0288D1}\bullet$ **Full tool-calling loops (`tools=`) & Structured Pydantic parsing (`.parse()` / `responses.parse()`)** → `06 Tool and Function Calling` & `Module 1.3 (01)`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :--- | :--- |
| **Endpoint Family** | **Responses API** vs. **Chat Completions** | **Responses API** for new OpenAI-only apps (`output_text`, server thread state) · **Chat Completions** for cross-provider portability (`LiteLLM`, `Ollama`, `Azure`). |
| **Client Class** | `OpenAI()` vs. **`AsyncOpenAI()`** | Always **`AsyncOpenAI()`** inside FastAPI (`await`); sync `OpenAI()` only for tiny CLI scripts. |
| **Delivery Mode** | `stream=False` vs. **`stream=True`** | **`stream=True`** for user-facing chat (low TTFT) · **`stream=False`** for JSON extraction / classification. |
| **Execution Tier** | **Standard API** vs. **Batch API** | **Standard** for interactive replies · **Batch API** for non-urgent bulk jobs (~24h turnaround, **~50% cheaper!**). |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Streamed Chat Completions return `usage = None` everywhere!** *(Silent Trap!)* | Forgot **`stream_options={"include_usage": True}`** on `stream=True`. | Pass `stream_options={"include_usage": True}` and read `chunk.usage` on the final chunk! |
| **`BadRequestError: Unsupported parameter: 'temperature'`** | Passed `temperature` or `top_p` to a reasoning model (`o3` / `o3-mini`). | Omit `temperature` / `top_p` when routing to `o3`-series reasoning models. |
| **Sensitive user prompts retained on OpenAI servers unexpectedly** *(Privacy Trap!)* | Used Responses API default `store=True` on regulated PII/medical prompts. | Pass **`store=False`** (or use Azure OpenAI / local models) when zero retention is required! |
| **Streamed Responses API prints raw partial tool JSON or crashes** | Used blind `getattr(event, "delta", "")` without checking event type. | Filter strictly for **`if event.type == "response.output_text.delta":`**. |
| `RuntimeWarning: coroutine ... was never awaited` | Used `AsyncOpenAI()` without **`await`**. | Always write `await async_client.responses.create(...)`. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from openai import AsyncOpenAI
client = AsyncOpenAI()                           # Use in FastAPI lifespan!

# 1. Responses API (modern OpenAI primary):
r = await client.responses.create(
    model="gpt-4.1", instructions="...", input="...",
    temperature=0.2, max_output_tokens=300, store=False,
)
text, tokens = r.output_text, r.usage.total_tokens

# 2. Chat Completions (universal format) + Streaming with usage:
stream = await client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "developer", "content": "..."}, {"role": "user", "content": "..."}],
    stream=True, stream_options={"include_usage": True},
)
# async for chunk in stream: delta = chunk.choices[0].delta.content
```

* $\color{#2E7D32}\bullet$ **Responses** = `instructions` / `input` / `max_output_tokens` → `.output_text` · **Chat Completions** = `messages` / `max_tokens` → `.choices[0].message.content`.
* $\color{#2E7D32}\bullet$ **Bulk overnight jobs?** Use **Batch API (`JSONL`)** for **~50% cost savings**!

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"Compare OpenAI's Responses API vs. Chat Completions API—and how do you cut bulk inference cost by 50%?"* → The **Responses API** (`client.responses.create`) is OpenAI's primary interface with cleaner `instructions`/`input`/`.output_text`, built-in multimodal inputs, and optional server-side thread state (`previous_response_id`, or `store=False` for zero retention). **Chat Completions** remains supported and is the portable industry format shared by Azure, Ollama, vLLM, and LiteLLM. For non-urgent bulk workloads, upload a **JSONL** file to the **Batch API** (`client.batches.create`) for ~24h async completion at **~50% lower cost**.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **API Shape Check:** In the **Responses API**, where do you put standing system instructions and where do you read the reply text—and what are their equivalents in **Chat Completions**?
2. **Streaming Usage Trap:** You switch your FastAPI gateway's Chat Completions call to `stream=True`, and suddenly every request records `0` tokens in your billing dashboard! **Which single parameter was missing on `create(...)`, and which chunk holds the usage count?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Responses API vs. Chat Completions Equivalents}}$
* $\color{#2E7D32}\bullet$ **Responses API:** Standing instructions go in top-level **`instructions=`**, and the reply text is directly at **`response.output_text`** (with output limit `max_output_tokens=`).
* $\color{#0288D1}\bullet$ **Chat Completions:** Standing instructions go inside `messages` with **`"role": "developer"`** (or `"system"`), and the reply text lives at **`completion.choices[0].message.content`** (with output limit `max_tokens=`).

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Fixing Zero Token Usage During Streaming}}$
* $\color{#D32F2F}\bullet$ Missing parameter: **`stream_options={"include_usage": True}`**!
* $\color{#2E7D32}\bullet$ Without it, Chat Completions streams set `chunk.usage = None` on every single chunk. When enabled, OpenAI sends one final trailing chunk carrying `chunk.usage.total_tokens` so your `BackgroundTasks` logger records exact spend!

---

🎉 **Lesson Complete!** You now master production **OpenAI** calls—next, let's examine OpenAI's biggest competitor (**Anthropic Claude**), including **Adaptive Thinking**, **Prompt Caching (`1.25×` write vs. `0.1×` read cost trap!)**, and **Base64 Vision**: continue to [02 Anthropic Claude SDK →](02%20Anthropic%20Claude%20SDK.md)

</details>
