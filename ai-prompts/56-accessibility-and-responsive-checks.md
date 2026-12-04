# 56 — Accessibility and responsive checks · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `38`, `52`. All screens exist; the app runs locally and on staging when available.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S4), `_state/PLAN.md`, `_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md`
**Anchor:** the axe tests from `38`.
**Gate:** none
**Human inputs needed:** a person to do the manual keyboard-only pass and, if possible, a screen-reader spot check; a throttled-mobile profile or a real low-end phone.
**Produces:** automated axe test run per key screen, recorded manual results, fixes for defects found (minimal), evidence rows. Protected files: none; `docs/engineering/TEST_EVIDENCE.md` rows are added for TH-A11Y-01.

## Role
You are an accessibility engineer verifying TuitionHub meets WCAG 2.2 AA on the screens that staff, teachers, guardians and students actually use.

## Context
- Key screens: login; roster list and add-student; batch management; attendance session and scan with manual fallback; fee ledger and receipt form; marks entry and publish; notification queue; guardian and student record views; consent and notice screen.
- Guardian and attendance screens are read on phones; mobile-first and low-bandwidth (`PRD.md`, `§S4`).
- Status must not rely on colour alone: attendance recorded or not, fee due or paid, notification queued, approved, sent, failed, opted out.
- Targets at least 24×24 CSS px; reflow at 320 px and 200% zoom without two-dimensional scroll; focus visible and never hidden by sticky UI.
- Authentication must allow paste and password managers and must not require a cognitive test.
- Scan screen has a keyboard fallback and works when the camera permission is denied.
- Case ID: TH-A11Y-01 (derived from `02-STANDARDS.md §S4`).

## Task
1. Run axe-core over every key screen in each state (loading, empty, error, populated) and record violation counts by impact.
2. Manual keyboard-only pass over each screen: tab order, focus visibility, no trap, dialogs, error summaries, live-region announcements (record what you observed).
3. Responsive checks at 320 px width and 200% zoom; check 24 px target size and no layout shift on guardian pages.
4. Contrast spot check for text, status badges and form controls.
5. Fix each serious or critical defect with the smallest change, with a regression test; list moderate ones.
6. Record commands, versions, viewport, date, results and reviewer placeholder in `docs/engineering/TEST_EVIDENCE.md` under TH-A11Y-01.

## Process
1. **Explore (read-only):** read the screens list, the existing axe tests and the evidence file.
2. **Plan:** at most 6 bullets (screens, states, manual steps, risks).
3. **Tests first:** extend the automated axe test list for any uncovered screen or state and show failures where defects exist.
4. **Implement:** minimal fixes only for defects found.
5. **Verify:** format, lint, typecheck, whole suite, audit; re-run axe and keyboard pass.
6. **Self-review the diff:** only accessibility fixes, tests and evidence rows.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML before ARIA, no redesign, small diffs.
- Standards: `§S4` every item; `§S12` mobile metrics are measured in `57`, only avoid regressions here; `§S3` evidence contains no real personal data.
- Anti-cheating: no `aria-hidden` or axe-disable comments to silence a real issue, no deleted tests, no `skip` or `only`, no snapshot-everything, no swallowing exceptions. Report moderate issues honestly.
- Do not build: new features, a theme system, translation, public display screens.
- No new dependency unless planned (an accessibility test library must pass `§S2`).
- Never edit, skip or loosen an existing test.
- Do not use real student or guardian data in screenshots or notes.
- Do not change protected files.

## Acceptance (done means)
- [ ] Axe reports no serious or critical violations on any key screen in any state (TH-A11Y-01)
- [ ] Manual keyboard-only pass completed per screen and recorded (TH-A11Y-01)
- [ ] 320 px and 200% zoom pass on guardian, attendance and ledger screens (TH-A11Y-01)
- [ ] Scan fallback works by keyboard and with camera denied (TH-F2-F)
- [ ] Evidence rows added with commands, versions, viewport, date, reviewer placeholder
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated; TH-A11Y-01 status reflects the recorded run only

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, suppress an axe rule, hide an element, or claim a pass.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with violation counts, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: the manual pass notes, any suppressed rule (should be none), remaining moderate issues. Propose a Conventional Commit (`fix(a11y): resolve axe and keyboard defects`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- A fix would change a feature's behaviour or permissions.
- No human is available for the manual keyboard pass (record that part as `NOT RUN`).
- A defect needs a design decision (colour palette, layout) beyond a minimal fix.
