# Rule: claude-rc-spawn — spawning Claude Code worker instances

Copy this file's contents into your persistent instructions (CLAUDE.md,
AGENTS.md, agent memory, or equivalent) after installing claude-rc-spawn.

---

## claude-rc-spawn

`claude-rc-spawn` spawns an independent, long-lived Claude Code instance in a
detached tmux session with Remote Control enabled. The instance survives
logout and can be controlled from claude.ai or a phone. Use it when the user
asks to start a separate Claude Code instance/worker for a task, especially
in another directory or for work that should outlive the current session.

**Spawn:**

```
claude-rc-spawn <session-name> <work-dir> [initial prompt]
```

- `session-name` names both the tmux session and the Remote Control session;
  pick a short slug describing the task (e.g. `blog-refactor`).
- `work-dir` is created if it does not exist. Use the project's directory.
- The optional prompt is submitted to the worker as its first message.

**Manage workers (plain tmux):**

```
tmux ls                                # list running workers
tmux capture-pane -t <name> -p         # read the worker's current screen
tmux send-keys -t <name> "text" Enter  # send a message to the worker
tmux kill-session -t <name>            # terminate a worker
```

**Cautions:**

- Workers inherit the local Claude Code configuration, including the default
  permission mode. If that is bypass-permissions, workers act without asking.
- Do not spawn a second worker with an existing session name; `tmux ls`
  first if unsure.
- Killing the tmux session ends the worker immediately; prefer letting the
  user confirm before killing a worker that may have unfinished work.
