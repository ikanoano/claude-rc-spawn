# claude-rc-spawn

Spawn named, long-lived Claude Code
[Remote Control](https://docs.claude.com/en/docs/claude-code) servers — each
in a detached tmux session, so it survives logout. Every spawned server
appears as a **named connect target** on claude.ai/code and in the Claude
mobile app, where you start and drive sessions in its directory.

**This tool is built to be operated by AI agents** (a "master" Claude Code
session, or any agent with shell access), not by humans typing commands.
Humans interact with the spawned workers through claude.ai or their phone —
see [What this is (for humans)](#what-this-is-for-humans).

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
claude-rc-spawn <name> <work-dir>   # spawn a named remote-control server
tmux ls                             # list spawned servers
tmux capture-pane -t <name> -p      # check a server's status console
tmux kill-session -t <name>         # terminate a server and its sessions
```

## What this is (for humans)

The intended setup is one **master** Claude Code session per machine (for
example a Remote Control session you talk to from your phone). When you have
a new task, you tell the master; it runs `claude-rc-spawn` and a fresh,
named Remote Control **server** starts:

- in its own tmux session, detached — it keeps running after you log out,
  because the tmux server keeps it alive;
- rooted in the working directory you chose (created if missing);
- registered as a **named connect target** on claude.ai/code and in the
  Claude mobile app — open it there to start sessions in that directory
  (up to 32 concurrent). The target is labeled with the directory's
  basename, so pick a directory named after the task.

Interaction happens entirely through claude.ai or the mobile app; the tmux
pane only shows the server's status console (connection state and a QR
code), not a chat. To shut a worker down, kill its tmux session. Note that
the environment stays listed on claude.ai even after the server is killed;
remove stale entries from the claude.ai UI.

There is no extra daemon and no state of its own: `claude-rc-spawn` is a
~25-line wrapper around `tmux new-session -d ... claude remote-control
--name`. tmux is the process manager; claude.ai is the UI.

### Requirements

- `tmux`
- [Claude Code](https://claude.com/claude-code) CLI, logged in, with Remote
  Control available on your plan

### Security notes

Sessions spawned under these servers inherit your local Claude Code
configuration — including the default permission mode. If your default is
bypass-permissions, every session runs without confirmation prompts. Spawn
servers only for work where that is acceptable, or change your default
permission mode (the underlying `claude remote-control` also accepts
`--permission-mode`).

## 日本語での説明

マシン上に1つ「マスター」の Claude Code（例: Remote Control セッション）を
置き、やりたいことができたらマスターに頼む運用を想定したツールです。マスターが
`claude-rc-spawn <名前> <作業ディレクトリ>` を実行すると、名前付きの Remote
Control サーバーがデタッチ済み tmux セッション内で起動します。ログアウト後も
生き続け、claude.ai/code や Claude モバイルアプリに**名前付きの接続先**として
現れるので、そこからそのディレクトリでセッションを開始・操作できます。接続先の
表示名は作業ディレクトリの basename になるため、タスク名のディレクトリを切るのが
おすすめです（サーバーを kill しても claude.ai 側の一覧には環境が残るので、不要に
なったら claude.ai の UI から削除してください）。tmux 側は
接続状態と QR コードを表示するステータスコンソールで、チャットはできません。
終了させたいときは tmux セッションを kill します。実体は tmux の薄いラッパーで、
独自のデーモンも状態も持ちません。

AI エージェントにこのツールを使わせたい場合は、リポジトリの URL を渡して
「この機能を使えるようにして」と伝えれば、上の *For AI agents* 節の手順で
セットアップされます。

## License

MIT — see [LICENSE](LICENSE).
