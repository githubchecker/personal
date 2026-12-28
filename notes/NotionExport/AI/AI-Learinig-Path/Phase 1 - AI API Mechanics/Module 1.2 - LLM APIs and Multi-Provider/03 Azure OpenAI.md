# $\Huge\color{#0D47A1}{\textsf{03 — Azure OpenAI Service}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(85%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 3 of 8** · [← Prev: 02 Anthropic Claude SDK](02%20Anthropic%20Claude%20SDK.md) · [Phase 1 Index](../README.md) · [Next: 04 LiteLLM Multi-Provider Router →](04%20LiteLLM%20Multi-Provider%20Router.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `01` and `02`, you called `api.openai.com` and `api.anthropic.com` directly over the public internet using static API keys. In regulated enterprises (banking, healthcare, government), security teams routinely reject direct public endpoints: data must stay inside a **specific region/tenant (data residency)**, traffic must stay on a **private VNet**, and **static API keys in config are forbidden**! **Azure OpenAI** solves all three—giving you the exact same OpenAI models inside your company's Azure governance boundary.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01 OpenAI SDK` (same `openai` package & `chat.completions` shape) and `Module 1.1` (`Async` FastAPI + `lifespan` + error handling).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `04 LiteLLM Multi-Provider Router` (`Azure OpenAI → OpenAI → Anthropic` failover chain), `Phase 2` enterprise RAG, and `Phase 5` (Azure AI-102 deep-dive).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Azure OpenAI appears in ~85% of enterprise AI job postings.** Almost every call line stays identical to `01`—only the **client class**, **deployment name**, and **keyless Entra ID auth** change.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Azure\space OpenAI}$ | OpenAI's models hosted inside your organization's private Azure tenant with data residency and enterprise governance. |
| **`AsyncAzureOpenAI`** | The async client from the standard `openai` package built for `await` inside FastAPI. |
| $\color{#0288D1}\mathbf{Deployment\space Name}$ | *Your* custom alias for a model deployed in Azure (e.g. `prod-gpt4o`)—passed to `model=`, NOT the base model ID! |
| **`azure_endpoint` & `api_version`** | Your private resource URL (`https://<name>.openai.azure.com`) and the required dated API schema version (`"2024-10-21"`). |
| $\color{#00695C}\mathbf{Azure\space AI\space Foundry}$ | Azure's central portal for deploying GPT-4o, GPT-4.1, embedding models, and open-weight models as managed endpoints. |
| $\color{#2E7D32}\mathbf{Entra\space ID\space (Managed\space Identity)}$ | Keyless identity auth (`DefaultAzureCredential`)—Azure auto-issues short-lived tokens so zero API keys live in code! |
| $\color{#E65100}\mathbf{Content\space Filter}$ | Azure's built-in moderation layer blocking hate/violence/sexual/self-harm on prompts *and* responses. |
| $\color{#4A148C}\mathbf{Private\space Endpoint\space /\space VNet}$ | A private network door keeping Azure OpenAI traffic completely off the public internet (security + zero egress!). |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Reaching the Exact Same Expert Through Corporate Security}}$

In `01`, you dialed the expert's public phone number directly with a personal PIN. **Azure OpenAI** reaches the **exact same expert**, but inside your company's secure building:
* You dial your company's **internal extension** (your **deployment name**), not the public number.
* You **badge in with your corporate ID** (**Entra ID Managed Identity**) instead of typing a static password.
* All calls stay on your company's **private internal phone network** (**VNet + Private Endpoint**).

```mermaid
flowchart LR
    APP["🚀 FastAPI Gateway<br/>(Inside Private VNet)"] -->|"Keyless Token<br/>DefaultAzureCredential"| ENTRA["🪪 Microsoft Entra ID<br/>Issues Short-Lived Bearer Token"]
    APP -->|"Private Endpoint (Off Public Internet!)"| FILTER["🛡️ Azure Content Filter<br/>Screens Input & Output"]
    FILTER --> DEP["📦 Azure AI Foundry Deployments<br/>prod-gpt4o · prod-gpt41 · prod-embed-3"]

    style APP fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style ENTRA fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style FILTER fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style DEP fill:#EDE7F6,stroke:#512DA8,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Azure OpenAI uses the **exact same `openai` Python SDK** from `01`. Your prompt and streaming code stays almost untouched—only the **client class (`AsyncAzureOpenAI`)**, **deployment name**, and **keyless auth** change!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **`AsyncAzureOpenAI`**, passing your **deployment name** to `model=`, authenticating keylessly with **`DefaultAzureCredential`**, handling **`content_filter`** errors, and knowing **Azure OpenAI vs. Direct OpenAI** trade-offs.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Enterprise Architecture):** Deploying chat + **embedding** models inside **Azure AI Foundry**, and routing traffic over **VNet Private Endpoints**.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Deferred to Phase 5):** Portal RBAC setup, custom blocklists, and AI-102 compliance dashboards (`Phase 5.1` & `5.2`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.1}}$ `AsyncAzureOpenAI` $\large\color{#BF360C}{\textsf{— Chat, Streaming and Embeddings}}$ (`🟢 Core`)

Same `pip install openai` package—just swap `AsyncOpenAI` for **`AsyncAzureOpenAI`** and pass your **deployment name**:

```python
import os
from openai import AsyncAzureOpenAI

# Local dev with key (Section 3.2 upgrades this to keyless Managed Identity for production!)
client = AsyncAzureOpenAI(
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],   # https://<resource>.openai.azure.com
    api_key=os.environ["AZURE_OPENAI_API_KEY"],
    api_version="2024-10-21",                             # Keep current for json_schema / new features!
)

async def ask_azure(prompt: str) -> str:
    resp = await client.chat.completions.create(
        model="prod-gpt4o-mini",                          # YOUR Azure deployment name (NOT "gpt-4o-mini"!)
        messages=[{"role": "user", "content": prompt}],
        temperature=0.0,
        max_tokens=200,
    )
    return resp.choices[0].message.content or ""

async def stream_azure(prompt: str):
    stream = await client.chat.completions.create(
        model="prod-gpt4o-mini",
        messages=[{"role": "user", "content": prompt}],
        stream=True,
        stream_options={"include_usage": True},           # Same streaming usage flag from Lesson 01!
    )
    async for chunk in stream:
        if chunk.choices and chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content

# Embedding deployment in Azure AI Foundry (used in Phase 2 RAG):
# emb = await client.embeddings.create(model="prod-embed-3-large", input=["hello world"])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.2 Keyless Production Auth: Entra ID Managed Identity}}$ (`🟢 Core`)

In enterprise production, static API keys are a leak and rotation liability. Install `azure-identity` (`pip install azure-identity`) and pass a **token provider**—zero API keys in code or `.env`!

```python
import os
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from openai import AsyncAzureOpenAI

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(),                             # Tries Managed Identity -> env -> local `az login`
    "https://cognitiveservices.azure.com/.default",
)

client = AsyncAzureOpenAI(
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
    azure_ad_token_provider=token_provider,               # Keyless! Short-lived tokens auto-refresh!
    api_version="2024-10-21",
)
```

```diff
- ❌ PRODUCTION SECURITY ANTI-PATTERN (Static Key):
- client = AsyncAzureOpenAI(azure_endpoint=URL, api_key="a9f82...", api_version="2024-10-21")

+ ✅ KEYLESS ENTERPRISE AUTH (Zero Secrets to Rotate or Leak):
+ client = AsyncAzureOpenAI(
+     azure_endpoint=URL,
+     azure_ad_token_provider=token_provider,
+     api_version="2024-10-21",
+ )
```

* **Entra ID Managed Identity vs. API Key:**
  * **Entra ID Managed Identity (`🟢 Core — Prod`):** Keyless, audited per identity, same code works locally (`az login`) and in cloud. *Gotcha:* Your cloud Managed Identity **must** be assigned the **`Cognitive Services OpenAI User`** RBAC role—otherwise it works locally and `401`/`403`s in prod!
  * **API Key (`🟡 Occasional — Dev`):** Fast for throwaway local tests; avoid in production.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.3 Content Filters, Azure AI Foundry and Private Endpoints}}$ (`🟢 Core`)

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) Handling Azure Content Filters (Input Block vs. Silent Output Truncation)}}$
Azure runs moderation policies (hate, violence, sexual, self-harm, jailbreak) on **both** prompts and replies:
1. **Blocked Input:** Raises `openai.BadRequestError` (`400`) containing `"content_filter"`.
2. **Filtered Output (Silent Trap!):** Does **NOT** raise an exception! Returns `200 OK` with **`finish_reason == "content_filter"`** and a truncated or `None` `message.content`!

```python
import openai

async def safe_azure_chat(prompt: str) -> str:
    try:
        resp = await client.chat.completions.create(
            model="prod-gpt4o-mini",
            messages=[{"role": "user", "content": prompt}],
        )
    except openai.BadRequestError as err:
        if "content_filter" in str(err):
            return "Sorry, I cannot assist with that request."
        raise

    choice = resp.choices[0]
    if choice.finish_reason == "content_filter":          # Catch silent output filtering!
        return "The response was filtered by safety policy."
    return choice.message.content or ""
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) Azure AI Foundry and VNet Private Endpoints}}$
* **Azure AI Foundry:** Your single portal to deploy **`GPT-4o`**, **`GPT-4.1`**, **`text-embedding-3-large`**, and open-weight models (`Llama`, `Mistral`, `Phi`) under named endpoints with custom rate limits (TPM/RPM).
* **Private Endpoints (VNet):** Assigns your Azure OpenAI resource a private internal IP inside your Virtual Network so prompts and documents **never touch the public internet**—eliminating public egress charges and satisfying strict compliance audits.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: URL Routing and Token Refresh}}$
> `AsyncAzureOpenAI` rewrites every call to `{azure_endpoint}/openai/deployments/{deployment}/chat/completions?api-version={api_version}`—that is why passing the base model name (`"gpt-4o"`) instead of your deployment name (`"prod-gpt4o"`) immediately returns `404`. With Entra ID, `get_bearer_token_provider` silently caches and refreshes short-lived OAuth tokens in the background.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Enterprise Primary + Failover (`04 LiteLLM`):** A very common enterprise architecture routes primary traffic to **Azure OpenAI** (compliance + enterprise billing) and fails over to **Direct OpenAI** or **Anthropic** during regional quota spikes!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Unifying Azure OpenAI + OpenAI + Anthropic behind one failover router (`LiteLLM`)** → next lesson (`04 LiteLLM Multi-Provider Router`)
> * $\color{#0288D1}\bullet$ **Full Azure AI Foundry Prompt Flow, RBAC, Content Safety API & AI-102 exam mastery** → `Phase 5` (`Modules 5.1` & `5.2`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use (Azure OpenAI vs. Direct OpenAI)}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Provider** | `🟢 Core (Daily)` | **Azure OpenAI** vs. **Direct OpenAI** | **Azure OpenAI** for data residency, VNet Private Endpoints, keyless Entra ID, enterprise billing · **Direct OpenAI** for day-one newest models & simplest startup setup. |
| **Auth** | `🟢 Core (Daily)` | **Entra ID Managed Identity** vs. API Key | **Entra ID (`DefaultAzureCredential`)** in production (zero secrets!) · API key only for quick local dev. |
| **Client** | `🟢 Core (Daily)` | **`AsyncAzureOpenAI`** vs. `AzureOpenAI` | **`AsyncAzureOpenAI`** inside FastAPI · sync `AzureOpenAI` only for tiny scripts. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **`404 DeploymentNotFound`** | Passed base model name `"gpt-4o"` instead of your Azure deployment name! | Pass your exact Foundry deployment name (e.g., `model="prod-gpt4o"`). |
| **Reply is silently `None` or chopped short!** *(Silent Trap!)* | Output triggered Azure's moderation filter (`finish_reason == "content_filter"`). | Check **`choice.finish_reason == "content_filter"`** explicitly! |
| **Works locally via `az login`, returns `401`/`403` in cloud!** *(Silent Trap!)* | Production Managed Identity is missing the Azure RBAC role. | Assign **`Cognitive Services OpenAI User`** role to the app's Managed Identity. |
| **New feature (`json_schema` / `o3`) rejected with `400`** | Pinned an outdated `api_version` string. | Upgrade `api_version` to a current dated release matching the feature. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from openai import AsyncAzureOpenAI

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://cognitiveservices.azure.com/.default"
)
client = AsyncAzureOpenAI(
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
    azure_ad_token_provider=token_provider,               # Keyless prod auth!
    api_version="2024-10-21",                             # Required dated version
)
resp = await client.chat.completions.create(model="<DEPLOYMENT_NAME>", messages=[...])
```

* $\color{#2E7D32}\bullet$ **4 Azure Essentials:** `AsyncAzureOpenAI` · `model=<DEPLOYMENT_NAME>` · `DefaultAzureCredential` · handle `content_filter` on both errors and `finish_reason`.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"What changes in code between direct OpenAI and Azure OpenAI, and why do enterprises prefer Azure OpenAI?"* → Same `openai` SDK, but use **`AsyncAzureOpenAI`** with `azure_endpoint`, a dated `api_version`, your **deployment name** (not raw model ID), and keyless **Entra ID Managed Identity (`DefaultAzureCredential`)**. Enterprises choose it for **data residency, VNet Private Endpoints, RBAC auditability, configurable content filters, and consolidated cloud billing**.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **404 Debug Check:** Your team deploys `gpt-4o` in Azure AI Foundry under the name `finance-chat-prod`, then runs `client.chat.completions.create(model="gpt-4o", ...)` and hits `404 DeploymentNotFound`. **What is wrong and what single value fixes it?**
2. **Silent Filter & Auth Check:** Why can an Azure OpenAI app using `DefaultAzureCredential` work smoothly on your laptop yet fail with `403` after deploying to the cloud—and what happens when a response triggers Azure's *output* content filter?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Fixing 404 DeploymentNotFound}}$
* $\color{#D32F2F}\bullet$ Azure OpenAI routes by your custom **deployment name**, not the underlying base model ID.
* $\color{#2E7D32}\bullet$ **Fix:** Pass **`model="finance-chat-prod"`** (and load that deployment name from an env variable!).

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Cloud RBAC Role and Output Content Filtering}}$
* $\color{#0288D1}\bullet$ **Cloud `403`:** Locally, `DefaultAzureCredential` uses your personal `az login` identity; in the cloud, it uses the app's **Managed Identity**, which must explicitly be granted the **`Cognitive Services OpenAI User`** RBAC role!
* $\color{#2E7D32}\bullet$ **Output content filter:** Unlike blocked *inputs* (which raise `BadRequestError`), filtered *outputs* return `200 OK` with **`finish_reason == "content_filter"`** and truncated/`None` text—always check `finish_reason` before reading `.content`!

---

🎉 **Lesson Complete!** You now know all three major cloud SDKs: **OpenAI (`01`)**, **Anthropic (`02`)**, and **Azure OpenAI (`03`)**—and you've felt the pain of their three different client shapes! Next, let's collapse **100+ providers into ONE unified interface with automatic failover and cost tracking**: continue to [04 LiteLLM Multi-Provider Router →](04%20LiteLLM%20Multi-Provider%20Router.md)

</details>