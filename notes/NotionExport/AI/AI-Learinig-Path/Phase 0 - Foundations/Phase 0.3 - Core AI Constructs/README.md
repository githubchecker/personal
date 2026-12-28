<div align="left">

![Core AI](https://img.shields.io/badge/Core%20AI-Tokens%20%26%20APIs-0288D1?style=for-the-badge&logo=openai&logoColor=white)
![Phase](https://img.shields.io/badge/Roadmap-Phase%200.3-00C853?style=for-the-badge&logo=target)
![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target)
![Status](https://img.shields.io/badge/Status-Complete-00C853?style=for-the-badge)

</div>

# $\Huge\color{#0D47A1}{\textsf{Phase 0.3 — Core AI Constructs}}$

> [!NOTE]
> **The three universal building blocks every AI program uses: counting and budgeting tokens (`0.3.1`), turning text into embedding vectors (`0.3.2`), and calling LLM APIs (`0.3.3`)—capped by a Token-Aware PDF Document Splitter (`0.3 Milestone`).** Builds directly on [Phase 0.2 — PyTorch](../Phase%200.2%20-%20PyTorch/README.md) and unlocks all of [Phase 1 — AI API Mechanics](../../Phase%201%20-%20AI%20API%20Mechanics/README.md).
>
> $\color{#00C853}\blacktriangleright$ New AI word? $\to$ **[AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md)** · [← Back to Phase 0 Index](../README.md)

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{How to Navigate Phase 0.3 (Core 80/20 vs. Architect vs. Reference)}}$
> * $\color{#00C853}\blacktriangleright$ **🟢 Core Track (Master First):** Counting tokens with `tiktoken`, context-window & 3–5× output cost math, Cosine vs. Euclidean + normalized dot shortcut, `text-embedding-3` & `BGE`, `messages` + `temperature=0`, OpenAI/Anthropic/Azure SDK differences, `stream=True` delta chunks, single-turn tool JSON schemas, and the 2-Stage PDF Splitter.
> * $\color{#FFB300}\blacktriangleright$ **🟡 Architect Track:** `AutoTokenizer` multi-provider token checks, **`E5` / `Nomic` mandatory prefix rules**, Matryoshka dimension-vs-storage math, and `top_p` tuning.
> * $\color{#757575}\blacktriangleright$ **⚪ Reference Only:** BPE / WordPiece / SentencePiece dictionary mechanics and `top_k` sampling.

---

![Learning Path](https://img.shields.io/badge/DEPENDENCY-LEARNING%20PATH-0D47A1?style=for-the-badge)

```mermaid
flowchart LR
    P02["0.2 Milestone<br/>10K Embedding Engine<br/>(Truncation Warning!)"] --> E1["0.3.1<br/>Tokenomics<br/>tiktoken & Cost Math"]
    E1 --> E2["0.3.2<br/>Embedding Vectors<br/>Cosine, Families & RAM"]
    E2 --> E3["0.3.3<br/>LLM API Fundamentals<br/>SDKs, Stream & Tools"]
    E3 --> M["0.3 Milestone<br/>Token-Aware PDF<br/>Document Splitter"]
    M --> P1["Phase 1<br/>AI API Mechanics<br/>(FastAPI & Routers)"]

    style P02 fill:#ECEFF1,stroke:#455A64,color:#263238
    style E1 fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style E2 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style E3 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style M fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C
    style P1 fill:#FFF8E1,stroke:#F57F17,color:#E65100
```

---

![Curriculum Syllabus](https://img.shields.io/badge/CURRICULUM-SYLLABUS%20ROADMAP-0D47A1?style=for-the-badge)

### $\Large\color{#1565C0}{\textsf{Curriculum Roadmap (4 Continuous Episodes)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Episode}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#00695C}\textsf{\textbf{Core Concepts and Silent Traps Covered}}$ |
| :---: | :--- | :---: | :--- |
| **0.3.1** | [Tokenomics: How AI Reads, Counts and Bills Text](0.3.1%20Tokenomics.md) | `🟢 Core` | BPE / WordPiece / SentencePiece, `tiktoken` + HF tokenizers, code/JSON token-inflation trap, input vs. 3–5× output cost math, output-token budget squeeze. |
| **0.3.2** | [Embedding Vectors: Meaning Space, Distance and Families](0.3.2%20Embedding%20Vectors.md) | `🟢 Core` | 384D–3072D intuition & RAM math, Cosine vs. Euclidean length-bias proof, normalized dot shortcut, `text-embedding-3` / `BGE` / `E5` / `Nomic` (+ prefix traps!), Matryoshka `dimensions=`. |
| **0.3.3** | [LLM API Fundamentals: Messages, Dials, Streaming and Tools](0.3.3%20LLM%20API%20Fundamentals.md) | `🟢 Core` | Stateless `messages` memory, `temperature`/`top_p`/`top_k`/`max_tokens`, OpenAI + Anthropic + Azure OpenAI side-by-side, live `stream=True` delta loop, tool-calling JSON Schema (`None` content trap). |
| **0.3 M** | [Milestone: Token-Aware PDF Document Splitter](0.3.4%20Milestone%20-%20Document%20Splitter.md) | `🟢 Core` | 2-Stage build — Stage A (~35 lines): `tiktoken` text splitter; Stage B: `pymupdf` PDF reader, sliding overlap, scanned-page warning, and context-window overflow guard. |

---

### $\Large\color{#1565C0}{\textsf{Study Checklist}}$

- [ ] [0.3.1 Tokenomics — How AI Reads, Counts and Bills Text](0.3.1%20Tokenomics.md)
- [ ] [0.3.2 Embedding Vectors — Meaning Space, Distance and Families](0.3.2%20Embedding%20Vectors.md)
- [ ] [0.3.3 LLM API Fundamentals — Messages, Dials, Streaming and Tools](0.3.3%20LLM%20API%20Fundamentals.md)
- [ ] [0.3 Milestone — Token-Aware PDF Document Splitter](0.3.4%20Milestone%20-%20Document%20Splitter.md)

---

![Completion Check](https://img.shields.io/badge/CHECKPOINT-PHASE%200.3%20MASTERY%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## ✅ $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Completion Check — Answer All 6 Without Notes}}$

1. How do **BPE**, **WordPiece**, and **SentencePiece** differ visually—and why do word-count estimates fail badly on **JSON, Python code, and numbers**? (`0.3.1`)
2. Why does **Cosine Similarity** beat **Euclidean distance** for text search, and what makes the **normalized dot product (`u @ v`)** identical to Cosine? (`0.3.2`)
3. What silent mistake breaks retrieval when using **`E5`** or **`Nomic`** embedding models—and what is the storage/accuracy trade-off of **Matryoshka `dimensions=`**? (`0.3.2`)
4. What **three differences** change in code when switching a chat call from **OpenAI** to **Anthropic Claude** (and what changes for **Azure OpenAI**)? (`0.3.3`)
5. Why does `stream=True` require checking for **`None` delta chunks**, and why is `msg.content` equal to **`None`** when an LLM triggers a **tool call**? (`0.3.3`)
6. Why must a RAG document splitter add **token overlap** across consecutive chunks—and why must `overlap_tokens` stay strictly smaller than `max_tokens`? (`0.3 Milestone`)

> ➡️ Pass all 6 and **all of Phase 0 is complete!** Continue to **[Phase 1 — AI API Mechanics →](../../Phase%201%20-%20AI%20API%20Mechanics/README.md)**.
