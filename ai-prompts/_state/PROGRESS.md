# PROGRESS — TuitionHub

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status values: `NOT RUN`, `PASS`, `FAIL` (a `PASS` needs a recorded run in `docs/engineering/TEST_EVIDENCE.md`).

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 30-integration-notification-provider | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |

Utilities `90`–`93` are run on demand and not tracked here.

## Acceptance cases

Documented cases are in `docs/engineering/TESTING_STRATEGY.md`. Derived cases are defined in `ai-prompts/00-PLAYBOOK.md §3`. Levels: U unit, I integration, E e2e, M manual or ops evidence.

| Case | Owning prompts | Level | Status |
|---|---|---|---|
| TH-F1-P | 20, 52 | U, I, E | NOT RUN |
| TH-F1-F | 20, 15, 53 | U, I | NOT RUN |
| TH-F2-P | 21, 52 | U, I, E | NOT RUN |
| TH-F2-F | 21, 15, 53, 54 | U, I | NOT RUN |
| TH-F3-P | 22, 52 | U, I, E | NOT RUN |
| TH-F3-F | 22, 53, 54 | U, I | NOT RUN |
| TH-F4-P | 23, 30, 35, 52 | U, I, E | NOT RUN |
| TH-F4-F | 23, 30, 35, 53, 54 | U, I | NOT RUN |
| TH-ST-01 | 20–23, 50 | U | NOT RUN |
| TH-QR-01 | 21, 53 | U, I | NOT RUN |
| TH-FEE-01 | 22 | U, I, M | NOT RUN |
| TH-MK-01 | 23 | U, I | NOT RUN |
| TH-NT-01 | 30, 35, 54 | I | NOT RUN |
| TH-SEC-01 | 15, 53 | I | NOT RUN |
| TH-PRV-01 | 16, 39, 53 | U, I | NOT RUN |
| TH-AUD-01 | 16, 20–23, 53 | I | NOT RUN |
| TH-OPS-01 | 55, 70, 71 | M | NOT RUN |
| TH-A11Y-01 | 56 | M | NOT RUN |
| TH-PERF-01 | 57 | M | NOT RUN |

## Open decisions

Status lives in `_state/SPEC-LOCK.md`. Gate prompts must read it. Record closures here only as one-line pointers.

| ID | Status | Pointer |
|---|---|---|
| TH-01 … TH-07, GAP-01 … GAP-10 | OPEN | created by prompt 10 |

## Decisions and deviations

(empty; add one dated line per approved deviation, with the ADR path)
