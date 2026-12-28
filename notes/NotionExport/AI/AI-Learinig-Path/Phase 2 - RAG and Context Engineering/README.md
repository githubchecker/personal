# $\Huge\color{#0D47A1}{\textsf{Phase 2 — Next-Gen Context Engineering and Multimodal RAG}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202%20(23%20Files)-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../AI%20Engineer%20Architect%20Road%20Map.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(~90%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../AI%20Engineer%20Architect%20Road%20Map.md)
[![Currency](https://img.shields.io/badge/Verified-December%202026-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ [AI Engineer Road Map](../AI%20Engineer%20Architect%20Road%20Map.md) · **Phase 2 Master Index** · [Start Lesson 1: RAG Pipeline Architecture →](Module%202.1%20-%20RAG%20Pipeline%20Architecture/01%20RAG%20Pipeline%20Architecture.md)

---

![Phase Overview](https://img.shields.io/badge/PHASE%202-OVERVIEW%20%26%20TRACKS-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Phase Overview and Study Tracks}}$

**Retrieval-Augmented Generation (RAG)** is the single highest-demand skill cluster in enterprise AI engineering — appearing in **~85–90% of AI Engineer and AI Solutions Architect job descriptions**. This phase takes you step-by-step from a naive 40-line demo to a **production, multimodal, hybrid-search, eval-backed Enterprise Document Intelligence Platform**.

* $\color{#00897B}\blacktriangleright$ **🚀 Fast Track (~7 Weeks · 18 Core Files):** Complete all **`🔴 MUST`**, **`🟡 SHOULD`**, **`🟢 MILESTONE`**, and **`🟢 CAPSTONE`** files (`100%` of `> 40%` JD-frequency skills). Skim the 5 **`⚪ OPTIONAL`** awareness lessons for architecture whiteboarding.
* $\color{#4A148C}\blacktriangleright$ **📚 Full Track (~8 Weeks · All 23 Files):** Complete every core lesson plus hands-on exploration of **Weaviate**, **Contextual Compression (`LLMLingua-2`)**, **GraphRAG (Neo4j)**, **ColPali / `ColQwen2`**, and **Multimodal Chunking**.
* $\color{#2E7D32}\blacktriangleright$ **🧪 2-Stage Runnable Milestones:** Every milestone (`2.1.06`, `2.3.06`, `2.4.04`) and the **Phase 2 Capstone** run in **Stage A (`$0.00` offline harness)** with zero paid keys AND **Stage B (live async cloud/local wiring)** using environment-driven model IDs (`.env`).

```mermaid
flowchart TB
    P1["✅ <b>Phase 0 + Phase 1 Prerequisites</b><br/><code>Tokens · Cosine · FastAPI SSE · AsyncOpenAI · XML Grounding</code>"]

    M21["📦 <b>Module 2.1 — RAG Pipeline Core (6 Files)</b><br/><code>Architecture → Ingestion → Chunking → Embeddings → Eval → Milestone</code>"]
    M22["🗄️ <b>Module 2.2 — Vector Infrastructure (5 Files)</b><br/><code>pgvector HNSW → Pinecone → Qdrant → Weaviate (Opt) → Egress &amp; RAM Math</code>"]
    M23["⚖️ <b>Module 2.3 — Advanced Search &amp; Fusion (6 Files)</b><br/><code>BM25 → Hybrid RRF → Cross-Encoder Rerank → Compression/GraphRAG (Opt) → Milestone</code>"]
    M24["👁️ <b>Module 2.4 — Multimodal &amp; Vision RAG (4 Files)</b><br/><code>VLMs for Docs → ColPali (Opt) → Multimodal Chunking (Opt) → Vision Milestone</code>"]
    CAP["🏆 <b>Phase 2 Capstone — Portfolio Project 1</b><br/><code>FastAPI SSE + pgvector HNSW + Hybrid RRF + Rerank + Vision + Recall@5 CI</code>"]

    NEXT["➡️ <b>Phase 3 (LangGraph Agents &amp; MCP) · Phase 4 (RAGAS / LangSmith / Guardrails)</b>"]

    P1 --> M21 --> M22 --> M23 --> M24 --> CAP --> NEXT

    style P1 fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#37474F
    style M21 fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style M22 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style M23 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style M24 fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style CAP fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    style NEXT fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

---

![Syllabus](https://img.shields.io/badge/SYLLABUS-COMPLETE%2023--FILE%20MAP-00897B?style=for-the-badge&logo=book&logoColor=white)

## 📚 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Complete 23-File Phase 2 Syllabus}}$

> **Priority Legend:** `🔴 MUST` (JD-verified core) · `🟡 SHOULD` (Architect differentiator) · `⚪ OPTIONAL` (Labelled awareness — never omitted!) · `🟢 MILESTONE / CAPSTONE` (2-stage runnable project)

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Module 2.1 — RAG Pipeline Architecture (100\% Mandatory)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#1B5E20}\textsf{\textbf{Core Outcome}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **01** | [RAG Pipeline Architecture](Module%202.1%20-%20RAG%20Pipeline%20Architecture/01%20RAG%20Pipeline%20Architecture.md) | `🔴 MUST` | `~90%` | 2-phase async RAG, XML grounding, RAG vs. Fine-Tuning vs. Long-Context, Advanced RAG preview |
| **02** | [Document Ingestion Pipeline](Module%202.1%20-%20RAG%20Pipeline%20Architecture/02%20Document%20Ingestion%20Pipeline.md) | `🔴 MUST` | `JD Verified` | `PyMuPDF`, `Docling` (MIT), `pdfplumber`, OCR, Azure Doc Intel, connectors, `content_hash` & `UploadFile` |
| **03** | [Chunking Strategies](Module%202.1%20-%20RAG%20Pipeline%20Architecture/03%20Chunking%20Strategies.md) | `🔴 MUST` | `JD Verified` | Token recursive, Markdown headers + atomic tables, semantic, pure-Python Parent-Child, Contextual headers |
| **04** | [Embedding Model Selection](Module%202.1%20-%20RAG%20Pipeline%20Architecture/04%20Embedding%20Model%20Selection.md) | `🔴 MUST` | `JD Verified` | OpenAI `3-small`/`3-large`, `bge-m3`/`nomic`, Matryoshka + L2 re-norm, MTEB Retrieval reading |
| **05** | [Retrieval Evaluation](Module%202.1%20-%20RAG%20Pipeline%20Architecture/05%20Retrieval%20Evaluation.md) | `🟡 SHOULD` | `Architect Bonus` | `Recall@K`, `Precision@K`, `MRR`, `NDCG@K`, leak-free `(page, span)` Golden Set, `pytest` CI gate |
| **06** | [Milestone — Enterprise Document Q&A](Module%202.1%20-%20RAG%20Pipeline%20Architecture/06%20Milestone%20-%20Enterprise%20Document%20Q%26A.md) | `🟢 MILESTONE` | `2-Stage` | Auto-generated PDF + scanned OCR page + leak-free `Recall@5` before/after chunking + live cited QA |

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Module 2.2 — High-Capacity Vector Infrastructure}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#1B5E20}\textsf{\textbf{Core Outcome}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **01** | [pgvector and HNSW Tuning](Module%202.2%20-%20Vector%20Infrastructure/01%20pgvector%20and%20HNSW%20Tuning.md) | `🔴 MUST` | `~80%` | HNSW (`m`, `ef_construction`, `ef_search`), `iterative_scan`, `halfvec`, `asyncpg` pool, Azure Postgres Flex |
| **02** | [Pinecone](Module%202.2%20-%20Vector%20Infrastructure/02%20Pinecone.md) | `🔴 MUST` | `~65%` | Serverless vs. Pod, Namespaces multi-tenancy, numeric date pre-filters, SDK `v10/v11` Document Indexes |
| **03** | [Qdrant](Module%202.2%20-%20Vector%20Infrastructure/03%20Qdrant.md) | `🔴 MUST` | `~55%` | `query_points`, `is_tenant=True` payload indexing, `4×` Scalar `INT8` + rescore, `:memory:` & Azure Marketplace |
| **04** | [Weaviate](Module%202.2%20-%20Vector%20Infrastructure/04%20Weaviate.md) | `⚪ OPTIONAL` | `~40% (Opt)` | `v4.25+` schema (`collections.use`), native hybrid `alpha`, generative trade-off + **Unified 4-DB Matrix** |
| **05** | [Egress and Cost Architecture](Module%202.2%20-%20Vector%20Infrastructure/05%20Egress%20and%20Cost%20Architecture.md) | `🟡 SHOULD` | `Architect Bonus` | Data gravity, Azure Private Endpoints, `1M` vs. `10M` chunk RAM + `1.7×` HNSW overhead & egress estimator |

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Module 2.3 — Advanced Search and Fusion}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#1B5E20}\textsf{\textbf{Core Outcome}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **01** | [BM25 Sparse Retrieval](Module%202.3%20-%20Advanced%20Search%20and%20Fusion/01%20BM25%20Sparse%20Retrieval.md) | `🔴 MUST` | `JD Verified` | Exact codes (`ORA-00942`/`SKU-A9920`), punctuation-safe regex tokenization, Postgres FTS, Azure AI Search, ES |
| **02** | [Hybrid Search and RRF](Module%202.3%20-%20Advanced%20Search%20and%20Fusion/02%20Hybrid%20Search%20and%20RRF.md) | `🔴 MUST` | `~72%` | Hand-traced RRF (`k = 60`), pure-Python & Weighted RRF, Postgres SQL RRF CTE, Azure AI Search Hybrid |
| **03** | [Cross-Encoder Reranking](Module%202.3%20-%20Advanced%20Search%20and%20Fusion/03%20Cross-Encoder%20Reranking.md) | `🔴 MUST` | `~65%` | Bi-encoder vs. Cross-encoder, `top-50 → top-5`, Cohere `AsyncClientV2` (`rerank-v5.0-fast`), `bge-reranker-v2-m3`, `MiniLM` |
| **04** | [Contextual Compression](Module%202.3%20-%20Advanced%20Search%20and%20Fusion/04%20Contextual%20Compression.md) | `⚪ OPTIONAL` | `Awareness` | Zero-cost `LongContextReorder`, `LLMLingua-2` (`3–5×` shrink + negation safety), Rerank 5 Context Focus |
| **05** | [GraphRAG](Module%202.3%20-%20Advanced%20Search%20and%20Fusion/05%20GraphRAG.md) | `⚪ OPTIONAL` | `~40% (Arch)` | Microsoft GraphRAG (Leiden communities), Neo4j Cypher multi-hop, `10–50×` indexing cost, entity resolution |
| **06** | [Milestone — Hybrid Enterprise Search](Module%202.3%20-%20Advanced%20Search%20and%20Fusion/06%20Milestone%20-%20Hybrid%20Enterprise%20Search.md) | `🟢 MILESTONE` | `2-Stage` | 4-way benchmark (`Pure Dense` vs. `BM25` vs. `Hybrid RRF` vs. `Hybrid+Rerank`) proving `Precision@5` & `MRR` lift |

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Module 2.4 — Multimodal and Vision RAG}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Lesson}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#BF360C}\textsf{\textbf{JD Signal}}$ | $\color{#1B5E20}\textsf{\textbf{Core Outcome}}$ |
| :---: | :--- | :---: | :---: | :--- |
| **01** | [Vision-Language Models for Documents](Module%202.4%20-%20Multimodal%20and%20Vision%20RAG/01%20Vision-Language%20Models%20for%20Documents.md) | `🔴 MUST` | `~62%` | OpenAI/Claude/Gemini native PDF vision, Azure Doc Intel, Vision + Pydantic JSON, VLM-to-Text vs. live PNG |
| **02** | [ColPali Architecture](Module%202.4%20-%20Multimodal%20and%20Vision%20RAG/02%20ColPali.md) | `⚪ OPTIONAL` | `~30% (Arch)` | OCR-free `ColPali`/`ColQwen2` page-patch retrieval, worked `MaxSim` matrix, `byaldi`, `~85×` storage math |
| **03** | [Multimodal Chunking](Module%202.4%20-%20Multimodal%20and%20Vision%20RAG/03%20Multimodal%20Chunking.md) | `⚪ OPTIONAL` | `Awareness` | `pymupdf` vs. `pdf2image` Docker Poppler trap, figure isolation, caption + `image_uri` unified schema |
| **04** | [Milestone — Financial Report Analyser](Module%202.4%20-%20Multimodal%20and%20Vision%20RAG/04%20Milestone%20-%20Financial%20Report%20Analyser.md) | `🟢 MILESTONE` | `2-Stage` | Auto-generated chart PDF proving text extraction blindness + `200 DPI` VLM-to-Text + Pydantic `QuarterlyMetric` |

### $\large\color{#C2185B}\blacktriangleright\space\color{#880E4F}{\textsf{Integrative Capstone — Portfolio Project 1 (Ship to GitHub!)}}$

| $\color{#4A148C}\textsf{\textbf{\#}}$ | $\color{#0D47A1}\textsf{\textbf{Deliverable}}$ | $\color{#00695C}\textsf{\textbf{Track}}$ | $\color{#1B5E20}\textsf{\textbf{What It Ships}}$ |
| :---: | :--- | :---: | :--- |
| **22** | [Phase 2 Capstone — Enterprise Document Intelligence Platform](Phase%202%20Capstone%20-%20Enterprise%20Document%20Intelligence%20Platform.md) | `🟢 PORTFOLIO 1` | Dual-mode (`MOCK_MODE=true` + Live Azure) FastAPI SSE gateway, `pgvector` HNSW + `tsvector` SQL RRF, Cohere v5.0 rerank fallback, Vision routing, `pytest` CI, Docker & Azure Container Apps blueprint! *(22 lessons + this README = 23 files total.)* |

---

![Currency](https://img.shields.io/badge/CURRENCY%20AUDIT-DECEMBER%202026%20VERIFIED-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)

## 🧭 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Verified December 2026 Technology Baseline}}$

| $\color{#4A148C}\textsf{\textbf{Layer}}$ | $\color{#0D47A1}\textsf{\textbf{Verified Production Standard Used Across Phase 2}}$ |
| :--- | :--- |
| **Chat & Vision LLMs** | Strictly `.env`-driven (`CHAT_MODEL`, `VISION_MODEL`): OpenAI active **`gpt-6-luna` / `gpt-6.2-sol` / `gpt-6.3-astra`** (`gpt-5.x`/`o3` shut down Dec 11, 2026; `gpt-4o`/`4.1` retiring Jan 14, 2027); Anthropic **`claude-sonnet-5-5` / `opus-5-5`** (⚠️ SDK `>=2.0.0` returns HTTP 400 on `temperature`/`top_p`/`top_k`!); Google **`gemini-4-carbon`** (`google-genai`). |
| **Embeddings** | OpenAI `text-embedding-3-small` (`1536D`) & `text-embedding-3-large` (`3072D`, Matryoshka `dimensions=`); `BAAI/bge-m3` (`1024D`, `8192` tok, multilingual), `nomic-embed-text-v1.5` (`768D`, asymmetric prefixes); Google `gemini-embedding-001` (⚠️ `gemini-embedding-2` aggregates multi-input lists into 1 vector!). |
| **Parsing & Splitters** | `pymupdf 2.x` (merged `pymupdf4llm` — install `pymupdf` directly; watch AGPL-3.0 vs. **IBM `docling`** MIT); `pdfplumber`, `pypdf` (replaces `PyPDF2`), `azure-ai-documentintelligence 1.0.2` (`prebuilt-layout` → Markdown); `langchain-text-splitters 1.2.0` (`langchain-community` archived; legacy retrievers live in `langchain-classic`). |
| **Vector Stores** | Open-source **`pgvector 1.0.0`** (PG 15+, default `iterative_scan`) vs. **Azure Postgres Flexible Server (`0.8.7`)** (explicit `SET LOCAL hnsw.iterative_scan = relaxed_order` + `halfvec` for `>2000D` + `azure_diskann` awareness); **`pinecone v10/v11`** (Document Indexes + Classic Serverless + bundled `AsyncPinecone`); **`qdrant-client 1.20.1`** (`query_points`, `is_tenant=True`, `[orjson]` removed); **`weaviate-client 4.25.1`** (`collections.use`, `vector_config=`). |
| **Hybrid & Rerank** | `cohere` **`AsyncClientV2`** (`rerank-v5.0-fast`/`pro` + Context Focus; `rerank-v3.5` deprecated); `BAAI/bge-reranker-v2-m3` (GPU) / `cross-encoder/ms-marco-MiniLM-L-6-v2` (CPU, `512`-tok cap); `azure-search-documents 12.1.0` (`VectorizableTextQuery` + Semantic Ranker). |

---

![Stop Check](https://img.shields.io/badge/PHASE%202%20GATE-12--QUESTION%20MASTERY%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{Phase 2 Completion Gate — 12-Question Mastery Check}}$

Before moving to **Phase 3 (Agentic AI and LangGraph)**, verify you can answer all **12 architect questions** without peeking:

1. **Architecture (`2.1.01`):** State the golden rule separating **RAG**, **Fine-Tuning**, and **Long-Context Stuffing**, and explain why `k = 3–5` beats `k = 25`.
2. **Ingestion (`2.1.02`):** How do you automatically detect scanned PDF pages, avoid blocking FastAPI's async event loop during parsing, and prevent duplicate-chunk pollution on re-upload?
3. **Chunking (`2.1.03`):** Why does `chunk_size=800` silently break `BAAI/bge-large-en-v1.5`, and how do you protect Markdown tables and orphan clauses?
4. **Embeddings (`2.1.04`):** What breaks silently if you slice a `3072D` Matryoshka vector locally (`vec[:256]`) without re-normalizing, and which MTEB tab actually matters for RAG?
5. **Evaluation (`2.1.05`):** Why is comparing two chunkers using `chunk_id` integers mathematically broken, and what invariant coordinates prevent Chunk-ID Leakage?
6. **`pgvector` (`2.2.01`):** Name the exact query-time `SET LOCAL` fixes for (a) low HNSW recall and (b) `0`-row filtered queries on Azure Postgres (`0.8.7`), plus how to HNSW-index `3072D` embeddings.
7. **Pinecone & Qdrant (`2.2.02`–`03`):** Compare Pinecone Namespaces vs. Qdrant `is_tenant=True` payload filters, and explain how Qdrant Scalar `INT8` cuts RAM `4×` without wrecking recall.
8. **Egress & RAM Math (`2.2.05`):** Why does a `64 GB` RAM server thrash on `10M × 1536D float32` vectors (`57.2 GB` raw), and how do Data Gravity + Private Endpoints fix cloud egress?
9. **BM25 & RRF (`2.3.01`–`02`):** Why does `d.lower().split()` miss `"Check ORA-00942."`, why can't you add cosine + BM25 raw scores, and why must you retrieve `top-50` before RRF?
10. **Cross-Encoder Reranking (`2.3.03`):** Why can't you run a cross-encoder over `1,000,000` chunks directly, and what happens if you run `bge-reranker-v2-m3` on 100 chunks on a CPU-only pod?
11. **Optional Awareness (`2.3.04`–`05`):** What does `LongContextReorder` do for `$0`, and name the two question types where **GraphRAG** beats standard Hybrid RAG (plus its `10–50×` cost & entity-duplication trap).
12. **Vision & ColPali (`2.4.01`–`04`):** Why does `72 DPI` cause chart hallucination, how does Index-Time **VLM-to-Text** slash per-query vision cost, and how does **ColPali `MaxSim`** skip OCR completely?

<details>
<summary><b>🔍 Click to Reveal the 12-Point Executive Answer Key</b></summary>

<br/>

1. **RAG** for private/live facts + citations; **Fine-Tuning** for style/format/behavior; **Long-Context** for one small file once. `k = 25` adds noise, cost, and triggers Lost-in-the-Middle.
2. Detect scans via `len(text.strip()) < 30` → route to `250 DPI` OCR/Azure Doc Intel; offload sync parsing with `await asyncio.to_thread(...)`; enforce `content_hash` skip + transactional `DELETE WHERE doc_id = $1`.
3. `bge-large` caps at `512` tokens and silently chops the tail! Protect Markdown tables with regex/layout isolation so headers never split from rows, and prepend `[Source | Page | Section]` headers to cure orphan clauses.
4. Local slicing drops vector norm `< 1.0`, silently scrambling dot-product (`<#>`) rankings — always divide by `np.linalg.norm(sliced)`. Always read the MTEB **Retrieval** tab (not Overall Average!).
5. `chunk_id = 3` points to completely different text across two chunkers (**Chunk-ID Leakage**). Anchor ground truth to invariant `(expected_source, expected_page, verbatim evidence_span)` coordinates.
6. Raise `SET LOCAL hnsw.ef_search = 100+` for recall; set `SET LOCAL hnsw.iterative_scan = relaxed_order` to stop post-filter starvation; use **`halfvec(3072)`** (`halfvec_cosine_ops`, max `4,000D`) or Matryoshka `<= 1536D`.
7. Pinecone isolates tenants via managed **Namespaces**; Qdrant isolates inside one shared collection via **`is_tenant=True` + `payload_m=16, m=0`** (enforce `tenant_id` in one repository wrapper!). Scalar `INT8` (`always_ram=True`) shrinks hot vectors `4×` and uses `rescore=True` (`oversampling=2.0`) on original `float32` SSD vectors to preserve accuracy.
8. HNSW graph links add **`1.5–2×` overhead** (`~97 GB` RAM > `64 GB`), spilling onto SSD. Co-locating App + Vector DB + LLM in the same region behind **Private Endpoints** eliminates cross-region egress and slashes latency.
9. `.split()` keeps the trailing period glued (`"ora-00942." != "ora-00942"`) — use regex `r"[a-z0-9]+(?:-[a-z0-9]+)*"`. Cosine (`0–1`) and BM25 (`0–35+`) have incompatible scales → fuse by rank via RRF (`1/(60+rank)`). Wide `top-50` captures quiet consensus winners (e.g., Rank #9 + #8) that `top-5` would discard!
10. Cross-encoders encode `[Query] [SEP] [Chunk]` jointly so nothing can be precomputed (`O(N)` per query). Heavy `568M` `bge-reranker-v2-m3` on 100 chunks on CPU stalls for `5–10s` — use `ms-marco-MiniLM` (`top-25`, chunks `<= 350` tok) on CPU, `bge-reranker-v2-m3` on GPU, or Cohere `rerank-v5.0-fast`.
11. `LongContextReorder` places the best reranked chunks at start & end (`[1, 3, 5, 4, 2]`) to counter Lost-in-the-Middle. **GraphRAG** wins on **multi-hop chains** across separate files and **global whole-corpus themes**, at `10–50×` higher indexing LLM cost — and requires **entity resolution** so `"IBM"` and `"IBM Corp"` don't split into disconnected nodes.
12. `72 DPI` blurs tiny chart digits, causing confident hallucinations (use **`150–250 DPI`**). Index-time **VLM-to-Text** pays the vision pass once offline so online Hybrid Search retrieves only the top `1–2` page PNGs. **ColPali `MaxSim`** embeds page images into `~1,024` patch vectors (`128D`) and sums each query token's best-matching patch score with zero OCR!

---

### 🎉 $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Phase 2 Complete — Ready for Phase 3 (Agentic AI and LangGraph)!}}$
You have built the entire enterprise RAG and multimodal context-engineering stack end to end. Next up: giving your frozen LLMs **stateful planning, persistent memory, tool calling, LangGraph multi-agent orchestration, and Model Context Protocol (MCP)** in **Phase 3**!

</details>
