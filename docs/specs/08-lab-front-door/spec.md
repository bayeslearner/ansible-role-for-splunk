---
spec_id: 08-lab-front-door
status: ACTIVE
closed_as: null
since: 2026-11-18
until: null
epic: testing
features: [lab-front-door]
supersedes: []
superseded_by: null
depends_on: []
anchors: []
---

# Lab front door

People other than the lab's operator open a kept lab in a browser: after sign-in, with nothing installed, a homepage and one URL each for the web terminal, every Splunk Web and the Git server. Moved out of spec 05 (its group 7 and R11) on 2026-11-18 at the owner's request, before any of it was built. Decision: `docs/decisions/2026-11-18-04-front-door.md`.

## Requirements

### R1. Front door
WHEN the operator shares a lab, THE lab SHALL give each visitor, after sign-in and with nothing installed, a homepage URL and one URL each for the web terminal, every Splunk Web in the topology and the Git server, using the front door of the owner's other teaching labs (Caddy by host name, a static homepage, optionally the lab's own Cloudflare tunnel and Access application).

### Non-Functional
- **Copy, do not design:** the parts, their configuration and the README recipe follow the owner's n8n learning lab (`work-n8n-devenvs/learning-lab`), which shares them with his Cribl lab. A difference from that source is stated and justified where it is made.
- **Tests stay private:** no test target depends on, starts or publishes a front door.
- **No work host facts:** recipes for a shared work host are written generically; host names, networks and users stay out of this public repository.

### Out Of Scope
- Single sign-on against an organisation's identity provider (an owner decision; the LAN path gets a password).
- A terminal per visitor.

## Design

The parts are copied from the owner's n8n learning lab (`work-n8n-devenvs/learning-lab`), which shares them with his Cribl lab: Caddy routing by Host name, a static homepage, a web terminal, and optionally the lab's own `cloudflared` with one tunnel rule to `caddy:80` behind a Cloudflare Access application. What this design decides is when the lab has them, and what a shared lab exposes. Decision: `docs/decisions/2026-11-18-04-front-door.md`.

### When the lab has a front door

Sharing is a separate act on a kept lab, never a side effect of building or testing one.

| Action | Front door | Why |
|---|---|---|
| `workflow:full`, `infra:test`, `dayN:test` | never | a test run destroys its lab at the end; publishing it would expose a lab nobody is there to use, and a test must not depend on Cloudflare or Caddy |
| `workflow:quick`, `infra:setup` + `day0:*` | not started | a kept lab is private to its operator until shared |
| `task lab:open` (new) | started, or refreshed | the operator shares a kept lab. Needs the lab's network and controller (infra done); refuses otherwise and names the target to run. Re-running it after day0, day1 or a topology change regenerates the Caddyfile and homepage and reloads Caddy, so the order of `lab:open` and `day0` does not matter |
| `task lab:close` (new) | removed | stops sharing; the nodes, controller and data stay |
| `infra:destroy`, `task reset` | removed | the front door's containers sit on the lab network and carry the lab prefix, so both already remove them; `infra:destroy` calls `lab:close` first so the tunnel is gone before the nodes |

`LAB_NAME` gives each lab its own front door (`<prefix>caddy`, `<prefix>cloudflared`), and `LAB_PORT_OFFSET` moves its LAN ports, so two shared labs on one engine do not collide.

### What `lab:open` does

1. Reads the topology's inventory (the same files infra reads) and writes, under `.build/front-door/<lab>/`, a Caddyfile with one site block per service and a homepage listing the topology, each node with its role, and one link per service. Services: the homepage, the terminal, each host in a group that runs Splunk Web (search heads, the cluster manager, the deployment server, the monitoring console, standalone nodes) on its port 8000, and the Git server when the topology has one.
2. Starts `<prefix>caddy` on the lab network. Each service gets a public name `<lab>-<service>.<LAB_DOMAIN>` and a LAN port from a block of ports above the lab's other ones, bound to `LAB_BIND_ADDRESS`; the homepage picks public or LAN links by the address it was opened from, as the learning lab's does.
3. Starts `<prefix>cloudflared` only when `.secrets/` holds this lab's tunnel token. Without one, the front door is LAN only.
4. Answers a service that is not up yet (a search head before day0) with a page that names the stage to run, through Caddy's error handling, instead of a bare 502.

The tunnel, its names and the Access application are created once per shared lab in the operator's Cloudflare account. On the owner's homelab that is lab work for its manager session; this repository carries only the container, the token's place in `.secrets/` and a README recipe.

### Who signs in, and to what

| Where the lab runs | Reached by | Sign-in in front of the lab |
|---|---|---|
| The owner's homelab, guests outside | the tunnel | Cloudflare Access, the people the operator names |
| A shared host, a team on its network | LAN ports | none from the copied pattern, which trusts its LAN. Caddy basic auth with a password in `.secrets/` is the minimum here; the organisation's single sign-on is an owner decision, not part of the copy |
| The operator's own machine | `localhost` | none |

Behind the sign-in, Splunk Web and Gitea keep their own logins; the terminal keeps its basic auth.

### What a shared lab exposes

The web terminal is a shell as `ansible` on the controller, and `ansible` has passwordless sudo in a privileged container (spec 05, design, Security). Whoever is admitted to the terminal is root on the lab and can reach the host's devices. The learning lab's terminal is an unprivileged user on an internal network; this lab's cannot be without giving up what it is for, running the role from the controller. So:

- a shared lab runs on a host that holds nothing else: a throwaway VM (on the owner's homelab, a dev VM on `pve-02`), never an engine shared with other work;
- the Access policy, or the LAN password, admits only people trusted with that VM.

Task 1.4 decides whether guests get the controller's shell or a separate one, after the rest works.

## Tasks

- [x] 1.1 `task lab:open` and `task lab:close`, as the Design section says: open refuses without infra, writes the Caddyfile and homepage from the inventory under `.build/front-door/<lab>/`, starts or reloads `<prefix>caddy`, and is safe to rerun after day0 or day1; close removes the front door and nothing else; `infra:destroy` calls close first. No test target starts a front door
  - Requirements: R1
  - 2026-11-19: built and shown on the LAN path with a `small` lab's infra (`docs/history/verification-2026-11-19-front-door-lan.md`). `testing/front-door/render.py` writes the Caddyfile, homepage and port list; Caddy listens on LAN ports from 8100 plus `LAB_PORT_OFFSET`.
- [x] 1.2 The homepage: the topology, each node with its role, one link per service, public or LAN links by the address it was opened from; a service that is not up yet answers with a page naming the stage to run
  - Requirements: R1
  - 2026-11-19: shown on the LAN path, same record. Every Splunk Enterprise node gets a link, indexers included, so a visitor sees the whole cluster; the public links are written but not yet opened (1.3, 1.6).
- [x] 1.3 `<prefix>cloudflared`, started by `lab:open` only when `.secrets/` holds this lab's tunnel token; README recipe for the tunnel, its names and the Access application in the operator's Cloudflare account
  - Requirements: R1
  - 2026-11-19: the tunnel `splunk-lab`, its Access application over eleven names and their CNAMEs were created by this session through the Cloudflare API, on the owner's word; `lab:open` with `LAB_DOMAIN` started `cloudflared` on the pve-02 VM and every public name answered with the Access sign-in (`docs/history/verification-2026-11-19-front-door-on-a-linux-vm.md`). Recipe: `testing/README.md`, Sharing a lab.
- [ ] 1.4 Sign-in on the LAN path (Caddy basic auth, password generated into `.secrets/` by `setup:secrets`), and the terminal guests get: the controller's shell, which is root on the lab, or a separate one. A shared lab runs only on a host that holds nothing else
  - Requirements: R1
  - 2026-11-19, LAN half: the sign-in is user `ansible` with the lab's existing password (`.secrets/ansible_password`), not a new one, because ttyd checks that same pair: one sign-in passes both, and Caddy strips the header before Splunk Web and Gitea. So guests get the controller's shell for now; whether they get a separate one is still open.
- [x] 1.5 Splunk Web (sign-in, and the search head cluster's links between members), Gitea and the terminal work behind Cloudflare then Caddy; record the settings each needed (Splunk's `tools.proxy` and `root_endpoint` or none, Gitea's `ROOT_URL`, cookie attributes)
  - Requirements: R1
  - 2026-11-19, `small` half: Splunk Web needed no setting behind Caddy (redirects follow the Host header; sign-in and the launcher work), and the terminal's websocket upgrades through it. Open: the search head cluster's links and Gitea, on `prod`.
  - 2026-11-30: through the tunnel the owner signed in to the terminal, `splunk-master`, `splunkshc-prod01` and Gitea with no extra setting, the two Splunk sessions live side by side (`docs/history/verification-2026-11-28-front-door-on-prod.md`). The search head cluster and indexer cluster pages carry no link to another node (read over an SSH forward, not the tunnel). Settings needed: none for Splunk or Gitea; cookies need nothing through the tunnel, where each node has its own name, and clash on the LAN path (one host, many ports).
- [ ] 1.6 From a second machine with nothing installed: after sign-in, the homepage, the terminal, every Splunk Web and the Git server open by their URLs; once through the tunnel on the pve2 VM, once on the LAN without a tunnel. Record in `docs/history/`
  - Requirements: R1
  - Depends: 1.1–1.5
- [ ] 1.7 `testing/README.md` section and the `lab-front-door` row of the feature matrix brought up to what 1.6 showed
  - Requirements: R1

- [ ] 2. Findings of the review of 2026-11-20 (at `2d74d18`), adopted when spec 05 closed
  - [ ] 2.1 F1 (HIGH): no lab secret is readable from the host's process list. ttyd holds `ansible:<password>` on its command line for as long as it runs, and that password is root on the lab: move the check to nginx (`auth_basic_user_file`) and start ttyd without `-c`; give `caddy hash-password` the password on stdin and `cloudflared` its token from a file. The Gitea and Splunk calls that pass a password on argv: fix, or record as transient
  - [ ] 2.2 F4: a running lab is the authority for its topology; `lab:open`, `day0:*`, `day1:*` and `infra:destroy` fail when `MOLECULE_ENV` is set and differs
  - [ ] 2.3 F5: `lab:open` probes the whole block of ports it will publish before it removes a running front door; the README states how far apart two offsets must be, and "so two shared labs on one engine do not collide" above is corrected
  - [ ] 2.4 F6: `LAB_NAME=splunk` is refused, since it shares the unnamed lab's front door, token and names
  - [ ] 2.5 F7: `infra:test` closes the front door and refuses to start over a kept lab; the README says it begins by destroying
  - [ ]* 2.6 F8: prepare restarts ttyd when its password changed
  - [ ]* 2.7 F9: a missing `id_rsa.pub` is recreated
  - [ ]* 2.8 F10: the tunnel starts only with both a token and `LAB_DOMAIN`
  - [ ]* 2.9 F11: `diag:terminal` and `lab:ports` probe `LAB_BIND_ADDRESS`
  - [ ]* 2.10 F12: paths with a space or parenthesis work
  - [ ]* 2.11 F13: infra create can rerun from `runner:shell` on a live lab
  - [ ]* 2.12 F14: `lab:close` or `reset` removes `.build/front-door/<lab>/`, and its files belong to the operator
  - [ ]* 2.13 The review's doc-against-code disagreements, about a dozen, corrected in the docs that can still change
  - F3 (the terminal card's redirect) was fixed in `7aaf1ed`; F2 is `09-pre-production-host` 1.1. The findings are from reading code; none but F3 has been reproduced.

## Log
- 2026-11-18: Created DRAFT from spec 05's group 7, R11 and design section, moved whole at the owner's request. Numbered 08 so it runs before the DRAFT `10-day-2-operations`; the owner may reorder. Depends on 05 closing.
- 2026-11-19: Set ACTIVE ahead of spec 05's task 3.9 at the owner's word: access comes before the lab is deployed to the pre-production host. `depends_on: [05]` removed; 3.9 now waits on this spec. 1.1 and 1.2 done and the LAN sign-in of 1.4 built, shown with a `small` lab's infra on the work Mac (`docs/history/verification-2026-11-19-front-door-lan.md`). Next: 1.5 and 1.6 on a pve-02 VM with Splunk installed, and the tunnel (1.3), whose Cloudflare tunnel and Access application are lab work for the homelab's manager session.
- 2026-11-19: on a pve-02 VM with `small` built, the LAN front door worked from the work Mac (homepage, terminal and its websocket, Splunk sign-in on both nodes through Caddy). The tunnel and Access application were created by this session, not by the homelab's manager session, on the owner's word; `lab:open` connected it and every public name sits behind Access (`docs/history/verification-2026-11-19-front-door-on-a-linux-vm.md`). README section added (1.7, in part).
- 2026-11-20 and 2026-11-28: `prod` behind the front door on a pve-02 VM (`docs/history/verification-2026-11-28-front-door-on-prod.md`). Gitea needed no setting behind Caddy; Splunk sign-in works on the cluster manager and both search head cluster members. Two faults found and fixed: the terminal's redirect named the controller's own port (nginx `absolute_redirect off`), and every service port answered 503 instead of 401, so a browser never asked for the password (`handle_errors 502 503 504`). Still open: the tunnel half after the Access sign-in (1.5, 1.6), and Splunk session cookies clashing between nodes on the LAN path.
- 2026-11-30: the owner signed in through the tunnel to the terminal, two Splunk nodes and Gitea; 1.5 done. 1.6's checks are recorded; it is marked when 1.4 is decided, since it depends on it. The homepage now says how to sign in (1.2). The VM was deleted at the owner's word after pictures and logs were copied. Open: 1.4 (which terminal guests get), 1.7 (README on the LAN cookie clash).
- 2026-12-01: Group 2 adopted from the review of 2026-11-20 as spec 05 closed, because findings live in the ACTIVE spec. 2.1 comes before any run on a shared host.
