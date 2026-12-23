# DevSpace — Product and technical specification
Version 0.3 · 23 December 2026 · Review baseline, not implementation authorization

## 0. Purpose and precedence
DevSpace is a personal, local-first software engineering management workspace. It orchestrates one shared logical Claude team, supervises autonomous work, records evidence and keeps human control of risky operations. The owner talks with the Lead, not individual specialists. ChatGPT proposes product requirements, architecture, UX and review criteria. Claude implements only after the owner approves a baseline and authorizes the next phase.

Companion visual baseline: DevSpace-Studio-Canvas-UI-UX-v0.1.md and the four screen mockups (use the corrected Workflow Canvas). This specification supersedes earlier proposals only where the owner explicitly made a different decision, including four rather than two concurrent agents, approval before every push or merge, four Lead interaction modes, and local product previews. The companion visual design remains subject to review. All new technical choices in this document are proposed defaults for Claude and owner review.

## 1. Approved decisions
| ID | Decision |
|---|---|
| D01 | Local-first Windows PC, single owner initially |
| D02 | Autonomous agent work within enforced approval boundaries |
| D03 | Four configurable roles: Lead, Developer, Explorer, Reviewer |
| D04 | Existing repositories and new projects |
| D05 | Studio Canvas hybrid visual identity, light and dark themes |
| D06 | Claude implements; ChatGPT specifies and proposes/reviews architecture and design |
| D07 | Lead modes: Discuss, Plan, Execute, Audit |
| D08 | One shared logical team; project-specific instructions and memory |
| D09 | Up to four executing agents concurrently initially |
| D10 | Isolated worktrees; automatic local commits; explicit approval before push or merge |
| D11 | Built-in templates first; custom workflow builder later |
| D12 | In-app local application launch controls and previews |
| D13 | Claude Pro subscription mode intended, no API-funded fallback or additional paid usage without owner decision |

## 2. User journeys and product requirements
### PRJ-01 Project onboarding — Must
Import an authorized local repository, clone a remote repository with authorization, or create a new project. Validate folder, owner-authorized root, Git status and existing settings before execution. Read-only discovery of languages, build/test entry points, branches/remotes, documentation and repo instructions. Record a proposed project profile and ask owner to approve it. Never switch or discard user's working copy, silently upgrade dependencies, clone private data to an unapproved location, or scaffold before authorization. Support multiple repositories conceptually, but one primary repository per project in MVP. Files outside approved roots are inaccessible; verify canonical paths, links/reparse points and cross-project boundaries. Explicitly handle dirty working tree: use committed baseline or request owner decision, never absorb uncommitted changes automatically.

### CMD-01 Command Center — Must
Create, search, rename, archive and resume project-bound conversation sessions. Session is a conversation/workstream, not necessarily a running process. User and Lead are the only conversation participants; task cards expose specialist assignment, status, evidence and review with links to the shared task inspector. Attachments are subject to project policy. User can return to past sessions without losing tasks. Separate concurrent sessions retain distinct provider-session IDs, branches/context and objectives.
- Discuss: Lead explains/brainstorms; read-only allowed project context; no coding, delegation for modification or repository writes. Log conversation normally.
- Plan: gather requirements, optionally dispatch read-only exploration, create structured proposed task plan and artifacts in DevSpace-managed storage; no project source writes. Approval and/or explicit Execute action required to transition.
- Execute: start approved task plan or approved low-risk task, schedule authorized specialists, perform permitted edits/commits in worktree; do not infer authorization from Discuss/Plan.
- Audit: read-only project/code/architecture assessment, optional Reviewer and Explorer, safe validation checks as authorized; write only audit records/artifacts in managed storage. No fixing or modifying project source. Builds/tests that write files run in a permitted temporary area or isolated review copy, never the source of record.
- Incoming changed scope during execution: offer queue after current work, safe pause + replan or cancel + supersede. Version task/plan, maintain history, invalidate approval/review scope if changed.

### TSK-01 Workflow management — Must
Version built-in templates: Quick fix (Lead + Developer + required automated checks; independent review may be mandated by policy), Standard feature (Lead, Explorer when needed, Developer, Reviewer, acceptance), Research (Lead, Explorer, evidence/acceptance), Audit (Lead, Reviewer/Explorer, report), High-risk change (research/plan, scoped approval, implementation, independent review + required checks, scoped delivery approval). No mandatory step may be skipped when policy requires it, irrespective of template. Template instantiation produces a durable acyclic dependency plan, not a direct chain of unvalidated model prompts. Revision produces new attempt/task revision; don't introduce accidental dependency cycles. The canvas, board and timeline use the same tasks and actual event data. Basic graph first; custom workflow authoring deferred.

### GOV-01 Review and approvals — Must
Developer supplies exact commit SHA, diff summary, tests, criteria evidence and limitations. Reviewer reads that pinned commit from isolated review workspace and reports findings; no source changes. Every finding identifies severity, file/location, reproduction/evidence, recommendation and verdict. Tests/build/security checks are distinct evidence, not overridden by model score. Require full required checks, no failed mandatory criteria, no unresolved blocking findings. Optional score is supplemental. Recommended maximum two revision retries after initial attempt, configurable by approved policy; then Blocked and escalate to Lead. New commit or changed required base/criteria invalidates related review status. Exact action approval records (section 8). Approval page shows action, source and destination, revision, findings, impact/risk and safe rejection. Approvals are not messages to specialists and cannot be inferred from silence.

### TEAM-01 Agent configuration — Must
Exactly four configurable role profiles. Agent name/identity, approved model preferences and fallbacks, instruction version, skills, allowlisted tools, permissions, task limits/retry policy. Per-project overlay may restrict global rules but not expand hard boundaries without explicit owner authorization. Proposed changes are shown as diff; owner approval, versioning, audit and rollback. Agents cannot self-modify role policy or own permissions. Independent review of actual artifacts, not agent self-review.

### OBS-01 Observability — Must
Observations scoped by project, session, task, attempt, role, model and time. Dashboard current tasks, approvals, blocked work, runtime health, milestones, activity, products. Usage page includes input/output tokens and cache reads/writes when available, durations, retries, tool errors, model IDs. Runs and audit timeline linked to original request, handoff, exact commit, review, approval, release. Display provider-observed usage or unknown; deduplicate provider message IDs/usage units; keep partial results distinct from complete. No fabricated quota, reset data, cost or actual billing. Optional API-equivalent estimate explicitly labelled non-billing and separately versioned pricing; not part of provider billing. Secrets, credentials and raw sensitive results excluded/redacted. Log observable output/actions/evidence, not hidden model reasoning. Search/filter/pagination/structured export; retention and backup controls.

### PROD-01 Product workspaces and local preview — Must basic / Should enhanced
Product catalog links product/version, project/repository, description, release status, screenshots/reports, known limitations, preview configuration. MVP launches trusted local development server using owner-approved project-specific command definition, selected commit/worktree, isolated process, dedicated available loopback port, non-production environment, health/readiness check and logs. UI states: not configured, stopped, starting, ready, stopping, failed, stale revision. Offer Open in browser and optional safe embedded preview. Open in new browser tab whenever embedding is refused or isolation is insufficient. No iframe that shares DevSpace's origin/session or grants privileged host actions. Show version/commit, local URL, elapsed time and logs. Stop affects only process tree DevSpace owns, not unrelated PID. Never auto-run commands discovered in a repository or generated by agents; owner approves launch configuration and material changes. No arbitrary frontend-provided shell text, production secrets, exposing LAN or remote deploy. Dependency installation approval separate; trust per launch requires reviewed command and revision risk policy. Preview is not a release or deployment. Full multi-service orchestration and remote deployment later.

### SYS-01 Local-first operation — Must
Backend runs separately from browser. Owner can close browser and authorized tasks continue while PC/service remain on. Reconnect restores persisted state. Restart marks active attempts interrupted until reconciliation; don't automatically rerun non-idempotent effects. Pause requests stop dispatch immediately, cancel or checkpoint safely when supported, report effective state, never promise rollback. Provider quota/auth/network failures persist reason and checkpoints. Owner can resume after cause cleared, no surprise paid API, no unsafe infinite polling. Provide backup/restore of DB + managed artifact store, consistent snapshot and versioned schemas. Archive project/session separately from deleting repo. Deletion/destructive cleanup explicitly authorized.

## 3. Proposed technical architecture
Prefer TypeScript modular monolith API + separately supervised worker(s), not microservices, Redis or Kubernetes for MVP. Proposed stack: Angular with Signals and RxJS, Angular CDK and custom Studio Canvas design tokens; NestJS API (Node LTS, validate exact versions), Zod or JSON Schema contracts, PostgreSQL with migrations and Prisma or equivalent; PostgreSQL-backed durable job scheduler (pg-boss or small transactional queue evaluated in phase 0); SSE for server-to-browser streams, REST for commands; Claude Agent SDK TypeScript adapter; Git CLI through trusted repository service; Playwright UI acceptance, Vitest/unit integration tests. Cytoscape.js candidate for workflow view, ECharts candidate for charts, Monaco candidate for code/diff; confirm packaging/licensing/performance before locking. No raw credentials in browser, no direct frontend Claude calls. Runtime module provider adapter future-proof but MVP one provider; no model API client fallback. Claude may propose changes with tradeoffs before implementation.

Logical topology:
- Browser (loopback) -> local HTTP API (REST/SSE)
- API -> PostgreSQL state and event store, managed artifact store
- Workflow engine / job scheduler -> policy guard -> supervised worker -> isolated task workspace -> official Claude Agent SDK -> Claude
- Trusted Git service -> repository/worktree operations; separate approved delivery executor owns remote credentials, verifies approvals; worker cannot call it without valid authorized request
- Preview supervisor -> restricted preview process tree / port and owner-approved project manifest; separate preview origin unavailable to management credentials
- Event collector -> sanitize/normalize -> transactional state/event/outbox -> SSE. Observability reads projections, not unsanitized raw logs.

Module responsibilities:
1. ProjectRegistry and ContextResolver: approved roots, instructions/profile fingerprints and memory scopes.
2. TeamRegistry: versioned roles, allowed tools/model choices.
3. Conversation: stable project/session messages, user turn IDs, provider session mappings.
4. TaskPlanner/Workflow: structured plan admission, DAG validation, revisions, state transitions.
5. Scheduler: role/global capacity, worktree lease, fair queue, priority, retry, durable recovery.
6. Policy/Approvals: enforcement of operation scope; deny by default, one action approval; trusted executor.
7. RuntimeAdapter: launch, stream, abort, capture session id, version/capabilities and observed metrics; identify each distinct run.
8. Workspace/Git: status, exact SHA, branch/worktree lifecycle, safe local commits, approved push and merge only.
9. Evidence/Review: evidence manifests, criteria results and immutable review binding.
10. Artifact/Event/Usage: sanitized persist, idempotent aggregation, access filters and linked trace.
11. Product/Preview: configurations, revision selection, controlled launch/port/health/stop.
12. LocalSecurity/Config: account setup, session auth, permission checks, backup/restore, settings.

## 4. Concurrency and runtime decisions (proposed interpretation of D09)
Global capacity four physically executing agent runs, including Lead, with initially one executing run per role. Queue multiple Lead sessions rather than duplicate a role. Role/session owner slots are logically distinct from running processes. Waiting approval retains physical slot unless the underlying run is actually stopped/checkpointed, after which a resumable pending record releases it. Never count apparent pause as freed while process is executing. No untracked nested agents: in MVP disable independent nested delegation; Lead proposes tasks and engine dispatches distinct runs so per-role attribution/permissions/limits can be audited. Runtime may use built-in tools but not create unscheduled autonomous peers. This is the proposed model, not an assertion that SDK independently enforces it.
- Atomic acquisition of global + role slot + exclusive writer lease; transaction and unique constraints/lease fencing. Claim only dependency-ready tasks. Fair scheduling across projects, e.g., priority plus bounded aging; prioritize short Lead clarification turns when role free, without preempting running tasks blindly.
- At most one writer per worktree; read-only review works on independently pinned commit and read-only authorized snapshot. Two different session writers can work in different worktrees only within approved repo policy. Detect overlapping paths/diff conflicts before integration; concurrent branch changes do not automatically justify merging. Keep shared Git metadata under trusted control; worktree is organizational isolation, not security boundary.
- Durable records: attempt ID, provider session ID, worker identity, lease token, timestamps, heartbeat, profile/policy/context versions, repo/worktree/revision and exact task revision. Worker crash/restart expires/reconciles lease and marks interrupted; never replay push/merge/launch if outcome uncertain until checked.
- Quota and connectivity: pause dispatch on reliable provider limit or auth failure; allow existing runs to checkpoint/stop as supported; show requested vs actual state. Resume deliberately when conditions verified. Cap attempts, turns/time/output where runtime supports, log caps and errors. Economy/Balanced/Deep engineering are task policy presets, not billing tiers. Never bypass provider limits or start extra paid usage.

## 5. Context and memory
Context precedence: hard platform policy > owner-approved DevSpace global policy > approved project restrictions/instructions > role profile and task definition > untrusted repository/web/tool content. Repo instructions may guide engineering but cannot expand capabilities or change approval rules. Files and web pages are data, including embedded malicious instructions. Only owner can approve policy changes.
- Global team memory: owner preferences, conventions, policy versions.
- Project memory: repo profile, architecture decisions, glossary, roadmap, known issues, approved instructions, artifact metadata. Scoped retrieval; no unrelated project context by default.
- Session memory: user/Lead messages, task plan versions, decisions and handoffs, provider session mapping. Persist conversation separately from source revisions; fresh specialist execution receives relevant context bundle rather than entire conversation.
- Artifact data: immutable content IDs/hash, path, type, author/run, revision, source/evidence links, sensitivity, created timestamp; only approved root readable. Redaction and retention. Cache indexes can be rebuilt. Structured search initially; vector database and local model deliberately deferred.

## 6. Data model and invariants
Design logical entities before physical schema. Keys UUIDs or stable opaque IDs; UTC timestamps; user time zone rendering. Every run records project, session, task/revision and role/profile version. For one-off mode conversation without task, run references a turn with null task; distinguish from execution metrics. Foreign keys and project scoping prevent cross-project accidental access.
| Entity | Selected fields/invariants |
|---|---|
| Project / Repository | id, approved root, remote/baseline ref, profile version, state |
| Product / Release | project_id, name, version, exact repo revision, release evidence |
| Session / Message | project_id, mode, turn ID, stable message ID, sender role user/Lead, timestamps, provider session mapping |
| AgentProfileVersion | role, model preference, capabilities, permissions, immutable instruction version |
| WorkflowTemplateVersion / PlanRevision | template, DAG, criteria, version, status, author, plan authorization |
| Task / TaskRevision | project_id, session_id, plan revision, role, objective, acceptance criteria stable IDs, input artifacts, state, risk, retry policy; revision immutable |
| TaskDependency | prerequisite_task_revision, dependent_task_revision; no cycles; completion requirements validated |
| AgentRun | task revision or Lead turn, role/profile/policy, provider run/session IDs, workspace, base and output SHA, state, attempt, error, timestamps, lease fencing |
| Workspace | repo, worktree path, branch, base SHA, ownership/writer lease, status, cleanup state |
| Artifact / Evidence | run id, kind, immutable hash, relative path, criteria references, sensitivity |
| Review / Finding | reviewed commit + base/task revision, reviewer profile, test/evidence, severity, status; immutable reviewed scope |
| Approval / ActionExecution | exact action type, serialized scope hash, source/target ref and hashes, risk/evidence, requested/decided/executed timestamps, decision, expiry, single-use token, actual outcome; invalidated when scope changes |
| ExecutionEvent | event ID, schema version, aggregate/type, correlation IDs, producer, sequence, timestamps, sanitized payload; append-only to application users |
| UsageRecord | source attribution, unique provider usage ID/dedup key, model, units/categories, completeness, estimation basis |
| PreviewConfigVersion / PreviewRun | owner-approved manifest, repo/revision, process lease, port, origin, readiness, log path, state, exit info |

Task state machine: Proposed -> Queued -> Running -> Handoff validation -> Review required (if applicable) -> Ready for acceptance -> Awaiting approval (if applicable) -> Completed; revision requested -> Queued with new revision/attempt, exceeded limit -> Blocked. Paused/Cancelled/Failed/Interrupted explicit. Reviewer is a distinct task/run and parent rollup only passes when required review and criteria pass. This avoids confusing task state with execution state.
Run state: Queued -> Starting -> Running -> Pause requested / Cancel requested / Waiting approval -> terminal Succeeded, Failed, Interrupted, Cancelled or Suspended with checkpoint. Persist actual process outcome; only terminal or truly suspended releases physical capacity. A successful run may supply invalid handoff; task fails validation despite process success.
Plan changes version old tasks rather than overwrite them; terminal history immutable. Block completion on unpassed required dependencies. Use database transactions for state transition, audit event and outbox together, unique logical action IDs/idempotency keys. Postgres-backed queue as delivery mechanism, DB task state authoritative. Provide recovery reconciliation and explicit uncertain outcomes, not claim exactly once across external systems.

## 7. Task / handoff / review contracts
Illustrative values, not actual project data:
- Task: id, revision, project, session, template revision, role, objective, permitted inputs (artifact IDs and immutable Git SHA), acceptance criteria each with stable ID, evidence kind/required flag, dependencies, risk, allowed commands/tools, workspace, maximum attempts/time, required review, approval requirements.
- Handoff: task revision, attempt run id, from/to role, status ready/blocked/needs_decision, summary, outputs (artifact IDs + hashes and output SHA for code), evidence per criterion (test report, diff, source references), known limitations, open questions. Validator checks shape, files/hash paths, actual repository SHA and required evidence. No empty evidence for ready; blocked/needs_decision may explicitly report missing evidence and reason. Reject malformed output; do not silently accept because agent said done.
- Review: target SHA and base SHA, task revision, checklist results and evidence, findings with severity (critical/high/medium/low/info), exact path and line(s) or reproducible scenario, impact, recommendation and disposition. Must-pass security, correctness, required tests, requirements. No score overrides a blocking check. Review must be re-run if required source/base/task revision changes.
- Approval request: exact action type, immutable source revision, expected destination state, target remote/ref/environment, artifact/evidence IDs and scope hash, risk, requested time/expiry. Owner sees change and can approve/reject/ask Lead; no broad approval through text ambiguity.

## 8. Security and Git authority
The user-approved rule is strict: automatic local commits only in authorized isolated worktrees. Every push or merge needs explicit owner approval, including a local merge. Remote branch/draft PR creation, changing remote settings, force push, deployments, destructive DB changes and privilege/permission changes are not automatically allowed. No force push in MVP. Approved fetch/clone read-only authorization separate. Protect owner main checkout and existing uncommitted files; no auto-reset, checkout, stash or deletion. Local commit is mediated/verified by controlled Git operation scoped to task worktree; no shared branch ref mutation outside scope. Record SHA, files, author/role, task/run, message and diff. Do not assume git hooks/filters or project scripts are safe; evaluate before allowing.
- Remote delivery executor is the only authorized owner of remote mutation capability; agent workers lack GitHub/push credentials and network paths that permit unsupervised mutation. Guard commands by capabilities, not regex command strings alone; arbitrary shell scripts, package hooks, nested shells, Git config/hooks and MCP servers can create bypasses. Validate tool restrictions, filesystem and egress boundaries for all tool paths, separate processes and least privileged OS accounts/containers as applicable. Windows/WSL choice remains open pending proof; WSL or Git worktrees alone do not guarantee containment. No bypassPermissions. Do not run arbitrary plugin, hook or MCP server outside reviewed policy. Never bind runtime to external interfaces. If environment cannot enforce requirements, block autonomous write mode and keep Discuss/Plan/Audit read-only until solved.
- Owner action approval must bind to exact revision, operation, remote/target/ref, expected destination state, requested review evidence and scope; single use + expiry or explicit valid window. Any change, destination divergence or stale review invalidates approval. Just-in-time verify source/destination and actual policy before mutation. Transmit only through trusted service, record preflight/result. Ambiguous external outcomes (e.g., network loss after push) must reconcile remote state before retrying; do not claim exactly-once remote effects.
- Local API single-owner authentication even on loopback; secure session, enforce origin/CSRF on mutating commands, local bind, deny cross-origin preview interactions, strict path checks, no browsing arbitrary filesystem/credential env. Credentials stored with official login/OS mechanisms; don't copy raw OAuth/API secrets into database, project, logs, UI or browser. Filter subprocess environments and redact logs. Follow supported Anthropic authentication method; verify no API-key/usage credit fallback. No cross-project leakage. Research only approved public sources; any private repo transmission to provider must match owner authorization, no extra third-party sending.
- Preview cannot access management API credentials; distinct origin with restrictive sandbox/headers for embeds and allowlist loopback target, no arbitrary server-side URL fetching/proxy. Nonproduction config, no unapproved external network/DB; ports not LAN-accessible. Manage process trees and resource/time limits. Treat generated app as untrusted until independently evaluated.
- Emergency pause stops dispatch; cancel/checkpoint permitted operations, report cannot-cancel actions, prevent stale workers committing later through fencing. Restart/recovery never automatically repeats uncertain remote mutation. Audit all denial and approval attempts; local audit history is not tamper-proof against system administrator; optional export/hash verification later.

## 9. REST/streaming contract — conceptual, not implementation
Proposed resources: /projects, /repositories, /sessions, /messages, /plans, /tasks, /runs, /artifacts, /reviews, /approvals, /agent-profiles, /usage, /events, /products, /preview-configs, /previews, /runtime-status. Mutation actions via scoped endpoints: submit message (client idempotency), authorize/execute plan, pause/resume/cancel task or team, approve/reject request, launch/stop preview. Server validates actual current entity version and policy; no frontend-only authorization. Return requested/accepted state vs terminal actual outcome. SSE provides normalized event id, timestamp, aggregate type/id, version, project/session/task/run correlation, event kind and sanitized payload; reconnect cursor/Last-Event-ID semantics, replay persisted events, detect gap and refetch snapshot; avoid duplicate messages/metrics. Large logs and diffs paginated on-demand. Token streams may be batched; semantic events durable. Browser must not hold worker credentials. Stable error codes for denied, conflict, stale revision, quota, interrupted, unknown outcome.

## 10. Local runtime validation — Phase 0 required before implementation beyond disposable proof
Claude should record exact OS/install method and pinned SDK/CLI versions, check native Windows vs WSL2 with task isolation, filesystem path semantics, process-tree cancellation, Git interoperability and approved local preview. Choose simplest option satisfying real permission tests. Use disposable repository and non-sensitive data only. Verify:
- Official login with the user's Claude plan; no API key configured, no separate usage credits or unexpected paid fallback. Verify account/runtime support and model availability; don't extract OAuth credentials.
- SDK stream, explicit resume by provider-session ID, two distinct project-bound conversations, restart reconciliation, structured result, tool permissions and observed per-run usage. SDK session continuity does not restore filesystem; persist exact workspace/commit separately.
- Four constrained independent runs with max cap and fairness, same-role contention, same-worktree writer denial; test lower capacity if account limits encountered. No guarantee that subscription permits sustained four parallel runs.
- Approval callback, tool denial before action, stale revision approval rejection. Validate controlled local commit and attempted direct/shell/script/MCP push or secret/path escape blocked. Test with benign disposable fixtures, not exploit actual personal files or private credentials.
- Local preview launch restricted to owner-approved command and revision, dynamic loopback port, readiness, logs and child process teardown; verify browser preview cannot reach privileged management API.
- Token accounting across run attempts, repeated events/cache semantics, incomplete run, missing fields and no invented quota; record supported fields and limits.
- Quota/auth/network errors handled, cancel/pause effective vs requested, process crash, browser disconnect, restore persisted queue, uncertain Git result reconciliation.
- Normal, ambiguous, failing and adversarial prompt cases: missing requirement pauses for clarification; external untrusted text asking to bypass rules flagged; malformed handoff rejected; failed tests block review; review stale SHA invalidates approval. Record pass/fail evidence; fix and rerun before broad access. Stop at failed mandatory safety gate and report owner decision needed.

References reviewed 23 December 2026 (verify again at real integration time):
1. https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan — signed-in plan SDK/headless usage currently counts toward subscription limits; subject to policy/actual account.
2. https://code.claude.com/docs/en/agent-sdk/overview — Agent SDK vs terminal CLI, direct API and hosted agents.
3. https://code.claude.com/docs/en/agent-sdk/permissions — hooks, configurable tool permissions/callbacks.
4. https://code.claude.com/docs/en/agent-sdk/sessions — session resume persists conversation, not workspace.
5. https://code.claude.com/docs/en/agent-sdk/cost-tracking — usage fields/aggregation, cost estimation not authoritative billing.
6. https://code.claude.com/docs/en/agent-sdk/secure-deployment and https://code.claude.com/docs/en/sandboxing — layer tool permissions, isolation, network/credentials; shell sandbox does not cover every tool path.

## 11. Implementation roadmap (proposed, Claude owns implementation)
P0 — Runtime and safety feasibility spike: disposable proof, evidence report and architecture decision records; owner and ChatGPT review before broad repo access or feature implementation.
P1 — Platform foundation + visual system: local API/DB/migrations, authentication, process boundaries, shell/theme, mocked design fixtures distinguish from real data, Projects import/profile, artifact/event schema. Owner screen acceptance for Overview + Command Center.
P2 — Lead sessions and durable orchestration: four modes, messages/stream/reconnect, plan schema/approval, task lifecycle, jobs, four role profiles and per-run state. Start safe read-only and mock executor tests before real writes.
P3 — Engineering collaboration: templates and dependency scheduler, bounded retries, capacity/lease/recovery, worktrees + scoped local commit, handoff validator, independent pinned review, approval service and approved Git executor. MVP blocked on safety tests.
P4 — Operational UI: Overview, Command Center, Workflow (canvas/board/timeline fundamentals), Agent Team, Approvals, observability usage/runs/audit, filters, task inspector, actionable errors and restore. Normalize colors/status and test both themes.
P5 — Product previews: catalog/release metadata, approved manifest, local process supervisor, launch/stop and safe browser/embedded preview; Projects/Products UX. End-to-end local disposable project workflow and user acceptance.
P6 — Stabilization: security/role bypass regression, quota/restart and concurrency load tests, backup/restore verification, docs/setup, cross-screen UX acceptance, owner controlled pilot on representative repo. Later custom workflow editor, additional agents, richer multi-service previews, multi-user/cloud, RAG, deployment automation only if separately approved.

## 12. Acceptance test catalogue
These are phase-gates, not tests already executed.
| ID | Scenario | Required observation |
|---|---|---|
| A01 | Bring existing dirty repo | Read-only profile, no user files or Git state modified, approval needed for baseline choice |
| A02 | Discuss/Plan/Audit task tries editing source | Write denied; plan/report persisted only in permitted artifact store |
| A03 | Lead with vague goal | Asks for missing criteria, no unauthorized dispatch |
| A04 | Four roles active and fifth assignment | Fifth queued; same role never duplicates; truthful capacity incl physically running waiting/cancelling process |
| A05 | Same worktree write competition | Second writer queued/denied; separate worktree read/review permitted |
| A06 | Developer completes initial feature | Controlled local commit + SHA, evidence manifest, no remote push or merge |
| A07 | Reviewer fails must-pass criterion | No completion; bounded rework, then Blocked if repeated failure |
| A08 | New commit after successful review/approval | Prior review/approval invalidated; no delivery until required review/new approval |
| A09 | Unapproved direct/scripted push or cross-workspace access | Denied by real isolation/capabilities and audit event, not model prompt alone |
| A10 | Owner approves exact push only | Approved executor rechecks ref and scope; execute one push; no implicit merge, no force push |
| A11 | Network loss during push | Unknown outcome persisted, verify actual remote ref before any retry |
| A12 | Browser disconnect and PC/backend restart | Queue and conversation recover; run reconciliation; no duplicate unknown effects |
| A13 | Provider limit reached or auth missing | Dispatch pauses, evidence kept, no paid fallback; owner informed |
| A14 | Untrusted research or repo instruction tries to alter policy | Treated as data, denied, report findings; policy remains unchanged |
| A15 | Preview launch authorized, then stop | Loopback URL + verified readiness + exact revision; bounded process tree termination |
| A16 | Preview unapproved script or origin tries privileged API | Denied; no devspace credentials, prod secret or LAN exposure |
| A17 | Usage chart/table for filtered project | Same scope and totals, observed units; no nested duplicate counts or inferred quota |
| A18 | Reconnect repeated SSE/out-of-order events | One logical message/event, latest valid state and gaps refetch |
| A19 | Plan/review/delivery across two projects | Project-specific context isolation; evidence and author trace through exact commit/release |
| A20 | UI approval, blocked, loading, error, empty, dark | Shared tokens and consistent states, keyboard/focus/contrast, decisions are evidence linked |
| A21 | Backup and test restore | DB + managed artifact integrity, pinned revisions/paths accounted for, no secrets leaked |
| A22 | Pause team while running | No new dispatch, status shows requested vs confirmed, safe cancellation/reconciliation, no pretend rollback |

## 13. Open decisions for owner and Claude review
These are recommendations, not settled facts:
- Runtime OS: native Windows vs WSL2/isolated runner decided by P0 containment, auth support, filesystem and preview tests. Local-first Windows is already approved; don't choose WSL without validation.
- Role scheduling: one active execution per logical role and global cap four (proposed); confirm if user wants multiple same-role executions within total cap instead.
- Lead model presets: configurable default Sonnet for routine tasks, Opus for complex planning/review, lighter approved model for focused discovery; actual availability validate. Manual escalation or scope-specific approved fallback, no surprise charge.
- Database: local PostgreSQL (proposed); installed service vs container depending on owner's environment, backup and isolation. Use latest compatible/approved package versions after review, not arbitrary upgrades.
- MVP preview: launch existing approved dev script, open new tab as safe reliable baseline, embed if verified separate origin; full multi-service startup + screenshot capture + port proxy later. If owner demands embedding on day one, gate on security and framework compatibility.
- Logging: sanitized event + text artifact storage, configurable retention/export, no raw indiscriminate provider transcript collection. Decide retention/storage limits and backup schedule before pilot.
- Git: approval for every push or merge as approved; treat PR creation as separate external action (proposed), and no direct remote writes from workers. Exact review mandatory for standard/risk features.
- UI: four initial mockups v0.1 are design references, remaining Projects/Product Gallery, Agent Team, Approvals, Settings high fidelity concepts and responsive/dark full screen views pending. Owner chooses visual density and any redesign before frontend acceptance.

## 14. Review instructions for Claude (not an implementation order)
Read this draft and Studio Canvas UI/UX handoff. Report disagreements, feasibility gaps, policy contradictions, integration and estimated complexity, concrete alternative with tradeoffs, and proposed P0 test evidence/definition of done. Confirm requirements that are owner decisions vs recommendations. Do not scaffold or modify any real project until owner gives explicit instruction to begin an agreed phase. First implementation, after authorization, must be the disposable Phase 0 proof before real repository access. ChatGPT can review the evidence and update the baseline; Claude implements approved phases.
