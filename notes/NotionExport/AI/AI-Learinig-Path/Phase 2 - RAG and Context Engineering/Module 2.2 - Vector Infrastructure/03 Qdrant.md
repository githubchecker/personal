# $\Huge\color{#0D47A1}{\textsf{03 — Qdrant (Open-Source Vector Database)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(~55%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Open--Source%20Leader-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.2** · **Lesson 3 of 5** · [← 02 Pinecone](02%20Pinecone.md) · [Phase 2 Index](../README.md) · [Next: 04 Weaviate (Optional) →](04%20Weaviate.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** Look at the trade-off left by our first two lessons: **`pgvector`** (`01`) ties your vector scaling to your PostgreSQL server, while **`Pinecone`** (`02`) is closed-source and cloud-only (you cannot self-host it inside an air-gapped enterprise VPC, nor run a local in-memory server inside `pytest`). What if you want a **dedicated, Rust-powered, open-source vector database** that you can **self-host in Docker, deploy via Qdrant Cloud on Azure Marketplace, or run in-memory (`:memory:`) for tests** — with **tenant-optimized payload filtering** and **`4×` memory-saving Scalar Quantization** built in? That is **Qdrant**.
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Lesson 2.2.01 (`pgvector`):** HNSW graph intuition, RAM limits, and metadata filtering.
  * **Lesson 2.2.02 (`Pinecone`):** Multi-tenant RAG design (comparing Pinecone Namespaces against Qdrant's tenant-indexed payload filters).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Open-source production vector search with zero vendor lock-in, `4×` RAM compression math in **Lesson `2.2.05` (Egress and Cost Architecture)**, plus native sparse/hybrid and multi-vector capabilities that bridge smoothly into **Module 2.3** and **Module 2.4 (`ColPali`)**!
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why Care as an AI Engineer / Architect?}}$** Qdrant appears in **~55% of RAG job descriptions** and is the #1 open-source dedicated vector engine. Knowing **`pgvector` + one dedicated store (Pinecone or Qdrant)** covers **~85% of enterprise AI architecture reviews**.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Qdrant}$ | An open-source vector database written in Rust — run it in Docker, in-process (`:memory:`), or managed via Qdrant Cloud. |
| $\color{#0D47A1}\mathbf{Collection}$ | Qdrant's named container of vectors (equivalent to a SQL table or Pinecone index). |
| $\color{#0D47A1}\mathbf{Point}$ | One stored item inside a collection: a unique `id` + a `vector` (or multiple named vectors) + a JSON `payload`. |
| $\color{#0D47A1}\mathbf{Payload}$ | Qdrant's word for the JSON metadata attached to a point (e.g., `{"tenant_id": "acme", "dept": "HR", "page": 4}`). |
| $\color{#0D47A1}\mathbf{Payload\ Index}$ | A fast lookup index on a specific payload field so filtered vector search stays millisecond-fast even at 10M points. |
| $\color{#0D47A1}\mathbf{is\text{-}tenant\ Flag}$ | Setting `is_tenant=True` on a `tenant_id` keyword index tells Qdrant to physically group each customer's vectors together on disk/RAM for fast multi-tenancy! |
| $\color{#0D47A1}\mathbf{Scalar\ Quantization}$ | Compressing each 4-byte `float32` number down to 1-byte `INT8` — cutting RAM **`4×`** while keeping near-identical recall via two-pass rescoring. |
| $\color{#0D47A1}\mathbf{Rescoring}$ | After searching fast compressed `INT8` vectors in RAM, fetching the original full `float32` vectors for the top candidates (`oversampling`) to compute exact final ranks! |
| $\color{#0D47A1}\mathbf{Local\ Mode}$ | Running `QdrantClient(":memory:")` or `QdrantClient(path="db/")` inside Python with **zero server**, ideal for fast `pytest` suites. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Imagine a high-speed vector warehouse that you can **either own yourself (Docker/VPC) or rent (Qdrant Cloud)** — equipped with two clever superpowers:

1. **Smart Tenant Filing Cabinets (`is_tenant=True`):** Instead of renting 500 tiny separate warehouses (expensive!) or tossing all 500 clients' folders into one unsorted pile (slow!), Qdrant stores every client inside **one shared warehouse** while physically grouping each client's folders into their own labeled cabinet drawer!
2. **Vacuum-Packed Boxes (Scalar Quantization + Rescoring):** When `20 million` full-size boxes (`float32`) overflow your pricey front-room floor (`RAM`), Qdrant keeps **4× smaller vacuum-packed thumbnails (`INT8`)** on the front-room floor to shortlist the top `20` candidates in `3 ms`, then pulls **only those 20 full boxes** from cheap back-room storage (`SSD`) to inspect them closely and pick the exact top `5`!

```mermaid
flowchart LR
    Q["💬 <b>Query Vector</b><br/><code>+ Filter: tenant_id='acme', dept='HR'</code>"]
    P1["⚡ <b>Pass 1 — Compressed RAM Scan</b><br/><code>INT8 Scalar Quantized HNSW (4x Less RAM!)</code><br/><code>Shortlist Top-20 (oversampling=2.0)</code>"]
    DISK[("💾 <b>Full float32 Vectors on SSD</b><br/><code>Only 20 Vectors Read From Disk!</code>")]
    P2["🎯 <b>Pass 2 — Exact Rescore</b><br/><code>Re-rank 20 Candidates With Full Precision</code>"]
    OUT["✅ <b>Top-5 Accurate Results</b><br/><code>Near-Full Recall at 1/4 the RAM Bill!</code>"]

    Q --> P1 --> P2 --> OUT
    DISK -. "Fetch Full float32<br/>for Top-20 Only" .-> P2

    style Q fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style P1 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style DISK fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#37474F
    style P2 fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style OUT fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Qdrant gives you dedicated vector-DB performance without vendor lock-in:** full open-source control, zero-server `:memory:` tests, tenant-aware payload indexing (`is_tenant=True`), and `4×` RAM compression via Scalar Quantization + exact rescoring!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 The Old / Painful Way vs. Modern Qdrant}}$ (`1.20.x`)

```diff
- ❌ FRAGILE / OUTDATED:
-    • pip install "qdrant-client[orjson]"     # [orjson] extra REMOVED in 1.20.1 (CVE-2026-111182)!
-    • client.search(...)                      # Legacy .search() REMOVED -> AttributeError!
-    • Filter by tenant_id WITHOUT a payload index -> falls back to slow brute-force scans!
-    • Keep 20M full float32 vectors in RAM -> massive server memory bill!

+ ✅ PRODUCTION (qdrant-client 1.20.1+):
+    • pip install qdrant-client               # Clean standard install (sync + AsyncQdrantClient)
+    • client.query_points(...).points         # Unified modern search API (dense, sparse, hybrid!)
+    • create_payload_index(..., is_tenant=True) on tenant_id -> physically optimized multi-tenancy!
+    • Enable ScalarQuantization(INT8, always_ram=True) + rescore=True -> 4x RAM cut, ~99% recall!
```

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (Daily Enterprise Use):** `AsyncQdrantClient`, `create_collection` (`VectorParams` + `on_disk=True`), **`create_payload_index`** (`is_tenant=True` on `tenant_id`, `KEYWORD`/`INTEGER` on filter fields), **`query_points(...).points`**, **Scalar Quantization (`INT8`) + Rescoring**, and `:memory:` mode for fast `pytest` suites.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Scale & Advanced Search):** **Binary Quantization** (`32×` RAM cut for `1536D`/`3072D` normalized vectors), `nested` payload indexes (`1.20+`), native BM25 `TextQuery` (`1.20+`), and **Qdrant Cloud on Azure Marketplace**.
> * $\color{#757575}\blacktriangleright$ **Reference / Specialized:** Multi-vector collections (storing many patch vectors per page — previewed in `2.4.02 ColPali`!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1b 12-Line Hello World (}}$ `:memory:` $\color{#BF360C}{\textsf{— Feel Points, Search and Filter First)}}$

Before diving into `INT8` quantization and multi-tenant HNSW indexes below, feel Qdrant in 12 lines with **no Docker server**:
```python
from qdrant_client import QdrantClient, models

qc = QdrantClient(":memory:")
qc.create_collection("demo", vectors_config=models.VectorParams(size=3, distance=models.Distance.COSINE))
qc.upsert("demo", points=[
    models.PointStruct(id=1, vector=[1.0, 0.0, 0.0], payload={"dept": "HR", "text": "Annual leave is 20 days."}),
    models.PointStruct(id=2, vector=[0.0, 1.0, 0.0], payload={"dept": "IT", "text": "Reset VPN via SSO."}),
])
hits = qc.query_points("demo", query=[0.9, 0.1, 0.0], limit=1,
                       query_filter=models.Filter(must=[models.FieldCondition(key="dept", match=models.MatchValue(value="HR"))]))
print(hits.points[0].payload["text"])   # -> Annual leave is 20 days.
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Complete Production Async Pattern (Quantization + Tenant Index +}}$ `query_points` $\color{#BF360C}{\textsf{)}}$

Every snippet below works **both** against a production Qdrant server (`http://localhost:6333` or Qdrant Cloud on Azure Marketplace) **and** in-process for local tests using `AsyncQdrantClient(":memory:")`:

```python
# pip install "qdrant-client>=1.20.1"
import asyncio
import uuid

from qdrant_client import AsyncQdrantClient, models

COLLECTION_NAME = "enterprise_docs"


async def setup_collection(client: AsyncQdrantClient, vector_dim: int = 1536) -> None:
    """Create a production collection with Scalar Quantization + tenant-aware payload indexes."""
    if await client.collection_exists(COLLECTION_NAME):
        return

    await client.create_collection(
        collection_name=COLLECTION_NAME,
        vectors_config=models.VectorParams(
            size=vector_dim,                     # MUST match Lesson 2.1.04 embedding dim!
            distance=models.Distance.COSINE,     # COSINE | DOT | EUCLID
            on_disk=True,                        # Keep original float32 vectors on cheap SSD!
        ),
        # Disable global HNSW cross-tenant edges; build per-tenant subgraphs (multi-tenant best practice!)
        hnsw_config=models.HnswConfigDiff(
            payload_m=16,                        # Edges per node inside each tenant's subgraph
            m=0,                                 # Skip wasted global graph across unrelated tenants
        ),
        # 4x RAM cut: keep INT8 compressed vectors in RAM, rescore top hits from SSD!
        quantization_config=models.ScalarQuantization(
            scalar=models.ScalarQuantizationConfig(
                type=models.ScalarType.INT8,
                quantile=0.99,                   # Clip extreme 1% outliers for sharper INT8 buckets
                always_ram=True,                 # Compressed vectors live permanently in fast RAM
            )
        ),
    )

    # 1) Tenant payload index with is_tenant=True -> optimizes physical storage per customer!
    await client.create_payload_index(
        collection_name=COLLECTION_NAME,
        field_name="tenant_id",
        field_schema=models.KeywordIndexParams(
            type=models.KeywordIndexType.KEYWORD,
            is_tenant=True,
        ),
    )
    # 2) Standard payload indexes for fast metadata filtering (department + numeric date_ts)
    await client.create_payload_index(
        collection_name=COLLECTION_NAME,
        field_name="department",
        field_schema=models.PayloadSchemaType.KEYWORD,
    )
    await client.create_payload_index(
        collection_name=COLLECTION_NAME,
        field_name="date_ts",
        field_schema=models.PayloadSchemaType.INTEGER,
    )


async def upsert_chunks(client: AsyncQdrantClient, chunks: list[dict]) -> None:
    """Upsert points in clean batches (UUIDs or unsigned ints required for Qdrant IDs)."""
    points = [
        models.PointStruct(
            id=str(uuid.uuid5(uuid.NAMESPACE_URL, c["chunk_key"])),  # Deterministic idempotent UUID!
            vector=c["embedding"],
            payload={
                "tenant_id": c["tenant_id"],
                "department": c["department"],
                "date_ts": c["date_ts"],
                "source": c["source"],
                "page": c["page"],
                "text": c["text"],
            },
        )
        for c in chunks
    ]
    await client.upsert(collection_name=COLLECTION_NAME, points=points, wait=True)


async def search_tenant_chunks(
    client: AsyncQdrantClient,
    tenant_id: str,          # REQUIRED argument derived from server-side auth!
    query_vector: list[float],
    department: str,
    min_date_ts: int,
    limit: int = 5,
) -> list[dict]:
    """Enforce mandatory tenant_id isolation + quantized search with exact float32 rescoring."""
    if not tenant_id:
        raise ValueError("tenant_id is strictly required to prevent cross-tenant data leakage.")

    response = await client.query_points(
        collection_name=COLLECTION_NAME,
        query=query_vector,
        limit=limit,
        query_filter=models.Filter(
            must=[
                models.FieldCondition(key="tenant_id", match=models.MatchValue(value=tenant_id)),
                models.FieldCondition(key="department", match=models.MatchValue(value=department)),
                models.FieldCondition(key="date_ts", range=models.Range(gte=min_date_ts)),
            ]
        ),
        search_params=models.SearchParams(
            quantization=models.QuantizationSearchParams(
                ignore=False,
                rescore=True,       # Pass 2: re-rank shortlist with exact float32 vectors!
                oversampling=2.0,   # Fetch 2x candidates (10) in INT8 before exact rescore to top 5
            )
        ),
        with_payload=True,
    )
    return [
        {"id": p.id, "score": round(p.score, 4), "payload": p.payload}
        for p in response.points
    ]


async def demo_local() -> None:
    # Zero-server in-memory mode — runs identically in pytest CI with zero Docker needed!
    client = AsyncQdrantClient(":memory:")
    await setup_collection(client, vector_dim=4)
    await upsert_chunks(
        client,
        [
            {
                "chunk_key": "acme:handbook:p1:c0",
                "tenant_id": "acme-corp",
                "department": "HR",
                "date_ts": 1767225600,
                "source": "handbook_2026.pdf",
                "page": 1,
                "text": "Full-time staff earn 20 days of annual leave.",
                "embedding": [0.9, 0.1, 0.0, 0.0],
            }
        ],
    )
    hits = await search_tenant_chunks(
        client,
        tenant_id="acme-corp",
        query_vector=[0.88, 0.12, 0.0, 0.0],
        department="HR",
        min_date_ts=1767225600,
    )
    print(hits)


if __name__ == "__main__":
    asyncio.run(demo_local())
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Line-by-Line Walkthrough (Why Each Detail Matters)}}$
* $\color{#0288D1}\blacktriangleright$ **`uuid.uuid5(uuid.NAMESPACE_URL, c["chunk_key"])`:** Qdrant point IDs must be unsigned integers or valid UUIDs (not arbitrary strings like `"handbook#p1#c0"`). Using deterministic `uuid5` keeps re-upserts `100%` idempotent!
* $\color{#0288D1}\blacktriangleright$ **`hnsw_config=HnswConfigDiff(payload_m=16, m=0)` + `is_tenant=True`:** Qdrant's flagship multi-tenant tuning pattern! Setting `m=0` skips building a massive cross-tenant global graph, while `payload_m=16` builds fast dedicated HNSW edges inside each tenant's partition!
* $\color{#0288D1}\blacktriangleright$ **`on_disk=True` + `ScalarQuantization(INT8, always_ram=True)` + `rescore=True, oversampling=2.0`:** Keeps bulky `float32` originals on cheap SSD while keeping `4×` smaller `INT8` copies hot in RAM — and rescores `2×` candidates with exact `float32` so accuracy stays virtually untouched!
* $\color{#0288D1}\blacktriangleright$ **`AsyncQdrantClient(":memory:")`:** Lets you test your real filter logic, schema, and `tenant_id` isolation inside `pytest` in milliseconds without spinning up Docker!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Architectural Variations — Mini-References}}$

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) Vector Compression: Full float32 vs. Scalar (INT8) vs. Binary Quantization}}$
* **Full `float32` (Quantization Off):**
  * **Key Features:** `4` bytes per dimension; maximum exact precision; zero compression overhead.
  * **✅ Use when:** Collections under `~500K–1M` vectors that already fit comfortably inside RAM.
  * **🚫 Avoid when → enable Scalar `INT8`:** Memory bills climb as you cross multi-million vector scale.
  * **⚠️ Gotcha:** `10M × 1536D × 4 bytes` = `~61 GB` raw vectors (plus HNSW overhead = `~90–110 GB` RAM!).
* **Scalar Quantization (`INT8` — `🟢 Core at Scale`):**
  * **Key Features:** Compresses each float from `4` bytes → `1` byte (**`4×` RAM savings**); pairs seamlessly with `always_ram=True`, `on_disk=True`, and `rescore=True` (`oversampling=2.0`).
  * **✅ Use when:** `1M–50M+` vectors where cutting RAM `4×` dramatically shrinks server/cloud bills while preserving `~98–99%` recall.
  * **🚫 Avoid when → keep full `float32`:** Tiny collections (`< 200K` points) where RAM is already negligible.
  * **⚠️ Gotcha:** Always re-verify `Recall@5` (Lesson `2.1.05`) after enabling and keep `rescore=True`!
* **Binary Quantization (`1-bit` — `🟡 Ultra-Scale`):**
  * **Key Features:** Shrinks each dimension to `1` single bit (**`32×` RAM reduction**!) and uses CPU bitwise instructions for blazing speed.
  * **✅ Use when:** `20M–500M+` high-dimensional normalized vectors (`>= 1024D`, such as OpenAI `1536D`/`3072D`) paired with `oversampling=3.0–4.0` + `rescore=True`.
  * **🚫 Avoid when → use Scalar `INT8`:** Low-dimensional vectors (`<= 384D`), where 1-bit quantization loses too much accuracy.
  * **⚠️ Gotcha:** Requires higher `oversampling` (`3×–4×`) during rescoring to protect recall.

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) Multi-Tenancy: Payload Filtering (}}$ `is_tenant=True` $\color{#283593}{\textsf{) vs. Collection-Per-Tenant vs. Pinecone Namespaces}}$
* **Single Collection + `is_tenant=True` Payload Filter (`🟢 Qdrant Default`):**
  * **Key Features:** Lowest memory/metadata overhead across thousands of tenants; Qdrant physically collocates each tenant's vectors on disk; even supports **nested** metadata filtering and cross-tenant admin analytics when authorized.
  * **✅ Use when:** SaaS platforms with `50` to `100,000+` customers (highly cost-efficient compared to per-tenant collections and competitive with Pinecone Namespaces!).
  * **🚫 Avoid when → use Collection-Per-Tenant:** A VIP regulated client demands physically separate hardware, separate backup lifecycles, or custom vector dimensions.
  * **⚠️ Gotcha:** **One forgotten `tenant_id` filter leaks cross-tenant data silently!** Enforce `tenant_id` inside one central repository function with mandatory validation (never raw ad-hoc queries).
* **Qdrant Deployment Options (Self-Host vs. Qdrant Cloud on Azure Marketplace):**
  * **Self-Host (Docker / Kubernetes):** `docker run -p 6333:6333 qdrant/qdrant` — total data sovereignty, zero SaaS markup, ideal for air-gapped VPCs.
  * **Qdrant Cloud on Azure Marketplace (Road Map Production Target):** Managed clusters deployed directly inside your chosen Azure region with **unified Azure Marketplace billing** and **Azure Private Link** connectivity (zero public internet egress!).

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Qdrant's Filtered Search Beats Naive Post-Filtering}}$
> Remember **post-filter starvation** in `pgvector` (Lesson `2.2.01`)? Qdrant tackles filtered search structurally: when you create a **payload index** (and especially `is_tenant=True` with `payload_m=16`), Qdrant adds dedicated **filter-aware links** right inside its HNSW graph! During search, the graph walker checks the filter condition **at every hop** and follows edges connecting matching points — so even a `1%`-selectivity filter returns exact `top_k` results in milliseconds without ever starving down to `0` rows!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Qdrant is the architectural sweet spot whenever a team needs **dedicated vector performance without closed-source lock-in**:
* **Fast Local-to-Cloud Dev Loop:** Develop and run `pytest` offline with `AsyncQdrantClient(":memory:")`, ship staging in Docker, and scale production on **Qdrant Cloud via Azure Marketplace** with zero code changes!
* **Massive RAM Cost Savings:** Turning on Scalar Quantization (`INT8` + `rescore=True`) cuts a `100 GB` memory cluster down to `~25 GB` overnight.
* **Future-Ready Engine (`1.20.x`):** Qdrant natively supports **sparse/BM25 (`TextQuery`)** for Hybrid Search (Module 2.3) **and** **multi-vector embeddings** for Vision RAG (`2.4.02 ColPali`) inside the exact same collection!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Lesson `2.2.04` (`Weaviate` `[OPTIONAL]`):** One quick awareness pass over the final vector store + a unified **4-Vector-DB Architect Comparison Table** (`pgvector` vs. `Pinecone` vs. `Qdrant` vs. `Weaviate`).
> * **Defer to Lesson `2.2.05` (`Egress and Cost Architecture`):** Exact RAM and monthly cloud bill calculations comparing `pgvector`, Pinecone Serverless, and Qdrant Scalar `INT8` at `1M` vs. `10M` chunks.
> * **Defer to Module `2.3` (`2.3.01`–`2.3.03`):** Hybrid BM25 + Dense search and Cross-Encoder Reranking.
> * **Defer to Phase 4 (`4.3`):** Automated multi-tenant data-leakage security tests in CI.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Recommended Default}}$ | $\color{#BF360C}\textsf{\textbf{Switch to Alternative When...}}$ |
| :--- | :---: | :--- | :--- |
| **Deployment Mode** | `🟢 Core` | **Qdrant Cloud (Azure Marketplace)** or **Docker/K8s** | **Local `:memory:` / `path=`** strictly for dev and fast `pytest` suites |
| **Quantization** | `🟢 Core` | **Scalar `INT8` + `rescore=True`** (`>= 1M` vectors) | **Off (`float32`)** if `< 500K` vectors · **Binary** if `> 20M` high-dim vectors |
| **Multi-Tenancy** | `🟢 Core` | **1 Collection + `is_tenant=True` Payload Filter** | **Collection-per-tenant** only for hard physical/regulatory separation |
| **Qdrant vs. Siblings** | `🟢 Core` | **Qdrant** for open-source + rich filtering + quantization | **`pgvector`** if already on Postgres · **`Pinecone`** for zero-ops managed SaaS |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20SILENT%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

### $\large\color{#880E4F}\blacktriangleright\space\color{#AD1457}{\textsf{Part A — Common Runtime Errors and Fixes}}$

| $\color{#880E4F}\textsf{\textbf{What You See}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `AttributeError: 'QdrantClient' object has no attribute 'search'` | Called removed legacy `.search()` method from old tutorials | Use **`client.query_points(...).points`** |
| `ValueError: invalid point id "handbook#p1"` | Qdrant requires unsigned integers or valid UUID strings as point IDs | Generate deterministic UUIDs via `str(uuid.uuid5(uuid.NAMESPACE_URL, key))` |
| `Wrong vector size: expected 1536, got 3072` | Collection `VectorParams(size=...)` mismatches embedding model | Align `size=` with Lesson `2.1.04` `EMBEDDING_DIM` |
| Warning installing `qdrant-client[orjson]` | `[orjson]` extra was removed in `1.20.1` (`CVE-2026-111182`) | Install plain `pip install qdrant-client` |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Part B — Silent Production Failure Modes (Zero Exceptions, Critical Risk)}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Missing}}$ `tenant_id` $\color{#B71C1C}{\textsf{Filter Causes Cross-Tenant Data Leakage!}}$
> In a shared single-collection design, omitting `FieldCondition(key="tenant_id", ...)` from a search helper raises **zero error** — it happily searches across **every customer's private documents** and returns Tenant B's salaries inside Tenant A's answer! **Fix:** Route every query through one mandatory `search_tenant_chunks(tenant_id=...)` wrapper that raises `ValueError` if `tenant_id` is empty, and add automated cross-tenant isolation tests in `pytest`!

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 2 — Filtering High-Cardinality Fields Without a Payload Index}}$
> Filtering on `tenant_id`, `department`, or `date_ts` works cleanly with zero errors even if you forgot `create_payload_index(...)` — yet once your collection hits millions of points, Qdrant falls back to slow brute-force payload scanning! Always create `KeywordIndexParams(is_tenant=True)` on `tenant_id` and typed payload indexes on every filtered column.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 3 — Quantizing Without}}$ `rescore=True` $\color{#D84315}{\textsf{or Recall Verification}}$
> Enabling Scalar or Binary Quantization with `rescore=False` silently drops retrieval precision on subtle queries. Always keep `rescore=True` with `oversampling >= 2.0`, and verify `Recall@5` against your Lesson `2.1.05` Golden Set!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```python
# pip install "qdrant-client>=1.20.1"   (NO [orjson] extra!)
from qdrant_client import AsyncQdrantClient, models

client = AsyncQdrantClient(":memory:")  # Or url="https://<cluster>.cloud.qdrant.io", api_key=...
await client.create_collection("docs",
    vectors_config=models.VectorParams(size=1536, distance=models.Distance.COSINE, on_disk=True),
    quantization_config=models.ScalarQuantization(
        scalar=models.ScalarQuantizationConfig(type=models.ScalarType.INT8, always_ram=True)))
await client.create_payload_index("docs", "tenant_id",
    models.KeywordIndexParams(type=models.KeywordIndexType.KEYWORD, is_tenant=True))
hits = (await client.query_points("docs", query=q_vec, limit=5,
    query_filter=models.Filter(must=[models.FieldCondition(key="tenant_id", match=models.MatchValue(value=tid))]),
    search_params=models.SearchParams(
        quantization=models.QuantizationSearchParams(rescore=True, oversampling=2.0)))).points
```

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> Expect *"How do you cut vector RAM by 4× in Qdrant without wrecking recall, and how does Qdrant multi-tenancy compare to Pinecone Namespaces?"*
> **Winning Senior Answer:** *"Enable **Scalar Quantization (`INT8`, `always_ram=True`)** with original `float32` vectors `on_disk=True` and **`rescore=True` + `oversampling=2.0`** — cutting RAM `4×` while keeping near-exact recall, verified via Recall@5. For multi-tenancy, Qdrant uses **one shared collection + `is_tenant=True` payload index (`payload_m=16, m=0`)**, physically grouping tenant vectors just like Pinecone Namespaces while keeping open-source self-hosting, `:memory:` tests, and Azure Marketplace flexibility."*

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question 1 (RAM Overflow Recovery):**
Your Qdrant collection just crossed **20 million `1536D` vectors** (`~120 GB` raw floats + HNSW) and no longer fits inside your cluster's `64 GB` RAM, causing latency to spike. Which Qdrant feature cuts the RAM footprint by **`4×`**, how does it protect retrieval accuracy, and what Lesson `2.1.05` step must you run right after?

**Question 2 (Multi-Tenant Design Comparison):**
Compare **Qdrant `is_tenant=True` payload filtering** vs. **Pinecone Namespaces** for a 1,000-customer SaaS RAG app — what is the #1 **security failure mode** you must guard against in Qdrant's shared collection?

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Explanations</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Solving the 20M-Vector RAM Crunch:}}$
* **Feature:** Enable **Scalar Quantization (`INT8`, `always_ram=True`)** while setting `on_disk=True` for original `float32` vectors — cutting hot RAM usage **`4×`** (`~120 GB → ~30 GB`), fitting cleanly back inside your `64 GB` RAM!
* **How accuracy is protected:** Qdrant runs a fast two-pass search — Pass 1 shortlists `2×` (`oversampling=2.0`) candidates using compressed `INT8` vectors in RAM; Pass 2 (**`rescore=True`**) fetches **only those few original `float32` vectors** from SSD to compute exact final rankings.
* **Mandatory check:** Re-run your frozen Golden Set (`Recall@5` and `MRR` from Lesson `2.1.05`) to confirm the tiny compression trade-off stays within your SLO!

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Qdrant Payload Filters vs. Pinecone Namespaces:}}$
* **Comparison:** Both avoid creating 1,000 separate indexes/collections. Pinecone uses logical **Namespaces** in a closed managed service; Qdrant uses **one shared collection + `KeywordIndexParams(is_tenant=True)` (`payload_m=16, m=0`)**, achieving dedicated per-tenant graph performance while staying open-source (Docker, Kubernetes, or Qdrant Cloud on Azure Marketplace).
* **#1 Security Trap in Qdrant:** Because all tenants live in the same collection, **forgetting the `tenant_id` filter on any query route silently leaks other customers' private chunks**! Guard it strictly inside one central repository method that rejects missing `tenant_id` values and validate isolation in `pytest`.

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{What's Next?}}$
You now know the **Big Three** production vector stores (`pgvector`, `Pinecone`, and `Qdrant`) that cover ~85% of enterprise JDs. Before we compare all their cloud bills and hidden egress traps in Lesson 05, let's take one crisp **`[OPTIONAL — AWARENESS]`** tour of the fourth major store — **Weaviate** — and lock in our **Unified 4-Vector-DB Architect Decision Matrix**!

Continue to **[04 — Weaviate (Optional Awareness) →](04%20Weaviate.md)**.

</details>
