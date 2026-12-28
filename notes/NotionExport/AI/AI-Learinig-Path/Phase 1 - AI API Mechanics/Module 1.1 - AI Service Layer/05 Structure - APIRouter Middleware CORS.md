# $\Huge\color{#0D47A1}{\textsf{05 — Structure: APIRouter, Middleware and CORS}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW-FFB300?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 5 of 11** · [← Prev: 04 Streaming with SSE](04%20Streaming%20with%20SSE.md) · [Phase 1 Index](../README.md) · [Next: 06 Authentication and API Security →](06%20Authentication%20and%20API%20Security.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Across `01`–`04`, your entire FastAPI service lived inside one single `main.py` file. The moment your AI gateway grows to handle chat, document ingestion, embeddings, and admin usage routes, one giant file turns into spaghetti—and three operational needs hit immediately: splitting routes cleanly across files (**`APIRouter`**), logging/timing every incoming call without copy-pasting (**Middleware**), and letting a real browser UI call your API (**CORS**)—all without accidentally breaking the live **SSE stream** you just built in `04`!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01 FastAPI Basics` (routes), `02 Dependency Injection` (`dependencies=[Depends(...)]`), and `04 Streaming with SSE`.
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `06 Authentication and API Security` (gating entire routers at once), `10 Optional` (`slowapi` rate-limiting middleware), and clean multi-file production gateways (`11 Milestone` & `Phase 2–4`).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Knowing **Middleware vs. Dependency**, **middleware execution order**, and why naive **`BaseHTTPMiddleware` / `GZipMiddleware` breaks SSE token streaming** separates engineers who build demos from architects who run real AI gateways.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`APIRouter`** | A mini-FastAPI object living in its own file that groups related endpoints, then plugs cleanly into `main.py`. |
| $\color{#0D47A1}\mathbf{Middleware}$ | Code that wraps **every** HTTP request—running *before* the endpoint starts and *after* the response returns. |
| **`BaseHTTPMiddleware`** | Starlette's class-based middleware helper (convenient for JSON routes, risky for SSE streams!). |
| $\color{#00695C}\mathbf{Raw\space ASGI\space Middleware}$ | Low-level `(scope, receive, send)` middleware that passes streaming chunks straight through with zero buffering. |
| $\color{#4A148C}\mathbf{CORS}$ | **Cross-Origin Resource Sharing** — the browser security rule deciding which web frontends are allowed to call your API. |
| $\color{#0288D1}\mathbf{Origin}$ | The exact `scheme://host:port` a web page runs on (e.g., `http://localhost:3000` ≠ `https://localhost:3000`). |
| $\color{#E65100}\mathbf{Preflight\space (OPTIONS)}$ | An automatic `OPTIONS` check a browser sends *before* `POST /chat` to ask your server for CORS permission. |
| **`allow_credentials`** | CORS flag allowing cookies or `Authorization` headers; **cannot** be combined with wildcard `allow_origins=["*"]`. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: An Office Building With Floors, a Lobby Desk and a Guest List}}$

Picture your AI API as a clean modern **office building**:
* **`APIRouter` = Separate Floors by Department:** Chat lives on Floor 1 (`routers/chat.py`), Document Ingestion on Floor 2 (`routers/documents.py`), Admin on Floor 3 (`routers/admin.py`)—instead of cramming 40 people into one room.
* **Middleware = The Lobby Security Desk:** Every single visitor passes through the lobby on the way **in** (stamp arrival time, assign a visitor badge `X-Request-ID`) and back through on the way **out** (log total visit duration).
* **CORS = The Approved Guest List:** A browser rule saying which outside web domains are permitted to phone into your building.

```mermaid
flowchart LR
    C["💻 Browser UI<br/>(Origin: app.example.com)"] --> CORS["🌐 Layer 1 (Outermost):<br/>CORSMiddleware"]
    CORS --> LOG["📋 Layer 2:<br/>Request-ID / Timing Middleware"]
    LOG --> RTR["🏢 APIRouter<br/>/chat · /documents · /admin"]
    RTR --> EP["🚀 Endpoint Handler"]
    EP -->|"Response Flows Back Out"| LOG --> CORS --> C

    style C fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style CORS fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style LOG fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style RTR fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style EP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Routers** organize *your* code into feature modules, **Middleware** wraps *every* request like an onion, and **CORS** tells *browsers* which frontends may call your API—three separate jobs, three separate tools.

**The Old / Painful Way:** Keeping 30 routes in one 1,200-line `main.py`, copy-pasting timing logs into every route, and hand-setting `Access-Control-Allow-Origin` headers on individual responses (which still fails on browser `OPTIONS` preflights!).

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Splitting routes with **`APIRouter`** (`prefix`, `tags`, `dependencies`), configuring explicit **`CORSMiddleware`** origins, choosing **Middleware vs. Dependency**, and keeping middleware **SSE-safe**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Observability & Hardening):** Writing a lightweight **raw ASGI `RequestIDMiddleware`** for SSE gateways, and adding `TrustedHostMiddleware`.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Use With Care on AI):** `GZipMiddleware` (great for large JSON, **avoid on SSE streams**!) and class-based `BaseHTTPMiddleware`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.1}}$ `APIRouter` $\large\color{#BF360C}{\textsf{— Modular Project Layout and Feature Gating}}$ (`🟢 Core`)

Organize growing AI services into clean feature folders (`routers/`, `models/`, `services/`):

```text
app/
├── main.py                # Creates FastAPI(), registers middleware & routers
├── routers/
│   ├── chat.py            # /chat endpoints
│   └── documents.py       # /documents endpoints
├── models/                # Pydantic request/response schemas
└── services/              # LLM clients, vector search, business logic
```

```python
# app/routers/chat.py — One self-contained feature module
from fastapi import APIRouter, Depends

def require_api_key():
    # (Implemented in full in Lesson 06!)
    pass

router = APIRouter(
    prefix="/chat",                                              # Every route here starts with /chat
    tags=["chat"],                                               # Clean group header inside /docs!
    dependencies=[Depends(require_api_key)],                     # Protects EVERY route in this file!
    responses={503: {"description": "LLM provider unavailable"}},# Shared OpenAPI error documentation
)

@router.post("/")                                                # Final URL: POST /chat/
async def create_chat_reply():
    return {"reply": "..."}
```

```python
# app/main.py — Plug feature routers into the root app
from fastapi import FastAPI
from app.routers import chat

app = FastAPI(title="Modular AI Gateway")
app.include_router(chat.router)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.2 Middleware — The 3 Forms (and the SSE Streaming Trap!)}}$ (`🟢 Core`)

Middleware runs on **every request**—commonly used for **request logging, timing headers, request IDs, and rate limiting** (`slowapi` in `10 Optional` & `11 Milestone`). Notice the **LIFO execution rule**: middleware added **last** wraps on the **outside** and runs **first**!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form A: Function Middleware}}$ (`@app.middleware("http")`) — `🟢 Core (Non-Streaming)`
* **What & why:** Quickest way to add request timing or logging right inside `main.py`.
* **Syntax:**
  ```python
  import time
  from fastapi import FastAPI, Request

  app = FastAPI()

  @app.middleware("http")
  async def add_process_time(request: Request, call_next):
      start = time.perf_counter()
      response = await call_next(request)              # Run the actual endpoint
      response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.3f}s"
      return response                                  # CRITICAL: MUST return response!
  ```
* **✅ Use when:** Quick logging or timing on standard JSON endpoints.
* **🚫 Avoid when → use Form C (Raw ASGI):** Heavy **SSE streaming** gateways (`04`).
* **⚠️ Gotcha:** Forgetting `return response` makes every request crash/hang!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form B: Class Middleware}}$ (`BaseHTTPMiddleware`) — `🟡 Occasional`
* **What & why:** Packages the exact same `dispatch(self, request, call_next)` logic as a reusable, configurable class registered with `app.add_middleware(MyMiddleware)`.
* **✅ Use when:** Sharing non-streaming middleware across multiple services.
* **🚫 Avoid when → use Form C (Raw ASGI):** SSE streaming or high-throughput hot paths!
* **⚠️ Critical AI Trap (`BaseHTTPMiddleware` + SSE):** Internally, Starlette's `BaseHTTPMiddleware` (which `@app.middleware("http")` also uses under the hood!) wraps the downstream response in an extra async task—which can **buffer streaming chunks, interfere with background tasks, or delay client-disconnect signals**!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form C: Streaming-Safe Raw ASGI Middleware}}$ — `🟡 Architect (SSE-Safe!)`
* **What & why:** Touches the ASGI layer directly (`scope` = request metadata dict, `receive` = incoming body channel, `send` = outgoing response channel) so streamed SSE tokens pass straight through with **zero buffering or overhead**!
* **Syntax (Line-by-Line):**
  ```python
  import uuid

  class RequestIDMiddleware:
      def __init__(self, app):
          self.app = app                                         # Next layer in the onion

      async def __call__(self, scope, receive, send):
          if scope["type"] != "http":                            # Skip lifespan/websocket events
              return await self.app(scope, receive, send)

          req_id = str(uuid.uuid4())[:8]                         # Short trace ID for logs

          async def send_with_id(message):
              if message["type"] == "http.response.start":       # Fires ONCE when headers ship!
                  headers = list(message.get("headers", []))
                  headers.append((b"x-request-id", req_id.encode()))
                  message["headers"] = headers
              await send(message)                                # Passes SSE body chunks untouched!

          await self.app(scope, receive, send_with_id)

  # Register with: app.add_middleware(RequestIDMiddleware)
  ```
* **✅ Use when:** Adding trace/request IDs or headers on **streaming AI gateways**.
* **🚫 Avoid when → use Form A or a Dependency:** Simple non-streaming apps where raw ASGI verbosity isn't needed.

* **Built-In Middleware Awareness:** FastAPI ships `TrustedHostMiddleware` (blocks spoofed `Host` headers) and `GZipMiddleware` (compresses big JSON payloads—**never enable GZip on SSE streaming paths**, because compression buffers tiny tokens until a block fills!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.3 Middleware vs. Dependency (The Key Design Choice)}}$ (`🟢 Core`)

Both run shared logic across routes—pick deliberately:

| $\color{#0D47A1}\textsf{\textbf{Use Middleware When...}}$ | $\color{#2E7D32}\textsf{\textbf{Use a Dependency (}}$`Depends`$\color{#2E7D32}\textsf{\textbf{, Lesson 02) When...}}$ |
| :--- | :--- |
| Must run on **every** request app-wide (CORS, `X-Request-ID`, global timing) | Runs only on **selected** routes or routers (keep `/health` public!) |
| Needs to inspect/modify raw HTTP headers around the whole response | Needs to **inject a typed Python value** (current user, LLM client, DB session) |
| Zero route-specific configuration required | Needs clean swapping in tests via `app.dependency_overrides` (`08`) |

> **Golden Rule:** Truly global + returns no value to the handler → **Middleware** · Selective routes OR injects a value (auth, clients, DB) → **Dependency**!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.4 CORS — Letting Your Web Frontend Call Your AI API}}$ (`🟢 Core`)

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Register CORSMiddleware LAST so it sits OUTERMOST (even error responses get CORS headers!)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com", "http://localhost:3000"],  # EXPLICIT origins!
    allow_credentials=True,                                              # Allows cookies / Authorization header
    allow_methods=["GET", "POST", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "X-API-Key"],
)
```

```diff
- ❌ BROKEN CORS CONFIGURATION (Browser blocks every authenticated call!):
- app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True)

+ ✅ PRODUCTION CORS CONFIGURATION (Explicit origins + registered outermost):
+ app.add_middleware(
+     CORSMiddleware,
+     allow_origins=["https://app.example.com"],
+     allow_credentials=True,
+     allow_methods=["GET", "POST", "OPTIONS"],
+     allow_headers=["Authorization", "Content-Type", "X-API-Key"],
+ )
```

* **Explicit List (`["https://app.example.com"]`) vs. Wildcard (`["*"]`):**
  * **Explicit List (`🟢 Core`):** Mandatory in production and **required** whenever `allow_credentials=True` (cookies / auth headers). Must match exact `scheme://host:port`!
  * **Wildcard `["*"]` (`⚪ Reference`):** Valid *only* for public, credential-less APIs (`allow_credentials=False`).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why curl Works When Browsers Fail CORS}}$
> CORS is enforced **by the user's web browser**, not by your server—which is why `curl` succeeds while your React/Vue app fails with `blocked by CORS policy`. Before sending a `POST /chat` with custom headers (`X-API-Key`), the browser automatically fires an `OPTIONS` **preflight** request; `CORSMiddleware` intercepts that `OPTIONS` request and replies with `Access-Control-Allow-Origin` headers unblocking the real request.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Team Scalability:** Splitting `/chat`, `/documents`, and `/usage` into separate `APIRouter` files lets multiple engineers work cleanly without merge conflicts while keeping `/docs` neatly grouped by `tags`.
* $\color{#00897B}\bullet$ **SSE-Safe Gateway Plumbing:** Adding `CORSMiddleware` outermost + a lightweight raw ASGI `RequestIDMiddleware` gives every log line a traceable ID while keeping live token streaming fast and unbuffered.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Implementing real API-key and JWT auth dependencies for your `APIRouter`** → next lesson (`06 Authentication and API Security`)
> * $\color{#0288D1}\bullet$ **Adding `slowapi` rate-limiting middleware per API key** → `10 Optional` & `11 Milestone`
> * $\color{#0288D1}\bullet$ **Full OpenTelemetry distributed request tracing across AI calls** → `Phase 4` (`Module 4.2`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Shared Logic** | `🟢 Core (Daily)` | **Middleware** vs. **Dependency** | **Middleware** for global every-request headers/CORS · **Dependency** for selective routes or injecting values (auth, LLM client). |
| **CORS Origins** | `🟢 Core (Daily)` | **Explicit List** vs. `["*"]` | **Explicit List** in production (required with `allow_credentials=True`) · `["*"]` only for public credential-less APIs. |
| **Middleware Form** | `🟡 Occasional` | Function vs. `BaseHTTPMiddleware` vs. **Raw ASGI** | Function for quick non-streaming JSON apps · **Raw ASGI** whenever **SSE streaming** is active! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **SSE stream stalls or disconnects lag behind** *(Silent Trap!)* | Wrapped SSE endpoints inside `BaseHTTPMiddleware` / `@app.middleware("http")` or `GZipMiddleware`. | Use **raw ASGI middleware** (or route dependencies) on streaming gateways; skip GZip on SSE! |
| **Browser shows CORS error ONLY when server returns `401` / `500`** *(Silent Order Trap!)* | Registered `CORSMiddleware` *before* another middleware that failed early (missing CORS headers on error). | Add **`CORSMiddleware` LAST** so it sits outermost and wraps every response! |
| `Access to fetch ... blocked by CORS policy` *(while `curl` works!)* | Missing `CORSMiddleware`, wrong `scheme://host:port`, or `["*"]` + `allow_credentials=True`. | List the frontend's exact origin in `allow_origins=[...]`. |
| Request crashes with `NoneType` / hangs | Middleware forgot `return await call_next(request)`. | Always `return response` at the end of middleware! |
| Endpoint returns `404` at `/chat` | Forgot router `prefix="/chat"` combined with `@router.post("/chat")` → `/chat/chat`! | Combine `prefix="/chat"` with `@router.post("")` or `@router.post("/")`. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# 1. APIRouter (modular feature file + group auth)
router = APIRouter(prefix="/chat", tags=["chat"], dependencies=[Depends(require_api_key)])
app.include_router(router)

# 2. CORS (add LAST so it sits OUTERMOST; explicit origins in production!)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "X-API-Key"],
)
```

* $\color{#2E7D32}\bullet$ **LIFO Rule:** Middleware added **last** executes **first** (outermost).
* $\color{#2E7D32}\bullet$ **SSE Rule:** Avoid `BaseHTTPMiddleware` and `GZipMiddleware` on live SSE streams—use **raw ASGI middleware** or `Depends(...)`.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"When do you put logic in FastAPI middleware vs. a dependency, and what trap happens if you mix standard middleware with SSE streaming?"* → Put truly global, value-less concerns (CORS, request IDs) in **middleware**, and selective or value-injecting logic (auth, DB sessions, LLM clients) in **dependencies**. Standard `BaseHTTPMiddleware` (and `GZipMiddleware`) can buffer or interfere with **SSE streaming**—so streaming gateways should use lightweight **raw ASGI middleware** and register `CORSMiddleware` outermost.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Tool Selection Check:** Match each need to **`APIRouter`**, **Middleware**, **Dependency**, or **CORS**:
   - **(a)** Split `/chat` and `/documents` into separate files.
   - **(b)** Let a React frontend at `http://localhost:3000` send `X-API-Key` headers to your API.
   - **(c)** Inject the authenticated `current_user` object only into protected routes (keeping `/health` public).
2. **Silent Bug Spotter:** A developer adds `CORSMiddleware(allow_origins=["*"], allow_credentials=True)` and tests with `curl`—it passes! The next morning, the frontend team says **every single browser request is blocked**. Why?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Matching Each Concern to the Right FastAPI Tool}}$
* $\color{#0288D1}\bullet$ **(a) Split routes across files → `APIRouter`** (`app.include_router(...)`).
* $\color{#512DA8}\bullet$ **(b) Allow `http://localhost:3000` with auth headers → `CORSMiddleware`** (explicit origin + `allow_headers=["X-API-Key", ...]`).
* $\color{#2E7D32}\bullet$ **(c) Inject `current_user` on selected routes → `Depends(...)`** (dependencies can apply per-route/router AND inject typed values; middleware runs globally and doesn't inject handler arguments).

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Why curl Passed While Browsers Blocked Everything}}$
* $\color{#D32F2F}\bullet$ **`curl` completely ignores CORS** (CORS is enforced strictly by web browsers).
* $\color{#2E7D32}\bullet$ Browsers forbid combining **`allow_origins=["*"]` with `allow_credentials=True`** for security! Fix it by listing explicit allowed origins: `allow_origins=["http://localhost:3000"]`.

---

🎉 **Lesson Complete!** Your AI service is now cleanly organized into routers with CORS and SSE-safe middleware. Notice how our `APIRouter` had a placeholder `require_api_key` dependency—let's build real **API-key and JWT security** next: continue to [06 Authentication and API Security →](06%20Authentication%20and%20API%20Security.md)

</details>