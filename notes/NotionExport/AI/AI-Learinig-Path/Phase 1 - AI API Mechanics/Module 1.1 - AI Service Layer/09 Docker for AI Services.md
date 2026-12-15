# $\Huge\color{#0D47A1}{\textsf{09 — Docker for AI Services}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(70%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 9 of 11** · [← Prev: 08 Testing with Pytest and TestClient](08%20Testing%20with%20Pytest%20and%20TestClient.md) · [Phase 1 Index](../README.md) · [Next: 10 Optional — Production Extras →](10%20Optional%20-%20Production%20Extras.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Your FastAPI AI service now passes all `pytest` tests (`08`) on your laptop—yet shipping Python AI apps directly onto cloud servers is notorious for *"it worked on my machine!"* mismatches: different Python versions, missing C libraries for `numpy`/`torch`, huge 4 GB rebuilds on every one-line code edit, and containers crashing with `OOMKilled` when multiple workers each load a 1 GB model into RAM! **Docker** seals your exact Python runtime, dependencies, and app into one portable container that runs identically everywhere.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01` (`fastapi run`), `07` (`BaseSettings` env vars & `lifespan` graceful shutdown), `08` (tested code), and `Phase 0.1` Lesson 01 (`requirements.txt`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `10 Optional` (workers & scaling), `11 Milestone — Streaming AI Gateway` (ships with a non-root `Dockerfile`), and local multi-container stacks (`docker-compose` + Postgres/Redis) in `Phases 2–4`.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Docker for AI services appears in ~70% of AI job postings.** Knowing layer caching, non-root security, graceful `SIGTERM` shutdown, and the **`memory = model × workers`** sizing law is mandatory for production deployments.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Image\space vs.\space Container}$ | **Image** = frozen read-only blueprint of your app + dependencies; **Container** = a live running instance of that image. |
| **`Dockerfile`** | Step-by-step recipe telling Docker how to assemble your image layer by layer. |
| $\color{#00695C}\mathbf{Layer\space Caching}$ | Docker saves each unchanged build step so rebuilding after a code edit takes 1 second instead of re-downloading all packages. |
| **`.dockerignore`** | Exclusion list keeping local junk and secrets (`.venv`, `.env`, `.git`, `__pycache__`) **out** of the image. |
| $\color{#4A148C}\mathbf{Multi\text{-}Stage\space Build}$ | A `Dockerfile` with a heavier build stage + a tiny final stage shipping **only** compiled packages and app code. |
| **`docker-compose`** | A YAML file (`docker-compose.yml`) that starts your API alongside companions (Postgres, Redis) in one command. |
| $\color{#E65100}\mathbf{PID\space 1\space and\space SIGTERM}$ | **PID 1** = master process inside the container; **`SIGTERM`** = polite shutdown signal letting FastAPI run `lifespan` cleanup before **`SIGKILL`** pulls the plug. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Container vs. Virtual Machine (and the Shipping Container Analogy)}}$

* **Virtual Machine (VM):** Boots an *entire second operating system*—takes minutes and gigabytes of RAM.
* **Docker Container:** Shares the host OS kernel and starts in **<1 second** using megabytes—it is simply an isolated process with its own tidy filesystem.

Just as standardized **shipping containers** let any crane load any ship identically, Docker packs your Python runtime, exact package versions, and code into one sealed box: **build once, run identically on your laptop or any cloud**.

```mermaid
flowchart LR
    L1["1. FROM python:3.12-slim<br/>(Cached Base OS)"] --> L2["2. COPY requirements.txt<br/>RUN pip install<br/>(Slow — CACHED Across Code Edits!)"]
    L2 --> L3["3. COPY ./app /code/app<br/>(Fast — Rebuilds Only on Code Change!)"]
    L3 --> L4["4. USER appuser + EXPOSE 8000<br/>CMD ['fastapi','run',...]"]

    style L1 fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style L2 fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C
    style L3 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style L4 fill:#EDE7F6,stroke:#512DA8,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Put things that **rarely change** (`requirements.txt` + `pip install`) near the **top** of your `Dockerfile`, and things that **change every 5 minutes** (`./app` code) at the **bottom**—turning 3-minute AI dependency rebuilds into 1-second rebuilds!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`python:3.12-slim`**, copying `requirements.txt` before code (**layer caching**), **`.dockerignore`**, running as a **non-root user on port `8000`**, **exec-form `CMD`** (`SIGTERM` graceful shutdown), **`HEALTHCHECK`**, env-based `MODEL_NAME` config, and sizing **`memory = model × workers`**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Slim Images & Local Stacks):** **Multi-stage builds** (stripping compilers from final image) and **`docker-compose`** (running API + Postgres/Redis locally).
> * $\color{#757575}\blacktriangleright$ **Reference Only (Specialised):** `distroless` minimal images (no shell inside) and avoiding `alpine` for Python AI wheels.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{9.1 Production FastAPI AI Dockerfile (Annotated Line by Line)}}$ (`🟢 Core`)

```dockerfile
FROM python:3.12-slim

# 1. Container-friendly Python settings & default env-based model config (never hardcode models!)
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MODEL_NAME="gpt-4o-mini"

WORKDIR /code

# 2. Layer Caching: copy ONLY requirements first so heavy AI pip installs stay cached!
COPY requirements.txt /code/requirements.txt
RUN pip install --no-cache-dir --upgrade -r /code/requirements.txt

# 3. Copy application code LAST (changes most often -> only this tiny layer rebuilds)
COPY ./app /code/app

# 4. Security: drop root privileges! Non-root users MUST bind an unprivileged port (>= 1024, e.g. 8000!)
RUN useradd --create-home appuser && chown -R appuser:appuser /code
USER appuser
EXPOSE 8000

# 5. Built-in Health Check so Docker / orchestrators detect hung workers automatically
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"

# 6. Exec form (JSON array!) -> fastapi becomes PID 1 so SIGTERM triggers graceful lifespan shutdown!
CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```

* **`PYTHONDONTWRITEBYTECODE=1`** skips `.pyc` cache files inside containers; **`PYTHONUNBUFFERED=1`** flushes logs immediately so crashes never disappear into a buffer!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{9.2 Base Images and Multi-Stage Builds (Mini-References)}}$

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Base Image Choice:}}$ `slim` $\color{#283593}{\textsf{vs.}}$ `alpine` $\color{#283593}{\textsf{vs.}}$ `distroless`
* **`python:3.12-slim`** (`🟢 Core — Default`): Small `glibc`-based Linux image where pre-built Python AI wheels (`numpy`, `pydantic-core`, `torch`, `tiktoken`) install cleanly in seconds.
* **`python:3.12-alpine`** (`⚪ Reference — Avoid for AI!`): Tiny `musl`-based image—**breaks pre-built AI wheels**, forcing slow C/Rust compiles or build crashes. Stay on `slim` for AI!
* **`distroless`** (`🟡 Occasional — Hardened Security`): Zero shell/package manager (smallest attack surface), but harder to debug interactively.

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Multi-Stage Build (Smaller, Cleaner Production Images)}}$ (`🟡 Occasional`)
When an AI dependency needs C/Rust compilers during `pip install`, compile inside a **`builder`** stage and copy **only** the finished packages into a clean `slim` final stage:

```dockerfile
# ---- Stage 1: Builder (has gcc/build tools) ----
FROM python:3.12 AS builder
WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir --target=/deps -r requirements.txt

# ---- Stage 2: Slim Production Image (zero build tools shipped!) ----
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 MODEL_NAME="gpt-4o-mini"
WORKDIR /code
COPY --from=builder /deps /usr/local/lib/python3.12/site-packages
COPY ./app /code/app
RUN useradd --create-home appuser && chown -R appuser:appuser /code
USER appuser
EXPOSE 8000
CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{9.3}}$ `.dockerignore`, `docker run` $\large\color{#BF360C}{\textsf{and}}$ `docker-compose` (`🟢 Core`)

Create **`.dockerignore`** right next to your `Dockerfile` so local virtualenvs and secret `.env` files are **never** copied into your image:
```gitignore
.venv
__pycache__
*.pyc
.env
.git
tests
```

Build and run locally, injecting secrets and environment-based model overrides strictly at **runtime** (`--env-file`):
```powershell
docker build -t ai-gateway .
docker run -p 8000:8000 --env-file .env -e MODEL_NAME="gpt-4.1" ai-gateway
# -p 8000:8000 maps host port 8000 -> container port 8000!
```

When your AI service needs companion databases (like **pgvector** in Phase 2 or **Redis** in Phase 4), **`docker-compose.yml`** launches the entire stack together:
```yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    environment:
      - MODEL_NAME=gpt-4o-mini
  # postgres: ...   # Added in Phase 2 (pgvector)
  # redis: ...      # Added in Phase 4 (Semantic Cache & Rate Limits)
```
Run with one command: `docker compose up --build`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{9.4 The AI Container Catch: Memory = Model × Workers (and Graceful Shutdown)}}$ (`🟢 Core`)

Every `--workers N` process loads its **own separate copy** of any local model (`Phase 0.2`) into RAM:
* **1 GB embedding model × `--workers 4` = ~4 GB RAM** → crashes a 3 GB container with **`OOMKilled`**!
* **Cluster Rule:** On Kubernetes / Container Apps, run **1 process per container** (`CMD ["fastapi", "run", ...]`) and scale by adding **more containers (replicas)**—not more `--workers` inside one box! *(Note: the old `tiangolo/uvicorn-gunicorn-fastapi` image is deprecated—always build from official `python:3.12-slim`.)*

```diff
- ❌ SHELL-FORM CMD + SECRETS IN IMAGE (Skips lifespan shutdown & leaks secrets!):
- COPY .env /code/.env                                 # Baked into image layers forever!
- CMD fastapi run app/main.py --port 80                # Shell is PID 1 -> swallows SIGTERM!

+ ✅ EXEC-FORM CMD + RUNTIME ENV + NON-ROOT PORT 8000:
+ USER appuser
+ CMD ["fastapi", "run", "app/main.py", "--port", "8000"]  # FastAPI is PID 1 -> graceful shutdown!
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Exec-Form CMD Matters for Graceful Shutdown}}$
> When Docker stops a container, it sends **`SIGTERM`** strictly to **PID 1**. With **exec form** (`CMD ["fastapi", "run", ...]`), FastAPI itself is PID 1—so it stops accepting new calls, lets in-flight LLM requests finish, and runs your **`lifespan` shutdown (`await llm.aclose()`, Lesson 07)** cleanly! With shell form (`CMD fastapi run ...`), `/bin/sh` sits at PID 1, ignores `SIGTERM`, and after 10 seconds Docker sends **`SIGKILL`** (pulling the power plug!).

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Gateway Deployment (`1.1.11 Milestone`):** Your Streaming AI Gateway ships with this exact non-root, layer-cached, `HEALTHCHECK`-enabled `Dockerfile` listening on port `8000`.
* $\color{#00897B}\bullet$ **Zero Hardcoded Models:** Injecting `MODEL_NAME` via runtime `-e` / `--env-file` lets you roll out a new model version in seconds without rebuilding a single Docker image.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Single-box worker math `(2 × cores) + 1`, connection pools, `slowapi`, gRPC & WebSockets** → next lesson (`10 Optional — Production Extras`)
> * $\color{#0288D1}\bullet$ **Multi-container `docker-compose` with `pgvector` and `Qdrant`** → `Phase 2` (`Module 2.2`)
> * $\color{#0288D1}\bullet$ **Hardened ephemeral Docker code-execution sandboxes (`--network none --cap-drop ALL`)** → `Phase 3` (`Module 3.5`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Base Image** | `🟢 Core (Daily)` | **`python:3.12-slim`** vs. `alpine` vs. `distroless` | **`slim`** default (AI wheels work cleanly) · avoid `alpine` (musl breaks wheels) · `distroless` only for locked-down security. |
| **Scaling Mode** | `🟢 Core (Daily)` | **1 process/container + replicas** vs. `--workers N` | **1 process/container** on clusters (clean memory isolation) · `--workers` only on a single VM (mind `model × workers`!). |
| **Build Pattern** | `🟡 Occasional` | Single-stage vs. **Multi-stage** | Single-stage for pure-Python APIs · **Multi-stage** whenever C/Rust compilers are needed during `pip install`. |
| **Local Multi-App** | `🟡 Occasional` | `docker run` vs. **`docker compose`** | `docker run` for 1 API container · **`docker compose`** whenever Postgres, Qdrant, or Redis run alongside it. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`PermissionError: [Errno 13]` on container boot** | Non-root `USER appuser` tried to bind privileged port `80` (`< 1024`)! | Bind an unprivileged port: **`--port 8000`** (`EXPOSE 8000`). |
| **`lifespan` shutdown skipped + 10s stop hang** *(Silent Trap!)* | Used shell-form `CMD fastapi run ...` (shell swallowed `SIGTERM`). | Use JSON **exec form**: **`CMD ["fastapi", "run", ...]`**. |
| **Secrets leaked inside `docker history`** *(Security Trap!)* | Passed API keys via `ARG` / `ENV` or `COPY .env` into the image. | Add `.env` to **`.dockerignore`**; pass secrets at runtime (`--env-file`). |
| **Container dies with `OOMKilled`** | `workers × local_model_RAM` exceeded container memory limit. | Reduce workers or use 1 process/container + scale replicas. |
| **3-minute `pip install` reruns on every code tweak** | Wrote `COPY . /code` *before* `RUN pip install`. | Always `COPY requirements.txt` + `pip install` **before** `COPY ./app`. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 MODEL_NAME="gpt-4o-mini"
WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt    # Cached layer!
COPY ./app /code/app                                  # Rebuilds fast!
RUN useradd --create-home appuser && chown -R appuser:appuser /code
USER appuser
EXPOSE 8000
CMD ["fastapi", "run", "app/main.py", "--port", "8000"]
```
```powershell
docker build -t my-ai-service .
docker run -p 8000:8000 --env-file .env my-ai-service
```

* $\color{#2E7D32}\bullet$ **5 Docker Golden Rules:** `requirements.txt` before code · `.dockerignore` (`.venv`, `.env`) · non-root on port `8000` · exec-form `CMD` (`SIGTERM`) · `memory = model × workers`.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"Why copy `requirements.txt` before app code in an AI `Dockerfile`, and why does `--workers 4` often crash AI containers?"* → Copying `requirements.txt` first preserves Docker's **layer cache** for heavy AI dependencies (`torch`, `transformers`) so code edits rebuild in seconds. Each worker process loads its **own copy** of local models into RAM (`memory = model × workers`), causing **`OOMKilled`**—so on cloud clusters, run **one process per container** and scale horizontally by adding containers.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **AI Memory Sizing Check:** Your FastAPI container has **3 GB RAM** and loads a **1 GB** local embedding model in `lifespan`. You launch it with `--workers 4`. **What happens, and what are the two cleanest architectural fixes?**
2. **Shutdown & Security Check:** Why does switching to `USER appuser` require changing `--port 80` to `--port 8000`—and why must `CMD` use `["fastapi", "run", ...]` brackets instead of a plain string?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Fixing the 4-Worker OOMKilled Crash}}$
* $\color{#D32F2F}\bullet$ **It crashes with `OOMKilled`!** Each of the 4 worker processes loads its **own** 1 GB copy of the model (`4 × 1 GB = ~4 GB+`), blowing past the 3 GB container cap.
* $\color{#2E7D32}\bullet$ **Two fixes:** (1) On a single box, drop to `--workers 1` or `2` so `model × workers` fits with headroom; or (2) on a cloud cluster, run **1 process per container** and scale horizontally by adding **more containers**!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Non-Root Port 8000 and Exec-Form CMD}}$
* $\color{#0288D1}\bullet$ **Port `8000`:** Linux restricts ports `< 1024` (like `80`) to `root`—non-root `appuser` gets `PermissionError` on port `80`, so bind `8000` (unprivileged).
* $\color{#2E7D32}\bullet$ **Exec-form `CMD [...]`:** Makes FastAPI **PID 1** so Docker's **`SIGTERM`** reaches FastAPI directly and triggers clean **`lifespan` shutdown** instead of being swallowed by a wrapper shell until `SIGKILL`!

---

🎉 **Lesson Complete!** Your AI service is now container-ready. Next, let's cover the **`[OPTIONAL]` Production Extras** (single-box worker math, LLM client connection pools, `slowapi` rate limiting & per-user token quotas, gRPC, and WebSockets) before our Milestone: continue to [10 Optional — Production Extras →](10%20Optional%20-%20Production%20Extras.md)

</details>