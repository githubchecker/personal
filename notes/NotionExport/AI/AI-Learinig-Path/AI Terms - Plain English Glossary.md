# $\Huge\color{#0D47A1}{\textsf{AI Terms — Plain-English Glossary}}$

[![Curriculum](https://img.shields.io/badge/Scope-Phase%202%20%26%20Phase%203%20Glossary-0288D1?style=for-the-badge&logo=book&logoColor=white)](AI%20Engineer%20Architect%20Road%20Map.md)
[![Style](https://img.shields.io/badge/Mode-Plain%20English%20Quick%20Lookup-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ [AI Engineer Architect Road Map](AI%20Engineer%20Architect%20Road%20Map.md) · [Phase 2 Index](Phase%202%20-%20RAG%20and%20Context%20Engineering/README.md) · [Phase 3 Index](Phase%203%20-%20Agentic%20AI/README.md) · [Start Phase 3 →](Phase%203%20-%20Agentic%20AI/Module%203.1%20-%20LangGraph%20and%20Stateful%20Orchestration/00%20LangChain%20Core%20Foundations%20for%20LangGraph.md)

Every term below is linked from the Phase 2 and Phase 3 **New Terms** tables so you can look up any word in 5 seconds while studying on GitHub.

---

## 0. Phase 2 — RAG and Context Engineering (`Modules 2.1–2.4`)

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| **Chunk / Chunking** | Splitting a long document into small, self-contained passages (e.g., ~400–500 tokens) for accurate retrieval. |
| **Cosine Similarity** | Metric measuring how closely two embedding vectors point in the same *meaning* direction (`-1` to `1`). |
| **Matryoshka Embeddings** | Vectors trained so early dimensions carry the core meaning — allowing safe shrinking (`3072D → 512D`) after L2 re-normalization. |
| **HNSW / IVFFlat** | Approximate nearest-neighbor vector indexes: HNSW builds fast layered graphs (high recall); IVFFlat clusters vectors into buckets. |
| **BM25 (Sparse Retrieval)** | Exact-keyword ranking algorithm catching product codes, IDs, and error strings (`ORA-00942`) that dense vectors miss. |
| **RRF (`k = 60`)** | *Reciprocal Rank Fusion* — combining Dense + BM25 results by **rank** (`1 / (60 + rank)`) instead of incompatible raw scores. |
| **Cross-Encoder Reranker** | Second-stage model reading `(query, chunk)` *together* to re-score `top-50` candidates down to a razor-sharp `top-5`. |
| **LLMLingua-2** | Contextual compression model stripping filler words from retrieved chunks (`3–5×` smaller prompts) before calling the LLM. |
| **GraphRAG / Leiden** | Building an entity-relationship graph and hierarchical community summaries to answer multi-hop and whole-corpus questions. |
| **ColPali / MaxSim** | Vision-first retrieval embedding PDF **pages as images** (skipping OCR) and scoring query-to-patch matches via late interaction (`MaxSim`). |
| **`Recall@K` / `MRR` / `NDCG`** | Retrieval metrics: *did we find it in top K?*, *how high was the first right hit?*, and *is the full ranking order good?* |

---

## 1. Core LLM and LangChain Foundations (`Module 3.1.00`)

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| **Token** | A word chunk (roughly 3/4 of an English word) that LLMs read, count, and bill by. |
| **Embedding** | A list of numbers capturing the *meaning* of text so similar ideas sit close together. |
| **RAG** | *Retrieval-Augmented Generation* — searching your own documents first, then feeding matches to the LLM. |
| `langchain-core` | Shared base package holding typed messages, `Document`, prompts, `@tool`, and `Runnable`. |
| `langchain-classic` | Archived compatibility package holding retired pre-1.0 helpers (`LLMChain`, `ConversationBufferMemory`, `initialize_agent`). |
| **Message Schema** | Typed objects for each chat turn (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`). |
| `Document` | Box holding one text passage (`page_content`) plus source tags (`metadata`). |
| `Runnable` | Universal interface shared by models, prompts, parsers, and graphs (`.invoke()`, `.stream()`, `.batch()` + async). |
| `init_chat_model` | One factory creating OpenAI, Anthropic, Google, or Ollama models from a `"provider:model"` string. |
| **LCEL (`\|`)** | Snapping simple 1-step `Runnable` components in a straight line (`prompt \| llm \| StrOutputParser()`). |
| `trim_messages` | Helper cutting old chat turns safely **without** separating tool requests from their tool replies. |
| `SummarizationMiddleware` | `create_agent` hook that condenses older messages automatically when history crosses a token limit. |

---

## 2. LangGraph Graphs, Loops, Memory and Multi-Agent (`Module 3.1.01–06`)

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| **Agent** | An AI workflow running in a loop, deciding what steps or tools to run next instead of replying once. |
| **Graph / `StateGraph`** | Flowchart of boxes (**nodes**) and arrows (**edges**) defining every legal workflow path. |
| **Node** | One Python worker step that reads shared state and returns *only* the keys it changed. |
| **Edge / Conditional Edge** | Fixed arrow (`add_edge`) or smart branching arrow (`add_conditional_edges`) picking the next node. |
| **State (`TypedDict`)** | Shared working-memory dictionary carried from node to node during one run. |
| **Reducer (`Annotated`)** | Merge rule telling LangGraph how to combine node updates (`overwrite`, `add_messages`, `operator.add`, custom). |
| **Super-step** | One synchronized tick of LangGraph's Pregel engine where active nodes run and merge atomically. |
| **ReAct** | Agent loop: **Reason** → **Act** (request tool) → **Observe** (`ToolMessage`) → **Reason** again. |
| `ToolNode` / `tools_condition` | Prebuilt LangGraph node that runs requested tools and router checking whether tools were requested. |
| `create_agent` | Modern LangChain 1.x helper building a ReAct loop plus safety **middleware** in one call. |
| **Reflection** | Quality loop where a writer drafts, a critic checks against a rubric, and the writer revises (with a hard cap). |
| **Plan-and-Execute** | Two-stage loop: a Planner writes numbered steps, an Executor runs them, and a Re-planner adapts. |
| **Checkpointer** | Adapter saving a `State` snapshot at every super-step (`InMemorySaver`, `AsyncPostgresSaver`, `AsyncRedisSaver`). |
| **`thread_id`** | Key identifying one ongoing conversation or workflow run inside a checkpointer. |
| **Store (`BaseStore`)** | Cross-thread long-term memory database storing user/entity facts across brand-new conversations. |
| **Durability Mode** | `"sync"` (wait per step), `"async"` (background write), or `"exit"` (write once at end). |
| **Time Travel** | Inspecting, editing, and replaying/forking a thread from an earlier saved checkpoint. |
| **Supervisor / Worker** | Coordinator agent delegating focused tasks to specialist domain agents (SQL, Docs, API). |
| **`Command` / `Command.PARENT`** | Return object that updates state **and** jumps to a chosen destination node atomically. |
| **`Send()` (Map-Reduce)** | Spawns *N* parallel worker runs over a dynamic list, merging into an `aggregate` node. |
| **Subgraph** | Compiled LangGraph embedded as a single node inside a larger parent graph. |
| **LangSmith Deployment** | Managed runtime (formerly LangGraph Platform) providing APIs, crons, webhooks, and double-texting locks. |

---

## 3. Frameworks, Tools and Contracts (`Modules 3.2–3.3`)

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| **CrewAI (`Crew` / `Flow`)** | Role-based team framework (`Agent`, `Task`, `Crew`, `guardrail=`) paired with deterministic event `Flow`s. |
| **Microsoft Agent Framework** | Unified SDK merging AutoGen + Semantic Kernel (`Kernel`, `KernelPlugin`) across Python and C#. |
| **OpenAI Agents SDK** | Lightweight GPT-centric toolkit (`Agent`, `Runner`, `handoffs`, Hosted Tools, Guardrails). |
| **JSON Schema Tool Contract** | `name`, `description`, and `parameters` (`strict: True`, `enum`, `anyOf`) telling an LLM how to invoke a function. |
| `tool_call_id` | Correlation token on every tool request that your returned `ToolMessage` must copy back identically. |
| `@tool` / `StructuredTool` / `BaseTool` | Three progressive LangChain tool patterns (simple function → wrapped sync/async → stateful class). |
| `ToolException` | Recoverable error message sent back to the LLM so it can self-correct instead of crashing. |
| `ToolRuntime` / `InjectedToolArg` | Server-injected trusted parameters (`user_id`, `tenant_id`, DB pool) kept **invisible** to the LLM. |
| **SSRF** | *Server-Side Request Forgery* — tricking your backend REST tool into fetching private or cloud-metadata IPs. |
| **Path Canonicalization** | Calling `Path.resolve().is_relative_to(ROOT)` to block `../` traversal and symlink escapes. |

---

## 4. MCP, A2A, Sandboxes, HITL and n8n (`Modules 3.4–3.6`)

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| **MCP** | *Model Context Protocol* — universal USB-C standard connecting AI hosts to external tools, data, and prompts. |
| **Host / Client / Server** | Host runs the LLM/app; each Client holds a 1-to-1 link; each Server exposes Tools, Resources, and Prompts. |
| **Streamable HTTP** | Modern stateless remote MCP transport (`POST /mcp`, `2026-07-28` spec) replacing legacy dual-endpoint SSE. |
| **`stdio` Transport** | Local subprocess MCP transport over `stdin`/`stdout` (always log to `stderr`!). |
| `MCPServer` / `FastMCP 4` | Official `mcp>=2` server class and standalone batteries-included framework (`fastmcp>=4`). |
| `MCPAdapter` | LangChain adapter (`from langchain.mcp import MCPAdapter`) wiring MCP tools into `create_agent`. |
| **Tool Poisoning / Rug-Pull** | Malicious prompt instructions hidden in tool descriptions, or a remote server silently mutating schemas later. |
| **MCP Gateway** | Single reverse proxy routing multiple backend MCP servers with unified OAuth 2.1, filtering, and audit logs. |
| **A2A (`v1.0`)** | *Agent-to-Agent* protocol allowing autonomous agents across vendors/frameworks to collaborate via `AgentCard` and `Task`s. |
| **Sandbox (E2B / Docker)** | Isolated throwaway microVM or locked-down container executing untrusted AI-generated Python safely. |
| **HITL (`interrupt()`)** | *Human-in-the-Loop* — saving a checkpoint, pausing for human review via Slack/UI webhook, and resuming via `Command(resume=...)`. |
| **n8n** | Self-hostable low-code workflow automation tool for SaaS triggers, webhooks, and event-driven business glue. |
