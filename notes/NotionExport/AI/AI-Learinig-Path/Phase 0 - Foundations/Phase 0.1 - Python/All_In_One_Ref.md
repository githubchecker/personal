# $\Huge\color{#0D47A1}{\textsf{Phase 0.1 — Python All-In-One Revision Guide}}$

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Curriculum](https://img.shields.io/badge/Roadmap-Phase%200.1-0288D1?style=for-the-badge&logo=compass&logoColor=white)](README.md)
[![Priority](https://img.shields.io/badge/Priority-MUST%20KNOW-D32F2F?style=for-the-badge&logo=target&logoColor=white)](../../AI%20Engineer%20Architect%20Road%20Map.md)
[![Format](https://img.shields.io/badge/Format-Executive%20Cheat%20Sheet-2E7D32?style=for-the-badge&logo=quicklook&logoColor=white)](#)

> $\color{#546E7A}\mathbf{Navigation:}$ **Phase 0** · **Module 0.1** · **All-In-One Fast Revision Reference** · [Phase 0.1 — Python Index](README.md)

---

### 📑 Fast Revision Chapter Directory

| 🔹 Part 1: Core Fundamentals | 🔸 Part 2: Functions & Control | 🧱 Part 3: OOP Architecture | 🚀 Part 4: Advanced & AI Ops |
| :--- | :--- | :--- | :--- |
| • [01 — Setup & How Runs](#chapter-01)<br>• [02 — Variables & Types](#chapter-02)<br>• [03 — Strings In Depth](#chapter-03)<br>• [04 — Lists & Tuples](#chapter-04) | • [05 — Dictionaries & Sets](#chapter-05)<br>• [06 — Control Flow](#chapter-06)<br>• [07 — Functions](#chapter-07)<br>• [08 — Comprehensions](#chapter-08)<br>• [09 — Decorators](#chapter-09)<br>• [10 — Error Handling](#chapter-10)<br>• [11 — Modules & Files](#chapter-11) | • [12.1 — Object Lifecycle](#chapter-12-1)<br>• [12.2 — Inheritance](#chapter-12-2)<br>• [12.3 — Dunder Methods](#chapter-12-3)<br>• [12.4 — Properties](#chapter-12-4)<br>• [12.5 — Method Types](#chapter-12-5)<br>• [12.6 — Advanced Types](#chapter-12-6) | • [13 — Built-in Functions](#chapter-13)<br>• [14 — Advanced Python](#chapter-14)<br>• [15 — Production Essentials](#chapter-15)<br>• [22 — Type Hints & Pydantic](#chapter-22)<br>• [23 — Concurrency](#chapter-23)<br>• [24 — AI Essentials: NumPy](#chapter-24)<br>• [25 — Milestone CLI Tool](#chapter-25) |

---

<a id="chapter-01"></a>

## 📘 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{01 — How Python Runs and Setup}}$

* **Execution Pipeline:**
  * **Source Code:** Reads human-readable `.py` source files.
  * **Bytecode Compilation:** Compiles to portable bytecode (cached as `.pyc` inside `__pycache__`).
  * **PVM Execution:** The **Python Virtual Machine** executes bytecode instructions directly on CPU/RAM.

* **PATH & Verification:**
  * The OS searches directories listed in the `PATH` environment variable to locate `python.exe`.
  * Always ensure `Add python.exe to PATH` was checked during Windows installation.
  ```powershell
  python --version   # or 'py --version' on Windows
  ```

* **REPL vs. Script Execution:**
  * **Interactive REPL (`>>>`):** Run `python` alone for an immediate scratchpad; exit with `exit()` or `Ctrl+Z` + Enter.
  * **Script Mode:** Run `python main.py` to execute complete script files.

* **Virtual Environments (`venv`):**
  * **Dependency Isolation:** Isolates third-party packages into a local `site-packages` directory, preventing version collisions.
  * **Mechanism:** Creates lightweight binary stubs + `pyvenv.cfg` pointing to base Python.
  * **Activation:** Temporarily prepends `.venv\Scripts` to the active terminal's `PATH`.

* **Core `venv` Lifecycle:**
  ```powershell
  python -m venv .venv                 # Create environment (-m runs stdlib module as script)
  .\.venv\Scripts\Activate.ps1         # Activate (PowerShell) | CMD: activate.bat | Unix: source .venv/bin/activate
  python -c "import sys; print(sys.prefix)"  # Verify active venv path
  deactivate                           # Exit environment
  ```
  * **PowerShell Execution Policy Trap:** If `Activate.ps1` raises `PSSecurityException`, run once:
    ```powershell
    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
    ```

* **Package Management (`pip`):**
  * Always install packages only while `(.venv)` is active.
  * Export and reinstall dependencies using `requirements.txt`:
  ```powershell
  python -m pip install --upgrade pip
  pip install requests                 # Installs into .venv/Lib/site-packages
  pip freeze > requirements.txt        # Export pinned versions
  pip install -r requirements.txt      # Reproduce environment on another machine
  ```

* **Git Hygiene:**
  * **Always Commit:** `requirements.txt`.
  * **Never Commit:** `.venv/` or cached bytecode:
  ```gitignore
  .venv/
  __pycache__/
  *.pyc
  ```

* **IDE & Syntax Rules:**
  * **VS Code Interpreter:** `Ctrl+Shift+P` $\to$ `Python: Select Interpreter` $\to$ pick `.venv\Scripts\python.exe`.
  * **Code Blocks:** Defined strictly by **4 spaces of indentation** (no curly braces `{}`). Comments start with `#`.
  * **Tooling Ecosystem:** `venv` (standard library default), `uv` (ultra-fast Rust replacement), `conda` (for non-Python C/CUDA system binaries).

---

<a id="chapter-02"></a>

## 📗 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{02 — Variables, Types and Operators}}$

* **Dynamic Typing & Memory Model:**
  * **Name-Binding Model:** Variables are untyped names pointing to typed objects in heap memory.
  * **Reassignment:** Assigning a new value moves the pointer to a new memory address.

* **Naming Conventions & Constants:**
  * **Variables:** Use `snake_case` (e.g., `model_name`, `token_count`).
  * **Constants:** Use `ALL_CAPS` by convention (e.g., `MAX_RETRIES = 3`); Python has no native `const` keyword.
  * **Identifier Rules:** Case-sensitive; must start with a letter or `_`; reserved keywords cannot be used.

* **Shorthand Assignments:**
  ```python
  a, b = 10, 20     # Multiple assignment
  a, b = b, a       # Atomic swap without temporary variable
  x = y = z = 0     # Chained assignment (safe for immutables)
  x += 1; x *= 2    # Augmented assignment
  ```
  * **Chained Mutable Trap:** `a = b = []` points both variables to the *exact same* list in memory. Always initialize mutables separately: `a, b = [], []`.

* **Core Built-in Types:**
  * **`int`:** Arbitrary-precision integer (never overflows memory).
  * **`float`:** 64-bit IEEE 754 floating-point number.
  * **`str`:** Immutable sequence of Unicode characters.
  * **`bool`:** Subclass of `int` (`True == 1`, `False == 0`).
  * **`NoneType`:** The `None` singleton representing the absence of a value (distinct from `0`, `False`, `""`).

* **Type Inspection & Casting:**
  * **Type Checking:** Prefer `isinstance(x, int)` over `type(x) == int` (respects subclass inheritance).
  * **Explicit Conversion:** `int()`, `float()`, `str()`, `bool()`. Python performs **no implicit type coercion** (`"3" + 5` raises `TypeError`).
  * **Float String Cast Trap:** `int("42.8")` raises `ValueError`. Cast decimal strings via float: `int(float("42.8"))`.

* **Operators & Short-Circuit Evaluation:**
  * **Division (`/` vs `//`):** `/` **always returns a float** (e.g. `9 / 3 -> 3.0`); `//` performs floor division (drops remainder: `9 // 3 -> 3`).
  * **Modulo & Exponent:** `%` calculates remainder; `**` computes powers (`2 ** 8 -> 256`).
  * **Short-Circuit Evaluation:** `A and B` skips `B` if `A` is falsy; `A or B` skips `B` if `A` is truthy (ideal for safe guards: `if client is not None and client.ready():`).

* **Float Precision & Comparison:**
  * **Binary Rounding Trap:** `0.1 + 0.2 == 0.3` evaluates to `False` (`0.30000000000000004`).
  * **Tolerance Comparison:**
  ```python
  import math
  abs(a - b) < 1e-9                               # abs() prevents negative-diff false positives
  math.isclose(a, b, rel_tol=1e-9, abs_tol=1e-12) # Preferred stdlib approach
  ```

* **Identity (`is`) vs. Equality (`==`):**
  * **`==`:** Compares **values** (do these objects hold equivalent data?).
  * **`is`:** Compares **memory address** identity (`id(a) == id(b)`).
  * **Singleton Rule:** Always check `None` using `is None` / `is not None` (PEP 8).
  * **Integer Caching Trap:** Python caches small integers (`-5` to `256`). Never rely on `is` for numerical comparison.
  ```python
  a, b = [1, 2], [1, 2]; c = a
  a == b  # True  (same content)
  a is b  # False (different objects)
  c is a  # True  (same object)
  ```

* **Truthiness & Falsy Values:**
  * **All Falsy Objects:** `False`, `None`, numeric zeros (`0`, `0.0`), empty collections (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`).
  * **Truthy Objects:** Everything else (including non-empty strings `"0"`, `"False"`, `" "`, and non-empty collections `[0]`, `{"k": False}`).

---

<a id="chapter-03"></a>

## 📙 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{03 — Strings In Depth}}$

* **Immutability & Memory Behavior:**
  * **No In-Place Mutation:** Strings cannot be changed in place (`s[0] = "x"` raises `TypeError`).
  * **New Allocations:** Any string operation or method returns a brand-new string object.
  ```python
  s = "hello"
  # s[0] = "H"                              # TypeError: 'str' object does not support item assignment
  s = "H" + s[1:]                          # Idiomatic replacement -> 'Hello' (new object)
  ```

* **Literals & Escaping:**
  * **Quotes:** Single `'...'` and double `"..."` quotes are completely identical.
  * **Multi-line Strings:** Triple quotes (`'''` or `"""`) span multiple lines (preserves newlines and indentation; ideal for prompt templates and docstrings).
  * **Raw Strings (`r"..."`):** Treats backslashes literally (prevents escape interpretation; mandatory for regex and Windows file paths).
  ```python
  path = r"C:\Users\notes\data.txt"       # Backslashes treated literally
  multiline = """Prompt:
  Summarize this text."""
  ```

* **Indexing & Slicing (`s[start:stop:step]`):**
  * **Indices:** 0-based forward (`0` to `len-1`), negative from end (`-1` to `-len`).
  * **Interval:** Half-open interval `[start, stop)` (`start` included, `stop` excluded).
  * **Boundary Safety:** Index out-of-range raises `IndexError`; **slicing never raises `IndexError`** (safely clips to boundaries).
  ```python
  s = "Python"
  s[0], s[-1], s[1:4], s[:2], s[2:], s[::2], s[::-1]  # 'P', 'n', 'yth', 'Py', 'thon', 'Pto', 'nohtyP'
  s[50:100]                                # '' (safe; no IndexError)
  ```

* **Categorized String Methods:**
  * **`.strip()`:** Trims leading and trailing whitespace, tabs, and newlines.
  * **`.split(sep)`:** Splits string into a `list` of tokens (e.g., `s.split(",")`).
  * **`sep.join(iterable)`:** Glues strings together (**$O(N)$ fast single allocation**).
  * **`.replace(old, new)`:** Replaces all occurrences with a new substring.
  * **`.startswith(pre)` / `.endswith(suf)`:** Safe prefix/suffix boolean check.
  * **Lookup Miss Trap:** `.find(sub)` returns `-1` on miss; `.index(sub)` raises `ValueError`.

* **Loop Concatenation Performance:**
  * **The `+=` Trap:** Repeatedly concatenating strings in a loop with `+=` creates $O(N^2)$ memory copying overhead.
  * **The `join()` Idiom:** Collect chunks in a list and call `''.join(chunks)` for $O(N)$ single-pass memory allocation.
  ```python
  pieces = [f"chunk_{i}" for i in range(1000)]
  text = "".join(pieces)                   # O(N) — optimal performance
  ```

* **f-strings (`f"..."`):**
  * Evaluates expressions inline and formats values with specifiers (`:spec`):
  ```python
  name, val, pct = "Ada", 42.6789, 0.85
  f"{name} score: {val:.2f}"               # 'Ada score: 42.68' (2 decimal places)
  f"{pct:.1%}"                             # '85.0%' (percentage)
  f"{val=}"                                # 'val=42.6789' (debug shorthand, Python 3.8+)
  f"{1000000:_}"                           # '1_000_000' (thousands separator)
  f"{'Title':^20}"                         # '       Title        ' (centered in 20 chars)
  f"Price: {val:.2f} | Pct: {pct:.0%}"     # compound format
  ```
  * **Key Specifiers:** `.Nf` (N decimals), `.N%` (percent), `_` or `,` (thousands separator), `^` (center), `<` (left), `>` (right).
  * **Literal Braces Trap:** Escape curly braces by doubling them: `f"{{key}}"` $\to$ `'{key}'`.

---

<a id="chapter-04"></a>

## 🗂️ $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{04 — Lists and Tuples}}$

* **Lists vs. Tuples (Core Contrast):**
  * **`list` (`[...]`):** Mutable dynamic array; resizeable; supports in-place modifications.
  * **`tuple` (`(...)`):** Immutable fixed sequence; ~20% less memory; **hashable** (usable as dictionary keys / set members).
  * **Shared Features:** 0-based & negative indexing, `len()`, `in` membership, mixed types, and nesting.
  * **Single-Element Tuple Trap:** `(42)` is just `int 42`. A trailing comma `(42,)` is **mandatory** to form a 1-tuple!
  ```python
  fruits = ["apple", "banana", "cherry"]
  nested = [[1, 2], [3, 4]]              # nested[1][0] -> 3
  point = (3, 4)                         # point[0] = 9 -> TypeError (immutable)
  single = (42,)                         # trailing comma mandatory
  ```

* **Slicing (`seq[start:stop:step]`):**
  * **Half-Open Interval:** `[start, stop)` (`length = stop - start`; `seq[:k] + seq[k:] == seq`).
  * **Shallow Copy:** Slicing always returns a **new** shallow copy.
  * **Boundary Safety:** Slicing safely clips out-of-bounds indices without raising `IndexError`.
  * **Negative Step Trap:** With negative step (`step < 0`), `start` must be greater than `stop`, otherwise Python returns an empty list `[]`.
  ```python
  d = ["A", "B", "C", "D", "E", "F"]
  d[:3], d[2:], d[-2:], d[:-2]           # ['A','B','C'], ['C','D','E','F'], ['E','F'], ['A','B','C','D']
  d[::2], d[::-1], d[4:1:-1]             # ['A','C','E'], reversed copy, ['E','D','C']
  d[1:4:-1], d[50:100]                   # [], [] (directional mismatch / out-of-bounds clipped safely)
  HEAD = slice(0, 3); d[HEAD]            # reusable slice() object -> ['A', 'B', 'C']
  ```

* **Mutable Slice Assignment (Lists Only):**
  * Modify, expand, shrink, insert, or clear segments in place while preserving the list's object `id()`.
  * **Extended Slice Trap:** Extended slices (`step != 1`) require an **exact length match** on replacement (`ValueError` otherwise).
  ```python
  a = ["a", "b", "c", "d"]
  a[1:3] = [20, 30, 40]                  # expands segment in place -> ['a', 20, 30, 40, 'd']
  a[1:4] = []                            # shrinks list -> ['a', 'd']
  ```

* **In-Place Mutation vs. New Copies:**
  * **`.sort()` vs `sorted()`:** `.sort()` mutates list in place ($O(N \log N)$, returns `None`); `sorted()` returns a **new** sorted list (works on any iterable).
  * **`.reverse()` vs `reversed()`:** `.reverse()` mutates in place (returns `None`); `reversed()` returns a lazy reverse iterator.
  * **The `None` Assignment Trap:** Writing `nums = nums.sort()` overwrites your list with `None`!

* **Core List Methods & Complexity:**
  * **`.append(x)`:** Appends item to end (**$O(1)$ amortized**).
  * **`.extend(iterable)`:** Appends all items from iterable (**$O(K)$**).
  * **`.pop()`:** Removes and returns last element (**$O(1)$**).
  * **Front Manipulation Trap:** `.insert(0, x)` and `.pop(0)` force shifting all $N$ elements in memory (**$O(N)$ penalty**). Use `collections.deque` for $O(1)$ front operations!

* **Shallow vs. Deep Copies:**
  * **Shallow Copy (`list.copy()`, `lst[:]`, `list(lst)`):** Duplicates the outer container, but nested mutable objects remain shared pointers.
  * **Deep Copy (`copy.deepcopy(lst)`):** Recursively clones all nested objects in memory, ensuring total isolation.
  ```python
  import copy
  orig = [[1, 2], [3, 4]]
  shallow = orig.copy(); shallow[0].append(99)  # mutates BOTH orig and shallow!
  deep = copy.deepcopy(orig); deep[0].append(100) # mutates ONLY deep
  ```

* **Sequence Unpacking & Star Operator (`*`):**
  * Unpack collections directly into variables; variable count must match length exactly.
  * Use `*rest` to gather remaining items into a list:
  ```python
  first, *middle, last = [10, 20, 30, 40, 50]
  # first=10, middle=[20, 30, 40], last=50
  ```

---

<a id="chapter-05"></a>

## 🗃️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{05 — Dictionaries and Sets}}$

* **Dictionaries (`dict`) & Key Hashability:**
  * **Core Model:** Average $O(1)$ hash table mapping `key: value` pairs.
  * **Value Flexibility:** Values can be any Python object (strings, numbers, lists, functions, nested dicts).
  * **Key Requirements:** Keys **must be immutable and hashable** (`str`, `int`, `float`, `tuple`, `frozenset`).
  * **Unhashable Key Trap:** Mutable types (`list`, `dict`, `set`) cannot be keys (`TypeError: unhashable type`).
  ```python
  d = {"name": "Ada", "age": 36}
  # d[[1, 2]] = "bad"                      # TypeError: unhashable type: 'list'
  ```

* **Safe Lookups & Nested Traversal:**
  * **Direct Lookup:** `d[k]` returns value; raises `KeyError` if key is missing.
  * **Safe Lookup:** `d.get(k, default)` returns fallback without mutating the dictionary.
  * **Nested `None` Trap:** `d.get("profile", {}).get("font")` crashes with `AttributeError` if `"profile"` exists with value `None`. Guard with `(d.get("profile") or {}).get("font")`.
  ```python
  user = {"name": "Bo", "profile": None}
  user.get("email", "n/a")                 # 'n/a' (safe fallback; user unchanged)
  (user.get("profile") or {}).get("font", "Inter")  # 'Inter' (safe even when value is None)
  ```

* **Mutating, Merging & `setdefault()`:**
  * **Add/Overwrite:** `d[k] = v`
  * **Deletion:** `del d[k]` (raises `KeyError` if missing).
  * **Safe Pop:** `d.pop(k, default)` removes key and returns value safely.
  * **LIFO Pop:** `d.popitem()` removes and returns the last inserted `(key, value)` pair.
  * **Dictionary Union (Python 3.9+):** `d1 | d2` creates a **new** dict (right-hand operand wins on conflict); `d1 |= d2` mutates in place.
  * **`.get()` vs. `.setdefault()`:** `.get()` is read-only; `d.setdefault(k, default)` **inserts** `d[k] = default` if missing and returns it.
  ```python
  cfg = {"model": "gpt-4o", "temp": 0.7} | {"temp": 0.2}  # {'model': 'gpt-4o', 'temp': 0.2}
  temp = cfg.pop("temp", 0.0)             # returns 0.2, removes key
  cfg.setdefault("timeout", 30)           # inserts 'timeout': 30
  ```

* **Dynamic Views & Iteration:**
  * **Membership:** `k in d` checks **keys** in $O(1)$ time; `v in d.values()` checks values in $O(N)$ time.
  * **Looping:** `for k, v in d.items():` unpacks keys and values simultaneously.
  * **Mutation During Iteration Trap:** Adding or deleting keys while iterating over `d` or `d.keys()` raises `RuntimeError: dictionary changed size during iteration`. Always iterate over a copy: `for k in list(d):`.

* **Sets (`set`) & Fast Lookups:**
  * **Core Model:** Unordered collection of unique, hashable items. Backed by hash table ($O(1)$ membership `in`).
  * **Literal vs. Dict:** `{1, 2}` creates a set, but `{}` creates an **empty dictionary**. Use `set()` for an empty set.
  * **Set Algebra:** Union `s1 | s2`, Intersection `s1 & s2`, Difference `s1 - s2`, Symmetric Difference `s1 ^ s2`.
  * **`frozenset`:** Immutable, hashable set (usable as dictionary keys or nested set elements).
  ```python
  seen = {"doc1", "doc2"}
  seen.add("doc3"); seen.discard("ghost") # discard never raises KeyError
  active, admin = {"u1", "u2"}, {"u2", "u3"}
  active & admin                          # {'u2'} (intersection)
  active - admin                          # {'u1'} (difference)
  ```

---

<a id="chapter-06"></a>

## 🔀 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{06 — Control Flow}}$

* **`if / elif / else` Branching:**
  * **Indentation:** 4 spaces strictly define blocks.
  * **Chained Comparisons:** Supports natural mathematical chaining: `18 <= age < 65`.
  * **Float Equality:** Always compare floats using `math.isclose()` instead of `==`.
  ```python
  import math
  age, val = 25, 0.1 + 0.2
  if 18 <= age < 65 and math.isclose(val, 0.3):
      grade = "Pass"
  ```

* **Truth Value Testing Protocol (`bool(obj)`):**
  * **Evaluation Order:** Calls `obj.__bool__()` $\to$ falls back to `len(obj) != 0` via `__len__()` $\to$ defaults to `True`.
  * **PEP 8 Idiom:** Prefer `if not items:` over `if len(items) == 0:`; prefer `if is_active:` over `if is_active == True:`.
  * **All Falsy Objects:** `False`, `None`, numeric zeros (`0`, `0.0`), empty collections (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`).
  * **Trap 1 (String Literals):** `"0"` and `"False"` are non-empty strings and evaluate to `True`!
  * **Trap 2 (Whitespace):** `"   "` evaluates to `True` — always use `.strip()` first.
  * **Trap 3 (Non-Empty Containers):** `[None]`, `[0]`, and `{"k": False}` contain items and evaluate to `True`.
  * **Trap 4 (Negative Numbers):** `-1` and `-0.5` are truthy numbers.
  * **Trap 5 (Optional Parameter Bug):** `temp = temperature or 0.7` silently clobbers valid `0.0` — always check `if temperature is not None:`.

* **Conditional Expression (Ternary):**
  * **Syntax:** `val = true_expr if condition else false_expr`
  * Evaluates lazily (only executes the branch that matches).
  ```python
  status = "valid" if score >= 0.8 else "flagged"
  ```

* **`for` Loops & Iteration Helpers:**
  * Iterates over any iterable object (lists, strings, dicts, generators).
  * **`range(start, stop, step)`:** Half-open interval `[start, stop)` generated lazily in $O(1)$ memory.
  * **`enumerate(seq, start=0)`:** Yields `(index, item)` pairs (eliminates manual counter variables).
  * **`zip(*iterables, strict=True)`:** Pairs elements across multiple sequences; `strict=True` raises `ValueError` if lengths differ.
  ```python
  models = ["gpt-4o", "claude-3-5"]
  costs = [0.005, 0.003]
  for i, (m, c) in enumerate(zip(models, costs, strict=True), start=1):
      print(f"#{i}: {m} costs {c}")
  ```

* **`while` Loops & Loop Control:**
  * **`break`:** Terminates the innermost loop immediately.
  * **`continue`:** Skips the rest of current iteration and jumps to the next cycle.
  * **Loop `else` Clause:** Executes **only if the loop completed naturally** (did not encounter a `break`).

* **Structural Pattern Matching (`match / case`, Python 3.10+):**
  * Matches data structures by shape and binds variables directly.
  * Supports literal values, wildcard `_`, capture variables, sequence destructuring, and `if` guard clauses.
  ```python
  event = {"type": "token", "count": 150}
  match event:
      case {"type": "token", "count": c} if c > 100:
          print(f"High token usage: {c}")
      case {"type": "error", "msg": m}:
          print(f"Error: {m}")
      case _:
          print("Unknown event")
  ```

---

<a id="chapter-07"></a>

## ⚙️ $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{07 — Functions}}$

* **Function Anatomy & Guard Clauses:**
  * **Parameters vs Arguments:** Parameters are variable names in `def`; arguments are real values passed at call-site.
  * **Return Packing:** Comma-separated returns (`return a, b`) automatically pack into an immutable `tuple`.
  * **Implicit None:** Omitting `return` implicitly returns `None`.
  * **Early Guard Clauses:** Place early return checks at the top of functions to eliminate deep nesting.
  ```python
  def calculate_metrics(tokens: int, duration: float) -> tuple[float, float]:
      if duration <= 0:
          return 0.0, 0.0                   # Early guard clause
      return tokens / duration, tokens * 0.00002
  tps, cost = calculate_metrics(500, 2.5)   # Unpacks into variables
  ```

* **Positional vs. Keyword Arguments:**
  * **Positional:** Aligns by left-to-right order.
  * **Keyword:** Aligns by argument name (`key=val`); order does not matter.
  * **Call-Site Order Rule:** In mixed calls, all positional arguments **must precede** keyword arguments!

* **Default Parameter Rules & The Mutable Default Trap:**
  * **Defaults at the End:** Parameters with default values must follow non-default parameters (`def f(a, b=10):`).
  * **The Mutable Default Trap:** Default arguments are evaluated **once at function definition time**, not at each call! Never use mutable objects (`[]`, `{}`) as defaults.
  * **The `None` Sentinel Pattern:** Use `None` as the default and initialize inside:
  ```python
  # 🚫 BAD: Mutable default is shared across every call!
  # def add_item(item, items=[]): ...

  # ✅ GOOD: Fresh instance initialized per call
  def add_item(item: str, items: list[str] | None = None) -> list[str]:
      if items is None:
          items = []
      items.append(item)
      return items
  ```

* **Variable Arguments (`*args` and `**kwargs`):**
  * **`*args`:** Gathers excess positional arguments into an immutable `tuple`.
  * **`**kwargs`:** Gathers excess keyword arguments into a standard `dict`.
  * **Signature Parameter Order:** `(positional, *args, keyword_only, **kwargs)`.
  ```python
  def make_api_call(endpoint: str, *args, retries: int = 3, **kwargs):
      # args is a tuple; kwargs is a dict
      return f"Calling {endpoint} with retries={retries}"
  ```

* **Keyword-Only (`*`) & Positional-Only (`/`) Enforcement:**
  * **Positional-Only (`/`):** Arguments before `/` cannot be called by keyword name.
  * **Keyword-Only (`*`):** Arguments after `*` cannot be called positionally; **must** pass `name=val`.
  ```python
  def configure_model(provider: str, /, model: str, *, temperature: float = 0.7):
      # provider is positional-only; temperature is keyword-only
      pass
  configure_model("openai", "gpt-4o", temperature=0.2) # Valid
  ```

* **Unpacking at Call Time (`*` and `**`):**
  * `*list` unpacks elements as positional arguments.
  * `**dict` unpacks key-value pairs as keyword arguments.
  ```python
  params = {"model": "gpt-4o", "temperature": 0.5}
  configure_model("openai", **params)
  ```

* **Lambda Functions & Scope:**
  * **Syntax:** `lambda args: single_expression` (anonymous inline function).
  * **Best Used For:** Short sorting key extractors: `sorted(docs, key=lambda d: d["score"])`.

---

<a id="chapter-08"></a>

## ⚡ $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{08 — Comprehensions and Generators}}$

* **List Comprehensions — Anatomy & Performance:**
  * **Syntax:** `[expr for x in iterable if condition]`
  * **Speed:** Significantly faster than manual `for` loops + `.append()` due to dedicated `LIST_APPEND` bytecode in CPython.
  * **Execution Pipeline:** `for` pulls item $\to$ `if` filters (if `False`, skipped) $\to$ `expr` evaluates and appends.
  ```python
  scores = [45, 82, 91]
  passing = [s + 5 for s in scores if s >= 60]             # [87, 96]
  clean = [p.strip().upper() for p in ["  hi ", " "] if p.strip()]  # ['HI']
  ```

* **The Two Faces of `if` (Filter vs. Transform):**
  * **Trailing `if` (Filter):** Selects which items are kept; alters output list length.
  * **Leading `x if c else y` (Transform):** Replaces values; preserves output list length.
  ```python
  # Leading ternary (transform every item):
  labels = ["Pass" if s >= 60 else "Fail" for s in [55, 75]] # ['Fail', 'Pass']
  ```

* **Dictionary & Set Comprehensions:**
  * **Dict Comprehension:** `{k_expr: v_expr for x in iterable if cond}`
  * **Set Comprehension:** `{expr for x in iterable if cond}` (automatically deduplicates).
  ```python
  doc_lengths = {d["id"]: len(d["text"]) for d in docs if d.get("text")}
  unique_domains = {email.split("@")[1] for email in email_list}
  ```

* **Generator Expressions (`(expr for x in seq)`):**
  * **Lazy Evaluation:** Produces items one at a time on demand; requires **$O(1)$ memory**.
  * **Immediate Reduction:** Feed generator expressions directly into built-ins like `sum()`, `any()`, `all()`, `max()`.
  ```python
  total_tokens = sum(len(doc["text"]) for doc in huge_dataset) # Streams in O(1) RAM!
  ```

* **Generator Functions (`yield`):**
  * Any function containing `yield` returns a generator iterator object.
  * When paused at `yield`, state and local variables are preserved on the heap.
  * **Exhaustion:** Once a generator finishes, it raises `StopIteration`. It cannot be rewound; create a fresh generator to re-iterate.
  ```python
  def stream_batches(data: list, batch_size: int):
      for i in range(0, len(data), batch_size):
          yield data[i:i + batch_size]  # Pauses execution and yields chunk
  ```

---

<a id="chapter-09"></a>

## 🎨 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{09 — Decorators and Closures}}$

* **First-Class Functions:**
  * **Core Concept:** Functions are ordinary first-class objects in Python — you can assign them to variables, store them in lists/dicts, pass them as arguments, or return them from other functions.
  * **Call vs. Reference Trap:** `yell = shout` assigns a reference to the function object; `yell = shout()` executes the function immediately and assigns its return value.
  ```python
  def shout(t): return t.upper()
  yell = shout                             # reference, no ()
  def apply(fn, val): return fn(val)
  apply(yell, "hi")                        # 'HI'
  ```

* **Closures & State Retention:**
  * **Definition:** An inner function that retains access to variables from its enclosing lexical scope even after the outer function's execution frame has exited.
  * **Heap Retention:** The closed-over variables are stored in heap memory cells and can be inspected via `fn.__closure__`.
  ```python
  def make_mult(factor):
      def mult(x): return x * factor       # closes over 'factor'
      return mult
  double, triple = make_mult(2), make_mult(3)
  double(10), triple(10)                   # 20, 30
  ```

* **Mutating Enclosing State (`nonlocal`):**
  * **Read Access:** Reading enclosing outer variables from an inner function is automatic.
  * **Rebinding Trap (`nonlocal`):** Reassigning or mutating enclosing variables (`+=`, `=`) without `nonlocal` causes Python to treat the variable as local, triggering `UnboundLocalError`.
  * **Fix:** Declare `nonlocal var_name` at the start of the inner function to rebind the variable in the outer scope.
  ```python
  def make_counter():
      calls = 0
      def inc():
          nonlocal calls; calls += 1; return calls
      return inc
  c = make_counter(); c(), c()             # 1, 2
  ```

* **Decorators (`@name`) & Execution Timing:**
  * **Syntax Sugar:** A decorator is a callable that takes a function and returns a new wrapped function. `@logged` above `def add(...)` is syntax sugar for `add = logged(add)`.
  * **Execution Timing Rule:** The outer decorator function runs **once** at definition/import time; the inner `wrapper` executes on **every single call**. Put per-invocation logic inside `wrapper`.
  * **Signature Forwarding:** Always accept `*args, **kwargs` in `wrapper` and forward them with `func(*args, **kwargs)` to make the decorator universal.
  * **Metadata Loss Trap (`@functools.wraps`):** Without `@functools.wraps(func)`, `add.__name__` becomes `'wrapper'` and docstrings are wiped. This breaks FastAPI routes, debuggers, and LLM `@tool` schema extractors.
  ```python
  import functools
  def logged(func):
      @functools.wraps(func)               # preserves func.__name__ & func.__doc__
      def wrapper(*args, **kwargs):
          res = func(*args, **kwargs)      # runs on EVERY call
          return res
      return wrapper                       # runs ONCE at definition time

  @logged
  def add(a, b): return a + b
  add(2, 3), add.__name__                  # 5, 'add' (would be 'wrapper' without @wraps)
  ```

* **Parametrized Decorators & Caching:**
  * **3-Layer Decorator Factory:** When a decorator takes arguments (`@repeat(3)`), use a 3-tier factory: (1) outer function takes config $\to$ (2) middle function takes target function $\to$ (3) inner `wrapper` runs per call.
  * **Memoization (`@functools.lru_cache`):** Built-in decorator that caches deterministic function outputs in memory based on arguments (`maxsize=128`).
  * **Class-Based Decorators:** Classes implementing `__call__` can also serve as stateful decorators.
  ```python
  def repeat(n: int):                      # 1. Config factory
      def decorator(func):                 # 2. Decorator
          @functools.wraps(func)
          def wrapper(*args, **kwargs):    # 3. Per-call wrapper
              return [func(*args, **kwargs) for _ in range(n)]
          return wrapper
      return decorator

  @repeat(3)
  def ping(): return "ok"
  ping()                                   # ['ok', 'ok', 'ok']
  ```

---

<a id="chapter-10"></a>

## 🛡️ $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{10 — Error Handling}}$

* **Exception Hierarchy & Traps:**
  * **Root Class:** All exceptions inherit from `BaseException`.
  * **System vs. Application Exceptions:** `SystemExit`, `KeyboardInterrupt` (`Ctrl+C`), and `GeneratorExit` inherit directly from `BaseException`. Normal application exceptions inherit from `Exception` (`ValueError`, `TypeError`, `LookupError` $\to$ `KeyError`/`IndexError`, `OSError` $\to$ `FileNotFoundError`/`TimeoutError`).
  * **Bare `except:` Trap:** Never write bare `except:` or catch `BaseException` — it intercepts `Ctrl+C` and `sys.exit()`, making runaway scripts unkillable.
  * **Silent Pass Trap:** Never write `except Exception: pass` — swallowing errors hides critical bugs and corrupts program state silently.
  * **Narrow Scope:** Keep `try` blocks as narrow as possible (1–2 lines) so you know exactly which line raised the exception.
  ```python
  try:
      val = int("abc")
  except (ValueError, TypeError) as err:     # catch specific error(s) in a tuple
      print(f"Bad input: {err}")
  ```

* **The 4-Part Structure (`try / except / else / finally`):**
  * **`try`:** Wraps the guarded operation that might raise an error.
  * **`except`:** Executes only if a matching exception is raised in `try`.
  * **`else`:** Executes **only if `try` completed with zero exceptions**. Keeps follow-up code out of `try` so bugs in post-processing aren't caught by `except`.
  * **`finally`:** **Always executes** under all circumstances — success, handled error, unhandled error, and **immediately before any `return` statement**. Essential for guaranteed resource cleanup.
  ```python
  def parse(raw: str) -> dict:
      try:
          data = json.loads(raw)
      except json.JSONDecodeError:
          return {}
      else:
          return data                        # runs only on zero exceptions
      finally:
          print("Audit logged")              # ALWAYS runs BEFORE return hands control back
  ```

* **Raising & Re-raising (`raise`):**
  * **Explicit Invariant Enforcement:** Raise standard built-in exceptions (`ValueError`, `TypeError`) deliberately when preconditions fail.
  * **Re-raising:** A bare `raise` inside an `except` block re-raises the active exception upward after logging or intermediate handling, preserving the original traceback.
  ```python
  def set_temp(t: float) -> float:
      if not (0.0 <= t <= 2.0):
          raise ValueError(f"Temp must be 0..2, got {t}")
      return t

  try: set_temp(3.0)
  except ValueError as err:
      print(f"[AUDIT] {err}")
      raise                                  # propagates original ValueError + traceback
  ```

* **Exception Chaining (`raise ... from err`):**
  * **Wrapping Low-Level Errors:** Translate low-level library errors (e.g., `json.JSONDecodeError`) into domain exceptions (`ConfigError`) while preserving the root cause in the traceback (`The above exception was the direct cause...`).
  * **Suppressing Context:** Use `raise NewError() from None` if you intentionally want to hide internal implementation details and raw stack traces from callers.
  ```python
  class ConfigError(Exception): pass
  try:
      json.loads("{bad")
  except json.JSONDecodeError as err:
      raise ConfigError("Invalid agent config") from err  # chains original traceback
  ```

* **Custom Exceptions & Domain Hierarchies:**
  * **Inherit from `Exception`:** Always subclass `Exception` (never `BaseException`).
  * **Custom Attributes:** Call `super().__init__(message)` and attach structured error fields (e.g., `retry_after`, `status_code`) for automated retry logic.
  * **Hierarchical Catching:** Define a base exception (`AgentError`) so consumers can catch all module errors broadly, or target specific subclasses (`RateLimitError`) narrowly.
  ```python
  class AgentError(Exception): pass
  class RateLimitError(AgentError):
      def __init__(self, msg: str, retry_after: int):
          super().__init__(msg)
          self.retry_after = retry_after

  try: raise RateLimitError("Quota hit", retry_after=30)
  except RateLimitError as e: print(f"{e} — wait {e.retry_after}s")
  except AgentError as e:     print(f"Generic agent fallback: {e}")
  ```

* **EAFP vs. LBYL & `assert` in Production:**
  * **EAFP (*Easier to Ask Forgiveness than Permission*):** Execute the operation directly and catch failures. Idiomatic in Python, faster when errors are rare, and immune to TOCTOU race conditions (e.g., file deleted between check and open).
  * **LBYL (*Look Before You Leap*):** Check conditions with `if` beforehand. Prefer only when failure is the expected or high-frequency path (50%+).
  * **Production `assert` Trap:** Never use `assert` for business validation or security checks — running Python in optimized mode (`python -O`) completely strips all `assert` statements.
  ```python
  # EAFP (idiomatic):                       # LBYL:
  try: val = cache["key"]                   # val = cache["key"] if "key" in cache else None
  except KeyError: val = None
  ```

---

<a id="chapter-11"></a>

## 📦 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{11 — Modules, Packages and Files}}$

* **Module vs. Package vs. Library:**
  * **Module:** A single `.py` source file (name = filename without `.py`).
  * **Package:** A directory containing Python modules and an `__init__.py` file under a unified namespace.
  * **Library:** An umbrella distribution of one or more packages installed via `pip` into `.venv/Lib/site-packages`.

* **Import Variations & Namespace Hygiene:**
  * **`import mod`:** Safest pattern; accesses members via `mod.func()`, preventing name collisions.
  * **`from mod import fn`:** Direct access; concise for frequently used functions.
  * **`as alias`:** Disambiguates naming conflicts or adopts established community aliases (e.g., `import numpy as np`).
  * **Wildcard Import Trap (`from mod import *`):** Pollutes global namespace, risks silent variable overwriting, and breaks IDE autocompletion and static analysis. Acceptable only in root `__init__.py` gated by `__all__`.
  * **Local Shadowing Trap:** Never name local variables after imported modules or functions (`date = "2026-09-14"` shadows `from datetime import date`).
  ```python
  import json, yaml                                      # keeps prefixes -> zero collision
  from json import loads as json_loads                   # alias to disambiguate
  from PIL import Image as PILImage
  ```

* **Module Search Path (`sys.path`) & Self-Shadowing:**
  * **Search Order on `import foo`:**
    1. `sys.modules` memory cache (already-imported modules).
    2. Current script's directory (or current working directory).
    3. Standard Library directories.
    4. `.venv/site-packages` third-party packages.
    5. Raises `ModuleNotFoundError` if unresolved.
  * **Self-Shadowing Trap:** Because the current script directory is searched first, naming a local file `random.py`, `json.py`, or `openai.py` shadows the real library, causing `AttributeError: partially initialized module`.

* **Packages & `__init__.py` Lifecycle:**
  * **Submodule Access:** `import pkg` executes `pkg/__init__.py` only — it does **not** auto-import submodules (`pkg.planner` raises `AttributeError` unless explicitly imported or re-exported inside `__init__.py`).
  * **Lifecycle:** `__init__.py` executes **once per process** upon the first import of any part of the package (cached in `sys.modules`).
  * **Appropriate Uses:** Define `__version__`, configure logging handlers (`logging.NullHandler()`), define `__all__`, and expose a clean public API façade via relative re-exports (`from .planner import AgentPlanner`).
  * **Heavy Logic Trap:** Never perform slow network calls, heavy database connections, or large model downloads inside `__init__.py`.
  ```python
  # my_pkg/__init__.py
  __version__ = "1.2.0"
  from .planner import AgentPlanner          # façade re-export -> enables my_pkg.AgentPlanner
  __all__ = ["__version__", "AgentPlanner"]
  ```

* **Absolute vs. Relative Imports:**
  * **Absolute Imports:** `from my_pkg.memory import VectorMemory` — unambiguous and readable from anywhere in the codebase.
  * **Relative Imports:** Use leading dots (`.` = current folder, `..` = parent folder) for tight coupling within packages.
  * **Standalone Execution Trap:** Running a file containing relative imports directly with `python my_pkg/planner.py` crashes with `ImportError: attempted relative import with no known parent package`. Run as a module from project root: `python -m my_pkg.planner`.

* **Standard Library Essentials (`pathlib`, `os.environ`, `datetime`):**
  * **`pathlib.Path`:** Modern object-oriented path handling replacing legacy `os.path`. Use `/` operator for cross-platform Windows/Linux path concatenation.
  * **`os.environ.get()`:** Safe retrieval of environment secrets without crashing on missing keys.
  * **`datetime.now(timezone.utc)`:** Always use timezone-aware UTC timestamps for logs, metrics, and database storage.
  * **Security Warning:** Avoid insecure `pickle` serialization on untrusted data; never use `sys.path.append()` hacks.
  ```python
  import os
  from pathlib import Path
  from datetime import datetime, timezone

  api_key = os.environ.get("OPENAI_API_KEY", "")
  p = Path(__file__).parent / "data" / "chunks.txt"  # '/' works on Windows & Linux
  p.stem, p.suffix, p.exists()                       # 'chunks', '.txt', bool
  now = datetime.now(timezone.utc).isoformat()
  ```

* **File I/O & The `with` Context Manager Protocol:**
  * **Access Modes:** `'w'` (create/overwrite), `'a'` (append), `'r'` (read).
  * **Streaming Large Files:** Stream line-by-line (`for line in f:`) for constant $O(1)$ memory consumption.
  * **Windows Encoding Trap:** Always pass `encoding="utf-8"`. Windows defaults to `cp1252`, causing `UnicodeDecodeError` or corrupting Unicode characters.
  * **Context Manager Protocol:** `with` invokes `__enter__()` (binds return value to `as` variable) and guarantees `__exit__(exc_type, exc_val, exc_tb)` execution (closes file descriptor even on exceptions). Returning `False` propagates exceptions.
  * **Why Not Rely on GC (`__del__`):**
    * **Non-deterministic Timing:** Cycles and tracebacks keep file handles open indefinitely.
    * **OS Resource Exhaustion:** Triggers `OSError: [Errno 24] Too many open files`.
    * **Data Loss:** Unflushed OS write buffers are lost if the process crashes or receives SIGTERM.
  ```python
  with open("log.txt", "w", encoding="utf-8") as f:
      f.write("Step 1\n")

  with open("log.txt", "r", encoding="utf-8") as f:
      for i, line in enumerate(f, 1): print(i, line.strip())  # O(1) streaming read

  # Custom Context Manager:
  import time
  class Timer:
      def __enter__(self): self.t0 = time.perf_counter(); return self
      def __exit__(self, exc_type, exc_val, exc_tb):
          print(f"{time.perf_counter() - self.t0:.4f}s")
          return False                                        # do not suppress exceptions
  ```

* **JSON Serialization (`json`):**
  * **Memory Mnemonic:** **`s`** = **S**tring (`json.dumps()` / `json.loads()`).
  * **File Mnemonic:** No **`s`** = **File stream** (`json.dump()` / `json.load()`).
  ```python
  import json
  s = json.dumps({"model": "gpt-4o"}, indent=2)               # Python obj -> JSON str
  obj = json.loads(s)                                         # JSON str   -> Python obj
  with open("state.json", "w", encoding="utf-8") as f: json.dump(obj, f, indent=2)
  with open("state.json", "r", encoding="utf-8") as f: loaded = json.load(f)
  ```

* **The `if __name__ == "__main__":` Execution Guard:**
  * **Variable Value:** When executed directly (`python app.py`), Python sets `__name__ = "__main__"`. When imported as a module, `__name__` equals the module name (`"app"` or `"pkg.app"`).
  * **Purpose:** Prevents script entrypoints, CLI commands, and database migrations from executing accidentally when another module imports a helper function.
  * **Multiprocessing Requirement:** Mandatory on Windows and macOS (`spawn` mode) to prevent infinite recursive process-forking loops.
  ```python
  def main(): print("Running CLI...")
  if __name__ == "__main__":
      main()                                                  # skipped when imported
  ```

---

<a id="chapter-12-1"></a>

## 🧱 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{12.1 — Classes and Object Lifecycle}}$

* **Classes, Instances & `self`:**
  * **Core Model:** A `class` bundles shared behavior (methods) and state (attributes). An instance is a distinct object allocated in heap memory.
  * **The `self` Parameter:** Python automatically passes the active instance as the first argument to instance methods. `self` is not a language keyword, but a mandatory PEP 8 convention.
  ```python
  class Dog:
      def __init__(self, name: str):
          self.name = name                   # instance attribute (unique per object)
      def bark(self) -> str:
          return f"{self.name} says woof!"

  rex, fido = Dog("Rex"), Dog("Fido")        # two independent instances
  rex.bark()                                 # 'Rex says woof!'
  ```

* **Two-Phase Creation (`__new__` vs. `__init__`):**
  * **Phase 1 — `__new__(cls, ...)` (Allocator):**
    * Runs **first**; receives the class object `cls`.
    * Allocates raw memory on the heap via `super().__new__(cls)`.
    * **Must return an instance** of the class.
  * **Phase 2 — `__init__(self, ...)` (Initializer):**
    * Runs **second** automatically when `__new__` returns an instance.
    * Receives the allocated instance `self` and populates attributes.
    * **Must return `None`** (returning `self` or anything else raises `TypeError`).
  ```python
  class Lifecycle:
      def __new__(cls, name):
          print(f"[__new__] allocating {cls.__name__}")
          return super().__new__(cls)        # MUST return instance
      def __init__(self, name):
          print(f"[__init__] setting name={name!r}")
          self.name = name                   # MUST return None

  obj = Lifecycle("Rex")                     # prints [__new__] then [__init__]
  ```

* **`super().__new__(cls)` & The Single-Argument Rule:**
  * **Delegation to `object`:** All Python classes inherit from `object`. `super().__new__(cls)` delegates allocation to C-level `object.__new__(cls)`.
  * **Single-Argument Trap:** When a class defines `__init__`, passing extra arguments into `super().__new__(cls, *args)` raises `TypeError: object.__new__() takes exactly one argument (the type to instantiate)`. Always pass **only `cls`**.

* **Signature Matching Rule:**
  * **Argument Forwarding:** Python forwards the exact same constructor arguments to both `__new__` and `__init__`.
  * **Mismatch Trap:** Mismatched signatures raise `TypeError`.
  * **Universal Safe Pattern:** Absorb arbitrary arguments in `__new__` using `*args, **kwargs` while forwarding only `cls` to `super().__new__(cls)`.
  ```python
  class Safe:
      def __new__(cls, *args, **kwargs):     # absorbs any signature safely
          return super().__new__(cls)        # passes ONLY cls to object.__new__
      def __init__(self, a, b):
          self.a, self.b = a, b
  ```

* **Pattern A — Singleton via `__new__`:**
  * **Mechanism:** Cache the single instance in a private class attribute (`_instance = None`) and return it on subsequent calls.
  * **Re-Initialization Gotcha:** Python **always** executes `__init__` on the returned instance, even on repeat calls.
  * **Guard Flag Solution:** Protect instance attributes with `if not hasattr(self, "_initialized"):` to prevent state overwrite.
  ```python
  class DatabaseConnection:
      _instance = None
      def __new__(cls, *args, **kwargs):
          if cls._instance is None:
              cls._instance = super().__new__(cls)
          return cls._instance
      def __init__(self, db_url: str):
          if not hasattr(self, "_initialized"):  # mandatory guard against overwrite!
              self.db_url = db_url
              self._initialized = True

  c1 = DatabaseConnection("postgres://prod")
  c2 = DatabaseConnection("postgres://other")
  c1 is c2, c2.db_url                        # True, 'postgres://prod' (protected)
  ```

* **Pattern B — Polymorphic Factory via `__new__`:**
  * **Dynamic Subclass Dispatch:** A base class `__new__` can inspect arguments and return an instance of a specialized subclass.
  * **Guard Condition:** Guard with `if cls is Vehicle:` so that direct subclass instantiations allocate normally without recursion.
  * **Automatic Subclass `__init__`:** Python checks `isinstance(instance, cls)`. Since `Motorbike` inherits from `Vehicle`, Python automatically calls `Motorbike.__init__`.
  ```python
  class Vehicle:
      def __new__(cls, wheels: int, brand: str):
          if cls is Vehicle:
              if wheels == 2: return super().__new__(Motorbike)
              if wheels == 4: return super().__new__(Car)
              raise ValueError(f"Unsupported wheels: {wheels}")
          return super().__new__(cls)

  class Motorbike(Vehicle):
      def __init__(self, wheels: int, brand: str): self.wheels, self.brand = wheels, brand
  class Car(Vehicle):
      def __init__(self, wheels: int, brand: str): self.wheels, self.brand = wheels, brand

  v = Vehicle(2, "Ducati")                   # type(v).__name__ -> 'Motorbike', v.brand -> 'Ducati'
  ```

* **Architect's Rule: What Belongs in `__init__`:**
  * **What Belongs:** Fast, deterministic initialization (validating arguments, storing parameters, initializing internal collections, computing cheap derived fields).
  * **What to Avoid:** Expensive I/O, network socket creation, database connections, or multi-gigabyte ML model loading.
  * **Why:** Heavy I/O in `__init__` makes unit testing difficult, prevents offline mocking, and fails object creation entirely during transient network drops.
  * **Architectural Solution:** Decouple into explicit lifecycle methods (`.connect()`, `.start()`) or classmethod factories (`.from_pretrained()`, `.from_env()`).
  ```python
  class EmbeddingService:
      def __init__(self, model: str, api_key: str):
          if not api_key: raise ValueError("API key required")
          self.model, self.api_key, self._connected = model, api_key, False
      def connect(self): self._connected = True
      @classmethod
      def from_pretrained(cls, model: str, api_key: str):
          svc = cls(model, api_key); svc.connect(); return svc
  ```

---

<a id="chapter-12-2"></a>

## 🧬 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{12.2 — Attributes and Inheritance}}$

* **Class vs. Instance Attributes:**
  * **Class Attribute:** Defined directly inside the class body; shared by all instances in memory (accessed via `Dog.species` or `rex.species`). Use for immutable constants, config defaults, and class-level counters.
  * **Instance Attribute:** Attached to `self` inside `__init__`; unique to that specific instance.
  ```python
  class Dog:
      species = "Canis familiaris"       # class attr (shared immutable constant)
      def __init__(self, name: str):
          self.name = name               # instance attr (unique per object)

  rex, fido = Dog("Rex"), Dog("Fido")
  Dog.species, rex.species, rex.name, fido.name  # 'Canis...', 'Canis...', 'Rex', 'Fido'
  ```

* **The Mutable Class Attribute Trap:**
  * **The Trap:** Defining mutable collections (`list`, `dict`, `set`) at the class level shares **one single object across all instances in RAM**. Appending via one instance silently pollutes every other instance.
  * **The Fix:** Always initialize mutable containers inside `__init__` as instance attributes.
  ```python
  class BadDog:
      tricks = []                        # ❌ ONE shared list in RAM for all instances!
  a, b = BadDog(), BadDog()
  a.tricks.append("sit")
  b.tricks, a.tricks is b.tricks         # ['sit'], True (polluted!)

  class GoodDog:
      def __init__(self): self.tricks = []  # fresh independent list per instance
  c, d = GoodDog(), GoodDog()
  c.tricks.append("sit")
  d.tricks, c.tricks is d.tricks         # [], False (isolated)
  ```

* **Inheritance & Polymorphism:**
  * **Inheritance:** `class Child(Parent):` derives all methods and attributes from the parent class.
  * **Polymorphism:** Calling the same method signature across different subclasses executes each subclass's specific implementation without explicit `isinstance` branches.
  ```python
  class Animal:
      def __init__(self, name): self.name = name
      def speak(self): return "..."

  class Cat(Animal):
      def speak(self): return f"{self.name} says meow"   # pure override (replaces parent)

  class Dog(Animal):
      def speak(self): return f"{self.name} says woof"

  [a.speak() for a in [Cat("Min"), Dog("Rex")]]          # ['Min says meow', 'Rex says woof']
  ```

* **Mandatory `super().__init__()` in Subclasses:**
  * **No Automatic Chaining:** Defining `__init__` in a subclass completely overrides the parent's `__init__`. Python does *not* chain parent constructors automatically.
  * **Consequence:** Omitting `super().__init__(...)` leaves parent attributes uninitialized, triggering runtime `AttributeError`.
  ```python
  class Dog(Animal):
      def __init__(self, name, breed):
          super().__init__(name)         # runs Animal.__init__ to set self.name
          self.breed = breed             # without super(), self.name -> AttributeError

  d = Dog("Rex", "Lab")
  d.name, d.breed                        # 'Rex', 'Lab'
  ```

* **Override Strategies — Pure vs. Augmented:**
  * **Pure Override (Replace):** Do not call `super()`; completely discards and replaces parent logic (e.g., `Cat.speak()`).
  * **Augmented Override (Extend):** Call `super().method(...)` to preserve parent logic while adding pre-checks and post-processing enrichment.
  ```python
  class BaseAgent:
      def execute(self, task: str) -> dict:
          return {"status": "success", "task": task}

  class GuardrailedAgent(BaseAgent):
      def execute(self, task: str) -> dict:
          if "malicious" in task: raise ValueError("Blocked!")  # 1. pre-check
          result = super().execute(task)                        # 2. parent logic
          result["safety_checked"] = True                       # 3. post-enrichment
          return result

  GuardrailedAgent().execute("Analyze")  # {'status': 'success', 'task': 'Analyze', 'safety_checked': True}
  ```

* **`super()` Syntax, `@override`, Mixins & MRO:**
  * **Zero-Argument `super()`:** In Python 3, always use `super().method()` without passing class or self.
  * **`@typing.override` (Python 3.12+):** Decorator that alerts static type checkers if an overridden method does not exist on the parent (catches typos like `speek` vs `speak`).
  * **Mixins & MRO:** Prefer single inheritance combined with small orthogonal mixin classes (`LoggingMixin`). Inspect multiple-inheritance resolution order via `ClassName.__mro__` (C3 linearization algorithm).
  ```python
  from typing import override
  class SafeCat(Animal):
      @override                          # static checker flags if 'speak' doesn't exist on Animal
      def speak(self): return "meow"
  ```

---

<a id="chapter-12-3"></a>

## 🔮 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{12.3 — Dunder Methods}}$

* **Dunder Hooks:**
  * **Definition:** Special `__double_underscore__` methods that Python triggers automatically when applying built-in operations (`print`, `==`, `+`, `len()`, `with`, `obj()`).

* **`__str__` vs. `__repr__` & Fallback Chain:**
  * **`__str__` (End-User):** Human-readable, friendly string representation. Triggered by `print(obj)`, `str(obj)`, `f"{obj}"`, and `format(obj)`.
  * **`__repr__` (Developer):** Unambiguous, technical representation (ideally valid Python code using `!r`). Triggered by the REPL, debuggers, `repr(obj)`, `f"{obj!r}"`, and **always for items inside collections** (`print([obj])`).
  * **Golden Rule:** Always implement `__repr__` first. If `__str__` is absent, Python automatically falls back to `__repr__`. But containers (`print([obj])`) call `__repr__` directly and ignore `__str__`.
  ```python
  class ModelConfig:
      def __init__(self, name, temp): self.name, self.temp = name, temp
      def __repr__(self): return f"ModelConfig(name={self.name!r}, temp={self.temp})"
      def __str__(self):  return f"Model '{self.name}' (Temp: {self.temp})"

  cfg = ModelConfig("gpt-4o", 0.7)
  str(cfg)     # "Model 'gpt-4o' (Temp: 0.7)"                  (__str__)
  repr(cfg)    # "ModelConfig(name='gpt-4o', temp=0.7)"        (__repr__)
  print([cfg]) # [ModelConfig(name='gpt-4o', temp=0.7)]        (containers ALWAYS use __repr__!)
  ```

* **`self.__dict__` Under the Hood:**
  * **Internal Storage:** Standard Python instances store their dynamic attributes in a hidden dictionary accessible via `self.__dict__`. Setting `self.name = "Ada"` writes directly to `self.__dict__["name"]`.
  ```python
  cfg.__dict__                           # {'name': 'gpt-4o', 'temp': 0.7}
  ```

* **Value Equality (`__eq__`) & `NotImplemented`:**
  * **Default Behavior:** Without `__eq__`, `==` compares memory addresses (equivalent to `is`), causing two independent instances with identical fields to evaluate to `False`.
  * **Comparing State:** Compare specific attributes as a tuple `(self.a, self.b) == (other.a, other.b)` or across all fields via `self.__dict__ == other.__dict__`.
  * **Returning `NotImplemented`:** Return `NotImplemented` (not `False`) when `other` is not an instance of the class. This instructs Python to ask the other operand's `__eq__` method, enabling symmetric comparisons (`1 == MyNum`).
  ```python
  class User:
      def __init__(self, name, role): self.name, self.role = name, role
      def __eq__(self, other):
          if not isinstance(other, User): return NotImplemented
          return (self.name, self.role) == (other.name, other.role)  # or self.__dict__ == other.__dict__

  User("Ada", "Admin") == User("Ada", "Admin")  # True
  User("Ada", "Admin") == "Ada"                 # False (NotImplemented -> fallback -> False)
  ```

* **The Nested Equality Trap:**
  * **The Trap:** When an object contains nested custom objects (`Customer.address` $\to$ `Address`), `self.__dict__ == other.__dict__` delegates `==` recursively to each field.
  * **Identity Fallback:** If the nested class (`Address`) lacks `__eq__`, Python falls back to identity (`is`), causing outer equality to fail even when all inner attributes match.
  * **The Fix:** Ensure every custom class placed inside another object implements `__eq__` (or is decorated with `@dataclass`).
  ```python
  class Address:
      def __init__(self, city): self.city = city
      def __eq__(self, other):
          return self.__dict__ == other.__dict__ if isinstance(other, Address) else NotImplemented

  class Customer:
      def __init__(self, name, addr): self.name, self.addr = name, addr
      def __eq__(self, other):
          return self.__dict__ == other.__dict__ if isinstance(other, Customer) else NotImplemented

  Customer("Ada", Address("NYC")) == Customer("Ada", Address("NYC"))  # True (recursive)
  ```

* **Operator & Protocol Dunders:**
  * **Callable Objects (`__call__`):** Implementing `__call__(self, *args)` makes an instance callable like a standard function (`model(x)` in PyTorch, LangChain `Runnable`).
  * **Context Management:** `__enter__` and `__exit__` enable `with obj:` syntax.
  * **Container Protocol:** `__len__` (`len(a)`), `__getitem__` (`a[k]`), and `__iter__` (`for item in a:`).
  * **Arithmetic Operators:** `__add__` (`a + b`), `__sub__` (`a - b`). Must return a **new instance** and return `NotImplemented` or raise `TypeError` for unsupported operand types.
  ```python
  class Money:
      def __init__(self, amt): self.amt = amt
      def __add__(self, other):
          if not isinstance(other, Money): raise TypeError("Need Money")
          return Money(self.amt + other.amt)        # returns a NEW instance
      def __call__(self, factor): return Money(self.amt * factor)

  (Money(10) + Money(25)).amt                       # 35 (__add__)
  Money(10)(3).amt                                  # 30 (__call__)
  ```

---

<a id="chapter-12-4"></a>

## 🔒 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{12.4 — Access Control and Properties}}$

* **Access Control Levels (Attributes & Methods):**
  * **No Hard Keywords:** Python lacks `public`, `protected`, and `private` keywords; access control relies on naming conventions and name mangling.
  * **Public (`name`):** Part of the official API; accessible everywhere.
  * **Protected (`_name`):** Single leading underscore; internal by convention ("consenting adults" model — Python does not enforce restrictions). Intended for use and extension by subclasses.
  * **Private (`__name`):** Double leading underscore; activates **name mangling** to `_ClassName__name`, preventing accidental direct access or collisions from outside or subclasses.
  ```python
  class BankVault:
      def __init__(self, pin):
          self.location = "NY"               # public
          self._level = 3                    # protected (convention only)
          self.__pin = pin                   # private -> stored as '_BankVault__pin'
      def __verify(self, p): return p == self.__pin
      def unlock(self, p):   return self.__verify(p)

  v = BankVault("9876")
  v.location, v._level, v.unlock("9876")     # 'NY', 3, True
  # v.__pin / v.__verify("9876")             # AttributeError (name-mangled!)
  ```

* **Name Mangling Internals & Subclass Rules:**
  * **Purpose:** Prevents subclasses from accidentally colliding with or overriding internal base class methods and attributes.
  * **Subclass Behavior:** A subclass inherits `_protected` directly. Accessing `self.__private` in `Child` searches for `_Child__private` and raises `AttributeError`.
  * **Bypass Syntax:** Python does not provide true cryptographic privacy; attributes can still be accessed via explicit mangled syntax `obj._ClassName__member`.
  * **Architectural Rule:** Use `_member` for internal items intended to be accessible to subclasses; use `__member` only to safeguard against naming collisions in deep inheritance trees.
  ```python
  class Parent:
      def __init__(self): self._prot = "ok"; self.__priv = "locked"

  class Child(Parent):
      def inspect(self):
          # self.__priv                      # AttributeError: '_Child__priv' not found
          return self._prot, self._Parent__priv  # explicit bypass

  Child().inspect()                          # ('ok', 'locked')
  ```

* **`@property` (Getter, Setter, Deleter):**
  * **Idiomatic Python:** Exposes methods through clean attribute syntax (`acc.balance`, `acc.balance = 250`, `del acc.balance`) without Java-style `get_balance()` / `set_balance()`.
  * **Backing Variable:** Back the property with a protected variable (conventionally `self._balance`).
  * **Infinite Recursion Trap:** Inside `@balance.setter`, you **must** assign to the backing variable `self._balance = val`. Assigning to `self.balance = val` recursively invokes the setter until crashing with `RecursionError`.
  ```python
  class BankAccount:
      def __init__(self, bal=0):
          self._balance = bal                # private backing variable

      @property
      def balance(self):                     # GETTER: acc.balance
          return self._balance

      @balance.setter
      def balance(self, val):                # SETTER: acc.balance = val
          if val < 0: raise ValueError("Negative balance!")
          self._balance = val                # MUST assign to _balance (not self.balance!)

      @balance.deleter
      def balance(self):                     # DELETER: del acc.balance
          del self._balance

  acc = BankAccount(100)
  acc.balance = 250; acc.balance             # 250 (acc.balance = -5 -> ValueError)
  del acc.balance                            # invokes deleter
  ```

* **Read-Only Computed Properties:**
  * **Definition:** Define `@property` **without** a matching `.setter`.
  * **Behavior:** Computes values on demand. Attempting to assign `obj.prop = val` raises `AttributeError: property 'prop' of 'Class' object has no setter`.
  ```python
  class Circle:
      def __init__(self, r): self.r = r
      @property
      def area(self): return 3.14159 * self.r ** 2

  c = Circle(2); c.area                      # 12.56636
  # c.area = 50                              # AttributeError: property 'area' has no setter
  ```

---

<a id="chapter-12-5"></a>

## 🏷️ $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{12.5 — Method Types: Instance, classmethod, staticmethod}}$

* **Constructor Overloading (The Python Way):**
  * **No Multiple `__init__`:** Python does **not** support method overloading by parameter signature — defining `__init__` twice silently overwrites the first definition.
  * **Pattern A (Optional Arguments):** Use default arguments and `None` sentinels inside a single `__init__`.
  * **Pattern B (Alternative Constructors):** Use `@classmethod` factories (`from_string`, `from_dict`, `from_json`, `from_pretrained`).
  * **Subclass Type Preservation:** Using `cls(...)` instead of `ClassName(...)` inside alternative constructors ensures subclasses instantiate the derived type.
  ```python
  class User:
      def __init__(self, name: str, age: int = 0):
          self.name, self.age = name, age

      @classmethod
      def from_string(cls, text: str):
          name, age = text.split(",")
          return cls(name.strip(), int(age.strip()))  # cls() preserves subclass type!

  class AdminUser(User): pass
  u = AdminUser.from_string("Ada, 36")
  type(u).__name__, u.name, u.age                     # 'AdminUser', 'Ada', 36
  ```

* **The Three Method Types:**
  * **Instance Method (`def f(self, ...)`):** Receives the instance `self`. Reads and mutates instance state; must be invoked on an instance (`obj.f()`).
  * **Class Method (`@classmethod` `def f(cls, ...)`):** Receives the class object `cls`. Callable directly from class or instance (`Cls.f()`); used for factory constructors and class-level state.
  * **Static Method (`@staticmethod` `def f(...)`):** Receives **neither `self` nor `cls`**. Operates as a pure utility function logically grouped inside the class namespace.
  ```python
  class TextProcessor:
      default_enc = "utf-8"                           # class attribute
      def __init__(self, enc=None): self.enc = enc or self.default_enc

      def process(self, text):                        # instance method (uses self)
          return self.clean(text).encode(self.enc)

      @classmethod
      def from_ascii(cls): return cls(enc="ascii")    # classmethod (uses cls)

      @classmethod
      def set_default(cls, enc): cls.default_enc = enc

      @staticmethod
      def clean(text): return " ".join(text.strip().split())  # staticmethod (pure helper)

  TextProcessor.clean("  hi   ai ")                   # 'hi ai' (no instance needed)
  TextProcessor.from_ascii().enc                      # 'ascii'
  TextProcessor().process(" AI ")                     # b'AI'
  ```

* **Subclass Polymorphism (`@classmethod` vs. `@staticmethod`):**
  * **Dynamic Resolution:** `@classmethod` accesses class variables via `cls.var`, resolving dynamically to the calling subclass.
  * **Hardcoding Limitation:** `@staticmethod` cannot access subclass overrides dynamically and must hardcode `Base.var`.
  ```python
  class Base:
      enc = "utf-8"
      @classmethod
      def get_cls(cls): return cls.enc                # resolves to calling subclass
      @staticmethod
      def get_static(): return Base.enc               # hardcoded -> ignores subclass!

  class Child(Base): enc = "utf-16"
  Child.get_cls(), Child.get_static()                 # 'utf-16', 'utf-8'
  ```

* **Memory, Garbage Collection & Design Guidelines:**
  * **Binding Lifecycle:** Both `@classmethod` and `@staticmethod` are bound once at module import time. They hold no reference to `self`, preventing memory leaks and reference cycles.
  * **Implementation Detail:** `@staticmethod` returns a raw function object; `@classmethod` returns a lightweight bound-method wrapper tied to `cls`.
  * **Design Rule:** Keep helpers as `@staticmethod` when conceptually linked to the class domain; move to module-level functions when shared across multiple unrelated modules.

---

<a id="chapter-12-6"></a>

## 💎 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{12.6 — Advanced Types: Dataclasses, Enums, ABCs and Protocols}}$

* **Dataclasses (`@dataclass`):**
  * **Boilerplate Reduction:** Automatically generates `__init__`, `__repr__`, and value-based `__eq__` from annotated type fields.
  * **No Runtime Validation:** Type annotations in `@dataclass` are informational hints — Python does **not** validate types at runtime (`Point("a", "b")` succeeds). Use Pydantic `BaseModel` when runtime validation is required.
  * **Alternatives:** Use `NamedTuple` for immutable tuple-like containers or `__slots__` for maximum RAM optimization.
  ```python
  from dataclasses import dataclass

  @dataclass
  class Point:
      x: int
      y: int

  p = Point(1, 2)
  repr(p), p == Point(1, 2)                # 'Point(x=1, y=2)', True
  ```

* **Enumerations (`Enum`, `IntEnum`, `StrEnum`, `auto`):**
  * **Purpose:** Immutable singleton named constants that eliminate hardcoded "magic strings" and "magic numbers".
  * **`Enum`:** Strict enumeration. **Trap:** `Status.READY == 1` is `False`; must compare identity (`s is Status.READY`) or value (`s.value == 1`).
  * **`IntEnum`:** Subclasses `int`. Supports direct comparison (`Priority.HIGH == 3`) and ordering operators (`<`, `>`).
  * **`StrEnum` (Python 3.11+):** Subclasses `str`. Supports string equality (`Tier.PRO == "gpt-4o"`), making it ideal for JSON schemas and API parameters.
  * **`auto()`:** Automatically assigns sequential integer values (`1, 2, ...`).
  * **Lookup Patterns:** Lookup by value `Role("admin")` (raises `ValueError` on invalid values), lookup by name `Role["ADMIN"]`, and iterate over all members `for m in Role:`.
  ```python
  from enum import Enum, IntEnum, StrEnum, auto

  class State(Enum):    IDLE = auto(); RUN = auto()       # 1, 2 (State.IDLE == 1 -> False!)
  class Priority(IntEnum): LOW = 1; HIGH = 3              # Priority.HIGH == 3 -> True; HIGH > LOW -> True
  class Tier(StrEnum):  PRO = "gpt-4o"; MINI = "gpt-4o-mini"

  t = Tier("gpt-4o")                                      # lookup by value (Tier["PRO"] by name)
  t is Tier.PRO, t == "gpt-4o", t.name, t.value           # True, True, 'PRO', 'gpt-4o'
  ```

* **Abstract Base Classes (`ABC` & `@abstractmethod`):**
  * **Nominal Typing Contract:** Inheritance-based contract enforced at **runtime**. Instantiating an `ABC` directly or instantiating a subclass missing any `@abstractmethod` raises `TypeError`.
  * **Shared Baseline Logic:** Can provide concrete methods, `__init__`, and default implementations inside `@abstractmethod` (subclasses must override, but can call `super().generate(prompt)`).
  * **Empty Bodies:** Use modern `...` (Ellipsis) or `pass` for empty abstract signatures.
  * **Decorator Stacking Order Trap:** `@abstractmethod` **must be the innermost (bottom) decorator** when stacked under `@property` or `@classmethod`. Python evaluates decorators bottom-to-top; `@property` must wrap a callable already marked abstract.
  ```python
  from abc import ABC, abstractmethod

  class BaseLLM(ABC):
      @property
      @abstractmethod                      # MUST be innermost (bottom)!
      def dim(self) -> int: ...

      @abstractmethod
      def generate(self, prompt: str) -> str:
          print("[BASE LOG]")              # optional shared baseline via super()

  class OpenAI(BaseLLM):
      @property
      def dim(self) -> int: return 1536
      def generate(self, prompt: str) -> str:
          super().generate(prompt)
          return f"Response: {prompt}"

  # BaseLLM()                              # TypeError: Can't instantiate abstract class
  OpenAI().generate("Hi")                  # prints '[BASE LOG]', returns 'Response: Hi'
  ```

* **Protocols (`typing.Protocol` & `@runtime_checkable`):**
  * **Structural Subtyping ("Duck Typing"):** Any class exposing the required methods, properties, or attributes satisfies the protocol with **zero inheritance and zero coupling**. Works seamlessly with third-party libraries.
  * **Static Verification:** Enforced by static type checkers (`mypy`, `pyright`, IDEs); uses `...` for method signatures.
  * **`@runtime_checkable` Gotcha:** Enables `isinstance(obj, Proto)` at runtime, **but only checks that attribute names exist — not signatures or callability** (`embed = "string"` passes `isinstance(obj, Embedder)`).
  ```python
  from typing import Protocol, runtime_checkable

  @runtime_checkable
  class Embedder(Protocol):
      def embed(self, text: str) -> list[float]: ...

  class ThirdPartyModel:                   # NO inheritance from Embedder!
      def embed(self, text: str) -> list[float]: return [0.1, 0.9]

  class Broken: embed = "not a method"
  isinstance(ThirdPartyModel(), Embedder)  # True (structural match)
  isinstance(Broken(), Embedder)           # True! (Gotcha: only checks attribute name exists)
  ```

* **Decision Architecture: `ABC` vs. `Protocol`:**
  * **When to Choose `ABC`:** Internal frameworks you own and control that share common state, base implementations, `__init__`, or need rigid runtime instantiation enforcement.
  * **When to Choose `Protocol`:** Public APIs, plugin architectures, function argument type annotations, and test mocking where third-party classes must qualify without forced inheritance.

---

<a id="chapter-13"></a>

## 🧰 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{13 — Built-in Functions in Depth}}$

* **`isinstance(obj, classinfo)` vs. `type(obj) is Class`:**
  * **`isinstance`:** Walks the entire inheritance tree (polymorphic); accepts tuples `(int, float)`, union types `int | float` (Python 3.10+), and `@runtime_checkable` Protocols.
  * **`type(obj) is Class`:** Strict identity check; ignores parent classes completely.
  * **`bool` Subclasses `int` Trap:** `isinstance(True, int)` evaluates to `True`! For strict integer validation (e.g., JSON schema counters), guard with `not isinstance(v, bool)`.
  ```python
  isinstance(True, int)                                    # True! (bool subclasses int)
  isinstance(True, int) and not isinstance(True, bool)     # False (safe strict int check)
  isinstance(3.14, int | float)                            # True (3.10+ union syntax)
  ```

* **`callable(obj)`:**
  * **Definition:** Returns `True` if `obj()` can be invoked — functions, built-ins, lambdas, class blueprints (invoking runs `__init__`), and instances implementing `__call__`. Returns `False` for `str`, `int`, `dict`, `None`.
  * **Instance Callable Check:** To verify an instantiated object (not a class definition), check `callable(obj) and not isinstance(obj, type)`.
  * **Signature Inspection:** Use `inspect.signature(obj)` to dynamically inspect argument names and type annotations.
  ```python
  class Tool:
      def __call__(self, q): return f"Search: {q}"
  callable(Tool), callable(Tool()), callable("v1.0")       # True, True, False
  ```

* **`globals()` and `locals()`:**
  * **Namespace Dictionaries:** Return live dictionaries representing global and local variable namespaces. At module root, `globals() is locals()` is `True`.
  * **Read-Only `locals()` Trap:** Inside a function, `locals()` returns a **read-only snapshot**. Mutating `locals()["x"] = 99` is silently discarded because CPython compiles local variables into fast C-array slots (`FAST_LOCALS`).
  * **Production Rule:** Avoid mutating `globals()["x"] = 1`; use explicit configuration dictionaries or classes instead.
  ```python
  def demo():
      x = 10; locals()["x"] = 99
      return x                                             # 10 (locals() write ignored!)
  demo()
  ```

* **`range(start, stop, step)`:**
  * **Lazy & Reusable:** Immutable sequence storing only `(start, stop, step)` in ~48 bytes ($O(1)$ memory). Supports indexing, slicing, and $O(1)$ membership checks (`x in r`). The `stop` boundary is excluded.
  * **Negative Step Trap:** With a negative `step`, `start` must be strictly greater than `stop` (`range(5, 0, -1)`), otherwise it produces an empty sequence `[]`.
  * **Reverse Iteration:** Use `reversed(seq)` to iterate backwards over sequences without materializing lists into memory.
  ```python
  list(range(5, 0, -2)), list(range(1, 5, -1))             # [5, 3, 1], [] (directional mismatch)
  # Batch striding: for i in range(0, len(tokens), 32): batch = tokens[i : i + 32]
  ```

* **`enumerate(iterable, start=0)`:**
  * **Index Tracking:** Lazy, single-use iterator yielding `(index, item)` pairs. Replaces manual counter increments and anti-pattern `range(len(seq))`.
  * **1-Based Indexing:** Use `start=1` for human rankings, numbered CLI outputs, and RAG search citation references.
  * **Exhaustion:** Exhausts after one pass; wrap in `list()` to persist.
  ```python
  list(enumerate(["DocA", "DocB"], start=1))               # [(1, 'DocA'), (2, 'DocB')]
  ```

* **`zip(*iterables, strict=False)`:**
  * **Lockstep Pairing:** Lazy iterator pairing elements from $N$ iterables into $N$-item tuples. Reverse/unzip using `zip(*pairs)`.
  * **Silent Truncation Trap:** By default, `zip()` silently drops trailing elements when input iterables have unequal lengths.
  * **Strict Mode (`strict=True`):** In Python 3.10+, always pass `strict=True` in data and eval pipelines to raise `ValueError` on mismatched lengths.
  * **Padding Alternative:** Use `itertools.zip_longest(..., fillvalue=...)` when you intentionally want to fill missing slots.
  * **Dict Conversion Limitation:** `dict(zip(keys, vals))` only works for **2** iterables; passing 3+ raises `ValueError`.
  ```python
  prompts, ans = ["Q1", "Q2", "Q3"], ["A1", "A2"]
  list(zip(prompts, ans))                                  # [('Q1','A1'), ('Q2','A2')] (Q3 lost!)
  # list(zip(prompts, ans, strict=True))                   # ValueError: argument 2 is shorter
  qs, as_ = zip(*[("q1", "a1"), ("q2", "a2")])             # unzip -> ('q1','q2'), ('a1','a2')
  ```

* **`all(iterable)` and `any(iterable)`:**
  * **C-Speed Short-Circuiting:** `all()` aborts immediately on the first falsy element (`False`); `any()` aborts immediately on the first truthy element (`True`).
  * **Generator Argument Rule:** Always pass generator expressions `all(check(x) for x in seq)`, **never** list comprehensions `all([check(x) for x in seq])` — list brackets evaluate every element upfront, defeating short-circuiting.
  * **Vacuous Truth Trap:** `all([])` returns **`True`** (no falsy item was found) and `any([])` returns `False`. Guard empty batches with `if items and all(...):`.
  * **Counting Predicates:** Use `sum(1 for x in seq if cond)` to count how many items satisfy a condition.
  ```python
  all([]), any([])                                         # True (vacuous truth!), False
  items = [0.8, 0.9]
  bool(items and all(s > 0.7 for s in items))              # True (safe + short-circuits)
  ```

* **`map(func, *iterables)` and `filter(func, iterable)`:**
  * **Lazy Iterators:** Single-use C-level iterators that transform or filter elements on demand.
  * **When to Use:** Use `map(fn, seq)` when passing an existing named function (e.g., `map(float, strs)`). For inline math or custom expressions, prefer list/generator comprehensions over `map(lambda ...)` for readability.
  * **Fastest Falsy Filter (`filter(None, seq)`):** The fastest C-speed idiom to remove all empty strings, `None`, `0`, and `False` values from a collection.
  ```python
  list(map(float, ["1.5", "2.8"]))                         # [1.5, 2.8]
  list(filter(None, ["Doc1", "", None, "Doc2"]))           # ['Doc1', 'Doc2']
  ```

* **`sorted(iterable, key=None, reverse=False)`:**
  * **Stable Sorting:** Returns a **new** list from any iterable using C-level stable $O(n \log n)$ Timsort/Powersort (leaves the original untouched; unlike `list.sort()` which mutates in-place and returns `None`).
  * **Compound Multi-Criteria Sorting:** Return a tuple from `key=` (e.g., `key=lambda c: (-c["score"], c["tokens"])`) to sort by primary and tie-breaker attributes.
  * **Negation Trap:** Unary negation `-` works only on numeric types; attempting `-c["name"]` on strings raises `TypeError`.
  ```python
  chunks = [{"s": 0.9, "tok": 500}, {"s": 0.9, "tok": 120}]
  sorted(chunks, key=lambda c: (-c["s"], c["tok"]))        # [{'s':0.9,'tok':120}, {'s':0.9,'tok':500}]
  ```

* **`round(number, ndigits=None)`:**
  * **Precision:** Returns `int` when `ndigits` is omitted. Negative `ndigits` rounds to tens, hundreds, or thousands (`round(148620, -3) -> 149000`).
  * **Banker's Rounding (Half-to-Even):** Exact half-way ties round to the nearest *even* digit to eliminate cumulative statistical bias (`round(2.5) -> 2`, `round(3.5) -> 4`).
  * **Binary Float Precision Trap:** `round(2.675, 2)` evaluates to `2.67` because binary floats represent `2.675` as `2.6749999...`.
  * **Exact Arithmetic:** For financial and billing calculations, use `decimal.Decimal` with `ROUND_HALF_UP`. For directional rounding, use `math.floor` or `math.ceil`.
  ```python
  from decimal import Decimal, ROUND_HALF_UP
  round(2.5), round(3.5), round(2.675, 2)                  # 2, 4, 2.67
  Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)  # Decimal('2.68')
  ```

* **`print(*objects, sep=' ', end='\n', file=None, flush=False)`:**
  * **Buffering Behavior:** Standard output is buffered in RAM until a newline `\n` is encountered, the buffer fills, or the process terminates.
  * **AI Token Streaming Trap:** When streaming LLM tokens incrementally with `end=""`, default `flush=False` causes terminal output to stall until the complete response finishes.
  * **Streaming Fix:** Always pass `flush=True` (`print(tok, end="", flush=True)`) to force immediate rendering.
  * **Production Standard:** Replace `print` with structured logging (`logging` / `structlog`) in production services.
  ```python
  for tok in ["AI ", "streams ", "live."]:
      print(tok, end="", flush=True)                       # renders immediately token-by-token
  ```

* **`eval()`, `exec()`, and `ast.literal_eval()`:**
  * **`eval(expr)`:** Evaluates a single Python expression and returns its computed value. Raises `SyntaxError` on statements (`x = 10`).
  * **`exec(code)`:** Executes multi-line statements and scripts; always returns `None`.
  * **Critical RCE Security Vulnerability:** Never pass untrusted user input or unvetted LLM outputs to `eval()` or `exec()` (prompt injection can execute arbitrary OS shell commands).
  * **Safe Literal Parsing (`ast.literal_eval`):** Safely parses stringified Python literals (`dict`, `list`, `tuple`, `str`, `int`, `bool`, `None`). Blocks all code execution and function calls with `ValueError`.
  * **Sandboxing Gotcha:** Passing `globals={}` is unsafe because Python automatically injects `__builtins__`. Even with restricted built-ins, Python cannot be safely sandboxed at the bytecode level. Production code runners isolate untrusted scripts inside Docker containers, gVisor microVMs, or WebAssembly (Pyodide).
  ```python
  import ast
  ast.literal_eval("{'model': 'gpt-4o', 'temp': 0.7}")     # {'model': 'gpt-4o', 'temp': 0.7} (safe)
  # ast.literal_eval("__import__('os').system('ls')")      # ValueError (blocked!)
  safe_g, safe_l = {"__builtins__": {"sum": sum}}, {}
  exec("total = sum([10, 20])", safe_g, safe_l)            # safe_l['total'] -> 30
  ```

---

<a id="chapter-14"></a>

## 🚀 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{14 — Advanced Python}}$

* **Walrus Operator (`:=`, Python 3.8+):**
  * **Assignment in Expressions:** Assigns a variable inside an expression and returns its value simultaneously. Eliminates `while True` + `break` boilerplate in streaming loops.
  * **Comprehension Performance:** Avoids recomputing expensive function calls inside comprehension filter guards.
  * **Precedence Trap:** `:=` has very low precedence — always wrap expressions in parentheses `(x := expr)`.
  ```python
  while (tok := stream.read_token()): process(tok)        # read, bind, and check in 1 line
  hits = [round(s, 2) for d in docs if (s := sim(d)) > 0.8]  # computes sim(d) ONCE, not twice
  ```

* **Generator Delegation (`yield from`) & `itertools`:**
  * **`yield from`:** Delegates generation directly to an inner iterable or sub-generator at C-speed, eliminating nested `for item in gen: yield item` loops.
  * **`itertools.batched(seq, n)` (Python 3.12+):** Batches data into fixed-size tuples without slicing copies.
  * **`itertools.chain(*iterables)`:** Lazily chains multiple iterables sequentially with zero memory copying.
  * **`itertools.islice(iter, stop)`:** Lazily slices an iterator or infinite stream without loading items into memory.
  ```python
  from itertools import batched, chain, islice
  def corpus(): yield from pdf_stream(); yield from slack_stream()
  list(batched(range(1, 6), 2))                           # [(1, 2), (3, 4), (5,)] (3.12+)
  list(chain(["a"], ["b", "c"]))                          # ['a', 'b', 'c'] (zero-copy)
  list(islice(infinite_ids(), 3))                         # lazy pagination of infinite stream
  ```

* **Memory Optimization (`__slots__`, `del`, `weakref`):**
  * **`__slots__`:** Replaces the per-instance dynamic dictionary `__dict__` (~150 bytes) with a fixed C-struct array (~48 bytes). Reduces RAM consumption by 60–70% for millions of objects. Blocks assigning undeclared dynamic attributes (`AttributeError`).
  * **`del x` Semantics:** Does **not** immediately free memory — it only deletes the variable name and decrements the target object's reference count. Memory is freed only when the reference count drops to zero.
  * **`weakref.WeakValueDictionary`:** Holds weak references to cached values. Automatically evicts dictionary entries as soon as the rest of the application releases all strong references, preventing cache memory leaks.
  ```python
  import weakref
  class Chunk:
      __slots__ = ("id", "score")
      def __init__(self, cid, s): self.id, self.score = cid, s
  c = Chunk("d1", 0.9); hasattr(c, "__dict__")            # False (c.extra = 1 -> AttributeError)

  cache = weakref.WeakValueDictionary()
  class Heavy: pass
  doc = Heavy(); cache["k"] = doc
  del doc                                                 # refcount hits 0 -> auto-evicted
  "k" in cache                                            # False (zero memory leak)
  ```

* **Timing & Profiling (`perf_counter`, `timeit`, `cProfile`):**
  * **`time.perf_counter()`:** Monotonic nanosecond-resolution clock. Never steps backward during NTP time syncs or daylight saving adjustments (unlike `time.time()`).
  * **`timeit.timeit()`:** Designed for micro-benchmarks; runs snippets thousands of times to average out OS scheduling noise.
  * **`cProfile` & `pstats`:** Deterministic macro-profiler for identifying CPU bottlenecks across function call graphs.
  ```python
  import time, timeit, cProfile, pstats
  t0 = time.perf_counter(); work(); ms = (time.perf_counter() - t0) * 1000
  timeit.timeit("[x*2 for x in range(100)]", number=10_000)
  prof = cProfile.Profile(); prof.enable(); work(); prof.disable()
  pstats.Stats(prof).sort_stats("cumulative").print_stats(3)
  ```

* **Memoization (`@lru_cache`) & Parametrized `@retry`:**
  * **`@functools.lru_cache(maxsize=N)`:** Caches deterministic function results in memory with Least-Recently-Used eviction. Inspect stats via `.cache_info()`.
  * **Hashability Requirement Trap:** All arguments passed to an `@lru_cache` function must be hashable. Passing mutable `list` or `dict` raises `TypeError: unhashable type` (pass `tuple` or frozen structures instead).
  * **Parametrized Retry Decorator:** 3-layer closure pattern that intercepts network exceptions, waits exponentially or fixed delay, and retries up to $N$ attempts.
  ```python
  from functools import lru_cache, wraps
  @lru_cache(maxsize=512)
  def build_prompt(role: str, tags: tuple[str, ...]) -> str: return f"{role}:{tags}"
  build_prompt.cache_info()                               # CacheInfo(hits=..., misses=...)

  def retry(max_retries=3, delay=0.5):                    # 3-layer parametrized decorator
      def dec(fn):
          @wraps(fn)
          def wrap(*a, **kw):
              for i in range(max_retries):
                  try: return fn(*a, **kw)
                  except ConnectionError:
                      if i == max_retries - 1: raise
                      time.sleep(delay)
          return wrap
      return dec
  ```

* **Advanced Context Managers (`contextlib`):**
  * **`@contextmanager`:** Converts a generator containing a single `yield` into a `with`-compatible context manager. Code before `yield` acts as `__enter__`; code after `yield` acts as `__exit__`. Wrap `yield` in `try ... finally` for guaranteed teardown.
  * **`contextlib.ExitStack`:** Dynamically opens and manages a variable list of context managers, ensuring all are closed cleanly regardless of exceptions.
  ```python
  from contextlib import contextmanager, ExitStack
  @contextmanager
  def gpu_guard(dev: int):
      print(f"alloc {dev}")
      try: yield f"cuda:{dev}"
      finally: print(f"flush {dev}")                      # guaranteed even on exception

  with ExitStack() as stack:
      files = [stack.enter_context(open(p)) for p in paths]  # all auto-closed on exit
  ```

* **Structural Pattern Matching (`match / case`, Python 3.10+):**
  * **Pattern Matching Syntax:** Destructures dictionaries, tuples, lists, and class instances in a single declarative block.
  * **Wildcards & Guards:** `case _:` matches any unhandled pattern; `if condition:` adds boolean guards to pattern matching branches.
  ```python
  match payload:
      case {"action": "search", "query": str(q)}:         run_search(q)
      case {"bbox": [int(x1), int(y1), int(x2), int(y2)]}: crop(x1, y1, x2, y2)
      case {"error": str(msg), "code": int(c)} if c >= 500: alert(c, msg)
      case _:                                             handle_unknown(payload)
  ```

* **Assertions (`assert`) & The `-O` Production Trap:**
  * **Developer Invariants:** `assert condition, "message"` verifies internal state invariants and debugging assumptions.
  * **Production Optimization Trap:** Running Python with the `-O` optimization flag (`python -O app.py`) completely removes all `assert` statements at compile time.
  * **Production Rule:** Never use `assert` for authentication, input sanitization, or business logic. Always use explicit `if condition: raise ValueError(...)`.
  ```python
  assert tensor.shape == (32, 768), "Shape mismatch"      # internal invariant only
  if not api_key: raise ValueError("Missing API key")     # safe even under python -O
  ```

* **Dynamic Metaprogramming & Monkey Patching:**
  * **`__getattr__(self, name)`:** Fallback hook called **only** when an attribute does *not* exist in the object's `__dict__`. Essential for creating dynamic wrappers and API proxies.
  * **`__init_subclass__(cls, **kwargs)`:** Hook executed automatically when a subclass is created, enabling zero-boilerplate plugin registries and tool catalogs.
  * **Monkey Patching:** Dynamic runtime replacement of class methods (`Client.call = mock_call`) for offline unit testing. In formal test suites, always prefer `unittest.mock.patch` which auto-restores state upon exit.
  ```python
  REGISTRY = {}
  class BaseTool:
      def __init_subclass__(cls, name=None, **kw):
          super().__init_subclass__(**kw)
          REGISTRY[name or cls.__name__.lower()] = cls
  class SearchTool(BaseTool, name="web_search"): pass     # auto-registered in REGISTRY!
  ```

* **Enterprise Domain Exception Hierarchies:**
  * **Unified Base Domain Exception:** Subclass all domain errors under an overarching base class (`AIPlatformError`) with structured metadata subclasses (`RateLimitExceededError`, `ContextWindowOverflowError`).
  * **Granular Control:** Callers can catch specific errors (`except ContextOverflowError:`) or implement safe broad fallbacks (`except AIPlatformError:`).
  ```python
  class AIPlatformError(Exception): pass
  class ContextOverflowError(AIPlatformError):
      def __init__(self, cur: int, max_t: int):
          self.cur, self.max_t = cur, max_t
          super().__init__(f"{cur} > {max_t} tokens")
  ```

---

<a id="chapter-15"></a>

## 🛠️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{15 — Production Python Essentials}}$

* **Structured Logging (`logging`):**
  * **Severity Hierarchy:** `DEBUG < INFO < WARNING < ERROR < CRITICAL`.
  * **Per-Module Logger:** Create with `logging.getLogger(__name__)` and configure `basicConfig()` once in your entrypoint.
  * **Performance Tip (Lazy `%s`):** Prefer `logger.debug("tok=%s", n)` over f-strings — Python skips string interpolation entirely when `DEBUG` is disabled.
  * **Automatic Tracebacks:** Use `logger.exception(...)` inside `except` blocks to auto-attach the full traceback (`sys.exc_info()`).
  ```python
  import logging
  logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(name)s: %(message)s")
  logger = logging.getLogger(__name__)

  logger.info("Loaded model=%s", "gpt-4o")           # Formatted only if INFO enabled
  try:
      1 / 0
  except ZeroDivisionError:
      logger.exception("Inference failed")           # Logs message + full traceback automatically
  ```

* **Interactive Debugging (`breakpoint()` & `pdb`):**
  * **Built-in `breakpoint()` (Python 3.7+):** Drops execution directly into Python's interactive debugger (`pdb`) at that line (replaces legacy `import pdb; pdb.set_trace()`). Lets you inspect/mutate live variables, evaluate expressions, and walk the call stack.
  * **Essential `(Pdb)` Commands:**
    * **`n` (Next):** Execute current line; step **over** function calls.
    * **`s` (Step):** Step **into** function call on current line.
    * **`c` (Continue):** Resume execution until the next breakpoint.
    * **`l` (List):** Display source code around the current line.
    * **`p expr` / `pp expr`:** Print / pretty-print variable or expression.
    * **`w` (Where):** Print full call stack trace.
    * **`u` / `d` (Up / Down):** Move up or down one stack frame.
    * **`q` (Quit):** Abort program execution immediately.
  * **Conditional Breakpoints in Loops:** Pause execution *only* on invalid data or anomalies:
  ```python
  def score_chunks(chunks: list[dict]) -> list[float]:
      for c in chunks:
          if c["score"] < 0:
              breakpoint()                   # Pauses ONLY on bad data!
      return [c["score"] for c in chunks]
  ```
  * **Crash-Time Debugging:** Run `pytest --pdb` (drops into pdb at the exact failing test line) or `python -m pdb script.py`.
  * **Environment Control (`PYTHONBREAKPOINT`):** Set `PYTHONBREAKPOINT=0` to disable all `breakpoint()` calls globally without editing code, or set `PYTHONBREAKPOINT=ipdb.set_trace` to swap in a richer debugger.
  * **Production Trap:** Never commit `breakpoint()` to production — in a headless server or Docker container without `stdin`, it hangs the worker indefinitely unless `PYTHONBREAKPOINT=0` is set.
  * **VS Code Alternative:** Click the red gutter dot + press **F5** (Debug) for visual breakpoints, watch variables, and conditional expressions without touching source code.

* **Specialized Collections (`collections`):**
  * **`deque(maxlen=N)`:** $O(1)$ `append`/`appendleft`/`pop`/`popleft` (replaces $O(N)$ `list.insert(0)` / `list.pop(0)`). Setting `maxlen` auto-evicts oldest items (ideal for fixed sliding-window chat buffers).
  * **`defaultdict(factory)`:** Auto-creates missing keys using a callable (`list`, `int`, `set`). Eliminates defensive `KeyError` checks.
  * **Defaultdict Trap:** Merely reading `d["missing"]` *inserts* that key into the dict. Use `d.get(k)` for read-only inspection.
  * **`Counter(iterable)`:** Instant frequency table with `.most_common(k)` and dict arithmetic (`+`, `-`).
  ```python
  from collections import Counter, defaultdict, deque

  win = deque(maxlen=2); win.extend(["m1", "m2", "m3"])  # deque(['m2', 'm3']) — 'm1' auto-evicted
  groups = defaultdict(list); groups["user"].append("Hi") # {'user': ['Hi']} (no KeyError)
  Counter("banana").most_common(2)                        # [('a', 3), ('n', 2)]
  ```

* **Hermetic Testing (`pytest` & `unittest.mock.patch`):**
  * **Zero-Cost Test Discovery:** `pytest` auto-discovers `test_*.py` files and `test_*` functions, using plain `assert`, `pytest.raises(Err)`, `@pytest.fixture`, and `@pytest.mark.parametrize`.
  * **Auto-Restoring Mocks:** Use `unittest.mock.patch` (context manager or decorator) instead of manual monkey patching — it **auto-restores** the original object on exit.
  * **Patch Target Trap:** Patch where the symbol is **imported/used** (`"my_app.fetch"`), not where it was originally defined (`"httpx.get"`).
  ```python
  import pytest
  from unittest.mock import patch

  @pytest.mark.parametrize("text,expected", [("hi", 1), ("hello world", 2)])
  def test_word_count(text, expected):
      assert len(text.split()) == expected

  def test_llm_offline():
      with patch("my_agent.call_openai", return_value="mocked") as mock_fn:
          assert my_agent.run("hi") == "mocked"
          mock_fn.assert_called_once_with("hi")      # Verifies call args; auto-restored on exit
      with pytest.raises(ValueError): int("bad")     # Asserts exception is raised
  ```

* **Regular Expressions (`re`):**
  * **Raw Strings (`r"..."`):** Always use raw strings so backslashes aren't consumed by Python escapes (`\d`, `\b`).
  * **Core Operations:** `re.search()` (first match $\to$ `Match | None`), `re.findall()` (all matches $\to$ `list`), `re.sub()` (replace/redact), and `re.compile()` (caches patterns reused in loops).
  * **Greedy vs. Lazy Trap:** `.*` is **greedy** (matches to the *last* delimiter across the whole text); `.*?` is **lazy/non-greedy** (stops at the *first* closing delimiter — mandatory for extracting ```` ```json ... ``` ```` blocks).
  ```python
  import re
  text = '```json\n{\"a\": 1}\n``` and ```json\n{\"b\": 2}\n```'
  re.findall(r"```json\s*(.*?)\s*```", text, re.DOTALL)  # ['{"a": 1}', '{"b": 2}'] (lazy .*? + DOTALL)
  re.sub(r"\b\d{3}-\d{4}\b", "[REDACTED]", "Call 555-0199")  # 'Call [REDACTED]'
  ```

* **Configuration & Secrets (`python-dotenv`):**
  * **Secret Loading:** Loads `KEY=VALUE` pairs from local `.env` file into `os.environ` at startup via `load_dotenv()`.
  * **Git Hygiene:** Always put `.env` in `.gitignore` and commit a blank `.env.example` template.
  * **Fail-Fast Access:** Use `os.environ["KEY"]` so missing secrets raise `KeyError` immediately at startup.
  ```python
  import os
  from dotenv import load_dotenv

  load_dotenv()                                      # Reads .env into os.environ
  api_key = os.environ["OPENAI_API_KEY"]             # Fails fast with KeyError if missing
  ```

---

<a id="chapter-22"></a>

## 📐 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{22 — Type Hints and Pydantic}}$

* **Static Type Hints & Runtime Non-Enforcement:**
  * **Syntax:** Annotate variables (`x: int = 5`), parameters, and return types (`-> str`).
  * **No Runtime Enforcement:** Standard Python type hints are **never enforced at runtime** (`age: int = "oops"` runs without errors). They serve static checkers (`mypy`, `pyright`), IDE autocompletion, and human documentation.
  ```python
  name: str = "Ada"
  def greet(person: str) -> str: return f"Hello, {person}"
  ```

* **Collections, Optionals & Typing Utilities (Python 3.10+):**
  * **Built-in Generics:** Use standard lowercase collections (`list[int]`, `dict[str, float]`, `tuple[int, int]`) directly without importing `List`, `Dict`, `Tuple` from `typing`.
  * **Union Pipe Operator:** Use `X | None = None` for nullable optional values (replaces `Optional[X]`).
  * **Literal Types:** Use `Literal["fast", "accurate"]` to restrict parameters to specific allowed constant values.
  * **Callable Types:** `Callable[[InType1, InType2], OutType]` specifies function signatures.
  * **`Any` Type:** Use sparingly for unstructured raw JSON payloads where structure cannot be guaranteed.
  ```python
  from typing import Any, Callable, Literal

  scores: list[int] = [90, 75]
  email: str | None = None                                 # optional / nullable
  def set_mode(mode: Literal["fast", "accurate"]) -> None: ...
  embed_fn: Callable[[str], list[float]]                   # function taking str -> list[float]
  ```

* **Pydantic `BaseModel` — Runtime Validation & Coercion:**
  * **Active Boundary Validation:** Unlike `@dataclass`, Pydantic actively validates external data at system boundaries (REST APIs, user forms, LLM outputs) and coerces compatible types (e.g., string `"36"` $\to$ integer `36`).
  * **Field Constraints:** Use `Field(...)` for numeric bounds (`ge`, `le`), string lengths (`min_length`), and pattern regexes.
  * **Custom Validators:** Use `@field_validator` paired with `@classmethod` for custom business rules.
  * **Fail-Fast `ValidationError`:** Invalid payloads raise `ValidationError` with structured error locations pinpointing the exact offending field.
  ```python
  from pydantic import BaseModel, Field, field_validator

  class User(BaseModel):
      name: str = Field(min_length=1)
      age: int = Field(ge=0, le=150)                       # must be 0..150
      email: str | None = None
      roles: list[str] = []

      @field_validator("name")
      @classmethod
      def not_blank(cls, v: str) -> str:
          if not v.strip(): raise ValueError("name cannot be blank")
          return v

  u = User(name="Ada", age="36")                           # coerces "36" -> 36 (int)
  # User(name="  ", age=200)                               # raises ValidationError (both fields!)
  ```

* **Serialization & Deserialization:**
  * **JSON Parsing:** `Model.model_validate_json(raw_json)` validates raw JSON strings directly at the boundary.
  * **Model Export:** `u.model_dump()` exports to a standard Python dictionary; `u.model_dump_json()` exports to a JSON string.
  * **Dict Unpacking:** Rehydrate instances via `Model(**d)`.
  ```python
  u2 = User.model_validate_json('{"name": "Bo", "age": 29}')  # JSON str -> validated User
  d = u2.model_dump()                                         # {'name': 'Bo', 'age': 29, ...}
  s = u2.model_dump_json()                                    # '{"name":"Bo","age":29,...}'
  restored = User(**d)                                        # dict -> validated User
  ```

* **Environment Secrets & Config (`pydantic-settings`):**
  * **Automatic Loading:** Subclass `BaseSettings` to auto-load and validate required environment variables at process startup.
  * **Case-Insensitive Mapping:** Maps attributes to environment variables case-insensitively (`openai_api_key` $\leftrightarrow$ `OPENAI_API_KEY`).
  * **Security Invariant:** Missing required secrets raise `ValidationError` immediately at launch, preventing silent runtime failures in production.
  ```python
  from pydantic_settings import BaseSettings

  class Settings(BaseSettings):
      openai_api_key: str                                  # auto-read from OPENAI_API_KEY env var
      model: str = "gpt-4o-mini"                           # fallback default
  # settings = Settings()                                  # raises ValidationError if secret missing
  ```

---

<a id="chapter-23"></a>

## 🚦 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{23 — Concurrency: Async, Threads and Processes}}$

* **The GIL (Global Interpreter Lock):**
  * **Single Thread Bytecode Execution:** In standard CPython, a mutex ensures only **one thread executes Python bytecode at any given moment**.
  * **CPU-Bound Limitation:** Multithreading in Python does **not** accelerate pure Python CPU math.
  * **I/O GIL Release:** Threads automatically *release* the GIL while waiting on network sockets, file I/O, or sleeping, allowing I/O-bound operations to overlap.

* **Async (`asyncio`) — Default for I/O-Bound AI Workloads:**
  * **Cooperative Multitasking:** Single-threaded event loop (`asyncio.run()`) where coroutines voluntarily yield control at `await` points during network/disk I/O.
  * **Concurrent Fan-Out:** `asyncio.gather(*tasks)` overlaps multiple network requests concurrently.
  * **Background Tasks:** `asyncio.create_task()` schedules background coroutines on the running loop.
  * **Concurrency Throttle:** Use `asyncio.Semaphore(N)` to cap simultaneous outgoing requests and prevent HTTP 429 rate limits.
  * **3 Critical Async Traps:**
    1. **Sequential Await Trap:** Calling `await a(); await b()` executes tasks sequentially — use `asyncio.gather(a(), b())` to run them concurrently.
    2. **Blocking Call Trap:** Calling synchronous blocking functions (`time.sleep()`, `requests.get()`) inside a coroutine freezes the entire thread and stalls all other concurrent tasks.
    3. **Unexecuted Coroutine Trap:** Invoking `main()` without `asyncio.run(main())` merely instantiates a coroutine object without running it.
  ```python
  import asyncio

  sem = asyncio.Semaphore(5)                 # cap max 5 concurrent API calls
  async def fetch(name: str, sec: float) -> str:
      async with sem:
          await asyncio.sleep(sec)           # pauses cleanly; event loop runs others
          return name

  async def main():
      # Overlaps all 3 waits -> finishes in ~2s total (not 6s!)
      res = await asyncio.gather(fetch("A", 2), fetch("B", 2), fetch("C", 2))
      return res

  asyncio.run(main())                        # ['A', 'B', 'C'] in ~2.0s
  ```

* **Threads (`ThreadPoolExecutor`) — For Legacy Blocking I/O:**
  * **Shared Memory Space:** Multiple OS threads sharing process heap memory (GIL-bound).
  * **When to Use:** Use for I/O-bound operations when working with third-party libraries that lack `async` APIs (e.g., standard `urllib`, legacy database drivers, blocking file disk reads).
  ```python
  from concurrent.futures import ThreadPoolExecutor
  import urllib.request

  def download(url: str) -> bytes:
      return urllib.request.urlopen(url).read()[:50]

  with ThreadPoolExecutor(max_workers=3) as pool:
      results = list(pool.map(download, ["https://example.com"] * 3))
  ```

* **Processes (`ProcessPoolExecutor`) — For CPU-Bound Work:**
  * **Multi-Core Parallelism:** Spawns independent OS child processes, each with its **own Python interpreter, distinct memory space, and separate GIL**.
  * **Cost & Requirement:** Higher memory and process-spawn overhead. Always protect execution with `if __name__ == "__main__":` to prevent fork bombs on Windows/macOS.
  ```python
  from concurrent.futures import ProcessPoolExecutor

  def heavy(n: int) -> int:
      return sum(i * i for i in range(n))

  if __name__ == "__main__":
      with ProcessPoolExecutor() as pool:
          results = list(pool.map(heavy, [1_000_000, 1_000_000]))
  ```

* **Concurrency Decision Architecture:**
  * **I/O-Bound (LLM APIs, Database queries, Microservices):** Default to **`asyncio`** (lightweight, non-blocking). Use `ThreadPoolExecutor` only if third-party libraries are synchronous.
  * **CPU-Bound Pure Python (Heavy text parsing, regex extraction across gigabytes):** Use **`ProcessPoolExecutor`** to distribute work across CPU cores.
  * **Heavy Numeric/Tensor Math (Embeddings, Matrix Multiplication):** Use **NumPy / PyTorch** — their underlying C/CUDA routines execute outside Python bytecode and bypass the GIL automatically.

---

<a id="chapter-24"></a>

## 🌐 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{24 — AI Essentials: NumPy and HTTP}}$

* **NumPy Basics & Vectorization:**
  * **Contiguous C Memory:** Stores homogeneous numbers in contiguous C-arrays (`np.ndarray`), eliminating Python object boxing overhead.
  * **SIMD Vectorization:** Executes mathematical operations across entire arrays simultaneously in C/BLAS SIMD instructions — 50–100x faster than standard Python `for` loops.
  * **Array Properties:** Inspect dimensions via `.shape` and data type via `.dtype`.
  * **Looping Anti-Pattern:** Never iterate over large numeric arrays in pure Python `for` loops — pointer chasing destroys memory cache locality and tanks performance.
  ```python
  import numpy as np
  a = np.array([1, 2, 3], dtype=np.float32)       # 1-D vector; a.shape -> (3,), a.dtype -> float32
  m = np.array([[1, 2], [3, 4]])                  # 2-D matrix; m.shape -> (2, 2)
  a * 10, a.mean(), a.sum(), a.max()              # array([10.,20.,30.]), 2.0, 6.0, 3.0
  float(np.dot(a, a)), float(a @ a)               # 14.0, 14.0 (vectorized dot product)
  ```

* **Cosine Similarity, Embeddings & RAG Core:**
  * **Embeddings:** Dense numeric vectors representing semantic meaning in high-dimensional space.
  * **Cosine Similarity Metric:** Measures angular alignment between two vectors in the range `[-1, 1]` (`+1` = identical meaning, `0` = orthogonal/unrelated, `-1` = diametrically opposed).
  * **Length Invariance:** Normalizes by vector magnitude, ensuring short sentences and long paragraphs on the same topic produce high similarity scores.
  * **Vector Database & RAG Pipeline:** Vector databases (pgvector, Pinecone, Qdrant) index millions of chunk embeddings; RAG systems retrieve top-$k$ nearest neighbors to inject as context into LLM prompts.
  ```python
  def cosine_sim(u: np.ndarray, v: np.ndarray) -> float:
      return float(np.dot(u, v) / (np.linalg.norm(u) * np.linalg.norm(v)))

  dog, puppy, mkt = np.array([0.9, 0.1, 0.0]), np.array([0.8, 0.2, 0.0]), np.array([0.0, 0.1, 0.9])
  round(cosine_sim(dog, puppy), 3), round(cosine_sim(dog, mkt), 3)  # 0.985, 0.135
  ```

* **Synchronous HTTP (`requests`):**
  * **Simple Blocking Requests:** Ideal for quick CLI scripts, offline utilities, and synchronous integration tests.
  * **JSON Auto-Handling:** Passing `json={...}` automatically serializes dictionaries and sets the `Content-Type: application/json` header.
  * **Mandatory Timeout Trap:** Always specify an explicit `timeout=...`. Without it, network drops or hung servers freeze your process indefinitely.
  * **Status Validation Trap:** Always invoke `resp.raise_for_status()` before calling `resp.json()`. Otherwise, 4xx/5xx HTML error pages are forwarded to the JSON parser, masking the underlying HTTP failure.
  ```python
  import requests
  r = requests.post(
      "https://httpbin.org/post",
      json={"name": "Ada"},
      headers={"Authorization": "Bearer SECRET"},
      timeout=10,
  )
  r.raise_for_status()                            # raises HTTPError on 4xx/5xx
  data = r.json()                                 # parses JSON body -> dict
  ```

* **Asynchronous HTTP (`httpx`) & SSE Streaming:**
  * **Connection Pooling:** Reuse a single `httpx.AsyncClient(timeout=10.0)` context manager to maintain open TCP/TLS connections across concurrent coroutines.
  * **Concurrent HTTP Fan-Out:** Pass multiple async requests into `asyncio.gather()` to overlap network latency.
  * **Server-Sent Events (SSE) Streaming:** Use `async with client.stream(...) as resp:` and `async for chunk in resp.aiter_text():` to stream LLM completion tokens in real-time.
  ```python
  import asyncio, httpx

  async def get_todo(client: httpx.AsyncClient, n: int) -> str:
      r = await client.get(f"https://jsonplaceholder.typicode.com/todos/{n}")
      r.raise_for_status()
      return r.json()["title"]

  async def main():
      async with httpx.AsyncClient(timeout=10.0) as client:   # pooled async client
          return await asyncio.gather(*(get_todo(client, i) for i in range(1, 6)))
  # asyncio.run(main())                                       # 5 calls overlapped
  ```

* **Secrets Management via Environment Variables:**
  * **Zero Hardcoded Secrets:** Never hardcode API keys or credentials directly into source files.
  * **Fail-Fast Loading:** Retrieve secrets from `os.environ` (or `.env` via `python-dotenv`) and raise an immediate exception if missing.
  ```python
  import os
  api_key = os.environ.get("OPENAI_API_KEY")
  if not api_key: raise RuntimeError("Set OPENAI_API_KEY first")
  headers = {"Authorization": f"Bearer {api_key}"}
  ```

---

<a id="chapter-25"></a>

## 🏆 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{25 — Milestone: Typed API CLI Tool}}$

* **Environment Setup & Dependency Isolation:**
  * **Virtual Environment:** Always isolate project dependencies inside a local `.venv`.
  * **Core Production Stack:** Install `httpx` (async HTTP), `pydantic` (runtime boundary validation), and `tenacity` (resilience and retry decorators), then freeze dependencies to `requirements.txt`.
  ```powershell
  python -m venv .venv; .\.venv\Scripts\Activate.ps1
  pip install httpx pydantic tenacity && pip freeze > requirements.txt
  ```

* **The 3 Guarded Production Boundaries:**
  * **1. Network Boundary (`httpx` + `@retry`):**
    * Managed context manager `async with httpx.AsyncClient(timeout=10)` prevents socket leaks and connection hangs.
    * `resp.raise_for_status()` traps HTTP 4xx/5xx errors immediately.
    * `@retry` (`tenacity`) automatically retries transient network dropouts (3 attempts with 1s fixed wait).
  * **2. Data Shape Boundary (`Pydantic`):**
    * `Todo(**resp.json())` validates external API payloads against a `BaseModel` schema at the ingestion boundary.
    * Raises `ValidationError` instantly on API drift, missing keys, or type mismatches.
  * **3. Orchestration Boundary (`asyncio.gather` + Chained Exceptions):**
    * `asyncio.gather(*tasks)` overlaps multiple network requests concurrently.
    * Outer `try/except` wraps lower-level errors in a domain exception (`raise TodoError(...) from err`), preserving root-cause tracebacks.

* **Complete Production CLI Reference (`main.py`):**
  * Combines the `__name__ == "__main__"` execution guard, async fan-out, automated retries, context managers, custom chained exceptions, Pydantic validation, ternary expressions, and aligned f-string formatting (`[:40]:<40`).
  ```python
  import asyncio, httpx
  from pydantic import BaseModel
  from tenacity import retry, stop_after_attempt, wait_fixed

  URL = "https://jsonplaceholder.typicode.com/todos/{id}"

  class Todo(BaseModel):
      userId: int; id: int; title: str; completed: bool

  class TodoError(Exception): pass

  @retry(stop=stop_after_attempt(3), wait=wait_fixed(1))
  async def fetch_todo(todo_id: int) -> Todo:
      async with httpx.AsyncClient(timeout=10) as client:
          resp = await client.get(URL.format(id=todo_id))
          resp.raise_for_status()                        # 4xx/5xx -> triggers @retry
          return Todo(**resp.json())                     # runtime schema boundary

  async def main() -> None:
      try:
          todos = await asyncio.gather(*(fetch_todo(i) for i in range(1, 4)))
      except Exception as err:
          raise TodoError(f"Failed to fetch todos: {err}") from err  # chained domain error

      for t in todos:
          status = "done" if t.completed else "pending"
          print(f"[{t.id}] {t.title[:40]:<40} — {status}")  # e.g. [1] delectus aut autem ... — pending

  if __name__ == "__main__":
      asyncio.run(main())                                # entry guard + event loop
  ```

---

> [!TIP]
> ### 🎓 $\color{#2E7D32}{\textsf{Phase 0.1 Complete — Ready for Next Steps}}$
> You now have a complete, non-lossy, fast-path Python reference for **Phase 0.1** ready for quick revision anytime. Ready whenever you want to start **Phase 0.2 (PyTorch)** or test yourself on any topic!
