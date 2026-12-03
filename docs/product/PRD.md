# Product requirements — TuitionHub

Status: proposed for client confirmation. Budget envelope: ₹30,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Tuition institutes track attendance, fees, marks and parent updates across registers and chat. The buyer is one institute owner; the buyer pays the studio **₹30,500** and pays notification-provider, hosting and message fees directly. Today staff mark attendance manually, record fee dues/receipts in a ledger, publish marks on paper and message parents individually. The job is to maintain one student roster, record staff-supervised QR attendance, track fee dues/receipts, publish marks and send approved parent notifications. The buyer can show a student record, attendance/fee status and controlled parent communication.

## Users and intended result

- **Institute staff/admin:** manages roster/batches, supervises QR attendance, records fees/receipts, enters/publishes marks and approves/queues parent notifications.
- **Teacher/staff:** takes attendance and enters marks for assigned batches if granted; cannot manage fees, approve notifications or access unassigned batches.
- **Student:** views own attendance/marks/fees if enabled and presents a QR; cannot self-check-in without staff supervision or edit records.
- **Guardian/parent:** views linked student's approved attendance/marks/fees and manages notification consent; cannot access other students or edit records.
- **Worker/service:** computes dues/attendance projections and sends approved notifications; cannot alter source records or approve its own queue.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Maintain one institute student roster with batches, guardian links, consent and enrollment status.
2. **F2:** Record staff-supervised QR attendance with signed QR, session/batch validation and duplicate/identity limits.
3. **F3:** Track fee dues and receipts with approved fee rules, unique payment references and allocation history.
4. **F4:** Publish marks with visibility/version controls and send staff-approved, consented parent notifications with provider status and idempotent retry.

## Main user journey

Staff creates the roster/batches and opens an attendance session. A student presents a QR and staff supervision records one attendance. Fee rules generate dues and staff records receipts. Teachers enter marks and authorized staff publishes them. Approved events can queue a parent notification, staff approves and provider status is recorded. Provider callbacks never change source records.

Domain lifecycle proposal: student `enrolled → active → fee_due_or_paid → completed`; attendance `session_open → recorded`; marks `draft → published`; notification `queued → approved → sent_or_failed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove QR supervision/duplicate/identity limits, fee/reference/allocation integrity, marks visibility/addenda, consent/opt-out and idempotent notifications.
- Prove students/guardians cannot see others, teachers cannot access unassigned batches and worker/anonymous cannot alter records or approve messages.
- No online examinations, LMS video, accounting integration, biometric attendance or unsupervised self-check-in claim. Agree numeric targets using representative students/batches before acceptance.

## Dependencies and launch constraints

- The client supplies staff/guardian roles and consent, batches, QR duplicate/identity limits, fee/receipt rules, marks visibility, notification provider/approval and minors' retention (`PILOT_SPEC.md` §3).
- One institute, approved staff, batches/students/guardians, one QR scheme, one fee rule set, one notification channel/template and one production environment.
- No online examinations, LMS video, accounting integration, biometric attendance or unsupervised student self-check-in.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged staff/teacher/student/guardian access, signed QR token hashes, integer minor-unit money, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable guardian/attendance screens. Baseline workload is one institute, not an LMS or accounting platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. TH-01 through TH-07 are unresolved build/acceptance blockers; TH-08 is a commercial gate.
