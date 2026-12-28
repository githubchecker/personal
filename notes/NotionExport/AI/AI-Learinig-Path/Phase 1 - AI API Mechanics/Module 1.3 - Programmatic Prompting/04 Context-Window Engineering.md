# $\Huge\color{#0D47A1}{\textsf{04 — Context-Window Engineering}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW-FFB300?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.3** · **Lesson 4 of 6** · [← Prev: 03 Reasoning Patterns](03%20Reasoning%20Patterns%20-%20Few-shot%20CoT%20and%20ReAct.md) · [Phase 1 Index](../README.md) · [Next: 05 Optional — DSPy →](05%20Optional%20-%20DSPy.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `03`, you saw how Few-Shot examples, CoT scratchpads, and ReAct tool loops dramatically boost accuracy—and **rapidly balloon your prompt's token count**! Because LLMs are stateless (`0.0.7`), every turn resends conversation history. Without disciplined **context-window engineering**, multi-turn chats crash with `context_length_exceeded`, bills explode because a timestamp broke your KV cache, critical facts vanish in the **middle** of long prompts, and reasoning models (`o3`, `DeepSeek-R1`) silently stall for 60 seconds!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.0.7` & `0.3.1` (`tiktoken` token budgeting), `1.2.02` (Prompt Caching), and `03 Reasoning Patterns` (Few-Shot / CoT / `o3`).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** **Phase 2** (why chunked RAG beats stuffing a 1M context window), **Phase 3** (LangGraph agent memory trimming), and **Phase 4.4** (Prompt Caching & LLMLingua compression).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Every wasted input token costs money and slows Time-to-First-Token on **every single call**. Designing clean **sliding-window + summarisation buffers**, **cache-friendly prefix ordering**, and **reasoning-model routing** directly controls both latency and monthly cloud spend.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Token\space Budget}$ | The hard sum `system + history + retrieved docs + reserved output <= context window`. |
| $\color{#0D47A1}\mathbf{Sliding\text{-}Window\space Buffer}$ | Keeping only the most recent `N` turns (within a token cap) while always preserving the `system` prompt. |
| $\color{#00695C}\mathbf{Conversation\space Summarisation}$ | Compressing older chat turns into a short running summary using a fast, cheap model (`gpt-4o-mini`). |
| $\color{#4A148C}\mathbf{KV\space Cache\space (Prefix\space Caching)}$ | Providers caching already-processed tokens from the **start** of your prompt up to the **first byte that changes**. |
| $\color{#D32F2F}\mathbf{Lost\text{-}in\text{-}the\text{-}Middle}$ | LLMs attend sharpest to facts near the **beginning and end** of a long prompt, and worst to facts buried in the middle. |
| $\color{#E65100}\mathbf{Reasoning\space Models\space (o3,\space DeepSeek\text{-}R1)}$ | Models that spend hidden internal thinking tokens before answering—stronger on hard logic, **5–20× pricier and slower**. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Packing a Carry-On Suitcase}}$

Think of the context window as a **carry-on suitcase**:
* Even if you buy a huge `1M`-token trunk, you still pay excess baggage fees for every extra pound (token!) and lose your passport at the bottom (**lost-in-the-middle**).
* Smart travelers **keep today's essentials crisp at the top** (**sliding window**), **vacuum-pack older items** (**summarisation**), and **never repack the bottom half** (**KV-cache stable prefix**)!

```mermaid
flowchart LR
    subgraph Prompt ["📦 Cache-Optimal Prompt Layout (Start → End)"]
        direction LR
        S1["1. 🔒 Fixed System Rules<br/>(NEVER Changes → KV Cache HIT!)"] --> S2["2. 📚 Few-Shot / Static Docs<br/>(Rarely Changes → KV Cache HIT!)"]
        S2 --> S3["3. 📝 Rolling Summary<br/>(Old Turns Compressed)"]
        S3 --> S4["4. 💬 Last N Turns + New Question<br/>(Dynamic Tail — Changes Per Call)"]
    end

    style Prompt fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    style S1 fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style S2 fill:#C8E6C9,stroke:#2E7D32,color:#1B5E20
    style S3 fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style S4 fill:#FFF3E0,stroke:#E65100,color:#BF360C
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> More context is **neither free nor automatically smarter**. The best context window is the **smallest, highest-signal set of tokens**—ordered **stable-first, dynamic-last**!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Counting exact budgets with **`tiktoken`**, combining a **sliding window + rolling summary**, ordering prompts **stable-first** for KV-cache hits, and knowing when **chunked RAG beats long-context stuffing**.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Hard Logic & Cost Control):** Integrating **reasoning models (`o3`, `DeepSeek-R1`)** strictly on hard tasks while reserving plenty of **`max_completion_tokens`**.
> * $\color{#757575}\blacktriangleright$ **Reference Only (Phase 4):** Prompt compression models like `LLMLingua-2` (`Phase 2.3` & `4.4`).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.1 Runnable Sliding-Window History Buffer (Within Token Budget)}}$ (`🟢 Core`)

Never slice chat history blindly by turn count alone (one turn might contain 4,000 tokens!). Walk **backwards** from the newest message, stopping once your token budget is full—while always pinning the `system` prompt first:

```python
import tiktoken

enc = tiktoken.get_encoding("o200k_base")

def trim_to_token_budget(messages: list[dict], max_history_tokens: int = 2000) -> list[dict]:
    """Always keep system prompt(s) + as many recent turns as fit in max_history_tokens."""
    system_msgs = [m for m in messages if m["role"] == "system"]
    chat_turns  = [m for m in messages if m["role"] != "system"]

    used = sum(len(enc.encode(m.get("content") or "")) + 6 for m in system_msgs)
    kept_recent: list[dict] = []

    for msg in reversed(chat_turns):
        msg_tokens = len(enc.encode(msg.get("content") or "")) + 6
        if used + msg_tokens > max_history_tokens:
            break
        kept_recent.append(msg)
        used += msg_tokens

    kept_recent.reverse()                             # Restore chronological order!
    return system_msgs + kept_recent
```

> [!WARNING]
> ### $\color{#D84315}{\textsf{SILENT TOOL-PAIR TRUNCATION CRASH}}$
> If your chat history contains **tool calls (`1.2.06`)**, never slice right *between* an assistant's `tool_calls` message and its matching `role="tool"` response—the API immediately rejects the orphaned message with **`400 BadRequestError`**! Always keep each `(assistant tool_calls + all matching tool results)` grouped as one atomic block when trimming:
> ```python
> def trim_tool_safe(messages: list[dict], keep_last_user_groups: int = 3) -> list[dict]:
>     """Slice strictly on 'user' boundaries so tool_calls + tool replies stay intact!"""
>     sys_msgs = [m for m in messages if m["role"] == "system"]
>     turns = [m for m in messages if m["role"] != "system"]
>     user_starts = [i for i, m in enumerate(turns) if m["role"] == "user"]
>     if len(user_starts) <= keep_last_user_groups:
>         return messages
>     cut = user_starts[-keep_last_user_groups]
>     return sys_msgs + turns[cut:]  # Always starts cleanly on a user turn!
> ```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.2 Conversation Summarisation (Sliding Window + Running Summary)}}$ (`🟢 Core`)

Pure truncation permanently forgets early facts (*"My budget is $1,500"*). The gold-standard chat memory combines **the last `N` turns verbatim** with a **rolling summary of older turns** compressed by a fast, cheap model (`gpt-4o-mini`):

```python
from openai import AsyncOpenAI

client = AsyncOpenAI()

async def compress_old_turns(existing_summary: str, dropped_turns: list[dict]) -> str:
    """Use a fast, cheap model to fold older dropped turns into a concise running summary."""
    transcript = "\n".join(f"{m['role']}: {m['content']}" for m in dropped_turns)
    prompt = (
        "Update the running conversation summary with any new facts, user goals, or decisions.\n"
        f"Previous summary:\n{existing_summary or '(none)'}\n\n"
        f"New turns to fold in:\n{transcript}\n\n"
        "Return a concise updated summary (max 120 words)."
    )
    resp = await client.chat.completions.create(
        model="gpt-4o-mini",                          # Cheap fast model for background compression!
        messages=[{"role": "user", "content": prompt}],
        temperature=0,
        max_tokens=180,
    )
    return resp.choices[0].message.content or existing_summary
```

* **Truncation vs. Sliding Window vs. Summarisation:**
  * **Truncation (`⚪ Reference`):** Drop oldest turns—use only when early context is truly disposable.
  * **Sliding Window (`🟢 Core`):** Keep last `N` turns within token budget—great fast default.
  * **Sliding Window + Rolling Summary (`🟢 Core`):** Best for long multi-turn assistants (costs 1 tiny `gpt-4o-mini` call only when history overflows!).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.3 KV Cache Awareness: Ordering Messages to Maximise Cache Hits}}$ (`🟢 Core`)

Both OpenAI (automatic prefix caching) and Anthropic (`cache_control`, `1.2.02`) hash your prompt **strictly from Token #1 up to the VERY FIRST token that changes**. One tiny mistake on Line 1 silently destroys 100% of your cache savings!

```diff
- ❌ CACHE-BUSTING ORDER (0% Cache Hit Rate — pays 100% full price every single call!):
- System Prompt:
-   "Current timestamp: 2026-12-14T11:30:02Z   <-- Changes EVERY second -> invalidates entire prompt!
-    User ID: alice_42
-    [4,000 tokens of unchanging company policy rules...]"

+ ✅ CACHE-OPTIMAL ORDER (90% Discount on Repeat Reads!):
+ System Prompt:
+   "[4,000 tokens of unchanging company policy rules...]   <-- 100% IDENTICAL prefix -> CACHE HIT!"
+ User Message (at the very end!):
+   "Timestamp: 2026-12-14T11:30:02Z | User: alice_42 | Question: ..."
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.4 Long-Context Models (128K–1M+) vs. Chunked RAG}}$ (`🟢 Core Architect`)

Just because a model accepts `200K` or `1M` tokens doesn't mean you should paste your entire company drive into every request:
* **Use Full Long Context when:** Analyzing **one single moderate document** (e.g., a 30-page contract) *holistically* (comparing clause 2 against clause 48) in a one-off or cached session.
* **Use Chunked RAG (`Phase 2`) when:** Searching across **many documents**, answering frequent queries (cheap per-query cost!), needing crisp page citations, and avoiding **lost-in-the-middle** degradation. *(When using long context, place the most critical instructions/facts at the **very start or very end**, never buried in the middle!)*

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.5 Reasoning Model Integration: OpenAI o3 and DeepSeek-R1 Tradeoffs}}$ (`🟡 Architect`)

Integrating dedicated **reasoning models** (`o3`, `o3-mini`, `DeepSeek-R1`) requires three special context-window habits:

1. **Latency & Cost Reality:** Reasoning models spend hundreds to thousands of hidden **reasoning tokens** before outputting visible text—expect **10–120s** latency and **5–20×** higher cost (hidden thinking tokens are billed at **output-token rates**!).
2. **Reserve Headroom in `max_completion_tokens`:** On OpenAI `o3` models, `max_completion_tokens` covers **BOTH hidden thinking tokens AND visible output**! Setting `max_completion_tokens=200` on a hard task causes `o3` to burn all 200 tokens thinking and return **empty `""` text**—always give generous caps (e.g., `2048–8192`) and tune `reasoning_effort="low" | "medium" | "high"`.
3. **Selective Routing Only:** Keep 90%+ of standard chat/extraction on fast chat models (`gpt-4o-mini` / `claude-sonnet`); route to `o3` / `DeepSeek-R1` **only** where Evals prove standard models fail (complex math, multi-hop policy audits, tricky code architecture)!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Direct Foundation for Phase 2 (RAG) & Phase 3 (Agents):** Phase 2's chunking/retrieval solves *document* context limits, while Phase 3's LangGraph checkpointers use these exact **sliding-window + summarisation** reducers to stop long-running agents from overflowing their context!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Automatic prompt compilation & few-shot selection (`DSPy`)** → next lesson (`05 Optional — DSPy`)
> * $\color{#0288D1}\bullet$ **Full enterprise chunked RAG pipelines (`pgvector`, Hybrid Search, Reranking)** → `Phase 2`
> * $\color{#0288D1}\bullet$ **Token-level prompt compression (`LLMLingua-2`) & Redis Semantic Caching** → `Phase 2.3` & `Phase 4.4`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Chat History** | `🟢 Core (Daily)` | Truncation vs. **Sliding Window + Summary** | **Sliding Window + Rolling Summary** keeps recent turns crisp and old facts alive cheaply! |
| **Big Corpus** | `🟢 Core (Daily)` | Full Long Context vs. **Chunked RAG** | **RAG** for large/multi-doc/frequent queries · **Full Context** for 1 moderate doc read holistically. |
| **Model Class** | `🟡 Occasional` | Standard Chat vs. **Reasoning (`o3` / `R1`)** | **Standard Chat** for 90% of fast UX · **Reasoning** only on hard multi-hop/code tasks where standard fails. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **KV / Prompt Cache hit rate is `0%`!** *(Silent 10× Bill Trap!)* | Placed a dynamic timestamp or `user_id` at the **start** of the system prompt! | Move **all dynamic text to the very end**; keep the static prefix byte-identical! |
| **`400 BadRequestError` right after sliding window trims chat** | Sliced between an assistant `tool_calls` turn and its `role="tool"` result. | Keep `(assistant tool_calls + tool results)` grouped atomically when trimming! |
| **`o3` returns empty text `""` with `finish_reason="length"`!** *(Silent Trap!)* | Hidden reasoning tokens consumed 100% of a small `max_completion_tokens` cap. | Raise **`max_completion_tokens`** (`>= 2048`) or lower `reasoning_effort="low"`. |
| **Model misses a key fact buried in a 60K-token prompt** | **Lost-in-the-middle** attention dip. | Place critical instructions/facts at the **start or end**, or switch to chunked RAG. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}

* $\color{#2E7D32}\bullet$ **Budget:** `system + rolling_summary + recent_turns + retrieved_chunks + reserved_output <= context_window` (counted via `tiktoken`).
* $\color{#2E7D32}\bullet$ **KV Cache Order:** **Static prefix FIRST** (`system` + examples) → **Dynamic tail LAST** (timestamps + user query).
* $\color{#2E7D32}\bullet$ **Reasoning Models (`o3`, `DeepSeek-R1`):** 10–120s latency, 5–20× cost (hidden thinking billed as output!), generous `max_completion_tokens`, route selectively!

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you manage a 100-turn chat without overflowing the context window—and why would putting `current_time` on line 1 of your system prompt spike your API bill?"* → Keep a **sliding window** of recent turns within a `tiktoken` budget (preserving tool-call pairs atomically) plus a **rolling summary** of older turns compressed by a cheap model (`gpt-4o-mini`). Putting `current_time` on line 1 mutates the very first tokens on every call, **invalidating prefix KV / Prompt Caching** for the entire prompt—always place static rules first and dynamic fields last!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **KV-Cache Bug Spotter:** Your team embeds a 4,000-token policy manual in the system prompt, preceded by `Today's date and time: 2026-12-14 11:33:05`. Despite repeated calls every second, your provider dashboard shows **zero prompt-cache hits**. **Why—and what 1-line reorder fixes it?**
2. **Reasoning-Model Trap:** You route a tough legal-comparison question to `o3-mini` with `max_completion_tokens=200`. It returns `""` (empty text) with `finish_reason="length"`. **What happened to those 200 tokens?**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Fixing the Broken KV / Prompt Cache}}$
* $\color{#D32F2F}\bullet$ **Why 0% hits:** Prefix KV caches match byte-for-byte from **Token #1** up to the first changed token. Because the timestamp changed every second on Line 1, it invalidated the entire 4,000-token manual on every single call!
* $\color{#2E7D32}\bullet$ **Fix:** Put the **unchanging 4,000-token policy manual FIRST** in the system prompt, and move the dynamic timestamp to the **very end** (inside the `user` message).

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Why o3-mini Returned Empty Text}}$
* $\color{#D32F2F}\bullet$ On OpenAI `o3` models, `max_completion_tokens` covers **both hidden internal reasoning tokens AND visible output tokens**. The model spent all 200 tokens thinking internally before writing a single visible word!
* $\color{#2E7D32}\bullet$ **Fix:** Provide a generous `max_completion_tokens` ceiling (e.g., `2048–4096`) and adjust `reasoning_effort` (`"low"` / `"medium"` / `"high"`) to control cost and latency.

---

🎉 **Lesson Complete!** You now know how to hand-craft, template, structure, and budget prompts cleanly. Before building your `Module 1.3` Milestone classifier, take a crisp `[OPTIONAL]` look at how **DSPy** automates prompt optimization with data: continue to [05 Optional — DSPy →](05%20Optional%20-%20DSPy.md)

</details>