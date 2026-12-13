# $\Huge\color{#0D47A1}{\textsf{03 — Reasoning Patterns: Few-Shot, CoT and ReAct}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW%20(88%25%20JD)-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Foundational-2E7D32?style=for-the-badge&logo=checkmarx&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.3** · **Lesson 3 of 6** · [← Prev: 02 Prompt Templates and Versioning](02%20Prompt%20Templates%20and%20Versioning.md) · [Phase 1 Index](../README.md) · [Next: 04 Context-Window Engineering →](04%20Context-Window%20Engineering.md)

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> In `02`, you learned how to template and version prompts cleanly. Yet even a beautifully formatted zero-shot prompt frequently fails on subtle business edge cases, multi-step arithmetic, or multi-hop lookups! Meanwhile, blindly pasting 15 skewed examples biases the model, pasting `"Think step by step"` into **reasoning models (`o3`, `DeepSeek-R1`)** actually *hurts* accuracy, and letting users see raw Chain-of-Thought scratchpads leaks messy internal reasoning!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `0.0.12` (Standard vs. Reasoning models), `1.2.06` (Tool loop), `01` (reasoning-first Pydantic fields), and `02` (Jinja2 `{% for %}` loops).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `04 Context-Window Engineering` (managing token cost of examples & thinking!), `06 Milestone` (measuring Few-Shot + CoT accuracy jump), and `Phase 3` LangGraph ReAct Agents.
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Climbing systematically from **Zero-shot → Few-shot → CoT → ReAct** (and knowing **when NOT to use CoT on `o3`/`R1`**) solves ~80% of "my model isn't smart enough" complaints without ever touching Fine-Tuning!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| $\color{#0D47A1}\mathbf{Zero\text{-}Shot}$ | Asking the model directly with instructions only and **zero examples** (fastest, cheapest baseline!). |
| $\color{#0D47A1}\mathbf{Few\text{-}Shot}$ | Providing **3–5 representative input/output examples** inside the prompt to teach subtle style, edge cases, and format. |
| $\color{#4A148C}\mathbf{Chain\text{-}of\text{-}Thought\space (CoT)}$ | Guiding a standard model to **show intermediate reasoning steps first** before committing to the final answer. |
| $\color{#2E7D32}\mathbf{ReAct\space (Reason\space +\space Act)}$ | Interleaving **Thought → Action (Tool Call) → Observation (Tool Result)** in a loop until the task is solved. |
| $\color{#757575}\mathbf{Tree\space of\space Thoughts\space (ToT)}$ | Exploring multiple branching solution paths in parallel and scoring which branch looks strongest (`[Awareness]`). |
| $\color{#757575}\mathbf{Self\text{-}Consistency}$ | Running the same CoT prompt `N` times (`temp > 0`) and taking the **majority vote** (`[Awareness]`). |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain-English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Training a Smart New Hire With 4 Strategies}}$

Imagine handing a tricky support-routing rulebook to a smart new hire:
1. **Zero-shot:** Hand over the checklist alone (*"Start classifying!"*). Fast, works for obvious tickets, stumbles on subtle company edge cases.
2. **Few-shot:** Hand over **3–5 graded sample tickets** showing *exactly* how subtle edge cases map to labels—accuracy jumps immediately!
3. **Chain-of-Thought (CoT):** Ask them to **write out their scratchpad notes before circling the final box**—no snap guesses!
4. **ReAct:** Let them **think → check the database → read what came back → think again → reply**!

```mermaid
flowchart LR
    Z["1️⃣ Zero-Shot<br/>(Instructions Only)<br/>Baseline #1"] -->|"Edge Cases Fail"| F["2️⃣ Few-Shot<br/>(+3–5 Balanced Examples)<br/>Fixes Style & Edge Cases"]
    F -->|"Logic / Math Fails"| C["3️⃣ Chain-of-Thought<br/>(Scratchpad Before Answer)<br/>⚠️ Skip on o3 / R1!"]
    C -->|"Needs Live Data"| R["4️⃣ ReAct Loop<br/>(Thought → Action → Observation)<br/>Powers Phase 3 Agents!"]

    style Z fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style F fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style C fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style R fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Start at **Zero-shot**, add **Few-shot** when edge cases/format drift, add **CoT** when standard models stumble on logic (or switch to a **Reasoning Model** without manual CoT!), and add **ReAct** when live tools are required!

**The Old / Painful Way:** Stuffing a 1,500-word essay trying to explain subtle company nuances in abstract prose—when **3 concrete few-shot examples** teach the exact same distinction in 100 tokens!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule: What Matters in Production}}$
> * $\color{#00C853}\blacktriangleright$ **Daily Core (90% of Real AI Work):** Using **Zero-shot** first, adding **3–5 balanced Few-shot examples** (guarding against Majority/Order bias!), using **CoT** inside **XML `<thinking>` tags or reasoning-first Pydantic fields (`01`)** on standard models, and knowing **`o3` / `DeepSeek-R1` = NO manual CoT!**
> * $\color{#FFB300}\blacktriangleright$ **Occasional (Agents):** Writing/tracing **ReAct** (`Thought → Action → Observation`) loops (`1.2.06` + `Phase 3`).
> * $\color{#757575}\blacktriangleright$ **Reference Only (Niche / Costly):** **Self-Consistency** (`3–5×` cost) and **Tree of Thoughts (`ToT`)**.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.1 Zero-Shot vs. Few-Shot (and the Majority / Order Bias Trap!)}}$ (`🟢 Core`)

```python
from jinja2 import Environment, StrictUndefined

env = Environment(undefined=StrictUndefined)

few_shot_tmpl = env.from_string("""Classify the ticket into: billing, technical, or security.

Examples:
{% for ex in examples %}
Ticket: "{{ ex.ticket }}"
Label: {{ ex.label }}
{% endfor %}
Ticket: "{{ query }}"
Label:""")

# ✅ BALANCED & DIVERSE: 1 clear example per label (prevents majority bias!)
balanced_examples = [
    {"ticket": "My credit card was charged twice for May.", "label": "billing"},
    {"ticket": "API returns 502 error on /upload.",           "label": "technical"},
    {"ticket": "Someone logged in from an unknown IP.",      "label": "security"},
]

print(few_shot_tmpl.render(examples=balanced_examples, query="I got billed $99 after cancelling!"))
```

> [!WARNING]
> ### $\color{#D84315}{\textsf{SILENT TRAP: FEW-SHOT MAJORITY AND RECENCY BIAS}}$
> * **Majority Bias:** If your 5 examples contain `4` `"billing"` tickets and only `1` `"technical"` ticket, the LLM quietly skews toward predicting `"billing"` even on borderline technical bugs! Keep examples **balanced across classes**.
> * **Recency Bias:** LLMs pay extra attention to the **very last** example in the list (`0.0.7`). Put your hardest or most representative edge cases near the end—never put 3 identical labels back-to-back at the bottom!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.2 Chain-of-Thought (CoT) — Keeping Scratchpads Hidden From Users}}$ (`🟢 Core`)

Standard chat LLMs (`gpt-4o-mini`, `claude-sonnet`) write tokens sequentially—if you ask for a final answer immediately, they only get **one forward pass** to guess. Asking them to reason **before** answering gives them room to calculate intermediate facts cleanly!

**Two clean production ways to use CoT without leaking messy thoughts to users:**
1. **Pydantic Reasoning-First Schema (`01`):** `class Ticket(BaseModel): reasoning: str; label: Literal[...]` — return `result.label` to the user, log `result.reasoning`!
2. **XML Tag Separation (`<thinking>...</thinking><answer>...</answer>`):** Strip `<thinking>...</thinking>` in Python before displaying `<answer>`!

```python
import re

raw_cot_reply = """<thinking>
Invoice shows $120 + $30 = $150, which exceeds the $100 auto-approval limit.
</thinking>
<answer>Requires manager approval.</answer>"""

match = re.search(r"<answer>(.*?)</answer>", raw_cot_reply, re.DOTALL)
user_facing = match.group(1).strip() if match else raw_cot_reply
print("Shown to user:", user_facing)         # "Requires manager approval." (Scratchpad safely hidden!)
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.3 ReAct (Reason + Act) — Executable Trace With Tools}}$ (`🟢 Core` → `Phase 3`)

**ReAct** turns CoT into an interactive loop using real tool calling (`1.2.06`): the model thinks (**Thought**), calls a tool (**Action**), reads the real data (**Observation**), and repeats up to `max_rounds` until it can answer cleanly:

```python
# Runnable ReAct trace demonstrating the Thought -> Action -> Observation cycle (no paid key needed!)
def tool_lookup_order(order_id: str) -> str:
    orders = {"ORD-77": "status=SHIPPED, delivered=False, eta=Friday"}
    return orders.get(order_id, "Order not found")

def tool_get_policy(topic: str) -> str:
    return "Refunds only allowed if delivered=False AND eta has passed."

TOOLS = {"lookup_order": tool_lookup_order, "get_policy": tool_get_policy}

def simulate_react_trace(user_q: str, max_rounds: int = 4) -> str:
    # Each round mirrors what an LLM + tool loop (1.2.06) produces step by step:
    scripted_steps = [
        ("Need to check status of ORD-77 first.", "lookup_order", "ORD-77"),
        ("Order is shipped, ETA Friday. Check refund policy.", "get_policy", "refund"),
        ("Policy clear: not eligible until ETA passes.", None, None),
    ]
    print(f"User: {user_q}\n")
    for step_idx, (thought, action, arg) in enumerate(scripted_steps[:max_rounds], start=1):
        print(f"Round {step_idx} | Thought: {thought}")
        if action is None:
            return "Final Answer: ORD-77 is shipped (ETA Friday); refunds apply only if Friday passes without delivery."
        print(f"        | Action : {action}({arg!r})")
        obs = TOOLS[action](arg)
        print(f"        | Observ.: {obs}\n")
    raise RuntimeError("Exceeded max_rounds")

print(simulate_react_trace("Can I get a refund on ORD-77 today?"))
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.4 Tree of Thoughts and Self-Consistency}}$ (`⚪ Reference / Awareness`)

* **Tree of Thoughts (ToT):** Instead of one straight path, generate 3 candidate approaches, score which looks most promising, and expand only the best branch (`Phase 3` planning agents). *Slow and pricey—only for hard planning/puzzles.*
* **Self-Consistency:** Run the exact same CoT prompt 3–5 times (`temperature > 0`) and pick the **majority-vote answer**—boosts math/logic accuracy at **3–5× token cost**.

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{3.5 Reasoning Models (o3, DeepSeek-R1) — Why Manual CoT Hurts Them!}}$ (`🟢 Core Architect`)

Reasoning models (`o3`, `o3-mini`, `DeepSeek-R1`, Claude Adaptive Thinking) **already run deep, trained internal Chain-of-Thought before outputting a single visible token** (`0.0.12`).

```diff
- ❌ HURTS REASONING MODELS (o3 / DeepSeek-R1):
- "Think step by step, show your work carefully, double-check every step..."
- (Forces extra redundant text, confuses trained thinking flow, and wastes expensive output tokens!)

+ ✅ PROMPTING REASONING MODELS CLEANLY:
+ Keep prompts CRISP and DIRECT: state the goal, constraints, and exact output format.
+ Let the model's built-in thinking engine handle how to reason!
```

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

* $\color{#0288D1}\bullet$ **Always Climb in Order:** Never start with expensive CoT, Self-Consistency, or `o3` on day one—benchmark **Zero-shot** first (`06 Milestone`!), add **3–5 Few-shot examples** where edge cases slip, and step up to **CoT / ReAct / Reasoning models** only where Evals demand it!
* $\color{#00897B}\bullet$ **Few-Shot + CoT Grow Token Budgets:** Remember `0.3.1`—every extra few-shot example increases *input* tokens per request, and CoT reasoning increases *output* tokens (billed 3–5× higher!). That leads straight into **`04 Context-Window Engineering`**!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Managing the token cost of Few-Shot, CoT, and `o3` reasoning inside tight context windows** → next lesson (`04 Context-Window Engineering`)
> * $\color{#0288D1}\bullet$ **Letting an optimizer pick Few-Shot examples automatically** → `05 Optional — DSPy`
> * $\color{#0288D1}\bullet$ **Measuring Zero-Shot vs. Few-Shot + CoT accuracy on real tickets** → `06 Milestone — Support Ticket Classifier`
> * $\color{#0288D1}\bullet$ **Production ReAct graphs, memory & multi-agent workflows** → `Phase 3`

---

![Variations](https://img.shields.io/badge/COMPARISON-VARIATIONS%20%26%20WHEN%20TO%20USE-00838F?style=for-the-badge&logo=scales&logoColor=white)

## ⚖️ $\Large\color{#00695C}\blacksquare\space\color{#00838F}{\textsf{Variations and When to Use (Pattern-Selection Playbook)}}$

| $\color{#4A148C}\textsf{\textbf{Pattern}}$ | $\color{#00C853}\textsf{\textbf{Priority}}$ | $\color{#1B5E20}\textsf{\textbf{Sweet Spot}}$ | $\color{#BF360C}\textsf{\textbf{Cost / Latency Impact}}$ | $\color{#D32F2F}\textsf{\textbf{Avoid When}}$ |
| :--- | :---: | :--- | :--- | :--- |
| **Zero-Shot** | `🟢 Core` | Clear, common tasks & **Baseline #1** | Lowest cost, fastest | Subtle domain edge cases or strict style matching. |
| **Few-Shot (`3–5`)** | `🟢 Core` | Format, tone, subtle 20-class classification boundaries | Moderate extra *input* tokens | Unbalanced examples (Majority bias!) or stuffing 50 examples. |
| **Chain-of-Thought (CoT)** | `🟢 Core` | Multi-step logic/extraction on **standard** chat models | Higher *output* tokens (3–5× price!) | **NEVER add manual CoT to `o3` / `R1` reasoning models!** |
| **ReAct** | `🟢 Core` | Tasks needing live DB/API/search observations | Multiple LLM + tool round-trips | Simple static questions needing zero tools. |
| **Self-Consistency / ToT** | `⚪ Reference` | High-stakes math/planning where 3–5× cost is justified | 3–10× cost and latency | Real-time low-latency user chat. |

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Errors and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{What You See / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Root Cause}}$ | $\color{#1B5E20}\textsf{\textbf{Fix}}$ |
| :--- | :--- | :--- |
| **Accuracy drops on `o3` / `DeepSeek-R1` after adding CoT!** *(Silent Trap!)* | Added *"Think step by step"* instructions to a native reasoning model! | Keep prompts **short & direct** for reasoning models—no manual CoT! |
| **Classifier picks `"billing"` on unrelated bugs!** *(Silent Bias Trap!)* | Few-shot examples were imbalanced (`4` billing, `1` bug) or ended with 3 billing examples! | Keep few-shot examples **balanced** across classes and vary the final order. |
| **End users see `<thinking>` / internal doubts in chat UI!** | Printed raw CoT output instead of hiding scratchpad reasoning. | Use **Pydantic `reasoning` field** (`01`) or strip `<thinking>` tags before display. |
| **ReAct agent loops forever burning tokens** | Didn't set `max_rounds` (`1.2.06`) or gave confusing tool error text. | Enforce `max_rounds` (`5–8`) and return clear actionable tool error strings. |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}$

* $\color{#2E7D32}\bullet$ **Ladder:** `Zero-shot (Baseline) → Few-shot (3–5 balanced) → CoT (standard models only!) → ReAct (with tools)`.
* $\color{#2E7D32}\bullet$ **Reasoning Models (`o3` / `R1`):** Short direct goal + constraints—**zero manual CoT**!
* $\color{#2E7D32}\bullet$ **Hide Scratchpads:** Extract `<answer>` or use a `reasoning` field **before** `label` in Pydantic (`01`).

> [!TIP]
> ### 🎯 $\color{#1B5E20}{\textsf{Interview Angle}}$
> *"How do Zero-shot, Few-shot, CoT, and ReAct differ—and why shouldn't you write `"Think step by step"` in an `o3` prompt?"* → **Zero-shot** sends instructions only (baseline); **Few-shot** adds 3–5 balanced examples to teach nuanced boundaries; **CoT** forces standard models to write scratchpad reasoning *before* answering (best kept hidden in `<thinking>` or a first Pydantic field); and **ReAct** interleaves reasoning with live tool observations (`Thought → Action → Observation`). Reasoning models (`o3`, `DeepSeek-R1`) already execute trained internal reasoning automatically—manual CoT prompts conflict with their internal process and waste tokens.

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

Pick the **best** starting reasoning pattern for each case—and explain why:
1. Calling a dedicated **reasoning model** (`o3` or `DeepSeek-R1`) on a tough policy conflict—should you add *"Think step by step and show your intermediate reasoning"*?
2. Classifying incoming emails into **20 messy, overlapping internal categories** on a fast standard model (`gpt-4o-mini`) where zero-shot confuses borderline classes.
3. Answering *"Did customer #482's refund process yet, and if not, why?"* when the answer lives across two internal APIs.

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

### $\large\color{#1B5E20}\blacktriangleright\space\color{#2E7D32}{\textsf{Matching Reasoning Patterns to Real Cases}}$
1. **Dedicated Reasoning Model (`o3` / `DeepSeek-R1`) → Direct Zero-Shot Prompt (NO Manual CoT!):** Reasoning models already execute trained internal reasoning automatically; adding manual *"think step by step"* can reduce quality and waste tokens. State the goal, rules, and output schema cleanly!
2. **20 Messy Overlapping Categories on `gpt-4o-mini` → Few-Shot (Balanced Edge-Case Examples) + Pydantic `reasoning` Field First:** 3–5 balanced examples clarify subtle category boundaries far better than prose—and putting `reasoning` *before* `category` in Pydantic gives CoT inside structured JSON!
3. **Multi-API Customer Refund Question → ReAct Loop (`Thought → Action → Observation`):** Requires calling live tools (`lookup_refund`, `lookup_payment_logs`) and inspecting observations across steps (`1.2.06` / `Phase 3`).

---

🎉 **Lesson Complete!** Now that you know how Few-Shot examples, CoT reasoning, and ReAct observations grow your prompt size fast, how do you **manage tight context windows across multi-turn chats without hitting token limits, suffering lost-in-the-middle, or blowing up `o3` bills**? Continue to [04 Context-Window Engineering →](04%20Context-Window%20Engineering.md)

</details>
