# $\Huge\color{#0D47A1}{\textsf{02 — Dependency Injection in FastAPI}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 2 of 11** · [← Prev: 01 FastAPI Basics for AI Services](01%20FastAPI%20Basics%20for%20AI%20Services.md) · [Phase 1 Index](../README.md) · [Next: 03 Error Handling and Resilience →](03%20Error%20Handling%20and%20Resilience.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `01`, you built a single `/chat` endpoint. Once your AI service grows to 10 endpoints (`/chat`, `/summarize`, `/embed`, `/classify`), every route needs the exact same shared ingredients: **your LLM client**, **configuration & API keys**, a **database session**, and **auth checks**. Copy-pasting setup inside every handler—or stuffing global clients everywhere—makes configuration messy, leaks database connections, and makes unit testing impossible without spending real money on live LLM calls!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01 FastAPI Basics` (handlers + Pydantic) and `Phase 0.1` Lesson 07/11/22 (functions, context managers, `BaseSettings`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `05 APIRouter`, `06 Auth & API Security` (`Depends(require_api_key)`), `07 Lifespan` (`Depends(..., scope="lifespan")`), and `08 Testing` (`app.dependency_overrides` to fake the LLM for free!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Dependency Injection (`Depends`) is FastAPI's signature superpower** and appears in nearly every production FastAPI codebase and interview. It separates *what* an endpoint needs from *how* those shared resources are built, cached, cleaned up, and mocked in tests.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Dependency}$ | A callable (function or class) that builds and hands over something an endpoint needs (like settings, a client, or the current user). |
| **`Depends(...)`** | The FastAPI marker telling the framework: *"Run this dependency before my endpoint and pass me its result."* |
| $\color{#0D47A1}\mathbf{Dependency\space Injection\space (DI)}$ | FastAPI automatically resolving, building, and handing dependencies into your handler—instead of the handler creating them itself. |
| **`yield` Dependency** | A dependency that runs setup, hands a live resource over with `yield`, and runs guaranteed `try/finally` cleanup after the response. |
| $\color{#00695C}\mathbf{Sub\text{-}Dependency}$ | A dependency function that itself asks for *another* dependency (e.g., `get_llm_client` asks for `get_settings`). |
| **`Annotated[T, Depends(...)]`** | The modern Python type alias pattern letting you name an injected dependency once and reuse it cleanly across endpoints. |
| $\color{#4A148C}\mathbf{Class\space Dependency}$ | Using a Python class inside `Depends(MyClass)` so its `__init__` parameters automatically fill from the incoming HTTP request. |
| **`dependencies=[...]`** | Attaching dependencies to a route, router, or app strictly for their **side-effect** (auth check, rate limit) when you don't need a return value. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Kitchen Prep Station}}$

In a busy restaurant kitchen, line cooks don't run to the walk-in freezer or wash pans individually before every dish. A dedicated **prep station** hands each cook ready, portioned ingredients the moment an order arrives—and clears away dirty pans afterwards.

FastAPI's **Dependency Injection** is that prep station:
* You write **how** to prepare an ingredient (the LLM client, settings, auth check, or DB session) **in one place**.
* Every endpoint simply **declares what it needs** as a parameter (`client: ClientDep`), and FastAPI prepares and injects it automatically!

```mermaid
flowchart TD
    EP["🚀 Endpoint: POST /chat"] -->|"Depends()"| U["🔐 get_current_user"]
    EP -->|"Depends()"| L["🤖 get_llm_client"]
    U -->|"Depends()"| S["⚙️ get_settings<br/>(Cached: Runs ONCE per Request!)"]
    L -->|"Depends()"| S

    style EP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style U fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style L fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style S fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Declare **what** your endpoint needs as a parameter; let FastAPI figure out **how and in what order** to build, cache, share, and clean it up—and swap any piece for a fake in tests without touching a single line of endpoint code!

**The Old / Painful Way Without DI:** Creating global singletons at module import time or rebuilding `OpenAI()` inside every route handler means scattered setup, repeated slow initialization, leaked DB handles, and tests that require live network keys just to import your app.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Function dependencies (`Depends(get_llm)`), the modern **`Annotated`** alias pattern, **`yield` dependencies** (`try/finally` DB cleanup), decorator-level **`dependencies=[Depends(...)]`** for auth/rate limits, and **`app.dependency_overrides`** for free deterministic tests.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Clean Grouping & Singletons):** **Class dependencies** for reusable query filters (`Pagination`) and **`@lru_cache`** on static immutable settings.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Edge Cases):** Disabling per-request caching (`Depends(fn, use_cache=False)`) when a dependency must deliberately return a fresh value multiple times within one request.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 A Dependency Is Just a Callable (and Its 3 Forms)}}$

At its simplest, a dependency is just any Python function you hand to `Depends(...)`:

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def get_model_config() -> dict:             # Just a plain Python function!
    return {"model": "gpt-4o-mini", "temp": 0.0}

@app.get("/config")
def read_config(cfg: dict = Depends(get_model_config)):   # FastAPI calls get_model_config() for you!
    return cfg
```

Depending on whether you need a plain value, a cluster of request parameters, or guaranteed cleanup, dependencies come in **three forms**:

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form A: Function Dependency}}$ (`🟢 Core — ~90% of Cases`)
* **What & why:** A plain `def` or `async def` function that `return`s a value (settings, an authenticated user, a client).
* **Key Features:** Easiest to read, compose, and override in tests; works with sync or `async` functions.
* **Syntax:** `def get_user(...): return user` → `user = Depends(get_user)`
* **✅ Use when:** Returning a value, running a check, or building an object that needs no post-request teardown.
* **🚫 Avoid when → use Form B or C:** Grouping many query parameters (`Pagination` → Class) or closing a connection afterwards (`yield` → Form C).
* **⚠️ Critical Trap:** Pass the function *object itself*—**`Depends(get_model_config)` with NO parentheses!** Writing `Depends(get_model_config())` calls the function immediately and breaks FastAPI!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form B: Class Dependency}}$ (`🟡 Occasional — Grouping Request Params`)
* **What & why:** Passing a class to `Depends(Pagination)` tells FastAPI to inspect its `__init__` parameters, read them from the HTTP query/path/body automatically, and inject the constructed object.
* **Key Features:** Keeps endpoint signatures clean when 5 endpoints share the same search filters or pagination knobs.
* **Syntax:**
  ```python
  class Pagination:
      def __init__(self, limit: int = 20, offset: int = 0):
          self.limit = limit
          self.offset = offset

  @app.get("/chunks")
  def list_chunks(page: Pagination = Depends(Pagination)):   # `limit` & `offset` auto-read from ?limit=...
      return {"limit": page.limit, "offset": page.offset}
  ```
* **✅ Use when:** Several endpoints share the same group of query/filter parameters.
* **🚫 Avoid when → use Form A:** You only need a single simple value.
* **⚠️ Gotcha:** Write `Depends(Pagination)` (or shortcut `page: Pagination = Depends()`), never `Depends(Pagination())`!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form C:}}$ `yield` $\color{#283593}{\textsf{Dependency}}$ (`🟢 Core — Setup + Guaranteed Cleanup`)
* **What & why:** Does setup before the handler runs, hands the resource over with `yield`, and runs guaranteed cleanup **after** the HTTP response is sent—even if an error crashed the handler!
* **Key Features:** Replaces boilerplate `with` blocks inside every endpoint; protects DB and vector-store connection pools.
* **Syntax:** See §2.4 below.
* **✅ Use when:** Opening a resource that must be closed cleanly (PostgreSQL session, file handle, temporary HTTP client).
* **🚫 Avoid when → use Form A:** Returning plain config/data with nothing to close.
* **⚠️ Gotcha:** Always put cleanup inside **`finally:`** so exceptions inside the endpoint never skip cleanup!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 The Modern}}$ `Annotated` $\large\color{#BF360C}{\textsf{Form (Recommended)}}$ (`🟢 Core`)

Repeating `= Depends(...)` across 10 function parameters gets repetitive and confuses static type checkers when calling handlers directly in unit tests. Define the injected type **once** with `Annotated`:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def get_default_model() -> str:
    return "gpt-4o-mini"

# Define the reusable dependency alias ONCE:
ModelNameDep = Annotated[str, Depends(get_default_model)]

@app.get("/model")
def show_model(model: ModelNameDep):         # Clean, concise, and preserves full type safety!
    return {"model": model}
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Sub-Dependencies and Caching: Sharing Your LLM Client and Settings}}$ (`🟢 Core`)

Dependencies can request **other dependencies** (sub-dependencies). Watch how `get_llm_client` asks for `get_settings`, and note the **two levels of caching**:

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends, FastAPI
from pydantic import BaseModel

app = FastAPI()

class AppSettings(BaseModel):                # (Lesson 07 upgrades this to env-backed BaseSettings!)
    model_name: str = "gpt-4o-mini"
    temperature: float = 0.0

class SimpleLLMClient:
    def __init__(self, model_name: str, temperature: float):
        self.model_name = model_name
        self.temperature = temperature

    async def generate(self, prompt: str) -> str:
        return f"[{self.model_name} @ temp={self.temperature}] Answer to: {prompt}"

# 1. App-wide singleton cache (@lru_cache): builds immutable AppSettings ONCE across all requests!
@lru_cache
def get_settings() -> AppSettings:
    return AppSettings()

SettingsDep = Annotated[AppSettings, Depends(get_settings)]

# 2. Sub-dependency: depends on `SettingsDep`!
def get_llm_client(settings: SettingsDep) -> SimpleLLMClient:
    return SimpleLLMClient(settings.model_name, settings.temperature)

LLMClientDep = Annotated[SimpleLLMClient, Depends(get_llm_client)]

@app.post("/ask")
async def ask(prompt: str, llm: LLMClientDep):
    return {"reply": await llm.generate(prompt)}
```

* **Per-Request Cache (`use_cache=True` by default):** Within **one single HTTP request**, if both `get_llm_client` and `get_user` ask for `get_settings`, FastAPI runs `get_settings` **only once** and hands both the cached result.
* **App-Wide Cache (`@lru_cache`):** Ideal for **immutable** static configuration (`AppSettings`) built once at startup.

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{TWO SILENT CACHING TRAPS WITH @lru\_cache}}$
> 1. **Mutable Object Trap:** Never decorate a dependency returning a **mutable `dict` or `list`** (or per-user session state) with `@lru_cache`—every user across your entire server would silently share and mutate the same cached dictionary!
> 2. **Async Event-Loop Trap:** Never build an `asyncio`-bound HTTP pool or async DB client inside `@lru_cache` if it might be called during import or test collection before FastAPI's event loop starts. Use **`lifespan`** (or FastAPI `0.166`'s **`Depends(..., scope="lifespan")`**) taught in **`Lesson 07`** for async client pools!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4}}$ `yield` $\large\color{#BF360C}{\textsf{Dependencies: Setup + Guaranteed Cleanup}}$ (`🟢 Core`)

```python
def get_db_session():
    db = {"connected": True, "session": "db-conn-1"}   # 1. Setup runs BEFORE endpoint
    try:
        yield db                                       # 2. Hands DB session into your handler
    finally:
        db["connected"] = False                        # 3. Cleanup ALWAYS runs AFTER response—even on crash!
```

```diff
- ❌ CONNECTION POOL LEAK TRAP (No try/finally around yield!):
- def get_db():
-     db = open_session()
-     yield db
-     db.close()        # 💣 SKIPPED if the endpoint raises any exception! Connections leak forever!

+ ✅ LEAK-PROOF CLEANUP:
+ def get_db():
+     db = open_session()
+     try:
+         yield db
+     finally:
+         db.close()    # 🛡️ Runs 100% of the time—success OR unhandled exception!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Where to Attach a Dependency (4 Scopes)}}$ (`🟢 Core`)

Pick the attachment scope based on **whether you need a return value** and **how broadly it applies**:

```python
from fastapi import APIRouter, Depends, FastAPI

def require_api_key():
    # (Full auth logic built in Lesson 06!)
    pass

# 1. Parameter Scope — when your handler NEEDS the returned value:
@app.get("/ask")
async def ask(llm: LLMClientDep): ...

# 2. Route Decorator Scope — when you only need the side-effect (auth / rate limit, NO value needed):
@app.post("/generate", dependencies=[Depends(require_api_key)])
async def generate(): ...

# 3. Router Scope — protect an ENTIRE feature group (covered in Lesson 05):
protected_router = APIRouter(prefix="/admin", dependencies=[Depends(require_api_key)])

# 4. Global App Scope — enforce on EVERY route across the whole API:
# locked_app = FastAPI(dependencies=[Depends(require_api_key)])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Swapping Real LLMs for Fakes in Tests}}$ (`🟢 Core`)

Because `ask()` receives `llm` through `Depends(get_llm_client)`, you can swap out an expensive real LLM for a free instant fake in **one line** without editing `ask()`:

```python
class FakeLLMClient:
    async def generate(self, prompt: str) -> str:
        return f"FAKE_REPLY: {prompt}"

# Inside tests (expanded cleanly with pytest fixtures in Lesson 08!):
app.dependency_overrides[get_llm_client] = lambda: FakeLLMClient()
# ... run TestClient calls for $0.00 ...
app.dependency_overrides.clear()    # Always clear overrides when test ends!
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: How FastAPI Resolves Dependencies}}$
> Before calling your endpoint, FastAPI walks the **dependency graph** (like our Mermaid chart above), checks whether each node is already cached for the current request, executes `yield` setup blocks in topological order, passes the resolved values into your function, waits for the response, and finally runs all `yield` `finally:` teardowns in reverse order.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In production AI gateways (`Module 1.1 Milestone`), DI keeps every concern cleanly separated:
* $\color{#0288D1}\bullet$ **`SettingsDep`** loads `.env` secrets once (`Lesson 07`).
* $\color{#00897B}\bullet$ **`LLMClientDep`** injects a shared provider/router client (`Module 1.2`).
* $\color{#512DA8}\bullet$ **`dependencies=[Depends(require_api_key)]`** gates protected routes (`Lesson 06`) while keeping `/health` public.
* $\color{#E65100}\bullet$ **`app.dependency_overrides`** lets CI/CD run full endpoint tests in milliseconds with **$0.00 API cost** (`Lesson 08`).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Handling timeouts, retries & failing upstream providers cleanly** → next lesson (`03 Error Handling and Resilience`)
> * $\color{#0288D1}\bullet$ **Organizing feature routers with `APIRouter`** → `05 Structure — APIRouter, Middleware, CORS`
> * $\color{#0288D1}\bullet$ **Building real API-key and JWT auth dependencies** → `06 Authentication and API Security`
> * $\color{#0288D1}\bullet$ **Environment-backed `BaseSettings` & startup-scoped `lifespan` / `Depends(..., scope="lifespan")` resources** → `07 Config, Lifespan and Background Tasks`
> * $\color{#0288D1}\bullet$ **Writing full `pytest` fixtures with `dependency_overrides`** → `08 Testing with Pytest and TestClient`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :--- | :--- |
| **Dependency Form** | Function vs. Class vs. `yield` | **Function** to return a value (90% default) · **Class** to bundle query filters · **`yield` + `try/finally`** for any resource needing cleanup! |
| **Attachment Style** | `Annotated` param vs. `dependencies=[...]` | **`Annotated` param** when the handler needs the value (`llm`) · **`dependencies=[...]`** when you only want the check to run (auth, rate limit). |
| **Caching** | Per-request (default) vs. `@lru_cache` | Default for per-request logic/users · **`@lru_cache`** strictly for static immutable `Settings` (use `lifespan` in `07` for async clients!). |
| **Syntax Style** | `= Depends(...)` vs. **`Annotated[T, Depends(...)]`** | Prefer **`Annotated`**—define once, zero signature clutter, and cleanly testable! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Dependency runs at startup or crashes on `Depends(get_x())`** | Passed `get_x()` *with parentheses* (called it immediately) instead of passing the callable. | Pass the function itself: **`Depends(get_x)`** (no `()`!). |
| **Database connection pool runs dry after exceptions** *(Silent Leak!)* | Wrote cleanup *after* `yield` without `try / finally`, skipping close on handler crashes. | Always wrap `yield` inside **`try: yield res finally: res.close()`**. |
| **User A sees data mutated by User B** *(Silent Trap!)* | Decorated a dependency returning a mutable `dict`/`list` with `@lru_cache`! | Never `@lru_cache` mutable/per-user state—cache only immutable `Settings`. |
| **Test overrides bleed into unrelated tests** *(Silent Trap!)* | Forgot to clear `app.dependency_overrides` after a test finished. | Always run `app.dependency_overrides.clear()` in a `yield` test fixture (`08`). |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

@lru_cache                                           # App-wide cache for IMMUTABLE config
def get_settings(): return {"model": "gpt-4o-mini"}
SettingsDep = Annotated[dict, Depends(get_settings)]

def get_db():                                        # Resource cleanup via yield
    db = open_session()
    try:
        yield db
    finally:
        db.close()

@app.post("/chat", dependencies=[Depends(auth_check)])   # Run-only check (no return value)
async def chat(settings: SettingsDep, db=Depends(get_db)): ...

# In tests:
app.dependency_overrides[get_settings] = lambda: {"model": "fake-test"}
```

* $\color{#2E7D32}\bullet$ **Pass the callable (`Depends(fn)`), never `Depends(fn())`!**
* $\color{#2E7D32}\bullet$ **Sub-dependencies** run **once per request** by default; `@lru_cache` is strictly for static immutable settings.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you share an LLM client or database session across FastAPI endpoints, and how does that help with automated testing?"* → Inject them via **`Depends`** (preferably using `Annotated` type aliases), using **`yield` + `try/finally`** for connections needing guaranteed cleanup after each request and **`@lru_cache`** / **`lifespan`** (`07`) for shared app-wide clients. In tests, **`app.dependency_overrides`** swaps the real LLM client for a deterministic fake in one line—keeping tests fast, free, and isolated.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Architecture Check:** Why is injecting your LLM client via `Depends(get_llm_client)` far better than creating a fresh `OpenAI()` inside every route handler—or putting a global client at the top of `main.py`?
2. **Leak Spotter:** A developer writes this database dependency:
   ```python
   def get_db():
       db = open_connection()
       yield db
       db.close()
   ```
   What happens if an AI endpoint raises a `ValueError` halfway through processing a request—and what two-line change fixes it?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Why DI Beats Both Inline Setup and Globals}}$
* $\color{#0288D1}\bullet$ **Centralized setup:** Configure model defaults and credentials once in one dependency instead of duplicating setup in 10 routes.
* $\color{#2E7D32}\bullet$ **Easy testing (`dependency_overrides`):** You can swap the real paid LLM client for a fast, free fake in tests without editing endpoint code or importing live network keys!
* $\color{#512DA8}\bullet$ **Clean lifecycle & sub-dependencies:** Dependencies compose cleanly (`get_llm` → `get_settings`) and cache automatically within each request.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Fixing the Missing try/finally Resource Leak}}$
* $\color{#D32F2F}\bullet$ **What breaks:** If an unhandled error raises inside the endpoint, FastAPI re-raises the exception at `yield db`—skipping `db.close()` completely and **leaking open connections** until your database rejects new users!
* $\color{#2E7D32}\bullet$ **Fix:** Wrap `yield db` in **`try / finally`**:
  ```python
  def get_db():
      db = open_connection()
      try:
          yield db
      finally:
          db.close()   # Guaranteed cleanup even if the endpoint crashes!
  ```

---

🎉 **Lesson Complete!** Your endpoints now receive shared settings, clients, and safe DB sessions via `Depends`. Next, how do you protect those endpoints when an upstream LLM provider **hangs, rate-limits (`429`), or goes down (`503`)**? Continue to [03 Error Handling and Resilience →](03%20Error%20Handling%20and%20Resilience.md)

</details>
```

---

Save this file to `Phase 1 - AI API Mechanics/Module 1.1 - AI Service Layer/02 Dependency Injection.md`. Reply **"next"** when ready for **Turn 3 of 27**: **`03 Error Handling and Resilience.md`**!
next


<environment_details>
Message time: 2026-12-13T15:00:38Z
Working directory: D:\Code\github_repo\personal\notes\NotionExport\AI\AI-Learinig-Path
Workspace root folder: D:\Code\github_repo\personal
Active file: Phase 0 - Foundations\Phase 0.3 - Core AI Constructs\0.3.4 Milestone - Document Splitter.md
Visible files:
  Phase 0 - Foundations\Phase 0.3 - Core AI Constructs\0.3.4 Milestone - Document Splitter.md
Open tabs:
  Phase 0 - Foundations/Phase 0.3 - Core AI Constructs/0.3.4 Milestone - Document Splitter.md
</environment_details><|end|><|start|>startup<|channel|>Let me continue saving files as requested.<|end|><|start|><|start|>assistant to=write<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="content">
# $\Huge\color{#0D47A1}{\textsf{02 — Dependency Injection in FastAPI}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 2 of 11** · [← Prev: 01 FastAPI Basics for AI Services](01%20FastAPI%20Basics%20for%20AI%20Services.md) · [Phase 1 Index](../README.md) · [Next: 03 Error Handling and Resilience →](03%20Error%20Handling%20and%20Resilience.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `01`, you built a single `/chat` endpoint. Once your AI service grows to 10 endpoints (`/chat`, `/summarize`, `/embed`, `/classify`), every route needs the exact same shared ingredients: **your LLM client**, **configuration & API keys**, a **database session**, and **auth checks**. Copy-pasting setup inside every handler—or stuffing global clients everywhere—makes configuration messy, leaks database connections, and makes unit testing impossible without spending real money on live LLM calls!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01 FastAPI Basics` (handlers + Pydantic) and `Phase 0.1` Lesson 07/11/22 (functions, context managers, `BaseSettings`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `05 APIRouter`, `06 Auth & API Security` (`Depends(require_api_key)`), `07 Lifespan` (`Depends(..., scope="lifespan")`), and `08 Testing` (`app.dependency_overrides` to fake the LLM for free!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Dependency Injection (`Depends`) is FastAPI's signature superpower** and appears in nearly every production FastAPI codebase and interview. It separates *what* an endpoint needs from *how* those shared resources are built, cached, cleaned up, and mocked in tests.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Dependency}$ | A callable (function or class) that builds and hands over something an endpoint needs (like settings, a client, or the current user). |
| **`Depends(...)`** | The FastAPI marker telling the framework: *"Run this dependency before my endpoint and pass me its result."* |
| $\color{#0D47A1}\mathbf{Dependency\space Injection\space (DI)}$ | FastAPI automatically resolving, building, and handing dependencies into your handler—instead of the handler creating them itself. |
| **`yield` Dependency** | A dependency that runs setup, hands a live resource over with `yield`, and runs guaranteed `try/finally` cleanup after the response. |
| $\color{#00695C}\mathbf{Sub\text{-}Dependency}$ | A dependency function that itself asks for *another* dependency (e.g., `get_llm_client` asks for `get_settings`). |
| **`Annotated[T, Depends(...)]`** | The modern Python type alias pattern letting you name an injected dependency once and reuse it cleanly across endpoints. |
| $\color{#4A148C}\mathbf{Class\space Dependency}$ | Using a Python class inside `Depends(MyClass)` so its `__init__` parameters automatically fill from the incoming HTTP request. |
| **`dependencies=[...]`** | Attaching dependencies to a route, router, or app strictly for their **side-effect** (auth check, rate limit) when you don't need a return value. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Kitchen Prep Station}}$

In a busy restaurant kitchen, line cooks don't run to the walk-in freezer or wash pans individually before every dish. A dedicated **prep station** hands each cook ready, portioned ingredients the moment an order arrives—and clears away dirty pans afterwards.

FastAPI's **Dependency Injection** is that prep station:
* You write **how** to prepare an ingredient (the LLM client, settings, auth check, or DB session) **in one place**.
* Every endpoint simply **declares what it needs** as a parameter (`client: ClientDep`), and FastAPI prepares and injects it automatically!

```mermaid
flowchart TD
    EP["🚀 Endpoint: POST /chat"] -->|"Depends()"| U["🔐 get_current_user"]
    EP -->|"Depends()"| L["🤖 get_llm_client"]
    U -->|"Depends()"| S["⚙️ get_settings<br/>(Cached: Runs ONCE per Request!)"]
    L -->|"Depends()"| S

    style EP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style U fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style L fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style S fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Declare **what** your endpoint needs as a parameter; let FastAPI figure out **how and in what order** to build, cache, share, and clean it up—and swap any piece for a fake in tests without touching a single line of endpoint code!

**The Old / Painful Way Without DI:** Creating global singletons at module import time or rebuilding `OpenAI()` inside every route handler means scattered setup, repeated slow initialization, leaked DB handles, and tests that require live network keys just to import your app.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Function dependencies (`Depends(get_llm)`), the modern **`Annotated`** alias pattern, **`yield` dependencies** (`try/finally` DB cleanup), decorator-level **`dependencies=[Depends(...)]`** for auth/rate limits, and **`app.dependency_overrides`** for free deterministic tests.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Clean Grouping & Singletons):** **Class dependencies** for reusable query filters (`Pagination`) and **`@lru_cache`** on static immutable settings.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Edge Cases):** Disabling per-request caching (`Depends(fn, use_cache=False)`) when a dependency must deliberately return a fresh value multiple times within one request.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 A Dependency Is Just a Callable (and Its 3 Forms)}}$

At its simplest, a dependency is just any Python function you hand to `Depends(...)`:

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def get_model_config() -> dict:             # Just a plain Python function!
    return {"model": "gpt-4o-mini", "temp": 0.0}

@app.get("/config")
def read_config(cfg: dict = Depends(get_model_config)):   # FastAPI calls get_model_config() for you!
    return cfg
```

Depending on whether you need a plain value, a cluster of request parameters, or guaranteed cleanup, dependencies come in **three forms**:

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form A: Function Dependency}}$ (`🟢 Core — ~90% of Cases`)
* **What & why:** A plain `def` or `async def` function that `return`s a value (settings, an authenticated user, a client).
* **Key Features:** Easiest to read, compose, and override in tests; works with sync or `async` functions.
* **Syntax:** `def get_user(...): return user` → `user = Depends(get_user)`
* **✅ Use when:** Returning a value, running a check, or building an object that needs no post-request teardown.
* **🚫 Avoid when → use Form B or C:** Grouping many query parameters (`Pagination` → Class) or closing a connection afterwards (`yield` → Form C).
* **⚠️ Critical Trap:** Pass the function *object itself*—**`Depends(get_model_config)` with NO parentheses!** Writing `Depends(get_model_config())` calls the function immediately and breaks FastAPI!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form B: Class Dependency}}$ (`🟡 Occasional — Grouping Request Params`)
* **What & why:** Passing a class to `Depends(Pagination)` tells FastAPI to inspect its `__init__` parameters, read them from the HTTP query/path/body automatically, and inject the constructed object.
* **Key Features:** Keeps endpoint signatures clean when 5 endpoints share the same search filters or pagination knobs.
* **Syntax:**
  ```python
  class Pagination:
      def __init__(self, limit: int = 20, offset: int = 0):
          self.limit = limit
          self.offset = offset

  @app.get("/chunks")
  def list_chunks(page: Pagination = Depends(Pagination)):   # `limit` & `offset` auto-read from ?limit=...
      return {"limit": page.limit, "offset": page.offset}
  ```
* **✅ Use when:** Several endpoints share the same group of query/filter parameters.
* **🚫 Avoid when → use Form A:** You only need a single simple value.
* **⚠️ Gotcha:** Write `Depends(Pagination)` (or shortcut `page: Pagination = Depends()`), never `Depends(Pagination())`!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form C:}}$ `yield` $\color{#283593}{\textsf{Dependency}}$ (`🟢 Core — Setup + Guaranteed Cleanup`)
* **What & why:** Does setup before the handler runs, hands the resource over with `yield`, and runs guaranteed cleanup **after** the HTTP response is sent—even if an error crashed the handler!
* **Key Features:** Replaces boilerplate `with` blocks inside every endpoint; protects DB and vector-store connection pools.
* **Syntax:** See §2.4 below.
* **✅ Use when:** Opening a resource that must be closed cleanly (PostgreSQL session, file handle, temporary HTTP client).
* **🚫 Avoid when → use Form A:** Returning plain config/data with nothing to close.
* **⚠️ Gotcha:** Always put cleanup inside **`finally:`** so exceptions inside the endpoint never skip cleanup!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 The Modern}}$ `Annotated` $\large\color{#BF360C}{\textsf{Form (Recommended)}}$ (`🟢 Core`)

Repeating `= Depends(...)` across 10 function parameters gets repetitive and confuses static type checkers when calling handlers directly in unit tests. Define the injected type **once** with `Annotated`:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def get_default_model() -> str:
    return "gpt-4o-mini"

# Define the reusable dependency alias ONCE:
ModelNameDep = Annotated[str, Depends(get_default_model)]

@app.get("/model")
def show_model(model: ModelNameDep):         # Clean, concise, and preserves full type safety!
    return {"model": model}
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Sub-Dependencies and Caching: Sharing Your LLM Client and Settings}}$ (`🟢 Core`)

Dependencies can request **other dependencies** (sub-dependencies). Watch how `get_llm_client` asks for `get_settings`, and note the **two levels of caching**:

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends, FastAPI
from pydantic import BaseModel

app = FastAPI()

class AppSettings(BaseModel):                # (Lesson 07 upgrades this to env-backed BaseSettings!)
    model_name: str = "gpt-4o-mini"
    temperature: float = 0.0

class SimpleLLMClient:
    def __init__(self, model_name: str, temperature: float):
        self.model_name = model_name
        self.temperature = temperature

    async def generate(self, prompt: str) -> str:
        return f"[{self.model_name} @ temp={self.temperature}] Answer to: {prompt}"

# 1. App-wide singleton cache (@lru_cache): builds immutable AppSettings ONCE across all requests!
@lru_cache
def get_settings() -> AppSettings:
    return AppSettings()

SettingsDep = Annotated[AppSettings, Depends(get_settings)]

# 2. Sub-dependency: depends on `SettingsDep`!
def get_llm_client(settings: SettingsDep) -> SimpleLLMClient:
    return SimpleLLMClient(settings.model_name, settings.temperature)

LLMClientDep = Annotated[SimpleLLMClient, Depends(get_llm_client)]

@app.post("/ask")
async def ask(prompt: str, llm: LLMClientDep):
    return {"reply": await llm.generate(prompt)}
```

* **Per-Request Cache (`use_cache=True` by default):** Within **one single HTTP request**, if both `get_llm_client` and `get_user` ask for `get_settings`, FastAPI runs `get_settings` **only once** and hands both the cached result.
* **App-Wide Cache (`@lru_cache`):** Ideal for **immutable** static configuration (`AppSettings`) built once at startup.

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{TWO SILENT CACHING TRAPS WITH @lru\_cache}}$
> 1. **Mutable Object Trap:** Never decorate a dependency returning a **mutable `dict` or `list`** (or per-user session state) with `@lru_cache`—every user across your entire server would silently share and mutate the same cached dictionary!
> 2. **Async Event-Loop Trap:** Never build an `asyncio`-bound HTTP pool or async DB client inside `@lru_cache` if it might be called during import or test collection before FastAPI's event loop starts. Use **`lifespan`** (or FastAPI `0.166`'s **`Depends(..., scope="lifespan")`**) taught in **`Lesson 07`** for async client pools!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4}}$ `yield` $\large\color{#BF360C}{\textsf{Dependencies: Setup + Guaranteed Cleanup}}$ (`🟢 Core`)

```python
def get_db_session():
    db = {"connected": True, "session": "db-conn-1"}   # 1. Setup runs BEFORE endpoint
    try:
        yield db                                       # 2. Hands DB session into your handler
    finally:
        db["connected"] = False                        # 3. Cleanup ALWAYS runs AFTER response—even on crash!
```

```diff
- ❌ CONNECTION POOL LEAK TRAP (No try/finally around yield!):
- def get_db():
-     db = open_session()
-     yield db
-     db.close()        # 💣 SKIPPED if the endpoint raises any exception! Connections leak forever!

+ ✅ LEAK-PROOF CLEANUP:
+ def get_db():
+     db = open_session()
+     try:
+         yield db
+     finally:
+         db.close()    # 🛡️ Runs 100% of the time—success OR unhandled exception!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Where to Attach a Dependency (4 Scopes)}}$ (`🟢 Core`)

Pick the attachment scope based on **whether you need a return value** and **how broadly it applies**:

```python
from fastapi import APIRouter, Depends, FastAPI

def require_api_key():
    # (Full auth logic built in Lesson 06!)
    pass

# 1. Parameter Scope — when your handler NEEDS the returned value:
@app.get("/ask")
async def ask(llm: LLMClientDep): ...

# 2. Route Decorator Scope — when you only need the side-effect (auth / rate limit, NO value needed):
@app.post("/generate", dependencies=[Depends(require_api_key)])
async def generate(): ...

# 3. Router Scope — protect an ENTIRE feature group (covered in Lesson 05):
protected_router = APIRouter(prefix="/admin", dependencies=[Depends(require_api_key)])

# 4. Global App Scope — enforce on EVERY route across the whole API:
# locked_app = FastAPI(dependencies=[Depends(require_api_key)])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Swapping Real LLMs for Fakes in Tests}}$ (`🟢 Core`)

Because `ask()` receives `llm` through `Depends(get_llm_client)`, you can swap out an expensive real LLM for a free instant fake in **one line** without editing `ask()`:

```python
class FakeLLMClient:
    async def generate(self, prompt: str) -> str:
        return f"FAKE_REPLY: {prompt}"

# Inside tests (expanded cleanly with pytest fixtures in Lesson 08!):
app.dependency_overrides[get_llm_client] = lambda: FakeLLMClient()
# ... run TestClient calls for $0.00 ...
app.dependency_overrides.clear()    # Always clear overrides when test ends!
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: How FastAPI Resolves Dependencies}}$
> Before calling your endpoint, FastAPI walks the **dependency graph** (like our Mermaid chart above), checks whether each node is already cached for the current request, executes `yield` setup blocks in topological order, passes the resolved values into your function, waits for the response, and finally runs all `yield` `finally:` teardowns in reverse order.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In production AI gateways (`Module 1.1 Milestone`), DI keeps every concern cleanly separated:
* $\color{#0288D1}\bullet$ **`SettingsDep`** loads `.env` secrets once (`Lesson 07`).
* $\color{#00897B}\bullet$ **`LLMClientDep`** injects a shared provider/router client (`Module 1.2`).
* $\color{#512DA8}\bullet$ **`dependencies=[Depends(require_api_key)]`** gates protected routes (`Lesson 06`) while keeping `/health` public.
* $\color{#E65100}\bullet$ **`app.dependency_overrides`** lets CI/CD run full endpoint tests in milliseconds with **$0.00 API cost** (`Lesson 08`).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Handling timeouts, retries & failing upstream providers cleanly** → next lesson (`03 Error Handling and Resilience`)
> * $\color{#0288D1}\bullet$ **Organizing feature routers with `APIRouter`** → `05 Structure — APIRouter, Middleware, CORS`
> * $\color{#0288D1}\bullet$ **Building real API-key and JWT auth dependencies** → `06 Authentication and API Security`
> * $\color{#0288D1}\bullet$ **Environment-backed `BaseSettings` & startup-scoped `lifespan` / `Depends(..., scope="lifespan")` resources** → `07 Config, Lifespan and Background Tasks`
> * $\color{#0288D1}\bullet$ **Writing full `pytest` fixtures with `dependency_overrides`** → `08 Testing with Pytest and TestClient`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :--- | :--- |
| **Dependency Form** | Function vs. Class vs. `yield` | **Function** to return a value (90% default) · **Class** to bundle query filters · **`yield` + `try/finally`** for any resource needing cleanup! |
| **Attachment Style** | `Annotated` param vs. `dependencies=[...]` | **`Annotated` param** when the handler needs the value (`llm`) · **`dependencies=[...]`** when you only want the check to run (auth, rate limit). |
| **Caching** | Per-request (default) vs. `@lru_cache` | Default for per-request logic/users · **`@lru_cache`** strictly for static immutable `Settings` (use `lifespan` in `07` for async clients!). |
| **Syntax Style** | `= Depends(...)` vs. **`Annotated[T, Depends(...)]`** | Prefer **`Annotated`**—define once, zero signature clutter, and cleanly testable! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Dependency runs at startup or crashes on `Depends(get_x())`** | Passed `get_x()` *with parentheses* (called it immediately) instead of passing the callable. | Pass the function itself: **`Depends(get_x)`** (no `()`!). |
| **Database connection pool runs dry after exceptions** *(Silent Leak!)* | Wrote cleanup *after* `yield` without `try / finally`, skipping close on handler crashes. | Always wrap `yield` inside **`try: yield res finally: res.close()`**. |
| **User A sees data mutated by User B** *(Silent Trap!)* | Decorated a dependency returning a mutable `dict`/`list` with `@lru_cache`! | Never `@lru_cache` mutable/per-user state—cache only immutable `Settings`. |
| **Test overrides bleed into unrelated tests** *(Silent Trap!)* | Forgot to clear `app.dependency_overrides` after a test finished. | Always run `app.dependency_overrides.clear()` in a `yield` test fixture (`08`). |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

@lru_cache                                           # App-wide cache for IMMUTABLE config
def get_settings(): return {"model": "gpt-4o-mini"}
SettingsDep = Annotated[dict, Depends(get_settings)]

def get_db():                                        # Resource cleanup via yield
    db = open_session()
    try:
        yield db
    finally:
        db.close()

@app.post("/chat", dependencies=[Depends(auth_check)])   # Run-only check (no return value)
async def chat(settings: SettingsDep, db=Depends(get_db)): ...

# In tests:
app.dependency_overrides[get_settings] = lambda: {"model": "fake-test"}
```

* $\color{#2E7D32}\bullet$ **Pass the callable (`Depends(fn)`), never `Depends(fn())`!**
* $\color{#2E7D32}\bullet$ **Sub-dependencies** run **once per request** by default; `@lru_cache` is strictly for static immutable settings.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you share an LLM client or database session across FastAPI endpoints, and how does that help with automated testing?"* → Inject them via **`Depends`** (preferably using `Annotated` type aliases), using **`yield` + `try/finally`** for connections needing guaranteed cleanup after each request and **`@lru_cache`** / **`lifespan`** (`07`) for shared app-wide clients. In tests, **`app.dependency_overrides`** swaps the real LLM client for a deterministic fake in one line—keeping tests fast, free, and isolated.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Architecture Check:** Why is injecting your LLM client via `Depends(get_llm_client)` far better than creating a fresh `OpenAI()` inside every route handler—or putting a global client at the top of `main.py`?
2. **Leak Spotter:** A developer writes this database dependency:
   ```python
   def get_db():
       db = open_connection()
       yield db
       db.close()
   ```
   What happens if an AI endpoint raises a `ValueError` halfway through processing a request—and what two-line change fixes it?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Why DI Beats Both Inline Setup and Globals}}$
* $\color{#0288D1}\bullet$ **Centralized setup:** Configure model defaults and credentials once in one dependency instead of duplicating setup in 10 routes.
* $\color{#2E7D32}\bullet$ **Easy testing (`dependency_overrides`):** You can swap the real paid LLM client for a fast, free fake in tests without editing endpoint code or importing live network keys!
* $\color{#512DA8}\bullet$ **Clean lifecycle & sub-dependencies:** Dependencies compose cleanly (`get_llm` → `get_settings`) and cache automatically within each request.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Fixing the Missing try/finally Resource Leak}}$
* $\color{#D32F2F}\bullet$ **What breaks:** If an unhandled error raises inside the endpoint, FastAPI re-raises the exception at `yield db`—skipping `db.close()` completely and **leaking open connections** until your database rejects new users!
* $\color{#2E7D32}\bullet$ **Fix:** Wrap `yield db` in **`try / finally`**:
  ```python
  def get_db():
      db = open_connection()
      try:
          yield db
      finally:
          db.close()   # Guaranteed cleanup even if the endpoint crashes!
  ```

---

🎉 **Lesson Complete!** Your endpoints now receive shared settings, clients, and safe DB sessions via `Depends`. Next, how do you protect those endpoints when an upstream LLM provider **hangs, rate-limits (`429`), or goes down (`503`)**? Continue to [03 Error Handling and Resilience →](03%20Error%20Handling%20and%20Resilience.md)

</details>
```

---

Save this file to `Phase 1 - AI API Mechanics/Module 1.1 - AI Service Layer/02 Dependency Injection.md`. Reply **"next"** when ready for **Turn 3 of 27**: **`03 Error Handling and Resilience.md`**!
next


<environment_details>
Message time: 2026-12-13T15:07:22Z
Working directory: D:\Code\github_repo\personal\notes\NotionExport\AI\AI-Learinig-Path
Workspace root folder: D:\Code\github_repo\personal
Active file: Phase 0 - Foundations\Phase 0.3 - Core AI Constructs\0.3.4 Milestone - Document Splitter.md
Visible files:
  Phase 0 - Foundations\Phase 0.3 - Core AI Constructs\0.3.4 Milestone - Document Splitter.md
Open tabs:
  Phase 0 - Foundations/Phase 0.3 - Core AI Constructs/0.3.4 Milestone - Document Splitter.md
</environment_details><|end|><|start|>startup<|message|>The user keeps giving me content to save. I'll save this file and reply "next".<|end|><|start|><|start|>assistant to=write<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="content">
# $\Huge\color{#0D47A1}{\textsf{02 — Dependency Injection in FastAPI}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 2 of 11** · [← Prev: 01 FastAPI Basics for AI Services](01%20FastAPI%20Basics%20for%20AI%20Services.md) · [Phase 1 Index](../README.md) · [Next: 03 Error Handling and Resilience →](03%20Error%20Handling%20and%20Resilience.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `01`, you built a single `/chat` endpoint. Once your AI service grows to 10 endpoints (`/chat`, `/summarize`, `/embed`, `/classify`), every route needs the exact same shared ingredients: **your LLM client**, **configuration & API keys**, a **database session**, and **auth checks**. Copy-pasting setup inside every handler—or stuffing global clients everywhere—makes configuration messy, leaks database connections, and makes unit testing impossible without spending real money on live LLM calls!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01 FastAPI Basics` (handlers + Pydantic) and `Phase 0.1` Lesson 07/11/22 (functions, context managers, `BaseSettings`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `05 APIRouter`, `06 Auth & API Security` (`Depends(require_api_key)`), `07 Lifespan` (`Depends(..., scope="lifespan")`), and `08 Testing` (`app.dependency_overrides` to fake the LLM for free!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Dependency Injection (`Depends`) is FastAPI's signature superpower** and appears in nearly every production FastAPI codebase and interview. It separates *what* an endpoint needs from *how* those shared resources are built, cached, cleaned up, and mocked in tests.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Dependency}$ | A callable (function or class) that builds and hands over something an endpoint needs (like settings, a client, or the current user). |
| **`Depends(...)`** | The FastAPI marker telling the framework: *"Run this dependency before my endpoint and pass me its result."* |
| $\color{#0D47A1}\mathbf{Dependency\space Injection\space (DI)}$ | FastAPI automatically resolving, building, and handing dependencies into your handler—instead of the handler creating them itself. |
| **`yield` Dependency** | A dependency that runs setup, hands a live resource over with `yield`, and runs guaranteed `try/finally` cleanup after the response. |
| $\color{#00695C}\mathbf{Sub\text{-}Dependency}$ | A dependency function that itself asks for *another* dependency (e.g., `get_llm_client` asks for `get_settings`). |
| **`Annotated[T, Depends(...)]`** | The modern Python type alias pattern letting you name an injected dependency once and reuse it cleanly across endpoints. |
| $\color{#4A148C}\mathbf{Class\space Dependency}$ | Using a Python class inside `Depends(MyClass)` so its `__init__` parameters automatically fill from the incoming HTTP request. |
| **`dependencies=[...]`** | Attaching dependencies to a route, router, or app strictly for their **side-effect** (auth check, rate limit) when you don't need a return value. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Kitchen Prep Station}}$

In a busy restaurant kitchen, line cooks don't run to the walk-in freezer or wash pans individually before every dish. A dedicated **prep station** hands each cook ready, portioned ingredients the moment an order arrives—and clears away dirty pans afterwards.

FastAPI's **Dependency Injection** is that prep station:
* You write **how** to prepare an ingredient (the LLM client, settings, auth check, or DB session) **in one place**.
* Every endpoint simply **declares what it needs** as a parameter (`client: ClientDep`), and FastAPI prepares and injects it automatically!

```mermaid
flowchart TD
    EP["🚀 Endpoint: POST /chat"] -->|"Depends()"| U["🔐 get_current_user"]
    EP -->|"Depends()"| L["🤖 get_llm_client"]
    U -->|"Depends()"| S["⚙️ get_settings<br/>(Cached: Runs ONCE per Request!)"]
    L -->|"Depends()"| S

    style EP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style U fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style L fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style S fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Declare **what** your endpoint needs as a parameter; let FastAPI figure out **how and in what order** to build, cache, share, and clean it up—and swap any piece for a fake in tests without touching a single line of endpoint code!

**The Old / Painful Way Without DI:** Creating global singletons at module import time or rebuilding `OpenAI()` inside every route handler means scattered setup, repeated slow initialization, leaked DB handles, and tests that require live network keys just to import your app.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Function dependencies (`Depends(get_llm)`), the modern **`Annotated`** alias pattern, **`yield` dependencies** (`try/finally` DB cleanup), decorator-level **`dependencies=[Depends(...)]`** for auth/rate limits, and **`app.dependency_overrides`** for free deterministic tests.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Clean Grouping & Singletons):** **Class dependencies** for reusable query filters (`Pagination`) and **`@lru_cache`** on static immutable settings.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Edge Cases):** Disabling per-request caching (`Depends(fn, use_cache=False)`) when a dependency must deliberately return a fresh value multiple times within one request.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 A Dependency Is Just a Callable (and Its 3 Forms)}}$

At its simplest, a dependency is just any Python function you hand to `Depends(...)`:

```python
from fastapi import Depends, FastAPI

app = FastAPI()

def get_model_config() -> dict:             # Just a plain Python function!
    return {"model": "gpt-4o-mini", "temp": 0.0}

@app.get("/config")
def read_config(cfg: dict = Depends(get_model_config)):   # FastAPI calls get_model_config() for you!
    return cfg
```

Depending on whether you need a plain value, a cluster of request parameters, or guaranteed cleanup, dependencies come in **three forms**:

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form A: Function Dependency}}$ (`🟢 Core — ~90% of Cases`)
* **What & why:** A plain `def` or `async def` function that `return`s a value (settings, an authenticated user, a client).
* **Key Features:** Easiest to read, compose, and override in tests; works with sync or `async` functions.
* **Syntax:** `def get_user(...): return user` → `user = Depends(get_user)`
* **✅ Use when:** Returning a value, running a check, or building an object that needs no post-request teardown.
* **🚫 Avoid when → use Form B or C:** Grouping many query parameters (`Pagination` → Class) or closing a connection afterwards (`yield` → Form C).
* **⚠️ Critical Trap:** Pass the function *object itself*—**`Depends(get_model_config)` with NO parentheses!** Writing `Depends(get_model_config())` calls the function immediately and breaks FastAPI!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form B: Class Dependency}}$ (`🟡 Occasional — Grouping Request Params`)
* **What & why:** Passing a class to `Depends(Pagination)` tells FastAPI to inspect its `__init__` parameters, read them from the HTTP query/path/body automatically, and inject the constructed object.
* **Key Features:** Keeps endpoint signatures clean when 5 endpoints share the same search filters or pagination knobs.
* **Syntax:**
  ```python
  class Pagination:
      def __init__(self, limit: int = 20, offset: int = 0):
          self.limit = limit
          self.offset = offset

  @app.get("/chunks")
  def list_chunks(page: Pagination = Depends(Pagination)):   # `limit` & `offset` auto-read from ?limit=...
      return {"limit": page.limit, "offset": page.offset}
  ```
* **✅ Use when:** Several endpoints share the same group of query/filter parameters.
* **🚫 Avoid when → use Form A:** You only need a single simple value.
* **⚠️ Gotcha:** Write `Depends(Pagination)` (or shortcut `page: Pagination = Depends()`), never `Depends(Pagination())`!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Form C:}}$ `yield` $\color{#283593}{\textsf{Dependency}}$ (`🟢 Core — Setup + Guaranteed Cleanup`)
* **What & why:** Does setup before the handler runs, hands the resource over with `yield`, and runs guaranteed cleanup **after** the HTTP response is sent—even if an error crashed the handler!
* **Key Features:** Replaces boilerplate `with` blocks inside every endpoint; protects DB and vector-store connection pools.
* **Syntax:** See §2.4 below.
* **✅ Use when:** Opening a resource that must be closed cleanly (PostgreSQL session, file handle, temporary HTTP client).
* **🚫 Avoid when → use Form A:** Returning plain config/data with nothing to close.
* **⚠️ Gotcha:** Always put cleanup inside **`finally:`** so exceptions inside the endpoint never skip cleanup!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 The Modern}}$ `Annotated` $\large\color{#BF360C}{\textsf{Form (Recommended)}}$ (`🟢 Core`)

Repeating `= Depends(...)` across 10 function parameters gets repetitive and confuses static type checkers when calling handlers directly in unit tests. Define the injected type **once** with `Annotated`:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

def get_default_model() -> str:
    return "gpt-4o-mini"

# Define the reusable dependency alias ONCE:
ModelNameDep = Annotated[str, Depends(get_default_model)]

@app.get("/model")
def show_model(model: ModelNameDep):         # Clean, concise, and preserves full type safety!
    return {"model": model}
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Sub-Dependencies and Caching: Sharing Your LLM Client and Settings}}$ (`🟢 Core`)

Dependencies can request **other dependencies** (sub-dependencies). Watch how `get_llm_client` asks for `get_settings`, and note the **two levels of caching**:

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends, FastAPI
from pydantic import BaseModel

app = FastAPI()

class AppSettings(BaseModel):                # (Lesson 07 upgrades this to env-backed BaseSettings!)
    model_name: str = "gpt-4o-mini"
    temperature: float = 0.0

class SimpleLLMClient:
    def __init__(self, model_name: str, temperature: float):
        self.model_name = model_name
        self.temperature = temperature

    async def generate(self, prompt: str) -> str:
        return f"[{self.model_name} @ temp={self.temperature}] Answer to: {prompt}"

# 1. App-wide singleton cache (@lru_cache): builds immutable AppSettings ONCE across all requests!
@lru_cache
def get_settings() -> AppSettings:
    return AppSettings()

SettingsDep = Annotated[AppSettings, Depends(get_settings)]

# 2. Sub-dependency: depends on `SettingsDep`!
def get_llm_client(settings: SettingsDep) -> SimpleLLMClient:
    return SimpleLLMClient(settings.model_name, settings.temperature)

LLMClientDep = Annotated[SimpleLLMClient, Depends(get_llm_client)]

@app.post("/ask")
async def ask(prompt: str, llm: LLMClientDep):
    return {"reply": await llm.generate(prompt)}
```

* **Per-Request Cache (`use_cache=True` by default):** Within **one single HTTP request**, if both `get_llm_client` and `get_user` ask for `get_settings`, FastAPI runs `get_settings` **only once** and hands both the cached result.
* **App-Wide Cache (`@lru_cache`):** Ideal for **immutable** static configuration (`AppSettings`) built once at startup.

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{TWO SILENT CACHING TRAPS WITH @lru\_cache}}$
> 1. **Mutable Object Trap:** Never decorate a dependency returning a **mutable `dict` or `list`** (or per-user session state) with `@lru_cache`—every user across your entire server would silently share and mutate the same cached dictionary!
> 2. **Async Event-Loop Trap:** Never build an `asyncio`-bound HTTP pool or async DB client inside `@lru_cache` if it might be called during import or test collection before FastAPI's event loop starts. Use **`lifespan`** (or FastAPI `0.166`'s **`Depends(..., scope="lifespan")`**) taught in **`Lesson 07`** for async client pools!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4}}$ `yield` $\large\color{#BF360C}{\textsf{Dependencies: Setup + Guaranteed Cleanup}}$ (`🟢 Core`)

```python
def get_db_session():
    db = {"connected": True, "session": "db-conn-1"}   # 1. Setup runs BEFORE endpoint
    try:
        yield db                                       # 2. Hands DB session into your handler
    finally:
        db["connected"] = False                        # 3. Cleanup ALWAYS runs AFTER response—even on crash!
```

```diff
- ❌ CONNECTION POOL LEAK TRAP (No try/finally around yield!):
- def get_db():
-     db = open_session()
-     yield db
-     db.close()        # 💣 SKIPPED if the endpoint raises any exception! Connections leak forever!

+ ✅ LEAK-PROOF CLEANUP:
+ def get_db():
+     db = open_session()
+     try:
+         yield db
+     finally:
+         db.close()    # 🛡️ Runs 100% of the time—success OR unhandled exception!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Where to Attach a Dependency (4 Scopes)}}$ (`🟢 Core`)

Pick the attachment scope based on **whether you need a return value** and **how broadly it applies**:

```python
from fastapi import APIRouter, Depends, FastAPI

def require_api_key():
    # (Full auth logic built in Lesson 06!)
    pass

# 1. Parameter Scope — when your handler NEEDS the returned value:
@app.get("/ask")
async def ask(llm: LLMClientDep): ...

# 2. Route Decorator Scope — when you only need the side-effect (auth / rate limit, NO value needed):
@app.post("/generate", dependencies=[Depends(require_api_key)])
async def generate(): ...

# 3. Router Scope — protect an ENTIRE feature group (covered in Lesson 05):
protected_router = APIRouter(prefix="/admin", dependencies=[Depends(require_api_key)])

# 4. Global App Scope — enforce on EVERY route across the whole API:
# locked_app = FastAPI(dependencies=[Depends(require_api_key)])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Swapping Real LLMs for Fakes in Tests}}$ (`🟢 Core`)

Because `ask()` receives `llm` through `Depends(get_llm_client)`, you can swap out an expensive real LLM for a free instant fake in **one line** without editing `ask()`:

```python
class FakeLLMClient:
    async def generate(self, prompt: str) -> str:
        return f"FAKE_REPLY: {prompt}"

# Inside tests (expanded cleanly with pytest fixtures in Lesson 08!):
app.dependency_overrides[get_llm_client] = lambda: FakeLLMClient()
# ... run TestClient calls for $0.00 ...
app.dependency_overrides.clear()    # Always clear overrides when test ends!
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: How FastAPI Resolves Dependencies}}$
> Before calling your endpoint, FastAPI walks the **dependency graph** (like our Mermaid chart above), checks whether each node is already cached for the current request, executes `yield` setup blocks in topological order, passes the resolved values into your function, waits for the response, and finally runs all `yield` `finally:` teardowns in reverse order.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In production AI gateways (`Module 1.1 Milestone`), DI keeps every concern cleanly separated:
* $\color{#0288D1}\bullet$ **`SettingsDep`** loads `.env` secrets once (`Lesson 07`).
* $\color{#00897B}\bullet$ **`LLMClientDep`** injects a shared provider/router client (`Module 1.2`).
* $\color{#512DA8}\bullet$ **`dependencies=[Depends(require_api_key)]`** gates protected routes (`Lesson 06`) while keeping `/health` public.
* $\color{#E65100}\bullet$ **`app.dependency_overrides`** lets CI/CD run full endpoint tests in milliseconds with **$0.00 API cost** (`Lesson 08`).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Handling timeouts, retries & failing upstream providers cleanly** → next lesson (`03 Error Handling and Resilience`)
> * $\color{#0288D1}\bullet$ **Organizing feature routers with `APIRouter`** → `05 Structure — APIRouter, Middleware, CORS`
> * $\color{#0288D1}\bullet$ **Building real API-key and JWT auth dependencies** → `06 Authentication and API Security`
> * $\color{#0288D1}\bullet$ **Environment-backed `BaseSettings` & startup-scoped `lifespan` / `Depends(..., scope="lifespan")` resources** → `07 Config, Lifespan and Background Tasks`
> * $\color{#0288D1}\bullet$ **Writing full `pytest` fixtures with `dependency_overrides`** → `08 Testing with Pytest and TestClient`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :--- | :--- |
| **Dependency Form** | Function vs. Class vs. `yield` | **Function** to return a value (90% default) · **Class** to bundle query filters · **`yield` + `try/finally`** for any resource needing cleanup! |
| **Attachment Style** | `Annotated` param vs. `dependencies=[...]` | **`Annotated` param** when the handler needs the value (`llm`) · **`dependencies=[...]`** when you only want the check to run (auth, rate limit). |
| **Caching** | Per-request (default) vs. `@lru_cache` | Default for per-request logic/users · **`@lru_cache`** strictly for static immutable `Settings` (use `lifespan` in `07` for async clients!). |
| **Syntax Style** | `= Depends(...)` vs. **`Annotated[T, Depends(...)]`** | Prefer **`Annotated`**—define once, zero signature clutter, and cleanly testable! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Dependency runs at startup or crashes on `Depends(get_x())`** | Passed `get_x()` *with parentheses* (called it immediately) instead of passing the callable. | Pass the function itself: **`Depends(get_x)`** (no `()`!). |
| **Database connection pool runs dry after exceptions** *(Silent Leak!)* | Wrote cleanup *after* `yield` without `try / finally`, skipping close on handler crashes. | Always wrap `yield` inside **`try: yield res finally: res.close()`**. |
| **User A sees data mutated by User B** *(Silent Trap!)* | Decorated a dependency returning a mutable `dict`/`list` with `@lru_cache`! | Never `@lru_cache` mutable/per-user state—cache only immutable `Settings`. |
| **Test overrides bleed into unrelated tests** *(Silent Trap!)* | Forgot to clear `app.dependency_overrides` after a test finished. | Always run `app.dependency_overrides.clear()` in a `yield` test fixture (`08`). |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from functools import lru_cache
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

@lru_cache                                           # App-wide cache for IMMUTABLE config
def get_settings(): return {"model": "gpt-4o-mini"}
SettingsDep = Annotated[dict, Depends(get_settings)]

def get_db():                                        # Resource cleanup via yield
    db = open_session()
    try:
        yield db
    finally:
        db.close()

@app.post("/chat", dependencies=[Depends(auth_check)])   # Run-only check (no return value)
async def chat(settings: SettingsDep, db=Depends(get_db)): ...

# In tests:
app.dependency_overrides[get_settings] = lambda: {"model": "fake-test"}
```

* $\color{#2E7D32}\bullet$ **Pass the callable (`Depends(fn)`), never `Depends(fn())`!**
* $\color{#2E7D32}\bullet$ **Sub-dependencies** run **once per request** by default; `@lru_cache` is strictly for static immutable settings.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you share an LLM client or database session across FastAPI endpoints, and how does that help with automated testing?"* → Inject them via **`Depends`** (preferably using `Annotated` type aliases), using **`yield` + `try/finally`** for connections needing guaranteed cleanup after each request and **`@lru_cache`** / **`lifespan`** (`07`) for shared app-wide clients. In tests, **`app.dependency_overrides`** swaps the real LLM client for a deterministic fake in one line—keeping tests fast, free, and isolated.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Architecture Check:** Why is injecting your LLM client via `Depends(get_llm_client)` far better than creating a fresh `OpenAI()` inside every route handler—or putting a global client at the top of `main.py`?
2. **Leak Spotter:** A developer writes this database dependency:
   ```python
   def get_db():
       db = open_connection()
       yield db
       db.close()
   ```
   What happens if an AI endpoint raises a `ValueError` halfway through processing a request—and what two-line change fixes it?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Why DI Beats Both Inline Setup and Globals}}$
* $\color{#0288D1}\bullet$ **Centralized setup:** Configure model defaults and credentials once in one dependency instead of duplicating setup in 10 routes.
* $\color{#2E7D32}\bullet$ **Easy testing (`dependency_overrides`):** You can swap the real paid LLM client for a fast, free fake in tests without editing endpoint code or importing live network keys!
* $\color{#512DA8}\bullet$ **Clean lifecycle & sub-dependencies:** Dependencies compose cleanly (`get_llm` → `get_settings`) and cache automatically within each request.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Fixing the Missing try/finally Resource Leak}}$
* $\color{#D32F2F}\bullet$ **What breaks:** If an unhandled error raises inside the endpoint, FastAPI re-raises the exception at `yield db`—skipping `db.close()` completely and **leaking open connections** until your database rejects new users!
* $\color{#2E7D32}\bullet$ **Fix:** Wrap `yield db` in **`try / finally`**:
  ```python
  def get_db():
      db = open_connection()
      try:
          yield db
      finally:
          db.close()   # Guaranteed cleanup even if the endpoint crashes!
  ```

---

🎉 **Lesson Complete!** Your endpoints now receive shared settings, clients, and safe DB sessions via `Depends`. Next, how do you protect those endpoints when an upstream LLM provider **hangs, rate-limits (`429`), or goes down (`503`)**? Continue to [03 Error Handling and Resilience →](03%20Error%20Handling%20and%20Resilience.md)

</details>
```

---

Save this file to `Phase 1 - AI API Mechanics/Module 1.1 - AI Service Layer/02 Dependency Injection.md`. Reply **"next"** when ready for **Turn 3 of 27**: **`03 Error Handling and Resilience.md`**!
next


<environment_details>
Message time: 2026-12-13T15:07:22Z
Working directory: D:\Code\github_repo\personal\notes\NotionExport\AI\AI-Learinig-Path
Workspace root folder: D:\Code\github_repo\personal
Active file: Phase 0 - Foundations\Phase 0.3 - Core AI Constructs\0.3.4 Milestone - Document Splitter.md
Visible files:
  Phase 0 - Foundations\Phase 0.3 - Core AI Constructs\0.3.4 Milestone - Document Splitter.md
Open tabs:
  Phase 0 - Foundations/Phase 0.3 - Core AI Constructs/0.3.4 Milestone - Document Splitter.md
