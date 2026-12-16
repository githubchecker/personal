# $\Huge\color{#0D47A1}{\textsf{03 — Multimodal Chunking Strategy (Optional Awareness)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.4-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-OPTIONAL%20%E2%80%94%20AWARENESS-757575?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Track-Whiteboard%20Reference-00838F?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.4** · **Lesson 3 of 4** · [← 02 ColPali Architecture (Optional)](02%20ColPali.md) · [Phase 2 Index](../README.md) · [Next: 04 Milestone — Financial Report Analyser →](04%20Milestone%20-%20Financial%20Report%20Analyser.md)

> [!NOTE]
> ### ⚪ $\color{#0D47A1}{\textsf{Fast Track vs. Full Track — Optional Whiteboard Awareness}}$
> Multimodal chunking follows directly from **ColPali (`Lesson 02`)** and **VLMs (`Lesson 01`)**. If ColPali is deferred on your Fast Track, give this lesson one crisp read-through for architecture whiteboarding — zero hands-on setup required!

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** In Lesson `2.1.03`, text chunking split clean prose into paragraphs. Yet real enterprise PDFs mix **prose, embedded bar charts, architecture diagrams, and financial tables** on the exact same page! If you extract a chart as a raw PNG without any text attached, a normal vector/BM25 retriever has **zero words to match** and the chart silently vanishes from search. **Multimodal chunking** defines what each retrievable unit looks like — whole page images, isolated figures, and the **captions + surrounding text** stapled onto them!
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Lessons `2.1.03` (`Chunking Strategies`), `2.4.01` (`VLMs`), and `2.4.02` (`ColPali`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Clean mixed text + visual indexing schemas ready for **Lesson `2.4.04` (Financial Report Analyser Milestone)** and architecture system-design interviews.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Multimodal\ Chunk}$ | A single retrievable record that may represent a text passage, a full **page image**, or an **isolated figure/chart** stored with a pointer (`image_uri`). |
| $\color{#0D47A1}\mathbf{Figure\ Extraction}$ | Using a layout parser (`Docling` / `unstructured`) to detect bounding boxes around charts, diagrams, or tables and crop them as standalone images. |
| $\color{#0D47A1}\mathbf{Caption\text{-}Based\ Metadata}$ | Stapling a figure's visible caption (*"Figure 3: Q3 APAC Revenue"*) + surrounding paragraph + optional VLM summary to the image chunk so normal Hybrid Search finds it! |
| $\color{#0D47A1}\mathbf{Poppler}$ | An external OS C++ library required by `pdf2image` (frequent missing-binary crash inside minimal Docker containers — avoided cleanly by `pymupdf`!). |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Imagine turning a 40-page financial report into a neat **scrapbook** for your team. You cut out clean paragraphs onto index cards, and whenever you hit a crucial **bar chart**, you cut the chart out carefully and **staple its caption and surrounding explanation right onto the back of the picture**!

Later, when someone searches your index cards for *"APAC Q3 revenue spike,"* the stapled caption makes the card instantly findable — and flipping the card over hands the **actual sharp chart image** straight to your Vision-Language Model!

```mermaid
flowchart LR
    PDF["📄 <b>Mixed Enterprise PDF</b><br/><code>Prose + Charts + Tables</code>"]
    LAY["🔍 <b>Layout &amp; Page Splitter</b><br/><code>PyMuPDF / Docling / unstructured</code>"]

    T["📝 <b>Text Chunk</b><br/><code>chunk_type: 'text'</code><br/><code>searchable_text: prose</code>"]
    F["📊 <b>Isolated Figure / Page Chunk</b><br/><code>chunk_type: 'figure' | 'page_image'</code><br/><code>image_uri: 'blob://report_p14_fig3.png'</code><br/><code>searchable_text: Caption + Context + VLM Note</code>"]

    IDX[("🗄️ <b>ONE Unified Hybrid Index</b><br/><code>Embed &amp; BM25 on searchable_text!</code><br/><code>Send image_uri PNG to VLM when hit!</code>")]

    PDF --> LAY
    LAY --> T --> IDX
    LAY --> F --> IDX

    style PDF fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style LAY fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style T fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style F fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style IDX fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Never store bare, un-captioned images inside a standard vector DB.** Pair every cropped chart or page image with a rich `searchable_text` string (**caption + surrounding paragraph + optional VLM summary**) and an **`image_uri`** pointer (Blob/S3) — keeping your vector database lean while letting Hybrid Search retrieve visual charts effortlessly!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works (3 Moves + Unified Schema)}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 Move 1 — PDF to Page Images (}}$ `pymupdf` $\color{#BF360C}{\textsf{vs.}}$ `pdf2image` $\color{#BF360C}{\textsf{)}}$

```python
# 🟢 PREFERRED IN PYTHON DOCKER (Zero external OS binaries!): PyMuPDF
import fitz

with fitz.open("report.pdf") as doc:
    for page_no, page in enumerate(doc, start=1):
        png_bytes = page.get_pixmap(dpi=200).tobytes("png")  # Crisp 200 DPI PNG in memory!

# 🟡 ALTERNATIVE (Requires OS `poppler-utils` installed!): pdf2image
# pip install pdf2image  +  apt-get install -y poppler-utils
from pdf2image import convert_from_path
pil_images = convert_from_path("report.pdf", dpi=200)
```

* **Inline Decision:** Pick **`pymupdf` (`fitz`)** for zero-binary portability and speed (unless AGPL-3.0 commercial restrictions apply, in which case install `poppler-utils` cleanly in your `Dockerfile` and use **`pdf2image`**!).

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Moves 2 and 3 — Figure Extraction + Caption-Based Multimodal Schema}}$

Layout parsers like **IBM `Docling`** or **`unstructured`** detect figure/table bounding boxes on a page so you can crop *just* the chart (saving VLM image tokens vs. sending the full page!) and store every unit under **one unified Pydantic contract**:

```python
from typing import Literal
from pydantic import BaseModel


class MultimodalChunk(BaseModel):
    """Unified retrievable unit for mixed text + visual RAG pipelines."""
    chunk_id: str
    source: str
    page: int
    chunk_type: Literal["text", "figure", "table", "page_image"]
    # What gets embedded & indexed in BM25 (for figures: Caption + Neighboring Prose + VLM Summary!)
    searchable_text: str
    # Pointer to cropped PNG in Blob/S3 (NEVER shove raw 500 KB base64 PNGs inside vector DB metadata!)
    image_uri: str | None = None
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why Store}}$ `image_uri` $\color{#0D47A1}{\textsf{Instead of Raw Base64 Inside Your Vector DB?}}$
> A `200 DPI` PNG easily weighs **`200–800 KB`** — which instantly crashes Pinecone's `40 KB` metadata cap (`2.2.02`) and bloats Postgres/Qdrant storage! Save cropped chart/page PNGs in cheap object storage (Azure Blob / S3), store only the lightweight **`image_uri`** in vector metadata, and fetch the PNG **strictly for the `1–2` winning visual chunks** at query time!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* **Simplest viable pattern:** Keep **whole-page images** (`200 DPI` PNG in object storage) paired with VLM-to-Text descriptions or ColPali — zero complex bounding-box cropping pipeline to debug!
* **When to isolate individual figures:** Only when a single dense page packs 4 unrelated charts/diagrams and cropping isolates the exact chart cleanly to boost VLM reading accuracy and trim image tokens.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#0D47A1}\textsf{\textbf{Simple Default}}$ | $\color{#BF360C}\textsf{\textbf{Upgrade When...}}$ |
| :--- | :--- | :--- |
| **Visual Chunk Unit** | **Whole Page Image (`200 DPI`)** | **Isolated Cropped Figures** when pages crowd multiple unrelated charts |
| **Making Visuals Findable** | **Caption + Surrounding Text + VLM Summary** (Hybrid Text Index) | **ColPali / `ColQwen2`** (`Lesson 02`) when captions miss subtle visual layouts |
| **PDF-to-Image Tool** | **`PyMuPDF` (`fitz`)** (zero OS binary) | **`pdf2image` + `poppler-utils`** when avoiding `PyMuPDF`'s AGPL-3.0 license |

---

![Errors](https://img.shields.io/badge/DEBUGGING-SILENT%20PRODUCTION%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Un-Captioned Image Chunks Vanish From Text Search!}}$
> Saving a cropped chart image without attaching its caption, nearby paragraph, or VLM summary raises **zero error** — yet standard Hybrid Search never matches any user query against blank text, making every chart silently invisible!

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Trap 2 —}}$ `pdf2image` $\color{#D84315}{\textsf{Crashing Inside Slim Docker Images}}$
> `pdf2image` throws `PDFInfoNotInstalledError` in `python:3.12-slim` unless you explicitly install `apt-get install -y poppler-utils` inside your `Dockerfile` (or switch to `pymupdf`, which needs no external binary!).

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
PDF -> PNG:         fitz.open(p)[i].get_pixmap(dpi=200)  (no OS binary)  |  pdf2image (needs poppler!)
MULTIMODAL CHUNK:   searchable_text (caption + surrounding text + VLM note)  +  image_uri (Blob/S3 pointer!)
NEVER DO THIS:      Never store raw 500 KB base64 PNGs inside vector DB metadata (blows 40 KB caps & RAM!)
```

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question:** A teammate isolates every financial chart from PDFs using `pdf2image`, stores the bare PNG bytes directly in vector DB metadata with empty text, and deploys to `python:3.12-slim` Docker. Name **all three** problems this triggers — and the clean fix for each!

<details>
<summary><b>🔍 Click to Reveal the Answers and Fixes</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{All Three Problems Caught:}}$
1. **Docker Crash (`PDFInfoNotInstalledError`):** `pdf2image` depends on the OS `poppler-utils` binary missing from `python:3.12-slim`. **Fix:** Either add `apt-get install -y poppler-utils` to the `Dockerfile`, or use `pymupdf` (`fitz`, zero external binary).
2. **Charts Invisible to Retrieval:** Bare images with empty text have nothing for a text embedder or BM25 index to match! **Fix:** Staple **caption + surrounding text + index-time VLM summary** into `searchable_text` (or use image-native ColPali from Lesson `02`).
3. **Metadata Cap / RAM Bloat:** Raw PNG bytes (`200–800 KB`) blow past vector DB metadata limits (e.g., Pinecone's `40 KB` cap). **Fix:** Save PNGs to object storage (Azure Blob / S3) and store only a lightweight **`image_uri`** string in vector metadata!

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{Ready for the Module 2.4 Milestone!}}$
Now let's prove **Vision beats OCR** right on your own laptop! In Lesson `04`, we will auto-generate a realistic 3-page **Financial Report PDF** whose Q3 APAC revenue spike lives strictly inside a **rendered bar chart image** — watch `fitz.get_text()` miss it completely while our `200 DPI` VLM-to-Text + Live Vision Analyser nails it!

Continue to **[04 — Milestone: Financial Report Analyser (Vision) →](04%20Milestone%20-%20Financial%20Report%20Analyser.md)**.

</details>
