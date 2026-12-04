# 54 — Concurrency, idempotency and resilience · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `35`, `51`. Worker, adapter and constraints exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (state rules, F2–F4), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (QR, fee, marks and notification checks), `docs/operations/DEPLOYMENT.md` (incident runbook), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S5, §S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the idempotency and worker tests from `16` and `35`.
**Gate:** none beyond closed feature gates.
**Human inputs needed:** none
**Produces:** add-only race, replay and failure-injection tests with a deterministic clock and ID source; `_state/PROGRESS.md` updates. Protected files: none.

## Role
You are a test engineer proving TuitionHub stays correct under double submits, replays, races and provider failures.

## Context
The docs define these rules, so each gets a test:
- Duplicate QR scans never create duplicate attendance (`PILOT_SPEC.md` F2, TH-03).
- Duplicate payment references never create a second receipt; stale allocation leaves the ledger unchanged (F3, TH-04).
- Marks edits after publish create a new version; a stale version is rejected with 409 and prior marks are preserved (F4, TH-05).
- Duplicate notification requests use idempotency keys and cannot send twice; provider callbacks replayed produce no second message and no state regression (`INTEGRATION_CONTRACT.md`).
- Provider timeouts, rate limits and outages leave `failed` with retry state; pause sends and replay idempotently with no duplicate and no false sent (`DEPLOYMENT.md` runbook).
- Worker restarts mid-send must not resend; two workers must not send the same row.
- Provider status updates the notification only, never source records.
- Case IDs: TH-F2-F, TH-F3-F, TH-F4-F, TH-NT-01.

## Task
1. **Race tests:** fire N parallel scans for the same student and session; N parallel receipts with the same reference; two concurrent allocations against one due; two concurrent publishes of the same mark; concurrent approvals of one notification. Assert exactly one winner, correct 409 or "already recorded" responses, and unchanged totals.
2. **Replay tests:** replay the same request with the same idempotency key, the same webhook event ID, and the same worker claim.
3. **Failure injection** at the provider fake: timeout, 5xx, 429, malformed body, success-but-lost-response; assert state, retry timing with a fixed clock and random source, and no false success.
4. **Crash tests:** kill the worker between provider accept and database write (simulate) and assert no resend.
5. **Clock and ID determinism:** run the suite with injected clock and ID source; add a test that fails if real time or randomness is used in domain code.
6. Restart-safety: server restart between steps preserves state.

## Process
1. **Explore (read-only):** read the transaction and constraint code, the worker claim logic and the existing concurrency tests.
2. **Plan:** at most 6 bullets (races, harness for parallelism, determinism).
3. **Tests first:** write the tests; prove each can fail by temporarily removing the guard (constraint, key check, version check) and restoring it.
4. **Implement:** tests and helpers only; if a real race is found, record a finding for `90`.
5. **Verify:** format, lint, typecheck, run the concurrency tests ten times to expose flakes; whole suite; audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: injected clock, no sleeps (use barriers or promises), behaviour names with case IDs (`TH-F2-F ten parallel scans record one attendance`).
- Standards: `§S6` idempotency, version guard, 409 and database constraints; `§S5` timeouts, backoff with jitter and cap, never false success; `§S7` determinism.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`, `only` or `xfail`, no mocking the unit under test (never mock the database to simulate a race), no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert outcomes. Readable failure messages.
- Do not build: new retry features, queue infrastructure, chaos tooling, load tests (`57`).
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Synthetic data only; no live provider.
- Do not change protected files.

## Acceptance (done means)
- [ ] Parallel duplicate scans and receipts create exactly one row (TH-F2-F, TH-F3-F)
- [ ] Stale marks or allocation writes return 409 and preserve prior state (TH-F3-F, TH-F4-F)
- [ ] Replayed requests, webhooks and worker claims change nothing the second time (TH-NT-01)
- [ ] Provider failure modes behave per the contract with no false success (TH-F4-F)
- [ ] Mid-send crash does not duplicate (TH-NT-01)
- [ ] Tests are deterministic over ten runs; clock and ID injected
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, add sleeps or retries to hide a race, weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results (including the ten-run result), (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: races found, guard removals used to prove tests can fail. Propose a Conventional Commit (`test: add concurrency, replay and failure-injection tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A real race exists (report it as a finding for `90`).
- The database or harness cannot run true parallel transactions.
- The expected winner of a race is not specified by the docs.
