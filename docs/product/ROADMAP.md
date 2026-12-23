# DevSpace roadmap and progress

Current phase: **R0 — joint specification review (C-001 open)**. No technical feasibility proof or application implementation has started.

| Phase | Scope | Required exit gate | State |
|---|---|---|---|
| R0 | Consolidate owner decisions, product/technical proposal, UX mockups and Claude review | Joint agreement on constraints; explicit owner authorization for P0 | Awaiting Claude review |
| P0 | Disposable runtime and safety feasibility spike | Supported Claude Pro login, observed usage, four-run cap, durable sessions, permission/isolation, guarded Git, preview isolation, recovery tests with evidence | Not authorized |
| P1 | Platform foundation and Studio Canvas shell | Local API, DB/migrations, authentication, registry/onboarding, tokens/themes, secure process boundaries | Planned |
| P2 | Lead conversation and durable orchestration | Four modes, persistent sessions/streaming, plan validation, role profiles, queue and recovery | Planned |
| P3 | Engineering collaboration | Templates, dependency scheduling, bounded retries, worktree/local commits, handoff/review and verified approval executor | Planned |
| P4 | Operational UI | Overview, Command Center, Workflows, Agent Team, Approvals, Observability, consistent task inspector/errors and accessibility | Planned |
| P5 | Product workspace | Catalog and version information, approved local launcher, readiness/stop/logs and safe preview | Planned |
| P6 | Stabilization and owner pilot | Security/capacity/recovery tests, backup/restore, docs, visual and workflow acceptance | Planned |

## Design progress
- [x] Studio Canvas selected by owner.
- [x] Initial concept group: Overview, Command Center, corrected Workflow Canvas, Observability.
- [x] UI/UX v0.1 and Product/Technical v0.3 review drafts.
- [ ] Owner feedback on detailed screen density, controls and design tokens.
- [ ] Projects/Product Workspace & gallery high-fidelity design.
- [ ] Agent Team configuration high-fidelity design.
- [ ] Reviews & Approvals high-fidelity design.
- [ ] Settings & Integrations high-fidelity design.
- [ ] Full dark-theme and responsive states; accessibility checks after design/implementation.
- [ ] Claude C-001 review and reconciliation.
- [ ] Owner authorizes P0 only after joint agreement.

Future scope: custom visual workflow authoring, extra roles/multi-user, cloud, richer multi-service previews, advanced RAG, deployment automation. Do not schedule as MVP without owner decision.

See [specification §11–12](DevSpace-Product-and-Technical-Spec-v0.3.md) for phase descriptions and acceptance tests A01–A22. Every phase requires evidence and owner acceptance. Update this tracker from verified work, not optimism or model output.
