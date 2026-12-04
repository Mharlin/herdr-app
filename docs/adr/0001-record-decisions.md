# 0001. Record decisions as ADRs

- Status: Accepted
- Date: 2026-12-04

## Context

The Herdr app config, COS and ITL form one system but live in separate places.
COS (devbox) and ITL (laptop) diverged: ITL gained Herdr app support that COS
lacks, and COS gained features ITL lacks. ITL is not reachable from the devbox.
Decisions were kept in commit messages and in the maintainer's head.

## Decision

Keep ADRs in `docs/adr/` of this repo (see `README.md`). Every ADR lists the
changes needed on the Herdr side, in COS and in ITL.

## Herdr side

Nothing. The ADRs describe the config; the config itself stays in chezmoi
(`private_dot_config/herdr-app`, `dot_claude`).

## COS (devbox)

Nothing. COS may link here from its `docs/architecture.md`.

## ITL (laptop)

Nothing.

## Consequences

Each change to Herdr that touches COS or ITL needs an ADR in the same branch.
