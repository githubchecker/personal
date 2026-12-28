# $\Huge\color{#0D47A1}{\textsf{04 — LiteLLM: Multi-Provider Router}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(85%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 4 of 8** · [← Prev: 03 Azure OpenAI](03%20Azure%20OpenAI.md) · [Phase 1 Index](../README.md) · [Next: 05 Ollama Local Models →](05%20Ollama%20Local%20Models.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Across `01`–`03`, you mastered **OpenAI**, **Anthropic Claude**, and **Azure OpenAI**—and saw the exact friction of supporting more than one vendor: three client classes, three response shapes, and three error hierarchies! Worse, if your single provider hits a `429` rate limit or outage, your entire AI service goes dark. **LiteLLM** collapses **100+ providers** into **one OpenAI-format call**, adds **automatic failover and load-balancing (`Router`)**, and tracks **dollar spend across every vendor**.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01`–`03` (OpenAI, Claude, Azure OpenAI SDKs) and `Module 1.1` (`03` retries/fallbacks & `04` async SSE streaming).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `05 Ollama` (plugging free local models into the exact same router), `08 Milestone — Multi-Provider LLM Router`, and `Phase 4.4` (production fallback chains + budget caps).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **LiteLLM appears in ~60–85% of Lead/Architect JDs**—it is the industry-standard answer to *"How do you avoid vendor lock-in, survive provider outages, and enforce spend caps across multiple LLMs?"*

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{LiteLLM}$ | An open-source library (`pip install litellm`) calling **100+ LLM providers** using one unified OpenAI-format interface. |
| **`provider/model`** | LiteLLM's routing string naming both vendor and model (e.g., `"openai/gpt-4o"`, `"anthropic/claude-sonnet-4-20250514"`). |
| **`acompletion()`** | The **`async` (`await`-able)** LiteLLM call built for FastAPI so slow calls never block your event loop. |
| **`Router`** | A LiteLLM object managing multiple deployments with **retries, load-balancing, and automatic cross-provider fallbacks**. |
| $\color{#2E7D32}\mathbf{Fallback\space Chain}$ | Ordered backup plan: if Azure OpenAI returns `429`/`500`, automatically try Direct OpenAI, then Anthropic! |
| **`completion_cost()`** | Helper that calculates the exact dollar cost of any provider's response from live pricing tables. |
| **`BudgetManager`** | SDK helper enforcing hard dollar caps per user/project across providers. |
| $\color{#4A148C}\mathbf{LiteLLM\space Proxy}$ | LiteLLM run as a standalone central HTTP gateway server (`:4000`) with virtual keys and org-wide spend tracking. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Universal Travel Adapter Plus a Smart Switchboard}}$

Every cloud provider has its own wall socket (`OpenAI`, `Anthropic`, `Azure`, `Ollama`). **LiteLLM is a universal travel adapter**: you write your code **once** using the standard OpenAI plug, and LiteLLM translates it to whichever wall socket you pick. Add **`Router`** and it also becomes a **switchboard operator**—if Line 1 is busy (`429`) or dead (`500`), it instantly reroutes the call to Line 2!

```mermaid
flowchart LR
    APP["🚀 Your FastAPI App<br/>(One OpenAI-Format Call)"] --> R{"⚡ LiteLLM Router<br/>(Retries + Load Balance)"}
    R -->|"1. Primary"| P1["🔷 Azure OpenAI<br/>azure/prod-gpt4o"]
    P1 -->|"429 / 500"| R
    R -->|"2. Fallback 1"| P2["🟢 Direct OpenAI<br/>openai/gpt-4o"]
    P2 -->|"Fail"| R
    R -->|"3. Fallback 2"| P3["🟣 Anthropic Claude<br/>anthropic/claude-sonnet-4"]
    P1 -->|"OK"| OUT["📦 Normalized OpenAI Response<br/>+ Unified Dollar Cost"]
    P2 -->|"OK"| OUT
    P3 -->|"OK"| OUT

    style APP fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style R fill:#FFF8E1,stroke:#F57F17,stroke-width:2px,color:#E65100
    style P1 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style P2 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style P3 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style OUT fill:#C8E6C9,stroke:#1B5E20,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Write your LLM call **once** in OpenAI format; switching vendors or surviving an outage becomes a **configuration change**, never a code rewrite!

```diff
- ❌ WITHOUT LITELLM (Brittle per-provider branching everywhere!):
- if provider == "openai":      r = await openai_client.chat.completions.create(...)
- elif provider == "anthropic": r = await claude_client.messages.create(...)   # Different shape!
- elif provider == "azure":     r = await azure_client.chat.completions.create(...)

+ ✅ WITH LITELLM (One async call + normalized response for 100+ providers!):
+ r = await acompletion(model="anthropic/claude-sonnet-4-20250514", messages=[...])
+ reply = r.choices[0].message.content   # Always OpenAI shape — even for Claude & Ollama!
```

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Calling **`await acompletion(model="provider/model", ...)`** in FastAPI, configuring **`Router`** with **`fallbacks`** (`Azure → OpenAI → Anthropic`), streaming deltas uniformly, and computing spend via **`completion_cost()`**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Enterprise Cost & Scale):** Enforcing user spend caps with **`BudgetManager`**, tuning **`routing_strategy`**, and deploying **LiteLLM Proxy Server** for org-wide virtual keys.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Edge Cases):** `drop_params=True` (silently drops provider-unsupported parameters—use cautiously!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.1 Unified Async Calls and Streaming Across Providers}}$ (`🟢 Core`)

Install inside your `.venv`:
```powershell
pip install litellm
```
LiteLLM automatically reads each provider's standard `.env` key (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `AZURE_API_KEY`, `AZURE_API_BASE`, `AZURE_API_VERSION`):

```python
from litellm import acompletion, completion_cost

async def ask_any_provider(model_str: str, prompt: str) -> tuple[str, float]:
    # Same call works for "openai/gpt-4o-mini", "anthropic/claude-sonnet-4-20250514",
    # "azure/prod-gpt4o", or "ollama/llama3.2"!
    resp = await acompletion(
        model=model_str,
        messages=[{"role": "user", "content": prompt}],
        temperature=0.0,
        max_tokens=200,
    )
    reply = resp.choices[0].message.content or ""     # Always OpenAI shape!
    cost_usd = completion_cost(completion_response=resp)
    return reply, cost_usd

async def stream_any_provider(model_str: str, prompt: str):
    stream = await acompletion(
        model=model_str,
        messages=[{"role": "user", "content": prompt}],
        stream=True,
    )
    async for chunk in stream:
        delta = chunk.choices[0].delta.content
        if delta:
            yield delta                               # Plugs directly into FastAPI SSE (1.1.04)!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.2 The Async}}$ `Router` $\large\color{#BF360C}{\textsf{— Load-Balancing and Cross-Provider Fallback Chains}}$ (`🟢 Core`)

For real resilience, group backends behind friendly **tier aliases** (`"primary"`, `"backup_openai"`, `"backup_claude"`), then wire a **fallback chain (`Azure → OpenAI → Anthropic`)**:

```python
import os
from litellm import Router

router = Router(
    model_list=[
        {
            "model_name": "primary-chat",             # Alias 1: Enterprise Azure OpenAI
            "litellm_params": {
                "model": "azure/prod-gpt4o",
                "api_base": os.environ["AZURE_API_BASE"],
                "api_key": os.environ["AZURE_API_KEY"],
                "api_version": "2024-10-21",
            },
        },
        {
            "model_name": "fallback-openai",          # Alias 2: Direct OpenAI
            "litellm_params": {"model": "openai/gpt-4o"},
        },
        {
            "model_name": "fallback-claude",          # Alias 3: Anthropic Claude
            "litellm_params": {"model": "anthropic/claude-sonnet-4-20250514"},
        },
    ],
    # Explicit fallback chain: Azure OpenAI -> Direct OpenAI -> Anthropic Claude!
    fallbacks=[{"primary-chat": ["fallback-openai", "fallback-claude"]}],
    num_retries=2,                                    # Retries transient 429/500 before failing over
    routing_strategy="least-busy",                    # Or "simple-shuffle" / "latency-based-routing"
)

async def resilient_chat(prompt: str) -> str:
    resp = await router.acompletion(
        model="primary-chat",                         # Call site NEVER names a specific vendor!
        messages=[{"role": "user", "content": prompt}],
        max_tokens=256,
    )
    return resp.choices[0].message.content or ""
```

* **Same Alias vs. Cross-Alias Fallback:** Putting two deployments under the *same* `model_name` load-balances traffic across them; **`fallbacks=[{"primary-chat": ["fallback-openai", "fallback-claude"]}]`** defines an explicit ordered failover chain!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.3 Cost Tracking and Hard Budget Enforcement}}$ (`🟡 Occasional`)

Track per-call spend with `completion_cost()` and enforce hard per-user dollar caps using LiteLLM's **`BudgetManager`** (SDK) or Proxy virtual-key budgets:

```python
from litellm import BudgetManager, acompletion

budget = BudgetManager(project_name="ai-gateway")
budget.create_budget(total_budget=5.00, user="user-alice", duration="daily")

async def budgeted_ask(user: str, prompt: str) -> str:
    if budget.get_current_cost(user=user) >= budget.get_total_budget(user=user):
        raise RuntimeError(f"Daily budget cap reached for {user}!")

    resp = await acompletion(model="openai/gpt-4o-mini", messages=[{"role": "user", "content": prompt}])
    budget.update_cost(completion_obj=resp, user=user)
    return resp.choices[0].message.content or ""
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.4 LiteLLM Proxy Server (Enterprise AI Gateway)}}$ (`🟡 Occasional`)

Instead of embedding provider keys inside 10 separate microservices, run **LiteLLM Proxy** as one central gateway server—every team calls it with the plain `AsyncOpenAI` SDK using a **virtual key**:

```powershell
# Start standalone gateway on port 4000 (use a config.yaml + Postgres DATABASE_URL in prod!)
litellm --model openai/gpt-4o-mini --port 4000
```

```python
from openai import AsyncOpenAI

# Any app calls your central LiteLLM Proxy using the standard OpenAI SDK!
proxy_client = AsyncOpenAI(base_url="http://localhost:4000", api_key="sk-virtual-team-key")
resp = await proxy_client.chat.completions.create(
    model="openai/gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello via LiteLLM Proxy!"}],
)
```

> [!WARNING]
> ### $\color{#D84315}\textsf{PROXY BUDGET TRAP:}$ `max_budget` $\color{#D84315}\textsf{REQUIRES A POSTGRES DATABASE}$
> If you deploy LiteLLM Proxy without setting `DATABASE_URL` (PostgreSQL), virtual keys and persistent **`max_budget`** spend caps are disabled! Always wire Postgres to the Proxy when enforcing org-wide budgets.

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Mini-Reference: Native SDK vs. LiteLLM SDK vs. LiteLLM Proxy}}$
* **Native SDK (`01`–`03`)**: Best when locked to 1 provider and needing brand-new vendor-only features (Responses API server state, Claude Adaptive Thinking).
* **LiteLLM Python SDK (`acompletion` / `Router`)**: Best when **one app/gateway** needs multi-provider portability, automatic failover, and unified cost tracking without running an extra server.
* **LiteLLM Proxy Server**: Best when **many apps/teams** need one central gateway with virtual API keys, org-wide spend dashboards, and central budget caps (adds one more service to host and keep HA).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Provider Translation and Capability Matching}}$
> LiteLLM maps your `provider/model` string to an internal adapter that translates OpenAI-format inputs into the target vendor's native API (e.g., turning `system` messages into Anthropic's top-level `system=` param!), then normalizes the reply, `usage`, and exceptions back into standard OpenAI objects. **Watch out:** failing over from a model supporting vision or strict `json_schema` to a cheaper fallback model that lacks that feature will fail with `400` unless all models in a fallback chain share the required capabilities!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Zero Vendor Lock-In:** Your FastAPI routes call `"primary-chat"`—you can shift traffic from Azure to OpenAI or Claude in one config line without touching application code!
* $\color{#00897B}\bullet$ **Module 1.2 Capstone (`08 Milestone`):** You will combine `Router`, task-type routing (`cheap` vs. `reasoning`), cross-provider fallbacks, and `completion_cost()` into a complete runnable multi-provider router!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Adding free local open-weight models (`ollama/llama3.2`) as your offline fallback tier** → next lesson (`05 Ollama Local Models`)
> * $\color{#0288D1}\bullet$ **Combining LiteLLM Router with `pybreaker` circuit breakers & Redis semantic caching** → `Phase 4` (`Module 4.4`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **SDK Layer** | `🟢 Core (Daily)` | **LiteLLM** vs. Native Provider SDK | **LiteLLM** for multi-provider portability & failover · **Native SDK** for single-vendor newest/unique features. |
| **Deployment** | `🟢 Core (Daily)` | **LiteLLM Python SDK** vs. **Proxy Server** | **Python SDK** inside 1 FastAPI service · **Proxy Server** for org-wide virtual keys, budgets & many apps. |
| **Routing Policy** | `🟡 Occasional` | `simple-shuffle` vs. **`least-busy` / `latency-based-routing`** | **`least-busy` / latency-based** under heavy production traffic · `simple-shuffle` for basic setups. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Failover crashes with `400` during an outage!** *(Silent Capability Trap!)* | Fallback model lacked vision or `json_schema` required by the primary request. | Keep fallback chains **capability-matched** (or test every fallback path!). |
| `BadRequestError: LLM Provider NOT provided` | Omitted the `provider/` prefix (`"claude-sonnet-4-..."`). | Always use **`provider/model`** (`"anthropic/claude-sonnet-4-20250514"`). |
| **Proxy `max_budget` never blocks overspend!** *(Silent Trap!)* | Ran LiteLLM Proxy without a PostgreSQL `DATABASE_URL`. | Attach PostgreSQL so virtual keys and spend ledgers persist! |
| **`completion_cost()` drifts slightly from monthly invoice** | Bundled pricing JSON in an older `litellm` release became stale. | Keep `litellm` upgraded and reconcile dashboards against cloud bills. |
| Blocking FastAPI event loop | Called sync `completion()` / `router.completion()` inside `async def`. | Always use **`await acompletion()`** / **`await router.acompletion()`**! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from litellm import Router, acompletion, completion_cost

# 1. Unified async call (100+ providers, always OpenAI response shape!)
resp = await acompletion(model="anthropic/claude-sonnet-4-20250514", messages=[...], max_tokens=200)
cost = completion_cost(completion_response=resp)

# 2. Resilient Router (Azure -> OpenAI -> Anthropic)
router = Router(model_list=[...], fallbacks=[{"primary-chat": ["fallback-openai", "fallback-claude"]}], num_retries=2)
resp = await router.acompletion(model="primary-chat", messages=[...])

# 3. Proxy Server:  litellm --model openai/gpt-4o-mini --port 4000
#    Call with:     AsyncOpenAI(base_url="http://localhost:4000", api_key="sk-virtual-key")
```

* $\color{#2E7D32}\bullet$ **Always `provider/model`** · **Always `await acompletion()` in FastAPI** · **Match capabilities across fallback tiers**.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you avoid LLM vendor lock-in and survive an Azure or OpenAI outage automatically?"* → Use **LiteLLM** (`await router.acompletion(...)`) behind friendly tier aliases with an ordered **fallback chain** (`Azure OpenAI → Direct OpenAI → Anthropic`, keeping capabilities matched across tiers!), unified **`completion_cost()`** / **`BudgetManager`** spend caps, or deploy **LiteLLM Proxy** backed by Postgres when multiple teams need virtual keys and org-wide governance.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Format & Prefix Check:** You call `await acompletion(model="claude-sonnet-4-20250514", messages=[...])` and get `LLM Provider NOT provided`. **What is missing—and once fixed, what exact attribute holds the reply text?**
2. **Silent Outage Trap:** Your primary `gpt-4o` endpoint processes **vision image inputs** and falls back via LiteLLM to a cheap **text-only** model during an outage. What happens on the very first image request during failover, and how should you design the fallback chain?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Prefix Fix and Normalized Response Shape}}$
* $\color{#D32F2F}\bullet$ Missing the provider prefix: use **`"anthropic/claude-sonnet-4-20250514"`** (`provider/model`).
* $\color{#2E7D32}\bullet$ Even though Anthropic natively returns `msg.content[0].text` blocks, LiteLLM normalizes **every** provider back into the OpenAI shape: **`resp.choices[0].message.content`**!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Preventing Capability-Mismatch Failover Crashes}}$
* $\color{#D32F2F}\bullet$ The text-only fallback immediately rejects the image payload with **`400 BadRequestError`**, breaking failover right when you need it most!
* $\color{#2E7D32}\bullet$ **Fix:** Create separate capability-matched tier aliases (e.g., `"vision-tier"` falling back strictly between vision-capable models like `azure/gpt-4o → openai/gpt-4o → anthropic/claude-sonnet-4`).

---

🎉 **Lesson Complete!** You can now route seamlessly across cloud providers. What if your data is too private for *any* cloud—or you want a **free, offline local model** as your dev sandbox and final fallback rung? Continue to [05 Ollama Local Models →](05%20Ollama%20Local%20Models.md)

</details>