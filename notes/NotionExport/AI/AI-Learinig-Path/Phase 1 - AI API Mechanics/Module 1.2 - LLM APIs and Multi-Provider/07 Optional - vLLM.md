# $\Huge\color{#0D47A1}{\textsf{07 (Optional) — vLLM: High-Throughput Self-Hosting}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-OPTIONAL%20AWARENESS%20(35%25%20JD)-FFB300?style=for-the-badge&logo=star&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Optional%20Reference-757575?style=for-the-badge&logo=book&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.2** · **Lesson 7 of 8 (`[OPTIONAL]`)** · [← Prev: 06 Tool and Function Calling](06%20Tool%20and%20Function%20Calling.md) · [Phase 1 Index](../README.md) · [Next: 08 Milestone — Multi-Provider LLM Router →](08%20Milestone%20-%20Multi-Provider%20LLM%20Router.md)

> [!NOTE]
> ### 🟡 $\color{#0D47A1}{\textsf{Optional / Architect Awareness (Fast Track vs. Full Track)}}$
> Marked **`[OPTIONAL]`** in the Road Map (~35% of JDs, mostly platform/MLOps teams). As an AI Lead or Solutions Architect, **you rarely manage vLLM GPU clusters by hand**—knowing **PagedAttention**, **`AWQ`/`GPTQ`**, and **when to recommend vLLM vs. Ollama vs. Cloud APIs** is everything you need for interviews!

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `05`, **Ollama** let you run open-weight models privately on one laptop. Now imagine **200 concurrent users** hitting that same self-hosted model at once: Ollama queues requests and raw PyTorch wastes **60–80% of GPU VRAM** reserving giant empty memory blocks for each user's KV cache (`0.2.4`)! **vLLM** is the industry-standard GPU inference server that solves both via **PagedAttention** and **Continuous Batching**—while exposing the exact same **OpenAI `/v1` API**.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.2.4` (VRAM + KV cache), `0.2.7` (quantisation), `04 LiteLLM`, and `05 Ollama`.
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `08 Milestone` (understanding self-hosted enterprise backends) and `Phase 4.4` (deploying your own merged LoRA fine-tunes into production vLLM containers!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Recommending **vLLM** at high steady volume (or strict in-house privacy) and **saying NO to vLLM** at low/spiky volume (where idle cloud GPUs burn money!) is a classic AI Architect TCO judgment call.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{vLLM}$ | A high-throughput GPU inference server for open-weight LLMs with an OpenAI-compatible HTTP API. |
| $\color{#4A148C}\mathbf{PagedAttention}$ | vLLM's breakthrough memory engine—slices each user's KV cache into tiny non-contiguous "pages" (like OS virtual memory) to eliminate VRAM waste. |
| $\color{#00695C}\mathbf{Continuous\space Batching}$ | Inserts a brand-new user's request into a running GPU batch the exact millisecond another user finishes—zero idle waiting! |
| $\color{#2E7D32}\mathbf{AWQ\space (Activation\text{-}Aware\space Weight\space Quant.)}$ | A GPU-native 4-bit quantisation format that protects the most important 1% of weights—vLLM's top speed/quality 4-bit choice. |
| $\color{#2E7D32}\mathbf{GPTQ}$ | Another popular GPU-native 4-bit quantisation format widely supported by vLLM (`--quantization gptq`). |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Home Kitchen (Ollama) vs. An Industrial Commercial Kitchen (vLLM)}}$

* **Ollama (`05`) = Your Home Kitchen:** One cook, easy to start in 30 seconds, perfect for 1–5 users or laptop prototyping.
* **vLLM = An Industrial Commercial Kitchen:** Built to serve **hundreds of simultaneous orders per minute** on enterprise GPUs!
* **How PagedAttention Works (Hotel Room Analogy):** Naive PyTorch reserves an entire 10-room floor for *every* guest just in case they bring luggage (wasting 70% of the hotel!). **PagedAttention** hands each guest **one small room at a time** wherever space is free and tracks their room numbers in a tiny page table—fitting **5×–10× more concurrent users** on the exact same GPU!

```mermaid
flowchart LR
    U["👥 200 Concurrent Users"] --> CB["⚡ Continuous Batching<br/>Slots New Users In Instantly"]
    CB --> PA["🧩 PagedAttention KV-Cache Pool<br/>Non-Contiguous VRAM Pages (~95% Utilized!)"]
    PA --> GPU["🚀 Enterprise NVIDIA GPU<br/>(BF16 / AWQ / GPTQ Weights)"]
    GPU -->|"OpenAI /v1 Compatible"| U

    style U fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style CB fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style PA fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style GPU fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> When self-hosting open-weight models moves from **"1 developer on a laptop" (`Ollama`)** to **"hundreds of live production users on server GPUs,"** you switch to **`vLLM`**—and your Python client code doesn't even change!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule (Optional Awareness)}}$
> * $\color{#FFB300}\blacktriangleright$ **Architect Essentials:** Explaining **PagedAttention** + **Continuous Batching**, knowing the **`vllm serve ... --port 8000`** OpenAI-compatible server pattern, knowing **`AWQ` / `GPTQ`** vs. `GGUF`, and spotting the **idle-GPU TCO trap**.
> * $\color{#757575}\blacktriangleright$ **Skip Hands-On (Fast Track):** Deploying multi-node tensor-parallel vLLM clusters on Kubernetes (MLOps/infra team territory).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{7.1 Serving an Open Model With vLLM and Calling It From Python}}$

```bash
# On a Linux NVIDIA GPU server:
pip install vllm

# Standard 16-bit serving on port 8000 (OpenAI-compatible /v1 API!):
vllm serve meta-llama/Llama-3-8B-Instruct --port 8000

# 4-bit AWQ quantized serving (fits smaller GPUs + faster throughput!):
vllm serve hugging-quants/Meta-Llama-3.1-8B-Instruct-AWQ-INT4 \
  --quantization awq \
  --gpu-memory-utilization 0.85 \
  --port 8000
```

Because vLLM exposes an **OpenAI-compatible `/v1` API**, you call it with the **exact same `AsyncOpenAI` or `LiteLLM` code** from `01` and `04`:

```python
from openai import AsyncOpenAI

client = AsyncOpenAI(base_url="http://localhost:8000/v1", api_key="vllm-local-key")

async def ask_vllm(prompt: str) -> str:
    resp = await client.chat.completions.create(
        model="meta-llama/Llama-3-8B-Instruct",
        messages=[{"role": "user", "content": prompt}],
        max_tokens=200,
    )
    return resp.choices[0].message.content or ""
# Or via LiteLLM (Lesson 04): model="hosted_vllm/meta-llama/Llama-3-8B-Instruct", api_base="http://localhost:8000/v1"
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{7.2 Quantisation Formats for vLLM: AWQ vs. GPTQ vs. GGUF}}$

| $\color{#4A148C}\textsf{\textbf{Format}}$ | $\color{#0D47A1}\textsf{\textbf{Best Engine}}$ | $\color{#00695C}\textsf{\textbf{How It Works (Plain English)}}$ | $\color{#1B5E20}\textsf{\textbf{When to Pick It}}$ |
| :--- | :--- | :--- | :--- |
| **`AWQ`** *(4-bit)* | **vLLM (GPU)** | Protects the most active ~1% of weights from precision loss before 4-bit packing. | **Default 4-bit pick for vLLM**—fastest GPU batched kernels + strong accuracy! |
| **`GPTQ`** *(4-bit)* | **vLLM (GPU)** | Compresses weights layer-by-layer using calibration data (`--quantization gptq`). | Great alternative when a model already ships an official pre-quantized GPTQ repo. |
| **`GGUF`** *(`Q4_K_M`)* | **Ollama (`llama.cpp`)** | Built for single-user laptop CPUs, Apple Silicon (`mps`), and hybrid CPU+GPU offload. | Use with **Ollama (`05`)**—avoid `GGUF` on high-concurrency vLLM GPU clusters! |

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

```diff
- ❌ EXPENSIVE SELF-HOSTING MISTAKE (TCO Trap!):
- Rent a 24/7 GPU running vLLM ($2,000/month) for an internal bot serving 300 queries/day
- (Total cloud API cost for 300 queries/day would have been ~$15/month!)

+ ✅ ARCHITECT-GRADE TCO MATCHING:
+ • Low / spiky volume            ──► Cloud APIs (OpenAI / Anthropic / Azure)
+ • Local dev / single user       ──► Ollama (GGUF Q4_K_M)
+ • High steady 24/7 volume OR    ──► vLLM (PagedAttention + AWQ/GPTQ)
+   strict in-house data control
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Combining local + cloud providers into a task-routing failover router** → next file (`08 Milestone — Multi-Provider LLM Router`)
> * $\color{#0288D1}\bullet$ **Exporting merged LoRA fine-tunes into production vLLM containers** → `Phase 4` (`4.4.04`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Serving Option}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Best For}}$ | $\color{#D32F2F}\textsf{\textbf{Avoid When}}$ |
| :--- | :---: | :--- | :--- |
| **Cloud APIs (`01`–`03`)** | `🟢 Core` | Frontier quality, low/spiky traffic, zero GPU ops. | Air-gapped networks or extreme steady volume where self-hosting wins TCO. |
| **Ollama (`05`)** | `🟢 Core` | Local laptop dev, offline prototyping, 1–5 concurrent users (`GGUF`). | Serving hundreds of simultaneous enterprise users. |
| **vLLM (`07`)** | `⚪ [OPTIONAL]` | High-throughput production self-hosting on NVIDIA GPUs (`AWQ`/`GPTQ`). | Low/spiky traffic (idle GPUs cost far more than APIs!). |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Misconceptions and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{Wrong Mental Model / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Why It Breaks in Production}}$ | $\color{#1B5E20}\textsf{\textbf{The Right View}}$ |
| :--- | :--- | :--- |
| **"Self-hosting with vLLM is always cheaper than paid APIs."** *(TCO Trap!)* | 24/7 rented cloud GPUs + MLOps headcount cost far more than per-token APIs at low/spiky traffic. | Self-host only at **high, steady volume** or for **strict data sovereignty**. |
| **Co-located embedding model crashes with `CUDA OOM`!** *(Silent Trap!)* | vLLM pre-allocates ~90% of GPU VRAM at startup for its PagedAttention KV pool! | Lower **`--gpu-memory-utilization 0.70`** when sharing a GPU, or dedicate 1 GPU to vLLM. |
| **"Just load a `GGUF` file into vLLM."** | `GGUF` is optimized for `llama.cpp`/Ollama, not vLLM's batched GPU kernels. | Use **`AWQ`** or **`GPTQ`** quantized checkpoints for vLLM! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}

* $\color{#2E7D32}\bullet$ **Command:** `vllm serve meta-llama/Llama-3-8B-Instruct --port 8000` (add `--quantization awq` or `gptq` for 4-bit GPU serving).
* $\color{#2E7D32}\bullet$ **Two Superpowers:** **PagedAttention** (non-contiguous KV-cache pages eliminate VRAM waste) + **Continuous Batching** (high concurrent throughput).
* $\color{#2E7D32}\bullet$ **Client:** Standard `AsyncOpenAI(base_url="http://localhost:8000/v1", api_key=...)` or LiteLLM `hosted_vllm/...`.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

Why would an enterprise replace **Ollama** with **vLLM** when self-hosting Llama 3 for 300 concurrent users—and why might a startup with only 500 queries/day still stick to a **cloud API** instead of vLLM?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

* $\color{#2E7D32}\bullet$ **Why vLLM beats Ollama at 300 concurrent users:** vLLM uses **PagedAttention** (eliminating KV-cache VRAM fragmentation) and **Continuous Batching** (plus GPU-native **`AWQ`/`GPTQ`** kernels) to serve far higher concurrent throughput on enterprise GPUs than single-user Ollama.
* $\color{#D32F2F}\bullet$ **Why a 500-query/day startup skips vLLM:** Self-hosting requires paying for **24/7 GPU instances and MLOps maintenance** even while the GPU sits idle—making pay-per-token cloud APIs dramatically cheaper and simpler until steady high volume (or strict air-gapped privacy) justifies dedicated GPUs!

---

🎉 **All 7 Module 1.2 Lessons Complete!** Now combine OpenAI, Anthropic, Azure, Ollama, and LiteLLM into your production router capstone: continue to [08 Milestone — Multi-Provider LLM Router →](08%20Milestone%20-%20Multi-Provider%20LLM%20Router.md)

</details>