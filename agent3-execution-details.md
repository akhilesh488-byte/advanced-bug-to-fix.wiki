# Agent 3 — Finalizer & Gatekeeper

**Agent 3** is the independent quality gatekeeper, fault triager, and final reporter of the pipeline. It runs in a **fresh, zero-history context window** with strict read-only access to `/workspace/repo`, guaranteeing an unbiased audit before any patch is merged into the host repository.

---

## Core Design Guarantees

* **Zero Repository Mutation:** Agent 3 cannot edit, create, or delete files inside `/workspace/repo`. Any verification scripts it writes are sandboxed strictly inside `/tmp/scratch/`.
* **Fresh Context on Every Entry:** Message history is wiped before invocation. Agent 3 relies exclusively on the user prompt, the chronological `ledger.jsonl`, Agent 2's scratch edge-case file (`/tmp/scratch/a2_edges.py`), and on-demand `git diff` inspection.
* **Single Active Branch (`fix/active`):** No extra branches are created for auditing. Diffs are computed live via `git diff base..fix/active` rather than stored redundantly in reports.
* **Loop-Free Rectification:** Controlled by the one-way `a3_rectification_used` latch in `PipelineState`, permitting at most **one** rejection pass back to Agent 1 or Agent 2 before concluding.

---

## Execution & Routing Flow

```mermaid
flowchart TD
    subgraph Setup["1. Orchestrator Setup"]
        Start(["Agent 3 Invoked"]) --> Ctx["Load Fresh Context<br/>- User bug prompt<br/>- ledger.jsonl<br/>- a2_edges.py path<br/>- a3_rectification_used flag"]
    end

    Ctx --> ModeCheck{"execution_success?"}

    subgraph ModeA["2A. Mode A: Patch Audit (fix/active)"]
        A1["Static Diff and Contract Audit<br/>- get_git_diff vs prompt and ledger<br/>- Anti-cheating and debug print check<br/>- search_code and read_file on callers"]
        A1 --> A2{"Missing repo-relevant<br/>edge cases?"}
        A2 -->|Yes| A2Probe["Targeted Edge Probe<br/>- Read a2_edges.py<br/>- a3_write_file in /tmp/scratch/<br/>- run_shell probe"]
        A2 -->|No| A3
        A2Probe --> A3["Integration Smoke Check<br/>- Import or compile check<br/>- Caller-module unit tests<br/>- Real-entrypoint repro check"]
        A3 --> AVerdict{"Patch passes<br/>all checks?"}
    end

    subgraph ModeB["2B. Mode B: Fault Triage (Zero Execution)"]
        B1["Static Root-Cause Triage<br/>- Cross-check prompt and ledger.jsonl<br/>- Inspect repo via read_file and search_code"]
        B1 --> BVerdict{"Identify Root<br/>Fault Source"}
    end

    ModeCheck -->|true| A1
    ModeCheck -->|false| B1

    subgraph Routing["3. Verdict and Host Post-Audit Actions"]
        AVerdict -->|Pass| Approve["submit_context: APPROVED<br/>- Host runs merge_to_target<br/>- Destroy sandbox container<br/>- Emit Dual-Layer Final Report"]

        AVerdict -->|Fail| LatchA{"a3_rectification_used?"}
        BVerdict -->|Done| LatchB{"a3_rectification_used?"}

        LatchA -->|true| FailEnd["submit_context: FAILED<br/>- Route to fail_handler<br/>- Emit Dual-Layer Failure Report"]
        LatchB -->|true| FailEnd

        LatchA -->|false| FaultPick{"Whose fault?"}
        LatchB -->|false| FaultPick

        FaultPick -->|Agent 2 Fault| RejA2["submit_context: REJECT_TO_AGENT2<br/>- Set a3_rectification_used = true<br/>- Set agent2_max_tries = 1<br/>- Keep fix/active and route to Agent 2"]
        FaultPick -->|Agent 1 Fault| RejA1["submit_context: REJECT_TO_AGENT1<br/>- Set a3_rectification_used = true<br/>- Delete fix/active and reset to base<br/>- Route to Agent 1"]
    end

    classDef setup fill:#1e293b,stroke:#64748b,color:#f8fafc
    classDef modeA fill:#0f2942,stroke:#38bdf8,color:#f8fafc
    classDef modeB fill:#2e1a47,stroke:#a855f7,color:#f8fafc
    classDef approve fill:#064e3b,stroke:#10b981,color:#ecfdf5
    classDef reject fill:#451a03,stroke:#f59e0b,color:#fef3c7
    classDef fail fill:#450a0a,stroke:#ef4444,color:#fef2f2

    class Start,Ctx setup
    class A1,A2,A2Probe,A3,AVerdict modeA
    class B1,BVerdict modeB
    class Approve approve
    class RejA2,RejA1 reject
    class FailEnd fail
```

---

## Operating Modes

### Mode A: Patch Audit (`execution_success == true`)
Triggered when Agent 2 commits a passing candidate patch onto `fix/active`:
1. **Static Diff & Contract Audit:** Calls `get_git_diff()` to verify the patch resolves the true root cause from `ledger.jsonl`, checks callers via `search_code` and `read_file`, and flags anti-cheating violations (weakened tests, leftover debug prints, unapproved dependencies, or scope creep).
2. **Conditional Edge-Case Probing:** Reads `/tmp/scratch/a2_edges.py` to see what Agent 2 already covered. Only if a real, repo-relevant edge case is missing does Agent 3 write and run a probe in `/tmp/scratch/`; otherwise, it skips probing to save tokens.
3. **Repo-Agnostic Integration Check:** Runs fast import/compile checks (`python -c "import ..."`, `tsc --noEmit`, `cargo check`), caller-module unit tests, and the real-entrypoint reproduction command without booting heavy servers or databases.

### Mode B: Fault Triage (`execution_success == false`)
Triggered when Agent 2 exhausts its trials without producing a passing patch:
1. **Zero-Execution Static Triage:** Inspects the user prompt, `ledger.jsonl`, and repository files statically (`read_file`, `search_code`) without running shell commands.
2. **Fault Attribution:** Determines whether the pipeline stalled due to a flawed diagnosis (**Agent 1 Fault**) or a failed patch implementation (**Agent 2 Fault**), and routes accordingly if `a3_rectification_used` is still `false`.

---

## Toolkit Reference

| Tool | Scope & Purpose |
| :--- | :--- |
| `read_file(file_path, start_line, end_line)` | Reads line windows from `/workspace/repo` and inspects `/tmp/scratch/a2_edges.py`. |
| `search_code(query)` | Locates callers, schemas, and caller-module tests to verify cross-file contracts. |
| `get_git_diff()` | Computes live `git diff base..fix/active` on demand. |
| `a3_write_file(filename, content)` | Writes edge-case probes strictly inside `/tmp/scratch/` (blocks writes to `/workspace/repo`). |
| `run_shell(command)` | Runs `/tmp/scratch/` probes, import/compile checks, and caller tests; blocks mutating Git commands. |
| `submit_context(verdict, report)` | Overwrites `current_agent3.json`, appends to `ledger.jsonl`, and emits either actionable blocking issues (on rejection) or the dual-layer final report (on approval/termination). |

---

## Dual-Layer Final Report Structure

Upon `APPROVED` or final pipeline termination, Agent 3 generates a two-part report:
1. **Plain-English Summary:** Non-technical explanation of what was broken, what was fixed (or why execution stopped), and verification status.
2. **Technical Audit & Review Notes:** Modified files and line spans, verified root cause, summary of trials attempted, integration checks passed, and edge cases flagged for human review.