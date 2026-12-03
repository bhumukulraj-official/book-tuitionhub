# Pilot specification — TuitionHub

Status: **Proposed for client confirmation**. Price: **₹30,500**. Buyer: one tuition institute / coaching center. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Tuition institutes track attendance, fees, marks and parent updates across registers and chat. The buyer is one institute owner; the buyer pays the studio **₹30,500** and pays notification-provider, hosting and message fees directly. Today staff mark attendance manually, record fee dues/receipts in a ledger, publish marks on paper and message parents individually. The job is to maintain one student roster, record staff-supervised QR attendance, track fee dues/receipts, publish marks and send approved parent notifications. The buyer can show a student record, attendance/fee status and controlled parent communication. Success means F1–F4 pass, QR duplicates/identity limits hold, receipts are duplicate-safe, marks visibility is correct and minors' data/notifications follow consent/retention rules.

Current cost baseline to confirm before M1: students/batches, attendance/fee/marks/admin minutes, parent-message volume/channel spend and current register/software cost. No numeric fee-collection, attendance, parent-engagement or staff-time improvement is claimed.

### Constraints and assumptions

One institute, approved staff, batches/students/guardians, one QR scheme, one fee rule set, one notification channel/template and one production environment. No online examinations, LMS video, accounting integration, biometric attendance or unsupervised student self-check-in. The client supplies staff/guardian roles and consent, batches, QR duplicate/identity limits, fee/receipt rules, marks visibility, notification provider/approval and minors' retention.

## 2. FRD-level behavior

### Roles and permissions

- **Institute staff/admin:** manages roster/batches, supervises QR attendance, records fees/receipts, enters/publishes marks and approves/queues parent notifications.
- **Teacher/staff:** takes attendance and enters marks for assigned batches if granted; cannot manage fees, approve notifications or access unassigned batches.
- **Student:** views own attendance/marks/fees if enabled and presents a QR; cannot self-check-in without staff supervision or edit records.
- **Guardian/parent:** views linked student's approved attendance/marks/fees and manages notification consent; cannot access other students or edit records.
- **Worker/service:** computes dues/attendance projections and sends approved notifications; cannot alter marks/attendance/fees or approve its own queue.
- **Anonymous/public:** no access to students, guardians, attendance, marks, fees or notifications.

### F1 — Maintain one institute student roster

- **Actor:** Institute staff/admin.
- **Input:** student name/ID, batch, guardian contact/consent, enrollment status and optional teacher assignment.
- **Output:** `Student` and `Guardian` relationship with batch/status history.
- **Validation:** required fields, unique student ID, valid batch/guardian, approved minors' data minimization and consent.
- **Empty state:** no students shows an empty roster and an add-student action.
- **Error state:** duplicate student ID, invalid batch/guardian or missing required consent leaves the roster unchanged and shows field errors.
- **Permission failure:** teacher/student/guardian/anonymous cannot manage the roster or read other students; cross-institute access is denied.

### F2 — Record staff-supervised QR attendance

- **Actor:** Staff scans/supervises; student presents QR; worker validates.
- **Input:** student QR, batch/session, staff identity, scan timestamp and optional manual confirmation.
- **Output:** `Attendance` with student, batch/session, status, staff and timestamp.
- **Validation:** signed/unguessable QR scoped to institute/student, active enrollment/session and duplicate/identity limits under TH-03; staff presence is required.
- **Empty state:** no sessions/attendance shows a true empty register and a create-session action.
- **Error state:** invalid/revoked QR, wrong batch/session or duplicate scan leaves no extra attendance and shows a clear retry/manual path.
- **Permission failure:** student cannot self-check-in or scan others; guardian/anonymous cannot record; teacher cannot access unassigned batches.

### F3 — Track fee dues and receipts

- **Actor:** Staff/admin records; guardian/student views own.
- **Input:** student/batch, fee rule/period, due amount/date, payment amount/reference/date and receipt note.
- **Output:** `FeeDue` in `fee_due_or_paid` and `Receipt` with allocation/status/history.
- **Validation:** approved fee rule, integer minor-unit money, unique institute + payment reference under TH-04 and valid allocation; no accounting integration.
- **Empty state:** no dues/receipts shows a true empty ledger and a configure/record action.
- **Error state:** duplicate reference, invalid amount/period or stale allocation leaves the prior ledger unchanged and shows a retryable error.
- **Permission failure:** teacher/student/guardian/worker cannot record/alter fees or read other students; cross-institute access is denied.

### F4 — Publish marks and approved parent notifications

- **Actor:** Teacher/staff enters marks; admin publishes; worker sends approved notifications; guardian views.
- **Input:** student/batch/assessment/marks/visibility; notification template/recipient/consent/approval/idempotency key.
- **Output:** `Mark` with published status and `ParentNotification` in `queued`, `approved`, `sent`, `delivered`, `failed` or `opted_out`.
- **Validation:** marks within approved scale, assigned teacher/batch, guardian consent/template and one notification per student/event/rule under TH-06.
- **Empty state:** no marks/eligible notifications shows a true empty state and no send.
- **Error state:** invalid marks, missing consent or provider failure leaves the prior state unchanged and shows retryable evidence; no false success.
- **Permission failure:** teacher cannot publish outside scope or approve notifications; guardian/student cannot edit marks; worker cannot approve its queue; anonymous access is denied.

### State and action rules

Student: `enrolled → active → fee_due_or_paid → completed`; attendance: `session_open → recorded`; marks: `draft → published`; notification: `queued → approved → sent_or_failed`

- Valid roster/batch creates `enrolled`; activation moves `enrolled → active`; fee generation creates `fee_due_or_paid` with `fee_due`; full approved allocation marks `paid`; completion follows TH-01.
- Staff opens a session and scans a valid QR: `session_open → recorded` with staff/timestamp; duplicate scans follow TH-03 and never create duplicate attendance.
- Teacher enters marks as `draft`; authorized publish moves `draft → published`; edits after publish create a new version/addendum under TH-05 and preserve prior marks.
- Approved marks/attendance/fee events may create a queued notification; staff approval is required before send. Provider status updates notification only, not the source record.
- Duplicate notification requests use idempotency keys and cannot create duplicate messages; opt-out suppresses future sends.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| TH-01 | Staff/teacher/student/guardian roles, batches, enrollment/completion and consent | Client institute owner | **Open — blocker** | M1; blocks F1/F2/F4 |
| TH-02 | QR content/rotation, staff supervision and session/identity rules | Client institute owner + Studio lead | **Open — blocker** | M1; blocks F2 |
| TH-03 | Duplicate attendance, wrong batch/session and manual correction rights | Client institute owner | **Open — blocker** | M1; blocks F2 |
| TH-04 | Fee rules/periods, receipt numbering/reference uniqueness and allocation | Client institute owner + accountant | **Open — blocker** | M1; blocks F3 |
| TH-05 | Assessment scale, marks visibility, edit/addendum and publish rights | Client institute owner | **Open — blocker** | M2; blocks F4 |
| TH-06 | Parent notification provider/channel/template, consent/opt-out, approval and schedule | Client institute owner + provider | **Open — blocker** | M1; blocks F4 |
| TH-07 | Minors' retention/deletion, representative fixtures and acceptance signatory | Client owner + privacy owner | **Open — blocker** | M2/M3; blocks acceptance |
| TH-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved roles, QR, attendance, fees, marks, notifications, minors' retention and acceptance-owner items must be closed before a development prompt is treated as build-ready.
