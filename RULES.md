## Claude subagent model selection

(Using claude).

When spawning subagents via the Agent tool, always pass the `model` parameter explicitly:

- Default to `sonnet` for all subagent work. Never use `opus` for subagents.
- Use `haiku` only for very easy, mechanical tasks (simple lookups, trivial file reads, straightforward string checks).

This applies to every `Agent` tool call regardless of the `subagent_type`, and overrides the agent definition's default model.

## Automated checks

These rules apply to every AI agent working in this environment.

- Within each Git worktree, run automated checks sequentially. Wait for each command to finish before starting the next. Never overlap checks within that worktree through parallel tool calls, background processes, task runners, or delegated agents. The local resource rules below also serialize heavy checks across worktrees on this computer.
- Run file-based checks, including unit, integration, and end-to-end tests, one file per command. Pass the exact file path. Never combine multiple files or run an entire directory, suite, or glob that selects multiple files.
- Run Jest with `--runInBand`, including when invoked through a project task runner. Do not combine it with `--maxWorkers`.
- Run type checking one application at a time, or one library at a time when the library has its own typecheck target. Never combine multiple projects in one invocation.
- Run other project-wide checks that cannot target a single file one project at a time.
- Select only the checks relevant to the change. If a command cannot respect these limits, explain the limitation before running it and ask the user how to proceed.

## Local resource usage

These rules apply to Codex and Claude, including their delegated agents, when working on this computer.

- Support two concurrent Git worktree workflows, but serialize resource-heavy operations across this computer, including work in other sessions and delegated agents. Tests, type checking, builds, indexing, and browser automation must not overlap across worktrees. Two active workflows do not authorize two simultaneous heavy operations. Among services started by the agent, keep only those needed for the current operation running.
- Reuse existing development servers and containers only after checking that they serve the intended worktree and configuration. Start only missing dependencies. Do not stop or restart services started by the user or another session without authorization.
- Assign distinct application ports, browser session names and profiles, and writable runtime state to each active worktree. Isolate databases, queues, uploads, and generated outputs wherever concurrent runs could interfere. Shared infrastructure is acceptable only when its data and consumers are isolated; do not reuse another worktree's mutable state by default.
- Use one browser automation session per worktree at a time and reuse it across steps. Close tabs when no longer needed, and close agent-created browser sessions when the task finishes or fails. Preserve user-owned browser sessions and sessions belonging to other worktrees.
- Track processes, browser sessions, and containers started for the task. Clean up those no longer needed, including after failures, unless the user requested that they remain running. Target the specific process or session; do not use broad process-name kills.
- Use checks that exit after one run. Do not start watch modes, background checks, or additional development servers unless the task requires them.
- Preserve build and dependency caches for reuse. Do not clear caches, reinstall dependencies, or rebuild the whole workspace as a routine troubleshooting step; require evidence that the targeted cache or installation is involved.

### Memory budget and recovery

- Before a resource-heavy operation, inspect available RAM, swap usage, and the largest relevant processes across the computer. On Linux, use `free -h`, `/proc/pressure/memory`, and process memory readings. Account for the editor, browsers, assistants, containers, and other active worktrees; a check for one application can still consume several GiB. If another heavy operation is active or the remaining memory cannot cover the expected peak with headroom, wait and recheck before starting.
- Use available memory rather than free memory alone: Linux can reclaim part of its filesystem cache. Do not routinely drop caches or use RAM cleaners. Do not add process RSS values as an exact total because shared pages can be counted more than once.
- Separate visual verification from type checking, tests, and builds. Stop task-owned development servers and browser sessions that are no longer needed before starting validation. Keep a required server only when the operation depends on it and the combined memory budget allows it. Preserve processes owned by the user or other sessions; coordinate with their owner instead of stopping them.
- Use normal Nx caching. Do not add `--skip-nx-cache` or disable the daemon as a routine precaution; bypass a cache or change daemon behavior only for a demonstrated problem or an explicitly requested fresh run.
- After an out-of-memory error, exit code 137, browser crash, or resource-related timeout, inspect available RAM, swap, relevant processes, and available system logs before retrying. On Linux, check the kernel journal for OOM kills and exhausted swap. A healthy memory snapshot after a crash does not rule out an earlier peak, and exit code 137 alone does not prove an OOM kill.
- Distinguish a Node heap limit from system memory exhaustion. Reduce concurrency and unnecessary task-owned processes first. Do not repeat the same failing command without evidence that the cause has been addressed, and do not increase the Node heap limit when the system itself is running out of memory.
- Apply any necessary Node heap override to the specific command and leave headroom for the operating system, editor, and required services. Do not set a global `NODE_OPTIONS` memory increase or change WSL, swap, or system resource limits without user authorization. If swap repeatedly fills, report the evidence and propose a separately authorized capacity change; swap is a buffer against peaks, not a replacement for RAM.
- When persistent editor or background application usage leaves insufficient headroom, report the measured consumers and suggest reviewing workspace extensions, startup applications, and unused containers. Do not disable extensions, startup entries, or system services without authorization.

## Git worktrees

Whenever you are request to implement a feature in a specific branch, the workflow is:

- Create a git worktree from that branch. If the branch is already on another worktree, stop and tell the user. 
- Implement and make all the commits you are planned to do.
- Delete worktree.
