## Outer Graph Architecture (Orchestrator Pipeline)

The outer LangGraph state machine manages deterministic setup, fail-fast error handling, sandbox lifecycles, and bounded feedback loops between the three inner agent subgraphs. Every stage validates its output before advancing, routing immediately to a unified failure handler with exact diagnostics if anything breaks.

---

### 1. Visual Flow (Mermaid Diagram)

```mermaid
flowchart TD
    START([START]) --> SETUP["<b>Nodes 1–5: Setup & Single Sandbox</b><br/>Ingest → Clone → Scan → Init Agents → Boot Container<br/><i>(max_tries=3, a2_fallback=False, a3_rectify=False)</i>"]
    SETUP -->|Setup / Docker error| FAIL
    SETUP -->|Ready| A1

    A1["<b>Node 6: Agent 1 (Tracer)</b><br/>Reset to base commit → Diagnose root cause (1 pass)"]
    A1 -->|Empty report| FAIL
    A1 --> A2

    A2["<b>Node 7: Agent 2 (Experimenter)</b><br/>Try up to <b>agent2_max_tries</b> distinct hypotheses<br/><i>(Logs every attempt & failure reason)</i>"]
    A2 -->|Empty report| FAIL
    A2 -->|"Proven wrong diagnosis OR 3 tries failed<br/>(if not a2_fallback: set a2_fallback=True,<br/>max_tries = max(1, 3 - tries_used))"| A1
    A2 -->|"Patch ready OR retries exhausted"| A3

    A3["<b>Node 8: Agent 3 (Gatekeeper)</b><br/>Audits git diff, edge cases & full trial log"]
    A3 -->|Empty report| FAIL
    A3 -->|"<b>APPROVED</b><br/>(Final User Report)"| OK["<b>Node 9: finalize_success</b><br/>Merge patch & destroy container"]
    A3 -->|"<b>UNSOLVABLE</b> or <b>a3_rectify == True</b><br/>(Final User Report)"| FAIL
    A3 -->|"<b>Agent 1 Fault</b> & not a3_rectify<br/>(Internal Report; set a3_rectify=True,<br/>a2_fallback=True, max_tries=1)"| A1
    A3 -->|"<b>Agent 2 Fault</b> & not a3_rectify<br/>(Internal Report; set a3_rectify=True,<br/>a2_fallback=True, max_tries=1)"| A2

    FAIL["<b>fail_handler</b><br/>Destroy container & output final report/error"]
    OK --> END([END])
    FAIL --> END
```

---

### 2. Nodes & Conditional Routing Specification



| Step | Node | Responsibility | Conditional Exit / Routing |

| :--- | :--- | :--- | :--- |

| **1** | `ingest_request` | Validates non-empty `user_prompt` and valid `github_url`. | Routes to `fail_handler` if inputs are invalid; otherwise proceeds to `clone_repo`. |

| **2** | `clone_repo` | Clones the target repository locally into `target_repo`. | Routes to `fail_handler` on Git/network error; otherwise proceeds to `scan_repo_files`. |

| **3** | `scan_repo_files` | Walks `target_repo` (ignoring `.git`, `.venv`, `node_modules`, lockfiles) and records file paths with exact line counts. | Routes to `fail_handler` if no valid source files are found; otherwise proceeds to `initialize_agents`. |

| **4** | `initialize_agents` | Initializes `LLM1`, `LLM2`, and `LLM3` clients and binds their respective tool registries. | Routes to `fail_handler` if initialization fails; otherwise proceeds to `run_agent1`. |

| **5** | `run_agent1` | Provisions an isolated sandbox, executes the **Agent 1 (Bug Tracer)** subgraph, saves `LLM1 report`, and tears down the sandbox in a `finally` block. | Routes to `fail_handler` if `LLM1 report` is missing or empty; otherwise proceeds to `run_agent2`. |

| **6** | `run_agent2` | Provisions an isolated container with a dedicated fix branch, executes the **Agent 2 (Experimenter)** subgraph, and captures `LLM2 report` + `git diff`. | • Missing/empty report → `fail_handler`<br>• `NEEDS_REINVESTIGATION` (`retries < 1`) → loops back to `run_agent1`<br>• `PATCH_READY` → proceeds to `run_agent3` |

| **7** | `run_agent3` | Executes the **Agent 3 (Finalizer)** subgraph to audit `git diff`, run adversarial edge-case tests, and verify integration. | • Missing/empty report → `fail_handler`<br>• `REJECTED` (`rejections < 2`) → loops back to `run_agent2` with critique<br>• `APPROVED` → proceeds to `finalize_success` |

| **8** | `finalize_success` | Merges the verified patch cleanly into `target_repo`, destroys remaining containers, and outputs the final `LLM3` engineering report. | Terminates pipeline at `END` with **Success**. |

| **—** | `fail_handler` | Prints the exact `failed_stage` and `failure_reason` for clear debugging and user visibility. | Terminates pipeline at `END` with **Failure**. |


---

### 3. Shared `PipelineState` Contract

- **Inputs:** `user_prompt`, `github_url`, `repo_dir`
- **Repository Metadata:** `file_manifest` *(list of `"path/to/file.py (N lines)"`)*
- **Reports & Artifacts:** `llm1_report`, `llm2_report`, `git_diff`, `llm3_report`, `llm3_verdict`, `llm3_critique`
- **Loop Counters & Diagnostics:** `agent1_retries`, `agent3_rejections`, `failed_stage`, `failure_reason`