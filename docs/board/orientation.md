# Board orientation

The Board's "Where we are" panel, read by `docs/board/seed.py`. Redraw it when a spec closes, the direction changes or a big decision lands.

## Here

The lab runs and checks itself on all four topologies. `prod`, the largest, ran end to end on 2026-11-18 on a second Mac with its own container engine: eleven containers, a two-peer indexer cluster and a two-member search head cluster formed in one lab, day1, and a clean teardown. It took 35 GB of engine disk and about 6.5 GiB of memory with no data. The work Mac's shared disk filled during earlier attempts, so no Splunk installs run there.

- **Spec 05, the virtual lab as built: CLOSED (FORK-FORWARD, 2026-12-01).** Its one leftover, `small` on the pre-production host, is the DRAFT spec 09. The "Review of spec 05" tab is older than the close and was not signed off; a newer review's findings are tasks in specs 08 and 09.
- **Spec 08, the front door: ACTIVE.** `prod` was shown behind it on the LAN and through the tunnel, with you signed in to the terminal, two Splunk nodes and Gitea. Open: which terminal guests get, the README, and the review's findings (2.1, a password visible in the process list, first).
- **Upstream merged.** `upstream/master` (`750c071`) is merged into the lab branch, now `main` and the fork's default branch. Upstream changed nothing under `testing/`, so the Taskfile entry point and the controller-first design are unchanged.
- **2026-11-18.** `small`, `dev` and `dms` pass full workflows on the work Mac, and every stage's check was shown to fail on its fault. `prod` passes its full workflow on a second Mac; that run found two faults, both fixed (the AlmaLinux image had no `ps`, which Splunk's command line needs; a synced checkout lost the lab key's file mode). On 2026-11-19 `small` passed end to end on a throwaway Linux VM on the homelab's `pve-02` (3.1, 3.2). Records: `docs/history/verification-2026-11-18-*.md`; the day's decisions: `docs/decisions/2026-11-18-02-lab-behaviour-changes.md`.
- **Spec 09, the pre-production host: DRAFT.** It waits for spec 08, your go-ahead and a route.
- **Spec 10, day 2 operations: DRAFT.** Its dependency, spec 05, is closed; it comes after spec 08.

## Goals

| Goal | Where it stands | Next |
| --- | --- | --- |
| **A virtual lab, not just a test runner**: log into a controller and operate a Splunk estate as in production | The controller works with no flags and runs the runner's Ansible; all four topologies have full recorded runs, and every stage's check was shown to fail on its fault; `prod` forms a two-peer indexer cluster and a two-member search head cluster, with a Git server that holds its app repositories | Spec 08's open tasks; then spec 10 |
| **Stay current with upstream without its bash-first harness** | Upstream role merged and run in the lab on all four topologies, its cluster tasks included; the Taskfile design kept; `run-tests.sh` only forwards to `task`; the lint hook, which crashed upstream too, works again | Exercise the role's app deployment from the Git server (spec 10) |
| **Run it on real lab hosts** | `dms` ran on the pre-production host under root Podman. For a shared host: ports bind to loopback, the Git server refuses sign-up, the controller has no Docker socket, SSH takes keys only, a lab can be named so several share one engine, lab names that already resolve are refused, images use names Podman resolves, and day0 checks free disk first. `small` ran end to end on a Linux Docker VM on `pve-02`, natively, in 4 min 23 s | The pre-production host (spec 09) |
| **Teach Molecule** | The "Learn Molecule through the lab" tab in this doc | Lesson 1 in progress |

## Roadmap

```mermaid
flowchart LR
  A["Harness merged upstream<br/>PR #252 (2026-03-20)"] --> B["Virtual lab refactor<br/>Taskfile entry, controller ansible.cfg<br/>(2026-03-30)"]
  B --> C["Spec 05: lab as built<br/>reconstructed, reviewed, upstream merged<br/>(2026-11-02)"]
  C --> D["Spec 05: first runs<br/>pre-production host, dms topology<br/>(2026-11-10)"]
  D --> E["Spec 05: isolation, clusters, git server<br/>multi-node runs, the pve2 VM<br/>(closed 2026-12-01)"]
  E --> G["Spec 08: front door"]:::here
  G --> H["Spec 09: pre-production host"]
  G --> F["Spec 10: day 2 operations"]
  classDef here fill:#e7eefb,stroke:#1f5fd1,stroke-width:2px
```

## Why

The fork exists to turn the upstream role's Molecule harness into a virtual lab: a controller you log into and drive like production, with Molecule only building and tearing down the estate. The harness merged upstream in March and was refactored back to that intent on `feature/virtual-lab`, but had no run on record until November 2026. Spec 05 writes down what was built and collects that evidence before new features: by 2026-11-18 every topology has a recorded full run.

## Next

- **Needs you:** two questions (the Needs you panel above, `docs/decisions/2026-11-18-03-host-name-and-site-names.md`) and the sign-off on the review (the "Review of spec 05" tab).
- **Done since the last redraw:** the facts of each lab host are recorded, and `small` passed end to end on a Linux Docker VM on `pve-02` (3.1, 3.2). The front door the owner's other labs use moved to its own DRAFT spec, 08, so spec 05 can close without it.
- **Then:** spec 08's open tasks (2.1 first); then the pre-production host (spec 09) or day 2 operations (spec 10), whichever you can open first.
- **After spec 05:** spec 08, the lab's front door; spec 10, day 2 operations, which can now use the Git server's repositories.
