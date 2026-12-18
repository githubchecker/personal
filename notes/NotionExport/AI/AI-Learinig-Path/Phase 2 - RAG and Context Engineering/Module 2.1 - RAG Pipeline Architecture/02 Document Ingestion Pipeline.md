# $\Huge\color{#0D47A1}{\textsf{02 — Document Ingestion Pipeline}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(JD%20VERIFIED)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Production%20Critical-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.1** · **Lesson 2 of 6** · [← 01 RAG Pipeline Architecture](01%20RAG%20Pipeline%20Architecture.md) · [Phase 2 Index](../README.md) · [Next: 03 Chunking Strategies →](03%20Chunking%20Strategies.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** In Lesson 01, our RAG demo quietly cheated with a tidy plain-text string. Real company knowledge is **never** clean `.txt`. It arrives as two-column PDFs packed with headers and footers, **scanned** contracts that are actually photographs with zero selectable text, dense financial tables, Word decks, and living wikis sitting behind APIs. Feed raw messy files into your embedder and you get garbled half-sentences, flattened table word-soup, and — for scans — completely **empty strings**. **Garbage in guarantees garbage out:** no embedding model, vector DB, or reranker can rescue broken text.
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Lesson 01 (RAG Pipeline Architecture):** Step 1 (**Load**) of Phase A — offline indexing (`Load → Chunk → Embed → Store`).
  * **Module 1.1 (FastAPI Services):** Async request handling and `UploadFile` endpoints for accepting uploaded user documents safely.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Clean, ordered text (or Markdown) stamped with rich metadata (`doc_id`, `source`, `page`, `content_hash`) — ready for **Chunking Strategies** (Lesson 03), **Page Citations** (Lesson 06), **Metadata Pre-Filtering** (Module 2.2), and **Vision-Language Fallback** (Module 2.4).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why Care as an AI Engineer / Architect?}}$** Document ingestion is unglamorous — and it accounts for **~40–50% of the real engineering effort** on an enterprise RAG project. Job descriptions explicitly test `PyMuPDF`, `pdfplumber`, `unstructured`, `Docling`, table extraction, OCR, and incremental sync connectors because ingestion bugs are the #1 hidden cause of "our RAG is hallucinating."

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Ingestion}$ | The pipeline stage that opens raw files (or calls APIs) and outputs clean, standardized text plus metadata. |
| $\color{#0D47A1}\mathbf{Native\ (Digital)\ PDF}$ | A PDF exported from software (Word, Google Docs, LaTeX) that contains real selectable characters. |
| $\color{#0D47A1}\mathbf{Scanned\ PDF}$ | A PDF that is really just a stack of **page photographs** with **zero text layer** — text extractors return `""` until OCR reads the pixels. |
| $\color{#0D47A1}\mathbf{OCR}$ | **Optical Character Recognition** — software that looks at an image of a page and converts shapes of letters into real typed text. |
| $\color{#0D47A1}\mathbf{Rasterize\ /\ DPI}$ | Turning a PDF page into a pixel image (`PNG`). **DPI** (*dots per inch*) controls sharpness — `200–300 DPI` is crisp enough for accurate OCR. |
| $\color{#0D47A1}\mathbf{Reading\ Order}$ | The human sequence of reading text across columns, sidebars, headers, and footers (so column 1 doesn't crash into column 2). |
| $\color{#0D47A1}\mathbf{Typed\ Element}$ | A labeled piece of a parsed document (`Title`, `NarrativeText`, `Table`, `Footer`) so you can keep prose/tables and drop junk headers. |
| $\color{#0D47A1}\mathbf{Connector}$ | An API client that pulls documents and metadata from cloud repositories (SharePoint, Confluence, Notion) on a schedule or webhook. |
| $\color{#0D47A1}\mathbf{Idempotent\ Ingestion}$ | Re-running ingestion on the same or updated file produces the exact clean state — **zero duplicate chunks** left behind. |
| $\color{#0D47A1}\mathbf{Content\ Hash}$ | A short fingerprint (like `SHA-256`) of a document's bytes so your pipeline skips unchanged files and cleanly replaces edited ones. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Picture the **intake mailroom** of a large law firm. Every morning, deliveries arrive in wildly different shapes: crisp laser-printed letters, crooked fax scans, bound financial spreadsheets, and digital courier messages.

The mailroom clerk does not toss unopened envelopes onto a lawyer's desk. Instead, the clerk inspects each envelope, picks the right tool to open and transcribe it, throws away junk cover sheets, and outputs **one identical format** for every single item: clean typed pages with a sticky note at the top showing the **Document ID, Source File, Page Number, and Version Fingerprint**.

Downstream teams (chunking, embedding, vector search) never care whether a document arrived as a pristine digital PDF or a coffee-stained 1998 scan — they only ever touch clean, standardized pages.

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Ingestion is a router, not a single library call.** Your job is to inspect what each page *actually is* (native text, structured table, scanned photo, or cloud wiki), route it to the matching extractor, and emit one uniform `(clean_text, metadata)` contract every time.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 The Old / Painful Way vs. The Ingestion Router}}$

```diff
- ❌ FRAGILE: Call one basic extract_text() loop on every uploaded PDF
-    • Two-column layouts interleave line-by-line into unreadable word salad
-    • Financial tables collapse into unaligned streams of numbers
-    • Scanned pages silently return "" and vanish from your knowledge base
-    • Re-uploading handbook_v2.pdf leaves stale handbook_v1.pdf chunks behind forever!

+ ✅ PRODUCTION: Smart Ingestion Router + Content-Hash Deduplication
+    • Inspect each file/page → Native Text vs. Table-Heavy vs. Scanned OCR vs. API Connector
+    • Convert layout & tables into clean Markdown (LLMs read Markdown tables accurately!)
+    • Stamp every page with {doc_id, source, page, content_hash}
+    • Skip unchanged files; DELETE old chunks by doc_id before inserting updated versions
```

```mermaid
flowchart TD
    IN["📥 <b>Incoming Source</b><br/><code>PDF · DOCX · Scan · Wiki API</code>"]
    HASH{"🔐 <b>Check Content Hash</b><br/><code>Changed Since Last Sync?</code>"}
    SKIP["⏭️ <b>Skip Unchanged</b><br/><code>Zero Wasted Re-Embedding</code>"]
    TYPE{"🧭 <b>Route by Format and Layout</b>"}

    NATIVE["⚡ <b>Native Digital PDF</b><br/><code>PyMuPDF (fitz) / pdfplumber / pypdf</code>"]
    MIXED["📚 <b>Mixed Docs and Complex Layout</b><br/><code>IBM Docling / unstructured</code>"]
    TABLE["📊 <b>Dense Financial Tables</b><br/><code>Docling / Camelot / pdfplumber / Tabula</code>"]
    SCAN["🔎 <b>Scanned Image PDF (Empty Text)</b><br/><code>Tesseract / EasyOCR / Azure Doc Intel</code>"]
    CONN["🌐 <b>Enterprise Cloud Apps</b><br/><code>SharePoint · Confluence · Notion APIs</code>"]

    OUT["✅ <b>Uniform Document Contract</b><br/><code>Clean Markdown/Text + {doc_id, source, page, hash}</code>"]
    NEXT["➡️ <b>Lesson 03: Chunking Strategies</b>"]

    IN --> HASH
    HASH -- "Same Hash" --> SKIP
    HASH -- "New or Edited<br/>(Delete Old doc_id First)" --> TYPE

    TYPE -- "Clean PDF" --> NATIVE --> OUT
    TYPE -- "PDF/DOCX/PPTX" --> MIXED --> OUT
    TYPE -- "Tables" --> TABLE --> OUT
    TYPE -- "No Text Layer" --> SCAN --> OUT
    TYPE -- "SaaS Wiki/Drive" --> CONN --> OUT
    OUT --> NEXT

    style IN fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style HASH fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style SKIP fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#37474F
    style TYPE fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style NATIVE fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style MIXED fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style TABLE fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style SCAN fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    style CONN fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style OUT fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style NEXT fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (Daily Enterprise Use):** `PyMuPDF` (`fitz`) for fast native PDFs, **IBM `docling`** (MIT license) or **`Azure AI Document Intelligence`** (`prebuilt-layout` → Markdown) for complex layouts/tables/scans, `pdfplumber` for targeted PDF tables, and `content_hash` deduplication.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Specialized Scenarios):** `unstructured` for multi-format element filtering, `pytesseract` / `EasyOCR` for offline self-hosted OCR, `camelot` for ruled financial PDFs, and direct SharePoint/Confluence/Notion API connectors.
> * $\color{#757575}\blacktriangleright$ **Reference Only / Legacy:** `PyPDF2` (officially replaced by `pypdf`), `tabula-py` (requires Java JVM), and archived `langchain-community` loaders.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Tool Family 1 — Native Digital PDF Parsers}}$

For PDFs exported from software (they have a real text layer), you will meet three classic Python parsers:

```python
# pip install pymupdf pdfplumber pypdf

# 🟢 CORE: 1. PyMuPDF (imported as `fitz`) — fastest C-backed engine + Markdown & rasterization
import fitz

with fitz.open("handbook.pdf") as doc:
    # Fast plain text per page (sort=True helps reading order on clean layouts)
    pages_text = [page.get_text("text", sort=True) for page in doc]
    # PyMuPDF 2.x also includes built-in layout/Markdown helpers without needing a separate package!

# 🟢 CORE (Tables): 2. pdfplumber — crisp table extraction + exact bounding coordinates
import pdfplumber

with pdfplumber.open("quarterly_report.pdf") as pdf:
    first_page = pdf.pages[0]
    text = first_page.extract_text() or ""
    tables = first_page.extract_tables()  # Returns list of rows: [["Metric", "Q1", "Q2"], ...]

# 🟡 OCCASIONAL: 3. pypdf (modern replacement for deprecated PyPDF2) — pure Python, tiny footprint
from pypdf import PdfReader

reader = PdfReader("simple_memo.pdf")
memo_text = "\n".join(page.extract_text() or "" for page in reader.pages)
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) PyMuPDF}}$ (`fitz`)
* **What and why:** High-speed C-backed PDF engine that extracts text, layout blocks, Markdown, and high-DPI page images in one library.
* **Key Features:**
  * $\color{#2E7D32}\bullet$ **10–20× faster** than pure-Python extractors on 500-page documents.
  * $\color{#2E7D32}\bullet$ Built-in page rasterizer (`page.get_pixmap(dpi=250)`) with **zero external OS binaries** (essential for OCR and Module 2.4 Vision RAG).
  * $\color{#2E7D32}\bullet$ **Dec 2026 Currency:** `PyMuPDF 2.x` merged `pymupdf4llm` and layout detection directly into the main `pymupdf` package — install `pip install pymupdf` (do **not** rely on standalone `pymupdf4llm`, which became an empty placeholder on PyPI).
* **Syntax:** `fitz.open(path)` → `page.get_text("text", sort=True)` or `page.get_pixmap(dpi=250)`.
* **✅ Use when:** You need fast, general-purpose native PDF extraction or PDF-to-PNG conversion.
* **🚫 Avoid when → use IBM `docling` or `pdfplumber`:** Your company forbids **AGPL-3.0** licenses in closed-source commercial software, or you need heavy structured table extraction.
* **⚠️ Gotcha:** Two classic traps: (1) its import name is `fitz`, not `pymupdf`; (2) its open-source license is **AGPL-3.0**, which requires a paid commercial license for closed-source proprietary SaaS products!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) pdfplumber}}$
* **What and why:** Precision layout and table extractor built on top of `pdfminer.six` (MIT licensed).
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Extracts tables directly into Python lists of rows/cells (`page.extract_tables()`).
  * $\color{#2E7D32}\bullet$ Exposes exact `(x0, y0, x1, y1)` coordinates for every character, line, and rectangle — ideal for cropping headers/footers.
* **Syntax:** `with pdfplumber.open(path) as pdf: tables = pdf.pages[0].extract_tables()`.
* **✅ Use when:** Native digital PDFs with clean tables or fixed page templates where you want to strip recurring headers/footers by coordinates.
* **🚫 Avoid when → use `PyMuPDF` or `Docling`:** Bulk extraction across thousands of text-only pages (it is noticeably slower than `PyMuPDF`).
* **⚠️ Gotcha:** `extract_text()` can return `None` on blank or image-only pages — always guard with `or ""`.

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(c) pypdf (Modern Replacement for PyPDF2)}}$
* **What and why:** Pure-Python, zero-C-dependency PDF reader and splitter (BSD licensed).
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Lightweight install with no native binaries — great for minimal serverless containers.
  * $\color{#2E7D32}\bullet$ Handy for PDF splitting, merging, and reading document metadata.
* **Syntax:** `PdfReader(path)` → `page.extract_text() or ""`.
* **✅ Use when:** Very clean, single-column digital PDFs where keeping Docker image size tiny is the priority.
* **🚫 Avoid when → use `PyMuPDF`, `pdfplumber`, or `Docling`:** Multi-column PDFs, tables, or scanned files.
* **⚠️ Gotcha:** Legacy tutorials still import `PyPDF2` — that package was archived and merged back into **`pypdf`**. Always install `pypdf`.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 Tool Family 2 — Mixed Enterprise Formats and Layout-to-Markdown}}$

Enterprise folders rarely hold only PDFs — they mix `.pdf`, `.docx`, `.pptx`, `.html`, and `.xlsx`. Two modern libraries dominate this tier:

```python
# 🟢 CORE (2026 Enterprise Favorite — MIT License): IBM Docling
# pip install docling
from docling.document_converter import DocumentConverter

converter = DocumentConverter()
result = converter.convert("complex_two_column_report.pdf")
# Outputs crisp Markdown with headings (#, ##) AND properly aligned | Markdown | Tables |
clean_markdown = result.document.export_to_markdown()

# 🟡 OCCASIONAL (Typed Element Filtering): unstructured.io
# pip install "unstructured[pdf,docx]"
from unstructured.partition.auto import partition

elements = partition(filename="mixed_deck.pptx")
# Drop noisy headers/footers and keep only useful content elements
useful_text = "\n\n".join(
    el.text for el in elements
    if el.category in {"Title", "NarrativeText", "ListItem", "Table"} and el.text
)
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) IBM Docling}}$ (`docling`)
* **What and why:** Open-source (**MIT license**) AI layout parser that converts complex PDFs, DOCX, PPTX, and HTML directly into structured **Markdown** with preserved headings, reading order, and tables.
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Understands **multi-column reading order** and reconstructs complex tables cleanly into Markdown.
  * $\color{#2E7D32}\bullet$ Permissive **MIT license** — zero AGPL commercial licensing headaches for enterprise teams.
  * $\color{#2E7D32}\bullet$ Optional built-in OCR fallback for scanned pages.
* **Syntax:** `DocumentConverter().convert(path).document.export_to_markdown()`.
* **✅ Use when:** Complex multi-column PDFs, mixed office documents, or whenever you want clean **Markdown** ready for Lesson 03's `MarkdownHeaderTextSplitter`.
* **🚫 Avoid when → use `PyMuPDF`:** Ultra-low-latency ingestion on tiny CPU-only containers with simple text PDFs (`Docling` runs local layout neural models, so it needs more RAM/CPU or a GPU).
* **⚠️ Gotcha:** First run downloads layout model weights (~hundreds of MB) — pre-bake them into your Docker image during `docker build` so production pods start instantly!

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) Unstructured}}$ (`unstructured.io`)
* **What and why:** Unified multi-format parser that breaks 20+ file types (PDF, Word, email, HTML, slides) into **typed elements** (`Title`, `NarrativeText`, `Header`, `Footer`, `Table`).
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Single `partition()` API auto-detects file formats across heterogeneous enterprise dumps.
  * $\color{#2E7D32}\bullet$ Lets you filter out recurring `Header` and `Footer` elements cleanly before chunking.
* **Syntax:** `partition(filename=..., strategy="hi_res")` (`fast` for quick text, `hi_res` for layout/tables).
* **✅ Use when:** Heterogeneous mixed-format corpora (emails + slides + Word + PDFs) where element-type filtering matters.
* **🚫 Avoid when → use `Docling` or `PyMuPDF`:** You only process PDFs and want simpler dependencies and cleaner Markdown tables.
* **⚠️ Gotcha:** Full `unstructured[all-docs]` pulls heavy system dependencies (`poppler`, `tesseract`, `libmagic`) — install only the exact extras you need (`unstructured[pdf,docx]`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.4 Tool Family 3 — Dedicated Table Extraction}}$

When the answer lives inside a financial balance sheet, generic text extraction smashes columns together into useless number-soup. Convert extracted tables into **Markdown tables** (which LLMs understand accurately):

```python
# 🟡 OCCASIONAL: Camelot (ruled or whitespace tables in digital PDFs)
# pip install "camelot-py[base]"   (requires Ghostscript / OpenCV depending on flavor)
import camelot

# flavor="lattice" for bordered grids; flavor="stream" for borderless whitespace tables
tables = camelot.read_pdf("financials.pdf", pages="1-3", flavor="lattice")
markdown_table = tables[0].df.to_markdown(index=False)

# ⚪ REFERENCE: tabula-py (Java wrapper around Tabula — requires JVM installed!)
# pip install tabula-py
import tabula

dfs = tabula.read_pdf("financials.pdf", pages="1-3", multiple_tables=True)
```

* **Inline Decision — `lattice` vs. `stream` in Camelot:** Use `flavor="lattice"` when the table has visible gridlines; use `flavor="stream"` when columns are separated only by whitespace.
* **Camelot vs. `tabula-py` vs. `Docling`/`pdfplumber`:**
  * **✅ Prefer `Docling` or `pdfplumber`** first in modern Python containers (zero Java JVM needed!).
  * **✅ Reach for `Camelot`** on tricky ruled financial PDFs where `pdfplumber` misaligns merged borders.
  * **🚫 Avoid `tabula-py`** in lean Python Docker containers unless already running a JVM — shipping Java solely for PDF tables bloats your container by 200+ MB.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.5 Tool Family 4 — Scanned Documents and OCR Pipelines}}$

If native extraction returns empty or near-empty text (`len(text.strip()) < 30`), that page is a **photograph** — route it to OCR!

```python
# 🟡 OCCASIONAL (Offline Free): PyMuPDF rasterize + Tesseract OCR
# pip install pymupdf pytesseract pillow   (+ OS package: tesseract-ocr)
import io
import fitz
import pytesseract
from PIL import Image

def ocr_page_with_tesseract(page: fitz.Page, dpi: int = 250) -> str:
    """Render a scanned PDF page to a sharp PNG and run local Tesseract OCR."""
    pix = page.get_pixmap(dpi=dpi)  # Never below 150 DPI — 250–300 DPI prevents digit errors!
    img = Image.open(io.BytesIO(pix.tobytes("png")))
    return pytesseract.image_to_string(img)


# 🟢 CORE (Enterprise Production — Layout + Tables + Scans as Markdown):
# pip install azure-ai-documentintelligence azure-identity
import os
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.ai.documentintelligence.models import DocumentContentFormat, AnalyzeDocumentRequest
from azure.identity import DefaultAzureCredential

def parse_with_azure_doc_intel(pdf_bytes: bytes) -> str:
    """Managed enterprise OCR + layout + table reconstruction straight to Markdown."""
    client = DocumentIntelligenceClient(
        endpoint=os.environ["AZURE_DOC_INTEL_ENDPOINT"],
        credential=DefaultAzureCredential(),  # Managed Identity — no hardcoded keys!
    )
    poller = client.begin_analyze_document(
        model_id="prebuilt-layout",
        body=AnalyzeDocumentRequest(bytes_source=pdf_bytes),
        output_content_format=DocumentContentFormat.MARKDOWN,
    )
    result = poller.result()
    return result.content  # Clean Markdown with tables, headings, and reading order preserved
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) Tesseract}}$ (`pytesseract`)
* **What and why:** Free, classic open-source local OCR engine.
* **Key Features:** Zero per-page API cost; runs completely air-gapped offline; fast on crisp black-and-white printed text.
* **✅ Use when:** Clean printed scans under tight budget or air-gapped privacy rules.
* **🚫 Avoid when → use `EasyOCR` or Azure Document Intelligence:** Skewed, noisy, handwritten, multilingual, or complex multi-column forms.
* **⚠️ Gotcha:** `pip install pytesseract` only installs the Python wrapper — you **must** also install the operating-system `tesseract` binary (otherwise it throws `TesseractNotFoundError`).

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) EasyOCR}}$ (`easyocr`)
* **What and why:** Deep-learning local OCR supporting 80+ languages and messier images.
* **Key Features:** Handles rotated text, noisy scans, and mixed languages much better than Tesseract; accelerates cleanly on PyTorch GPUs (`gpu=True`).
* **Syntax:** `reader = easyocr.Reader(["en", "hi"], gpu=True); lines = reader.readtext("scan.png", detail=0)`.
* **✅ Use when:** Self-hosted noisy, skewed, or multilingual scans where Tesseract mangles words.
* **🚫 Avoid when → use Tesseract or Azure Document Intelligence:** CPU-only servers (deep-learning OCR on CPU is very slow per page).
* **⚠️ Gotcha:** Downloads neural weights on first run and burns heavy CPU if no GPU is available.

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(c) Azure AI Document Intelligence}}$ (`azure-ai-documentintelligence`)
* **What and why:** Managed enterprise OCR + layout + table + form extraction service (GA `prebuilt-layout` model, also integrated with Azure Content Understanding in Foundry Tools).
* **Key Features:**
  * $\color{#2E7D32}\bullet$ Returns **clean Markdown** (`DocumentContentFormat.MARKDOWN`) preserving multi-column reading order, merged table cells, checkboxes, and key-value form pairs.
  * $\color{#2E7D32}\bullet$ Handles rotated scans, handwriting, invoices, and strict enterprise data-residency requirements.
* **✅ Use when:** High-stakes enterprise PDFs, invoices, scanned contracts, or dense financial forms where table accuracy directly impacts business decisions.
* **🚫 Avoid when → use `PyMuPDF` or `Docling`:** Clean, simple digital PDFs where paying per-page API fees is unnecessary.
* **⚠️ Gotcha:** Paid per page (and subject to async polling latency) — route **only** scanned or complex table-heavy pages here, not clean plain-text files!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.6 Tool Family 5 — Enterprise Connectors and FastAPI Upload Bridge}}$

Real company documents live inside **SharePoint**, **Confluence**, and **Notion** — not a static laptop folder. Because `langchain-community` was archived in May 2026, durable production pipelines use clean async REST/SDK connectors with **incremental sync** (`updated_at` + `content_hash`):

```python
# 🟢 CORE: Clean incremental connector pattern (works for Confluence, Notion, SharePoint Graph API)
import hashlib
import httpx

async def fetch_confluence_pages(base_url: str, space_key: str, bearer_token: str) -> list[dict]:
    """Pull pages + metadata from Confluence REST v2 with content hashes for deduplication."""
    headers = {"Authorization": f"Bearer {bearer_token}", "Accept": "application/json"}
    url = f"{base_url}/wiki/api/v2/spaces/{space_key}/pages?body-format=storage&limit=50"

    async with httpx.AsyncClient(timeout=30.0) as http:
        resp = await http.get(url, headers=headers)
        resp.raise_for_status()
        pages = resp.json().get("results", [])

    documents = []
    for p in pages:
        raw_html = p["body"]["storage"]["value"]
        content_hash = hashlib.sha256(raw_html.encode("utf-8")).hexdigest()
        documents.append({
            "doc_id": f"confluence:{p['id']}",
            "source": f"{base_url}/wiki{p['_links']['webui']}",
            "title": p["title"],
            "updated_at": p["version"]["createdAt"],
            "content_hash": content_hash,
            "raw_html": raw_html,  # Convert HTML -> clean Markdown before chunking
        })
    return documents
```

* **SharePoint** uses the **Microsoft Graph API** (`/sites/{site-id}/drives/{drive-id}/root/delta` for incremental delta sync — only changed files are returned!).
* **Notion** uses the official **Notion API** (`/v1/search` + `/v1/blocks/{block_id}/children`, tracking `last_edited_time`).
* **Why Connectors Beat Manual Exports:** They carry **access-control metadata** (who is allowed to see which folder/space) and clickable source URLs — essential for enterprise RAG permissions (Module 2.2 and Phase 4.3).

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Bridging Phase 1: Safe FastAPI}}$ `UploadFile` $\color{#283593}{\textsf{Ingestion Endpoint}}$

Remember **Module 1.1 (FastAPI)**? PDF parsing and OCR are **CPU-bound synchronous work**. Never run `fitz.open()` directly inside an `async def` route without offloading it — otherwise one large PDF upload freezes every other user on your API server!

```python
# 🟢 CORE: Non-blocking FastAPI ingestion endpoint (Phase 1.1 bridge!)
import asyncio
import hashlib
import fitz
from fastapi import APIRouter, HTTPException, UploadFile

router = APIRouter(prefix="/documents", tags=["ingestion"])
MAX_UPLOAD_BYTES = 25 * 1024 * 1024  # 25 MB safety cap


def _extract_pdf_sync(pdf_bytes: bytes, filename: str) -> list[dict]:
    """Synchronous CPU work — safely run in a worker thread via asyncio.to_thread()."""
    content_hash = hashlib.sha256(pdf_bytes).hexdigest()
    doc_id = f"upload:{filename}"
    pages_out: list[dict] = []

    with fitz.open(stream=pdf_bytes, filetype="pdf") as doc:
        for page_num, page in enumerate(doc, start=1):
            text = page.get_text("text", sort=True).strip()
            needs_ocr = len(text) < 30  # Guard against scanned pages returning ""
            pages_out.append({
                "doc_id": doc_id,
                "source": filename,
                "page": page_num,
                "content_hash": content_hash,
                "text": text,
                "needs_ocr": needs_ocr,
            })
    return pages_out


@router.post("/ingest")
async def ingest_pdf(file: UploadFile) -> dict:
    """Accept uploaded PDF, validate size, and offload parsing off the async event loop."""
    if not file.filename or not file.filename.lower().endswith(".pdf"):
        raise HTTPException(status_code=400, detail="Only .pdf files are supported.")

    pdf_bytes = await file.read()
    if len(pdf_bytes) > MAX_UPLOAD_BYTES:
        raise HTTPException(status_code=413, detail="PDF exceeds 25 MB upload limit.")

    # Offload CPU-heavy parsing to thread pool so concurrent SSE/chat requests never stall!
    pages = await asyncio.to_thread(_extract_pdf_sync, pdf_bytes, file.filename)

    return {
        "doc_id": pages[0]["doc_id"] if pages else None,
        "page_count": len(pages),
        "ocr_pages_detected": sum(1 for p in pages if p["needs_ocr"]),
        "content_hash": pages[0]["content_hash"] if pages else None,
    }
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Line-by-Line Walkthrough}}$
* $\color{#0288D1}\blacktriangleright$ **`MAX_UPLOAD_BYTES` guard:** Prevents a single 500 MB rogue upload from blowing out container RAM (OOM crash).
* $\color{#0288D1}\blacktriangleright$ **`fitz.open(stream=pdf_bytes, filetype="pdf")`:** Parses straight from bytes in memory — no messy temporary files left behind on disk.
* $\color{#0288D1}\blacktriangleright$ **`needs_ocr = len(text) < 30`:** Detects scanned pages automatically (even when a scan accidentally has a stray page number like `"4"`!) so your router triggers OCR or Vision instead of silently indexing blank text.
* $\color{#0288D1}\blacktriangleright$ **`await asyncio.to_thread(...)`:** Moves synchronous C/Python PDF parsing onto a background worker thread so FastAPI's async event loop stays 100% responsive for other users. (For 500-page jobs, enqueue into a background worker like Celery/ARQ/Redis Queue!)

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: Why PDFs Are Surprisingly Hard to Parse}}$
> A PDF file is **not** a Word document — it does **not** store paragraphs, sentences, or tables! Internally, a PDF is closer to a **printer blueprint**: it stores individual letter shapes (**glyphs**) stamped at exact `(x, y)` pixel coordinates on a page.
>
> * When a parser extracts text, it has to **guess** which glyphs belong to the same word, line, column, or table cell by measuring whitespace gaps. That is why naive parsers read straight across a two-column academic paper and splice unrelated sentences together!
> * A **scanned PDF** does not even have glyphs — it is just one giant embedded JPEG/PNG image per page. No glyph layer means zero text until OCR (or a Vision-Language Model) reads the pixels.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Production teams never wire one single parser to everything. They build a lightweight **Ingestion Router** with three ironclad rules:
1. **Emit Markdown whenever possible:** Modern LLMs and structure-aware chunkers (Lesson 03) preserve headings (`##`) and tables (`| Col | Val |`) far more accurately in Markdown than in stripped plain text.
2. **Make ingestion 100% idempotent:** Store `(doc_id, content_hash)` in your database. On every sync, skip unchanged hashes; on an updated hash, **delete all prior chunks for that `doc_id` inside a transaction** before inserting the fresh chunks.
3. **Never drop metadata:** Always carry `{doc_id, source, page, title, updated_at, access_group}` onto every chunk — it powers citations, freshness filtering, and security boundaries downstream.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Lesson 03 (`2.1.03`):** Splitting your clean extracted Markdown/tables into optimal chunks without slicing tables in half.
> * **Defer to Module 2.4 (`2.4.01`–`2.4.03`):** Bypassing OCR altogether with **Vision-Language Models (VLMs)** and **ColPali** when pages contain bar charts, engineering diagrams, or intricate visual layouts.
> * **Defer to Phase 3 (`3.4`):** Exposing SharePoint, PostgreSQL, and Blob Storage to live agents via **Model Context Protocol (MCP)** servers.
> * **Defer to Phase 5 (`5.1`):** Azure AI Search automated Indexers & cognitive Skillsets and Custom Azure AI Document Intelligence models.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Document Type}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Best Tool Choice}}$ | $\color{#BF360C}\textsf{\textbf{Why and Key Trade-Off}}$ |
| :--- | :---: | :--- | :--- |
| **Clean native digital PDF** | `🟢 Core (Daily)` | **`PyMuPDF` (`fitz`)** | Fastest + zero-binary page rasterizer; watch **AGPL-3.0** license for closed-source SaaS |
| **Complex layouts / multi-column / mixed Office** | `🟢 Core (Daily)` | **IBM `Docling`** | Clean Markdown + tables + permissive **MIT** license; heavier RAM/CPU than `PyMuPDF` |
| **Targeted PDF tables + exact coordinates** | `🟢 Core (Daily)` | **`pdfplumber`** | Accurate table grids + coordinate cropping; slower on 1,000-page prose dumps |
| **Enterprise forms, invoices, messy scans** | `🟢 Core (Daily)` | **Azure AI Document Intelligence** | Managed `prebuilt-layout` → Markdown + tables + compliance; per-page API cost |
| **Heterogeneous 20+ file types (element filtering)** | `🟡 Occasional` | **`unstructured`** | One `partition()` API with `Title`/`Footer` types; heavier OS dependencies |
| **Offline free OCR (clean scans)** | `🟡 Occasional` | **`pytesseract`** | Free & offline; requires OS `tesseract` binary; struggles on noisy/handwritten pages |
| **Offline noisy / multilingual OCR (with GPU)** | `🟡 Occasional` | **`EasyOCR`** | 80+ languages & noisy text; slow without a GPU |
| **Ruled financial PDFs / legacy simple PDFs** | `⚪ Reference` | **`camelot` / `pypdf` / `tabula-py`** | `pypdf` replaces deprecated `PyPDF2`; avoid `tabula-py` if you don't want Java JVM |

> **$\color{#00C853}\blacksquare\ \textsf{Production Rule of Thumb:}$** Start with **`PyMuPDF`** (or **IBM `Docling`** if you need MIT licensing and multi-column/table Markdown). Automatically detect low-text pages (`len(text) < 30`) and route **only** scanned/form-heavy pages to **OCR / Azure Document Intelligence** (or Vision in Module 2.4).

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20SILENT%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

### $\large\color{#880E4F}\blacktriangleright\space\color{#AD1457}{\textsf{Part A — Common Runtime Errors and Fixes}}$

| $\color{#880E4F}\textsf{\textbf{What You See}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `TesseractNotFoundError` | Installed `pytesseract` Python wrapper without the OS binary | Install OS package (`apt install tesseract-ocr` / Homebrew / Windows installer) |
| `ModuleNotFoundError: pymupdf4llm` | Installed standalone `pymupdf4llm 2.x` empty placeholder | Install `pip install pymupdf` (merged in `PyMuPDF 2.x`) |
| `TypeError: can only concatenate str (not "NoneType")` | `pypdf` / `pdfplumber` returned `None` on a blank/image page | Always write `page.extract_text() or ""` |
| Garbled characters (`Ã©`, `â€™`) | Wrong file encoding assumed when reading text/HTML | Decode explicitly as UTF-8 (`encoding="utf-8", errors="replace"`) |
| Container OOM killed on large PDF | Loaded 1,000 high-DPI page images into RAM simultaneously | Stream page-by-page (`for page in doc:`) and free pixmaps immediately |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Part B — Silent Production Failure Modes (Zero Exceptions, Broken RAG)}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Duplicate-Chunk Pollution on Document Updates}}$
> If HR uploads `handbook_v2.pdf` and your pipeline simply appends the new chunks without deleting old chunks for `doc_id = "handbook"`, your vector DB now holds **both** the 2025 and 2026 policies! Worse, re-ingesting the same folder 5 times fills your top-5 search results with **5 identical copies of the same paragraph**, crowding out other needed facts. **Fix:** Always compute `content_hash`, skip unchanged docs, and `DELETE WHERE doc_id = $1` before inserting new chunks.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 2 — Multi-Column Interleaving and Low-DPI OCR}}$
> * **Two-column interleaving:** Naive parsers read across both columns line-by-line, producing grammatically plausible nonsense that gets embedded with zero errors. Test on a real two-column sample and switch to `Docling` / `Azure Document Intelligence` if lines cross columns.
> * **Low-DPI OCR (`72 DPI`):** Rasterizing scanned invoices at default low resolution quietly turns `$18.4M` into `$13.4M` or `0` into `8`. Always render scanned pages at **`200–300 DPI`**!

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 3 — Blocking FastAPI's Async Event Loop}}$
> Running synchronous CPU-heavy `fitz.open()` or `Docling` parsing directly inside `async def ingest_pdf()` compiles and runs with zero warnings — until two users upload PDFs at once and **every chat request on your server freezes for 15 seconds**! Always offload synchronous extraction with `await asyncio.to_thread(...)` or push large jobs to a background worker queue.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
FAST NATIVE PDF:        fitz.open(path) -> page.get_text("text", sort=True)   [Watch AGPL-3.0!]
COMPLEX LAYOUT/TABLES:  DocumentConverter().convert(path).document.export_to_markdown()  [MIT]
TARGETED PDF TABLES:    pdfplumber.open(path) -> page.extract_tables()
SCANNED / OCR FALLBACK: if len(text.strip()) < 30: page.get_pixmap(dpi=250) -> OCR / Azure Doc Intel
ENTERPRISE FORMS:       Azure Document Intelligence ("prebuilt-layout" -> ContentFormat.MARKDOWN)
FASTAPI SAFETY:         await asyncio.to_thread(_extract_pdf_sync, pdf_bytes, filename)
IDEMPOTENT METADATA:    Always attach {doc_id, source, page, content_hash, updated_at}
```

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> Common question: *"Half of our PDFs return empty or scrambled answers in RAG — how do you diagnose and redesign ingestion?"*
> **Winning Senior Answer:** *"First, inspect raw extracted text before touching chunking or prompts. Empty output means scanned image pages needing a `len(text) < 30` OCR/VLM router at 250–300 DPI; jumbled sentences mean multi-column layout failure needing a layout-to-Markdown parser like Docling or Azure Document Intelligence. Finally, add `content_hash` + `DELETE by doc_id` for idempotent re-ingestion so updated files never create duplicate-chunk pollution."*

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question 1 (Debugging Empty Extraction):**
You run `pdfplumber` over a batch of 1995 scanned supplier contracts and every single page returns `""`. No exception is raised. Why did that happen, and what automated routing rule fixes it?

**Question 2 (Silent Production Trap):**
Your weekly cron job syncs `employee_handbook.pdf` from SharePoint every Sunday night. After 6 weeks, users complain that answers cite **contradictory outdated numbers** and all 5 retrieved chunks look almost identical. What went wrong in ingestion, and how do you make the sync **idempotent**?

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{Answer 1 — Empty Extraction on Scanned PDFs:}}$
* **Why:** A scanned PDF has **no glyph/text layer** — each page is purely an embedded photograph, so native text extractors find zero characters and return `""` without throwing an error.
* **The Fix:** Add an automatic fallback guard: if `len(page_text.strip()) < 30`, rasterize the page at **`250–300 DPI`** (`page.get_pixmap(dpi=250)`) and route it to **OCR** (`pytesseract`/`EasyOCR`) or **Azure AI Document Intelligence** (`prebuilt-layout` → Markdown) — or a Vision-Language Model (Module 2.4) if charts dominate the page.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Fixing Duplicate-Chunk Pollution:}}$
* **What went wrong:** The weekly cron job blindly appended chunks on every run without checking whether the file changed or deleting previous chunks for `doc_id = "employee_handbook.pdf"`. Six weekly copies piled up, filling top-5 search results with stale duplicates!
* **The Idempotent Fix:**
  1. Compute a `SHA-256` **`content_hash`** for every fetched file and compare it against the stored hash for `doc_id`.
  2. If the hash is **unchanged**, skip the file completely (saving embedding cost).
  3. If the hash **changed**, delete all existing chunks for that `doc_id` inside a single transaction before inserting the new chunks and updating the stored hash.

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{What's Next?}}$
You now have 500 pages of clean, deduplicated Markdown and text stamped with `{doc_id, source, page, content_hash}`. Now comes the **single biggest quality lever in all of RAG**: embed a whole 50-page chapter as one vector and its meaning turns to mush; embed one tiny sentence and all surrounding context disappears!

Ready to master where and how to cut your documents? Continue to **[03 — Chunking Strategies →](03%20Chunking%20Strategies.md)**.

</details>
