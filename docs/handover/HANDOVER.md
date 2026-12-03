# Handover — TuitionHub

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹30,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for roster, QR attendance, fees/receipts and marks/parent notifications |
| Live/staging application and worker | Not deployed | HTTPS URL, staff access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Notification provider and credentials | Not configured | Client-owned provider/template, test/live evidence and rotated secrets |
| Minors' privacy/retention | Proposed only | Approved guardian consent, retention/deletion owner and representative synthetic fixtures |
| Operational transfer | Not performed | Commands, scheduler/worker, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named institute signatory and approval date |

## Product-specific artifacts to verify

- Student/guardian roster with batch assignments, role permissions and consent.
- Staff-supervised QR attendance with rotation/revocation and duplicate-scan behavior.
- Fee rules, dues, receipts, reference uniqueness and allocation history.
- Marks draft/publish/visibility and post-publish addendum.
- Approved parent notification with consent/opt-out, idempotency and provider status; source records unchanged on failure.
- Permission evidence: guardian sees only linked students, teacher only assigned batches, and anonymous/cross-institute access is denied.

## Open integration/compliance gates

- TH-01: staff/teacher/student/guardian roles, batches, enrollment/completion and consent — Client institute owner — **Open — blocker**.
- TH-02: QR content/rotation, staff supervision and session/identity rules — Client institute owner + Studio lead — **Open — blocker**.
- TH-03: duplicate attendance, wrong batch/session and manual correction rights — Client institute owner — **Open — blocker**.
- TH-04: fee rules/periods, receipt numbering/reference uniqueness and allocation — Client institute owner + accountant — **Open — blocker**.
- TH-05: assessment scale, marks visibility, edit/addendum and publish rights — Client institute owner — **Open — blocker**.
- TH-06: parent notification provider/channel/template, consent/opt-out, approval and schedule — Client institute owner + provider — **Open — blocker**.
- TH-07: minors' retention/deletion, representative fixtures and acceptance signatory — Client owner + privacy owner — **Open — blocker**.
- TH-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, scheduler/worker configuration, redacted `.env.example`, migrations, QR/fee/marks/template versions, synthetic fixtures and known limitations. Invite the client to its own hosting and notification provider rather than emailing passwords. Rotate temporary QR/session/provider secrets and remove developer access only after the client verifies roster, attendance, fees, marks, notification and restore. Confirm student/guardian/attendance/fee/marks/notification export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider mode, student/session/receipt/marks/notification IDs, duplicate results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed TuitionHub institute-management and parent-notification pilot**. Do not call it built, biometric or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed student/guardian data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm roles/consent, QR/attendance, fees/receipts, marks, notifications, minors' retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
