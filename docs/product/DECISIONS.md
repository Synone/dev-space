# DevSpace decision register

Status: owner-approved baseline as of 23 December 2026; implementation is not authorized.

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

The earlier proposals for a two-agent global cap and Minimal Studio-only identity are superseded by D09 and Studio Canvas selection respectively.

## Recommendations requiring joint technical review
| Topic | Current proposal | Status |
|---|---|---|
| Runtime | Official Claude Agent SDK TypeScript; dedicated identifiable runs; avoid unscheduled nested agents | Proposed; P0 validation |
| Role scheduling | Cap four physically running agents globally including Lead and one active execution per role; queue safely | Proposed interpretation of D09 |
| Host isolation | Native Windows vs WSL2/isolated runner; choose only after containment and account proof | Open |
| Stack | Angular/Signals/RxJS/CDK, NestJS, PostgreSQL, durable jobs, SSE; optional Prisma, Cytoscape.js, ECharts, Monaco | Proposed |
| Git trust | Trusted local Git service, separate approved remote executor; no unrestricted repo credentials for workers, draft PR/force push policies | Proposed; human push/merge gate mandatory |
| Preview | Approved local commands, separate origin, loopback ports, browser tab fallback if safe embedding not feasible | Proposed |
| Model choice | Configurable routine/complex/lightweight model presets; availability and quota verified on account | Proposed |
| Retention | Sanitized structured logs and artifacts; configurable retention/backup; no indiscriminate raw sensitive transcript capture | Proposed |
| UI hierarchy | 8 entries with Products as Projects subview and Usage/Runs/Audit inside Observability | Proposed; overview/command/workflow/observability concepts ready |
| UI completion | Project/Product, Agent Team, Approvals, Settings, dark/responsive details | Pending visual review |

Approval of a design direction does not mean visual mockups or full technical proposal are final. Add future approved decisions with date/owner confirmation, note superseded choices and update affected documents. Preserve history.
