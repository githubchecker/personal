# $\Huge\color{#0D47A1}{\textsf{03 — Chunking Strategies}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(JD%20VERIFIED)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Top%20Quality%20Lever-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.1** · **Lesson 3 of 6** · [← 02 Document Ingestion Pipeline](02%20Document%20Ingestion%20Pipeline.md) · [Phase 2 Index](../README.md) · [Next: 04 Embedding Model Selection →](04%20Embedding%20Model%20Selection.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** After Lesson 02, your mailroom ingestion pipeline outputs 500 pages of clean Markdown and text stamped with metadata. Now you hit a fundamental trade-off: embed a whole 50-page chapter into **one single vector** and its meaning blurs into useless average mush (a single list of `1536` numbers cannot represent 40 distinct topics!). On the other extreme, embed every **single sentence** alone and chunks lose all surrounding context (*"The limit is 30 days"* — 30 days of what?). **Chunking** cuts documents into right-sized, coherent passages so every stored vector represents **one sharp, retrievable idea**.
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Module 0.3 (Core AI Constructs):** Token counting with `tiktoken` (why tokens, not raw characters, control AI budgets).
  * **Lesson 02 (Document Ingestion Pipeline):** Clean Markdown output (with `#` headings and `| table |` blocks) plus `{doc_id, source, page}` metadata.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Clean, context-rich chunks sized safely for **Embedding Model Selection** (Lesson 04), measurable before-and-after experiments in **Retrieval Evaluation** (Lesson 05), and the **Module 2.1 Milestone** (Lesson 06).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why Care as an AI Engineer / Architect?}}$** **Chunking is the single biggest quality lever in RAG.** Most real-world *"our RAG gives vague or incomplete answers"* complaints turn out to be bad chunking — not a weak LLM. Choosing *"which chunking strategy for which document type"* is an explicit **Architect Decision** in the Road Map and a staple interview question.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI vocabulary also lives in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Chunk}$ | One small, self-contained passage cut from a document — the atomic unit you embed, store, and retrieve. |
| $\color{#0D47A1}\mathbf{Chunk\ Size}$ | The maximum length of each chunk, ideally measured in **tokens** (e.g., `300–600` tokens) rather than raw characters. |
| $\color{#0D47A1}\mathbf{Overlap}$ | Repeating the final `10–15%` of chunk `N` at the start of chunk `N+1` so a fact landing on a cut survives whole in at least one chunk. |
| $\color{#0D47A1}\mathbf{Separator\ Hierarchy}$ | An ordered list of preferred break points (`paragraph → line → sentence → word`) tried from biggest to smallest. |
| $\color{#0D47A1}\mathbf{Recursive\ Splitting}$ | Trying the largest natural separator first, and falling back to smaller separators only when a piece is still too big. |
| $\color{#0D47A1}\mathbf{Document\text{-}Aware\ Chunking}$ | Splitting along the file's own structure — Markdown headings (`##`), code functions, page breaks, and intact tables. |
| $\color{#0D47A1}\mathbf{Semantic\ Chunking}$ | Embedding consecutive sentences and placing a cut wherever the meaning similarity suddenly drops (a topic shift). |
| $\color{#0D47A1}\mathbf{Parent\text{-}Child\ (Small\text{-}to\text{-}Big)}$ | Searching on **small** precise child chunks (`~150` tokens), then handing the LLM their larger **parent** chunk (`~800` tokens) for rich context. |
| $\color{#0D47A1}\mathbf{Contextual\ Retrieval}$ | Prepending a short situating header or LLM summary to every chunk *before* embedding so no chunk loses track of what document/section it came from. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Imagine indexing a two-hour movie so viewers can jump straight to any moment. You would **never** index the entire movie as one giant blob (too vague to pinpoint anything), and you would **never** index 172,800 individual video frames (one frozen frame makes zero sense on its own).

Instead, you cut the movie into **scenes** — each scene is one complete, self-contained idea. If you slice blindly every 60 seconds on a stopwatch, you cut right through the middle of an actor's sentence. Cut at **natural scene breaks** instead, and let each clip **overlap** by two seconds at the edges so no line spoken across a cut is ever lost.

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **You are optimizing for one golden goal:** every chunk must hold **one sharp, self-contained idea** that an embedding model can pinpoint accurately *and* an LLM can understand without guessing what came before it.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 The Old / Painful Way vs. Smart Chunking}}$

```diff
- ❌ FRAGILE: Blind character slicing with zero overlap
- chunks = [text[i : i + 1000] for i in range(0, len(text), 1000)]
-    • Slices mid-word ("...refund window is 3" | "0 days from delivery...")
-    • Splits Markdown table headers away from their numbers
-    • Leaves orphan chunks with no section title ("The penalty is 15%.")

+ ✅ PRODUCTION: Token-aware, structure-respecting chunking with overlap + context headers
+    • Breaks at headings, intact tables, paragraphs, and sentences first
+    • Measures size in TOKENS (aligned to your embedder's max_tokens cap)
+    • Keeps 10–15% overlap AND prepends [Document > Section] context before embedding
```

```mermaid
flowchart LR
    DOC["📄 <b>Clean Extracted Doc</b><br/><code>Markdown / Text + Metadata</code>"]
    DEC{"🧭 <b>What Kind of Document?</b>"}

    S1["📏 <b>1. Fixed-Size</b><br/><code>Token Baseline</code>"]
    S2["🔁 <b>2. Recursive (Default)</b><br/><code>Paragraph → Line → Word</code>"]
    S3["🏗️ <b>3. Document-Aware</b><br/><code>Headers · Code · Atomic Tables</code>"]
    S4["🧠 <b>4. Semantic</b><br/><code>Cut on Meaning Drops</code>"]
    S5["👨‍👧 <b>5. Parent-Child</b><br/><code>Match Small → Send Big</code>"]
    S6["🏷️ <b>6. Contextual Prefix</b><br/><code>Add [Doc &gt; Section] Note</code>"]

    EMB["🔢 <b>Lesson 04: Embedder</b><br/><code>Sharp Meaning Vectors</code>"]

    DOC --> DEC
    DEC -- "Uniform / Baseline" --> S1 --> S6
    DEC -- "General Prose" --> S2 --> S6
    DEC -- "Markdown / Code / Tables" --> S3 --> S6
    DEC -- "Drifting Long Prose" --> S4 --> S6
    DEC -- "Dense Legal / Tech" --> S5 --> S6
    S6 --> EMB

    style DOC fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style DEC fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style S1 fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#37474F
    style S2 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style S3 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style S4 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style S5 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style S6 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style EMB fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (90% of Production RAG):** `RecursiveCharacterTextSplitter.from_tiktoken_encoder` (`300–500` tokens, `10–15%` overlap), `MarkdownHeaderTextSplitter` (chained with recursive caps + atomic table preservation), and **Contextual Chunk Headers** (`[Doc Title > Section]`).
> * $\color{#FFB300}\blacktriangleright$ **Occasional (High-Value Upgrades):** **Parent-Child (Small-to-Big)** retrieval for dense legal/policy/technical manuals, and **LLM-Written Contextual Retrieval** (with prompt caching) when recall still stalls.
> * $\color{#757575}\blacktriangleright$ **Reference / Specialized:** **Semantic Chunking** (test against recursive before paying its extra embedding bill!), Proposition Chunking, and Sentence-Window Retrieval.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Strategy 1 — Fixed-Size Token Chunking (The Baseline)}}$

* **What and why:** Cuts text strictly every `N` tokens with a fixed overlap — zero awareness of paragraphs or headings, giving you a fast, predictable baseline to beat.
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Strictly deterministic token counts — easy to forecast embedding and storage bills.
  * $\color{#2E7D32}\bullet$ Ultra-fast, zero extra API calls.
  * $\color{#2E7D32}\bullet$ Completely structure-blind (ignores paragraphs, headings, and tables).
* **Syntax:**

```python
# pip install langchain-text-splitters tiktoken
from langchain_text_splitters import TokenTextSplitter

# 🟡 OCCASIONAL (Baseline): Strict token-count window with 15% overlap
baseline_splitter = TokenTextSplitter(
    encoding_name="cl100k_base",  # Matches OpenAI text-embedding-3-* tokenizer
    chunk_size=400,               # Hard ceiling of 400 tokens per chunk
    chunk_overlap=60,             # Repeat last 60 tokens at start of next chunk
)
chunks = baseline_splitter.split_text(raw_text)
```

* **✅ Use when:** Quick benchmark baseline (Lesson 05), or completely uniform unformatted streams (like raw call transcripts with no paragraphs).
* **🚫 Avoid when → use Strategy 2 (Recursive) or 3 (Document-Aware):** Text has real paragraphs, headings, code, or tables.
* **⚠️ Gotcha:** Setting `chunk_overlap=0` slices facts cleanly across chunk cuts so neither chunk matches queries well — always set `10–15%` overlap.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Strategy 2 — Recursive Splitting (The Production Default)}}$

* **What and why:** Walks down a hierarchy of natural separators `["\n\n", "\n", " ", ""]` — splits by paragraphs first; only if a paragraph is still over `chunk_size`, falls back to lines, then words — preserving natural prose coherence automatically.
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Keeps paragraphs and sentences intact whenever possible.
  * $\color{#2E7D32}\bullet$ `.from_tiktoken_encoder(...)` measures `chunk_size` in **tokens** instead of raw characters.
  * $\color{#2E7D32}\bullet$ Accepts custom `separators=[...]` for domain formats (like `"\n---PAGE---\n"`).
* **Syntax:**

```python
# 🟢 CORE (Production Default): Token-aware recursive splitter
from langchain_text_splitters import RecursiveCharacterTextSplitter

recursive_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    encoding_name="cl100k_base",
    chunk_size=450,    # Sweet spot for most prose: 300–500 tokens
    chunk_overlap=65,  # ~15% overlap protects ideas crossing paragraph cuts
)
chunks = recursive_splitter.split_text(clean_prose)
```

* **✅ Use when:** General prose, articles, support tickets, handbooks — **start here by default!**
* **🚫 Avoid when → use Strategy 3 (Document-Aware):** Documents carry explicit Markdown headings, HTML sections, source code, or financial tables.
* **⚠️ Gotcha:** Calling plain `RecursiveCharacterTextSplitter(chunk_size=500)` **without** `.from_tiktoken_encoder()` counts **characters** (~125 tokens), creating unexpectedly tiny chunks — or if you set `chunk_size=2000` characters on dense code/IDs, it can silently overflow a 512-token embedder!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4 Strategy 3 — Document-Aware Chunking (Headers, Code, Page Breaks and Atomic Tables)}}$

* **What and why:** Splits along the document's own structural grammar — Markdown headers, code functions/classes, page boundaries, and **intact tables** — so structural meaning and citation metadata survive untouched.
* **Key Features:**
  * $\color{#2E7D32}\bullet$ `MarkdownHeaderTextSplitter` captures the full heading trail (`{"h1": "HR Policy", "h2": "Refunds"}`) as structured metadata automatically!
  * $\color{#2E7D32}\bullet$ `RecursiveCharacterTextSplitter.from_language(Language.PYTHON)` respects `class` and `def` boundaries when indexing source code.
  * $\color{#2E7D32}\bullet$ **Atomic Table Preservation:** Isolates Markdown tables (`| col | val |`) so a header row is **never** separated from its numeric rows!
* **Syntax (Two-Stage Header Split + Table-Safe Size Cap):**

```python
# 🟢 CORE: Structure-aware Markdown splitting + atomic table protection + size cap
import re
from langchain_text_splitters import (
    Language,
    MarkdownHeaderTextSplitter,
    RecursiveCharacterTextSplitter,
)

# 1) Split cleanly on Markdown headings (output from Docling or Azure Doc Intel!)
header_splitter = MarkdownHeaderTextSplitter(
    headers_to_split_on=[("#", "h1"), ("##", "h2"), ("###", "h3")],
    strip_headers=False,  # Keep heading text inside the chunk so the embedder sees it!
)

# 2) Secondary token cap for overly long sections (chaining prevents giant chunks!)
prose_cap = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    encoding_name="cl100k_base",
    chunk_size=450,
    chunk_overlap=65,
)

TABLE_BLOCK_RE = re.compile(r"((?:^\|.*\|$\n?){2,})", re.MULTILINE)


def chunk_markdown_preserving_tables(md_text: str, page_no: int, source: str) -> list[dict]:
    """Split Markdown by headers, keep tables atomic, and cap long prose safely."""
    final_chunks: list[dict] = []
    sections = header_splitter.split_text(md_text)

    for sec in sections:
        # Build a breadcrumb trail like "HR Policy > Refunds" from header metadata
        breadcrumb = " > ".join(
            sec.metadata[k] for k in ("h1", "h2", "h3") if k in sec.metadata
        )
        # Separate Markdown tables from surrounding prose so tables are NEVER cut mid-row
        parts = TABLE_BLOCK_RE.split(sec.page_content)

        for part in parts:
            part = part.strip()
            if not part:
                continue
            if TABLE_BLOCK_RE.fullmatch(part):
                # Keep the entire table intact as one atomic chunk with its breadcrumb!
                final_chunks.append({
                    "text": f"[{source} | p.{page_no} | {breadcrumb}]\n{part}",
                    "metadata": {**sec.metadata, "page": page_no, "source": source, "is_table": True},
                })
            else:
                for piece in prose_cap.split_text(part):
                    final_chunks.append({
                        "text": f"[{source} | p.{page_no} | {breadcrumb}]\n{piece}",
                        "metadata": {**sec.metadata, "page": page_no, "source": source, "is_table": False},
                    })
    return final_chunks


# Bonus: Code-aware splitting respects Python `class` and `def` boundaries!
code_splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.PYTHON, chunk_size=600, chunk_overlap=80
)
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Line-by-Line Walkthrough}}$
* $\color{#0288D1}\blacktriangleright$ **`strip_headers=False`:** Keeps the actual `#` / `##` heading words inside the chunk text so both dense embeddings and BM25 keyword search (Module 2.3) can match the section title!
* $\color{#0288D1}\blacktriangleright$ **`TABLE_BLOCK_RE.split(...)`:** Detects contiguous Markdown table blocks (`| ... |`) and bypasses the prose splitter so headers (`| Quarter | Revenue |`) always stay attached to their rows (`| Q3 | $18.4M |`).
* $\color{#0288D1}\blacktriangleright$ **Chaining `prose_cap`:** Solves the #1 `MarkdownHeaderTextSplitter` gotcha — a 3,000-token section under one `##` heading gets cleanly capped to `450` tokens instead of overflowing your embedder!
* $\color{#0288D1}\blacktriangleright$ **`[{source} | p.{page_no} | {breadcrumb}]`:** Respects page boundaries (we process page-by-page from Lesson 02) **and** bakes in the cheap Contextual Chunk Header for free!

* **✅ Use when:** Markdown from `Docling` / Azure Document Intelligence, Confluence/Notion wikis, HTML docs, financial reports with tables, or source-code repositories.
* **🚫 Avoid when → use Strategy 2 (Recursive):** Flat unstructured prose (novels, plain transcripts) that have no headings or markup.
* **⚠️ Gotcha:** Never use `MarkdownHeaderTextSplitter` *alone* without chaining a secondary `prose_cap` — one giant 4,000-token section will silently truncate when embedded!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Strategy 4 — Semantic Chunking (Topic-Shift Detection)}}$

* **What and why:** Splits a document into sentences, embeds consecutive sentence windows, and places a chunk boundary whenever the **cosine similarity drops sharply** — signaling that the author just switched topics.
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Variable-length, topic-coherent chunks without relying on headings.
  * $\color{#2E7D32}\bullet$ Configurable breakpoint threshold (e.g., percentile drop in cosine similarity between neighboring sentences).
* **Syntax (Clean Pure-Python Semantic Breakpoint Sketch — Zero Fragile Experimental Packages):**

```python
# 🟡 OCCASIONAL: Pure-Python semantic boundary detection (transparent & framework-free!)
import re
import numpy as np

def semantic_chunk(text: str, embed_fn, drop_percentile: float = 20.0, max_sentences: int = 12) -> list[str]:
    """Split prose where cosine similarity between adjacent sentences drops sharply."""
    sentences = [s.strip() for s in re.split(r"(?<=[.!?])\s+", text) if s.strip()]
    if len(sentences) <= 2:
        return [text]

    vecs = [np.array(v, dtype=np.float32) for v in embed_fn(sentences)]
    # Measure similarity between every neighboring sentence pair (i, i+1)
    sims = [
        float(np.dot(vecs[i], vecs[i + 1]) / (np.linalg.norm(vecs[i]) * np.linalg.norm(vecs[i + 1]) + 1e-9))
        for i in range(len(vecs) - 1)
    ]
    # Lowest similarity values = biggest topic shifts!
    threshold = float(np.percentile(sims, drop_percentile))

    chunks, current = [], [sentences[0]]
    for i, sim in enumerate(sims):
        # Start a new chunk on a sharp topic drop OR if the chunk hits our safety cap
        if sim < threshold or len(current) >= max_sentences:
            chunks.append(" ".join(current))
            current = [sentences[i + 1]]
        else:
            current.append(sentences[i + 1])
    if current:
        chunks.append(" ".join(current))
    return chunks
```

* **✅ Use when:** Long, flowing, heading-free prose (meeting transcripts, essays, research narratives) where topics drift gradually and evals (Lesson 05) prove it beats recursive splitting.
* **🚫 Avoid when → use Strategy 2 (Recursive) or 3 (Document-Aware):** Large corpora on tight ingestion budgets (it embeds every sentence just to split!) or documents that already have clean headings.
* **⚠️ Gotcha:** Without a hard `max_sentences` / `max_tokens` ceiling, a single uniform-topic section can produce a massive 2,000-token chunk that silently truncates in your embedder! Always benchmark against recursive splitting before adopting.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Strategy 5 — Parent-Child Chunking (Small-to-Big Retrieval)}}$

* **What and why:** Solves the fundamental chunk-size tug-of-war! **Small chunks (`~150` tokens)** give razor-sharp embedding matches, while **large chunks (`~800` tokens)** give the LLM rich surrounding context to reason accurately. Parent-Child decouples them: **embed and search the small child, hand the LLM its big parent!**
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Decouples the **retrieval unit** (small child vector) from the **generation unit** (large parent passage).
  * $\color{#2E7D32}\bullet$ Deduplicates parent IDs automatically if two child matches belong to the same parent!
  * $\color{#2E7D32}\bullet$ **Dec 2026 Currency Note:** Legacy tutorials import `from langchain.retrievers import ParentDocumentRetriever`, which raises **`ImportError`** in modern LangChain `1.x` (it moved to `langchain-classic`). Building it in ~20 lines of pure Python is cleaner, faster, and works directly with `pgvector`, Pinecone, or Qdrant!
* **Syntax (Durable Pure-Python Parent-Child Builder):**

```python
# 🟡 OCCASIONAL (High-Impact Upgrade): Pure-Python Parent-Child chunker
from langchain_text_splitters import RecursiveCharacterTextSplitter

def build_parent_child_chunks(raw_text: str, doc_id: str) -> tuple[dict[str, str], list[dict]]:
    """Return (parent_store, child_records) — embed children, serve parents to the LLM."""
    parent_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
        chunk_size=800, chunk_overlap=100
    )
    child_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
        chunk_size=150, chunk_overlap=25
    )

    parent_store: dict[str, str] = {}   # Store in Postgres / Redis / key-value docstore
    child_records: list[dict] = []      # Embed & store in Vector DB with parent_id metadata

    for p_idx, parent_text in enumerate(parent_splitter.split_text(raw_text)):
        parent_id = f"{doc_id}:p{p_idx}"
        parent_store[parent_id] = parent_text

        for c_idx, child_text in enumerate(child_splitter.split_text(parent_text)):
            child_records.append({
                "child_id": f"{parent_id}:c{c_idx}",
                "parent_id": parent_id,
                "text": child_text,  # Embed THIS tiny sharp piece!
            })
    return parent_store, child_records


def resolve_unique_parents(matched_children: list[dict], parent_store: dict[str, str], k: int = 4) -> list[str]:
    """Map retrieved child hits -> deduplicated parent passages preserving rank order."""
    seen: set[str] = set()
    parents: list[str] = []
    for child in matched_children:
        pid = child["parent_id"]
        if pid not in seen:
            seen.add(pid)
            parents.append(parent_store[pid])
        if len(parents) == k:
            break
    return parents
```

* **✅ Use when:** Dense legal contracts, technical specs, or policy manuals where exact clauses are tiny (`1–2` sentences) yet answering accurately requires surrounding exceptions and definitions.
* **🚫 Avoid when → use Strategy 2 or 3:** Chunks are already self-contained (~400 tokens) and you want a single simple store without managing a separate parent lookup table.
* **⚠️ Gotcha:** If you retrieve `k = 5` children and expand each to a `1,500`-token parent without deduplicating or capping parent size, you accidentally inject `7,500` tokens per query — keep parents around `600–800` tokens and always deduplicate `parent_id`!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.7 Strategy 6 — Contextual Retrieval (Giving Orphan Chunks Their Context Back)}}$

Suppose a retrieved chunk says only:
> *"The fee rises by 3% after 30 days."*

30 days of *what*? Which product? Which country? Embedded alone, that chunk is an **orphan** — it will never match *"What is the late invoice penalty for Enterprise tier?"*

**Contextual Retrieval** fixes orphan chunks in two tiers before embedding:

1. **Tier A — Contextual Chunk Headers (`🟢 Core 80/20`, $0 extra cost!):**
   Prepend the document title, page number, and heading path to **every** chunk before embedding (exactly as we did in Section 2.4!):
   `"[2026 Enterprise Billing Policy | p.14 | Late Payment Fees] The fee rises by 3% after 30 days."`
2. **Tier B — LLM-Written Situating Context (`🟡 Occasional`, Anthropic Contextual Retrieval pattern):**
   At index time, send `(whole_document + chunk)` to a fast LLM and ask for a 1–2 sentence situating note, prepend it to the chunk, **then** embed it (and index it in BM25 too!).
   * **✅ Use when:** High-stakes legal, financial, or policy RAG where Tier A headers still miss implicit pronouns (*"the company"*, *"the vendor"*, *"that quarter"*).
   * **🚫 Avoid when → use Tier A Headers:** Short self-contained docs or tight indexing budgets.
   * **⚠️ Gotcha:** Running one LLM call per chunk across a 100-page doc re-sends the whole doc hundreds of times! Always enable **provider prompt caching** (Module 1.3) on the shared document prefix to cut indexing cost by up to `80–90%`.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Related Awareness Techniques (Do Not Over-Engineer Yet)}}$
> * **Proposition Chunking:** Uses an LLM at index time to rewrite prose into atomic standalone facts (*"Acme Corp's Q3 revenue was $18.4M"*). High precision, high indexing cost.
> * **Sentence-Window Retrieval:** Embeds individual sentences, then fetches `±2` neighboring sentences from storage at query time — a lightweight cousin of Parent-Child chunking.

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Token Budgets and Overlap Really Matter}}$
> 1. **Why overlap works:** Suppose the key sentence *"All hardware refunds must be requested within 30 calendar days"* falls right across the 450-token cut line. With `chunk_overlap=0`, Chunk A ends at *"within"* and Chunk B starts at *"30 calendar days"* — neither chunk matches *"refund window"*! With `15%` overlap (~65 tokens), the entire sentence survives intact inside Chunk B.
> 2. **Why tokens beat characters:** Embedding models process **tokens**, not characters (`1` token ≈ `4` English characters, yet dense JSON/URLs/IDs can be `1` token per `1–2` characters!). Counting in tokens via `tiktoken` guarantees chunks never silently exceed the embedder's maximum input length.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

In real production audits, switching a team from blind character slicing (`1000 chars, overlap=0`) to **token-aware structure-preserving chunking + contextual headers (`400 tokens, overlap=60`)** routinely lifts **Recall@5 by `+15` to `+30` percentage points** — with zero changes to the LLM! That exact before-and-after experiment is what you will measure in **Lesson 05** and build in **Lesson 06**.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Lesson 04 (`2.1.04`):** Matching chunk token limits to each embedding model's exact `max_tokens` (e.g., `512` for `bge-large` vs. `8192` for OpenAI `text-embedding-3-*`).
> * **Defer to Lesson 05 (`2.1.05`):** Measuring whether `chunk_size=350` actually beats `chunk_size=800` using leak-free **Recall@K** and **MRR** (never guess!).
> * **Defer to Module 2.4 (`2.4.03`):** Multimodal chunking for charts, figures, and page-as-image captions.
> * **Defer to Phase 4 (`4.4`):** Enabling provider prompt caching at scale for LLM-based Contextual Retrieval cost optimization.

---

![Variations](https://img.shields.io/badge/COMPARISON-ARCHITECT%20DECISION%20PLAYBOOK-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use (Architect Playbook by Document Type)}}$

| $\color{#4A148C}\textsf{\textbf{Document Type}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Recommended Strategy}}$ | $\color{#BF360C}\textsf{\textbf{Starting Size / Overlap}}$ |
| :--- | :---: | :--- | :--- |
| **General Prose / Policies / Support KB** | `🟢 Core` | **Recursive (token-based)** + Contextual Header | `400–500` tokens · `10–15%` overlap |
| **Markdown Wikis (Confluence/Notion/Docling)** | `🟢 Core` | **MarkdownHeaderTextSplitter** + recursive cap | Header sections capped at `450` tokens |
| **Financial Reports / Tables** | `🟢 Core` | **Document-Aware + Atomic Table Preservation** | Keep tables intact; prose at `400` tokens |
| **Source Code Repositories** | `🟢 Core` | **`from_language(Language.*)`** (AST/code-aware) | `500–800` chars/tokens · `10%` overlap |
| **Dense Legal Contracts / Spec Manuals** | `🟡 Occasional` | **Parent-Child** + Contextual Headers (or LLM prefix) | Child `150` tok → Parent `700–800` tok |
| **Long Heading-Free Transcripts / Essays** | `🟡 Occasional` | **Recursive** first; test **Semantic** via Recall@K | `400` tokens (or percentile topic drops) |

> **$\color{#00C853}\blacksquare\ \textsf{Production Rule of Thumb:}$** Start with **Document-Aware + Recursive (`400–500` tokens, `15%` overlap) + Contextual Chunk Headers** (`[Doc | Page | Section]`). Never add Semantic Chunking or LLM Contextual Retrieval until **Lesson 05 evaluation** proves simpler chunking is falling short!

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20SILENT%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

### $\large\color{#880E4F}\blacktriangleright\space\color{#AD1457}{\textsf{Part A — Common Runtime Errors and Fixes}}$

| $\color{#880E4F}\textsf{\textbf{What You See}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ImportError: cannot import name 'ParentDocumentRetriever' from 'langchain.retrievers'` | LangChain `1.x` moved legacy retrievers to `langchain-classic` | Use the clean pure-Python Parent-Child pattern above (or install `langchain-classic`) |
| `BadRequestError: maximum context length exceeded` | One giant Markdown section wasn't capped after header splitting | Always chain a `RecursiveCharacterTextSplitter` cap after `MarkdownHeaderTextSplitter` |
| Chunks are ~4× smaller than expected | Forgot `.from_tiktoken_encoder()` (counted characters instead of tokens) | Use `RecursiveCharacterTextSplitter.from_tiktoken_encoder(...)` |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Part B — Silent Production Failure Modes (Zero Exceptions, Terrible Recall)}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Chunk Exceeds Embedder}}$ `max_tokens` $\color{#B71C1C}{\textsf{(Silent Tail Truncation!)}}$
> Many popular open-source embedding models (such as `BAAI/bge-large-en-v1.5`) have a **`512`-token input ceiling**. If you pass an `800`-token chunk into them, **zero error is raised** — the tokenizer silently deletes the last `288` tokens! Everything at the bottom of every chunk quietly becomes unsearchable. Always keep `chunk_size` safely below your embedder's `max_tokens`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 2 — Context-Orphaned Chunks}}$
> A chunk that reads *"Employees receive 12 weeks paid"* without its heading (`## Parental Leave Policy — UK Office`) embeds as vague generic leave text and silently misses country-specific HR queries. Fix it cheaply by prepending `[Source | Page | H1 > H2]` to every chunk before embedding.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 3 — Splitting Inside Markdown or HTML Tables}}$
> Generic recursive splitters treat every `\n` inside a table as a normal line break. When a table crosses the `500`-token boundary, Chunk #1 keeps the column headers (`| Year | Revenue | Net Margin |`) and Chunk #2 gets orphan numbers (`| 2026 | $42.1M | 19.4% |`) with zero column labels! Isolate tables with regex/layout blocks so every table stays atomic (or repeats its header row if truly gigantic).

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 4 — Zero-Overlap Boundary Slicing}}$
> Setting `chunk_overlap=0` looks tidy in unit tests, yet in real documents roughly `10–15%` of key facts land directly across cut lines and vanish from retrieval silently. Always keep `10–15%` overlap on prose chunks.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
DEFAULT PROSE:       RecursiveCharacterTextSplitter.from_tiktoken_encoder(chunk_size=450, chunk_overlap=65)
MARKDOWN / WIKIS:    MarkdownHeaderTextSplitter(strip_headers=False)  +  secondary token cap  +  atomic tables
SOURCE CODE:         RecursiveCharacterTextSplitter.from_language(Language.PYTHON, chunk_size=600, chunk_overlap=80)
SMALL-TO-BIG:        Parent-Child -> embed 150-tok child, retrieve parent_id -> feed deduplicated 800-tok parent
CHEAP CONTEXT WIN:   Prepend "[Doc Title | p.N | H1 > H2]" to EVERY chunk before embedding!

GOLDEN RULES:
  1. Always size chunks in TOKENS and stay safely under your embedder's max_tokens cap (e.g., <= 450 for 512-tok BGE).
  2. Always keep 10–15% overlap on prose; NEVER slice inside Markdown/HTML tables.
  3. Never pick chunk size by gut feel — measure Recall@5 before and after (Lesson 05)!
```

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> Expect *"How do you decide a chunking strategy for a mixed enterprise corpus?"*
> **Winning Senior Answer:** *"Match strategy to document structure — `MarkdownHeaderTextSplitter` + atomic table protection for structured reports/wikis, token-aware recursive (`350–500` tokens, `15%` overlap) for general prose, and Parent-Child when precise clause lookup needs rich surrounding context. Prepend `[Doc | Page | Section]` headers to prevent orphan chunks, cap size under the embedder's `max_tokens` to prevent silent truncation, and validate every tweak against Recall@K."*

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question 1 (Strategy Selection):**
You are ingesting three different company sources into one RAG platform:
* **(a)** A Markdown engineering wiki with clean `##` headings.
* **(b)** Plain-text customer support chat transcripts with no headings.
* **(c)** Quarterly PDF financial reports converted to Markdown with large revenue tables.

Which chunking strategy do you pick for **(a)**, **(b)**, and **(c)** — and what extra step keeps **(a)** from overflowing your embedder?

**Question 2 (Silent Trap Diagnosis):**
Your legal RAG system splits contracts into `400`-token chunks, yet users searching *"What is the refund window?"* never retrieve the exact chunk that reads: *"The limit is 30 calendar days from delivery."* Meanwhile, chunks stored using `BAAI/bge-large-en-v1.5` (`max_tokens = 512`) are missing facts that sit at the bottom of `700`-token legal sections. Diagnose **both** silent bugs and name the fix for each.

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Matching Strategy to Document Type:}}$
* **(a) Markdown Wiki → Document-Aware (`MarkdownHeaderTextSplitter` with `strip_headers=False`):** Headings are natural semantic boundaries and supply free breadcrumb metadata. **Extra step:** Always chain a secondary token-based `RecursiveCharacterTextSplitter` cap so one unusually long section never exceeds `max_tokens`.
* **(b) Plain-Text Transcripts → Token-Aware Recursive (`from_tiktoken_encoder`, `~400` tokens, `15%` overlap):** No headings exist, so recurse on paragraphs/lines/sentences with overlap.
* **(c) Financial Reports With Tables → Document-Aware + Atomic Table Preservation:** Isolate Markdown table blocks so column headers (`| Quarter | Revenue |`) are never severed from their numeric rows.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Diagnosing Both Silent Bugs:}}$
1. **Orphan Chunk Bug (`"The limit is 30 calendar days"`):** The chunk was separated from its heading (`## Customer Refund Policy`), so the word *"refund"* never appeared in the chunk! **Fix:** Apply **Contextual Retrieval** — at minimum prepend `[Contract | p.N | Customer Refund Policy]` (or an LLM-written 1-sentence situating note) to every chunk *before* embedding.
2. **Silent Tail Truncation (`700`-token chunk into `512`-token `bge-large`):** Open-source tokenizers silently drop tokens past `512` without throwing an error! **Fix:** Cap `chunk_size` to `<= 400–450` tokens (leaving room for contextual headers!) or switch to a long-context embedder (`8,192` tokens).

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{What's Next?}}$
Your chunks are now clean, coherent, table-safe, and header-enriched. Next comes Step 3 of offline indexing: **which embedding model** converts those chunks into meaning vectors, how do **Matryoshka dimensions** slash storage costs by `4–12×`, and how do you read the **MTEB leaderboard** without falling for marketing scores?

Continue to **[04 — Embedding Model Selection →](04%20Embedding%20Model%20Selection.md)**.

</details>
