# 23 — Feature F4: Marks and approved parent notifications · TuitionHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`–`22`. Provider adapter (`30`) and worker (`35`) do not exist yet; this prompt uses a fake provider port.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F4, state rules), `docs/architecture/ARCHITECTURE.md`, `adr/ADR-004-qr-fees-notifications.md`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (TH-F4-P/F, marks and notification checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S3, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 slice (`20`); for state machines, also the F2 session logic.
**Gate:** TH-01 (consent), TH-05 (scale, visibility, edit/addendum, publish rights), TH-06 (channel, template, consent/opt-out, approval, schedule), GAP-05 (which events queue a notification), GAP-06 (notification uniqueness).
**Human inputs needed:** assessment scale and visibility rules; approved notification event list and template text placeholder.
**Produces:** marks entry/publish/version, guardian marks view, notification queue with eligibility, consent check and approval, fake provider port, tests, audit. Protected files: none.

## Role
You are an engineer building versioned marks and an idempotent, consent-gated notification queue for a minors' data product.

## Context
- Marks: assigned teacher enters `draft`; admin publishes `draft → published`; edits after publish create a new version or addendum with reason and preserve prior marks (TH-05, `PILOT_SPEC.md` state rules). Scale validated per assessment. Guardians and students see only published marks of their own.
- Notification states: `queued → approved → sent`, plus `delivered`, `failed`, `opted_out` (`PILOT_SPEC.md` §F4). Sending is `35`; provider adapter is `30`.
- Validation: marks within the approved scale, assigned teacher and batch, guardian consent and template, one notification per student/event/rule (TH-06).
- Eligible events create a `queued` notification; staff approval is required before send; the worker cannot approve its own queue and provider status never changes source records.
- Idempotency key and unique constraint prevent a duplicate message; opt-out suppresses future sends and is recorded.
- Error state: invalid marks, missing consent or provider failure leaves prior state unchanged with retryable evidence; no false success.
- Permission failure: teacher cannot publish outside scope or approve notifications; guardian and student cannot edit marks; worker cannot approve; anonymous denied.
- Message content may include only approved student, attendance, marks or fee fields (`INTEGRATION_CONTRACT.md` Data limits).

## Task
Ordered sub-steps, each green before the next:
1. **Marks domain and persistence:** assessment, score, scale check, versioning, publish, post-publish addendum, visibility rule, stale-version 409.
2. **Marks API and UI:** teacher entry for assigned batches, admin publish, guardian and student published-only view; empty, loading, error states.
3. **Notification domain:** eligibility (event, consent, opt-out, template version), idempotency key from the approved rule, state machine, approve and retry-with-same-key transitions.
4. **Notification persistence and API:** queue on eligible event inside the same transaction as the source event where the event is marks publish; staff approve; list queue with status and sanitized error; manual retry reuses the key.
5. **Fake provider port:** an interface used by tests; the real adapter comes in `30`.
6. **Consent for notifications:** guardian sets or withdraws notification consent as its own purpose; withdrawal suppresses future sends.
7. **Audit** for marks entry, publish, addendum, queue, approve, retry, opt-out, denials.

## Process
1. **Explore (read-only):** read attached docs, F1 and F2/F3 code, schema, helpers, policy module.
2. **Plan:** at most 6 bullets; list approved TH-05/TH-06 defaults and GAP-05 and GAP-06 choices.
3. **Tests first:** failing tests: `TH-F4-P assigned teacher enters marks, admin publishes, consented guardian notification is approved and records provider status via the fake`; `TH-F4-F marks outside the scale are rejected`; `TH-F4-F missing guardian consent queues nothing`; `TH-F4-F teacher cannot publish outside scope`; `TH-F4-F teacher cannot approve a notification`; `TH-F4-F worker identity cannot approve its own queue`; `TH-F4-F duplicate request creates no second notification`; `TH-MK-01 post-publish edit creates an addendum and preserves the prior mark`; `TH-MK-01 guardian cannot see draft marks`; `TH-ST-01 illegal marks and notification transitions rejected`; `TH-NT-01 opt-out suppresses a future send`; stale version returns 409. Show failing.
4. **Implement:** smallest change that passes, imitating F1.
5. **Verify:** format, lint, typecheck, whole suite, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1, domain words (mark, assessment, addendum, notification), no unused provider abstractions beyond the one port, comments like `// TH-F4: provider failure must not change the mark`.
- Standards: `§S1` access control, schema validation, no marks or guardian data in logs; `§S3` consent per purpose with notice version, withdrawal as easy as giving consent, marks treated as sensitive and visible only to authorized guardians; `§S6` version field, idempotency key, unique constraint, 409; `§S4` marks and status shown with text, mobile-readable guardian view.
- Do not build: online examinations, question banks, grading automation, rank lists, public result pages, report-card PDF, bulk SMS marketing, scheduled or automatic sending, real provider calls (that is `30`).
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Do not log marks, student names, guardian contacts or message text.
- Do not decide TH-05 or TH-06 yourself.
- Never overwrite published marks. Never mark a notification `sent` without a provider result.
- Do not change protected files.

## Acceptance (done means)
- [ ] Marks flow draft → published with versioned addenda; guardians see published own only (TH-F4-P, TH-MK-01)
- [ ] Invalid marks, missing consent, provider failure (via fake) leave prior state unchanged and retryable (TH-F4-F)
- [ ] Teacher, guardian, student, worker, anonymous limits enforced (TH-F4-F)
- [ ] Duplicate request creates one notification; opt-out suppresses (TH-F4-F, TH-NT-01)
- [ ] State machines tested for every legal and illegal transition (TH-ST-01); audit incl. denials (TH-AUD-01)
- [ ] Empty, loading, error, permission states render; axe clean on marks and queue screens
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No marks, contacts or message text in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) open questions, (7) human review focus: version/addendum logic, consent check, approval rule, idempotency constraint, role denials, tests added. Propose a Conventional Commit (`feat(marks): add marks publishing and notification queue`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-05 or TH-06 has no approved default, or GAP-05/GAP-06 is unresolved.
- A rule would let the worker approve or alter source records.
- Message content would need a field outside the approved list.
- The slice needs more than about 15 files and cannot be split cleanly.
