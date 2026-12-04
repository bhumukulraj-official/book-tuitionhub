# 55 — Test evidence register · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50`–`54`. Unit, integration, e2e, negative and concurrency suites exist.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (evidence register table, release gate), `docs/handover/HANDOVER.md` (acceptance evidence), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7, §S9), `_state/PROGRESS.md`
**Anchor:** the case table in `_state/PROGRESS.md`.
**Gate:** TH-07 (representative fixtures and acceptance signatory) for the final column only; the register itself can be filled now.
**Human inputs needed:** a named reviewer for each case; the staging results and restore drill later come from `70` and `71`.
**Produces:** a new file `docs/engineering/TEST_EVIDENCE.md` (the docs name the register format in `TESTING_STRATEGY.md` but no file exists), `_state/PROGRESS.md` updates, and a proposed edit note in `_state/PROPOSED-DOC-UPDATES.md` for the human (never edit `TESTING_STRATEGY.md`). Protected files: this stage may create the evidence file under `docs/` only.

## Role
You are a QA lead recording what was actually run for TuitionHub, and what was not.

## Context
- `TESTING_STRATEGY.md`: all current results are **NOT RUN**; every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.
- Evidence rows required: test execution (test ID, fixture ID, environment, provider mode, result, timestamp, reviewer); attendance and fee evidence (QR, session, staff, duplicate result, fee rule, reference, allocation); marks and notification evidence (marks version, visibility, consent, approval, idempotency, provider status); handover (accepted limitations, minors' retention owner, client signatory).
- Release gate: no unresolved critical or high security, cross-family access, attendance, fee or marks-integrity, minors'-privacy or duplicate-message defect is accepted.
- Documented cases: TH-F1-P/F to TH-F4-P/F. Derived: TH-ST-01, TH-QR-01, TH-FEE-01, TH-MK-01, TH-NT-01, TH-SEC-01, TH-PRV-01, TH-AUD-01, TH-OPS-01, TH-A11Y-01, TH-PERF-01.
- Manual-only cases (M level): TH-OPS-01, TH-A11Y-01, TH-PERF-01, and the camera scan check from `21`.
- Never claim a pass without a recorded run. Evidence must be sanitized: no real students, guardians, references or keys.

## Task
1. Run the full suites (unit, integration, e2e, negative, concurrency) with the project's real commands and capture counts and exit codes.
2. Create `docs/engineering/TEST_EVIDENCE.md` with the four evidence tables above plus a case-by-case register: case ID, level, test file(s), fixture ID, environment, provider mode (`fake` or `provider test mode`), result, timestamp, reviewer, link to sanitized evidence.
3. Mark every case you did not run, or that needs a human or staging, as `NOT RUN`. Manual cases stay `NOT RUN` until `56`, `57`, `70`, `71`.
4. List open defects with severity and which release-gate line they block.
5. Update the case table in `_state/PROGRESS.md` from the register.
6. Write `_state/PROPOSED-DOC-UPDATES.md` describing, for a human, any change to `TESTING_STRATEGY.md` or `delivery.md` that the evidence supports. Do not apply it.

## Process
1. **Explore (read-only):** read the attached files and the current test layout.
2. **Plan:** at most 6 bullets (commands, register layout, manual cases).
3. **Tests first:** not applicable; do not add or change tests here.
4. **Implement:** run suites; write the register from real output only.
5. **Verify:** each `PASS` row has a command, timestamp and reviewer placeholder; no row is `PASS` without a run; counts match the test runner output.
6. **Self-review the diff:** only the evidence file, `_state/` files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short rows, no adjectives.
- Standards: `§S7` evidence format and `NOT RUN` rule; `§S9` definition of done; `§S3` evidence contains no personal data.
- Do not build: new tests, fixes, dashboards, anything that edits `TESTING_STRATEGY.md`, `delivery.md` or `HANDOVER.md`.
- No new dependency.
- Never edit, skip or loosen an existing test.
- Never mark a case passed on a skipped, mocked-away or partial run. Never record a reviewer name you were not given.
- Do not change protected files beyond creating the evidence file.

## Acceptance (done means)
- [ ] `docs/engineering/TEST_EVIDENCE.md` lists every documented and derived case with level, fixture, environment, provider mode, result, timestamp, reviewer
- [ ] Every result comes from a recorded run; unrun cases are `NOT RUN` (TH-OPS-01, TH-A11Y-01, TH-PERF-01 stay `NOT RUN` here)
- [ ] Open defects listed with severity and gate impact
- [ ] `_state/PROGRESS.md` case statuses match the register
- [ ] `_state/PROPOSED-DOC-UPDATES.md` exists; no doc under `docs/` other than the new file was changed
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No personal data or secrets in the register
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, mark a failing case as passed, or edit a test to turn it green.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs with their recorded status, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every `PASS` row, every `NOT RUN` row, defect list. Propose a Conventional Commit (`docs: add test evidence register`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A suite fails and you are tempted to omit it from the register.
- A reviewer name is required and not provided.
- Evidence would need real student or guardian data.
- The register format conflicts with `TESTING_STRATEGY.md`.
