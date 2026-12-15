# $\Huge\color{#0D47A1}{\textsf{11 — Milestone: Streaming AI Gateway}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Module%201.1%20Capstone-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 11 of 11 (Capstone)** · [← Prev: 10 Optional — Production Extras](10%20Optional%20-%20Production%20Extras.md) · [Phase 1 Index](../README.md) · [Next: Module 1.2 — OpenAI SDK →](../Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/01%20OpenAI%20SDK%20-%20Chat%20Completions%20and%20Responses.md)

---

![Goal](https://img.shields.io/badge/CAPSTONE-GOAL%20and%20ARCHITECTURE-0D47A1?style=for-the-badge&logo=target&logoColor=white)

## 🎯 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Goal and Capstone Architecture}}$

Combine every lesson of `Module 1.1` into one production-shaped **FastAPI Streaming AI Gateway**:
1. Accepts a validated JSON prompt (`POST /chat`) and authenticates each caller by API key (`01`, `06`).
2. Enforces **per-user rate limits** (`slowapi` → `429`, `10`).
3. Streams tokens live via **SSE (`StreamingResponse`)**, stopping early if the client disconnects (`04`).
4. Loads the LLM client **once at startup (`lifespan`)**, logs token usage per user **after streaming (`BackgroundTasks`)**, passes automated **`with TestClient(app)`** tests (`08`), and ships in a non-root **Docker** container (`09`).

We build this smoothly in **two stages**—starting with a zero-key 40-line local gateway in **Stage A**, then upgrading to the full tested & containerized service in **Stage B**!

```mermaid
flowchart TD
    REQ["📨 POST /chat (X-API-Key + JSON)"] --> AUTH["🔐 1. APIKeyHeader Guard (06)<br/>401 if Invalid / Missing"]
    AUTH --> LIM["🚦 2. slowapi Rate Limit (10)<br/>429 if > 20/min per User"]
    LIM --> VAL["🛡️ 3. Pydantic ChatRequest (01)<br/>422 if Blank / Bad Params"]
    VAL --> LIF["⚙️ 4. Lifespan Warm Client (07)<br/>Shared Across All Requests"]
    LIF --> SSE["⚡ 5. SSE StreamingResponse (04)<br/>Disconnect Check + Error Event"]
    SSE -->|"finally: After Stream Ends"| BG["📝 6. BackgroundTasks (07)<br/>Logs Token Usage per User"]

    style REQ fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style AUTH fill:#FFEBEE,stroke:#C62828,color:#B71C1C
    style LIM fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style VAL fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style LIF fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style SSE fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style BG fill:#C8E6C9,stroke:#1B5E20,color:#1B5E20
```

---

![Synthesis](https://img.shields.io/badge/SYNTHESIS-MODULE%201.1%20SKILLS%20MAP-00897B?style=for-the-badge&logo=gitbook&logoColor=white)

## 🧩 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Concept Synthesis: Module 1.1 Wired Together}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Every Piece Has One Job}}$
> * $\color{#00C853}\blacktriangleright$ **Core Backbone (`Stage A`):** FastAPI + Pydantic validation + `APIKeyHeader` auth + SSE `StreamingResponse`.
> * $\color{#FFB300}\blacktriangleright$ **Production Hardening (`Stage B`):** `lifespan` client reuse, `slowapi` rate limits, `is_disconnected()` + mid-stream `event: error`, `BackgroundTasks` logging, `TestClient` suite, and non-root `Dockerfile`.

| $\color{#4A148C}\textsf{\textbf{Lesson}}$ | $\color{#0D47A1}\textsf{\textbf{Component in Gateway}}$ | $\color{#BF360C}\textsf{\textbf{Failure Prevented}}$ |
| :---: | :--- | :--- |
| **01 & 02** | `ChatRequest` Pydantic model + `Depends()` | Bad JSON (`422`) & duplicated setup code |
| **03 & 04** | `StreamingResponse`, `X-Accel-Buffering: no`, `event: error` | Proxy buffering, hanging mid-stream crashes, wasted tokens |
| **06 & 07** | `APIKeyHeader` (`401`), `lifespan`, `BackgroundTasks` | Unauthenticated abuse, per-request setup lag, slow logging |
| **08 & 09** | `with TestClient(app)` pytest suite + non-root `Dockerfile` (`:8000`) | Broken deploys, port-80 permission crashes & `SIGTERM` hangs |
| **10** | `slowapi` keyed by `x-api-key` | Single caller exhausting rate limits / budget (`429`) |

```diff
- ❌ FRAGILE GATEWAY PROTOTYPE:
- • Builds a new LLM client inside `/chat`, blocks on non-streaming reply, skips auth & rate limits
- • Calls `getattr(event, "delta", "")` blindly on raw OpenAI events (leaks tool-call JSON!)
- • Runs non-root container on privileged port 80 (crashes with PermissionError on Linux!)

+ ✅ PRODUCTION STREAMING AI GATEWAY:
+ • Authenticates via constant-time `APIKeyHeader(auto_error=False)` + rate-limits per key
+ • Streams SSE cleanly (`is_disconnected()` + `X-Accel-Buffering: no` + `event: error`)
+ • Logs tokens per user via explicit `StreamingResponse(..., background=bg)` + runs non-root on port 8000!
```

---

![Setup](https://img.shields.io/badge/SETUP-ENVIRONMENT-E65100?style=for-the-badge&logo=terminal&logoColor=white)

## 🛠️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Environment Setup}}$

Inside your activated `.venv` (`Phase 0.1` Lesson 01):
```powershell
pip install "fastapi[standard]" slowapi pydantic-settings pytest httpx
```

*(Zero paid OpenAI/Anthropic keys are required to run and test both stages below—Stage B shows the exact 4-line swap to plug in real `Module 1.2` SDKs later!)*

---

![Stage A](https://img.shields.io/badge/STAGE%20A-SIMPLE%20GATEWAY-2E7D32?style=for-the-badge&logo=play&logoColor=white)

## 🟢 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Stage A — Simple 40-Line Streaming Gateway (Start Here)}}$

Save as **`stage_a_gateway.py`** and run `fastapi dev stage_a_gateway.py`. Verify auth (`401` without key) and live SSE token streaming right away:

```python
# stage_a_gateway.py — Clean, 100% local starter gateway (zero API key needed!)
import asyncio
import secrets
from fastapi import Depends, FastAPI, HTTPException
from fastapi.responses import StreamingResponse
from fastapi.security import APIKeyHeader
from pydantic import BaseModel, Field

app = FastAPI(title="Simple Streaming AI Gateway")
VALID_KEYS = {"demo-key-alice", "demo-key-bob"}
api_key_scheme = APIKeyHeader(name="X-API-Key", auto_error=False)

class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=2000)

def require_api_key(key: str | None = Depends(api_key_scheme)) -> str:
    if not key or not any(secrets.compare_digest(key, k) for k in VALID_KEYS):
        raise HTTPException(status_code=401, detail="Invalid or missing API key")
    return key

async def fake_llm_stream(prompt: str):
    for word in f"Streaming grounded reply to: {prompt}".split():
        await asyncio.sleep(0.15)
        yield word + " "

@app.post("/chat")
async def chat(body: ChatRequest, user_key: str = Depends(require_api_key)):
    async def sse_events():
        async for token in fake_llm_stream(body.message):
            yield f"data: {token}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        sse_events(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )

@app.get("/health")
def health():
    return {"status": "ok"}
```

---

![Stage B](https://img.shields.io/badge/STAGE%20B-PRODUCTION%20GATEWAY-0D47A1?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage B — Production Gateway, Pytest Suite and Dockerfile}}$

Now upgrade Stage A into **`app/main.py`** with all production layers wired in: **`lifespan`** client setup, **`slowapi`** per-user rate limits, **`is_disconnected()`** cost guard, mid-stream **`event: error`**, explicit **`background=bg`** usage tracking per user, **`/usage`** reporting, **`test_gateway.py`**, and a non-root **`Dockerfile`**.

### 1. `app/main.py`
```python
# app/main.py
import asyncio
import json
import secrets
from contextlib import asynccontextmanager
from fastapi import BackgroundTasks, Depends, FastAPI, HTTPException, Request
from fastapi.responses import StreamingResponse
from fastapi.security import APIKeyHeader
from pydantic import BaseModel, Field
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

# --- 1. Mock Streaming Client (Swap cleanly for AsyncOpenAI in Module 1.2!) ---
class MockStreamingLLM:
    async def stream_reply(self, prompt: str):
        for word in f"Gateway streaming response to: {prompt}".split():
            await asyncio.sleep(0.05)
            yield word + " "

    async def aclose(self):
        pass

# --- 2. Lifespan: Load LLM client ONCE at startup, close cleanly on SIGTERM (07) ---
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.llm = MockStreamingLLM()
    app.state.usage_ledger = {}   # Maps api_key -> total output tokens (use Redis/DB in prod!)
    yield
    await app.state.llm.aclose()

def rate_limit_key(request: Request) -> str:
    return request.headers.get("x-api-key") or get_remote_address(request)

limiter = Limiter(key_func=rate_limit_key)
app = FastAPI(title="Production Streaming AI Gateway", lifespan=lifespan)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# --- 3. Auth + Models + Background Usage Logger (01, 06, 07) ---
ALLOWED_KEYS = {"demo-key-alice", "demo-key-bob"}
api_key_scheme = APIKeyHeader(name="X-API-Key", auto_error=False)

class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=4000)

def get_current_user(key: str | None = Depends(api_key_scheme)) -> str:
    if not key or not any(secrets.compare_digest(key, k) for k in ALLOWED_KEYS):
        raise HTTPException(status_code=401, detail="Invalid or missing API key")
    return key

def record_usage(app_ref: FastAPI, user: str, tokens: int) -> None:
    ledger = app_ref.state.usage_ledger
    ledger[user] = ledger.get(user, 0) + tokens

# --- 4. Streaming Endpoint with Rate Limit + Disconnect + Error Event ---
@app.post("/chat")
@limiter.limit("20/minute")
async def chat(
    request: Request,
    body: ChatRequest,
    bg: BackgroundTasks,
    user: str = Depends(get_current_user),
):
    async def event_stream():
        token_count = 0
        try:
            async for delta in request.app.state.llm.stream_reply(body.message):
                if await request.is_disconnected():          # Stop billing if client dropped!
                    break
                token_count += 1
                yield f"data: {json.dumps({'delta': delta})}\n\n"
            yield "data: [DONE]\n\n"
        except Exception:
            # HTTP 200 OK headers already shipped — notify client via SSE error event!
            yield 'event: error\ndata: {"error": "Upstream provider unavailable"}\n\n'
        finally:
            # Registers usage logging right as the stream finishes or aborts!
            bg.add_task(record_usage, request.app, user, token_count)

    return StreamingResponse(
        event_stream(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
        background=bg,                                       # Explicit wiring: runs bg right after stream ends!
    )

@app.get("/usage")
def usage(user: str = Depends(get_current_user)):
    return {"user": user, "output_tokens": app.state.usage_ledger.get(user, 0)}

@app.get("/health")
def health():
    return {"status": "ok"}
```

> [!TIP]
> ### $\color{#1B5E20}{\textsf{Module 1.2 Swap-In Preview (Plugging In Real OpenAI Streaming)}}$
> Once you finish **`1.2.01`**, replace `MockStreamingLLM.stream_reply()` with `AsyncOpenAI`:
> ```python
> stream = await openai_client.responses.create(model="gpt-4o-mini", input=prompt, stream=True)
> async for event in stream:
>     if event.type == "response.output_text.delta":   # Check event.type explicitly!
>         yield event.delta
> ```

### 2. `tests/test_gateway.py` (Testing With `with TestClient(app)`)
```python
# tests/test_gateway.py
from fastapi.testclient import TestClient
from app.main import app

def test_auth_blocks_missing_key():
    with TestClient(app) as client:                  # Triggers lifespan!
        r = client.post("/chat", json={"message": "hello"})
        assert r.status_code == 401

def test_streaming_and_usage_tracking():
    headers = {"X-API-Key": "demo-key-alice"}
    with TestClient(app) as client:
        with client.stream("POST", "/chat", json={"message": "hello world"}, headers=headers) as r:
            assert r.status_code == 200
            events = [line for line in r.iter_lines() if line]
            assert events[-1] == "data: [DONE]"

        usage_res = client.get("/usage", headers=headers)
        assert usage_res.status_code == 200
        assert usage_res.json()["output_tokens"] > 0
```

### 3. `Dockerfile` (Non-Root on Unprivileged Port `8000`, Layer-Cached, Graceful `SIGTERM`)
```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 MODEL_NAME="gpt-4o-mini"
WORKDIR /code

# Copy requirements first so `pip install` stays cached across code edits (09)
COPY requirements.txt /code/requirements.txt
RUN pip install --no-cache-dir -r /code/requirements.txt

COPY ./app /code/app

# Drop root privileges — non-root users MUST bind an unprivileged port (>= 1024, e.g. 8000, NOT 80!)
RUN useradd --create-home appuser && chown -R appuser:appuser /code
USER appuser
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"

CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```

---

![Run](https://img.shields.io/badge/RUN-EXECUTION%20and%20VERIFICATION-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)

## ▶️ $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Execution and Verification Criteria}}$

```powershell
# 1. Run automated pytest suite:
pytest -q

# 2. Launch locally and test live streaming with curl -N:
fastapi dev app/main.py
curl -N -X POST "http://127.0.0.1:8000/chat" `
  -H "X-API-Key: demo-key-alice" -H "Content-Type: application/json" `
  -d '{"message": "Explain SSE streaming"}'

# 3. Build and run the non-root container on port 8000:
docker build -t ai-gateway .
docker run -p 8000:8000 ai-gateway
```

### ✅ Success Criteria
* [ ] `POST /chat` **streams tokens live** (`curl -N`), not one giant blob at the end, and includes `X-Accel-Buffering: no`.
* [ ] Missing or invalid `X-API-Key` returns **`401 Unauthorized`**; exceeding `20/minute` returns **`429 Too Many Requests`** (independently per API key).
* [ ] Token usage is recorded per key inside `BackgroundTasks` (`finally:` block + `background=bg`) and readable via `GET /usage`.
* [ ] `pytest -q` passes with `with TestClient(app)` triggering `lifespan`.
* [ ] Builds cleanly with `docker build -t ai-gateway .`, runs as non-root `appuser` on port `8000`, and responds `200 OK` on `/health`.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Architectural Reflection}}$

1. Why do we schedule token-usage logging via **`BackgroundTasks` inside the `finally:` block** of the SSE generator (with `background=bg`)—rather than logging inside the `async for` loop or waiting before returning `StreamingResponse`?
2. Why did we change our non-root `Dockerfile` from port `80` to **port `8000`** once we added `USER appuser`?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Why BackgroundTasks Goes in finally: (With Explicit background=bg)}}$
* $\color{#2E7D32}\bullet$ **Off the critical path:** Usage logging isn't needed by the user! Logging *before* returning delays TTFT, and logging *inside* the `async for` loop stalls between every streamed token. Scheduling `bg.add_task(...)` inside **`finally:`** (and passing `background=bg` to `StreamingResponse`) ensures usage logs **after** the complete stream ends—*and* still accurately records partial tokens even if the stream errors or the user disconnects mid-reply!
* $\color{#0288D1}\bullet$ **Bonus (`with TestClient(app)`):** Wrapping `TestClient(app)` inside `with` triggers FastAPI's **`lifespan` startup/shutdown** hooks so `app.state.llm` and `app.state.usage_ledger` are properly initialized before test requests run!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Why Non-Root Containers Use Port 8000 Instead of Port 80}}$
* $\color{#D32F2F}\bullet$ On Linux, ports below `1024` (like `80` and `443`) are **privileged ports** restricted to `root`. Switching to non-root `USER appuser` and then binding `--port 80` crashes the container with **`PermissionError: [Errno 13] Permission denied`**!
* $\color{#2E7D32}\bullet$ Running on an unprivileged port like **`8000`** lets `appuser` bind safely while your cloud load balancer / reverse proxy handles external port `443`/`80` traffic.

</details>

---

> [!TIP]
> ### 🎉 $\color{#0D47A1}{\textsf{Module 1.1 Complete — Entering Module 1.2 (Real LLM APIs and Multi-Provider)!}}$
> Your production **FastAPI Streaming Gateway** shell is tested, rate-limited, secured, and Docker-ready. Next, let's replace `MockStreamingLLM` with **real production async SDKs** (**OpenAI Responses & Chat Completions, Anthropic Claude, Azure OpenAI, LiteLLM multi-provider failover routers, Ollama local models, and tool calling**): continue to **[Module 1.2 — 01 OpenAI SDK: Chat Completions and Responses →](../Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/01%20OpenAI%20SDK%20-%20Chat%20Completions%20and%20Responses.md)**!