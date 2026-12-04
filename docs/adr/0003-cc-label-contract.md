# 0003. `cc.*` terminal labels

- Status: Accepted
- Date: 2026-12-04
- Checked against: herdr-app 0.1.20, `hc label` / `hc get` (see `docs/labels.md`)

## Context

Terminals carry free-form labels (`hc label <address> key=value`, shown by
`hc get --json` as `labels{}`). They are the only place a session can record
who spawned it and which epic it belongs to that survives in the app, can be
read by mods, and needs no daemon. The app itself sets `herdr.space=<id>` on a
terminal that was started through `hc` into a space.

## Decision

| Label | Set by | Meaning |
|---|---|---|
| `cc.node` | `spawn-session` | Stable node id of this session in a spawn tree. Usually the terminal address |
| `cc.parent` | `spawn-session` | `cc.node` of the session that spawned this one (`--successor` replaces the caller's place instead) |
| `cc.epic` | `spawn-session` (`--epic <id>`, else inherited from the caller) | Bead id of the epic the session works on |
| `herdr.space` | the app | Id of the space holding the terminal |

Rules: labels are strings. A session labels itself with
`herdr-backend label-self k=v...` (a no-op outside the app). A tree is
rebuilt from `cc.node` and `cc.parent`; a repeated `cc.node` (a handoff
successor) keeps the newest terminal.

### Consumers

- Mod `spaces-tabs` nests spawned sessions under their spawner's tab from
  `cc.node` / `cc.parent`.
- Mod `session-plan` falls back to `cc.epic` when a pane's title has no bead id
  (ADR 0004).
- ITL `epic_space(epic)`: the live space holding the most terminals with
  `cc.epic == <epic>`, ties going to the first in `hc ls` order. Scheduled tasks
  with an `epic` field open as a tab there, else a new space (ITL migration
  `0017_task_epic.sql`). The same rule exists in `herdr-backend epic-space`.

## Herdr side

- `~/.claude/bin/spawn-session` and `~/.claude/bin/herdr-backend` set and read
  the labels. They are copied to the laptop by `sync-laptop.sh` in the chezmoi
  repo. (The earlier decision, "ADR 0115", is in the private users-planning repo;
  this ADR restates what the other sides need.)
- Mods read labels with `hc ls --json` and `hc get`.

## COS (devbox)

Not done. COS reads no `cc.*` label. Needed only if COS gains the app backend
(ADR 0002/0005): read `tokens["cc.epic"]` from `hc get` and implement
`epic_space`.

## ITL (laptop)

Done for `cc.epic` (`epic_space`, `9f9714c`). `cc.node` and `cc.parent` are
used only by the mods and scripts, not by ITL.

## Consequences

Changing a label key means changing a script, two mods and ITL together. Add new
keys under the `cc.` prefix and record them here.
