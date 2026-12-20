# Code map

2026-12-20 · Baseline inventory, not a hypothetical implementation map.

## Observed repository

Baseline commit: [5b38b1f](https://github.com/ongkipro/sedekahrombongan.id/commit/5b38b1f1487846b4020d6ba570d2800982a49a12). Recursive Git tree inspected. The repository initially consisted of AGENTS.md and twelve empty Markdown files.

| Actual path | Responsibility |
|---|---|
| AGENTS.md | Owner-prepared contributor guide; unchanged |
| README.md | Project entrypoint and onboarding |
| PRD.md | Product requirements and acceptance criteria |
| ARCHITECTURE.md | Current-state note and proposed system/data boundaries |
| DESIGN.md | Candidate design rules |
| design/brief.md | Visual brief, reference observations and screen list |
| DECISIONS.md | Confirmed choices, proposed decisions, open questions |
| TASKS.md | Active task list and gates |
| STATUS.md | Handoff and readiness |
| BUILD-LOG.md | Evidence, checks, skipped checks |
| OBSERVABILITY.md | Proposed operational instrumentation |
| RELEASE.md | Planned release/rollback gates |

No application directories, package files, lockfiles, tests, API routes, migrations, deployment manifests, scripts, generated assets or runtime configuration were observed. No executable entrypoints or concrete dependencies can be asserted. The architecture's proposed modules are not actual source paths.

## Future mapping rules

After stack/scaffold approval, record actual frontend routes, backend entrypoints, domain modules, schema/migrations, scripts, worker jobs, provider adapters, tests and infrastructure paths. Include owner, public/private boundary, module dependencies and requirement IDs. Confirm paths with Git tree and code/config inspection; never invent paths.

Keep this file synchronized when real code moves. Do not create speculative directories simply to match a planning diagram. Existing supporting folders are governed by AGENTS.md.
