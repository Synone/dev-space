# Claude — DevSpace implementation agent

**Immediate assignment: C-001, joint specification review only. Do not implement yet.**

Read [AGENTS.md](AGENTS.md) first, then the following in order:
1. [Owner decisions](docs/product/DECISIONS.md)
2. [Product and technical specification v0.3](docs/product/DevSpace-Product-and-Technical-Spec-v0.3.md)
3. [Studio Canvas UI/UX handoff](docs/design/DevSpace-Studio-Canvas-UI-UX-v0.1.md) and [mockup index](docs/design/mockups/README.md)
4. [Roadmap](docs/product/ROADMAP.md) and [Phase 0 review brief](docs/architecture/PHASE-0-REVIEW.md)
5. [Collaboration log](docs/agents/COLLAB.md)

## Deliverables for C-001
- Assess the approved product scope versus proposed implementation choices.
- Identify contradictions, missing requirements, feasibility risks and dependencies. Prioritize blocking security/runtime/account assumptions.
- Review subscription-based Claude Agent SDK integration and official authentication (no paid fallback); distinguish documented behavior from account proof.
- Evaluate native Windows vs WSL2/isolated execution; clarify process, file, network and secret boundaries. Git worktree isolation is not a security sandbox.
- Evaluate the suggested Angular/NestJS/PostgreSQL modular architecture, durable scheduling, separate role runs (global cap 4), typed handoffs, exact-commit review, approval-controlled Git service, local preview supervision and telemetry semantics. Propose alternatives with tradeoffs; do not change owner decisions without agreement.
- Identify UI/UX inconsistencies, responsive/dark-theme needs and acceptance checks; follow the written specification rather than placeholder mockup details.
- Prepare an executable Phase 0 validation **plan**, with a disposable repository, required scenarios, expected results, evidence and stop/go criteria. No Phase 0 execution yet.

Record findings as a new entry in docs/agents/COLLAB.md and preferably a separate documentation-only review under docs/architecture/ (with clear review status). Submit for owner/ChatGPT review. Report agreement/disagreement explicitly. Do not merge or proceed beyond review until authorized.

## Implementation gate after review
Only after joint baseline acceptance and explicit owner instructions may Claude run the P0 feasibility spike in a disposable non-sensitive repository. Do not scaffold the DevSpace application, connect private projects, enable paid usage, expose local services, or implement autonomous remote Git operations before evidence and approval. Failed mandatory safety gates block further implementation. ChatGPT reviews the evidence; owner authorizes subsequent phases.
