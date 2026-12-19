---
project: byronxlg
reviewed: 2026-12-19
---

# How to find what's wrong

Nothing here runs, so there are three ways it breaks. H numbers are rows in
[health-check.md](health-check.md).

## The projects block does not match the registry

H3 prints a diff and it is still there after one tick (20 min).

1. H2. Fewer than `2` means a marker line was removed: the renderer logs "markers missing" and
   skips the file. Put both `<!-- projects:start -->` and `<!-- projects:end -->` back in a PR.
2. H5. The tick pushes from `~/repos/byronxlg`. If it is on another branch, behind, or has
   changes, the push is not a fast-forward. Get it back to a clean `main` level with
   `origin/main` (work on branches belongs in a worktree, see [change.md](change.md)).
3. Is the tick running: `launchctl list | grep com.management.tick` shows one line. If not, that
   is a management problem; its runbook covers it.
4. Run the renderer by hand and read what it says:
   `cd ~/repos/management && bin/fleet page --push`. Then H3 again.

## A poster image is broken

H4 shows a line that is not `200 image/jpeg`.

1. The URL names the owner: `byronxlg.com/assets/<name>/` is the projects page (rendered by the
   same `bin/fleet page --push`), anything else is the project's own site.
2. If that site is down, it is that project's incident; follow its runbook.
3. If the file is gone for good, fix the project's `page:` block in management `projects.yaml`.
   The next tick re-renders; a project with no poster shows text only.

## A hand-written change made the profile wrong

H1 is not `200`, or the page at https://github.com/byronxlg reads wrong above the markers.

1. H6 and `gh pr list -R byronxlg/byronxlg --state merged --limit 3` show what changed last.
2. Revert it: [deploy.md](deploy.md) "Rollback". Five minutes; nothing to rebuild.
3. If H1 fails and nothing changed here, GitHub is down. Wait.
