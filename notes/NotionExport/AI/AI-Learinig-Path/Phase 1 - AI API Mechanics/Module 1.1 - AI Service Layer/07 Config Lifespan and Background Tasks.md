# $\Huge\color{#0D47A1}{\textsf{07 — Config, Lifespan and Background Tasks}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW-FFB300?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 7 of 11** · [← Prev: 06 Authentication and API Security](06%20Authentication%20and%20API%20Security.md) · [Phase 1 Index](../README.md) · [Next: 08 Testing with Pytest and TestClient →](08%20Testing%20with%20Pytest%20and%20TestClient.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `06`, we read API keys using raw `os.environ.get(...)`—which silently fails mid-request if a typo sneaks into a variable name and risks printing raw secrets in logs. Meanwhile, two other production problems appear in every AI app: **loading a 400 MB embedding model or opening an async LLM client pool *inside* a route handler slows down every single call**, and **logging token usage *before* returning makes users wait for database writes they don't care about**!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `02 Dependency Injection` (`Depends`, `@lru_cache`), `06 Auth` (API keys & JWT secrets), and `Phase 0.1` Lesson 22 (`pydantic-settings`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `08 Testing` (triggering `lifespan` via `with TestClient(app)`), `09 Docker` (passing env-based model config with `--env-file`), and `11 Milestone` (warm client + post-stream token usage logging).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** "Where do you load an embedding model or LLM HTTP client in FastAPI?" is a classic AI backend interview question. Validated **`BaseSettings`**, **`lifespan`**, and **`BackgroundTasks`** are the three pillars of clean AI app plumbing.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`BaseSettings`** | A `pydantic-settings` class that loads and validates typed configuration (model name, keys, limits) from env vars at startup. |
| **`SecretStr`** | A Pydantic string type that prints as `**********` in logs/tracebacks so secrets never leak accidentally. |
| $\color{#0D47A1}\mathbf{Lifespan}$ | FastAPI's startup/shutdown hook: runs heavy setup **once** before serving traffic, and clean teardown **once** on shutdown. |
| **`app.state`** | A built-in storage bag on your `FastAPI` app object where `lifespan` parks shared clients or loaded models. |
| **`BackgroundTasks`** | FastAPI's built-in way to run quick follow-up work (like token logging) **after** the response has already been sent. |
| $\color{#757575}\mathbf{@app.on\space event\space (Deprecated)}$ | Older FastAPI startup/shutdown decorator—replaced by `lifespan` in modern code (recognise it in legacy repos). |
| $\color{#4A148C}\mathbf{Task\space Queue\space (Celery\space /\space RQ\space /\space arq)}$ | Separate durable worker systems for long-running, retryable jobs that must survive server restarts. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Opening and Running a Coffee Shop}}$

Running an AI service works just like opening a shop every morning:
1. **Read the price sheet before unlocking (`BaseSettings`):** Check your config (model name, API keys, token limits) *once* at startup—if a required key is missing, refuse to open immediately instead of crashing on the first customer!
2. **Warm up the espresso machine ONCE (`lifespan`):** You never rebuild the machine for every single latte. Warm up your LLM client or embedding model **once** at startup, serve thousands of orders, and shut it down cleanly at closing time.
3. **File the receipt *after* handing over the coffee (`BackgroundTasks`):** Hand the customer their reply immediately, then write the usage record to your log behind the scenes.

```mermaid
flowchart LR
    BOOT["🚀 1. App Startup<br/>Validate BaseSettings"] --> LIFE_IN["🔥 2. Lifespan Setup (ONCE)<br/>Load Model / Open Async Client<br/>→ app.state.llm"]
    LIFE_IN --> SERVE["⚡ 3. Serve Requests<br/>Reuse Warm app.state.llm<br/>Return Response Fast!"]
    SERVE --> BG["📝 4. BackgroundTasks<br/>Log Token Usage AFTER Response"]
    SERVE -->|"SIGTERM Shutdown"| LIFE_OUT["🧹 5. Lifespan Cleanup (ONCE)<br/>await app.state.llm.aclose()"]

    style BOOT fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style LIFE_IN fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style SERVE fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style BG fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style LIFE_OUT fill:#ECEFF1,stroke:#455A64,color:#263238
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Validate **config** at startup (`BaseSettings`), load heavy **clients/models once** in **`lifespan`**, and push non-urgent **post-processing** (token logging, notifications) into **`BackgroundTasks`** so users never wait on bookkeeping!

**The Old / Painful Way:** Scattering raw `os.environ["OPENAI_API_KEY"]` calls across 12 files, hardcoding `"gpt-4o"` in route handlers, reloading a 400 MB embedding model on every request, and blocking every user response while writing billing rows to disk.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Loading env-based model config & secrets via **`BaseSettings` + `SecretStr`**, initializing LLM/embedding clients **once** inside **`@asynccontextmanager lifespan`**, and scheduling quick token-usage logging with **`BackgroundTasks`**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Modern DI & Scale):** Using FastAPI `0.166+`'s **`Depends(..., scope="lifespan")`** shortcut, choosing a **Secrets Manager** in regulated prod, and knowing when to graduate from `BackgroundTasks` to a **Task Queue (`Celery` / `RQ` / `arq`)**.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Legacy):** Recognizing deprecated `@app.on_event("startup")` / `("shutdown")` in older codebases.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{7.1 Environment-Based Config With}}$ `BaseSettings` $\large\color{#BF360C}{\textsf{and}}$ `SecretStr` (`🟢 Core`)

Never hardcode model names or API keys in Python files—drive both from environment variables so switching from `gpt-4o-mini` to `gpt-4.1` takes a config change, not a code deploy:

```python
# pip install pydantic-settings
from functools import lru_cache
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")  # Reads .env locally

    openai_api_key: SecretStr                    # Masked as ********** in logs & print()!
    model_name: str = "gpt-4o-mini"              # Environment-based model config (never hardcoded!)
    max_tokens: int = 512                        # Validated int — bad env value fails fast at boot!

@lru_cache                                       # Cached once across app (safe: immutable config!)
def get_settings() -> Settings:
    return Settings()                            # Missing required key -> instant ValidationError!

# Usage:
# settings = get_settings()
# raw_key  = settings.openai_api_key.get_secret_value()   # Unwrap ONLY when passing to SDK!
```

* **Precedence Rule:** A **real OS/container environment variable always wins over `.env`**—so `.env` works locally while Docker/cloud env vars override cleanly in production!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Config Sources Compared (3 Mini-References)}}$
1. **`.env` File** (`🟢 Core — Local Dev`): Fast local setup; **must** be in `.gitignore` and `.dockerignore`—never ship `.env` inside production images!
2. **Real Environment Variables** (`🟢 Core — Production Containers`): Passed at container launch (`docker run --env-file ...` or orchestrator env); nothing stored on disk; never dump `os.environ` to logs.
3. **Dedicated Secrets Manager** *(e.g., HashiCorp Vault or Cloud Key Vault)* (`🟡 Occasional — Enterprise`): Centralized audit trails and automatic key rotation; adds a startup fetch step (handle brief unavailability cleanly).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{7.2 Lifespan — Load Models and Async Clients ONCE at Startup}}$ (`🟢 Core`)

Everything **before `yield`** runs **once** before FastAPI accepts its first HTTP request; everything **after `yield`** runs **once** when the server receives a graceful shutdown (`SIGTERM`):

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

class DemoLLMClient:
    """Stand-in for AsyncOpenAI / SentenceTransformer loaded once at startup."""
    def __init__(self, model_name: str):
        self.model_name = model_name
        self.is_open = True

    async def generate(self, prompt: str) -> str:
        return f"[{self.model_name}] Reply to: {prompt}"

    async def aclose(self) -> None:
        self.is_open = False                     # Cleanly closes HTTP pools / frees GPU memory!

@asynccontextmanager
async def lifespan(app: FastAPI):
    # --- STARTUP (runs ONCE) ---
    settings = get_settings()
    app.state.llm = DemoLLMClient(settings.model_name)
    yield                                        # <-- App serves all HTTP requests right here!
    # --- SHUTDOWN (runs ONCE) ---
    await app.state.llm.aclose()

app = FastAPI(lifespan=lifespan)

@app.post("/chat")
async def chat(request: Request, prompt: str):
    # Every request reuses the ONE warm client (zero reload lag!)
    reply = await request.app.state.llm.generate(prompt)
    return {"reply": reply}
```

> [!TIP]
> ### $\color{#1B5E20}{\textsf{Modern Alternative (FastAPI 0.166+):}}$ `Depends(..., scope="lifespan")`
> As previewed in `02 Dependency Injection`, modern FastAPI also lets a `yield` dependency live for the entire app lifetime via **`Depends(get_llm_client, scope="lifespan")`**—giving you the same once-at-startup creation and clean shutdown without manually touching `app.state`! Both `@asynccontextmanager lifespan` and `scope="lifespan"` are great; `lifespan` remains the universal standard across all FastAPI versions.

*(Legacy note: older code uses `@app.on_event("startup")` and `@app.on_event("shutdown")`. Both are **deprecated**—use `lifespan` in new code.)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{7.3}}$ `BackgroundTasks` $\large\color{#BF360C}{\textsf{— Post-Response Work (and Its Limits)}}$ (`🟢 Core`)

Use `BackgroundTasks` for quick, best-effort work that should run **after** the user already received their reply (e.g., logging token usage, updating analytics, writing a cache entry):

```python
import logging
from fastapi import BackgroundTasks, FastAPI

logger = logging.getLogger(__name__)
app = FastAPI()

def record_token_usage(user_id: str, tokens: int) -> None:
    # Plain `def` -> FastAPI runs this safely in a background threadpool!
    logger.info("Billed user=%s tokens=%d", user_id, tokens)

@app.post("/chat")
async def chat(prompt: str, bg: BackgroundTasks):
    reply = f"Answer to: {prompt}"
    bg.add_task(record_token_usage, user_id="alice", tokens=128)   # Runs AFTER response is sent!
    return {"reply": reply}                                        # User gets reply immediately!
```

```diff
- ❌ SILENT EVENT-LOOP FREEZE (Blocking sync I/O inside `async def` background task!):
- async def log_to_db(user: str, tokens: int):
-     requests.post("https://metrics.internal/log", json={...})   # Freezes main event loop!

+ ✅ SAFE NON-BLOCKING BACKGROUND TASK:
+ def log_to_db(user: str, tokens: int):                          # Plain `def` -> threadpool!
+     requests.post("https://metrics.internal/log", json={...})
+ # OR use `async def` with `await httpx_client.post(...)`!
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Mini-Reference:}}$ `BackgroundTasks` $\color{#283593}{\textsf{vs. Task Queue (Celery / RQ / arq)}}$
* **`BackgroundTasks`** (`🟢 Core — Built-In`): Zero extra infrastructure; runs in-process right after response.
  * **✅ Use when:** Quick (<1–2s), best-effort work (usage logs, non-critical webhooks, cache warming).
  * **🚫 Avoid when → use a Task Queue:** Jobs take minutes (PDF batch ingestion), must survive container restarts, or require automatic retries.
  * **⚠️ Gotcha:** Not durable—if the container crashes or restarts mid-task, queued background tasks are **permanently lost** with zero retries!
* **Task Queue (`Celery` / `RQ` / `arq`)** (`🟡 Occasional`): Backed by Redis/RabbitMQ; durable, retryable, scales on separate worker processes.
  * **✅ Use when:** Long-running RAG document ingestion, batch evaluations, or mission-critical jobs that cannot be dropped.
  * **🚫 Avoid when → use `BackgroundTasks`:** Simple token logging—running Redis + workers is overkill.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Multi-Worker app.state Trap}}$
> Remember from `09 Docker` (coming up): if you run `--workers 4`, Uvicorn launches **4 separate Python processes**, each with its own independent `lifespan` and its own private `app.state`! That is *great* for read-only clients (`app.state.llm`), but **silently breaks** mutable in-memory counters like `app.state.usage_ledger` (each worker only sees 25% of traffic!). In multi-worker production, store shared usage/quotas in **Redis or PostgreSQL**.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Fail-Fast Deployments:** Validating `BaseSettings` at startup means a missing `OPENAI_API_KEY` crashes cleanly during deployment health-checks instead of failing silently at 2 a.m. on a live user!
* $\color{#00897B}\bullet$ **Gateway Pattern (`1.1.11 Milestone`):** Loading your LLM client in `lifespan` and writing per-user token counts via `BackgroundTasks` keeps Time-to-First-Token blazing fast while keeping billing accurate.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Ensuring `lifespan` actually executes inside automated `pytest` tests (`with TestClient(app)`)** → next lesson (`08 Testing with Pytest and TestClient`)
> * $\color{#0288D1}\bullet$ **Passing env-based model config cleanly into Docker containers (`--env-file`)** → `09 Docker for AI Services`
> * $\color{#0288D1}\bullet$ **Durable distributed queues & Redis caching/quotas** → `Phase 4` (`Module 4.4`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Config Source** | `🟢 Core (Daily)` | `.env` vs. **Real Env Vars** vs. Secrets Manager | **`.env`** locally · **Real env vars** in containers · **Secrets Manager** for regulated rotation/audits. |
| **Startup Hook** | `🟢 Core (Daily)` | **`lifespan`** (`app.state` / `scope="lifespan"`) vs. `@app.on_event` | Always **`lifespan`** in modern FastAPI; `@app.on_event` is deprecated. |
| **After-Response Work** | `🟢 Core (Daily)` | **`BackgroundTasks`** vs. **Task Queue** | **`BackgroundTasks`** for quick best-effort logging · **Task Queue (`Celery`/`arq`)** for long, durable, retryable jobs. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Live users stall while background logging runs!** *(Silent Trap!)* | Put blocking sync I/O (`requests.post`, `time.sleep`) inside an **`async def`** background task! | Make blocking background tasks plain **`def`** (threadpool), or use `await` with async clients! |
| **Raw API key shows up in Cloud logs** *(Security Trap!)* | Logged `settings.openai_api_key.get_secret_value()` directly. | Only unwrap `.get_secret_value()` when passing to the SDK—never log it! |
| **In-memory usage counts look random under `--workers 4`** *(Silent Trap!)* | Stored mutable counters in `app.state` across 4 separate worker processes. | Store shared counters/state in **Redis or PostgreSQL**, not `app.state`. |
| **Every request takes 2+ seconds & RAM spikes** | Instantiated an embedding model or HTTP client *inside* the route handler. | Load it **once** in **`lifespan`** (`app.state`) and reuse across requests. |
| `ValidationError` at startup | Required `BaseSettings` env var missing or wrong type. | Set the missing env var / `.env` entry—failing fast at boot is intentional! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from contextlib import asynccontextmanager
from functools import lru_cache
from fastapi import BackgroundTasks, FastAPI
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    openai_api_key: SecretStr
    model_name: str = "gpt-4o-mini"

@lru_cache
def get_settings() -> Settings: return Settings()

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.llm = DemoLLMClient(get_settings().model_name)   # Startup ONCE
    yield
    await app.state.llm.aclose()                               # Shutdown ONCE

app = FastAPI(lifespan=lifespan)

@app.post("/chat")
async def chat(bg: BackgroundTasks):
    bg.add_task(log_usage, tokens=128)                         # Runs AFTER reply!
    return {"reply": "ok"}
```

* $\color{#2E7D32}\bullet$ **Settings** = env-driven (`SecretStr`, real env overrides `.env`) · **Lifespan** = load once, close cleanly · **`BackgroundTasks`** = fast best-effort post-processing.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"Where should you load a 400 MB embedding model in FastAPI, and when would you replace `BackgroundTasks` with a task queue?"* → Load the model **once at startup inside `lifespan`** (storing it on `app.state` or via `scope="lifespan"`) so requests never reload it, and close clients cleanly after `yield`. Use **`BackgroundTasks`** for short, best-effort post-response work like token logging—replace it with a **durable task queue (`Celery`/`RQ`/`arq`)** whenever jobs are long-running, must survive container restarts, or need retries.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Performance Check:** You are serving a 400 MB local embedding model (`Phase 0.2`) behind FastAPI. Where must that model be loaded, and what breaks if you load it inside the `/embed` endpoint function?
2. **Durability Check:** Your app accepts a 500-page PDF upload (`Phase 2`) that takes 3 minutes to OCR, chunk, and embed. Should you run that job inside FastAPI's **`BackgroundTasks`** or a **Task Queue (`Celery` / `arq`)**—and why?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Loading Models in lifespan vs. Inside Endpoints}}$
* $\color{#2E7D32}\bullet$ Load it **once at startup inside `lifespan`** (saving it onto `app.state`) so every incoming `/embed` request reuses the already-warm weights in memory.
* $\color{#D32F2F}\bullet$ Loading it inside `/embed` reloads 400 MB from disk on **every single HTTP call**, adding seconds of latency and severe RAM/VRAM thrashing until the server crashes!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. BackgroundTasks vs. Durable Task Queue for 3-Minute PDFs}}$
* $\color{#2E7D32}\bullet$ Use a **Task Queue (`Celery` / `RQ` / `arq`)**!
* $\color{#D32F2F}\bullet$ `BackgroundTasks` runs inside the web worker process, is **not durable**, and has **no retries**—if the container restarts or scales down during a 3-minute PDF job, the user's document is silently lost forever. Reserve `BackgroundTasks` for quick (<1–2s), best-effort bookkeeping like token logging!

---

🎉 **Lesson Complete!** Your AI service now validates config at startup, warms up clients once in `lifespan`, and logs usage cleanly in the background. Next, how do you **test every endpoint—including `lifespan`, SSE streams, and auth—for `$0.00` with zero live LLM calls**? Continue to [08 Testing with Pytest and TestClient →](08%20Testing%20with%20Pytest%20and%20TestClient.md)

</details>