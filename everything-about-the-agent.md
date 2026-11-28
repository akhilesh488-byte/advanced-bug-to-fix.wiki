## Goal

An agent capable of finding bugs and errors in a large repository and solving them in an isolated environment yet keeping track of each of the trials.

This is done using 3 LLMs, each having their own task and the mode of communication is through report they generate after the execution of their tasks.

---

## Architecture (The 3 LLMs)

1. **Bug Tracer (LLM1):** This LLM looks up the target repository and traces back the user reported bug and writes the details about it and the possible solution in the `LLM1 report`.
2. **Experimenter (LLM2):** This LLM reads the `LLM1 report` and applies the fix by trying different solutions in an isolated environment if one doesn't work, this does so by creating a new git branch and container to experiment in. At the end it writes the detailed report on what it did in the `LLM2 report`.
3. **Finalizer (LLM3):** This LLM is responsible for finalizing the patch made by LLM2, it does so by reading the `LLM2 report` and verifying it against the user prompt and `LLM1 report`. In the end it gives out a report in readable format which consists of the reported bug, the location of bug, the solution that patched it up and for any human reviews.

---

## Pipeline

- List of files in `target_repo` 
  -> **LLM1** (`tools`: `read_file`, `run_shell`, `search_code`, `submit_context_report`) -> generates `LLM1 report`
  -> **LLM2** (`tools`: `edit_file`, `read_file`, `run_shell`, `create_branch`, `discard_attempt`, `commit_changes`, `write_file`, `submit_fix_result`) -> generates `LLM2 report`
  -> **LLM3** (`tools`: `read_file`, `run_shell`, `submit_verdict`) -> generates final readable report[cite: 1]

---

## Transparency

Everything is transparent—the changes, the git repos, and the report files are all accessible to the user.