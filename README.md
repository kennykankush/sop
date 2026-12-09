# sop — Agentic Engineering Culture & Standard Operating Procedures

A centralized, tool-agnostic operating manual for repositories built by humans and coding agents together (Claude Code, Codex, Antigravity, Cursor, Gemini CLI, and future harnesses).

Agentic software engineering is not prompt tricks. It is **constitutional governance** (separation of powers and clear authority), **high-reliability systems engineering** (interlocks, blast-radius isolation, measured truth), **shift management** (clean handovers across mortal context windows), and **living culture** (short creed, on-demand rituals, and scars preserved so the same mistake never happens twice).

## Architecture: Short Creed, On-Demand Liturgy, Steel Interlocks

Empirical research shows that bloated root instruction files hurt task success and inflate token spend by >20% (`ETH Zurich, arXiv:2602.11988`), while stale docs actively trick agents into breaking working code. This repository is structured accordingly:

| Layer | File | When Loaded | Role |
|---|---|---|---|
| **Constitution** | [CREED.md](CREED.md) | Always (summarized into repo `AGENTS.md`, <60 lines) | The 10 non-negotiable laws, Code-Wins Clause, and enforcement hierarchy |
| **Foundations** | [FOUNDATIONS.md](FOUNDATIONS.md) | Humans & architects (never autoloaded) | The structural twins (Naval Watch × Monastic Scriptorium), Anti-Isomorphisms, and live research receipts |
| **SOP Rituals** | Root `*.md` (becomes `sop/*.md` when mounted) | **On demand** at the exact transition point | Short, prescriptive procedures + `## Why` scars |
| **Templates** | [templates/](templates/) | Copy on repo bootstrap | Drop-in `AGENTS.md`, `@AGENTS.md` Claude shim, `HANDOVERS.md`, epic tracker |
| **Interlocks** | [hooks/](hooks/) | Installed via `git config core.hooksPath` | Deterministic steel guards (commit trailer enforcement, large-file & secret blocks) |

## SOP Index

When mounted at `<project>/sop/`, reference a procedure at the start of the work it governs (`"follow sop/<name>.md"`):

| SOP | Governs | Trigger Moment |
|---|---|---|
| [authorization-and-spend.md](authorization-and-spend.md) | Authority, spend caps, external egress, irreversible actions | Any `/goal`, paid API run, deploy, publish, or PII boundary |
| [branching-and-merging.md](branching-and-merging.md) | Trunk-based dev, worktrees, shared-pipe isolation, agent handovers | Starting work, parallelizing agents, handing over, or merging |
| [commit-discipline.md](commit-discipline.md) | Checkpointing, atomic commits, push cadence | Every coding/build task |
| [verification-and-review.md](verification-and-review.md) | Exit codes > prose, Builder ≠ Reviewer, Fixture Honesty, Rule of One Mistake | Every PR, bugfix, test run, or review |
| [context-and-sessions.md](context-and-sessions.md) | Context as RAM, defeating Context Rot, worker lifecycle, doc-gardening | Long sessions, multi-agent spawns, rule updates |
| [engineering-journal.md](engineering-journal.md) | Reference Pages (`Last verified`) vs Append-Only Records, signed logs | Multi-session features, experiments, architectural decisions |
| [engineering-cleanup.md](engineering-cleanup.md) | 4-Bucket Placement (`<2 MiB` Git), 5-Point Worktree Gate, safe pruning | Retiring worktrees or reclaiming disk space |

## Mounting Into Any Project Repository

Pick one pattern depending on whether collaborators should inherit the exact pinned commit automatically:

1. **Git Submodule (recommended for pinned, shared culture across repos):**
   ```bash
   git submodule add https://github.com/kennykankush/sop.git sop
   git commit -m "chore: mount shared agent engineering sop"
   # Later, pull updates intentionally:
   git submodule update --remote sop
   ```
   *(Collaborators clone with `git clone --recurse-submodules` or run `git submodule update --init`.)*

2. **Git Subtree (zero submodule friction for teammates & CI; lives as normal files):**
   ```bash
   git subtree add --prefix=sop https://github.com/kennykankush/sop.git main --squash
   # Later, pull updates:
   git subtree pull --prefix=sop https://github.com/kennykankush/sop.git main --squash
   ```

3. **Thin Bootstrap (point repo `AGENTS.md` at `sop/`):**
   Copy [templates/AGENTS.repo.md](templates/AGENTS.repo.md) and [templates/CLAUDE.repo.md](templates/CLAUDE.repo.md) into the project root, fill in the project's single verify command, and optionally install [hooks/](hooks/).

## License & Portability

Every file here is project-agnostic, free of company/client specifics, and designed for solo builders, small founding teams, and multi-agent engineering rigs alike.
