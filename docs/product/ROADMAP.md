# DevSpace roadmap and progress

Current phase: **R0 — C-005 accepted as the baseline (D28), Docker Desktop chosen for Phase 0 (D27); ChatGPT C-007 review pending.** C-002 review complete on Claude's branch; Q1–Q8 accepted, plus cool no-purple Studio Canvas. No P0 execution or application implementation authorized or performed. This tracker records review/direction, not verified runtime.

| Phase | Scope | Required exit gate | State |
|---|---|---|---|
| R0 | C-003 to C-007 joint document review | Docker Desktop change and setup sheet confirmed; separate owner authorization | C-007 pending |
| P0A | Script-only isolation before official login; supported subscription and credential protection | V04a scripted probes → V01 → V04b tool paths; no paid fallback or credential exposure; separate owner decision before P0B | Not authorized |
| P0B | Supervised sessions, quota/usage, Lead reserve, controlled concurrency and recovery | V02, V07 accounting, V03 cap/role/lease, V09; live only within owner reserve; separate decision before P0C | Not authorized |
| P0C | Git/import/export, evidence, hostile input, management/preview-origin stand-ins and redaction prototypes | V05, V06 except probe 5, V10, V08a, V11 mandatory P0 checks pass; evidence reviewed, owner authorizes P1 | Not authorized |
| P1 | Thin end-to-end engineering slice in disposable project | Secure API/SQLite, Lead Discuss/Plan/Execute/Audit, plan, Developer, trusted local commit, pinned independent review, owner acceptance, basic Approvals, exact tested fixture delivery | Planned |
| P2 | Multi-project concurrent orchestration | Durable scheduler/role caps, separate contexts, built-in templates, memory/profiles, retries, prerequisite revision gate V06-5 and recovery tests | Planned |
| P3 | Full operational UI and product experience | Overview, Command Center, Workflows, Projects/Product gallery, Team, Approvals, Usage/Runs/Audit, Settings, local previews only after V08b full launcher/browser egress proof; dark/light/responsive tested | Planned |
| P4 | Stabilization and owner pilot | Security/limit/recovery regression, backup/restore, storage/cleanup, UX acceptance, installation docs, explicit representative repo authorization | Planned |

## Design progress
- [x] Studio Canvas hybrid selected.
- [x] Initial historical concept group: Overview, Command Center, corrected Workflow Canvas, Observability.
- [x] Claude C-002 review and owner responses to Q1–Q8.
- [x] C-003 proposed Ocean Studio cool semantic light/dark token pairs; no-purple direction approved; calculated sample contrast pairs.
- [x] Claude C-004 consistency/risk review of consolidated v0.4/v0.2 and stage gates; owner agreed to O1–O4.
- [x] ChatGPT C-005 disposition of B1–B4, H1–H8, M1–M8 and U06–U09; v0.5 technical, v0.3 plan, v0.3 design consolidated review candidates.
- [x] Claude C-006 review; owner accepted the baseline and H8 sequencing (V08a P0; V06-5 P2; V08b before preview enablement P3) as D28.
- [ ] ChatGPT C-007 review of the Docker Desktop change (D27) and [setup sheet](../architecture/PHASE-0-SETUP-SHEET.md).
- [ ] Setup sheet prepared and approved by the owner.
- [ ] Owner acceptance of final detailed palette, controls and layouts.
- [ ] Approval Center high-fidelity design (first).
- [ ] Projects/Product Gallery, Agent Team, Settings/Runtime Management.
- [ ] Refresh core visual mockups to new palette and consistent states; dark/responsive/failure/empty states and rendered accessibility.
- [ ] Owner confirms usage credits off, official policy/auth, approved setup sheet and separately authorizes Stage A only; B/C each need new evidence-reviewed authorization.

Future: visual workflow authoring, optional extra theme families (architecture supports them initially), multi-service previews, multi-user/cloud, extra roles, richer RAG and deployment; separately approved only.

See [technical v0.5 §11–12](DevSpace-Product-and-Technical-Spec-v0.5.md), [P0 plan v0.3](../architecture/PHASE-0-VALIDATION-PLAN-v0.3.md) and [collaboration log](../agents/COLLAB.md). Preserve C-002 review history; mark phases done only with verified evidence and owner acceptance.
