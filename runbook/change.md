---
project: byronxlg
reviewed: 2026-12-19
merge_rule: merge when the PR is open; there is no CI in this repo
---

# How to make a change

The hand-written part of `README.md`, `CLAUDE.md` and `runbook/` change through a PR here. The
projects block between the markers is never edited here: it is rendered from the fleet registry.
What happens after the merge is in [deploy.md](deploy.md).

## Where to work

| Change | Lives in |
| --- | --- |
| Bio, skills, links (everything above the markers), `CLAUDE.md`, `runbook/` | this repo, a branch in a worktree, then a PR |
| A project's blurb, site, poster, or whether it is listed | the project's `page:` block in `projects.yaml` in `byronxlg/management` |
| How the block is rendered | `bin/fleet page` in `byronxlg/management` |

Keep `~/repos/byronxlg` on `main` and clean: the operator tick pushes the rendered block from
that checkout.

## Check before it goes up

There is no workflow and no test in this repo. Read the rendered `README.md` on the branch on
GitHub. To see the block the registry would render without pushing:

```sh
cd ~/repos/management && bin/fleet page /tmp/p   # writes profile-block.md next to the page
```

## Getting it in

A PR, squash-merged to `main`. Nothing gates it. `main` is what the profile shows, so the merge
is the release. No emojis, no em dashes.

## Things that are risky to change

- Removing a marker line: the renderer skips the file (logs "markers missing") and the block
  goes stale silently. Keep both markers.
- An untracked file in `~/repos/byronxlg`: never committed (the renderer adds only `README.md`),
  but keep the checkout on `main` and clean so the push is a fast-forward.
- The block's poster URLs point at each project's site or at byronxlg.com `assets/<name>/`;
  a project that loses its video shows text only, not a broken image.
