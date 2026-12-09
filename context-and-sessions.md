# SOP: context hygiene, session lifecycle and worker management

How to reference this: tell the agent `"follow sop/context-and-sessions.md"`.
Governs instruction-file budgets, fighting context rot, multi-tool compatibility, and spawning/retiring temporary workers cleanly.

## 1. Treat context as RAM, not a diary

- **Root `AGENTS.md` ceiling:** keep every repo's root `AGENTS.md` under **~60–100 lines**. It is a pocket routing map (stack, single verify command, Code-Wins Clause, stop conditions, pointers to `sop/*.md`), never an encyclopedia.
- **Load SOPs on demand:** never paste all SOP files into system prompts or root `AGENTS.md`. Read the specific `sop/<topic>.md` only when entering that workflow.
- **Avoid the `CLAUDE.md` silent shadowing trap:** if a repo uses root `AGENTS.md` and you add a `CLAUDE.md` or `CLAUDE.local.md`, Claude Code may silently ignore `AGENTS.md`. Always start `CLAUDE.md` with `@AGENTS.md` (see `templates/CLAUDE.repo.md`) so every tool reads one source of truth.
- **One bounded task per fresh shift:** reasoning quality degrades as context fills past ~40–50% or accumulates noisy debug logs ("context rot"). When a milestone lands and is committed, compact or start a fresh session instead of dragging stale logs into the next feature.
- **Persist durable truth before closing a session:** before compacting or ending a long shift, freeze decisions, falsifications, and exact file anchors into the repo (`docs/`, journal, or an untracked `immortalise/` baton) so nothing lives only in ephemeral chat history.

## 2. Prescriptive wording and doc-gardening

- **Write rules prescriptively with `## Why`:** prefer *"Do X because Y"* over vague conditionals (*"If X, consider Y"*). Delete any rule that has been superseded by a linter, test, or hook.
- **Prune stale docs ruthlessly:** incomplete documentation is safer than wrong documentation. When a change makes a reference doc stale, either update the doc with a fresh `Last verified:` stamp in the same PR or delete the obsolete section.

## 3. Spawning and retiring task-scoped workers

When running multiple agent sessions or subagents on a project:

- **Name every worker for its task, never generically** (e.g. `schema-migration-builder`, `auth-security-reviewer`). Never run two unlabeled or identically named workers on the same repo.
- **Give every worker a tight written brief:** exact scope/files owned, branch & worktree path, non-goals, verify command, and what "done" looks like.
- **Retire workers cleanly when their agenda ends:**
  1. Collect a closing note (what landed, commit SHA, exact verification status, open blockers).
  2. Confirm zero active background jobs, zero held locks, and a clean pushed worktree.
  3. Close the worker session and follow `sop/engineering-cleanup.md` before removing its worktree.
- **Shared machine load guard:** never launch two heavy full-suite browser/E2E or production build jobs on the same laptop simultaneously; serialize heavy runs so test flakiness and OOM kills do not poison results.

## Why

Empirical studies (`ETH Zurich, arXiv:2602.11988`) demonstrated that bloated or auto-generated instruction files reduce task success and raise inference costs by >20%, while stale docs caused frontier models to overwrite working code in up to 79 of 80 runs. Treating context as finite RAM, using a thin `@AGENTS.md` index, and retiring task-scoped workers cleanly keeps both quality and token efficiency high.
