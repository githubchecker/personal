# $\Huge\color{#0D47A1}{\textsf{08 — Milestone: Multi-Provider LLM Router}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Module%201.2%20Capstone-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 8 of 8 (Capstone)** · [← Prev: 07 Optional — vLLM](07%20Optional%20-%20vLLM.md) · [Phase 1 Index](../README.md) · [Next: Module 1.3 — 01 Structured Outputs →](../Module%201.3%20-%20Programmatic%20Prompting/01%20Structured%20Outputs%20with%20Pydantic%20and%20Instructor.md)

---

![Goal](https://img.shields.io/badge/CAPSTONE-GOAL%20and%20ARCHITECTURE-0D47A1?style=for-the-badge&logo=target&logoColor=white)

## 🎯 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Goal and Capstone Architecture}}$

Combine every SDK and routing pattern from `Module 1.2` into one **async Multi-Provider LLM Router**:
1. **Routes by `task_type`:** Sends simple tasks (`classification`, `extraction`) to a fast, cheap/local tier and hard tasks (`reasoning`, `summarization`) to a frontier tier.
2. **Fails over automatically:** If the primary backend hits `429`/`500`, rolls cleanly down the fallback chain (`Azure/OpenAI → Anthropic → Ollama`) with **zero code change at the call site**.
3. **Logs dollar cost per call and totals per task type** (plus an optional daily budget cap!).

We build this in **two smooth stages**: **Stage A** runs 100% locally with zero API keys to verify routing, failover, and cost math; **Stage B** plugs in real async **`litellm.Router`** (`await router.acompletion()`).

```mermaid
flowchart TD
    IN["📨 route(task_type, prompt)"] --> MAP{"🧭 Task-to-Tier Map"}
    MAP -->|"classification / extraction"| C1["🟢 cheap-local<br/>ollama/llama3.2 ($0.00)"]
    C1 -->|"Offline / Down"| C2["🔷 cheap-cloud<br/>openai/gpt-4o-mini"]
    MAP -->|"reasoning / summarization"| R1["🟣 reasoning-primary<br/>openai/gpt-4o (or azure/prod-gpt4o)"]
    R1 -->|"429 / 500"| R2["🟠 reasoning-backup<br/>anthropic/claude-sonnet-4"]
    R2 -->|"Outage"| C2
    C1 & C2 & R1 & R2 -->|"OK"| LOG["💰 completion_cost() Ledger<br/>Totals by task_type + Budget Guard"]

    style IN fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style MAP fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style C1 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style C2 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style R1 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style R2 fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style LOG fill:#C8E6C9,stroke:#1B5E20,stroke-width:2px,color:#1B5E20
```

---

![Synthesis](https://img.shields.io/badge/SYNTHESIS-MODULE%201.2%20SKILLS%20MAP-00897B?style=for-the-badge&logo=gitbook&logoColor=white)

## 🧩 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Concept Synthesis: Module 1.2 Wired Together}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: Every Piece Has One Job}}$
> * $\color{#00C853}\blacktriangleright$ **Core Backbone (`Stage A` & `Stage B`):** Task-to-alias routing, explicit cross-provider fallback chains, async `await router.acompletion()`, and `completion_cost()` tracking.
> * $\color{#FFB300}\blacktriangleright$ **Production Polish:** Hard daily dollar cap (`max_daily_usd`), zero vendor names at the call site, and automated failover tests.

| $\color{#4A148C}\textsf{\textbf{Lesson}}$ | $\color{#0D47A1}\textsf{\textbf{Component in Router}}$ | $\color{#BF360C}\textsf{\textbf{Failure Prevented}}$ |
| :---: | :--- | :--- |
| **01 & 02** | OpenAI & Anthropic Claude backends | Single-vendor lock-in & outages |
| **03** | Optional Azure OpenAI primary alias | Enterprise compliance / data residency |
| **04** | `litellm.Router` + `acompletion` + `completion_cost` | Unbounded bills & non-blocking FastAPI integration |
| **05** | `ollama/llama3.2` free local cheap tier | Unnecessary cloud spend on simple tasks |

```diff
- ❌ HARDCODED SINGLE-PROVIDER CALL SITE:
- resp = openai_client.chat.completions.create(model="gpt-4o", messages=[...])
- # Pays frontier prices even for trivial classification, crashes completely on 1 provider 429!

+ ✅ TASK-ROUTED MULTI-PROVIDER ROUTER:
+ reply, cost = await service.route("classification", prompt)
+ # Routes easy tasks to cheap/local tier, fails over automatically, and logs exact $ per task!
```

---

![Setup](https://img.shields.io/badge/SETUP-ENVIRONMENT-E65100?style=for-the-badge&logo=terminal&logoColor=white)

## 🛠️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Environment Setup}}$

Inside your activated `.venv`:
```powershell
pip install litellm python-dotenv pytest
```

---

![Stage A](https://img.shields.io/badge/STAGE%20A-ZERO%20KEY%20SIMULATOR-2E7D32?style=for-the-badge&logo=play&logoColor=white)

## 🟢 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Stage A — Zero-Key Failover Simulator (Start Here)}}$

Save as **`stage_a_router.py`** and run `python stage_a_router.py`. Watch it route by task type, survive a simulated primary outage, and summarize total spend per task—with `$0.00` in live API keys:

```python
# stage_a_router.py — Verifies routing, failover, and cost ledger with ZERO API keys!
import asyncio

TASK_TO_TIER = {
    "classification": "cheap-local",
    "extraction":     "cheap-local",
    "reasoning":      "reasoning-primary",
    "summarization":  "reasoning-primary",
}

FALLBACK_CHAINS = {
    "cheap-local":       ["cheap-cloud"],
    "reasoning-primary": ["reasoning-backup", "cheap-cloud"],
}

MOCK_COST_USD = {
    "cheap-local":       0.00000,   # Ollama local = $0.00!
    "cheap-cloud":       0.00015,   # gpt-4o-mini
    "reasoning-primary": 0.00250,   # gpt-4o / azure
    "reasoning-backup":  0.00300,   # claude-sonnet-4
}

async def fake_provider_call(alias: str, prompt: str, fail_aliases: set[str]) -> tuple[str, float]:
    await asyncio.sleep(0.05)
    if alias in fail_aliases:
        raise RuntimeError(f"Simulated 429/500 outage on {alias}!")
    return f"[{alias}] Answer to: {prompt[:40]}", MOCK_COST_USD[alias]

async def route_mock(task_type: str, prompt: str, fail_aliases: set[str], ledger: dict[str, float]) -> str:
    primary = TASK_TO_TIER.get(task_type, "cheap-local")
    candidates = [primary] + FALLBACK_CHAINS.get(primary, [])

    for alias in candidates:
        try:
            reply, cost = await fake_provider_call(alias, prompt, fail_aliases)
            ledger[task_type] = ledger.get(task_type, 0.0) + cost
            print(f"OK   | task={task_type:14} | used={alias:17} | cost=${cost:.5f}")
            return reply
        except RuntimeError as err:
            print(f"WARN | {err} -> failing over...")
    raise RuntimeError(f"All providers failed for {task_type}!")

async def main():
    ledger: dict[str, float] = {}
    # Simulate an outage on BOTH 'reasoning-primary' AND 'cheap-local' simultaneously!
    outage = {"reasoning-primary", "cheap-local"}
    await route_mock("classification", "Is 'I want a refund' billing or tech?", outage, ledger)
    await route_mock("reasoning", "Plan a 3-step zero-downtime DB migration.", outage, ledger)
    print("\nTotal spend by task_type:", {k: f"${v:.5f}" for k, v in ledger.items()})

if __name__ == "__main__":
    asyncio.run(main())
```

---

![Stage B](https://img.shields.io/badge/STAGE%20B-ASYNC%20LITELLM%20ROUTER-0D47A1?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage B — Production Async LiteLLM Router}}$

Now upgrade Stage A into **`llm_router.py`** using real **`litellm.Router`** with **`await router.acompletion()`**, distinct fallback aliases (so cross-provider & cross-tier failover trigger cleanly), **`completion_cost()`**, and a hard daily budget cap:

```python
# llm_router.py — Async FastAPI-ready Multi-Provider LLM Router
import asyncio
from dotenv import load_dotenv
from litellm import Router, completion_cost

load_dotenv()   # Reads OPENAI_API_KEY, ANTHROPIC_API_KEY (and AZURE_* if enabled)

TASK_TO_ALIAS = {
    "classification": "cheap-local",
    "extraction":     "cheap-local",
    "reasoning":      "reasoning-primary",
    "summarization":  "reasoning-primary",
}

def build_router() -> Router:
    return Router(
        model_list=[
            {"model_name": "cheap-local",       "litellm_params": {"model": "ollama/llama3.2"}},
            {"model_name": "cheap-cloud",       "litellm_params": {"model": "openai/gpt-4o-mini"}},
            {"model_name": "reasoning-primary", "litellm_params": {"model": "openai/gpt-4o"}},
            {"model_name": "reasoning-backup",  "litellm_params": {"model": "anthropic/claude-sonnet-4-20250514"}},
        ],
        # Explicit ordered fallback chains across distinct aliases!
        fallbacks=[
            {"cheap-local":       ["cheap-cloud"]},
            {"reasoning-primary": ["reasoning-backup", "cheap-cloud"]},
        ],
        num_retries=2,
        routing_strategy="least-busy",
    )

class MultiProviderRouter:
    def __init__(self, max_daily_usd: float = 10.0):
        self.router = build_router()
        self.max_daily_usd = max_daily_usd
        self.cost_by_task: dict[str, float] = {}

    @property
    def total_spend_usd(self) -> float:
        return sum(self.cost_by_task.values())

    async def route(self, task_type: str, prompt: str, max_tokens: int = 256) -> tuple[str, float]:
        if self.total_spend_usd >= self.max_daily_usd:
            raise RuntimeError(f"Daily budget cap (${self.max_daily_usd:.2f}) exceeded!")

        alias = TASK_TO_ALIAS.get(task_type, "cheap-cloud")
        resp = await self.router.acompletion(
            model=alias,
            messages=[{"role": "user", "content": prompt}],
            temperature=0.0 if task_type in {"classification", "extraction"} else 0.3,
            max_tokens=max_tokens,
        )
        cost = completion_cost(completion_response=resp)
        self.cost_by_task[task_type] = self.cost_by_task.get(task_type, 0.0) + cost
        reply = resp.choices[0].message.content or ""
        print(f"[{task_type} -> {alias}] model={resp.model} | cost=${cost:.6f}")
        return reply, cost

if __name__ == "__main__":
    async def demo():
        svc = MultiProviderRouter(max_daily_usd=5.0)
        reply, _ = await svc.route("classification", "Is 'I want a refund' billing or technical?")
        print("Reply:", reply)
        print("Spend ledger:", svc.cost_by_task)

    asyncio.run(demo())
```

---

![Run](https://img.shields.io/badge/RUN-EXECUTION%20and%20VERIFICATION-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)

## ▶️ $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Verification Criteria}}$

* [ ] Stage A runs cleanly with **zero API keys**, proving `reasoning-primary` fails over to `reasoning-backup`, `cheap-local` fails over to `cheap-cloud`, and totals print per task type.
* [ ] Stage B routes `classification` vs. `reasoning` to different tiers via **`await router.acompletion()`**.
* [ ] Setting a bad key on the primary provider triggers automatic failover to the backup without crashing.
* [ ] Every call logs dollar cost via `completion_cost()` and enforces `max_daily_usd`.
* [ ] **Stretch:** Drop `MultiProviderRouter` directly into `Module 1.1` Lesson `11 Milestone`'s `lifespan` (`app.state.llm`)!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Architectural Reflection}}$

Why do we route **by `task_type` to tier aliases** (`"cheap-local"`, `"reasoning-primary"`) with explicit fallback chains—instead of hardcoding `model="gpt-4o"` at every call site?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

* $\color{#2E7D32}\bullet$ **Provider-agnostic call sites:** Application code only declares *what kind of work* it needs (`"classification"` vs. `"reasoning"`). You can upgrade models, swap Azure/OpenAI/Claude, or adjust cost tiers in **one central `Router` config** without touching 20 endpoints.
* $\color{#0288D1}\bullet$ **Cost + Resilience together:** Easy tasks run on free local Ollama or cheap mini models (cutting bills 60–80%), while explicit `fallbacks` (`reasoning-primary → reasoning-backup → cheap-cloud`) keep your gateway alive automatically during any single provider's `429`/outage!

</details>

---

> [!TIP]
> ### 🎉 $\color{#0D47A1}{\textsf{Module 1.2 Complete — Entering Module 1.3 (Programmatic Prompting)!}}$
> You now own the full FastAPI service layer (`1.1`) and async multi-provider LLM routing (`1.2`). Next, let's stop parsing fragile free-text strings and **force validated Pydantic objects straight out of any LLM**: continue to **[Module 1.3 — 01 Structured Outputs With Pydantic and Instructor →](../Module%201.3%20-%20Programmatic%20Prompting/01%20Structured%20Outputs%20with%20Pydantic%20and%20Instructor.md)**!