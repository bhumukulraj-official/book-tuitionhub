# Testing and acceptance — TuitionHub

Status: **cases defined; execution not yet recorded**. Use synthetic students/guardians/batches, QR scans and notification test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| TH-F1-P / TH-F1-F | Student roster | **Pass:** staff creates a valid student/batch/guardian relationship with required consent and sees the roster. | **Fail:** duplicate student ID, invalid batch/guardian or missing required consent leaves the roster unchanged; teacher/student/guardian/anonymous cannot manage or read others; cross-institute access is denied. |
| TH-F2-P / TH-F2-F | Supervised QR attendance | **Pass:** staff opens a session and a valid student QR records one attendance with staff/timestamp/batch. | **Fail:** invalid/revoked QR, wrong batch/session or duplicate scan creates no extra attendance; student cannot self-check-in/scan others; guardian/anonymous cannot record; teacher cannot access unassigned batches. |
| TH-F3-P / TH-F3-F | Fees/receipts | **Pass:** an approved fee rule creates the correct due and a valid receipt/reference allocates it with history. | **Fail:** duplicate reference, invalid amount/period or stale allocation leaves the ledger unchanged; teacher/student/guardian/worker cannot record/alter or read others; no accounting sync occurs. |
| TH-F4-P / TH-F4-F | Marks/parent notifications | **Pass:** an assigned teacher enters valid marks, authorized staff publishes and an approved consented guardian notification records provider status. | **Fail:** invalid marks, missing consent or provider failure leaves prior state unchanged/retryable; teacher cannot publish outside scope/approve notifications; guardian/student cannot edit marks; worker cannot approve its queue; duplicate sends create no second message. |

## QR, fee, marks and notification checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including fee paid, marks addendum, notification approval and opt-out.
- Test QR tampering/rotation/revocation, wrong batch/session, duplicate scans and staff-supervision requirement.
- Hand-check fee rules/receipts, duplicate references and allocation; verify marks scale/visibility and post-publish addenda.
- Replay notification requests and provider callbacks; confirm one message per student/event/rule and correct opt-out suppression.

## Security and operational checks

- Staff/teacher/student/guardian/worker permissions are enforced server-side; guardian sees only linked student records; anonymous is denied.
- Minors' data, guardian contacts, payment references and provider secrets are absent from logs/public pages; retention/consent are verified.
- Staging smoke, backup restore and one representative roster/attendance/fee/marks/notification verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-family access, attendance/fee/marks-integrity, minors'-privacy or duplicate-message defect is accepted. The institute owner approves F1–F4, roles/QR/fees/marks/notification/retention rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Attendance/fee evidence | QR/session/staff, duplicate result, fee rule/reference/allocation |
| Marks/notification evidence | Marks version/visibility, consent/approval/idempotency and provider status |
| Handover | Accepted limitations, minors' retention owner and client signatory |
