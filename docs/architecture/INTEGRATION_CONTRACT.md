# Integration contract — Parent notification provider (TuitionHub)

Status: **proposed; provider, template and sandbox/live access not yet confirmed**. Owner: Client institute owner + Studio lead. Close TH-06 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp/SMS provider; outbound parent notifications and inbound delivery status where supported. No attendance/marks/fee writes by the provider. |
| Sandbox vs live | Provider test mode and synthetic students/guardians first; live only after client approval. |
| Credentials / scopes | Server-side secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider reference and persist before acknowledging. |
| Idempotency | Unique student + source event + rule + template version key; retry/callback cannot send a duplicate notification. |
| Failure / timeout | Invalid recipient, denied template, timeout or rate limit leaves `failed` with sanitized retry state and no false sent/delivered. |
| Retry | Bounded backoff for transient failures; permanent failures stop for staff review. Manual retry reuses the same key. |
| Consent | Send only to approved, consented guardians; opt-out suppresses future sends and is recorded. Staff approval is required before send. |
| Data limits | Message contains only approved student/attendance/marks/fee fields; logs and exports exclude unnecessary minor/guardian/provider data. |
