## Outer Graph Architecture (Orchestrator Pipeline)

The outer LangGraph state machine manages deterministic setup, fail-fast error handling, sandbox lifecycles, and bounded feedback loops between the three inner agent subgraphs. Every stage validates its output before advancing, routing immediately to a unified failure handler with exact diagnostics if anything breaks.

---

### 1. Visual Flow (Mermaid Diagram)

```mermaid
flowchart TD
    START([START]) --> N1

    N1["<b>Node 1: ingest_request</b><br/>Validates non-empty prompt & git URL"]
    N1 -->|Invalid inputs| FAIL
    N1 -->|Valid| N2

    N2["<b>Node 2: clone_repo</b><br/>Clones repository into target_repo"]
    N2 -->|Git / network error| FAIL
    N2 -->|Cloned| N3

    N3["<b>Node 3: scan_repo_files</b><br/>Walks target_repo & builds file-to-line-count map"]
    N3 -->|No valid source files| FAIL
    N3 -->|Manifest ready| N4

    N4["<b>Node 4: initialize_agents</b><br/>Binds LLM1, LLM2, LLM3 & tool registries"]
    N4 -->|Init failure| FAIL
    N4 -->|Ready| N5

    N5["<b>Node 5: init_sandbox_container</b><br/>Checks Docker + repo Dockerfile, builds image,<br/>boots single session container & sets:<br/>agent2_max_tries = 3 | a2_fallback_used = False | a3_rectification_used = False"]
    N5 -->|Docker / Dockerfile error| FAIL
    N5 -->|Container active| N6

    N6["<b>Node 6: run_agent1 (Bug Tracer)</b><br/>Resets workspace to clean base commit,<br/>runs 1 trace pass & updates llm1_report"]
    N6 -->|Missing / empty report| FAIL
    N6 -->|Diagnosis ready| N7

    N7["<b>Node 7: run_agent2 (Experimenter)</b><br/>Wipes scratch files, creates/updates fix branch,<br/>runs up to agent2_max_tries hypotheses,<br/>appending each attempt & failure reason to trial_history"]
    N7 -->|Missing / empty report| FAIL
    N7 -->|"Proven Agent 1 fault OR all tries failed<br/>& not a2_fallback_used<br/>(set a2_fallback_used=True,<br/>agent2_max_tries = max(1, 3 - tries_used))"| N6
    N7 -->|"PATCH_READY or<br/>retries exhausted"| N8

    N8["<b>Node 8: run_agent3 (Gatekeeper)</b><br/>Audits git diff, edge cases & trial_history"]
    N8 -->|"Missing / empty report &<br/>not a3_empty_retried<br/>(set a3_empty_retried=True)"| N8
    N8 -->|"Missing / empty report &<br/>a3_empty_retried"| FAIL
    N8 -->|"REJECTED (Agent 1 Fault) &<br/>not a3_rectification_used<br/>(Internal Report; set a3_rectification_used=True,<br/>a2_fallback_used=True, agent2_max_tries=1)"| N6
    N8 -->|"REJECTED (Agent 2 Fault) &<br/>not a3_rectification_used<br/>(Internal Report; set a3_rectification_used=True,<br/>a2_fallback_used=True, agent2_max_tries=1)"| N7
    N8 -->|"APPROVED<br/>(Writes Final User Report)"| N9
    N8 -->|"UNSOLVABLE or<br/>(UNRESOLVED & a3_rectification_used)<br/>(Writes Final User Report)"| FAIL

    N9["<b>Node 9: finalize_success</b><br/>Merges verified patch into target_repo,<br/>destroys session container & outputs Final User Report"]
    FAIL["<b>fail_handler</b><br/>Force-removes session container,<br/>outputs failure diagnostics / Final User Report"]

    N9 --> END([END])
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