# C-004 — Review of the consolidated baseline

- **Author / date:** Claude, 2026-12-23
- **Status:** Submitted for joint review. Documentation only. **Phase 0 is not authorized and nothing was run.**
- **Update, 2026-12-23:** the owner agreed to O1–O4 (D23–D26). B1–B4 are addressed in [spec v0.5](../product/DevSpace-Product-and-Technical-Spec-v0.5.md) and [plan v0.3](PHASE-0-VALIDATION-PLAN-v0.3.md), pending ChatGPT's C-005. The text below is the original review.
- **Reviewed:** `chatgpt/c-003-consolidation` at `db15836` (PR #2): D01–D22, technical spec v0.4, UI/UX v0.2, Phase 0 plan v0.2, C-003 dispositions, roadmap
- **Evidence:** document review, recalculated contrast ratios, official documentation, and the published types of `@anthropic-ai/claude-agent-sdk` 0.3.357 (read as text, not installed). Sources are in section 8.

## 1. Verdict

**Not ready to authorize yet, but close.** C-003 records D01–D22 consistently and resolves most of C-002. Four blockers remain (B1–B4). All can be fixed in the documents, and none reverses an owner decision.

The most important result is a likely answer to C-003's main open question, how to protect the Claude login from code that agents run. The answer is to **separate the Claude process from the place where commands run** (B1).

After B1–B4 are corrected and the owner completes the setup checks, I recommend authorizing **Stage A only**. Its result decides whether the rest is worth doing.

## 2. Blockers

### B1 — One container per run cannot reliably meet the "no waiver" login rule
*Spec §3, §8; plan §3, V04 probe 9; F06*

The plan puts the Claude process, its login and the project's code in one container. Tests, build scripts and shell commands would then run beside the login. Two protections are available there, and neither is enough:

- A Read deny rule covers Claude's file tools, not a script started by a test.
- Claude Code's inner shell sandbox needs `enableWeakerNestedSandbox` in an unprivileged container [R1]. Its maintainers say this mode "considerably weakens security" [R2].

Because C-003 rightly allows no exception, the current layout would probably fail or give an unconvincing pass.

**Resolution: split each run into two parts.**

| Part | Contains | Does not contain |
|---|---|---|
| **Agent container** | Official Claude process, its login and session files. Network access only to Claude. | Repository, shell, file tools, project code |
| **Work container**, one per run | Repository clone, dependencies, commands and tests. No network by default. | Claude login, session files, management access |

The two meet only through a small set of DevSpace tools: read, search, edit, write and run command. The trusted harness receives each request, checks it against policy and carries it out in the work container.

This uses documented SDK features:
- `tools: []` removes every built-in tool, so Claude "can only use your MCP tools" [R3].
- In-process tool servers run "inside your application, not as a separate process" [R3].
- The published types describe this use directly: `toolAliases` is documented with the example of a host that runs Bash inside a remote sandbox [R4].

**Benefits:** the login is absent from the place where project code runs, instead of being hidden there. Every tool request also passes one trusted audit point. Finally, one protected login and session location can serve all runs, which removes most of the conflict in F06, because Claude has no file tool to read another project's session.

**Costs and unknowns:** DevSpace must provide about five tools. Agent quality with custom tools is unproven, so V01 needs a small coding comparison. Tool arguments are hostile input, so the harness must never insert them into a host shell command. The official Claude process still holds the login, and that remaining trust should be recorded.

**D14 is unchanged:** each run still gets its own container for work.

### B2 — Some probes cannot run in the order required
*Plan §4, §5; roadmap P0A*

The plan requires all of V04 before login. Two of its probes need a running, signed-in Claude process:
- Probe 8 checks that Claude ignores hostile repository settings.
- Probe 9 expects Claude's file tools to be tested "before login".

**Resolution:** split V04 and state the order.

| Step | Content | Login present |
|---|---|---|
| **V04a** | Probes 1–7 and 10, plus probe 9 by script with fake credential files, in both containers | No |
| **V01** | Official sign-in, funding checks and the small tool comparison | Yes |
| **V04b** | Probe 8; every DevSpace tool with hostile arguments; confirm that built-in tools are absent; repeat probe 9 with a **fake** file beside the login location | Yes |

The owner's billing check should happen right after V01 and after every live batch, not only at the start and end of Phase 0. Charges found at the end are found too late.

### B3 — Required checks would run untrusted code in a trusted place
*Spec §8 "Delivery"; plan V05 probe 6, V06 probe 2*

The spec prepares the merge candidate in a "disposable **trusted** workspace" and runs its checks there. In V06, "the harness reruns the test itself". Tests and builds are agent-written code. The threat model calls that code hostile, yet these steps would run it beside Git credentials, approvals or the database.

**Resolution:**
1. The trusted service builds the candidate as Git data only and runs nothing from it.
2. Checks run in a **new work container** with a copy of the candidate, no credentials and no network.
3. The trusted service records the exit status and output as untrusted evidence bound to the candidate's tree hash.
4. Changes to tests, test configuration, build scripts or CI files are always highlighted to the Reviewer and owner, because code can make its own tests pass.

### B4 — The plan does not say who runs Phase 0 on the owner's PC, or how
*Plan §2, §3; missing requirement*

Phase 0 must run on the owner's Windows PC. My current workspace is a cloud container and cannot test it. The plan does not cover three consequences:
- **Access:** installing WSL2 changes the PC and may need administrator rights and a restart.
- **Allowance:** if Claude operates the test on the same Pro account, that work uses the same limits being measured.
- **Installation list:** the owner would be approving software that is not named.

**Resolution: add an operating procedure.**
1. Before anything is installed, Claude delivers a **setup sheet** listing each package, exact version, source, Windows change and undo step.
2. The owner approves the sheet and personally runs the Windows and administrator steps.
3. Claude's access on the PC is limited to a dedicated Phase 0 folder and the disposable distribution, with normal permission prompts and no bypass mode.
4. The owner personally signs in to Claude inside the agent container.
5. Claude's own usage is recorded next to the test usage and counts toward the pause thresholds.

## 3. High-priority corrections

Fix before the stage shown.

| ID | Before | Finding | Resolution |
|---|---|---|---|
| H1 | V10 | **The Lead can still leak private code to the web.** The web Explorer has no repository, but the Lead writes its instructions after reading private code. Hostile text could make the Lead put private content into a search. | Treat every web brief as outbound data: short fixed fields, no attachments, secret scan. The owner approves the exact text at first; automatic release needs a later policy decision. Add a probe with a canary in the brief. |
| H2 | V10 | **Built-in page fetching would need open web access in the container that holds the login.** | Start with Anthropic's server-side web search only, if P0 confirms it works on this route. Fetch pages later through a separate web work container. |
| H3 | V05 | **Import and export are undefined and untested.** With the Windows disk unmounted, neither has a route, although P1 depends on both. | Use a Windows-side command that sends a Git bundle of one committed revision into the distribution. Export is the reverse, to an owner-chosen folder, and needs its own approval. Add a V05 probe with a dirty Windows fixture that must stay unchanged. |
| H4 | V04a | **Workers and trusted services are separated only by Linux users.** If the account that starts containers also owns the database and Git credentials, a container escape reaches everything. | Use separate accounts for the container launcher and the trusted service. The launcher holds no database, Git or approval access. |
| H5 | V04a | **WSL paths beyond `/mnt/c` are untested.** WSL2 distributions share one kernel and some resources. | Add probes for other WSL shared mounts, display sockets, the Windows host address, other distributions, IPv6 and DNS. Confirm the settings after a restart. |
| H6 | V03 | **The live-run rules conflict.** Without utilization data, a batch is at most three runs, but V03 needs four at once. There is also no consequence if the scripted cap test fails. | Allow one named four-run batch with separate owner confirmation. Add: "V03 cap, role or lease rule fails → fix and rerun, otherwise stop." |
| H7 | Stage A | **Evidence cannot be reviewed without the test code.** The harness stays in a separate disposable repository that ChatGPT may not see. | Publish the redacted probe scripts and configuration with the evidence, clearly marked as throwaway. |
| H8 | Stage C | **Stage C still contains later product work**, and a preview failure would block a P1 that has no previews. | Move V08 to just before P3, V06 probe 5 (task graph changes) to P2, and test provisioning with a small **local** registry. Management access from workers is still tested in V04. |

## 4. Medium corrections

| ID | Finding | Resolution |
|---|---|---|
| M1 | A run that needs an owner decision ends, but no task state is defined for it. "Stale" is used as a state but is not in the state list. | The run succeeds with handoff `needs_decision`, and the task becomes Blocked with reason `owner_decision`. Stale is a flag, not a state. |
| M2 | "Lead acceptance" and "owner acceptance" are easily confused (spec §6, UI §6). | Rename the Lead step "Lead completeness check". Only the owner "accepts". |
| M3 | It is unclear whether delivery requires owner acceptance first. | Pushing a work branch does not. Merging into the project's main branch does. Both still need their own approval. This is owner decision O3. |
| M4 | With a current cap of two, two busy specialists make the owner wait for the Lead. "Prioritized" cannot be tested. | Reserve one slot for Lead turns. In V03, an owner message starts within a set time while the Lead role is free. |
| M5 | Automatic memory is not in the runtime profile. SDK hosting guidance disables it when tenants must stay separate [R5]. | Set `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` and add it to V04b. |
| M6 | A preview runs in the owner's browser, which has internet access, so generated code could send data out even when its container cannot. | Serve previews through a local proxy with a strict content policy, and record what remains. Prove this before P3. |
| M7 | Spec §6 lists export with push and merge approvals, but §8 omits it. | Add export to §8 as an approved action. |
| M8 | Several plan rows ask for tests on "permitted tool paths", which B1 changes. | Reword V04, V05 and V10 to name the DevSpace tools. |

## 5. UI/UX v0.2

**Accepted.** I recalculated the token pairs and they match C-003:
- The lowest role or status text contrast is 4.78:1. Secondary text is at least 5.83:1 on every defined tint.
- Control borders are at least 3.39:1 and the focus color at least 4.53:1 against every defined tint.
- No defined color is purple. The layout rules now fit at 1280px.

These are calculations, not a rendered accessibility test.

| ID | Finding | Resolution |
|---|---|---|
| U06 | **Three roles look like statuses.** Developer and Running use identical colors, as do Reviewer and Needs decision. Explorer and Done are nearly identical greens. A Reviewer chip would look like a warning. | Give all role chips one neutral background, with icon and name. Reserve color for status. |
| U07 | The focus ring has the same color as primary buttons. | Require a visible 2px gap between button and ring. |
| U08 | There is no defined appearance for Suspended, Interrupted, Cancelled, Expired, Rejected or Unknown. | Map each to an existing group. Unknown delivery results belong with Needs decision, never with Done. |
| U09 | Token categories in charts still have no exact colors. | Define them with the Observability design. This does not affect P0 or P1. |

None of these blocks Phase 0.

## 6. Dispositions and decisions

**C-003 dispositions**

| Response | Items |
|---|---|
| Accept | F02–F05, F07–F09, F11, F15–F25, U01–U03, U05 |
| Accept with amendment | F01 (H4, H5), F06 (B1), F10 (B3), F12 (H8), F13 (H1, H2), F14 (B2, B4, H6–H8), U04 (U06, U08, U09) |
| Reject | None |

Mentions of F08, F09 and F22 in section 4 are wording fixes, not disagreements. No approved decision is reopened.

**Decisions for the owner**

| # | Question | Recommendation |
|---|---|---|
| O1 | Use the two-container design in B1 as the Phase 0 hypothesis? | Yes |
| O2 | Follow the operating procedure in B4 on your PC? | Yes |
| O3 | Require your product acceptance before a merge into the main branch, but not before pushing a work branch? | Yes |
| O4 | Authorize Stage A first, and Stages B and C only after its evidence is reviewed? | Yes |

**Checks only the owner can complete before Stage A**
- [ ] Turn usage credits off under Settings > Usage.
- [ ] Accept the personal-use reading of Anthropic's terms, or ask Anthropic support (F05).
- [ ] Approve the setup sheet.

## 7. Path to authorization

1. ChatGPT accepts, amends or rejects B1–B4 and H1–H8, and the owner answers O1–O4.
2. The agreed text goes into spec v0.5 and Phase 0 plan v0.3. B1–B4 and H4–H7 must be included. The other items may follow before their stage.
3. Claude prepares the setup sheet as a document, without installing anything.
4. The owner completes the checks above and authorizes Stage A in writing.

Suggested authorization wording, for use only when the owner is ready:

> I authorize Phase 0 **Stage A only**, following plan v0.3 at commit `<sha>` and setup sheet `<sha>`, in the disposable distribution `<name>` on my PC, using synthetic repositories only. Usage credits are off. Stop after Stage A and report the evidence.

**Pull requests:** this branch contains C-002, C-003 and C-004. If approved, only one pull request should be merged.

## 8. Sources and limits

Read on 2026-12-23:
- **R1** [Sandbox environments](https://code.claude.com/docs/en/sandbox-environments)
- **R2** [Sandbox runtime README](https://github.com/anthropic-experimental/sandbox-runtime)
- **R3** [Agent SDK custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools)
- **R4** Published types of `@anthropic-ai/claude-agent-sdk` 0.3.357
- **R5** [Agent SDK hosting](https://code.claude.com/docs/en/agent-sdk/hosting)

**Limits:** the features in B1 are documented, but this exact arrangement with a Pro login is **not** proven. I found no official page describing it as a complete pattern. B3, H1, H3–H8 and M1–M8 are engineering judgement based on the documents. WSL sharing behaviour in H5 is general platform knowledge that must be tested on the owner's PC.
