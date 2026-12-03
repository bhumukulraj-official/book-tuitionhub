# ADR-002 — PostgreSQL with attendance, fee and marks integrity

- **Status:** Accepted
- **Context:** QR scans can repeat, fee references can be entered twice, marks can be edited after publication, and parent notifications must not duplicate.
- **Decision:** Use PostgreSQL for `Student`, `Guardian`, `Batch`, `AttendanceSession`, `Attendance`, `FeeRule`, `FeeDue`, `Receipt`, `Mark`, `ParentNotification`, `ProviderEvent` and `AuditEntry`. Enforce institute/batch scope, unique student + session attendance, unique institute + payment reference and unique notification idempotency keys. Store marks versions/addenda and QR token hashes.
- **Consequences:** Attendance, fees and marks are auditable and retries are controlled. The client must approve retention and correction rules. Exact constraints/indexes are set after TH-01 to TH-07 close.
