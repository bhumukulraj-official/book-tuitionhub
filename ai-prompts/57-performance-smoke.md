# 57 — Performance smoke · TuitionHub

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51`, `56`. Seed can load a pilot-sized synthetic dataset.
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline: one institute, no SLA sold), `docs/product/PILOT_SPEC.md` (constraints), `docs/operations/DEPLOYMENT.md` (monitoring), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S12, §S6), `_state/SPEC-LOCK.md` (pilot size assumption), `_state/PLAN.md`, `docs/engineering/TEST_EVIDENCE.md`
**Anchor:** the seed script from `14` for building the dataset.
**Gate:** GAP-10 (pilot size numbers). Without an approved size, use the assumption in `_state/SPEC-LOCK.md` and label results with it.
**Human inputs needed:** approved pilot size (students, batches, daily scans, receipts per month, parent messages per event); a staging or local environment close to production.
**Produces:** a synthetic dataset generator for performance only, query plans, a small load smoke script, recorded results in `docs/engineering/TEST_EVIDENCE.md` under TH-PERF-01, minimal fixes (indexes, N+1). Protected files: new migrations only for indexes; none other.

## Role
You are a performance engineer checking TuitionHub meets modest pilot targets without building for scale the docs exclude.

## Context
- Baseline workload is one institute, "not an LMS or accounting platform"; availability and response-time SLAs are not sold (`PRD.md`).
- Defaults (`02-STANDARDS.md §S12`): mid-range phone, LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1; API p95 under 500 ms on pilot-sized data; load smoke sized to one institute.
- Hot queries: roster list by batch (hard page cap), session attendance list, scan lookup by token hash, student due ledger by period, receipt lookup by reference, guardian marks view, notification queue by status and next attempt, audit reads.
- Fee, attendance and marks writes are synchronous; the notification queue is worker-driven.
- Indexes must exist on every foreign key and hot lookup (`§S6`); N+1 patterns are defects.
- Monitoring signals to expose: notification failures and old jobs, backup age, database health (`DEPLOYMENT.md`).
- Case ID: TH-PERF-01 (derived from `§S12`).

## Task
1. Generate a synthetic dataset at the approved pilot size (fake names, fake contacts) in a disposable database.
2. Run `EXPLAIN (ANALYZE)` on each hot query listed; record plan, rows, timing; add missing indexes via new migrations only.
3. Detect N+1 on the roster, session, ledger and guardian pages by counting queries per request in a test; fix by batching.
4. Write a small load smoke script (request counts and concurrency sized to one institute, for example a morning scan burst and a guardian marks-check burst) and record p50/p95 and error rate.
5. Measure web vitals for guardian marks view and attendance scan screen on a throttled mobile profile; record numbers and the commands.
6. Record all results, dataset size, environment and date in `docs/engineering/TEST_EVIDENCE.md` under TH-PERF-01; mark what was not measured as `NOT RUN`.

## Process
1. **Explore (read-only):** read the schema, hot query code and existing indexes.
2. **Plan:** at most 6 bullets (dataset size, queries, script, risks).
3. **Tests first:** add a query-count test per page that fails while an N+1 exists, and a test that asserts the index-backed lookups for the scan and receipt-reference queries.
4. **Implement:** minimal indexes or query changes only.
5. **Verify:** format, lint, typecheck, whole suite, audit; rerun plans and the smoke script after fixes.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: measure before changing, smallest fix, no premature caching.
- Standards: `§S12` targets and mobile metrics; `§S6` indexes and hard pagination; `§S3` dataset is synthetic.
- Do not build: caching layers, CDN, read replicas, queues beyond the worker, autoscaling, multi-institute scale features, performance dashboards.
- No new dependency unless planned (a load-test tool must pass `§S2`).
- Never edit, skip or loosen an existing test.
- Do not run load against a shared or production environment. Do not use real student data.
- Do not change protected files beyond adding index migrations.

## Acceptance (done means)
- [ ] `EXPLAIN` recorded for each hot query and each uses an index where expected (TH-PERF-01)
- [ ] No N+1 on roster, session, ledger and guardian pages (query-count tests pass)
- [ ] Load smoke at pilot size reports p95 and error rate; p95 under 500 ms or the gap is reported
- [ ] Web vitals recorded on a throttled mobile profile and compared with the targets
- [ ] Results written under TH-PERF-01 with dataset size and environment; unmeasured items `NOT RUN`
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, loosen a target silently, or add infrastructure to meet a number.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with numbers, (3) case IDs covered, (4) new dependencies, (5) assumptions (pilot size), (6) open questions, (7) human review focus: new indexes, any query rewritten, targets missed. Propose a Conventional Commit (`perf: add indexes and fix query counts`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
- GAP-10 has no approved size and no assumption exists.
- A target cannot be met without scope the docs exclude.
- The only available environment is shared or holds real data.
