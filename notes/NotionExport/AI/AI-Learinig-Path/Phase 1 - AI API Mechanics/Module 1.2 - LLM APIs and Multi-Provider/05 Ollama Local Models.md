# $\Huge\color{#0D47A1}{\textsf{05 — Ollama: Local Open-Weight Models}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(55%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 5 of 8** · [← Prev: 04 LiteLLM Multi-Provider Router](04%20LiteLLM%20Multi-Provider%20Router.md) · [Phase 1 Index](../README.md) · [Next: 06 Tool and Function Calling →](06%20Tool%20and%20Function%20Calling.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Every model in `01`–`04` ran on a **remote cloud server**: every prompt left your machine, required an internet connection, and billed you per token. What if you want to **prototype for `$0.00` offline**, handle **strictly private/air-gapped data** (healthcare, legal, finance), or add a **free local last-resort fallback** to your LiteLLM router (`04`)? **Ollama** runs open-weight models (`Llama 3.x`, `Mistral`, `Phi-4`, `Qwen2.5`) directly on your laptop or server—and exposes an **OpenAI-compatible API** so your existing Python code works unchanged!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.0.6` (4-bit quantisation & GGUF), `0.2.4` (`VRAM × 1.25` sizing), `01 OpenAI SDK`, and `04 LiteLLM Router`.
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `07 Optional — vLLM` (scaling local models from 1 user to 1,000 concurrent users), `08 Milestone` (free local `"cheap"` tier in your router), and `Phase 4.4` (exporting custom LoRA fine-tunes to GGUF for local Ollama serving!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **Ollama appears in ~55% of AI engineering JDs**—letting you develop fast and free locally, then flip a single config string (`"ollama/llama3.2"` → `"openai/gpt-4o"`) when deploying to production.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Ollama}$ | A lightweight local model runner that downloads and serves open-weight LLMs on `localhost:11434`. |
| **`ollama pull` / `run`** | CLI commands to download a model once (`pull`) or chat interactively in your terminal (`run`). |
| $\color{#00695C}\mathbf{GGUF\space and\space Q4\space K\space M}$ | The standard local-inference file format (**GGUF**) and its default 4-bit quantisation (**`Q4_K_M`**) balancing small RAM and strong quality. |
| **`Modelfile`** | A Dockerfile-style recipe baking a base model + custom system prompt + `temperature` / `num_ctx` into your own named model. |
| **`num_ctx`** | Ollama's active context-window size setting (defaults low at `2048`/`4096`—raise it for long RAG prompts!). |
| **`keep_alive`** | How long Ollama keeps a loaded model warm in RAM/VRAM between requests (default `5m`). |
| $\color{#4A148C}\mathbf{OpenAI\text{-}Compatible\space /v1}$ | Ollama's built-in endpoint (`http://localhost:11434/v1`) letting the standard `openai` Python SDK talk to local models unchanged. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Cooking at Home vs. Eating Out}}$

* **Cloud APIs (`01`–`03`) = Eating at a Michelin Restaurant:** Top-tier frontier quality, zero kitchen cleanup—but you pay per dish and the kitchen sees every order.
* **Ollama = Cooking in Your Own Kitchen:** **100% private**, **`$0.00` per meal**, works completely **offline / air-gapped**—the trade-off is that your dishes are limited by the size of your own stove (your laptop's RAM/GPU).

```mermaid
flowchart LR
    APP["🐍 Your Python App<br/>(OpenAI SDK / LiteLLM / httpx)"] -->|"http://localhost:11434/v1"| OL["🦙 Ollama Local Server<br/>(Zero Data Leaves Machine!)"]
    OL --> M1["📦 llama3.2 (3B Q4 ≈ 2.5 GB)"]
    OL --> M2["📦 mistral / qwen2.5 (7B Q4 ≈ 5.5 GB)"]
    OL --> M3["📦 phi4 (14B Q4 ≈ 9 GB)"]

    style APP fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style OL fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style M1 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style M2 fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style M3 fill:#FFF8E1,stroke:#F57F17,color:#E65100
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Because Ollama speaks the **OpenAI `/v1` API** (and plugs straight into **LiteLLM**), you can prototype and test your entire AI application **free and offline**—then switch to a cloud model in production by changing **one single model string**!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Running `ollama pull llama3.2`, calling Ollama via **OpenAI-compatible `/v1`** or **LiteLLM (`ollama/llama3.2`)**, picking **`GGUF Q4_K_M`** for your RAM budget, and raising **`num_ctx`** so long RAG prompts aren't silently truncated!
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Custom Local Models):** Building custom **`Modelfile`** personas, tuning **`keep_alive="15m"`**, forcing JSON via `format="json"`, and calling the raw REST endpoint `localhost:11434/api/chat`.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Scale-Up):** Moving to **`vLLM` (`07 Optional`)** when hundreds of concurrent users need one self-hosted GPU cluster.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.1 Setup and Three Ways to Call Ollama}}$ (`🟢 Core`)

Install Ollama from [ollama.com](https://ollama.com) (it runs a background server on **`localhost:11434`**), then pull an open-weight model (`llama3.2`, `mistral`, `phi4`, or `qwen2.5`):

```powershell
ollama pull llama3.2                     # Download 3B Q4_K_M once (~2 GB)
ollama run llama3.2                      # Quick interactive terminal chat
pip install ollama openai httpx litellm
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Way 1: OpenAI-Compatible Endpoint (Best for Code Reuse!)}}$ — `🟢 Core`
```python
from openai import AsyncOpenAI

# Point the EXACT same OpenAI SDK at localhost:11434/v1 — api_key is ignored locally!
local_client = AsyncOpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

async def ask_local(prompt: str) -> str:
    resp = await local_client.chat.completions.create(
        model="llama3.2",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.0,
    )
    return resp.choices[0].message.content or ""
# Or via LiteLLM (Lesson 04):  await acompletion(model="ollama/llama3.2", messages=[...])
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Way 2: Native Python SDK (Sync, Streaming and Async)}}$ — `🟡 Occasional`
```python
from ollama import AsyncClient, chat

# Streaming sync call + keep model warm 10 min + force valid JSON:
for chunk in chat(
    model="llama3.2",
    messages=[{"role": "user", "content": "Return JSON with key 'lang': 'Python'"}],
    format="json",                               # Forces valid JSON (or pass Pydantic JSON schema!)
    keep_alive="10m",                            # Stays warm in RAM for 10m (avoids cold reload!)
    options={"num_ctx": 8192, "temperature": 0}, # Raises context window safely!
    stream=True,
):
    print(chunk.message.content, end="", flush=True)

# Async native call inside FastAPI:
# resp = await AsyncClient().chat(model="llama3.2", messages=[{"role": "user", "content": "Hi"}])
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Way 3: Raw REST API (Zero SDK Needed)}}$ — `🟡 Occasional`
```python
import httpx

resp = httpx.post(
    "http://localhost:11434/api/chat",
    json={"model": "llama3.2", "messages": [{"role": "user", "content": "Hi"}], "stream": False},
    timeout=30.0,
)
print(resp.json()["message"]["content"])
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.2 Customising Models With a Modelfile}}$ (`🟡 Occasional`)

Bake your system instructions, `temperature`, and expanded `num_ctx` into a reusable local model name:

```dockerfile
# Modelfile
FROM llama3.2
SYSTEM "You are a terse code reviewer. Reply strictly in 3 bullet points."
PARAMETER temperature 0.2
PARAMETER num_ctx 8192
```
```powershell
ollama create my-reviewer -f Modelfile
ollama run my-reviewer
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.3 GGUF Quantisation and Picking the Right Size for Your RAM}}$ (`🟢 Core`)

Remember our VRAM/RAM rule from `0.0.6` and `0.2.4` (`Parameters × Bytes × 1.25`): Ollama downloads **GGUF** files quantized to fit your hardware cleanly:

| $\color{#4A148C}\textsf{\textbf{GGUF Level}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{8B Model RAM}}$ | $\color{#00695C}\textsf{\textbf{Quality}}$ | $\color{#1B5E20}\textsf{\textbf{When to Pick It}}$ |
| :--- | :---: | :---: | :---: | :--- |
| **`Q4_K_M`** *(4-bit)* | `🟢 Core (Default)` | **~5.5–6 GB** | Strong | **Default sweet spot**—fits 8–16 GB laptops with strong quality! |
| **`Q5_K_M` / `Q6_K`** | `🟡 Occasional` | ~7–8 GB | Higher | Spare RAM available and you want sharper reasoning/JSON. |
| **`Q8_0` / `fp16`** | `⚪ Reference` | ~10–16 GB | Near-lossless | Dedicated 24 GB+ GPU where maximum accuracy matters. |

```powershell
# Pick a specific open-weight family & quantisation tag:
ollama pull llama3.1:8b-instruct-q4_K_M   # ~5.5 GB RAM (Llama 3.x)
ollama pull mistral:7b                    # ~4.5 GB RAM (Mistral)
ollama pull phi4                          # ~9 GB RAM   (14B Phi-4 reasoning workhorse)
ollama pull qwen2.5:7b                    # ~4.7 GB RAM (Qwen2.5 strong coding/multilingual)
```

> [!CAUTION]
> ### $\color{#B71C1C}\textsf{SILENT FAILURE MODE: OLLAMA'S DEFAULT}$ `num_ctx` $\color{#B71C1C}\textsf{TRUNCATION TRAP}$
> Even though Llama 3.2 and Qwen2.5 support `128K` context windows, Ollama often defaults **`num_ctx` to `2048` or `4096` tokens** to save laptop RAM! If you send a **6,000-token RAG prompt**, Ollama throws **ZERO error**—it silently drops the oldest tokens from the top of your prompt (often erasing your `system` instructions!). Always raise **`PARAMETER num_ctx 8192`** (or `options={"num_ctx": 8192}`) for RAG!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Zero-Cost Dev + Cloud Prod:** Develop your FastAPI gateway (`1.1.11`) and multi-provider router (`1.2.08`) against `"ollama/llama3.2"` for `$0.00`, then switch to `"openai/gpt-4o"` or `"azure/prod-gpt4o"` via `.env` at deployment!
* $\color{#00897B}\bullet$ **Air-Gapped & Regulated Environments:** Healthcare, defense, and private legal teams run open-weight GGUF models inside air-gapped servers where outbound internet calls are physically blocked.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Tool / Function Calling across cloud and local models** → next lesson (`06 Tool and Function Calling`)
> * $\color{#0288D1}\bullet$ **High-throughput multi-user GPU self-hosting (`vLLM`, PagedAttention, `AWQ`/`GPTQ`)** → `07 Optional — vLLM`
> * $\color{#0288D1}\bullet$ **Exporting your own QLoRA fine-tuned model to GGUF for Ollama** → `Phase 4` (`4.4.04`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Local vs. Cloud** | `🟢 Core (Daily)` | **Ollama** vs. **Cloud APIs** | **Ollama** for air-gapped privacy, `$0` dev/tests, offline fallback · **Cloud APIs** for frontier reasoning or zero GPU ops. |
| **How to Call** | `🟢 Core (Daily)` | **OpenAI `/v1` / LiteLLM** vs. Native `ollama` SDK | **OpenAI `/v1` or LiteLLM** for 1-string cloud portability · **Native SDK** for `keep_alive` / `num_ctx` / `pull` management. |
| **Single User vs. Fleet** | `🟡 Occasional` | **Ollama** vs. **`vLLM` (`07`)** | **Ollama** for laptops & single-user/low-concurrency · **`vLLM`** for high-concurrency multi-user production GPUs! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Model ignores your system prompt on long RAG texts!** *(Silent Trap!)* | Default `num_ctx` (`2048`/`4096`) silently truncated the top of your prompt! | Set **`PARAMETER num_ctx 8192`** in `Modelfile` or `options={"num_ctx": 8192}`. |
| **Local generation crawls at 2 tokens/sec!** *(Silent Trap!)* | Model exceeded GPU VRAM and silently spilled layers onto slow CPU RAM. | Switch to a smaller model or **`Q4_K_M`** quantisation fitting inside VRAM! |
| **First request after 5 min stalls for 8 seconds** | Default `keep_alive="5m"` unloaded the model from RAM. | Pass **`keep_alive="30m"`** (or `-1` to keep permanently resident). |
| `404 Not Found` using OpenAI SDK against Ollama | Forgot **`/v1`** at the end of `base_url`. | Use **`base_url="http://localhost:11434/v1"`**. |
| `ConnectionRefusedError` on `:11434` / `model not found` | Ollama server isn't running, or model wasn't pulled yet. | Start Ollama (`ollama serve`) and run `ollama pull llama3.2`. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```powershell
ollama pull llama3.2                          # Pull 3B Q4_K_M (~2 GB)
ollama create my-bot -f Modelfile             # Custom persona + PARAMETER num_ctx 8192
```
```python
# Portable OpenAI SDK -> local Ollama:
client = AsyncOpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
# LiteLLM -> local Ollama:
# await acompletion(model="ollama/llama3.2", messages=[...])
# Raw REST -> POST http://localhost:11434/api/chat
```

* $\color{#2E7D32}\bullet$ **Default Quantisation:** `Q4_K_M` (~5.5 GB for 8B models) · **Always raise `num_ctx`** for RAG!

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"When do you recommend Ollama local models vs. cloud APIs, and how do you keep code portable between them?"* → Use **Ollama** for `$0` offline development, air-gapped/strict data privacy, or a last-resort fallback tier, sizing **`GGUF Q4_K_M`** to RAM and raising **`num_ctx`** for long prompts. Because Ollama exposes an **OpenAI-compatible `/v1` endpoint** and plugs directly into **LiteLLM (`ollama/<model>`)**, you prototype locally and switch to cloud providers in production by changing a single config string.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Portability Check:** You want to build and test an AI app **free and offline** on your laptop, then deploy it to GPT-4o in production **without rewriting your call code**. How do Ollama + `AsyncOpenAI` (or LiteLLM) let you do that?
2. **Silent RAG Bug Spotter:** You run `llama3.2` locally in Ollama and feed it a 5,000-token RAG prompt. No error is raised, yet the model completely ignores the system instructions at the top of your prompt! **What default Ollama setting silently caused this, and how do you fix it?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Zero-Rewrite Local-to-Cloud Switching}}$
* $\color{#2E7D32}\bullet$ Point **`AsyncOpenAI(base_url="http://localhost:11434/v1", api_key="ollama")`** at Ollama (or pass `model="ollama/llama3.2"` to LiteLLM) during local dev—then swap `base_url` / `model` via `.env` to `openai/gpt-4o` or `azure/prod-gpt4o` in production with zero code changes!

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}\textsf{2. Fixing Ollama's Silent}$ `num_ctx` $\large\color{#2E7D32}\textsf{Truncation}$
* $\color{#D32F2F}\bullet$ Ollama's default **`num_ctx`** (`2048` or `4096`) silently truncated the oldest tokens from the top of your 5,000-token prompt—wiping out your system instructions without throwing an error!
* $\color{#2E7D32}\bullet$ **Fix:** Explicitly increase context size via **`PARAMETER num_ctx 8192`** inside a `Modelfile` (or `options={"num_ctx": 8192}` in the native SDK).

---

🎉 **Lesson Complete!** You can now call OpenAI, Claude, Azure, LiteLLM, and local Ollama models—all returning **text**. Next, let's give any of these models the ability to **request real Python actions and live data lookups** via **Tool / Function Calling**: continue to [06 Tool and Function Calling →](06%20Tool%20and%20Function%20Calling.md)

</details>