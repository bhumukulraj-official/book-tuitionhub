# 15 — Auth and permissions · TuitionHub

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no (tests for denial paths may be written in a fresh chat from the docs)
**Run after:** `14`. Schema and seed exist; the auth library is approved in `_state/PLAN.md`.
**Attach / @-reference:** `docs/architecture/adr/ADR-003-auth.md`, `docs/architecture/ARCHITECTURE.md` (security and privacy model, data access list), `docs/product/PILOT_SPEC.md` (roles and permissions, F1–F4 permission failures), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** TH-01 (roles, consent), GAP-01 (auth library and guardian/student login method), TH-07 (guardian access to minors' data). Not closed: use the approved default (admin, teacher, guardian log in; students do not unless enabled) and stop if even that is unapproved.
**Human inputs needed:** decision on guardian credential method and account provisioning/offboarding (the client owns this per `ADR-003`).
**Produces:** auth wiring, session handling, CSRF protection, rate limits, a central permission layer, role/scope guards on every route and action, denial-path tests. Protected files: none.

## Role
You are a security-minded engineer implementing TuitionHub's authentication and server-side authorization with a maintained library, not custom code.

## Context
- Roles (`PILOT_SPEC.md`): admin (staff/admin) manages roster, fees, notifications; teacher takes attendance and enters marks for assigned batches only, cannot manage fees or approve notifications; student views own records if enabled; guardian views linked student's approved records and manages notification consent; worker sends approved notifications, cannot alter source records or approve its queue; anonymous has no access.
- Every query and mutation checks institute, batch and family scope (`ARCHITECTURE.md`). Cross-institute access is denied even though the pilot has one institute.
- Provisioning and offboarding are the client's job (`ADR-003`). No public student lookup exists.
- Guardian sees only linked students via `StudentGuardian`. Marks are visible only to authorized guardians and only when published (`SCOPE.md` go/no-go).
- Denied attempts must be audited (`ARCHITECTURE.md` security model).
- The worker runs as a service identity with its own narrow permissions, separate from human sessions.
- ADR-003: students "present QR" but cannot self-check-in or scan others.

## Task
1. Authentication via the planned library: login, logout (server-side invalidation), session rotation at login, `HttpOnly` `Secure` `SameSite` cookies, CSRF protection on cookie-authenticated mutations, rate limits on login.
2. One permission module: a typed policy for each role × action × resource (roster, batch, session, attendance, fee rule, due, receipt, mark, notification, consent, audit). Every route handler or server action calls it before any data access. Deny by default.
3. Scope helpers that add institute, batch assignment and guardian-link conditions to queries, so features cannot forget them.
4. Service identity for the worker with only: read dues/attendance data it needs, create and update `ParentNotification` for approved rows, create `ProviderEvent`.
5. Audit entry for each denied attempt without personal data.
6. Denial-path integration tests for every role against every forbidden action in `PILOT_SPEC.md` F1–F4 permission-failure lines.

## Process
1. **Explore (read-only):** read the attached docs and the planned auth library's installed types.
2. **Plan:** at most 6 bullets (library, policy shape, scope helpers, risks). Ask on GAP-01 if open.
3. **Tests first:** write failing integration tests per role × action using the seed data, for example `TH-F1-F teacher cannot create a student`, `TH-F1-F guardian cannot read another family's student`, `TH-F2-F student cannot record attendance`, `TH-F2-F teacher cannot open a session in an unassigned batch`, `TH-F3-F guardian cannot record a receipt`, `TH-F4-F teacher cannot approve a notification`, `TH-F4-F worker cannot approve its own queue`, `TH-SEC-01 anonymous receives 401 on every protected route`. Show them failing.
4. **Implement:** minimal wiring to pass.
5. **Verify:** run the full check chain and the new tests; add a route-inventory test that fails when a handler lacks a policy call.
6. **Self-review:** no UI-only checks; no role names hard-coded outside the policy module.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one policy module, thin handlers, no bespoke crypto, domain role names.
- Standards: `§S1` access control, authentication and sessions, abuse limits; `§S4` login form is keyboard-usable, labelled, allows paste and password managers; `§S6` 401/403/404/429 in the error envelope (final helper arrives in `16`, use the planned shape).
- Do not build: self-service student check-in, public student lookup or sharing links, multi-institute admin, social login or SSO unless the plan names it, any "login as" feature.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Do not log credentials, guardian contacts or session identifiers.
- Do not store plaintext passwords; hash per `§S1`.
- Return 404 vs 403 consistently so cross-family resource existence is not leaked; pick one and document it in a code comment citing `TH-F1-F`.

## Acceptance (done means)
- [ ] Every role × forbidden action in F1–F4 returns the denial and writes an audit entry (TH-F1-F, TH-F2-F, TH-F3-F, TH-F4-F permission clauses)
- [ ] Anonymous is denied on every protected route (TH-SEC-01)
- [ ] Guardian cannot read another family's student; teacher cannot read unassigned batches (TH-SEC-01)
- [ ] Logout invalidates the session server-side; session rotates at login; CSRF test passes
- [ ] Route-inventory test fails if a handler lacks a policy call
- [ ] Tests are at integration level, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No credentials or personal data in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none unless planned), (5) assumptions, (6) open questions, (7) human review focus: policy module, session config, CSRF, scope helpers, worker identity. Propose a Conventional Commit (`feat(auth): add sessions and role policy`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- GAP-01 or TH-01 has no approved default.
- The planned library cannot meet the cookie, CSRF or rotation rules.
- A role in the docs conflicts with the policy you would write (for example teacher "if granted").
- Guardian login would need collecting data not in `_state/SPEC-LOCK.md`.
