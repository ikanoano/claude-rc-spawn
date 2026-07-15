---
name: claude-rc-spawn
description: Spawn a named, long-lived Claude Code Remote Control server in a detached tmux session; it appears as a named connect target on claude.ai/code and the Claude mobile app, where sessions are started and driven. Use when the user asks to set up a separate Claude Code instance/worker/connect target for a task or directory that must survive logout.
---

# claude-rc-spawn

Spawn a named Remote Control server:

```
claude-rc-spawn <name> <work-dir>
```

- `name`: short task slug; names the tmux session and the pre-created
  session inside the environment.
- `work-dir`: created if missing; sessions started from claude.ai run here.
  **The connect target on claude.ai is labeled with this directory's
  basename**, so make the basename match `name` (e.g. `~/projects/<name>`).
- There is no initial-prompt argument and no direct chat input on the
  server console: the worker gets its task from whoever connects via
  claude.ai/code or the mobile app.

Manage servers with tmux:

```
tmux ls                          # list spawned servers
tmux capture-pane -t <name> -p   # check the server's status console
tmux kill-session -t <name>      # terminate the server and its sessions
```

Cautions:

- Sessions inherit the local Claude Code config, including permission mode.
- Check `tmux ls` before reusing a name.
- Killing a server ends all its sessions immediately; confirm with the user
  first if work may be unfinished.
- Environments persist in the claude.ai list even after the server is
  killed; removing the stale entry must be done from the claude.ai UI.
  Spawn deliberately — avoid throwaway spawns that litter the list.
