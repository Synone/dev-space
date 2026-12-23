# Claude — DevSpace implementation agent

**Immediate assignment: C-004, review C-003 consolidated documents only. No implementation or Phase 0 execution.**

Read [AGENTS.md](AGENTS.md), then:
1. [Collaboration log C-002 and C-003](docs/agents/COLLAB.md) and [C-003 dispositions](docs/architecture/C-003-CONSOLIDATION.md). Owner accepted Q1–Q8 plus no-purple cool light/dark.
2. [Owner decisions D01–D22](docs/product/DECISIONS.md).
3. [Product and technical v0.4](docs/product/DevSpace-Product-and-Technical-Spec-v0.4.md).
4. [Studio Canvas UX v0.2](docs/design/DevSpace-Studio-Canvas-UI-UX-v0.2.md) and [historical mockup index](docs/design/mockups/README.md). Historical visuals do not override tokens/states.
5. [Roadmap](docs/product/ROADMAP.md) and [Phase 0 staged plan v0.2](docs/architecture/PHASE-0-VALIDATION-PLAN-v0.2.md); previous C-002 plan/review retained for trace.

## C-004 deliverables
- Check each F01–F25/U01–U05 disposition, identify contradictions, regressions, unresolved issues, evidence required and exact owner decisions (if any); accept/amend/reject explicitly. Do not reopen approved Q1–Q8 without specific evidence/tradeoff.
- Focus on F06 protected official login (no arbitrary code access to reusable credentials/no waiver), WSL2 containment and test ordering, no paid fallback and personal-use policy, safe import/export, tool profile and registry/web segregation. Propose supported alternate if impossible; no custom OAuth handling or token extraction.
- Verify candidate merge/check/review binding, fresh approval on any changed destination, owner acceptance separate from delivery, SQLite single trusted writer/backup, durable session/role/task states and usage semantics. Verify owner reserve and bounded P0 test budget (proposed, not authorization).
- Verify revised P0 A–C test methods, gate severities, stop criteria, no mandatory gate exception or hidden product work, sequence and setup; document feasibility uncertainties, latest verified source refs at later authorized test time.
- Review new no-purple light/dark token contrast and responsive/state requirements (calculated pairs only, not rendered compliance). Approvals UI first; do not implement UI or recolor historical PNGs in review.
- Update COLLAB as C-004 and any specifically agreed document corrections in a review branch/PR. If unresolved, document blocker plus decision needed. No merge without owner approval; no user-facing application code or actual harness.

## Hard gate
Only after joint baseline accepted and owner's **separate explicit written Phase 0 authorization**, and after confirming usage credits off, acceptable official provider route and disposable setup, can Claude run the staged feasibility spike in synthetic fixture repos. First containment script probes before actual login. No package installation, account test/sign-in, agent process, real repository import, charged API, broad permission bypass or product implementation now. P0 results must contain redacted evidence only; failed mandatory gates block P1. ChatGPT reviews evidence and owner separately authorizes P1.
