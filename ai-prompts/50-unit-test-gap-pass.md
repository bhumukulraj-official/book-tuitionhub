# 50 — Unit test gap pass · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`, `30`, `35`, `39`. All feature code exists and the suite is green.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (state rules, validations), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7), `_state/PLAN.md`, `_state/PROGRESS.md`, the coverage report the project produces
**Anchor:** the F1 unit tests (`20`).
**Gate:** none beyond those already closed for the features under test.
**Human inputs needed:** none
**Produces:** new unit test files only, plus `_state/PROGRESS.md` updates. No production code change; if a bug appears, stop and use `90`. Protected files: none (existing tests are add-only).

## Role
You are a test engineer finding untested domain logic in TuitionHub and proving it with fast, honest unit tests.

## Context
- Unit scope (`§S7`): pure domain logic, validators, state transitions, money and date maths, formatters; no I/O.
- State machines to cover completely: student `enrolled → active → completed` (with fee status per GAP-04), attendance session `session_open → recorded`, marks `draft → published` plus addendum versions, notification `queued → approved → sent`, with `delivered`, `failed`, `opted_out`. Every legal and every illegal transition.
- Rules with arithmetic or comparisons: fee due generation and allocation in paise, paid derivation, marks within the scale, QR token verify, retry backoff, idempotency key construction, E.164 phone check, `Asia/Kolkata` date boundaries (a period near midnight UTC).
- Coverage report shows untested branches; it finds gaps, it is not a score.
- Case IDs to strengthen: TH-ST-01, TH-FEE-01, TH-MK-01, TH-QR-01, TH-F2-F, TH-F3-F, TH-F4-F.
- Mutation testing on domain modules is optional if the plan names a tool.

## Task
1. Run the coverage report and list untested domain branches and functions.
2. Add unit tests for each, prioritising state machines, money, marks scale, QR verification, eligibility and idempotency key logic.
3. Add property-based tests for the state machines where the stack supports them (every random sequence of events ends in a legal state and never loses a prior mark version).
4. Add boundary tests: zero, max, off-by-one paise, scale edge values, midnight IST, leap day, empty strings, very long names.
5. Write the gap list into `_state/PROGRESS.md` as "unit gaps closed".

## Process
1. **Explore (read-only):** run the coverage report; read domain modules and existing tests; read `TESTING_STRATEGY.md` case lines.
2. **Plan:** at most 6 bullets (gaps, files, risks). Ask if a behaviour is unclear from the docs.
3. **Tests first:** here the tests are the work. Each new test must be shown to fail against a deliberately wrong temporary mutation of the unit (revert it) or be derived from a documented rule, to prove it can fail.
4. **Implement:** tests only.
5. **Verify:** format, lint, typecheck, whole suite, coverage again; confirm assertion count did not drop.
6. **Self-review the diff:** only new test files and `_state/PROGRESS.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: names state behaviour and embed case IDs (`TH-ST-01 rejects published → draft`), arrange-act-assert, small builders, injected clock and ID source.
- Standards: `§S7` pyramid, determinism, property tests, naming and evidence; `§S2` test integrity.
- Anti-cheating: no hard-coded expected values lifted from the implementation (derive from the docs or a worked example), no snapshot-everything, no `skip`, `only` or `xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not internals. Failure messages must be readable.
- Do not build: new features, refactors of production code, tests for excluded features (exams, biometrics, accounting, payment gateway).
- No new dependency unless planned (a property-testing library must pass `§S2`).
- Never edit, skip or loosen an existing test; add only.
- Use synthetic data; no real names or numbers.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every legal and illegal transition of the four state machines has a test (TH-ST-01)
- [ ] Fee maths, marks scale, QR verify and idempotency key logic have boundary tests (TH-FEE-01, TH-MK-01, TH-QR-01)
- [ ] Property-based tests exist for state machines (or the reason they cannot is recorded)
- [ ] Coverage of domain modules shows every branch exercised, or each uncovered branch is justified
- [ ] Assertion count did not decrease; no skipped or `only` tests
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only new test files and `_state/PROGRESS.md`
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, change production code, weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: tests that might encode wrong expectations, any bug discovered (do not fix here). Propose a Conventional Commit (`test: close unit gaps in domain logic`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A test fails because production code looks wrong (report it and use `90`).
- The docs do not say what the correct behaviour is.
- Closing a gap needs a production-code change to make it testable.
