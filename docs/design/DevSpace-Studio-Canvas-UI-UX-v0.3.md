# DevSpace — Studio Canvas UI/UX handoff
**Version:** 0.3 · C-005 review candidate · 23 December 2026  
**Status:** Studio Canvas hybrid, cool and refreshing, no purple, light/dark approved. Exact tokens, component states and revised screen layouts proposed for joint review. No application implementation authorized by this document.

## 1. Intent and ownership
DevSpace is a local-first Windows web workspace for a single product owner working with one logical engineering team: Lead, Developer, Explorer, Reviewer. Claude is responsible for implementation; ChatGPT supplies requirements, architecture and UI/UX proposals. The owner communicates only with the Lead. Specialist work is visible via structured assignment, handoff, artifact and execution records, not a separate user-facing chat with each specialist. Agents may work autonomously within enforced approval boundaries. Existing repositories and new projects are supported. Claude Pro subscription mode is the intended inference funding; validate account/runtime capabilities separately before integration.

Studio Canvas is the selected visual identity, combining the calm modular studio style with an architectural workflow canvas and compact, meaningful engineering observability. The four generated concept images correspond to Overview, Command Center, Workflow Canvas and Observability. They are visual references, not pixel-accurate specifications, live account data or an authority on product behavior. Historical images (v0.1) retain outdated purple/role colors and inconsistent states; intentionally not recolored in this review. Follow v0.3, the decision register and v0.5 requirements, not their obsolete details.

## 2. Design system — Studio Canvas / Ocean Studio
Modern cool and refreshing deep ocean teal, blue-gray and white space. Avoid purple, lavender, violet and purple-leaning accent colors in both modes. Use warm amber/red sparingly for semantic warning/error cues, never as decorative page accents. Keep the hybrid architecture canvas + quiet studio hierarchy. Ocean Studio is the initial theme family with light/dark modes; theme families are extensible through semantic tokens (no theme editor required in MVP). Theme preference Light / Dark / System and future family preference are independent and stored locally; no theme should change task state.
Use semantic token aliases, not raw component colors. Base palette (proposed exact values):

| Token | Light | Dark |
|---|---|---|
| Canvas | #F4F8FA | #101A21 |
| Surface | #FFFFFF | #18252E |
| Primary text | #18333A | #E5EFF2 |
| Secondary text | #465E68 | #A7BBC4 |
| Decorative divider | #D6E2E7 | #31444F |
| Control border | #70828C | #8498A2 |
| Primary accent | #08777C | #69D9D9 |
| On-accent text | #FFFFFF | #102328 |
| Focus ring | #08777C | #69D9D9 |
| Accent tint | #E0F3F2 | #173B3E |
| Muted surface | #EDF2F5 | #253640 |

Role and status tokens (foreground / background); all role chips share neutral color, unique icon and explicit name. Color communicates operational state, not role identity: always label + icon, never color alone. Chart mappings are separate semantic chart tokens, not badges.

| Role/token | Light fg / bg | Dark fg / bg | Icon |
|---|---|---|---|
| Lead | #465E68 / #EDF2F5 | #A7BBC4 / #253640 | network |
| Developer | #465E68 / #EDF2F5 | #A7BBC4 / #253640 | code |
| Explorer | #465E68 / #EDF2F5 | #A7BBC4 / #253640 | compass |
| Reviewer | #465E68 / #EDF2F5 | #A7BBC4 / #253640 | shield-check |
| Neutral (proposed, ready, queued, idle, paused, suspended, cancelled, superseded) | #465E68 / #EDF2F5 | #A7BBC4 / #253640 | clock or state-specific |
| Active / running / validating | #205D9B / #E5F0FC | #9AC6FF / #203A54 | activity |
| Done / passed | #176A43 / #E3F4E9 | #83D7A6 / #1B3B2D | check-circle |
| Needs decision / awaiting approval / blocked: owner_decision / stale flag / interrupted / expired / unknown delivery | #895211 / #F8EDDC | #F3CF8F / #42351E | alert-circle |
| Blocked (other causes) / failed / prohibited / rejected | #A12536 / #FBE8EB | #FFABB4 / #472B34 | alert-triangle |
| Disabled | #586D76 / #EDF2F5 | #91A3AC / #253640 | state-specific |

Chart series have a separate semantic theme mapping, not role badge or status color: proposed exact token categories are input teal #08777C / #69D9D9, output blue #205D9B / #9AC6FF, cache read slate #465E68 / #A7BBC4, cache write ochre #895211 / #F3CF8F (light/dark). Per-role chart series use their own legend mapping from these four chart colors (Lead, Developer, Explorer, Reviewer respectively), clearly labeled and differentiated with line styles/patterns/dots and direct values. Never imply a role's series represents a task status or mix units. Calculated series foreground contrast against listed Surface: light 5.33/6.77/6.86/6.41:1, dark 9.33/8.86/7.85/10.52:1 (input/output/cache read/cache write); not adjacent series contrast. Refine chart layout during Observability design and check all marks/adjacent fills/tooltips/contrast; tokens are proposals. Preserve input/output/cache read/cache write separate fields; no cache conflation. Use control-border not decorative-divider to identify controls; focus ring with visible 2px offset/gap from button/control and adjacent contrast check including tinted states; use spacing/shape + text for selected state. On dark primary accent use dark on-accent text, not white. Do not place secondary text on arbitrary untested tints.

**Calculated contrast (sRGB luminance, draft tokens; not a rendered/accessibility audit):** primary on canvas 12.49:1 / 15.07:1 (light/dark); secondary on canvas 6.42:1 / 8.85:1; secondary on accent tint 5.97:1 / 6.09:1; on-accent 5.33:1 / 9.69:1; control border vs surface 3.99:1 / 5.21:1, vs canvas 3.74:1 / 5.87:1; focus vs surface 5.33:1 / 9.33:1; named role/status foregrounds on their own backgrounds min 4.78:1 across both themes (incl. disabled). These spot checks meet the intended 4.5:1 text and 3:1 control targets; verify all actual component pairs, focus, hover, active, tint, icon, chart and zoom states before acceptance. Do not assume full compliance from tokens alone.

- Headings: Manrope semibold; page 28–32px, section 18–20px. Body/chat Inter 14–15px, technical IDs/code/paths JetBrains Mono 12–13px; system fallbacks, locally packaged fonts where licensed.
- 4px spacing grid (4/8/12/16/20/24/32px), cards 16–24px, controls 8px and panel 12px radius, subtle borders, no heavy shadows or redundant nested cards.
- Motion 150–220ms, respect reduced-motion and never imply unmeasured progress. Status from canonical task/run/delivery/approval state plus reason/flag only; verbs such as implementing/researching are activity details. Stale is flag with source/reason, not a task state; unknown/expired/interrupted are attention states and never Done. A normally ended needs_decision run can be Succeeded while task still Blocked: owner_decision. Explicitly distinguish requested/acknowledged/actual stop.
- All controls real, meaningful or explain unavailable. Avoid decorative numbering, duplicate headings, fake badges/metrics, dummy progress and filler. One icon set, navigation style, breadcrumbs and search.
- Desktop-first 1440px+; at widths below 1440 collapse global sidebar to ~64px as necessary; at 1280 and below inspector opens as drawer, session rail collapsible. Below 1024 use single primary panel with session drawer and dedicated inspector/approval sheet. At 200% zoom apply responsive behavior without horizontal page overflow. Long technical content can scroll inside a designated region. Maintain sticky composer, independent conversation scroll, accessible focus return; persist panel widths and theme preference.

## 3. Application shell
Left sidebar: Overview, Command Center, Projects, Workflows, Agent Team, Approvals, Observability; Settings and team pause at bottom. Proposed navigation may be revised following review: Products is a Projects subview with cross-project gallery, not eliminated.
- Expanded sidebar ~220px, collapsed ~64px. Top bar displays breadcrumb/context, global search, notifications and current user; runner connection status when relevant.
- Optional resizable right inspector ~360px; preserve user preference, set accessible minimum/maximum constraints, provide a close button. On narrow layout use a drawer with correct focus handling.
- Global search includes projects, sessions, tasks, artifacts and decisions; only display results from authorized workspaces.
- Notifications are actionable and linked to source record, not an unstructured second chat.
- Team pause first stops dispatch; requests safe checkpoint/cancellation where supported. Distinguish requested pause from confirmed pause, and show non-cancellable operations. Never promise rollback from pause.

## 4. Overview
Purpose: answer what is happening, what needs attention and what has been delivered.
1. Summary row: active projects, running tasks, completed tasks within selected period, pending approvals. Each opens filtered records.
2. Today's work table: task, project, owner, status, latest meaningful activity. Prioritize blockers and relevant work; no invented progress.
3. Agent team roster: role, current state, active assignment/project, drilldown to current run. Distinguish idle, waiting on approval, queued, executing and disconnected.
4. Needs attention region: decision required, blocked work, runtime failure or observed usage-limit event. Show exact reason, project, scope, review link, not blind approve.
5. Progress: selected project milestones or completed/total tasks with clearly named denominator; no AI-guessed completion percentages.
6. Recent activity: timestamp, role/actor, event, linked object.
7. New session opens project selection and session creation; no agent dispatch until authorized execution mode and policy allow it.

## 5. Command Center
Purpose: sustained conversation with the Lead and transparent task collaboration.
- Global sidebar, independent project-grouped session rail (~210–260px), flexible conversation (~560px+ preferred), optional inspector (~300–360px).
- Session search, New session, status + project + branch in header; allow multiple open sessions without requiring simultaneous runs.
- User messages and Lead responses only. Specialist results appear as expandable delegation/handoff cards: role, task ID/title, status, start/end time when known, artifacts, View execution. No specialist direct chat controls.
- Message composer: attachments subject to project policy, text input, approved interaction modes Discuss (no file changes), Plan (prepare proposals), Execute (authorized work dispatch), Audit (read-only evaluation), send/stop based on state. New sessions and mode reset default to Discuss. Execute requires explicit scope/plan authorization, shows intended effects and never auto-persists to a new session. Do not place acceptance and merge in a single action. Lead completeness check is not owner acceptance or delivery approval. Owner-turn queue, active cap and reserved Lead slot visible if waiting; eligibility/runner conditions explain delay.
- Right inspector tabs Plan, Artifacts, Context (or equivalent): objective, acceptance criteria, task dependencies, unresolved decisions, branch/commit and artifacts; runner connectivity, actual capacity and usage-limit/auth/paid-risk alerts.
- When new requirement arrives during active work, Lead can propose queue after current work, pause and replan, or cancel and supersede. Preserve history and obtain approval if required.
- Stream outputs progressively with acknowledgement, reconnection indicator and stable message IDs; reconnect to persisted records, do not duplicate sends. Background work continues when the browser closes if the backend remains running.
- Pause/retry/continue operations respect permissions, allowed transitions and actual runner status.

## 6. Workflow Canvas
Purpose: visible dependencies and inspectable executions.
- Project/session selector, view switch Canvas / Board / Timeline; all three views represent the same persisted tasks, not separate task copies.
- Canvas with accessible HTML task nodes and SVG connectors, subtle dotted grid, fit-to-view, zoom/pan, minimap when useful, keyboard-accessible list fallback; avoid crossing text and clipped connectors.
- Node: task ID/name, role, state, dependency/review indicator and actual progress evidence when available. Edges explicitly point from prerequisite to dependent. Include parallel branches and retry/revision paths without falsely presenting mandatory stages. For the mock PDF feature, Plan → Research → Implement → Review → Acceptance is sequential: acceptance requires review, not a parallel branch from implementation.
- Selecting a node opens inspector: objective, acceptance criteria, dependencies, approved input artifacts, current run, branch/commit, review findings and permitted controls.
- Board groups status; dragging cannot bypass state machine, permission, review or dependency checks.
- Timeline depicts actual observed run intervals and overlapping execution, not planned/guessed times unless distinctly labeled.
- Canvas is inspection and authorized task control in first scope; visual workflow authoring is deferred.
- Acceptance criteria check marks are evidence-backed read-only results (not manual checkbox toggles); checklist count must match the actual required criteria. Mock performance thresholds are illustrative and not actual approved project requirements. Task Done means its own evidence/handoff validated; independent review and Lead completeness check are dependent tasks, owner acceptance separate. Delivery (push/merge/export) has distinct state and approval, not a task completion status. Manual Mark Complete cannot bypass required criteria. Show stale dependencies/reviews and resumable/superseded tasks.

## 7. Observability
Tabs: Usage, Runs, Audit log. Consistent filters for time range, project, role, model and session. Filtered summary, chart and table must derive from the same scope.
- Usage: observed input/output tokens and separate cache read/write fields where available, model/run/project/role attribution, token trends, per-role model breakdown, durations, retries and failures. API-equivalent estimates optional and clearly labeled; not actual subscription billing. Do not infer remaining Claude Pro quota % from observed tokens. Display provider-reported limits/utilization/reset only when returned reliably, timestamp and label reported by Claude; unknown/stale otherwise. Show incomplete/crashed runs and cumulative delta/reset semantics. Subscription cost is not the same as SDK client-side USD estimate; never label estimate billed or claim remaining plan tokens. Avoid double counting nested runs or conflating cache categories; specify unit and accounting semantics before aggregating.
- Runs: each execution attempt, task ID, role, model, duration, terminal state, evidence, event timeline, sanitized tool/result records, retry relation, exit status and cancellation.
- Audit log: timestamp, actor, event, project/session/task/run identifiers, prior/new state when applicable, source record, policy decisions and approvals. Redact secrets, credentials and sensitive tool outputs. Observable actions/evidence only, not hidden model reasoning.
- Charts and tables support accessible text equivalents and exact values. Time series and role totals must reconcile with the same filter/aggregation and correct units. Sample chart numbers must not reach production.

## 8. Common task inspector
Reusable across Command Center, Workflows, Overview and Projects. Sections/tabs Details (objective, criteria, role, dependencies), Activity (run events), Artifacts (files/reports), Changes (Git diff + exact commit), Review (findings/checks), Usage (metrics). Links navigate to real objects. Approval actions show scope, exact action, target/environment, input/commit revision, review and relevant risk; a changed source/destination/candidate revision, expiry or stale review invalidates prior authorization. Show exact operation, source and destination SHAs, candidate tree for merge, required checks, review findings, risk and expiry before approval. Rejection, request clarification, stale disabled approval and unknown outcome/reconciliation each have explicit states. Reviewer never approves own implementation.

## 9. Approvals and essential operational states
Approvals is the next high-fidelity screen and required in the thin end-to-end P1 slice (initial plain accessible screen acceptable). Queue per project/action/risk/time, detail inspector with exact immutable scope, change evidence, findings/checks/limitations, expected destination, candidate tree, expiry and impact. Owner approves or rejects a single action, may ask Lead for clarification, and can separately record product acceptance. Every push, merge and export has its own exact decision; owner acceptance is a precondition for merge into project main/default, not for a separately approved work-branch push. Import/history and public research releases show exact manifest/brief, scope/hash, exclusions and target before authorization; no broad approval.  no approve-all risky actions, no approval from worker or arbitrary chat text. Stale approval disables action and explains why; new request needs actual fresh checks/review and decision. Unknown push result shows reconcile, not blind retry. Show requested, acknowledged, executed, failed, rejected, expired, stale, unknown distinctly.
Other required states: provider limit reached, credits/paid funding detected, sign-in expired, runner unavailable, containment proof unavailable, task interrupted/paused, dependency stale, evidence invalid, preview not configured/starting/ready/failed/stale/stopped. Unknown metrics have clear labels. No hidden model reasoning or credentials. Preview uses approved command/revision, fixed-target loopback proxy, separate hostname and tested browser/content/network containment; default open in browser only when V08b passes; embedding only if proven safe, otherwise block if neither safe. Settings exposes account status (official sign-in instructions, never a login/token form), current cap, reserved Lead slot, usage reserve and policy, pause, theme family/mode and storage/backup status.

## 10. State/feedback and acceptance criteria
For every screen design loading, empty, populated, disconnected, error and permission-denied states. For asynchronous actions show requested/acknowledged/final state separately. Provide actionable failure messages and safe retry where appropriate; no hidden action retries after an uncertain external outcome.
- [ ] Shell, typography, theme, role icons and status styling consistent across all four mockup screens.
- [ ] Desktop layouts usable without horizontal page overflow; session and inspector panes collapsible.
- [ ] Keyboard navigation, visible focus, descriptive control names, contrast testing, reduced motion, accessible chart/table equivalents.
- [ ] All dashboard metrics backed by real persisted data; sample data explicitly limited to mock/demo environment.
- [ ] User talks only with Lead; specialist activity is inspectable without becoming a direct chat.
- [ ] Session and task status reflect backend state; restart/reconnect does not duplicate executions or messages.
- [ ] Workflow views display same task/dependency state and prevent invalid transitions.
- [ ] Review and approval gates cannot be bypassed from any screen; destructive/remote actions follow policy.
- [ ] Usage metrics reconcile within filter scope and no invented quota or billing data.
- [ ] No secrets or sensitive protected data appear in logs, screenshots or artifacts.
- [ ] Empty/loading/error, expired sign-in, paid-risk stop, usage limit, stale/unknown approval, blocked/execution interrupted journeys verified in both themes.
- [ ] Automated token-pair checks >=4.5:1 for normal text, >=3:1 for required non-text controls/focus and visual boundaries; actual component and chart accessible alternatives validated.
- [ ] No horizontal page overflow at 1280, 1440, 1920px or 200% zoom; keyboard-only Approval flow and focus restoration from drawers, screen reader announcements batched (no token flooding).
- [ ] No purple; role and status labels/icons normalized; one fixture reconciles Overview, Workflows, Command Center, Observability and Approvals.

## 11. Remaining design review
Priority: Approval Center, Projects/Product Gallery & import, Agent Team configuration, Settings/Runtime Management, then updated core screen references and both-theme responsive/error states. Approvals design is required before delivery UI acceptance; the initial thin slice may use a plain accessible version. Earlier images are intentionally preserved as historical visual composition references; purple/incorrect behavior is explicitly superseded. Exact new palette and detailed layouts subject to owner visual review; no new high-fidelity images in C-005. Neutral role/status mapping, focus separation, chart token proposals and canonical state mapping respond to U06–U09. Runtime feasibility and authorization remain separate.
