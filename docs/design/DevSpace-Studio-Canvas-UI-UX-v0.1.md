# DevSpace — Studio Canvas UI/UX handoff
**Version:** 0.1 · Design review draft · 23 December 2026  
**Status:** Visual direction approved; detailed layouts and behavior proposed for owner review. No application implementation authorized by this document.

## 1. Intent and ownership
DevSpace is a local-first Windows web workspace for a single product owner working with one logical engineering team: Lead, Developer, Explorer, Reviewer. Claude is responsible for implementation; ChatGPT supplies requirements, architecture and UI/UX proposals. The owner communicates only with the Lead. Specialist work is visible via structured assignment, handoff, artifact and execution records, not a separate user-facing chat with each specialist. Agents may work autonomously within enforced approval boundaries. Existing repositories and new projects are supported. Claude Pro subscription mode is the intended inference funding; validate account/runtime capabilities separately before integration.

Studio Canvas is the selected visual identity, combining the calm modular studio style with an architectural workflow canvas and compact, meaningful engineering observability. The four generated concept images correspond to Overview, Command Center, Workflow Canvas and Observability. They are visual references, not pixel-accurate specifications, live account data or an authority on product behavior. Where an image disagrees with this text, follow this specification after owner approval.

## 2. Design system
Use semantic design tokens, not raw color values repeated in components. Light and dark share layout, typography, spacing, states and iconography.

| Token | Light | Dark |
|---|---|---|
| App canvas | #F7F6F3 | #1A1F1D |
| Surface | #FFFFFF | #252C28 |
| Primary text | #25342C | #E9EDE9 |
| Secondary text | #627167 | #A8B4AB |
| Border | #E1E5DF | #39433D |
| Primary accent | #486457 | #91B4A2 |
| Lavender surface | #EEEAF5 | #39334A |
| Sand surface | #F3E7DC | #463A30 |

The original secondary-light candidate #6F7D74 was darkened to #627167 after a contrast calculation: about 4.77:1 against the app canvas. Primary light text is about 12.1:1 against the canvas. Validate all other text, focus, icon, chart and status combinations during implementation; these spot checks do not establish full accessibility compliance.

- Headings: Manrope, semibold; page 28–32px, section 18–20px.
- Body/chat: Inter, 14–15px; technical IDs/code/paths: JetBrains Mono, 12–13px. Provide system fallbacks and package fonts locally where licensing allows.
- 4px spacing grid: 4/8/12/16/20/24/32px. Typical card padding 16–24px; control radius 8px; panel radius 12px; 1px borders. Avoid unnecessary nested cards and heavy shadows.
- Motion: 150–220ms for subtle state transitions; respect reduced-motion settings. Status animation must not imply progress that is unmeasured.
- Role identifiers: Lead violet/network, Developer blue/code, Explorer teal/compass, Reviewer warm ochre/shield. Agent role colors are separate from status colors. Use labels and icons alongside color, not color alone. Normalize differences in generated images.
- State identifiers: queued (neutral), running (blue), complete (green), awaiting approval (amber), blocked/failed (red), paused (neutral). Verify all adaptive foregrounds against their backgrounds.
- Every control must enable a real operation, meaningful navigation or an explicit reason for being unavailable. Avoid decorative numbering, redundant headings, fake badges, dummy progress indicators and lorem ipsum.
- Desktop first at 1440px+ width; ensure usable 1280px screen. At narrower widths collapse global navigation and session rail; convert inspector into contextual drawer. Maintain independent conversation scrolling with sticky composer. Persist panel widths and theme preference; do not alter task state when layout changes.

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
- Message composer: attachments subject to project policy, text input, proposed interaction modes Discuss (no file changes), Plan (prepare proposals), Execute (authorized work dispatch), Audit (read-only evaluation), send/stop based on state. Switching from discussion/planning to execution must be explicit.
- Right inspector tabs Plan, Artifacts, Context (or equivalent): objective, acceptance criteria, task dependencies, unresolved decisions, branch/commit and artifacts.
- When new requirement arrives during active work, Lead can propose queue after current work, pause and replan, or cancel and supersede. Preserve history and obtain approval if required.
- Stream outputs progressively with acknowledgement, reconnection indicator and stable message IDs; reconnect to persisted records, do not duplicate sends. Background work continues when the browser closes if the backend remains running.
- Pause/retry/continue operations respect permissions, allowed transitions and actual runner status.

## 6. Workflow Canvas
Purpose: visible dependencies and inspectable executions.
- Project/session selector, view switch Canvas / Board / Timeline; all three views represent the same persisted tasks, not separate task copies.
- Canvas with subtle dotted grid, fit-to-view, zoom/pan, minimap when useful, keyboard-accessible list fallback; avoid crossing text and clipped connectors.
- Node: task ID/name, role, state, dependency/review indicator and actual progress evidence when available. Edges explicitly point from prerequisite to dependent. Include parallel branches and retry/revision paths without falsely presenting mandatory stages. For the mock PDF feature, Plan → Research → Implement → Review → Acceptance is sequential: acceptance requires review, not a parallel branch from implementation.
- Selecting a node opens inspector: objective, acceptance criteria, dependencies, approved input artifacts, current run, branch/commit, review findings and permitted controls.
- Board groups status; dragging cannot bypass state machine, permission, review or dependency checks.
- Timeline depicts actual observed run intervals and overlapping execution, not planned/guessed times unless distinctly labeled.
- Canvas is inspection and authorized task control in first scope; visual workflow authoring is deferred.
- Acceptance criteria check marks are evidence-backed read-only results (not manual checkbox toggles); checklist count must match the actual required criteria. Mock performance thresholds are illustrative and not actual approved project requirements. A task completes only after its required acceptance checks/handoffs; a manual Mark Complete button must not bypass a mandatory gate.

## 7. Observability
Tabs: Usage, Runs, Audit log. Consistent filters for time range, project, role, model and session. Filtered summary, chart and table must derive from the same scope.
- Usage: observed input/output tokens and separate cache read/write fields where available, model/run/project/role attribution, token trends, per-role model breakdown, durations, retries and failures. API-equivalent estimates optional and clearly labeled; not actual subscription billing. Do not infer remaining Claude Pro quota % from observed tokens. Display limits/reset only when returned reliably, otherwise unknown and observed limit events. Avoid double counting nested runs or conflating cache categories; specify unit and accounting semantics before aggregating.
- Runs: each execution attempt, task ID, role, model, duration, terminal state, evidence, event timeline, sanitized tool/result records, retry relation, exit status and cancellation.
- Audit log: timestamp, actor, event, project/session/task/run identifiers, prior/new state when applicable, source record, policy decisions and approvals. Redact secrets, credentials and sensitive tool outputs. Observable actions/evidence only, not hidden model reasoning.
- Charts and tables support accessible text equivalents and exact values. Time series and role totals must reconcile with the same filter/aggregation and correct units. Sample chart numbers must not reach production.

## 8. Common task inspector
Reusable across Command Center, Workflows, Overview and Projects. Sections/tabs Details (objective, criteria, role, dependencies), Activity (run events), Artifacts (files/reports), Changes (Git diff + exact commit), Review (findings/checks), Usage (metrics). Links navigate to real objects. Approval actions show scope, exact action, target/environment, input/commit revision, review and relevant risk; a changed revision invalidates prior authorization. Reviewer never approves own implementation.

## 9. State/feedback and acceptance criteria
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
- [ ] Empty/loading/error and interrupted-task journeys verified in both themes.

## 10. Remaining design review
Owner should review the four screen concept images (use the corrected workflow screenshot rather than the original branching draft if both are present) and approve/refine shell, density, colors, panel widths and task identity before implementation. Project onboarding/product gallery, Agent Team configuration, Approvals, and Settings are the next individual screen mockups. Their scope and detailed behavior are not finalized here. Technical validation of Claude Pro integration, safe local runtime, precise role usage telemetry, worktree and approval policies remains separate. No code implementation has occurred.
