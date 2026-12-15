# $\Huge\color{#0D47A1}{\textsf{04 — Streaming with Server-Sent Events (SSE)}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(82%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.1** · **Lesson 4 of 11** · [← Prev: 03 Error Handling and Resilience](03%20Error%20Handling%20and%20Resilience.md) · [Phase 1 Index](../README.md) · [Next: 05 Structure — APIRouter, Middleware, CORS →](05%20Structure%20-%20APIRouter%20Middleware%20CORS.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `01`–`03`, every endpoint returned **one complete JSON blob**—and raised `HTTPException(503)` when an LLM failed. Yet an LLM takes 5–10 seconds to finish a long reply (`0.0.7` Decode loop). Making users stare at a blank spinner for 8 seconds feels broken! You need to **stream tokens live** the instant each word arrives—while solving three new production traps: stopping generation when a user closes their tab, preventing proxies from silently buffering your stream, and reporting mid-stream errors **after** `200 OK` headers have already been sent!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01` (`async def`), `03` (error handling), `Phase 0.1` Lessons 08 & 23 (async generators), and `Phase 0.3` (`stream=True` delta chunks).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `05 Middleware` (why `BaseHTTPMiddleware` conflicts with SSE!), `08 Testing` (`client.stream(...)`), `11 Milestone — Streaming AI Gateway`, and real OpenAI/Anthropic streaming proxies in `Module 1.2`.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** **FastAPI + SSE streaming appears in ~82% of AI engineering job descriptions.** Slashing **Time-to-First-Token (TTFT)** from 6 seconds down to ~200 ms is the single biggest perceived-speed win in any AI product.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Streaming}$ | Sending pieces of an HTTP response the moment they are ready instead of waiting for the entire answer to finish. |
| $\color{#0D47A1}\mathbf{Server\text{-}Sent\space Events\space (SSE)}$ | A simple, standard way for a server to push a **one-way** stream of text events to a client over plain HTTP. |
| **`StreamingResponse`** | FastAPI's response class that takes an **async generator** and forwards every `yield`ed chunk immediately. |
| **`data:` Line & `\n\n`** | One SSE message: `data: <payload>\n\n` — the trailing **blank line** signals "this event is complete." |
| $\color{#00695C}\mathbf{TTFT\space (Time\text{-}to\text{-}First\text{-}Token)}$ | How long a user waits before the very first word appears on screen (streaming makes this tiny). |
| **`event:` / `id:` / `retry:`** | Optional SSE fields: named event type (`event: error`), sequence ID (`Last-Event-ID` reconnect), and reconnect delay (ms). |
| $\color{#4A148C}\mathbf{Heartbeat\space (:\space ping)}$ | A comment line starting with `:` sent during silent pauses so load balancers don't kill an idle stream. |
| $\color{#D32F2F}\mathbf{Client\space Disconnect}$ | Detecting that the user closed the tab (`await request.is_disconnected()`) so you stop billing LLM tokens immediately. |
| **`sse-starlette`** | A production library (`EventSourceResponse`) that handles SSE formatting, heartbeats, and disconnects automatically. |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: A Ticker Tape vs. A Sealed Letter}}$

A normal API response is a **sealed letter**: the writer finishes all 5 paragraphs, seals the envelope, and mails it—so the reader stares at an empty desk for 8 seconds. **SSE streaming is a live ticker tape**: every word prints out on the reader's screen the exact millisecond it is generated. Total writing time is identical, yet the experience feels 10× faster!

```mermaid
sequenceDiagram
    participant C as 💻 Client (Browser / curl)
    participant S as ⚡ FastAPI StreamingResponse
    participant L as 🤖 Upstream LLM (stream=True)
    C->>S: POST /chat (Prompt)
    S-->>C: HTTP 200 OK (text/event-stream, X-Accel-Buffering: no)
    S->>L: Request stream=True
    loop Every Generated Token
        L-->>S: Token delta ("Hello ")
        S-->>C: data: {"delta": "Hello "}\n\n
    end
    L-->>S: Done
    S-->>C: data: [DONE]\n\n (Close Stream)
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> You hand FastAPI an **`async def` generator** that `yield`s SSE-formatted text chunks; `StreamingResponse` holds one HTTP connection open and pushes each chunk straight to the client the instant your generator yields it!

**The Old / Painful Way (No Streaming):** Calling `reply = await llm.generate(prompt)` and returning `{"reply": reply}` forces users to stare at a spinner for the full 5–10 seconds—and risks gateway timeouts on long reasoning answers.

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Building an **async generator + `StreamingResponse(..., media_type="text/event-stream")`** proxy, ending every event with `\n\n`, adding **`X-Accel-Buffering: no`**, checking **`await request.is_disconnected()`**, buffering partial replies cleanly, and emitting **`event: error`** on mid-stream crashes.
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Batteries-Included & Long Runs):** Sending **`: ping\n\n`** heartbeats during slow thinking pauses, using **`sse-starlette`** (`EventSourceResponse`), and attaching `id:` for **`Last-Event-ID`** reconnection.
> * $\color{#757575}\blacktriangleright$ **Reference / `[OPTIONAL]` Awareness:** **WebSockets** (two-way voice/live agents — detailed in `10 Optional`) and **Long-polling** (legacy fallback only).

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.1 A Minimal Streaming Endpoint (and Testing Live With curl -N)}}$ (`🟢 Core`)

```python
import asyncio
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

# An ASYNC GENERATOR (Phase 0.1 Lessons 08 + 23): yields one piece at a time
async def token_stream(message: str):
    for word in message.split():
        await asyncio.sleep(0.2)                  # Simulates LLM token generation delay
        yield f"data: {word}\n\n"                 # SSE format: MUST end with a blank line (\n\n)!
    yield "data: [DONE]\n\n"                      # OpenAI-style explicit end sentinel

@app.get("/stream")
async def stream(message: str = "Hello from a streaming AI service"):
    return StreamingResponse(
        token_stream(message),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",          # Don't let browsers/CDNs cache live streams
            "X-Accel-Buffering": "no",            # CRITICAL: stops Nginx/proxies from buffering chunks!
        },
    )
```

Test it live in PowerShell (`-N` turns off `curl`'s local output buffer so words appear live):
```powershell
curl -N "http://127.0.0.1:8000/stream"
# data: Hello
#
# data: from
# ...
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.2 The Complete SSE Wire Format (Reconnection and Heartbeats)}}$ (`🟢 Core` / `🟡 Occasional`)

Every SSE event is plain UTF-8 text terminated by a **blank line (`\n\n`)**:

```text
event: token            # (Optional) Named event type (e.g., "token", "error", "metadata")
id: 42                  # (Optional) Sequence ID — browser sends `Last-Event-ID: 42` on reconnect!
retry: 3000             # (Optional) Tell browser to wait 3,000 ms before auto-reconnecting
data: {"delta": "Hi"}   # Payload (JSON-encoding deltas safely preserves newlines & spaces!)
                        # <-- BLANK LINE ends this event!
: ping                  # Comment line (starts with ':') — ignored by client, keeps idle proxy warm!
```

* **JSON-Encoding Deltas Pro-Tip:** If an LLM generates a raw newline `\n` inside Markdown or code, raw `data: \n\n` accidentally terminates the SSE event early! Wrapping deltas as **`data: {"delta": "..."}`** (`json.dumps`) keeps newlines, code blocks, and leading spaces 100% intact!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.3 Production Streaming LLM Proxy: Disconnects, Partial Buffering and Mid-Stream Errors}}$ (`🟢 Core`)

This single production pattern solves **all four** real-world streaming problems at once:
1. **Disconnect Guard (`is_disconnected()`):** Stops calling/billing the LLM the instant the user closes their browser tab.
2. **Partial Response Buffering:** Collects yielded chunks into `partial_chunks` so even if the user disconnects halfway or the provider fails, your `finally:` block can save/log the partial answer and exact token count!
3. **Mid-Stream Error Event (`event: error`):** Because HTTP `200 OK` headers already shipped before token #1, you **cannot** `raise HTTPException(503)` mid-stream—emit a clean `event: error` instead!
4. **Reconnection Tracking (`id:`):** Tags each chunk with a sequence number so a client reconnecting with `Last-Event-ID` knows where it left off.

```python
import json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()

async def upstream_llm_chunks(prompt: str):
    """Stand-in for AsyncOpenAI / AsyncAnthropic stream=True (Module 1.2)."""
    for word in f"Grounded reply to {prompt}".split():
        yield word + " "

@app.post("/proxy-stream")
async def proxy_stream(request: Request, prompt: str):
    async def event_generator():
        partial_buffer: list[str] = []            # Buffers partial reply for logging/recovery
        try:
            seq = 0
            async for delta in upstream_llm_chunks(prompt):
                if await request.is_disconnected():   # 1. User left? Stop generating & billing!
                    break
                seq += 1
                partial_buffer.append(delta)          # 2. Track partial response
                yield f"id: {seq}\ndata: {json.dumps({'delta': delta})}\n\n"
            yield "data: [DONE]\n\n"
        except Exception:
            # 3. HTTP 200 headers already sent — CANNOT raise HTTPException(503) here!
            yield 'event: error\ndata: {"error": "Upstream provider interrupted"}\n\n'
        finally:
            full_or_partial = "".join(partial_buffer)
            print(f"[Stream Ended] Buffered {len(partial_buffer)} chunks ({len(full_or_partial)} chars)")

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

```diff
- ❌ BROKEN MID-STREAM ERROR HANDLING (TCP drops silently — client hangs!):
- async def gen():
-     yield "data: Starting...\n\n"         # HTTP 200 OK headers are ALREADY on the wire!
-     raise HTTPException(503, "LLM down")  # 💥 Too late to change status code — connection aborts!

+ ✅ SAFE MID-STREAM ERROR EVENT:
+ async def gen():
+     try:
+         async for tok in llm_stream(): yield f"data: {json.dumps({'delta': tok})}\n\n"
+     except Exception:
+         yield 'event: error\ndata: {"error": "Provider interrupted"}\n\n'
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.4 Implementation Choice: Raw}}$ `StreamingResponse` $\large\color{#BF360C}{\textsf{vs.}}$ `sse-starlette` (`🟡 Occasional`)

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Option A: Raw}}$ `StreamingResponse` *(Built-In)* — `🟢 Core`
* **What & why:** Zero extra packages; you write `data: ...\n\n`, headers, heartbeats, and `is_disconnected()` yourself.
* **Key Features:** Full byte-level control; zero external dependency; works cleanly in `1.1.11 Milestone`.
* **✅ Use when:** Standard LLM token proxies where you want zero extra libraries and full control.
* **🚫 Avoid when → use `sse-starlette`:** You want automatic periodic ping heartbeats and disconnect handling without boilerplate.
* **⚠️ Gotcha:** Easy to forget `\n\n`, `X-Accel-Buffering: no`, or `is_disconnected()`.

#### $\color{#4527A0}\blacklozenge\space\color{#283593}{\textsf{Option B:}}$ `sse-starlette` (`EventSourceResponse`) — `🟡 Occasional`
* **What & why:** A lightweight wrapper where you simply `yield {"event": "token", "data": piece}` and the library handles formatting, heartbeats (`ping=15`), and disconnects automatically.
* **Syntax:**
  ```python
  # pip install sse-starlette
  from sse_starlette.sse import EventSourceResponse

  @app.get("/sse-clean")
  async def sse_clean(prompt: str):
      async def gen():
          async for piece in upstream_llm_chunks(prompt):
              yield {"data": piece}               # Library formats SSE + sends heartbeats!
      return EventSourceResponse(gen(), ping=15)  # Auto `: ping` every 15s during slow thinking!
  ```
* **✅ Use when:** Production streams with long silent reasoning pauses (`o3` / Claude thinking) where auto-heartbeats shine.
* **🚫 Avoid when → use raw `StreamingResponse`:** Minimal dependency footprint is preferred.
* **⚠️ Gotcha:** One additional dependency to track and upgrade.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4.5 Transport Choice: SSE vs. [OPTIONAL] WebSockets vs. Long-Polling}}$

* **Server-Sent Events (SSE)** — `🟢 Core (Default for AI Chat)`
  * **Key Features:** One-way server → client over plain HTTP; auto-reconnects (`Last-Event-ID`); trivial behind standard load balancers.
  * **✅ Use when:** Streaming LLM tokens or agent progress *down* to a user (~90% of AI apps).
  * **🚫 Avoid when → use WebSockets:** The client must also stream live data *up* mid-response (live voice audio, instant interrupt signals).
  * **⚠️ Gotcha:** Strictly one-way and text-only.

* **WebSockets** — `⚪ [OPTIONAL / Awareness]` *(Implementation notes in `10 Optional`)*
  * **Key Features:** Full-duplex (both sides send simultaneously), persistent connection, supports binary audio frames.
  * **✅ Use when:** Bidirectional live voice assistants or collaborative real-time multi-agent sessions.
  * **🚫 Avoid when → use SSE:** You only stream text tokens down—WebSockets add stateful sticky-session scaling overhead and lack built-in auto-reconnect.
  * **⚠️ Gotcha:** Harder to scale behind load balancers and proxies than stateless HTTP SSE.

* **Long-Polling** — `⚪ Reference Only`
  * **Key Features:** Client repeatedly asks *"any more yet?"* with fresh HTTP requests.
  * **✅ Use when:** Ancient corporate proxies that block both SSE and WebSockets.
  * **🚫 Avoid when → use SSE:** Any modern token-streaming UX (laggy and high overhead).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: HTTP Chunked Transfer Encoding}}$
> `StreamingResponse` does not invent a brand-new network protocol—it sends standard HTTP **`Transfer-Encoding: chunked`**, keeping one HTTP connection open and flushing each `yield`ed byte slice straight onto the socket instead of waiting to compute a `Content-Length` header. Browsers' `EventSource` (or `fetch()` stream readers for `POST`) split the incoming byte stream on `\n\n` into individual events.

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Gateway Backbone (`1.1.11 Milestone`):** This exact generator-to-`StreamingResponse` proxy is the heart of your Streaming AI Gateway—receiving real `AsyncOpenAI` / `AsyncAnthropic` / `LiteLLM` deltas (`Module 1.2`) and pushing them live to users.
* $\color{#00897B}\bullet$ **Real Cost Savings:** Stopping an LLM stream on `request.is_disconnected()` prevents ghost-billing when impatient users refresh or close tabs mid-answer.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Why Starlette's `BaseHTTPMiddleware` conflicts with SSE streams (and the raw ASGI fix)** → next lesson (`05 Structure — APIRouter, Middleware, CORS`)
> * $\color{#0288D1}\bullet$ **Testing SSE streams cleanly with `TestClient.stream(...)`** → `08 Testing with Pytest and TestClient`
> * $\color{#0288D1}\bullet$ **WebSocket bidirectional streaming overview** → `10 Optional — Production Extras`
> * $\color{#0288D1}\bullet$ **Real `AsyncOpenAI` / `AsyncAnthropic` streaming APIs** → `Module 1.2` (`01` & `02`)

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Decision}}$ | $\color{#00C853}\textsf{\textbf{Production Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Options}}$ | $\color{#1B5E20}\textsf{\textbf{Which to Pick and Why}}$ |
| :--- | :---: | :--- | :--- |
| **Transport** | `🟢 Core (Daily)` | **SSE** vs. `[OPTIONAL]` WebSocket vs. Polling | **SSE** for one-way token streaming (default) · **WebSocket** only for two-way live voice/interrupts · Polling only for legacy proxies. |
| **FastAPI Tool** | `🟢 Core (Daily)` | Raw **`StreamingResponse`** vs. **`sse-starlette`** | Raw for zero extra dependencies & full control · **`sse-starlette`** for built-in heartbeats and disconnect handling. |
| **Payload Shape** | `🟢 Core (Daily)` | Raw text vs. **JSON `data: {"delta": ...}`** | Always **JSON-encode** deltas so embedded `\n` newlines never break SSE framing! |
| **End Signal** | `🟡 Occasional` | Close connection vs. **`data: [DONE]\n\n`** | Emit **`[DONE]`** when clients expect an explicit completion marker (OpenAI convention). |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Streams locally in `curl`, yet arrives as ONE giant blob in prod!** *(Silent Trap!)* | Nginx / reverse proxy buffered the SSE response until completion. | Send header **`X-Accel-Buffering: no`** + `Cache-Control: no-cache`! |
| **Client hangs forever on mid-stream provider error!** *(Silent Trap!)* | Raised `HTTPException(503)` *after* `200 OK` headers already shipped! | Catch inside generator and yield **`event: error\ndata: {...}\n\n`**. |
| **LLM bill keeps climbing after users close browser tabs!** *(Silent Trap!)* | Never checked `await request.is_disconnected()` inside the `async for` loop. | Check `if await request.is_disconnected(): break` between chunks! |
| **Client never renders events / Markdown newlines break framing** | Forgot trailing blank line `\n\n` or sent raw unescaped `\n` inside `data:`. | Always JSON-encode deltas and terminate every event with **`\n\n`**. |
| **Stream freezes after 60s of model thinking** | Idle proxy killed connection during silent prefill/thinking pause. | Send periodic **`: ping\n\n`** heartbeats (or `EventSourceResponse(ping=15)`). |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
import json
from fastapi import Request
from fastapi.responses import StreamingResponse

@app.post("/stream")
async def stream(request: Request, prompt: str):
    async def gen():
        try:
            async for delta in llm_stream(prompt):
                if await request.is_disconnected(): break
                yield f"data: {json.dumps({'delta': delta})}\n\n"
            yield "data: [DONE]\n\n"
        except Exception:
            yield 'event: error\ndata: {"error": "Stream interrupted"}\n\n'

    return StreamingResponse(
        gen(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
# Test live:  curl -N -X POST "http://127.0.0.1:8000/stream?prompt=hi"
```

* $\color{#2E7D32}\bullet$ **4 Non-Negotiables:** `async def` generator · `media_type="text/event-stream"` · `X-Accel-Buffering: no` · `is_disconnected()` + `event: error`.

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do you stream LLM tokens from FastAPI, why choose SSE over WebSockets, and what happens if the LLM errors mid-stream?"* → Wrap an **async generator** inside `StreamingResponse(media_type="text/event-stream")` with `X-Accel-Buffering: no`, JSON-encoded `data: ...\n\n` events, and `await request.is_disconnected()` to stop billing dropped clients. Pick **SSE** over WebSockets for one-way token delivery because it runs over plain HTTP with easy scaling and auto-reconnect. Because `200 OK` headers ship before token #1, mid-stream errors cannot raise `HTTPException`—they must emit a structured **`event: error`** payload!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

1. **Mid-Stream Error Trap:** Halfway through streaming a 200-token reply, OpenAI drops the connection. Your teammate writes `raise HTTPException(status_code=503)` inside the async generator. **Why does the frontend NEVER receive a `503` status code, and how do you notify the client cleanly?**
2. **Cost & Proxy Check:** Your streaming endpoint works beautifully on `localhost`, yet in production behind Nginx users complain replies freeze for 8 seconds and appear all at once—and your token bill spikes whenever users refresh mid-reply. **Name the two exact fixes!**

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{1. Fixing Mid-Stream Failures After 200 OK}}$
* $\color{#D32F2F}\bullet$ The moment token #1 is yielded, FastAPI has **already sent the HTTP `200 OK` status line and headers** over the wire—it is physically impossible to change the HTTP status code to `503` afterwards! Raising `HTTPException` inside the generator simply aborts the TCP socket mid-sentence.
* $\color{#2E7D32}\bullet$ **Fix:** Catch the error inside `try / except` in the generator and yield a structured SSE error event: **`event: error\ndata: {"error": "Upstream provider interrupted"}\n\n`** so the UI shows a clean retry banner.

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{2. Fixing Proxy Buffering and Ghost-Billing}}$
* $\color{#0288D1}\bullet$ **Stop Nginx buffering:** Add response headers **`X-Accel-Buffering: no`** and `Cache-Control: no-cache` on `StreamingResponse`.
* $\color{#2E7D32}\bullet$ **Stop ghost-billing on refresh:** Check **`if await request.is_disconnected(): break`** inside the `async for` loop so your server stops pulling billed tokens the instant the client disconnects!

---

🎉 **Lesson Complete!** Your endpoints now stream tokens live and fail gracefully mid-stream. Next, as your AI service grows beyond one file, how do you split routes cleanly with **`APIRouter`**, add **CORS** for your web UI, and write **middleware** *without* accidentally breaking your SSE stream? Continue to [05 Structure — APIRouter, Middleware, CORS →](05%20Structure%20-%20APIRouter%20Middleware%20CORS.md)

</details>