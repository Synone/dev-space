# DevSpace decision register

Status: D01–D28 owner-approved as of 23 December 2026. C-005 is the accepted baseline; ChatGPT's C-007 review of the Docker Desktop change is pending. **P0, including Stage A, and all implementation are not authorized.**

| ID | Approved decision |
|---|---|
| D01 | Local-first Windows PC, single-owner initially |
| D02 | Autonomous agent work within enforced approval boundaries |
| D03 | Four configurable roles: Lead, Developer, Explorer, Reviewer |
| D04 | Support existing repositories and new projects |
| D05 | Studio Canvas hybrid visual identity with light and dark theme design |
| D06 | Claude implements; ChatGPT specifies and reviews architecture/design; owner decides |
| D07 | Lead interaction: Discuss, Plan, Execute, Audit; user communicates exclusively with Lead |
| D08 | One shared team with project-specific instructions and memory |
| D09 | Up to four executing agents simultaneously initially |
| D10 | Isolated worktrees, automatic local commits; explicit approval before push or merge |
| D11 | Built-in workflow templates initially; custom workflows later |
| D12 | Local application previews and launch controls inside DevSpace |
| D13 | Intended inference funding: owner's Claude Pro subscription; no API usage/extra paid fallback without owner decision |
| D14 | Q1: test dedicated WSL2 distribution with per-run containers as runtime hypothesis, VM fallback if containment fails; Windows host stays local-first |
| D15 | Q2: worker receives standalone isolated clone, trusted Git service owns isolated worktree and creates automatic local commit; D10 push/merge gates unchanged |
| D16 | Q3: personal owner use, official Claude sign-in only, usage credits off, verified plan funding, no paid fallback; verify current provider policy and account in P0 |
| D17 | Q4: four remains global hard maximum including Lead; adjustable lower effective cap and owner usage reserve |
| D18 | Q5: one active execution per role in MVP, configurable policy; persistent sessions distinct from processes |
| D19 | Q6: owner gives final product acceptance, distinct from Lead technical completeness; separate explicit approval for each push or merge |
| D20 | Q7: SQLite initially, single trusted writer and durable DB-backed jobs; confirm adequacy after P0, revisit PostgreSQL only with evidence |
| D21 | Q8: staged P0A–C then thin end-to-end P1 slice; broader orchestration/dashboards follow |
| D22 | Studio Canvas hybrid, modern cool and refreshing, no purple in light or dark; extensible theme families later (owner 23 Dec 2026) |
| D23 | O1: two-container run design as the P0 hypothesis. The official Claude process and login stay in an agent container; project code and commands run in a separate per-run work container. Refines D14 |
| D24 | O2: P0 on the owner's PC follows an owner-approved setup sheet; the owner runs Windows and administrator steps, and Claude's access is limited |
| D25 | O3: owner product acceptance is required before merging into a project's main branch, not before pushing a work branch. Each push and merge still needs its own approval. Refines D19 |
| D26 | O4: authorize P0 Stage A first and separately; Stages B and C are decided from its evidence. This is agreement to the approach, **not** authorization to start. Refines D21 |
| D27 | Phase 0 uses Docker Desktop instead of a dedicated WSL2 distribution, with synthetic projects only. The owner decides again before any real project. Refines D14; D23 unchanged |
| D28 | C-005 accepted as the baseline. V06 probe 5 must pass in P2 before revised-prerequisite workflows are enabled, and V08b before previews are enabled in P3. V04 and V08a stay mandatory in Phase 0. **Not** authorization to start |

The earlier proposals for a two-agent global cap and Minimal Studio-only identity are superseded by D09 and Studio Canvas selection respectively.

## Approved direction versus proof and proposed defaults
The owner approved all Q1–Q8 and requested removal of purple on 23 December 2026. This is approval of design/architecture direction, not evidence of working capability or authorization for P0. No owner question Q1–Q8 remains unanswered. The owner explicitly agreed to all O1–O4 and requested C-005 on the same date, recorded as D23–D26. No O1–O4 remains unanswered. C-005 proposes detailed corrections and exact sequencing; it is not an additional owner decision or permission to install or execute.

| Topic | Consolidated direction / remaining work | Status |
|---|---|---|
| Runtime | Official Claude Agent SDK TypeScript, short separately identifiable runs, no nested unscheduled Agent tool; explicit tested scoped tool broker/private profile; public research isolated, exact outbound approval and disabled absent proof | Proposed details; P0 |
| Host | Docker Desktop (WSL2 engine) with separate agent and per-run work containers for synthetic Phase 0 work, then full VM fallback; new owner decision before real projects; never assume containment; safe official credential separation is mandatory | D14/D23/D27 approved hypothesis; unverified |
| Scheduling | Current cap starts provisionally at 2; one slot reserved for Lead (at cap ≥2), eligible dispatch target, usage reserve, priority and confirmed process exit; four max and one per role approved | D17–18; tune P0 |
| Stack | Angular/Signals/RxJS/CDK, NestJS, SQLite single-writer durable scheduler, REST/SSE; HTML + SVG workflow; ECharts/Monaco candidates | DB direction approved D20; exact versions and compatibility pending |
| Git | No-remote clone, validated change import, trusted worktree commit, exact source/destination/candidate, fresh approval on any scope movement; no pushes/merges from workers | D10/D15/D19/D25; prove V05 |
| Funding | Credits off (owner must confirm), official personal sign-in and funding preflight; no credit-only models or inherited paid credentials; clarify policy if needed | D13/D16; not yet verified |
| Acceptance | Owner final acceptance separate from delivery; required before merge into main/default, not before work-branch push; each action separately approved; Lead completeness check; deterministic low-risk policy before shortcut | D19/D25; proposed controls |
| Preview | Different hostname, fixed-target loopback proxy, approved command/revision; prove browser content/egress and network, restricted tab or embed only if safe | D12; V08a mandatory P0 stand-ins, V08b before P3 enabling |
| Retention | Sanitized structured logs, protected native session records; backup/restore, disk limits and secret-scan policy to refine | Proposed controls |
| UI | Ocean Studio light/dark cool palette with neutral role chips, separate state colors, focus/unknown-state and chart token proposals; no purple approved. Exact layouts to review; Approvals first | D05/D22 direction approved |
| Budget | Proposed P0 limits, reserve thresholds and exact cap are not account guarantees or spending authorization | Proposed; require P0 setup confirmation |
| Stage sequencing | Stage A only after approved setup + explicit written authorization; B after A evidence, C after B evidence; P0 management isolation mandatory, full preview and graph product tests staged later | D21/D24/D26/D28; owner authorizes each stage separately |
| Import/export | Owner-side minimal committed snapshot; exact provenance and manifest, authentic Git ancestry separately approved; no Windows mount or dirty working copy, export to new folder only with approval | Engineering proposal H3; prove V05 before real use |

No other decisions are implied. See [C-003 review disposition](../architecture/C-003-CONSOLIDATION.md), [C-004 review](../architecture/C-004-BASELINE-REVIEW.md), [v0.5 technical spec](DevSpace-Product-and-Technical-Spec-v0.5.md), [v0.3 design](../design/DevSpace-Studio-Canvas-UI-UX-v0.3.md), [C-005 disposition](../architecture/C-005-CONSOLIDATION.md). Preserve earlier v0.3/v0.4/v0.1 documents, earlier P0 plans and C-002 as history. Explicit owner authorization still needed before any P0 execution or merge.
