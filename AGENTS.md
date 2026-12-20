# sedekahrombongan.id — Guide for ChatGPT and project contributors

## When the owner shares notes

1. Read the request, then check `STATUS.md`, `TASKS.md` and the relevant files below when available. An empty file means the topic is open. If working from uploaded files, identify any missing context that affects the edit.
2. Match each point to one destination. Preserve the owner's wording where it defines a constraint, existing IDs and accepted decisions. Link to the original entry when another document needs it.
3. Ask a focused question if a gap changes scope or conflicts with an accepted decision. Label suggestions as **Proposal** and unresolved points as **Open question**. Record approval only when the owner confirms it. Keep unrelated placeholders empty.
4. Reply in casual Indonesian and write project documentation in English unless the owner requests otherwise. Exclude secrets and personal records. When file access is unavailable, return paste-ready Markdown under each exact target path and identify the section to insert or replace.
5. Report which files changed, which checks ran and what still needs an answer. Distinguish a draft in chat from a saved edit.

## Where to write

| File | What belongs here | When to update |
| --- | --- | --- |
| `AGENTS.md` | Project working rules and this guide | When the owner changes how contributors should work |
| `README.md` | Project purpose, prerequisites, setup, run and test commands | When onboarding changes. Verify commands against the project first |
| `PRD.md` | Audience, problem, goals, exclusions, user journeys and numbered requirements | When defining behavior. Give each required outcome a testable acceptance criterion |
| `design/brief.md` | Page purpose, audience, content, brand constraints, available assets and candidate references | Before proposing a visual direction |
| `DESIGN.md` | Chosen direction, layout, typography, colors, components, states, accessibility and responsive rules | Record the owner's choice with date and links to supporting references |
| `DECISIONS.md` | Decision ID, date, choice, reason, trade-off and link to any full record | When a decision is accepted or superseded |
| `TASKS.md` | Sole active task list. Include ID, one primary requirement, dependencies, allowed paths and a runnable completion check | When breaking accepted requirements into work or changing progress |
| `STATUS.md` | Now, next, blockers and standing rules | At handoff or a milestone. Link to task IDs and evidence |
| `ARCHITECTURE.md` | Implemented components, data flow, integrations, deployment and trust boundaries | Verify against code and configuration when the system changes |
| `CODEMAP.md` | Actual code paths, entry points, responsibilities and key constraints | When code appears, moves or changes responsibility |
| `BUILD-LOG.md` | Dated task ID, change, check performed, result and evidence | After implementation or verification. Record skipped checks explicitly |
| `OBSERVABILITY.md` | Health signals, logs, redaction, alert thresholds and response steps | When defining or verifying runtime monitoring |
| `RELEASE.md` | Release scope, prerequisites, verification, rollback steps and observed outcomes | During release planning and after each confirmed operation |

## Supporting material

| Folder | What to store |
| --- | --- |
| `design/refs/` | Benchmark evidence by source. Record URL or supplied asset, capture date, viewport, observed pattern and why it matters to this audience |
| `design/compare/` | Dated comparisons of the rendered project with a reference. Include narrow and wide captures, differences, intentional deviations and follow-up actions |
| `docs/visual/` | Project wireframes, mockups and screen states linked from the brief or design document |
| `docs/architecture/` | System, sequence, data flow and entity diagrams linked from the architecture document |
| `docs/adr/` | One ADR-NNNN-<slug>.md per costly-to-reverse decision. Index the same ID in the decision register |
| `docs/archive/` | Completed tasks and historical snapshots. Preserve IDs and link back from the active document |

## Example routing

If the owner likes the navigation on a reference site, add the URL and the reason to the brief. After inspecting the site, store observations in the reference folder. When the owner selects a direction, record the navigation behavior and responsive rules in the design document. Once a working screen exists, compare it at both widths and link the results.

If the owner asks to start a blank PRD, first establish who will use the product, what they need to accomplish and what falls outside the first release. Draft the confirmed scope and list open questions. Derive tasks from accepted requirements.
