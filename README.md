# DevSpace

A local-first AI engineering workspace where a product owner works exclusively with an Engineering Lead, who coordinates a Developer, Explorer and Reviewer. DevSpace manages durable tasks, project-specific context, evidence, isolated worktrees, approvals, usage and local application previews.

**Current status:** C-005 is the accepted baseline (D28), and Phase 0 will use Docker Desktop (D27). ChatGPT's C-007 review of that change and the setup sheet is next. No application implementation, runtime validation, scaffolding or dependency installation has been authorized. Claude is the implementation agent; ChatGPT is the planning, requirements, UX and architecture proposal/review agent; the owner makes final decisions.

## Start here
1. [CLAUDE.md](CLAUDE.md) — Claude's immediate review-only assignment.
2. [AGENTS.md](AGENTS.md) — collaboration rules and governing constraints.
3. [Approved decisions](docs/product/DECISIONS.md) — authoritative owner baseline and open proposals.
4. [Product and technical specification v0.5](docs/product/DevSpace-Product-and-Technical-Spec-v0.5.md) — requirements, architecture, data/state model, security, Git workflow, previews, roadmap and acceptance tests.
5. [Studio Canvas UI/UX specification v0.3](docs/design/DevSpace-Studio-Canvas-UI-UX-v0.3.md) — design tokens, screen behavior and acceptance criteria.
6. [Mockups](docs/design/mockups/README.md) — visual exploration and four core screen references.
7. [Roadmap and progress](docs/product/ROADMAP.md) — stage gates and open work.
8. [Staged Phase 0 validation plan v0.3](docs/architecture/PHASE-0-VALIDATION-PLAN-v0.3.md) — required feasibility assessment, not implementation authorization.
9. [Agent collaboration log](docs/agents/COLLAB.md) — C-001 through C-006; next C-007.
10. [C-003 dispositions](docs/architecture/C-003-CONSOLIDATION.md) — accepted/amended C-002 findings and owner decisions.
11. [C-004 review](docs/architecture/C-004-BASELINE-REVIEW.md) — blockers, corrections and path to authorization.
12. [C-005 consolidation](docs/architecture/C-005-CONSOLIDATION.md) — dispositions, scope, proof gates and owner-confirmed O1–O4.

## Product boundary
- Windows local-first and single owner.
- Claude Pro subscription mode (no silent API/paid fallback; technical proof pending).
- Four configurable roles, up to four concurrently executing agents.
- Lead-only communication: Discuss, Plan, Execute, Audit.
- One shared logical team and scoped project memory; new and existing Git projects.
- Workers operate in standalone isolated clones; trusted worktrees and automatic local commits; owner product acceptance before merge into main; each push/merge/export independently approved, work-branch push not dependent on acceptance.
- Docker Desktop runner hypothesis for synthetic Phase 0 work, with the Claude login and project code in separate containers, SQLite initially, adjustable current cap (max 4, one active per role), reserved Lead slot at cap ≥2, scoped tool broker. Safety and Pro funding unverified until P0.
- Built-in workflows first; structured traceability, independent review and approval gates.
- Local product preview/launch controls; Studio Canvas Ocean Studio proposed palette, cool no-purple light and dark, extensible tokens.

## Review and delivery
Specifications are proposals unless explicitly recorded as owner-approved in the decisions register. The product/technical specification and written design requirements take precedence over illustrative mockups. Do not mistake sample projects, metrics or UI statuses for actual runtime evidence.

The next action is ChatGPT's C-007 review of the Docker Desktop change and the [setup sheet](docs/architecture/PHASE-0-SETUP-SHEET.md), followed by the owner's decision on the sheet. No execution without separate written authorization for Stage A, then separate B/C authorization at each evidence checkpoint. Open findings in the collaboration log via a documentation-only review branch/PR or report them to the owner. Do not begin Phase 0 or any application code until the owner explicitly authorizes it.
