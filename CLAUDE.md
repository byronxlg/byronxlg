# byronxlg

GitHub profile README for https://github.com/byronxlg. `main` is what the profile shows. The
block between `<!-- projects:start -->` and `<!-- projects:end -->` in `README.md` is generated:
`bin/fleet page --push` in `byronxlg/management` renders it from the fleet registry
(`projects.yaml`, the same source as https://byronxlg.com/) every operator tick and pushes it
here when it changed. Do not edit the block by hand; change the `page:` block of the project in
the registry instead. Everything above the markers is hand-written and changes through a PR.

Operational docs live in `runbook/`:

- [runbook/README.md](runbook/README.md): what this is, what "live" means, who renders it.
- [runbook/change.md](runbook/change.md): how to make a change, what is risky to change.
- [runbook/deploy.md](runbook/deploy.md): how a change reaches the profile, rollback.
- [runbook/health-check.md](runbook/health-check.md): how to tell it's working.
- [runbook/diagnose.md](runbook/diagnose.md): how to find what's wrong.
- [runbook/escalation.md](runbook/escalation.md): who to tell.
