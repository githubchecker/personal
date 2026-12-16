# $\Huge\color{#0D47A1}{\textsf{04 — Milestone: Financial Report Analyser (Vision)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%202.4-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MILESTONE%20PROJECT-2E7D32?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Mode-2--Stage%20Runnable-00897B?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 2** · **Module 2.4** · **Lesson 4 of 4** · [← 03 Multimodal Chunking (Optional)](03%20Multimodal%20Chunking.md) · [Phase 2 Index](../README.md) · [Next: Phase 2 Capstone — Enterprise Document Intelligence Platform →](../Phase%202%20Capstone%20-%20Enterprise%20Document%20Intelligence%20Platform.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-MILESTONE%20BRIEF-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Milestone Goal and Architecture}}$

* $\color{#D32F2F}\blacktriangleright$ **$\color{#B71C1C}{\textsf{The Challenge:}}$** Prove — with a real chart-embedded PDF right on your machine — that plain text extraction (`fitz.get_text()`) goes completely blind on embedded financial charts, while **200 DPI Page-as-Image + Index-Time VLM-to-Text + Live Vision QA + Structured Pydantic Extraction** reads every bar, legend, and percentage accurately at a fraction of naive per-query vision cost!
* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Module `2.4` (`01 VLMs`, `02 ColPali`, `03 Multimodal Chunking`), Module `1.3` (`Structured Outputs`), and Module `2.1.02` (`PyMuPDF` rasterizing).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** The multimodal vision branch of our **Phase 2 Capstone (Portfolio Project 1 — Enterprise Document Intelligence Platform)**!

### $\large\color{#1565C0}\blacktriangleright\space\color{#0D47A1}{\textsf{Success Criteria (Definition of Done)}}$

* $\color{#2E7D32}\bullet$ **Auto-generates a realistic 3-page financial report PDF** where Page 2 embeds a real `matplotlib` grouped bar chart PNG (`APAC Q3 = $18.4M`) with **zero text layer** for the chart numbers.
* $\color{#2E7D32}\bullet$ **Demonstrates the text-only failure live** (`"$18.4M"` is absent from `page.get_text()`).
* $\color{#2E7D32}\bullet$ **Detects visual pages automatically** (`len(page.get_images()) > 0`), renders at **`200 DPI`**, indexes via **one-time VLM-to-Text**, retrieves the top matching page cleanly, and feeds **only that 1 page image** to the VLM!
* $\color{#2E7D32}\bullet$ **Extracts a strictly validated Pydantic `QuarterlyMetric` JSON record** directly off the chart PNG (Stage B).

```mermaid
flowchart LR
    PDF["📄 <b>Financial Report PDF</b><br/><code>p.1 Prose · p.2 Bar Chart PNG · p.3 Prose</code>"]
    DET{"👁️ <b>Visual Page Detector</b><br/><code>page.get_images() or low text?</code>"}
    IMG["🖼️ <b>Render 200 DPI PNG</b><br/><code>PyMuPDF (Zero OS Binaries)</code>"]
    DESC["📝 <b>Index Once: VLM-to-Text</b><br/><code>Rich Markdown Chart Summary</code>"]
    IDX[("🗄️ <b>Text / Hybrid Index</b><br/><code>searchable_text + image_uri</code>")]

    Q["💬 <b>'What was Q3 APAC revenue?'</b>"]
    RET["🔎 <b>Retrieve Top-1 Page (p.2)</b>"]
    VLM["🤖 <b>Live VLM Reads p.2 PNG</b><br/><code>Grounded Answer + Pydantic JSON</code>"]

    PDF --> DET
    DET -- "Visual Page (p.2)" --> IMG --> DESC --> IDX
    DET -- "Clean Prose (p.1, p.3)" --> IDX
    Q --> RET --> VLM
    IDX -. "Cheap Text Search" .-> RET
    IMG -. "Send ONLY p.2 PNG<br/>at Answer Time!" .-> VLM

    style PDF fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style DET fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    style IMG fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style DESC fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style IDX fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    style Q fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style RET fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    style VLM fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
```

---

![Stage 1](https://img.shields.io/badge/STAGE%20A-ZERO--KEY%20CHART--PDF%20LAB-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🧪 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage A — Zero-Key Chart-PDF Lab (Run Immediately for \$0.00)}}$

Save as `milestone_2_4_stage_a.py` and run it directly — zero paid API keys required! It creates `acme_q3_2026_report.pdf` with a real embedded bar chart on Page 2, proves text extraction goes blind on the chart, and runs the complete multimodal detection → `200 DPI` PNG → VLM-to-Text indexing → top-page retrieval pipeline locally!

```python
# pip install pymupdf matplotlib numpy
"""Module 2.4 Milestone (Stage A): Auto-Generate Chart PDF, Expose Text-RAG Blindness & Run Vision Router."""

from __future__ import annotations

import base64
import io
import re
from pathlib import Path

import fitz  # PyMuPDF
import matplotlib

matplotlib.use("Agg")  # Headless backend — works cleanly inside servers & Docker with zero GUI!
import matplotlib.pyplot as plt
import numpy as np


# ==============================================================================
# 1. GENERATE A 3-PAGE FINANCIAL PDF WITH AN EMBEDDED BAR CHART PNG ON PAGE 2
# ==============================================================================
def _render_revenue_chart_png() -> bytes:
    """Create a crisp 200 DPI grouped bar chart PNG (APAC Q3 spike = $18.4M)."""
    quarters = ["Q1 2026", "Q2 2026", "Q3 2026"]
    apac = [11.2, 12.8, 18.4]
    emea = [10.1, 10.5, 11.0]

    x = np.arange(len(quarters))
    width = 0.34

    fig, ax = plt.subplots(figsize=(6.4, 3.8), dpi=200)
    b1 = ax.bar(x - width / 2, apac, width, label="APAC ($M)", color="#1565C0")
    b2 = ax.bar(x + width / 2, emea, width, label="EMEA ($M)", color="#00897B")

    ax.set_title("Regional Quarterly Revenue (FY 2026, USD Millions)", fontsize=12, fontweight="bold")
    ax.set_xticks(x)
    ax.set_xticklabels(quarters)
    ax.set_ylabel("Revenue ($M)")
    ax.set_ylim(0, 22)
    ax.legend()
    ax.bar_label(b1, fmt="$%.1fM", padding=3, fontsize=9)
    ax.bar_label(b2, fmt="$%.1fM", padding=3, fontsize=9)
    fig.tight_layout()

    buf = io.BytesIO()
    fig.savefig(buf, format="png", dpi=200)
    plt.close(fig)
    return buf.getvalue()


def create_financial_report_pdf(pdf_path: Path) -> None:
    """Build a 3-page PDF where Page 2's Q3 numbers exist ONLY inside the bar chart image!"""
    doc = fitz.open()

    # Page 1 — Clean digital executive prose
    p1 = doc.new_page()
    p1.insert_textbox(
        fitz.Rect(50, 50, 545, 300),
        "ACME CORP — Q3 2026 FINANCIAL REPORT (PAGE 1)\n\n"
        "Executive Summary: Consolidated operating margin expanded 210 bps in Q3 2026 driven by "
        "enterprise cloud renewals and disciplined R&D headcount growth. See Page 2 for the "
        "regional revenue breakdown chart.",
        fontsize=11,
    )

    # Page 2 — Title + EMBEDDED CHART IMAGE (NO text layer for $18.4M or +43.7%!)
    p2 = doc.new_page()
    p2.insert_text((50, 55), "PAGE 2 — REGIONAL REVENUE PERFORMANCE", fontsize=13)
    chart_png = _render_revenue_chart_png()
    p2.insert_image(fitz.Rect(50, 85, 545, 385), stream=chart_png)

    # Page 3 — Clean digital guidance prose
    p3 = doc.new_page()
    p3.insert_textbox(
        fitz.Rect(50, 50, 545, 300),
        "PAGE 3 — FY 2026 OUTLOOK AND RISK FACTORS\n\n"
        "Full-year capital expenditure guidance remains unchanged at $14.0M. Foreign exchange "
        "volatility in EUR and JPY remains our primary macroeconomic risk entering Q4.",
        fontsize=11,
    )

    doc.save(pdf_path)
    doc.close()


# ==============================================================================
# 2. MULTIMODAL ROUTER: DETECT VISUAL PAGES + RENDER 200 DPI PNG + VLM-TO-TEXT
# ==============================================================================
OFFLINE_VLM_CAPTION_PAGE_2 = (
    "[VLM-to-Text Chart Summary — Page 2]\n"
    "Grouped Bar Chart: 'Regional Quarterly Revenue (FY 2026, USD Millions)'.\n"
    "- APAC Revenue: Q1 2026 = $11.2M, Q2 2026 = $12.8M, Q3 2026 = $18.4M (+43.75% QoQ spike!).\n"
    "- EMEA Revenue: Q1 2026 = $10.1M, Q2 2026 = $10.5M, Q3 2026 = $11.0M."
)


def ingest_multimodal_pages(pdf_path: Path, vlm_describe_fn=None) -> list[dict]:
    """Extract text per page; if images exist, render crisp 200 DPI PNG + index VLM-to-Text!"""
    records: list[dict] = []
    with fitz.open(pdf_path) as doc:
        for page_no, page in enumerate(doc, start=1):
            raw_text = page.get_text("text", sort=True).strip()
            has_visuals = len(page.get_images(full=True)) > 0 or len(raw_text) < 30

            b64_png: str | None = None
            searchable_text = raw_text

            if has_visuals:
                # Render crisp 200 DPI PNG (NEVER 72 DPI!) for VLM reading
                png_bytes = page.get_pixmap(dpi=200).tobytes("png")
                b64_png = base64.b64encode(png_bytes).decode("ascii")
                vlm_desc = vlm_describe_fn(b64_png) if vlm_describe_fn else OFFLINE_VLM_CAPTION_PAGE_2
                searchable_text = f"{raw_text}\n\n{vlm_desc}".strip()

            records.append({
                "source": pdf_path.name,
                "page": page_no,
                "has_visuals": has_visuals,
                "raw_text_only": raw_text,
                "searchable_text": searchable_text,
                "b64_png": b64_png,  # In production, store in Blob/S3 and save image_uri here!
            })
    return records


# ==============================================================================
# 3. WORKING PAGE RETRIEVER (FIXES ORIGINAL UNDEFINED `retrieve_top_page` BUG!)
# ==============================================================================
TOKEN_RE = re.compile(r"[a-z0-9]+(?:-[a-z0-9]+)*")


def retrieve_top_page(question: str, indexed_pages: list[dict], field: str = "searchable_text") -> dict:
    """Rank pages by token-overlap relevance (Stage B replaces with Hybrid RRF over embeddings!)."""
    q_tokens = set(TOKEN_RE.findall(question.lower()))

    def _score(record: dict) -> int:
        doc_tokens = set(TOKEN_RE.findall(record[field].lower()))
        return len(q_tokens & doc_tokens)

    return max(indexed_pages, key=_score)


def main() -> None:
    pdf_path = Path("acme_q3_2026_report.pdf")
    create_financial_report_pdf(pdf_path)

    pages = ingest_multimodal_pages(pdf_path)
    p2 = pages[1]

    print("=== 1. PROOF THAT TEXT-ONLY EXTRACTION IS BLIND TO PAGE 2'S CHART ===")
    print(f"Page 2 raw_text_only: {p2['raw_text_only']!r}")
    print(f"Does raw text contain '$18.4M'? {'18.4' in p2['raw_text_only']}\n")  # False!

    print("=== 2. MULTIMODAL VLM-TO-TEXT ROUTER RESULT ===")
    question = "What was APAC Q3 2026 revenue in the regional bar chart?"
    winner = retrieve_top_page(question, pages, field="searchable_text")
    print(f"Retrieved Page: p.{winner['page']} | has_visuals={winner['has_visuals']} | PNG ready={winner['b64_png'] is not None}")
    print(f"Indexed Context:\n{winner['searchable_text']}")


if __name__ == "__main__":
    main()
```

---

![Stage 2](https://img.shields.io/badge/STAGE%20B-LIVE%20VISION%20%2B%20STRUCTURED%20JSON-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage B — Live Vision QA and Structured Pydantic Extraction}}$

Plug your live `.env` **`VISION_MODEL`** (e.g., `gpt-6-luna` / `gpt-6.2-sol`) directly into the exact Stage A pages — running the offline VLM-to-Text pass **once**, retrieving strictly the **1 winning page**, sending **only that 1 `200 DPI` PNG** to answer, and parsing a typed **`QuarterlyMetric`** object!

```python
# pip install openai pydantic python-dotenv
"""Module 2.4 Milestone (Stage B): Live VLM-to-Text + Top-1 Image QA + Structured Metric Extraction."""

import asyncio
import os
from pathlib import Path

from dotenv import load_dotenv
from openai import AsyncOpenAI
from pydantic import BaseModel

from milestone_2_4_stage_a import (
    create_financial_report_pdf,
    ingest_multimodal_pages,
    retrieve_top_page,
)

load_dotenv()
VISION_MODEL = os.getenv("VISION_MODEL", "gpt-6-luna")
client = AsyncOpenAI()


class QuarterlyMetric(BaseModel):
    region: str
    quarter: str
    revenue_usd_millions: float
    qoq_growth_percent: float
    source_page: int


async def call_vlm_on_png(b64_png: str, prompt: str) -> str:
    """Send ONE 200 DPI page PNG to the live VLM."""
    resp = await client.responses.create(
        model=VISION_MODEL,
        input=[{
            "role": "user",
            "content": [
                {"type": "input_text", "text": prompt},
                {"type": "input_image", "image_url": f"data:image/png;base64,{b64_png}"},
            ],
        }],
    )
    return resp.output_text


async def extract_structured_metric(b64_png: str, page_no: int) -> QuarterlyMetric:
    """Extract a validated Pydantic QuarterlyMetric straight off the chart pixels!"""
    resp = await client.responses.parse(
        model=VISION_MODEL,
        input=[{
            "role": "user",
            "content": [
                {
                    "type": "input_text",
                    "text": f"From this chart (page {page_no}), extract APAC Q3 2026 revenue and QoQ % growth vs Q2.",
                },
                {"type": "input_image", "image_url": f"data:image/png;base64,{b64_png}"},
            ],
        }],
        text_format=QuarterlyMetric,
    )
    return resp.output_parsed


async def run_live_analyser() -> None:
    pdf_path = Path("acme_q3_2026_report.pdf")
    if not pdf_path.exists():
        create_financial_report_pdf(pdf_path)

    # Step 1: Ingest pages; run live VLM-to-Text ONCE on visual pages!
    pages = ingest_multimodal_pages(pdf_path)
    for p in pages:
        if p["has_visuals"] and p["b64_png"]:
            p["searchable_text"] = await call_vlm_on_png(
                p["b64_png"],
                "Describe every chart, axis, bar value, table cell, and footnote on this page verbatim.",
            )

    # Step 2: Cheap text retrieval finds ONLY the 1 relevant page (p.2)!
    question = "What was APAC Q3 2026 revenue and how did it compare to EMEA?"
    best_page = retrieve_top_page(question, pages)

    # Step 3: Live pixel-accurate answer + Structured Pydantic JSON from p.2 PNG ONLY!
    answer = await call_vlm_on_png(
        best_page["b64_png"],
        f"Answer strictly from this page (p.{best_page['page']}) and cite (p.{best_page['page']}). {question}",
    )
    metric = await extract_structured_metric(best_page["b64_png"], best_page["page"])

    print(f"\nLive Vision Answer:\n{answer}\n")
    print(f"Validated Pydantic JSON:\n{metric.model_dump_json(indent=2)}")


if __name__ == "__main__":
    asyncio.run(run_live_analyser())
```

> [!TIP]
> ### ⚪ $\color{#1B5E20}{\textsf{Full-Track Portfolio Upgrade — Drop In ColPali /}}$ `ColQwen2`
> Want to skip even the index-time VLM-to-Text loop on a GPU machine? Replace `retrieve_top_page(...)` with 3 lines of **`byaldi`** (`Lesson 2.4.02`):
> `rag = RAGMultiModalModel.from_pretrained("vidore/colqwen2-v1.0")` → `rag.index("acme_q3_2026_report.pdf", index_name="q3")` → `hits = rag.search(question, k=1)` → pass `hits[0].base64` straight into `call_vlm_on_png(...)`!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference — What This Milestone Proves}}$

```text
VISUAL ROUTER:      page.get_images(full=True) or len(raw_text) < 30 -> render 200 DPI PNG!
COST CONTROL:       VLM-to-Text ONCE at index time -> cheap retrieval -> send ONLY top-1 PNG live!
STRUCTURED OUTPUT:  responses.parse(..., text_format=QuarterlyMetric) -> validated JSON off pixels!
FULL-TRACK UPGRADE: Swap retrieval step for ColPali / ColQwen2 (byaldi) for 100% OCR- & caption-free RAG!
```

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

**Question:** Sending **all 200 page PNGs** of an annual financial filing to a VLM on every user question is accurate yet slow and prohibitively expensive. Walk through the **two-step architectural pattern** from today's milestone that preserves pixel-accurate answers while cutting per-query vision cost by **`~99%`**!

<details>
<summary><b>🔍 Click to Reveal the Answer and Architecture Walkthrough</b></summary>

<br/>

### $\color{#0D47A1}\blacktriangleright\space\color{#1565C0}{\textsf{The Two-Step Cost-Smart Vision RAG Pattern:}}$
1. **Offline (Pay Once Per Visual Page):** Run a visual-page detector (`page.get_images()` / low text), render only visual pages at **`200 DPI`**, and call **VLM-to-Text once** to store rich Markdown chart/table descriptions in your Hybrid Search index alongside lightweight `image_uri` pointers (Blob/S3).
2. **Online (Pay for 1–2 PNGs Per Query):** Use cheap Hybrid Text Search over the descriptions to pinpoint strictly the **top 1–2 matching pages**, then fetch and send **only those 1–2 `200 DPI` PNGs** to the VLM at answer time!
* **Why it wins:** You pay the heavy vision pass **once per page offline** (not `200 × queries`), while the final answer still comes from the model inspecting the **actual chart pixels**!

---

### $\color{#00897B}\blacktriangleright\space\color{#00695C}{\textsf{All Four Phase 2 Modules Complete — Time for Portfolio Project 1!}}$
You have mastered **RAG Core (`2.1`)**, **Vector Infrastructure (`2.2`)**, **Hybrid Search & Reranking (`2.3`)**, and **Multimodal Vision RAG (`2.4`)**. Now let's fuse **Phase 1's production FastAPI gateway** + **all of Phase 2** into one shippable, interview-winning repository!

Continue to **[Phase 2 Capstone — Enterprise Document Intelligence Platform →](../Phase%202%20Capstone%20-%20Enterprise%20Document%20Intelligence%20Platform.md)**.

</details>
