# 14 — Data model · TuitionHub

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12`, `13`. Disposable PostgreSQL works in the integration harness.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (conceptual data model, state flow), `docs/architecture/adr/ADR-002-data.md`, `adr/ADR-004-qr-fees-notifications.md`, `docs/product/PILOT_SPEC.md` (state rules), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** TH-01, TH-02, TH-03, TH-04, TH-05, TH-06, TH-07 and GAP-02, GAP-04, GAP-06. `ADR-002` says exact constraints are set after TH-01 to TH-07 close. Where one is not closed, use only the approved default from `_state/SPEC-LOCK.md` and mark the column or constraint as provisional in the migration comment.
**Human inputs needed:** approval that the schema matches the approved defaults.
**Produces:** schema and migrations, DB constraints, indexes, synthetic seed script, a schema test suite. Protected files: none beyond adding new migrations.

## Role
You are a PostgreSQL schema engineer who puts every integrity rule of TuitionHub into the database, not only into code.

## Context
- Entities (`ADR-002`): `Student`, `Guardian`, `StudentGuardian`, `Batch`, `AttendanceSession`, `Attendance`, `FeeRule`, `FeeDue`, `Receipt`, `Mark`, `ParentNotification`, `ProviderEvent`, `AuditEntry`. Derived (assumed in `SPEC-LOCK.md`): user/session, QR token, consent record, fee allocation, mark version, retention run log.
- Required uniqueness: `Attendance` unique session + student; `FeeDue` unique student + fee rule + period; `Receipt` unique business + payment reference; `ParentNotification` idempotency key; `ProviderEvent` unique provider event ID; student number unique per institute; QR token hash unique.
- Every entity carries a stable opaque ID, `businessId` scope and created/updated timestamps. Money is integer paise plus currency. Timestamps are `timestamptz` UTC.
- Marks keep versions or addenda; prior versions are preserved (`PILOT_SPEC` state rules).
- State sets: student `enrolled`, `active`, `completed`; session `session_open`, then recorded attendance; marks `draft`, `published`; notification `queued`, `approved`, `sent`, `delivered`, `failed`, `opted_out`. `fee_due_or_paid` handling follows GAP-04's approved choice.
- `AuditEntry(actor, action, resource, timestamp, outcome)` must be append-only and must not hold minor, guardian, payment or provider data.
- Pilot scale is one institute; no multi-institute management exists, but `businessId` scope is still enforced.

## Task
1. Schema for all entities above with foreign keys, check constraints for status sets and non-negative money, and the unique constraints listed. Index every foreign key and the hot lookups: roster by batch, attendance by session, dues by student and period, receipts by reference, notifications by status and next attempt.
2. Guardian contact stored so it can be masked and excluded from logs; store E.164.
3. Append-only `AuditEntry` (no update or delete path in the app role, if the DB allows).
4. Reversible migrations in the planned tool, one per logical group, expand-then-contract compatible.
5. Synthetic seed: one institute, two batches, one teacher, a handful of fake students and guardians with obviously fake contacts, no real data.
6. Schema tests against real PostgreSQL proving each constraint rejects the bad case.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold's DB setup.
2. **Plan:** at most 6 bullets (tables, constraints, provisional items, risks). Ask if a closed decision contradicts the schema.
3. **Tests first:** write failing constraint tests, named with case IDs: `TH-F2-F rejects a second attendance row for the same session and student`; `TH-F3-F rejects a second receipt with the same payment reference`; `TH-F4-F rejects a second notification with the same idempotency key`; `TH-F1-F rejects a duplicate student number`; plus status check constraints and provider-event uniqueness.
4. **Implement:** schema and migrations.
5. **Verify:** run the migration forward and backward on a disposable database; run format, lint, typecheck, tests, audit.
6. **Self-review:** every constraint traces to a doc line or an approved default; nothing speculative.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no generic `data` columns, no JSON blobs where a column fits.
- Standards: `§S6` DB-level constraints, paise, UTC, opaque IDs, hard pagination in later queries; `§S3` minimal data, no personal data in audit; `§S1` parameterised access only.
- Do not build: attendance biometrics fields, accounting export tables, exam/LMS tables, multi-institute management tables, online payment tables, file storage tables.
- No new dependency unless planned.
- Never edit or loosen an existing test; do not edit applied migrations, only add new ones.
- Seed and fixtures are synthetic; never real names or numbers.
- Protected files: only new migration files.

## Acceptance (done means)
- [ ] Every unique constraint listed above is rejected by the DB in a test (TH-F1-F, TH-F2-F, TH-F3-F, TH-F4-F)
- [ ] Status check constraints exist and are tested; legal-transition logic is deferred to domain code in `20`–`23`
- [ ] Migrations run forward and backward cleanly on a disposable DB
- [ ] Indexes exist for every foreign key and hot lookup
- [ ] `AuditEntry` has no update path and no personal data columns
- [ ] Seed uses synthetic data only
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Provisional constraints are labelled with the decision ID
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (each provisional constraint), (6) open questions, (7) human review focus: unique constraints, status checks, audit append-only, migration reversibility. Propose a Conventional Commit (`feat(db): add schema and constraints`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-04 or TH-05 has no approved default and a constraint depends on it.
- GAP-06 (notification uniqueness) is unresolved.
- The docs and approved defaults disagree on a state name.
- A migration would be destructive on a non-disposable database.
