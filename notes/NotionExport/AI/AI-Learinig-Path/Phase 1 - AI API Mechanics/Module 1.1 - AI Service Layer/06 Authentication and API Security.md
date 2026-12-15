# $\Huge\color{#0D47A1}{\textsf{06 — Authentication and API Security}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW-FFB300?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 6 of 11** · [← Prev: 05 Structure — APIRouter, Middleware, CORS](05%20Structure%20-%20APIRouter%20Middleware%20CORS.md) · [Phase 1 Index](../README.md) · [Next: 07 Config, Lifespan and Background Tasks →](07%20Config%20Lifespan%20and%20Background%20Tasks.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `05`, we organized your streaming AI gateway into clean `APIRouter` modules and left a placeholder `require_api_key` guard on `/chat`. The moment an AI service goes live on the internet, it is a **high-cost, abusable target**—anyone who discovers your URL can burn thousands of dollars on your LLM API bill in minutes! You need rock-solid **Authentication** (*who are you?*) and **Authorization** (*what are you allowed to do?*) wired cleanly before any expensive model call runs.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `02 Dependency Injection` (`Depends` runs before the handler), `03 Error Handling` (`HTTPException`), and `05 APIRouter` (gating whole feature groups).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `07 Config` (loading API keys safely with `BaseSettings` + `SecretStr`), `11 Milestone — Streaming AI Gateway` (per-key rate limits & usage tracking), and `Phase 4.3` (AI-specific guardrails & DLP).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** "How do you secure an AI endpoint?" and "`401` vs. `403`?" are near-guaranteed backend and AI-architect interview questions. Two patterns—**API keys** and **OAuth2 / JWT Bearer tokens**—cover ~95% of real AI services.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Authentication\space (Authn)}$ | **Who are you?** Proving caller identity (missing/bad credential → **`401 Unauthorized`**). |
| $\color{#0D47A1}\mathbf{Authorization\space (Authz)}$ | **What are you allowed to do?** Checking roles/scopes (known caller lacking permission → **`403 Forbidden`**). |
| $\color{#00695C}\mathbf{API\space Key}$ | A secret string sent in a header (`X-API-Key`) to prove a service or client is permitted to call your gateway. |
| **`APIKeyHeader`** | FastAPI's built-in security helper that reads an API-key header and adds the 🔒 **Authorize** button in `/docs`. |
| $\color{#4A148C}\mathbf{Bearer\space Token}$ | A token sent in `Authorization: Bearer <token>`—*"whoever bears this valid token gets in."* |
| $\color{#4A148C}\mathbf{OAuth2\space and\space JWT}$ | **OAuth2** = standard login-to-token flow; **JWT (JSON Web Token)** = a signed, expiring token carrying user ID & roles. |
| **`secrets.compare_digest`** | A **constant-time** string comparison that prevents timing attacks from guessing secret keys byte by byte. |
| $\color{#E65100}\mathbf{Role\space /\space Scope}$ | A permission label attached to a user or token (e.g., `"admin"`, `"chat:write"`) checked during authorization. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Locked Lab With Swipe Cards and Photo Badges}}$

Think of your LLM endpoints as **expensive lab equipment behind a locked door**:
* **API Key = A Shared Swipe Card:** Great for internal backend services calling your AI gateway. The door guard (a FastAPI **dependency**) checks the card *before* anyone touches the machines.
* **JWT = A Time-Stamped Photo Badge:** Issued at reception when an individual user logs in—shows *which* person they are, their **role** (e.g., `"admin"`), and **when the badge expires**!

```mermaid
flowchart LR
    REQ["📨 Incoming Request<br/>(X-API-Key or Bearer JWT)"] --> AUTHN{"🔐 1. Authentication<br/>(Valid Credential?)"}
    AUTHN -->|"Missing / Invalid"| E401["🚫 401 Unauthorized<br/>(LLM Never Called!)"]
    AUTHN -->|"Valid Identity"| AUTHZ{"🛡️ 2. Authorization<br/>(Has Role / Scope?)"}
    AUTHZ -->|"Not Permitted"| E403["⛔ 403 Forbidden<br/>(Known User, No Access)"]
    AUTHZ -->|"Allowed"| EP["🚀 Endpoint Handler<br/>(Calls LLM Safely)"]

    style REQ fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style AUTHN fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style E401 fill:#FFEBEE,stroke:#C62828,color:#B71C1C
    style AUTHZ fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style E403 fill:#FCE4EC,stroke:#C2185B,color:#880E4F
    style EP fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Authentication is simply **a check that runs *before* your endpoint**—and in FastAPI, that is literally a **`Depends(...)` dependency** (`02`)! Securing a route, a router (`05`), or an entire app is just attaching one auth dependency.

**The Old / Painful Way:** Copy-pasting `if request.headers.get("X-API-Key") == SECRET:` inside every endpoint—easy to forget on one new route, impossible to rotate cleanly, and vulnerable to **timing attacks** via `==`.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** API-key gating with **`APIKeyHeader(name="X-API-Key", auto_error=False)`** + **`secrets.compare_digest`**, enforcing **`401` vs. `403`** accurately, verifying **JWT** signature + expiry (`PyJWT`), and keeping secrets in env vars behind HTTPS.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Multi-User Apps):** Role/scope **authorization** dependencies (`require_admin`) and full **OAuth2 login + `passlib`** password hashing flows.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Legacy Web):** Server-side **session cookies** + CSRF protection (mostly traditional server-rendered websites).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.1 API-Key Authentication (The Standard for AI Gateways)}}$ (`🟢 Core`)

Use **`APIKeyHeader`** with **`auto_error=False`** and **`secrets.compare_digest`** so missing keys return a crisp **`401 Unauthorized`** (not FastAPI's default `403`!), multiple keys support zero-downtime key rotation, and `/docs` gets a clickable 🔒 Authorize button:

```python
import os
import secrets
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import APIKeyHeader

app = FastAPI()

# Load allowed keys from env (Lesson 07 upgrades this cleanly to BaseSettings + SecretStr!)
raw_keys = os.environ.get("GATEWAY_API_KEYS", "demo-key-alice,demo-key-bob")
VALID_KEYS = {k.strip() for k in raw_keys.split(",") if k.strip()}

# auto_error=False lets US raise 401 Unauthorized consistently when the header is missing!
api_key_scheme = APIKeyHeader(name="X-API-Key", auto_error=False)

def require_api_key(key: str | None = Depends(api_key_scheme)) -> str:
    # secrets.compare_digest = constant-time compare (defeats timing attacks!)
    if not key or not any(secrets.compare_digest(key, valid) for valid in VALID_KEYS):
        raise HTTPException(status_code=401, detail="Invalid or missing API key")
    return key                                   # Optionally inject caller key for usage logging!

@app.post("/chat")
async def chat(caller_key: str = Depends(require_api_key)):   # Runs BEFORE handler!
    return {"reply": "Authenticated!", "caller": caller_key[:8] + "..."}

@app.get("/health")                              # Left public so load balancers can ping it!
def health():
    return {"status": "ok"}
```

```diff
- ❌ TWO SILENT AUTH TRAPS (Timing Leak + Wrong 403 Status):
- api_key_scheme = APIKeyHeader(name="X-API-Key")     # Default auto_error=True -> returns 403 on missing key!
- def check(key: str = Depends(api_key_scheme)):
-     if key != SECRET_KEY: raise HTTPException(401)  # '!=' leaks timing bytes!

+ ✅ CONSTANT-TIME 401 AUTH (Supports Multi-Key Rotation):
+ api_key_scheme = APIKeyHeader(name="X-API-Key", auto_error=False)
+ def require_api_key(key: str | None = Depends(api_key_scheme)) -> str:
+     if not key or not any(secrets.compare_digest(key, k) for k in VALID_KEYS):
+         raise HTTPException(status_code=401, detail="Invalid or missing API key")
+     return key
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.2 Bearer Tokens and JWT Verification (Multi-User Apps)}}$ (`🟢 Core`)

When individual end users log in, your API accepts **`Authorization: Bearer <jwt>`** using FastAPI's `OAuth2PasswordBearer` and verifies the token's **signature AND expiry (`exp`)** with **`PyJWT`** (`pip install pyjwt`):

```python
import datetime
import os
import jwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
JWT_SECRET = os.environ.get("JWT_SECRET", "dev-only-change-in-prod")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# --- 1. Issuing (signing) a token after login ---
def create_access_token(user_id: str, roles: list[str]) -> str:
    payload = {
        "sub": user_id,                          # Subject (who the user is)
        "roles": roles,                          # Non-sensitive claims ONLY!
        "exp": datetime.datetime.now(datetime.timezone.utc) + datetime.timedelta(hours=1),
    }
    return jwt.encode(payload, JWT_SECRET, algorithm="HS256")

# --- 2. Verifying a token on every protected request ---
def get_current_user(token: str = Depends(oauth2_scheme)) -> dict:
    try:
        # Pinning `algorithms=["HS256"]` blocks `alg: none` forgery attacks!
        payload = jwt.decode(token, JWT_SECRET, algorithms=["HS256"])
        return {"user_id": payload["sub"], "roles": payload.get("roles", [])}
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

@app.get("/me")
async def read_me(user: dict = Depends(get_current_user)):
    return user
```

A JWT has **3 Base64-encoded parts separated by dots**: **`Header.Payload.Signature`** (algorithm · claims · tamper-proof signature).

> [!CAUTION]
> ### $\color{#B71C1C}{\textsf{JWTs ARE SIGNED, NOT ENCRYPTED!}}$
> Anyone holding a JWT can Base64-decode its middle `Payload` section in one second with zero secret key! **NEVER put passwords, OpenAI API keys, SSNs, or private PII inside a JWT payload**—store only non-sensitive identifiers (`sub`, `roles`, `exp`).

*(Awareness — full user login: for username/password accounts, hash stored passwords one-way with `passlib`/`bcrypt`, issue a short-lived JWT at `POST /token`, and verify it on every request as above.)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.3 Authorization: Checking Roles and Scopes (401 vs. 403)}}$ (`🟡 Occasional`)

Once `get_current_user` proves **who** the caller is (`401` if invalid), chain a second dependency to check **what** they are allowed to do (**`403 Forbidden`** if not permitted!):

```python
def require_admin(user: dict = Depends(get_current_user)) -> dict:
    if "admin" not in user["roles"]:
        raise HTTPException(status_code=403, detail="Admin role required")   # 403: known, not allowed!
    return user

@app.delete("/chats/{chat_id}", dependencies=[Depends(require_admin)])
async def delete_chat(chat_id: str):
    return {"deleted": chat_id}
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.4 Credential Types Compared (3 Mini-References)}}$

1. **API Key (`X-API-Key`)** — `🟢 Core (Service Gateways)`
   * **Key Features:** Zero login flow; instant validation; supports multi-key rotation.
   * **✅ Use when:** Internal microservices, B2B AI gateways, or backend-to-backend calls.
   * **🚫 Avoid when → use OAuth2 + JWT:** Individual end users log in with distinct identities and permissions.
   * **⚠️ Gotcha:** A shared key cannot tell two humans apart—rotate immediately if leaked.

2. **OAuth2 + JWT (Bearer Token)** — `🟢 Core (User-Facing Apps)`
   * **Key Features:** Per-user identity, built-in `exp` expiry, carries roles/scopes, stateless verification (no DB hit per request).
   * **✅ Use when:** Multi-user web/mobile AI apps needing per-user quotas and permissions.
   * **🚫 Avoid when → use API Key:** A simple internal backend gateway where full login flows are overkill.
   * **⚠️ Gotcha:** Always verify signature + `exp` + pinned `algorithms=["HS256"]`; never put secrets in the payload.

3. **Session Cookies** — `⚪ Reference Only`
   * **Key Features:** Automatic browser handling; instant server-side logout by deleting the session row.
   * **✅ Use when:** Traditional single-domain server-rendered websites.
   * **🚫 Avoid when → use JWT:** Cross-domain SPA frontends, mobile apps, or API gateways.
   * **⚠️ Gotcha:** Requires server-side session storage AND **CSRF** (cross-site request forgery) protection.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{6.5 Security Hygiene Checklist (Cheap High-Impact Wins)}}$ (`🟢 Core`)

* $\color{#2E7D32}\bullet$ **Secrets in Env / Key Vault:** Never hardcode keys in code or commit `.env` to Git (upgraded cleanly in `07`).
* $\color{#2E7D32}\bullet$ **Never Log Secrets:** Scrub `X-API-Key` and `Authorization` headers from middleware and exception logs.
* $\color{#2E7D32}\bullet$ **HTTPS / TLS in Front:** Terminate TLS at your cloud load balancer / reverse proxy so keys never travel in plaintext.
* $\color{#2E7D32}\bullet$ **Keep `/health` Public:** Attach auth to feature routers (`APIRouter(dependencies=[...])`) rather than globally if orchestrators ping `/health` without keys.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: FastAPI Security Schemes}}$
> `APIKeyHeader` and `OAuth2PasswordBearer` are simply callable classes used inside `Depends(...)`. Beyond extracting the header string, they automatically register an OpenAPI **security scheme** so Swagger `/docs` renders the 🔒 **Authorize** button—and because they run *before* your handler in the dependency graph, rejected calls never execute your LLM code!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Gateway Protection (`1.1.11 Milestone`):** `APIKeyHeader(auto_error=False)` + `secrets.compare_digest` is the exact auth guard protecting your Streaming AI Gateway—and returning the verified key lets you enforce per-user rate limits (`slowapi`) and per-user token billing!
* $\color{#00897B}\bullet$ **Clean Enterprise Scaling:** Starting with API keys for internal services and stepping up to OAuth2/JWT for end-user apps keeps your security architecture proportional to real risk.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Loading API keys & JWT secrets safely with `BaseSettings` + `SecretStr`** → next lesson (`07 Config, Lifespan and Background Tasks`)
> * $\color{#0288D1}\bullet$ **Overriding auth dependencies cleanly during automated `pytest` runs** → `08 Testing with Pytest and TestClient`
> * $\color{#0288D1}\bullet$ **AI-specific security: Prompt Injection, Llama Guard, NeMo Guardrails & Presidio PII DLP** → `Phase 4` (`Module 4.3`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Credential Type** | `🟢 Core (Daily)` | **API Key** vs. **OAuth2/JWT** vs. Cookie | **API Key** for internal/B2B AI gateways · **OAuth2/JWT** for multi-user apps · Cookies only for traditional server-rendered sites. |
| **Header Reader** | `🟢 Core (Daily)` | Raw `Header()` vs. **`APIKeyHeader(auto_error=False)`** | **`APIKeyHeader(auto_error=False)`** — shows 🔒 in `/docs` AND lets you raise clean `401` on missing keys! |
| **Attachment Scope** | `🟢 Core (Daily)` | Route vs. **Router** vs. Global App | **Router** (`APIRouter(dependencies=[...])`) to protect `/chat` while keeping `/health` open for orchestrators. |
| **Status Code** | `🟢 Core (Daily)` | **`401`** vs. **`403`** | **`401`** = missing/invalid/expired credential · **`403`** = valid identity lacking required role/scope. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Missing API key returns `403` instead of `401`!** *(Silent FastAPI Trap!)* | `APIKeyHeader` defaults to `auto_error=True`, which raises `403`. | Pass **`auto_error=False`** and explicitly `raise HTTPException(401, ...)`. |
| **Timing attack vulnerability** *(Silent Security Trap!)* | Compared secrets with plain `if key == SECRET:`. | Always compare secrets with **`secrets.compare_digest(a, b)`**. |
| **User PII / secrets exposed in browser DevTools** *(Security Trap!)* | Stored sensitive data inside a **JWT** assuming it was encrypted. | JWTs are **signed, NOT encrypted**—keep only non-sensitive IDs/roles inside! |
| **Expired or forged JWT accepted** | Omitted `exp` claim or forgot to pin `algorithms=["HS256"]`. | Always set `exp` on encode and pass **`algorithms=["HS256"]`** on `jwt.decode`. |
| **Load balancer marks healthy container dead (`401` on `/health`)** | Attached auth globally on `FastAPI(dependencies=[...])`. | Attach auth on protected `APIRouter`s so `/health` stays public. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import secrets
from fastapi import Depends, HTTPException
from fastapi.security import APIKeyHeader

api_key_scheme = APIKeyHeader(name="X-API-Key", auto_error=False)

def require_api_key(key: str | None = Depends(api_key_scheme)) -> str:
    if not key or not any(secrets.compare_digest(key, k) for k in VALID_KEYS):
        raise HTTPException(status_code=401, detail="Invalid or missing API key")
    return key

# JWT verify (PyJWT):
# payload = jwt.decode(token, SECRET, algorithms=["HS256"])   # Checks signature + exp!
# Authn (who?) -> 401  |  Authz (allowed?) -> 403
```

* $\color{#2E7D32}\bullet$ **Auth = a `Depends(...)` guard running *before* your LLM handler.**
* $\color{#2E7D32}\bullet$ **Never use `==` for secrets** (`secrets.compare_digest`), **never put PII in JWTs**, and **always run HTTPS in prod**.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How would you secure an AI FastAPI gateway, and what is the exact difference between `401` and `403`?"* → Gate protected routers with a FastAPI **auth dependency** (`APIKeyHeader(auto_error=False)` + `secrets.compare_digest` for service gateways, or `OAuth2PasswordBearer` + `PyJWT` verifying signature and `exp` for user-facing apps), keeping secrets in env/Key Vault behind HTTPS. **`401 Unauthorized`** means *authentication failed* (missing, wrong, or expired credential); **`403 Forbidden`** means *identity is valid, but the caller lacks permission/role* for that action.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Authn vs. Authz & Timing Check:** A request hits `POST /chat` with **no `X-API-Key` header**. What HTTP status code should come back, does `chat()` run—and why must you use `secrets.compare_digest` instead of `==`?
2. **JWT Security Trap:** A teammate suggests storing the user's personal OpenAI API key inside their JWT payload so the server doesn't need a database lookup. **Why is this a severe security vulnerability?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Missing API Key Behavior and Constant-Time Comparison}}$
* $\color{#2E7D32}\bullet$ Return **`401 Unauthorized`** (using `APIKeyHeader(auto_error=False)`), and **`chat()` never executes** because the dependency blocks the request before the handler runs—protecting your LLM budget!
* $\color{#0288D1}\bullet$ **`secrets.compare_digest`** compares strings in **constant time**, whereas plain `==` stops at the first wrong character and can leak secret characters through tiny timing differences (a **timing attack**).

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Why Storing Secrets Inside a JWT Is Dangerous}}$
* $\color{#D32F2F}\bullet$ **JWTs are cryptographically SIGNED (tamper-proof), NOT encrypted!** Anyone who sees the token (browser storage, logs, proxies) can Base64-decode its payload in one second and steal the plaintext OpenAI API key.
* $\color{#2E7D32}\bullet$ **Fix:** Put only non-sensitive identifiers (`sub`, `roles`, `exp`) inside a JWT; keep real secrets strictly server-side in environment variables or a secrets manager!

---

🎉 **Lesson Complete!** Notice how we still read `GATEWAY_API_KEYS` and `JWT_SECRET` using raw `os.environ.get(...)` here. Next, let's upgrade configuration to validated **`BaseSettings` + `SecretStr`**, load heavy AI clients **once at startup (`lifespan`)**, and log token usage *after* responding (`BackgroundTasks`): continue to [07 Config, Lifespan and Background Tasks →](07%20Config%20Lifespan%20and%20Background%20Tasks.md)

</details>