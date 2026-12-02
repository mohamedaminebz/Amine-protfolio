# Personal Project Ideas — Original, Public, Portfolio-Ready

Written 2026-11-07. Companion to `docs/project-ideas.md` (that file covers publishing the work you already did). This file is about **new projects of your own** — things nobody at SBG or GOFIELD owns, that you can open-source, deploy and defend in an interview.

Selection rule used throughout: each idea must (a) prove a skill your current portfolio only _claims_, (b) be demoable in under 30 seconds without credentials, and (c) be finishable solo in one to three weeks with free or cheap hosting.

---

## Why this set, given your profile

Your site already proves: production backend work, a serious data migration, microservices, multi-tenancy, CI. What it does **not** prove, because no employer project can:

- that you can design and finish a product of your own, from problem to deployed URL;
- that you can own a repository the way a maintainer does (issues, semver, docs, releases);
- anything on the current edge — local-first sync, WASM data tooling, LLM evaluation;
- Arabic/right-to-left competence, which is rare and immediately relevant to European and Gulf product teams;
- visible care for accessibility beyond one personal site.

Each idea below targets one of those gaps. They are deliberately **not** re-treads of ClickHouse, IoT reporting or multi-tenancy — those are already in the other file and, more importantly, they are your employer's story.

---

## 1. `splitter` — local-first expense sharing

**The product.** A group expense splitter that works fully offline, on a train, in a PWA, and syncs when the connection returns. Create a trip, add expenses, and the app works out who owes whom with the minimum number of transfers. Two devices editing the same trip concurrently must merge without a server deciding a winner.

**Why it stands out.** Local-first / CRDT sync is the hardest front-end problem most candidates have never touched, and the demo is instantly understandable to any interviewer. It is also the natural home for the offline behaviour you already value on your own site.

**Technical core.** Yjs (or Automerge) documents as the source of truth; IndexedDB persistence; a small sync server (WebSocket) that only relays updates; deterministic conflict behaviour for concurrent edits; the settle-up algorithm (greedy debt simplification) with property-based tests; multi-currency with explicit rates and rounding rules, because "TND 33.333 split three ways" is where money apps break.

**Scope.** ~3 weeks. React + TypeScript + Vite PWA, Yjs, a 150-line Node relay, deployed on any free container host with a static front end.

**Signals.** Offline-first architecture, CRDT reasoning, algorithms with tests, PWA, product polish.

**Demo moment.** Two browser windows side by side, airplane mode on one, both editing, reconnect, identical state.

**Portfolio framing.** "Designed a local-first data model, then wrote the tests that prove convergence." Include the settle-up algorithm's test count and a note on the rounding policy.

---

## 2. `i18n-guard` — the CI gate for translation drift

**The product.** A CLI and GitHub Action that fails a pull request when translations and code disagree: missing keys, keys present in one locale only, unused keys, keys referenced in code that do not exist, hardcoded user-facing strings, plural forms that exist in English but not Arabic, and CSS that breaks right-to-left layout (physical `left`/`right` instead of logical properties).

**Why it stands out.** It is a real gap in the ecosystem, it is the tool **your own portfolio needs** — its locale parity test only compares top-level keys and skips `screenshots` — and it makes you a maintainer rather than a consumer. Tooling repositories age far better than apps: they keep getting stars and issues for years.

**Technical core.** TypeScript AST parsing for extractors (react-i18next, JSON, `.po`), a rules engine with per-rule severity, baseline files so existing drift does not block adoption, SARIF output so results appear in the GitHub code-scanning UI, and a PR comment that shows a diff. Dogfood it on this repository in CI on day one.

**Scope.** ~1.5–2 weeks. Node + TypeScript, no runtime dependency on React.

**Signals.** AST work, DX product sense, OSS maintenance, CI integration, i18n/RTL depth.

**Demo moment.** A PR that deletes one French key, and the bot comment naming the file and line.

**Portfolio framing.** Link the action run on this very repository — a tool validated on its author's own codebase is a much stronger claim than a demo.

---

## 3. `query-csv` — SQL in the browser over any file

**The product.** Drag a CSV or Parquet file into a page and query it with real SQL in the browser: schema inference with type detection, a results grid, chart building from the result, saved queries, and a shareable link that contains the query (never the data). No backend, no upload, no privacy caveat.

**Why it stands out.** It is a fast, visual demonstration of data fluency, and DuckDB-WASM plus a virtualised grid is genuinely current technology. It also gives you a public artifact in the analytics space that is **not** a copy of your employer's platform.

**Technical core.** DuckDB-WASM in a worker (keep the main thread free), streaming file reads so a 200 MB CSV does not die, type inference you can correct by hand, virtualised table rendering, query cancellation, and a URL-safe query format.

**Scope.** ~1.5 weeks. React + TypeScript + DuckDB-WASM + a chart library.

**Signals.** WASM, worker architecture, performance under real file sizes, data UX.

**Demo moment.** A 100 MB CSV queried and grouped in under a second, entirely offline, with the network tab showing zero requests.

**Portfolio framing.** State the file sizes and query times you measured, and what happens at the limit.

---

## 4. `i18n-playground` — an Arabic/French-first design system

**The product.** A small component library plus documentation site built for both directions from the start: logical CSS properties only, Arabic typography and line-height rules, numeral formatting choices (Western vs Arabic-Indic), calendar-aware date pickers, and a live toggle that flips a full example page between LTR and RTL without a reload.

**Why it stands out.** Almost no portfolio demonstrates right-to-left engineering. For any product team shipping in the Gulf, North Africa or a multilingual EU market, this is directly billable competence — and it grows naturally out of the bilingual work you already do.

**Technical core.** Tailwind or CSS custom properties with logical utilities, Arabic webfont subsetting and `font-feature-settings`, mirrored icon set, direction-aware animations, focus order tests, and Playwright snapshots of every component in both directions.

**Scope.** ~2 weeks. React + TypeScript, published as a package plus a docs site.

**Signals.** Design systems, a11y, i18n/RTL, visual regression testing, documentation craft.

**Demo moment.** The toggle in the docs header: the whole page mirrors, including charts and the date picker, with no layout break.

**Portfolio framing.** "Built for two writing directions instead of translating one" — that sentence is the differentiator.

---

## 5. `plantwatch` — one real sensor, end to end

**The product.** An ESP32 with a soil-moisture and temperature sensor, publishing over MQTT to a small ingest service, stored in ClickHouse, with a dashboard showing moisture history, watering events and alerts when a plant dries past a threshold. Real hardware, real telemetry, one plant on your desk.

**Why it stands out.** It is the only honest way to claim IoT without an NDA: a physical device, a real network, real failure modes (Wi-Fi drops, clock drift, duplicate messages). Recruiters remember the person with the sensor on their desk. It also differs clearly from the simulated fleet in the other file — that one is about scale, this one is about reality.

**Technical core.** Firmware with deep sleep and buffered retries, MQTT with QoS and a deduplication key, ingest with backpressure, ClickHouse schema with daily rollups and a retention policy, alerting with cooldown so one dry spell does not page you fifty times, and a Grafana or small React dashboard.

**Scope.** ~2 weeks plus ~40 € of hardware (ESP32, capacitive soil sensor, enclosure).

**Signals.** Embedded-adjacent work, message reliability, real-world data, alerting design.

**Demo moment.** A GIF of the watering can: moisture spikes, the dashboard reacts, and a dry-threshold alert arrives in the channel.

**Portfolio framing.** "One device, 30 days of uptime, 0 lost readings after a Wi-Fi outage" — reliability claims you can actually measure at home.

---

## 6. `apply-pipeline` — job applications with measured LLM extraction

**The product.** A private tool that ingests a job posting URL, extracts requirements into a structured record, scores them against a versioned skills profile derived from your portfolio data, drafts a tailored summary, and tracks every application through its stages. Everything it generates is reviewable and diffable before it is used.

**Why it stands out.** You are job hunting right now, so it is dogfooded with real usage you can report. Crucially, build it as **LLM engineering with evaluation**, not an API wrapper: a fixed eval set of 30 postings with hand-labelled requirements, a precision/recall number per prompt version, cost per posting, caching, and a hard budget cap. That combination is scarce in junior portfolios and directly matches what AI-adjacent teams hire for.

**Technical core.** Provider-agnostic client (cloud API plus a local Ollama path), structured output validation with Zod, prompt versioning with stored results, an eval harness run in CI against the fixture set, queue with retries and cost accounting, and a React review UI with diff against the base CV.

**Scope.** ~2 weeks. Full-stack TypeScript; keep it self-hosted and single-user.

**Signals.** LLM evaluation discipline, cost control, product sense, privacy-aware design.

**Demo moment.** A table of prompt versions with accuracy and cost per posting — proof you measure instead of vibing.

**Caution.** Keep private data out of the public repo: ship the fixtures and the harness, not your CV or real applications.

---

## 7. Quick wins — one weekend each

Small, evergreen repositories that keep the profile alive between bigger builds.

- **`period-ranges`** — fiscal quarters, ISO weeks, school years, DST-safe local-day ranges; 100% coverage plus property-based tests; published to npm with a real changelog and semver discipline. Small, but it proves library craft.
- **`a11y-budget`** — Playwright + axe across routes, baseline snapshot committed, fail only on new violations, PR comment with the diff, keyboard-only smoke flows. Your own site becomes the reference implementation.
- **`local-stack`** — a curated one-command development stack: Postgres, Redis, ClickHouse, RabbitMQ, Mailpit, Grafana, seeded fixtures, a Makefile and a health-check page. The kind of repository other developers star and clone; also the foundation for ideas 1 and 5.

---

## 8. Choosing

| Idea              | Effort             | Rarity of the signal    | Demo strength                    | Best for                            |
| ----------------- | ------------------ | ----------------------- | -------------------------------- | ----------------------------------- |
| `splitter`        | 3 weeks            | High (CRDT/local-first) | Very high                        | Full-stack / product engineer roles |
| `i18n-guard`      | 2 weeks            | High (tooling + RTL)    | Medium                           | Platform / DX / OSS credibility     |
| `query-csv`       | 1.5 weeks          | Medium-high (WASM)      | Very high                        | Data-adjacent front-end roles       |
| `i18n-playground` | 2 weeks            | Very high (RTL)         | High                             | EU / Gulf product teams             |
| `plantwatch`      | 2 weeks + hardware | High (real IoT)         | High in person, medium on GitHub | Embedded-adjacent backend roles     |
| `apply-pipeline`  | 2 weeks            | Medium-high (evals)     | Medium                           | AI-adjacent teams                   |
| Quick wins        | 2–3 days each      | Medium                  | Low                              | Keeping the profile active          |

**If you build only three:** `splitter` (proves you can design and finish), `i18n-guard` (proves you can own a tool and ship it to others), `period-ranges` (proves craft and follow-through). That is a coherent story — product, tooling, library — instead of four unrelated apps.

**If you want the fastest visible win:** `query-csv` first. The GIF is compelling and the scope is honest.

**If hardware appeals at all:** `plantwatch` first. It is the only idea here that produces something physical, and physical things get remembered.

---

## 9. Same bar for every repository

- Description and topics set; MIT licence; conventional commits; a CHANGELOG once published.
- README above the fold: the problem in two sentences, one screenshot or GIF, a run command, the deployed link, and an architecture sketch.
- A **Results** section with measured numbers and the method, and a **Limitations / next** section. The limitations section is what makes engineers believe the numbers.
- Tests you can run in one command, CI that runs them, and seeded data so a stranger sees something real in 60 seconds.
- One ADR per decision you would defend in an interview.

## 10. Adding them to the portfolio

The insertion path has two known blockers, documented in `docs/project-ideas.md` §5: `Work.tsx` has no filter chip for `"other"` even though the locale string exists, and the default filter is `"professional"`, so a personal project is invisible on first load. Fix those before the first project ships, then write full case studies in both locales (`summary`, `story`, `quickStats`, `achievements`, `technologies`, real screenshots) and link a note to the strongest one via `projectId`. Run `graphify update` afterwards.

## 11. Boundaries

- No employer schemas, client names, internal URLs or real device data — ever.
- Do not present a project as "production" unless it has users; describe it as built, deployed and measured.
- Pick three and finish them. Five half-built repositories read as a hobby; three finished ones read as an engineer.
