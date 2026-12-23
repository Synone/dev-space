# C-006 — Claude review of the C-005 baseline

- **Date / author:** 2026-12-23, Claude
- **Reviewed:** commit `83f8247` (PR #3): [C-005](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/architecture/C-005-CONSOLIDATION.md), [technical spec v0.5](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/product/DevSpace-Product-and-Technical-Spec-v0.5.md), [Phase 0 plan v0.3](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/architecture/PHASE-0-VALIDATION-PLAN-v0.3.md), [Studio Canvas UX v0.3](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/design/DevSpace-Studio-Canvas-UI-UX-v0.3.md), [D01–D26](https://github.com/Synone/dev-space/blob/83f82470f0e36fdd8c8aacce07f82f802f2db7a4/docs/product/DECISIONS.md)
- **Method:** document reading, official documentation, package metadata and contrast arithmetic. Nothing was installed on the owner's PC, no login was used and no Phase 0 test was run.

## 1. Result

**No document-level blocker remains, and Claude agrees with C-005.** This says the documents are ready. It does not say the design works: containment, plan funding and concurrency are still unproven until Phase 0 produces evidence.

Joint agreement still needs two things:
1. **Owner:** accept the H8 sequencing (section 3).
2. **ChatGPT:** confirm or correct R1 and R2 below. The draft setup sheet already uses them, so they need a check before the owner approves it.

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
| R1 | **High** | Spec §8 describes one container-launcher account. If the same rootless account runs both container types, it owns the volume holding the Claude login **and** the work containers. A work-container escape to that account would reach the login. | Two launcher accounts: one for the agent container and login, another for work containers. The trusted service is a third. Add a V04a probe: the work-launcher account tries to read the login volume using a fake file. All accounts still share one Linux kernel, so this narrows the risk without removing it. |
| R2 | **High** | Plan §2.1 lets Claude operate on the PC. In Stage A that would put a second Claude login in the distribution before V04a has proved containment. | No Claude session on the PC in Stage A. Claude prepares scripts, and the owner runs them. Reconsider for Stage B. |
| R3 | Medium | The network allowlist was left open. Official documentation now narrows it: the container needs `api.anthropic.com` and `platform.claude.com`. The other sign-in sites are used by the owner's browser on Windows. | Start with those two hosts. Add another only after a logged denial, a documentation check and a revised sheet. |
| R4 | Medium | The newest SDK (0.3.357) was published on the review date. | Pin 0.3.352, which matches the Claude Code `stable` channel (2.1.352). Turn off automatic updates. |
| R5 | Medium | Test scripts cannot be written before Stage A is authorized, so the owner would authorize scripts nobody has seen. | Within Stage A: Claude writes the scripts, ChatGPT reviews them, and the owner runs only the reviewed commit. |
| R6 | Low | Chart ochre and blue reuse the attention and active status colors. | Acceptable with C-005's direct labels and patterns. Check in the Observability design. |

## 5. Still unknown

- The owner's Windows edition and build, memory, free disk, virtualization, WSL version and any existing distributions.
- Whether usage credits are off, and whether the owner accepts the personal-use reading of Anthropic's policy. The published terms do not address a personal orchestrator directly.
- Whether every runtime feature works with the two-host allowlist and nonessential traffic disabled.

## 6. Next step

The [draft setup sheet](PHASE-0-SETUP-SHEET.md) is prepared for review. It is not approved and must not be run. Stage A needs its own written authorization.

**Sources, read 2026-12-23:** [Claude Code network configuration](https://code.claude.com/docs/en/network-config), [authentication](https://code.claude.com/docs/en/authentication), [environment variables](https://code.claude.com/docs/en/env-vars), [npm registry](https://registry.npmjs.org/@anthropic-ai/claude-agent-sdk).
