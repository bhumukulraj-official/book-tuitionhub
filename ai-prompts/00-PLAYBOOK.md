# 00 — Playbook · TuitionHub (for the human operator)

Nothing is built yet (`README.md`, `docs/architecture/ARCHITECTURE.md` header). This folder holds the prompts a coding agent runs, in order, to build the pilot. `_state/` below means `ai-prompts/_state/`. Every path in these prompts is inside this repo.

## 1. Product, stack, gates

- **Product:** TuitionHub, a coaching-class manager for **one** institute: student roster (F1), staff-supervised QR attendance (F2), fee dues and receipts (F3), marks publishing with staff-approved parent notifications (F4). Buyer pays ₹30,500 (bounded pilot) and pays hosting and message fees directly. Students are minors, so minors' privacy is the main risk.
- **Stack (proposed, `docs/operations/DEPLOYMENT.md`):** one Next.js full-stack app, PostgreSQL, a bounded notification worker (`npm run worker`), one approved WhatsApp/SMS provider. Auth library, ORM, host and test tools are not fixed by the ADRs; prompt `11` records them in `_state/PLAN.md`.
- **Gates:** M1 scope feasibility (F1 inputs, sample data, permissions, provider sandbox success). M2 reviewable pilot (F1–F4 and failure handling on staging). M3 handover (acceptance tests, repo, deployment instructions, restore evidence, named signatory accepts). Payments are separate from gates.

## 2. Run order

Run `10` first. **Exception to numeric order: `16` runs before any `20+` prompt.** Run `12`–`16` in order, then `20`→`23`, `30`, `35`, `38`, `39`, tests `50`–`57`, review `60`–`63`, ship `70`–`73`. Utilities `90`–`93` any time after `12`.

| Prompt | Mode | Fresh chat | Attach (besides `01`, `02`, `_state/*`) | Artifact | Checkpoint question |
|---|---|---|---|---|---|
| 10 discovery | Plan, read-only | yes | all `docs/`, `internal-files/` | `_state/SPEC-LOCK.md` | Has the owner answered the ≤7 questions and approved/rejected each assumption? |
| 11 plan | Plan | yes | SPEC-LOCK | `_state/PLAN.md` | Do you approve the slices, stack choices and dependency list? |
| 12 scaffold | Agent | no | PLAN | tooling, `AGENTS.md`, first commit | Do lint, typecheck, test and build run from a clean clone? |
| 13 CI guardrails | Agent | no | PLAN | `.github/workflows`, templates | Are branch protection and required reviewers set (human)? |
| 14 data model | Agent | no | PLAN, ADR-002 | schema, migrations, seed | Did a human read every constraint and migration? |
| 15 auth/permissions | Plan then Agent | no | ADR-003 | auth, role guards | Do denial tests cover every role × action? |
| 16 foundations | Agent | no | ARCHITECTURE | logger, errors, helpers | Is log redaction proven by a test? |
| 20 F1 roster | Plan then Agent | no | PILOT_SPEC §F1 | F1 slice = golden example | Is the slice clean enough to imitate? |
| 21 F2 QR attendance | Plan then Agent | no | F2, ADR-004 | F2 slice | Is the QR threat model accepted? |
| 22 F3 fees | Plan then Agent | no | F3 | F3 slice | Did the accountant hand-check the sums? |
| 23 F4 marks + approval | Plan then Agent | no | F4 | F4 slice (fake provider) | Are consent and approval rules right? |
| 30 provider integration | Plan then Agent | no | INTEGRATION_CONTRACT | provider adapter, webhook | Is provider test-mode access available (human)? |
| 35 background work | Agent | no | DEPLOYMENT | worker, retries | Does a replay create exactly one message? |
| 38 UI states + a11y | Agent | no | PRD NFR | state/a11y pass | Do all screens have the five states? |
| 39 privacy | Plan then Agent | no | SPEC-LOCK | consent, retention, inventory | Has counsel seen the notice text and retention plan? |
| 50 unit gap pass | Agent | no | coverage report | added unit tests | Any test changed rather than added? |
| 51 integration tests | Agent | no | TESTING_STRATEGY | real-DB tests | Is the DB real, not mocked? |
| 52 e2e | Agent | no | TESTING_STRATEGY | 4 journeys | Are journeys limited to J1–J4? |
| 53 negative/security | Plan then Agent | **yes** (docs only, no implementation reading first) | docs only | role × action tests | Did a human review these tests? |
| 54 concurrency | Agent | no | PILOT_SPEC | race/replay tests | Are clock and IDs injected? |
| 55 evidence | Agent | no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Is every unrun case `NOT RUN`? |
| 56 a11y/responsive | Agent | no | S4 | recorded axe/keyboard results | Was keyboard-only pass done? |
| 57 performance | Agent | no | S12 | plans, smoke numbers | Are indexes confirmed with `EXPLAIN`? |
| 60 self-review | Plan | no | git diff | cleanup commit | Is the diff only stage work? |
| 61 security review | Plan, read-only then fixes | no | ARCHITECTURE security model | findings | Triage findings with a human. |
| 62 independent review | Read-only | **yes** | docs + code | ranked findings | Who owns each finding? |
| 63 supply chain | Agent | no | lockfile | audit report | Any licence blocking client handover? |
| 70 staging deploy | Agent (staging only) | no | DEPLOYMENT | staging smoke record | Human supplied staging access? |
| 71 backup/restore runbook | Agent | no | DEPLOYMENT | runbook + drill record | Was the restore drilled? |
| 72 handover docs | Agent | no | HANDOVER | as-built docs | Facts only? |
| 73 release gate | Read-only | yes | everything | gate report | Signatory decides, not the agent. |

## 3. Traceability (case → prompt → level)

Documented cases come from `docs/engineering/TESTING_STRATEGY.md`. `Derived` cases are the "QR, fee, marks and notification checks" and "Security and operational checks" bullets in that file, plus S4/S12 checks, given IDs here so they can be tracked. Level: U unit, I integration, E e2e, M manual/ops evidence.

| Case | Meaning | Prompts | Levels |
|---|---|---|---|
| TH-F1-P | Roster create and view | 20, 52 | U, I, E |
| TH-F1-F | Duplicate ID, bad batch/guardian, missing consent, role and cross-institute denial | 20, 15, 53 | U, I |
| TH-F2-P | Supervised QR records one attendance | 21, 52 | U, I, E |
| TH-F2-F | Invalid/revoked QR, wrong batch/session, duplicate, role denials | 21, 15, 53, 54 | U, I |
| TH-F3-P | Fee rule creates due; receipt allocates | 22, 52 | U, I, E |
| TH-F3-F | Duplicate reference, bad amount/period, stale allocation, role denials | 22, 53, 54 | U, I |
| TH-F4-P | Marks entered, published, consented notification approved with provider status | 23, 30, 35, 52 | U, I, E |
| TH-F4-F | Invalid marks, no consent, provider failure, role limits, duplicate send | 23, 30, 35, 53, 54 | U, I |
| TH-ST-01 | Every legal and illegal transition in PILOT_SPEC §State and action rules | 20–23, 50 | U |
| TH-QR-01 | QR tamper, rotation, revocation, supervision | 21, 53 | U, I |
| TH-FEE-01 | Hand-checked fee maths, reference uniqueness, allocation | 22 | U, I, M |
| TH-MK-01 | Marks scale, visibility, post-publish addendum | 23 | U, I |
| TH-NT-01 | Replayed requests/callbacks give one message; opt-out suppresses | 30, 35, 54 | I |
| TH-SEC-01 | Server-side permissions; guardian sees linked only; anonymous denied | 15, 53 | I |
| TH-PRV-01 | Minors', guardian, payment and provider data absent from logs/public pages; retention and consent verified | 16, 39, 53 | U, I |
| TH-AUD-01 | Audit entries for roster, attendance, fees, marks, notifications and denied attempts | 16, 20–23, 53 | I |
| TH-OPS-01 | Staging smoke, restore drill, representative verification before M3 | 55, 70, 71 | M |
| TH-A11Y-01 | axe plus keyboard pass on key screens (derived from `02-STANDARDS.md §S4`) | 56 | M |
| TH-PERF-01 | Query plans and smoke test (derived from `§S12`) | 57 | M |

## 4. Open decisions (gate register)

Run `10` first. The owner must answer before any gated prompt. Doc decisions are in `docs/product/PILOT_SPEC.md §3`. `GAP-nn` are gaps this suite found; `10` makes each one a question or labelled assumption.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| TH-01 | Roles, batches, enrollment/completion, consent | Client owner | 14, 15, 20, 21, 23, 38, 39 |
| TH-02 | QR content/rotation, supervision, identity rules | Client owner + Studio lead | 14, 21 |
| TH-03 | Duplicate attendance, wrong batch/session, manual correction rights | Client owner | 14, 21 |
| TH-04 | Fee rules/periods, receipt numbering, reference uniqueness, allocation | Client owner + accountant | 14, 22, 35 |
| TH-05 | Marks scale, visibility, edit/addendum, publish rights | Client owner | 14, 23 |
| TH-06 | Notification provider/channel/template, consent/opt-out, approval, schedule | Client owner + provider | 23, 30, 35, 39, 70 |
| TH-07 | Minors' retention/deletion, fixtures, acceptance signatory | Client owner + privacy owner | 14, 20, 35, 39, 55, 70–73 |
| TH-08 | Tax, revisions, warranty, support, cancellation, IP | Studio lead + Client owner | Commercial only; reported in 73, never built |
| GAP-01 | Auth library and how guardians/students log in (no mechanism named) | Studio lead + owner | 11, 15 |
| GAP-02 | ORM/migration tool and test-DB approach (Prisma only "proposed") | Studio lead | 11, 12, 14 |
| GAP-03 | Host and worker runtime | Client owner | 11, 70 |
| GAP-04 | Status vocabularies (`fee_due_or_paid`, attendance status values, notification transitions) | Studio lead + owner | 14, 20–23 |
| GAP-05 | Which events create notifications and when dues are generated | Client owner | 22, 23, 35 |
| GAP-06 | Notification uniqueness: key includes template version vs "one per student/event/rule" | Studio lead | 14, 23, 30 |
| GAP-07 | QR scanner and QR-image libraries; how the QR reaches the student | Studio lead + owner | 11, 21 |
| GAP-08 | Provider delivery status: webhook or polling | Studio lead + provider | 30, 35 |
| GAP-09 | Business rules listed as env vars in DEPLOYMENT (for example `ATTENDANCE_DUPLICATE_RULE`) vs data/code | Studio lead | 12, 14 |
| GAP-10 | Pilot size numbers for load and performance targets | Client owner | 57 |

## 5. Human-only tasks

Create hosting, database, backup storage and the notification-provider account (client-owned); complete provider business verification and template approval; supply sandbox keys; name the acceptance signatory and privacy owner; approve minors' retention; legal review of notice and consent text; branch protection and required reviewers; production credentials and deployment; DNS; client sign-off and payment recording; deciding TH-08.

## 6. Operating the agent safely

- Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real student/guardian data in any session. `12` creates `.cursorignore` (or your tool's equivalent) for `.env*` and keys.
- Read every file in each diff before committing. Record the tool and model in the PR description, never in code.
- Docs under `docs/` and `internal-files/` are never edited by agents. Proposed doc updates are written to `_state/` for a human.

## 7. Working rules

One stage per chat for long stages. Commit after each green stage. Plan mode for `10`, `11`, `91` and review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups. To resume in a new chat use `92`.

## 8. Skipped prompts

- `32-payments`: skipped. Receipts are staff-recorded (`ARCHITECTURE.md` "manual receipt/allocation"); no gateway, checkout or card data exists in the docs. Online fee payment would be a change request (`91`).
- `33-files-and-storage`: skipped. No uploads or generated documents in the docs. The word "exports" appears only as a data-handover obligation (`INTEGRATION_CONTRACT.md` Data limits, `HANDOVER.md`), covered by `39` and `72`. PDF receipts or file upload go to `91`.
- `34-llm-features`: skipped. No model calls in the docs.
- `36-realtime-or-live-updates`: skipped. No realtime requirement. Provider status arrives by webhook or polling (`35`, `30`).

## 9. Known doc gaps and standards conflicts

1. `fee_due_or_paid` is a single state name for the student lifecycle and fee status (`PILOT_SPEC.md` state rules). Treated as GAP-04.
2. `PILOT_SPEC.md` F2 says a worker validates the scan, but `ADR-004` and `ARCHITECTURE.md` say validation is transactional in the staff request and the worker cannot alter source records. Prompts validate synchronously in the request; the worker never writes attendance.
3. Worker "computes dues/attendance projections" (roles) is undefined. Prompts treat any projection as a derived read model, never a source write (GAP-05).
4. `INTEGRATION_CONTRACT.md` idempotency key includes template version; F4 says one message per student/event/rule (GAP-06).
5. Teacher "if granted" and "staff" vs "admin" are not distinguished. Default: `admin` = staff/admin; `teacher` limited to assigned batches (TH-01).
6. Two consents exist: minors' data consent (F1) and notification consent (F4). Kept as separate purposes in the consent record.
7. `DEPLOYMENT.md` lists business rules as env vars (GAP-09). Env holds secrets and deployment values only; rules become versioned data or code once decided.
8. Test evidence register: `TESTING_STRATEGY.md` holds the format but no separate file exists. `55` creates `docs/engineering/TEST_EVIDENCE.md` at build time.
9. Baseline S3 forbids tracking and behavioural monitoring of children; attendance and marks are core features. Treated as an owner and counsel question, not removed.
10. Docs name no password/OTP method for guardians, no rate limits, no CSRF/session rules. Baseline §S1 applies in full.

## 10. For the client's legal or compliance review

Minors' data under the DPDP Act and Rules (verifiable parental consent, whether educational attendance/marks processing has an exemption, retention schedule); wording of the consent notice and withdrawal path; WhatsApp/SMS template rules and opt-out wording; processors list (host, provider); breach-intimation steps; tax treatment (TH-08). The price excludes legal, tax and security certification. No prompt claims compliance.
