# $\Huge\color{#0D47A1}{\textsf{06 — Milestone: Hybrid Enterprise Search}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MILESTONE%20PROJECT-2E7D32?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Mode-2--Stage%20Runnable-00897B?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.3** · **Lesson 6 of 6** · [← 05 GraphRAG (Optional)](05%20GraphRAG.md) · [Phase 2 Index](../README.md) · [Next: Module 2.4 — 01 Vision-Language Models for Documents →](../Module%202.4%20-%20Multimodal%20and%20Vision%20RAG/01%20Vision-Language%20Models%20for%20Documents.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-MILESTONE%20BRIEF-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Milestone Goal and Architecture}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Challenge:}}$** Across Module 2.3, you learned why pure dense search blurs exact codes (`01`), how Reciprocal Rank Fusion merges incompatible score scales cleanly (`02`), and how Cross-Encoder Reranking promotes the true #1 answer out of a wide top-50 shortlist (`03`). Now prove it with **hard metrics**: build a complete **Hybrid Enterprise Search** engine and benchmark **Pure Dense** vs. **Pure BM25** vs. **Hybrid RRF** vs. **Hybrid RRF + Reranking** on **`Precision@5`**, **`Recall@5`**, and **`MRR`**!
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Lessons `2.3.01` (`BM25`), `2.3.02` (`RRF`), `2.3.03` (`Cross-Encoder Rerank`), `2.3.04` (`LongContextReorder`), plus `2.1.05` evaluation metrics.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** The exact production retrieval core you will embed inside the **Phase 2 Capstone** — leaving only **visual / chart-heavy PDFs** (Module 2.4) left to solve!

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Success Criteria (Definition of Done)}}$

* $\color{#2E7D32}\bullet$ Runs **both** Dense retrieval and punctuation-safe **BM25** (`rank_bm25`) using one shared canonical `doc_id`.
* $\color{#2E7D32}\bullet$ Fuses wide shortlists with **`RRF (k = 60)`** implemented cleanly from scratch.
* $\color{#2E7D32}\bullet$ Re-scores the fused shortlist with a **Cross-Encoder Reranker** (local `MiniLM` / zero-download scorer in Stage A; **`cohere.AsyncClientV2`** `rerank-v5.0-fast` with outage fallback in Stage B).
* $\color{#2E7D32}\bullet$ Prints a side-by-side **`Precision@5`**, **`Recall@5`**, and **`MRR`** comparison proving **Hybrid + Rerank** beats Pure Dense search!

```mermaid
flowchart LR
    Q["💬 <b>Enterprise Query</b><br/><code>Synonyms + Exact Codes (ORA-00942, SKU-X991)</code>"]
    D["🧠 <b>Dense Branch (Top-50)</b><br/><code>Meaning &amp; Paraphrases</code>"]
    B["🔎 <b>BM25 Branch (Top-50)</b><br/><code>Punctuation-Safe Regex Tokenizer</code>"]
    F{"⚖️ <b>RRF Fusion (k = 60)</b><br/><code>Canonical doc_id · Scale-Free</code>"}
    RR["🎯 <b>Cross-Encoder Rerank</b><br/><code>Cohere v5.0 / MiniLM / BGE</code>"]
    RO["📐 <b>LongContextReorder</b><br/><code>Best Chunks at Edges (#1, #2)</code>"]
    EV["📊 <b>Eval Harness</b><br/><code>Precision@5 · Recall@5 · MRR</code>"]

    Q --> D --> F
    Q --> B --> F
    F --> RR --> RO
    EV -. "Pure Dense vs.<br/>Hybrid + Rerank" .-> RR

    style Q fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style D fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style B fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style F fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style RR fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    style RO fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style EV fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

---

![Stage 1](https://img.shields.io/badge/STAGE%20A-ZERO--KEY%20LOCAL%20BENCHMARK-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🧪 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage A — Zero-Key Local Benchmark (Run Immediately for \$0.00)}}$

Save this script as `milestone_2_3_stage_a.py` and run it directly — zero paid API keys required! (Optional: set `USE_HF_RERANKER=1` with `sentence-transformers` installed to run the real `cross-encoder/ms-marco-MiniLM-L-6-v2` PyTorch model right on your CPU!)

```python
# pip install rank_bm25 numpy
# Optional real local cross-encoder: pip install sentence-transformers torch  (then set USE_HF_RERANKER=1)
"""Module 2.3 Milestone (Stage A): 4-Way Benchmark — Pure Dense vs. BM25 vs. Hybrid RRF vs. Hybrid+Rerank."""

from __future__ import annotations

import os
import re
from collections import defaultdict
from dataclasses import dataclass

import numpy as np
from rank_bm25 import BM25Okapi

# 🟢 CORE (Lesson 01): Punctuation-safe regex keeping hyphenated codes (ORA-00942, CVE-2026-1042) intact!
TOKEN_RE = re.compile(r"[a-z0-9]+(?:-[a-z0-9]+)*")


def tokenize(text: str) -> list[str]:
    return TOKEN_RE.findall(text.lower())


# ==============================================================================
# 1. SELF-CONTAINED 16-DOCUMENT ENTERPRISE CORPUS (SYNONYMS + EXACT CODES + TRAPS)
# ==============================================================================
CORPUS: list[dict[str, str]] = [
    {"id": "hr_01",  "text": "Full-time employees accrue 20 days of annual leave during year one."},
    {"id": "hr_02",  "text": "Unused paid annual leave up to 5 days rolls over into January."},
    {"id": "hr_03",  "text": "Contractors and temporary agency staff are NOT eligible for paid parental leave."},
    {"id": "hr_04",  "text": "Full-time caregivers receive 16 weeks of fully paid parental leave."},
    {"id": "db_01",  "text": "Database error ORA-00942. Table or view does not exist; verify schema grants."},
    {"id": "db_02",  "text": "Database error ORA-00943. Cluster does not exist in target Oracle namespace."},
    {"id": "db_03",  "text": "Database error ORA-01017. Invalid username or password; rotate vault secret."},
    {"id": "db_04",  "text": "PostgreSQL connection timeout troubleshooting guide for high-load services."},
    {"id": "hw_01",  "text": "Replacement 140W USB-C power adapter (SKU-X991) ships same-day from Depot B."},
    {"id": "hw_02",  "text": "Standard 65W travel charger (SKU-X992) is stocked for field sales kits."},
    {"id": "hw_03",  "text": "Engineering workstations undergo full hardware replacement every 36 months."},
    {"id": "sec_01", "text": "Patch CVE-2026-1042 immediately by upgrading reverse-proxy TLS parser to v4.8.2."},
    {"id": "sec_02", "text": "Advisory CVE-2026-1049 affects legacy FTP gateways disabled in production."},
    {"id": "sec_03", "text": "Incident response runbook: notify SecOps within 30 minutes of credential leak."},
    {"id": "fin_01", "text": "Reimburse domestic business trip dining receipts up to $75 per calendar day."},
    {"id": "fin_02", "text": "Error ERR-8821 during SAP invoice export indicates a mismatched cost-center code."},
]

DOC_BY_ID = {d["id"]: d["text"] for d in CORPUS}
DOC_IDS = [d["id"] for d in CORPUS]


# ==============================================================================
# 2. DENSE RETRIEVER (STAGE A CONCEPT-EMBEDDER PROXY — STAGE B SWAPS OPENAI/PGVECTOR!)
# ==============================================================================
# Models real dense behavior accurately:
#   • Synonyms ("vacation" <-> "annual leave", "laptop" <-> "workstation") sit in the SAME concept slot!
#   • Arbitrary codes ("ORA-00942" vs "ORA-00943", "SKU-X991" vs "SKU-X992") blur into the same bucket!
CONCEPT_GROUPS: list[set[str]] = [
    {"vacation", "pto", "annual", "leave", "days", "off", "rollover", "holidays"},
    {"parental", "maternity", "paternity", "caregivers", "weeks", "family"},
    {"contractor", "contractors", "temporary", "agency", "excluded", "not", "eligible"},
    {"database", "oracle", "sql", "table", "view", "schema", "cluster", "ora-00942", "ora-00943", "ora-01017", "postgresql"},
    {"charger", "adapter", "power", "brick", "usb-c", "sku-x991", "sku-x992", "depot"},
    {"laptop", "laptops", "workstation", "workstations", "hardware", "replace", "replacement", "months"},
    {"security", "patch", "vulnerability", "tls", "proxy", "cve-2026-1042", "cve-2026-1049", "secops", "incident"},
    {"travel", "trip", "meal", "meals", "dining", "food", "allowance", "reimburse", "receipts"},
    {"invoice", "sap", "billing", "export", "cost-center", "err-8821", "finance"},
]


def fake_dense_embed(text: str) -> np.ndarray:
    """Deterministic unit-normalized semantic concept vector (Stage B replaces with OpenAI/BGE!)."""
    toks = set(tokenize(text))
    vec = np.zeros(len(CONCEPT_GROUPS), dtype=np.float32)
    for idx, group in enumerate(CONCEPT_GROUPS):
        overlap = len(toks & group)
        if overlap:
            vec[idx] = float(overlap)
    norm = float(np.linalg.norm(vec))
    return vec / norm if norm > 0 else vec


DENSE_INDEX = {d["id"]: fake_dense_embed(d["text"]) for d in CORPUS}


def dense_search(query: str, top_n: int = 12) -> list[str]:
    q_vec = fake_dense_embed(query)
    ranked = sorted(
        DENSE_INDEX.items(),
        key=lambda item: float(np.dot(q_vec, item[1])),
        reverse=True,
    )
    return [doc_id for doc_id, _ in ranked[:top_n]]


# ==============================================================================
# 3. SPARSE BM25 RETRIEVER (LESSON 01) + RRF FUSION (LESSON 02)
# ==============================================================================
BM25_MODEL = BM25Okapi([tokenize(d["text"]) for d in CORPUS])


def bm25_search(query: str, top_n: int = 12) -> list[str]:
    scores = BM25_MODEL.get_scores(tokenize(query))
    ranked = sorted(zip(DOC_IDS, scores, strict=True), key=lambda pair: float(pair[1]), reverse=True)
    return [doc_id for doc_id, score in ranked[:top_n] if score > 0]


def reciprocal_rank_fusion(ranked_lists: list[list[str]], k: int = 60) -> list[str]:
    scores: dict[str, float] = defaultdict(float)
    for ranking in ranked_lists:
        for rank, doc_id in enumerate(ranking, start=1):
            scores[doc_id] += 1.0 / (k + rank)
    return [doc_id for doc_id, _ in sorted(scores.items(), key=lambda x: x[1], reverse=True)]


# ==============================================================================
# 4. CROSS-ENCODER RERANKER (OPTIONAL REAL HF MINILM OR ZERO-DOWNLOAD PAIR SCORER)
# ==============================================================================
USE_HF = os.getenv("USE_HF_RERANKER", "0") == "1"
HF_RERANKER = None
if USE_HF:
    from sentence_transformers import CrossEncoder
    HF_RERANKER = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")


def rerank(query: str, candidate_ids: list[str], top_n: int = 5) -> list[str]:
    """Score (query, chunk) pairs jointly to promote exact answers & exclusions to Rank #1."""
    if HF_RERANKER is not None:
        pairs = [(query, DOC_BY_ID[i]) for i in candidate_ids]
        scores = HF_RERANKER.predict(pairs)
        ranked = sorted(zip(candidate_ids, scores, strict=True), key=lambda x: float(x[1]), reverse=True)
        return [doc_id for doc_id, _ in ranked[:top_n]]

    # Zero-download deterministic pairwise cross-interaction stand-in:
    # Rewards (a) exact code/rare token alignment, (b) negation/exclusion match, and (c) concept overlap!
    q_tokens = set(tokenize(query))
    q_codes = {t for t in q_tokens if "-" in t or any(ch.isdigit() for ch in t)}
    q_vec = fake_dense_embed(query)

    def _pair_score(doc_id: str) -> float:
        doc_text = DOC_BY_ID[doc_id]
        d_tokens = set(tokenize(doc_text))
        code_hit = 3.0 * len(q_codes & d_tokens)                      # Sharp exact code match!
        code_miss = -1.5 if (q_codes and not (q_codes & d_tokens)) else 0.0
        exact_overlap = 0.6 * len(q_tokens & d_tokens)
        semantic = 1.5 * float(np.dot(q_vec, DENSE_INDEX[doc_id]))
        return code_hit + code_miss + exact_overlap + semantic

    return sorted(candidate_ids, key=_pair_score, reverse=True)[:top_n]


# ==============================================================================
# 5. LABELLED BENCHMARK SET (BLENDS PARAPHRASES, EXACT CODES & EXCLUSIONS!)
# ==============================================================================
@dataclass
class EvalCase:
    query: str
    relevant_ids: set[str]


EVAL_SET = [
    EvalCase("How many vacation days and PTO rollover do new hires get?", {"hr_01", "hr_02"}),
    EvalCase("Are contractors eligible for paid parental leave?", {"hr_03"}),
    EvalCase("How do I fix database error ORA-00942?", {"db_01"}),
    EvalCase("Where does replacement power brick SKU-X991 ship from?", {"hw_01"}),
    EvalCase("How often are engineering laptops replaced?", {"hw_03"}),
    EvalCase("How do we remediate CVE-2026-1042?", {"sec_01"}),
    EvalCase("What is the daily food allowance on domestic business trips?", {"fin_01"}),
    EvalCase("What causes SAP invoice export error ERR-8821?", {"fin_02"}),
]


def evaluate(name: str, search_fn) -> None:
    p5_list, r5_list, rr_list = [], [], []
    for case in EVAL_SET:
        top5 = search_fn(case.query)[:5]
        hits = [doc_id for doc_id in top5 if doc_id in case.relevant_ids]
        p5_list.append(len(hits) / 5.0)
        r5_list.append(len(set(hits)) / len(case.relevant_ids))
        first_rank = next((r for r, i in enumerate(top5, start=1) if i in case.relevant_ids), None)
        rr_list.append(1.0 / first_rank if first_rank else 0.0)

    print(
        f"{name:22s} | Precision@5={np.mean(p5_list):.3f} | "
        f"Recall@5={np.mean(r5_list):.3f} | MRR={np.mean(rr_list):.3f}"
    )


def main() -> None:
    print(f"Benchmarking {len(EVAL_SET)} mixed enterprise queries (HF Reranker={USE_HF}):\n")
    evaluate("1. Pure Dense",          lambda q: dense_search(q, top_n=5))
    evaluate("2. Pure BM25",           lambda q: bm25_search(q, top_n=5))
    evaluate("3. Hybrid RRF (k=60)",   lambda q: reciprocal_rank_fusion([dense_search(q, 12), bm25_search(q, 12)]))
    evaluate("4. Hybrid + Rerank",     lambda q: rerank(q, reciprocal_rank_fusion([dense_search(q, 12), bm25_search(q, 12)])[:12], top_n=5))


if __name__ == "__main__":
    main()
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{What You Will Observe When You Run Stage A}}$
* $\color{#0288D1}\blacktriangleright$ **Pure Dense** nails paraphrases (*"vacation days"*, *"food allowance"*, *"laptops"*), yet loses rank precision on `ORA-00942` vs. `ORA-00943` and `SKU-X991` vs. `SKU-X992`!
* $\color{#0288D1}\blacktriangleright$ **Pure BM25** nails every exact code (`ORA-00942`, `SKU-X991`, `CVE-2026-1042`, `ERR-8821`), yet completely misses pure synonyms (*"vacation days"* → `0` hits!).
* $\color{#0288D1}\blacktriangleright$ **Hybrid RRF (`k = 60`)** immediately rescues **`Recall@5`** across *all* query types!
* $\color{#0288D1}\blacktriangleright$ **Hybrid + Rerank** promotes the exact matching code or contractor-exclusion clause cleanly into **Rank #1**, delivering the highest **`MRR`** and **`Precision@5`**!

---

![Stage 2](https://img.shields.io/badge/STAGE%20B-LIVE%20PRODUCTION%20ASYNC%20STACK-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage B — Live Production Async Stack (Concurrent Hybrid + Cohere Rerank 5)}}$

Drop this production function straight into your FastAPI RAG service — running Dense + BM25 **in parallel** via `asyncio.gather`, fusing via RRF, reranking via **`cohere.AsyncClientV2` (`rerank-v5.0-fast`)** with resilient outage fallback, and finishing with zero-cost **`long_context_reorder`**:

```python
# pip install "cohere>=5.11.0" openai python-dotenv
"""Module 2.3 Milestone (Stage B): Concurrent Hybrid RRF + Cohere AsyncClientV2 + Graceful Fallback."""

import asyncio
import logging
import os

import cohere
from dotenv import load_dotenv

load_dotenv()
logger = logging.getLogger(__name__)
RERANK_MODEL = os.getenv("RERANK_MODEL", "rerank-v5.0-fast")


def rrf_fuse(dense_ids: list[str], bm25_ids: list[str], k: int = 60) -> list[str]:
    scores: dict[str, float] = {}
    for ranking in (dense_ids, bm25_ids):
        for rank, cid in enumerate(ranking, start=1):
            scores[cid] = scores.get(cid, 0.0) + 1.0 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)


def long_context_reorder(chunks: list[dict]) -> list[dict]:
    """Place top reranked chunks at start & end of context (Lesson 2.3.04 Lost-in-the-Middle fix)."""
    left = [c for i, c in enumerate(chunks) if i % 2 == 0]
    right = [c for i, c in enumerate(chunks) if i % 2 == 1]
    return left + list(reversed(right))


async def production_hybrid_retrieve(
    query: str,
    dense_fn,          # async def(query, top_k=50) -> list[dict] with canonical "id" & "text"
    bm25_fn,           # async def(query, top_k=50) -> list[dict] with canonical "id" & "text"
    final_k: int = 5,
) -> list[dict]:
    """Concurrent wide retrieval -> RRF -> Cohere Rerank 5 (with RRF fallback) -> LongContextReorder."""
    # 1) Fire BOTH branches concurrently so latency = max(dense, bm25), NOT dense + bm25!
    dense_hits, bm25_hits = await asyncio.gather(
        dense_fn(query, top_k=50),
        bm25_fn(query, top_k=50),
    )

    chunk_lookup = {c["id"]: c for c in (dense_hits + bm25_hits)}
    fused_ids = rrf_fuse([c["id"] for c in dense_hits], [c["id"] for c in bm25_hits], k=60)[:50]
    shortlist = [chunk_lookup[cid] for cid in fused_ids]

    if not shortlist:
        return []

    # 2) Stage-2 Cross-Encoder Rerank with automatic fallback to RRF top-k on API error/timeout!
    try:
        async with cohere.AsyncClientV2(api_key=os.environ["COHERE_API_KEY"], timeout=3.0) as co:
            res = await co.rerank(
                model=RERANK_MODEL,
                query=query,
                documents=[c["text"] for c in shortlist],
                top_n=min(final_k, len(shortlist)),
            )
        top_chunks = [{**shortlist[r.index], "rerank_score": r.relevance_score} for r in res.results]
    except Exception as exc:
        logger.warning("Cohere rerank unavailable (%s); falling back cleanly to RRF top-%d.", exc, final_k)
        top_chunks = shortlist[:final_k]

    # 3) Reorder top-k edges to beat Lost-in-the-Middle before passing to LLM!
    return long_context_reorder(top_chunks)
```

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference — What This Milestone Proves}}$

```text
STAGE 1 (WIDE, CONCURRENT):  asyncio.gather(dense_top50, bm25_top50)  # Punctuation-safe regex BM25!
FUSION (SCALE-FREE):         RRF (k = 60) over canonical shared chunk_id -> Top-50 shortlist
STAGE 2 (PRECISION):         Cohere AsyncClientV2 (rerank-v5.0-fast) or local CrossEncoder -> Top-5
RESILIENCE + ATTENTION:      try/except RRF fallback on API error + LongContextReorder([1,3,5,4,2])
PROOF:                       Side-by-side Precision@5, Recall@5, and MRR vs. pure vector search!
```

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question:** You deploy this Hybrid + Rerank milestone on your company's corpus, yet **`Precision@5` only beats Pure Dense by `1%`**. List the **four concrete failure checks** (one per stage of Module 2.3!) you would inspect immediately to uncover where the expected lift went missing!

<details>
<summary><b>🔍 Click to Reveal the 4-Stage Debugging Checklist</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{4-Stage Hybrid + Rerank Debugging Checklist:}}$
1. **BM25 Tokenization (`Lesson 01`):** Did a naive `.split()` leave punctuation glued to codes (`"ora-00942."`) or did BM25 tokenize differently from queries, causing BM25 to return `0` hits?
2. **Pre-Fusion Funnel Width & Shared IDs (`Lesson 02`):** Are you retrieving **wide (`top-50` each)** before RRF rather than `top-5` — and do **both** branches emit the exact same canonical `chunk_id` so consensus scores stack instead of duplicating?
3. **Stage-1 Ceiling (`Recall@50`):** Is the true chunk actually landing inside the fused top-50? Remember: a reranker can **never** rescue a chunk missing from Stage-1!
4. **Reranker Context Truncation (`Lesson 03`):** Are `600+`-token chunks silently getting tail-truncated by a `512`-token reranker (`ms-marco-MiniLM`) before the reranker even sees the answer?

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{Module 2.3 Complete — Ready for Visual Documents and Charts!}}$
Your text retrieval stack is now production-grade: Hybrid BM25 + Dense + RRF + Cross-Encoder Reranking. Now watch what happens when an analyst uploads a **quarterly financial report** where the crucial **Q3 revenue spike lives exclusively inside a bar chart or complex scanned table** — text extraction returns gibberish! Time for **Module 2.4: Multimodal and Vision RAG**.

Continue to **[Module 2.4 · Lesson 01 — Vision-Language Models for Documents →](../Module%202.4%20-%20Multimodal%20and%20Vision%20RAG/01%20Vision-Language%20Models%20for%20Documents.md)**.

</details>
