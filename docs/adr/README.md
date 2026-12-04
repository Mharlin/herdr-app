# Architecture decision records

Decisions about how this Herdr setup works, written so that someone starting
from a fresh `herdr-app` build and this repo can rebuild the whole setup,
including the parts that live outside this repo.

This is the fork's own record (`Mharlin/herdr-app`). Do not send `docs/adr/`
upstream.

## Why they live here

Three things have to agree: the Herdr app and its config (mods, layouts, keys,
helper scripts), the **chief-of-staff** daemon on the devbox
(`mharlin/chief-of-staff`, "COS"), and **in-the-loop** on the laptop
(`recfut/in-the-loop`, "ITL"). COS and ITL diverged from one codebase and
neither can see the other, and the devbox cannot reach ITL. This repo and COS are
reachable from every machine, so each ADR carries what the other side needs.

## Rules

- One decision per file, `NNNN-short-title.md`, numbered in order. Never
  renumber. To change a decision write a new ADR and mark the old one
  `Superseded by NNNN`.
- Every ADR has the three implementation sections from `template.md`: **Herdr
  side**, **COS (devbox)** and **ITL (laptop)**. Write "nothing" when a side
  needs nothing, and "not done" with the gap when it still has work.
- State contracts exactly: command lines, JSON fields, label keys, URLs, file
  paths. Someone with only this repo must be able to implement the other side.
- ITL is private. Describe what it needs by contract. Name an ITL commit or file
  only as a pointer, never as the only description.
- Say what was verified and how. Mark anything unverified as such.
- Keep them short. Link the Herdr docs (`docs/commands.md`, `docs/labels.md`,
  `defaults/AGENTS.md`) instead of copying them.
- Before changing app commands, labels, `herdr-app ls` or `hc get` output that
  these ADRs name, check the ADR's contract and update it in the same change.
- Herdr app releases do not follow this repo's schedule. Record the app version
  or commit a decision was checked against.

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-record-decisions.md) | Record decisions as ADRs | Accepted |
| [0002](0002-herdr-app-backend-contract.md) | Herdr app backend contract for COS and ITL | Accepted (ITL done, COS not done) |
| [0003](0003-cc-label-contract.md) | `cc.*` terminal labels | Accepted |
| [0004](0004-session-plan-mod-cos-dependency.md) | The session-plan mod depends on COS | Accepted |
| [0005](0005-cos-devbox-and-the-app.md) | How devbox COS relates to the laptop app | Proposed |
