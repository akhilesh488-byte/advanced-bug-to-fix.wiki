## Agent 1 (Bug Tracer) — Context & Toolkit

To keep the context window small and prevent hallucinations on large repositories, Agent 1 starts with minimal context and uses token-efficient, AST-aware tools to inspect code on demand.

---

### 1. Initial Context (Provided at Start)

Agent 1 receives the user's bug prompt alongside the repository file list with exact line counts:

```text
src/main.py (45 lines)
src/billing/processor.py (620 lines)
src/billing/utils.py (110 lines)
```

> **Context Optimization:** If a file is under ~150 lines, Agent 1 knows it can safely read the entire file; if a file is large (e.g., 620 lines), it inspects function and class signatures first.

---

### 2. Tools

1. **`get_repo_symbols(path)`**
   - Extracts class and function signatures with parameter names, data types, return types, and exact `(start_line - end_line)` ranges.

2. **`extract_function(file_path, symbol_name)`** *(or `read_file(file_path, start_line, end_line)`)*
   - Pulls just the targeted function or class body using its AST line boundaries—or reads the full file when the file is short or the code is module-level.

3. **`search_code(query)` (AST-Aware Search)**
   - Searches for the snippet or keyword and uses Python's `ast` to determine whether the match is enclosed inside a function/class or sits at the module level:
     - **Inside a function:** Outputs `src/billing/processor.py:214 — inside function calculate_tax()` so Agent 1 can immediately extract `calculate_tax`.
     - **Outside any function:** Outputs `src/billing/processor.py:12 — [MODULE LEVEL: not inside any function — read file lines 1-50]` so Agent 1 reads the top-level code instead of hunting for a non-existent function.

4. **`probe_file` + `run_shell` (Sandbox Diagnostic Probing)**
    - Added dedicated scratch/probe capability inside the container so Agent 1 can inject temporary logging or run standalone reproduction scripts—while strictly prohibiting it from writing production fixes (which stays Agent 2's job).
5. **`submit_context_report(...)`**
   - Submits the verified root cause, runtime proof, and affected locations—signaling the host orchestrator to tear down Agent 1's sandbox cleanly and hand off to Agent 2.