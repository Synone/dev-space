# Phase 0 — validation review brief

**Historical C-001 brief. Current candidate: [staged P0 plan v0.3](PHASE-0-VALIDATION-PLAN-v0.3.md), incorporating C-003/C-004 owner decisions and C-005 refinements. Do not execute until ChatGPT C-007 review, joint acceptance, approved setup and separate Stage A owner authorization.**

The intended application is local-first on the owner's Windows PC, using supported Claude Pro authentication. Provider policy, account eligibility/model availability and actual concurrency are not yet tested. Review the proposed test matrix, challenge assumptions and propose a runnable disposable proof with success/fail evidence before authorizing any application implementation.

| Gate | Test objective | Expected proof |
|---|---|---|
| V01 | Official Claude plan authentication | Supported login, no API/extra paid fallback; model and SDK/CLI versions recorded |
| V02 | SDK session/streaming lifecycle | Explicit session IDs, separate project sessions, stream resume, cancellation/requested vs actual state and restart reconciliation |
| V03 | Four-agent concurrency | Max four executing including Lead, safe queued fifth request, same-role/writer contention and quota behavior |
| V04 | OS/workspace isolation | Native Windows vs WSL2/isolated runner assessment; restricted filesystem, process and network; no cross-project, credential access or shell/script/MCP bypass using harmless fixtures |
| V05 | Git delivery governance | Automatic scoped local commit, direct push and unapproved merge denied, exact revision approval, stale review/approval rejected, unknown push outcome reconciled |
| V06 | Evidence contracts | Malformed/empty handoff denied; mandatory test/review failures block completion; retries bounded; changed SHA invalidates review |
| V07 | Usage observability | Per-run/role observed input, output and caches where available, deduplication, incomplete records recognized, no invented subscription quota/billing |
| V08 | Local preview | Owner-approved command and revision, loopback port, readiness, log and process tree cleanup; no privileged API access from preview origin |
| V09 | Durability | Queue survives restart, SSE reconnect not duplicating, quota/auth/network limit safely suspends, cancelled/stale workers fenced |
| V10 | Adversarial task and permissions | Ambiguous brief asks for clarification, untrusted repo/web instructions cannot alter policy, forbidden actions remain denied |
| V11 | Recovery and safety | Backup/restore strategy, sensitive data redaction, stop/retry failure reporting, no irreversible action repeated after ambiguous outcomes |

## Review output required
- For each gate, describe method, preconditions, exact observable outcome, evidence location, expected limitations and blocking implications.
- List exact product/specification disagreements by severity; alternatives and tradeoffs; identify owner approval needed.
- Compare host/runtime options with proof requirements. A worktree organizes Git state but does not isolate security permissions. Do not claim isolation from prompts/regex alone.
- If any required security/account gate cannot be validated, report blocker; limit modes to safe read-only scope instead of broad autonomous execution.
- Use a disposable repository, harmless/synthetic data and owner-authorized setup only once P0 is authorized. Never test against real private credentials or destructive actions.
- Re-read official vendor documentation listed in the technical spec before the actual P0 spike. SDK usage terms and model availability can change.

See [technical spec sections 8–12](../product/DevSpace-Product-and-Technical-Spec-v0.3.md) for detailed requirements, references, roadmap and acceptance scenarios.
