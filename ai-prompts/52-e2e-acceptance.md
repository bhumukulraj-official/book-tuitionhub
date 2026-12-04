# 52 — End-to-end acceptance journeys · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51`. App, worker and seed run locally against a disposable database.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PRD.md` (main user journey), `docs/product/PILOT_SPEC.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the e2e smoke from `12` and the F1 UI tests.
**Gate:** none beyond closed feature gates.
**Human inputs needed:** none
**Produces:** four e2e journey tests, a deterministic fixture reset, `_state/PROGRESS.md` updates. Protected files: none.

## Role
You are a QA automation engineer writing the smallest e2e set that proves TuitionHub's critical journeys in a browser.

## Context
- E2E is for critical journeys only (`§S7`); other cases stay at unit or integration level.
- `PRD.md` main journey: staff creates roster and batches and opens an attendance session; a student presents a QR and staff supervision records one attendance; fee rules generate dues and staff records a receipt; teachers enter marks and authorized staff publishes; an approved event queues a notification, staff approves, provider status is recorded.
- Four journeys, one per feature: J1 roster (TH-F1-P), J2 supervised QR attendance (TH-F2-P), J3 fee due and receipt (TH-F3-P), J4 marks publish and approved notification with a fake provider and the worker (TH-F4-P).
- One negative e2e per feature at most, only where the browser behaviour matters: duplicate scan message (TH-F2-F), duplicate receipt reference error (TH-F3-F), guardian sees only own child (TH-SEC-01).
- Provider runs in a fake or test mode; no live sends. Synthetic fixtures only.
- Environments: dev with synthetic institute; staging smoke belongs to `70`.

## Task
1. Set up a fixture reset that creates the seed state for each test and an injected clock.
2. Write J1–J4 end to end through the UI with realistic steps, including the manual QR fallback in J2 (camera cannot be automated reliably; feed the scanner input path that exists).
3. Add the three negative journeys above.
4. Name tests with the case IDs. Do not duplicate cases already proved at lower levels.
5. Record for `55`: browser, viewport, date and result per journey.

## Process
1. **Explore (read-only):** read the app's routes, seed and existing e2e smoke; list which case clauses the lower levels already prove.
2. **Plan:** at most 6 bullets (journeys, fixtures, flake risks).
3. **Tests first:** write each journey failing against a clean checkout state or by temporarily breaking the step, then restore; keep proof of the failure in the report.
4. **Implement:** tests, selectors based on roles and labels (not CSS classes), fixture helpers.
5. **Verify:** format, lint, typecheck, run the e2e suite three times with no retries to detect flakes; whole suite; audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one journey per file, role- and label-based selectors, no sleeps (wait on observable state), names embed case IDs.
- Standards: `§S7` small e2e set, deterministic; `§S4` selectors prove labels exist; `§S3` synthetic students and guardians.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`, `only` or `xfail`, no mocking the application under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts, no test-only backdoor routes in production code. Assert visible behaviour. Readable failure messages.
- Do not build: e2e for every case, visual regression, load tests (`57`), tests for excluded features (exams, biometrics, accounting, online payment).
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Do not use real provider credentials or real contacts.
- Do not change protected files.

## Acceptance (done means)
- [ ] J1–J4 pass three consecutive runs without retries (TH-F1-P, TH-F2-P, TH-F3-P, TH-F4-P)
- [ ] Three negative journeys pass (TH-F2-F, TH-F3-F, TH-SEC-01)
- [ ] Each test name embeds its case ID; no lower-level case duplicated
- [ ] Results recorded for `55` with browser and viewport
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No personal data or secrets in traces or screenshots
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, add retries to hide a flake, weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: any production code touched (should be none), selectors, fixtures. Propose a Conventional Commit (`test(e2e): add four acceptance journeys`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A journey cannot run without changing production code for tests.
- The camera scanner cannot be exercised and the fallback path differs from the real one.
- Flakes persist after the third attempt.
- Traces or screenshots would contain realistic personal data.
