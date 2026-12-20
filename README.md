# Sedekah Rombongan — Digital Philanthropy Platform

**Product:** sedekahrombongan.id  
**Status:** documentation / discovery baseline as of 2026-12-20; no application code yet.

An Islamic-first, inclusive giving platform. The owner selected Amalsholeh's product direction and Kitabisa's operational depth as benchmarks. SR will use its own brand identity and original UX. The intended ecosystem includes public donations, authorized partners, fundraiser networks, verified campaigns, accountable distribution and financial reporting. This repository contains planning documents, not a live donation service or evidence of regulatory authorization.

## Start here

| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Contributor and AI-agent working guide |
| [PRD.md](PRD.md) | Product, users, benchmarks, FR-01–20 and acceptance criteria |
| [design/brief.md](design/brief.md) | Brand constraints, candidate references and screen inventory |
| [DESIGN.md](DESIGN.md) | Candidate UI/UX rules and design system |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Baseline facts and proposed architecture, data/transaction flow |
| [DECISIONS.md](DECISIONS.md) | Confirmed choices, proposals and questions |
| [TASKS.md](TASKS.md) | Sole active discovery/development task list |
| [STATUS.md](STATUS.md) | Current phase, next action and blockers |
| [CODEMAP.md](CODEMAP.md) | Actual repository paths and constraints |
| [OBSERVABILITY.md](OBSERVABILITY.md) | Proposed health, reliability and monitoring design |
| [RELEASE.md](RELEASE.md) | Release gates and rollback criteria |
| [BUILD-LOG.md](BUILD-LOG.md) | Dated evidence of work and checks |

## Onboarding

Read AGENTS.md, STATUS.md, TASKS.md, PRD.md and DECISIONS.md before touching any code or document. Choose a task with resolved dependencies, verify the scope and allowed paths, link evidence, and distinguish proposal from accepted decision.

There is no framework, package manifest, database, environment file, application entrypoint or CI configuration in the initial repository. Therefore there are no verified install, run, build or test commands; do not invent them. Once a scaffold is approved and exists, record exact tested prerequisites and commands here and update CODEMAP.md.

## Safety and scope

This is a public repository. Never commit provider secrets, personal identifiers, donor records, KYC/medical documents or private agreements. Use synthetic examples. No public fundraising, payment production credentials, real fund movement, sensitive data collection or claims of official affiliation until the launch gates in RELEASE.md and DECISIONS.md are satisfied.

All implementation work must pass requirement-level acceptance criteria and explicit verification; a filled document does not equal a completed application.

## Deep-audit companion contracts (v0.2)

- [Competitive evidence](design/refs/competitive-evidence.md) — 22 grouped public references, observation and coverage gaps.
- [Workflow/state contracts](docs/architecture/workflow-state-contracts.md) — 20 workflows and 20 failure scenarios.
- [Financial contract](docs/architecture/financial-contract.md) — 15 invariants and 20 accounting test vectors.
- [Authorization contract](docs/architecture/authorization-contract.md) — role/action matrix, data classes and 12 negative checks.

PRD preserves original FR-01–20 and adds 100 capability-level requirements with specific rule and acceptance scenario; proposals must be reviewed prior to implementation. See updated STATUS.md and OPEN questions in DECISIONS.md. No runtime exists.
