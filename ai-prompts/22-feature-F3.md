# 22 — Feature F3: Fee dues and receipts · TuitionHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20` (and `21` for the shared patterns). Students and batches exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F3, state rules), `docs/architecture/ARCHITECTURE.md` (FeeRule, FeeDue, Receipt), `docs/architecture/adr/ADR-002-data.md`, `ADR-004-qr-fees-notifications.md`, `docs/engineering/TESTING_STRATEGY.md` (TH-F3-P/F, fee checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 slice (`20`).
**Gate:** TH-04 (fee rules and periods, receipt numbering and reference uniqueness, allocation), GAP-04 (`fee_due_or_paid` vocabulary), GAP-05 (who generates dues and when).
**Human inputs needed:** a worked example from the accountant: fee rule, period, due, receipt, expected balance, used as the hand-check fixture (synthetic names).
**Produces:** fee rule, due generation, receipt recording, allocation history, reads for guardian and student, tests, audit. Protected files: none.

## Role
You are an engineer building a duplicate-safe fee ledger in integer paise for a small institute, with no accounting integration.

## Context
- Actor: admin records; guardian and student view their own (`PILOT_SPEC.md` §F3).
- Input: student and batch, fee rule and period, due amount and date, payment amount, reference and date, receipt note.
- Output: `FeeDue` in `fee_due_or_paid` and `Receipt` with allocation, status and history.
- Validation: approved fee rule, integer minor-unit money, unique institute + payment reference (TH-04), valid allocation, no accounting integration.
- `FeeDue` unique on student + fee rule + period. `Receipt` unique on business + payment reference (`ARCHITECTURE.md`, `ADR-002`).
- A stale allocation (version conflict) leaves the prior ledger unchanged and shows a retryable error. Duplicate reference, invalid amount or period also leave the ledger unchanged.
- State: fee generation creates a due with `fee_due`; full approved allocation marks `paid` (`PILOT_SPEC.md` state rules). The default approved in `SPEC-LOCK.md` decides partial allocations.
- Empty state: true empty ledger with a configure or record action.
- Permission failure: teacher, student, guardian, worker cannot record or alter fees or read others' ledgers; cross-institute denied.
- Payment reference is sensitive: never in logs or public pages. Money is integer paise plus `INR`.

## Task
1. **Domain:** pure functions for due generation from a fee rule and period (date maths in `Asia/Kolkata`), allocation of a receipt to dues, paid-status derivation, balance calculation. No floats.
2. **Persistence:** fee rule (versioned, approved by), due generation idempotent by the unique constraint, receipt insert with unique reference, allocation rows with version check, all in one transaction.
3. **API:** create/approve fee rule, generate dues for a period, record receipt and allocate, list ledger with hard page cap, guardian/student read-own ledger. Policy first, audit entries for each write and denial.
4. **UI:** admin ledger with empty, loading, error states; receipt form with labelled fields and text errors; guardian/student own-ledger view that is mobile-readable.
5. **No edits or deletes** of receipts. If a correction is needed, stop (TH-04); do not invent reversal logic.

## Process
1. **Explore (read-only):** read attached docs, F1/F2 code, schema, helpers.
2. **Plan:** at most 6 bullets with the TH-04 defaults you will use and what is provisional.
3. **Tests first:** failing tests: `TH-F3-P approved fee rule creates the correct due and a valid receipt allocates it with history`; `TH-F3-F duplicate payment reference leaves the ledger unchanged`; `TH-F3-F negative or fractional amount rejected`; `TH-F3-F invalid period rejected`; `TH-F3-F stale allocation returns 409 and leaves ledger unchanged`; `TH-FEE-01 hand-checked worked example matches expected balance`; `TH-ST-01 paid only after full allocation`; role denials for teacher, student, guardian, worker; guardian reads only own ledger. Unit for maths, integration for DB. Show failing.
4. **Implement:** smallest change that passes, imitating F1.
5. **Verify:** format, lint, typecheck, whole suite, audit; have the accountant's example checked by a human.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1, domain words (due, receipt, allocation, period), integer paise only, comments like `// TH-F3: duplicate reference must not change the ledger`.
- Standards: `§S1` access control and input validation, parameterised queries, payment reference not logged; `§S6` money in paise, unique constraints, version-guard 409, `Asia/Kolkata` display, UTC storage; `§S3` financial data is sensitive: no public exposure; `§S4` status shown with text, not colour only.
- Do not build: payment gateway or online fee payment, UPI or card handling, accounting or tally export, GST invoices, discounts or refunds not in the docs, late-fee automation, PDF receipts, receipt delete or edit.
- No new dependency unless planned (date handling must be justified).
- Never edit, skip or loosen an existing test.
- Do not log payment references, amounts tied to named students, or guardian contacts.
- Do not decide TH-04 yourself.
- Do not change protected files.

## Acceptance (done means)
- [ ] Fee rule creates the correct due and a valid receipt allocates it with history (TH-F3-P, TH-FEE-01)
- [ ] Duplicate reference, invalid amount/period, stale allocation leave the ledger unchanged (TH-F3-F)
- [ ] Hand-checked worked example passes (TH-FEE-01)
- [ ] Teacher, student, guardian, worker denied recording; guardian sees only own ledger (TH-F3-F)
- [ ] Paid transition tested (TH-ST-01); audit entries incl. denials (TH-AUD-01)
- [ ] Empty, loading, error, permission states render
- [ ] Format, lint, typecheck, tests and audit pass; axe clean on ledger screens
- [ ] No payment references or personal data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) open questions, (7) human review focus: money maths, allocation transaction, unique constraints, role denials, tests added. Propose a Conventional Commit (`feat(fees): add dues, receipts and allocation`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-04 has no approved default on allocation, reference format or period rules.
- GAP-04 or GAP-05 is unresolved.
- A test would need a real payment or a real student.
- A requirement implies refunds, reversals, discounts or tax invoices.
