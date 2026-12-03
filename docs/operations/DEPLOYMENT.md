# Deployment, integrations and operations — TuitionHub

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, notification provider or production URL exists yet. Runtime: one Next.js full-stack application with a bounded parent-notification worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private backup storage.
- One approved WhatsApp/SMS provider account with template, sender and delivery/status access (TH-06). Client institute owner supplies staff/teacher/student/guardian roles, batches, guardian consent and minors' retention owner (TH-01/TH-07).
- Client supplies QR content/rotation/session/duplicate rules (TH-02/TH-03), fee/receipt/allocation rules (TH-04), assessment/visibility/addendum rules (TH-05), representative synthetic student/guardian fixtures and acceptance signatory.
- The client pays hosting, notification and message fees directly. No biometric, online-examination, LMS-video or accounting-integration account is required.

## Provider-specific readiness

Close TH-01 to TH-07 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` in provider test mode: sender/template, consent/opt-out, delivery status and failure retry. Verify staff-supervised QR, cross-family access denial, fee-reference uniqueness and marks visibility. A provider failure must remain visible and never alter attendance, fees or marks.

## Environment separation

Use separate synthetic development, staging and production institutes, databases and notification senders. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and staff/guardian sessions.
- `INSTITUTE_SCOPE_RULE`, `STAFF_TEACHER_ROLE_RULE`, `GUARDIAN_CONSENT_REQUIRED=true`, `MINORS_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS` — roles, minors' privacy and retention.
- `QR_SIGNING_SECRET`, `QR_ROTATION_RULE`, `ATTENDANCE_DUPLICATE_RULE`, `STAFF_SUPERVISION_REQUIRED=true` — supervised attendance.
- `FEE_RULE_VERSION`, `RECEIPT_REFERENCE_UNIQUE_RULE`, `RECEIPT_ALLOCATION_RULE` — fee integrity.
- `MARKS_SCALE`, `MARKS_VISIBILITY_RULE`, `MARKS_ADDENDUM_RULE` — assessment publishing.
- `NOTIFICATION_PROVIDER`, `NOTIFICATION_API_BASE_URL`, `NOTIFICATION_API_KEY`, `NOTIFICATION_SENDER`, `NOTIFICATION_TEMPLATE_VERSION`, `NOTIFICATION_WEBHOOK_SECRET`, `NOTIFICATION_MAX_ATTEMPTS`, `NOTIFICATION_IDEMPOTENCY_RULE` — approved provider path.
- `LOG_LEVEL` — sanitized logging.

Never commit real student/guardian data, marks, fee references, QR secrets or provider credentials. Use synthetic students and guardians until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private backup storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed notification worker with `npm run worker`. Configure the provider test webhook with signature verification where supported. Run F1–F4 smoke and failure cases: cross-family access, invalid/duplicate QR, duplicate receipt, unauthorized marks publish, missing consent and failed notification.
4. Verify one staff-supervised attendance, one fee/receipt, one marks publish and one approved parent notification with provider status. Replay provider callbacks and confirm one notification per student/event/rule; confirm provider failure never changes source records.
5. Deploy production only after client approval. Record version, migration, QR/fee/marks/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client institute owner/technical contact owns database backups, provider recovery and minors' data retention. Proposed baseline until TH-07 closes: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Student/guardian/attendance/fee/marks/notification retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe attendance anomalies, duplicate receipt attempts, notification failures/old jobs, cross-scope denials, database health and backup age. Alert through one client-approved channel without student/guardian payloads or secrets. Track notification/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Notification provider outage/expired credential:** pause sends, preserve queued notifications, rotate/re-authorize and replay idempotently; verify no duplicate parent message and no false sent state.
- **Incorrect attendance/marks/fees:** stop affected writes/publication, preserve version/audit evidence, obtain authorized correction and identify affected students/guardians; never rewrite published marks without an addendum.
- **Minor/guardian data exposure:** revoke affected sessions/access/provider keys, stop public sharing, preserve sanitized evidence and notify the institute owner/privacy contact under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
