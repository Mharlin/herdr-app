# 0005. How devbox COS relates to the laptop app

- Status: Proposed (nothing here is implemented or tested yet)
- Date: 2026-12-04

## Context

COS runs headless on the devbox, next to its own herdr server (TUI). The desktop
app runs on the laptop. The app can show terminals on other machines: `hc machine
ls`, `herdr-app do space.new --machine <name>`, and spaces with a non-null
`machine` in `herdr-app ls`. ITL, which runs on the laptop, skips all remote
spaces and remote addresses (those containing `/`).

Open questions for the maintainer:

1. Do devbox sessions stay in the devbox's own herdr TUI, or move to herdr-core
   terminals shown as devbox-bound spaces in the laptop app?
2. Should the laptop app's mods (`session-plan`, `spaces-tabs`) see devbox
   sessions?
3. Should COS keep `COS_HERDR_MACHINES` (TUI over SSH, `bb005aa`)?

## Decision

Not decided. Recommended path, to confirm before building:

- Devbox COS stays TUI-only for now. The app has no headless mode to focus
  panes, and `herdr-app` cannot raise a window on a server.
- Add the app half of ADR 0002 to COS only when sessions on the devbox move to
  herdr-core terminals. Then COS on the devbox can use `hc ls --json` and
  `hc get` locally, without `herdr-app ls` (no window there), and treat the
  absence of `herdr-app` as "no app backend", not an error.
- Remote spaces in the laptop app remain invisible to ITL until a decision says
  otherwise.

## Herdr side

If adopted: add the devbox as an `hc machine`, and decide which layouts show
its spaces.

## COS (devbox)

Pending the answers above.

## ITL (laptop)

Pending; today it ignores remote spaces.

## Consequences

Until decided, COS and ITL differ on purpose: ITL is app-first, COS is TUI-only.
Features ported from ITL that touch panes (focus, launch, epic space) must be
gated on the backend.
