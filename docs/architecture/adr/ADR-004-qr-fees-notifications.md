# ADR-004 — Supervised QR, duplicate-safe fees and approved notifications

- **Status:** Accepted
- **Context:** QR codes can be shared, attendance can be scanned twice, fee references can duplicate, and parent messages require consent/approval.
- **Decision:** Use signed, unguessable QR payloads scoped to institute/student with token hashes and rotation/revocation. Require an authenticated staff session and validate batch/session/duplicate rules transactionally. Record fees with unique institute + payment reference and explicit allocation. Publish marks only through authorized action. For notifications, persist eligibility and idempotency key, require staff approval, then send through the approved provider/template; verify delivery where available and honor opt-out.
- **Consequences:** Attendance/fees/marks/notifications are controlled and auditable. The client must close QR/fee/marks/notification policy. Biometric devices, accounting sync or automated parent messaging requires new scope and review.
