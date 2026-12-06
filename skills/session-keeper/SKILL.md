---
name: session-keeper
description: Restart the Mac, iTerm2 or one Claude Code session without losing windows or conversations. Use when the user says "restart the Mac without losing the sessions", "save the sessions before a reboot", "reopen the sessions", "restart iTerm", "update iTerm without losing windows", "restart this session so the new config loads", "reload settings/hooks/plugins/MCP", or "clean up empty tmux sessions".
version: "0.3.0"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [restart, sessions, iterm2, tmux]
---

# session-keeper

Restart the Mac, iTerm2 or one Claude Code session and get the same windows, tabs, tmux sessions and conversations back. Commands are in `${CLAUDE_PLUGIN_ROOT}/bin/` (or `~/.local/bin` after `./install.sh`); off the PATH run `python3 "${CLAUDE_PLUGIN_ROOT}/bin/<name>"` (Python ones) or `bash "${CLAUDE_PLUGIN_ROOT}/bin/claude-restart"`.

| User wants | Command |
|---|---|
| Restart the Mac and get everything back | `claude-save` before; after the reboot, in an iTerm window, `claude-save --reopen` |
| See what would be saved / reopened | `claude-save --dry-run`, `claude-save --reopen --dry-run` |
| Restart (or update) iTerm2 only | `claude-iterm-restart` (`--update` installs the newest iTerm2) |
| Load new config in THIS session | `claude-restart --yes` (restarts at the end of the turn) |
| Close empty tmux sessions | `claude-tmux-gc --dry-run`, then without `--dry-run` |

## Rules

1. Always run the `--dry-run` form first and show the plan. `claude-restart` without `--yes` is already a dry run.
2. Before a Mac restart, read the end of the `claude-save` output. If it lists sessions working right now, tell the user to wait and run `claude-save` again.
3. `claude-save --reopen` run from inside a Claude session needs `--keep-window`, or the window it ran from may close. It exits 3 when another `--reopen` is running (do not start a second); if no conversation came back it exits 1 and leaves the save unmarked, so it can be run again.
4. `claude-iterm-restart` quits iTerm2; Claude sessions outside tmux are stopped after they go idle and resumed afterwards. Tell the user first. It stops when a tab outside tmux runs vim, ssh or similar: ask before adding `--force`.
5. A SessionStart message "Auto-save PAUSED": tell the user first and offer `claude-save --reopen --keep-window`.
6. macOS only for the iTerm parts and launchd jobs (Linux: `claude-restart`, `claude-tmux-gc`, `claude-folder-title`; `claude-save` saves tmux only).
7. Inside T3 Code (`CLAUDE_CODE_ENTRYPOINT=t3-code`), `claude-restart --yes` refuses (exit 3): tell the user to leave the thread idle a few minutes and send the next message, which resumes it with the new config. Never restart a T3 Code session through tmux, iTerm or the desktop app.
8. A program that was running (like `node server.js`) comes back typed at the prompt, not started. Without the plugin's Stop hook, `claude-restart` schedules restarts that never fire (it warns).
