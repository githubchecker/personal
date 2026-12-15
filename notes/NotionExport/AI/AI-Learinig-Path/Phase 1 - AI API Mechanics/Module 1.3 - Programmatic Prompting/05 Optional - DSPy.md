# $\Huge\color{#0D47A1}{\textsf{05 (Optional) — DSPy: Programming, Not Prompting}}

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%201.3-0288D1?style=for-the-badge&logo=compass&logoColor=white)](../README.md)
[![Priority](https://img.shields.io/badge/Priority-OPTIONAL%20AWARENESS%20(35%25%20JD)-FFB300?style=for-the-badge&logo=star&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Status](https://img.shields.io/badge/Status-Optional%20Reference-757575?style=for-the-badge&logo=book&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 1** · **Module 1.3** · **Lesson 5 of 6 (`[OPTIONAL]`)** · [← Prev: 04 Context-Window Engineering](04%20Context-Window%20Engineering.md) · [Phase 1 Index](../README.md) · [Next: 06 Milestone — Support Ticket Classifier →](06%20Milestone%20-%20Support%20Ticket%20Classifier.md)

> [!NOTE]
> ### 🟡 $\color{#0D47A1}{\textsf{Optional / Architect Awareness (Fast Track vs. Full Track)}}$
> Marked **`[OPTIONAL]`** in the Road Map (~35% of JDs, rarely a coding interview requirement). Knowing **what DSPy is**, its **3 core primitives**, and **when systematic prompt compilation beats hand-tweaking** is plenty for Lead/Architect interviews—skip deep hands-on unless optimizing high-volume prompts at scale!

---

![Stage 0](https://img.shields.io/badge/STAGE%200-CONCEPT%20MAP-0288D1?style=for-the-badge&logo=gitbook&logoColor=white)

## 🗺️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 0 — Concept Map}}$

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The Problem}}$
> Across `01`–`04`, **you** hand-wrote every prompt sentence and hand-picked every few-shot example. That works great for 1–2 prompts—until you swap models (say `GPT-4o` → `Llama 3.1 8B`) or maintain a 5-step RAG/agent pipeline where changing Prompt #2 silently breaks Prompt #4! **DSPy** (from Stanford) flips prompting into **declarative programming**: you declare *what* inputs map to *what* outputs (**Signature**), supply examples + a scoring **metric**, and DSPy's **compiler (teleprompter)** automatically searches for the highest-scoring instructions and few-shot demos!

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{Where It Fits and Why Care as an AI Engineer / Architect}}$
> * $\color{#0288D1}\blacktriangleright$ **$\color{#01579B}{\textsf{Builds on:}}$** `01` (typed output schemas), `03` (Few-Shot + CoT), and `Phase 0.0` (`0.0.5` Train/Val splits).
> * $\color{#00897B}\blacktriangleright$ **$\color{#004D40}{\textsf{Unlocks:}}$** `06 Milestone` (hand-benchmarking prompt variants so you see what DSPy automates!) and `Phase 4.1` (automated Eval metrics!).
> * $\color{#512DA8}\blacktriangleright$ **$\color{#311B92}{\textsf{Why Care:}}$** Whenever an org runs a **high-volume prompt** or wants to **migrate from an expensive frontier model to a smaller open-weight model** without weeks of manual prompt rewriting, DSPy is the systematic tool to mention!

---

![Key Terms](https://img.shields.io/badge/KEY%20TERMS-GLOSSARY-7B1FA2?style=for-the-badge&logo=book&logoColor=white)

## 🔑 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{New Terms (Plain English)}}$

| $\color{#4A148C}\textsf{\textbf{Term}}$ | $\color{#00695C}\textsf{\textbf{One-Line Meaning}}$ |
| :--- | :--- |
| **`dspy.Signature`** | A declarative contract stating a step's typed **inputs → outputs** (no hand-written prompt prose!). |
| **`dspy.Predict` / `ChainOfThought`** | DSPy **modules** that execute a Signature directly (`Predict`) or automatically inject step-by-step reasoning (`ChainOfThought`). |
| $\color{#4A148C}\mathbf{Teleprompter\space (Optimizer)}$ | DSPy's compiler algorithm that tests prompt & example combinations against your data and **metric**. |
| **`BootstrapFewShot`** | Fast teleprompter that runs your pipeline on small training sets (`~10–50` rows) and keeps the best self-generated few-shot demos. |
| **`MIPROv2`** | Advanced teleprompter that jointly optimizes **both** system instruction wording AND few-shot demos (`~100–200+` rows). |

*(Anything unfamiliar? Check the shared [AI Terms — Plain-English Glossary](../../AI%20Terms%20-%20Plain%20English%20Glossary.md).)*

---

![Stage 1](https://img.shields.io/badge/STAGE%201-THE%20SIMPLE%20IDEA-00897B?style=for-the-badge&logo=lightbulb&logoColor=white)

## 🎈 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{Stage 1 — The Simple Idea}}$

### $\large\color{#00838F}\blacktriangleright\space\color{#00695C}{\textsf{Analogy: Writing Assembly by Hand vs. Using a Compiler}}$

Hand-tweaking adjectives in a prompt (*"be VERY concise, NEVER forget..."*) is like hand-tuning assembly instructions—fiddly and breaks the moment you change CPUs (models!). **DSPy is a compiler for prompts**: you write high-level **intent** (`question -> answer`), hand the compiler a **benchmark test suite (`trainset` + `metric`)**, and DSPy compiles the optimal prompt automatically for whichever target LLM you point it at!

```mermaid
flowchart LR
    SIG["📐 1. dspy.Signature<br/>ticket -> department"] --> MOD["⚙️ 2. dspy.ChainOfThought<br/>Runnable Module"]
    DATA["📊 3. Trainset + Metric<br/>(e.g. exact_match)"] --> OPT["🔥 4. Teleprompter<br/>BootstrapFewShot / MIPROv2"]
    MOD --> OPT
    OPT -->|"Tests Variants & Picks Winner"| COMP["✅ 5. Compiled Program<br/>Optimized Prompt + Best Demos<br/>(Save & Deploy!)"]

    style SIG fill:#E1F5FE,stroke:#0288D1,color:#01579B
    style MOD fill:#EDE7F6,stroke:#512DA8,color:#311B92
    style DATA fill:#FFF8E1,stroke:#F57F17,color:#E65100
    style OPT fill:#FFF3E0,stroke:#E65100,stroke-width:2px,color:#BF360C
    style COMP fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
```

> [!IMPORTANT]
> ### $\color{#512DA8}{\textsf{The "Aha!" Insight}}$
> Instead of guessing better prompt wording by vibes, DSPy **optimizes prompts with data and a metric**—and lets you **recompile** the exact same program cleanly whenever you swap `GPT-4o` for `Claude` or `Llama 3`!

---

![Stage 2](https://img.shields.io/badge/STAGE%202-HOW%20IT%20ACTUALLY%20WORKS-E65100?style=for-the-badge&logo=gear&logoColor=white)

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{Stage 2 — How It Actually Works}}$

> [!IMPORTANT]
> ### 🔥 $\color{#00C853}{\textsf{The 80/20 Core Rule (Optional Awareness)}}$
> * $\color{#FFB300}\blacktriangleright$ **Architect Essentials:** Recognizing `Signature`, `Predict` vs. `ChainOfThought`, `BootstrapFewShot` vs. `MIPROv2`, and knowing **when DSPy wins over manual Jinja2 prompting (`02`)**.
> * $\color{#757575}\blacktriangleright$ **Skip Hands-On (Fast Track):** Deep custom DSPy optimizer tuning—revisit only once you have real Phase 4 Eval datasets!

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.1 Core Primitives and Compilation in Code}}$

```python
# pip install dspy
import dspy

dspy.configure(lm=dspy.LM("openai/gpt-4o-mini"))   # Works across LiteLLM providers!

# 1. SIGNATURE: declare typed inputs -> outputs (zero hand-written prompt prose!)
class ClassifyTicket(dspy.Signature):
    """Classify a customer support message into one department."""
    ticket: str = dspy.InputField()
    department: str = dspy.OutputField(desc="One of: billing, technical, account, sales, general")

# 2. MODULE: dspy.Predict (direct) OR dspy.ChainOfThought (auto-adds reasoning!)
classifier = dspy.ChainOfThought(ClassifyTicket)
pred = classifier(ticket="I was charged twice on my Visa card.")
print(pred.reasoning, "->", pred.department)

# 3. COMPILE (Optimize with labelled examples + metric!):
def exact_dept(example, pred, trace=None) -> bool:
    return pred.department.strip().lower() == example.department.lower()

# Option A — Small dataset (~10–50 examples): BootstrapFewShot selects best few-shot demos
# optimizer = dspy.BootstrapFewShot(metric=exact_dept, max_bootstrapped_demos=4)

# Option B — Larger dataset (~100–200+ examples): MIPROv2 tunes BOTH instructions & demos!
# optimizer = dspy.MIPROv2(metric=exact_dept, auto="light")
# compiled_classifier = optimizer.compile(classifier, trainset=train_examples)
# compiled_classifier.save("compiled_classifier.json")   # Save & load cleanly in production!
```

---

### $\large\color{#D84315}\blacktriangleright\space\color{#BF360C}{\textsf{5.2 Choosing a Teleprompter:}}$ `BootstrapFewShot` $\large\color{#BF360C}{\textsf{vs.}}$ `MIPROv2`

| $\color{#4A148C}\textsf{\textbf{Teleprompter}}$ | $\color{#0D47A1}\textsf{\textbf{Dataset Needed}}$ | $\color{#00695C}\textsf{\textbf{What It Optimizes}}$ | $\color{#BF360C}\textsf{\textbf{Compile Cost}}$ | $\color{#1B5E20}\textsf{\textbf{Best Used For}}$ |
| :--- | :---: | :--- | :---: | :--- |
| **`BootstrapFewShot`** | Small (`10–50` rows) | Selects & validates **few-shot demos** | Low | Fast first compilation; quick win over zero-shot! |
| **`MIPROv2`** | Medium–Large (`100–200+`) | Jointly optimizes **instructions + demos** | Medium–High | High-volume production prompts or model migrations (`70B → 8B`). |

---

![Stage 3](https://img.shields.io/badge/STAGE%203-IN%20PRACTICE%20%2F%20WHY%20IT%20MATTERS-1565C0?style=for-the-badge&logo=rocket&logoColor=white)

## 🚀 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{Stage 3 — In Practice / Why It Matters}}$

```diff
- ❌ OVERKILL FOR SIMPLE PROMPTS:
- Setting up DSPy + MIPROv2 for a tiny internal summary prompt with zero labelled data

+ ✅ WHERE DSPY GENUINELY WINS:
+ • High-volume production classifiers / extractors with 100+ labelled Eval examples
+ • Multi-step RAG/agent pipelines where tuning 5 coupled prompts by hand is painful
+ • Migrating from GPT-4o to a cheaper 8B open-weight model (recompile cleanly!)
```

> [!NOTE]
> ### $\color{#0D47A1}{\textsf{What to Defer for Now}}$
> * $\color{#0288D1}\bullet$ **Building your own labelled test set and measuring prompt variants by hand first** → next file (`06 Milestone — Support Ticket Classifier`)
> * $\color{#0288D1}\bullet$ **Designing production Eval metrics (`RAGAS`, `DeepEval`, LLM-as-a-Judge) that DSPy optimizes against** → `Phase 4` (`Module 4.1`)

---

![Errors](https://img.shields.io/badge/DEBUGGING-COMMON%20ERRORS%20%26%20FIXES-C2185B?style=for-the-badge&logo=debug&logoColor=white)

## 🐛 $\Large\color{#880E4F}\blacksquare\space\color{#AD1457}{\textsf{Common Misconceptions and Silent Production Traps}}$

| $\color{#C2185B}\textsf{\textbf{Wrong Mental Model / Silent Trap}}$ | $\color{#BF360C}\textsf{\textbf{Why It Breaks in Production}}$ | $\color{#1B5E20}\textsf{\textbf{The Right View}}$ |
| :--- | :--- | :--- |
| **"DSPy magically improves prompts with zero data!"** | Without labelled examples + a metric, DSPy only uses default generic templates. | DSPy's real power requires **examples + a reliable metric** (`Phase 4.1`). |
| **Broken metric = Reward Hacking (`0.0.4`)** *(Silent Trap!)* | A sloppy metric lets `MIPROv2` optimize a prompt that scores 1.0 on nonsense! | Verify your metric on real edge cases and test on a **held-out validation split (`0.0.5`)**. |
| **`MIPROv2` compile bill surprise** *(Silent Trap!)* | Running `auto="heavy"` on a frontier model fires hundreds of compile calls. | Start with `BootstrapFewShot` or `MIPROv2(auto="light")` on a cheap model! |

---

![Quick Reference](https://img.shields.io/badge/CHEAT%20SHEET-QUICK%20REFERENCE-2E7D32?style=for-the-badge&logo=codeigniter&logoColor=white)

## 📌 $\Large\color{#1B5E20}\blacksquare\space\color{#2E7D32}{\textsf{Quick Reference}}

* $\color{#2E7D32}\bullet$ **3 Primitives:** `dspy.Signature` (in → out) · `dspy.Predict` / `dspy.ChainOfThought` (modules) · `BootstrapFewShot` / `MIPROv2` (teleprompters).
* $\color{#2E7D32}\bullet$ **When DSPy Wins:** High-volume prompts with eval data, multi-step pipelines, or recompiling cleanly for a new model. Skip for simple 1-off prompts!

---

![Stop Check](https://img.shields.io/badge/CHECKPOINT-STOP%20%26%20SELF%20CHECK-D32F2F?style=for-the-badge&logo=stop&logoColor=white)

## 🛑 $\Large\color{#B71C1C}\blacksquare\space\color{#D32F2F}{\textsf{STOP — Self-Check}}$

What does **DSPy** automate compared to hand-writing Jinja2 prompts (`02`–`03`)—and what **two ingredients** must you still supply so `BootstrapFewShot` or `MIPROv2` can actually compile a better prompt?

<details>
<summary><b>🔍 Click to Reveal the Answer</b></summary>

<br/>

* $\color{#2E7D32}\bullet$ **What DSPy automates:** Writing and tuning the actual prompt instructions and selecting the highest-performing few-shot examples—so you declare typed `Signature` contracts instead of hand-tweaking wording.
* $\color{#0288D1}\bullet$ **Two required ingredients:** (1) a **labelled training/validation dataset** of examples, and (2) an automated **evaluation metric** scoring each output—without both, DSPy cannot optimize anything!

---

🎉 **All 5 Module 1.3 Lessons Complete!** Now put structured Pydantic outputs (`01`), versioned templates (`02`), and Zero-Shot vs. Few-Shot vs. CoT benchmarking (`03`) into action: continue to [06 Milestone — Support Ticket Classifier →](06%20Milestone%20-%20Support%20Ticket%20Classifier.md)

</details>