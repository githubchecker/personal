<div align="left">

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Phase](https://img.shields.io/badge/Roadmap-Phase%201-00C853?style=for-the-badge&logo=target)
![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-00C853?style=for-the-badge)

</div>

# $\Huge\color{#0D47A1}{\textsf{Phase 1 — AI API Mechanics and Programmatic Prompting}}$

> [!NOTE]
> **Build production-grade AI service layers: move from local terminal scripts to async FastAPI SSE gateways (`1.1`), multi-provider LLM routing with failover (`1.2`), and validated programmatic prompting (`1.3`)—united in one Dockerized Streaming Multi-Provider AI Gateway Capstone.**
>
> $\color{#00C853}\blacktriangleright$ New AI word? $\to$ **[AI Terms — Plain-English Glossary](../AI%20Terms%20-%20Plain%20English%20Glossary.md)** · [← Back to Phase 0 Foundations](../Phase%200%20-%20Foundations/README.md) · [Next: Phase 2 RAG →](../Phase%202%20-%20RAG%20and%20Context%20Engineering/README.md)

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{How to Navigate Phase 1 (Fast Track vs. Full Track and Deferred Topics)}}$
> * $\color{#00C853}\blacktriangleright$ **🟢 Core Track (Mandatory — Fast Track Weeks 4–6):** Complete `1.1.01`–`1.1.09` + `1.1.11`, `1.2.01`–`1.2.06` + `1.2.08`, `1.3.01`–`1.3.04` + `1.3.06`, and the **Phase 1 Capstone** (covers 100% of `>40%` JD skills!).
> * $\color{#FFB300}\blacktriangleright$ **⚪ Optional / Full Track (`[OPTIONAL]` — Clearly Labelled, Never Omitted):** `1.1.10` (Concurrency/Pools/Quotas/gRPC/WebSockets), `1.2.07` (`vLLM` PagedAttention & `AWQ`/`GPTQ`), and `1.3.05` (`DSPy` `BootstrapFewShot`/`MIPROv2`). Read for architect awareness on Fast Track; build deep on Full Track.
> * $\color{#0288D1}\blacktriangleright$ **📌 Explicitly Deferred to Later Phases:** File uploads (`UploadFile`) & Embeddings API (`embeddings.create`) → **Phase 2 (RAG)** · Stateful LangGraph agents & MCP → **Phase 3** · `pybreaker` circuit breakers, Redis semantic caching, `Llama Guard` / `NeMo` & `Presidio` DLP → **Phase 4** · Deep Azure AI-102 governance → **Phase 5**.
> * $\color{#D84315}\blacktriangleright$ **⚠️ Late-2026 Model & SDK Currency Note:** Individual Phase 1 lessons show readable historical IDs (`gpt-4o-mini`, `claude-sonnet-4`, `o3-mini`). In live late-2026 production, load active IDs from `.env` (`CHAT_MODEL="gpt-6-luna"`, `claude-sonnet-5-5`, Google `gemini-4-carbon` via `google-genai` — see [Phase 2 Currency Table](../Phase%202%20-%20RAG%20and%20Context%20Engineering/README.md)): OpenAI shut down `o3` on Dec 11, 2026 and retires `gpt-4o`/`4.1` on Jan 14, 2027, and **Anthropic SDK `>=2.0.0` returns HTTP 400 if you pass `temperature`/`top_p`/`top_k`**.
> * $\color{#00897B}\blacktriangleright$ **Python Prereqs Used Here (`Phase 0.1`):** Before `1.1.01`, make sure you know [22 Type Hints and Pydantic](../Phase%200%20-%20Foundations/Phase%200.1%20-%20Python/22%20Type%20Hints%20and%20Pydantic.md) (`BaseModel`, `Field`, `Enum`) and [23 Concurrency](../Phase%200%20-%20Foundations/Phase%200.1%20-%20Python/23%20Concurrency.md) (`async def`, `await`).

---

![Learning Path](https://img.shields.io/badge/DEPENDENCY-LEARNING%20PATH-0D47A1?style=for-the-badge)

```mermaid
flowchart TD
    P0["🟢 Phase 0 Complete<br/>Python · PyTorch · Tokenomics"] ==> M1

    subgraph M1 ["🔵 MODULE 1.1 — AI Service Layer (FastAPI)"]
        direction LR
        A1["01–02<br/>FastAPI & DI"] --> A2["03–04<br/>Resilience & SSE"]
        A2 --> A3["05–07<br/>Routers, Auth, Lifespan"]
        A3 --> A4["08–09<br/>Pytest & Docker"]
        A4 --> A5["11 Milestone<br/>Streaming Gateway"]
        A4 -.->|"Optional"| AO["10 Optional<br/>Pools, Quotas, gRPC"]
    end

    subgraph M2 ["🟣 MODULE 1.2 — LLM APIs and Multi-Provider"]
        direction LR
        B1["01–03<br/>OpenAI · Claude · Azure"] --> B2["04–05<br/>LiteLLM & Ollama"]
        B2 --> B3["06<br/>Tool Calling"]
        B3 --> B4["08 Milestone<br/>Multi-Provider Router"]
        B2 -.->|"Optional"| BO["07 Optional<br/>vLLM Serving"]
    end

    subgraph M3 ["🟠 MODULE 1.3 — Programmatic Prompting"]
        direction LR
        C1["01–02<br/>Instructor & Jinja2"] --> C2["03–04<br/>CoT/ReAct & Context"]
        C2 --> C3["06 Milestone<br/>Ticket Classifier"]
        C2 -.->|"Optional"| CO["05 Optional<br/>DSPy Compiler"]
    end

    M1 ==> M2 ==> M3 ==> CAP["🏆 Phase 1 Integrative Capstone<br/>Streaming Multi-Provider AI Gateway"] ==> P2["🟢 Phase 2<br/>RAG & Context Engineering"]

    style P0 fill:#ECEFF1,stroke:#455A64,color:#263238
    style M1 fill:#E3F2FD,stroke:#0D47A1,stroke-width:2px,color:#0D47A1
    style M2 fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style M3 fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C
    style AO fill:#FFF9C4,stroke:#F57F17,stroke-dasharray: 4 4,color:#E65100
    style BO fill:#FFF9C4,stroke:#F57F17,stroke-dasharray: 4 4,color:#E65100
    style CO fill:#FFF9C4,stroke:#F57F17,stroke-dasharray: 4 4,color:#E65100
    style CAP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style P2 fill:#C8E6C9,stroke:#1B5E20,color:#1B5E20
```

---

![Curriculum Syllabus](https://img.shields.io/badge/CURRICULUM-SYLLABUS%20ROADMAP-0D47A1?style=for-the-badge)

### $\Large\color{#1565C0}{\textsf{Module 1.1 — AI Service Layer (FastAPI)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#00695C}\textsf{\textbf{Core Concepts and Silent Traps Covered}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **1.1.01** | [FastAPI Basics for AI Services](Module%201.1%20-%20AI%20Service%20Layer/01%20FastAPI%20Basics%20for%20AI%20Services.md) | `🟢 Core` | 82% | FastAPI vs. Flask, `async def` vs. `def` event-loop trap, Pydantic `BaseModel`, `response_model` silent field-drop, `fastapi dev` vs. `run`. |
| **1.1.02** | [Dependency Injection](Module%201.1%20-%20AI%20Service%20Layer/02%20Dependency%20Injection.md) | `🟢 Core` | Core | `Depends(...)`, `Annotated` aliases, `yield` + `try/finally` DB cleanup, `@lru_cache` mutable-state trap, `dependency_overrides`. |
| **1.1.03** | [Error Handling and Resilience](Module%201.1%20-%20AI%20Service%20Layer/03%20Error%20Handling%20and%20Resilience.md) | `🟢 Core` | Core | `HTTPException`, `@app.exception_handler`, timeouts, `tenacity` backoff+jitter, **SDK × tenacity retry storm**, never catching `CancelledError`. |
| **1.1.04** | [Streaming with SSE](Module%201.1%20-%20AI%20Service%20Layer/04%20Streaming%20with%20SSE.md) | `🟢 Core` | 82% | `StreamingResponse`, `X-Accel-Buffering: no`, JSON-encoded deltas, `is_disconnected()`, mid-stream `event: error`, `sse-starlette`, `[OPTIONAL]` WebSockets. |
| **1.1.05** | [Structure — APIRouter, Middleware and CORS](Module%201.1%20-%20AI%20Service%20Layer/05%20Structure%20-%20APIRouter%20Middleware%20CORS.md) | `🟡 Should` | — | Modular `APIRouter`, **`BaseHTTPMiddleware` SSE trap** vs. raw ASGI `RequestIDMiddleware`, Middleware vs. `Depends`, explicit `CORSMiddleware` LIFO order. |
| **1.1.06** | [Authentication and API Security](Module%201.1%20-%20AI%20Service%20Layer/06%20Authentication%20and%20API%20Security.md) | `🟡 Should` | Core | `APIKeyHeader(auto_error=False)`, `secrets.compare_digest` timing defence, `PyJWT` (`HS256` + `exp`), "JWTs are signed not encrypted," `401` vs. `403`. |
| **1.1.07** | [Config, Lifespan and Background Tasks](Module%201.1%20-%20AI%20Service%20Layer/07%20Config%20Lifespan%20and%20Background%20Tasks.md) | `🟡 Should` | — | `BaseSettings` + `SecretStr`, `@asynccontextmanager lifespan` & `scope="lifespan"`, `BackgroundTasks` blocking-async trap vs. Task Queues, multi-worker `app.state` trap. |
| **1.1.08** | [Testing With Pytest and TestClient](Module%201.1%20-%20AI%20Service%20Layer/08%20Testing%20with%20Pytest%20and%20TestClient.md) | `🟡 Should` | Core | **`with TestClient(app)` lifespan rule**, `conftest.py` cleanup, `dependency_overrides` vs. `monkeypatch` vs. `respx`, SSE `client.stream(...)`, `ASGITransport`. |
| **1.1.09** | [Docker for AI Services](Module%201.1%20-%20AI%20Service%20Layer/09%20Docker%20for%20AI%20Services.md) | `🟢 Core` | 70% | `python:3.12-slim`, layer caching, multi-stage builds, non-root `USER appuser` on port `8000`, exec-form `CMD` (`SIGTERM`), `HEALTHCHECK`, `memory = model × workers`. |
| **1.1.10** | [(Optional) Production Extras](Module%201.1%20-%20AI%20Service%20Layer/10%20Optional%20-%20Production%20Extras.md) | `⚪ Optional` | 25–35% | `(2×cores)+1` workers, `httpx.Limits` connection pools, `slowapi` + per-user token quotas, `protobuf`/`grpcio` streaming RPCs, FastAPI WebSockets. |
| **1.1.11** | [Milestone — Streaming AI Gateway](Module%201.1%20-%20AI%20Service%20Layer/11%20Milestone%20-%20Streaming%20AI%20Gateway.md) | `🟢 Milestone` | — | 2-Stage build: auth + per-key `slowapi` + SSE (`background=bg`) + `pytest` suite + non-root port-`8000` `Dockerfile`. |

---

### $\Large\color{#1565C0}{\textsf{Module 1.2 — LLM APIs and Multi-Provider Architecture}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#00695C}\textsf{\textbf{Core Concepts and Silent Traps Covered}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **1.2.01** | [OpenAI SDK — Chat Completions and Responses](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/01%20OpenAI%20SDK%20-%20Chat%20Completions%20and%20Responses.md) | `🟢 Core` | 90% | `AsyncOpenAI`, Responses API (`text_format=`, `store=False`, `previous_response_id`, vision) vs. Chat Completions (`stream_options`, empty trailing `choices` guard), `o3` rules, 50%-off Batch API. |
| **1.2.02** | [Anthropic Claude SDK](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/02%20Anthropic%20Claude%20SDK.md) | `🟢 Core` | 90% | `AsyncAnthropic`, 3 differences vs. OpenAI, `.stream().text_stream` + `get_final_message()`, Extended/Adaptive Thinking (`ThinkingBlock` crash!), Base64 Vision, Tool Use, Prompt Caching (`1.25×` write trap!). |
| **1.2.03** | [Azure OpenAI Service](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/03%20Azure%20OpenAI.md) | `🟢 Core` | 85% | `AsyncAzureOpenAI` streaming + embeddings, deployment names, Azure AI Foundry, keyless Entra ID (`DefaultAzureCredential`), `content_filter` input/output handling, VNet Private Endpoints. |
| **1.2.04** | [LiteLLM Multi-Provider Router](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/04%20LiteLLM%20Multi-Provider%20Router.md) | `🟢 Core` | 85% | `acompletion()`, `Router` cross-provider failover (`Azure → OpenAI → Anthropic`), `completion_cost()`, `BudgetManager`, LiteLLM Proxy (`DATABASE_URL` trap!), capability-mismatch failover trap. |
| **1.2.05** | [Ollama Local Models](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/05%20Ollama%20Local%20Models.md) | `🟢 Core` | 55% | `llama3.2` / `Mistral` / `Phi-4` / `Qwen2.5`, OpenAI-compatible `/v1`, raw `:11434/api/chat`, `Modelfile`, `GGUF Q4_K_M` RAM sizing, **silent `num_ctx` truncation trap**. |
| **1.2.06** | [Tool and Function Calling](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/06%20Tool%20and%20Function%20Calling.md) | `🟢 Core` | 80% | Pydantic `model_json_schema()`, capped multi-round loop, validation self-correction, parallel `tool_call_id` 400 trap, `msg.content is None` trap, cross-provider schemas. |
| **1.2.07** | [(Optional) vLLM — High-Throughput Self-Hosting](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/07%20Optional%20-%20vLLM.md) | `⚪ Optional` | 35% | **PagedAttention** KV-cache paging, Continuous Batching, `vllm serve ... --port 8000`, `AWQ` / `GPTQ` quantisation, TCO & `--gpu-memory-utilization` OOM trap. |
| **1.2.08** | [Milestone — Multi-Provider LLM Router](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/08%20Milestone%20-%20Multi-Provider%20LLM%20Router.md) | `🟢 Milestone` | — | 2-Stage build: zero-key failover simulator + async `litellm.Router` routing by `task_type` with cross-provider fallback chains & daily cost cap. |

---

### $\Large\color{#1565C0}{\textsf{Module 1.3 — Programmatic Prompting and Phase 1 Capstone}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#00695C}\textsf{\textbf{Core Concepts and Silent Traps Covered}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **1.3.01** | [Structured Outputs With Pydantic and Instructor](Module%201.3%20-%20Programmatic%20Prompting/01%20Structured%20Outputs%20with%20Pydantic%20and%20Instructor.md) | `🟢 Core` | 70% | `instructor` (`from_provider` / `patch` + `max_retries=3`), OpenAI `.parse()`, Anthropic forced tool-use, nested schemas, reasoning-first ordering, `json_object` & `additionalProperties` traps. |
| **1.3.02** | [Prompt Templates and Versioning](Module%201.3%20-%20Programmatic%20Prompting/02%20Prompt%20Templates%20and%20Versioning.md) | `🟡 Should` | — | Jinja2 `FileSystemLoader` + **`StrictUndefined`** (empty-string typo trap!), Git `prompts/*.j2` versioning, system prompt hardening (`<user_ticket>` XML isolation). |
| **1.3.03** | [Reasoning Patterns — Few-Shot, CoT and ReAct](Module%201.3%20-%20Programmatic%20Prompting/03%20Reasoning%20Patterns%20-%20Few-shot%20CoT%20and%20ReAct.md) | `🟢 Core` | 75% | Zero-Shot → Balanced Few-Shot (Majority/Recency bias!) → CoT (hidden `<thinking>` / Pydantic) → ReAct trace, ToT / Self-Consistency (`⚪ Reference`), **no manual CoT on `o3`/`R1`**. |
| **1.3.04** | [Context-Window Engineering](Module%201.3%20-%20Programmatic%20Prompting/04%20Context-Window%20Engineering.md) | `🟡 Should` | — | Runnable `tiktoken` sliding window (tool-pair crash trap!), rolling summarisation, KV-cache prefix order `diff`, long-context vs. RAG, **`o3`/`DeepSeek-R1` latency/cost & empty-output trap**. |
| **1.3.05** | [(Optional) DSPy — Programming, Not Prompting](Module%201.3%20-%20Programmatic%20Prompting/05%20Optional%20-%20DSPy.md) | `⚪ Optional` | 35% | `dspy.Signature`, `Predict` / `ChainOfThought`, **`BootstrapFewShot` vs. `MIPROv2`** teleprompters, metric Reward Hacking & held-out split guard. |
| **1.3.06** | [Milestone — Support Ticket Classifier](Module%201.3%20-%20Programmatic%20Prompting/06%20Milestone%20-%20Support%20Ticket%20Classifier.md) | `🟢 Milestone` | — | 2-Stage build: 5-department `Enum` classifier benchmarking Zero-Shot vs. 5-Shot vs. CoT accuracy, tokens, and prompt-injection resistance. |
| **CAP** | [Phase 1 Capstone — Streaming Multi-Provider AI Gateway](Phase%201%20Capstone%20-%20Streaming%20Multi-Provider%20AI%20Gateway.md) | `🟢 Capstone` | Portfolio | Unites `1.1` + `1.2` + `1.3` into one Dockerized, tested, `MOCK_MODE`-ready FastAPI service (`/v1/chat/stream`, `/v1/classify`, `/v1/usage`, `/health`). |

---

### $\Large\color{#1565C0}{\textsf{Study Checklist}}$

* **Module 1.1 — AI Service Layer**
  - [ ] [01 FastAPI Basics for AI Services](Module%201.1%20-%20AI%20Service%20Layer/01%20FastAPI%20Basics%20for%20AI%20Services.md)
  - [ ] [02 Dependency Injection](Module%201.1%20-%20AI%20Service%20Layer/02%20Dependency%20Injection.md)
  - [ ] [03 Error Handling and Resilience](Module%201.1%20-%20AI%20Service%20Layer/03%20Error%20Handling%20and%20Resilience.md)
  - [ ] [04 Streaming with SSE](Module%201.1%20-%20AI%20Service%20Layer/04%20Streaming%20with%20SSE.md)
  - [ ] [05 Structure — APIRouter, Middleware and CORS](Module%201.1%20-%20AI%20Service%20Layer/05%20Structure%20-%20APIRouter%20Middleware%20CORS.md)
  - [ ] [06 Authentication and API Security](Module%201.1%20-%20AI%20Service%20Layer/06%20Authentication%20and%20API%20Security.md)
  - [ ] [07 Config, Lifespan and Background Tasks](Module%201.1%20-%20AI%20Service%20Layer/07%20Config%20Lifespan%20and%20Background%20Tasks.md)
  - [ ] [08 Testing With Pytest and TestClient](Module%201.1%20-%20AI%20Service%20Layer/08%20Testing%20with%20Pytest%20and%20TestClient.md)
  - [ ] [09 Docker for AI Services](Module%201.1%20-%20AI%20Service%20Layer/09%20Docker%20for%20AI%20Services.md)
  - [ ] *(Optional)* [10 Production Extras — Concurrency, Quotas, gRPC and WebSockets](Module%201.1%20-%20AI%20Service%20Layer/10%20Optional%20-%20Production%20Extras.md)
  - [ ] [11 Milestone — Streaming AI Gateway](Module%201.1%20-%20AI%20Service%20Layer/11%20Milestone%20-%20Streaming%20AI%20Gateway.md)
* **Module 1.2 — LLM APIs and Multi-Provider**
  - [ ] [01 OpenAI SDK — Chat Completions and Responses](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/01%20OpenAI%20SDK%20-%20Chat%20Completions%20and%20Responses.md)
  - [ ] [02 Anthropic Claude SDK](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/02%20Anthropic%20Claude%20SDK.md)
  - [ ] [03 Azure OpenAI Service](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/03%20Azure%20OpenAI.md)
  - [ ] [04 LiteLLM Multi-Provider Router](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/04%20LiteLLM%20Multi-Provider%20Router.md)
  - [ ] [05 Ollama Local Models](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/05%20Ollama%20Local%20Models.md)
  - [ ] [06 Tool and Function Calling](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/06%20Tool%20and%20Function%20Calling.md)
  - [ ] *(Optional)* [07 vLLM — High-Throughput Self-Hosting](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/07%20Optional%20-%20vLLM.md)
  - [ ] [08 Milestone — Multi-Provider LLM Router](Module%201.2%20-%20LLM%20APIs%20and%20Multi-Provider/08%20Milestone%20-%20Multi-Provider%20LLM%20Router.md)
* **Module 1.3 — Programmatic Prompting and Capstone**
  - [ ] [01 Structured Outputs With Pydantic and Instructor](Module%201.3%20-%20Programmatic%20Prompting/01%20Structured%20Outputs%20with%20Pydantic%20and%20Instructor.md)
  - [ ] [02 Prompt Templates and Versioning](Module%201.3%20-%20Programmatic%20Prompting/02%20Prompt%20Templates%20and%20Versioning.md)
  - [ ] [03 Reasoning Patterns — Few-Shot, CoT and ReAct](Module%201.3%20-%20Programmatic%20Prompting/03%20Reasoning%20Patterns%20-%20Few-shot%20CoT%20and%20ReAct.md)
  - [ ] [04 Context-Window Engineering](Module%201.3%20-%20Programmatic%20Prompting/04%20Context-Window%20Engineering.md)
  - [ ] *(Optional)* [05 DSPy — Programming, Not Prompting](Module%201.3%20-%20Programmatic%20Prompting/05%20Optional%20-%20DSPy.md)
  - [ ] [06 Milestone — Support Ticket Classifier](Module%201.3%20-%20Programmatic%20Prompting/06%20Milestone%20-%20Support%20Ticket%20Classifier.md)
  - [ ] [Phase 1 Capstone — Streaming Multi-Provider AI Gateway](Phase%201%20Capstone%20-%20Streaming%20Multi-Provider%20AI%20Gateway.md)

---

![Completion Check](https://img.shields.io/badge/CHECKPOINT-PHASE%201%20MASTERY%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## ✅ $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Phase 1 Mastery Check — Answer All 12 Without Notes}}$

1. When do you write **`async def`** vs. plain **`def`** in FastAPI—and what breaks if you call synchronous `requests.post` inside `async def`? (`1.1.01`)
2. Why wrap `yield` dependencies in **`try / finally`**, and why set **`max_retries=0`** on an SDK when `tenacity` or LiteLLM retries externally? (`1.1.02`, `1.1.03`)
3. How do you stream LLM tokens cleanly via **SSE** (`X-Accel-Buffering: no`, `is_disconnected()`, mid-stream `event: error`)—and why does **`BaseHTTPMiddleware`** hurt SSE streams? (`1.1.04`, `1.1.05`)
4. What is the difference between **`401`** and **`403`**, why use **`secrets.compare_digest`**, and why must secrets NEVER go inside a **JWT**? (`1.1.06`)
5. Why load heavy models in **`lifespan`**, why wrap **`TestClient(app)` inside `with`**, and why must non-root Docker containers bind **port `8000`** instead of `80`? (`1.1.07`–`1.1.09`)
6. How do OpenAI's **Responses API** (`text_format=`, `store=False`) and **Chat Completions** (`stream_options`, empty trailing `chunk.choices`) differ? (`1.2.01`)
7. What **three differences** break OpenAI code when ported to **Anthropic Claude**, why does `msg.content[0].text` crash in thinking mode, and when does **Prompt Caching (`1.25×` write)** lose money? (`1.2.02`)
8. How do **Azure OpenAI** (`deployment name`, `DefaultAzureCredential`, `content_filter`) and **LiteLLM `Router`** (`Azure → OpenAI → Anthropic`, capability matching) work together? (`1.2.03`, `1.2.04`)
9. Why does **Ollama** silently drop your system prompt on 5,000-token RAG inputs if **`num_ctx`** stays at default—and when does **vLLM** (`PagedAttention` + `AWQ`) beat Ollama? (`1.2.05`, `1.2.07`)
10. Does an LLM execute your **tool functions** directly, and what happens if you forget to reply to 1 of 2 parallel **`tool_call_id`**s? (`1.2.06`)
11. Why must **`reasoning: str`** come **above** `department: Enum` in a Pydantic `instructor` schema—and why enable Jinja2 **`StrictUndefined`** + `<user_ticket>` XML tags? (`1.3.01`, `1.3.02`)
12. Why does adding manual *"Think step by step"* CoT hurt **`o3` / `DeepSeek-R1`**, and why does placing a timestamp on Line 1 of your system prompt destroy **KV / Prompt Caching**? (`1.3.03`, `1.3.04`)

> ➡️ Pass all 12 and **Phase 1 is 100% complete!** Continue to **[Phase 2 — RAG and Context Engineering →](../Phase%202%20-%20RAG%20and%20Context%20Engineering/README.md)**.
