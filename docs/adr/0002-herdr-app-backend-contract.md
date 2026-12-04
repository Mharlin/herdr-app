# 0002. Herdr app backend contract for COS and ITL

- Status: Accepted (ITL implemented, COS not done)
- Date: 2026-12-04
- Checked against: herdr-app 0.1.20 (master 5878172), `hc` 0.1.22 (ITL's own note; recheck)

## Context

COS and ITL were written against the Herdr **TUI** (`herdr workspace create`,
`herdr pane list`, `herdr agent start|prompt|focus`, pane ids `w4:p2`). The
desktop app is a different program: spaces/tabs/panes are driven by
`herdr-app`, terminals and agents by herdr-core's `hc`, and ids are app terminal
addresses and pane ids (`p` + 32 hex), not `wN:pN`. The TUI commands do not
manage app terminals.

ITL adopted the app (Nov 23-30, see "ITL"). COS still uses the TUI (plus
`herdr --machine`), so the two repos now disagree on how a session is launched,
listed and focused.

## Decision

Both daemons keep **one adapter** (`crates/daemon/src/herdr.rs`) that serves TUI
and app panes side by side. TUI results first, then app results; a failing TUI
call is only an error when the app returned nothing too. The backend of a pane is
decided from its id: `is_app_pane_id(id)` is
`len == 33 && starts_with('p') && rest is hex`. TUI ids always contain `:`.

### Binaries

`herdr-app` and `hc` are looked up in `$HOME/.local/bin` first, then `PATH`. The
daemon's `PATH` usually lacks `~/.local/bin`.

### Read

| Need | Command | Fields used |
|---|---|---|
| Layout | `herdr-app ls` | `spaces[]`: `id`, `name`, `active`, `machine` (non-null means a remote space: skip it); `tabs[]`: `id`, `name`, `active`; `terminals[]`: `terminal` (hc address), `pane` (pane id) |
| Live terminals | `hc ls --json` | `terminals[]` with `state == "live"` and `address`; skip addresses containing `/` (remote) |
| One terminal | `hc get <address> --json` | `title`, `argv`, `cwd`, `foreground.{pid,cwd}`, `status.{app,state}`, `status_ms`, `labels{}`, `name` |

Mapping to the adapter's pane model: `agent = status.app` (`claude-code` becomes
`claude`), `agent_status = status.state`, `revision = status_ms`,
`tokens = labels` (string values only; replaces the TUI's `report-metadata`
tokens such as `cos_task`), `focused = space.active && tab.active`. A terminal
is a session only if it has a `title`, a `--name` in `argv`, or `status.app`.
The session name comes from `--name` in argv, else `name`, else the session file
under the Claude sessions dir named by the foreground pid, else the stripped
title. `hc ls --json` carries no labels in 0.1.22, so labels need one `hc get`
per live terminal; cache the snapshot.

### Write

| Need | Command |
|---|---|
| New space with an agent | `herdr-app do space.new --name <label> --folder <cwd> --argv <json-array> --task <prompt> --focus false` |
| New tab in a space | `herdr-app do tab.new --space <space> --name <label> --folder <cwd> --argv <json-array> --task <prompt> --focus false` |
| Focus a pane | `herdr-app do pane.focus --pane <pane-id>` |
| Label a terminal | `hc label <address> key=value ...` |

`space.new` and `tab.new` print JSON; the new terminal is in `terminal`. `--task`
is the first message to the agent, so COS no longer needs `agent start` plus
`agent prompt /rename` plus `agent prompt <task>`. `--focus false` keeps the
person's current space shown. Raising the app window is separate from focusing
the pane: the daemon raises the Herdr app for app pane ids and Ghostty for TUI
ids.

### TUI commands with no app call in ITL

ITL's app path does not use `report-metadata`, `agent start`, `agent prompt` or
`pane process-info`. It uses labels (`hc label`) where the TUI used tokens, and
`--argv` plus `--task` where the TUI used `agent start` and `agent prompt`.
Whether the app has equivalents of the rest was not checked.

## Herdr side

- `herdr-app` and `hc` installed at `~/.local/bin`.
- The commands and fields above are the contract. Any change to `space.new`,
  `tab.new`, `pane.focus`, `herdr-app ls` or `hc get` output needs this ADR
  rechecked; nothing in this repo's tests covers the CLI's JSON output for
  these callers.

## COS (devbox) — mharlin/chief-of-staff

Not done. COS only has the TUI adapter and the `--machine` wrapper (`bb005aa`).
To reach parity implement the app half of the adapter as above:
`parse_app_layout`, `parse_hc_live`, `parse_app_pane`, `launch_app`,
`raise_terminal`, the `HerdrBackend { Tui, App }` flag on a pane, and the
`merge_backends` rule. Whether devbox COS should do this at all is ADR 0005.

## ITL (laptop) — recfut/in-the-loop

Done in `17d3d5c` (list app panes, spaces, tabs), `d0d6012` (focus links),
`ef56598` (scheduled jobs launch with `space.new`), `9f9714c` (scheduled tasks
join the epic's live space, ADR 0003). Tests assert the exact argv for
`space.new`, `pane.focus` and the TUI/app merge.

## Consequences

- Session ids in COS's database may now be TUI or app ids; code that parses
  `wN:pN` must go through the backend check.
- Remote spaces and remote terminals (`machine` set, address with `/`) are
  ignored by ITL on purpose; ADR 0005 covers what the devbox needs.
- On a Herdr upgrade re-run the contract by hand: `herdr-app ls`,
  `hc ls --json`, `hc get <address> --json`.
