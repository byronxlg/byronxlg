---
project: byronxlg
reviewed: 2026-12-20
---

# Who to tell

Byron, over Telegram, through the fleet operator in `byronxlg/management`, and nobody else.
Whether he is told nothing, told after, asked first or handed the thing depends on how bad a
mistake in the next action would be, not on how alarming the symptom looks. The graded rows for
this repo are in [loops.md](loops.md#calibration).

## Who

| Who | For what | How | How soon |
| --- | --- | --- | --- |
| Byron | Steps 2 to 4 of the ladder below; what the profile says about him (bio, skills, links); whether a project is listed | Telegram, through the operator (`management/bin/tg`) | by step and severity, below |
| Nobody else | - | - | - |

## The ladder

Grade the next action, not the symptom: the worst of undo, reach and stakes decides (G0 to G3).

| Step | The action is | Here that means | What Byron gets |
| --- | --- | --- | --- |
| 1. Act | G0 or G1: nothing outside changes, or it is cheap to undo; or a grant that says unasked | run H1 to H6 by hand, preview the block with `bin/fleet page /tmp/p`, read `gh pr list`, open a PR | nothing; the PR and the git log are the record |
| 2. Act, then tell | G2, or G3 with a grant in [Calibration](loops.md#calibration) | re-render by hand with `bin/fleet page --push` ([block](diagnose.md#the-projects-block-does-not-match-the-registry)); put the markers back in a PR; revert the last hand-written change ([deploy.md](deploy.md#rollback), [diagnose](diagnose.md#a-hand-written-change-made-the-profile-wrong)); fix a broken poster in the registry's `page:` block ([diagnose](diagnose.md#a-poster-image-is-broken)); merge a green runbook PR | one line after: what broke, what was done, how to undo it |
| 3. Ask first | G2 or G3 with no grant | a restore step that is not in [diagnose.md](diagnose.md); a change to how the profile looks or is laid out that Byron did not ask for | one ask, shaped as below; work that does not hang on the answer carries on |
| 4. His alone | the floor | what the profile says about him (bio, skills, links); whether a project is listed or what its blurb says; any credential; money, data and spending: nothing here | evidence and the one decision; the operator never does it, reply or no reply |

## What moves an action up a step

- The cause is not known, or the runbook step was tried and did not work.
- The fix is not written in [diagnose.md](diagnose.md).
- The same failure for the third time in 30 days: step 2 at least, even when step 1 fixed it.
- Many small actions adding up: a fourth re-render or revert in one incident is asked, not done.

## What an ask says

One decision per message, in this order:

1. The decision, answerable in a word.
2. What happens on yes and on no, and whether each can be undone.
3. How sure the operator is of the cause, and what it has not checked.
4. How it got here: what was seen and what was already tried.
5. One link to check it without trusting the operator (the profile, the PR).
6. What happens with no reply. That is always the safe side: nothing at step 3 or 4 is done
   because time ran out.

> NEED byronxlg The profile still lists botsmith and its site has been down for 3 days, so its
> poster shows broken. Take it off the profile list until it is back? Yes: gone on the next
> tick, one commit puts it back. No or no reply: stays listed with a broken image, nothing is
> lost. Sure of the cause (its Pages site returns 404); not checked: whether it is coming back
> soon. Seen by H4, nothing tried since the site is its own project's. Profile:
> https://github.com/byronxlg

## How loud, and how often again

Tier 3. Each row is a row of the [diagnose.md](diagnose.md) entries and the checks in
[health-check.md](health-check.md); the re-ask cadence is the fleet's (management
`docs/authority.md` "Escalation").

| What happened | Severity | First line | Again |
| --- | --- | --- | --- |
| The profile does not render, or the projects block no longer matches the registry ([block](diagnose.md#the-projects-block-does-not-match-the-registry), [wrong](diagnose.md#a-hand-written-change-made-the-profile-wrong)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |
| A poster image in the block is broken ([poster](diagnose.md#a-poster-image-is-broken)) | SEV3 | once, by the operator | the daily board; an ask is parked after 48 h |

## What is not a reason to tell anyone

- Anything at step 1.
- A tick that pushes nothing because nothing changed.
- A block that is stale for one tick (20 min), or H3 differing for one tick after a registry
  change.
- A revert of a hand-written change ([deploy.md](deploy.md#rollback)).
- Everything is fine.

## Is it working

Read at the weekly fleet review, from the Telegram outbox and the repo's merged PRs:

| Count | Acts when |
| --- | --- |
| Asks sent, and how many got a yes | the same ask answered yes three times: propose the looser row |
| Step 2 actions that had to be undone | one: tighten the row to step 3 |
| Lines sent for a block or poster fault that was not one (H3 within one tick, a camo lag) | any: fix the check |
| Time from the failure to the first line, against time to harm | longer than the weekly review allows and a visitor saw it: the failure needs its own signal |
