# $\Huge\color{#0D47A1}{\textsf{04 — Contextual Compression (Optional Awareness)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-OPTIONAL%20%E2%80%94%20AWARENESS-757575?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Track-Principal%20%2F%20Cost%20Optimization-00838F?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.3** · **Lesson 4 of 6** · [← 03 Cross-Encoder Reranking](03%20Cross-Encoder%20Reranking.md) · [Phase 2 Index](../README.md) · [Next: 05 GraphRAG (Optional) →](05%20GraphRAG.md)

> [!NOTE]
> ### ⚪ $\color{#0D47A1}{\textsf{Fast Track vs. Full Track — Optional Awareness Lesson}}$
> At Lead/Architect level, **know what `LLMLingua-2`, extractive compression, and `LongContextReorder` solve** — and skip deploying heavy compression models until an already-built RAG system genuinely hits token-cost or context-length ceilings! *(Tip: `LongContextReorder` below is only 8 lines of pure Python and costs `$0.00` — worth keeping in your toolkit immediately!)*

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** After Lesson 03, your Cross-Encoder Reranker hands you the exact top-5 chunks. Yet on verbose legal contracts, long parent chunks (`800` tokens each), or dense regulatory manuals, those 5 chunks can still total **`4,000+` tokens** where **`70%` is boilerplate filler** wrapped around the `2` sentences that actually answer the question! That filler burns input tokens on every call and feeds **Lost-in-the-Middle** (Module `1.3`), where LLMs pay peak attention to the start and end of context while overlooking facts buried in the middle.
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Module 1.3 (Context Window Engineering):** The Lost-in-the-Middle U-curve.
  * **Lesson 2.3.03 (Cross-Encoder Reranking):** Starting with an already-ranked top-`k` shortlist (plus Cohere Rerank 5 Context Focus).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Token-bill reduction on bloated RAG prompts and zero-cost position ordering (`LongContextReorder`) before handing chunks to your LLM.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Contextual\ Compression}$ | Shrinking retrieved chunks down to strictly the query-relevant sentences or high-information tokens *before* sending them to the LLM. |
| $\color{#0D47A1}\mathbf{Extractive\ Compression}$ | Scoring sentences (or spans) inside each retrieved chunk and discarding irrelevant filler sentences verbatim. |
| $\color{#0D47A1}\mathbf{LLMLingua\text{-}2}$ | A fast Microsoft Research token classifier that drops predictable low-value filler words, shrinking prompts **`3–5×`** with minimal meaning loss. |
| $\color{#0D47A1}\mathbf{LongContextReorder}$ | A `$0`, `0 ms` trick that rearranges ranked chunks (`[1, 2, 3, 4, 5] → [1, 3, 5, 4, 2]`) so the highest-scoring chunks sit at the **start and end** — dodging Lost-in-the-Middle! |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Instead of dropping five thick 4-page contract appendices onto your CEO's desk, a sharp analyst grabs a **yellow highlighter**, cuts out only the **4 exact paragraphs that answer the question**, and pins the two most important paragraphs to the **very first page** and **very last page** of the memo!

* **Highlighting** = **Contextual Compression** (same facts, `3–5×` fewer tokens to read and pay for).
* **Pinning best facts to start and end** = **`LongContextReorder`** (beats Lost-in-the-Middle for `$0.00`).

```mermaid
flowchart LR
    IN["📋 <b>Reranked Top-5 Chunks</b><br/><code>Ranked Best → Worst: [#1, #2, #3, #4, #5]</code>"]

    subgraph REORDER["⚡ Zero-Cost Trick: LongContextReorder (Beats Lost-in-the-Middle U-Curve!)"]
        direction LR
        P1["🔥 <b>Slot 1 (Peak Attn)</b><br/><code>Chunk #1 (Best!)</code>"]
        P2["😐 <b>Slot 2</b><br/><code>Chunk #3</code>"]
        P3["💤 <b>Middle Dip (Lowest Attn)</b><br/><code>Chunk #5 (Weakest)</code>"]
        P4["😐 <b>Slot 4</b><br/><code>Chunk #4</code>"]
        P5["🔥 <b>Slot 5 (Peak Attn)</b><br/><code>Chunk #2 (2nd Best!)</code>"]
        P1 --- P2 --- P3 --- P4 --- P5
    end

    IN --> REORDER

    style IN fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style P1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style P2 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style P3 fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#37474F
    style P4 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style P5 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Retrieval finds the right chunks; compression trims them to the right tokens/sentences; `LongContextReorder` places your strongest chunks at the edges where LLM attention peaks!**

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works (3 Core Techniques)}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 Technique 1 —}}$ `LongContextReorder` $\color{#BF360C}{\textsf{(Zero-Cost Lost-in-the-Middle Mitigation)}}$

Whenever you feed `5+` reranked chunks into `<retrieved_context>`, place Rank #1 first, Rank #2 last, Rank #3 second, Rank #4 second-to-last, and tuck your weakest chunk cleanly in the low-attention center!

```python
# 🟢 FREE WIN (0 ms, $0.00): Place highest-scoring reranked chunks at start & end of prompt!
def long_context_reorder(ranked_chunks: list[dict]) -> list[dict]:
    """Reorder [1, 2, 3, 4, 5] -> [1, 3, 5, 4, 2] to counter Lost-in-the-Middle attention dip."""
    left, right = [], []
    for idx, chunk in enumerate(ranked_chunks):
        if idx % 2 == 0:
            left.append(chunk)    # #1, #3, #5 go left-to-middle
        else:
            right.append(chunk)   # #2, #4 go right-to-middle (reversed at the end!)
    return left + list(reversed(right))


# Quick trace: [c1, c2, c3, c4, c5] -> [c1, c3, c5, c4, c2]  (#1 first, #2 last!)
```

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Technique 2 — Token-Level Compression With}}$ `LLMLingua-2` $\color{#BF360C}{\textsf{(3–5× Shrink)}}$

```python
# pip install llmlingua   (Illustrative awareness snippet — runs a small local encoder!)
from llmlingua import PromptCompressor

compressor = PromptCompressor(
    model_name="microsoft/llmlingua-2-xlm-roberta-large-meetingbank",
    use_llmlingua2=True,
)

result = compressor.compress_prompt(
    context=[chunk["text"] for chunk in top_chunks],
    rate=0.45,  # Keep ~45% of tokens (~2.2x compression; conservative to protect accuracy!)
    # CRITICAL SAFETY GUARD: never drop negations, punctuation, or currency symbols!
    force_tokens=["not", "no", "never", "except", "unless", "%", "$", "\n", "."],
)
compressed_context = result["compressed_prompt"]
```

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Technique 3 — Extractive Sentence / Span Compression}}$

* **Modern Shortcut (Cohere Rerank 5 Context Focus):** Instead of deploying a separate compression model, modern rerankers like Cohere Rerank 5 can return exact **`relevant_spans`** right inside the Lesson `2.3.03` rerank call — giving you reranking + extractive compression in **one** hop!
* **Sentence-Level Extraction:** Split each retrieved chunk into sentences, keep only sentences scoring above a similarity threshold against the query (in legacy LangChain, `ContextualCompressionRetriever` — now inside `langchain-classic` — wrapped a base retriever with an `EmbeddingsFilter` or LLM extractor).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why}}$ `LLMLingua-2` $\color{#0D47A1}{\textsf{Is Much Faster Than}}$ `LLMLingua-1`
> `LLMLingua-1` ran a slow autoregressive causal LLM to calculate word-by-word "perplexity" (surprise). **`LLMLingua-2`** replaced it with a tiny, fast **bidirectional encoder token classifier** (like XLM-RoBERTa) that labels every token *"keep"* or *"drop"* in **one single parallel forward pass** — cutting compression latency `3–6×` while preserving faithfulness better!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* **Use `LongContextReorder` freely** whenever feeding `5–10` reranked chunks (`0 ms`, `$0`, pure upside).
* **Defer `LLMLingua-2` until proven necessary:** Only add token compression when your live RAG telemetry shows large retrieved contexts (`> 3,000–5,000` tokens/query) driving high LLM input bills — and always benchmark `Faithfulness` (Phase `4.1`) before and after!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Phase 4 (`4.1` and `4.4`):** Measuring whether compression harms `RAGAS Faithfulness` AND comparing token compression against **Prompt Caching** and **Semantic Caching** (which often save far more money with zero risk of dropping negations!).

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Situation}}$ | $\color{#0D47A1}\textsf{\textbf{Recommended Action}}$ |
| :--- | :--- |
| Feeding `5–10` reranked chunks to an LLM | ✅ Apply **`LongContextReorder`** (`$0`, `0 ms`) |
| Verbose `4,000–12,000` token contexts driving high LLM bills | ✅ Test **`LLMLingua-2`** (`rate=0.4–0.5`, protect negations!) or Rerank 5 Context Focus |
| Tight `5 × 300`-token reranked chunks (`~1,500` tokens total) | 🚫 **Skip `LLMLingua-2`** — adds latency/RAM for minimal token savings |
| Legal / medical text where one dropped `"NOT"` causes liability | 🚫 **Avoid aggressive token deletion** — use extractive sentence compression instead |

---

![Errors](https://img.shields.io/badge/DEBUGGING-SILENT%20PRODUCTION%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Silent Production Traps}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Over-Compression Deleting Negations or Numbers!}}$
> Cranking `LLMLingua-2` down to `rate=0.2` (`5×` shrink) can turn `"Contractors are NOT eligible for paid leave"` into `"Contractors eligible paid leave"` — flipping the exact legal truth with zero runtime errors! Always protect negation/unit words via `force_tokens=[...]` and audit with `RAGAS Faithfulness` (Phase `4.1`).

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 2 — Paying 300 ms Latency to Compress Already-Small Contexts}}$
> Adding a local compressor onto a tight `1,200`-token top-5 context saves fractions of a cent while burning `200–400 ms` of latency and `1+ GB` of container RAM. Fix chunking (`2.1.03`) and reranking (`2.3.03`) first!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
LOST-IN-THE-MIDDLE FIX:   LongContextReorder([1, 2, 3, 4, 5]) -> [1, 3, 5, 4, 2]  ($0, 0 ms!)
TOKEN COMPRESSION:        LLMLingua-2 (use_llmlingua2=True, rate=0.45, force_tokens=["not","no","except","%","$"])
SPAN EXTRACTION:          Extractive sentence filter OR Cohere Rerank 5 Context Focus (relevant_spans)
ARCHITECT RULE:           Fix chunking + hybrid + rerank FIRST -> add compression ONLY on bloated contexts!
```

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question:** Your Hybrid + Rerank RAG returns `5` crisp `300`-token chunks (`1,500` tokens total). A teammate wants to deploy `LLMLingua-2` at `rate=0.25` to save tokens, **and** notices the LLM occasionally misses details sitting in Chunk #3. Should you add `LLMLingua-2` here, and what **zero-cost** trick improves Chunk #2/#3 attention immediately?

<details>
<summary><b>🔍 Click to Reveal the Answer and Architectural Fix</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Should You Add}}$ `LLMLingua-2` $\color{#1565C0}{\textsf{Here?}}$
* **No — skip `LLMLingua-2` here!** At `1,500` total tokens, compression adds `200–400 ms` latency, container RAM, and real risk of silently dropping negations (`"NOT"`) or numbers at aggressive `rate=0.25` for tiny dollar savings.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{The Zero-Cost Fix for Attention Dips:}}$
* Apply **`LongContextReorder`** (`[1, 2, 3, 4, 5] → [1, 3, 5, 4, 2]`): places your two strongest reranked chunks at the **very beginning and very end** of `<retrieved_context>` where transformer attention peaks, burying the weakest chunk (`#5`) in the middle — costing **`$0.00` and `0 ms`**!

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{What's Next?}}$
Standard chunk retrieval — even Hybrid + Reranked + Compressed — still hits one fascinating wall: what if the answer **does not sit inside any single chunk**, because you have to connect 4 clues scattered across 4 different documents (or summarize themes across 1,000 incident reports)? Let's take one crisp **`[OPTIONAL — ARCHITECT AWARENESS]`** tour of **GraphRAG**!

Continue to **[05 — GraphRAG (Optional Architect Awareness) →](05%20GraphRAG.md)**.

</details>
