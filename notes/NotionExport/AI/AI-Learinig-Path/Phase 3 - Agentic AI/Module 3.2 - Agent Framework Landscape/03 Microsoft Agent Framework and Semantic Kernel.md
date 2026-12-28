# $\Huge\color{#0D47A1}{\textsf{03 — Microsoft Agent Framework and Semantic Kernel}}$

[![Python + .NET](https://img.shields.io/badge/SDKs-Python%203.11%2B%20%7C%20C%23-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%203.2-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-SHOULD%20KNOW%20(48%25%20JD)-F57C00?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/MAF-1.0%2B%20GA%20%2B%20SK-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 3** · **Module 3.2** · **Lesson 3 of 4** · [← Prev: 02 CrewAI Crews and Flows](02%20CrewAI%20Crews%20and%20Flows.md) · [Phase 3 Index](../README.md) · [Next: 04 OpenAI Agents SDK →](04%20OpenAI%20Agents%20SDK.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

**The problem first:** In **Lessons 01 and 02**, you explored **LangGraph** and **CrewAI** — pure-Python open-source frameworks. Now picture walking into a global bank, insurance firm, or healthcare giant whose entire backend runs on **Azure**, whose permissions run through **Microsoft Entra ID** *(Azure Active Directory)*, whose monitoring flows into **Azure Monitor via OpenTelemetry**, and whose engineering staff writes both **Python** and **C#**. Telling that enterprise to discard its corporate security plumbing and maintain custom open-source auth bridges from scratch is a hard sell. **Semantic Kernel (SK)** solved the plugin-and-telemetry foundation, **AutoGen** pioneered multi-agent conversations, and in **April 2026**, Microsoft unified both into **Microsoft Agent Framework (MAF 1.0 GA)** *(now at `1.28+`)* — giving Azure enterprises one production framework across Python and C#. *(Note: standalone AutoGen is now archived!)*

* $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** Framework trade-offs (`Lesson 01`) and sequential/supervisor multi-agent concepts (`Module 3.1.04` and `Lesson 02`).
* $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** Designing compliant Azure enterprise architectures, migrating legacy AutoGen/SK estates cleanly, and preparing for **Phase 5 (Azure AI-102 & AI Foundry)**.
* $\color{#4A148C}\blacktriangleright$ **$\color{#4A148C}{\textsf{Why care as an AI Engineer / Architect?}}$** Appearing in **~48% of Lead/Architect JDs** (and surging inside Azure enterprise shops), knowing **both** Semantic Kernel's `Kernel` / `KernelPlugin` core **and** Microsoft Agent Framework's `Agent` / `Orchestrations` unification gives you an unfair edge whenever a client lives on Azure.

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

Every term below is collected in the root [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Plain-English Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Microsoft\space Agent\space Framework}$ | Microsoft's unified 2026 GA agent SDK (`agent-framework` in Python / `Microsoft.Agents.AI` in C#) merging AutoGen + Semantic Kernel. |
| $\color{#0D47A1}\mathbf{Semantic\space Kernel\space (SK)}$ | Microsoft's modular AI foundation built around a central `Kernel` registering typed plugins and model connectors (`semantic-kernel`). |
| `Kernel` | The dependency registry and execution core inside SK that connects AI model services with your code plugins. |
| `KernelPlugin` | A named bundle of related capabilities (for example, an `EmailPlugin` or `OrdersPlugin`) registered into a `Kernel`. |
| `KernelFunction` / `@kernel_function` | One individual Python method or prompt template exposed inside a `KernelPlugin` so an LLM can call it. |
| $\color{#4A148C}\mathbf{Planner\space /\space Auto\text{-}Function\space Calling}$ | Letting the model automatically chain multiple plugin calls in sequence to satisfy a high-level goal (`FunctionChoiceBehavior.Auto()`). |
| `FoundryChatClient` / `OpenAIChatClient` | MAF's 2026 model connectors for Azure AI Foundry (`FoundryChatClient`) and Azure OpenAI / OpenAI (`OpenAIChatClient`). |
| $\color{#00695C}\mathbf{Orchestrations}$ | MAF's built-in multi-agent builders (`SequentialBuilder`, `ConcurrentBuilder`, `HandoffBuilder`, `MagenticBuilder`). |
| `create_harness_agent` | MAF's agent runtime wrapper adding planning loops, context-window auto-compaction, and local file/command tools. |
| $\color{#BF360C}\mathbf{OpenTelemetry\space (OTel)}$ | Industry-standard telemetry protocol built natively into SK and MAF to export traces straight into Azure Monitor. |

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00695C}\blacktriangleright\space\color{#004D40}{\textsf{The Analogy: A Modular Kitchen With Plug-In Appliances and Corporate Badges}}$

Think about why large corporations love modular appliances instead of homemade wiring:
1. **In Semantic Kernel (`Kernel` + `KernelPlugin`):** Your **Kernel** is a smart power strip with a built-in safety meter (**OpenTelemetry**). Each capability — *"Check Inventory"*, *"Send Email"*, *"Query Billing"* — is packaged as a labeled, testable **Plugin** (`KernelPlugin`). Because plugins follow clean dependency-injection software design, teams can swap databases or test plugins independently without rewriting prompts.
2. **The 2026 Unification (`AutoGen + Semantic Kernel` $\rightarrow$ `Microsoft Agent Framework`):** Previously, teams had to choose between **Semantic Kernel** (strong enterprise plugins & Azure security) and **AutoGen** (strong multi-agent conversations, now archived). **Microsoft Agent Framework (MAF)** fuses both into one toolkit: you keep clean typed `@tool` / SK plugins underneath while getting full `SequentialBuilder`, `HandoffBuilder`, Durable Execution checkpoints, and Azure Entra ID security out of the box!

```mermaid
flowchart TB
    subgraph HIST["🔄 The 2026 Unification"]
        direction LR
        SK["🧩 <b>Semantic Kernel</b><br/><code>Kernel + KernelPlugin + Azure Connectors + OTel</code>"]:::skBlue --> MAF["🚀 <b>Microsoft Agent Framework 1.0+ GA</b><br/><code>Agent + @tool + Orchestrations + Durable + Entra ID</code>"]:::mafPurple
        AG["🗄️ <b>AutoGen (Archived)</b><br/><code>Multi-agent conversation loops</code>"]:::agGrey --> MAF
    end

    MAF --> PY["🐍 <b>Python SDK</b><br/><code>agent-framework-core</code>"]:::tealBox
    MAF --> CS["⚙️ <b>C# / NuGet Parity</b><br/><code>Microsoft.Agents.AI / SemanticKernel</code>"]:::orangeBox
    MAF --> AZ["☁️ <b>Azure Native</b><br/><code>FoundryChatClient + Entra ID + Azure Monitor</code>"]:::blueBox

    classDef skBlue fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef agGrey fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#37474F
    classDef mafPurple fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92
    classDef tealBox fill:#E0F2F1,stroke:#00695C,stroke-width:2px,color:#004D40
    classDef orangeBox fill:#FFF3E0,stroke:#D84315,stroke-width:2px,color:#BF360C
    classDef blueBox fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1
```

> [!IMPORTANT]
> ### 💡 $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> **Semantic Kernel** teaches you the **modular plugin and planner model** (`Kernel` $\rightarrow$ `KernelPlugin` $\rightarrow$ `KernelFunction` + `AzureChatCompletion`), while **Microsoft Agent Framework (`agent-framework`)** is the **modern 2026 multi-agent wrapper built on top of those exact enterprise principles**. Learning both shows interviewers you understand existing enterprise SK estates *and* Microsoft's current GA roadmap!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}\textsf{1. Semantic Kernel Core:}$ `Kernel`$\large\color{#BF360C}\textsf{,}$ `KernelPlugin`$\large\color{#BF360C}\textsf{,}$ `@kernel_function` $\large\color{#BF360C}\textsf{and}$ `AzureChatCompletion`

Here is the clean, complete Semantic Kernel Python pattern showing how a `Kernel` binds `AzureChatCompletion`, loads an injectable typed Python plugin, and runs automatic multi-step planning via `FunctionChoiceBehavior.Auto()`:

```python
# Python: pip install semantic-kernel
# (For C# teams sharing the same plugin model: `dotnet add package Microsoft.SemanticKernel`)
import asyncio
from typing import Annotated

from semantic_kernel import Kernel
from semantic_kernel.connectors.ai import FunctionChoiceBehavior
from semantic_kernel.connectors.ai.open_ai import (
    AzureChatCompletion,
    AzureChatPromptExecutionSettings,
)
from semantic_kernel.contents import ChatHistory
from semantic_kernel.functions import kernel_function


# 1) Define a Typed, Injectable Plugin Class (modular capability unit)
class OrderLookupPlugin:
    def __init__(self, region: str = "EMEA") -> None:
        self.region = region  # Dependencies inject cleanly through __init__!

    @kernel_function(
        name="get_order_status",
        description="Look up live status and delay days for a customer order ID.",
    )
    def get_order_status(
        self, order_id: Annotated[str, "Order identifier such as '4419'"]
    ) -> str:
        return f"[{self.region}] Order {order_id}: Delayed 4 days in transit."

    @kernel_function(
        name="compute_sla_credit",
        description="Compute eligible SLA refund credit in USD given delayed days.",
    )
    def compute_sla_credit(
        self, delay_days: Annotated[int, "Number of days the shipment is delayed"]
    ) -> str:
        credit = min(max(delay_days, 0) * 10, 50)
        return f"Approved SLA credit: ${credit} USD."


async def run_semantic_kernel():
    # 2) Build the Kernel and register Azure OpenAI service + Plugin
    kernel = Kernel()
    kernel.add_service(
        AzureChatCompletion(
            service_id="azure-gpt4o",
            deployment_name="gpt-6-luna",  # Load from AZURE_OPENAI_DEPLOYMENT in prod!
            # Reads AZURE_OPENAI_ENDPOINT and AZURE_OPENAI_API_KEY (or Entra ID token provider)
        )
    )
    kernel.add_plugin(OrderLookupPlugin(region="EMEA"), plugin_name="Orders")

    # 3) Enable Automatic Multi-Step Planning (replaces legacy Handlebars/Sequential Planners!)
    settings = AzureChatPromptExecutionSettings(
        function_choice_behavior=FunctionChoiceBehavior.Auto(
            maximum_auto_invoke_attempts=5   # Always cap planning loops!
        )
    )

    chat_service = kernel.get_service("azure-gpt4o")
    history = ChatHistory()
    history.add_user_message("Check order 4419 and tell me the eligible SLA credit.")

    # Model automatically plans: call get_order_status("4419") -> read 4 days -> call compute_sla_credit(4)!
    reply = await chat_service.get_chat_message_content(
        chat_history=history,
        settings=settings,
        kernel=kernel,
    )
    print("SK Reply:", reply)


if __name__ == "__main__":
    asyncio.run(run_semantic_kernel())
```

#### What Happened to the Semantic Kernel `Planner`?
In early Semantic Kernel (`0.x`), teams had to instantiate explicit `SequentialPlanner` or `HandlebarsPlanner` classes to emit XML/template step plans. In **SK `1.x+`**, those brittle text planners were superseded by **Function Calling Planners (`FunctionChoiceBehavior.Auto()`)**: modern tool-capable LLMs plan multi-step chains natively across your registered `KernelPlugin` methods — faster, safer, and far less error-prone!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{2. Microsoft Agent Framework (1.0+ GA): The Modern Unified SDK}}$

When building **new multi-agent systems** in late 2026 inside Azure/Microsoft environments, use **`agent-framework`** directly. Notice the late-2026 naming rules:

```diff
- ❌ EARLY PREVIEW / ARCHIVED PATTERNS (Do NOT start new 2026 builds on these):
- import autogen                              # Archived! No security fixes since late 2025
- from agent_framework import ChatAgent       # Renamed to `Agent` in late 2026
- from agent_framework.azure import AzureOpenAIChatClient  # Consolidated into OpenAIChatClient / FoundryChatClient

+ ✅ MODERN LATE-2026 MICROSOFT AGENT FRAMEWORK STANDARD:
+ # Lean install (avoid pulling 30 unused provider SDKs!):
+ # pip install "agent-framework-core==1.28.0" "agent-framework-foundry==1.28.0" "agent-framework-orchestrations==1.28.0"
+ from agent_framework import Agent, tool
+ from agent_framework.foundry import FoundryChatClient
+ from agent_framework.orchestrations import SequentialBuilder
```

Here is a complete multi-agent sequential pipeline in **Microsoft Agent Framework**, authenticating natively with Azure identity and exporting OpenTelemetry traces:

```python
# C# equivalent packages: `dotnet add package Microsoft.Agents.AI Microsoft.Agents.AI.Foundry Azure.Identity`
import asyncio
from typing import Annotated

from agent_framework import Agent, tool
from agent_framework.foundry import FoundryChatClient
from agent_framework.orchestrations import SequentialBuilder
from azure.identity import DefaultAzureCredential


# 1) Typed @tool with explicit approval policy ("never_require" or "always_require" for HITL!)
@tool(name="fetch_order_metric", approval_mode="never_require")
def fetch_order_metric(
    order_id: Annotated[str, "Customer order ID to inspect"]
) -> str:
    """Fetch read-only order latency and invoice total."""
    return f"Order {order_id}: $240.00, delayed 4 days."


async def run_maf_pipeline():
    # 2) Azure-native client (Entra ID authentication via DefaultAzureCredential — zero API keys!)
    # Reads FOUNDRY_PROJECT_ENDPOINT and FOUNDRY_MODEL from environment
    client = FoundryChatClient(credential=DefaultAzureCredential())

    # 3) Two focused Agents wired into SequentialBuilder orchestration
    analyst = Agent(
        client=client,
        name="OrderAnalyst",
        instructions="Look up order facts accurately using fetch_order_metric.",
        tools=[fetch_order_metric],
    )
    writer = Agent(
        client=client,
        name="ComplianceWriter",
        instructions="Turn the analyst's verified numbers into a polite 2-sentence customer update.",
    )

    workflow = SequentialBuilder(participants=[analyst, writer]).build()

    # 4) Stream workflow events cleanly (workflow.run(..., stream=True))
    async for event in workflow.run("Draft an update for order 4419.", stream=True):
        if event.type == "output":
            print("MAF Final Output:", event.data)


if __name__ == "__main__":
    asyncio.run(run_maf_pipeline())
```

#### Built-In Enterprise Features You Get Out of the Box
* $\color{#D84315}\blacktriangleright$ **OpenTelemetry + Azure Monitor:** Install `"azure-monitor-opentelemetry>=1.8.10,<2"` and call `configure_azure_monitor()` — both local Python agent spans and remote Foundry spans automatically correlate end-to-end with zero manual instrumentation!
* $\color{#D84315}\blacktriangleright$ **5 Multi-Agent Orchestration Builders:** `SequentialBuilder`, `ConcurrentBuilder`, `HandoffBuilder` (peer routing), `GroupChatBuilder`, and `MagenticBuilder` (hierarchical manager-led planning).
* $\color{#D84315}\blacktriangleright$ **Agent Harness & Durable Extension:** `create_harness_agent(...)` provides built-in planning and automatic context compaction (`max_context_window_tokens`), while MAF's **Durable Extension** *(GA Dec 2026)* + `FileCheckpointStorage` provide crash-proof resumable workflows (`workflow.run(checkpoint_id=..., responses=[...])`).

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Under the Hood: SK Plugins vs. MAF Orchestrations}}$
> Inside Microsoft's stack, **Semantic Kernel** behaves like a **dependency-injection container** holding `KernelPlugin` objects and chat connectors, letting the LLM call plugins through `FunctionChoiceBehavior.Auto()`. **Microsoft Agent Framework** builds a full **typed dataflow and workflow graph engine** (`Executor` nodes, edges, checkpointing, and `SequentialBuilder`/`MagenticBuilder` orchestrations) around those exact same enterprise identity, OpenTelemetry, and plugin primitives — while keeping existing SK plugins compatible!

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

Your exact decision guide for when to recommend **Microsoft Agent Framework / Semantic Kernel**:
* **Recommend It Immediately When:**
  1. The client's engineering estate runs heavily on **Azure** and enforces **Microsoft Entra ID** RBAC, Private Endpoints, and **Azure Monitor** telemetry out of the box.
  2. The company splits AI engineering across **Python** data scientists and **C#** backend developers who want matching SDK primitives (`agent-framework` $\leftrightarrow$ `Microsoft.Agents.AI`) instead of two disconnected stacks.
  3. An existing client still runs legacy **AutoGen `0.x`** (archived!) or early **Semantic Kernel `1.x`** and needs a supported enterprise migration path.
* **Skip It When:** The client is cloud-agnostic (AWS/multi-cloud) or an OSS-first team — **LangGraph** and **CrewAI** carry larger open-source ecosystems without Azure gravity.

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer (Zero Loose Ends — Mapped Ahead)}}$
> * $\color{#0288D1}\blacktriangleright$ **Building Real Microsoft Graph (Calendar/Email) Tools:** Built hands-on in **Module 3.3 Lesson 03**.
> * $\color{#0288D1}\blacktriangleright$ **Exposing SharePoint and Azure Blob Storage via MCP Servers:** Built in **Module 3.4 Lesson 03**.
> * $\color{#0288D1}\blacktriangleright$ **Vendor-Neutral OpenTelemetry GenAI Semantic Conventions (`gen_ai.*`):** Covered in **Phase 4 (Module 4.2 Lesson 02)**.
> * $\color{#0288D1}\blacktriangleright$ **Deep Azure AI Foundry Managed Endpoints, Content Safety and AI-102 Certification:** Covered in **Phase 5**.

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use}}$

| $\color{#4A148C}\textsf{\textbf{Choice}}$ | $\color{#00695C}\textsf{\textbf{Priority}}$ | $\color{#0D47A1}\textsf{\textbf{Pick This Option}}$ | $\color{#BF360C}\textsf{\textbf{When and Why}}$ |
| :--- | :---: | :--- | :--- |
| **SK vs. MAF vs. AutoGen** | `🟢 Core` | **Microsoft Agent Framework (`1.0+`)** | Default for **all new builds** on Azure/Microsoft stacks (AutoGen is archived; MAF succeeds both). |
| **Maintaining Legacy SK Code** | `🟡 Occasional` | **Semantic Kernel (`1.x` `Kernel`)** | Existing SK production plugins using `FunctionChoiceBehavior.Auto()`; evolve gradually toward MAF. |
| **MAF Model Client** | `🟢 Core` | `FoundryChatClient` vs `OpenAIChatClient` | Azure AI Foundry projects $\rightarrow$ `FoundryChatClient` · Direct OpenAI or standalone Azure OpenAI $\rightarrow$ `OpenAIChatClient`. |
| **Azure Stack vs. OSS Stack** | `🟢 Core` | **MAF** vs **LangGraph / CrewAI** | Azure + Entra ID + Python/C# parity $\rightarrow$ MAF · Cloud-agnostic / richest OSS control $\rightarrow$ LangGraph. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors, Fixes and Silent Production Traps}}$

### $\large\color{#AD1457}\blacktriangleright\space\color{#880E4F}{\textsf{1. Loud Runtime Errors}}$

| $\color{#880E4F}\textsf{\textbf{Symptom / Error}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Exact Fix}}$ |
| :--- | :--- | :--- |
| `ImportError: cannot import name 'ChatAgent'` | Used early-2026 preview tutorial name inside late-2026 `agent-framework`. | Import `from agent_framework import Agent, Message`. |
| `ModuleNotFoundError: agent_framework.orchestrations` | Installed `agent-framework-core` alone without sub-packages. | Explicitly install `agent-framework-foundry` and `agent-framework-orchestrations`. |
| `ImportError: SequentialBuilder` from `agent_framework` | Builder classes moved into `agent_framework.orchestrations` submodule. | Import from `agent_framework.orchestrations`. |
| SK plugin registered, never called by model | Forgot `FunctionChoiceBehavior.Auto()` in execution settings, or missing `@kernel_function` description. | Pass `FunctionChoiceBehavior.Auto(maximum_auto_invoke_attempts=5)` and clear descriptions. |

### $\large\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{2. Silent Production Failure Modes (Zero Exceptions, Critical Risk)}}$

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 1: Unpinned}$ `agent-framework` $\color{#B71C1C}\textsf{Supply-Chain Exposure and Churn}$
> First, `agent-framework` moved rapidly from `1.0` (April 2026) through `1.28+` (Dec 2026) with multiple breaking renames (`ChatAgent` $\rightarrow$ `Agent`, `send_responses` removed). Second, **PyPI releases `1.26.1` and `1.26.2` suffered a real supply-chain compromise in November 2026**! Running unpinned `pip install agent-framework` in CI risks either breaking builds or pulling tampered wheels. **Rule:** Always install lean modular packages pinned to verified safe versions (`==1.28.0`+) with lockfile hashes (`uv.lock`), **and** never recommend deprecated `autogen-agentchat` (unpatched since Sep 2025).

> [!CAUTION]
> ### ⚠️ $\color{#B71C1C}\textsf{SILENT TRAP 2: Local}$ `FunctionMiddleware` $\color{#B71C1C}\textsf{Does NOT Gate Remote Foundry Tools}$
> In MAF, local Python `FunctionMiddleware` and `@tool(approval_mode="always_require")` policies govern **local Python functions** — they do **not** intercept tools running remotely inside server-managed Foundry agents! Relying on local middleware while tools execute server-side creates a silent authorization blindspot. **Rule:** Enforce remote tool policies inside Azure AI Foundry itself, or keep sensitive tools app-owned via `FoundryChatClient`.

> [!WARNING]
> ### ⚠️ $\color{#D84315}\textsf{SILENT TRAP 3: Meta-Package Container Bloat (}$`pip install agent-framework`$\color{#D84315}\textsf{)}$
> Installing the top-level meta-package pulls ~30 third-party connectors (Bedrock, Gemini, Anthropic, Ollama, DevUI, etc.), swelling Docker images by hundreds of megabytes and widening CVE surface silently! **Rule:** Install only `agent-framework-core` plus the exact integration package(s) you use.

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

```python
# --- A. Microsoft Agent Framework (1.0+ GA / 1.28+ — Default for New Azure Builds) ---
from agent_framework import Agent, tool
from agent_framework.foundry import FoundryChatClient
from agent_framework.orchestrations import SequentialBuilder
from azure.identity import DefaultAzureCredential

@tool(name="check_sla", approval_mode="never_require")
def check_sla(order_id: str) -> str: ...

client = FoundryChatClient(credential=DefaultAzureCredential())
a1 = Agent(client=client, name="Analyst", instructions="...", tools=[check_sla])
wf = SequentialBuilder(participants=[a1]).build()
# async for ev in wf.run("...", stream=True): ...

# --- B. Semantic Kernel Core Primitives (Existing SK Estates) ---
# Kernel() + kernel.add_service(AzureChatCompletion(...)) + kernel.add_plugin(MyPlugin(), "Orders")
# settings = AzureChatPromptExecutionSettings(function_choice_behavior=FunctionChoiceBehavior.Auto())
```

### $\color{#1B5E20}{\textsf{60-Second Golden Rules}}$
* $\color{#2E7D32}\bullet$ **Unification:** **AutoGen + Semantic Kernel $\rightarrow$ Microsoft Agent Framework (`agent-framework` / `Microsoft.Agents.AI`)**; never recommend retired AutoGen for new builds.
* $\color{#2E7D32}\bullet$ **SK Core:** `Kernel` + `KernelPlugin` + `@kernel_function` + `AzureChatCompletion` + `FunctionChoiceBehavior.Auto()` (replaced old template Planners).
* $\color{#2E7D32}\bullet$ **Why Enterprises Pick It:** Native Entra ID (`DefaultAzureCredential`), out-of-the-box OpenTelemetry (`azure-monitor-opentelemetry`), and Python/C# parity.
* $\color{#2E7D32}\bullet$ **Hygiene:** Pin verified `agent-framework-core` sub-packages; avoid unpinned `agent-framework` meta-package installs.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}{\textsf{Question 1 (Framework Architecture Recommendation)}}$
A regulated global bank running on Azure asks: *"Two years ago a team prototyped with AutoGen and Semantic Kernel. Now we want one supported enterprise agent framework across Python AI engineers and C# core backend devs, using Entra ID and Azure Monitor telemetry without maintaining auth bridges ourselves. What should we standardize on, and what happens to our existing Semantic Kernel plugins?"*

### $\color{#B71C1C}\blacktriangleright\space\color{#D32F2F}\textsf{Question 2 (Production Packaging and Security Trap)}$
A developer adds unpinned `agent-framework` to `requirements.txt` and assumes a Python `FunctionMiddleware` approval check protects a tool configured inside a remote Azure AI Foundry prompt agent. **Spot both risks!**

<details>
<summary><b>🔍 Click to Reveal the Answers and Architectural Fixes</b></summary>

<br/>

### $\color{#D32F2F}\blacktriangleright\space\color{#B71C1C}{\textsf{Answer 1 — Standardizing on Microsoft Agent Framework:}}$
* **Recommendation:** Standardize on **Microsoft Agent Framework (`agent-framework` in Python / `Microsoft.Agents.AI` in C#)** and retire standalone **AutoGen** (now archived with zero security patches).
* **Why:** MAF unifies AutoGen's multi-agent orchestration (`SequentialBuilder`, `HandoffBuilder`, `MagenticBuilder`) with Semantic Kernel's typed plugin model, native Entra ID (`DefaultAzureCredential`), built-in OpenTelemetry tracing to Azure Monitor, Durable Extension checkpoints, and true Python + C# parity.
* **What happens to existing SK plugins:** Keep them! SK's `KernelPlugin` / `@kernel_function` capabilities remain compatible underneath MAF while wrapping multi-agent orchestration in MAF's modern `Agent` and `Orchestrations` layer.

### $\color{#2E7D32}\blacktriangleright\space\color{#1B5E20}{\textsf{Answer 2 — Two Serious Production Risks:}}$
1. **Unpinned `agent-framework` Meta-Package Risk:** Pulls ~30 unneeded provider packages (container bloat), breaks silently on rapid API renames (`1.0` $\rightarrow$ `1.28`), and ignores supply-chain pinning (crucial after PyPI `1.26.1`/`1.26.2` compromise). **Fix:** Install modular sub-packages (`agent-framework-core`, `agent-framework-foundry`, `agent-framework-orchestrations`) pinned with lockfile hashes.
2. **Remote vs. Local Tool Governance Blindspot:** Python `FunctionMiddleware` only intercepts **local Python `@tool` calls** — it cannot intercept tools executed remotely inside managed Foundry agents! **Fix:** Keep governed tools app-owned via `FoundryChatClient`, or configure approval policies directly on the remote Foundry service.

</details>

---

⏭️ **Ready for contender #4 (the final piece of the Framework Landscape)?** Suppose a lean startup does *not* run on Azure, does *not* need LangGraph's deep graph state machines, and just wants GPT models calling hosted Web Search, File Search, Code Interpreter, and lightweight handoffs in 20 lines of code. Let's inspect the **OpenAI Agents SDK** (`[ARCHITECT AWARENESS]`)! Continue to [04 — OpenAI Agents SDK →](04%20OpenAI%20Agents%20SDK.md) when you type **`Next`**!
