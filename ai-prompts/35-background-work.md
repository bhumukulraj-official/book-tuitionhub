# 35 — Background work: notification worker · TuitionHub

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `23`, `30`. Queue, approval, adapter and `ProviderEvent` exist.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (worker, monitoring, incident runbook), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT.md` (retry, failure), `docs/product/PILOT_SPEC.md` (worker role, F4), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S5, §S3, §S1), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F4 and `30` code for style; test helpers from `16`.
**Gate:** TH-06 (schedule, retry, approval), TH-04 and GAP-05 (due generation owner), TH-07 (retention run), GAP-08 (polling for status).
**Human inputs needed:** approval of `NOTIFICATION_MAX_ATTEMPTS` and budget cap behaviour; retention period if known.
**Produces:** `npm run worker` entry, send loop, retry scheduler, status polling (if GAP-08 says so), heartbeat, graceful shutdown, pause rule, tests. Protected files: `package.json` scripts (the `worker` script only, if not already set in `12`).

## Role
You are an engineer building a bounded, idempotent worker that can only send what staff approved.

## Context
- Worker is a separate process from the web app, same database (`ARCHITECTURE.md`, `DEPLOYMENT.md` step 3).
- Worker role: sends approved notifications, creates and updates `ParentNotification` and `ProviderEvent`; it cannot alter attendance, fees or marks and cannot approve its queue (`PILOT_SPEC.md`).
- Only rows in `approved` are eligible; `nextAttemptAt` controls retry (`ARCHITECTURE.md` entity list).
- Retry: bounded exponential backoff with jitter for transient failures; permanent failures stop for staff review; manual retry reuses the same idempotency key (`INTEGRATION_CONTRACT.md`).
- Incident behaviour: provider outage or expired credential pauses sends, keeps queued notifications and replays idempotently with no duplicate and no false sent state (`DEPLOYMENT.md` runbook).
- Cost control: pause sends on repeated permanent failure or budget exhaustion (`DEPLOYMENT.md` monitoring).
- Monitoring signals: notification failures, old jobs, backup age. Alerts carry no student or guardian payloads.
- Dues "computing" by the worker is undefined (GAP-05); it may only produce derived read models, never source records.
- The retention job belongs here as a scheduled task but runs dry-run until TH-07 closes (`39` owns its rules).

## Task
1. **Send loop:** claim due approved rows with a lock that is safe for two worker processes (skip-locked style), call the adapter, record result and next attempt; a crash mid-send must not produce a second message (idempotency key plus provider reference check).
2. **Retry scheduler** using an injected clock and random source.
3. **Pause rule:** repeated permanent failures or a configured cap stop sends and expose that state to staff.
4. **Status polling** only if GAP-08 chose polling; otherwise skip.
5. **Heartbeat** readable by the readiness endpoint; graceful shutdown finishing the in-flight item.
6. **Worker identity** limited by the permissions in `15`.
7. **Hook** for the retention job from `39` without implementing deletion here.

## Process
1. **Explore (read-only):** read attached docs, the queue code and tests, the adapter, the clock and ID helpers.
2. **Plan:** at most 6 bullets (claim strategy, retry formula, pause, tests, risks).
3. **Tests first:** failing integration tests on real PostgreSQL with a fake provider: `TH-F4-P approved notification is sent once and stores the provider reference`; `TH-NT-01 two workers claiming at once send exactly one message`; `TH-NT-01 crash after the provider accepted does not resend`; `TH-F4-F unapproved or queued rows are never sent`; `TH-F4-F worker cannot change marks, attendance or fees`; `TH-F4-F transient failure retries with backoff and stops at the max attempts`; `TH-F4-F permanent failure stops for staff review`; `TH-NT-01 opted-out guardian is skipped`; unit tests for the backoff formula with a fixed clock and random source. Show failing.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, whole suite, audit; start the worker against the test DB and confirm a clean shutdown.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, no queue framework unless the plan names one, domain words (attempt, approved, retry), comments only for the why.
- Standards: `§S5` stateless process, timeouts, backoff with jitter and cap, graceful shutdown, no false success; `§S1` worker identity is least-privilege, no personal data in logs; `§S3` no guardian contact or message text in logs.
- Do not build: a message-broker deployment, a scheduler service, scheduled or automatic sends without staff approval, multi-provider failover, bulk campaigns, dashboards.
- No new dependency unless planned.
- Never edit, skip or loosen an existing test; no `sleep`-based tests.
- Do not log message text, contacts or provider payloads.
- Do not change protected files beyond the `worker` script.

## Acceptance (done means)
- [ ] Approved notification is sent exactly once (TH-F4-P, TH-NT-01)
- [ ] Concurrent workers and mid-send crash cannot duplicate a send (TH-NT-01)
- [ ] Only `approved` rows are sent; worker cannot touch source records (TH-F4-F)
- [ ] Retry, max attempts, permanent failure, pause rule behave as specified (TH-F4-F)
- [ ] Opt-out skipped; heartbeat feeds readiness; graceful shutdown tested
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No personal data in logs or fixtures (TH-PRV-01)
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (claim strategy, backoff constants), (6) open questions, (7) human review focus: claim and lock logic, idempotency on crash, worker permissions, pause rule. Propose a Conventional Commit (`feat(worker): add notification send loop and retry`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-06 retry or schedule rules are not approved.
- A requirement implies the worker writes attendance, fees or marks (GAP-05).
- The database cannot support safe concurrent claiming as planned.
- A real provider call would be needed.
