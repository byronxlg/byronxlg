---
project: byronxlg
reviewed: 2026-12-20
loops: []
kill_switch: "none needed: no model runs on a schedule here"
---

# Agent loops

No loop runs in this project: nothing here starts a model on a timer. The projects block is
rendered by a script on the management tick, not by a model. Agents act on the repo from outside,
as the management operator or in a session a person starts, and this page says how far each may
go. [escalation.md](escalation.md) turns the levels into what Byron is told, asked or handed.

## Calibration

This project's pairing, read before any shared-state or irreversible action (management
`docs/standard.md` "Calibration"). Only departures from the default have a row.

Default pairing: G0 at O0-O1, G1 at O1-O2, G2 at O3-O4, G3 at O4-O5, or O6 when a person could
not catch the mistake in time. An action with no row below takes the default. A request from
Byron that names the action is the yes for that action only.

| Action | Grade | Default | Here | Direction | Enforced by | Why | Granted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Open a PR here and merge it once green; the merge publishes the profile. Not for what the profile says about Byron (held below) | G2 | O3-O4 | O2 | looser | instruction only: no CI workflow, `main` is not protected | reverting the commit is the undo ([deploy.md](deploy.md#rollback)); nothing stored | Byron, 2026-10-08, "you can merge freely" |
| Restore the profile to its committed state: re-render the block with `bin/fleet page --push`, or revert the last change ([diagnose.md](diagnose.md#the-projects-block-does-not-match-the-registry)) | G2 | O3-O4 | O2 | looser | instruction only; H3 and H6 show the result | the runbook row is the pre-approval; the block is regenerated from the registry | Byron, 2026-08-31, "do whatever it takes to get them back up and running" (management D12) |
| Create, rotate, revoke or delete a credential | G3 | O4-O5 | O6 | tighter | instruction only: a session's shell reaches the Doppler admin keys | irreversible; may be in use elsewhere | house rule; floor |

Held at the default, not loosened: changing what the profile says about Byron (bio, skills,
links), whether a project is listed or what its blurb says, and how the profile looks. Visitors
see it at once and no words of Byron's are recorded for doing it unasked, so it is asked first.
