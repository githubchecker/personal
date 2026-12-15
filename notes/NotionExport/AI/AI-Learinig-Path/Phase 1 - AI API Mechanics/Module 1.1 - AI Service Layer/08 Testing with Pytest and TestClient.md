# $\Huge\color{#0D47A1}{\textsf{08 — Testing With Pytest and TestClient}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW-FFB300?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 8 of 11** · [← Prev: 07 Config, Lifespan and Background Tasks](07%20Config%20Lifespan%20and%20Background%20Tasks.md) · [Phase 1 Index](../README.md) · [Next: 09 Docker for AI Services →](09%20Docker%20for%20AI%20Services.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Across `01`–`07`, your FastAPI service gained Pydantic models, `Depends`, error handlers, SSE streaming, `APIRouter`, auth, and `lifespan`. Testing all of that manually with `curl` or `/docs` after every edit is slow and misses regressions—yet pointing automated tests at a **real LLM API** makes your CI suite slow, expensive, and randomly flaky! You need fast, free, **deterministic** tests that verify your API plumbing (routing, `401`, `422`, SSE framing, `lifespan`) in milliseconds with **zero live LLM spend**.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `02 Dependency Injection` (`app.dependency_overrides`), `04 SSE Streaming`, `07 Lifespan`, and `Phase 0.1` Lesson 15 (`pytest` + `mock`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `09 Docker` (shipping verified code), `11 Milestone — Streaming AI Gateway` (`tests/test_gateway.py`), and `Phase 4.1` (adding AI quality Evals with `DeepEval`/`RAGAS` right inside `pytest`!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** "How do you unit-test an endpoint that calls an LLM?" is a staple AI backend interview question. Separating **deterministic software tests** (`TestClient` + fake LLM) from **probabilistic AI Evals** (`Phase 4.1`) is a key architect habit.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`pytest`** | Python's standard test runner—automatically finds `test_*.py` files and runs `test_*` functions. |
| **`TestClient`** | FastAPI's in-process HTTP client (built on `httpx`) that calls your app directly in memory—no live server needed. |
| $\color{#0D47A1}\mathbf{Fixture\space (conftest.py)}$ | Reusable test setup (`@pytest.fixture`) shared across test files when placed in `conftest.py`. |
| **`dependency_overrides`** | FastAPI's built-in dictionary for swapping a real `Depends(...)` LLM client for a free fake during tests. |
| **`monkeypatch` / `respx`** | Alternative faking tools: `monkeypatch` swaps a module attribute; `respx` mocks raw `httpx` HTTP responses. |
| **`@pytest.mark.parametrize`** | Runs one test function across a table of `(input, expected)` cases with zero copy-pasting. |
| **`ASGITransport`** | Plugs `httpx.AsyncClient` straight into your FastAPI app in memory for async-native tests. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Flight Simulator Pre-Flight Checklist}}$

Pilots don't burn jet fuel flying over the ocean just to check whether the cockpit warning lights work—they run an automated **pre-flight checklist inside a simulator**. `TestClient` + `dependency_overrides` is your **in-memory simulator**: it exercises your real routes, auth guards, Pydantic validation, `lifespan`, and SSE framing in milliseconds while replacing the expensive paid LLM with an instant fake!

```mermaid
flowchart LR
    T["🧪 pytest Test Function"] --> TC["⚡ with TestClient(app) as client<br/>(Runs In-Process + Triggers lifespan!)"]
    TC --> APP["🚀 Your Real FastAPI App<br/>Auth · Pydantic · Routing · SSE"]
    APP -->|"dependency_overrides"| FAKE["🎭 Fake LLM Client<br/>Instant · $0.00 · Deterministic"]
    FAKE --> APP --> TC --> ASSERT["✅ assert status_code & JSON / SSE"]

    style T fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style TC fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style APP fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style FAKE fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style ASSERT fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> `pytest` tests **your code** (validation, auth, status codes, streaming format), NOT the LLM's intelligence. By overriding the injected LLM dependency (`02`), every test runs offline in milliseconds for **`$0.00`**.

**The Old / Painful Way:** Starting `fastapi dev` manually, firing `curl`/Postman requests by hand, eyeballing the output, and hoping a refactor didn't break `/chat` or `/health`.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`with TestClient(app) as client:`** (so `lifespan` runs!), putting shared fake-LLM fixtures in **`conftest.py`** with `dependency_overrides.clear()`, asserting **`status_code` before `.json()`**, testing `401`/`422`, and testing SSE via **`client.stream(...)`**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Specialized Mocks & Tables):** `@pytest.mark.parametrize` for multi-case validation, **`monkeypatch`** (for non-injected calls), **`respx`** (for testing raw HTTP parsing), and **`httpx.AsyncClient` + `ASGITransport`** for async concurrency tests.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Deferred):** Scoring real LLM answer quality/hallucination inside `pytest` (`DeepEval` / `RAGAS` in `Phase 4.1`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{8.1 Your First Test and the Mandatory}}$ `with TestClient(app)` $\large\color{#BF360C}{\textsf{Rule}}$ (`🟢 Core`)

Install inside your `.venv`:
```powershell
pip install pytest httpx
```

```python
# tests/test_health.py
from fastapi.testclient import TestClient
from app.main import app

def test_health():
    # ✅ ALWAYS use `with TestClient(app) as client:` so FastAPI's lifespan (Lesson 07) runs!
    with TestClient(app) as client:
        response = client.get("/health")
        assert response.status_code == 200          # Always assert status FIRST!
        assert response.json() == {"status": "ok"}  # Then inspect the JSON body
```

Run from your project root: `pytest -q`.

```diff
- ❌ SILENT LIFESPAN SKIP TRAP (Crashes with AttributeError on app.state.llm!):
- client = TestClient(app)            # Does NOT trigger lifespan startup/shutdown!
- def test_chat():
-     r = client.post("/chat", ...)   # 💥 AttributeError: 'State' object has no attribute 'llm'

+ ✅ CONTEXT-MANAGER PATTERN (Runs lifespan startup before & shutdown after!):
+ def test_chat():
+     with TestClient(app) as client:
+         r = client.post("/chat", ...)   # app.state.llm is cleanly initialized!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{8.2 Shared Fixtures in}}$ `conftest.py` $\large\color{#BF360C}{\textsf{(Zero Override Leaks)}}$ (`🟢 Core`)

Put shared fixtures inside `tests/conftest.py` (auto-discovered by `pytest`). Wrapping `yield` in **`try / finally`** guarantees `app.dependency_overrides.clear()` runs even when a test fails:

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from app.main import app, get_llm_client

class FakeLLM:
    async def generate(self, prompt: str) -> str:
        return f"FAKE_REPLY: {prompt}"

@pytest.fixture
def client():
    app.dependency_overrides[get_llm_client] = lambda: FakeLLM()
    try:
        with TestClient(app) as c:               # Triggers lifespan AND uses FakeLLM!
            yield c
    finally:
        app.dependency_overrides.clear()         # Prevents fake from leaking into other tests!
```

```python
# tests/test_chat.py
import pytest

def test_chat_success(client):                   # `client` auto-injected from conftest.py!
    r = client.post("/chat", json={"message": "hello"})
    assert r.status_code == 200
    assert r.json()["reply"] == "FAKE_REPLY: hello"

@pytest.mark.parametrize("bad_payload", [
    {"message": ""},                             # Blank message -> fails Field(min_length=1)
    {"message": "hi", "temperature": "hot"},     # Wrong type -> not a float
    {"message": "hi", "temperature": 9.9},       # Out of range -> fails le=2.0
])
def test_chat_rejects_invalid_inputs(client, bad_payload):
    r = client.post("/chat", json=bad_payload)
    assert r.status_code == 422                  # Pydantic rejected every bad input!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{8.3 Three Ways to Fake the LLM (Mini-Reference Comparison)}}$

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Method 1:}}$ `app.dependency_overrides` — `🟢 Core (Preferred)`
* **What & why:** Swaps a `Depends(...)` LLM client for a fake using FastAPI's own wiring—zero import-path patching.
* **✅ Use when:** Your client is injected via `Depends` (`02`)—the cleanest architecture.
* **🚫 Avoid when → use `monkeypatch`:** The LLM call is a plain module-level function not wired via `Depends`.
* **⚠️ Gotcha:** Always clear with `app.dependency_overrides.clear()` inside `finally:` so overrides never bleed across tests!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Method 2:}}$ `monkeypatch` — `🟡 Occasional`
* **What & why:** Replaces any function or attribute during one test and automatically restores it afterward.
* **Syntax:**
  ```python
  def test_non_injected_helper(monkeypatch, client):
      # Patch the EXACT module where `call_llm` is LOOKED UP / imported!
      monkeypatch.setattr("app.routers.chat.call_llm", lambda p: "FAKE")
      assert client.post("/chat", json={"message": "hi"}).status_code == 200
  ```
* **✅ Use when:** Testing legacy code or module-level helpers not injected via `Depends`.
* **🚫 Avoid when → use `dependency_overrides`:** The client is already injected via `Depends`.
* **⚠️ Silent Trap:** Patching where a function is *defined* instead of where the route *imported* it silently lets the real paid LLM call slip through!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Method 3:}}$ `respx` *(HTTP-Layer Mock)* — `🟡 Occasional`
* **What & why:** Intercepts outgoing `httpx` network calls so you can test the *real* SDK's request building, error status handling (`429` / `503`), and JSON parsing without hitting the internet.
* **Syntax:**
  ```python
  # pip install respx
  import httpx, respx

  def test_http_client_parsing():
      with respx.mock:
          respx.post("https://api.example.com/v1/chat").respond(200, json={"reply": "OK"})
          r = httpx.post("https://api.example.com/v1/chat", json={"message": "hi"})
          assert r.json() == {"reply": "OK"}
  ```
* **✅ Use when:** Verifying custom retry/backoff logic (`03`) on simulated `429`/`503` HTTP responses.
* **🚫 Avoid when → use `dependency_overrides`:** Testing normal route logic (ties tests tightly to raw provider JSON wire formats).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{8.4 Testing SSE Streaming Endpoints and Async Concurrency}}$ (`🟢 Core` / `🟡 Occasional`)

```python
# 1. Testing an SSE stream (Lesson 04) using client.stream(...):
def test_streaming_endpoint(client):
    with client.stream("POST", "/chat", json={"message": "hi"}) as r:
        assert r.status_code == 200
        assert "text/event-stream" in r.headers["content-type"]
        lines = [line for line in r.iter_lines() if line]
        assert any(line.startswith("data:") for line in lines)
        assert lines[-1] == "data: [DONE]"

# 2. Async-native testing (when testing async helpers or true concurrency):
# pip install anyio
import httpx, pytest
from httpx import ASGITransport
from app.main import app

@pytest.mark.anyio
async def test_async_endpoint():
    transport = ASGITransport(app=app)   # Connects httpx directly to FastAPI in memory (no socket!)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as ac:
        r = await ac.get("/health")
        assert r.status_code == 200
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: How TestClient Works Without a Server}}$
> `TestClient` uses `httpx` with an in-memory ASGI transport: instead of opening a real TCP port on `localhost`, it calls your FastAPI app's ASGI coroutine directly inside the Python test process. That is why 50 endpoint tests finish in under a second with zero port conflicts!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Two Distinct Layers of AI Testing:** Run `pytest` + `TestClient` on **every commit** to verify software contracts (`401`, `422`, SSE framing, retries) in `<1s` for `$0.00`. Run **LLM Evals (`RAGAS` / `DeepEval`, Phase 4.1)** on PRs/nightly to measure answer faithfulness and accuracy!
* $\color{#00897B}\bullet$ **Gateway Verification (`1.1.11 Milestone`):** Your Streaming AI Gateway ships with `tests/test_gateway.py` using `with TestClient(app)` and `client.stream(...)` to prove auth, streaming, and usage logging all work end to end.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Containerizing your tested FastAPI app cleanly for production** → next lesson (`09 Docker for AI Services`)
> * $\color{#0288D1}\bullet$ **Evaluating probabilistic LLM answer quality (`RAGAS`, `DeepEval`, `GEval`) in CI/CD** → `Phase 4` (`Module 4.1`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Fake the LLM** | `🟢 Core (Daily)` | **`dependency_overrides`** vs. `monkeypatch` vs. `respx` | **`dependency_overrides`** when injected (cleanest!) · **`monkeypatch`** for plain helpers · **`respx`** to test HTTP retries/parsing. |
| **HTTP Client** | `🟢 Core (Daily)` | **`with TestClient(app)`** vs. `httpx.AsyncClient` | **`with TestClient(app)`** for ~90% of endpoint tests (triggers `lifespan`!) · **`AsyncClient`** for async helpers or concurrent load tests. |
| **Many Test Inputs** | `🟡 Occasional` | Copy-pasted tests vs. **`@pytest.mark.parametrize`** | **`parametrize`** one test function over a table of valid/invalid inputs. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`AttributeError: 'State' object has no attribute 'llm'`** *(Silent Lifespan Trap!)* | Created `client = TestClient(app)` without `with`, skipping `lifespan` (`07`)! | Always wrap in **`with TestClient(app) as client:`** inside a `conftest.py` fixture! |
| **Test 2 mysteriously gets Test 1's fake response** *(Silent Bleed Trap!)* | Forgot to clear `app.dependency_overrides` after Test 1. | Put **`app.dependency_overrides.clear()`** inside `finally:` in your fixture. |
| **Test unexpectedly bills real OpenAI API!** *(Silent Patch Trap!)* | `monkeypatch` targeted the *defining* module instead of the *importing* route module. | Prefer **`dependency_overrides`**, or patch the exact lookup path. |
| `pytest` runs `0` tests | File/function names don't start with `test_`. | Name files `test_*.py` and functions `test_*`. |
| Confusing `JSONDecodeError` in test | Read `r.json()` before verifying `r.status_code`. | Always **`assert r.status_code == 200`** *before* parsing `.json()`. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from app.main import app, get_llm_client

@pytest.fixture
def client():
    app.dependency_overrides[get_llm_client] = lambda: FakeLLM()
    try:
        with TestClient(app) as c:               # Triggers lifespan!
            yield c
    finally:
        app.dependency_overrides.clear()         # Clean teardown!

# Stream test: with client.stream("POST", "/chat", json=...) as r: lines = list(r.iter_lines())
# Run:         pytest -q
```

* $\color{#2E7D32}\bullet$ **Always `with TestClient(app)`** · **assert `status_code` first** · **fake the LLM via `dependency_overrides`** · **clear overrides in `finally:`**.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you test a FastAPI service that depends on paid LLMs and startup `lifespan` models?"* → Wrap **`TestClient(app)` inside a `with` block** in a `conftest.py` fixture so `lifespan` initializes cleanly, and swap the injected LLM client via **`app.dependency_overrides`** (clearing it in `finally:`) so tests verify routing, `401`/`422` validation, and SSE `client.stream()` framing deterministically in milliseconds for `$0.00`—reserving real LLM calls for dedicated **Eval suites (`RAGAS`/`DeepEval`)** in Phase 4!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Lifespan Bug Spotter:** You move your LLM client setup into FastAPI's `lifespan` (`app.state.llm = ...`), and suddenly your existing `pytest` suite—which starts with `client = TestClient(app)` at the top of `test_chat.py`—fails with `AttributeError: 'State' object has no attribute 'llm'`. **Why did it break, and what is the exact fix?**
2. **Test Strategy Check:** Why should `pytest` unit tests override your LLM client with a fake rather than calling the real OpenAI API on every push?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Fixing Skipped Lifespan in TestClient}}$
* $\color{#D32F2F}\bullet$ Creating `TestClient(app)` without a `with` block **never triggers FastAPI's `lifespan` startup/shutdown events**, so `app.state.llm` is never created!
* $\color{#2E7D32}\bullet$ **Fix:** Create the client inside a `conftest.py` fixture using **`with TestClient(app) as c: yield c`** so `lifespan` runs cleanly before each test and shuts down after.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Why Fake LLMs Belong in Unit Tests}}$
* $\color{#0288D1}\bullet$ Calling live LLMs inside unit tests makes CI **slow, expensive, network-dependent, and non-deterministic** (the same prompt can produce different wording and randomly fail builds).
* $\color{#2E7D32}\bullet$ Faking the injected client via `app.dependency_overrides` tests *your* code (auth, validation, error handling, SSE framing) reliably in milliseconds for `$0.00`—while real model quality is measured separately via **Evals (`Phase 4.1`)**.

---

🎉 **Lesson Complete!** Your AI service is now validated, resilient, streaming, secured, and backed by fast automated tests. Next, let's **package it into a production Docker container** that runs identically on your laptop and in the cloud: continue to [09 Docker for AI Services →](09%20Docker%20for%20AI%20Services.md)

</details>