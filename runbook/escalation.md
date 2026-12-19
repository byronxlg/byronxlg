---
project: byronxlg
reviewed: 2026-12-19
---

# Who to tell

Byron, over Telegram, through the fleet operator in `byronxlg/management`. Nobody else. The
severity scale and the re-ping cadence are in management `docs/standard.md` and
`docs/authority.md`.

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | What the profile says about him (bio, skills, links); whether a project is listed | Telegram, through the operator (`management/bin/tg`) | by severity, below |
| Nobody else | - | - | - |

## How loud

| What happened | Severity | Who is told |
| --- | --- | --- |
| The profile does not render, or the projects block no longer matches the registry | SEV3 (tier 3) | Byron once, then on the daily board |
| A poster image in the block is broken | SEV3 | the same |

## What is not a reason to tell anyone

A tick that pushes nothing because nothing changed. A block that is stale for one tick. A
revert of a hand-written change ([deploy.md](deploy.md) "Rollback").
