# 0004. The session-plan mod depends on COS

- Status: Accepted
- Date: 2026-12-04
- Checked against: mod `session-plan` at chezmoi `eaeed4b`

## Context

The personal mod `session-plan` (chezmoi `private_dot_config/herdr-app/mods/session-plan`)
shows the bead plan for the focused session. It is not shipped with the app, so
`defaults/` replacements never touch it, but it calls COS and `bd` directly.

## Decision

The mod needs this from the machine where the Herdr app runs. When COS does not
answer it degrades to "COS unreachable" or to the `cc.epic` label.

| Call | Used for | Expected |
|---|---|---|
| `cos sessions list` | pane → bead | rows `PANE TASK VIA WINDOW LAST_SEEN IDLE`; `VIA` marks guesses ("cos guess") |
| `cos rpc prs.tracked.list` | tracked PRs panel | JSON list |
| `cos rpc github.prs` | PR metadata | JSON list |
| `bd --readonly -C <beads root> show\|list\|comments ... --json` | bead, epic children, comments | the beads CLI |
| `http://127.0.0.1:7878/#/work/epic/<id>` and `/work/bead/<id>` | "Open in COS" links | COS web UI |

The mod finds `bd` and `cos` in folders the app's `PATH` lacks (Homebrew,
cargo's `~/.cargo/bin`). The beads root is hard-coded in `main.js`
(`BEADS`); a new machine must edit it. Bead notes may contain
`artifact=`, `plan_artifact=`, `infographic=` or `pr=` lines, which the mod turns
into links.

## Herdr side

- Install the mod from chezmoi, keep the keys and the Plan button in the tab bar
  (`main-tabs.json`).
- `cos` and `bd` on the app's machine; COS on `127.0.0.1:7878`.

## COS (devbox)

The commands exist in COS (`prs.tracked.list`, `github.prs`, `sessions list`).
The pane column holds a TUI id in COS, but an app terminal address in ITL.
On the devbox the mod is not used (no app window there), so nothing is needed
unless ADR 0005 changes that.

## ITL (laptop)

The commands exist. `cos sessions list` must report app pane ids so
`pane → bead` matches `hc` terminals; this is what the app adapter in ADR 0002
provides.

## Consequences

The CLI names and column order of `cos sessions list` and the two RPC names are a
public contract. Keep the parse tests in `mods/session-plan/pure.test.mjs`
green when changing them.
