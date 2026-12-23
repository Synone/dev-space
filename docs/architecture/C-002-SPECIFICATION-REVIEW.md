# C-002 — Specification review (response to C-001)

- **Author / date:** Claude, 2026-12-23
- **Review status:** Submitted for joint review. Nothing here is an approved decision.
- **Reviewed baseline:** `main` at `5a1c2bc` (decisions D01–D13, technical spec v0.3, UI/UX v0.1, five mockup images, roadmap, Phase 0 brief)
- **Companion:** [Phase 0 validation plan](PHASE-0-VALIDATION-PLAN.md)
- **Not done:** no scaffolding, installation, agent run, account test or Windows test. Everything below comes from reading the documents, official vendor documentation and published package types. Section 9 lists the sources.

References such as `spec §8` mean the technical specification v0.3, and `UI §5` means the UI/UX handoff v0.1.

## 1. Verdict

The product direction is sound and I agree with D01–D13 as goals. The baseline should **not** be accepted as written, because four items need a decision or a correction first:

1. **Native Windows does not currently have a supported sandbox for autonomous runs** (F01). I recommend a dedicated, hardened WSL2 distribution with one container per run.
2. **A linked Git worktree gives a worker access to the shared repository metadata** (F02). I recommend that workers get a standalone clone and that the trusted Git service owns the real worktree and commit.
3. **"No paid fallback" is not guaranteed by using a Pro login** (F03). It needs an account setting, a scrubbed environment and a runtime check.
4. **Four concurrent agents on Pro may be technically possible and still impractical** (F04). Pro limits are shared with the owner's normal Claude use, and no numeric allowance is published.

Phase 0 should also be split, so that the cheap tests that could stop the project run first (F14).

## 2. Approved scope versus proposed choices

| Area | Owner decision | Still only a proposal |
|---|---|---|
| Host | Local-first Windows PC (D01) | Native, WSL2, container or VM |
| Capacity | Up to four executing agents (D09) | One execution per role; how waiting runs hold slots |
| Git | Isolated worktrees, automatic local commits, approval before every push or merge (D10) | How isolation is built; who creates the commit; PR creation policy |
| Funding | Claude Pro, no paid fallback (D13) | SDK as the runtime; how paid use is prevented |
| Interaction | Lead only; four modes (D07) | Default mode; what counts as "low-risk"; who accepts finished work |
| Design | Studio Canvas, light and dark (D05) | Every layout, token value and mockup detail |
| Stack | None | Angular, NestJS, PostgreSQL, Prisma, Cytoscape.js, ECharts, Monaco |

Two proposals are already written as if approved. Acceptance test A04 ("same role never duplicates") and gate V03 encode the one-execution-per-role proposal. UI §5 has the reverse problem: it calls the four modes "proposed", although D07 approved them.

## 3. Agreement

I agree with these and recommend accepting them:

- The engine schedules separate, identifiable role runs, with no untracked nested agents.
- Database task state is authoritative, and the provider session is not.
- Handoffs are typed and validated. A successful process does not mean a successful task.
- Reviews and approvals bind to exact commits, and a changed commit invalidates them.
- Only a separate executor can change a remote. Uncertain outcomes are reconciled before any retry.
- Modular monolith, REST for commands, SSE for streaming, and no microservices or Redis.
- Opening a preview in a new tab is the baseline, and embedding is optional.
- No invented progress, quota or billing figures.

## 4. Findings

**Blocking:** resolve before the baseline is accepted. **High:** resolve before the affected phase. **Medium:** correct in the next specification revision.

### Blocking

#### F01 — The host boundary is undecided, and native Windows does not meet the spec's own rule
*spec §8, §13; V04; disagreement with leaving native Windows as an equal candidate*

- Claude Code's Bash sandbox runs on macOS, Linux and WSL2 only. Anthropic's page on sandbox environments directs native Windows hosts to WSL2, a container or a VM [S5, S6].
- The Bash sandbox covers shell commands and their children. File tools, MCP servers and command hooks run outside it. The documentation says it "isn't a security boundary" and is "not sufficient for fully unattended runs" [S5, S6].
- Anthropic's separate sandbox runtime does have native Windows support, labelled **alpha**. Its README documents egress gaps: a process that changes its thread token before opening a socket is not fenced, and neither is SMB traffic [S8].
- WSL2 with default settings is not a boundary either. Launching Windows programs from Linux (`interop`) and mounting `C:` under `/mnt` (`automount`) are both on by default [S9].

| Option | Strengths | Weaknesses | View |
|---|---|---|---|
| A. Native Windows with permission rules | Simplest; existing repositories stay in place | No OS containment | Read-only modes at most |
| B. Native Windows with the alpha sandbox runtime | No Linux layer | Alpha, documented egress gaps, some Windows TLS clients fail | Re-evaluate later |
| C. WSL2 with only the Bash sandbox | Supported and light | File tools, MCP and hooks stay outside | Not sufficient alone |
| **D. Dedicated WSL2 distribution, one container per run** | Covers the whole agent process; per-run mounts and egress | More setup; repositories must be imported; shares the WSL kernel | **Recommended** |
| E. Full VM | Strongest boundary | Heaviest on memory and preview access | Fallback if D fails |

**Resolution:** adopt D as the P0 hypothesis, with `interop` and `automount` disabled, a non-root user, no Docker socket in workers, and default-deny egress. If neither D nor E passes, autonomous writing stays off, as the spec already requires.

**Consequence the spec misses:** with `C:` unmounted, "import an authorized local repository" (PRJ-01) becomes a controlled copy into the Linux filesystem. The owner's Windows checkout stays untouched, but finished work reaches it only through an approved push or an explicit export. The onboarding journey must say this.

#### F02 — A worktree exposes shared Git metadata to the worker
*D10; spec §4, §8*

A linked worktree uses the main repository's `.git` directory. To commit from inside it, a worker needs write access to shared objects and refs. The sandbox documentation separately advises blocking the main repository's `.git` folder in a linked worktree [S7]. The spec asks for both worker commits and protected shared metadata, and one mount cannot provide both.

**Resolution:**
1. The worker container gets a standalone clone of one branch, with no remote configured.
2. The trusted Git service imports the result as data, checks the paths and creates the commit in the real isolated worktree. It ignores the clone's configuration and disables hooks, filters and external diff tools.
3. The resulting SHA is the one reviewed and approved.

This keeps D10's visible behaviour, but the owner should confirm the interpretation. The alternative, mounting files without `.git` and offering read-only Git tools, is stricter but removes normal Git commands from the agent.

#### F03 — A Pro login does not by itself prevent paid usage
*D13; spec §10; A13; V01*

- With a plan sign-in, Agent SDK use draws from the subscription limits. The separate monthly API credits exclude Pro [S1, S3].
- If usage credits are enabled on the account, Claude Code can use them after the plan limit [S2].
- `ANTHROPIC_API_KEY` ranks above the subscription login and is always used in non-interactive mode when present [S4].
- On Pro, Fable models run only on usage credits [S2].

**Resolution:** all of these are required, and any failure stops dispatch.
1. The owner turns usage credits off under Settings > Usage.
2. Runs start with an explicit minimal environment containing no API-key, gateway or cloud-provider variables.
3. Before work, DevSpace checks the reported account type and that no API key is in use.
4. DevSpace stops if a rate-limit event reports overage in use. The published types include `isUsingOverage`, `overageInUse` and `overageEnabled` [S10].
5. Only an explicit model list is allowed, and it excludes credit-only models. The plan's actual models are recorded in P0.

These checks detect paid use early. Only the account setting prevents it.

#### F04 — Four concurrent agents on Pro is a capacity risk, not only a scheduling problem
*D09, D13; spec §4; V03*

Pro has a five-hour limit and a weekly limit, shared across Claude and Claude Code, with no published token figure [S2]. Each role run also loads its own context. DevSpace could therefore consume the owner's ordinary Claude allowance.

**Resolution, without changing D09:**
- Keep four as the hard maximum and add a lower, adjustable **current limit**.
- Reserve part of the allowance for the owner. New work pauses at a configurable threshold when the provider reports utilization.
- P0 measures how much of the window a small standard task uses. If results are poor, the owner chooses between lower concurrency, a different plan or a different funding decision.

#### F05 — Subscription use is documented for the SDK, but this exact case is not explicitly addressed
*D13; spec §3 module 12, §8*

The help page confirms that signed-in SDK usage draws from the plan [S1]. The legal page says advertised limits assume "ordinary, individual usage of Claude Code and the Agent SDK". It also says that people building products or services should use API keys, and that third-party developers may not offer Claude.ai login or handle users' credentials [S4].

My reading is that a personal tool run by its owner, on the owner's own account, fits. The page does not say so directly, and account testing cannot settle a policy question.

**Resolution:**
- The owner accepts this reading or asks Anthropic support before P1.
- Sign-in happens only in the unmodified official Claude tool. DevSpace never shows a Claude login, stores a token or proxies one.
- Sharing or hosting DevSpace for other people is out of scope under D13 and would need API-key funding.

### High

#### F06 — "No credential access" cannot be fully true for Claude's own login
*spec §8; V04*

The agent process needs its login, stored in a credentials file on Linux and Windows [S4]. Newer sandbox versions hide Claude's token files from shell commands, but the Read tool needs its own deny rule [S7]. In a container, code run by the agent may still reach the token.

**Resolution:** restate the rule as "no credential other than the run's own Claude login". Then add a Read deny rule, an inner shell sandbox if it works in the container, and restricted egress, and record what remains. Avoid the one-year `setup-token` unless the normal login cannot work, because it is a long-lived secret. Do not inject the login through a custom proxy, given the credential-handling rule in F05.

There is also a design conflict to test. Credentials and session files both live under `CLAUDE_CONFIG_DIR`, so separate directories per project imply separate logins, while one shared directory weakens project isolation and may cause token-refresh races.

#### F07 — SDK defaults would run code from an untrusted repository
*spec §5, §8*

- When `settingSources` is omitted, user, project and local settings all load. The types warn that project files can then run commands, such as hooks, without asking [S10].
- `allowedTools` pre-approves tools. It does not restrict the agent to them [S11].
- Tools approved by a rule never reach the `canUseTool` callback, so that callback cannot serve as the audit point [S11].

**Resolution — a mandatory runtime profile:** `settingSources: []`, strict MCP configuration, an explicit `tools` list without the Agent tool, explicit deny rules, no plugins, and no bypass mode. A `PreToolUse` hook records every request. Because `CLAUDE.md` is then not loaded, DevSpace passes in the owner-approved copy of the repository instructions. That matches the spec's precedence rules.

#### F08 — One Lead slot can block the owner
*D07, D09; spec §4*

The owner can only talk to the Lead, there is one Lead execution, and a run waiting for approval keeps its slot. A Lead waiting on project A would therefore silence project B. Also, the standard template is sequential, so four agents run together only when several sessions are active.

**Resolution:**
- Lead runs are short turns. The workflow engine, not a waiting Lead process, tracks specialists and wakes the Lead on events.
- A decision needed from the owner ends the run with `needs_decision`, and a later turn resumes the session. No run sits waiting for hours.
- Owner messages get priority for the Lead slot.
- Accept one execution per role for the MVP and revisit it with measured data. Keep the limit configurable.

#### F09 — The task state machine models review and acceptance twice
*spec §6; UI §6; mockup 03*

Review and acceptance are states of a task ("Review required", "Ready for acceptance") and also separate tasks (T-043, T-044). "Awaiting approval" comes before "Completed", although push and merge approval concerns delivery, not task completion. "Suspended" is listed as terminal but can be resumed. Dependencies point to a specific task revision, with no rule for dependents when a new revision appears.

**Resolution:**
- **Task:** Proposed → Ready → Queued → Active → Validating → Done, plus Blocked, Paused, Cancelled and Superseded.
- **Review and acceptance** are always their own tasks.
- **Delivery** (push, merge) is a separate record with its own approval and outcome.
- **Run:** Suspended is resumable and releases its slot only after the process has exited.
- A new task revision moves unstarted dependents to it and marks completed dependents stale.

#### F10 — A moving base branch could invalidate reviews endlessly
*spec §2 GOV-01, §7, §8; A08*

Any base change invalidates a review, so two active sessions can keep invalidating each other. An approval to merge also needs to cover the **merge result**, which the reviewer may never have seen.

**Resolution:** review the task commit against its recorded base. At delivery, build the candidate merge result in isolation and run the required checks on it, then bind the approval to the source SHA, destination SHA and result tree. If the base moved without overlapping files, rerun the checks and show the change. If files overlap or conflict, require a new review.

#### F11 — A separate preview port does not isolate the management session
*spec §2 PROD-01, §8; V08; A16*

Different ports are different origins, but cookies are not separated by port, and `SameSite` treats ports on the same host as one site. A preview on `localhost:5173` could receive cookies set by DevSpace on `localhost:4200`.

**Resolution:** use a different **hostname** for previews, host-only cookies, and a required custom header or token on every mutation. Check both `Origin` and `Host`; the `Host` check also covers DNS rebinding. Runner and preview containers must have no network route to the management API, so an agent cannot approve its own request.

#### F12 — Dependency installation for agent work is missing
*spec §2 PROD-01, §8*

The spec covers installation for previews only. A Developer in a clean isolated workspace cannot run tests without dependencies, and installation both executes third-party scripts and needs network access.

**Resolution:** add an explicit provisioning step that installs from the committed lockfile, with install scripts disabled by default, in a separate container that has registry access only. Its result is given to the worker. A lockfile change or a needed install script requires approval.

#### F13 — Web research plus private code is an exfiltration path
*spec §5, §8; V10; A14*

An Explorer that reads private code, reads untrusted pages and can make outbound requests can be tricked into sending data out. Domain rules reduce this but do not remove it: the documentation warns that a command can send anything it reads to an allowed host, and names `github.com` as too broad [S5, S7].

**Resolution:** a run gets either private repository access or open web access, not both. The Lead joins the results through validated artifacts. An exception needs a narrow approved domain list.

#### F14 — Phase 0 is too broad, and the roadmap delivers usable value late
*Phase 0 brief; spec §11; roadmap*

- V05, V06, V09 and V11 largely test product code that does not exist yet. Building it for P0 would mean implementing much of P2 and P3 first.
- P3 needs approvals, but the Approvals screen arrives in P4. P1 asks for acceptance of Overview and Command Center before P2 provides real data.

**Resolution:** run P0 in three stages with early stop points, as set out in the [validation plan](PHASE-0-VALIDATION-PLAN.md). Then make the first product milestone a thin end-to-end slice: one project, Lead plan, Developer change, independent review, approval and one push, with plain screens. Broader dashboards, previews and visual polish follow.

### Medium

| ID | Finding | Recommendation |
|---|---|---|
| F15 | **Usage totals can double count.** `usage` excludes subagents, `modelUsage` is cumulative, and a resumed session continues from its earlier total [S10, S12]. | Use `modelUsage`, store the difference per run, keep cache reads and writes separate, and mark crashed runs incomplete. |
| F16 | **Quota display is more possible than the spec assumes.** The SDK types include a rate-limit event with window, utilization and reset time [S10]. | Show it as "reported by Claude" with a timestamp, otherwise "unknown". Never derive it from tokens. Avoid the usage method explicitly marked experimental. |
| F17 | **Raw transcripts exist regardless of policy.** The SDK stores local session files, and resume depends on them [S13]. | Cover them in retention, backup, deletion and redaction rules. If one is missing, start a new session from DevSpace's own records. |
| F18 | **PostgreSQL is more than one owner on one PC needs.** | I prefer SQLite with one writing process and a small jobs table: simpler install, and backup of one database file. PostgreSQL is acceptable if separate processes must write. Decide after P0; do not adopt both a queue library and a custom queue. |
| F19 | **Cytoscape.js is a weak fit** for card-like, keyboard-accessible nodes, because it draws on a canvas. | Built-in templates are small. Use HTML nodes with SVG connectors, and consider an Angular flow library only if custom authoring is approved. |
| F20 | **Runtime versions will drift.** Prisma's `latest` npm tag currently points to a release candidate [S14]. | Pin exact versions in P0 and upgrade deliberately. Prefer plain SQL migrations or a stable ORM release. |
| F21 | **"Approved low-risk task" is undefined**, so Execute can bypass planning at the Lead's discretion. | Define it by policy, such as allowed paths, size and no dependency, schema or configuration change. Otherwise require an approved plan. |
| F22 | **Final acceptance authority is unclear.** Mockup 03 assigns it to the Lead. | The Lead checks completeness, and the owner accepts through the delivery approval. |
| F23 | **Missing operating requirements:** sleep, reboot, Windows updates, disk limits, cleanup of clones and containers, and whether WSL stays running after the browser closes. | Add requirements and test the background lifetime in P0. |
| F24 | **No threat model, secret scanning or success measure.** | Add a one-page threat model, scan before commit and before log storage, and define what makes DevSpace better than using Claude Code directly. |
| F25 | **"Pause" has no direct SDK equivalent.** The SDK offers interrupt and close. | Define pause as stop dispatch, interrupt, confirm process exit, then resume the session later. |

## 5. UI/UX review

The written UI specification is strong, and it should win over the mockups as stated. I checked contrast by calculation and the mockups by eye.

### Token and layout problems

| ID | Finding | Recommendation |
|---|---|---|
| U01 | Secondary light text is 4.77:1 on the canvas but **4.35:1 on lavender and 4.24:1 on sand**, below 4.5:1 for normal text. | Use primary text on tinted surfaces, or a darker secondary tone. |
| U02 | White on the dark accent `#91B4A2` is **2.27:1**. | Dark-theme primary buttons use dark text; `#1A1F1D` gives 7.36:1. |
| U03 | Borders are 1.05–1.63:1 in both themes. That is fine for decoration, not for identifying inputs. | Add a stronger control-border token of at least 3:1. |
| U04 | There are no values for role, status, focus, error, disabled or chart colors. | Add them for both themes, with tested foreground pairs. |
| U05 | Command Center does not fit at 1280px. The minimums are 220 + 210 + 560 + 300 = **1,290px** before gaps. | Below 1440px, collapse the sidebar to 64px. At 1280px and below, open the inspector as a drawer. Define behaviour below 1024px. |

### Mockup inconsistencies

| Mockup | Observation | Follow instead |
|---|---|---|
| 02 | Acceptance says "meets the objective **and merge**", implying a merge without its own approval. | D10: merge is a separate approved action. |
| 02 | The composer shows Execute already selected. | Default to Discuss. Entering Execute is explicit, shows its scope and does not persist into new sessions. |
| 02 vs 03 | "In progress" is amber in 02 and blue in 03. "Queued" is lavender in 02 and amber in 01 and 03. | UI §2: running is blue and queued is neutral. |
| 02 vs UI §2 | Developer is sand and Explorer is lavender. | Developer blue, Explorer teal. |
| All | Lead, Explorer and Reviewer icons differ from the written network, compass and shield. Navigation icons, breadcrumb separators and search style also change between screens. | One icon set and one shell. |
| 01 | "Running tasks 2", but one listed task is running. Explorer shows "Researching" while its listed task is complete. | All panels read the same state. |
| 01 | "Implementing", "Researching" and "Planning" appear as statuses, and Reviewer waits for "approval to review". | Use the canonical states. Reviewing needs no owner approval. |
| 02 | The Lead says three tasks; the plan shows four steps and two cards. The Context tab and runner status are absent. | Matching counts, and the full UI §5 inspector. |
| 04 | A single "Cache" series, no role, model or session filters, and "Model family" instead of an exact model. | UI §7. Keep cache reads out of the headline total, because they can dominate it. |

### Missing states and acceptance checks

Needed before the affected screen is accepted: dark versions of the four screens; the four missing screens, with **Approvals first** because the safety model depends on it; and states for a limit reached, sign-in expired, paid usage detected, stale approval, unknown push result and interrupted run.

Proposed checks, in addition to UI §9:
1. Automated contrast tests pass for every token pair in both themes, with text at 4.5:1 and controls at 3:1.
2. No horizontal scrolling at 1280, 1440 and 1920px, or at 200% zoom.
3. The full approval journey works by keyboard, and focus returns correctly from drawers.
4. The canvas and its list alternative expose the same tasks, states and actions.
5. An approval shows the action, exact commit, destination, checks and expiry **before** its button. The button is disabled when the approval is stale.
6. Status is understandable without color, and streaming text does not flood screen readers.
7. For one fixture dataset, counts match across Overview, Workflows and Observability.

## 6. Documented versus still to be proven

| Topic | Documented | Needs account or machine proof |
|---|---|---|
| Plan funding | Signed-in SDK use draws from plan limits | It works on this Pro account; actual consumption |
| Models | Fable needs usage credits on Pro | The exact models available, including Opus |
| Paid fallback | Credits can be disabled; keys override the login | No paid usage before, during and after P0 |
| Concurrency | No supported figure found | Four live runs; behaviour at a limit |
| Isolation | Sandbox coverage and platforms | That option D contains every tool path on this PC |
| Sessions | Resume restores conversation, not files | Resume after container and PC restarts |
| Usage fields | Published types and accounting rules | Values actually emitted on Pro |

## 7. Decisions needed from the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | Test a dedicated WSL2 distribution with per-run containers as the runner? | Yes |
| Q2 | May "isolated worktree" (D10) mean a worker clone plus a trusted worktree and commit? | Yes |
| Q3 | Will you turn usage credits off, and accept or verify the personal-use reading in F05? | Yes, before P0 |
| Q4 | Keep four as the maximum, with a lower adjustable limit and a reserve for your own use? | Yes |
| Q5 | One execution per role for the MVP? | Yes, configurable |
| Q6 | Who gives final acceptance? | You, through the delivery approval |
| Q7 | SQLite or PostgreSQL? | SQLite; decide after P0 |
| Q8 | Adopt staged P0 and an early end-to-end slice? | Yes |

Q1–Q4 and Q8 are needed before P0. The others can wait until P1.

## 8. Proposed document changes after agreement

- **Decisions register:** record the answers to Q1–Q8 with dates.
- **Technical spec v0.4:** F01–F25, mainly §3, §4, §6, §8, §10 and §11.
- **UI/UX v0.2:** U01–U05, the canonical states and the default mode.
- **Phase 0 brief:** point to the staged plan.
- **CLAUDE.md:** replace the C-001 assignment, which is now complete.

I have made none of these changes, because they depend on joint agreement.

## 9. Sources and limits

Read on 2026-12-23. Provider policy and package behaviour can change, so re-check them at the start of P0.

- **S1** [Use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- **S2** [Manage usage credits](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans), [Claude Code with your plan](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan), [Pro plan](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan), [Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)
- **S3** [Monthly API credits](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans)
- **S4** [Authentication](https://code.claude.com/docs/en/authentication), [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- **S5** [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- **S6** [Sandbox environments](https://code.claude.com/docs/en/sandbox-environments)
- **S7** [Sandbox reference](https://code.claude.com/docs/en/sandbox-reference), [Secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment)
- **S8** [Sandbox runtime README](https://github.com/anthropic-experimental/sandbox-runtime), including its Windows (alpha) section
- **S9** [WSL configuration](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
- **S10** Published type definitions of `@anthropic-ai/claude-agent-sdk` 0.3.357, read as text without installing or running the package
- **S11** [SDK permissions](https://code.claude.com/docs/en/agent-sdk/permissions), [TypeScript reference](https://code.claude.com/docs/en/agent-sdk/typescript)
- **S12** [Cost tracking](https://code.claude.com/docs/en/agent-sdk/cost-tracking)
- **S13** [Sessions](https://code.claude.com/docs/en/agent-sdk/sessions)
- **S14** npm registry metadata

**Limits:** some long documentation pages were only partly readable, so I left out claims I could not confirm. In particular, I found no direct statement on which Opus models Pro includes, whether usage credits are on by default, or how plan-limit errors appear in the SDK on Pro. F08–F14 and F18–F25 are mainly engineering judgement. Cookie behaviour in F11 is standard browser behaviour and was not tested here.
