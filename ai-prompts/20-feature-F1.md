# 20 — Feature F1: Student roster · TuitionHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `10`–`16`. Schema, auth/policy layer and shared helpers exist; `_state/PLAN.md` approved.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F1, state rules, roles), `docs/product/PRD.md`, `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (TH-F1-P/F), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S3, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **Your result becomes the golden example**, so keep it clean, idiomatic and typical of how this codebase should look. Later prompts imitate its structure, test style and naming.
**Gate:** TH-01 (roles, batches, enrollment/completion, consent), TH-07 (minors' retention and consent policy). Without approved defaults for both, stop.
**Human inputs needed:** approved consent wording placeholder and the fields the institute may collect about a student (data minimisation).
**Produces:** F1 domain module, route handlers or actions, roster and batch UI, tests, audit entries, consent records. Protected files: none.

## Role
You are a senior full-stack engineer building the roster slice for a coaching institute where every student is a minor.

## Context
- Actor: admin. Input: student name and ID, batch, guardian contact and consent, enrollment status, optional teacher assignment (`PILOT_SPEC.md` §F1).
- Output: `Student` and `Guardian` linked through `StudentGuardian`, with batch and status history.
- Validation: required fields, unique student ID, valid batch and guardian, minors' data minimised, consent present (§F1).
- Student lifecycle: valid roster and batch creates `enrolled`; activation moves `enrolled → active`; completion follows TH-01. Fee status is added by F3. Illegal transitions are rejected.
- Empty state: empty roster with an add-student action. Error state: duplicate ID, invalid batch/guardian or missing consent leaves the roster unchanged and shows field errors.
- Permission failure: teacher, student, guardian, anonymous cannot manage the roster or read other students; cross-institute denied. Teachers read only assigned batches.
- Consent is a recorded affirmative action with purpose, notice version, timestamp, channel and who recorded it; no pre-ticked box (`§S3`). Notification consent is a separate purpose, captured in `23`/`39`.
- Collect the minimum. No tracking or profiling of children.

## Task
Build, in thin vertical order (data → logic → API → UI → tests):
1. **Domain:** student and batch rules as plain functions: create, activate, complete, assign teacher, change batch (recording history), with legal/illegal transition table.
2. **Persistence:** repository functions scoped by institute, batch assignment and guardian link, using the helpers from `16`.
3. **API:** create/edit student, create/edit batch, assign teacher, list roster with a hard page cap, read one student. Each calls the policy module first.
4. **UI:** roster list with empty, loading and error states; add-student form with labelled fields, consent checkbox unticked by default, field-level errors; batch management; keyboard and mobile usable.
5. **Audit:** `AuditEntry` for create, edit, status change, batch change, and denied attempts, with no guardian contact or student name in the entry payload.
6. **Seed:** reuse the synthetic seed from `14`; do not add real data.

If the plan shows more than about 15 files, do batches first, then students, each green before the next.

## Process
1. **Explore (read-only):** read the attached docs, the schema, the policy module, the `16` helpers and the closest existing route and test.
2. **Plan:** at most 6 bullets (modules, files, tests, risks). Ask if TH-01 or TH-07 defaults are unclear.
3. **Tests first:** write one failing test per rule, named with the case ID: `TH-F1-P creates a student, guardian link and consent record and shows the student in the roster`; `TH-F1-F rejects a duplicate student ID and leaves the roster unchanged`; `TH-F1-F rejects an unknown batch`; `TH-F1-F rejects a student without guardian consent`; `TH-ST-01 rejects completed → active`; `TH-AUD-01 writes an audit entry without guardian contact`; empty-state test. Unit tests for domain, integration tests for API on real PostgreSQL. Show them failing.
4. **Implement:** smallest change that passes; follow the planned structure.
5. **Verify:** format, lint, typecheck, new tests, whole suite, audit.
6. **Self-review the diff:** remove anything not needed. Confirm this slice is the pattern later features should copy.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain words (student, guardian, batch), thin handlers, small functions, comments only for non-obvious why such as `// TH-F1: roster unchanged on failure`.
- Standards: `§S1` every handler calls the policy, input schema-validated (student number, batch ID, E.164 phone), parameterised queries; `§S3` consent record and data minimisation, no minors' data in logs; `§S4` labelled fields, text errors, live-region result messages, 24 px targets, 320 px reflow; `§S6` unique student number per institute, UTC timestamps.
- Do not build: bulk import or data migration from old registers, student self-registration, student photo or document upload, biometrics, public student pages, multi-institute management, accounting fields.
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Do not log names, contacts or consent details. Use opaque IDs.
- Do not decide TH-01 yourself; use the approved default.
- Do not change protected files.

## Acceptance (done means)
- [ ] Admin creates a valid student with batch, guardian link and consent and sees the roster (TH-F1-P)
- [ ] Duplicate ID, invalid batch/guardian, missing consent each leave the roster unchanged with field errors (TH-F1-F)
- [ ] Teacher/student/guardian/anonymous cannot manage the roster; cross-institute access denied (TH-F1-F)
- [ ] Legal and illegal student transitions are tested (TH-ST-01)
- [ ] Audit entries exist for each write and denial without personal data (TH-AUD-01)
- [ ] Empty, loading, error and permission states render
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Axe run clean on roster and add-student screens
- [ ] No secrets, personal data or real payloads in logs or fixtures
- [ ] `_state/PROGRESS.md` updated (prompt status, case IDs covered)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) open questions, (7) human review focus: consent capture, policy calls, scope-limited queries, tests added. Then propose a Conventional Commit (`feat(roster): add student and batch management`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-01 or TH-07 has no approved default, or the consent wording is not supplied.
- A field you would store is not in `PILOT_SPEC.md` or `SPEC-LOCK.md`.
- Teacher assignment rules conflict with ADR-003.
- Anything would touch real student data.
