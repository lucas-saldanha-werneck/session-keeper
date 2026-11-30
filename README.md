# session-keeper

[![CI](https://github.com/lucas-saldanha-werneck/session-keeper/actions/workflows/test.yml/badge.svg)](https://github.com/lucas-saldanha-werneck/session-keeper/actions/workflows/test.yml)
[![License](https://img.shields.io/github/license/lucas-saldanha-werneck/session-keeper)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.12-blue)](CHANGELOG.md)
[![session-keeper score](https://img.shields.io/badge/skill%20score-96.2%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator)
[![plugin score (proposal)](https://img.shields.io/badge/plugin%20score%20(proposal)-93.8%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator/issues/508)

Restart your Mac, iTerm2, or a single Claude Code session without losing your windows or your
conversations.

[![session-keeper demo: tap to open the video](https://github.com/user-attachments/assets/c6575399-8cc1-4551-95db-89e6d2fdb5a1)](https://lucas-saldanha-werneck.github.io/session-keeper/demo.mp4)

<table>
<tr>
<td align="center"><img src="https://github.com/user-attachments/assets/8f40ae0e-07d3-4278-9b9b-0140709de1ce" alt="claude-save listing the open windows, tabs and tmux sessions" width="320"><br>claude-save remembers them</td>
<td align="center"><img src="https://github.com/user-attachments/assets/961fa53c-0cfc-472b-96b3-eb8e87a84ab9" alt="The windows and chats reopened after a restart" width="320"><br>At login it all comes back</td>
<td align="center"><img src="https://github.com/user-attachments/assets/aa03798a-a148-4327-9606-72ee952d25dd" alt="The desktop app after the session restarted itself" width="320"><br>A restart from the desktop app</td>
</tr>
</table>

With ten Claude Code sessions open across iTerm2 windows and tmux sessions, a reboot or an iTerm2
update means finding every folder and every conversation id again by hand. session-keeper takes a
snapshot of what is open (window positions, tabs, tmux sessions, the folder and the Claude session
id in each) and later reopens it all, with `claude --resume <id>` in the right place.

| Command | What it does |
|---|---|
| `claude-save` | Saves iTerm2 windows/tabs and tmux sessions with their Claude session ids. `--reopen` brings them back after a reboot. `--auto` (launchd, every 5 min) keeps the save fresh |
| `claude-iterm-restart` | Quits and reopens iTerm2 with every window where it was. `--update` installs the newest iTerm2 while it is closed. It stops (unless `--force`) when a tab outside tmux runs a program such as vim or ssh, since quitting iTerm2 would end it |
| `claude-restart` | Restarts one Claude Code session at the end of its current turn, so new settings, hooks, plugins or MCP servers load without losing the conversation |
| `claude-boot-reopen` | Runs at login and calls `claude-save --reopen` in a new iTerm2 window |
| `claude-tmux-gc` | Closes empty tmux sessions left behind by Claude (only an idle shell in every pane, no client attached) |
| `claude-folder-title` | Optional hook that puts the folder at the start of each session title (`acme/api · billing export`) |

## Example

Before a reboot:

```
$ claude-save
3 iTerm window(s)/tab(s):
  Claude 3f2a9c1e (api) [~/Projects/acme/api]  pos [0, 25, 800, 600]
  shell [~/Projects/acme/web]  pos [0, 25, 800, 600] (tab 2)
  Claude 8b41d0aa (docs) [~/Projects/docs]  pos [810, 25, 1600, 600]
1 tmux session(s) without a window:
  bg-worker: program `node server.js --port 3000` [~/Projects/acme/worker]

Ready to restart. Afterwards, in an iTerm window: claude-save --reopen
```

After it (or automatically at login, through `claude-boot-reopen`):

```
$ claude-save --reopen
save from 2026-11-08 10:15:02 (0.1 h ago)
will open 4 window(s)/tab(s) and 0 tmux session(s) without a window:
  ...
done: 2 of 2 conversation(s) up
```

A program that was running (like `node server.js`) comes back typed at the prompt but not started
(zsh only; other shells get an `echo` reminder). Sessions that were busy when you saved are listed
so you can wait for them first.

Reload config in the session you are in:

```
$ claude-restart --yes        # restarts at the end of the current turn
```

## Install

As a Claude Code plugin (hooks + skill):

```
/plugin marketplace add lucas-saldanha-werneck/lucas-tools
/plugin install session-keeper@lucas-tools
```

Skill only (any agent): `npx skills add lucas-saldanha-werneck/session-keeper`

The command-line tools and the launchd jobs:

```
git clone https://github.com/lucas-saldanha-werneck/session-keeper
cd session-keeper
./install.sh --dry-run    # see what it would do
./install.sh
```

`install.sh` copies the tools to `~/.local/share/session-keeper`, links them into `~/.local/bin`,
and on macOS writes three launchd jobs (label prefix `com.claude-tools.session-keeper`, change it
with `--prefix`):

- `.autosave`: `claude-save --auto` every 5 minutes. It goes through `tmux run-shell` when a tmux
  server is running, because tmux started from iTerm2 already has the macOS Automation permission to
  talk to iTerm2; a launchd job calling `osascript` directly can hang on that permission prompt. With
  no tmux server it runs `claude-save --auto` directly (its own deadline stops a hung run).
- `.tmux-gc`: `claude-tmux-gc` daily at 05:30 (only when tmux is installed).
- `.boot-reopen`: `claude-boot-reopen` at login. It is written but not started during install;
  launchd loads it at your next login.

Other options: `--no-launchd`, `--bin-dir DIR`, `--force` (replace files in the bin dir that are
not ours).

The plugin adds three hooks: a SessionStart warning when auto-save is paused waiting for a
`--reopen`, the Stop hook that `claude-restart` needs, and the folder-title hook (off unless you
turn it on). Without the plugin, add `claude-restart --stop-hook` as a Stop hook in
`~/.claude/settings.json` yourself, or `claude-restart` schedules restarts that never fire (it
warns you about that).

Requires Python 3.8+ and bash.

## Settings

Your settings are in `~/.config/session-keeper/config` (or `$SESSION_KEEPER_CONFIG`; `$XDG_CONFIG_HOME` is
respected), as `KEY=VALUE` lines. Environment variables with the same names work too. launchd jobs do not
see your shell profile, so the file is the place for settings they need.

You do not have to create it: the first time the plugin starts a session, or `claude-save` really runs
(`--help` and `--dry-run` write nothing), it is created from [`config.example`](config.example), which
lists every option with its default, commented out, so it changes nothing until you edit a line. A file
that already exists is never changed.

**Your settings survive updates.** The config file lives outside both the plugin folder (which
Claude Code replaces on every plugin update) and the `install.sh` copy in
`~/.local/share/session-keeper` (replaced when you re-run it), so plugin updates or a new `install.sh`
never touch it. The plugin's `userConfig` (`/config` in Claude Code) only reaches the plugin's hooks;
the commands run from your shell and from launchd, so everything they read is in this file or the
environment.

| Variable | Default | What it does |
|---|---|---|
| `SESSION_KEEPER_STATE_DIR` | `~/.local/state/session-keeper` | Saves, history copies (last 10) and the iTerm2 snapshot |
| `SESSION_KEEPER_LOG_DIR` | `~/Library/Logs` (macOS) | Log files |
| `SESSION_KEEPER_NOTIFY` | empty | A command that gets one line of text when `--reopen` finds sessions that did not come back, e.g. a script that sends you a push message |
| `SESSION_KEEPER_CLAUDE_ARGS` | empty | Extra arguments added to every `claude --resume` (e.g. `--remote-control`) |
| `SESSION_KEEPER_KEEP_ENV` | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS CLAUDE_CODE_DISABLE_NOTIFICATION_PRESENCE_CHECK` | Environment variables copied from each running Claude into its resume command |
| `SESSION_KEEPER_IGNORE_SESSIONS` | empty | tmux session names `claude-save` skips |
| `SESSION_KEEPER_TMUX` | found on `PATH` or in Homebrew | Path to tmux |
| `SESSION_KEEPER_SHELL` | `$SHELL` | Shell used for detached tmux sessions and for typed-back commands |
| `SESSION_KEEPER_ITERM_APP` | `/Applications/iTerm.app` | Where iTerm2 is |
| `SESSION_KEEPER_TMUX_PREFIX` | empty (all) | `claude-restart` only considers tmux sessions whose name starts with this |
| `SESSION_KEEPER_GC_PREFIX` | `claude-` | `claude-tmux-gc` only closes sessions whose name starts with this |
| `SESSION_KEEPER_FOLDER_TITLE` | off | `1` turns on the folder-title hook (or the plugin option `folder_title`) |
| `SESSION_KEEPER_TITLE_ROOTS` | empty | Colon-separated folders that titles are relative to (e.g. `~/Projects`); otherwise `~/<path>` |
| `SESSION_KEEPER_APP_NUDGE` | empty | Desktop app only: a command that gets `<session id> <message>` after `claude-restart` stopped an app session, to send it a message so it restarts right away |
| `CLAUDE_AUTO_RETRY_LAUNCHER` | Homebrew/npm global path | `claude-restart` restarts through the claude-auto-retry launcher when it is installed |
| `CLAUDE_SAVE_WAIT` | `60` | Seconds `--reopen` waits for the conversations to come up |
| `SESSION_KEEPER_AUTO_DEADLINE` | `60` | Seconds one `claude-save --auto` run may take before it is ended |
| `SESSION_KEEPER_PRE_SAVE` | empty | A command run before a manual `claude-save` (not `--auto`, not `--dry-run`). If it fails, a warning with its last output line is shown; the save still happens |
| `SESSION_KEEPER_PRE_REOPEN` | empty | A command run before `--reopen` opens anything, e.g. a check that your secrets manager is unlocked. If it fails, a warning is shown and the reopen goes on |
| `SESSION_KEEPER_PRE_REOPEN_FAIL_ENV` | empty | `KEY=VALUE` pairs put in front of every resumed `claude` command when `SESSION_KEEPER_PRE_REOPEN` failed (e.g. a flag that tells your shell wrapper not to wait for secrets) |
| `SESSION_KEEPER_POST_BOOT` | empty | A command `claude-boot-reopen` runs once the reopen has finished (through `claude-save --post-boot`). It gets `SESSION_KEEPER_REOPEN_RESULT` (`ok`, `failed` or `timeout`), `SESSION_KEEPER_REOPEN_UP` and `SESSION_KEEPER_REOPEN_TOTAL` (conversations back / expected) in its environment, and whatever it prints is sent to `SESSION_KEEPER_NOTIFY`. If iTerm2 cannot be opened at all, or does not answer within `CLAUDE_BOOT_ITERM_WAIT`, nothing is reopened, the command is skipped and the notifier gets a message instead |
| `CLAUDE_BOOT_ITERM_WAIT` | `1800` | When iTerm2 does not answer after login (a dialog on the screen, a busy Mac), the reopen request stays in its queue and runs when iTerm2 answers. `claude-boot-reopen` tells the notifier at once, waits this many seconds in all, and sends the request again every `CLAUDE_BOOT_ITERM_RESEND` seconds (`300`). After the wait it gives up, and a request iTerm2 runs later opens nothing |
| `SESSION_KEEPER_POST_BOOT_WAIT` | `600` | Longest wait, in seconds, for the reopen to finish before the post-boot command runs anyway (with `timeout`) |
| `SESSION_KEEPER_POST_BOOT_DELAY` | `0` | Extra seconds after the reopen finished, before the post-boot command |
| `SESSION_KEEPER_HOOK_TIMEOUT` | `30` | Seconds each of the three commands above may take; a timeout counts as a failure. A value that is not a number is ignored with a warning |
| `SESSION_KEEPER_DROP_ENV` | empty | Extra environment variables (space-separated) not passed to an iTerm2 that session-keeper launches, so new shells start clean (e.g. a "secrets already loaded" flag) |

How the file is read (the Python and the bash commands share these rules): one pair of quotes around the
whole value is removed; a leading `~`, `~/`, `$HOME` or `${HOME}` becomes your home folder; nothing else is
expanded, so `sh -c 'echo $X'` reaches `sh` exactly as written. A variable that is set (non-empty) in the
environment wins over the file.

The command settings are split like a shell line (quotes work; pipes and `&&` do not, wrap those in
`sh -c '...'`). When `SESSION_KEEPER_PRE_REOPEN` fails, the reopen goes on and the warning is also sent to
`SESSION_KEEPER_NOTIFY`, since the window `--reopen` ran in usually closes. launchd jobs run with a short `PATH` (`~/.local/bin`, Homebrew, system folders), so
use a full path for anything else.

Example `~/.config/session-keeper/config` for someone who keeps secrets in a password manager and
wants a phone message after a reboot:

```
SESSION_KEEPER_NOTIFY=~/.local/bin/push-me
SESSION_KEEPER_CLAUDE_ARGS=--remote-control
SESSION_KEEPER_TITLE_ROOTS=~/Projects
# warn before reopening when the vault is locked; sessions then start without waiting for it
SESSION_KEEPER_PRE_REOPEN=/bin/zsh -lic 'my-secrets --check'
SESSION_KEEPER_PRE_REOPEN_FAIL_ENV=SECRETS_LOADED=1
SESSION_KEEPER_DROP_ENV=SECRETS_LOADED
# 3 minutes after login, a script prints a one-line report that goes to push-me
SESSION_KEEPER_POST_BOOT=~/.local/bin/after-reboot-report
SESSION_KEEPER_POST_BOOT_DELAY=180
```

`CLAUDE_CONFIG_DIR` is respected.

## Optional requirements

None of these are needed for the rest to work.

- **iTerm2**: windows and tabs are saved and restored. Without it, `claude-save` saves only tmux
  sessions, and `--reopen` brings windows back as detached tmux sessions. `claude-iterm-restart`
  needs it and exits with a message otherwise. `claude-restart` falls back to Terminal.app, then to
  a detached tmux session.
- **tmux**: sessions without a window are saved and restored, and `claude-restart` restarts a session
  inside its own pane. Without tmux, Claude sessions running directly in iTerm2 tabs are still saved
  and resumed. If neither iTerm2 nor tmux is there, `--reopen` prints the commands to run.
- **A notifier** for `SESSION_KEEPER_NOTIFY`. Without one, problems go to the log and the screen.
- **[claude-auto-retry](https://www.npmjs.com/package/claude-auto-retry)**: used for the restarted
  session when installed; otherwise plain `claude --resume`.
- **The Claude desktop app**: `claude-restart` run from inside an app session stops only that
  session's process; the next message you send resumes it with the new config.
- **[T3 Code](https://github.com/pingdotgg/t3code)**: T3 Code owns the claude process of its threads, so
  `claude-restart` run inside a T3 Code thread does not stop it (`--yes` / `--now` exit 3). T3 Code
  already stops an idle thread's claude after a short time and resumes it with `--resume` on the next
  message, which loads the new config; the command prints these steps.
- **zsh**: needed to put a program's command back at the prompt. Other shells get a reminder line.

## Platform

macOS, with iTerm2 for the window parts and launchd for the scheduled jobs. `claude-restart`,
`claude-tmux-gc` and `claude-folder-title` also work on Linux with tmux, and `claude-save` there
saves and restores tmux sessions only (tested with fakes, not on a real Linux desktop).
`install.sh` on Linux installs the commands and skips launchd. Windows is not supported; only the
Python unit tests run there in CI.

## How it works

- Claude Code writes `~/.claude/sessions/<pid>.json` for each running interactive session, with its
  session id, folder and status (`busy` or idle). The tools read those files and match each process
  to its iTerm2 tab (by tty) or tmux pane (by process tree).
- iTerm2 is driven with AppleScript (`osascript`): list windows, create windows and tabs at the saved
  bounds, write the command into the new session.
- `claude-save --auto` does not overwrite a save made before a reboot until it has been reopened, so
  the Mac starting empty cannot erase the good save. A reboot is told by the boot id
  (`kern.bootsessionuuid` on macOS, `boot_id` on Linux) stored in the save; saves without one fall back
  to "the tmux server started after the save". After 24 hours the old save is treated as abandoned.
  A `--reopen` where no conversation came back leaves the save unmarked (exit 1), so it can be retried.
- One `claude-save --auto` runs at a time, and it ends itself after `SESSION_KEEPER_AUTO_DEADLINE`
  seconds. When a file open hangs (a stuck file provider, for example), the runs that launchd starts
  every 5 minutes do not pile up: the next one stops the hung run, or skips if it cannot.
- One `claude-save --reopen` runs at a time (a file lock in the state folder). A `--reopen` started
  while another one runs opens nothing and exits with 3. This is what keeps windows from coming back
  several times when iTerm2 was stuck at login and then runs every reopen request it held at once.
- Windows close one by one before a restart, and `--auto` may save the shrinking list. `--reopen`
  therefore uses, among the copies from the hour before the newest save, the one with the most
  conversations.
- `claude-iterm-restart` runs its second half from `tmux run-shell -b` (or a detached process) so it
  survives iTerm2 quitting. It turns off iTerm2's two quit prompts for the quit and puts them back.
  It waits up to 10 minutes for every Claude outside tmux to be idle; if one is still working, it
  closes nothing and cancels the restart (log and `SESSION_KEEPER_NOTIFY`) rather than cut the reply.
  An error while stopping sessions or updating does not leave iTerm2 closed: the reopen still runs.
  `--update` reads iTerm2's official appcast, checks the code signature and team id of the download,
  and keeps the old app if the check fails.
- `claude-restart` writes a marker; the Stop hook sees it at the end of the session's turn and
  restarts the session in the same tmux pane (`respawn-pane`), or in a new window. If no turn ends
  within `--wait` minutes, a macOS dialog asks whether to kill it now.

## Uninstall

```
./install.sh --uninstall
/plugin uninstall session-keeper@lucas-tools
```

Your saves (`~/.local/state/session-keeper`) and config (`~/.config/session-keeper`) are kept;
delete them yourself if you want. If you added the tmux snapshot hook to `~/.tmux.conf`, remove it.

## Tests

```
bash tests/run.sh
```

The Python tests run every command against a simulated system (process table, tmux sessions and
iTerm2 windows in memory). The shell tests run `claude-restart`, `claude-boot-reopen` and
`install.sh` with fake `tmux`, `ps`, `claude`, `osascript` and `launchctl` on `PATH` and a temporary
`HOME`. Nothing real is restarted. Not tested here: a real reboot, a real iTerm2 quit and update,
and the desktop app path.

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

MIT

Built with Claude Code
