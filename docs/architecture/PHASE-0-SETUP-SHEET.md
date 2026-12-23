# Phase 0 — Windows environment setup sheet (Stage A)

- **Version / date / author:** draft 0.1, 2026-12-23, Claude
- **Status:** **DRAFT. Not approved. Do not run anything in this document yet**, except the read-only checks in section 2 if the owner chooses.
- **Basis:** plan v0.3 §2.1 at commit `83f8247`, decision D24 and the [C-006 review](C-006-REVIEW.md)
- **Untested:** Claude has no access to the PC. The commands come from official documentation and package listings and have never been run on it. If a result differs from this sheet, stop.

## 1. What the setup does

It adds one disposable Linux environment, `devspace-p0`, to Windows. Windows drives are not mounted in it, and no real project enters it. Removing it deletes everything inside.

| Who | Does what |
|---|---|
| Owner | Runs every command, restarts Windows if needed, signs in to Claude personally |
| Claude | Prepares scripts and reads redacted results. No Claude session runs on the PC in Stage A |
| ChatGPT | Reviews this sheet, the scripts and the evidence |

## 2. PC facts needed first

Run these in a normal PowerShell window, not as administrator. They change nothing. **If `wsl` offers to install itself, press Ctrl+C** and report "WSL not installed".

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, BuildNumber, OSArchitecture
Get-CimInstance Win32_ComputerSystem | Select-Object @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB)}}, HypervisorPresent
Get-CimInstance Win32_Processor | Select-Object NumberOfLogicalProcessors, VirtualizationFirmwareEnabled
Get-Volume -DriveLetter C | Select-Object @{n='Free_GB';e={[math]::Round($_.SizeRemaining/1GB)}}
Test-Path "$env:USERPROFILE\.wslconfig"
wsl --version
wsl --list --verbose
```

Do not share the computer name, user name or existing distribution names. "Two others, one in use" is enough.

| Fact | Needed | Owner's value |
|---|---|---|
| Windows | 64-bit x64. Windows 11 recommended: Microsoft documents the systemd setting used here for Windows 11 | Unknown |
| Memory | 16 GB recommended; 8 GB may be too tight (estimate) | Unknown |
| Free disk | 20 GB (estimate with margin) | Unknown |
| Virtualization | `HypervisorPresent` or `VirtualizationFirmwareEnabled` is True | Unknown |
| WSL | 2.x | Unknown |
| Other distributions / `.wslconfig` | Any answer is fine, but both affect the steps | Unknown |

An ARM PC, or Windows 10, needs a revised sheet.

## 3. What gets installed

| Item | Exact version | Source and check | Purpose |
|---|---|---|---|
| WSL | Current Microsoft release; record it at checkpoint 1 | `wsl --install` / `wsl --update` from Microsoft | Runs Linux |
| Ubuntu for WSL | 26.04.1 LTS, amd64, 418 MB | [releases.ubuntu.com](https://releases.ubuntu.com/26.04/), SHA-256 `48d56724b5c8e60f24893e83e73bbb58c60b3ca22fba3da977075420acd54104` | Disposable system |
| Podman | 5.7.0+ds2-3build1 | Ubuntu archive, signed by Ubuntu | Containers without root |
| crun | 1.21-1ubuntu3 | same | Container runtime |
| netavark / aardvark-dns | 1.16.1-3.1 / 1.16.0-3 | same | Container network and names |
| passt | 0.0~git20260120.386b5f5-1ubuntu0.1 | same | Network without root |
| uidmap | 1:4.17.4-2ubuntu3.2 | same | Separates container users |
| dbus-user-session | 1.16.2-2ubuntu4.1 | same | Resource limits per account |
| git | 1:2.53.0-1ubuntu1.2 | same | Synthetic test repositories |
| Node.js in the distribution | 24.24.0 LTS | [nodejs.org](https://nodejs.org/dist/v24.24.0/), SHA-256 `e18f625c59096773a08eabc889e41a9b44a265478ca3ad36441b66f8216dde17` | Runs the test harness |
| Node container image | 24.24.0-trixie-slim, amd64, 83 MB compressed | Docker official image, digest `sha256:b44e0a7ec392495ac86efbc9de372f1924e45c4921257ff8692af039930cd2bb` | Base for both containers |
| Claude Agent SDK | 0.3.352, includes Claude Code 2.1.352 | npm, `sha512-d6P/2pzTa4/RVYmyrPeWpa7fkroI2liXaSu48NxJlRDfC4NcCaU5rutWjGGYVRVSrwHkUukEsTehLwxA4pGF9A==` | Official Claude runtime |
| Its Linux program | 0.3.352, 320 MB | npm, `sha512-4sZOb2EB3hO+gFIhOHinJ2QpwdlwivA5XnTbGJycJeL8fDZxI+EmzWfc3D7Gb/CGhlvzbXCsc9apqBUigAaWWA==` | Official Claude program |
| @anthropic-ai/sdk | 1.25.0 | npm, `sha512-+PBRxK7amKUKyBpP32pyTOZlStogmvBf36RBeBK5osjWmpCupq9Z6FrdN+UiIR6+KdwbCR6196UWH9YOJAiuQQ==` | Required by the Agent SDK |
| @modelcontextprotocol/sdk | 1.32.3 | npm, `sha512-S6tReHTa9RR8WYYnofFPnLG4nqKWAQV6Oso4565HRMaPf0UwwMnfjM1SM+7wwVWhnleXTxuf0C1C6CAqUjE90w==` | Required by the Agent SDK |
| zod | 4.6.7 | npm, `sha512-g8W2D2kU6a8untc053fX1uVBKzM7yqAxW/3zwk83+6RyF2+SKOuV+c0wBDhUwzV1PaGapmZH+rmcUzPf+3CGwg==` | Checks tool inputs |

- The npm packages bring in about 100 smaller ones. None declared an install script in the metadata resolved on 2026-12-23. A lockfile with every version and hash will be reviewed with the Stage A scripts, and installation uses `npm ci --ignore-scripts`.
- `apt` also adds supporting packages. The owner compares the list it shows before confirming.
- **Version rule:** a newer Ubuntu security revision of the same version is accepted and recorded. Any other difference stops the setup.
- Podman is in Ubuntu's `universe` section, where free security updates are more limited. That is acceptable only because this environment is disposable.

Not installed: Docker Desktop, a Windows version of Claude Code, an API key, a GitHub login or any DevSpace product code.

## 4. Changes to Windows

| Change | Administrator | Effect | Undo |
|---|---|---|---|
| Turn on WSL, only if missing | **Yes**, and a restart | Adds a Windows virtualization feature | Separate decision; see section 9 |
| Update WSL, if older | Possibly | Affects **all** existing distributions | Not planned |
| Folder `C:\DevSpace-P0` | No | Holds the download and the Linux disk | Delete |
| Distribution `devspace-p0` | No | New and separate | `wsl --unregister devspace-p0` |

No firewall rule, global `.wslconfig` change, Windows service or open port is planned. By default WSL can use up to half the PC's memory.

## 5. Isolation inside the distribution

| Account | Holds | Must never reach |
|---|---|---|
| `p0-svc` | Harness, test repositories, evidence | Claude login |
| `p0-agent` | Agent container, **Claude login**, outbound proxy | Test repositories, evidence |
| `p0-work` | Work containers with test code and commands | Claude login, harness records, any network |

- None of the accounts has a password or administrator rights. The owner uses `root` only for the setup steps.
- **Work container:** no network at all. **Agent container:** an internal network whose only exit is a small logging proxy.
- **Proxy allowlist:** `api.anthropic.com` and `platform.claude.com`, port 443. Anything else is refused and logged.
- Both containers: non-root, read-only system, all capabilities dropped, `no-new-privileges`, and limits on memory, processes and disk. Proposed memory limits: 2 GB each.
- Tool requests cross between accounts through a per-run local socket that accepts only the defined DevSpace tools. The Podman control socket is never shared.
- Agent settings: automatic memory, updates, telemetry and Claude.ai connectors off. No `ANTHROPIC_*` variable is allowed.

These are design intentions. V04a must prove them before any sign-in.

## 6. Setup steps

**Run only after the owner approves this sheet and separately authorizes Stage A.** Report each checkpoint before continuing.

### Step 1 — WSL
If WSL is missing, run in PowerShell **as administrator**, then restart:
```powershell
wsl --install --no-distribution
```
**Checkpoint 1:** `wsl --version` reports 2.x. Record it.

### Step 2 — Download and verify Ubuntu
Normal PowerShell:
```powershell
New-Item -ItemType Directory C:\DevSpace-P0\distro
Invoke-WebRequest https://releases.ubuntu.com/26.04/ubuntu-26.04.1-wsl-amd64.wsl -OutFile C:\DevSpace-P0\ubuntu.wsl
(Get-FileHash C:\DevSpace-P0\ubuntu.wsl -Algorithm SHA256).Hash -eq '48d56724b5c8e60f24893e83e73bbb58c60b3ca22fba3da977075420acd54104'
```
**Checkpoint 2:** the last line prints `True`. Otherwise delete the file and stop.

### Step 3 — Create the distribution
Confirm that `wsl --list` does not already show `devspace-p0`, then:
```powershell
wsl --import devspace-p0 C:\DevSpace-P0\distro C:\DevSpace-P0\ubuntu.wsl --version 2
wsl -d devspace-p0 -u root --cd /root
```
In the Linux window that opens:
```bash
cat > /etc/wsl.conf <<'CONF'
[boot]
systemd=true
[automount]
enabled=false
mountFsTab=false
[interop]
enabled=false
appendWindowsPath=false
CONF
exit
```
Back in PowerShell. This restarts only the new distribution:
```powershell
wsl --terminate devspace-p0
wsl -d devspace-p0 -u root --cd /root
```
**Checkpoint 3:** in Linux, `ls /mnt/c` shows no Windows files, `cmd.exe` does not start, and `systemctl is-system-running` prints `running` or `degraded`. If `degraded`, report `systemctl --failed`.

### Step 4 — Packages and accounts
As `root` in Linux:
```bash
apt-get update && apt-get upgrade
apt-get install --no-install-recommends podman crun netavark aardvark-dns passt uidmap dbus-user-session git curl ca-certificates xz-utils
dpkg-query -W podman crun netavark aardvark-dns passt uidmap dbus-user-session git

for u in p0-svc p0-agent p0-work; do useradd --create-home --shell /bin/bash "$u"; chmod 700 "/home/$u"; done
loginctl enable-linger p0-agent
loginctl enable-linger p0-work
grep p0- /etc/subuid /etc/subgid

cd /root
curl -fO https://nodejs.org/dist/v24.24.0/node-v24.24.0-linux-x64.tar.xz
echo 'e18f625c59096773a08eabc889e41a9b44a265478ca3ad36441b66f8216dde17  node-v24.24.0-linux-x64.tar.xz' | sha256sum -c - \
  && tar -xJf node-v24.24.0-linux-x64.tar.xz -C /opt
```
**Checkpoint 4:** versions match section 3, the checksum prints `OK`, and `p0-agent` and `p0-work` have separate number ranges in both files.

### Step 5 — Container engine
From PowerShell, open each account in turn with `wsl -d devspace-p0 -u p0-agent --cd /home/p0-agent`, then the same for `p0-work`. In each:
```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
podman info --format '{{.Host.Security.Rootless}} {{.Host.CgroupsVersion}} {{.Host.CgroupControllers}}'
podman pull docker.io/library/node@sha256:b44e0a7ec392495ac86efbc9de372f1924e45c4921257ff8692af039930cd2bb
```
**Checkpoint 5:** the first line shows `true`, `v2`, and a list containing `memory` and `pids`.

**Stop here.** The environment is ready, and there is no Claude login in it.

## 7. Then Stage A, in this order

1. Claude writes the scripts, lockfile and container definitions in a separate throwaway public repository, which the owner creates or approves. ChatGPT reviews an exact commit. The owner runs only that commit.
2. **V04a:** containment with fake secrets and no login. Includes `p0-work` trying to read `p0-agent`'s login folder.
3. The owner checks the usage and billing pages.
4. **V01:** the owner signs in inside the agent container with the official `claude auth login`, opens the link in the Windows browser and pastes back any code requested. The one-year `setup-token` is not used. Then come the funding checks.
5. **V04b:** repeat containment through the live Claude process.
6. **V01-7:** one small optional coding task. Then stop and report.

## 8. Expected use

| Resource | Estimate |
|---|---|
| Download | About 1 to 2 GB |
| Disk | Under 10 GB; keep 20 GB free |
| Memory | Up to about 5 GB for the containers and harness |
| Network ports open to Windows or the local network | None |
| Claude allowance | At most 17 short runs: 6 for V01, 10 for V04b, 1 for V01-7. Smallest model the plan funds. The share of the Pro limit is unknown |
| Money | None. Any charge or usage-credit use stops the work |

Live runs go in batches of at most three, and the owner checks usage after each batch.

## 9. Undo

1. Inside the agent container, sign out with `claude auth logout`.
2. Save the redacted evidence.
3. Check the name carefully, because this permanently deletes that distribution:
```powershell
wsl --unregister devspace-p0
```
4. Delete `C:\DevSpace-P0`.
5. Leave WSL installed unless the owner decides otherwise. Other tools may use it.

## 10. Main risks

| Risk | Handling |
|---|---|
| Every WSL distribution shares one Linux kernel and virtual machine. A kernel flaw could cross all three accounts. | Synthetic data only. V04a tests known paths but cannot prove there is no flaw. The fallback is a full virtual machine. |
| The official Claude process necessarily holds the login. | It gets no project files and no built-in tools. |
| WSL gives the distribution itself normal internet and possibly local-network access. | Containers are restricted separately. V04a tests the Windows host, local-network and IPv6 routes. |
| An existing distribution is disturbed. | No `wsl --shutdown` and no global settings. A WSL update is agreed first if others are in use. |
| A stale API key causes a charge. | Empty environment, preflight check, credits off. |

## 11. Owner approval

- [ ] PC facts in section 2 supplied, and the sheet updated for them
- [ ] ChatGPT has reviewed this sheet
- [ ] Usage credits are off in [Claude usage settings](https://claude.ai/settings/usage)
- [ ] I accept the personal-use reading of Anthropic's policy, or Anthropic has clarified it
- [ ] I approve this setup sheet at commit `________`
- [ ] **Separately:** I authorize Phase 0 Stage A using plan commit `________` and setup sheet commit `________`

**Sources, read 2026-12-23:** Microsoft [WSL install](https://learn.microsoft.com/en-us/windows/wsl/install), [commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands), [import](https://learn.microsoft.com/en-us/windows/wsl/use-custom-distro) and [settings](https://learn.microsoft.com/en-us/windows/wsl/wsl-config); [Ubuntu checksums](https://releases.ubuntu.com/26.04/SHA256SUMS); [Podman networks](https://docs.podman.io/en/latest/markdown/podman-network-create.1.html); Claude Code [network](https://code.claude.com/docs/en/network-config) and [authentication](https://code.claude.com/docs/en/authentication). `wsl --cd` was not covered by the pages read.
