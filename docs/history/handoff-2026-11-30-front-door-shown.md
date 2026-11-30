# Handoff: the front door shown on `prod`, 2026-11-30

Supersedes the "Open" and "Next action" parts of `handoff-2026-11-18-spec-05-after-the-lab-runs.md`; its "Do not repeat" list still holds.

## State on `main`

- `prod` ran behind the front door on the LAN path and through the tunnel, with the owner signed in to the terminal, two Splunk nodes and Gitea: `verification-2026-11-28-front-door-on-prod.md`. No lab VM is running. Pictures and raw logs: `testing/.runs/2026-11-29-prod-screenshots/` and `testing/.runs/2026-11-20-prod/` on the owner's Mac (Dropbox), not in git.
- Spec 05: every required task done but 3.9. Spec 08: 1.1 to 1.3 and 1.5 done.

## Open

| Item | Waits on |
|---|---|
| Close spec 05, move 3.9 to a small spec | the owner: `docs/decisions/2026-11-20-01-spec-05-close-out.md` |
| Work-host name in five files and four commit messages | the owner's yes to rewriting public history and a force-push: `docs/decisions/2026-11-18-03-host-name-and-site-names.md` |
| 3.9, `small` on the pre-production host | the owner's go-ahead, and a route to that host |
| 08 1.4, the terminal guests get | a decision file: the controller's shell as built, or a separate one |
| 08 1.7, README on the LAN session clash | nothing |
| Review of spec 05 on the Board | a rewrite: it is stale at `3dcd265`; then the owner's sign-off. Findings not yet tasks: the ttyd password is visible in the process list, and the secrets are readable only by uid 1000 |

## Next action

Write the 1.4 decision and the 1.7 README note, mark 1.6 and 1.7, then rewrite the Board review of spec 05 at that commit and turn its findings into tasks.
