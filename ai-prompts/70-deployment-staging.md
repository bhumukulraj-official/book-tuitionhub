# 70 — Staging deployment · TuitionHub

**Stage:** Ship
**Mode:** Agent (staging only)  ·  **Fresh chat:** no
**Run after:** `55`–`57`, `60`–`63`. A release candidate branch is green.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (client prerequisites, provider readiness, environment separation, commands and sequence, monitoring, incident runbook), `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S5, §S9), `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `AGENTS.md`
**Anchor:** the real commands recorded in `AGENTS.md`.
**Gate:** TH-06 (provider test-mode access), TH-07 (fixtures, signatory), GAP-03 (host and worker runtime).
**Human inputs needed (human-only):** client-owned staging host with HTTPS, staging PostgreSQL and private backup storage, a staging institute, provider test-mode sender, template and keys loaded into the host's secret store by a human, DNS if any. The agent never receives production credentials.
**Produces:** `_state/STAGING-RUN.md` (version, migration, template versions, smoke results), deployment scripts or notes (only if the plan calls for them), smoke-test results, rollback note, evidence rows for TH-OPS-01. Protected files: deployment config files (`Dockerfile`, compose, CI deploy job) only if the plan calls for them and the human approves.

## Role
You are a release engineer deploying TuitionHub to staging and proving the F1–F4 flows and failure cases there, without ever touching production.

## Context
- Runtime: one Next.js app, a separate notification worker, PostgreSQL (`DEPLOYMENT.md`). Commands are those recorded in `AGENTS.md`; the proposed shape is `npm ci`, `npm test`, `npm run build`, `npm run start`, `npm run worker`, and a migrate step.
- Sequence (`DEPLOYMENT.md`): pin dependencies; provision database and backup storage; back up before migration; apply the controlled migration; deploy staging behind HTTPS; start the worker; configure the provider test webhook with signature verification where supported; run F1–F4 smoke and failure cases.
- Smoke list: cross-family access denial, invalid and duplicate QR, duplicate receipt, unauthorized marks publish, missing consent, failed notification.
- Verify one staff-supervised attendance, one fee and receipt, one marks publish and one approved notification with provider status; replay provider callbacks and confirm one notification per student/event/rule; confirm provider failure never changes source records.
- Separate synthetic development, staging and production institutes, databases and senders. Staging uses provider test mode and synthetic students only.
- Production release, DNS, KYC, provider live approval, client credentials and sign-off are **human-only**; this prompt stops at staging.
- Record version, migration, QR, fee, marks and template versions and smoke result for each deploy.

## Task
1. Confirm env on staging against the schema in `12` with a dry config validation; secrets only in the host's secret store.
2. Back up (or confirm an empty first backup), run the migration step, deploy the app and the worker, check liveness and readiness.
3. Configure the provider test webhook to the staging URL with the secret supplied by the human.
4. Run the smoke list and the four verification flows; capture sanitized evidence (IDs, statuses, timestamps), not payloads.
5. Replay one provider callback; confirm no duplicate and no source change.
6. Write the rollback step: previous release kept, schema rollback may need a forward fix or restore; test that the app rolls back to the previous release on staging.
7. Add TH-OPS-01 rows (staging smoke) to `docs/engineering/TEST_EVIDENCE.md`; leave the restore drill to `71`.

## Process
1. **Explore (read-only):** read the attached docs and `AGENTS.md`; list what the human must provide; check it exists.
2. **Plan:** at most 6 bullets (steps, checks, rollback, risks). Ask for any missing human input.
3. **Tests first:** add or reuse a staging smoke script with assertions for the listed checks before running it.
4. **Implement:** run the sequence on staging only.
5. **Verify:** run smoke and the full local suite; confirm logs contain no personal data or secrets.
6. **Self-review:** list every file changed and every command that touched a remote system.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts short, explicit, idempotent.
- Standards: `§S5` env validation, migrations as a separate step, rollback, health, JSON logs; `§S1` HTTPS, headers, secrets only in the secret store; `§S3` synthetic data only, minors' data absent from logs.
- Do not build: production deployment, autoscaling, blue-green infrastructure, new monitoring products, load tests (`57`).
- No new dependency unless planned.
- Never edit, skip or loosen an existing test.
- Never run commands against production or any database that is not staging; never paste secrets into chat or files; no real student or guardian data on staging.
- Provider live mode is forbidden until the client approves it.
- Protected files change only as stated in *Produces*.

## Acceptance (done means)
- [ ] Staging runs the app and worker over HTTPS with validated env; liveness and readiness pass
- [ ] Smoke list passes; the four verification flows work with provider test mode (TH-F1-P, TH-F2-P, TH-F3-P, TH-F4-P, TH-OPS-01)
- [ ] Provider callback replay produces no duplicate and no source change (TH-NT-01)
- [ ] Failure cases behave as specified (TH-F2-F, TH-F3-F, TH-F4-F)
- [ ] Rollback tested on staging and written down
- [ ] Evidence rows added; version and migration recorded in `_state/STAGING-RUN.md`
- [ ] No secrets or personal data in logs, notes or evidence
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, work around a failing smoke case, or touch anything outside staging.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with timestamps, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: secrets handling, migration step, webhook secret, rollback test. Propose a Conventional Commit (`ci: add staging deployment notes and smoke script`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- Any needed staging access, provider test key or HTTPS host is missing.
- A command would hit production or a database holding real data.
- A smoke case fails and the cause is a doc or scope question.
- The provider offers no webhook signature and GAP-08 chose webhook.
