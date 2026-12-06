# Agent 2 — Experimenter & Patch Builder

**Agent 2** is the stateful, budget-bounded experimenter of the pipeline. It runs in a **fresh, zero-history context window** on every trial inside the isolated sandbox container (`/workspace/repo` and `/tmp/scratch`), prototyping fixes, running fail-fast verification, and committing clean patches onto the single active branch (`fix/active`) for Agent 3 to audit.

---

## Core Design Guarantees

* **Host-Managed Git & Single Active Branch (`fix/active`):** Agent 2 never executes mutating Git commands (`checkout`, `commit`, `reset`, `clean`, `push`). The host orchestrator resets `fix/active` to `base` and wipes `/tmp/scratch/` on internal retries (`agent2 -> agent2`) or abandoned paths, while keeping `fix/active` intact when entering from Agent 3 rectification (`agent3 -> agent2`).
* **Fresh Context & Zero Diff Bloat:** Message history is wiped before every invocation and retry. Agent 2 reads `current_agent1.json`, its own `current_agent2.json` (which stores only compact 1-line `prior_attempts` summaries: `cycle`, `attempt`, `summary`, `outcome`—no raw diffs or dead commit SHAs), and `current_agent3.json` when rectifying.
* **No Redundant Baseline Re-Run:** Agent 2 trusts Agent 1's verified baseline on `base` and skips re-running `repro.command` before editing. The reproduction command runs for the first time as Tier 1 verification after the candidate fix is applied.
* **Loop-Free Budget & Latch Control:** Governed by `agent2_max_tries` (`3` on initial entry, `1` on Agent 3 rectification) and the one-way `a2_fallback_used` latch in `PipelineState`, guaranteeing at most one escalation back to Agent 1.

---

## Execution & Routing Flow

```mermaid
flowchart TD
    subgraph Setup["1. Orchestrator Setup"]
        Start(["Agent 2 Invoked"]) --> EntryCheck{"Entry Source?"}
        EntryCheck -->|Internal Retry| Reset["Host Reset<br/>- Reset fix/active to base<br/>- Wipe /tmp/scratch/*"]
        EntryCheck -->|From Agent 1| FreshBranch["Prepare Branch<br/>- Checkout fix/active from base<br/>- Wipe /tmp/scratch/*"]
        EntryCheck -->|From Agent 3 Rectify| KeepBranch["Keep fix/active Intact<br/>- Set agent2_max_tries = 1<br/>- Wipe /tmp/scratch/*"]
        Reset --> Ctx
        FreshBranch --> Ctx
        KeepBranch --> Ctx["Load Fresh Context<br/>- current_agent1.json<br/>- current_agent2.json prior_attempts<br/>- current_agent3.json if rectifying"]
    end

    Ctx --> Inspect["Read code_map Windows<br/>- read_file and extract_function<br/>- Choose Prototyping Path"]

    subgraph Proto["2. Hybrid Prototyping"]
        Inspect --> PathPick{"Change Scope?"}
        PathPick -->|Path A: Isolated Logic| PathA["Scratch Prototyping<br/>- write_file /tmp/scratch/a2_edges.py<br/>- run_shell edge-case iterations<br/>- Apply surgical edit_file to repo"]
        PathPick -->|Path B: Multi-File or Rectify| PathB["Direct Branch Edit<br/>- Skip /tmp/scratch<br/>- Surgical edit_file in /workspace/repo"]
    end

    PathA --> Verify
    PathB --> Verify

    subgraph Verify["3. Fail-Fast 3-Tier Verification"]
        T1["Tier 1: Repro Oracle<br/>- Run current_agent1.repro.command"]
        T1 -->|Pass| T2["Tier 2: Static Checks<br/>- Scoped lint and type checks"]
        T2 -->|Pass| T3["Tier 3: Targeted Unit Tests<br/>- Run affected test modules"]
        T1 -->|Fail| FailCheck
        T2 -->|Fail| FailCheck
        T3 -->|Fail| FailCheck{"Root cause<br/>disproved?"}
    end

    subgraph Routing["4. Exit via submit_context and Host Routing"]
        T3 -->|Pass| PassCommit["submit_context: ready_for_audit<br/>- execution_success = true<br/>- Host stages tracked + new files<br/>- Commit fix/active and keep a2_edges.py<br/>- Route to Agent 3 Mode A"]

        FailCheck -->|Yes and fallback unused| Escalate["submit_context: escalate_to_agent1<br/>- execution_success = false<br/>- Record falsification evidence<br/>- Set a2_fallback_used = true<br/>- Reset to base and route to Agent 1"]

        FailCheck -->|No| BudgetCheck{"Remaining<br/>tries greater than 0?"}
        BudgetCheck -->|Yes| Retry["submit_context: retry<br/>- Append 1-line summary to prior_attempts<br/>- Loop to Agent 2 internal retry"]

        BudgetCheck -->|No| FallbackLatch{"a2_fallback_used?"}
        FallbackLatch -->|false| FallbackA1["submit_context: exhausted<br/>- execution_success = false<br/>- Set a2_fallback_used = true<br/>- Reset to base and route to Agent 1"]
        FallbackLatch -->|true| ToA3ModeB["submit_context: exhausted<br/>- execution_success = false<br/>- Route to Agent 3 Mode B Fault Triage"]
    end

    classDef setup fill:#1e293b,stroke:#64748b,color:#f8fafc
    classDef modeA fill:#0f2942,stroke:#38bdf8,color:#f8fafc
    classDef modeB fill:#2e1a47,stroke:#a855f7,color:#f8fafc
    classDef approve fill:#064e3b,stroke:#10b981,color:#ecfdf5
    classDef reject fill:#451a03,stroke:#f59e0b,color:#fef3c7
    classDef fail fill:#450a0a,stroke:#ef4444,color:#fef2f2

    class Start,EntryCheck,Reset,FreshBranch,KeepBranch,Ctx setup
    class Inspect,PathPick,PathA,PathB modeA
    class T1,T2,T3,FailCheck modeB
    class PassCommit approve
    class Retry,Escalate,FallbackA1 reject
    class ToA3ModeB fail
```

---

## Prototyping & Verification Modes

### Hybrid Prototyping Paths
* **Path A — Isolated Logic (`/tmp/scratch/a2_edges.py`):** Used for pure functions, regexes, math/date formulas, SQL queries, or serialization edge cases. Agent 2 writes a stateless Python script via `write_file`, runs rapid edge-case checks via `run_shell` (fresh imports on every run—no persistent Jupyter kernel), then applies the clean patch to `/workspace/repo` with `edit_file`. On pass, `/tmp/scratch/a2_edges.py` is left intact so Agent 3 can inspect what was already tested.
* **Path B — Multi-File, Stateful, or Rectification (`/workspace/repo`):** Used for class hierarchies, ORM/DB state, async flows, multi-file refactors, or Agent 3 rectification passes. Agent 2 skips `/tmp/scratch` and applies surgical edits directly on `fix/active`.

### Fail-Fast 3-Tier Verification Ladder
Executed strictly in order—Agent 2 stops at the first failure to conserve tokens:
1. **Tier 1 — Repro Oracle:** Runs the exact `repro.command` from `current_agent1.json`.
2. **Tier 2 — Static Checks:** Runs scoped linters and type checks (e.g., `ruff`, `mypy`, `tsc --noEmit`) on changed files only.
3. **Tier 3 — Targeted Unit Tests:** Runs the affected test module(s) and any newly added regression test.

---

## Toolkit Reference

| Tool | Scope & Guardrail |
| :--- | :--- |
| `read_file(file_path, start_line, end_line)` | Reads bounded line windows from `code_map` files (capped per call to prevent full-file token dumps). |
| `extract_function(file_path, symbol_name)` | Retrieves exact function or class definitions cleanly without reading surrounding boilerplate. |
| `search_code(query)` | Locates callers, references, and related test files (capped result count). |
| `edit_file(file_path, old_str, new_str)` | Surgical search-and-replace inside `/workspace/repo`; fails if `old_str` matches `0` times or more than once. |
| `write_file(file_path, content)` | Creates `/tmp/scratch/a2_edges.py` or brand-new test files; blocks overwriting existing tracked files inside `/workspace/repo`. |
| `revert_file(file_path)` | Runs `git checkout -- <file_path>` on a single tracked file to undo a botched mid-trial edit without burning a retry. |
| `run_shell(command)` | Executes scratch scripts, `repro.command`, linters, and targeted tests; enforces a timeout, output tail truncation, and blocks mutating Git commands. |
| `submit_context(status, report)` | Validates the schema, performs safe host-managed staging/committing on `ready_for_audit` (tracked edits + explicitly declared new files only), overwrites `current_agent2.json` with tool-managed `prior_attempts`, and appends to `ledger.jsonl`. |

---

## Structured Report Output (`current_agent2.json` & `ledger.jsonl`)

Every call to `submit_context` atomically updates both tiers:
* **On `ready_for_audit` (`execution_success: true`):** Tool injects `branch` (`fix/active`) and `commit_sha`, records `changed_files` and tiered verification results, omits `falsification`, and preserves `/tmp/scratch/a2_edges.py` for Agent 3.
* **On `retry`, `escalate_to_agent1`, or `exhausted` (`execution_success: false`):** Omits `branch` and `commit_sha` from `current_agent2.json`, appends a tool-managed 1-line entry (`cycle`, `attempt`, `summary`, `outcome`) to `prior_attempts`, and enforces a non-null `falsification` block when escalating early to Agent 1.