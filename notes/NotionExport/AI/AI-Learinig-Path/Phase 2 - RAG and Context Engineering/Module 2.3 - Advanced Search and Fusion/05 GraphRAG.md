# $\Huge\color{#0D47A1}{\textsf{05 — GraphRAG (Optional Architect Awareness)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-OPTIONAL%20%E2%80%94%20ARCHITECT%20AWARENESS%20(~40%25%20JD)-757575?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Track-Mandatory%20Concept%20%2F%20Optional%20Build-00838F?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.3** · **Lesson 5 of 6** · [← 04 Contextual Compression (Optional)](04%20Contextual%20Compression.md) · [Phase 2 Index](../README.md) · [Next: 06 Milestone — Hybrid Enterprise Search →](06%20Milestone%20-%20Hybrid%20Enterprise%20Search.md)

> [!NOTE]
> ### ⚪ $\color{#0D47A1}{\textsf{Fast Track vs. Full Track — Mandatory Architect Awareness}}$
> GraphRAG appears in **~40% of AI Architect job descriptions** as a **system-design decision topic**: you **must** know *what it is*, *the exact 2 question types where it beats Hybrid RAG*, *why its indexing bill is 10–50× higher*, and *its entity-resolution trap*. Hands-on implementation is optional unless your target employer explicitly builds knowledge-graph retrieval!

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** Even with Hybrid Search (`02`), Cross-Encoder Reranking (`03`), and Compression (`04`), standard RAG retrieves **isolated chunks**. That nails single-fact lookups (*"What is our refund window?"*). Yet watch standard RAG hit a brick wall on **two real enterprise questions**:
  1. **Multi-Hop Queries:** *"If the Shenzhen plant making Part `P-12` shuts down, which enterprise customers' orders are delayed?"* Document A links `Plant → Part`, Document B links `Part → Product`, and Document C links `Product → Customer` — **no single chunk mentions both Shenzhen and the customer!**
  2. **Global / Corpus-Wide Thematic Queries:** *"What are the top 5 recurring failure themes across all 1,000 incident postmortems from 2026?"* Fetching 5 chunks out of 1,000 cannot possibly see the whole forest!
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Module 1.3 (Structured Outputs):** Extracting typed `(Entity, Relationship, Entity)` triples reliably via Pydantic / JSON schema.
  * **Lessons 2.3.01–2.3.03 (Hybrid + Rerank):** Understanding standard chunk retrieval's exact ceiling so you know *when* to reach for a graph!
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Senior-level system-design judgment in architecture reviews — knowing when **Hybrid RAG** wins vs. when **GraphRAG** (or **Hybrid Vector + Graph**) earns its higher indexing cost.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Knowledge\ Graph}$ | Storing facts as **Entities** (nodes: people, plants, parts, companies) linked by typed **Relationships** (edges: `SUPPLIES`, `USED_IN`, `BOUGHT`). |
| $\color{#0D47A1}\mathbf{NER\ and\ Relation\ Extraction}$ | Using an LLM at index time to read raw chunks and output structured `(Subject) —[RELATION]→ (Object)` triples. |
| $\color{#0D47A1}\mathbf{Multi\text{-}Hop\ Query}$ | A question answered only by walking `2, 3, or 4` consecutive relationship edges across separate source documents. |
| $\color{#0D47A1}\mathbf{Community\ Detection\ (Leiden)}$ | Grouping tightly connected graph nodes into topic clusters, then pre-generating an LLM **Community Summary** per cluster (for global corpus questions!). |
| $\color{#0D47A1}\mathbf{Entity\ Resolution}$ | Merging aliases (`"IBM"`, `"IBM Corp."`, `"International Business Machines"`) into **one** canonical node so graph paths do not break! |
| $\color{#0D47A1}\mathbf{Cypher}$ | The SQL-like query language used by **Neo4j** to walk graph hops cleanly (e.g., `(a)-[:SUPPLIES]->(b)`). |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Standard Hybrid RAG is like pulling the **5 best individual folders** out of a filing cabinet. **GraphRAG** is a **detective's string-and-pins evidence board** covering the entire wall:

* Every company, part, person, and contract is a **pushpin (Node)**; every fact linking two things is a **red string (Edge)**.
* To answer a **multi-hop** question (*"Who gets hit if Shenzhen shuts down?"*), you do not guess which 5 folders to pull — you simply **put your finger on the Shenzhen pin and follow the red strings** (`Shenzhen → Part P-12 → Server X9 → Customer Acme`)!
* To answer a **global** question (*"What are the big themes across 1,000 reports?"*), you step back and read the **sticky-note summary** pinned above each dense cluster of strings (**Community Summary**)!

```mermaid
flowchart LR
    subgraph COMM["📌 Community Cluster Summary (Pre-Generated for Global Questions!)"]
        direction LR
        S["🏭 <b>Supplier</b><br/><code>Shenzhen Fab</code>"]
        P["⚙️ <b>Part</b><br/><code>Part P-12</code>"]
        PR["💻 <b>Product</b><br/><code>Server X9</code>"]
        C["🏢 <b>Customer</b><br/><code>Acme Corp</code>"]

        S -- "SUPPLIES<br/>(Doc A)" --> P
        P -- "USED_IN<br/>(Doc B)" --> PR
        PR -- "BOUGHT_BY<br/>(Doc C)" --> C
    end

    style S fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style P fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style PR fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style C fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Standard RAG retrieves *isolated passages*; GraphRAG retrieves *connections and whole-corpus themes*.** Reach for GraphRAG when the answer lives in the **edges between documents**, not inside any one chunk!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works (2 Real Architectures + Cost Math)}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 Architecture A — Microsoft GraphRAG (Community Summaries for Global Questions)}}$

1. **Offline Entity and Relation Extraction:** An LLM reads every chunk and emits structured `(Entity, Type, Description)` nodes and `(Source, Relation, Target)` edges.
2. **Entity Resolution and Merge:** Deduplicates aliases and combines descriptions across documents into one unified graph.
3. **Leiden Community Detection:** Clusters densely connected nodes into hierarchical communities and prompts an LLM to write a **Community Summary** for each cluster.
4. **Two Query Modes:**
   * **Local Search:** Finds starting entities via vector search → walks `1–2` graph hops + pulls attached source chunks (great for multi-hop entity questions!).
   * **Global Search (Map-Reduce):** Reads relevant **Community Summaries** across the entire corpus and synthesizes a holistic answer (impossible in standard top-5 RAG!).

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Architecture B — Neo4j + Hybrid Vector-Graph Retrieval (Illustrative Cypher)}}$

In enterprise stacks already using **Neo4j** (which also has native vector indexes!), you run **multi-hop Cypher traversal** alongside vector search:

```python
# pip install neo4j   (Illustrative awareness sketch — also integrates with langchain-neo4j)
from neo4j import GraphDatabase

CYPHER_MULTI_HOP = """
MATCH (s:Supplier {name: $supplier})-[:SUPPLIES]->(p:Part)-[:USED_IN]->(prod:Product)<-[:BOUGHT]-(c:Customer)
RETURN s.name AS supplier, p.code AS part, prod.name AS product, c.name AS customer
"""

with GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password")) as driver:
    records, _, _ = driver.execute_query(CYPHER_MULTI_HOP, supplier="Shenzhen Fab")
    for row in records:
        print(f"{row['supplier']} -> {row['part']} -> {row['product']} -> Impacted: {row['customer']}")
```

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 The Indexing Cost Math Every Architect Must Quote}}$

Why doesn't every company use GraphRAG by default? **Look at the offline indexing bill for `10,000` chunks (`~5M` tokens):**

| $\color{#4A148C}\textsf{\textbf{Pipeline}}$ | $\color{#0D47A1}\textsf{\textbf{Offline Indexing Work}}$ | $\color{#BF360C}\textsf{\textbf{Relative Indexing Cost}}$ | $\color{#1B5E20}\textsf{\textbf{Best For}}$ |
| :--- | :--- | :---: | :--- |
| **Standard Hybrid RAG** | Embed `5M` tokens once (`text-embedding-3-small`) + BM25 index | **`1×` (pennies — ~$0.10)** | `90%` of enterprise factual Q&A |
| **GraphRAG** | LLM NER + Relation extraction on **every** chunk + Entity Resolution + Community Summaries (`10M–25M` LLM tokens!) | **`10× to 50×+` higher** | High-value supply chain, fraud, intelligence, legal discovery, whole-corpus synthesis |

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Hybrid Vector + Graph Beats Pure Graph Alone}}$
> Pure knowledge graphs compress nuanced prose into stiff triples (`(Acme)-[HAS_FEE]->(15%)`), losing subtle exceptions (*"waived for multi-year renewals signed before Q4"*). The strongest production pattern is **Hybrid Vector + Graph**: traverse the graph to discover *which* connected entities and `doc_id`s matter, then retrieve their **exact underlying text chunks** via your vector index so your LLM answers with full nuance and citations!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* **Default to Hybrid + Rerank RAG (`2.3.02`–`2.3.03`)** for almost all company knowledge bases.
* **Propose GraphRAG selectively** when domain experts explicitly ask **multi-hop dependency questions** (supply chain, cybersecurity attack graphs, biomedical drug-gene-disease links, corporate ownership/fraud rings) or **whole-corpus thematic synthesis** — and confirm budget for `10–50×` higher indexing costs!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Lesson `2.3.06` (`Milestone — Hybrid Enterprise Search`):** Hands-on verification of our core `BM25 + Dense + RRF + Rerank` pipeline.
> * **Defer to Phase 3 (`3.1` and `3.3`):** Building **Agentic Multi-Hop Retrieval** with LangGraph tools (where an agent iteratively issues 2–3 standard Hybrid RAG searches to bridge hops *without* paying to pre-build a full knowledge graph!).

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Question Type}}$ | $\color{#0D47A1}\textsf{\textbf{Best Retrieval Architecture}}$ |
| :--- | :--- |
| Single-fact lookup (*"What is the travel per diem?"*) | **Standard Hybrid + Rerank RAG** (`10–50×` cheaper!) |
| Multi-hop across 3–4 disparate docs (*"Plant → Part → Product → Customer"*) | **GraphRAG (Neo4j / Local Search)** or Phase 3 Agentic Multi-Step RAG |
| Whole-corpus global synthesis (*"Top risks across all 1,000 filings?"*) | **Microsoft GraphRAG (Leiden Community Summaries)** |
| Need connected entities **and** verbatim legal quotes | **Hybrid Vector + Graph** (graph finds `doc_id`s → vector pulls exact text!) |

---

![Errors](https://img.shields.io/badge/DEBUGGING-SILENT%20PRODUCTION%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Silent Production Traps}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Entity Duplication Disconnecting Multi-Hop Paths!}}$
> Without an **Entity Resolution** step, an LLM reading 500 PDFs creates `"IBM"`, `"IBM Corp"`, and `"International Business Machines"` as **three separate isolated nodes**! Zero error occurs — yet Cypher multi-hop traversal from `"IBM"` silently misses every contract attached to `"IBM Corp"`! Always run alias canonicalization / embedding clustering before merging nodes.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 2 — Over-Engineering GraphRAG for Simple Policy FAQ}}$
> Deploying GraphRAG on an HR or customer-support FAQ burns `10–50×` more indexing tokens, breaks on frequent document edits (stale zombie edges without `doc_id` provenance!), and rarely beats plain Hybrid + Rerank RAG!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
WHAT IT IS:    LLM extracts (Entity)-[RELATION]->(Entity) knowledge graph + Leiden community summaries
WINS ON:       (1) Multi-hop chains across separate docs   (2) Global whole-corpus thematic summaries
LOSES ON:      Simple single-fact Q&A (10–50x higher indexing LLM bill + graph update complexity!)
TOOLS:         Microsoft GraphRAG (community summaries)  |  Neo4j + Cypher (multi-hop + hybrid vector)
TOP TRAP:      Entity Duplication ("IBM" != "IBM Corp") silently breaks multi-hop paths -> resolve entities!
```

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question:** Name **(a)** one **multi-hop** question and **(b)** one **global thematic** question where GraphRAG beats standard Hybrid RAG — and explain the **two biggest practical reasons** (cost + data quality) you still avoid GraphRAG for a standard HR policy bot.

<details>
<summary><b>🔍 Click to Reveal the Answer and Architectural Trade-Offs</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Where GraphRAG Wins:}}$
* **(a) Multi-Hop:** *"If supplier **Shenzhen Fab** halts Part **P-12**, which downstream **products** and **enterprise customers** are impacted?"* No single document contains the entire chain — Neo4j/GraphRAG traverses `(Supplier)→(Part)→(Product)←(Customer)` across separate files.
* **(b) Global Thematic:** *"What are the top 5 recurring root causes across all 1,000 incident postmortems from 2026?"* Standard top-5 RAG only sees 0.5% of the corpus; Microsoft GraphRAG synthesizes pre-built **Leiden Community Summaries** across the entire graph.

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Why Avoid GraphRAG on an HR Policy Bot:}}$
1. **10–50× Indexing Cost:** Running LLM entity/relation extraction and community summarization on every chunk costs far more than penny-cheap embedding + BM25 indexing (especially when policies change weekly!).
2. **Entity Resolution & Maintenance Overhead:** Duplicate entity nodes (`"Acme"` vs. `"Acme Inc."`) silently sever graph hops, and deleting/updating edges cleanly when a single PDF changes is much harder than deleting chunks by `doc_id`.

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{Ready to Prove Module 2.3 Works in Real Code!}}$
You now know the entire **Advanced Search and Fusion** stack (`BM25` + `Dense` + `RRF` + `Cross-Encoder Rerank`, plus Compression & GraphRAG awareness). Time to run our **2-Stage Milestone** and watch **`Precision@5` and `MRR`** climb right on your terminal!

Continue to **[06 — Milestone: Hybrid Enterprise Search →](06%20Milestone%20-%20Hybrid%20Enterprise%20Search.md)**.

</details>
