# 🟢 Phase 0 — Foundations

The groundwork that makes Phases 1–5 make sense: the **concepts** (what a model actually is), the
**Python** to build with, the **PyTorch / Hugging Face** basics, and the **core AI constructs**
(tokens, embeddings, LLM-API basics). If you're new to AI, start at **0.0** — it's reading-only.

> 💡 New AI word? → [AI Terms — Plain-English Glossary](../AI%20Terms%20-%20Plain%20English%20Glossary.md).

## Sub-phases (Recommended Novice Reading Order: `0.0 → 0.1 → 0.3 → 0.2`)

> 💡 **Why read `0.3` *before* `0.2`?** `Phase 0.3` teaches plain-English **tokens, embeddings, and LLM API calls** with gentle analogies — making `Phase 0.2` (`bfloat16`, `attention_mask`, `AutoTokenizer`, `temperature`) click immediately instead of feeling abrupt! *(Folders keep their Road Map numbers `0.2` and `0.3` so no links break.)*

1. [**Phase 0.0 — Conceptual Foundations**](Phase%200.0%20-%20Conceptual%20Foundations/README.md) — AI domains, classical ML, evaluation metrics, leakage & drift (`0.0.1`–`0.0.5`), plus LLMs, parameters/VRAM, transformers, RAG & model lifecycle (`0.0.6`–`0.0.12`; reading-only; + optional internals `0.0.13`–`0.0.15` and `0.0.1b` best read *after* `0.0.12`).
2. [**Phase 0.1 — Python**](Phase%200.1%20-%20Python/README.md) — Python from scratch, for AI (`async`/`await`, Pydantic, `TypedDict`, type hints, NumPy & HTTP).
3. [**Phase 0.3 — Core AI Constructs**](Phase%200.3%20-%20Core%20AI%20Constructs/README.md) *(Read 3rd!)* — tokenomics (`tiktoken`, BPE/WordPiece/SentencePiece), embedding vectors & OpenAI `embeddings.create`, LLM API fundamentals (+ JSON Schema primer, streaming & tool schemas), and Token-Aware PDF Document Splitter (`0.3.1`–`0.3 Milestone`).
4. [**Phase 0.2 — PyTorch**](Phase%200.2%20-%20PyTorch/README.md) *(Read 4th!)* — tensors (`bfloat16`, broadcasting), masked mean pooling, GPU/VRAM `× 1.25` sizing, `eval()`/`inference_mode()`, ONNX, Hugging Face Transformers, 4/8-bit quantisation, and 10K-vector batch embedding engine (`0.2.1`–`0.2 Milestone`).

➡️ Next: [Phase 1 — AI API Mechanics](../Phase%201%20-%20AI%20API%20Mechanics/README.md).