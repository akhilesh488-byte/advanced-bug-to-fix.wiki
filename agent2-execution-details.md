## Agent 2 (Experimenter) — Role, Execution Flow & Toolkit

Agent 2 acts as the autonomous engineer that turns Agent 1's verified root-cause hypothesis into a tested, working code patch inside an isolated environment while keeping a complete record of every trial.

---

### 1. Initial Setup (Orchestrator-Managed)

Before Agent 2 starts, the host orchestrator:
- Spins up an isolated Docker container with the full `target_repo` mounted on a dedicated Git branch (`fix/issue-...`).
- Starts Agent 2 in a **fresh context window** containing only Agent 1's structured hypothesis report (excluding Agent 1's intermediate search logs).

---

### 2. Execution Loop & Tiered Verification

Agent 2 implements a fix based on Agent 1's hypothesis and climbs a fast, 3-step verification ladder on every trial without running heavy full-app servers or long training jobs:

1. **Tier 1 — Fast Micro-Reproduction (< 5s):** Runs Agent 1's isolated reproduction command (using mocked external APIs/DBs or tiny dummy inputs) to verify the bug is fixed.
2. **Tier 2 — Static & Cross-File Contract Check (1–3s):** Runs fast static type-checkers and linters (`mypy`, `ruff`, `tsc --noEmit`) across the repository to catch broken function signatures or integration mismatches without executing the entire application.
3. **Tier 3 — Targeted Integration & Unit Tests:** Runs the existing test suites covering the modified files to confirm zero regressions.

> **Trial Tracking & Anti-Repeat Discipline:** If any tier fails, Agent 2 logs the exact change attempted and the failure reason into the **LLM2 Report**, calls `discard_attempt` (`git reset --hard`) to restore a clean workspace, and pivots to a genuinely different solution. If 3 distinct trials fail, Agent 2 escalates back to Agent 1 with the failure evidence to revise the root-cause hypothesis.

---

### 3. Tools

1. **`read_file(file_path, start_line, end_line)`**
   - Reads targeted line ranges in the files identified in Agent 1's hypothesis.

2. **`edit_file(file_path, old_snippet, new_snippet)`** *(and `write_file` for new helper/test files)*
   - Applies exact search-and-replace diffs so edits are surgical and never overwrite unrelated code.

3. **`run_shell(command)`**
   - Executes reproduction scripts, static checkers, and unit tests inside the isolated container (with a strict per-command timeout to prevent hangs).

4. **`discard_attempt(reason)`**
   - Resets the Git working tree (`git reset --hard`) after a failed trial and appends the failure reason to Agent 2's trial log so the same broken approach is never repeated.

5. **`commit_changes(commit_message)`**
   - Commits the verified passing patch onto the isolated Git branch once all three verification tiers pass.

6. **`submit_fix_result(...)`**
   - Outputs the complete **LLM2 Report** (containing every trial attempted, why failed trials failed, the final working patch, and test results) and hands off to Agent 3—or escalates back to Agent 1 if the hypothesis needs revision.