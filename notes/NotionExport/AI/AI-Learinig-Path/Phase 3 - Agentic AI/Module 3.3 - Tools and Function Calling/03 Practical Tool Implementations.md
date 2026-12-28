# $\Huge\color{#0D47A1}{\textsf{03 — Practical Enterprise Tools: SQL, REST, Files, Graph and Code}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW%20(Security--First)-F57C00?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Enterprise-5%20Core%20Tools-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.3** · **Lesson 3 of 3** · [← Prev: 02 LangChain Tool Patterns](02%20LangChain%20Tool%20Patterns.md) · [Phase 3 Index](../README.md) · [Next: Module 3.4 — 01 MCP Architecture →](../Module%203.4%20-%20Model%20Context%20Protocol/01%20MCP%20Architecture.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Lesson 02**, you mastered `@tool`, `StructuredTool`, `BaseTool`, and `ToolRuntime`. Real enterprise agents do not call toy `add(a, b)` helpers — they query live **SQL databases**, invoke authenticated **REST APIs**, read and write **Files**, check calendars and emails via **Microsoft Graph**, and execute **Python code** for data analysis. Because an LLM takes untrusted natural language from users (or poisoned RAG documents) and turns it into executable tool arguments, **every single enterprise tool is a live security perimeter**. Wiring a SQL query with an f-string, trusting an unvalidated file path, or running `exec()` directly inside your FastAPI container hands attackers your database and API keys.

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Strict tool contracts (`Lesson 01`), `@tool` / `ToolException` / `ToolRuntime` (`Lesson 02`), and async retries (`Phase 1`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Upgrading Portfolio Project 2's starter tools, exposing these exact tools across *any* framework via **MCP (`Module 3.4`)**, and hardening code execution + write approvals (`Module 3.5`).
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Anyone can get an agent to print a SQL result once. Enterprise interviews test **capability + constraint**: least-privilege credentials, path canonicalization, SSRF blocks, and isolated sandboxes.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Parameterized\space Query}$ | Sending SQL structure and parameter values separately so user text can never execute as SQL commands. |
| $\color{#0D47A1}\mathbf{Schema\space Awareness}$ | Injecting allowlisted table/column DDL (`CREATE TABLE ...`) into the agent so it writes valid SQL without guessing names. |
| $\color{#BF360C}\mathbf{SSRF\space (Server\text{-}Side\space Request\space Forgery)}$ | Tricking your backend REST tool into fetching internal cloud metadata (`169.254.169.254`) or private network IPs. |
| $\color{#BF360C}\mathbf{Path\space Traversal}$ | Using sequences like `../../.env` inside a file tool to escape its intended workspace directory. |
| $\color{#00695C}\mathbf{Path\space Canonicalization}$ | Resolving relative jumps and symlinks (`Path.resolve()`) and verifying `.is_relative_to(ROOT)` before opening any file. |
| $\color{#4A148C}\mathbf{Microsoft\space Graph\space API}$ | Microsoft's unified REST API (`graph.microsoft.com/v1.0`) for calendars, Outlook email, Teams, and SharePoint files. |
| $\color{#00695C}\mathbf{Sandbox}$ | An isolated throwaway container or microVM (`E2B` / locked-down `Docker`) where untrusted AI code cannot touch your host. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: Keys With Physical Room Limits}}$

Suppose you hire an agile temporary contractor to help in a corporate building. You never hand them the master skeleton key to the executive vault and server racks. Instead, you hand out **five scoped keycards**:
1. **SQL Card:** Can open *only* the read-only reporting view — never drop or write rows, and never haul out more than 50 rows at once.
2. **REST Card:** Can dial *only* pre-approved external business domains — never internal office servers or cloud metadata lines.
3. **File Room Card:** Unlocks *only* Room 104 (`/tmp/agent_workspace`) — if they try slipping through a side door (`../../`), the lock rejects it immediately.
4. **Calendar/Email Card (Microsoft Graph):** Can read *only* today's summary subject lines (`$select`, `$top=10`) — and requires manager approval before actually sending an external email.
5. **Workshop Card (Code Exec):** Lets them run experiments inside a sealed, disposable glass booth (`Sandbox`) — never in your main office computer!

```mermaid
flowchart TB
    A["🧠 <b>Agent Emits Tool Call</b>"]:::agentPurp --> G1["🗄️ <b>1. SQL Tool</b><br/><code>Read-only + Single SELECT + LIMIT</code>"]:::bBlue
    A --> G2["🌐 <b>2. REST Tool</b><br/><code>Host allowlist + No redirects + Timeout</code>"]:::bTeal
    A --> G3["📁 <b>3. Filesystem Tool</b><br/><code>resolve() + is_relative_to(ROOT)</code>"]:::bGreen
    A --> G4["📧 <b>4. MS Graph Tool</b><br/><code>Least-privilege scope + $select/$top</code>"]:::bAmber
    A --> G5["🧪 <b>5. Code Exec Tool</b><br/><code>Isolated Sandbox only (NEVER exec)</code>"]:::bRed

    classDef agentPurp fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef bBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef bTeal fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef bGreen fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef bAmber fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef bRed fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Every enterprise tool runs with **your Python backend's permissions**, not the user's good intentions. **"Capability + Boundary Constraint"** is one atomic unit — never ship the capability without its guard!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works (All 5 Enterprise Tools)}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: The Five Enterprise Tools}}$
> * $\color{#00C853}\blacktriangleright$ **Core Daily Implementations:** **SQL** (read-only + schema-aware) and **REST API** (async `httpx` + retries + anti-SSRF).
> * $\color{#FFB300}\blacktriangleright$ **Domain / Enterprise Integrations:** **Sandboxed Filesystem** (artifact generation) and **Microsoft Graph** (Calendars / Email / Teams).
> * $\color{#757575}\blacktriangleright$ **High-Risk Specialist Tool:** **Code Execution** (always delegated to `E2B` or locked-down `Docker` — deep-dived in `Module 3.5.01`).

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{1. SQL Tool — Schema-Aware, Read-Only and Injection-Proof}}$

* **What and why:** Lets an analyst agent answer business questions over structured database tables (`orders`, `customers`).
* **Three Non-Negotiable Guards:**
  1. **Schema Awareness:** Inject only the allowlisted table DDL (`CREATE TABLE orders (...)`) into the tool's docstring or prompt — never let the agent guess column names blindly, and never expose `users_passwords` tables.
  2. **Database-Level Read-Only Role:** Connect via a PostgreSQL read-only user (or SQLite `?mode=ro`) so even a clever query cannot `INSERT`, `UPDATE`, `DROP`, or `COPY`.
  3. **Single-Statement + Row Cap (`LIMIT`):** Reject `;` stacked queries and cap returned rows so `SELECT *` cannot dump 200,000 rows into RAM. *(And when exposing fixed parameterized lookups like `WHERE id = ?`, always bind parameters instead of formatting strings!)*

```python
import re
import sqlite3
from langchain_core.tools import ToolException, tool

ALLOWED_TABLES = {"orders", "invoices"}
FORBIDDEN_SQL = re.compile(r"\b(INSERT|UPDATE|DELETE|DROP|ALTER|CREATE|ATTACH|PRAGMA)\b", re.I)

@tool
def query_readonly_analytics(sql_query: str) -> str:
    """Run a single read-only SQLite SELECT query (max 50 rows).

    Available schema:
    CREATE TABLE orders (order_id TEXT, customer TEXT, amount_usd REAL, status TEXT);
    CREATE TABLE invoices (invoice_id TEXT, order_id TEXT, paid_at TEXT);
    """
    cleaned = sql_query.strip().rstrip(";")
    if ";" in cleaned:
        raise ToolException("Rejected: only one SELECT statement per call is allowed.")
    if not cleaned.upper().startswith("SELECT") or FORBIDDEN_SQL.search(cleaned):
        raise ToolException("Rejected: strictly read-only SELECT queries allowed.")
    # Enforce single SELECT + allowlisted tables (orders/invoices) + hard row cap
    if not re.search(rf"\b({'|'.join(ALLOWED_TABLES)})\b", cleaned, re.I):
        raise ToolException(f"Rejected: query must target allowlisted tables {sorted(ALLOWED_TABLES)}.")
    if not re.search(r"\bLIMIT\s+\d+", cleaned, re.I):
        cleaned = f"{cleaned} LIMIT 50"

    # Connect using SQLite read-only URI mode (use read-only DB role in Postgres!)
    with sqlite3.connect("file:analytics.db?mode=ro", uri=True, timeout=3.0) as conn:
        rows = conn.execute(cleaned).fetchall()
    return f"Rows ({len(rows)}): {rows}"
```

* **✅ Use when:** Open-ended analytical data questions over known tables (e.g., Portfolio Project 2's SQL Analyst).
* **🚫 Avoid when $\rightarrow$ use parameterized fixed tools or REST:** Predictable single lookups (`get_order_by_id`) or **write operations** requiring strict input schemas and human approval (`Module 3.5.02`).
* **⚠️ Gotcha:** Checking `sql.startswith("SELECT")` without checking for `;` stacked statements or `LIMIT` lets queries extract massive dumps or trigger unexpected side effects!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{2. REST API Tool — Authenticated}$ `httpx`$\large\color{#BF360C}\textsf{, Retries and Anti-SSRF Guard}$

* **What and why:** Calls external services lacking an official Python SDK.
* **Three Non-Negotiable Guards:**
  1. **Strict Host Allowlist + Block Private IPs:** Never let an LLM supply an arbitrary URL — if an attacker passes `http://169.254.169.254/latest/meta-data/` (cloud metadata!) or `http://127.0.0.1:8080/admin`, your server acts as their proxy!
  2. **`follow_redirects=False`:** An allowlisted host returning an HTTP `302 Found` pointing to `http://169.254.169.254/` bypasses naive domain checks unless redirects are disabled!
  3. **Timeouts + Retries + Env Secrets:** Use `httpx.AsyncClient(timeout=5.0)` wrapped in `tenacity` exponential backoff (`Phase 1`), reading tokens from `os.environ` (never passed by the LLM!).

```python
import asyncio
import ipaddress
import os
import socket
from urllib.parse import urlparse

import httpx
from langchain_core.tools import ToolException, tool
from tenacity import retry, retry_if_exception_type, stop_after_attempt, wait_exponential

ALLOWED_API_HOSTS = {"api.exchangerate.host", "api.github.com"}

async def _validate_safe_https_url(url: str) -> None:
    parsed = urlparse(url)
    if parsed.scheme != "https" or parsed.hostname not in ALLOWED_API_HOSTS:
        raise ToolException(f"Blocked host '{parsed.hostname}'. Allowed: {sorted(ALLOWED_API_HOSTS)}")
    # Resolve DNS off the event loop (non-blocking!) & block private/loopback/metadata IPs
    ip_str = await asyncio.to_thread(socket.gethostbyname, parsed.hostname)
    resolved_ip = ipaddress.ip_address(ip_str)
    if resolved_ip.is_private or resolved_ip.is_loopback or resolved_ip.is_link_local:
        raise ToolException("Blocked private or internal IP target (SSRF defense).")

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(min=0.5, max=4),
    retry=retry_if_exception_type(httpx.TransportError),
    reraise=True,
)
async def _get_with_retry(url: str, headers: dict[str, str]) -> httpx.Response:
    async with httpx.AsyncClient(timeout=5.0, follow_redirects=False) as client:  # Block 302 SSRF!
        resp = await client.get(url, headers=headers)
        resp.raise_for_status()
        return resp

@tool
async def call_partner_rest_api(endpoint_url: str) -> str:
    """Fetch JSON data from approved HTTPS partner REST APIs."""
    await _validate_safe_https_url(endpoint_url)
    token = os.environ.get("PARTNER_API_TOKEN", "")
    try:
        resp = await _get_with_retry(endpoint_url, {"Authorization": f"Bearer {token}"})
        return resp.text[:4000]       # Cap payload so huge API JSON doesn't blow context!
    except httpx.HTTPStatusError as exc:
        raise ToolException(f"API HTTP {exc.response.status_code}: try valid endpoint parameters.")
```

* **✅ Use when:** Calling third-party HTTP APIs that lack a dedicated SDK.
* **🚫 Avoid when $\rightarrow$ use official SDK or MCP server:** An official client exists (like `msgraph-sdk`), or multiple agents share the service (`Module 3.4`).
* **⚠️ Gotcha:** Capping returned body (`[:4000]`) stops a 5 MB JSON payload from crashing the next LLM call!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3. Filesystem Tool — Confining Paths Against Traversal and Symlinks}}$

```diff
- ❌ BROKEN PATH CHECK (Classic String Prefix Bug!):
- full = os.path.abspath(os.path.join("/srv/workspace", filename))
- if not full.startswith("/srv/workspace"): raise ValueError("Escape!")
- # Attack: filename="../workspace_secrets/.env" resolves to "/srv/workspace_secrets/.env",
- # which STARTS WITH "/srv/workspace" and leaks your secrets silently!

+ ✅ PRODUCTION CANONICALIZATION (`Path.resolve()` + `.is_relative_to()`):
+ target = (WORKSPACE_ROOT / filename).resolve()
+ if not target.is_relative_to(WORKSPACE_ROOT):
+     raise ToolException("Access denied: path escapes sandbox workspace.")
```

```python
from pathlib import Path
from langchain_core.tools import ToolException, tool

WORKSPACE_ROOT = Path("/tmp/agent_workspace").resolve()
WORKSPACE_ROOT.mkdir(parents=True, exist_ok=True)

@tool
def read_workspace_file(relative_path: str) -> str:
    """Read a UTF-8 text file safely inside the agent workspace (max 8,000 chars)."""
    candidate = WORKSPACE_ROOT / relative_path
    resolved = candidate.resolve()
    if not resolved.is_relative_to(WORKSPACE_ROOT):
        raise ToolException("Security error: path traversal outside workspace is forbidden.")
    if not resolved.is_file():
        raise ToolException(f"File '{relative_path}' does not exist in workspace.")
    return resolved.read_text(encoding="utf-8")[:8000]
```

* **✅ Use when:** Reading/writing temporary drafts, CSVs, or generated reports scoped strictly to one session directory.
* **🚫 Avoid when $\rightarrow$ use PostgreSQL / Object Storage:** Multi-user record storage or long-term document corpora.
* **⚠️ Gotcha:** `.resolve()` also follows symbolic links — making `.is_relative_to(WORKSPACE_ROOT)` catch both `../` jumps and malicious symlink escapes!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{4. Calendar / Email Tool — Microsoft Graph API Integration}}$

Enterprise assistants frequently check availability, read recent inbox threads, or draft follow-up meetings via **Microsoft Graph API** (`https://graph.microsoft.com/v1.0`). Notice three crucial engineering safeguards:
1. **Least-Privilege Scopes & `ToolRuntime` Token Scope:** Use delegated read scopes (`Calendars.Read`, `Mail.Read`) instead of organization-wide admin tokens, and pull the signed-in user's identity/token from `ToolRuntime` or `DefaultAzureCredential` — never let the LLM type another employee's email as an arbitrary mailbox target unless authorized!
2. **Always Pass `` `$select` `` and `` `$top` ``:** Fetching `GET /me/messages` unfiltered returns full HTML payloads and headers — use `` `$select` `` and `` `$top` `` to pull concise fields (`subject`, `start`, `end`, `from`).
3. **Gate `sendMail` Behind HITL:** Reading calendars is safe; **sending external emails (`POST /me/sendMail`) is irreversible** and belongs behind a human approval gate (`Module 3.5.02`)!

```python
# pip install msgraph-sdk azure-identity httpx
import httpx
from azure.identity.aio import DefaultAzureCredential
from langchain_core.tools import ToolException, tool

GRAPH_BASE = "https://graph.microsoft.com/v1.0"

@tool
async def list_upcoming_calendar_events(max_events: int = 5) -> str:
    """List the next upcoming Microsoft 365 calendar events (subject and start/end time)."""
    safe_top = max(1, min(max_events, 15))     # Hard cap even if LLM asks for 500 events!
    credential = DefaultAzureCredential()
    try:
        token = await credential.get_token("https://graph.microsoft.com/.default")
        # For user-delegated apps, pass the signed-in user's OBO token via ToolRuntime instead!
        params = {
            "$top": safe_top,
            "$select": "subject,start,end,organizer",
            "$orderby": "start/dateTime",
        }
        async with httpx.AsyncClient(timeout=8.0) as client:
            resp = await client.get(
                f"{GRAPH_BASE}/me/events",
                headers={"Authorization": f"Bearer {token.token}"},
                params=params,
            )
            resp.raise_for_status()
            events = resp.json().get("value", [])
            return "\n".join(
                f"- {ev.get('subject')} ({ev['start']['dateTime']} -> {ev['end']['dateTime']})"
                for ev in events
            ) or "No upcoming events found."
    except httpx.HTTPStatusError as exc:
        raise ToolException(f"Graph API error {exc.response.status_code}: verify Calendars.Read scope.")
    finally:
        await credential.close()
```

*(You can alternatively use the typed `GraphServiceClient` from Microsoft's official `msgraph-sdk` package — both authenticate identically with `azure-identity` and share the exact same REST `` `$select` `` / `` `$top` `` efficiency rules.)*

* **✅ Use when:** Scheduling meetings, checking colleague availability, or summarizing Microsoft 365 inbox threads inside enterprise assistants.
* **🚫 Avoid when $\rightarrow$ use SharePoint/Graph MCP (`Module 3.4`):** Exposing Graph across multiple agent frameworks (`LangGraph`, `CrewAI`, `MAF`) cleanly via one centralized OAuth server.
* **⚠️ Gotcha:** Never omit `` `$select` `` + `` `$top` `` — dumping 50 raw HTML emails silently floods context windows and triggers Graph `429` throttling!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5. Code Execution Tool — Safe Python Interpreter Invocation}}$

Why do we need a code tool at all? LLMs are notoriously bad at exact arithmetic (*"What is the standard deviation of these 47 revenue rows?"*), whereas Python computes it with 100% accuracy in 2 milliseconds.

```diff
- ❌ CATASTROPHIC PRODUCTION ANTI-PATTERN (In-Process exec / eval):
- @tool
- def run_python(code: str) -> str:
-     local_vars = {}
-     exec(code, {"__builtins__": {}}, local_vars)   # Even restricted builtins can be escaped!
-     return str(local_vars)
- # Attack via Python object chain: `().__class__.__base__.__subclasses__()` reads os.environ['OPENAI_API_KEY']!

+ ✅ PRODUCTION ARCHITECTURE: Delegate Out-of-Process to an Ephemeral Sandbox (E2B / Hardened Docker)
+ @tool
+ def run_python_analysis(python_code: str) -> str:
+     """Execute data analysis Python code inside an isolated, network-free sandbox."""
+     # Delegates to E2B microVM or `docker run --rm --network none --cap-drop ALL --read-only -m 512m`
+     return sandbox_runner.execute(python_code, timeout_seconds=10)
```

* **✅ Use when:** Data science agents computing aggregations, charts, CSV transforms, or verifying math on retrieved SQL results.
* **🚫 Avoid when $\rightarrow$ use dedicated deterministic tools:** Standard arithmetic or order calculations (`calculate_sla_credit`) — fixed Python tools have zero injection surface and execute 100× faster!
* **⚠️ Gotcha:** **Never** trust in-process `exec()`, `eval()`, or raw `subprocess.run(["python", "-c", code])` inside your backend container. Complete sandbox implementations (**E2B** and **hardened Docker**) live in **Module 3.5 Lesson 01**!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

These five tools represent the vast majority of custom action surfaces you will ever build as an AI Solutions Architect. Notice the repeating engineering rule across all five: **capability is trivial; the boundary constraint is the real architecture**. Plugging these hardened implementations straight into your **Portfolio Project 2 (`Module 3.1.06`)** turns starter mock tools into real production integrations.

Yet notice one major scaling pain right now: every tool we wrote above is wrapped specifically as a Python LangChain `@tool`. The moment your organization adds CrewAI, Microsoft Agent Framework, or desktop assistants, **re-writing these five tools for each framework creates an $N \times M$ maintenance nightmare**. Fixing that exact coupling is the mission of **Module 3.4: Model Context Protocol (MCP)**!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Publishing Postgres, Filesystem/Blob and SharePoint/Graph Universally Across Any Agent:** Covered next in **Module 3.4 (Model Context Protocol)**.
> * $\color{#0288D1}\blacktriangleright$ **Full E2B MicroVM and Hardened Docker Code-Execution Sandboxes:** Taught hands-on in **Module 3.5 Lesson 01**.
> * $\color{#0288D1}\blacktriangleright$ **Human Approval Gates (`interrupt()`) Before Mutating SQL Writes or Sending Graph Emails:** Taught in **Module 3.5 Lesson 02**.
> * $\color{#0288D1}\blacktriangleright$ **Scanning Tool Inputs/Outputs for Prompt Injection & PII Leaks:** Covered in **Phase 4 (Module 4.3)**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Security Control Matrix Across All 5 Enterprise Tools}}$

| $\color{#4A148C}\textsf{\textbf{Enterprise Tool}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Primary Use Case}}$ | $\color{#B71C1C}\textsf{\textbf{Mandatory Boundary Controls}}$ |
| :--- | :---: | :--- | :--- |
| **SQL Tool** | `🟢 Core` | Ad-hoc read analytics over known schemas | Allowlisted DDL, read-only DB role, single `SELECT` check, enforced `LIMIT`, parameterized bindings |
| **REST API Tool** | `🟢 Core` | Authenticated external APIs without SDKs | Host allowlist, block private/metadata IPs, `follow_redirects=False`, timeouts + `tenacity`, response cap |
| **Filesystem Tool** | `🟡 Occasional` | Temporary workspace file reading/writing | `Path.resolve()` + `.is_relative_to(ROOT)` (never `startswith`!), file size limit |
| **Microsoft Graph Tool** | `🟡 Occasional` | Calendar events, emails, enterprise org context | Least-privilege delegated scopes, `` `$select` `` + `` `$top` `` caps, HITL gate on `sendMail` |
| **Code Execution Tool** | `⚪ Specialist` | Dynamic Python math, data/CSV plots | Isolated **E2B / Docker sandbox** (`Module 3.5.01`) — **never** in-process `exec()`! |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `OperationalError: attempt to write a readonly database` | Model tried writing inside `?mode=ro` DB — **proof the DB boundary worked!** | Catch and return `ToolException("Read-only database: cannot modify rows.")`. |
| `httpx.TooManyRedirects` or blocked `302` | Allowed URL tried redirecting internally while `follow_redirects=False`. | Keep `follow_redirects=False` and reject unexpected redirects as SSRF risks. |
| `403 Forbidden` from Microsoft Graph | Missing delegated/app permission or expired token. | Verify exact Graph permission scope (`Calendars.Read`) and refresh credential. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Major Security/Cost Breaches)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1:}$ `str.startswith()` $\color{#B71C1C}\textsf{Path Prefix Escape}$
> Checking `resolved_str.startswith("/tmp/agent")` lets `../agent_secrets/prod.env` pass silently because `"/tmp/agent_secrets/prod.env"` literally begins with `"/tmp/agent"`! **Rule:** Always check `Path.resolve().is_relative_to(ROOT.resolve())` — Python's path component comparison prevents sibling-folder prefix bypasses and symlink escapes!

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 2: SSRF Bypass via HTTP}$ `302` $\color{#B71C1C}\textsf{Redirects}$
> Checking `urlparse(url).hostname in ALLOWED_HOSTS` while using `httpx.AsyncClient(follow_redirects=True)` throws zero errors — yet lets a redirect endpoint forward your backend straight into `http://169.254.169.254`! **Rule:** Always disable auto-redirects (`follow_redirects=False`) on agent HTTP clients.

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 3: "Restricted}$ `exec()`$\color{#B71C1C}\textsf{" Escape Leaks All Secrets}$
> Passing `exec(code, {"__builtins__": {}})` fails silently as a security fence — Python introspection chains (`().__class__.__base__.__subclasses__()`) walk straight back to `os.environ` and steal `OPENAI_API_KEY` and `DATABASE_URL`! **Rule:** Never run model-generated Python inside your backend process (`Module 3.5.01`).

> [!WARNING]
> ### ⚠️ $\color{#D84315}{\textsf{SILENT TRAP 4: Unbounded Microsoft Graph or SQL Result Dumps}}$
> Omitting `LIMIT 50` on SQL or omitting `` `$select` `` and `` `$top` `` on Microsoft Graph `/me/messages` works fine on a test account with 3 items — then silently dumps 800 KB of HTML emails on a real executive inbox, blowing token limits and costing dollars per turn!

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# 1. SQL: Schema DDL in docstring + read-only DB role + single SELECT + LIMIT 50
# 2. REST: Host allowlist + private IP block + follow_redirects=False + timeout + tenacity retry + cap response
# 3. Files: (ROOT / rel).resolve().is_relative_to(ROOT.resolve())
# 4. MS Graph: DefaultAzureCredential / user OBO + least-privilege scope + $select/$top + HITL on sendMail
# 5. Code Exec: Isolated E2B / Docker sandbox ONLY (Module 3.5.01) — never in-process exec()!
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Least Privilege Everywhere:** Read-only DB users, scoped Graph tokens, workspace file jails, and host allowlists.
* $\color{#2E7D32}\bullet$ **Defend Against Indirect Prompt Injection:** Poisoned docs and web snippets will try calling your tools maliciously — enforce hard Python boundaries, never trust prompt wording alone.
* $\color{#2E7D32}\bullet$ **Cap Payloads Returning to the LLM:** Always limit rows (`LIMIT`), email counts (`` `$top` `` + `` `$select` ``), and REST/file character sizes.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Spot Three Real-World Vulnerabilities)}}$
A teammate builds two tools for an enterprise executive assistant:
1. A filesystem reader checking `if not os.path.abspath(f"/data/docs/{name}").startswith("/data/docs"): raise ValueError("Bad")`
2. A REST tool checking `if urlparse(url).hostname in ALLOWED:` followed by `httpx.AsyncClient()` (using default settings)
3. A Microsoft Graph email reader calling `GET /me/messages` with no query parameters and an app-wide `Mail.ReadWrite` secret.

**Spot one major vulnerability or failure mode in EACH of the three tools, and state its exact fix!**

<details>
<summary><b>🔍 Click to Reveal the Answers and Security Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Three Vulnerabilities Caught and Fixed:}}$
1. **Filesystem (`startswith` Prefix Bypass):** `name="../docs_private/payroll.csv"` resolves to `/data/docs_private/payroll.csv`, which passes `.startswith("/data/docs")`! **Fix:** Use `Path(ROOT / name).resolve().is_relative_to(ROOT.resolve())` (which compares path segments cleanly and catches symlinks).
2. **REST Tool (`follow_redirects=True` SSRF Risk):** While `httpx.AsyncClient()` defaults to `follow_redirects=False` on newer versions or gets set `True` casually, enabling redirects lets an allowlisted domain issue a `302` straight to internal IP `169.254.169.254`! **Fix:** Explicitly lock `follow_redirects=False`, validate resolved DNS IPs are public (not private/loopback/link-local), and enforce timeouts + response size caps.
3. **Microsoft Graph (Over-Privileged Scope + Context Bomb):** Using tenant-wide `Mail.ReadWrite` breaks least privilege (an injection can alter/send any employee's email!), and calling `/me/messages` without `` `$select` `` + `` `$top` `` dumps megabytes of raw HTML into the prompt! **Fix:** Restrict to delegated `Mail.Read`, pass `` `$select=subject,from,receivedDateTime` `` + `` `$top=10` ``, and put any `sendMail` action behind a Human-in-the-Loop approval gate (`Module 3.5.02`).

</details>

---

🎉 **Module 3.3 Complete!** You can now design rock-solid JSON Schema contracts and harden all five enterprise tools. Ready to break free from framework lock-in and stop rewriting the same PostgreSQL, Filesystem, and Graph tools for every new agent? Let's learn the **USB-C connector of AI tools** — the **Model Context Protocol (MCP)**! Continue to [Module 3.4 — 01 MCP Architecture →](../Module%203.4%20-%20Model%20Context%20Protocol/01%20MCP%20Architecture.md) when you type **`Next`**!
