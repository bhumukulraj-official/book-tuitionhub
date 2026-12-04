# 53 — Negative, security and privacy tests · TuitionHub

**Stage:** Test
**Mode:** Plan then Agent  ·  **Fresh chat:** **yes**. Write the test plan from the docs before reading any implementation, then adapt only the harness calls.
**Run after:** `15`, `16`, `20`–`23`, `30`, `35`, `39`, `51`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (roles, F1–F4 permission failures), `docs/architecture/ARCHITECTURE.md` (data access list, security and privacy model), `docs/architecture/adr/ADR-003-auth.md`, `ADR-004-qr-fees-notifications.md`, `INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md` (security and operational checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S2, §S3, §S7). Do not open source code until step 2 is done.
**Anchor:** the denial-path tests from `15`.
**Gate:** none beyond closed feature gates.
**Human inputs needed:** a human reviews every test in this file's output; these tests guard minors' data.
**Produces:** new negative-path tests (add-only), a role × action matrix file in the test folder, `_state/PROGRESS.md` updates. Protected files: none.

## Role
You are an adversarial tester deriving TuitionHub's forbidden-action tests from the documents, independently of how the code was written.

## Context
- Roles: admin, teacher (assigned batches only), student (own records, presents QR, no self-check-in), guardian (linked students only), worker (sends approved, no source writes, no approval), anonymous (no access).
- Forbidden actions to enumerate from F1–F4: manage roster; read other students; open a session in an unassigned batch; record or scan attendance as student, guardian, anonymous; record or alter fees; publish marks; approve notifications; edit marks as guardian or student; worker approving its own queue or altering marks, attendance, fees; cross-institute reads and writes.
- Privacy checks (`TESTING_STRATEGY.md`): minors' data, guardian contacts, payment references and provider secrets absent from logs and public pages; retention and consent verified.
- QR threats: tamper, replay after rotation, revoked token, token for another institute, valid QR with no staff session.
- Webhook threats (`INBOUND_WEBHOOK` is YES): forged signature, missing signature, replayed event ID, unknown provider reference, oversized body, wrong content type.
- Inputs: malformed JSON, oversized fields, negative or fractional paise, marks outside scale, SQL-ish strings in names and references, script strings in names rendered back to the UI.
- Hidden fields: guardian contact and consent details must not appear in payloads for roles that must not see them.
- SSRF and file upload: not applicable (no user-supplied URLs, no uploads).

## Task
1. **From the docs only,** write `role × action × expected-denial` as a table in a test-support file, then generate tests from the table (one assertion set per cell).
2. Cross-tenant and cross-family: for every read and write endpoint, request another institute's and another family's resource and assert denial and no data leakage in body, headers or timing-obvious differences (consistent 404 or 403 per the project's rule from `15`).
3. Hidden-field absence: assert response payloads and rendered pages for each role omit fields they must not see.
4. Log and audit redaction: run flows with synthetic sentinel values (a fake phone, fake payment reference, fake token) and assert none appear in captured logs or audit entries.
5. QR, webhook and malformed-input tests as listed. Stored-XSS check: names with markup are encoded on output.
6. Auth/session: session fixation, logout invalidation, CSRF on mutations, login and scan rate limits.
7. Flag all output for human review in the report.

## Process
1. **Explore (read-only):** read the attached docs only. Produce the role × action table before touching code.
2. **Plan:** at most 6 bullets (matrix size, harness hooks, risks). Then and only then read the harness and routes to wire calls.
3. **Tests first:** write all tests; run; any failure is a potential defect. Do not fix production code here; list each as a finding for `90`.
4. **Implement:** tests and helpers only.
5. **Verify:** format, lint, typecheck, whole suite, audit.
6. **Self-review:** every cell of the matrix is covered or marked N/A with a reason.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: matrix-driven tests, behaviour names with case IDs (`TH-SEC-01 guardian cannot read a non-linked student`), synthetic sentinels.
- Standards: `§S1` access control, input, auth, QR, webhook, logging; `§S2` security-critical tests are written from the docs and human-reviewed; `§S3` minors' data absent from logs; `§S7` determinism.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`, `only` or `xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour. Readable failure messages.
- Do not build: penetration-test tooling, fuzzers beyond a few malformed inputs, exploit code, load tests, tests for excluded features.
- No new dependency unless planned.
- Never edit, skip or loosen an existing test; do not weaken a failing negative test.
- Use synthetic sentinels only; never real contacts, tokens or keys.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every role × forbidden action cell has a passing denial test (TH-F1-F, TH-F2-F, TH-F3-F, TH-F4-F, TH-SEC-01)
- [ ] Cross-family and cross-institute attempts denied with no data leak (TH-SEC-01)
- [ ] QR tamper, replay, revoked and no-session cases pass (TH-QR-01)
- [ ] Forged, replayed and unknown webhooks rejected (TH-NT-01)
- [ ] Sentinel values never appear in logs, audit entries or public pages (TH-PRV-01, TH-AUD-01)
- [ ] Hidden fields absent from payloads and pages for each role
- [ ] Failures are listed as findings, none "fixed" by weakening tests
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, loosen an assertion, or patch production code to pass.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) **human review focus**: the matrix, each finding with severity, tests that read sensitive-looking data. Propose a Conventional Commit (`test(security): add role, QR, webhook and privacy negative tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A denial test fails (report it as a finding; do not weaken it).
- The docs do not say whether a role may see a field.
- A test would need real data, real keys or a live provider.
- The project's 403 vs 404 rule from `15` is not documented.
