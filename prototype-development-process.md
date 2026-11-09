Basic project outline:

1. User submits: prompt + GitHub repo URL
2. clone_repo(url) → if fails, report error to user and stop; else continue
3. run_shell → execute the code once, capture output
4. Classify: does output contain a traceback, or is it a clean run with a value?
        │
        ├── Traceback → skip most of localization, LLM1 mainly parses the trace (still goes through the loop below, but usually converges in 1 turn since the trace hands it the file+line)
        │
        └── Clean run, wrong value → full localization loop needed (see below)
5. Prompt-type routing:
        ├── Function named explicitly → search_code(function_name) extracts it directly, skip most of LLM1's exploration
        └── Vague / a bit specific → LLM1 reads and explores freely (see below)
6. LLM1 loop → produces context packet (JSON)
7. sandbox_manager.create_attempt() → LLM2 works in an isolated worktree, using LLM1's packet
8. LLM2 tries a fix, tests it, reports result
        ├── Pass → hand to LLM3
        └── Fail → sandbox_manager.discard_attempt(), create a new one, LLM2 retries with the failure report from the last attempt included, so it doesn't repeat itself
9. LLM3 verifies independently against the baseline from step 3
        ├── Pass → sandbox_manager.finalize_attempt() → git_push → report_write (success report, markdown)
        └── Fail → report_write (failure report) → ask user: retry? → if yes, loop back to LLM1 with the failure report attached


We will first start with tool creation.
tools:
1. clone_repo: clone the repo inside target_repo folder, if already exist give out a message “repository already exist”, if it doesn’t exist then create a new one, if tool fails return a fail message.
2. run_shell: this is to run the program and check for the output, → problems: terminal may ask for input, the file maybe a jupyter notebook, for v1 version we will skip these two cases and focus only on programs that return a value, and instead of using ‘python’ command to execute the program, which may run it in global python env, so we will use ‘sys.executable’ to run the program in current venv.
3. read_file: this tool will provide llm the entire content of a particular file.
4. search_code: if user provides name of the function or a particular syntax then its best for the llm to have access to a search tool which will return the name of the file that has the particular syntax or the function.
        limitation: There is a problem, if user doesn't provide the accurate syntax as is in the file then this tool is of no use, even a space matters here.
5. edit_file: this will replace a part of the file with the new content, method: take the file path, old content, look for that old content in the file and replace it completely with the new content, the problem: old content may occur more than once, so we have to force llm to provide surrounding context to make the part look unique. 
6. write_file: this is simple, if file does not exist create a new and write the contents, if already exist then replace the content but make sure that llm is aware of this.
7. report_write: llm will pass the reports to each other as context, for visibility its best to write it down in the disk and use it.
        At the end we want to generate a final report for Human review.
8. sandbox_manager: this is complicated, for v1 we will use the exact same method engineers use to fix a bug in a repo — create a branch, work on it, commit as you go.
	a. create_branch: creates a new worktree + branch off the main branch, so the llm gets its own isolated working folder without touching target_repo, history stays shared through target_repo's .git so nothing is duplicated.
	b. commit_changes: commits whatever changes the llm made in that attempt's worktree, this is called every time whether the attempt succeeds or fails, not just on success — if we skip committing on a failed attempt, discard_attempt wipes the changes out completely and we lose the record of what was tried.
	c. discard_attempt: removes the failed attempt's worktree folder, but keeps the branch (renamed to mark it failed) instead of deleting it, so if the user wants to see what the llm tried and why it didn't work, the commits are still sitting there to look at.
	note: to keep things simple and consistent for v1, we are not giving the llm the ability to go back to a specific past commit or pick and choose what to keep, too much added complexity and risk of broken git state, instead if an attempt fails we retry fresh with a new attempt, and the llm leans on the failure report (not git) to avoid repeating the same mistake, so the commits here exist for the human audit trail and for producing a pushable branch, not for the llm's own retry logic.

9. submit_context_report / submit_fix_result / submit_verdict: these aren't real tools, they don't do anything when called, their only job is to force the llm to end its turn with a structured answer instead of free text, each llm gets its own submit tool with fields matching exactly what it needs to report — llm1 reports its diagnosis + baseline_output, llm2 reports the branch_name + what it tried, llm3 reports the final verdict.
	method: the agent's action_exists check looks for any tool call starting with "submit_" and ends the loop right there, without actually running the tool.
	note: report_write is never given to the llm directly, the node code (not the llm) reads the submit call's arguments and writes the report itself, this way disk writes are always correct and predictable instead of depending on the llm remembering to write the file right, same reasoning as not giving the llm control over file paths.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## The Mental Model for Agentic Architecture
When deciding where to handle an edge case in your projects, ask yourself one question: Can the LLM reasonably recover from this?

### Put the error handling in the TOOL if:

The AI guessed a bad parameter (e.g., misspelled a file name, bad regex).

The AI needs to try an alternative approach (e.g., tests failed, so it needs to rewrite the code).

Action: Return the error as a string to the LLM so it can try again.

Put the error handling in the GRAPH if:

A prerequisite step entirely failed (e.g., repository didn't clone, database is down).

An LLM agent exceeded its iteration limit or hit a safety filter without producing its required artifact (like a report).

Starting the next node would just be throwing money/compute into a black hole.

Action: Route the graph to an END state or a specific human_intervention node.

Here is how it is:
my tools are generalized they will work anywhere and is not bound to my project which is good,
now i am thinking of wrapping them around a function making them a separate node of their own 
at the end make the llm call submit_tool to indicate that its done,
the tools that are going to be used by llm will be wrapped inside the agent class graph,
the tools that are going to be used by the pipeline i.e. called by pythonic functions will be wrapped inside the function but in pipeline.py's graph.
so the question really comes down to how much of a control should be given to the llms and how much is to be handled manually.
the tools that are used by llms:
1. read_file
2. run_shell
3. search_code
4. edit_file
5. sandbox_manager
6. write_file
7. submit_context_report
8. submit_fix_result
9. submit_verdict
the tools handled manually:
1. clone_repo
2. list_files
3. report_write

so now wrap the llm tools in the function in agent class.

workflow of pipeline:
initialize the llms and check for api key validity -> if invalid or failed to initialize then abort
get user prompt and git url
clone the repo -> if fails abort with message
list the files inside the repo -> if empty abort with message
llm1 node on file names -> it should at the end write the report and call submit tool to end the loop
llm2 node on llm1_report -> if no report then abort flag the problem which can be max tool calls or anyother reason which is handled inside the tool function -> at the end write the report and call the submit tool
llm3 node on llm2_report and llm1_report -> if no llm2_report then abort with message consisting of the problem which can again be a max tool call or anyother reason handled inside the tool function -> again at the end it will write the report and call the submit tool
to make this work, i need these variables in my state:
1. job_id -> to create a new branch
2. clone_success -> true if clonning was successful else false
3. target_repo_path -> path of the clonned repository
4. files -> list of files in repository
5. report_path -> path of the report where llms will dump their final reports
6. report_list -> this keeps track of the reports submitted by the llms
the problem is how are you going to get the values to these variables
7. user_prompt -> to store the user prompt
8. git_url -> stores the git repository url
9. baseline_output -> this stores the output of target_repo
10. solution_branch_path -> this holds the path of the branch that has the solution
again how to get this?
11. failure_message -> any failure happens this state variable is updated and the process is ended