<div align="left">

![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Phase](https://img.shields.io/badge/Roadmap-Phase%200.2-00C853?style=for-the-badge&logo=target)
![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(78%25%20JD)-D32F2F?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-00C853?style=for-the-badge)

</div>

# $\Huge\color{#0D47A1}{\textsf{Phase 0.2 — PyTorch for AI Engineers}}$

> [!NOTE]
> **Enough practical PyTorch to read any model card, run leak-free GPU/CPU inference, size VRAM accurately, quantise open-weight LLMs, and build fast embedding pipelines.** Builds directly on [Phase 0.1 — Python](../Phase%200.1%20-%20Python/README.md) (especially NumPy, OOP, and error handling) and [Phase 0.0 — Conceptual Foundations](../Phase%200.0%20-%20Conceptual%20Foundations/README.md).
>
> **Recommended Novice Tip:** Read **[Phase 0.3 — Core AI Constructs](../Phase%200.3%20-%20Core%20AI%20Constructs/README.md) *before* Phase 0.2** if terms like *tokens*, *embedding cosine vs. Euclidean*, or *`temperature=0`* are brand new to you — `0.2` clicks far faster once those ideas are familiar!
>
> $\color{#00C853}\blacktriangleright$ New AI word? $\to$ **[AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md)** · [← Back to Phase 0 Index](../README.md)

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{How to Navigate Phase 0.2 (Core 80/20 vs. Architect vs. Optional)}}$
> * $\color{#00C853}\blacktriangleright$ **🟢 Core Track (`0.2.1`–`0.2.6` + `0.2 Milestone` · Mandatory):** Tensors, shapes/dtypes (`bfloat16`), slicing/matmul/broadcasting, attention-mask mean pooling, `F.normalize()`, portable CUDA/MPS/CPU devices, `VRAM × 1.25` sizing, OOM recovery, `model.eval()`, `torch.inference_mode()`, dynamic batching, and Hugging Face Encoders/Decoders.
> * $\color{#FFB300}\blacktriangleright$ **🟡 Architect Track (`0.2.5` ONNX + `0.2.7` Quantisation & Multi-GPU · High-ROI):** ONNX Runtime CPU acceleration, `torch.compile()`, and loading 7B–70B open-weight LLMs via `bitsandbytes` 4-bit/8-bit + `accelerate` (`device_map="auto"`).
> * $\color{#757575}\blacktriangleright$ **⚪ Optional / Reference (`0.2.7` §7.4 + Marked Reference Items):** Raw `nn.Module` & the 15-line `autograd` training loop (`[OPTIONAL]` — safe to skip on Fast Track; revisited via `SFTTrainer` in Phase 4), plus low-level `stride()`, `TorchScript`, `pin_memory`, and gradient checkpointing awareness.

---

![Learning Path](https://img.shields.io/badge/DEPENDENCY-LEARNING%20PATH-0D47A1?style=for-the-badge)

```mermaid
flowchart LR
    PRE["Phase 0.0 + 0.1<br/><i>(+ 0.3 Rec. First!)</i>"] --> E1["0.2.1<br/>What Is a Tensor?<br/>Dtypes & NumPy"]
    E1 --> E2["0.2.2<br/>Slicing, Shapes,<br/>Matmul & Broadcast"]
    E2 --> E3["0.2.3<br/>Masked Pooling &<br/>F.normalize"]
    E3 --> E4["0.2.4<br/>Devices, VRAM ×1.25<br/>& OOM Survival"]
    E4 --> E5["0.2.5<br/>eval(), inference_mode,<br/>Batching & ONNX"]
    E5 --> E6["0.2.6<br/>HF Tokenizers,<br/>Encoders & Decoders"]
    E6 --> E7["0.2.7<br/>4/8-Bit Quant, Sharding<br/>+ Optional Training"]
    E7 --> M["0.2 Milestone<br/>10K-Vector Batch<br/>Embedding Engine"]
    M --> P1["Phase 1<br/>APIs & Local Serving<br/><i>(or 0.3 if skipped)</i>"]

    style PRE fill:#ECEFF1,stroke:#455A64,color:#263238
    style E1 fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style E2 fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style E3 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style E4 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style E5 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style E6 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style E7 fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style M fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C
    style P1 fill:#ECEFF1,stroke:#455A64,color:#263238
```

---

![Curriculum Syllabus](https://img.shields.io/badge/CURRICULUM-SYLLABUS%20ROADMAP-0D47A1?style=for-the-badge)

### $\Large\color{#1565C0}{\textsf{Curriculum Roadmap (8 Continuous Episodes)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Episode}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#00695C}\textsf{\textbf{Core Concepts and Production Traps Covered}}$ |
| :---: | :--- | :---: | :--- |
| **0.2.1** | [What Is a Tensor? Setup, Shapes, Dtypes and NumPy](0.2.1%20What%20Is%20a%20Tensor%20-%20Setup%2C%20Shapes%2C%20Dtypes%20and%20NumPy.md) | `🟢 Core` | CUDA vs. CPU install trap, subpackages map (`nn` vs. `F`), `manual_seed`/`rand`/`empty` trap, `torch.tensor` vs. `Tensor`, 0D–4D shapes, `bfloat16` vs. `float16` overflow, `uint8`, `from_numpy` aliasing & `float64` trap. |
| **0.2.2** | [Tensor Operations: Slicing, Shapes, Math and Broadcasting](0.2.2%20Tensor%20Operations%20-%20Slicing%2C%20Shapes%2C%20Math%20and%20Broadcasting.md) | `🟢 Core` | `logits[:, -1, :]` slicing, boolean masks, `unsqueeze`/`squeeze(dim)` batch-1 trap, `cat` vs. `stack`, `stride`/`view` vs. `reshape` (+ view aliasing), `.clone()`/`.detach().clone()`, `.item()`, in-place `_` & `out=`, `@` matmul, Broadcasting `(0,)` & explosion trap. |
| **0.2.3** | [Attention-Mask Mean Pooling and Vector Normalization](0.2.3%20Attention-Mask%20Mean%20Pooling%20and%20Vector%20Normalization.md) | `🟢 Core` | `[PAD]` tokens & `attention_mask`, naive `.mean(dim=1)` padding pollution vs. masked pooling + `clamp`, `[CLS]` vs. Mean pooling, `F.normalize(dim=-1)` + fast `@` cosine search. |
| **0.2.4** | [Devices, VRAM Budgeting and OOM Survival](0.2.4%20Devices%2C%20VRAM%20Budgeting%20and%20OOM%20Survival.md) | `🟢 Core` | Portable `cuda → mps → cpu` selector, multi-GPU `device_count()` & `.device.type` trap, tensor `.to(device)` reassignment trap, `pin_memory`/`non_blocking`, `VRAM × 1.25` calculator, OOM survival & `empty_cache()` myth. |
| **0.2.5** | [Inference Modes, Dynamic Batching and CPU Acceleration](0.2.5%20Inference%20Modes%2C%20Dynamic%20Batching%20and%20CPU%20Acceleration.md) | `🟢 Core` + `🟡 Arch` | Autograd/Dropout/BatchNorm → `model.eval()` + `torch.inference_mode()`, tensor-list VRAM leak, length-sorted dynamic batching, **`Dataset` & `DataLoader`** (`collate_fn`, `drop_last`/`shuffle`/`num_workers` traps), Eager vs. Compiled Graph, ONNX Runtime CPU export, `torch.compile`, TorchScript. |
| **0.2.6** | [Hugging Face Transformers: Tokenizers, Encoders and Decoders](0.2.6%20Hugging%20Face%20Transformers%20-%20Tokenizers%2C%20Encoders%20and%20Decoders.md) | `🟢 Core` | HF Hub & Model Cards, `HF_TOKEN`, `AutoTokenizer` + silent truncation trap, raw `AutoModel` vs. `SentenceTransformer`, `AutoModelForCausalLM` (`max_new_tokens` + left-padding), `pipeline()`, **`state_dict()`, `weights_only=True`, `map_location` & `.safetensors`**. |
| **0.2.7** | [Quantisation, Multi-GPU Inference and Optional Training Loop](0.2.7%20Quantisation%2C%20Multi-GPU%20Inference%20and%20Optional%20Training%20Loop.md) | `🟡 Arch` + `⚪ Opt` | `bitsandbytes` 4-bit (`NF4`) & 8-bit inference, `accelerate` `device_map="auto"` + silent CPU-offload cliff, + **`[OPTIONAL]`** `nn.Module`, 15-line loop, **layer freezing (`requires_grad=False`)**, `model(x)` vs. `.forward()`, `CrossEntropyLoss` raw logits, `AdamW`, Autograd trace, `DDP`/`FSDP` & `TensorBoard`/`W&B` awareness. |
| **0.2 M** | [Milestone: High-Throughput Batch Embedding Engine](0.2%20Milestone%20-%20High-Throughput%20Batch%20Embedding%20Engine.md) | `🟢 Core` | Full raw PyTorch length-sorted batch engine (`AutoTokenizer` + `AutoModel` + masked pooling + `F.normalize` + OOM retry + truncation warning) + **10,000-vector cosine benchmark**. |

---

### $\Large\color{#1565C0}{\textsf{Study Checklist}}$

- [ ] [0.2.1 What Is a Tensor — Setup, Shapes, Dtypes and NumPy](0.2.1%20What%20Is%20a%20Tensor%20-%20Setup%2C%20Shapes%2C%20Dtypes%20and%20NumPy.md)
- [ ] [0.2.2 Tensor Operations — Slicing, Shapes, Math and Broadcasting](0.2.2%20Tensor%20Operations%20-%20Slicing%2C%20Shapes%2C%20Math%20and%20Broadcasting.md)
- [ ] [0.2.3 Attention-Mask Mean Pooling and Vector Normalization](0.2.3%20Attention-Mask%20Mean%20Pooling%20and%20Vector%20Normalization.md)
- [ ] [0.2.4 Devices, VRAM Budgeting and OOM Survival](0.2.4%20Devices%2C%20VRAM%20Budgeting%20and%20OOM%20Survival.md)
- [ ] [0.2.5 Inference Modes, Dynamic Batching and CPU Acceleration](0.2.5%20Inference%20Modes%2C%20Dynamic%20Batching%20and%20CPU%20Acceleration.md)
- [ ] [0.2.6 Hugging Face Transformers — Tokenizers, Encoders and Decoders](0.2.6%20Hugging%20Face%20Transformers%20-%20Tokenizers%2C%20Encoders%20and%20Decoders.md)
- [ ] [0.2.7 Quantisation, Multi-GPU Inference and Optional Training Loop](0.2.7%20Quantisation%2C%20Multi-GPU%20Inference%20and%20Optional%20Training%20Loop.md) *(skip §7.4 on Fast Track)*
- [ ] [0.2 Milestone — High-Throughput Batch Embedding Engine](0.2%20Milestone%20-%20High-Throughput%20Batch%20Embedding%20Engine.md)

---

![Completion Check](https://img.shields.io/badge/CHECKPOINT-PHASE%200.2%20MASTERY%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## ✅ $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Completion Check — Answer All 8 Without Notes}}$

1. Why do modern LLMs prefer **`torch.bfloat16`** over **`torch.float16`**, and what silent risk happens with **`torch.from_numpy()`**? (`0.2.1`)
2. Why does `.view()` sometimes crash after `.transpose()` while **`.reshape()`** works—and what silent bug happens when adding shape `(64,)` to `(64, 1)`? (`0.2.2`)
3. Why does calling naive `outputs.last_hidden_state.mean(dim=1)` corrupt batched embeddings—and why do we pair **Masked Mean Pooling** with **`F.normalize(..., dim=-1)`**? (`0.2.3`)
4. Why does `x.to("cuda")` without reassignment fail, what lives inside the **`× 1.25` VRAM buffer**, and why shouldn't you spam `torch.cuda.empty_cache()` inside loops? (`0.2.4`)
5. What is the difference between **`model.eval()`** and **`torch.inference_mode()`**, and why would you export a small encoder to **ONNX Runtime**? (`0.2.5`)
6. Why must batched **`AutoModelForCausalLM`** generation set **`padding_side = "left"`**, and what silent bug does `truncation=True` cause on long documents? (`0.2.6`)
7. What parameters belong in **`BitsAndBytesConfig`** for fast 4-bit `NF4` inference, and how do you catch the **Silent CPU-Offload Cliff** under `device_map="auto"`? (`0.2.7`)
8. In the **10,000-vector Milestone**, why do we length-sort batches before encoding—and why must GPU benchmarks call **`torch.cuda.synchronize()`** before stopping the timer? (`0.2 Milestone`)

> ➡️ Pass all 8 and **Phase 0.2 is complete!** If you skipped **Phase 0.3**, read **[Phase 0.3 — Core AI Constructs →](../Phase%200.3%20-%20Core%20AI%20Constructs/README.md)** next; otherwise jump straight into **[Phase 1 — AI API Mechanics →](../../Phase%201%20-%20AI%20API%20Mechanics/README.md)**!
