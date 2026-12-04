# 71 — Backup, restore and incident runbook · TuitionHub

**Stage:** Ship
**Mode:** Agent (disposable or staging database only)  ·  **Fresh chat:** no
**Run after:** `70`. Staging has data from the smoke run.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (backups, retention and recovery ownership, monitoring, incident runbook), `docs/handover/HANDOVER.md` (database export and isolated restore), `docs/engineering/TESTING_STRATEGY.md` (operational checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3 breach readiness, §S5), `_state/SPEC-LOCK.md`, `_state/STAGING-RUN.md`
**Anchor:** the staging run record from `70`.
**Gate:** TH-07 (retention, backup retention, privacy owner, signatory).
**Human inputs needed (human-only):** a named backup owner and incident contact at the client; the privacy owner; approval of backup retention; a separate isolated restore target.
**Produces:** `docs/operations/RUNBOOK.md` (new file), backup and restore scripts or documented commands, a recorded restore drill in `docs/engineering/TEST_EVIDENCE.md` (TH-OPS-01), `_state/PROGRESS.md` updates. Protected files: none beyond the new runbook file.

## Role
You are an operations engineer writing and testing the runbook a small institute's technical contact can follow under stress.

## Context
- Backups (`DEPLOYMENT.md`): the client owns database backups, provider recovery and minors' data retention. Proposed baseline until TH-07 closes: daily encrypted PostgreSQL backups, seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. No recovery point, recovery time or SLA is sold.
- Incident cases (`DEPLOYMENT.md`): notification provider outage or expired credential (pause sends, preserve queue, rotate and replay idempotently, no duplicate message or false sent); incorrect attendance, marks or fees (stop affected writes or publication, preserve version and audit evidence, authorised correction, identify affected students and guardians, never rewrite published marks without an addendum); minor or guardian data exposure (revoke sessions, access and provider keys, stop public sharing, preserve sanitized evidence, notify the institute owner and privacy contact); bad deploy or migration (stop worker and writes, compare version and migration, roll back only if schema-compatible, else forward-fix or restore with approval).
- Breach readiness (`§S3`): the client must inform each affected guardian without delay and the Data Protection Board without delay, with a detailed report within 72 hours; audit logs must show what, when, how many and which data. Counsel confirms the legal steps.
- Required at handover and "not supplied" today: support contact, production URL, actual commands, health path, observability destination, recovery test results (`DEPLOYMENT.md`).
- Monitoring signals: attendance anomalies, duplicate receipt attempts, notification failures and old jobs, cross-scope denials, database health, backup age; alerts carry no student or guardian payloads.
- Restore evidence is an M3 requirement (`internal-files/delivery.md` gate M3, `SCOPE.md`).

## Task
1. Write `docs/operations/RUNBOOK.md` with: system map (app, worker, database, provider), where each secret lives and how to rotate it, backup schedule and verification, restore steps, health and readiness paths, the four incident procedures above as step lists, breach-intimation steps with placeholders for contact names and a note that counsel confirms obligations, and the paise/UTC/IST facts an operator needs.
2. Provide a backup command and a restore command that are tested.
3. Drill the restore: take a backup of staging, restore into an isolated database, run integrity checks (row counts, unique constraints, audit trail present, F1–F4 representative records readable, notifications not resent), record start and end times.
4. Drill one incident table-top for provider outage using the worker pause rule from `35`.
5. Add audit-log queries that answer what, when, how many, which data for an exposure.
6. Record the drill in `docs/engineering/TEST_EVIDENCE.md` under TH-OPS-01 with commands, timestamps and reviewer placeholder.

## Process
1. **Explore (read-only):** read the attached docs, `35` worker pause code and `70` record.
2. **Plan:** at most 6 bullets (runbook outline, drill plan, risks). Ask for any missing owner name.
3. **Tests first:** write the integrity check script for the restored database and show it fails on an incomplete restore.
4. **Implement:** runbook, scripts, drill.
5. **Verify:** run the restore on an isolated database; confirm no personal data left in notes or evidence.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: numbered steps, commands copy-paste exact, no marketing language.
- Standards: `§S3` breach readiness and safeguards (backups encrypted, retention documented); `§S5` backups drilled and recorded; `§S1` secrets never in the runbook.
- Do not build: disaster-recovery automation, multi-region, a monitoring product, an SLA, legal templates presented as final.
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Never restore over staging or production data; restore only into a new isolated database. No real data.
- State plainly that the runbook is operational guidance; it does not claim legal compliance.
- Do not change protected files.

## Acceptance (done means)
- [ ] `docs/operations/RUNBOOK.md` covers backup, restore, secret rotation, four incident procedures, breach steps (TH-OPS-01)
- [ ] Restore drill passed into an isolated database with integrity checks, recorded with timestamps (TH-OPS-01)
- [ ] Provider-outage drill shows no duplicate message and no false sent (TH-NT-01)
- [ ] Audit queries answer what, when, how many and which data
- [ ] Owner and contact fields are placeholders where unsupplied and are listed as open items
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or personal data in the runbook or evidence
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping or mark the drill passed without a clean integrity check.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with timestamps, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions (owners, retention), (7) human review focus: restore commands, secret rotation steps, breach steps for counsel review. Propose a Conventional Commit (`docs: add runbook and restore drill`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- No isolated database is available for the restore.
- The backup owner or incident contact is not named.
- The drill would require production credentials or real data.
- Retention for backups is not approved (record as open; do not invent).
