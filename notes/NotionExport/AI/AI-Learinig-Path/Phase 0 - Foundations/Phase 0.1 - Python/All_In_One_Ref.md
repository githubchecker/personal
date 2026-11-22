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

* $\color{#0288D1}\blacktriangleright$ **Execution Pipeline:**
  * $\color{#0288D1}\bullet$ **Source Code:** Reads human-readable `.py` source files.
  * $\color{#0288D1}\bullet$ **Bytecode Compilation:** Compiles to portable bytecode (cached as `.pyc` inside `__pycache__`).
  * $\color{#0288D1}\bullet$ **PVM Execution:** The **Python Virtual Machine** executes bytecode instructions directly on CPU/RAM.

* $\color{#00897B}\blacktriangleright$ **PATH & Verification:**
  * $\color{#0288D1}\bullet$ The OS searches directories listed in the `PATH` environment variable to locate `python.exe`.
  * $\color{#0288D1}\bullet$ Always ensure `Add python.exe to PATH` was checked during Windows installation.
  ```powershell
  python --version   # or 'py --version' on Windows
  ```

* $\color{#BF360C}\blacktriangleright$ **REPL vs. Script Execution:**
  * $\color{#0288D1}\bullet$ **Interactive REPL (`>>>`):** Run `python` alone for an immediate scratchpad; exit with `exit()` or `Ctrl+Z` + Enter.
  * $\color{#0288D1}\bullet$ **Script Mode:** Run `python main.py` to execute complete script files.

* $\color{#4A148C}\blacktriangleright$ **Virtual Environments (`venv`):**
  * $\color{#0288D1}\bullet$ **Dependency Isolation:** Isolates third-party packages into a local `site-packages` directory, preventing version collisions.
  * $\color{#0288D1}\bullet$ **Mechanism:** Creates lightweight binary stubs + `pyvenv.cfg` pointing to base Python.
  * $\color{#0288D1}\bullet$ **Activation:** Temporarily prepends `.venv\Scripts` to the active terminal's `PATH`.

* $\color{#1B5E20}\blacktriangleright$ **Core `venv` Lifecycle:**
  ```powershell
  python -m venv .venv                 # Create environment (-m runs stdlib module as script)
  .\.venv\Scripts\Activate.ps1         # Activate (PowerShell) | CMD: activate.bat | Unix: source .venv/bin/activate
  python -c "import sys; print(sys.prefix)"  # Verify active venv path
  deactivate                           # Exit environment
  ```
  * $\color{#D32F2F}\bullet$ **PowerShell Execution Policy Trap:** If `Activate.ps1` raises `PSSecurityException`, run once:
    ```powershell
    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
    ```

* $\color{#00897B}\blacktriangleright$ **Package Management (`pip`):**
  * $\color{#0288D1}\bullet$ Always install packages only while `(.venv)` is active.
  * $\color{#0288D1}\bullet$ Export and reinstall dependencies using `requirements.txt`:
  ```powershell
  python -m pip install --upgrade pip
  pip install requests                 # Installs into .venv/Lib/site-packages
  pip freeze > requirements.txt        # Export pinned versions
  pip install -r requirements.txt      # Reproduce environment on another machine
  ```

* $\color{#BF360C}\blacktriangleright$ **Git Hygiene:**
  * $\color{#2E7D32}\bullet$ **Always Commit:** `requirements.txt`.
  * $\color{#D32F2F}\bullet$ **Never Commit:** `.venv/` or cached bytecode:
  ```gitignore
  .venv/
  __pycache__/
  *.pyc
  ```

* $\color{#4A148C}\blacktriangleright$ **IDE & Syntax Rules:**
  * $\color{#0288D1}\bullet$ **VS Code Interpreter:** `Ctrl+Shift+P` $\to$ `Python: Select Interpreter` $\to$ pick `.venv\Scripts\python.exe`.
  * $\color{#0288D1}\bullet$ **Code Blocks:** Defined strictly by **4 spaces of indentation** (no curly braces `{}`). Comments start with `#`.
  * $\color{#0288D1}\bullet$ **Tooling Ecosystem:** `venv` (standard library default), `uv` (ultra-fast Rust replacement), `conda` (for non-Python C/CUDA system binaries).

---

<a id="chapter-02"></a>

## 📗 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{02 — Variables, Types and Operators}}$

* $\color{#0288D1}\blacktriangleright$ **Dynamic Typing & Memory Model:**
  * $\color{#0288D1}\bullet$ **Name-Binding Model:** Variables are untyped names pointing to typed objects in heap memory.
  * $\color{#0288D1}\bullet$ **Reassignment:** Assigning a new value moves the pointer to a new memory address.

* $\color{#00897B}\blacktriangleright$ **Naming Conventions & Constants:**
  * $\color{#0288D1}\bullet$ **Variables:** Use `snake_case` (e.g., `model_name`, `token_count`).
  * $\color{#0288D1}\bullet$ **Constants:** Use `ALL_CAPS` by convention (e.g., `MAX_RETRIES = 3`); Python has no native `const` keyword.
  * $\color{#0288D1}\bullet$ **Identifier Rules:** Case-sensitive; must start with a letter or `_`; reserved keywords cannot be used.

* $\color{#BF360C}\blacktriangleright$ **Shorthand Assignments:**
  ```python
  a, b = 10, 20     # Multiple assignment
  a, b = b, a       # Atomic swap without temporary variable
  x = y = z = 0     # Chained assignment (safe for immutables)
  x += 1; x *= 2    # Augmented assignment
  ```
  * $\color{#D32F2F}\bullet$ **Chained Mutable Trap:** `a = b = []` points both variables to the *exact same* list in memory. Always initialize mutables separately: `a, b = [], []`.

* $\color{#4A148C}\blacktriangleright$ **Core Built-in Types:**
  * $\color{#0288D1}\bullet$ **`int`:** Arbitrary-precision integer (never overflows memory).
  * $\color{#0288D1}\bullet$ **`float`:** 64-bit IEEE 754 floating-point number.
  * $\color{#0288D1}\bullet$ **`str`:** Immutable sequence of Unicode characters.
  * $\color{#0288D1}\bullet$ **`bool`:** Subclass of `int` (`True == 1`, `False == 0`).
  * $\color{#0288D1}\bullet$ **`NoneType`:** The `None` singleton representing the absence of a value (distinct from `0`, `False`, `""`).

* $\color{#1B5E20}\blacktriangleright$ **Type Inspection & Casting:**
  * $\color{#2E7D32}\bullet$ **Type Checking:** Prefer `isinstance(x, int)` over `type(x) == int` (respects subclass inheritance).
  * $\color{#0288D1}\bullet$ **Explicit Conversion:** `int()`, `float()`, `str()`, `bool()`. Python performs **no implicit type coercion** (`"3" + 5` raises `TypeError`).
  * $\color{#D32F2F}\bullet$ **Float String Cast Trap:** `int("42.8")` raises `ValueError`. Cast decimal strings via float: `int(float("42.8"))`.

* $\color{#00897B}\blacktriangleright$ **Operators & Short-Circuit Evaluation:**
  * $\color{#0288D1}\bullet$ **Division (`/` vs `//`):** `/` **always returns a float** (e.g. `9 / 3 -> 3.0`); `//` performs floor division (drops remainder: `9 // 3 -> 3`).
  * $\color{#0288D1}\bullet$ **Modulo & Exponent:** `%` calculates remainder; `**` computes powers (`2 ** 8 -> 256`).
  * $\color{#0288D1}\bullet$ **Short-Circuit Evaluation:** `A and B` skips `B` if `A` is falsy; `A or B` skips `B` if `A` is truthy (ideal for safe guards: `if client is not None and client.ready():`).

* $\color{#BF360C}\blacktriangleright$ **Float Precision & Comparison:**
  * $\color{#D32F2F}\bullet$ **Binary Rounding Trap:** `0.1 + 0.2 == 0.3` evaluates to `False` (`0.30000000000000004`).
  * $\color{#2E7D32}\bullet$ **Tolerance Comparison:**
  ```python
  import math
  abs(a - b) < 1e-9                               # abs() prevents negative-diff false positives
  math.isclose(a, b, rel_tol=1e-9, abs_tol=1e-12) # Preferred stdlib approach
  ```

* $\color{#4A148C}\blacktriangleright$ **Identity (`is`) vs. Equality (`==`):**
  * $\color{#0288D1}\bullet$ **`==`:** Compares **values** (do these objects hold equivalent data?).
  * $\color{#0288D1}\bullet$ **`is`:** Compares **memory address** identity (`id(a) == id(b)`).
  * $\color{#2E7D32}\bullet$ **Singleton Rule:** Always check `None` using `is None` / `is not None` (PEP 8).
  * $\color{#D32F2F}\bullet$ **Integer Caching Trap:** Python caches small integers (`-5` to `256`). Never rely on `is` for numerical comparison.
  ```python
  a, b = [1, 2], [1, 2]; c = a
  a == b  # True  (same content)
  a is b  # False (different objects)
  c is a  # True  (same object)
  ```

* $\color{#1B5E20}\blacktriangleright$ **Truthiness & Falsy Values:**
  * $\color{#0288D1}\bullet$ **All Falsy Objects:** `False`, `None`, numeric zeros (`0`, `0.0`), empty collections (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`).
  * $\color{#0288D1}\bullet$ **Truthy Objects:** Everything else (including non-empty strings `"0"`, `"False"`, `" "`, and non-empty collections `[0]`, `{"k": False}`).

---

<a id="chapter-03"></a>

## 📙 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{03 — Strings In Depth}}$

* $\color{#0288D1}\blacktriangleright$ **Immutability & Memory Behavior:**
  * $\color{#0288D1}\bullet$ **No In-Place Mutation:** Strings cannot be changed in place (`s[0] = "x"` raises `TypeError`).
  * $\color{#0288D1}\bullet$ **New Allocations:** Any string operation or method returns a brand-new string object.
  ```python
  s = "hello"
  # s[0] = "H"                              # TypeError: 'str' object does not support item assignment
  s = "H" + s[1:]                          # Idiomatic replacement -> 'Hello' (new object)
  ```

* $\color{#00897B}\blacktriangleright$ **Literals & Escaping:**
  * $\color{#0288D1}\bullet$ **Quotes:** Single `'...'` and double `"..."` quotes are completely identical.
  * $\color{#0288D1}\bullet$ **Multi-line Strings:** Triple quotes (`'''` or `"""`) span multiple lines (preserves newlines and indentation; ideal for prompt templates and docstrings).
  * $\color{#0288D1}\bullet$ **Raw Strings (`r"..."`):** Treats backslashes literally (prevents escape interpretation; mandatory for regex and Windows file paths).
  ```python
  path = r"C:\Users\notes\data.txt"       # Backslashes treated literally
  multiline = """Prompt:
  Summarize this text."""
  ```

* $\color{#BF360C}\blacktriangleright$ **Indexing & Slicing (`s[start:stop:step]`):**
  * $\color{#0288D1}\bullet$ **Indices:** 0-based forward (`0` to `len-1`), negative from end (`-1` to `-len`).
  * $\color{#0288D1}\bullet$ **Interval:** Half-open interval `[start, stop)` (`start` included, `stop` excluded).
  * $\color{#0288D1}\bullet$ **Boundary Safety:** Index out-of-range raises `IndexError`; **slicing never raises `IndexError`** (safely clips to boundaries).
  ```python
  s = "Python"
  s[0], s[-1], s[1:4], s[:2], s[2:], s[::2], s[::-1]  # 'P', 'n', 'yth', 'Py', 'thon', 'Pto', 'nohtyP'
  s[50:100]                                # '' (safe; no IndexError)
  ```

* $\color{#4A148C}\blacktriangleright$ **Categorized String Methods:**
  * $\color{#0288D1}\bullet$ **`.strip()`:** Trims leading and trailing whitespace, tabs, and newlines.
  * $\color{#0288D1}\bullet$ **`.split(sep)`:** Splits string into a `list` of tokens (e.g., `s.split(",")`).
  * $\color{#0288D1}\bullet$ **`sep.join(iterable)`:** Glues strings together (**$O(N)$ fast single allocation**).
  * $\color{#0288D1}\bullet$ **`.replace(old, new)`:** Replaces all occurrences with a new substring.
  * $\color{#0288D1}\bullet$ **`.startswith(pre)` / `.endswith(suf)`:** Safe prefix/suffix boolean check.
  * $\color{#D32F2F}\bullet$ **Lookup Miss Trap:** `.find(sub)` returns `-1` on miss; `.index(sub)` raises `ValueError`.

* $\color{#0288D1}\blacktriangleright$ **Loop Concatenation Performance:**
  * $\color{#D32F2F}\bullet$ **The `+=` Trap:** Repeatedly concatenating strings in a loop with `+=` creates $O(N^2)$ memory copying overhead.
  * $\color{#2E7D32}\bullet$ **The `join()` Idiom:** Collect chunks in a list and call `''.join(chunks)` for $O(N)$ single-pass memory allocation.
  ```python
  pieces = [f"chunk_{i}" for i in range(1000)]
  text = "".join(pieces)                   # O(N) — optimal performance
  ```

* $\color{#00897B}\blacktriangleright$ **f-strings (`f"..."`):**
  * $\color{#0288D1}\bullet$ Evaluates expressions inline and formats values with specifiers (`:spec`):
  ```python
  name, val, pct = "Ada", 42.6789, 0.85
  f"{name} score: {val:.2f}"               # 'Ada score: 42.68' (2 decimal places)
  f"{pct:.1%}"                             # '85.0%' (percentage)
  f"{val=}"                                # 'val=42.6789' (debug shorthand, Python 3.8+)
  f"{1000000:_}"                           # '1_000_000' (thousands separator)
  f"{'Title':^20}"                         # '       Title        ' (centered in 20 chars)
  f"Price: {val:.2f} | Pct: {pct:.0%}"     # compound format
  ```
  * $\color{#0288D1}\bullet$ **Key Specifiers:** `.Nf` (N decimals), `.N%` (percent), `_` or `,` (thousands separator), `^` (center), `<` (left), `>` (right).
  * $\color{#D32F2F}\bullet$ **Literal Braces Trap:** Escape curly braces by doubling them: `f"{{key}}"` $\to$ `'{key}'`.

---

<a id="chapter-04"></a>

## 🗂️ $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{04 — Lists and Tuples}}$

* $\color{#0288D1}\blacktriangleright$ **Lists vs. Tuples (Core Contrast):**
  * $\color{#0288D1}\bullet$ **`list` (`[...]`):** Mutable dynamic array; resizeable; supports in-place modifications.
  * $\color{#0288D1}\bullet$ **`tuple` (`(...)`):** Immutable fixed sequence; ~20% less memory; **hashable** (usable as dictionary keys / set members).
  * $\color{#0288D1}\bullet$ **Shared Features:** 0-based & negative indexing, `len()`, `in` membership, mixed types, and nesting.
  * $\color{#D32F2F}\bullet$ **Single-Element Tuple Trap:** `(42)` is just `int 42`. A trailing comma `(42,)` is **mandatory** to form a 1-tuple!
  ```python
  fruits = ["apple", "banana", "cherry"]
  nested = [[1, 2], [3, 4]]              # nested[1][0] -> 3
  point = (3, 4)                         # point[0] = 9 -> TypeError (immutable)
  single = (42,)                         # trailing comma mandatory
  ```

* $\color{#00897B}\blacktriangleright$ **Slicing (`seq[start:stop:step]`):**
  * $\color{#0288D1}\bullet$ **Half-Open Interval:** `[start, stop)` (`length = stop - start`; `seq[:k] + seq[k:] == seq`).
  * $\color{#0288D1}\bullet$ **Shallow Copy:** Slicing always returns a **new** shallow copy.
  * $\color{#0288D1}\bullet$ **Boundary Safety:** Slicing safely clips out-of-bounds indices without raising `IndexError`.
  * $\color{#D32F2F}\bullet$ **Negative Step Trap:** With negative step (`step < 0`), `start` must be greater than `stop`, otherwise Python returns an empty list `[]`.
  ```python
  d = ["A", "B", "C", "D", "E", "F"]
  d[:3], d[2:], d[-2:], d[:-2]           # ['A','B','C'], ['C','D','E','F'], ['E','F'], ['A','B','C','D']
  d[::2], d[::-1], d[4:1:-1]             # ['A','C','E'], reversed copy, ['E','D','C']
  d[1:4:-1], d[50:100]                   # [], [] (directional mismatch / out-of-bounds clipped safely)
  HEAD = slice(0, 3); d[HEAD]            # reusable slice() object -> ['A', 'B', 'C']
  ```

* $\color{#BF360C}\blacktriangleright$ **Mutable Slice Assignment (Lists Only):**
  * $\color{#0288D1}\bullet$ Modify, expand, shrink, insert, or clear segments in place while preserving the list's object `id()`.
  * $\color{#D32F2F}\bullet$ **Extended Slice Trap:** Extended slices (`step != 1`) require an **exact length match** on replacement (`ValueError` otherwise).
  ```python
  a = ["a", "b", "c", "d"]
  a[1:3] = [20, 30, 40]                  # expands segment in place -> ['a', 20, 30, 40, 'd']
  a[1:4] = []                            # shrinks list -> ['a', 'd']
  ```

* $\color{#4A148C}\blacktriangleright$ **In-Place Mutation vs. New Copies:**
  * $\color{#0288D1}\bullet$ **`.sort()` vs `sorted()`:** `.sort()` mutates list in place ($O(N \log N)$, returns `None`); `sorted()` returns a **new** sorted list (works on any iterable).
  * $\color{#0288D1}\bullet$ **`.reverse()` vs `reversed()`:** `.reverse()` mutates in place (returns `None`); `reversed()` returns a lazy reverse iterator.
  * $\color{#D32F2F}\bullet$ **The `None` Assignment Trap:** Writing `nums = nums.sort()` overwrites your list with `None`!

* $\color{#1B5E20}\blacktriangleright$ **Core List Methods & Complexity:**
  * $\color{#0288D1}\bullet$ **`.append(x)`:** Appends item to end (**$O(1)$ amortized**).
  * $\color{#0288D1}\bullet$ **`.extend(iterable)`:** Appends all items from iterable (**$O(K)$**).
  * $\color{#0288D1}\bullet$ **`.pop()`:** Removes and returns last element (**$O(1)$**).
  * $\color{#D32F2F}\bullet$ **Front Manipulation Trap:** `.insert(0, x)` and `.pop(0)` force shifting all $N$ elements in memory (**$O(N)$ penalty**). Use `collections.deque` for $O(1)$ front operations!

* $\color{#00897B}\blacktriangleright$ **Shallow vs. Deep Copies:**
  * $\color{#0288D1}\bullet$ **Shallow Copy (`list.copy()`, `lst[:]`, `list(lst)`):** Duplicates the outer container, but nested mutable objects remain shared pointers.
  * $\color{#0288D1}\bullet$ **Deep Copy (`copy.deepcopy(lst)`):** Recursively clones all nested objects in memory, ensuring total isolation.
  ```python
  import copy
  orig = [[1, 2], [3, 4]]
  shallow = orig.copy(); shallow[0].append(99)  # mutates BOTH orig and shallow!
  deep = copy.deepcopy(orig); deep[0].append(100) # mutates ONLY deep
  ```

* $\color{#BF360C}\blacktriangleright$ **Sequence Unpacking & Star Operator (`*`):**
  * $\color{#0288D1}\bullet$ Unpack collections directly into variables; variable count must match length exactly.
  * $\color{#0288D1}\bullet$ Use `*rest` to gather remaining items into a list:
  ```python
  first, *middle, last = [10, 20, 30, 40, 50]
  # first=10, middle=[20, 30, 40], last=50
  ```

---

<a id="chapter-05"></a>

## 🗃️ $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{05 — Dictionaries and Sets}}$

* $\color{#0288D1}\blacktriangleright$ **Dictionaries (`dict`) & Key Hashability:**
  * $\color{#0288D1}\bullet$ **Core Model:** Average $O(1)$ hash table mapping `key: value` pairs.
  * $\color{#0288D1}\bullet$ **Value Flexibility:** Values can be any Python object (strings, numbers, lists, functions, nested dicts).
  * $\color{#0288D1}\bullet$ **Key Requirements:** Keys **must be immutable and hashable** (`str`, `int`, `float`, `tuple`, `frozenset`).
  * $\color{#D32F2F}\bullet$ **Unhashable Key Trap:** Mutable types (`list`, `dict`, `set`) cannot be keys (`TypeError: unhashable type`).
  ```python
  d = {"name": "Ada", "age": 36}
  # d[[1, 2]] = "bad"                      # TypeError: unhashable type: 'list'
  ```

* $\color{#00897B}\blacktriangleright$ **Safe Lookups & Nested Traversal:**
  * $\color{#0288D1}\bullet$ **Direct Lookup:** `d[k]` returns value; raises `KeyError` if key is missing.
  * $\color{#0288D1}\bullet$ **Safe Lookup:** `d.get(k, default)` returns fallback without mutating the dictionary.
  * $\color{#D32F2F}\bullet$ **Nested `None` Trap:** `d.get("profile", {}).get("font")` crashes with `AttributeError` if `"profile"` exists with value `None`. Guard with `(d.get("profile") or {}).get("font")`.
  ```python
  user = {"name": "Bo", "profile": None}
  user.get("email", "n/a")                 # 'n/a' (safe fallback; user unchanged)
  (user.get("profile") or {}).get("font", "Inter")  # 'Inter' (safe even when value is None)
  ```

* $\color{#BF360C}\blacktriangleright$ **Mutating, Merging & `setdefault()`:**
  * $\color{#0288D1}\bullet$ **Add/Overwrite:** `d[k] = v`
  * $\color{#0288D1}\bullet$ **Deletion:** `del d[k]` (raises `KeyError` if missing).
  * $\color{#0288D1}\bullet$ **Safe Pop:** `d.pop(k, default)` removes key and returns value safely.
  * $\color{#0288D1}\bullet$ **LIFO Pop:** `d.popitem()` removes and returns the last inserted `(key, value)` pair.
  * $\color{#0288D1}\bullet$ **Dictionary Union (Python 3.9+):** `d1 | d2` creates a **new** dict (right-hand operand wins on conflict); `d1 |= d2` mutates in place.
  * $\color{#0288D1}\bullet$ **`.get()` vs. `.setdefault()`:** `.get()` is read-only; `d.setdefault(k, default)` **inserts** `d[k] = default` if missing and returns it.
  ```python
  cfg = {"model": "gpt-4o", "temp": 0.7} | {"temp": 0.2}  # {'model': 'gpt-4o', 'temp': 0.2}
  temp = cfg.pop("temp", 0.0)             # returns 0.2, removes key
  cfg.setdefault("timeout", 30)           # inserts 'timeout': 30
  ```

* $\color{#4A148C}\blacktriangleright$ **Dynamic Views & Iteration:**
  * $\color{#0288D1}\bullet$ **Membership:** `k in d` checks **keys** in $O(1)$ time; `v in d.values()` checks values in $O(N)$ time.
  * $\color{#0288D1}\bullet$ **Looping:** `for k, v in d.items():` unpacks keys and values simultaneously.
  * $\color{#D32F2F}\bullet$ **Mutation During Iteration Trap:** Adding or deleting keys while iterating over `d` or `d.keys()` raises `RuntimeError: dictionary changed size during iteration`. Always iterate over a copy: `for k in list(d):`.

* $\color{#1B5E20}\blacktriangleright$ **Sets (`set`) & Fast Lookups:**
  * $\color{#0288D1}\bullet$ **Core Model:** Unordered collection of unique, hashable items. Backed by hash table ($O(1)$ membership `in`).
  * $\color{#0288D1}\bullet$ **Literal vs. Dict:** `{1, 2}` creates a set, but `{}` creates an **empty dictionary**. Use `set()` for an empty set.
  * $\color{#0288D1}\bullet$ **Set Algebra:** Union `s1 | s2`, Intersection `s1 & s2`, Difference `s1 - s2`, Symmetric Difference `s1 ^ s2`.
  * $\color{#0288D1}\bullet$ **`frozenset`:** Immutable, hashable set (usable as dictionary keys or nested set elements).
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

* $\color{#0288D1}\blacktriangleright$ **`if / elif / else` Branching:**
  * $\color{#0288D1}\bullet$ **Indentation:** 4 spaces strictly define blocks.
  * $\color{#0288D1}\bullet$ **Chained Comparisons:** Supports natural mathematical chaining: `18 <= age < 65`.
  * $\color{#2E7D32}\bullet$ **Float Equality:** Always compare floats using `math.isclose()` instead of `==`.
  ```python
  import math
  age, val = 25, 0.1 + 0.2
  if 18 <= age < 65 and math.isclose(val, 0.3):
      grade = "Pass"
  ```

* $\color{#00897B}\blacktriangleright$ **Truth Value Testing Protocol (`bool(obj)`):**
  * $\color{#0288D1}\bullet$ **Evaluation Order:** Calls `obj.__bool__()` $\to$ falls back to `len(obj) != 0` via `__len__()` $\to$ defaults to `True`.
  * $\color{#2E7D32}\bullet$ **PEP 8 Idiom:** Prefer `if not items:` over `if len(items) == 0:`; prefer `if is_active:` over `if is_active == True:`.
  * $\color{#0288D1}\bullet$ **All Falsy Objects:** `False`, `None`, numeric zeros (`0`, `0.0`), empty collections (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`).
  * $\color{#D32F2F}\bullet$ **Trap 1 (String Literals):** `"0"` and `"False"` are non-empty strings and evaluate to `True`!
  * $\color{#D32F2F}\bullet$ **Trap 2 (Whitespace):** `"   "` evaluates to `True` — always use `.strip()` first.
  * $\color{#D32F2F}\bullet$ **Trap 3 (Non-Empty Containers):** `[None]`, `[0]`, and `{"k": False}` contain items and evaluate to `True`.
  * $\color{#D32F2F}\bullet$ **Trap 4 (Negative Numbers):** `-1` and `-0.5` are truthy numbers.
  * $\color{#D32F2F}\bullet$ **Trap 5 (Optional Parameter Bug):** `temp = temperature or 0.7` silently clobbers valid `0.0` — always check `if temperature is not None:`.

* $\color{#BF360C}\blacktriangleright$ **Conditional Expression (Ternary):**
  * $\color{#0288D1}\bullet$ **Syntax:** `val = true_expr if condition else false_expr`
  * $\color{#0288D1}\bullet$ Evaluates lazily (only executes the branch that matches).
  ```python
  status = "valid" if score >= 0.8 else "flagged"
  ```

* $\color{#4A148C}\blacktriangleright$ **`for` Loops & Iteration Helpers:**
  * $\color{#0288D1}\bullet$ Iterates over any iterable object (lists, strings, dicts, generators).
  * $\color{#0288D1}\bullet$ **`range(start, stop, step)`:** Half-open interval `[start, stop)` generated lazily in $O(1)$ memory.
  * $\color{#0288D1}\bullet$ **`enumerate(seq, start=0)`:** Yields `(index, item)` pairs (eliminates manual counter variables).
  * $\color{#0288D1}\bullet$ **`zip(*iterables, strict=True)`:** Pairs elements across multiple sequences; `strict=True` raises `ValueError` if lengths differ.
  ```python
  models = ["gpt-4o", "claude-3-5"]
  costs = [0.005, 0.003]
  for i, (m, c) in enumerate(zip(models, costs, strict=True), start=1):
      print(f"#{i}: {m} costs {c}")
  ```

* $\color{#1B5E20}\blacktriangleright$ **`while` Loops & Loop Control:**
  * $\color{#0288D1}\bullet$ **`break`:** Terminates the innermost loop immediately.
  * $\color{#0288D1}\bullet$ **`continue`:** Skips the rest of current iteration and jumps to the next cycle.
  * $\color{#0288D1}\bullet$ **Loop `else` Clause:** Executes **only if the loop completed naturally** (did not encounter a `break`).

* $\color{#00897B}\blacktriangleright$ **Structural Pattern Matching (`match / case`, Python 3.10+):**
  * $\color{#0288D1}\bullet$ Matches data structures by shape and binds variables directly.
  * $\color{#0288D1}\bullet$ Supports literal values, wildcard `_`, capture variables, sequence destructuring, and `if` guard clauses.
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

* $\color{#0288D1}\blacktriangleright$ **Function Anatomy & Guard Clauses:**
  * $\color{#0288D1}\bullet$ **Parameters vs Arguments:** Parameters are variable names in `def`; arguments are real values passed at call-site.
  * $\color{#0288D1}\bullet$ **Return Packing:** Comma-separated returns (`return a, b`) automatically pack into an immutable `tuple`.
  * $\color{#0288D1}\bullet$ **Implicit None:** Omitting `return` implicitly returns `None`.
  * $\color{#2E7D32}\bullet$ **Early Guard Clauses:** Place early return checks at the top of functions to eliminate deep nesting.
  ```python
  def calculate_metrics(tokens: int, duration: float) -> tuple[float, float]:
      if duration <= 0:
          return 0.0, 0.0                   # Early guard clause
      return tokens / duration, tokens * 0.00002
  tps, cost = calculate_metrics(500, 2.5)   # Unpacks into variables
  ```

* $\color{#00897B}\blacktriangleright$ **Positional vs. Keyword Arguments:**
  * $\color{#0288D1}\bullet$ **Positional:** Aligns by left-to-right order.
  * $\color{#0288D1}\bullet$ **Keyword:** Aligns by argument name (`key=val`); order does not matter.
  * $\color{#D32F2F}\bullet$ **Call-Site Order Rule:** In mixed calls, all positional arguments **must precede** keyword arguments!

* $\color{#BF360C}\blacktriangleright$ **Default Parameter Rules & The Mutable Default Trap:**
  * $\color{#0288D1}\bullet$ **Defaults at the End:** Parameters with default values must follow non-default parameters (`def f(a, b=10):`).
  * $\color{#D32F2F}\bullet$ **The Mutable Default Trap:** Default arguments are evaluated **once at function definition time**, not at each call! Never use mutable objects (`[]`, `{}`) as defaults.
  * $\color{#2E7D32}\bullet$ **The `None` Sentinel Pattern:** Use `None` as the default and initialize inside:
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

* $\color{#4A148C}\blacktriangleright$ **Variable Arguments (`*args` and `**kwargs`):**
  * $\color{#0288D1}\bullet$ **`*args`:** Gathers excess positional arguments into an immutable `tuple`.
  * $\color{#0288D1}\bullet$ **`**kwargs`:** Gathers excess keyword arguments into a standard `dict`.
  * $\color{#0288D1}\bullet$ **Signature Parameter Order:** `(positional, *args, keyword_only, **kwargs)`.
  ```python
  def make_api_call(endpoint: str, *args, retries: int = 3, **kwargs):
      # args is a tuple; kwargs is a dict
      return f"Calling {endpoint} with retries={retries}"
  ```

* $\color{#1B5E20}\blacktriangleright$ **Keyword-Only (`*`) & Positional-Only (`/`) Enforcement:**
  * $\color{#0288D1}\bullet$ **Positional-Only (`/`):** Arguments before `/` cannot be called by keyword name.
  * $\color{#0288D1}\bullet$ **Keyword-Only (`*`):** Arguments after `*` cannot be called positionally; **must** pass `name=val`.
  ```python
  def configure_model(provider: str, /, model: str, *, temperature: float = 0.7):
      # provider is positional-only; temperature is keyword-only
      pass
  configure_model("openai", "gpt-4o", temperature=0.2) # Valid
  ```

* $\color{#00897B}\blacktriangleright$ **Unpacking at Call Time (`*` and `**`):**
  * $\color{#0288D1}\bullet$ `*list` unpacks elements as positional arguments.
  * $\color{#0288D1}\bullet$ `**dict` unpacks key-value pairs as keyword arguments.
  ```python
  params = {"model": "gpt-4o", "temperature": 0.5}
  configure_model("openai", **params)
  ```

* $\color{#BF360C}\blacktriangleright$ **Lambda Functions & Scope:**
  * $\color{#0288D1}\bullet$ **Syntax:** `lambda args: single_expression` (anonymous inline function).
  * $\color{#0288D1}\bullet$ **Best Used For:** Short sorting key extractors: `sorted(docs, key=lambda d: d["score"])`.

---

<a id="chapter-08"></a>

## ⚡ $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{08 — Comprehensions and Generators}}$

* $\color{#0288D1}\blacktriangleright$ **List Comprehensions — Anatomy & Performance:**
  * $\color{#0288D1}\bullet$ **Syntax:** `[expr for x in iterable if condition]`
  * $\color{#0288D1}\bullet$ **Speed:** Significantly faster than manual `for` loops + `.append()` due to dedicated `LIST_APPEND` bytecode in CPython.
  * $\color{#0288D1}\bullet$ **Execution Pipeline:** `for` pulls item $\to$ `if` filters (if `False`, skipped) $\to$ `expr` evaluates and appends.
  ```python
  scores = [45, 82, 91]
  passing = [s + 5 for s in scores if s >= 60]             # [87, 96]
  clean = [p.strip().upper() for p in ["  hi ", " "] if p.strip()]  # ['HI']
  ```

* $\color{#00897B}\blacktriangleright$ **The Two Faces of `if` (Filter vs. Transform):**
  * $\color{#0288D1}\bullet$ **Trailing `if` (Filter):** Selects which items are kept; alters output list length.
  * $\color{#0288D1}\bullet$ **Leading `x if c else y` (Transform):** Replaces values; preserves output list length.
  ```python
  # Leading ternary (transform every item):
  labels = ["Pass" if s >= 60 else "Fail" for s in [55, 75]] # ['Fail', 'Pass']
  ```

* $\color{#BF360C}\blacktriangleright$ **Dictionary & Set Comprehensions:**
  * $\color{#0288D1}\bullet$ **Dict Comprehension:** `{k_expr: v_expr for x in iterable if cond}`
  * $\color{#0288D1}\bullet$ **Set Comprehension:** `{expr for x in iterable if cond}` (automatically deduplicates).
  ```python
  doc_lengths = {d["id"]: len(d["text"]) for d in docs if d.get("text")}
  unique_domains = {email.split("@")[1] for email in email_list}
  ```

* $\color{#4A148C}\blacktriangleright$ **Generator Expressions (`(expr for x in seq)`):**
  * $\color{#0288D1}\bullet$ **Lazy Evaluation:** Produces items one at a time on demand; requires **$O(1)$ memory**.
  * $\color{#2E7D32}\bullet$ **Immediate Reduction:** Feed generator expressions directly into built-ins like `sum()`, `any()`, `all()`, `max()`.
  ```python
  total_tokens = sum(len(doc["text"]) for doc in huge_dataset) # Streams in O(1) RAM!
  ```

* $\color{#1B5E20}\blacktriangleright$ **Generator Functions (`yield`):**
  * $\color{#0288D1}\bullet$ Any function containing `yield` returns a generator iterator object.
  * $\color{#0288D1}\bullet$ When paused at `yield`, state and local variables are preserved on the heap.
  * $\color{#0288D1}\bullet$ **Exhaustion:** Once a generator finishes, it raises `StopIteration`. It cannot be rewound; create a fresh generator to re-iterate.
  ```python
  def stream_batches(data: list, batch_size: int):
      for i in range(0, len(data), batch_size):
          yield data[i:i + batch_size]  # Pauses execution and yields chunk
  ```

---

<a id="chapter-09"></a>

## 🎨 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{09 — Decorators and Closures}}$

* $\color{#0288D1}\blacktriangleright$ **First-Class Functions:**
  * $\color{#0288D1}\bullet$ **Core Concept:** Functions are ordinary first-class objects in Python — you can assign them to variables, store them in lists/dicts, pass them as arguments, or return them from other functions.
  * $\color{#D32F2F}\bullet$ **Call vs. Reference Trap:** `yell = shout` assigns a reference to the function object; `yell = shout()` executes the function immediately and assigns its return value.
  ```python
  def shout(t): return t.upper()
  yell = shout                             # reference, no ()
  def apply(fn, val): return fn(val)
  apply(yell, "hi")                        # 'HI'
  ```

* $\color{#00897B}\blacktriangleright$ **Closures & State Retention:**
  * $\color{#0288D1}\bullet$ **Definition:** An inner function that retains access to variables from its enclosing lexical scope even after the outer function's execution frame has exited.
  * $\color{#0288D1}\bullet$ **Heap Retention:** The closed-over variables are stored in heap memory cells and can be inspected via `fn.__closure__`.
  ```python
  def make_mult(factor):
      def mult(x): return x * factor       # closes over 'factor'
      return mult
  double, triple = make_mult(2), make_mult(3)
  double(10), triple(10)                   # 20, 30
  ```

* $\color{#BF360C}\blacktriangleright$ **Mutating Enclosing State (`nonlocal`):**
  * $\color{#0288D1}\bullet$ **Read Access:** Reading enclosing outer variables from an inner function is automatic.
  * $\color{#D32F2F}\bullet$ **Rebinding Trap (`nonlocal`):** Reassigning or mutating enclosing variables (`+=`, `=`) without `nonlocal` causes Python to treat the variable as local, triggering `UnboundLocalError`.
  * $\color{#2E7D32}\bullet$ **Fix:** Declare `nonlocal var_name` at the start of the inner function to rebind the variable in the outer scope.
  ```python
  def make_counter():
      calls = 0
      def inc():
          nonlocal calls; calls += 1; return calls
      return inc
  c = make_counter(); c(), c()             # 1, 2
  ```

* $\color{#4A148C}\blacktriangleright$ **Decorators (`@name`) & Execution Timing:**
  * $\color{#0288D1}\bullet$ **Syntax Sugar:** A decorator is a callable that takes a function and returns a new wrapped function. `@logged` above `def add(...)` is syntax sugar for `add = logged(add)`.
  * $\color{#0288D1}\bullet$ **Execution Timing Rule:** The outer decorator function runs **once** at definition/import time; the inner `wrapper` executes on **every single call**. Put per-invocation logic inside `wrapper`.
  * $\color{#0288D1}\bullet$ **Signature Forwarding:** Always accept `*args, **kwargs` in `wrapper` and forward them with `func(*args, **kwargs)` to make the decorator universal.
  * $\color{#D32F2F}\bullet$ **Metadata Loss Trap (`@functools.wraps`):** Without `@functools.wraps(func)`, `add.__name__` becomes `'wrapper'` and docstrings are wiped. This breaks FastAPI routes, debuggers, and LLM `@tool` schema extractors.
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

* $\color{#1B5E20}\blacktriangleright$ **Parametrized Decorators & Caching:**
  * $\color{#0288D1}\bullet$ **3-Layer Decorator Factory:** When a decorator takes arguments (`@repeat(3)`), use a 3-tier factory: (1) outer function takes config $\to$ (2) middle function takes target function $\to$ (3) inner `wrapper` runs per call.
  * $\color{#0288D1}\bullet$ **Memoization (`@functools.lru_cache`):** Built-in decorator that caches deterministic function outputs in memory based on arguments (`maxsize=128`).
  * $\color{#0288D1}\bullet$ **Class-Based Decorators:** Classes implementing `__call__` can also serve as stateful decorators.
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

* $\color{#0288D1}\blacktriangleright$ **Exception Hierarchy & Traps:**
  * $\color{#0288D1}\bullet$ **Root Class:** All exceptions inherit from `BaseException`.
  * $\color{#0288D1}\bullet$ **System vs. Application Exceptions:** `SystemExit`, `KeyboardInterrupt` (`Ctrl+C`), and `GeneratorExit` inherit directly from `BaseException`. Normal application exceptions inherit from `Exception` (`ValueError`, `TypeError`, `LookupError` $\to$ `KeyError`/`IndexError`, `OSError` $\to$ `FileNotFoundError`/`TimeoutError`).
  * $\color{#D32F2F}\bullet$ **Bare `except:` Trap:** Never write bare `except:` or catch `BaseException` — it intercepts `Ctrl+C` and `sys.exit()`, making runaway scripts unkillable.
  * $\color{#D32F2F}\bullet$ **Silent Pass Trap:** Never write `except Exception: pass` — swallowing errors hides critical bugs and corrupts program state silently.
  * $\color{#2E7D32}\bullet$ **Narrow Scope:** Keep `try` blocks as narrow as possible (1–2 lines) so you know exactly which line raised the exception.
  ```python
  try:
      val = int("abc")
  except (ValueError, TypeError) as err:     # catch specific error(s) in a tuple
      print(f"Bad input: {err}")
  ```

* $\color{#00897B}\blacktriangleright$ **The 4-Part Structure (`try / except / else / finally`):**
  * $\color{#0288D1}\bullet$ **`try`:** Wraps the guarded operation that might raise an error.
  * $\color{#0288D1}\bullet$ **`except`:** Executes only if a matching exception is raised in `try`.
  * $\color{#0288D1}\bullet$ **`else`:** Executes **only if `try` completed with zero exceptions**. Keeps follow-up code out of `try` so bugs in post-processing aren't caught by `except`.
  * $\color{#0288D1}\bullet$ **`finally`:** **Always executes** under all circumstances — success, handled error, unhandled error, and **immediately before any `return` statement**. Essential for guaranteed resource cleanup.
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

* $\color{#BF360C}\blacktriangleright$ **Raising & Re-raising (`raise`):**
  * $\color{#0288D1}\bullet$ **Explicit Invariant Enforcement:** Raise standard built-in exceptions (`ValueError`, `TypeError`) deliberately when preconditions fail.
  * $\color{#0288D1}\bullet$ **Re-raising:** A bare `raise` inside an `except` block re-raises the active exception upward after logging or intermediate handling, preserving the original traceback.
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

* $\color{#4A148C}\blacktriangleright$ **Exception Chaining (`raise ... from err`):**
  * $\color{#0288D1}\bullet$ **Wrapping Low-Level Errors:** Translate low-level library errors (e.g., `json.JSONDecodeError`) into domain exceptions (`ConfigError`) while preserving the root cause in the traceback (`The above exception was the direct cause...`).
  * $\color{#0288D1}\bullet$ **Suppressing Context:** Use `raise NewError() from None` if you intentionally want to hide internal implementation details and raw stack traces from callers.
  ```python
  class ConfigError(Exception): pass
  try:
      json.loads("{bad")
  except json.JSONDecodeError as err:
      raise ConfigError("Invalid agent config") from err  # chains original traceback
  ```

* $\color{#1B5E20}\blacktriangleright$ **Custom Exceptions & Domain Hierarchies:**
  * $\color{#0288D1}\bullet$ **Inherit from `Exception`:** Always subclass `Exception` (never `BaseException`).
  * $\color{#0288D1}\bullet$ **Custom Attributes:** Call `super().__init__(message)` and attach structured error fields (e.g., `retry_after`, `status_code`) for automated retry logic.
  * $\color{#0288D1}\bullet$ **Hierarchical Catching:** Define a base exception (`AgentError`) so consumers can catch all module errors broadly, or target specific subclasses (`RateLimitError`) narrowly.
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

* $\color{#0288D1}\blacktriangleright$ **EAFP vs. LBYL & `assert` in Production:**
  * $\color{#0288D1}\bullet$ **EAFP (*Easier to Ask Forgiveness than Permission*):** Execute the operation directly and catch failures. Idiomatic in Python, faster when errors are rare, and immune to TOCTOU race conditions (e.g., file deleted between check and open).
  * $\color{#0288D1}\bullet$ **LBYL (*Look Before You Leap*):** Check conditions with `if` beforehand. Prefer only when failure is the expected or high-frequency path (50%+).
  * $\color{#D32F2F}\bullet$ **Production `assert` Trap:** Never use `assert` for business validation or security checks — running Python in optimized mode (`python -O`) completely strips all `assert` statements.
  ```python
  # EAFP (idiomatic):                       # LBYL:
  try: val = cache["key"]                   # val = cache["key"] if "key" in cache else None
  except KeyError: val = None
  ```

---

<a id="chapter-11"></a>

## 📦 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{11 — Modules, Packages and Files}}$

* $\color{#0288D1}\blacktriangleright$ **Module vs. Package vs. Library:**
  * $\color{#0288D1}\bullet$ **Module:** A single `.py` source file (name = filename without `.py`).
  * $\color{#0288D1}\bullet$ **Package:** A directory containing Python modules and an `__init__.py` file under a unified namespace.
  * $\color{#0288D1}\bullet$ **Library:** An umbrella distribution of one or more packages installed via `pip` into `.venv/Lib/site-packages`.

* $\color{#00897B}\blacktriangleright$ **Import Variations & Namespace Hygiene:**
  * $\color{#0288D1}\bullet$ **`import mod`:** Safest pattern; accesses members via `mod.func()`, preventing name collisions.
  * $\color{#0288D1}\bullet$ **`from mod import fn`:** Direct access; concise for frequently used functions.
  * $\color{#0288D1}\bullet$ **`as alias`:** Disambiguates naming conflicts or adopts established community aliases (e.g., `import numpy as np`).
  * $\color{#D32F2F}\bullet$ **Wildcard Import Trap (`from mod import *`):** Pollutes global namespace, risks silent variable overwriting, and breaks IDE autocompletion and static analysis. Acceptable only in root `__init__.py` gated by `__all__`.
  * $\color{#D32F2F}\bullet$ **Local Shadowing Trap:** Never name local variables after imported modules or functions (`date = "2026-09-14"` shadows `from datetime import date`).
  ```python
  import json, yaml                                      # keeps prefixes -> zero collision
  from json import loads as json_loads                   # alias to disambiguate
  from PIL import Image as PILImage
  ```

* $\color{#BF360C}\blacktriangleright$ **Module Search Path (`sys.path`) & Self-Shadowing:**
  * $\color{#0288D1}\bullet$ **Search Order on `import foo`:**
    1. `sys.modules` memory cache (already-imported modules).
    2. Current script's directory (or current working directory).
    3. Standard Library directories.
    4. `.venv/site-packages` third-party packages.
    5. Raises `ModuleNotFoundError` if unresolved.
  * $\color{#D32F2F}\bullet$ **Self-Shadowing Trap:** Because the current script directory is searched first, naming a local file `random.py`, `json.py`, or `openai.py` shadows the real library, causing `AttributeError: partially initialized module`.

* $\color{#4A148C}\blacktriangleright$ **Packages & `__init__.py` Lifecycle:**
  * $\color{#0288D1}\bullet$ **Submodule Access:** `import pkg` executes `pkg/__init__.py` only — it does **not** auto-import submodules (`pkg.planner` raises `AttributeError` unless explicitly imported or re-exported inside `__init__.py`).
  * $\color{#0288D1}\bullet$ **Lifecycle:** `__init__.py` executes **once per process** upon the first import of any part of the package (cached in `sys.modules`).
  * $\color{#0288D1}\bullet$ **Appropriate Uses:** Define `__version__`, configure logging handlers (`logging.NullHandler()`), define `__all__`, and expose a clean public API façade via relative re-exports (`from .planner import AgentPlanner`).
  * $\color{#D32F2F}\bullet$ **Heavy Logic Trap:** Never perform slow network calls, heavy database connections, or large model downloads inside `__init__.py`.
  ```python
  # my_pkg/__init__.py
  __version__ = "1.2.0"
  from .planner import AgentPlanner          # façade re-export -> enables my_pkg.AgentPlanner
  __all__ = ["__version__", "AgentPlanner"]
  ```

* $\color{#1B5E20}\blacktriangleright$ **Absolute vs. Relative Imports:**
  * $\color{#0288D1}\bullet$ **Absolute Imports:** `from my_pkg.memory import VectorMemory` — unambiguous and readable from anywhere in the codebase.
  * $\color{#0288D1}\bullet$ **Relative Imports:** Use leading dots (`.` = current folder, `..` = parent folder) for tight coupling within packages.
  * $\color{#D32F2F}\bullet$ **Standalone Execution Trap:** Running a file containing relative imports directly with `python my_pkg/planner.py` crashes with `ImportError: attempted relative import with no known parent package`. Run as a module from project root: `python -m my_pkg.planner`.

* $\color{#0288D1}\blacktriangleright$ **Standard Library Essentials (`pathlib`, `os.environ`, `datetime`):**
  * $\color{#0288D1}\bullet$ **`pathlib.Path`:** Modern object-oriented path handling replacing legacy `os.path`. Use `/` operator for cross-platform Windows/Linux path concatenation.
  * $\color{#0288D1}\bullet$ **`os.environ.get()`:** Safe retrieval of environment secrets without crashing on missing keys.
  * $\color{#0288D1}\bullet$ **`datetime.now(timezone.utc)`:** Always use timezone-aware UTC timestamps for logs, metrics, and database storage.
  * $\color{#D32F2F}\bullet$ **Security Warning:** Avoid insecure `pickle` serialization on untrusted data; never use `sys.path.append()` hacks.
  ```python
  import os
  from pathlib import Path
  from datetime import datetime, timezone

  api_key = os.environ.get("OPENAI_API_KEY", "")
  p = Path(__file__).parent / "data" / "chunks.txt"  # '/' works on Windows & Linux
  p.stem, p.suffix, p.exists()                       # 'chunks', '.txt', bool
  now = datetime.now(timezone.utc).isoformat()
  ```

* $\color{#00897B}\blacktriangleright$ **File I/O & The `with` Context Manager Protocol:**
  * $\color{#0288D1}\bullet$ **Access Modes:** `'w'` (create/overwrite), `'a'` (append), `'r'` (read).
  * $\color{#0288D1}\bullet$ **Streaming Large Files:** Stream line-by-line (`for line in f:`) for constant $O(1)$ memory consumption.
  * $\color{#D32F2F}\bullet$ **Windows Encoding Trap:** Always pass `encoding="utf-8"`. Windows defaults to `cp1252`, causing `UnicodeDecodeError` or corrupting Unicode characters.
  * $\color{#0288D1}\bullet$ **Context Manager Protocol:** `with` invokes `__enter__()` (binds return value to `as` variable) and guarantees `__exit__(exc_type, exc_val, exc_tb)` execution (closes file descriptor even on exceptions). Returning `False` propagates exceptions.
  * $\color{#D32F2F}\bullet$ **Why Not Rely on GC (`__del__`):**
    * $\color{#0288D1}\bullet$ **Non-deterministic Timing:** Cycles and tracebacks keep file handles open indefinitely.
    * $\color{#0288D1}\bullet$ **OS Resource Exhaustion:** Triggers `OSError: [Errno 24] Too many open files`.
    * $\color{#0288D1}\bullet$ **Data Loss:** Unflushed OS write buffers are lost if the process crashes or receives SIGTERM.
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

* $\color{#BF360C}\blacktriangleright$ **JSON Serialization (`json`):**
  * $\color{#0288D1}\bullet$ **Memory Mnemonic:** **`s`** = **S**tring (`json.dumps()` / `json.loads()`).
  * $\color{#0288D1}\bullet$ **File Mnemonic:** No **`s`** = **File stream** (`json.dump()` / `json.load()`).
  ```python
  import json
  s = json.dumps({"model": "gpt-4o"}, indent=2)               # Python obj -> JSON str
  obj = json.loads(s)                                         # JSON str   -> Python obj
  with open("state.json", "w", encoding="utf-8") as f: json.dump(obj, f, indent=2)
  with open("state.json", "r", encoding="utf-8") as f: loaded = json.load(f)
  ```

* $\color{#4A148C}\blacktriangleright$ **The `if __name__ == "__main__":` Execution Guard:**
  * $\color{#0288D1}\bullet$ **Variable Value:** When executed directly (`python app.py`), Python sets `__name__ = "__main__"`. When imported as a module, `__name__` equals the module name (`"app"` or `"pkg.app"`).
  * $\color{#0288D1}\bullet$ **Purpose:** Prevents script entrypoints, CLI commands, and database migrations from executing accidentally when another module imports a helper function.
  * $\color{#0288D1}\bullet$ **Multiprocessing Requirement:** Mandatory on Windows and macOS (`spawn` mode) to prevent infinite recursive process-forking loops.
  ```python
  def main(): print("Running CLI...")
  if __name__ == "__main__":
      main()                                                  # skipped when imported
  ```

---

<a id="chapter-12-1"></a>

## 🧱 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{12.1 — Classes and Object Lifecycle}}$

* $\color{#0288D1}\blacktriangleright$ **Classes, Instances & `self`:**
  * $\color{#0288D1}\bullet$ **Core Model:** A `class` bundles shared behavior (methods) and state (attributes). An instance is a distinct object allocated in heap memory.
  * $\color{#0288D1}\bullet$ **The `self` Parameter:** Python automatically passes the active instance as the first argument to instance methods. `self` is not a language keyword, but a mandatory PEP 8 convention.
  ```python
  class Dog:
      def __init__(self, name: str):
          self.name = name                   # instance attribute (unique per object)
      def bark(self) -> str:
          return f"{self.name} says woof!"

  rex, fido = Dog("Rex"), Dog("Fido")        # two independent instances
  rex.bark()                                 # 'Rex says woof!'
  ```

* $\color{#00897B}\blacktriangleright$ **Two-Phase Creation (`__new__` vs. `__init__`):**
  * $\color{#0288D1}\bullet$ **Phase 1 — `__new__(cls, ...)` (Allocator):**
    * Runs **first**; receives the class object `cls`.
    * Allocates raw memory on the heap via `super().__new__(cls)`.
    * **Must return an instance** of the class.
  * $\color{#0288D1}\bullet$ **Phase 2 — `__init__(self, ...)` (Initializer):**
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

* $\color{#BF360C}\blacktriangleright$ **`super().__new__(cls)` & The Single-Argument Rule:**
  * $\color{#0288D1}\bullet$ **Delegation to `object`:** All Python classes inherit from `object`. `super().__new__(cls)` delegates allocation to C-level `object.__new__(cls)`.
  * $\color{#D32F2F}\bullet$ **Single-Argument Trap:** When a class defines `__init__`, passing extra arguments into `super().__new__(cls, *args)` raises `TypeError: object.__new__() takes exactly one argument (the type to instantiate)`. Always pass **only `cls`**.

* $\color{#4A148C}\blacktriangleright$ **Signature Matching Rule:**
  * $\color{#0288D1}\bullet$ **Argument Forwarding:** Python forwards the exact same constructor arguments to both `__new__` and `__init__`.
  * $\color{#D32F2F}\bullet$ **Mismatch Trap:** Mismatched signatures raise `TypeError`.
  * $\color{#2E7D32}\bullet$ **Universal Safe Pattern:** Absorb arbitrary arguments in `__new__` using `*args, **kwargs` while forwarding only `cls` to `super().__new__(cls)`.
  ```python
  class Safe:
      def __new__(cls, *args, **kwargs):     # absorbs any signature safely
          return super().__new__(cls)        # passes ONLY cls to object.__new__
      def __init__(self, a, b):
          self.a, self.b = a, b
  ```

* $\color{#1B5E20}\blacktriangleright$ **Pattern A — Singleton via `__new__`:**
  * $\color{#0288D1}\bullet$ **Mechanism:** Cache the single instance in a private class attribute (`_instance = None`) and return it on subsequent calls.
  * $\color{#D32F2F}\bullet$ **Re-Initialization Gotcha:** Python **always** executes `__init__` on the returned instance, even on repeat calls.
  * $\color{#2E7D32}\bullet$ **Guard Flag Solution:** Protect instance attributes with `if not hasattr(self, "_initialized"):` to prevent state overwrite.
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

* $\color{#0288D1}\blacktriangleright$ **Pattern B — Polymorphic Factory via `__new__`:**
  * $\color{#0288D1}\bullet$ **Dynamic Subclass Dispatch:** A base class `__new__` can inspect arguments and return an instance of a specialized subclass.
  * $\color{#0288D1}\bullet$ **Guard Condition:** Guard with `if cls is Vehicle:` so that direct subclass instantiations allocate normally without recursion.
  * $\color{#0288D1}\bullet$ **Automatic Subclass `__init__`:** Python checks `isinstance(instance, cls)`. Since `Motorbike` inherits from `Vehicle`, Python automatically calls `Motorbike.__init__`.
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

* $\color{#00897B}\blacktriangleright$ **Architect's Rule: What Belongs in `__init__`:**
  * $\color{#2E7D32}\bullet$ **What Belongs:** Fast, deterministic initialization (validating arguments, storing parameters, initializing internal collections, computing cheap derived fields).
  * $\color{#D32F2F}\bullet$ **What to Avoid:** Expensive I/O, network socket creation, database connections, or multi-gigabyte ML model loading.
  * $\color{#0288D1}\bullet$ **Why:** Heavy I/O in `__init__` makes unit testing difficult, prevents offline mocking, and fails object creation entirely during transient network drops.
  * $\color{#2E7D32}\bullet$ **Architectural Solution:** Decouple into explicit lifecycle methods (`.connect()`, `.start()`) or classmethod factories (`.from_pretrained()`, `.from_env()`).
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

* $\color{#0288D1}\blacktriangleright$ **Class vs. Instance Attributes:**
  * $\color{#0288D1}\bullet$ **Class Attribute:** Defined directly inside the class body; shared by all instances in memory (accessed via `Dog.species` or `rex.species`). Use for immutable constants, config defaults, and class-level counters.
  * $\color{#0288D1}\bullet$ **Instance Attribute:** Attached to `self` inside `__init__`; unique to that specific instance.
  ```python
  class Dog:
      species = "Canis familiaris"       # class attr (shared immutable constant)
      def __init__(self, name: str):
          self.name = name               # instance attr (unique per object)

  rex, fido = Dog("Rex"), Dog("Fido")
  Dog.species, rex.species, rex.name, fido.name  # 'Canis...', 'Canis...', 'Rex', 'Fido'
  ```

* $\color{#00897B}\blacktriangleright$ **The Mutable Class Attribute Trap:**
  * $\color{#D32F2F}\bullet$ **The Trap:** Defining mutable collections (`list`, `dict`, `set`) at the class level shares **one single object across all instances in RAM**. Appending via one instance silently pollutes every other instance.
  * $\color{#2E7D32}\bullet$ **The Fix:** Always initialize mutable containers inside `__init__` as instance attributes.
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

* $\color{#BF360C}\blacktriangleright$ **Inheritance & Polymorphism:**
  * $\color{#0288D1}\bullet$ **Inheritance:** `class Child(Parent):` derives all methods and attributes from the parent class.
  * $\color{#0288D1}\bullet$ **Polymorphism:** Calling the same method signature across different subclasses executes each subclass's specific implementation without explicit `isinstance` branches.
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

* $\color{#4A148C}\blacktriangleright$ **Mandatory `super().__init__()` in Subclasses:**
  * $\color{#D32F2F}\bullet$ **No Automatic Chaining:** Defining `__init__` in a subclass completely overrides the parent's `__init__`. Python does *not* chain parent constructors automatically.
  * $\color{#D32F2F}\bullet$ **Consequence:** Omitting `super().__init__(...)` leaves parent attributes uninitialized, triggering runtime `AttributeError`.
  ```python
  class Dog(Animal):
      def __init__(self, name, breed):
          super().__init__(name)         # runs Animal.__init__ to set self.name
          self.breed = breed             # without super(), self.name -> AttributeError

  d = Dog("Rex", "Lab")
  d.name, d.breed                        # 'Rex', 'Lab'
  ```

* $\color{#1B5E20}\blacktriangleright$ **Override Strategies — Pure vs. Augmented:**
  * $\color{#0288D1}\bullet$ **Pure Override (Replace):** Do not call `super()`; completely discards and replaces parent logic (e.g., `Cat.speak()`).
  * $\color{#0288D1}\bullet$ **Augmented Override (Extend):** Call `super().method(...)` to preserve parent logic while adding pre-checks and post-processing enrichment.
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

* $\color{#0288D1}\blacktriangleright$ **`super()` Syntax, `@override`, Mixins & MRO:**
  * $\color{#0288D1}\bullet$ **Zero-Argument `super()`:** In Python 3, always use `super().method()` without passing class or self.
  * $\color{#0288D1}\bullet$ **`@typing.override` (Python 3.12+):** Decorator that alerts static type checkers if an overridden method does not exist on the parent (catches typos like `speek` vs `speak`).
  * $\color{#0288D1}\bullet$ **Mixins & MRO:** Prefer single inheritance combined with small orthogonal mixin classes (`LoggingMixin`). Inspect multiple-inheritance resolution order via `ClassName.__mro__` (C3 linearization algorithm).
  ```python
  from typing import override
  class SafeCat(Animal):
      @override                          # static checker flags if 'speak' doesn't exist on Animal
      def speak(self): return "meow"
  ```

---

<a id="chapter-12-3"></a>

## 🔮 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{12.3 — Dunder Methods}}$

* $\color{#0288D1}\blacktriangleright$ **Dunder Hooks:**
  * $\color{#0288D1}\bullet$ **Definition:** Special `__double_underscore__` methods that Python triggers automatically when applying built-in operations (`print`, `==`, `+`, `len()`, `with`, `obj()`).

* $\color{#00897B}\blacktriangleright$ **`__str__` vs. `__repr__` & Fallback Chain:**
  * $\color{#0288D1}\bullet$ **`__str__` (End-User):** Human-readable, friendly string representation. Triggered by `print(obj)`, `str(obj)`, `f"{obj}"`, and `format(obj)`.
  * $\color{#0288D1}\bullet$ **`__repr__` (Developer):** Unambiguous, technical representation (ideally valid Python code using `!r`). Triggered by the REPL, debuggers, `repr(obj)`, `f"{obj!r}"`, and **always for items inside collections** (`print([obj])`).
  * $\color{#2E7D32}\bullet$ **Golden Rule:** Always implement `__repr__` first. If `__str__` is absent, Python automatically falls back to `__repr__`. But containers (`print([obj])`) call `__repr__` directly and ignore `__str__`.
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

* $\color{#BF360C}\blacktriangleright$ **`self.__dict__` Under the Hood:**
  * $\color{#0288D1}\bullet$ **Internal Storage:** Standard Python instances store their dynamic attributes in a hidden dictionary accessible via `self.__dict__`. Setting `self.name = "Ada"` writes directly to `self.__dict__["name"]`.
  ```python
  cfg.__dict__                           # {'name': 'gpt-4o', 'temp': 0.7}
  ```

* $\color{#4A148C}\blacktriangleright$ **Value Equality (`__eq__`) & `NotImplemented`:**
  * $\color{#0288D1}\bullet$ **Default Behavior:** Without `__eq__`, `==` compares memory addresses (equivalent to `is`), causing two independent instances with identical fields to evaluate to `False`.
  * $\color{#0288D1}\bullet$ **Comparing State:** Compare specific attributes as a tuple `(self.a, self.b) == (other.a, other.b)` or across all fields via `self.__dict__ == other.__dict__`.
  * $\color{#0288D1}\bullet$ **Returning `NotImplemented`:** Return `NotImplemented` (not `False`) when `other` is not an instance of the class. This instructs Python to ask the other operand's `__eq__` method, enabling symmetric comparisons (`1 == MyNum`).
  ```python
  class User:
      def __init__(self, name, role): self.name, self.role = name, role
      def __eq__(self, other):
          if not isinstance(other, User): return NotImplemented
          return (self.name, self.role) == (other.name, other.role)  # or self.__dict__ == other.__dict__

  User("Ada", "Admin") == User("Ada", "Admin")  # True
  User("Ada", "Admin") == "Ada"                 # False (NotImplemented -> fallback -> False)
  ```

* $\color{#1B5E20}\blacktriangleright$ **The Nested Equality Trap:**
  * $\color{#D32F2F}\bullet$ **The Trap:** When an object contains nested custom objects (`Customer.address` $\to$ `Address`), `self.__dict__ == other.__dict__` delegates `==` recursively to each field.
  * $\color{#D32F2F}\bullet$ **Identity Fallback:** If the nested class (`Address`) lacks `__eq__`, Python falls back to identity (`is`), causing outer equality to fail even when all inner attributes match.
  * $\color{#2E7D32}\bullet$ **The Fix:** Ensure every custom class placed inside another object implements `__eq__` (or is decorated with `@dataclass`).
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

* $\color{#0288D1}\blacktriangleright$ **Operator & Protocol Dunders:**
  * $\color{#00C853}\bullet$ **Callable Objects (`__call__`):** Implementing `__call__(self, *args)` makes an instance callable like a standard function (`model(x)` in PyTorch, LangChain `Runnable`).
  * $\color{#00C853}\bullet$ **Context Management:** `__enter__` and `__exit__` enable `with obj:` syntax.
  * $\color{#0288D1}\bullet$ **Container Protocol:** `__len__` (`len(a)`), `__getitem__` (`a[k]`), and `__iter__` (`for item in a:`).
  * $\color{#0288D1}\bullet$ **Arithmetic Operators:** `__add__` (`a + b`), `__sub__` (`a - b`). Must return a **new instance** and return `NotImplemented` or raise `TypeError` for unsupported operand types.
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

* $\color{#0288D1}\blacktriangleright$ **Access Control Levels (Attributes & Methods):**
  * $\color{#0288D1}\bullet$ **No Hard Keywords:** Python lacks `public`, `protected`, and `private` keywords; access control relies on naming conventions and name mangling.
  * $\color{#0288D1}\bullet$ **Public (`name`):** Part of the official API; accessible everywhere.
  * $\color{#0288D1}\bullet$ **Protected (`_name`):** Single leading underscore; internal by convention ("consenting adults" model — Python does not enforce restrictions). Intended for use and extension by subclasses.
  * $\color{#0288D1}\bullet$ **Private (`__name`):** Double leading underscore; activates **name mangling** to `_ClassName__name`, preventing accidental direct access or collisions from outside or subclasses.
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

* $\color{#00897B}\blacktriangleright$ **Name Mangling Internals & Subclass Rules:**
  * $\color{#0288D1}\bullet$ **Purpose:** Prevents subclasses from accidentally colliding with or overriding internal base class methods and attributes.
  * $\color{#0288D1}\bullet$ **Subclass Behavior:** A subclass inherits `_protected` directly. Accessing `self.__private` in `Child` searches for `_Child__private` and raises `AttributeError`.
  * $\color{#0288D1}\bullet$ **Bypass Syntax:** Python does not provide true cryptographic privacy; attributes can still be accessed via explicit mangled syntax `obj._ClassName__member`.
  * $\color{#2E7D32}\bullet$ **Architectural Rule:** Use `_member` for internal items intended to be accessible to subclasses; use `__member` only to safeguard against naming collisions in deep inheritance trees.
  ```python
  class Parent:
      def __init__(self): self._prot = "ok"; self.__priv = "locked"

  class Child(Parent):
      def inspect(self):
          # self.__priv                      # AttributeError: '_Child__priv' not found
          return self._prot, self._Parent__priv  # explicit bypass

  Child().inspect()                          # ('ok', 'locked')
  ```

* $\color{#BF360C}\blacktriangleright$ **`@property` (Getter, Setter, Deleter):**
  * $\color{#0288D1}\bullet$ **Idiomatic Python:** Exposes methods through clean attribute syntax (`acc.balance`, `acc.balance = 250`, `del acc.balance`) without Java-style `get_balance()` / `set_balance()`.
  * $\color{#0288D1}\bullet$ **Backing Variable:** Back the property with a protected variable (conventionally `self._balance`).
  * $\color{#D32F2F}\bullet$ **Infinite Recursion Trap:** Inside `@balance.setter`, you **must** assign to the backing variable `self._balance = val`. Assigning to `self.balance = val` recursively invokes the setter until crashing with `RecursionError`.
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

* $\color{#4A148C}\blacktriangleright$ **Read-Only Computed Properties:**
  * $\color{#0288D1}\bullet$ **Definition:** Define `@property` **without** a matching `.setter`.
  * $\color{#0288D1}\bullet$ **Behavior:** Computes values on demand. Attempting to assign `obj.prop = val` raises `AttributeError: property 'prop' of 'Class' object has no setter`.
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

* $\color{#0288D1}\blacktriangleright$ **Constructor Overloading (The Python Way):**
  * $\color{#D32F2F}\bullet$ **No Multiple `__init__`:** Python does **not** support method overloading by parameter signature — defining `__init__` twice silently overwrites the first definition.
  * $\color{#2E7D32}\bullet$ **Pattern A (Optional Arguments):** Use default arguments and `None` sentinels inside a single `__init__`.
  * $\color{#2E7D32}\bullet$ **Pattern B (Alternative Constructors):** Use `@classmethod` factories (`from_string`, `from_dict`, `from_json`, `from_pretrained`).
  * $\color{#0288D1}\bullet$ **Subclass Type Preservation:** Using `cls(...)` instead of `ClassName(...)` inside alternative constructors ensures subclasses instantiate the derived type.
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

* $\color{#00897B}\blacktriangleright$ **The Three Method Types:**
  * $\color{#0288D1}\bullet$ **Instance Method (`def f(self, ...)`):** Receives the instance `self`. Reads and mutates instance state; must be invoked on an instance (`obj.f()`).
  * $\color{#0288D1}\bullet$ **Class Method (`@classmethod` `def f(cls, ...)`):** Receives the class object `cls`. Callable directly from class or instance (`Cls.f()`); used for factory constructors and class-level state.
  * $\color{#0288D1}\bullet$ **Static Method (`@staticmethod` `def f(...)`):** Receives **neither `self` nor `cls`**. Operates as a pure utility function logically grouped inside the class namespace.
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

* $\color{#BF360C}\blacktriangleright$ **Subclass Polymorphism (`@classmethod` vs. `@staticmethod`):**
  * $\color{#0288D1}\bullet$ **Dynamic Resolution:** `@classmethod` accesses class variables via `cls.var`, resolving dynamically to the calling subclass.
  * $\color{#D32F2F}\bullet$ **Hardcoding Limitation:** `@staticmethod` cannot access subclass overrides dynamically and must hardcode `Base.var`.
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

* $\color{#4A148C}\blacktriangleright$ **Memory, Garbage Collection & Design Guidelines:**
  * $\color{#0288D1}\bullet$ **Binding Lifecycle:** Both `@classmethod` and `@staticmethod` are bound once at module import time. They hold no reference to `self`, preventing memory leaks and reference cycles.
  * $\color{#0288D1}\bullet$ **Implementation Detail:** `@staticmethod` returns a raw function object; `@classmethod` returns a lightweight bound-method wrapper tied to `cls`.
  * $\color{#2E7D32}\bullet$ **Design Rule:** Keep helpers as `@staticmethod` when conceptually linked to the class domain; move to module-level functions when shared across multiple unrelated modules.

---

<a id="chapter-12-6"></a>

## 💎 $\Large\color{#0D47A1}\blacksquare\space\color{#1565C0}{\textsf{12.6 — Advanced Types: Dataclasses, Enums, ABCs and Protocols}}$

* $\color{#0288D1}\blacktriangleright$ **Dataclasses (`@dataclass`):**
  * $\color{#0288D1}\bullet$ **Boilerplate Reduction:** Automatically generates `__init__`, `__repr__`, and value-based `__eq__` from annotated type fields.
  * $\color{#D32F2F}\bullet$ **No Runtime Validation:** Type annotations in `@dataclass` are informational hints — Python does **not** validate types at runtime (`Point("a", "b")` succeeds). Use Pydantic `BaseModel` when runtime validation is required.
  * $\color{#0288D1}\bullet$ **Alternatives:** Use `NamedTuple` for immutable tuple-like containers or `__slots__` for maximum RAM optimization.
  ```python
  from dataclasses import dataclass

  @dataclass
  class Point:
      x: int
      y: int

  p = Point(1, 2)
  repr(p), p == Point(1, 2)                # 'Point(x=1, y=2)', True
  ```

* $\color{#00897B}\blacktriangleright$ **Enumerations (`Enum`, `IntEnum`, `StrEnum`, `auto`):**
  * $\color{#0288D1}\bullet$ **Purpose:** Immutable singleton named constants that eliminate hardcoded "magic strings" and "magic numbers".
  * $\color{#0288D1}\bullet$ **`Enum`:** Strict enumeration. **Trap:** `Status.READY == 1` is `False`; must compare identity (`s is Status.READY`) or value (`s.value == 1`).
  * $\color{#0288D1}\bullet$ **`IntEnum`:** Subclasses `int`. Supports direct comparison (`Priority.HIGH == 3`) and ordering operators (`<`, `>`).
  * $\color{#0288D1}\bullet$ **`StrEnum` (Python 3.11+):** Subclasses `str`. Supports string equality (`Tier.PRO == "gpt-4o"`), making it ideal for JSON schemas and API parameters.
  * $\color{#0288D1}\bullet$ **`auto()`:** Automatically assigns sequential integer values (`1, 2, ...`).
  * $\color{#0288D1}\bullet$ **Lookup Patterns:** Lookup by value `Role("admin")` (raises `ValueError` on invalid values), lookup by name `Role["ADMIN"]`, and iterate over all members `for m in Role:`.
  ```python
  from enum import Enum, IntEnum, StrEnum, auto

  class State(Enum):    IDLE = auto(); RUN = auto()       # 1, 2 (State.IDLE == 1 -> False!)
  class Priority(IntEnum): LOW = 1; HIGH = 3              # Priority.HIGH == 3 -> True; HIGH > LOW -> True
  class Tier(StrEnum):  PRO = "gpt-4o"; MINI = "gpt-4o-mini"

  t = Tier("gpt-4o")                                      # lookup by value (Tier["PRO"] by name)
  t is Tier.PRO, t == "gpt-4o", t.name, t.value           # True, True, 'PRO', 'gpt-4o'
  ```

* $\color{#BF360C}\blacktriangleright$ **Abstract Base Classes (`ABC` & `@abstractmethod`):**
  * $\color{#0288D1}\bullet$ **Nominal Typing Contract:** Inheritance-based contract enforced at **runtime**. Instantiating an `ABC` directly or instantiating a subclass missing any `@abstractmethod` raises `TypeError`.
  * $\color{#0288D1}\bullet$ **Shared Baseline Logic:** Can provide concrete methods, `__init__`, and default implementations inside `@abstractmethod` (subclasses must override, but can call `super().generate(prompt)`).
  * $\color{#0288D1}\bullet$ **Empty Bodies:** Use modern `...` (Ellipsis) or `pass` for empty abstract signatures.
  * $\color{#D32F2F}\bullet$ **Decorator Stacking Order Trap:** `@abstractmethod` **must be the innermost (bottom) decorator** when stacked under `@property` or `@classmethod`. Python evaluates decorators bottom-to-top; `@property` must wrap a callable already marked abstract.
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

* $\color{#4A148C}\blacktriangleright$ **Protocols (`typing.Protocol` & `@runtime_checkable`):**
  * $\color{#0288D1}\bullet$ **Structural Subtyping ("Duck Typing"):** Any class exposing the required methods, properties, or attributes satisfies the protocol with **zero inheritance and zero coupling**. Works seamlessly with third-party libraries.
  * $\color{#0288D1}\bullet$ **Static Verification:** Enforced by static type checkers (`mypy`, `pyright`, IDEs); uses `...` for method signatures.
  * $\color{#D32F2F}\bullet$ **`@runtime_checkable` Gotcha:** Enables `isinstance(obj, Proto)` at runtime, **but only checks that attribute names exist — not signatures or callability** (`embed = "string"` passes `isinstance(obj, Embedder)`).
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

* $\color{#1B5E20}\blacktriangleright$ **Decision Architecture: `ABC` vs. `Protocol`:**
  * $\color{#0288D1}\bullet$ **When to Choose `ABC`:** Internal frameworks you own and control that share common state, base implementations, `__init__`, or need rigid runtime instantiation enforcement.
  * $\color{#0288D1}\bullet$ **When to Choose `Protocol`:** Public APIs, plugin architectures, function argument type annotations, and test mocking where third-party classes must qualify without forced inheritance.

---

<a id="chapter-13"></a>

## 🧰 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{13 — Built-in Functions in Depth}}$

* $\color{#0288D1}\blacktriangleright$ **`isinstance(obj, classinfo)` vs. `type(obj) is Class`:**
  * $\color{#0288D1}\bullet$ **`isinstance`:** Walks the entire inheritance tree (polymorphic); accepts tuples `(int, float)`, union types `int | float` (Python 3.10+), and `@runtime_checkable` Protocols.
  * $\color{#0288D1}\bullet$ **`type(obj) is Class`:** Strict identity check; ignores parent classes completely.
  * $\color{#D32F2F}\bullet$ **`bool` Subclasses `int` Trap:** `isinstance(True, int)` evaluates to `True`! For strict integer validation (e.g., JSON schema counters), guard with `not isinstance(v, bool)`.
  ```python
  isinstance(True, int)                                    # True! (bool subclasses int)
  isinstance(True, int) and not isinstance(True, bool)     # False (safe strict int check)
  isinstance(3.14, int | float)                            # True (3.10+ union syntax)
  ```

* $\color{#00897B}\blacktriangleright$ **`callable(obj)`:**
  * $\color{#0288D1}\bullet$ **Definition:** Returns `True` if `obj()` can be invoked — functions, built-ins, lambdas, class blueprints (invoking runs `__init__`), and instances implementing `__call__`. Returns `False` for `str`, `int`, `dict`, `None`.
  * $\color{#0288D1}\bullet$ **Instance Callable Check:** To verify an instantiated object (not a class definition), check `callable(obj) and not isinstance(obj, type)`.
  * $\color{#0288D1}\bullet$ **Signature Inspection:** Use `inspect.signature(obj)` to dynamically inspect argument names and type annotations.
  ```python
  class Tool:
      def __call__(self, q): return f"Search: {q}"
  callable(Tool), callable(Tool()), callable("v1.0")       # True, True, False
  ```

* $\color{#BF360C}\blacktriangleright$ **`globals()` and `locals()`:**
  * $\color{#0288D1}\bullet$ **Namespace Dictionaries:** Return live dictionaries representing global and local variable namespaces. At module root, `globals() is locals()` is `True`.
  * $\color{#D32F2F}\bullet$ **Read-Only `locals()` Trap:** Inside a function, `locals()` returns a **read-only snapshot**. Mutating `locals()["x"] = 99` is silently discarded because CPython compiles local variables into fast C-array slots (`FAST_LOCALS`).
  * $\color{#0288D1}\bullet$ **Production Rule:** Avoid mutating `globals()["x"] = 1`; use explicit configuration dictionaries or classes instead.
  ```python
  def demo():
      x = 10; locals()["x"] = 99
      return x                                             # 10 (locals() write ignored!)
  demo()
  ```

* $\color{#4A148C}\blacktriangleright$ **`range(start, stop, step)`:**
  * $\color{#0288D1}\bullet$ **Lazy & Reusable:** Immutable sequence storing only `(start, stop, step)` in ~48 bytes ($O(1)$ memory). Supports indexing, slicing, and $O(1)$ membership checks (`x in r`). The `stop` boundary is excluded.
  * $\color{#D32F2F}\bullet$ **Negative Step Trap:** With a negative `step`, `start` must be strictly greater than `stop` (`range(5, 0, -1)`), otherwise it produces an empty sequence `[]`.
  * $\color{#0288D1}\bullet$ **Reverse Iteration:** Use `reversed(seq)` to iterate backwards over sequences without materializing lists into memory.
  ```python
  list(range(5, 0, -2)), list(range(1, 5, -1))             # [5, 3, 1], [] (directional mismatch)
  # Batch striding: for i in range(0, len(tokens), 32): batch = tokens[i : i + 32]
  ```

* $\color{#1B5E20}\blacktriangleright$ **`enumerate(iterable, start=0)`:**
  * $\color{#0288D1}\bullet$ **Index Tracking:** Lazy, single-use iterator yielding `(index, item)` pairs. Replaces manual counter increments and anti-pattern `range(len(seq))`.
  * $\color{#0288D1}\bullet$ **1-Based Indexing:** Use `start=1` for human rankings, numbered CLI outputs, and RAG search citation references.
  * $\color{#0288D1}\bullet$ **Exhaustion:** Exhausts after one pass; wrap in `list()` to persist.
  ```python
  list(enumerate(["DocA", "DocB"], start=1))               # [(1, 'DocA'), (2, 'DocB')]
  ```

* $\color{#0288D1}\blacktriangleright$ **`zip(*iterables, strict=False)`:**
  * $\color{#0288D1}\bullet$ **Lockstep Pairing:** Lazy iterator pairing elements from $N$ iterables into $N$-item tuples. Reverse/unzip using `zip(*pairs)`.
  * $\color{#D32F2F}\bullet$ **Silent Truncation Trap:** By default, `zip()` silently drops trailing elements when input iterables have unequal lengths.
  * $\color{#2E7D32}\bullet$ **Strict Mode (`strict=True`):** In Python 3.10+, always pass `strict=True` in data and eval pipelines to raise `ValueError` on mismatched lengths.
  * $\color{#0288D1}\bullet$ **Padding Alternative:** Use `itertools.zip_longest(..., fillvalue=...)` when you intentionally want to fill missing slots.
  * $\color{#D32F2F}\bullet$ **Dict Conversion Limitation:** `dict(zip(keys, vals))` only works for **2** iterables; passing 3+ raises `ValueError`.
  ```python
  prompts, ans = ["Q1", "Q2", "Q3"], ["A1", "A2"]
  list(zip(prompts, ans))                                  # [('Q1','A1'), ('Q2','A2')] (Q3 lost!)
  # list(zip(prompts, ans, strict=True))                   # ValueError: argument 2 is shorter
  qs, as_ = zip(*[("q1", "a1"), ("q2", "a2")])             # unzip -> ('q1','q2'), ('a1','a2')
  ```

* $\color{#00897B}\blacktriangleright$ **`all(iterable)` and `any(iterable)`:**
  * $\color{#0288D1}\bullet$ **C-Speed Short-Circuiting:** `all()` aborts immediately on the first falsy element (`False`); `any()` aborts immediately on the first truthy element (`True`).
  * $\color{#0288D1}\bullet$ **Generator Argument Rule:** Always pass generator expressions `all(check(x) for x in seq)`, **never** list comprehensions `all([check(x) for x in seq])` — list brackets evaluate every element upfront, defeating short-circuiting.
  * $\color{#D32F2F}\bullet$ **Vacuous Truth Trap:** `all([])` returns **`True`** (no falsy item was found) and `any([])` returns `False`. Guard empty batches with `if items and all(...):`.
  * $\color{#0288D1}\bullet$ **Counting Predicates:** Use `sum(1 for x in seq if cond)` to count how many items satisfy a condition.
  ```python
  all([]), any([])                                         # True (vacuous truth!), False
  items = [0.8, 0.9]
  bool(items and all(s > 0.7 for s in items))              # True (safe + short-circuits)
  ```

* $\color{#BF360C}\blacktriangleright$ **`map(func, *iterables)` and `filter(func, iterable)`:**
  * $\color{#0288D1}\bullet$ **Lazy Iterators:** Single-use C-level iterators that transform or filter elements on demand.
  * $\color{#0288D1}\bullet$ **When to Use:** Use `map(fn, seq)` when passing an existing named function (e.g., `map(float, strs)`). For inline math or custom expressions, prefer list/generator comprehensions over `map(lambda ...)` for readability.
  * $\color{#2E7D32}\bullet$ **Fastest Falsy Filter (`filter(None, seq)`):** The fastest C-speed idiom to remove all empty strings, `None`, `0`, and `False` values from a collection.
  ```python
  list(map(float, ["1.5", "2.8"]))                         # [1.5, 2.8]
  list(filter(None, ["Doc1", "", None, "Doc2"]))           # ['Doc1', 'Doc2']
  ```

* $\color{#4A148C}\blacktriangleright$ **`sorted(iterable, key=None, reverse=False)`:**
  * $\color{#0288D1}\bullet$ **Stable Sorting:** Returns a **new** list from any iterable using C-level stable $O(n \log n)$ Timsort/Powersort (leaves the original untouched; unlike `list.sort()` which mutates in-place and returns `None`).
  * $\color{#0288D1}\bullet$ **Compound Multi-Criteria Sorting:** Return a tuple from `key=` (e.g., `key=lambda c: (-c["score"], c["tokens"])`) to sort by primary and tie-breaker attributes.
  * $\color{#D32F2F}\bullet$ **Negation Trap:** Unary negation `-` works only on numeric types; attempting `-c["name"]` on strings raises `TypeError`.
  ```python
  chunks = [{"s": 0.9, "tok": 500}, {"s": 0.9, "tok": 120}]
  sorted(chunks, key=lambda c: (-c["s"], c["tok"]))        # [{'s':0.9,'tok':120}, {'s':0.9,'tok':500}]
  ```

* $\color{#1B5E20}\blacktriangleright$ **`round(number, ndigits=None)`:**
  * $\color{#0288D1}\bullet$ **Precision:** Returns `int` when `ndigits` is omitted. Negative `ndigits` rounds to tens, hundreds, or thousands (`round(148620, -3) -> 149000`).
  * $\color{#0288D1}\bullet$ **Banker's Rounding (Half-to-Even):** Exact half-way ties round to the nearest *even* digit to eliminate cumulative statistical bias (`round(2.5) -> 2`, `round(3.5) -> 4`).
  * $\color{#D32F2F}\bullet$ **Binary Float Precision Trap:** `round(2.675, 2)` evaluates to `2.67` because binary floats represent `2.675` as `2.6749999...`.
  * $\color{#2E7D32}\bullet$ **Exact Arithmetic:** For financial and billing calculations, use `decimal.Decimal` with `ROUND_HALF_UP`. For directional rounding, use `math.floor` or `math.ceil`.
  ```python
  from decimal import Decimal, ROUND_HALF_UP
  round(2.5), round(3.5), round(2.675, 2)                  # 2, 4, 2.67
  Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)  # Decimal('2.68')
  ```

* $\color{#0288D1}\blacktriangleright$ **`print(*objects, sep=' ', end='\n', file=None, flush=False)`:**
  * $\color{#0288D1}\bullet$ **Buffering Behavior:** Standard output is buffered in RAM until a newline `\n` is encountered, the buffer fills, or the process terminates.
  * $\color{#D32F2F}\bullet$ **AI Token Streaming Trap:** When streaming LLM tokens incrementally with `end=""`, default `flush=False` causes terminal output to stall until the complete response finishes.
  * $\color{#2E7D32}\bullet$ **Streaming Fix:** Always pass `flush=True` (`print(tok, end="", flush=True)`) to force immediate rendering.
  * $\color{#0288D1}\bullet$ **Production Standard:** Replace `print` with structured logging (`logging` / `structlog`) in production services.
  ```python
  for tok in ["AI ", "streams ", "live."]:
      print(tok, end="", flush=True)                       # renders immediately token-by-token
  ```

* $\color{#00897B}\blacktriangleright$ **`eval()`, `exec()`, and `ast.literal_eval()`:**
  * $\color{#0288D1}\bullet$ **`eval(expr)`:** Evaluates a single Python expression and returns its computed value. Raises `SyntaxError` on statements (`x = 10`).
  * $\color{#0288D1}\bullet$ **`exec(code)`:** Executes multi-line statements and scripts; always returns `None`.
  * $\color{#D32F2F}\bullet$ **Critical RCE Security Vulnerability:** Never pass untrusted user input or unvetted LLM outputs to `eval()` or `exec()` (prompt injection can execute arbitrary OS shell commands).
  * $\color{#2E7D32}\bullet$ **Safe Literal Parsing (`ast.literal_eval`):** Safely parses stringified Python literals (`dict`, `list`, `tuple`, `str`, `int`, `bool`, `None`). Blocks all code execution and function calls with `ValueError`.
  * $\color{#D32F2F}\bullet$ **Sandboxing Gotcha:** Passing `globals={}` is unsafe because Python automatically injects `__builtins__`. Even with restricted built-ins, Python cannot be safely sandboxed at the bytecode level. Production code runners isolate untrusted scripts inside Docker containers, gVisor microVMs, or WebAssembly (Pyodide).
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

* $\color{#0288D1}\blacktriangleright$ **Walrus Operator (`:=`, Python 3.8+):**
  * $\color{#0288D1}\bullet$ **Assignment in Expressions:** Assigns a variable inside an expression and returns its value simultaneously. Eliminates `while True` + `break` boilerplate in streaming loops.
  * $\color{#0288D1}\bullet$ **Comprehension Performance:** Avoids recomputing expensive function calls inside comprehension filter guards.
  * $\color{#D32F2F}\bullet$ **Precedence Trap:** `:=` has very low precedence — always wrap expressions in parentheses `(x := expr)`.
  ```python
  while (tok := stream.read_token()): process(tok)        # read, bind, and check in 1 line
  hits = [round(s, 2) for d in docs if (s := sim(d)) > 0.8]  # computes sim(d) ONCE, not twice
  ```

* $\color{#00897B}\blacktriangleright$ **Generator Delegation (`yield from`) & `itertools`:**
  * $\color{#0288D1}\bullet$ **`yield from`:** Delegates generation directly to an inner iterable or sub-generator at C-speed, eliminating nested `for item in gen: yield item` loops.
  * $\color{#0288D1}\bullet$ **`itertools.batched(seq, n)` (Python 3.12+):** Batches data into fixed-size tuples without slicing copies.
  * $\color{#0288D1}\bullet$ **`itertools.chain(*iterables)`:** Lazily chains multiple iterables sequentially with zero memory copying.
  * $\color{#0288D1}\bullet$ **`itertools.islice(iter, stop)`:** Lazily slices an iterator or infinite stream without loading items into memory.
  ```python
  from itertools import batched, chain, islice
  def corpus(): yield from pdf_stream(); yield from slack_stream()
  list(batched(range(1, 6), 2))                           # [(1, 2), (3, 4), (5,)] (3.12+)
  list(chain(["a"], ["b", "c"]))                          # ['a', 'b', 'c'] (zero-copy)
  list(islice(infinite_ids(), 3))                         # lazy pagination of infinite stream
  ```

* $\color{#BF360C}\blacktriangleright$ **Memory Optimization (`__slots__`, `del`, `weakref`):**
  * $\color{#0288D1}\bullet$ **`__slots__`:** Replaces the per-instance dynamic dictionary `__dict__` (~150 bytes) with a fixed C-struct array (~48 bytes). Reduces RAM consumption by 60–70% for millions of objects. Blocks assigning undeclared dynamic attributes (`AttributeError`).
  * $\color{#0288D1}\bullet$ **`del x` Semantics:** Does **not** immediately free memory — it only deletes the variable name and decrements the target object's reference count. Memory is freed only when the reference count drops to zero.
  * $\color{#0288D1}\bullet$ **`weakref.WeakValueDictionary`:** Holds weak references to cached values. Automatically evicts dictionary entries as soon as the rest of the application releases all strong references, preventing cache memory leaks.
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

* $\color{#4A148C}\blacktriangleright$ **Timing & Profiling (`perf_counter`, `timeit`, `cProfile`):**
  * $\color{#0288D1}\bullet$ **`time.perf_counter()`:** Monotonic nanosecond-resolution clock. Never steps backward during NTP time syncs or daylight saving adjustments (unlike `time.time()`).
  * $\color{#0288D1}\bullet$ **`timeit.timeit()`:** Designed for micro-benchmarks; runs snippets thousands of times to average out OS scheduling noise.
  * $\color{#0288D1}\bullet$ **`cProfile` & `pstats`:** Deterministic macro-profiler for identifying CPU bottlenecks across function call graphs.
  ```python
  import time, timeit, cProfile, pstats
  t0 = time.perf_counter(); work(); ms = (time.perf_counter() - t0) * 1000
  timeit.timeit("[x*2 for x in range(100)]", number=10_000)
  prof = cProfile.Profile(); prof.enable(); work(); prof.disable()
  pstats.Stats(prof).sort_stats("cumulative").print_stats(3)
  ```

* $\color{#1B5E20}\blacktriangleright$ **Memoization (`@lru_cache`) & Parametrized `@retry`:**
  * $\color{#0288D1}\bullet$ **`@functools.lru_cache(maxsize=N)`:** Caches deterministic function results in memory with Least-Recently-Used eviction. Inspect stats via `.cache_info()`.
  * $\color{#D32F2F}\bullet$ **Hashability Requirement Trap:** All arguments passed to an `@lru_cache` function must be hashable. Passing mutable `list` or `dict` raises `TypeError: unhashable type` (pass `tuple` or frozen structures instead).
  * $\color{#0288D1}\bullet$ **Parametrized Retry Decorator:** 3-layer closure pattern that intercepts network exceptions, waits exponentially or fixed delay, and retries up to $N$ attempts.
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

* $\color{#0288D1}\blacktriangleright$ **Advanced Context Managers (`contextlib`):**
  * $\color{#0288D1}\bullet$ **`@contextmanager`:** Converts a generator containing a single `yield` into a `with`-compatible context manager. Code before `yield` acts as `__enter__`; code after `yield` acts as `__exit__`. Wrap `yield` in `try ... finally` for guaranteed teardown.
  * $\color{#0288D1}\bullet$ **`contextlib.ExitStack`:** Dynamically opens and manages a variable list of context managers, ensuring all are closed cleanly regardless of exceptions.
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

* $\color{#00897B}\blacktriangleright$ **Structural Pattern Matching (`match / case`, Python 3.10+):**
  * $\color{#0288D1}\bullet$ **Pattern Matching Syntax:** Destructures dictionaries, tuples, lists, and class instances in a single declarative block.
  * $\color{#0288D1}\bullet$ **Wildcards & Guards:** `case _:` matches any unhandled pattern; `if condition:` adds boolean guards to pattern matching branches.
  ```python
  match payload:
      case {"action": "search", "query": str(q)}:         run_search(q)
      case {"bbox": [int(x1), int(y1), int(x2), int(y2)]}: crop(x1, y1, x2, y2)
      case {"error": str(msg), "code": int(c)} if c >= 500: alert(c, msg)
      case _:                                             handle_unknown(payload)
  ```

* $\color{#BF360C}\blacktriangleright$ **Assertions (`assert`) & The `-O` Production Trap:**
  * $\color{#0288D1}\bullet$ **Developer Invariants:** `assert condition, "message"` verifies internal state invariants and debugging assumptions.
  * $\color{#D32F2F}\bullet$ **Production Optimization Trap:** Running Python with the `-O` optimization flag (`python -O app.py`) completely removes all `assert` statements at compile time.
  * $\color{#2E7D32}\bullet$ **Production Rule:** Never use `assert` for authentication, input sanitization, or business logic. Always use explicit `if condition: raise ValueError(...)`.
  ```python
  assert tensor.shape == (32, 768), "Shape mismatch"      # internal invariant only
  if not api_key: raise ValueError("Missing API key")     # safe even under python -O
  ```

* $\color{#4A148C}\blacktriangleright$ **Dynamic Metaprogramming & Monkey Patching:**
  * $\color{#0288D1}\bullet$ **`__getattr__(self, name)`:** Fallback hook called **only** when an attribute does *not* exist in the object's `__dict__`. Essential for creating dynamic wrappers and API proxies.
  * $\color{#0288D1}\bullet$ **`__init_subclass__(cls, **kwargs)`:** Hook executed automatically when a subclass is created, enabling zero-boilerplate plugin registries and tool catalogs.
  * $\color{#0288D1}\bullet$ **Monkey Patching:** Dynamic runtime replacement of class methods (`Client.call = mock_call`) for offline unit testing. In formal test suites, always prefer `unittest.mock.patch` which auto-restores state upon exit.
  ```python
  REGISTRY = {}
  class BaseTool:
      def __init_subclass__(cls, name=None, **kw):
          super().__init_subclass__(**kw)
          REGISTRY[name or cls.__name__.lower()] = cls
  class SearchTool(BaseTool, name="web_search"): pass     # auto-registered in REGISTRY!
  ```

* $\color{#1B5E20}\blacktriangleright$ **Enterprise Domain Exception Hierarchies:**
  * $\color{#0288D1}\bullet$ **Unified Base Domain Exception:** Subclass all domain errors under an overarching base class (`AIPlatformError`) with structured metadata subclasses (`RateLimitExceededError`, `ContextWindowOverflowError`).
  * $\color{#0288D1}\bullet$ **Granular Control:** Callers can catch specific errors (`except ContextOverflowError:`) or implement safe broad fallbacks (`except AIPlatformError:`).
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

* $\color{#0288D1}\blacktriangleright$ **Structured Logging (`logging`):**
  * $\color{#0288D1}\bullet$ **Severity Hierarchy:** `DEBUG < INFO < WARNING < ERROR < CRITICAL`.
  * $\color{#0288D1}\bullet$ **Per-Module Logger:** Create with `logging.getLogger(__name__)` and configure `basicConfig()` once in your entrypoint.
  * $\color{#0288D1}\bullet$ **Performance Tip (Lazy `%s`):** Prefer `logger.debug("tok=%s", n)` over f-strings — Python skips string interpolation entirely when `DEBUG` is disabled.
  * $\color{#0288D1}\bullet$ **Automatic Tracebacks:** Use `logger.exception(...)` inside `except` blocks to auto-attach the full traceback (`sys.exc_info()`).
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

* $\color{#F57F17}\blacktriangleright$ **Interactive Debugging (`breakpoint()` & `pdb`):**
  * $\color{#0288D1}\bullet$ **Built-in `breakpoint()` (Python 3.7+):** Drops execution directly into Python's interactive debugger (`pdb`) at that line (replaces legacy `import pdb; pdb.set_trace()`). Lets you inspect/mutate live variables, evaluate expressions, and walk the call stack.
  * $\color{#0288D1}\bullet$ **Essential `(Pdb)` Commands:**
    * **`n` (Next):** Execute current line; step **over** function calls.
    * **`s` (Step):** Step **into** function call on current line.
    * **`c` (Continue):** Resume execution until the next breakpoint.
    * **`l` (List):** Display source code around the current line.
    * **`p expr` / `pp expr`:** Print / pretty-print variable or expression.
    * **`w` (Where):** Print full call stack trace.
    * **`u` / `d` (Up / Down):** Move up or down one stack frame.
    * **`q` (Quit):** Abort program execution immediately.
  * $\color{#0288D1}\bullet$ **Conditional Breakpoints in Loops:** Pause execution *only* on invalid data or anomalies:
  ```python
  def score_chunks(chunks: list[dict]) -> list[float]:
      for c in chunks:
          if c["score"] < 0:
              breakpoint()                   # Pauses ONLY on bad data!
      return [c["score"] for c in chunks]
  ```
  * $\color{#0288D1}\bullet$ **Crash-Time Debugging:** Run `pytest --pdb` (drops into pdb at the exact failing test line) or `python -m pdb script.py`.
  * $\color{#0288D1}\bullet$ **Environment Control (`PYTHONBREAKPOINT`):** Set `PYTHONBREAKPOINT=0` to disable all `breakpoint()` calls globally without editing code, or set `PYTHONBREAKPOINT=ipdb.set_trace` to swap in a richer debugger.
  * $\color{#D32F2F}\bullet$ **Production Trap:** Never commit `breakpoint()` to production — in a headless server or Docker container without `stdin`, it hangs the worker indefinitely unless `PYTHONBREAKPOINT=0` is set.
  * $\color{#2E7D32}\bullet$ **VS Code Alternative:** Click the red gutter dot + press **F5** (Debug) for visual breakpoints, watch variables, and conditional expressions without touching source code.

* $\color{#00897B}\blacktriangleright$ **Specialized Collections (`collections`):**
  * $\color{#0288D1}\bullet$ **`deque(maxlen=N)`:** $O(1)$ `append`/`appendleft`/`pop`/`popleft` (replaces $O(N)$ `list.insert(0)` / `list.pop(0)`). Setting `maxlen` auto-evicts oldest items (ideal for fixed sliding-window chat buffers).
  * $\color{#0288D1}\bullet$ **`defaultdict(factory)`:** Auto-creates missing keys using a callable (`list`, `int`, `set`). Eliminates defensive `KeyError` checks.
  * $\color{#D32F2F}\bullet$ **Defaultdict Trap:** Merely reading `d["missing"]` *inserts* that key into the dict. Use `d.get(k)` for read-only inspection.
  * $\color{#0288D1}\bullet$ **`Counter(iterable)`:** Instant frequency table with `.most_common(k)` and dict arithmetic (`+`, `-`).
  ```python
  from collections import Counter, defaultdict, deque

  win = deque(maxlen=2); win.extend(["m1", "m2", "m3"])  # deque(['m2', 'm3']) — 'm1' auto-evicted
  groups = defaultdict(list); groups["user"].append("Hi") # {'user': ['Hi']} (no KeyError)
  Counter("banana").most_common(2)                        # [('a', 3), ('n', 2)]
  ```

* $\color{#BF360C}\blacktriangleright$ **Hermetic Testing (`pytest` & `unittest.mock.patch`):**
  * $\color{#0288D1}\bullet$ **Zero-Cost Test Discovery:** `pytest` auto-discovers `test_*.py` files and `test_*` functions, using plain `assert`, `pytest.raises(Err)`, `@pytest.fixture`, and `@pytest.mark.parametrize`.
  * $\color{#0288D1}\bullet$ **Auto-Restoring Mocks:** Use `unittest.mock.patch` (context manager or decorator) instead of manual monkey patching — it **auto-restores** the original object on exit.
  * $\color{#D32F2F}\bullet$ **Patch Target Trap:** Patch where the symbol is **imported/used** (`"my_app.fetch"`), not where it was originally defined (`"httpx.get"`).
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

* $\color{#4A148C}\blacktriangleright$ **Regular Expressions (`re`):**
  * $\color{#0288D1}\bullet$ **Raw Strings (`r"..."`):** Always use raw strings so backslashes aren't consumed by Python escapes (`\d`, `\b`).
  * $\color{#0288D1}\bullet$ **Core Operations:** `re.search()` (first match $\to$ `Match | None`), `re.findall()` (all matches $\to$ `list`), `re.sub()` (replace/redact), and `re.compile()` (caches patterns reused in loops).
  * $\color{#D32F2F}\bullet$ **Greedy vs. Lazy Trap:** `.*` is **greedy** (matches to the *last* delimiter across the whole text); `.*?` is **lazy/non-greedy** (stops at the *first* closing delimiter — mandatory for extracting ```` ```json ... ``` ```` blocks).
  ```python
  import re
  text = '```json\n{\"a\": 1}\n``` and ```json\n{\"b\": 2}\n```'
  re.findall(r"```json\s*(.*?)\s*```", text, re.DOTALL)  # ['{"a": 1}', '{"b": 2}'] (lazy .*? + DOTALL)
  re.sub(r"\b\d{3}-\d{4}\b", "[REDACTED]", "Call 555-0199")  # 'Call [REDACTED]'
  ```

* $\color{#1B5E20}\blacktriangleright$ **Configuration & Secrets (`python-dotenv`):**
  * $\color{#0288D1}\bullet$ **Secret Loading:** Loads `KEY=VALUE` pairs from local `.env` file into `os.environ` at startup via `load_dotenv()`.
  * $\color{#2E7D32}\bullet$ **Git Hygiene:** Always put `.env` in `.gitignore` and commit a blank `.env.example` template.
  * $\color{#0288D1}\bullet$ **Fail-Fast Access:** Use `os.environ["KEY"]` so missing secrets raise `KeyError` immediately at startup.
  ```python
  import os
  from dotenv import load_dotenv

  load_dotenv()                                      # Reads .env into os.environ
  api_key = os.environ["OPENAI_API_KEY"]             # Fails fast with KeyError if missing
  ```

---

<a id="chapter-22"></a>

## 📐 $\Large\color{#4A148C}\blacksquare\space\color{#6A1B9A}{\textsf{22 — Type Hints and Pydantic}}$

* $\color{#0288D1}\blacktriangleright$ **Static Type Hints & Runtime Non-Enforcement:**
  * $\color{#0288D1}\bullet$ **Syntax:** Annotate variables (`x: int = 5`), parameters, and return types (`-> str`).
  * $\color{#D32F2F}\bullet$ **No Runtime Enforcement:** Standard Python type hints are **never enforced at runtime** (`age: int = "oops"` runs without errors). They serve static checkers (`mypy`, `pyright`), IDE autocompletion, and human documentation.
  ```python
  name: str = "Ada"
  def greet(person: str) -> str: return f"Hello, {person}"
  ```

* $\color{#00897B}\blacktriangleright$ **Collections, Optionals & Typing Utilities (Python 3.10+):**
  * $\color{#0288D1}\bullet$ **Built-in Generics:** Use standard lowercase collections (`list[int]`, `dict[str, float]`, `tuple[int, int]`) directly without importing `List`, `Dict`, `Tuple` from `typing`.
  * $\color{#0288D1}\bullet$ **Union Pipe Operator:** Use `X | None = None` for nullable optional values (replaces `Optional[X]`).
  * $\color{#0288D1}\bullet$ **Literal Types:** Use `Literal["fast", "accurate"]` to restrict parameters to specific allowed constant values.
  * $\color{#0288D1}\bullet$ **Callable Types:** `Callable[[InType1, InType2], OutType]` specifies function signatures.
  * $\color{#0288D1}\bullet$ **`Any` Type:** Use sparingly for unstructured raw JSON payloads where structure cannot be guaranteed.
  ```python
  from typing import Any, Callable, Literal

  scores: list[int] = [90, 75]
  email: str | None = None                                 # optional / nullable
  def set_mode(mode: Literal["fast", "accurate"]) -> None: ...
  embed_fn: Callable[[str], list[float]]                   # function taking str -> list[float]
  ```

* $\color{#BF360C}\blacktriangleright$ **Pydantic `BaseModel` — Runtime Validation & Coercion:**
  * $\color{#0288D1}\bullet$ **Active Boundary Validation:** Unlike `@dataclass`, Pydantic actively validates external data at system boundaries (REST APIs, user forms, LLM outputs) and coerces compatible types (e.g., string `"36"` $\to$ integer `36`).
  * $\color{#0288D1}\bullet$ **Field Constraints:** Use `Field(...)` for numeric bounds (`ge`, `le`), string lengths (`min_length`), and pattern regexes.
  * $\color{#0288D1}\bullet$ **Custom Validators:** Use `@field_validator` paired with `@classmethod` for custom business rules.
  * $\color{#D32F2F}\bullet$ **Fail-Fast `ValidationError`:** Invalid payloads raise `ValidationError` with structured error locations pinpointing the exact offending field.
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

* $\color{#4A148C}\blacktriangleright$ **Serialization & Deserialization:**
  * $\color{#0288D1}\bullet$ **JSON Parsing:** `Model.model_validate_json(raw_json)` validates raw JSON strings directly at the boundary.
  * $\color{#0288D1}\bullet$ **Model Export:** `u.model_dump()` exports to a standard Python dictionary; `u.model_dump_json()` exports to a JSON string.
  * $\color{#0288D1}\bullet$ **Dict Unpacking:** Rehydrate instances via `Model(**d)`.
  ```python
  u2 = User.model_validate_json('{"name": "Bo", "age": 29}')  # JSON str -> validated User
  d = u2.model_dump()                                         # {'name': 'Bo', 'age': 29, ...}
  s = u2.model_dump_json()                                    # '{"name":"Bo","age":29,...}'
  restored = User(**d)                                        # dict -> validated User
  ```

* $\color{#1B5E20}\blacktriangleright$ **Environment Secrets & Config (`pydantic-settings`):**
  * $\color{#0288D1}\bullet$ **Automatic Loading:** Subclass `BaseSettings` to auto-load and validate required environment variables at process startup.
  * $\color{#0288D1}\bullet$ **Case-Insensitive Mapping:** Maps attributes to environment variables case-insensitively (`openai_api_key` $\leftrightarrow$ `OPENAI_API_KEY`).
  * $\color{#2E7D32}\bullet$ **Security Invariant:** Missing required secrets raise `ValidationError` immediately at launch, preventing silent runtime failures in production.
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

* $\color{#0288D1}\blacktriangleright$ **The GIL (Global Interpreter Lock):**
  * $\color{#0288D1}\bullet$ **Single Thread Bytecode Execution:** In standard CPython, a mutex ensures only **one thread executes Python bytecode at any given moment**.
  * $\color{#0288D1}\bullet$ **CPU-Bound Limitation:** Multithreading in Python does **not** accelerate pure Python CPU math.
  * $\color{#2E7D32}\bullet$ **I/O GIL Release:** Threads automatically *release* the GIL while waiting on network sockets, file I/O, or sleeping, allowing I/O-bound operations to overlap.

* $\color{#00897B}\blacktriangleright$ **Async (`asyncio`) — Default for I/O-Bound AI Workloads:**
  * $\color{#0288D1}\bullet$ **Cooperative Multitasking:** Single-threaded event loop (`asyncio.run()`) where coroutines voluntarily yield control at `await` points during network/disk I/O.
  * $\color{#0288D1}\bullet$ **Concurrent Fan-Out:** `asyncio.gather(*tasks)` overlaps multiple network requests concurrently.
  * $\color{#0288D1}\bullet$ **Background Tasks:** `asyncio.create_task()` schedules background coroutines on the running loop.
  * $\color{#0288D1}\bullet$ **Concurrency Throttle:** Use `asyncio.Semaphore(N)` to cap simultaneous outgoing requests and prevent HTTP 429 rate limits.
  * $\color{#D32F2F}\bullet$ **3 Critical Async Traps:**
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

* $\color{#BF360C}\blacktriangleright$ **Threads (`ThreadPoolExecutor`) — For Legacy Blocking I/O:**
  * $\color{#0288D1}\bullet$ **Shared Memory Space:** Multiple OS threads sharing process heap memory (GIL-bound).
  * $\color{#0288D1}\bullet$ **When to Use:** Use for I/O-bound operations when working with third-party libraries that lack `async` APIs (e.g., standard `urllib`, legacy database drivers, blocking file disk reads).
  ```python
  from concurrent.futures import ThreadPoolExecutor
  import urllib.request

  def download(url: str) -> bytes:
      return urllib.request.urlopen(url).read()[:50]

  with ThreadPoolExecutor(max_workers=3) as pool:
      results = list(pool.map(download, ["https://example.com"] * 3))
  ```

* $\color{#4A148C}\blacktriangleright$ **Processes (`ProcessPoolExecutor`) — For CPU-Bound Work:**
  * $\color{#0288D1}\bullet$ **Multi-Core Parallelism:** Spawns independent OS child processes, each with its **own Python interpreter, distinct memory space, and separate GIL**.
  * $\color{#0288D1}\bullet$ **Cost & Requirement:** Higher memory and process-spawn overhead. Always protect execution with `if __name__ == "__main__":` to prevent fork bombs on Windows/macOS.
  ```python
  from concurrent.futures import ProcessPoolExecutor

  def heavy(n: int) -> int:
      return sum(i * i for i in range(n))

  if __name__ == "__main__":
      with ProcessPoolExecutor() as pool:
          results = list(pool.map(heavy, [1_000_000, 1_000_000]))
  ```

* $\color{#1B5E20}\blacktriangleright$ **Concurrency Decision Architecture:**
  * $\color{#0288D1}\bullet$ **I/O-Bound (LLM APIs, Database queries, Microservices):** Default to **`asyncio`** (lightweight, non-blocking). Use `ThreadPoolExecutor` only if third-party libraries are synchronous.
  * $\color{#0288D1}\bullet$ **CPU-Bound Pure Python (Heavy text parsing, regex extraction across gigabytes):** Use **`ProcessPoolExecutor`** to distribute work across CPU cores.
  * $\color{#0288D1}\bullet$ **Heavy Numeric/Tensor Math (Embeddings, Matrix Multiplication):** Use **NumPy / PyTorch** — their underlying C/CUDA routines execute outside Python bytecode and bypass the GIL automatically.

---

<a id="chapter-24"></a>

## 🌐 $\Large\color{#00695C}\blacksquare\space\color{#00897B}{\textsf{24 — AI Essentials: NumPy and HTTP}}$

* $\color{#0288D1}\blacktriangleright$ **NumPy Basics & Vectorization:**
  * $\color{#0288D1}\bullet$ **Contiguous C Memory:** Stores homogeneous numbers in contiguous C-arrays (`np.ndarray`), eliminating Python object boxing overhead.
  * $\color{#0288D1}\bullet$ **SIMD Vectorization:** Executes mathematical operations across entire arrays simultaneously in C/BLAS SIMD instructions — 50–100x faster than standard Python `for` loops.
  * $\color{#0288D1}\bullet$ **Array Properties:** Inspect dimensions via `.shape` and data type via `.dtype`.
  * $\color{#D32F2F}\bullet$ **Looping Anti-Pattern:** Never iterate over large numeric arrays in pure Python `for` loops — pointer chasing destroys memory cache locality and tanks performance.
  ```python
  import numpy as np
  a = np.array([1, 2, 3], dtype=np.float32)       # 1-D vector; a.shape -> (3,), a.dtype -> float32
  m = np.array([[1, 2], [3, 4]])                  # 2-D matrix; m.shape -> (2, 2)
  a * 10, a.mean(), a.sum(), a.max()              # array([10.,20.,30.]), 2.0, 6.0, 3.0
  float(np.dot(a, a)), float(a @ a)               # 14.0, 14.0 (vectorized dot product)
  ```

* $\color{#00897B}\blacktriangleright$ **Cosine Similarity, Embeddings & RAG Core:**
  * $\color{#0288D1}\bullet$ **Embeddings:** Dense numeric vectors representing semantic meaning in high-dimensional space.
  * $\color{#0288D1}\bullet$ **Cosine Similarity Metric:** Measures angular alignment between two vectors in the range `[-1, 1]` (`+1` = identical meaning, `0` = orthogonal/unrelated, `-1` = diametrically opposed).
  * $\color{#0288D1}\bullet$ **Length Invariance:** Normalizes by vector magnitude, ensuring short sentences and long paragraphs on the same topic produce high similarity scores.
  * $\color{#0288D1}\bullet$ **Vector Database & RAG Pipeline:** Vector databases (pgvector, Pinecone, Qdrant) index millions of chunk embeddings; RAG systems retrieve top-$k$ nearest neighbors to inject as context into LLM prompts.
  ```python
  def cosine_sim(u: np.ndarray, v: np.ndarray) -> float:
      return float(np.dot(u, v) / (np.linalg.norm(u) * np.linalg.norm(v)))

  dog, puppy, mkt = np.array([0.9, 0.1, 0.0]), np.array([0.8, 0.2, 0.0]), np.array([0.0, 0.1, 0.9])
  round(cosine_sim(dog, puppy), 3), round(cosine_sim(dog, mkt), 3)  # 0.985, 0.135
  ```

* $\color{#BF360C}\blacktriangleright$ **Synchronous HTTP (`requests`):**
  * $\color{#0288D1}\bullet$ **Simple Blocking Requests:** Ideal for quick CLI scripts, offline utilities, and synchronous integration tests.
  * $\color{#0288D1}\bullet$ **JSON Auto-Handling:** Passing `json={...}` automatically serializes dictionaries and sets the `Content-Type: application/json` header.
  * $\color{#D32F2F}\bullet$ **Mandatory Timeout Trap:** Always specify an explicit `timeout=...`. Without it, network drops or hung servers freeze your process indefinitely.
  * $\color{#D32F2F}\bullet$ **Status Validation Trap:** Always invoke `resp.raise_for_status()` before calling `resp.json()`. Otherwise, 4xx/5xx HTML error pages are forwarded to the JSON parser, masking the underlying HTTP failure.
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

* $\color{#4A148C}\blacktriangleright$ **Asynchronous HTTP (`httpx`) & SSE Streaming:**
  * $\color{#0288D1}\bullet$ **Connection Pooling:** Reuse a single `httpx.AsyncClient(timeout=10.0)` context manager to maintain open TCP/TLS connections across concurrent coroutines.
  * $\color{#0288D1}\bullet$ **Concurrent HTTP Fan-Out:** Pass multiple async requests into `asyncio.gather()` to overlap network latency.
  * $\color{#0288D1}\bullet$ **Server-Sent Events (SSE) Streaming:** Use `async with client.stream(...) as resp:` and `async for chunk in resp.aiter_text():` to stream LLM completion tokens in real-time.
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

* $\color{#1B5E20}\blacktriangleright$ **Secrets Management via Environment Variables:**
  * $\color{#D32F2F}\bullet$ **Zero Hardcoded Secrets:** Never hardcode API keys or credentials directly into source files.
  * $\color{#0288D1}\bullet$ **Fail-Fast Loading:** Retrieve secrets from `os.environ` (or `.env` via `python-dotenv`) and raise an immediate exception if missing.
  ```python
  import os
  api_key = os.environ.get("OPENAI_API_KEY")
  if not api_key: raise RuntimeError("Set OPENAI_API_KEY first")
  headers = {"Authorization": f"Bearer {api_key}"}
  ```

---

<a id="chapter-25"></a>

## 🏆 $\Large\color{#BF360C}\blacksquare\space\color{#D84315}{\textsf{25 — Milestone: Typed API CLI Tool}}$

* $\color{#0288D1}\blacktriangleright$ **Environment Setup & Dependency Isolation:**
  * $\color{#0288D1}\bullet$ **Virtual Environment:** Always isolate project dependencies inside a local `.venv`.
  * $\color{#0288D1}\bullet$ **Core Production Stack:** Install `httpx` (async HTTP), `pydantic` (runtime boundary validation), and `tenacity` (resilience and retry decorators), then freeze dependencies to `requirements.txt`.
  ```powershell
  python -m venv .venv; .\.venv\Scripts\Activate.ps1
  pip install httpx pydantic tenacity && pip freeze > requirements.txt
  ```

* $\color{#00897B}\blacktriangleright$ **The 3 Guarded Production Boundaries:**
  * $\color{#0288D1}\bullet$ **1. Network Boundary (`httpx` + `@retry`):**
    * Managed context manager `async with httpx.AsyncClient(timeout=10)` prevents socket leaks and connection hangs.
    * `resp.raise_for_status()` traps HTTP 4xx/5xx errors immediately.
    * `@retry` (`tenacity`) automatically retries transient network dropouts (3 attempts with 1s fixed wait).
  * $\color{#0288D1}\bullet$ **2. Data Shape Boundary (`Pydantic`):**
    * `Todo(**resp.json())` validates external API payloads against a `BaseModel` schema at the ingestion boundary.
    * Raises `ValidationError` instantly on API drift, missing keys, or type mismatches.
  * $\color{#0288D1}\bullet$ **3. Orchestration Boundary (`asyncio.gather` + Chained Exceptions):**
    * `asyncio.gather(*tasks)` overlaps multiple network requests concurrently.
    * Outer `try/except` wraps lower-level errors in a domain exception (`raise TodoError(...) from err`), preserving root-cause tracebacks.

* $\color{#BF360C}\blacktriangleright$ **Complete Production CLI Reference (`main.py`):**
  * $\color{#0288D1}\bullet$ Combines the `__name__ == "__main__"` execution guard, async fan-out, automated retries, context managers, custom chained exceptions, Pydantic validation, ternary expressions, and aligned f-string formatting (`[:40]:<40`).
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
