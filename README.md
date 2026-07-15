# claude-rc-spawn

Spawn independent, long-lived Claude Code instances on a server — each in a
detached tmux session with [Remote Control](https://docs.claude.com/en/docs/claude-code)
enabled, so it survives logout and can be driven from claude.ai or a phone.

**This tool is built to be operated by AI agents** (a "master" Claude Code
session, or any agent with shell access), not by humans typing commands.
Humans interact with the spawned workers through claude.ai, their phone, or
`tmux attach` — see [What this is (for humans)](#what-this-is-for-humans).

## For AI agents: setup instructions

If you were asked to make this repository's functionality available, do the
following. Every step is idempotent.

1. **Clone to a stable location and install** (the install symlinks the
   script into `~/.local/bin`, so the clone must not be temporary):

   ```sh
   git clone https://github.com/ikanoano/claude-rc-spawn.git ~/.local/share/claude-rc-spawn
   ~/.local/share/claude-rc-spawn/install.sh
   ```

   If `~/.claude` exists, the installer also registers a Claude Code skill at
   `~/.claude/skills/claude-rc-spawn/SKILL.md` so future Claude Code sessions
   discover the tool automatically.

2. **Verify**: run `claude-rc-spawn` with no arguments; it must print a usage
   line. Requirements: `tmux` and the `claude` CLI (logged in) on PATH.

3. **Persist the usage rule**: copy the contents of
   [`skill/SKILL.md`](skill/SKILL.md) into your own persistent instructions —
   `CLAUDE.md`, `AGENTS.md`, agent memory, or whatever your harness uses — so
   you remember when and how to use this tool in future sessions. (The
   frontmatter `description` tells you when to reach for it; keep or drop the
   frontmatter as your format requires.) If the skill was installed in step 1
   and Claude Code is your only harness, skip this — the skill already covers
   it.

That's it. Usage summary:

```sh
claude-rc-spawn <session-name> <work-dir> [initial prompt]   # spawn a worker
tmux ls                                                   # list workers
tmux capture-pane -t <name> -p                            # read a worker's screen
tmux send-keys -t <name> "text" Enter                     # message a worker
tmux kill-session -t <name>                               # terminate a worker
```

## What this is (for humans)

The intended setup is one **master** Claude Code session per server (for
example a Remote Control session you talk to from your phone). When you have
a new task, you tell the master; it runs `claude-rc-spawn` and a fresh,
independent Claude Code **worker** starts:

- in its own tmux session, detached — it keeps running after you log out,
  because the tmux server keeps it alive;
- in the working directory you chose (created if missing);
- with **Remote Control enabled**, so it immediately appears in your session
  list on claude.ai and you can talk to it from a browser or phone;
- optionally with an initial prompt, so it starts working right away.

You can also attach to any worker directly in a terminal with
`tmux attach -t <name>` (detach again with `Ctrl-b d`).

There is no daemon and no state: `claude-rc-spawn` is a ~30-line wrapper around
`tmux new-session -d ... claude --remote-control`. tmux is the process
manager; claude.ai is the UI.

### Requirements

- `tmux`
- [Claude Code](https://claude.com/claude-code) CLI, logged in, with Remote
  Control available on your plan

### Security notes

Workers inherit your local Claude Code configuration — including the default
permission mode. If your default is bypass-permissions, every spawned worker
runs without confirmation prompts. Spawn workers only for tasks where that is
acceptable, or change your default permission mode.

## 日本語での説明

サーバー上に1つ「マスター」の Claude Code（例: Remote Control セッション）を
置き、やりたいことができたらマスターに頼む運用を想定したツールです。マスターが
`claude-rc-spawn <名前> <作業ディレクトリ> [初期プロンプト]` を実行すると、独立した
Claude Code ワーカーがデタッチ済み tmux セッション内で起動します。ログアウト後も
生き続け、Remote Control 有効で起動するので claude.ai やスマホからそのまま操作
できます。ターミナルから直接触る場合は `tmux attach -t <名前>`（`Ctrl-b d` で
デタッチ）。実体は tmux の薄いラッパーで、デーモンも状態も持ちません。

AI エージェントにこのツールを使わせたい場合は、リポジトリの URL を渡して
「この機能を使えるようにして」と伝えれば、上の *For AI agents* 節の手順で
セットアップされます。

## License

MIT — see [LICENSE](LICENSE).
