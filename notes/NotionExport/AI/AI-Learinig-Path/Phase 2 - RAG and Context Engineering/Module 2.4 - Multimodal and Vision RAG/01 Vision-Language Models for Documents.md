# $\Huge\color{#0D47A1}{\textsf{01 — Vision-Language Models for Documents}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.4-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(~62%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Multimodal%20RAG-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.4** · **Lesson 1 of 4** · [← Module 2.3 Milestone](../Module%202.3%20-%20Advanced%20Search%20and%20Fusion/06%20Milestone%20-%20Hybrid%20Enterprise%20Search.md) · [Phase 2 Index](../README.md) · [Next: 02 ColPali Architecture (Optional) →](02%20ColPali.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Problem:}}$** By the end of Module 2.3, your Hybrid BM25 + Dense + Cross-Encoder Rerank pipeline retrieves text passages and exact codes with surgical precision. Now a financial analyst uploads a 40-page **Quarterly Earnings Report** and asks: *"What caused the Q3 revenue spike in APAC?"* The answer sits exclusively inside a **grouped bar chart** and a **complex merged-header table** on Page 14! Run text extraction or classic OCR over that page and you get meaningless number-soup (`"Q1 Q2 12 18.4 APAC 2026"`). **Vision-Language Models (VLMs)** solve this by **looking directly at the rendered page image** — reading bars, legends, arrows, checkboxes, and multi-column layouts just like a human analyst!
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$**
  * **Module 1.2 (Multi-Provider APIs):** `AsyncOpenAI`, `AsyncAnthropic`, and environment-driven model config.
  * **Module 1.3 (Structured Outputs):** Enforcing validated Pydantic models (`Invoice`, `QuarterlyMetric`).
  * **Lesson 2.1.02 (Document Ingestion):** `PyMuPDF` (`page.get_pixmap(dpi=200)`) and Azure AI Document Intelligence.
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Visual RAG over financial reports, engineering schematics, and scanned forms — paving the way for **ColPali image-native retrieval** (`Lesson 02`), **Multimodal Chunking** (`Lesson 03`), and the **Financial Report Analyser Milestone** (`Lesson 04`)!
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why Care as an AI Engineer / Architect?}}$** **Vision-Language Models for document understanding appear in ~62% of AI Engineer job descriptions.** Finance, insurance, legal, healthcare, and manufacturing run on visual PDFs where text-only RAG silently fails!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

> Shared AI definitions also live in the [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{VLM\ (Vision\text{-}Language\ Model)}$ | A multimodal LLM that accepts **images and text together** and reasons over charts, layouts, tables, and handwriting natively. |
| $\color{#0D47A1}\mathbf{Page\text{-}as\text{-}Image}$ | Rendering each PDF page into a crisp `PNG` (`150–250 DPI`) and handing the picture straight to a VLM — bypassing fragile OCR! |
| $\color{#0D47A1}\mathbf{Base64\ Data\ URL}$ | Encoding raw image bytes as a plain text string (`data:image/png;base64,...`) so an image travels safely inside a JSON API request. |
| $\color{#0D47A1}\mathbf{VLM\text{-}to\text{-}Text\ (Index\ Time)}$ | Using a VLM **once offline** to write rich text/Markdown descriptions of every chart and visual page, then running fast, cheap **text RAG** at query time! |
| $\color{#0D47A1}\mathbf{Query\text{-}Time\ Vision\ RAG}$ | Retrieving the matching **page image(s)** per user question and feeding the live pixels to a VLM to answer directly from visual detail. |
| $\color{#0D47A1}\mathbf{Native\ PDF\ Vision}$ | Passing raw PDF bytes directly to a multimodal API (like Google Gemini) so the model inspects both text and visual layouts across many pages in one call. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

Imagine trying to ask an expert analyst about a complex stock-market bar chart:

* **The Old OCR Way (Dictating Over the Phone to a Blind Expert):** You read every stray label off the page in random order (*"Q1... Q2... blue bar... 14.2... 18.4... legend... APAC..."*). Even a Nobel-prize economist gets confused because the **spatial relationship** between bars, axes, and colors was destroyed before they heard a word!
* **The VLM Way (Handing the Page to a Sighted Expert):** You simply **show them the printed page**. In one glance they see which bar belongs to Q3, follow the legend color to APAC, read the footnote at the bottom, and answer accurately!

```mermaid
flowchart TD
    PAGE["📄 <b>Incoming PDF Page</b>"]
    ROUTE{"🧭 <b>Smart Multimodal Router</b>"}

    TXT["⚡ <b>Clean Digital Text Page</b><br/><code>PyMuPDF / Docling → Hybrid Text RAG</code><br/><code>Fastest &amp; Cheapest (~$0.0001)</code>"]
    FORM["📋 <b>High-Volume Invoices &amp; Forms</b><br/><code>Azure AI Document Intelligence</code><br/><code>prebuilt-layout → Clean Markdown</code>"]
    VIS["👁️ <b>Charts · Diagrams · Complex Scans</b><br/><code>Render 200 DPI PNG → VLM</code>"]

    P1["💰 <b>Option A: VLM-to-Text (Index Once)</b><br/><code>Rich Markdown Caption → Hybrid Text RAG</code>"]
    P2["🎯 <b>Option B: Query-Time Page Image</b><br/><code>Retrieve Page → Send Pixels to VLM</code>"]

    PAGE --> ROUTE
    ROUTE -- "Plain Prose" --> TXT
    ROUTE -- "Structured Forms" --> FORM
    ROUTE -- "Charts / Visuals" --> VIS
    VIS --> P1
    VIS --> P2

    style PAGE fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style ROUTE fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style TXT fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style FORM fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style VIS fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    style P1 fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style P2 fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Stop forcing charts and visual tables through lossy character-by-character OCR.** Route clean prose to cheap text RAG, high-volume structured forms to **Azure AI Document Intelligence**, and chart/diagram pages directly to a **Vision-Language Model**!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Core 80/20 (Daily Multimodal RAG):** Rendering PDF pages at **`150–250 DPI`** via `PyMuPDF`, calling an env-configured **`VISION_MODEL`** (OpenAI Responses `input_image` or Claude multi-image), **VLM-to-Text at index time** (for low per-query cost), **Vision + Pydantic Structured Outputs**, and **Azure AI Document Intelligence** (`prebuilt-layout` → Markdown) for high-volume forms!
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Specialized Paths):** **Google Gemini Native PDF** (`google-genai`, `gemini-4-carbon`) for whole-PDF multimodal analysis, and **Query-Time Image RAG** when every pixel of a chart matters live.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.1 The Four Production Vision APIs Side by Side (December 2026 Verified)}}$

First, one tiny shared helper renders any PDF page cleanly at `200 DPI` with zero OS dependencies:

```python
# pip install pymupdf
import base64
import fitz

def pdf_page_to_b64_png(pdf_path: str, page_index: int, dpi: int = 200) -> str:
    """Render a 0-indexed PDF page at 200 DPI (sharp enough for tiny chart labels!)."""
    with fitz.open(pdf_path) as doc:
        png_bytes = doc[page_index].get_pixmap(dpi=dpi).tobytes("png")
    return base64.b64encode(png_bytes).decode("ascii")
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) OpenAI Vision (Responses API — Single or Multi-Image)}}$

```python
# pip install openai python-dotenv
import os
from dotenv import load_dotenv
from openai import AsyncOpenAI

load_dotenv()
# Load active vision model from .env (e.g., gpt-6-luna / gpt-6.2-sol; avoid retiring gpt-4o / gpt-5.x!)
VISION_MODEL = os.getenv("VISION_MODEL", "gpt-6-luna")
openai_client = AsyncOpenAI()


async def ask_openai_vision(b64_png: str, question: str) -> str:
    resp = await openai_client.responses.create(
        model=VISION_MODEL,
        input=[{
            "role": "user",
            "content": [
                {"type": "input_text", "text": f"Answer strictly from this page image. {question}"},
                {"type": "input_image", "image_url": f"data:image/png;base64,{b64_png}"},
            ],
        }],
    )
    return resp.output_text
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) Anthropic Claude Multi-Image Vision (Comparing Two Pages Side-by-Side)}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{December 2026 Breaking Change — Anthropic SDK}}$ `v2.0+` (`2026-10-21`)
> On modern `anthropic>=2.0` + Claude 5.5 models (`claude-sonnet-5-5`, `claude-opus-5-5`, `claude-haiku-5-5`), passing **`temperature`**, **`top_p`**, or **`top_k`** to `messages.create()` returns **HTTP 400**! Omit those sampling arguments on v2 Claude calls.

```python
# pip install "anthropic>=2.0.0"
import os
from anthropic import AsyncAnthropic

CLAUDE_VISION_MODEL = os.getenv("CLAUDE_VISION_MODEL", "claude-sonnet-5-5")
anthropic_client = AsyncAnthropic()


async def compare_two_chart_pages_claude(b64_q2: str, b64_q3: str) -> str:
    """Multi-image prompting: inspect Q2 and Q3 report pages simultaneously!"""
    msg = await anthropic_client.messages.create(
        model=CLAUDE_VISION_MODEL,
        max_tokens=600,
        # NOTE: Do NOT pass temperature / top_p / top_k on anthropic>=2.0 (causes HTTP 400!)
        messages=[{
            "role": "user",
            "content": [
                {"type": "text", "text": "Page 1 is Q2 2026; Page 2 is Q3 2026. Compare APAC revenue."},
                {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": b64_q2}},
                {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": b64_q3}},
            ],
        }],
    )
    return msg.content[0].text
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(c) Google Gemini Native Long-Context PDF (}}$ `google-genai` $\color{#283593}{\textsf{, Zero Rasterizing!)}}$

```python
# pip install google-genai
import os
from pathlib import Path
from google import genai
from google.genai import types

GEMINI_VISION_MODEL = os.getenv("GEMINI_VISION_MODEL", "gemini-4-carbon")
gemini_client = genai.Client()  # Reads GEMINI_API_KEY


def analyze_full_pdf_gemini(pdf_path: str, question: str) -> str:
    """Pass raw PDF bytes directly — Gemini reads every chart, table, and page natively!"""
    pdf_bytes = Path(pdf_path).read_bytes()
    resp = gemini_client.models.generate_content(
        model=GEMINI_VISION_MODEL,
        contents=[
            types.Part.from_bytes(data=pdf_bytes, mime_type="application/pdf"),
            question,
        ],
    )
    return resp.text
```

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(d) Azure AI Document Intelligence (Enterprise Layout and Form Extraction)}}$

Already introduced in Lesson `2.1.02` — for **high-volume invoices, tax forms, and dense tables**, Azure AI Document Intelligence (`azure-ai-documentintelligence 1.0.2`, `prebuilt-layout` → `DocumentContentFormat.MARKDOWN`, unified with Azure Content Understanding in Foundry Tools) delivers deterministic, compliant, cheaper per-page structured layout & tables than general-purpose VLMs!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.2 Vision + Structured Outputs (Phase 1.3 Bridge — Typed JSON From Pixels!)}}$

Pair a VLM with **Pydantic Structured Outputs** (Module `1.3`) to extract strictly validated financial records straight off a scanned invoice or chart page — zero brittle OCR regexes!

```python
# pip install openai pydantic
from pydantic import BaseModel, Field


class LineItem(BaseModel):
    description: str
    amount_usd: float


class ExtractedInvoice(BaseModel):
    vendor: str
    invoice_date: str = Field(description="ISO YYYY-MM-DD format")
    total_usd: float
    line_items: list[LineItem]


async def extract_invoice_from_image(b64_png: str) -> ExtractedInvoice:
    """Extract a validated Pydantic Invoice directly from a scanned page PNG."""
    resp = await openai_client.responses.parse(
        model=VISION_MODEL,
        input=[{
            "role": "user",
            "content": [
                {"type": "input_text", "text": "Extract all invoice fields strictly from this image."},
                {"type": "input_image", "image_url": f"data:image/png;base64,{b64_png}"},
            ],
        }],
        text_format=ExtractedInvoice,
    )
    return resp.output_parsed
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2.3 The Two Multimodal RAG Architectures (Mini-References)}}$

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(a) Pattern A — VLM-to-Text (Index-Time Captioning → Normal Hybrid Text RAG)}}$
* **What and why:** Run each chart/visual page through a VLM **once offline** to generate a detailed Markdown description (*"Bar chart of APAC revenue: Q1 $11.2M, Q2 $12.8M, Q3 $18.4M (+43.7% QoQ)..."*), then embed and search those descriptions in your standard **Module 2.2 + 2.3 Hybrid Text RAG**!
* **Key Features:** Reuses 100% of your existing `pgvector`/Qdrant + BM25 + Reranker stack; ultra-cheap and fast at query time (no image tokens sent per user question!).
* **✅ Use when:** Cost-sensitive, high-query-volume enterprise RAG where paying one offline VLM pass per page beats paying image tokens on 100,000 daily queries!
* **🚫 Avoid when → use Pattern B:** Users ask unpredictable fine-grained visual questions (*"Which two boxes connect with a dashed red arrow in diagram 4?"*) that an offline summary might omit.
* **⚠️ Gotcha:** Any visual detail omitted by your index-time captioning prompt is permanently invisible to search — write a crisp structured captioning prompt (*"List every axis label, data value, table cell, legend item, and footnote verbatim"*).

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{(b) Pattern B — Query-Time Multimodal Retrieval (Retrieve Page Image → Feed Pixels to VLM)}}$
* **What and why:** Retrieve the top `1–2` relevant page images (either via VLM-to-text descriptions OR via image-native **ColPali** in Lesson `02`!), then send the **actual rendered PNGs** to the VLM at answer time!
* **Key Features:** Zero information loss from lossy summaries; the VLM inspects exact chart geometry, footnotes, and diagrams live for the exact user question!
* **✅ Use when:** High-stakes financial, engineering, or medical visual analysis where pixel-accurate reading justifies higher per-query vision token cost.
* **🚫 Avoid when → use Pattern A:** High-QPS consumer/internal chat over mostly plain text or tight per-query latency/cost budgets.
* **⚠️ Gotcha:** Sending 10+ high-res images per query explodes both token bills and latency — retrieve strictly **`1–2` visual pages** per turn!

---

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: How a VLM Actually "Sees" a Bar Chart}}$
> A VLM does **not** run hidden Tesseract OCR under the hood! Instead, a **vision encoder** slices your `200 DPI` PNG into a grid of small square **image patches** (like tiny puzzle tiles) and projects every patch into the **exact same vector token space** used for text words. The transformer then runs **cross-modal self-attention across your text tokens and the image patch tokens simultaneously** — so the question words *"Q3"* and *"APAC"* directly attend to the pixels of the Q3 APAC bar and its axis label!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

The winning enterprise pattern combines **Pattern A + Pattern B** cleanly (which you will build in **Lesson `2.4.04` Milestone**!):
1. **At Index Time:** Detect visual/chart pages → run a one-time VLM-to-text pass to extract rich structured Markdown → index into your normal Hybrid RRF store (`pgvector` / Qdrant).
2. **At Query Time:** Use cheap Hybrid Text Search to pinpoint the **1 or 2 exact pages** — and if the matched page is flagged `has_visual_chart=True`, pass that page's saved **`200 DPI` PNG** straight to your VLM so the final answer comes from seeing the real pixels at a fraction of the cost!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Keep Depth Sharp Right Now)}}$
> * **Defer to Lesson `2.4.02` (`ColPali Architecture` `[OPTIONAL]`):** Skipping *even* index-time VLM-to-text by embedding page images directly with **ColPali / ColQwen2** and MaxSim late interaction!
> * **Defer to Lesson `2.4.03` (`Multimodal Chunking` `[OPTIONAL]`):** Isolating individual charts/tables and attaching surrounding caption metadata.
> * **Defer to Lesson `2.4.04` (`Milestone — Financial Report Analyser`):** Building and proving this exact Vision-beats-OCR workflow in runnable Python!
> * **Defer to Phase 5 (`5.1`):** Azure AI Vision (`analyze_image`, Custom Vision) and deep Azure AI Document Intelligence custom models for AI-102.

> [!TIP]
> ### 🎬 $\color{#1B5E20}{\textsf{Optional Visual Background (Shared Text-Image Space via CLIP)}}$
> * $\color{#FFB300}\bullet$ **[How do AI images and videos actually work? — Welch Labs](https://www.youtube.com/watch?v=iv-5mZ_9CPY)** *(first ~15 min covers CLIP)*: Visualizes how text and images get mapped into the **same vector neighborhood** using cosine similarity.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Tool / Pattern}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Best Pick When...}}$ | $\color{#BF360C}\textsf{\textbf{Key Trade-Off}}$ |
| :--- | :---: | :--- | :--- |
| **OpenAI / Claude Vision (Page PNGs)** | `🟢 Core` | Charts, diagrams, mixed slides, Vision + Pydantic JSON | Per-image token cost; watch Claude `v2.0` `temperature` rule! |
| **Azure AI Document Intelligence** | `🟢 Core (Enterprise)` | High-volume invoices, forms, multi-page financial tables | Best deterministic table/form Markdown; doesn't interpret complex charts like VLMs |
| **Google Gemini Native PDF** | `🟡 Occasional` | Whole multi-page visual PDFs analyzed in one long-context call | Higher per-call cost if queried repeatedly over the same static doc |
| **VLM-to-Text (Index) vs. Live Image (Query)** | `🟢 Core` | **VLM-to-Text** for low runtime cost · **Live Image (top 1–2 pages)** for max visual precision | Combine both: index via VLM-to-text, read top-1 PNG live! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20SILENT%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 1 — Low-DPI Chart Hallucination (72 DPI Blurry Pixels!)}}$
> Rendering PDF pages at default `72 DPI` makes small chart tick-labels and table decimals blurry. The VLM raises **zero error** — it confidently invents plausible numbers (`"$18.4M"` → `"$13.4M"`)! Always render financial charts and tables at **`150–250 DPI`** (`page.get_pixmap(dpi=200)`).

> [!CAUTION]
> ### 🚨 $\color{#B71C1C}{\textsf{Silent Trap 2 — Anthropic SDK}}$ `v2.0+` $\color{#B71C1C}{\textsf{HTTP 400 on}}$ `temperature` $\color{#B71C1C}{\textsf{/}}$ `top_p`
> Passing `temperature=0` or `top_p=1` to `anthropic_client.messages.create(...)` on `anthropic>=2.0` (`2026-10-21` API) with Claude 5.5 models immediately throws **HTTP 400**! Omit `temperature`, `top_p`, and `top_k` on v2 Claude Vision calls.

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{Silent Trap 3 — Per-Query Vision Token Explosion}}$
> Passing `20` raw high-resolution page PNGs on every user query blows up both API cost (`10–30×`) and latency! Use **VLM-to-Text at index time** so you pay the vision pass once per page, and send at most **`1–2` retrieved page images** at answer time.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference (60-Second Cheat Sheet)}}$

```text
RENDER CRISP PNG:       doc[i].get_pixmap(dpi=200).tobytes("png") -> base64  (NEVER 72 DPI!)
OPENAI VISION:          responses.create(model=VISION_MODEL, input=[...input_text + input_image...])
CLAUDE MULTI-IMAGE:     messages.create(model=CLAUDE_VISION_MODEL, ...)  [NO temperature on SDK v2.0+!]
GEMINI NATIVE PDF:      types.Part.from_bytes(data=pdf_bytes, mime_type="application/pdf")
ENTERPRISE FORMS:       Azure AI Document Intelligence ("prebuilt-layout" -> ContentFormat.MARKDOWN)
COST-SMART MULTIMODAL:  VLM-to-Text ONCE at index time -> Hybrid retrieve top-1 page -> VLM reads live PNG!
```

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> Expect *"How do you handle financial PDFs filled with charts and scanned tables in an enterprise RAG system without exploding token costs?"*
> **Winning Senior Answer:** *"Build a smart document router: clean prose goes to fast text RAG, high-volume structured forms/tables go to Azure AI Document Intelligence (`prebuilt-layout` → Markdown), and chart-heavy pages render at `200 DPI` for a **one-time index-time VLM-to-Text pass** (capturing every label, bar value, and footnote). At query time, cheap Hybrid Search retrieves the top 1–2 relevant pages, and only those 1–2 PNGs go to the VLM for pixel-accurate final answers."*

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question:** You build a RAG assistant over 200-page **scanned quarterly financial reports** packed with bar charts and merged tables.
1. Why does classic `OCR → Chunk → Embed` fail badly on chart questions?
2. Your first fix — sending all 30 chart page PNGs at `72 DPI` to a VLM on every user question — produces **wrong revenue numbers** AND a massive monthly API bill! Fix **both** the accuracy bug and the cost bug!

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{1. Why OCR Fails on Charts and Merged Tables:}}$
* OCR transcribes isolated character strings without preserving visual bar heights, legend colors, or merged multi-level column spans — turning charts into jumbled number-soup before embeddings ever see them.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{2. Fixing Both the Accuracy Bug and the Cost Bug:}}$
* **Fix the Accuracy Bug (`72 DPI` → `200 DPI`):** Blurry `72 DPI` images cause **Low-DPI Chart Hallucination** where the VLM misreads or invents small numbers. Render pages at **`150–250 DPI`** (`page.get_pixmap(dpi=200)`).
* **Fix the Cost Bug (VLM-to-Text at Index Time + Top-1/2 Retrieval):** Instead of sending 30 PNGs on every user query, run **one offline VLM-to-Text pass** per visual page to index rich Markdown descriptions into Hybrid Search. At query time, retrieve cheaply and pass **only the top 1–2 matching `200 DPI` PNGs** to the VLM (or answer directly from the indexed Markdown when sufficient) — slashing per-query vision token cost `10×–20×` while keeping pixel-accurate answers!

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{What's Next?}}$
VLM-to-text works great, yet it still depends on how well your offline captioning prompt described every chart detail. What if retrieval itself could **search raw page images directly** — zero OCR and zero captioning summaries — using per-patch embeddings? Let's take a crisp **`[OPTIONAL — PORTFOLIO DIFFERENTIATOR]`** look at **ColPali Architecture**!

Continue to **[02 — ColPali Architecture (Optional) →](02%20ColPali.md)**.

</details>
