# Architecture — TuitionHub

Status: proposed minimal design for the ₹30,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded parent-notification worker.** Modules: staff/teacher/student/guardian identity → roster/batches → staff-supervised QR sessions/attendance → fee rules/dues/receipts → marks entry/publish/version → approved parent notification/provider status → audit/retention. Every mutation passes server-side validation and institute/batch/family scope authorization. No biometric, online-exam, LMS-video or accounting module exists.

Data flow: roster/batch → staff session/QR scan → attendance. Fee rule → due → manual receipt/allocation. Teacher marks draft → authorized publish → optional approved notification. Notifications are queued/idempotent; source records are synchronous and versioned. Provider failure leaves retryable state and never false success or source changes.

## Conceptual data model and access

- `Student(id,businessId,studentNumber,name,batchId,status,guardianLinks)` — Staff read/write; Teacher read assigned; Student read own; Guardian read linked; Worker read.
- `Guardian(id,businessId,name,contactRef,consentStatus)` and `StudentGuardian(studentId,guardianId,relationship)` — Staff read/write; Guardian read/update own contact/consent; Student read own link.
- `Batch(id,businessId,name,teacherIds,status)` — Staff read/write; Teacher read assigned; Student/Guardian read own batch label.
- `AttendanceSession(id,batchId,date,status,openedBy)` and `Attendance(id,sessionId,studentId,qrVersion,status,scannedBy,scannedAt)` — Staff/Teacher read/write within assignment; Student/Guardian read own; Worker read. Unique session + student.
- `FeeRule(id,businessId,batchId,version,amountMinor,currency,period,status,approvedBy)` — Staff read/write/approve; Worker read.
- `FeeDue(id,studentId,feeRuleId,period,amountMinor,status,dueDate)` — Staff read/write; Student/Guardian read own; Worker read. Unique student + rule + period.
- `Receipt(id,businessId,studentId,amountMinor,currency,paymentReference,receivedAt,status,createdBy)` — Staff read/write; Student/Guardian read own; Worker read. Unique business + payment reference.
- `Mark(id,studentId,batchId,assessment,score,scale,status,version,enteredBy,publishedBy)` — Staff/Teacher read/write within assignment; Student/Guardian read published own; Worker read.
- `ParentNotification(id,studentId,sourceEvent,ruleVersion,templateVersion,idempotencyKey,status,providerReference,sanitizedError,approvedBy,nextAttemptAt)` — Staff read/approve/retry; Worker create/update; Guardian receives own message only.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Staff read; service append. Redact minor/guardian/payment/provider data.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. QR token hashes, attendance uniqueness, fee references, marks versions and notification idempotency are enforced. Exact constraints/retention are implemented after TH-01 to TH-07 close.

## State flow and invariants

Student: `enrolled → active → fee_due_or_paid → completed`; attendance: `session_open → recorded`; marks: `draft → published`; notification: `queued → approved → sent_or_failed`

- Valid roster/batch creates `enrolled`; activation moves `enrolled → active`; fee generation creates `fee_due_or_paid` with `fee_due`; full approved allocation marks `paid`; completion follows TH-01.
- Staff opens a session and scans a valid QR: `session_open → recorded` with staff/timestamp; duplicate scans follow TH-03 and never create duplicate attendance.
- Teacher enters marks as `draft`; authorized publish moves `draft → published`; edits after publish create a new version/addendum under TH-05 and preserve prior marks.
- Approved marks/attendance/fee events may create a queued notification; staff approval is required before send. Provider status updates notification only, not the source record.
- Duplicate notification requests use idempotency keys and cannot create duplicate messages; opt-out suppresses future sends.

Reject invalid transitions and stale versions. A failed scan/save/send leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-institute scope. Every student, guardian, batch, attendance, fee, mark and notification query checks institute/batch/family scope; anonymous access is denied.
- Use one maintained auth mechanism with secure sessions. Staff administer; teachers access assigned batches; students/guardians access own/linked records; worker cannot alter source records or approve its queue.
- Validate QR signatures/rotation, staff session, batch/session duplicates, fee references/amounts, marks scale/visibility and notification consent/template. Parameterize database access.
- Store QR token hashes and keep minor/guardian data out of logs/public pages. Record audit for roster, attendance, fees, marks, notifications and denied attempts.
- Use synthetic students/guardians/provider test mode until production approval. Agree minors' retention/deletion, consent, backup and offboarding before live data.

## Product-specific safety / design decisions

- QR attendance requires staff supervision; no unsupervised self-check-in or biometric attendance.
- Duplicate scans and payment references are rejected; marks are versioned/addended after publication.
- Parent notifications require consent and staff approval; provider status never changes source records.
- Minors' data is minimized and retention/deletion follows the approved policy.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
