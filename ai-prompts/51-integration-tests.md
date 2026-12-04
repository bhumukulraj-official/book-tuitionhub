# 51 — Integration tests · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50`. Unit suite green; disposable PostgreSQL works in the harness.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (F1–F4), `docs/architecture/INTEGRATION_CONTRACT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** integration tests written in `15`, `20` and `30`.
**Gate:** none beyond closed feature gates.
**Human inputs needed:** none
**Produces:** new integration tests and helpers (add-only), `_state/PROGRESS.md` updates. Protected files: none.

## Role
You are a test engineer proving TuitionHub's services, route handlers and database constraints work together on a real database.

## Context
- Real PostgreSQL in a disposable container or schema; services and route handlers run together; provider fakes only at the HTTP edge (`§S7`).
- Constraints to prove at the database through the app: unique attendance per session and student, unique fee due per student + rule + period, unique receipt reference per institute, unique notification idempotency key, unique provider event ID, student number unique per institute, QR token hash unique.
- Cross-module flows: roster → session → scan → attendance; fee rule → due → receipt → allocation; marks draft → publish → notification queue → approval → worker send → provider status; opt-out then no send.
- Source records are synchronous; provider failure must not change attendance, fees or marks (`ARCHITECTURE.md`).
- Contract tests: synthetic provider payload shapes modelled on the chosen provider's documented webhook and send responses.
- Transaction behaviour: a failed multi-step write leaves the prior state (`ARCHITECTURE.md` "A failed scan/save/send leaves the prior state unchanged").
- Cases: TH-F1-P/F, TH-F2-P/F, TH-F3-P/F, TH-F4-P/F, TH-NT-01, TH-AUD-01.

## Task
1. Inventory existing integration tests and map each case ID to what is already proved.
2. Add missing tests for: each database constraint through its API path; each transaction rollback path (force a failure mid-write and assert nothing changed); full cross-module flows above; pagination caps; error-envelope shapes and status codes; audit entries for each write; the provider fake at the HTTP boundary returning success, 429, timeout, invalid recipient, denied template.
3. Add contract tests for the webhook and send payload shapes with synthetic data.
4. Add test helpers only when used three times.

## Process
1. **Explore (read-only):** read tests from `15`, `20`–`23`, `30`, `35`; list gaps against the case table in `_state/PROGRESS.md`.
2. **Plan:** at most 6 bullets (gaps, files, risks).
3. **Tests first:** the tests are the work; show that each new test fails when the behaviour is broken (temporarily break the code or constraint, then restore).
4. **Implement:** tests and builders only.
5. **Verify:** format, lint, typecheck, whole suite twice (order independence), audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs, small fixture builders, injected clock and ID source, no sleeps.
- Standards: `§S7` real database, fakes only at boundaries, determinism, contract tests with synthetic payloads; `§S6` constraints and idempotency; `§S2` test integrity.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`, `only` or `xfail`, no mocking the unit under test (never mock the database or the module being tested), no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details. Readable failure messages.
- Do not build: production features, tests for excluded features (exams, biometrics, accounting, online payment), live-provider tests.
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Synthetic data only. No real provider payloads or credentials.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every DB constraint listed has a passing test through the app path (TH-F1-F, TH-F2-F, TH-F3-F, TH-F4-F)
- [ ] Rollback tests prove failed writes leave prior state (TH-F4-F)
- [ ] Cross-module flows pass on a real database (TH-F1-P, TH-F2-P, TH-F3-P, TH-F4-P)
- [ ] Provider failure modes leave source records unchanged (TH-F4-F, TH-NT-01)
- [ ] Audit entries asserted for writes and denials (TH-AUD-01)
- [ ] Suite passes twice in different order; no skips
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, change production code, weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: tests that touch constraints and transactions, any production bug found (report, do not fix). Propose a Conventional Commit (`test: add integration coverage for constraints and flows`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A failing test points to a production defect (use `90`).
- The harness cannot give a clean database per test or per file.
- A test would need real provider access.
