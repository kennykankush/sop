# <project-name>: rules for coding agents

Read this before changing anything. Keep this file under 80 lines; project architecture details live in code, and workflow rituals live on demand in `sop/`.

## Code-Wins Clause (Law #1)

When documentation (including this file) and existing working code disagree, **follow the code**, and list every inconsistency in your final reply. Never rewrite working code to match a stale doc.

## What this repo is

<2-3 sentences: product purpose, primary stack, monorepo/folder map.>

| Path | What it holds |
|---|---|
| `<path>` | `<role>` |

## Canonical commands

| Command | What it does |
|---|---|
| `<install>` | Install dependencies |
| `<dev>` | Run local dev server |
| `<verify>` | **Single verification gate** (lint + typecheck + tests + build) — must exit `0` before PR |

## Standing boundaries

- **Git:** branch off `main`, open a PR; never push to `main`, never force-push, never use `--no-verify`.
- **Dependencies:** ask before adding a new package; prefer what is already installed.
- **Secrets & PII:** never commit `.env*` or keys; never log or send user PII to external tools or models.
- **Production & spend:** never mutate hosted databases/services, deploy, or cross spend caps without explicit human approval.

## On-demand SOPs (read ONLY when entering that workflow)

- Starting / branching / worktrees / handing over -> `sop/branching-and-merging.md`
- Committing & pushing checkpoints -> `sop/commit-discipline.md`
- Testing, reviewing, or adding guardrails -> `sop/verification-and-review.md`
- Long sessions, context hygiene, or spawning workers -> `sop/context-and-sessions.md`
- Paid runs, deploys, external egress, or `/goal` loops -> `sop/authorization-and-spend.md`
- Multi-session logs & decision records -> `sop/engineering-journal.md`
- Retiring worktrees or disk cleanup -> `sop/engineering-cleanup.md`
