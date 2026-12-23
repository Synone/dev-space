# DevSpace collaboration instructions

## Roles
- Owner: product vision, scope, approval and final decisions.
- Claude: implementation, testing, technical feasibility validation and implementation reports after owner authorization; may propose alternatives during review.
- ChatGPT: product requirements, architecture and UX proposals, independent review and consolidation of approved decisions; do not implement application code.
- Future DevSpace runtime roles (Lead/Developer/Explorer/Reviewer) are product features, not these external collaboration roles.

## Current gate: planning and joint review only
Read README.md, docs/product/DECISIONS.md, docs/product/DevSpace-Product-and-Technical-Spec-v0.5.md, docs/design/DevSpace-Studio-Canvas-UI-UX-v0.3.md, docs/design/mockups/README.md, docs/product/ROADMAP.md, docs/architecture/PHASE-0-VALIDATION-PLAN-v0.3.md, docs/architecture/C-003-CONSOLIDATION.md, docs/architecture/C-004-BASELINE-REVIEW.md, docs/architecture/C-005-CONSOLIDATION.md, docs/architecture/C-006-REVIEW.md, docs/architecture/PHASE-0-SETUP-SHEET.md and docs/agents/COLLAB.md. C-006 is done and C-007 is a documentation review only; decisions D14–D28 recorded; no P0 authorization. Treat explicit owner-approved decisions as binding. Any new defaults are proposals, not final facts. Do not scaffold, install dependencies, run agent sessions, touch unrelated repositories or start implementing until the owner explicitly authorizes an agreed phase.

## Collaboration protocol
1. Before work, read the latest collaboration log and roadmap and inspect repository state. Do not infer implementation authorization from a merged document or earlier discussion.
2. Record new findings or handoffs with the next C-NNN identifier, author, scope, evidence, status, risks and next owner. Reference exact files/commits.
3. Keep review documentation separate from code; during R0 (C-003 to C-007), only documentation changes are permitted. Use isolated branches and reviewable changes; no merge without owner approval.
4. Document disagreements explicitly with severity, tradeoffs, alternatives and a proposed resolution. Do not silently change an owner decision.
5. Update decisions register/roadmap only for actual decisions and verified progress. Never label a proposed stage as complete.
6. Do not commit credentials, local absolute paths, private data, raw sensitive transcripts, generated secrets or unrelated book/source material. This repository is public.
7. No API-cost escalation or subscription-limit bypass. Never extract/repurpose credentials, use unrestricted permission bypass, or claim Windows isolation/concurrent capacity is verified before P0 evidence.
8. For this collaboration, the owner's initial request authorizes the documentation bootstrap; later repository push/merge follows explicit owner authorization. Future DevSpace product policies require approval before every push or merge.

## Authority
Owner's most recent explicit decisions > decisions register > product/technical spec > UI/UX spec > visual mockups. If a conflict or missing approval affects the task, pause and report. Mockups are visual references and illustrative data, not approved metrics, live runtime or unqualified permission grants. Existing Git worktrees alone are not a security boundary.
