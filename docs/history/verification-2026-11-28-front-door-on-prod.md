# Verification: the front door on `prod`, LAN path, and two faults it found

- **Dates:** 2026-11-20 (build and LAN checks) and 2026-11-28 (recovery of the VM, second fault, re-checks).
- **Code:** `2d74d18` (`main`) cloned from GitHub, plus the two fixes below, committed with this record.
- **Host:** a throwaway dev VM on the homelab's `pve-02`: Ubuntu 24.04, Docker 29.1.3, 8 cores, 14 GiB configured, 80 GB disk, made with the owner's go-ahead. Raw logs: `testing/.runs/2026-11-20-prod/` on the VM (not committed).
- **Second machine:** a Mac on the same LAN with nothing of the lab installed; `curl` only. A browser through the tunnel needs the owner's Access sign-in and was not done.
- **Topology:** `MOLECULE_ENV=prod`, `LAB_BIND_ADDRESS=0.0.0.0`, `LAB_DOMAIN` set.

## Build

```bash
task setup && MOLECULE_ENV=prod task workflow:quick && MOLECULE_ENV=prod task lab:open
```

All exit 0. `task setup` plus `workflow:quick` took 12 min 37 s with nothing emulated (21:18:53 to 21:31:30 UTC). day0 verify: "splunkapp-prod01, splunkapp-prod02 are Up peers of splunk-master" and "splunkshc-prod01, splunkshc-prod02 are Up members of the search head cluster". `lab:open`: 11 services on LAN ports 8100 to 8110, and `cloudflared` registered 4 tunnel connections.

## LAN checks from the second machine (signed in as `ansible`)

| Check | Result |
|---|---|
| Homepage `:8100` | 401 unsigned, 200 signed in |
| Terminal `:8101/ttyd/`, websocket `/ttyd/ws` | 200; `101 Switching Protocols` |
| Each Splunk Web, `:8103` to `:8110` | 303 to `/en-US/` on the same port |
| Splunk sign-in through Caddy on `splunk-master` and both search head cluster members | `{"status":0}`, launcher 200 |
| Gitea `:8102`: sign-in as the owner, owner page | 303 to `/` on the same port; the six app repositories listed |
| Gitea clone URLs on a repository page | HTTP clone URL uses the visitor's address and port (no `ROOT_URL` change needed); the SSH clone URL reads `git@localhost:…`, and SSH is not on the front door |
| Every public name, unsigned | 302 to the Access sign-in (11 of 11) |

## Fault 1: the terminal link left the front door

The homepage links the terminal service's `/`. The controller's nginx answered `return 301 /ttyd/` with an absolute `Location: http://<host>:3000/ttyd/`, the controller's own port: on the LAN that bypasses Caddy's sign-in, and through the tunnel it points at port 3000 of the public name, which nothing serves. Fixed in `testing/docker-images/ansible-controller/Dockerfile` with `absolute_redirect off;`. After rebuilding the controller image and `task infra:setup`: `Location: /ttyd/`, the redirect stays on `:8101`, the websocket still upgrades.

## Fault 2: service ports never asked for the password

Unsigned, every service port (`:8101` up) answered `503 Service Unavailable` with the text "… is not answering yet", while the homepage answered 401. The generated Caddyfile's unscoped `handle_errors` caught `basic_auth`'s own 401 as well as a dead upstream. A browser asks for a password only on a 401, and each LAN port is its own origin, so a visitor who signed in on the homepage and clicked any service got the 503 text and no prompt. The 2026-11-19 and 2026-11-20 checks passed only because `curl` sent the password up front. Fixed in `testing/front-door/render.py`: `handle_errors 502 503 504`. After `task lab:open`: every port answers 401 with `WWW-Authenticate` unsigned; signed in, the same results as the table above; with the Git server stopped, `:8102` shows "Git server is not answering yet …" with 503, and 200 again once it is started.

## The VM between the two days

Found 2026-11-28 unreachable. Proxmox's ballooning had shrunk the VM from 14 GiB to 5.6 GiB (its floor is a quarter of the configured size), below what `prod` takes at rest (6.0 to 6.6 GiB). The guest had 62 MiB free and 7.3 billion major page faults, the kernel logged out-of-memory reports, and on 2026-11-24 09:13 `systemd-networkd` timed out renewing the DHCP lease ("Could not set route: Connection timed out") and dropped `eth0`'s address. Recovery: balloon floor raised to the full 14 GiB (`qm set <vmid> --balloon 14336`), a reboot, then two containers (Caddy and the Git server) were running with no network attached and so no published ports; `docker network connect` restored them. After that: day0 verify passes with both clusters Up, the tunnel reconnects.

Lesson for a lab VM: give `prod` a balloon floor at least its resting memory, or it degrades silently once the host reclaims memory.

## Through the tunnel, after the owner's Access sign-in (2026-11-28)

In the desktop app's browser, with the owner's Access session:

| Check | Result |
|---|---|
| `https://splunk-home.<domain>/` | the homepage: topology `prod`, the terminal, the Git server and nine Splunk nodes; every link is a public `https://splunk-<service>.<domain>/` name |
| `https://splunk-terminal.<domain>/` | redirected to `/ttyd/` on the same name (fault 1's fix holds through the tunnel); ttyd answers 401 with `WWW-Authenticate: Basic realm="ttyd"`, its own password prompt |
| `https://splunk-git.<domain>/` | Gitea's home page |
| each of the eight Splunk Web names | redirected to `/en-US/account/login` on its own `https://` name; the Splunk sign-in page renders |

## The terminal in an embedded browser (2026-11-30 UTC)

The owner opened the terminal's public name in the desktop app's browser pane and got a blank page. The controller's nginx log shows three requests from that pane after the Access sign-in (03:19 UTC), each answered 401 and none carrying a user: the pane has no HTTP password box, so it shows the empty 401 body. The path itself works. In Edge on the same Mac the owner signed in through the tunnel as `ansible`: at 03:21 UTC the log shows `/ttyd/` 200 and `/ttyd/token` 200 for that user, and the controller has a `bash` running as `ansible` on `pts/0`, 3 seconds old. (An earlier try as `admin`, 03:20 UTC, was refused with 401.) `testing/README.md` now says to open the terminal in an ordinary browser.

## Splunk Web and Gitea, signed in through the tunnel (2026-11-30 UTC)

The owner, in an ordinary browser:

| Service | Evidence |
|---|---|
| `splunk-master` as `admin` | audit log: login attempt succeeded, 03:25:03; web log: `/en-US/app/launcher/home` 200, 03:25:04 |
| `splunkshc-prod01` as `admin`, with `splunk-master` still open | audit log: succeeded, 03:26:27; `/en-US/app/launcher/home` 200. After it, `splunk-master` still answered the page's background requests as `admin` with 200 (03:26:28, 03:26:43), and so did `splunkshc-prod01` (03:26:43): neither sign-in ended the other |
| Gitea as `test` | `last_login_unix` 03:25:52 in its database; dashboard `GET /` 200; 6 repositories |

## Sign-in help on the homepage (2026-11-30 UTC)

At the owner's request the homepage names the user and the password for each service, and where the operator reads the two passwords; it does not hold them. The VM's checkout was fast-forwarded to `272e9b5` and `task lab:open` re-run: the tunnel registered 4 connections, and the public homepage shows a sign-in line on all ten services and the "Signing in" section.

## Reaching the lab from a workstation (2026-11-30 UTC)

From the Mac, read-only. `ssh -N -L 18089:<splunkshc-prod01's address>:8089` to the lab host, then `https://127.0.0.1:18089` as `admin`: `server/info` answered (`splunkshc-prod01`, 9.4.2, search head cluster member) and `stats count by host` over `_internal` returned rows from both indexers and the search head. `DOCKER_HOST=ssh://<user>@<lab host> docker ps` listed the containers. 8089 itself is closed on the LAN. Seen on the way: that member reports the role `license_manager` because its `manager_uri` is the default `self`, as the topology intends (no licence file, so no node points at the licence manager: `hosts.yml` of `prod`). Each Splunk carries the 60-day download trial, installed 2026-11-20. The host's disk was 82% full (15 GB free).

## Pictures, member links, and the end of the VM (2026-11-30 UTC)

Signed in over SSH forwards to the Mac's own `localhost` (a script in a local Edge read the passwords itself). Nine pictures in `testing/.runs/2026-11-29-prod-screenshots/` (local, not committed) and the VM's raw logs in `testing/.runs/2026-11-20-prod/` (checksums equal to the VM's).

| Page | What it showed |
|---|---|
| Indexer Clustering on `splunk-master` | all data searchable, search and replication factor met, two peers Up with 291 buckets each |
| Search Head Clustering on `splunkshc-prod01` | `splunkshc-prod02` Captain, `splunkshc-prod01` Member, both Up; no link on the page names another node's address, so nothing for the front door to rewrite |
| Search on `splunkshc-prod01` | `index=_internal` over 15 minutes charted from both indexers and the search head |
| Terminal | ansible-core 2.21.6; ssh by name to the cluster manager, an indexer, a search head and the forwarder |

The search head's yellow health icon was an IOWait threshold, back to green at 04:03:33. The VM was then deleted at the owner's word; the list of dev VMs no longer has it. The Cloudflare tunnel, its names and the Access application remain, with nothing behind them.

## Not covered

- The search head cluster page through the tunnel (its markup was read over SSH, above). The other six Splunk Web names were opened to their sign-in page, not signed in to.
- Splunk Web sessions on the LAN path: with one cookie jar, signing in on `:8106` (`splunk-master`) removed the session on `:8109` (a search head); the two search head cluster members kept each other's. Splunk names its session cookie after the web port, `splunkd_8000` on every node, and cookies are scoped by host, not port. Seen with `curl`, not yet in a browser; through the tunnel each node has its own name.
