---
spec_id: 09-pre-production-host
status: DRAFT
closed_as: null
since: 2026-12-01
until: null
epic: testing
features: []
supersedes: []
superseded_by: null
depends_on: [08-lab-front-door]
anchors: []
---

# The lab on the pre-production host

The lab runs `small` in full on the shared pre-production host with today's code. Moved out of spec 05 (its task 3.9 and the third host of its R10) when spec 05 closed FORK-FORWARD on 2026-12-01. Decision: `docs/decisions/2026-11-20-01-spec-05-close-out.md`.

## Requirements

### R1. The third host

WHEN the operator runs `MOLECULE_ENV=small task workflow:full` on the pre-production host, THE lab SHALL pass infra, day0, day1 and destroy there, and leave the host's other work untouched (spec 05, R10 and NFR Isolation).

## What it waits on

- The owner's go-ahead: the host is shared, and its engine disk holds other work.
- A route: on 2026-11-19 the host's name did not resolve from the machine the agent ran on, so the run is the owner's or needs a route the owner names.
- Spec 08 first, at the owner's word of 2026-11-19.

What already ran there, on 2026-11-10 and 2026-11-11 under root Podman: `dms` infra, day0 converge and day0 verify; not day1, not `small`, and not today's code.

## Tasks

- [ ] 1.1 The controller reads the lab key and the secrets inventory whatever the uid of the host user that ran `task setup` (root under root Podman included). Today `.secrets/` is 0700 and owned by the host user, the controller's `ansible` is uid 1000, and its inventory points at the mounted files, so by the code infra verify fails for any other uid. Review of 2026-11-20, finding F2 (HIGH): give the controller its own copies and list them in its `ansible.cfg`
  - Requirements: R1; spec 05 R6, R10
  - Verification: infra verify passes with the secrets owned by a uid other than 1000; record under `docs/history/`
- [ ] 1.2 `MOLECULE_ENV=small task workflow:full` passes on the pre-production host (spec 05, 3.9)
  - Requirements: R1
  - Depends: 1.1, 08 task 2.1
  - A separate Podman service whose storage is not the host's default store (spec 05, 3.10); check free disk first. It will need `podman` as the build command and probably `LAB_RUNNER_ARGS='--security-opt label=disable'` (`docs/history/verification-2026-11-18-lab-on-podman.md`). Facts to take with the run: `docs/history/research-2026-11-18-lab-hosts.md`, How to take them
  - Verification: a record under `docs/history/` with the host's facts and the run, no work-host name in it, and the hosts list in `testing/README.md` updated

## Log

- 2026-12-01: Created DRAFT from spec 05's 3.9 on the owner's "Yes, close it". 1.1 added from the review of 2026-11-20, because 1.2 cannot pass under root Podman without it. If spec 10 is ready to start while this still waits, renumber this one behind it, as a DRAFT may not sit ahead of an ACTIVE spec.
