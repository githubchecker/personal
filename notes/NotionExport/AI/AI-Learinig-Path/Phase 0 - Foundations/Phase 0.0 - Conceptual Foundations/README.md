<div align="left">

![Mode](https://img.shields.io/badge/Mode-Reading%20Only-3776AB?style=for-the-badge&logo=bookstack&logoColor=white)
![Phase](https://img.shields.io/badge/Roadmap-Phase%200.0-00C853?style=for-the-badge&logo=target)
![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-FF6F00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-00C853?style=for-the-badge)

</div>

# $\Huge\color{#0D47A1}{\textsf{Phase 0.0 — Conceptual Foundations (Before Any Code)}}$

> [!NOTE]
> **Reading-only mental models that make Phases 0.1–5 make sense. Zero Python setup required.**
> Every lesson builds strictly in dependency order—with zero forward-references, plain-English analogies, architectural decision playbooks, silent production failure traps, and interactive STOP self-checks.
>
> $\color{#00C853}\blacktriangleright$ New AI word? $\to$ **[AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md)**.

> [!TIP]
> ### 🎬 $\color{#1B5E20}{\textsf{Optional Visual Companion (3Blue1Brown Playlist)}}$
> * $\color{#00C853}\blacktriangleright$ **Fast Track Core (4 Videos):** [Ch 1: Neural Networks](https://www.youtube.com/watch?v=aircAruvnKk) (`0.0.1` / `0.0.1b`) · [LLMs Explained Briefly (8 min)](https://www.youtube.com/watch?v=LPZh9BOjkQs) (`0.0.7`) · [Ch 5: Transformers](https://www.youtube.com/watch?v=wjZofJX0v4M) (`0.0.9`) · [Ch 6: Attention Step-by-Step](https://www.youtube.com/watch?v=eMlx5fFNoYc) (`0.0.9` / `0.0.10`)
> * $\color{#FFB300}\blacktriangleright$ **Full Track Deep-Dives:** [Ch 2–3: Gradient Descent and Backprop](https://www.youtube.com/watch?v=IHZwWFHWa-w) (`0.0.14`) · [Ch 7: How LLMs Store Facts in MLPs](https://www.youtube.com/watch?v=9-Jl0dxWQs8) (`0.0.1b` / `0.0.9`) · [Diffusion and CLIP (Welch Labs)](https://www.youtube.com/watch?v=iv-5mZ_9CPY) (`0.0.1b`)

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{How to Navigate Phase 0.0 (Fast Track vs. Full Track)}}$
> * $\color{#00C853}\blacktriangleright$ **Part A — Universal AI, Classical ML and Production Foundations (`0.0.1`–`0.0.5` · Mandatory):** AI domains, Supervised `X/y`, Linear/Logistic baselines, Ensembles (`XGBoost`), Bias–Variance, Transfer Learning, Unsupervised/RL/Time-Series traps, Data Leakage, Confusion Matrix (`Precision`/`Recall`), and Drift.
> * $\color{#00C853}\blacktriangleright$ **Part B — Modern LLMs, Transformers and GenAI Architecture (`0.0.6`–`0.0.12` · Mandatory):** Parameters/VRAM/4-bit quantisation, Inference (Prefill vs. Decode), Transformers & Self-Attention, Encoder vs. Decoder (RAG), Model Lifecycle & Adaptation Ladder, and the Unified Model Selection Guide.
> * $\color{#FFB300}\blacktriangleright$ **Part C — Optional Deep-Dives (`0.0.13`–`0.0.15` · Full Track / Interview Bonus):** Full Transformer tensor/numerical traces, BPE/training-loop internals, and Encoder-Decoder Cross-Attention. Great for interview depth; safe to defer on the Fast Track.

---

![Learning Path](https://img.shields.io/badge/DEPENDENCY-LEARNING%20PATH-0D47A1?style=for-the-badge)

```mermaid
flowchart TD
    subgraph PartA ["🔵 PART A — Universal AI, Classical ML and Production Foundations (0.0.1–0.0.5)"]
        direction LR
        M1["0.0.1<br/>Big Picture<br/>Domains & GPU"] --> M2["0.0.2<br/>Supervised ML<br/>Labels & Linear"]
        M2 --> M3["0.0.3<br/>Classifiers<br/>XGBoost & Fit"]
        M3 --> M4["0.0.4<br/>Beyond Labels<br/>Unsup, RL & Time"]
        M4 --> M5["0.0.5<br/>Shipping AI<br/>Leak, Metrics, Drift"]
    end

    subgraph PartB ["🟢 PART B — Modern LLMs, Transformers and GenAI Architecture (0.0.6–0.0.12)"]
        direction LR
        M6["0.0.6<br/>AI Models<br/>VRAM & Quant"] --> M7["0.0.7<br/>Core Vocab<br/>& Inference"]
        M7 --> M8["0.0.8<br/>Evolution<br/>RNN → Agents"]
        M8 --> M9["0.0.9<br/>Transformers<br/>& Attention"]
        M9 --> M10["0.0.10<br/>Encoder vs.<br/>Decoder (RAG)"]
        M10 --> M11["0.0.11<br/>Lifecycle &<br/>Adapt Ladder"]
        M11 --> M12["0.0.12<br/>Unified AI<br/>Model Picker"]
    end

    subgraph PartC ["🟡 PART C — Optional Deep-Dives (0.0.13–0.0.15)"]
        direction LR
        O1["0.0.13<br/>Transformer<br/>Full Internals"]
        O2["0.0.14<br/>Training Loop<br/>& BPE"]
        O3["0.0.15<br/>Cross-Attention<br/>& Seq2Seq"]
    end

    M5 ==>|"Transfer Learning Bridge"| M6
    M9 -.->|"Optional"| O1
    M11 -.->|"Optional"| O2
    M10 -.->|"Optional"| O3

    style PartA fill:#E3F2FD,stroke:#0D47A1,stroke-width:2px,color:#0D47A1
    style PartB fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style PartC fill:#FFF8E1,stroke:#F57F17,stroke-width:2px,color:#E65100
    style M1 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style M2 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style M3 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style M4 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style M5 fill:#BBDEFB,stroke:#1565C0,color:#0D47A1
    style M6 fill:#C8E6C9,stroke:#2E7D32,color:#1B5E20
    style M7 fill:#C8E6C9,stroke:#2E7D32,color:#1B5E20
    style M8 fill:#C8E6C9,stroke:#2E7D32,color:#1B5E20
    style M9 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style M10 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style M11 fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style M12 fill:#FFF3E0,stroke:#E65100,color:#BF360C
    style O1 fill:#FFF9C4,stroke:#F57F17,stroke-dasharray: 4 4,color:#E65100
    style O2 fill:#FFF9C4,stroke:#F57F17,stroke-dasharray: 4 4,color:#E65100
    style O3 fill:#FFF9C4,stroke:#F57F17,stroke-dasharray: 4 4,color:#E65100
```

---

![Curriculum Syllabus](https://img.shields.io/badge/CURRICULUM-SYLLABUS%20ROADMAP-0D47A1?style=for-the-badge)

### $\Large\color{#1565C0}{\textsf{Part A — Universal AI, Classical ML and Production Foundations (Mandatory)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Module}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#00695C}\textsf{\textbf{Core Mental Models Unlocked}}$ |
| :---: | :--- | :---: | :--- |
| **0.0.1** | [The Big Picture: AI Domains, Learning Paths and Hardware](0.0.1%20The%20Big%20Picture%20-%20AI%20Domains%2C%20Learning%20Paths%20and%20Hardware.md) | `🟢 Core` | Narrow AI vs. AGI, AI Domain Tree (Vision/Speech/NLP/Robotics), rules vs. ML, 4 learning paths, Garbage-In/Out, neural nets, GPUs/VRAM. |
| **0.0.1b** | [(Optional) Deep Learning Architectures Family Tree](0.0.1b%20Optional%20-%20Deep%20Learning%20Architectures%20Family%20Tree.md) | `🟡 Optional` | Full visual tree linking Classical ML, RL, ANN, CNN, RNN/LSTM, Autoencoder/VAE, GAN, Diffusion, Transformers and 4 Attention modes (+ ANN acronym trap). |
| **0.0.2** | [Supervised ML Foundations: Labels, Regression and Baselines](0.0.2%20Supervised%20ML%20Foundations%20-%20Labels%2C%20Regression%20and%20Baselines.md) | `🟢 Core` | Features `X` vs. target `y`, Label-at-Test-Time trap, Classification vs. Regression, Decision Boundaries, Missing Features, Linear Regression (`y = mx + c`), Extrapolation, Baseline #1. |
| **0.0.3** | [Core Classifiers, Ensembles and the Bias-Variance Trade-Off](0.0.3%20Core%20Classifiers%2C%20Ensembles%20and%20the%20Bias-Variance%20Trade-Off.md) | `🟢 Core` | Decision Trees, kNN (scaling trap), Logistic Regression (S-curve & thresholds), SVM, Bagging (`Random Forest`) vs. Boosting (`XGBoost`), Overfitting/Bias–Variance, Small Data Trap & Transfer Learning. |
| **0.0.4** | [Beyond Labels: Unsupervised, RL and Time Series Traps](0.0.4%20Beyond%20Labels%20-%20Unsupervised%2C%20RL%20and%20Time%20Series%20Traps.md) | `🟢 Core` | Clustering & Association Mining (No-Answer-Key risk), RL loop & **Reward Hacking** (→ RLHF/Agents), Time Series & **"Never Shuffle Rows"** temporal leakage, Pre-Model Audit. |
| **0.0.5** | [How Real AI Systems Ship: Splits, Leakage, Metrics and Drift](0.0.5%20How%20Real%20AI%20Systems%20Ship%20-%20Splits%2C%20Leakage%2C%20Metrics%20and%20Drift.md) | `🟢 Core` | 3-Step AI Decision Playbook, 8-Stage ML Lifecycle, Feature Engineering, Train/Val/Test Split & Data Leakage, Accuracy Paradox, Confusion Matrix (`TP/FP/TN/FN`), Precision vs. Recall, Data vs. Concept Drift. |

---

### $\Large\color{#1565C0}{\textsf{Part B — Modern LLMs, Transformers and GenAI Architecture (Mandatory)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Module}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#00695C}\textsf{\textbf{Core Mental Models Unlocked}}$ |
| :---: | :--- | :---: | :--- |
| **0.0.6** | [What Is an AI Model? Parameters, VRAM and Quantisation](0.0.6%20What%20Is%20an%20AI%20Model%20-%20Parameters%2C%20VRAM%2C%20and%20Quantisation.md) | `🟢 Core` | Frozen weights ("knobs"), 7B/70B/400B+ tiers, `VRAM × 1.25` formula, 4-bit quantisation trade-offs, open vs. closed. |
| **0.0.7** | [Core Vocabulary and How Inference Works](0.0.7%20Core%20Vocabulary%20and%20How%20Inference%20Works.md) | `🟢 Core` | Tokens, context window, lost-in-the-middle, Prefill vs. Decode (TTFT, output cost), sampling dials, roles, hallucination, 3 memory types, Evals. |
| **0.0.8** | [How AI Got Here: From RNNs to Agents](0.0.8%20How%20AI%20Got%20Here%20-%20From%20RNNs%20to%20Agents.md) | `🟢 Core` | Why Transformers beat RNNs/LSTMs (parallelism, long-range context, scaling), BERT/GPT split, RLHF, 2023–2026 arc. |
| **0.0.9** | [How a Transformer Works](0.0.9%20How%20a%20Transformer%20Works.md) | `🟢 Core` | Vectors and meaning-space intuition, embeddings, positional encoding, self-attention (`Q/K/V`), multi-head, FFN, quadratic context cost. |
| **0.0.10** | [Encoder vs. Decoder: The Split That Powers RAG](0.0.10%20Encoder%20vs%20Decoder%20-%20The%20Split%20That%20Powers%20RAG.md) | `🟢 Core` | Bidirectional encoders vs. masked autoregressive decoders, streaming, two-model RAG architecture, same-encoder golden rule. |
| **0.0.11** | [The Model Lifecycle and Adaptation Ladder](0.0.11%20The%20Model%20Lifecycle%20and%20Adaptation%20Ladder.md) | `🟢 Core` | Pre-train → SFT → RLHF/DPO → LoRA/QLoRA → Application Layer; 4-rung ladder (`Prompting → RAG → Fine-Tuning → Agents`). |
| **0.0.12** | [The AI Landscape: Unified Model Selection Guide](0.0.12%20The%20AI%20Landscape%20-%20Unified%20Model%20Selection%20Guide.md) | `🟢 Core` | Unified Part A + Part B decision tree: Rules, Classic ML (`XGBoost`), Time Series, Small/Task-Specific, Open vs. Closed, Multimodal, Reasoning models, Quality–Latency–Cost routing. |

---

### $\Large\color{#1565C0}{\textsf{Part C — Optional Deep-Dives (Full Track / Interview Bonus)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Optional Companion}}$ | $\color{#FFB300}\textsf{\textbf{Priority}}$ | $\color{#00695C}\textsf{\textbf{What It Opens Up}}$ |
| :---: | :--- | :---: | :--- |
| **0.0.13** | [(Optional) Transformers: Full Internals](0.0.13%20Optional%20-%20Transformers%20Full%20Internals.md) | `🟡 Optional` | Tensor I/O contracts (`[Batch, SeqLen, Vocab]`), GPT-2 shape inspection, Decoder (`"He runs"`) and Encoder (`"Not good"`) numerical traces. |
| **0.0.14** | [(Optional) Model Creation and The Training Loop](0.0.14%20Optional%20-%20Model%20Creation%20and%20The%20Training%20Loop.md) | `🟡 Optional` | BPE tokenizer compression, Gaussian weight init, parameter matrices, 5-step training loop (`Forward → Cross-Entropy → Backprop → Adam`), learning rate & overfitting. |
| **0.0.15** | [(Optional) Inference Internals, Encoder-Decoder and Cross-Attention](0.0.15%20Optional%20-%20Encoder-Decoder%20and%20Cross-Attention.md) | `🟡 Optional` | Deleted training machinery at inference, Encoder-Decoder relay race (`"I am good" → "Je vais bien"`), Self-Attention vs. Cross-Attention `Q/K/V` bridge. |

---

### $\Large\color{#1565C0}{\textsf{Study Checklist}}$

- [ ] [0.0.1 The Big Picture — AI Domains, Learning Paths and Hardware](0.0.1%20The%20Big%20Picture%20-%20AI%20Domains%2C%20Learning%20Paths%20and%20Hardware.md)
- [ ] *(Optional)* [0.0.1b Deep Learning Architectures Family Tree](0.0.1b%20Optional%20-%20Deep%20Learning%20Architectures%20Family%20Tree.md)
- [ ] [0.0.2 Supervised ML Foundations — Labels, Regression and Baselines](0.0.2%20Supervised%20ML%20Foundations%20-%20Labels%2C%20Regression%20and%20Baselines.md)
- [ ] [0.0.3 Core Classifiers, Ensembles and the Bias-Variance Trade-Off](0.0.3%20Core%20Classifiers%2C%20Ensembles%20and%20the%20Bias-Variance%20Trade-Off.md)
- [ ] [0.0.4 Beyond Labels — Unsupervised, RL and Time Series Traps](0.0.4%20Beyond%20Labels%20-%20Unsupervised%2C%20RL%20and%20Time%20Series%20Traps.md)
- [ ] [0.0.5 How Real AI Systems Ship — Splits, Leakage, Metrics and Drift](0.0.5%20How%20Real%20AI%20Systems%20Ship%20-%20Splits%2C%20Leakage%2C%20Metrics%20and%20Drift.md)
- [ ] [0.0.6 What Is an AI Model — Parameters, VRAM and Quantisation](0.0.6%20What%20Is%20an%20AI%20Model%20-%20Parameters%2C%20VRAM%2C%20and%20Quantisation.md)
- [ ] [0.0.7 Core Vocabulary and How Inference Works](0.0.7%20Core%20Vocabulary%20and%20How%20Inference%20Works.md)
- [ ] [0.0.8 How AI Got Here — From RNNs to Agents](0.0.8%20How%20AI%20Got%20Here%20-%20From%20RNNs%20to%20Agents.md)
- [ ] [0.0.9 How a Transformer Works](0.0.9%20How%20a%20Transformer%20Works.md)
- [ ] [0.0.10 Encoder vs Decoder — The Split That Powers RAG](0.0.10%20Encoder%20vs%20Decoder%20-%20The%20Split%20That%20Powers%20RAG.md)
- [ ] [0.0.11 The Model Lifecycle and Adaptation Ladder](0.0.11%20The%20Model%20Lifecycle%20and%20Adaptation%20Ladder.md)
- [ ] [0.0.12 The AI Landscape — Unified Model Selection Guide](0.0.12%20The%20AI%20Landscape%20-%20Unified%20Model%20Selection%20Guide.md)
- [ ] *(Optional)* [0.0.13 Transformers: Full Internals](0.0.13%20Optional%20-%20Transformers%20Full%20Internals.md)
- [ ] *(Optional)* [0.0.14 Model Creation and The Training Loop](0.0.14%20Optional%20-%20Model%20Creation%20and%20The%20Training%20Loop.md)
- [ ] *(Optional)* [0.0.15 Inference Internals, Encoder-Decoder and Cross-Attention](0.0.15%20Optional%20-%20Encoder-Decoder%20and%20Cross-Attention.md)

---

![Completion Check](https://img.shields.io/badge/CHECKPOINT-PHASE%200.0%20MASTERY%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## ✅ $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Completion Check — Answer All 14 Without Notes}}$

1. What is the difference between **Supervised Learning** and **Self-Supervised Learning**, and why do deep neural networks need **GPUs + VRAM**? (`0.0.1`)
2. In Supervised ML, what are **`X` (features)** vs. **`y` (target label)**, what is the **Label-at-Test-Time Trap**, and why is **Linear Regression** still Baseline #1? (`0.0.2`)
3. How does **Bagging (`Random Forest`)** differ from **Boosting (`XGBoost`)**, how do you diagnose **Overfitting (High Variance)** vs. **Underfitting (High Bias)**, and how does **Transfer Learning** solve the **Small Data Trap**? (`0.0.3`)
4. What is **Reward Hacking** (and how does it show up in RLHF and AI Agents), and why must you **never randomly shuffle rows** on Time Series data? (`0.0.4`)
5. What is the **Accuracy Paradox**, how do **Precision** and **Recall** differ inside a **Confusion Matrix**, and what is the difference between **Data Drift** and **Concept Drift**? (`0.0.5`)
6. What is a **parameter**, why does a 70B model cost more than an 8B, and how does **4-bit quantisation** change VRAM (`× 1.25`) and quality? (`0.0.6`)
7. Why do **output tokens** cost ~3–5× more and run slower than **input tokens** (**Prefill vs. Decode**)? (`0.0.7`)
8. What does **`Temperature = 0`** do, how does **Top-P** differ from Temperature, and why do AI apps need **Evals** instead of `==` unit tests? (`0.0.7`)
9. Why does **hallucination** happen, and how does **grounding (RAG)** reduce it? (`0.0.7` / `0.0.10`)
10. Why did the industry move from **RNNs / LSTMs** to **Transformers**? (`0.0.8`)
11. Why does a Transformer need **Positional Encoding**, and why does long context get expensive **quadratically**? (`0.0.9`)
12. Which model family produces **RAG embeddings**, why can't it generate text, and why must you use the **exact same encoder** at ingestion and query time? (`0.0.10`)
13. **Prompting vs. RAG vs. Fine-Tuning (LoRA)** — what is the difference, and in what order do you climb the **Adaptation Ladder**? (`0.0.11`)
14. **Rules vs. Classic ML (`XGBoost`) vs. Closed/Open-Weight LLMs vs. Reasoning Models** — how does an architect pick the right class and cut bills via **tiered cost-routing**? (`0.0.12`)

> ➡️ Pass all 14 and **Phase 0.0 is complete!** Continue to **[Phase 0.1 — Python (From Scratch for AI)](../Phase%200.1%20-%20Python/README.md)**.