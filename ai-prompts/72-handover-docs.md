# 72 — Handover documentation · TuitionHub

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `63`, `70`, `71`. The code is final for the handover candidate.
**Attach / @-reference:** `docs/handover/HANDOVER.md` (deliverable register, artifacts to verify, access transfer), `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, all `adr/`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3 data inventory, §S13), `_state/DEPENDENCY-AUDIT.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`, the final code
**Anchor:** `docs/operations/RUNBOOK.md` for tone.
**Gate:** TH-07 (retention owner, signatory), TH-08 (IP and licence terms: report, never decide).
**Human inputs needed (human-only):** client signatory name, support contact, production URL if any, agreed warranty and support terms, counsel review of notice and retention text.
**Produces:** new files `docs/handover/AS-BUILT.md`, `docs/handover/DATA-INVENTORY.md`, `docs/handover/DEPENDENCIES.md`, `CHANGELOG.md`, `_state/PROPOSED-DOC-UPDATES.md` (proposed edits to `HANDOVER.md`, never applied). Protected files: none.

## Role
You are a technical writer-engineer recording what TuitionHub actually is, from the final code, not what was intended.

## Context
- `HANDOVER.md` lists the deliverables: source and licence terms, F1–F4 workflow evidence, live or staging app and worker, schema and migrations with an isolated restore, notification provider and rotated credentials, minors' privacy and retention, operational transfer, final acceptance. Today every row is "not built" or "not supplied".
- Artifacts to verify (`HANDOVER.md`): roster with batches, roles and consent; supervised QR attendance with rotation, revocation and duplicate behaviour; fee rules, dues, receipts, reference uniqueness and allocation history; marks draft, publish, visibility and addendum; approved notifications with consent, opt-out, idempotency and provider status; permission evidence (guardian linked only, teacher assigned only, anonymous and cross-institute denied).
- Access transfer: invite the client to its own hosting and provider; rotate temporary QR, session and provider secrets; remove developer access only after the client verifies roster, attendance, fees, marks, notification and restore.
- Data inventory (`§S3`): list per purpose the personal data, where stored, who sees it, retention status (TH-07), and processors (host, database and backup storage, notification provider).
- Truthful description: "proposed TuitionHub institute-management and parent-notification pilot"; do not call it built, biometric or delivered until real evidence and client acceptance exist.
- Version scheme: `0.x` before acceptance; `1.0.0` only when the named signatory accepts at M3 (a human decision); `CHANGELOG.md` in Keep a Changelog 1.1.0 format.

## Task
1. `AS-BUILT.md`: architecture as built (modules, data flow, worker, env names actually used, commands from `AGENTS.md`), state machines as implemented, known limitations, open items, and every approved deviation from the docs with its ADR.
2. `DATA-INVENTORY.md`: table of data kinds, purpose, fields, storage location, access roles, retention setting and status, plus a processors list and what leaves the system (only approved fields to the provider).
3. `DEPENDENCIES.md`: from `_state/DEPENDENCY-AUDIT.md`: direct dependencies, versions, licences, any handover-blocking licence.
4. Secret and rotation list: each secret name, where it is stored, who rotates it, how (never the values).
5. `CHANGELOG.md`.
6. `_state/PROPOSED-DOC-UPDATES.md`: the exact rows in `HANDOVER.md` and `internal-files/delivery.md` that evidence now supports, each with its source, for a human to apply.
7. List limitations honestly: provisional rules (TH items still open), unmeasured items, `NOT RUN` cases.

## Process
1. **Explore (read-only):** read the final code, evidence, audit, runbook; list every statement you plan to write with its source.
2. **Plan:** at most 6 bullets (files, sources, gaps).
3. **Tests first:** not applicable; but check every command you document runs.
4. **Implement:** write the files from facts only; mark unknowns as `NOT SUPPLIED`.
5. **Verify:** run each documented command; compare env names with the env schema; compare tables and fields with the schema.
6. **Self-review the diff:** every claim has a source; nothing aspirational.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts, short sentences, no marketing, no claims of compliance or security certification.
- Standards: `§S13` as-built docs and ADRs; `§S3` inventory and processors; `§S1` no secret values anywhere.
- Do not build: code changes, new features, marketing copy, a public case study, legal text presented as final.
- No new dependency.
- Never edit `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md` or `internal-files/`; write proposals only.
- Never record a payment, acceptance or delivery as done; those are human facts.
- Do not include real student or guardian data.
- Do not change protected files.

## Acceptance (done means)
- [ ] `AS-BUILT.md`, `DATA-INVENTORY.md`, `DEPENDENCIES.md`, `CHANGELOG.md` exist and every statement traces to code, config or evidence
- [ ] Every documented command was run and works
- [ ] Inventory matches the schema field by field; processors listed
- [ ] Secret list has names and rotation steps, no values
- [ ] Limitations and `NOT RUN` cases are stated
- [ ] `_state/PROPOSED-DOC-UPDATES.md` lists proposed `HANDOVER.md` and `delivery.md` edits without applying them
- [ ] No unsupplied owner or signatory is invented
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping or fill a gap with a plausible guess.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs referenced and their recorded status, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: inventory completeness, limitations, anything marked `NOT SUPPLIED`. Propose a Conventional Commit (`docs: add as-built handover documents`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- Code and docs disagree and you cannot tell which is intended.
- A required fact (retention, signatory, support contact) was never supplied.
- You are asked to mark delivery, payment or acceptance as done.
- A licence blocks handover.
