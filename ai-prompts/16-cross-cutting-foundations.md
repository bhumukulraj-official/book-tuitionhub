# 16 — Cross-cutting foundations · TuitionHub

**Stage:** Start (runs before any `20+` prompt)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `12`, `13`, `14`, `15`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model, state rules), `docs/operations/DEPLOYMENT.md` (monitoring), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 logging, headers; §S5; §S6), `_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** none
**Produces:** shared modules used by every feature: logger with redaction, request ID, error envelope, health endpoints, security headers, validation helpers, idempotency and version-guard helpers, audit writer, clock and ID source, money and time helpers. Protected files: none.

## Role
You are a senior engineer building the shared plumbing once so TuitionHub's features never reinvent it.

## Context
- Logs must exclude minors' data, guardian contacts, payment references, QR tokens and provider secrets (`ARCHITECTURE.md`, `TESTING_STRATEGY.md` security checks).
- `AuditEntry(actor, action, resource, timestamp, outcome)` records roster, attendance, fee, marks and notification actions and denied attempts, with minor, guardian, payment and provider data redacted.
- Duplicate scans, duplicate receipt references and duplicate notification requests must return the existing result or 409 and create nothing (`PILOT_SPEC.md` F2, F3, F4).
- Stale versions are rejected (`ARCHITECTURE.md` "Reject invalid transitions and stale versions"): marks versions and fee allocations.
- Money is integer paise plus currency; display is `Asia/Kolkata`; phone numbers E.164 (`§S6`).
- Health and monitoring: database health and backup age, notification failures and old jobs are observed (`DEPLOYMENT.md` monitoring); alerts carry no student or guardian payloads.
- The worker is a separate process and needs the same logger, clock and error types.

## Task
1. **Logger:** structured JSON to stdout with level, timestamp, request ID; redaction by key and by pattern (phone, token-like strings, payment reference field names). Redaction is unit-tested.
2. **Request ID** middleware, propagated to logs and error envelope.
3. **Error envelope** (`code`, `message`, optional `details`) with typed errors for 400/422, 401, 403, 404, 409 (duplicate or stale version), 429; generic message for unexpected errors, details only in logs.
4. **Health:** liveness and readiness endpoints (database reachable; worker heartbeat field readable).
5. **Security headers** (HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions) and a CORS allow-list limited to `APP_ORIGIN`.
6. **Validation helpers** built on the planned schema library: paise integers, E.164 phone, student number, opaque ID, pagination with a hard cap.
7. **Idempotency helper** (key lookup then insert in one transaction) and **version guard** (compare-and-set returning a typed stale error).
8. **Audit writer** that accepts only redacted fields.
9. **Injectable clock and ID source** used everywhere, with test fakes.
10. **Money and time helpers** (paise formatting, UTC to `Asia/Kolkata`).

## Process
1. **Explore (read-only):** read attached docs and existing scaffold and auth code. Find the closest conventions.
2. **Plan:** at most 6 bullets (modules, test cases, risks). Ask if the plan's structure is unclear.
3. **Tests first:** write failing unit tests: `TH-PRV-01 logger redacts guardian phone and QR token`, `TH-PRV-01 error envelope omits stack and SQL`, `TH-AUD-01 audit writer rejects a payload containing a guardian contact field`, idempotency (second call returns first result), version guard (stale write returns 409 error), money round trip, pagination cap, header presence integration test, health endpoint test. Show them failing.
4. **Implement:** smallest modules to pass.
5. **Verify:** full check chain; start the app and hit `/health` equivalents.
6. **Self-review:** no unused helper; no helper without a caller or a test that matters for a later prompt.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, domain names, no framework-of-your-own, no abstract base classes.
- Standards: `§S1` logging, headers, errors, abuse limits; `§S5` JSON stdout logs, health, graceful shutdown hook for the worker; `§S6` envelope, idempotency, version field, paise, UTC.
- Do not build: metrics platform, tracing vendor, alerting integration, feature code, any notification sending, any exports or file code.
- No new dependency unless `_state/PLAN.md` names it (logger, schema library).
- Never edit, skip or loosen an existing test.
- Redaction must be the default: new log fields are denied unless allow-listed.
- Do not log request bodies.

## Acceptance (done means)
- [ ] Logger redaction tests pass for phone numbers, QR tokens, payment references and credentials (TH-PRV-01)
- [ ] Error envelope used by a sample route with correct status codes
- [ ] Idempotency and version-guard helpers have unit tests including the stale/duplicate paths
- [ ] Audit writer rejects forbidden fields (TH-AUD-01)
- [ ] Health endpoints and security headers verified by integration tests
- [ ] Clock and ID fakes exist and are used in tests
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or personal data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none unless planned), (5) assumptions, (6) open questions, (7) human review focus: redaction rules, audit writer, error envelope, header values. Propose a Conventional Commit (`feat: add logging, errors and shared helpers`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A helper would require a dependency not in the plan.
- The redaction allow-list would need to include any minor or guardian field.
- The docs and `§S1` disagree on a header or log requirement.
- Existing code already provides one of these helpers in a different style (ask which to keep).
