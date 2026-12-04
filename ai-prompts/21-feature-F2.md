# 21 — Feature F2: Staff-supervised QR attendance · TuitionHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`. F1 exists and is the golden example; students, batches and teacher assignments are in the database.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F2, state rules), `docs/architecture/adr/ADR-001-stack.md`, `ADR-004-qr-fees-notifications.md`, `ARCHITECTURE.md` (security model), `docs/engineering/TESTING_STRATEGY.md` (TH-F2-P/F, QR checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 QR tokens, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 slice (`20`): domain module, policy call, repository, tests and UI states.
**Gate:** TH-01, TH-02 (QR content/rotation, supervision, identity), TH-03 (duplicates, wrong batch/session, manual correction), GAP-04 (attendance status values), GAP-07 (scanner and QR libraries).
**Human inputs needed:** how the QR reaches the student (printed card or shown on a phone); approval of the scanner library; test device with a camera for a manual check.
**Produces:** QR token issue/rotate/revoke, session open/close, scan endpoint, manual lookup fallback, attendance reads, tests, audit. Protected files: none.

## Role
You are a security-conscious engineer implementing supervised QR attendance where possession of a QR is never identity proof.

## Context
- Flow: staff or assigned teacher opens an `AttendanceSession` for a batch; a student presents a QR; the authenticated staff session scans it; one `Attendance` row is recorded with staff, batch/session and timestamp (`PILOT_SPEC.md` §F2).
- The docs say "worker validates" in F2 but `ADR-004` requires transactional validation in the authenticated request. Validate synchronously in the request; the worker never writes attendance (`00-PLAYBOOK.md §9`).
- QR payload: signed, unguessable, scoped to institute and student; store only the token hash and a version; rotation and revocation exist (`ADR-004`, `ARCHITECTURE.md`).
- Unique `Attendance(session, student)`; duplicate scan creates no extra row and shows a clear message. Wrong batch/session, invalid or revoked QR create nothing and show a retry or manual path.
- Manual lookup fallback exists (`ADR-001`). Manual correction rights follow TH-03; default is admin only with reason and audit.
- Session state `session_open → recorded`. A failed scan leaves prior state unchanged and visible.
- Empty state: no sessions or attendance shows a true empty register with a create-session action.
- Permission failure: student cannot self-check-in or scan others; guardian and anonymous cannot record; teacher cannot access unassigned batches.

## Task
1. **Domain:** pure functions for QR token creation and verification (pinned algorithm, constant-time compare, version check), session open/close rules, scan decision (`record`, `duplicate`, `wrong_batch`, `invalid`, `revoked`), manual correction rule.
2. **Persistence:** token hash storage with `qrVersion`, session and attendance writes in one transaction using the unique constraint as the final guard.
3. **API:** open session, scan, manual lookup record, close session, list session attendance, rotate/revoke a student's QR (admin). All call the policy first and write audit entries.
4. **UI:** staff session screen with a browser camera scanner, manual lookup fallback that works by keyboard, live-region result messages, empty register, error and permission states; student-visible QR for the approved delivery method.
5. **Rate limit** the scan endpoint.

## Process
1. **Explore (read-only):** read attached docs, F1 code, schema, policy module and helpers. Check the approved scanner library's installed docs.
2. **Plan:** at most 6 bullets. State any assumption about TH-02/TH-03 defaults.
3. **Tests first:** failing tests named by case: `TH-F2-P valid QR in an open session records one attendance with staff, batch and timestamp`; `TH-F2-F duplicate scan creates no extra attendance`; `TH-F2-F wrong batch is rejected`; `TH-F2-F tampered QR is rejected`; `TH-QR-01 revoked QR is rejected after rotation`; `TH-QR-01 rejects scan without a staff session`; `TH-F2-F student cannot self-check-in`; `TH-F2-F teacher cannot open a session for an unassigned batch`; `TH-ST-01 illegal session transitions rejected`; no raw token in logs. Unit for domain, integration for endpoints. Show failing.
4. **Implement:** smallest change that passes, imitating F1.
5. **Verify:** format, lint, typecheck, whole suite, audit; manual camera check recorded as `M` evidence for `55`.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1, domain words (session, scan, token), no clever crypto, comments like `// TH-F2: QR possession is not identity proof`.
- Standards: `§S1` QR tokens (signature, hash-only storage, constant-time compare, rate limit, no token in logs), access control per role; `§S4` scanner has a keyboard fallback and announced results; `§S6` unique attendance constraint and idempotent response; `§S3` no attendance data in logs.
- Do not build: biometric or face matching, geofencing, student self-check-in, unattended kiosk mode, attendance-based fines, analytics dashboards, parent push on every scan (notifications are `23`).
- No new dependency unless planned; scanner and QR image libraries must pass `§S2` verification.
- Never edit, skip or loosen an existing test.
- Do not log the QR token, student names or guardian contacts.
- Never treat a valid QR as proof of identity: staff supervision and manual confirmation must stay in the flow.
- Do not change protected files.

## Acceptance (done means)
- [ ] One attendance recorded for a valid QR in an open session with staff, batch and timestamp (TH-F2-P)
- [ ] Invalid, revoked, wrong-batch and duplicate scans create nothing (TH-F2-F, TH-QR-01)
- [ ] Student, guardian, anonymous cannot record; teacher blocked on unassigned batch (TH-F2-F)
- [ ] Token stored hashed only; rotation and revocation tested (TH-QR-01)
- [ ] Session transitions tested (TH-ST-01); audit entries including denials (TH-AUD-01)
- [ ] Manual fallback works by keyboard; empty, error, permission states render
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Axe clean on session and scan screens
- [ ] No tokens, secrets or personal data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (scanner and QR libraries only, if planned), (5) assumptions, (6) open questions, (7) human review focus: token verify function, transaction, policy calls, scan endpoint rate limit, tests changed or added. Propose a Conventional Commit (`feat(attendance): add supervised QR attendance`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-02, TH-03 or GAP-04 has no approved default.
- The scanner library fails the `§S2` check.
- A rule would let a student record attendance without staff supervision.
- The docs' "worker validates" wording would force attendance writes outside the staff request.
