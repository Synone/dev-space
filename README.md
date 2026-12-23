# DevSpace

A local-first AI engineering workspace where a product owner works exclusively with an Engineering Lead, who coordinates a Developer, Explorer and Reviewer. DevSpace manages durable tasks, project-specific context, evidence, isolated worktrees, approvals, usage and local application previews.

**Current status:** proposal / joint review only. No application implementation, runtime validation, scaffolding or dependency installation has been authorized. Claude is the implementation agent; ChatGPT is the planning, requirements, UX and architecture proposal/review agent; the owner makes final decisions.

## Start here
1. [CLAUDE.md](CLAUDE.md) — Claude's immediate review-only assignment.
2. [AGENTS.md](AGENTS.md) — collaboration rules and governing constraints.
3. [Approved decisions](docs/product/DECISIONS.md) — authoritative owner baseline and open proposals.
4. [Product and technical specification v0.3](docs/product/DevSpace-Product-and-Technical-Spec-v0.3.md) — requirements, architecture, data/state model, security, Git workflow, previews, roadmap and acceptance tests.
5. [Studio Canvas UI/UX specification v0.1](docs/design/DevSpace-Studio-Canvas-UI-UX-v0.1.md) — design tokens, screen behavior and acceptance criteria.
6. [Mockups](docs/design/mockups/README.md) — visual exploration and four core screen references.
7. [Roadmap and progress](docs/product/ROADMAP.md) — stage gates and open work.
8. [Phase 0 validation brief](docs/architecture/PHASE-0-REVIEW.md) — required feasibility assessment, not implementation authorization.
9. [Agent collaboration log](docs/agents/COLLAB.md) — C-001 joint review handoff.

## Product boundary
- Windows local-first and single owner.
- Claude Pro subscription mode (no silent API/paid fallback; technical proof pending).
- Four configurable roles, up to four concurrently executing agents.
- Lead-only communication: Discuss, Plan, Execute, Audit.
- One shared logical team and scoped project memory; new and existing Git projects.
- Isolated worktrees and automatic local commits; human approval before every push or merge.
- Built-in workflows first; structured traceability, independent review and approval gates.
- Local product preview/launch controls; Studio Canvas visual design, light and dark.

## Review and delivery
Specifications are proposals unless explicitly recorded as owner-approved in the decisions register. The product/technical specification and written design requirements take precedence over illustrative mockups. Do not mistake sample projects, metrics or UI statuses for actual runtime evidence.

The next action is Claude's C-001 documentation review. Open findings in the collaboration log via a documentation-only review branch/PR or report them to the owner. Do not begin Phase 0 or any application code until the owner explicitly authorizes it.
