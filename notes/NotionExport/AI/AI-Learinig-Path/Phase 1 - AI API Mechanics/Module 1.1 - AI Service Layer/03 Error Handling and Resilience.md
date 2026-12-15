# $\Huge\color{#0D47A1}{\textsf{03 — Error Handling and Resilience}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 3 of 11** · [← Prev: 02 Dependency Injection](02%20Dependency%20Injection.md) · [Phase 1 Index](../README.md) · [Next: 04 Streaming with SSE →](04%20Streaming%20with%20SSE.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `02`, you wired a clean, shared LLM client into every endpoint via `Depends()`. The moment real users hit that service, two harsh realities collide: callers send bad IDs or malformed inputs, and—uniquely for AI—**upstream LLM providers are slow, flaky, and rate-limited (`429`)**. Without explicit error contracts and timeouts, a single hung LLM call ties up your worker forever, and a single unhandled Python crash leaks raw stack traces (an OWASP security flaw) straight to the user!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01 FastAPI Basics` (automatic `422` validation), `02 Dependency Injection` (shared LLM client), and `Phase 0.1` Lesson 10 (Python exceptions & `tenacity` retries from `0.1` Milestone).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `04 Streaming with SSE` (handling mid-stream failures after `200 OK` headers are sent), `Module 1.2` (catching OpenAI/Anthropic `RateLimitError` & LiteLLM failovers), and `Phase 4.4` (`pybreaker` circuit breakers).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** "How do you make an AI endpoint resilient when OpenAI or Anthropic has a bad minute?" is one of the most reliable Lead/Architect interview questions. Clean error contracts + bounded timeouts + smart retries are what separate a fragile demo from a production gateway.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`HTTPException`** | The FastAPI exception you `raise` to immediately return a proper HTTP error (status code + JSON message). |
| $\color{#0D47A1}\mathbf{Status\space Code}$ | A 3-digit result: `2xx` success, `4xx` *caller's* mistake (never retry), `5xx` *server/upstream* failure (often transient). |
| $\color{#0288D1}\mathbf{Exception\space Handler}$ | A function registered with `@app.exception_handler(...)` that converts a Python exception into consistent JSON. |
| $\color{#E65100}\mathbf{Timeout}$ | Giving up on a slow LLM call after `N` seconds (`asyncio.wait_for`) instead of hanging your worker forever. |
| $\color{#00695C}\mathbf{Backoff\space and\space Jitter}$ | **Backoff** = waiting longer between retries (`1s → 2s → 4s`); **jitter** = tiny random wiggle so 100 clients don't retry in lockstep. |
| **`tenacity`** | Python's go-to retry library—lets you declare retry, backoff, and jitter policies cleanly via `@retry(...)`. |
| $\color{#2E7D32}\mathbf{Fallback\space (Graceful\space Degradation)}$ | When Plan A fails after retries, run Plan B (backup model, cached answer, or a clear `503`) instead of crashing. |
| $\color{#4A148C}\mathbf{Circuit\space Breaker}$ | After repeated failures, temporarily stop calling a dead provider for a cooldown so requests fail fast (`Phase 4.4`). |
| $\color{#0D47A1}\mathbf{Idempotent}$ | An operation safe to repeat multiple times without creating duplicate records or double charges. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Sharp Front-Desk Receptionist}}$

A bad receptionist panics and faints when something goes wrong (a raw `500` stack-trace crash). A **sharp receptionist** gives every visitor a clear, honest answer:
* *"That room number doesn't exist"* → **`404 Not Found`**
* *"Your badge isn't valid"* → **`401 Unauthorized`**
* *"Our expert's phone line is busy—let me wait two seconds and redial once or twice; if it's still down, I'll connect you to our backup specialist or give you a polite apology."* → **Timeout + Exponential Backoff + Fallback (`503`)**!

```mermaid
flowchart LR
    REQ["📨 Request Enters"] --> CALL["🤖 Call Upstream LLM<br/>(Timeout: 20s)"]
    CALL -->|"Success"| OK["✅ 200 OK JSON"]
    CALL -->|"4xx Caller Error"| BAD["🚫 Stop Immediately<br/>(NEVER Retry 400 / 422!)"]
    CALL -->|"429 / 5xx / Timeout"| RET{"🔁 Retry Budget Left?"}
    RET -->|"Yes"| WAIT["⏳ Exponential Backoff + Jitter<br/>(1s → 2s → 4s ± random)"] --> CALL
    RET -->|"Exhausted"| FB["🛡️ Fallback Plan B<br/>(Backup Model / Cache / Clean 503)"]

    style REQ fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style CALL fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style OK fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style BAD fill:#FFEBEE,stroke:#C62828,color:#B71C1C
    style RET fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style WAIT fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style FB fill:#C8E6C9,stroke:#1B5E20,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Errors are part of your API's **public contract**. You deliberately choose the status code and safe message for every failure—and for flaky LLM calls, you bound **how long to wait**, **how many times to retry**, and **what Plan B runs when Plan A stays down**.

**The Old / Painful Way:** Letting Python exceptions bubble up uncaught sends users a `500` error (or worse, a raw Python stack trace exposing file paths and library internals), while calling an LLM with no timeout leaves workers hanging indefinitely when a provider stalls.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Raising **`HTTPException`** for expected `4xx` errors, mapping custom domain errors (`ProviderError` → `503`) via **`@app.exception_handler`**, setting explicit **timeouts**, retrying transient `429`/`5xx`/timeouts with **`tenacity` exponential backoff + jitter**, and catching unexpected bugs cleanly without leaking tracebacks.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Architecture Decisions):** Picking the right **fallback strategy** (clean `503` vs. backup model vs. cache vs. queue) and checking **idempotency** before enabling retries on write operations.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Deferred Deeper):** Dedicated **circuit breakers (`pybreaker`)** and **multi-provider router failovers** (built hands-on in `Module 1.2` Lesson 04 & `Phase 4.4`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.1 Raising}}$ `HTTPException` $\large\color{#BF360C}{\textsf{and the AI Status-Code Cheat Sheet}}$ (`🟢 Core`)

Use `HTTPException` whenever an endpoint hits an **expected** client-facing failure (missing record, forbidden access, invalid state):

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

FAKE_CONVOS = {"chat-1": {"id": "chat-1", "messages": ["Hello"]}}

@app.get("/conversations/{cid}")
async def get_conversation(cid: str):
    convo = FAKE_CONVOS.get(cid)
    if convo is None:
        # Return a real 404 with a clear message — NOT a 500 crash and NOT a 200 with null!
        raise HTTPException(status_code=404, detail="Conversation not found")
    return convo
```

| $\color{#4A148C}\textsf{\textbf{Code}}$ | $\color{#0D47A1}\textsf{\textbf{Meaning}}$ | $\color{#00695C}\textsf{\textbf{Typical AI Cause}}$ | $\color{#BF360C}\textsf{\textbf{Retry?}}$ |
| :---: | :--- | :--- | :---: |
| **`400`** | Bad Request | Malformed prompt, unsupported parameter (e.g. `temperature` on `o3`) | ❌ **Never** |
| **`401` / `403`** | Unauthorized / Forbidden | Missing/invalid API key (`401`) or valid user lacking permission (`403`) | ❌ **Never** |
| **`404`** | Not Found | Unknown conversation ID or wrong Azure deployment name | ❌ **Never** |
| **`422`** | Validation Error *(auto)* | Request JSON failed Pydantic `BaseModel` validation | ❌ **Never** |
| **`429`** | Too Many Requests | **LLM provider rate limit**, or your own gateway rate limit | ✅ **Yes (Backoff!)** |
| **`500`** | Internal Server Error | Unexpected bug in your code — log details, return generic message | ⚠️ Only if transient |
| **`502` / `503` / `504`** | Bad Gateway / Unavailable / Timeout | **Upstream LLM provider** errored, overloaded, or timed out | ✅ **Yes (Backoff!)** |

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.2 Central Custom Exception Handlers (and Never Leaking Tracebacks)}}$ (`🟢 Core`)

Instead of copy-pasting `try / except` blocks into 15 endpoints, define one domain exception (`ProviderError`) and register **one central `@app.exception_handler`**—plus a catch-all `Exception` handler that logs the real traceback privately while sending users a safe generic `500`:

```python
import logging
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

logger = logging.getLogger(__name__)
app = FastAPI()

class ProviderError(Exception):              # Custom domain error: "upstream LLM failed"
    pass

@app.exception_handler(ProviderError)
async def provider_error_handler(request: Request, exc: ProviderError):
    logger.warning("Upstream LLM failure on %s: %s", request.url.path, exc)
    return JSONResponse(
        status_code=503,
        content={"error": "AI provider temporarily unavailable, please retry shortly."},
    )

@app.exception_handler(Exception)            # Catch-all for UNEXPECTED bugs (never bare `BaseException`!)
async def unhandled_exception_handler(request: Request, exc: Exception):
    logger.exception("Unhandled server bug on %s", request.url.path)   # Full traceback saved for YOU
    return JSONResponse(
        status_code=500,
        content={"error": "Internal server error."},                   # Generic message for USER (OWASP safe!)
    )
```

> [!WARNING]
> ### $\color{#D84315}{\textsf{NEVER CATCH BaseException OR WRITE BARE except: IN ASYNC CODE}}$
> In Python 3.8+, `asyncio.CancelledError` inherits from `BaseException` (not `Exception`). Catching `BaseException` or writing bare `except:` silently swallows client-disconnect cancellation signals—keeping your expensive LLM call running even after the user closed their browser! Always catch specific `Exception` subclasses.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.3 Timeouts, Retries and Backoff Strategies}}$ (`🟢 Core`)

Every LLM call needs **two guards**: a **timeout** (`asyncio.wait_for`) so a stalled provider can't hang your worker, and **bounded retries with backoff** for transient `429`/`5xx`/timeouts:

```python
import asyncio
from tenacity import retry, retry_if_exception_type, stop_after_attempt, wait_exponential_jitter

class TransientLLMError(Exception):
    pass

# Approach A — Manual loop (good for learning the mechanism)
async def call_llm_manual(prompt: str) -> str:
    for attempt in range(3):
        try:
            return await asyncio.wait_for(call_provider(prompt), timeout=20.0)
        except (asyncio.TimeoutError, TransientLLMError) as err:
            if attempt == 2:
                raise ProviderError("LLM timed out after 3 attempts") from err
            await asyncio.sleep(2 ** attempt)          # 1s, 2s

# Approach B — Production standard: declarative `tenacity` decorator!
@retry(
    retry=retry_if_exception_type((asyncio.TimeoutError, TransientLLMError)),  # ONLY retry transient errors!
    stop=stop_after_attempt(3),
    wait=wait_exponential_jitter(initial=1, max=10),   # Exponential + random jitter
    reraise=True,                                      # Let our exception handler see the real error
)
async def call_llm_resilient(prompt: str) -> str:
    return await asyncio.wait_for(call_provider(prompt), timeout=20.0)
```

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{SILENT FAILURE MODE: THE RETRY MULTIPLICATION STORM}}$
> Both the OpenAI and Anthropic Python SDKs (`Module 1.2`) **already retry `429`/timeouts `max_retries=2` (3 total tries) by default!** If you wrap an SDK client inside `tenacity` with `stop_after_attempt(3)`, every failing call silently fires **`3 × 3 = 9` hidden API calls**, multiplying latency and worsening rate-limit storms!

```diff
- ❌ SILENT RETRY STORM (SDK 3 tries × tenacity 3 tries = 9 hidden calls!):
- client = AsyncOpenAI()                    # Default max_retries=2 (3 attempts!)
- @retry(stop=stop_after_attempt(3))        # Wraps 3 more outer attempts around it!
- async def ask(p): return await client.responses.create(...)

+ ✅ SINGLE RETRY OWNER (Set max_retries=0 on SDK when tenacity/Router owns retries!):
+ client = AsyncOpenAI(max_retries=0)       # Disable SDK retries cleanly
+ @retry(stop=stop_after_attempt(3), wait=wait_exponential_jitter(initial=1, max=10))
+ async def ask(p): return await asyncio.wait_for(client.responses.create(...), timeout=20.0)
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Mini-Reference: Backoff Strategies (Choosing How Long to Wait)}}$

1. **Fixed Backoff** (`2s, 2s, 2s`) — `⚪ Reference`
   * **What & why:** Waits the exact same gap between every retry.
   * **Key Features:** Predictable total time; zero math.
   * **Syntax:** `wait_fixed(2)`
   * **✅ Use when:** Tiny local scripts or a provider with a known fixed recovery window.
   * **🚫 Avoid when → use Exponential + Jitter:** Production load—rapid equal retries keep hammering a struggling provider.
   * **⚠️ Gotcha:** Too short a fixed wait acts like no backoff at all.

2. **Exponential Backoff** (`1s → 2s → 4s`) — `🟡 Occasional`
   * **What & why:** Doubles the wait after every failed attempt so a struggling provider gets breathing room.
   * **Key Features:** Fast initial recovery, rapid pressure relief on sustained outages; default inside provider SDKs.
   * **Syntax:** `wait_exponential(multiplier=1, min=1, max=10)`
   * **✅ Use when:** Single-client workers or low concurrency.
   * **🚫 Avoid when → add Jitter:** Many concurrent users fail at once—synchronized clients retry in lockstep ("thundering herd").
   * **⚠️ Gotcha:** Always set `max=` so wait times never grow to minutes.

3. **Exponential Backoff + Jitter** (`1s ± rand → 2s ± rand → 4s ± rand`) — `🟢 Core (Production Default)`
   * **What & why:** Adds a small random wiggle to exponential waits so hundreds of clients spread out their retries smoothly.
   * **Key Features:** Prevents synchronized retry storms; safest production default.
   * **Syntax:** `wait_exponential_jitter(initial=1, max=10)`
   * **✅ Use when:** Any multi-user production FastAPI AI service.
   * **🚫 Avoid when:** Practically never—randomness is almost always beneficial under load.
   * **⚠️ Gotcha:** Total retry duration varies slightly—pair with an overall request timeout.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.4 Fallback Strategies (Plan B When All Retries Fail)}}$ (`🟡 Architect`)

1. **Clean `503` Error** — `🟢 Core`
   * **✅ Use when:** Interactive factual chat where a bad/fabricated answer is worse than a clear *"temporarily unavailable, try again shortly."*
   * **🚫 Avoid when → use Backup Model:** A secondary model can still deliver a good answer.
   * **⚠️ Gotcha:** Never return raw exception text—keep messages polite and actionable.

2. **Backup / Cheaper Model** — `🟢 Core` *(Built in `Module 1.2` Lesson 04 LiteLLM!)*
   * **✅ Use when:** High-availability apps where GPT-4o → Claude or GPT-4o-mini keeps users moving.
   * **🚫 Avoid when → Clean `503`:** High-stakes medical/legal tasks where lower quality is unacceptable.
   * **⚠️ Gotcha:** Backup models may differ slightly in JSON formatting—always validate outputs (`Module 1.3`).

3. **Cached / Previous Answer** — `🟡 Occasional` *(Built in `Phase 4.4` Semantic Caching!)*
   * **✅ Use when:** Repeated FAQ questions where a slightly stale answer beats downtime.
   * **🚫 Avoid when → Clean `503`:** Live/personalised data (balances, orders).
   * **⚠️ Gotcha:** Mark cached fallback answers clearly if freshness matters.

4. **Queue for Later** — `🟡 Occasional`
   * **✅ Use when:** Bulk or non-urgent jobs (batch document processing, email summaries).
   * **🚫 Avoid when → Clean `503` / Backup Model:** A live user is waiting in a chat UI.
   * **⚠️ Gotcha:** Requires a durable job queue (Redis/Celery/arq) and a callback/notification path.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: FastAPI Exception Middleware}}$
> When you `raise HTTPException(...)`, FastAPI's built-in Starlette exception middleware intercepts it before it reaches Uvicorn and converts it into a clean JSON response with your chosen status code. Registering `@app.exception_handler(ProviderError)` adds your own custom converter to that exact same lookup table—so every endpoint in your app speaks one uniform error format automatically.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Idempotency Check Before Retrying:** Reading an LLM reply (`POST /chat`) is safe to retry. Triggering an AI agent tool that **charges a card or sends an email** (`Phase 3`) is **NOT** idempotent—never blindly wrap non-idempotent actions in `@retry`!
* $\color{#00897B}\bullet$ **Uniform Error Contracts:** Mapping `ProviderError` → `503` and `RateLimitError` → `429` centrally means your web UI can reliably show a *"Model busy—retrying..."* toast instead of crashing on unexpected HTML or Python tracebacks.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Handling errors *mid-stream* after `200 OK` SSE headers have already been sent** → next lesson (`04 Streaming with SSE`)
> * $\color{#0288D1}\bullet$ **Automatic multi-provider failover chains (`Azure → OpenAI → Anthropic`) with LiteLLM** → `Module 1.2` (`04 LiteLLM Multi-Provider Router`)
> * $\color{#0288D1}\bullet$ **Circuit breakers (`pybreaker` opening after `N` consecutive failures) & Redis semantic caching** → `Phase 4` (`Module 4.4`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Retry Library** | `🟢 Core (Daily)` | Manual `for` loop vs. **`tenacity`** | **`tenacity`** for production (clean, declarative, jitter built-in) · manual loop only for learning or trivial scripts. |
| **Backoff Curve** | `🟢 Core (Daily)` | Fixed vs. Exponential vs. **Exponential + Jitter** | **Exponential + Jitter** by default in multi-user APIs to prevent synchronized retry storms. |
| **Retry Owner** | `🟢 Core (Daily)` | SDK `max_retries` vs. **`tenacity` / Router** | Pick **ONE owner**! If `tenacity` or LiteLLM Router retries, set `max_retries=0` on the inner SDK. |
| **Fallback Plan B** | `🟡 Occasional` | Clean `503` · Backup Model · Cache · Queue | Chat → **Backup Model** or **Clean `503`** · Repeated FAQ → **Cache** · Bulk jobs → **Queue**. |
| **Dead Provider** | `⚪ Reference` *(Phase 4)* | Keep retrying vs. **Circuit Breaker** | Add a **Circuit Breaker (`pybreaker`, Phase 4.4)** to fail fast during sustained outages instead of piling up timeouts. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **9 hidden API calls fire on one failing request!** *(Silent Storm Trap!)* | Wrapped default OpenAI SDK (`max_retries=2`) inside `tenacity` (`3` tries). | Set **`max_retries=0`** on the SDK when `tenacity` (or LiteLLM Router) owns retries. |
| **Client disconnects, yet LLM keeps running and billing!** *(Silent Trap!)* | Used bare `except:` or `except BaseException:`, swallowing `asyncio.CancelledError`. | Catch only specific **`Exception`** subclasses—never bare `except:`. |
| **Endpoint hangs for 5+ minutes under provider lag** | Forgot a timeout on the LLM call. | Wrap calls in **`asyncio.wait_for(..., timeout=20.0)`** (or SDK `timeout=20.0`). |
| **Retrying a `400` or `422` burns quota identically 3 times** | Retried all exceptions instead of transient ones only. | Use `retry_if_exception_type(...)` strictly for `429` / `5xx` / timeouts. |
| **Stack trace or secret leaked in `500` JSON** | Echoed `str(exc)` back to the user. | Log full traceback server-side (`logger.exception`), return generic `500` to caller. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import asyncio, logging
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
from tenacity import retry, retry_if_exception_type, stop_after_attempt, wait_exponential_jitter

# 1. Expected error -> HTTPException
# raise HTTPException(status_code=404, detail="Conversation not found")

# 2. Custom domain error -> central handler (no raw tracebacks to users!)
# @app.exception_handler(ProviderError) -> JSONResponse(503, {"error": "..."})

# 3. Resilient LLM call (ONE retry owner + timeout + exponential backoff + jitter)
@retry(
    retry=retry_if_exception_type((asyncio.TimeoutError, TransientLLMError)),
    stop=stop_after_attempt(3),
    wait=wait_exponential_jitter(initial=1, max=10),
    reraise=True,
)
async def call_llm(prompt: str):
    return await asyncio.wait_for(call_provider(prompt), timeout=20.0)
```

* $\color{#2E7D32}\bullet$ **Retry Rule:** Retry **transient** `429` / `5xx` / timeouts; **NEVER** retry `400` / `401` / `403` / `404` / `422` or non-idempotent writes.
* $\color{#2E7D32}\bullet$ **Security Rule:** Log tracebacks server-side; return generic `500` messages externally.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you make a FastAPI AI endpoint resilient to a flaky LLM provider?"* → Put an explicit **timeout** on every provider call, retry only **transient** failures (`429` / `5xx` / timeouts) with **exponential backoff + jitter** (disabling duplicate inner SDK retries!), map provider errors centrally to clean `429`/`503` responses via `@app.exception_handler` without leaking tracebacks, and define a **fallback** (backup model via LiteLLM, cached answer, or clean `503`)—adding a **circuit breaker** (`Phase 4.4`) for sustained outages.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Retry Discipline Check:** A user sends a valid prompt and the LLM provider returns **`429 (Rate Limited)`**. Should you retry? What if the user sent a bad JSON body and FastAPI returned **`422`**—should you retry that?
2. **Silent Storm Spotter:** An engineer creates `client = AsyncOpenAI()` (default `max_retries=2`) and wraps it in `@retry(stop=stop_after_attempt(3))` with `tenacity`. When OpenAI returns `503`, **how many total network calls silently fire—and what 1-argument fix stops the storm?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Retrying 429 vs. Never Retrying 422}}$
* $\color{#2E7D32}\bullet$ **Retry the `429`:** It is a **transient** provider overload—wait with **exponential backoff + jitter**, try up to 3 times, then fall back (backup model or clean `503`).
* $\color{#D32F2F}\bullet$ **NEVER retry the `422`:** That is a **caller error** (invalid request body). Resending the exact same broken payload fails identically every time and wastes resources.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Stopping the Silent 9-Call Retry Storm}}$
* $\color{#D32F2F}\bullet$ **9 total network calls (`3 × 3`)!** Each of `tenacity`'s 3 outer attempts triggers the OpenAI SDK's 3 inner attempts (`1 initial + 2 retries`).
* $\color{#2E7D32}\bullet$ **1-argument fix:** Give retries **one single owner** by setting **`client = AsyncOpenAI(max_retries=0)`** whenever `tenacity` (or a LiteLLM Router) controls the retry policy!

---

🎉 **Lesson Complete!** Your non-streaming endpoints now fail cleanly and survive provider hiccups. Next, what happens when users don't want to wait 6 seconds for a full answer—and how do you **stream tokens live via SSE** (including handling errors *after* `200 OK` headers have already been sent)? Continue to [04 Streaming with SSE →](04%20Streaming%20with%20SSE.md)

</details>