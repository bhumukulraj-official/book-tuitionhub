# 39 — Privacy, consent and retention · TuitionHub

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`, `23`, `35`. Consent records exist from F1 and F4; worker has a retention hook.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F1 consent, TH-01, TH-07), `docs/architecture/ARCHITECTURE.md` (security and privacy model, retention), `docs/operations/DEPLOYMENT.md` (retention env, backups, incident runbook), `docs/architecture/INTEGRATION_CONTRACT.md` (consent, data limits), `docs/handover/HANDOVER.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 consent code (`20`) and the worker hook (`35`).
**Gate:** TH-01 (consent), TH-06 (opt-out and consent for messages), TH-07 (retention, deletion, fixtures, signatory). If TH-07 is open, build the job in dry-run only.
**Human inputs needed:** consent notice text approved by the client and their counsel; retention periods; grievance contact; who handles guardian rights requests. The agent writes placeholders, not legal wording.
**Produces:** consent records and withdrawal, notice screen, rights handling (access, correct, erase), retention job (dry-run default), data inventory draft input for `72`, tests. Protected files: none.

## Role
You are an engineer building technical hooks for privacy of minors' data, leaving legal wording and decisions to the client's counsel.

## Context
- Every student is a minor. Guardian consent is required for the roster (F1) and for notifications (F4); they are separate purposes (`00-PLAYBOOK.md §9`). Go/no-go: protect minors' data and guardian consent.
- Guardian "manages notification consent" (`PILOT_SPEC.md`). Opt-out suppresses future sends and is recorded (`INTEGRATION_CONTRACT.md`).
- Retention: student, guardian, attendance, fee, marks and notification data need written agreement; env names `MINORS_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS` (`DEPLOYMENT.md`). Baseline until TH-07 closes: daily encrypted backups, seven daily copies.
- Handover must confirm export, retention and deletion obligations (`HANDOVER.md`).
- Audit and logs redact minor, guardian, payment and provider data (`ARCHITECTURE.md`).
- Baseline `§S3`: consent specific to a purpose, no pre-ticked boxes, record of who, purpose, notice version, timestamp, channel; withdrawal as easy as giving consent; rights; breach readiness; children.
- No behavioural tracking, profiling or advertising aimed at children.
- Data inventory: students, guardians, attendance, fees and receipts, marks, notifications, staff logins, audit entries; processors: host, database and backup storage, notification provider.

## Task
1. **Consent model and API:** record purpose, notice version, timestamp, channel, recorded by; withdraw action with the same effort as grant; withdrawal of notification consent stops queued, unapproved sends and blocks future ones; withdrawal of roster consent flags the student for the owner's decision (do not auto-delete).
2. **Notice screen** showing itemised data, purpose, how to withdraw, rights and grievance contact from configuration, with placeholder text clearly marked `PLACEHOLDER — counsel to approve`.
3. **Rights handling:** admin-assisted access, correction and erasure request records; guardian can see their own data and consent history.
4. **Retention job:** reads the approved period, finds records past it, and in dry-run only lists counts by table; real deletion or anonymisation is behind an explicit flag that stays off until TH-07 closes, writes a retention run log, and never touches audit entries needed for security retention.
5. **Erasure tests** proving personal data is removed or anonymised and aggregate references stay consistent.
6. **Inventory input:** a generated or hand-written list of fields per table with purpose, for `72`.

## Process
1. **Explore (read-only):** read attached docs, consent code from F1/F4, schema and worker hook.
2. **Plan:** at most 6 bullets with defaults used for TH-07 and what stays dry-run.
3. **Tests first:** failing tests: `TH-F1-F missing roster consent blocks creation`; `TH-PRV-01 withdrawing notification consent suppresses a queued send and future sends`; `TH-PRV-01 consent record stores purpose, notice version, timestamp, channel and recorder`; `TH-PRV-01 retention job in dry-run deletes nothing and reports counts`; `TH-PRV-01 erasure removes guardian contact and student identity but keeps integrity of fee totals`; `TH-PRV-01 no minors' data in logs or audit payloads`; guardian cannot read another family's consent history. Show failing.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, whole suite, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain modules, domain words (consent, notice version, retention), comments only for the why.
- Standards: `§S3` all items (notice, consent, rights, retention, safeguards, breach readiness, children); `§S1` access control on consent and rights; `§S5` job is idempotent and logged without personal data.
- Do not build: age-verification or identity-document collection, tracking, profiling, advertising or analytics on children, a legal-compliance claim, a cookie banner beyond what the app actually sets, automatic deletion before TH-07 is closed, data export of whole database to the client (handover is `72`).
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Do not write legal wording as final; mark it for counsel. Never state that the product "is compliant".
- Do not delete real data; erasure tests run on disposable databases only.
- Do not change protected files.

## Acceptance (done means)
- [ ] Consent grant and withdrawal recorded with the required fields; no pre-ticked box (TH-PRV-01)
- [ ] Withdrawal stops processing it covered; notification opt-out suppresses sends (TH-NT-01, TH-PRV-01)
- [ ] Retention job runs dry-run by default and deletes only behind the explicit flag (TH-PRV-01)
- [ ] Erasure and access flows tested; guardian sees only own data (TH-SEC-01)
- [ ] Audit and logs contain no minors' or guardian data (TH-PRV-01, TH-AUD-01)
- [ ] Notice text is placeholder and marked for counsel
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated, including the inventory input location

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: consent records, withdrawal path, retention job flag, erasure logic, placeholder text list. Propose a Conventional Commit (`feat(privacy): add consent records, rights and dry-run retention`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- TH-07 retention or the parental-consent approach is not decided and a real deletion would run.
- Counsel has not supplied notice wording and the screen would ship to guardians.
- A change would make consent harder to withdraw than to give.
- The flow would collect a child's data on an unconfirmed legal basis.
