# Public Project Ideas — Recruiter Plan

Written 2026-11-07. Analysis of this repository's content (`src/data/portfolioData.en.ts`, `src/data/notes.*.ts`), the live site at GitHub `MedamineBouzidi`, and the portfolio's own project-insertion path.

Purpose: decide which **public GitHub projects** to build and add to this portfolio, chosen to make the strongest existing claims verifiable to recruiters.

---

## 1. The profile, as the repository describes it

**Role:** Full-Stack Engineer — Ariana, Tunisia. Working at SBG TECHELECTRO since Aug 2025; GOFIELD Dec 2024 – Mar 2025; engineering degree 2024 (ISAMM); internships back to Jan 2020.

**Languages:** Arabic (native), French (fluent), English (intermediate, APTIS 2022).

**What the data actually sells — the differentiators:**

| Claim                               | Where it comes from                                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Time-series / analytical data depth | MySQL → ClickHouse, 20M rows, 70 GB → 3 GB (95%+), schema chosen by benchmark                                       |
| Microservices at volume             | PyroJs refactor, 150+ Swagger-documented REST APIs; PMS from empty repo to 75 endpoints / 20 models / 14 modules    |
| Operational backend                 | IoT reporting microservice, 10 cron jobs, 2,000+ devices, per-group daily/weekly/monthly dispatch, RabbitMQ + Redis |
| Multi-tenancy                       | Winshot Reward tenant isolation with dynamic per-tenant connection routing; PMS one platform for many clients       |
| Integration plumbing                | Odoo Sales via webhooks (event-driven), Winshot CRM via polling (reconciliation), IdP + RBAC                        |
| Delivery / DevOps                   | Jenkins + SonarQube + AWS ECR + Docker Compose; GitLab CI; Docker; Nginx                                            |

**The gap.** The public GitHub profile has **one repository: a fork from August 2022**. Meanwhile every professional project on the site is `placeholder: true` — no repo, no screenshots, no code. A recruiter reads "migrated 20M rows, cut storage 95%" and finds nothing checkable behind it.

So the goal is **not more projects**. It is public, reproducible proof of the three or four things already claimed. All ideas below use synthetic data, so no employer schema, client name or device data is exposed.

---

## 2. Do these first (about an hour)

1. Create `MedamineBouzidi/MedamineBouzidi` — a profile README: three-line pitch, stack, current role, link to the live portfolio.
2. **Make this portfolio repository public.** It already has 33 tests, CI (typecheck, lint, format, test, build), a real focus-trapping modal, `prefers-reduced-motion`, and a typed bilingual data layer. It is a stronger artifact than most "portfolio" repos and costs nothing to publish.
3. Archive the 2022 `NodeJS` fork. A single stale fork as the only public repo reads worse than an empty profile.

---

## 3. The projects

### 3.1 `iot-fleet-lab` — the flagship

**What.** A synthetic IoT fleet you can run with one command. 2,000 virtual devices emitting readings with configurable failure patterns; ingest with backpressure; time-series storage with rollups (per device / group / day); outage detection with automatic responsibility attribution; scheduled per-group report dispatch.

It is the shape of the real SBG work, running on fake devices.

**Why it converts.** It is the only way to publish the best story in the portfolio. `docker compose up` → a dashboard showing fleet uptime, three simulated outages, and a "replay last 7 days" button. A 30-second GIF of that is worth more than the current paragraph.

**Proves.** Cron reliability (locking, missed-run catch-up, idempotent report generation), queue backpressure, rollup design, honest SLA arithmetic.

**Scope.** ~2 weeks. TypeScript + Fastify + Postgres→ClickHouse + Redis + RabbitMQ + GitHub Actions. Keep the React dashboard inside this repo rather than as a second project.

**Case-study fields to fill.** Devices simulated, readings/day, raw-vs-rollup query p95, report generation time. Phrase counts as "2,000 simulated devices" — never as the employer's fleet.

---

### 3.2 `clickhouse-bench` — smallest effort, highest signal

**What.** A reproducible benchmark harness. One seeded dataset, identical queries against MySQL, Postgres and ClickHouse; schema variants (wide vs normalised, `LowCardinality`, codecs, partition key, `ORDER BY` choice); cold and warm runs; p50/p95 latency and on-disk size; emits a Markdown report with charts.

**Why it converts.** It publishes the 20M-row / 70 GB→3 GB story with public, attackable numbers, and demonstrates measurement instead of assertion. It also answers "how did you pick the schema?" with a repository rather than a sentence.

**Scope.** 4–6 days. Mostly SQL, a seed generator and a results table.

**Extra.** Feeds directly into the existing note _Twenty million rows taught me to measure twice_.

---

### 3.3 `tenant-lab` — the senior-signal repo

**What.** One API implemented three ways — Postgres row-level security, schema-per-tenant, shared table with `tenant_id` — with one identical test suite run against all three, plus a red-team suite that attempts ~40 cross-tenant attacks (IDOR, joins, aggregates, search, bulk export, cached responses) and fails the build on any leak. Close with a document comparing operational cost, migration pain and blast radius.

**Why it converts.** Multi-tenancy is the standard "is this person senior?" question and almost nobody has it in code. Yours is grounded in two real platforms (Winshot Reward, PMS).

**Scope.** 1 week. Prisma + Postgres + Vitest; the red-team suite is the deliverable.

---

### 3.4 `table-mover` — a small tool others can star

**What.** A resumable, verifiable data-migration CLI: source/destination adapters (MySQL, Postgres, ClickHouse, BigQuery), checkpointed batches, backpressure, per-batch checksums and row-count reconciliation, `--dry-run`, progress output.

**Why it converts.** It turns the BigQuery→MySQL and MySQL→ClickHouse work into a general tool. A README GIF of `kill -9` mid-migration followed by `--resume` completing cleanly is very convincing to backend reviewers.

**Scope.** 1 week for two adapters done properly.

---

### 3.5 `contract-first-api` — only for backend/platform targets

**What.** OpenAPI 3.1 as the single source of truth → generated types, server stubs, typed client, MSW mocks, contract tests in CI — plus the conventions 150 endpoints teach you: error envelope, cursor pagination, filter grammar, idempotency keys, ETags for optimistic concurrency, rate limiting, deprecation policy.

**Why it converts.** "I designed 150 APIs" becomes "here is how I design an API" — the difference between executing and engineering.

**Scope.** 3–4 days. Most valuable as a template repository others clone.

---

### Do not build

Todo apps, weather dashboards, e-commerce clones, tutorial projects. They actively dilute a profile that already carries production-scale numbers.

---

## 4. The 90-second recruiter test

Apply the same checklist to every repository, because the repository _is_ the interview:

- One-line description plus topics (`typescript`, `clickhouse`, `iot`, `observability`).
- README above the fold: problem in two sentences, one screenshot or GIF, `docker compose up` block, live demo link, architecture diagram.
- A **Results** table with real numbers and how they were measured.
- A **Limitations / what I'd do next** section — this is what makes engineers trust the numbers.
- CI badge; tests runnable in one command; seeded demo data; MIT licence; conventional commits; an ADR for each decision you would defend in an interview.

---

## 5. Wiring them into this portfolio

Two verified obstacles currently hide side projects from visitors:

1. **No filter chip for personal projects.** `src/types/portfolio.ts:93` allows `"other"`, and `projects.filter.other` = "Others" already exists in both locale files, but the filter array in `src/components/v3/Work.tsx:17-20` only lists all / professional / internship / academic. A project typed `"other"` is reachable only through "All".
2. **The default filter is `"professional"`** (`src/components/v3/Work.tsx:33`), so a new personal project is invisible on first load, with no hint that it exists.

Required changes when the first project ships:

- Add the "Others" chip to the filter array (strings already exist in `en.json` / `fr.json`).
- Decide whether the default filter should stay `"professional"` or become `"all"`.
- Write full case studies in both locales: `summary`, `story` (challenge / action / result), `quickStats`, `achievements`, `technologies`, and real `screenshots` — 16:10 webp for web shots, `isMobile: true` for phone shots.
- Link at least one existing note to the flagship via `projectId`, so Notes and Work start pointing at each other.
- Run `graphify update` afterwards, per `AGENTS.md`.

---

## 6. Order of work

1. Section 2 (profile README, publish this repo, archive the fork) — today.
2. `clickhouse-bench` — this week. Fastest win, strongest number, feeds a note.
3. `iot-fleet-lab` — next two weeks. The flagship demo.
4. `tenant-lab` — the senior signal.
5. `table-mover` / `contract-first-api` — as time allows.

Three finished, documented, deployed repositories beat six half-built ones. The benchmark plus the IoT lab together cover "backend depth" and "ships product" better than anything currently public.

---

## 7. Caution

- Keep every number independently reproducible; a metric you cannot defend in an interview is worse than no metric.
- Never reuse employer schemas, client names, internal URLs or real device data.
- Keep the site's existing honesty convention: "in progress" stays "in progress".
