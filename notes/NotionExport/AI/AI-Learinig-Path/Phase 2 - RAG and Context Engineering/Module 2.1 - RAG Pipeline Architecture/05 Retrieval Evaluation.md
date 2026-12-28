# $\Huge\color{#0D47A1}{\textsf{05 — Retrieval Evaluation}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-ARCHITECT%20BONUS-FFB300?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Eval%20Driven%20RAG-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.1** · **Lesson 5 of 6** · [← 04 Embedding Model Selection](04%20Embedding%20Model%20Selection.md) · [Phase 2 Index](../README.md) · [Next: 06 Milestone — Enterprise Document Q&A →](06%20Milestone%20-%20Enterprise%20Document%20Q%26A.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** Across Lessons 02–04, you made big engineering bets: switching PDF parsers, tuning `chunk_size` and overlap, adding contextual headers, and testing Matryoshka dimensions (`1536D → 512D`). Now you ask 3 sample questions and the answers *"feel better."* Did quality actually improve across 1,000 real user queries — or did you just get lucky on 3 cherry-picked prompts while quietly breaking 200 others? **"Vibe-based RAG"** is not engineering. **Retrieval evaluation** replaces gut feel with fast, repeatable **numbers**.
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Module 0.0 (Conceptual Foundations):** Intuition for precision vs. recall.
  * **Lessons 01–04 (Ingestion, Chunking, Embeddings):** Every knob you just learned (`chunk_size`, `overlap`, `3-small` vs. `3-large`, `dimensions=`) now gets judged strictly by numbers.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Scientifically proving your chunking upgrade in **Lesson 06 (Module 2.1 Milestone)**, verifying HNSW `ef_search` recall in **Module 2.2**, proving Hybrid + Reranking beats pure vector search in **Module 2.3**, and plugging into full **Phase 4 LLMOps CI/CD (`RAGAS` and `DeepEval`)**.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why Care as an AI Engineer / Architect?}}$** Industry hiring data calls **evaluation design "the hardest skill to fake"** in Lead and Architect interviews. Knowing how to **decouple Retrieval bugs from Generation bugs** — and automate retrieval regression gates in `pytest` — immediately separates a senior AI Architect from a prompt tinkerer.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Ground\ Truth\ (Golden\ Set)}$ | Your fixed answer key: a list of real or synthetic test questions paired with the exact **document page / evidence span** that contains the answer. |
| $\color{#0D47A1}\mathbf{Recall@K}$ | Out of **all** relevant facts in your library, what fraction appeared anywhere inside the top-`k` retrieved results? |
| $\color{#0D47A1}\mathbf{Precision@K}$ | Out of the `k` chunks you handed the LLM, what fraction were actually useful (vs. distracting noise)? |
| $\color{#0D47A1}\mathbf{Hit\ Rate@K}$ | A simple `1.0` / `0.0` check per query: did **at least one** relevant chunk make it into the top-`k`? |
| $\color{#0D47A1}\mathbf{MRR}$ | **Mean Reciprocal Rank** — measures how close to **Rank #1** the first relevant result appeared (`1st = 1.0`, `2nd = 0.5`, `3rd = 0.33`). |
| $\color{#0D47A1}\mathbf{NDCG@K}$ | **Normalized Discounted Cumulative Gain** — scores ranking quality when relevance is **graded** (`0 = wrong`, `1 = partial`, `2 = exact`) and top slots count more. |
| $\color{#0D47A1}\mathbf{Synthetic\ QA\ Dataset}$ | A starter evaluation set created by asking an LLM to write realistic user questions grounded in sampled passages from your own corpus. |
| $\color{#0D47A1}\mathbf{Retrieval\ Regression\ Test}$ | An automated `pytest` check in CI that fails the pull request whenever a chunking, embedding, or data update drops `Recall@5` below your threshold. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Imagine you are auditing fishing nets in a pond where you **already tagged the 4 prize salmon** (your ground truth). Every time you drag a net (`top-k` search), you score the haul in four ways:

* **Recall@5:** Of the `4` tagged salmon swimming in the pond, how many ended up in your 5-slot net?
* **Precision@5:** Of the `5` items pulled into your net, how many were tagged salmon vs. old boots and weeds (noise)?
* **MRR:** When you dump the net out in order, how close to the **very top** was the first salmon?
* **NDCG@5:** If some fish are **gold-medal salmon (`grade=2`)** and others are **silver trout (`grade=1`)**, did your net put the gold salmon at slots #1–#2 instead of slot #5?

Now picture a separate kitchen step (**Generation**): even if your net delivered pristine gold salmon, a sloppy chef (a weak prompt) can still burn dinner! You **never** blame the chef until you verify the net actually caught the fish.

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **RAG fails in two completely separate halves: Retrieval (finding the facts) and Generation (writing the answer).** Always measure **Retrieval first** — because if the right passage never enters the prompt, no prompt tweak on Earth can make the LLM answer accurately.

```mermaid
flowchart TD
    BAD["❌ <b>User Reports Bad RAG Answer</b>"]
    CHECK{"🔎 <b>Check Retrieval First!<br/>Is Recall@5 High (&gt;= 0.85)?</b>"}

    RET["🔴 <b>RETRIEVAL BUG</b><br/><code>Right chunk NEVER entered prompt!</code><br/>Fix: Ingestion (02) · Chunking (03)<br/>Embeddings (04) · Hybrid + Rerank (2.3)"]
    PREC{"🎯 <b>Is MRR / Precision@5 High?</b>"}
    NOISE["🟠 <b>RANKING / NOISE BUG</b><br/><code>Right chunk buried at rank #12!</code><br/>Fix: Cross-Encoder Reranking (2.3.03)<br/>or Smaller Top-k"]
    GEN["🟣 <b>GENERATION BUG</b><br/><code>Right chunk WAS in top-3!</code><br/>Fix: Grounding Prompt · XML Tags<br/>Stronger Chat Model · RAGAS Faithfulness (4.1)"]

    BAD --> CHECK
    CHECK -- "No (Recall Low)" --> RET
    CHECK -- "Yes (Recall High)" --> PREC
    PREC -- "No (Buried / Noisy)" --> NOISE
    PREC -- "Yes (Clean Top-3)" --> GEN

    style BAD fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    style CHECK fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style RET fill:#FFEBEE,stroke:#D32F2F,stroke-width:2px,color:#B71C1C
    style PREC fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style NOISE fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style GEN fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 The Old / Painful Way vs. Eval-Driven RAG}}$

```diff
- ❌ FRAGILE ("Vibe-Based RAG"):
-    • Ask 3 favorite questions manually, eyeball the answers, ship to production.
-    • Tweak system prompts for 2 weeks while the real bug is Recall@5 = 0.52.
-    • Or compare Chunker A vs. Chunker B using auto-incremented chunk IDs (mathematically broken!).

+ ✅ PRODUCTION (Eval-Driven RAG):
+    • Build a 100–200 query Golden Set anchored to (source, page, evidence_span) — NEVER chunk IDs!
+    • Measure Recall@5, MRR, and NDCG@5 in < 2 seconds with pure deterministic math ($0 LLM calls!).
+    • Change ONE lever at a time -> keep it ONLY if metrics rise -> lock threshold in pytest CI!
```

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (Daily RAG Engineering):** **`Recall@5` / `Recall@10`** (can we even find the answer?), **`MRR`** (is it near Rank #1?), leak-free **page/span-anchored ground truth**, and an automated `pytest` CI regression gate.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Search Quality Tuning):** **`Precision@K`** (when top-k noise hurts generation or token cost) and **`NDCG@K`** (when you have graded relevance scores `0 / 1 / 2` and tune rerankers in Module 2.3).
> * $\color{#757575}\blacktriangleright$ **Reference / Deferred to Phase 4:** Full LLM-as-a-Judge generation suites (`RAGAS` `Faithfulness` / `Answer Relevancy` and `DeepEval` `GEval`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Hand-Traced 5-Result Example (Compute Every Metric by Hand First!)}}$

Suppose your knowledge base contains **2 relevant pages** for a question — **Page 14** (`grade = 2`, exact primary answer) and **Page 29** (`grade = 1`, helpful supporting detail). Your retriever returns this top-5 list:

| $\color{#4A148C}\textsf{\textbf{Rank}}$ | $\color{#0D47A1}\textsf{\textbf{Retrieved Page}}$ | $\color{#00695C}\textsf{\textbf{Relevant?}}$ | $\color{#BF360C}\textsf{\textbf{Graded Score}}$ | $\color{#1B5E20}\textsf{\textbf{Discount}}$ $\log_{2}(\text{rank}+1)$ |
| :---: | :---: | :---: | :---: | :---: |
| **1** | `p.03` | ❌ No | `0` | `1.000` |
| **2** | **`p.14`** | ✅ **Yes (Primary!)** | **`2`** | `1.585` |
| **3** | `p.09` | ❌ No | `0` | `2.000` |
| **4** | `p.41` | ❌ No | `0` | `2.322` |
| **5** | **`p.29`** | ✅ **Yes (Supporting)** | **`1`** | `2.585` |

Watch how crisp the math is for this single query:
* **Recall@5:** Found `2` out of `2` relevant pages → `2 / 2` = **`1.00`** (all needed facts entered the net!).
* **Precision@5:** `2` relevant items out of `5` slots → `2 / 5` = **`0.40`** (`60%` of slots were noise).
* **Hit Rate@5:** At least one relevant page appeared → **`1.00`**.
* **Reciprocal Rank (RR):** First relevant hit landed at **Rank #2** → `1 / 2` = **`0.50`** (putting `p.14` at Rank #1 would jump this to `1.00`!).
* **NDCG@5:**
  * Actual DCG = `0/1.0 + 2/1.585 + 0/2.0 + 0/2.322 + 1/2.585` = `1.262 + 0.387` = **`1.649`**.
  * Ideal DCG (putting grade `2` at Rank #1 and grade `1` at Rank #2) = `2/1.0 + 1/1.585` = **`2.631`**.
  * **NDCG@5** = `1.649 / 2.631` = **`0.627`** (tells you immediately there is big upside in adding a **Cross-Encoder Reranker** in Module 2.3!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Complete Python Metric Suite (Recall@K, Precision@K, Hit Rate, MRR and NDCG@K)}}$

Every metric below works cleanly over **any** stable document identifier (e.g., `(source, page)` tuples or matched evidence flags) — zero external libraries required:

```python
# 🟢 CORE: Zero-dependency retrieval evaluation metrics (fast, deterministic, $0 API cost!)
import math
from typing import Hashable


def recall_at_k(retrieved: list[Hashable], relevant: set[Hashable], k: int) -> float:
    """Fraction of all relevant items captured inside the top-k results."""
    if not relevant:
        return 0.0
    hits = set(retrieved[:k]) & relevant
    return len(hits) / len(relevant)


def precision_at_k(retrieved: list[Hashable], relevant: set[Hashable], k: int) -> float:
    """Fraction of the top-k slots that are actually relevant (measures noise)."""
    if k <= 0:
        return 0.0
    top_k = retrieved[:k]
    hits = sum(1 for item in top_k if item in relevant)
    return hits / k


def hit_rate_at_k(retrieved: list[Hashable], relevant: set[Hashable], k: int) -> float:
    """1.0 if at least one relevant item appears in top-k, else 0.0."""
    return 1.0 if (set(retrieved[:k]) & relevant) else 0.0


def reciprocal_rank(retrieved: list[Hashable], relevant: set[Hashable]) -> float:
    """1 / rank of the FIRST relevant item (1.0 if #1, 0.5 if #2, 0.0 if absent)."""
    for rank, item in enumerate(retrieved, start=1):
        if item in relevant:
            return 1.0 / rank
    return 0.0


def ndcg_at_k(retrieved: list[Hashable], relevance_grades: dict[Hashable, float], k: int) -> float:
    """Normalized Discounted Cumulative Gain for graded relevance (e.g., 0, 1, 2)."""
    def _dcg(scores: list[float]) -> float:
        return sum(rel / math.log2(rank + 1) for rank, rel in enumerate(scores[:k], start=1))

    # Deduplicate retrieved items in rank order so 2 chunks from the same page cannot push NDCG > 1.0!
    seen: set[Hashable] = set()
    unique_top_k: list[Hashable] = []
    for item in retrieved[:k]:
        if item not in seen:
            seen.add(item)
            unique_top_k.append(item)

    actual_scores = [relevance_grades.get(item, 0.0) for item in unique_top_k]
    ideal_scores = sorted(relevance_grades.values(), reverse=True)[:k]
    idcg = _dcg(ideal_scores)
    return _dcg(actual_scores) / idcg if idcg > 0 else 0.0


# --- Verify against our exact hand-traced example from Section 2.2! ---
if __name__ == "__main__":
    retrieved_pages = ["p.03", "p.14", "p.09", "p.41", "p.29"]
    relevant_pages = {"p.14", "p.29"}
    grades = {"p.14": 2.0, "p.29": 1.0}

    print(f"Recall@5:    {recall_at_k(retrieved_pages, relevant_pages, k=5):.3f}")     # 1.000
    print(f"Precision@5: {precision_at_k(retrieved_pages, relevant_pages, k=5):.3f}")  # 0.400
    print(f"Hit Rate@5:  {hit_rate_at_k(retrieved_pages, relevant_pages, k=5):.3f}")   # 1.000
    print(f"RR (MRR):    {reciprocal_rank(retrieved_pages, relevant_pages):.3f}")      # 0.500
    print(f"NDCG@5:      {ndcg_at_k(retrieved_pages, grades, k=5):.3f}")               # 0.627
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Mini-Reference Breakdown of Each Metric}}$

* **1. `Recall@K` (`🟢 Core`):**
  * **Formula:** $|\text{Top-}k \cap \text{Relevant}| \div |\text{Relevant}|$.
  * **✅ Use when:** Always! Track **`Recall@5`** (what enters the LLM) and **`Recall@50`** (what enters a Module 2.3 Reranker).
  * **🚫 Avoid using alone → pair with `MRR`:** When you only show the top `1–2` results or care strongly about rank order.
  * **⚠️ Gotcha:** Setting `k = 50` makes `Recall@50` look great (`0.98`), yet says nothing about whether the answer sits at Rank #48!
* **2. `MRR` (`🟢 Core`):**
  * **Formula:** Average of $1 \div \text{rank}$ of the *first* relevant hit across all test queries.
  * **✅ Use when:** Rank position matters (almost all RAG systems where the top `1–3` chunks carry the highest attention weight).
  * **🚫 Avoid when → use `Recall@K` or `NDCG@K`:** Questions require finding **3 separate facts** spread across 3 chunks (`MRR` only looks at the *first* hit!).
  * **⚠️ Gotcha:** Ignores everything after the first relevant hit.
* **3. `Precision@K` (`🟡 Occasional`):**
  * **Formula:** $|\text{Top-}k \cap \text{Relevant}| \div k$.
  * **✅ Use when:** Irrelevant chunks inside top-`k` are confusing the LLM or inflating token bills — especially when benchmarking **Cross-Encoder Reranking** (`2.3.06`).
  * **🚫 Avoid when → use `Recall@K`:** A query only has `1` relevant chunk in the whole corpus (here the **maximum possible `Precision@5` is `0.20`**, which tricks beginners into thinking retrieval is terrible!).
  * **⚠️ Gotcha:** Always remember the `1 / k` ceiling when only 1 chunk is relevant!
* **4. `NDCG@K` (`🟡 Occasional`):**
  * **Formula:** $\text{DCG}@k \div \text{Ideal DCG}@k$, where each hit is discounted by $\log_{2}(\text{rank} + 1)$.
  * **✅ Use when:** Search-quality tuning with **graded relevance** (`0 = wrong`, `1 = partial`, `2 = exact`) across multiple relevant docs.
  * **🚫 Avoid when → use `Recall@K` + `MRR`:** Early RAG iterations with simple binary yes/no labels.
  * **⚠️ Gotcha:** Needs graded human or judge labels (`0/1/2`), which take more effort to curate.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4 Leak-Free Synthetic QA Dataset Generation (Never Anchor to Chunk IDs!)}}$

You rarely start a project with 200 human-labeled test questions. The fastest way to build a Golden Set is **synthetic QA generation** — with two critical rules that avoid leaking or cheating:

1. **Anchor ground truth to invariant document coordinates** (`source`, `page`, AND a short verbatim `evidence_span` copied from the source text) — **NEVER** to auto-incremented `chunk_id` integers! That way, you can compare `chunk_size=1000` vs. `chunk_size=350` vs. Parent-Child fairly against the exact same Golden Set.
2. **Force realistic paraphrasing:** Tell the generator to avoid copying rare keywords verbatim so the test mirrors real human users!

```python
# pip install openai pydantic python-dotenv
# 🟢 CORE: Leak-free synthetic QA generator anchored to (source, page, evidence_span)
import asyncio
import json
import os
from dotenv import load_dotenv
from openai import AsyncOpenAI
from pydantic import BaseModel

load_dotenv()
CHAT_MODEL = os.getenv("CHAT_MODEL", "gpt-6-luna")
client = AsyncOpenAI()


class GoldenQAItem(BaseModel):
    """Chunker-independent ground truth — survives any re-chunking experiment!"""
    question: str
    expected_source: str
    expected_page: int
    evidence_span: str  # Short verbatim phrase (8–15 words) that proves the right chunk was retrieved


async def generate_qa_for_page(source: str, page: int, page_text: str) -> GoldenQAItem:
    """Draft ONE realistic paraphrased user question anchored to page + evidence span."""
    prompt = (
        "Read the excerpt below and write ONE realistic question a busy employee would ask "
        "that is strictly answerable from this excerpt.\n"
        "RULES:\n"
        "1. Paraphrase naturally — do NOT copy rare phrases verbatim from the text.\n"
        "2. Return JSON with keys: 'question' and 'evidence_span' (an exact 8-to-15-word "
        "verbatim quote from the excerpt that contains the answer).\n\n"
        f"<excerpt>\n{page_text[:2500]}\n</excerpt>"
    )
    resp = await client.responses.create(
        model=CHAT_MODEL,
        input=prompt,
        text={"format": {"type": "json_object"}},
    )
    data = json.loads(resp.output_text)
    return GoldenQAItem(
        question=data["question"],
        expected_source=source,
        expected_page=page,
        evidence_span=data["evidence_span"],
    )


def chunk_matches_ground_truth(chunk: dict, golden: GoldenQAItem) -> bool:
    """Chunker-agnostic relevance check: matches source + page AND contains the evidence span!"""
    same_page = (chunk["source"] == golden.expected_source) and (chunk["page"] == golden.expected_page)
    has_fact = golden.evidence_span.lower() in chunk["text"].lower()
    return same_page and has_fact
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Why This Pattern Works Across Every Experiment}}$
* $\color{#0288D1}\blacktriangleright$ **Zero Chunk-ID Leakage:** Whether Chunker A splits Page 14 into 1 big chunk or Chunker B splits Page 14 into 4 small chunks, `chunk_matches_ground_truth(...)` checks whether the retrieved chunk actually came from Page 14 **and** contains the verbatim `evidence_span`!
* $\color{#0288D1}\blacktriangleright$ **Human Spot-Check Rule:** Always sample **20–30%** of generated questions by hand, delete vague or trick questions, and commit the frozen `golden_qa.jsonl` file into Git!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Retrieval Regression Testing in}}$ `pytest` $\color{#BF360C}{\textsf{(Automated CI Gate)}}$

Treat retrieval accuracy just like unit tests: freeze `golden_qa.jsonl` in Git and fail any pull request that degrades `Recall@5` or `MRR`!

```python
# tests/test_retrieval_regression.py  — run with: pytest -q
import json
from pathlib import Path

GOLDEN_PATH = Path("evals/golden_qa.jsonl")
MIN_RECALL_AT_5 = 0.85
MIN_MRR = 0.70


def test_retrieval_meets_quality_slo(retriever):
    """Fail CI build if chunking, embedding, or data updates regress retrieval quality."""
    items = [json.loads(line) for line in GOLDEN_PATH.read_text(encoding="utf-8").splitlines() if line]
    recalls, mrrs = [], []

    for item in items:
        hits = retriever.search(item["question"], k=5)
        # Convert each retrieved chunk into boolean relevance via invariant page + span check
        matched_ranks = [
            rank for rank, c in enumerate(hits, start=1)
            if c["page"] == item["expected_page"] and item["evidence_span"].lower() in c["text"].lower()
        ]
        recalls.append(1.0 if matched_ranks else 0.0)
        mrrs.append(1.0 / matched_ranks[0] if matched_ranks else 0.0)

    mean_recall = sum(recalls) / len(recalls)
    mean_mrr = sum(mrrs) / len(mrrs)

    assert mean_recall >= MIN_RECALL_AT_5, f"Recall@5 dropped to {mean_recall:.3f} (min {MIN_RECALL_AT_5})"
    assert mean_mrr >= MIN_MRR, f"MRR dropped to {mean_mrr:.3f} (min {MIN_MRR})"
```

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Retrieval Eval Is Cheap and Deterministic}}$
> Unlike generation evaluation (which needs an LLM-as-a-Judge to read prose and grade hallucinations at real API cost and variance), **retrieval evaluation is pure deterministic set and rank arithmetic**. Once you freeze a 150-question `golden_qa.jsonl` file, running a full regression suite takes **milliseconds** and costs **`$0.00`** in LLM generation fees — making it ideal for running on every single commit in CI!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

The disciplined enterprise RAG iteration loop looks like this:
1. Build a `100–200` query **Golden Set** anchored to `(source, page, evidence_span)` and commit it to Git.
2. Measure baseline **`Recall@5`**, **`MRR`**, and **`Precision@5`**.
3. Change **ONE** variable (e.g., `chunk_size=1000 → 400`, add Contextual Headers, add BM25 + RRF, or add Cross-Encoder Rerank).
4. Re-run the exact same Golden Set — **ship the change ONLY if the numbers climb!**

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Bridge to Phase 4 — Retrieval Metrics vs. Generation Metrics (RAGAS / DeepEval)}}$

Retrieval metrics prove the right chunks entered the prompt. To also measure whether the LLM *read* them faithfully without inventing claims, **Phase 4.1** adds LLM-as-a-Judge suites (**`RAGAS`** and **`DeepEval`**) covering the **RAG Triad + Context Metrics**:

| $\color{#4A148C}\textsf{\textbf{Pipeline Half}}$ | $\color{#0D47A1}\textsf{\textbf{Phase 2 (Fast Math)}}$ | $\color{#00695C}\textsf{\textbf{Phase 4 (RAGAS / DeepEval)}}$ | $\color{#BF360C}\textsf{\textbf{What Low Score Means}}$ |
| :--- | :--- | :--- | :--- |
| **Retrieval Half** | `Recall@K`, `Hit Rate@K` | **Context Recall** | Missing relevant chunks — fix chunking, embedder, or hybrid search |
| **Retrieval Ranking** | `MRR`, `Precision@K`, `NDCG@K` | **Context Precision** | Right chunk buried under noise — add **Cross-Encoder Reranking** |
| **Generation Half** | *(Deferred to Phase 4)* | **Faithfulness** | LLM hallucinated facts not in the chunks — harden prompt / model |
| **Generation Half** | *(Deferred to Phase 4)* | **Answer Relevancy** | Answer dodged the user's question — fix prompt structure |

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Lesson 06 (`2.1.06`):** Running your first leak-free `Recall@5` before-and-after chunking benchmark end to end!
> * **Defer to Module 2.3 (`2.3.06`):** Benchmarking `Precision@5` and `MRR` before and after adding Hybrid Search + Cross-Encoder Reranking.
> * **Defer to Phase 4 (`4.1` and `4.2`):** Full hands-on `RAGAS` (`TestsetGenerator`, `Faithfulness`, `AnswerRelevancy`), `DeepEval` (`GEval`, `RedTeamer`), `LangSmith` trace experiments, and online shadow evaluation in GitHub Actions.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Metric}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Question It Answers}}$ | $\color{#BF360C}\textsf{\textbf{Pick When...}}$ |
| :--- | :---: | :--- | :--- |
| **`Recall@K`** | `🟢 Core (Daily)` | *"Did the needed facts enter top-`k`?"* | **Always** — your #1 RAG retrieval gate (`Recall@5` / `Recall@50`) |
| **`MRR`** | `🟢 Core (Daily)` | *"Is the best chunk right near Rank #1?"* | Almost always — pairs with `Recall@K` when feeding top `3–5` chunks |
| **`Precision@K`** | `🟡 Occasional` | *"How much junk is cluttering top-`k`?"* | Evaluating rerankers or cutting noisy context tokens (watch `1/k` cap!) |
| **`NDCG@K`** | `🟡 Occasional` | *"Are gold results ranked above silver results?"* | Graded relevance labels (`0/1/2`) and fine-grained search ranking |
| **`Hit Rate@K`** | `🟡 Occasional` | *"Did at least ONE useful chunk show up?"* | Simple executive KPI for single-fact FAQ bots |

---

![Misconceptions](https://img.shields.io/badge/MYTH%20BUSTERS-MISCONCEPTIONS%20%26%20SILENT%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🧠 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Misconceptions and Silent Production Traps}}$

### $\large\color{#880E4F}\blacktriangleright\space\color{#AD1457}{\textsf{Part A — Common Conceptual Misconceptions}}$

| $\color{#880E4F}\textsf{\textbf{Misconception}}$ | $\color{#BF360C}\textsf{\textbf{Why It Is Wrong}}$ | $\color{#1B5E20}\textsf{\textbf{The Right Mental Model}}$ |
| :--- | :--- | :--- |
| *"Just test 5 questions by eye."* | `5` samples have huge variance and blind spots. | Freeze `100–200` diverse queries and track average metrics. |
| *"High `Recall@5` guarantees accurate answers."* | The LLM can still ignore context or hallucinate. | `Recall@5` clears retrieval; measure `Faithfulness` (Phase 4) for generation. |
| *"Precision@5 = `0.20` means retrieval failed!"* | If only `1` chunk in the corpus is relevant, `1/5 = 0.20` is literally `100%` perfect! | Always interpret `Precision@K` relative to the number of relevant chunks per query. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Part B — Silent Production Failure Modes (Zero Exceptions, Invalid Benchmarks)}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Chunk-ID Evaluation Leakage (The Number 1 RAG Benchmark Bug!)}}$
> Suppose you generate synthetic QA pairs from **Chunker A (`chunk_size=1000`)**, storing `relevant_id = 3`. Then you re-chunk the same PDF with **Chunker B (`chunk_size=400`)** and check `if item["relevant_id"] in top_chunk_ids`. Zero error is raised — **yet the benchmark is mathematically garbage!** `chunk_id = 3` in Chunker B is completely different text on an earlier page than `chunk_id = 3` in Chunker A! **Fix:** Always anchor ground truth to invariant `(source, page, evidence_span)` text coordinates, NEVER array indices!

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 2 — Synthetic Question Keyword Echoing}}$
> If your synthetic QA prompt simply asks *"Write a question from this chunk,"* LLMs copy rare exact words straight out of the chunk (*"What is the Section 14.3 indemnification cap?"*). Your eval suite happily reports `Recall@5 = 0.98`, then crashes in production when real humans ask *"Who pays if we get sued?"* **Fix:** Explicitly instruct the QA generator to **paraphrase like a non-technical user** and mix in real anonymized user logs as soon as you launch!

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 3 — Prompt-Tuning When Retrieval Recall Is Broken}}$
> Teams routinely waste weeks rewriting system prompts when `Recall@5` is `0.50`. Always diagnose **Retrieval before Generation** — never tweak prompts for a query whose answer never entered `<retrieved_context>`.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
METRICS (Deterministic, $0 LLM cost):
  Recall@K    = |relevant ∩ top_k| / |relevant|      # #1 RAG metric (track @5 and @50)
  MRR         = mean(1 / rank_of_first_relevant)     # rewards putting best chunk at #1
  Precision@K = |relevant ∩ top_k| / k               # measures top-k noise (beware 1/k cap!)
  NDCG@K      = DCG@K / IDCG@K                       # graded relevance (0 / 1 / 2) + position discount

LEAK-FREE GOLDEN SET:
  Anchor to:  (expected_source, expected_page, verbatim evidence_span)  — NEVER chunk_id!
  CI GATE:    pytest asserts Recall@5 >= 0.85 and MRR >= 0.70 on every PR

DIAGNOSTIC RULE:
  Low Recall@5              -> Retrieval problem (fix ingestion / chunking / embedder / hybrid)
  High Recall@5 + Low MRR   -> Ranking problem (add Cross-Encoder Reranking, Module 2.3)
  High Recall + High MRR    -> Generation problem (fix prompt / model / check RAGAS Faithfulness)
```

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> Expect *"How do you evaluate a RAG pipeline and prove a chunking change actually helped?"*
> **Winning Senior Answer:** *"Decouple retrieval from generation. First build a frozen 100–200 query Golden Set anchored to document page and verbatim evidence spans — never chunk IDs, which leak when chunking changes. Gate retrieval in `pytest` CI with `Recall@5` and `MRR`, verify chunker/embedder changes strictly on those numbers, and then layer `RAGAS` Faithfulness and Answer Relevancy for generation quality."*

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question 1 (Diagnostic Matrix):**
After upgrading your chunking strategy, **`Recall@5` jumps from `0.62` to `0.92`**, yet users report answers are still vague and occasionally contradict the policy. What did `Recall@5 = 0.92` just prove, and what **two** places do you inspect next?

**Question 2 (Spotting the Silent Eval Bug):**
A teammate writes a chunking benchmark script that:
1. Splits `handbook.pdf` with `chunk_size=1000`, assigns `id = 0, 1, 2, ...`, and generates 100 `(question, relevant_id)` pairs.
2. Re-splits `handbook.pdf` with `chunk_size=400`, assigns `id = 0, 1, 2, ...`, and scores `Recall@5` using those exact `relevant_id` integers.

Surprisingly, `chunk_size=400` scores **`0.04` Recall@5**! Why did that happen, and how do you fix the ground truth?

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Reading the Diagnostic Signal:}}$
* **What `Recall@5 = 0.92` proved:** Retrieval is now working well — the needed facts are entering the top-5 `92%` of the time. Stop blaming chunking!
* **Two places to inspect next:**
  1. **Ranking / Noise (`MRR` and `Precision@5`):** The right chunk may be sitting at slot #4 or #5 surrounded by 4 noisy chunks — adding a **Cross-Encoder Reranker** (Module 2.3) promotes it to slot #1.
  2. **Generation (`Prompt` + `Faithfulness`):** Check whether your prompt enforces strict `<retrieved_context>` grounding (*"answer ONLY from context"*) and measure **Faithfulness** (Phase 4 `RAGAS`) to catch the LLM overriding retrieved text with stale training memory.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Catching Chunk-ID Evaluation Leakage:}}$
* **Why `chunk_size=400` scored `0.04`:** That is **Chunk-ID Evaluation Leakage**! Under `chunk_size=1000`, Page 10 might be `id = 4`; under `chunk_size=400`, Page 10 is now `id = 11` and `id = 12`! Checking `4 in {11, 12}` fails even when retrieval found the **exact right paragraph**!
* **The Fix:** Anchor every Golden Set record to invariant document coordinates — **`(expected_source, expected_page, verbatim evidence_span)`** — and mark a retrieved chunk as relevant whenever its `(source, page)` matches **and** it contains `evidence_span`.

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{What's Next?}}$
You now have every single building block of **Module 2.1**: Architecture (`01`), Ingestion (`02`), Chunking (`03`), Embeddings (`04`), and Leak-Free Evaluation (`05`). Time to wire all five together into one runnable **2-Stage Milestone** that proves smaller, overlapping chunks lift `Recall@5` right on your own laptop!

Continue to **[06 — Milestone: Enterprise Document Q&A →](06%20Milestone%20-%20Enterprise%20Document%20Q%26A.md)**.

</details>
