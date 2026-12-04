# 38 — UI states and accessibility pass · TuitionHub

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`, `30`, `35`. All feature screens exist.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `docs/product/PILOT_SPEC.md` (empty, error, permission states per feature), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S4, §S12), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 screens (`20`) and the strongest existing screen for each state.
**Gate:** TH-01 (whether students log in and see records), TH-05 (what marks guardians see).
**Human inputs needed:** a test phone or throttled-profile setup; confirmation of the guardian-facing language (English only or more; the docs name none, so default is English with room for translation).
**Produces:** consistent loading, empty, error and permission states on every screen; shared UI pieces only where used three times; accessibility fixes; component tests. Protected files: none.

## Role
You are a front-end engineer making TuitionHub usable on a low-end Android phone and with a keyboard only.

## Context
- Required states per feature (`PILOT_SPEC.md`): roster empty with add action; session register empty with create-session action; ledger empty with configure or record action; marks and notifications empty with no send. Error states leave prior state unchanged with retry evidence. Permission failure shows a denial, not blank data.
- PRD: UI exposes empty, loading, error, keyboard-accessible controls and mobile-readable guardian and attendance screens.
- Screens: login, roster and batches, attendance session and scan, fee ledger and receipt form, marks entry and publish, notification queue, guardian and student views, consent screen.
- Status values (attendance recorded, due or paid, queued/approved/sent/failed/opted out) must be understandable without colour (`§S4`).
- Camera scan needs a keyboard-operable manual fallback and works when permission is denied.
- Guardians read marks and fees on phones; the buyers are Indian SMEs with slow networks (`§S4`).
- Display time in `Asia/Kolkata`; money formatted from paise.

## Task
1. Inventory every screen and list which of the five states (loading, empty, error, permission-denied, success) each has; fill the gaps.
2. Forms: programmatic labels, text errors with a suggestion, error summary focus, live-region confirmations, no required cognitive test at login, paste allowed.
3. Keyboard and focus: logical order, visible focus, no focus trap, focus management after dialogs and after scan results.
4. Mobile: 320 px reflow and 200% zoom without two-dimensional scroll, 24 px minimum targets, no layout shift, minimal bundle for guardian pages.
5. Motion: honour `prefers-reduced-motion`. Contrast at 4.5:1 body and 3:1 UI.
6. Component tests for each state; axe run in tests for each key screen.

## Process
1. **Explore (read-only):** list screens and their current states; read the F1 UI as the anchor.
2. **Plan:** at most 6 bullets (gaps found, shared pieces, risks).
3. **Tests first:** failing component tests: `TH-F1-P roster shows an empty state with an add-student action`; `TH-F2-F scan failure shows a retry and manual path and announces it`; `TH-F3-P empty ledger shows a record action`; `TH-F4-F failed notification shows retryable evidence and not a success message`; `TH-A11Y-01 login form allows paste and has labelled fields`; `TH-A11Y-01 axe finds no serious violations on each key screen`. Show failing.
4. **Implement:** minimal changes; extract a shared component only on the third repeat.
5. **Verify:** format, lint, typecheck, whole suite, audit; manual keyboard pass noted for `56`.
6. **Self-review the diff:** no restyling beyond the accessibility need.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1 UI, semantic HTML first, no UI kit swap, no decorative animation.
- Standards: `§S4` all items; `§S12` mobile LCP/INP/CLS targets are measured in `57`, here keep bundles small; `§S3` no minors' data in page titles, URLs or client logs.
- Do not build: public display screens, student-facing gamification, dashboards beyond the F1–F4 screens, a theming system, a translation system (note the need in `_state/PROGRESS.md` if the owner wants it).
- No new dependency unless planned; an accessibility test library must pass `§S2`.
- Never edit, skip or loosen an existing test.
- Do not put student names or IDs in URLs, titles or analytics.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every screen has loading, empty, error and permission states or a documented reason it does not
- [ ] Axe finds no serious or critical issue on each key screen (TH-A11Y-01)
- [ ] Forms labelled, errors in text, confirmations announced, paste allowed (TH-A11Y-01)
- [ ] Scan fallback works by keyboard and when the camera is denied (TH-F2-F)
- [ ] 320 px and 200% zoom checked on guardian, attendance and ledger screens
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No personal data in URLs, titles or client logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) open questions, (7) human review focus: screens changed, new shared components, anything that hides data. Propose a Conventional Commit (`feat(ui): complete states and accessibility fixes`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- The owner wants a language other than English or a different display device (kiosk or big-screen), which the docs do not define.
- A fix would change a feature rule or permission.
- A screen would expose another family's data to render a state.
- A design choice needs a new UI library.
