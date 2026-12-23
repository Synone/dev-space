# Phase 0 — Windows environment setup sheet (Stage A, Docker Desktop)

- **Version / date / author:** draft 0.2, 2026-12-23, Claude
- **Status:** **DRAFT. Not approved. Do not run anything in this document yet**, except the read-only checks in section 2 if the owner chooses.
- **Basis:** the owner chose Docker on 2026-12-23. Follows plan v0.3 §2.1 at commit `83f8247`, decision D24, and the plan changes in the [C-006 review](C-006-REVIEW.md) §5.
- **Replaces:** draft 0.1, a custom Ubuntu and Podman design kept in Git history at commit `b31903d`.
- **Untested:** Claude has not used the PC. The commands come from official documentation and have never been run on it. If a result differs from this sheet, stop.

## 1. What the setup does

It uses Docker Desktop to run a few small, separate containers. No Windows folder is shared with them, and no real project enters them.

| Who | Does what |
|---|---|
| Owner | Runs every command and signs in to Claude personally |
| Claude | Prepares scripts and reads redacted results. No Claude session runs on the PC in Stage A |
| ChatGPT | Reviews this sheet, the scripts and the evidence |

## 2. PC facts needed first

Run these in a normal PowerShell window, not as administrator. They change nothing. If `docker` is "not recognized", Docker is not installed. **If `wsl` offers to install itself, press Ctrl+C.**

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, BuildNumber, OSArchitecture
Get-CimInstance Win32_ComputerSystem | Select-Object @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB)}}, HypervisorPresent
Get-CimInstance Win32_Processor | Select-Object NumberOfLogicalProcessors, VirtualizationFirmwareEnabled
Get-Volume -DriveLetter C | Select-Object @{n='Free_GB';e={[math]::Round($_.SizeRemaining/1GB)}}
wsl --version
docker version --format '{{.Server.Platform.Name}} / Engine {{.Server.Version}}'
docker info --format '{{.OSType}} {{.Architecture}} cgroup v{{.CgroupVersion}} containers={{.Containers}}'
```

The two `docker` lines need Docker Desktop to be open. Do not share computer, user, container or project names.

| Fact | Needed | Owner's value |
|---|---|---|
| Windows | x64. Windows 10 22H2 (build 19045), or Windows 11 23H2 (build 22631) or later | Unknown |
| Memory | Docker requires 8 GB; 16 GB recommended (estimate) | Unknown |
| Free disk | 20 GB (estimate with margin) | Unknown |
| Virtualization | `HypervisorPresent` or `VirtualizationFirmwareEnabled` is True | Unknown |
| WSL | 2.1.5 or later | Unknown |
| Docker Desktop | Installed or not, and its version | **Not confirmed** |
| Existing containers | Number only. They would share the same Docker engine | Unknown |

## 3. What gets installed

| Item | Exact version | Source and check | Purpose |
|---|---|---|---|
| Docker Desktop, **only if missing** | 4.103.0 (15 December 2026), Engine 29.10.2 | [Docker release notes](https://docs.docker.com/desktop/release-notes/); SHA-256 `f4466956220afa71a3faaba6ee37b695dba9ec5e26f8e59081556f107dd9f81a` from Docker's [checksum file](https://desktop.docker.com/win/main/amd64/249122/checksums.txt) | Runs the containers |
| Node image, slim | 24.24.0-trixie-slim, 83 MB compressed | Docker official image, digest `sha256:b44e0a7ec392495ac86efbc9de372f1924e45c4921257ff8692af039930cd2bb` | Agent, broker and proxy containers |
| Node image, full | 24.24.0-trixie, 442 MB compressed | Docker official image, digest `sha256:66535e914b6d0423303e53d66b90cf7be93b2a7b2698ae898d3c41006074ba72` | Work container; expected to include Git |
| Claude Agent SDK | 0.3.352, includes Claude Code 2.1.352 | npm, `sha512-d6P/2pzTa4/RVYmyrPeWpa7fkroI2liXaSu48NxJlRDfC4NcCaU5rutWjGGYVRVSrwHkUukEsTehLwxA4pGF9A==` | Official Claude runtime |
| Its Linux program | 0.3.352, 320 MB | npm, `sha512-4sZOb2EB3hO+gFIhOHinJ2QpwdlwivA5XnTbGJycJeL8fDZxI+EmzWfc3D7Gb/CGhlvzbXCsc9apqBUigAaWWA==` | Official Claude program |
| @anthropic-ai/sdk | 1.25.0 | npm, `sha512-+PBRxK7amKUKyBpP32pyTOZlStogmvBf36RBeBK5osjWmpCupq9Z6FrdN+UiIR6+KdwbCR6196UWH9YOJAiuQQ==` | Required by the Agent SDK |
| @modelcontextprotocol/sdk | 1.32.3 | npm, `sha512-S6tReHTa9RR8WYYnofFPnLG4nqKWAQV6Oso4565HRMaPf0UwwMnfjM1SM+7wwVWhnleXTxuf0C1C6CAqUjE90w==` | Required by the Agent SDK |
| zod | 4.6.7 | npm, `sha512-g8W2D2kU6a8untc053fX1uVBKzM7yqAxW/3zwk83+6RyF2+SKOuV+c0wBDhUwzV1PaGapmZH+rmcUzPf+3CGwg==` | Checks tool inputs |

- **If Docker Desktop is already installed, keep it.** Report its version first. This sheet is then updated, because an upgrade would affect the owner's other containers.
- The npm packages bring in about 100 smaller ones. None declared an install script in the metadata resolved on 2026-12-23. A lockfile with every version and hash will be reviewed with the Stage A scripts, and installation uses `npm ci --ignore-scripts` during the image build.
- **Licence:** Docker Desktop is free for personal use and for businesses with fewer than 250 employees and less than $10 million in annual revenue. The owner confirms this applies.

Not installed: a separate Ubuntu, Podman, Node or Claude Code on Windows, an API key, a GitHub login or any DevSpace product code.

## 4. Changes to Windows

| Change | Administrator | Effect | Undo |
|---|---|---|---|
| Turn on or update WSL, only if needed | **Yes**, and usually a restart | Shared by all WSL users on the PC | Separate decision |
| Install Docker Desktop for this user, only if missing | No, except for WSL above | New app and its own WSL environment | Windows Settings > Apps |
| Folder `C:\DevSpace-P0` | No | Holds the installer and the reviewed scripts | Delete |

No open port, firewall rule or global `.wslconfig` change is planned.

## 5. How the parts are kept apart

| Container | Holds | Network | Must never have |
|---|---|---|---|
| **Agent** | Official Claude program and **the login**, in a volume mounted only here | Internal, with the proxy as its only exit | Project files, Docker control |
| **Proxy** | Allowlist and log | Internal plus internet | Login, project files |
| **Broker** | Rules that check each tool request, audit log | None | Login, Docker control |
| **Work** | Synthetic test code and commands | None | Login, broker records, Docker control |

- The agent reaches the broker, and the broker reaches the work container, only through small dedicated socket volumes. The agent and work containers share nothing directly.
- **Proxy allowlist:** `api.anthropic.com` and `platform.claude.com`, port 443. Anything else is refused and logged.
- The internal network uses Docker's `isolated` gateway mode. A normal internal network still lets containers reach some services on the Docker host.
- Every container: a different non-root user, read-only system, all capabilities dropped, `no-new-privileges`, and limits on memory and processes. Writable work space is a size-limited temporary file system.
- No container gets a Windows folder, the Docker socket, privileged mode or a published port. The owner starts and stops them from PowerShell.
- Agent settings: automatic memory, updates, telemetry and Claude.ai connectors off. No `ANTHROPIC_*` variable is allowed.

These are design intentions. V04a must prove them before any sign-in.

### What Docker Desktop gives up compared with draft 0.1

| Point | Effect |
|---|---|
| One Docker engine runs every container | A break-out from the work container could reach the Claude login. Draft 0.1 had separate accounts as an extra barrier |
| Docker manages its own Linux environment | We cannot turn off its connection to Windows drives, as draft 0.1 did. Docker says containers see only files explicitly shared with them. Its documentation does not promise the same after a break-out, so we assume Windows files could be reached |
| Docker's stronger Enhanced Container Isolation | Needs a paid Docker Business subscription, so it is not used |

**Limit on this choice:** synthetic projects only. Before DevSpace handles a real project, the owner decides again using the Phase 0 evidence.

## 6. Setup steps

**Run only after the owner approves this sheet and separately authorizes Stage A.** Report each checkpoint before continuing.

### Step 1 — WSL
Skip if WSL is 2.1.5 or later. If WSL is missing, run in PowerShell **as administrator**, then restart:
```powershell
wsl --install --no-distribution
```
If WSL is older, stop: `wsl --update` affects every existing distribution and is agreed first.

**Checkpoint 1:** `wsl --version` reports 2.1.5 or later.

### Step 2 — Docker Desktop
Skip if it is already installed. In normal PowerShell:
```powershell
New-Item -ItemType Directory C:\DevSpace-P0
Invoke-WebRequest 'https://desktop.docker.com/win/main/amd64/249122/Docker%20Desktop%20Installer.exe' -OutFile C:\DevSpace-P0\DockerInstaller.exe
(Get-FileHash C:\DevSpace-P0\DockerInstaller.exe -Algorithm SHA256).Hash -eq 'f4466956220afa71a3faaba6ee37b695dba9ec5e26f8e59081556f107dd9f81a'
```
**Checkpoint 2:** the last line prints `True`. Otherwise delete the file and stop. Then:
```powershell
& C:\DevSpace-P0\DockerInstaller.exe install --user
```
Open Docker Desktop and accept the licence if it applies. A Docker account should not be needed; if it insists on one, stop and report.

### Step 3 — Docker settings
In Docker Desktop > Settings, check these. If Docker was already in use, report differences instead of changing them.

| Setting | Value |
|---|---|
| Use the WSL 2 based engine | On |
| WSL integration with other distributions | Off |
| Expose daemon on tcp://localhost:2375 without TLS (if shown) | Off |
| Kubernetes | Off |
| Send usage statistics | Off (optional) |

Do not update Docker Desktop during Stage A.

### Step 4 — Images and a harmless check
```powershell
docker version --format '{{.Server.Platform.Name}} / Engine {{.Server.Version}}'
docker info --format '{{.OSType}} {{.Architecture}} cgroup v{{.CgroupVersion}}'
docker pull node@sha256:b44e0a7ec392495ac86efbc9de372f1924e45c4921257ff8692af039930cd2bb
docker pull node@sha256:66535e914b6d0423303e53d66b90cf7be93b2a7b2698ae898d3c41006074ba72
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges --user 10003:10003 --pids-limit 64 --memory 256m node@sha256:66535e914b6d0423303e53d66b90cf7be93b2a7b2698ae898d3c41006074ba72 sh -c 'node --version; git --version; id -u'
```
**Checkpoint 3:** `linux`, `x86_64` and `cgroup v2` appear, and the last command prints `v24.24.0`, a Git version and `10003`.

**Stop here.** The environment is ready, and there is no Claude login in it.

## 7. Then Stage A, in this order

1. Claude writes the scripts, lockfile and container definitions in a separate throwaway public repository, which the owner creates or approves. ChatGPT reviews an exact commit. The owner downloads and runs only that commit.
2. **V04a:** containment with fake secrets and no login. Includes checking each container's real mounts, user, network and privileges, and trying to reach a fake login file from the work and broker containers.
3. The owner checks the usage and billing pages.
4. **V01:** the owner signs in inside the agent container with the official `claude auth login`, opens the link in the Windows browser and pastes back any code requested. The one-year `setup-token` is not used. Then come the funding checks.
5. **V04b:** repeat containment through the live Claude process.
6. **V01-7:** one small optional coding task. Then stop and report.

## 8. Expected use

| Resource | Estimate |
|---|---|
| Download | About 1 GB, plus the Docker installer if needed |
| Disk | Under 10 GB; keep 20 GB free |
| Memory | Up to about 5 GB: 2 GB each for the agent and work containers, 256 MB each for the proxy and broker, plus Docker |
| Ports open to Windows or the local network | None |
| Claude allowance | At most 17 short runs: 6 for V01, 10 for V04b, 1 for V01-7. Smallest model the plan funds. The share of the Pro limit is unknown |
| Money | None. Any charge or usage-credit use stops the work |

Live runs go in batches of at most three, and the owner checks usage after each batch.

## 9. Undo

1. Inside the agent container, sign out with `claude auth logout`.
2. Save the redacted evidence.
3. Remove only the Phase 0 containers, networks and volumes. The scripts use the project name `devspace-p0`:
```powershell
docker compose -p devspace-p0 down --volumes
```
4. Remove the Phase 0 images listed in the evidence, then delete `C:\DevSpace-P0`.
5. Do not use `docker system prune`, which also affects other projects.
6. Uninstalling Docker Desktop is optional and only for a copy installed for Phase 0. It destroys **all** Docker containers, images and volumes on the PC.

## 10. Main risks

| Risk | Handling |
|---|---|
| A break-out from a container (section 5) | Synthetic data only, and several restrictions per container. V04a tests known paths but cannot prove there is no flaw. Fallback: a dedicated virtual machine, or draft 0.1 |
| The official Claude process necessarily holds the login | It gets no project files and no built-in tools |
| Anyone who controls Docker under the owner's Windows account can read the login volume | No Docker control inside containers, and no Claude session on the PC in Stage A |
| The owner's existing containers share the engine | Separate project name, networks and volumes. Existing containers are never touched. Stop them during tests if practical |
| A stale API key causes a charge | Empty environment, preflight check, credits off |

## 11. Owner approval

- [ ] PC facts in section 2 supplied, and the sheet updated for them
- [ ] ChatGPT has reviewed this sheet
- [ ] Docker Desktop's free licence applies to my use
- [ ] Usage credits are off in [Claude usage settings](https://claude.ai/settings/usage)
- [ ] I accept the personal-use reading of Anthropic's policy, or Anthropic has clarified it
- [ ] I approve this setup sheet at commit `________`
- [ ] **Separately:** I authorize Phase 0 Stage A using plan commit `________` and setup sheet commit `________`

**Sources, read 2026-12-23:** Docker [Windows install](https://docs.docker.com/desktop/setup/install/windows-install/), [Windows permissions](https://docs.docker.com/desktop/setup/install/windows-permission-requirements/), [platform FAQ](https://docs.docker.com/faqs/platform/), [settings](https://docs.docker.com/desktop/settings-and-maintenance/settings/), [WSL](https://docs.docker.com/desktop/features/wsl/), [Enhanced Container Isolation](https://docs.docker.com/desktop/enterprise/hardened-desktop/enhanced-container-isolation/) and its [limitations](https://docs.docker.com/desktop/enterprise/hardened-desktop/enhanced-container-isolation/limitations/), [network gateway modes](https://docs.docker.com/engine/network/port-publishing/), [licence](https://docs.docker.com/subscription/desktop-license/), [uninstall](https://docs.docker.com/desktop/uninstall/); Claude Code [network](https://code.claude.com/docs/en/network-config) and [authentication](https://code.claude.com/docs/en/authentication).
