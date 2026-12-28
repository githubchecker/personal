# $\Huge\color{#0D47A1}{\textsf{05 — Milestone: Decoupled MCP Server and LangGraph Agent}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.4%20Capstone-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20BUILD%20(58%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20MCPAdapter-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.4** · **Lesson 5 of 5 (Capstone)** · [← Prev: 04 MCP Multi-Agent, Gateways and A2A](04%20MCP%20Multi-Agent%2C%20Gateways%20and%20A2A.md) · [Phase 3 Index](../README.md) · [Next: Module 3.5 — 01 Sandboxed Code Execution →](../Module%203.5%20-%20Sandboxed%20Execution%20and%20Governance/01%20Sandboxed%20Code%20Execution.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** Back in **Module 3.1 Lesson 06**, your multi-agent assistant worked nicely — yet its SQL and document tools were glued straight inside the LangGraph repository. If your company later migrates from PostgreSQL to another database, moves PDFs from local files to Azure Blob Storage, or adds a CrewAI assistant next to LangGraph, you end up opening agent code and rewriting tools across every repository. Across **Module 3.4**, you learned how MCP breaks that coupling completely. In this **Capstone Milestone**, you refactor the data layer into a **secured, standalone Streamable HTTP MCP Server** exposing **PostgreSQL** and **Azure Blob Storage** (with local dev fallback so you can test immediately), connect a **LangGraph `create_agent` host** using **`MCPAdapter`**, and prove live that you can **swap out the entire database and file backend without editing a single line of agent code**!

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** MCP `2026-07-28` Streamable HTTP (`Lesson 01`), SDK v2 `MCPServer` + `MCPAdapter` (`Lesson 02`), OAuth 2.1 + Postgres/Blob isolation (`Lesson 03`), and `create_agent` (`Module 3.1.02`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** The decoupled data layer of **Portfolio Project 2**, ready for execution sandboxes and Human-in-the-Loop approvals in `Module 3.5`.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Demonstrating true agent-to-data decoupling — plus passing an OAuth 2.1 & tenant-isolation check — proves you build modular enterprise AI platforms, not brittle demo scripts.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-PROJECT%20SPECS-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{Milestone Architecture Specs and Project Layout}}$

| $\color{#4A148C}\textsf{\textbf{Deliverable}}$ | $\color{#00695C}\textsf{\textbf{Component and Contract}}$ | $\color{#0D47A1}\textsf{\textbf{Origin Lesson}}$ |
| :--- | :--- | :---: |
| **PostgreSQL MCP Capability** | Tool `find_tenant_orders` (parameterized read-only SQL) + Resource `postgres://orders/schema` | `3.4.02` + `3.4.03` |
| **Azure Blob MCP Capability** | Tool `list_policy_docs` + Resource `blob://policies/{doc_name}` (locked container + `posixpath` guard) | `3.4.03` |
| **Security Perimeter** | OAuth 2.1 `TokenVerifier` (checks signature, `exp`, `aud`, `scopes`) + `get_access_token()` tenant ID | `3.4.03` |
| **Cloud Container Host** | FastAPI + `mcp.streamable_http_app()` + `lifespan` hook ready for containerized hosting | `3.4.02` |
| **Decoupled LangGraph Agent** | `fastmcp.Client` (reads resources) + `langchain.mcp.MCPAdapter` (`list_tools()`) + `create_agent` | `3.1.02` + `3.4.02` |
| **Backend Swap Test** | Alternative `swap_server.py` (SQLite + Local Disk) obeying identical MCP contract; **0 lines changed in agent!** | `3.4.01` + `3.4.04` |

### 📁 Clean Two-Service Repository Layout (Notice Zero Shared Data Imports!)
```text
📁 mcp-decoupled-assistant/
├── 📁 mcp_data_server/              # Service 1: Owns PostgreSQL & Azure Blob drivers
│   ├── 📄 pyproject.toml            # mcp[cli]>=2.2, fastapi, uvicorn, psycopg_pool, azure-storage-blob, pyjwt
│   ├── 📄 Dockerfile                # Stateless Streamable HTTP container (port 8000)
│   └── 📄 app.py                    # OAuth 2.1 + Postgres + Blob MCPServer mounted on FastAPI
├── 📁 swapped_mock_server/          # Test Backend: SQLite + local folder exposing identical MCP contract
│   └── 📄 mock_app.py
└── 📁 langgraph_agent_host/         # Service 2: Knows ONLY HTTP URL + Bearer JWT!
    ├── 📄 pyproject.toml            # langchain[mcp]>=1.4, langchain-openai, fastmcp>=4.0
    └── 📄 agent_client.py           # Zero psycopg / azure-storage-blob imports anywhere!
```

---

![Stage 1](https://img.shields.io/badge/STAGE%201-ARCHITECTURE%20%26%20DECOUPLING-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — System Architecture and the Backend-Swap Proof}}$

```mermaid
flowchart LR
    subgraph AGENT["🤖 Service 2: LangGraph Host (Zero DB Imports!)"]
        direction TB
        LG["🧠 <b>LangGraph create_agent</b><br/><code>ModelCallLimitMiddleware</code>"]:::lgPurp
        CL["🔌 <b>fastmcp.Client + MCPAdapter</b><br/><code>list_tools() + read_resource()</code><br/><i>Per-user Bearer JWT passed per run</i>"]:::clBlue
        LG <--> CL
    end

    CL <-- "Streamable HTTP + Authorization: Bearer JWT\n(POST /mcp)" --> GW

    subgraph DATA_A["🟢 Server A: Production MCP Server (FastAPI)"]
        direction TB
        GW["🛡️ <b>TokenVerifier + AuthSettings</b><br/><code>Validates sig, exp, aud & scopes</code>"]:::secTeal
        GW --> PG[("🐘 <b>Postgres Pool</b><br/><code>Read-only + tenant_id filter</code>")]:::pgGreen
        GW --> BL[("📦 <b>Azure Blob Storage</b><br/><code>Single locked container</code>")]:::blAmber
    end

    subgraph DATA_B["🔄 Swap Test: Server B (Zero Agent Edits!)"]
        direction TB
        SW["🧪 <b>SQLite + Local Folder MCP</b><br/><code>Identical tools & resource URIs</code>"]:::swapGrey
    end

    CL -. "Point same URL to Server B -> 0 agent changes!" .-> SW

    classDef lgPurp fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef clBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef secTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef pgGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef blAmber fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef swapGrey fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
```

```diff
- ❌ COUPLED AGENT (Phase 3.1 Starter Style):
- agent.py imports `psycopg_pool` AND `azure.storage.blob` directly.
- Migrating storage to S3 or changing DB schemas forces editing + redeploying the agent!

+ ✅ DECOUPLED MCP ARCHITECTURE (This Milestone):
+ agent_client.py imports ONLY `langchain.agents`, `langchain.mcp.MCPAdapter`, and `fastmcp.Client`.
+ Swap Postgres + Azure Blob behind `/mcp` for SQLite + S3 -> ZERO edits to agent_client.py!
```

---

![Stage 2](https://img.shields.io/badge/STAGE%202-COMPLETE%20IMPLEMENTATION-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — Complete Decoupled Implementation}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{1. Service 1: Secured Postgres + Azure Blob MCP Server (}$`mcp_data_server/app.py`$\large\color{#BF360C}\textsf{)}$

This standalone FastAPI service handles OAuth 2.1 verification *(with a `DEV_MODE=true` local test switch so you can run locally before wiring an external IdP, plus automatic sample-mode fallback if `DATABASE_URL` / `AZURE_STORAGE_URL` env vars are omitted)*:

```python
# mcp_data_server/app.py
# Run with: DEV_MODE=true uvicorn app:app --host 0.0.0.0 --port 8000
from contextlib import asynccontextmanager
import os
import posixpath
from typing import Literal

from fastapi import FastAPI
from pydantic import AnyHttpUrl

from mcp.server import Context, MCPServer
from mcp.server.auth.middleware.auth_context import get_access_token
from mcp.server.auth.provider import AccessToken, TokenVerifier
from mcp.server.auth.settings import AuthSettings

RESOURCE_URL = os.getenv("MCP_RESOURCE_URL", "http://localhost:8000/mcp")
APPROVED_CONTAINER = "approved-policies"    # Hard-locked storage boundary!

# Sample local data used ONLY if live DATABASE_URL / AZURE_STORAGE_URL env vars are omitted
SAMPLE_ORDERS = [
    ("ORD-4419", "tenant_acme", 240.0, "DELAYED"),
    ("ORD-5002", "tenant_acme", 980.0, "PAID"),
    ("ORD-9911", "tenant_rival", 5000.0, "PAID"),   # Must NEVER leak to tenant_acme!
]
SAMPLE_BLOBS = {
    "sla.md": "# SLA Policy §4.2\nOrders delayed over 3 days receive an automatic $40 credit.",
    "refunds.md": "# Refund Policy §7.1\nFull refunds are eligible within 30 days.",
}


# --- 1) TokenVerifier (Enforces Signature, Expiration, Audience & Scopes) ---
class EnterpriseTokenVerifier(TokenVerifier):
    async def verify_token(self, token: str) -> AccessToken | None:
        # In prod (DEV_MODE != "true"), verify RS256 JWKS + issuer + audience=RESOURCE_URL (Lesson 03)!
        if os.getenv("DEV_MODE") == "true" and token == "dev-acme-jwt":
            return AccessToken(
                token=token,
                client_id="tenant_acme",                 # Verified caller identity!
                scopes=["mcp:access", "orders:read", "docs:read"],
                resource=AnyHttpUrl(RESOURCE_URL),
            )
        return None


mcp = MCPServer(
    "EnterpriseDataMCP",
    token_verifier=EnterpriseTokenVerifier(),
    auth=AuthSettings(
        issuer_url=AnyHttpUrl(os.getenv("OIDC_ISSUER", "https://auth.company.com")),
        resource_server_url=AnyHttpUrl(RESOURCE_URL),
        required_scopes=["mcp:access"],
    ),
)


def _sanitize_blob_name(raw_name: str) -> str:
    cleaned = posixpath.normpath(raw_name.strip()).lstrip("/")
    if not cleaned or cleaned.startswith("..") or "/.." in cleaned:
        raise ValueError("Invalid document key: path traversal blocked.")
    return cleaned


# --- 2) PostgreSQL MCP Capabilities (Resource + Tool) ---
@mcp.resource("postgres://orders/schema")
def orders_schema_resource() -> str:
    """Allowlisted read-only table schema for orders."""
    return "TABLE orders(order_id TEXT, tenant_id TEXT, amount_usd NUMERIC, status TEXT)"


@mcp.tool()
async def find_tenant_orders(
    status: Literal["PAID", "DELAYED", "REFUNDED"],
    limit: int = 20,
    ctx: Context | None = None,
) -> str:
    """Query read-only customer orders strictly scoped to the signed-in caller's tenant."""
    tok = get_access_token()
    if not tok or "orders:read" not in tok.scopes:
        return "Authorization Error: missing 'orders:read' scope."

    tenant_id = tok.client_id         # Verified from JWT — NEVER an LLM parameter!
    safe_limit = max(1, min(limit, 50))
    if ctx:
        await ctx.info(f"Querying {status} orders for verified tenant '{tenant_id}'")

    db_url = os.getenv("DATABASE_URL")
    if db_url:
        import psycopg
        async with await psycopg.AsyncConnection.connect(db_url) as conn:
            async with conn.cursor() as cur:
                await cur.execute(
                    "SELECT order_id, amount_usd, status FROM orders "
                    "WHERE tenant_id = %s AND status = %s LIMIT %s",
                    (tenant_id, status, safe_limit),
                )
                rows = await cur.fetchall()
    else:
        rows = [
            (oid, amt, st)
            for oid, tid, amt, st in SAMPLE_ORDERS
            if tid == tenant_id and st == status
        ][:safe_limit]

    return f"Tenant '{tenant_id}' matching orders ({len(rows)}): {rows}"


# --- 3) Azure Blob Storage MCP Capabilities (Tool + Resource) ---
@mcp.tool()
async def list_policy_docs() -> str:
    """List available company policy document names inside the approved policy store."""
    tok = get_access_token()
    if not tok or "docs:read" not in tok.scopes:
        return "Authorization Error: missing 'docs:read' scope."

    storage_url = os.getenv("AZURE_STORAGE_URL")
    if storage_url:
        from azure.identity.aio import DefaultAzureCredential
        from azure.storage.blob.aio import BlobServiceClient

        cred = DefaultAzureCredential()
        try:
            async with BlobServiceClient(account_url=storage_url, credential=cred) as svc:
                container = svc.get_container_client(APPROVED_CONTAINER)
                names = [b.name async for b in container.list_blobs()]
                return f"Available policy docs: {names[:50]}"
        finally:
            await cred.close()

    return f"Available policy docs: {list(SAMPLE_BLOBS.keys())}"


@mcp.resource("blob://policies/{doc_name}")
async def read_policy_blob(doc_name: str) -> str:
    """Read an approved company policy markdown/text document by exact name."""
    tok = get_access_token()
    if not tok or "docs:read" not in tok.scopes:
        return "Authorization Error: missing 'docs:read' scope."

    safe_name = _sanitize_blob_name(doc_name)
    storage_url = os.getenv("AZURE_STORAGE_URL")
    if storage_url:
        from azure.identity.aio import DefaultAzureCredential
        from azure.storage.blob.aio import BlobServiceClient

        cred = DefaultAzureCredential()
        try:
            async with BlobServiceClient(account_url=storage_url, credential=cred) as svc:
                blob = svc.get_blob_client(container=APPROVED_CONTAINER, blob=safe_name)
                props = await blob.get_blob_properties()
                if props.size > 2_000_000:
                    return f"Error: file exceeds 2 MB cap ({props.size} bytes)."
                data = await (await blob.download_blob()).readall()
                return data.decode("utf-8", errors="replace")[:16_000]
        finally:
            await cred.close()

    return SAMPLE_BLOBS.get(safe_name, f"Policy document '{safe_name}' not found.")


# --- 4) Mount Streamable HTTP App onto FastAPI With Lifespan ---
mcp_asgi = mcp.streamable_http_app()

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with mcp.session_manager.run():
        yield

app = FastAPI(title="Enterprise Postgres + Blob MCP Server", lifespan=lifespan)

@app.get("/health")
async def health():
    return {"status": "healthy"}

app.mount("/mcp", mcp_asgi)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{2. Service 2: Decoupled LangGraph Agent Host (}$`langgraph_agent_host/agent_client.py`$\large\color{#BF360C}\textsf{)}$

Look carefully at the imports below — there is **not a single PostgreSQL or Azure Blob import anywhere in the agent**. Notice also how **`fastmcp.Client`** cleanly reads **MCP Resources** (`await client.read_resource(...)`) while **`langchain.mcp.MCPAdapter`** converts **MCP Tools** (`await adapter.list_tools()`) straight into LangGraph `create_agent` tools!

```python
# langgraph_agent_host/agent_client.py
# pip install "langchain[mcp]>=1.4" langchain-openai fastmcp>=4.0
import asyncio
import os

from fastmcp import Client
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware
from langchain.mcp import MCPAdapter

MCP_SERVER_URL = os.getenv("MCP_SERVER_URL", "http://localhost:8000/mcp")


async def run_decoupled_agent(user_jwt: str, user_question: str) -> str:
    # Per-user Client minted fresh for THIS user's Bearer JWT (never shared globally!)
    client = Client(MCP_SERVER_URL, auth=user_jwt)

    async with client:
        # 1) Application-Controlled MCP RESOURCES: preload schema & policy directly!
        schema_res = await client.read_resource("postgres://orders/schema")
        sla_res = await client.read_resource("blob://policies/sla.md")
        schema_text = schema_res[0].text
        sla_text = sla_res[0].text

        # 2) Model-Controlled MCP TOOLS: adapt into LangGraph create_agent via MCPAdapter!
        async with MCPAdapter(client) as adapter:
            mcp_tools = await adapter.list_tools()   # Replaces legacy get_tools()!

            agent = create_agent(
                model=os.getenv("CHAT_MODEL", "openai:gpt-6-luna"),
                tools=mcp_tools,
                system_prompt=(
                    "You are an Enterprise Business Analyst.\n"
                    f"Order DB Schema:\n{schema_text}\n\n"
                    f"SLA Reference Policy:\n{sla_text}\n"
                    "Use live MCP tools to verify order numbers before answering."
                ),
                middleware=[ModelCallLimitMiddleware(run_limit=6, exit_behavior="end")],
            )

            result = await agent.ainvoke(
                {"messages": [{"role": "user", "content": user_question}]}
            )
            return result["messages"][-1].content


if __name__ == "__main__":
    answer = asyncio.run(
        run_decoupled_agent(
            user_jwt="dev-acme-jwt",
            user_question="Which of my orders are DELAYED, and what credit applies under SLA policy?",
        )
    )
    print("\n🤖 Decoupled Agent Answer:\n", answer)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{3. Demonstrating True Decoupling: The Backend-Swap Proof (}$`swapped_mock_server/mock_app.py`$\large\color{#BF360C}\textsf{)}$

Now test the architectural claim directly! Stop `mcp_data_server/app.py`, launch a completely different storage backend (local JSON/DuckDB/S3 mock) exposing the exact same tool/resource names on port `8000`, and re-run `python agent_client.py` **without touching one character inside `agent_client.py`**:

```python
# swapped_mock_server/mock_app.py — Swap Postgres+Blob for local in-memory mock; Agent stays untouched!
from contextlib import asynccontextmanager
from fastapi import FastAPI
from mcp.server import MCPServer

# Reuse the exact same `token_verifier` + `auth` from `mcp_data_server/app.py` in prod!
# (In local unauthenticated swap smoke-tests, run `agent_client.py` with `user_jwt=None`.)
mcp_swap = MCPServer("SwappedLocalBackend")

@mcp_swap.resource("postgres://orders/schema")
def schema_res() -> str:
    return "TABLE orders(order_id TEXT, amount_usd NUMERIC, status TEXT)"

@mcp_swap.resource("blob://policies/{doc_name}")
def policy_res(doc_name: str) -> str:
    return "# Swapped Local SLA §9.1: Delayed orders receive an upgraded $75 voucher!"

@mcp_swap.tool()
async def find_tenant_orders(status: str, limit: int = 20) -> str:
    """Query local backup records by status."""
    return f"Swapped Backend Orders ({status}): [('ORD-7777', 650.0, '{status}')]"

@mcp_swap.tool()
async def list_policy_docs() -> str:
    """List local backup policy docs."""
    return "['sla.md']"

mcp_asgi = mcp_swap.streamable_http_app()

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with mcp_swap.session_manager.run():
        yield

app = FastAPI(title="Swapped Mock MCP Backend", lifespan=lifespan)
app.mount("/mcp", mcp_asgi)
```

Run `agent_client.py` again (passing no `auth=` in local unauthenticated swap test or preserving verifier) — the LangGraph agent seamlessly quotes **`ORD-7777`** and the **`$75 voucher`** with **zero code changes** in `langgraph_agent_host/`!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-DEPLOYMENT%20%26%20VERIFICATION-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — Verification Checklist and Container Deployment}}$

### ✅ Definition of Done Checklist
- [ ] **Multi-Hop Tool + Resource Execution:** Agent reads `postgres://orders/schema` + `blob://policies/sla.md` resources AND calls `find_tenant_orders(status="DELAYED")`, returning `ORD-4419` + `$40 credit`.
- [ ] **Tenant Isolation Verified:** Confirm `ORD-9911` belonging to `tenant_rival` **never** appears when `user_jwt="dev-acme-jwt"` runs!
- [ ] **Unauthenticated Request Blocked:** `curl -X POST http://localhost:8000/mcp` with no `Authorization: Bearer` header returns **`HTTP 401`** immediately!
- [ ] **Path Traversal Blocked:** Calling `read_policy_blob("../../.env")` triggers `"path traversal blocked"` instead of reading disk/storage outside `approved-policies`.
- [ ] **Zero-Code Backend Swap Proven:** Running `swapped_mock_server` yields updated output (`ORD-7777` / `$75`) with zero edits to `agent_client.py`.

### 📦 Minimal Production `Dockerfile` (For Managed Container Hosting)
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml .
RUN pip install --no-cache-dir "mcp[cli]>=2.2" fastapi uvicorn "psycopg[binary]" psycopg_pool azure-storage-blob azure-identity pyjwt[crypto]
COPY app.py .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Locking Down AI-Generated Code Execution (`E2B` & `Docker`):** Covered next in **Module 3.5 Lesson 01**.
> * $\color{#0288D1}\blacktriangleright$ **Adding Human Approval Gates (`interrupt()`) Before Mutating MCP Calls or Writes:** Taught in **Module 3.5 Lesson 02**.
> * $\color{#0288D1}\blacktriangleright$ **Tracing Multi-Hop MCP + LangGraph Runs End-to-End (`LangSmith` & CI Ragas/DeepEval Gates):** Built in **Phase 4**.

---

![Errors](https://img.shields.io/badge/DEBUGGING-CAPSTONE%20TRAPS-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Milestone Troubleshooting and Silent Traps}}$

| $\color{#880E4F}\textsf{\textbf{Trap / Symptom}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `AttributeError: 'MCPAdapter' object has no attribute 'get_tools'` | Used old alpha/legacy method name in `langchain[mcp]>=1.4`. | Call **`await adapter.list_tools()`** instead of `get_tools()`. |
| Agent cannot see MCP `Resources` inside `MCPAdapter` | `langchain.mcp.MCPAdapter` wraps MCP **Tools** (`list_tools()`), not Resources/Prompts yet! | Pair **`fastmcp.Client`** (`await client.read_resource(...)`) cleanly alongside `MCPAdapter(client)`. |
| `LangChainBetaWarning` printed on `from langchain.mcp import MCPAdapter` | `langchain.mcp` is marked beta while maturing with the 2026 MCP spec. | Expected harmless notice — keep `langchain[mcp]` pinned cleanly in `pyproject.toml`. |
| Reusing one global `Client` across multiple signed-in HTTP requests | Leaks User A's JWT inside User B's MCP tool calls (**Silent Cross-Tenant Breach**)! | Instantiate `Client(MCP_SERVER_URL, auth=user_jwt)` fresh inside each per-user request! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# 1. Server exposes Postgres + Blob safely behind OAuth 2.1 TokenVerifier + Streamable HTTP:
#    `tok = get_access_token()` enforces per-tenant WHERE filter and approved container scope!
# 2. Agent connects using ONLY HTTP URL + user JWT (zero DB/SDK imports!):
#    async with Client(URL, auth=user_jwt) as client:
#        res = await client.read_resource("blob://policies/sla.md")
#        async with MCPAdapter(client) as adapter:
#            agent = create_agent(model=os.getenv("CHAT_MODEL", "openai:gpt-6-luna"), tools=await adapter.list_tools())
```

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

Look closely at `agent_client.py` in our Capstone:
1. Why did we create `Client(MCP_SERVER_URL, auth=user_jwt)` **inside `run_decoupled_agent`** instead of once at module import time at the top of the file?
2. Why did we pair **`fastmcp.Client`** (`read_resource`) with **`MCPAdapter`** (`list_tools()`)?

<details>
<summary><b>🔍 Click to Reveal the Answers</b></summary>

<br/>

1. **Preventing Cross-Tenant Credential Leakage:** Creating one global `Client` at startup attaches one static JWT header to every request. Creating `Client(MCP_SERVER_URL, auth=user_jwt)` **per user session/request** guarantees every downstream Postgres and Azure Blob MCP call carries *that specific signed-in user's* verified token and `tenant_id`!
2. **Bridging Tools AND Resources Cleanly in `langchain>=1.4`:** `langchain.mcp.MCPAdapter` adapts MCP **Tools** (`await adapter.list_tools()`) for `create_agent`, yet does not wrap MCP **Resources** or **Prompts** directly. Passing an initialized `fastmcp.Client` into `MCPAdapter(client)` lets your host app preload `postgres://` and `blob://` **Resources** (`await client.read_resource(...)`) over the exact same authenticated connection before the agent runs!

</details>

---

🎉 **Module 3.4 Complete!** Your agents can now safely talk to decoupled enterprise data layers over MCP and collaborate across orgs via A2A. Now let's lock down the two highest-risk operational controls before production: **Sandboxed Code Execution (`E2B` & Hardened `Docker`)** and **Human-in-the-Loop (`interrupt()`) Write Approvals**! Continue to [Module 3.5 — 01 Sandboxed Code Execution →](../Module%203.5%20-%20Sandboxed%20Execution%20and%20Governance/01%20Sandboxed%20Code%20Execution.md) when you type **`Next`**!
