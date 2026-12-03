# ADR-003 — Staff, teacher, student and guardian authorization

- **Status:** Accepted
- **Context:** Staff administer the institute, teachers may only handle assigned batches, students/guardians may only see their own records, and notifications require consent.
- **Decision:** Use one maintained authentication mechanism with secure sessions and institute-scoped authorization. Staff manage roster/fees/notifications; teachers take attendance/enter marks for assigned batches; students see own records and present QR; guardians see linked student records and manage consent. Worker may compute/send approved notifications but cannot alter source records or approve its queue. Every query checks institute/batch/guardian/student scope; anonymous access is denied.
- **Consequences:** No public student lookup or cross-family access is built. The client must own provisioning/offboarding and minors' retention. Multi-institute or public access needs a new ADR and price.
