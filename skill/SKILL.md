---
name: claude-rc-spawn
description: Spawn an independent, long-lived Claude Code worker in a detached tmux session with Remote Control enabled. Use when the user asks to start a separate Claude Code instance/worker/agent for a task, run Claude Code in another directory in the background, or set up work that must survive logout and be reachable from claude.ai or a phone.
---

# claude-rc-spawn

Spawn a worker:

```
claude-rc-spawn <session-name> <work-dir> [initial prompt]
```

- `session-name`: short task slug; names both the tmux session and the
  Remote Control session shown on claude.ai.
- `work-dir`: created if missing; use the project directory.
- Optional prompt is submitted as the worker's first message.

Manage workers with tmux:

```
tmux ls                                # list workers
tmux capture-pane -t <name> -p         # read worker's screen
tmux send-keys -t <name> "text" Enter  # send input to worker
tmux kill-session -t <name>            # terminate worker
```

Cautions:

- Workers inherit the local Claude Code config, including permission mode.
- Check `tmux ls` before reusing a session name.
- Confirm with the user before killing a worker that may have unfinished work.
