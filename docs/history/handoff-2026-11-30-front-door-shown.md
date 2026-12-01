# Handoff: the front door shown on `prod`, 2026-11-30

Supersedes the "Open" and "Next action" parts of `handoff-2026-11-18-spec-05-after-the-lab-runs.md`; its "Do not repeat" list still holds.

## State on `main`

- `prod` ran behind the front door on the LAN path and through the tunnel, with the owner signed in to the terminal, two Splunk nodes and Gitea: `verification-2026-11-28-front-door-on-prod.md`. No lab VM is running. Pictures and raw logs: `testing/.runs/2026-11-29-prod-screenshots/` and `testing/.runs/2026-11-20-prod/` on the owner's Mac (Dropbox), not in git.
- Spec 05: closed FORK-FORWARD on 2026-12-01. Spec 08: 1.1 to 1.3 and 1.5 done.

## Open

| Item | Waits on |
|---|---|
| Work-host name in five files and four commit messages | the owner's yes to rewriting public history and a force-push: `docs/decisions/2026-11-18-03-host-name-and-site-names.md` |
| Spec 09 (was 3.9), `small` on the pre-production host | the owner's go-ahead, and a route to that host |
| 08 1.4, the terminal guests get | a decision file: the controller's shell as built, or a separate one |
| 08 1.7, README on the LAN session clash | nothing |
| 08 group 2, the review's findings; 2.1 (a password visible in the process list) first | nothing to write; a lab run to verify, on an engine that is not shared |
| Board doc: the timeline picture and the Steering, Spec 05, Spec 08 and Worknotes tabs, and the HTML Board, were not redrawn at the close | a full reseed (`CLAUDE.md`, The board) |

## Next action

Fix 08 task 2.1, then write the 1.4 decision and the 1.7 README note. Verifying 2.1 needs a new throwaway VM, with the owner's go-ahead.
