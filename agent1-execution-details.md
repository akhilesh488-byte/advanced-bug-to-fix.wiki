## Agent 1 (Bug Tracer) — Context, Workflow & Toolkit

To keep the context window small and prevent hallucinations on large repositories, **Agent 1** starts with minimal context in a **fresh, zero-history context window** and uses token-efficient, AST-aware tools to localize and reproduce the bug before handing off to Agent 2.

---

### 1. Core Design Guarantees

* **Zero Production Mutations:** Agent 1 never edits tracked repository files. All diagnostic scripts or temporary reproduction harnesses live strictly inside `/tmp/scratch/` (or are wiped cleanly before Agent 2 starts).
* **Mandatory Reproduction Oracle:** Agent 1 must establish a deterministic, non-interactive `repro.command` and capture its exact exit code and failure signature so Agent 2 and Agent 3 share the same verification target.
* **Strictly Factual Output (No Fix Guessing):** Agent 1 reports verified root causes, exact `code_map` coordinates, and behavioral invariants—never proposed patch implementations, preventing upstream anchoring in Agent 2.
* **Re-Diagnosis Support (Cycle 2):** When re-invoked after an Agent 2 escalation or Agent 3 `REJECT_TO_AGENT1`, Agent 1 reads `current_agent1.json` (containing `prior_diagnoses`), `current_agent2.json` (containing falsification evidence), and `current_agent3.json` (if rejected by Agent 3) so it never repeats an invalidated hypothesis.

---

### 2. Execution & Routing Flow

```mermaid
flowchart TD
    subgraph Setup["1. Orchestrator Setup (Fresh Context)"]
        Start(["Agent 1 Invoked"]) --> EntryCheck{"Entry Source?"}
        EntryCheck -->|Cycle 1 Initial| InitCtx["Load Initial Context<br/>- User bug prompt<br/>- File manifest with line counts"]
        EntryCheck -->|Escalation or A3 Reject| ReCtx["Load Re-Diagnosis Context<br/>- User bug prompt + file manifest<br/>- current_agent1.json prior_diagnoses<br/>- current_agent2.json falsification<br/>- current_agent3.json if rejected"]
    end

    InitCtx --> Triage
    ReCtx --> Triage

    subgraph Investigate["2. AST-Aware Code Localization"]
        Triage["Scan Manifest and Search<br/>- search_code AST-aware lookup<br/>- Check file line counts"] --> SizeCheck{"File under<br/>150 lines?"}
        SizeCheck -->|Yes| ReadFull["read_file<br/>- Read full file directly"]
        SizeCheck -->|No| GetSym["get_repo_symbols<br/>- Inspect signatures and line spans<br/>- extract_function on targets"]
        ReadFull --> Trace["Trace Cross-File Flow<br/>- Map callers, invariants, and blast radius"]
        GetSym --> Trace
    end

    Trace --> ReproStep

    subgraph Probe["3. Sandbox Reproduction and Probing"]
        ReproStep{"Existing test<br/>reproduces bug?"}
        ReproStep -->|Yes| RunRepro["run_shell<br/>- Execute repro command on base"]
        ReproStep -->|No| WriteProbe["probe_file in /tmp/scratch/<br/>- Write standalone repro script<br/>- Execute via run_shell"]
        RunRepro --> Confirmed{"Bug reproduced<br/>with exact error?"}
        WriteProbe --> Confirmed
    end

    subgraph Exit["4. Exit via submit_context and Host Routing"]
        Confirmed -->|Yes| SubmitPass["submit_context: status = diagnosed<br/>- Overwrite current_agent1.json<br/>- Append entry to ledger.jsonl<br/>- Wipe /tmp/scratch/* on host<br/>- Route to Agent 2"]

        Confirmed -->|No| SubmitMismatch["submit_context: status = not_reproducible<br/>- Record mismatch reason in report<br/>- Overwrite current_agent1.json and append ledger<br/>- Destroy sandbox container<br/>- Exit pipeline immediately"]
    end

    classDef setup fill:#1e293b,stroke:#64748b,color:#f8fafc
    classDef modeA fill:#0f2942,stroke:#38bdf8,color:#f8fafc
    classDef modeB fill:#2e1a47,stroke:#a855f7,color:#f8fafc
    classDef approve fill:#064e3b,stroke:#10b981,color:#ecfdf5
    classDef fail fill:#450a0a,stroke:#ef4444,color:#fef2f2

    class Start,EntryCheck,InitCtx,ReCtx setup
    class Triage,SizeCheck,ReadFull,GetSym,Trace modeA
    class ReproStep,RunRepro,WriteProbe,Confirmed modeB
    class SubmitPass approve
    class SubmitMismatch fail
```

---

### 3. Initial Context (Provided at Start)

Agent 1 receives the user's bug prompt alongside the repository file list with exact line counts:

```text
src/main.py (45 lines)
src/billing/processor.py (620 lines)
src/billing/utils.py (110 lines)
```

> **Context Optimization:** If a file is under ~150 lines, Agent 1 reads the entire file directly; if a file is large (e.g., 620 lines), it inspects function and class signatures first via `get_repo_symbols`.

---

### 4. Toolkit Reference

| Tool | Scope & Guardrail |
| :--- | :--- |
| `get_repo_symbols(path)` | Extracts class and function signatures with parameter names, types, return types, and exact `(start_line - end_line)` spans. |
| `extract_function(file_path, symbol_name)` | Pulls just the targeted function or class body using its AST line boundaries. |
| `read_file(file_path, start_line, end_line)` | Reads bounded line windows (or full files when under ~150 lines or when matches sit at module level). |
| `search_code(query)` | AST-aware keyword/symbol search that reports whether each hit sits inside a named function/class or at `[MODULE LEVEL]`. |
| `probe_file(filename, content)` | Writes standalone diagnostic/reproduction scripts strictly inside `/tmp/scratch/` (blocks writes to `/workspace/repo`). |
| `run_shell(command)` | Runs reproduction commands and `/tmp/scratch/` diagnostic probes on `base`; enforces timeouts and blocks mutating Git commands. |
| `submit_context(report)` | Validates the Pydantic schema (`repro`, `root_cause`, `code_map`, `invariants`), updates tool-managed `prior_diagnoses`, overwrites `current_agent1.json`, appends to `ledger.jsonl`, and hands off to Agent 2. |