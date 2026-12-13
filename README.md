# Dashboard OpenClaw

The workspace of my OpenClaw assistant, in which a team of AI coding agents planned and built the core logic of a cockpit for tracking agent-run software projects.

**Status:** prototype, built from 20 February to 6 March 2026 and not maintained since. 74 of the 144 planned stories are done. The logic is implemented and tested, but there is no running dashboard: no server, no web interface, no database.

![Test page of the gate priority module](docs/screenshot.png)

*Test page for one module (`aqcd-gate-priority-actions.js`) run on sample data, captured by Playwright during the UX audit of story S052. The labels are in French.*

## What it does

The code is a JavaScript library in `projects/dashboard-openclaw/app/src`: 60 modules, plus `core.js` and `index.js`. Each module takes plain data and returns a structured result: a `reasonCode`, a readable reason, diagnostics and, in most modules, an `allowed` flag and corrective actions.

- **Phase pipeline (10 modules):** a 23-step state machine (H01 to H23), transition rules, prerequisites, SLA and progression alerts, overrides with a named approver, a dependency matrix, transition history, a decision journal and a runner for the phase guard scripts.
- **Artifact explorer (12):** reads Markdown and YAML files from allowed folders, checks their metadata, extracts sections and tables, runs full-text search with filters, diffs versions, builds an evidence graph and reports stale or broken files.
- **Gate center (12):** PASS / CONCERNS / FAIL verdicts, a combined technical and UX gate, a guard that blocks "done" when a sub-gate fails, evidence checks, policy versions, pre-submit simulation, trends and report export.
- **Command safety (1):** decides whether a command request is allowed: allowlist, dry run by default for writes, confirmation by two different people, role checks, signed project context, tamper detection on the command journal, timeout, retry and idempotency rules, capacity limits and a kill switch. It does not run the commands itself.
- **AQCD scoring (11):** an explainable score over Autonomy, Quality, Cost and Design, with snapshots, readiness rules, top actions per gate, a risk register, a risk heatmap, cost per validated decision and a sponsor view.
- **UX contracts (12):** checks for the four widget states (empty, loading, error, success), keyboard focus, WCAG 2.2 AA contrast, responsive layouts, UX debt, glossary, design tokens, microcopy, reduced motion and UX regressions.
- **Role views (2):** a dashboard and a prioritized action queue for each role (PM, architect, test, UX QA, sponsor).

## How it is built

- Plain JavaScript (ES modules) on Node.js. No runtime dependencies. The only dev dependencies are Vitest (with its V8 coverage plugin) and Playwright.
- Side effects are passed in as options (`documentReader`, `execRunner`, `nowMs`), so modules can be tested without real files, shell commands or clock.
- All 60 modules have unit tests, 59 have edge-case tests, and 56 have a Playwright test that loads a small HTML demo page and walks through the four states (55 of them also check the layout at mobile, tablet and desktop widths).
- Size: about 44,600 lines of source and 69,400 lines of tests (179 test files).
- `lint` and `typecheck` are small custom scripts (trailing spaces, TODO markers, `node --check`). `build` copies `src/` to `dist/`.

Last recorded gate run (5 March 2026, story S074, log in `_bmad-output/implementation-artifacts/handoffs/S074-tech-gates.log`):

| Check | Result |
| --- | --- |
| Vitest, unit and edge tests | 1,136 passed |
| Playwright, Chromium | 121 passed |
| Coverage | 95.2% of lines, 85.1% of branches (threshold 85%) |
| `npm audit` | 0 vulnerabilities |

## How it was built

The project was built by a team of AI coding agents following the BMAD method. I set up the pipeline on my OpenClaw server, wrote the product brief and steered the run; the agents wrote the code, the tests and the documents.

- The repository root is the workspace of an OpenClaw assistant named Jarvis. `AGENTS.md`, `SOUL.md` and `IDENTITY.md` are the files it reads to know its rules, persona and name.
- The pipeline used 11 persistent agents (brainstorming coach, analyst, PM, UX designer, architect, scrum master, developer, test architect, reviewer, UX QA auditor, tech writer) and 12 on-demand workers. The setup script creates the agents with the `openai-codex/gpt-5.3-codex` model.
- Work followed 23 steps (H01 to H23) and five gates (G1 to G5): research, product brief, PRD, UX spec, architecture and epics, then one loop per story: story pack, development, UX audit, tests, review, summary.
- A story could be marked done only after the technical gate (lint, syntax check, unit, edge and e2e tests, coverage, `npm audit`, build) and the UX gate had passed. A script then committed the work.
- Output: 12 epics and 144 stories specified, 74 stories done, 74 UX audits, 74 reviews, 6 epic retrospectives and 355 handoff notes between agents.

## Run it

Requires Node.js 20.19+ or 22.12+ (needed by Vite 7, pulled in by Vitest).

```bash
git clone https://github.com/XdreaMs404/Dashboard-OpenClaw.git
cd Dashboard-OpenClaw/projects/dashboard-openclaw/app
npm ci
npm test                          # unit and edge tests (Vitest)
npm run test:coverage             # same tests with coverage, fails under 85%
npx playwright install chromium   # once, for the browser tests
npm run test:e2e                  # Playwright tests
npm run lint && npm run typecheck && npm run build
```

The gate and orchestration scripts in `bmad-total/scripts` and `projects/dashboard-openclaw/scripts` use the paths of the original server (`/root/.openclaw/workspace`). They do not run as is on another machine.

## Repository layout

```text
.
├── AGENTS.md, SOUL.md, IDENTITY.md   OpenClaw assistant files: rules, persona, name
├── TOOLS.md, HEARTBEAT.md            OpenClaw notes and periodic tasks (not filled in)
├── docs/screenshot.png               image used in this README
├── bmad-total/                       the BMAD kit the project was cloned from
│   ├── scripts/                      gate, story and orchestration scripts
│   ├── runtime/worker-prompts/       prompts for the on-demand workers
│   └── app/                          minimal sample app used to start the test stack
└── projects/dashboard-openclaw/
    ├── app/                          the code: src/ (60 modules), tests/, scripts/
    ├── _bmad-output/
    │   ├── planning-artifacts/       research, brief, PRD, UX spec, architecture, epics
    │   └── implementation-artifacts/ stories, handoffs, reviews, UX audits, retros
    ├── scripts/                      project copy of the gate and orchestration scripts
    ├── config/                       AQCD weights and gate thresholds
    ├── runtime/                      agent registry, worker prompts, story checkpoints
    └── logs/                         post-mortem of the 22-23 February 2026 incidents
```

## Limits and next steps

- There is no product to open yet. The architecture document plans services on PostgreSQL and Redis; none of them exist. The demo pages live inside the Playwright tests and use sample data.
- 70 stories are still in the backlog: the rest of epic 7 (notifications, collaboration) and epics 8 to 12 (multi-project, integrations and exports, API and performance, security and operations, rollout).
- The automated quality loop had gaps. 33 of the 74 reviews were approved by a scripted fallback after the reviewer agent timed out. The UX gate checked that screenshot files existed, not what they showed: story S060 has 1x1 pixel placeholders, and S069, S070, S071, S073 and S074 share the same capture. The pipeline's own AQCD scorecard was never fed with real data (all scores at 0).
- Two guard scripts that `phase-guards-orchestrator.js` calls by default are not in the repository.
- Most planning documents, stories and demo pages are in French, and part of the planning text is generic template output.

Possible next steps: a static demo page for the 40 source files that use no Node.js built-in module, feeding the artifact and gate modules with this repository's own `_bmad-output` folder, and a human review step in place of the timeout fallback.
