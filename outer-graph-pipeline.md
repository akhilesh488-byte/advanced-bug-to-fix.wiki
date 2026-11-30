## Outer Graph Architecture (Orchestrator Pipeline)

The outer LangGraph state machine manages deterministic setup, fail-fast error handling, sandbox lifecycles, and bounded feedback loops between the three inner agent subgraphs. Every stage validates its output before advancing, routing immediately to a unified failure handler with exact diagnostics if anything breaks.

---

### 1. Visual Flow (Mermaid Diagram)

```mermaid
flowchart TD
    START([START]) --> N1[<b>Node 1: ingest_request</b><br/>Validates user_prompt + github_url]
    N1 --> N2[<b>Node 2: clone_repo</b><br/>Clones repository into local target_repo]

    N2 -->|Clone failed| FAIL[<b>Node: fail_handler</b><br/>Logs exact stage & failure reason]
    N2 -->|OK| N3[<b>Node 3: scan_repo_files</b><br/>Builds file list with line counts<br/>ignores .git, .venv, node_modules]

    N3 -->|Empty / No valid files| FAIL
    N3 -->|OK| N4[<b>Node 4: initialize_agents</b><br/>Binds LLM1, LLM2, LLM3 + tools]

    N4 -->|Init / API / Model error| FAIL
    N4 -->|OK| N5[<b>Node 5: run_agent1</b><br/>Spins up sandbox → Runs Agent 1 → Destroys sandbox]

    N5 -->|Missing / Empty LLM1 report| FAIL
    N5 -->|OK| N6[<b>Node 6: run_agent2</b><br/>Spins up container + fix branch → Runs Agent 2]

    N6 -->|Missing / Empty LLM2 report| FAIL
    N6 -->|NEEDS_REINVESTIGATION<br/>& retries < 1| N5
    N6 -->|PATCH_READY| N7[<b>Node 7: run_agent3</b><br/>Audits git diff + adversarial edge-case<br/>& integration checks]

    N7 -->|Missing / Empty LLM3 report| FAIL
    N7 -->|REJECTED<br/>& rejections < 2| N6
    N7 -->|APPROVED| N8[<b>Node 8: finalize_success</b><br/>Merges patch to target_repo, cleans up<br/>container, outputs LLM3 report]

    FAIL --> END([END])
    N8 --> END
```

---

### 2. Nodes & Conditional Routing Specification

| Step | Node | Responsibility | Conditional Exit / Routing |
| :--- | :--- | :--- | :--- |
| **1** | `ingest_request` | Validates non-empty `user_prompt` and valid `github_url`. | Routes to `fail_handler` if inputs are invalid; otherwise proceeds to `clone_repo`. |
| **2** | `clone_repo` | Clones the target repository locally into `target_repo`. | Routes to `fail_handler` on Git/network error; otherwise proceeds to `scan_repo_files`. |
| **3** | `scan_repo_files` | Walks `target_repo` (ignoring `.git`, `.venv`, `node_modules`, lockfiles) and builds the `dict[str, int]` file-to-line-count manifest. | Routes to `fail_handler` if no valid source files are found; otherwise proceeds to `initialize_agents`. |
| **4** | `initialize_agents` | Initializes `LLM1`, `LLM2`, and `LLM3` clients and binds their respective tool registries. | Routes to `fail_handler` if model/API initialization fails; otherwise proceeds to `init_sandbox_container`. |
| **5** | `init_sandbox_container` | Verifies Docker daemon availability, builds/selects the image (from repo `Dockerfile` or `requirements.txt` + pinned base image), spins up an isolated container with a random name (retrying automatically on name conflict), installs dependencies, and registers the container ID in `active_containers`. | Routes to `fail_handler` with clear environment diagnostics if Docker is unavailable, required setup files are missing, or container creation fails; otherwise proceeds to `run_agent1`. |
| **6** | `run_agent1` | Executes the **Agent 1 (Bug Tracer)** subgraph inside the active container, saves `LLM1 report`, and destroys the container upon completion. | Routes to `fail_handler` if `LLM1 report` is missing or empty; otherwise proceeds to `run_agent2`. |
| **7** | `run_agent2` | Spins up a clean container on a dedicated fix branch (registering it in `active_containers`), executes the **Agent 2 (Experimenter)** subgraph, captures `LLM2 report` + `git diff`, and destroys the container in a `finally` block. | • Missing/empty report → `fail_handler`<br>• `NEEDS_REINVESTIGATION` (`retries < 1`) → loops back to `init_sandbox_container`<br>• `PATCH_READY` → proceeds to `run_agent3` |
| **8** | `run_agent3` | Spins up a clean verification container (registering it in `active_containers`), executes the **Agent 3 (Finalizer)** subgraph to audit `git diff`, run adversarial edge-case tests, and verify integration, then destroys the container in a `finally` block. | • Missing/empty report → `fail_handler`<br>• `REJECTED` (`rejections < 2`) → loops back to `run_agent2` with critique<br>• `APPROVED` → proceeds to `finalize_success` |
| **9** | `finalize_success` | Merges the verified patch cleanly into `target_repo`, verifies `active_containers` is empty, and outputs the final technical `LLM3` engineering report. | Terminates pipeline at `END` with **Success**. |
| **—** | `fail_handler` | Force-removes any remaining container IDs in `active_containers` and prints the exact `failed_stage` and `failure_reason` for clear debugging and user visibility. | Terminates pipeline at `END` with **Failure**. |
---

### 3. Shared `PipelineState` Contract

- **Inputs:** `user_prompt`, `github_url`, `repo_dir`
- **Repository Metadata:** `file_manifest` *(list of `"path/to/file.py (N lines)"`)*
- **Reports & Artifacts:** `llm1_report`, `llm2_report`, `git_diff`, `llm3_report`, `llm3_verdict`, `llm3_critique`
- **Loop Counters & Diagnostics:** `agent1_retries`, `agent3_rejections`, `failed_stage`, `failure_reason`