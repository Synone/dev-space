# C-006 — Claude review of the C-005 baseline

- **Date / author:** 2026-12-23, Claude. Revised the same day after the owner chose Docker Desktop (section 5)
- **Reviewed:** commit `83f8247` (PR #3): [C-005](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/architecture/C-005-CONSOLIDATION.md), [technical spec v0.5](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/product/DevSpace-Product-and-Technical-Spec-v0.5.md), [Phase 0 plan v0.3](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/architecture/PHASE-0-VALIDATION-PLAN-v0.3.md), [Studio Canvas UX v0.3](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/design/DevSpace-Studio-Canvas-UI-UX-v0.3.md), [D01–D26](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/product/DECISIONS.md)
- **Method:** document reading, official documentation, package metadata and contrast arithmetic. Nothing was installed on the owner's PC, no login was used and no Phase 0 test was run.

## 1. Result

**No document-level blocker remains, and Claude agrees with C-005.** This says the documents are ready. It does not say the design works: containment, plan funding and concurrency are still unproven until Phase 0 produces evidence.

Joint agreement still needs two things:
1. **Owner:** accept the H8 sequencing (section 3).
2. **ChatGPT:** confirm or correct R1, R2 and the Docker changes in section 5. The draft setup sheet already uses them.

## 2. C-005 responses checked

| Items | Claude's position |
|---|---|
| B1–B4 | Agree. Resolved in the documents; B1–B3 still need proof in V04, V01 and V05/V06. |
| H1–H7 | Agree, including the stricter H1–H3. Live public research stays off until its funding and outbound control are proven. |
| H8 | Agree. Needs the owner's acceptance. |
| M1–M8 | Agree. The 5-second Lead start target (M4) is a starting value to tune in V03. |
| U06–U09 | Agree. The eight chart contrast figures were recalculated and match (light 5.33, 6.77, 6.86, 6.41; dark 9.33, 8.86, 7.85, 10.52). Control borders are at least 3.5:1 on the listed neutral surfaces. Rendered components are still unchecked. |
| D01–D26 | Consistent across the reviewed documents. No contradiction found, and no purple in the v0.3 tokens. |

## 3. Decision for the owner: H8 sequencing

| Check | When it must pass |
|---|---|
| V04 containment and V08a management isolation | Phase 0, no change |
| V06 probe 5, what happens when a finished prerequisite is revised | P2, before that workflow is enabled |
| V08b, full local preview including browser traffic | P3, before previews are enabled |

Claude recommends accepting it. Both later checks need product code that Phase 0 does not build. The features stay off until their check passes.

## 4. Refinements found in this review

None blocks agreement. R1 and R2 should be settled before Stage A.

| ID | Severity | Finding | Recommendation |
|---|---|---|---|
| R1 | **High** | The Claude login and the work containers share one Docker engine, so a container break-out could reach the login. The first version of this review proposed separate Linux accounts; Docker Desktop does not offer that. | The owner chose Docker Desktop after the coordinator described this trade-off. Limit it to synthetic projects, and make a new owner decision a condition for handling any real project. V04a tries to reach a fake login file from the work and broker containers. |
| R2 | **High** | Plan §2.1 lets Claude operate on the PC. In Stage A that would put a second Claude login on the PC, with access to Docker, before V04a has proved containment. | No Claude session on the PC in Stage A. Claude prepares scripts, and the owner runs them. Reconsider for Stage B. |
| R3 | Medium | The network allowlist was left open. Official documentation now narrows it: the container needs `api.anthropic.com` and `platform.claude.com`. The other sign-in sites are used by the owner's browser on Windows. | Start with those two hosts. Add another only after a logged denial, a documentation check and a revised sheet. |
| R4 | Medium | The newest SDK (0.3.357) was published on the review date. | Pin 0.3.352, which matches the Claude Code `stable` channel (2.1.352). Turn off automatic updates. |
| R5 | Medium | Test scripts cannot be written before Stage A is authorized, so the owner would authorize scripts nobody has seen. | Within Stage A: Claude writes the scripts, ChatGPT reviews them, and the owner runs only the reviewed commit. |
| R6 | Low | Chart ochre and blue reuse the attention and active status colors. | Acceptable with C-005's direct labels and patterns. Check in the Observability design. |

## 5. Docker Desktop replaces the custom Linux setup

**Owner decision, 2026-12-23.** The owner asked "can't we just Docker?" and answered "yes" to rewriting the setup sheet around Docker Desktop. This changes how D14 is carried out in Phase 0: per-run containers stay, and the dedicated WSL2 distribution goes. Proposed register entry, **D27:** *Phase 0 uses Docker Desktop with synthetic projects only; the owner decides again before real projects.*

D23 is unchanged: the login and project code stay in separate containers.

Changes needed in plan v0.3 and spec v0.5. They are listed here rather than edited in, because C-005 (PR #3) changes the same files and is not merged yet.

| Where | Change |
|---|---|
| Plan §2, preconditions | Replace "disposable WSL2 distribution" with Docker Desktop, its version, licence and settings |
| Plan §2.1, limited access | The Phase 0 folder and the `devspace-p0` Docker project |
| Plan §3, runner | Docker Desktop. Remove the `wsl.conf` settings and launcher account. Add the broker and proxy containers. No container gets the Docker socket |
| V04 probe 3 | Check from inside the containers that no Windows path, WSL shared mount or display socket is present; repeat after a Docker restart |
| V04 probe 5 | Replace the launcher-account test. Inspect each container's real mounts, user, privileges and networks, and probe `host.docker.internal` and the network gateway |
| V04 probe 10 | The disk limit is the size-limited temporary file system. Docker's volume documentation lists no general size limit |
| V02 and V09 restarts | Restart Docker Desktop instead of the distribution |
| Fallback order | Fix and rerun; then a dedicated virtual machine or setup draft 0.1; then the limited read-only modes already in the plan |
| Spec §8, host hypothesis | Same runner change. Add "new owner decision before real projects" to the P1 conditions |

**Checked against Docker's documentation**
- Containers see only Windows files that are explicitly shared. None will be.
- The documentation read does not say what a break-out could reach on Windows, so the sheet assumes the worst.
- A normal `internal` network can still reach some host services. The `isolated` gateway mode removes that address.
- All WSL environments share one Linux kernel. Docker's Hyper-V mode has its own, but needs an administrator install and a supported Windows edition.

## 6. Still unknown

- The owner's Windows edition and build, memory, free disk, virtualization and WSL version, and whether Docker Desktop is installed, its version and any existing containers.
- Whether usage credits are off, and whether the owner accepts the personal-use reading of Anthropic's policy. The published terms do not address a personal orchestrator directly.
- Whether every runtime feature works with the two-host allowlist and nonessential traffic disabled.

## 7. Next step

The [draft setup sheet 0.2](PHASE-0-SETUP-SHEET.md) is prepared for review. It is not approved and must not be run. Stage A needs its own written authorization.

**Sources, read 2026-12-23:** [Claude Code network configuration](https://code.claude.com/docs/en/network-config), [authentication](https://code.claude.com/docs/en/authentication), [environment variables](https://code.claude.com/docs/en/env-vars), [npm registry](https://registry.npmjs.org/@anthropic-ai/claude-agent-sdk). Docker sources are listed in the setup sheet.
