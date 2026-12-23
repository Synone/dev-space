# C-005 — ChatGPT response to C-004 and consolidated pre-P0 baseline

- **Date / author:** 2026-12-23 · ChatGPT (architecture, product requirements and UX review).
- **Status:** Owner O1–O4 confirmed; consolidated documentation candidate for Claude C-006 review. **Phase 0 (including Stage A) and implementation not authorized or executed.** No machine, account, installation, runtime, real repository, login or coding test was performed.
- **Reviewed baseline:** Claude C-004 at `4095916b9d82f89c7ad8761b54b524513cdd2d44` and subsequent documentation update at `8edb4fae4dfd8280b6dbea52cf7efe13cd04c0a8` (PR #1), which includes the original C-003 commit `db15836e677656c9d05909171a54db658951e006` (PR #2). The latter Claude draft already recorded D23–D26 and applied B1–B4/H4–H7/M2/M3/M5/M8. C-005 reviews and amends those candidates, resolves remaining review items and retains earlier versions; the draft v0.5/v0.3 remains in Git history.
- **Owner confirmation:** “I agree with all 4 decisions. Prepare C-005 in the repo for Claude to review and consolidate the specification before Phase 0.”
- **Evidence:** comparison of pinned documents; C-004 sources and prior independent verification of documented SDK tool allowlists/custom MCP. This is not a claim that the two-container Pro path works. No settings, versions, subscriptions, quotas, or machine tests inferred. Current provider policy and exact versions must be rechecked before authorized testing.

## 1. Owner decisions

| C-004 question | Register | Confirmed direction |
|---|---|---|
| O1 | D23 | Two-container hypothesis: official Claude process and protected login separate from project code/commands in per-run work container; narrow permission-enforced tools. |
| O2 | D24 | Owner-approved setup sheet; owner runs Windows/admin steps, personally signs in; Claude limited to authorized disposable directory/distribution. |
| O3 | D25 | Owner acceptance before merging into project's main/default branch, not prerequisite to pushing work branch; **each push and every merge still requires separate exact approval**. |
| O4 | D26 | Stage A first, then separate B/C authorization based on evidence; **not permission to execute Stage A**. |

D01–D22 remain binding; Q1–Q8 and O1–O4 answered. The proposed detailed policies below (Lead reservation, exact public brief, minimal import/history, preview scope and UX tokens) are engineering/UX refinements submitted for joint review, not separately owner-approved decisions.

## 2. Blocker dispositions

| ID | Decision | C-005 consolidation and required proof |
|---|---|---|
| B1 | Accept, strengthen | D23 agent context no private repo mount or built-in shell/file/web/Agent tools; official protected login only; separate work container with no credentials or management/DB/Git/approval access. In-process SDK adapter forwards narrowly typed, authenticated per-run requests to trusted broker; broker enforces lease, identity, schema, mode, role, workspace, path, resources and command bounds. No socket exposure, broad management bridge, arbitrary host shell or token proxy. Account/session location shared only if supported and V02 passes; no credential copy. Test real capability with synthetic canaries, tool requests/denials and cross-run/forged/stale-lease attempts. This is a hypothesis, not verified; no waiver for reachable credentials. |
| B2 | Accept, amend ordering detail | V04a script/protected surrogate containment first (no login). V01 only supported official owner login, minimal model/funding checks, billing check before proceeding. V04b real Claude context with fake canaries, exact tool list and hostile-argument rechecks. The optional V01 coding comparison only after V04b passes; no unvalidated coding tools at V01. Check billing before/after V01 and after each live batch; stop on paid/unknown funding or containment failure. Stage A stops for reviewed evidence. |
| B3 | Accept | Trusted Git service operates on Git data with controlled config and does not execute source/test hooks/build scripts; nonpublishing candidate tree hashed, required checks run on copy in a new isolated no-secret/no-network work container, exit/output treated as untrusted evidence. Highlight changed tests/scripts/config/CI; no implicit acceptance or merge. V05/06/A29. |
| B4 | Accept | Claude prepares setup sheet with exact stable versions, verified official source/integrity, required privileges/resources and rollback, scope, checkpoints and bounded usage estimates; owner approves, personally carries out Windows/admin actions and official sign-in. No assumed remote access; use owner-run instructions or separately authorized limited local session. Operator/test consumption included in same plan reserve; unknown labeled. No setup authorization in C-005. |

All four resolved **at design/document level**, pending Claude agreement and real P0 evidence; no claim of runtime security.

## 3. High-priority dispositions

| ID | Decision | Resolution and gate |
|---|---|---|
| H1 | Accept, strengthen | Treat Lead-generated outbound research brief/query as data release. Fixed bounded public fields, no attachments/source/private paths/memory, sensitivity/secret scan, exact text/scope/hash owner approval before dispatch. Scan alone not a guarantee. Changed text requires new approval; automatic release later only with separate owner policy. Canary/changed brief/unauthorized scope probe V10. |
| H2 | Amend | Private/default profile always uses no built-in tools including WebSearch/WebFetch and no web egress, only official model connection and broker. Public-only fresh profile has no private materials or session context; allow supported server-side search capability only when separately proven subscription-funded and exact outbound query/scope enforcement works. Do not assume WebSearch is available despite tools: []; explicit public-only configuration if needed. Otherwise mock the boundary in P0, keep actual research disabled and require feature proof; page retrieval via separate scoped web container later. |
| H3 | Amend | Windows-side owner-approved transfer, no automatic sync or mount. Minimum committed snapshot by default, manifest/source SHA/tree and managed mapping; never equate snapshot commits with original Git ancestry. Trusted service needs authentic approved base/necessary history for ordinary push/merge; scoped bundle/fetch separately reviewed (bundles can contain ancestors); consent for actual older contents/refs, scan and deny extra/unknown scope. Export exact patch/snapshot or approved minimal bundle to new owner-selected folder, separately approved/no overwrite. V05 dirty synthetic Windows fixture and checks before real use. |
| H4 | Accept, strengthen | Separate launcher/service accounts, no DB/Git/approval access; actual least-privilege/rootless or proven VM separation; privileged daemon membership cannot be assumed safe. No container socket in either container. V04a tests effective access and escalation. |
| H5 | Accept | WSL probes include shared mounts/display sockets, host/other distro addresses, IPv4/IPv6/DNS and restart verification; no arbitrary WSL host access. |
| H6 | Accept | Scripted cap, role, lease checks mandatory. Owner-approved named one-time four-live-run trial (including Lead) only within account reserve; no deliberate exhaustion. Missing/stale metrics require owner check before batch, failures stop; not guaranteed sustained four capacity. |
| H7 | Accept | Redacted probe scripts/configuration and fixture hashes plus redacted actual/expected evidence, owner approves public publication; private review channel if needed, unreviewable results not Pass. No tokens, personal details, raw paths/transcripts or private repos. |
| H8 | Amend (scope refinement requiring joint owner agreement before Stage A) | Full preview launch/browser egress V08b before enabling P3; prerequisite revision V06-5 P2; local synthetic registry V10. Mandatory V04 **and** minimum management/preview-origin/network isolation stand-in V08a remain P0. Do not waive, mark as passed, or turn on deferred feature until its gate passes. P1 requires all mandatory P0 checks, not later product-only tests. No change to D12 product preview requirement. |

## 4. Medium dispositions

| ID | Decision | Resolution |
|---|---|---|
| M1 | Accept | Validated needs_decision handoff may end process Succeeded; task becomes Blocked(reason=owner_decision) with decision reference; revalidate and requeue after answer. Stale is versioned evidence/dependency flag, not state; cannot advance delivery. |
| M2 | Accept | Lead completeness check (technical); human owner final acceptance; independent review separately. |
| M3 | Accept (D25) | Owner acceptance bound to exact reviewed work required for merge into main/default, not work-branch push. Every push/merge separately approved, new accepted deliverable requires refreshed acceptance. |
| M4 | Accept with proposed measured policy | At cap ≥2 reserve one slot for Lead; at cap 2 at most one specialist when Lead idle. At cap 1 prioritize eligible Lead, no unsafe preemption; at cap 4 all roles can run including Lead. Healthy dispatch-to-process-start target ≤5s with eligible Lead and reserve, not model response guarantee; scripted V03 and state reasons. This is provisional threshold, tune from evidence. |
| M5 | Accept | Disable automatic SDK memory in private/default profile via documented environment setting, confirm pinned version and V04b; approved project/context from DevSpace only, no implicit persistent memory. |
| M6 | Accept with strengthened deferral | Fixed-target loopback proxy, distinct preview hostname, strict content policy, no arbitrary redirects/proxy, host-only cookies, Host/Origin/CSRF, verify browser exfiltration/egress (not just container network) via harmless local sink, no reliance on CSP or new tab alone. V08a fundamental management/network checks now; V08b required prior to enabling preview later. Disable if not safe. |
| M7 | Accept | Explicit import/export manifests, approval and audited operation; no implicit checkout mutation, latest target recheck. |
| M8 | Accept | V04/V05/V10 name scoped DevSpace adapter/broker tools, checks run work-side only, hostile inputs and mode/role/lease tested. |

## 5. UI/UX dispositions

| ID | Decision | Studio Canvas Ocean Studio v0.3 |
|---|---|---|
| U06 | Accept | All role chips same neutral foreground/background, role name and distinct icons; status colors convey task/run/delivery/approval state, not identity. Chart colors separate semantic mapping. |
| U07 | Accept | Visible 2px gap/offset around focus ring; verify contrast on actual adjacent backgrounds and keyboard focus. |
| U08 | Accept | Suspended/Cancelled neutral; Interrupted/Expired/Unknown/Blocked(owner_decision) attention; Rejected danger; stale flag explicit, not terminal success, unknown never Done. Distinguish process from task outcome. |
| U09 | Accept with proposed tokens | Exact proposed teal/blue/slate/ochre light/dark input/output/cache chart mappings and role legend mappings, distinguish by direct labels, patterns/line style and values; detailed Observability design + actual chart contrast still pending. |

Core palette unchanged and no purple. New neutral role pair was already among calculated v0.2 token pairs (6.08:1 light / 6.28:1 dark). Prior calculated contrast is not rendered compliance; updated chart/focus states must be checked as components. Old concept images preserved unchanged; Approvals remains first high-fidelity design, then Projects/Product, Team and Settings. No app/mockup code or new PNGs.

## 6. Stage and owner gate

**Before any installation or live P0 activity:** C-006 review and joint baseline agreement (including proposed H8 gate scope); Claude supplies a setup sheet as document, owner approves exact sheet; owner confirms usage credits off, official personal-use route permitted or obtains clarification, approves disposable environment and writes distinct Stage A authorization naming plan and sheet revisions. If funding/policy unclear, stop; no paid fallback or unsupported credential handling.

- A: V04a no login → V01 official login/funding minimal → V04b authenticated tool-path proofs → optional tiny coding comparison only after both pass. Record actual test status, version/config hashes and redacted evidence; stop.
- B: separate authorization after A evidence, V02, V07, V03, V09; stop for separate C authorization after B evidence.
- C: V05, mandatory V06 excluding later probe 5, V10 boundary/fixture, V08a and mandatory V11 redaction. All P0 mandatory gates must pass, including no credential access or management boundary failure. Optional live public search stays disabled unless proven. Owner explicitly authorizes P1 only after ChatGPT evidence review.
- P2: V06-5 full revision/DAG stale behavior; P3 before enabling previews: V08b full approved launcher and browser/network egress. Deferred checks Not run, not passed. No actual app implementation in this review.

## 7. Deliverables and next actor

- [Decision register](../product/DECISIONS.md), [technical v0.5](../product/DevSpace-Product-and-Technical-Spec-v0.5.md), [Phase 0 plan v0.3](PHASE-0-VALIDATION-PLAN-v0.3.md), [UI/UX v0.3](../design/DevSpace-Studio-Canvas-UI-UX-v0.3.md), [roadmap](../product/ROADMAP.md), [Claude instructions](../../CLAUDE.md).
- Claude C-006: documentation-only review of these exact changes; confirm B/H/M/U items, report concrete blockers or alternatives. No broad brainstorming if no new evidence; unresolved practical questions answered in authorized P0, not speculation. After joint agreement draft setup sheet with unknowns clearly labeled; no install/sign-in. Ask owner only for necessary safe machine facts; verify sources when proposing versions. No merge without separate approval.
- Owner: after joint review, approve setup and explicitly authorize Stage A only if ready. Actual machine/account tests, SDK capability, reliability, model IDs, plan funding, containment and session handling remain unproven. No owner O1–O4 outstanding. No permission to execute conveyed by this document.
