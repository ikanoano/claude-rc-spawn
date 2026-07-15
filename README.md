# claude-spawn

Spawn independent Claude Code instances on a server, each in a detached tmux
session with Remote Control enabled. Instances survive logout — the tmux
server keeps them alive — and can be driven either by attaching locally or
from claude.ai via Remote Control.

Designed for a "master" Claude Code session (remote-control) that spawns
worker instances on request.

## Usage

```
claude-spawn <session-name> <work-dir> [initial prompt]
```

The work directory is created if it does not exist. The tmux session name and
the Remote Control session name are both `<session-name>`.

## Managing spawned instances

```
tmux ls                                # list workers
tmux attach -t <name>                  # interact directly (detach: Ctrl-b d)
tmux capture-pane -t <name> -p         # peek at the current screen
tmux send-keys -t <name> "text" Enter  # send input
tmux kill-session -t <name>            # terminate
```

## Install

```
ln -s "$(pwd)/claude-spawn" ~/.local/bin/claude-spawn
```
