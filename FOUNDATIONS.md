# Foundations — Structural Twins, Anti-Isomorphisms & Empirical Evidence

*Reference essay for humans and architects. Do **not** autoload this file into every coding agent turn.*

Agentic engineering breaks down when treated purely as "prompting". A repository operated by humans and AI agents has the exact physics of a high-velocity socio-technical organization: **mortal workers** (context windows compact and rot), **principal-agent misalignment** (models optimize local task completion over global safety), **shared mutable infrastructure** (repos, databases, budgets, credentials), and **custody across shifts**.

Rather than inventing rules from intuition, this manual derives its invariants from two mature domains that paid for their failure laws in blood — cross-checked against 2025–2026 empirical agent research.

---

## 1. Primary Structural Twin: The Constitutional Naval Watch & Reactor Crew

A modern multi-agent coding rig shares its causal structure with a naval bridge/engineering watch running under strict safety interlocks and constitutional rules of engagement:

| Agent Engineering Element | Naval Watch Twin | Failure Law Inherited |
|---|---|---|
| Human principal / founder | Captain / Sovereign | Mission intent is delegated; launch keys, spend, and irreversible orders never are. |
| Root `AGENTS.md` / `CREED.md` | Standing Orders | Short, unambiguous, pocket-sized; contradictory standing orders sink ships. |
| `sop/*.md` | Casualty & Watch Manuals | Pulled off the rack at the exact transition (watch relief, fuel transfer, purge) — never recited from memory. |
| Linters, typechecks, RLS, Git hooks | Physical Interlocks & Reactor Scrams | Hard boundaries are steel, never willpower. |
| Agent session | Watch-Stander | Fatigue degrades judgment; relieve the watch before errors compound. |
| `git worktree` + branch | Watertight Compartment | Contains flooding — unless shared pipes (ports, DBs, caches) cross bulkheads unsealed. |
| Journal + `HANDOVERS.md` | Deck Log & Watch-Relief Brief | Written in ink; incoming watch reads state before touching controls. |
| Independent Reviewer / CI | Separate Quality Inspector | The crew that made the weld never signs the hull certificate. |
| Spend cap & escalation fence | Rules of Engagement / Bingo Fuel | A standing patrol order never authorizes crossing fuel or engagement limits. |

## 2. Cross-Twin Rhyme: The Monastic Scriptorium & Living Canon

Monasteries solved a different half of the same problem: preserving exact institutional truth across centuries of mortal, fallible scribes copying manuscripts.

| Agent Engineering Element | Scriptorium Twin | Failure Law Inherited |
|---|---|---|
| Short Creed | Pocket Canon | A creed too long to recite ceases to govern behavior. |
| Transition Checklists | Liturgy | Reliability comes from rituals tied to state changes, not relying on virtue. |
| `Last verified` Reference vs. Append-Only Log | Living Doctrine vs. Chronicles | Doctrine is revised against truth; chronicles record failures honestly in ink. |
| `## Why` scar section in every SOP | Martyrology / Parables | Rules without remembered scars get deleted by the next generation; rules with scars endure. |
| Doc-Gardening / Pruning | Reformation | Unpruned apocrypha eventually contradicts and suffocates the canon. |

### Where Both Unrelated Twins Rhyme (Near-Certain Ground Truth)
1. **Unmeasured assertions rot the system** (Reactor "measure, don't assert" ≡ Scriptorium "ink, never white-out").
2. **Shift handover is the highest-mortality moment** (Watch relief ≡ Mortal scribe succession).
3. **Hard boundaries must be steel, not sermons** (Interlocks ≡ Structural gates over prose).
4. **Execution must be separated from certification** (Builder ≠ Inspector ≡ Standing Orders ≠ Launch Keys).

---

## 3. Anti-Isomorphisms (Where the Twins LIE — Do Not Copy)

Analogy cultism is as dangerous as having no discipline. Explicitly reject these donor constraints that come only from physical scarcity:

1. **Reject Nuclear Zero-Experimentation Bureaucracy on Local Work:** Submarines ban trial-and-error because one bad weld kills the crew. In software, local branches, sandboxes, and disposable tests are cheap and reversible. Keep strict gates on *irreversible/external* boundaries (production, billing, PII, unique deletions) and stay fast and autonomous inside local reversible worktrees.
2. **Invert Monastic Reverence for Old Texts:** Monasteries privilege ancient scrolls over fresh observation. In codebases, **stale documentation actively poisons coding agents**. Live code and deterministic test exits ALWAYS outrank old Markdown (`Code-Wins Clause`).
3. **Reject Human Single-Body Scarcity:** Watch-standers cannot clone themselves. Agents can run in parallel across worktrees — *provided* shared pipes (dev ports, local databases, lockfiles, and merges) are isolated or serialized.

---

## 4. Empirical Research & Practitioner Receipts (2025–2026)

Every major rule in `sop/` is anchored to measured evidence, not folklore:

- **Context Bloat Hurts (`ETH Zurich, arXiv:2602.11988`, Feb 2026):** Default and LLM-auto-generated `AGENTS.md` files failed to improve SWE-bench success rates (dropping success ~3% when auto-generated) while **increasing inference costs by >20%** via over-exploration. *Result:* Keep root `AGENTS.md` under ~60–100 lines and load `sop/*.md` strictly on demand.
- **Non-Functional Rules Are Starved (`Queen's / NAIST, arXiv:2509.14744`):** Across thousands of repos, developers documented functional workflows (~75.9% tests, ~70.8% implementation) while leaving **security (14.8%)** and **performance (14.5%)** vastly underspecified. *Result:* Dedicated SOPs for authorization/PII, verification, and mechanical hooks.
- **Policy Wording Matters (`Tsuchida et al., NAIST`, Nov 2026):** Coding agents obey **prescriptive + explanatory** rules ("Do X because Y") significantly more reliably than **conditional** rules ("If X, do Y"). *Result:* Every SOP uses direct prescriptive rules plus a concrete `## Why` section.
- **Stale Docs Poison Agents (2026 Practitioner Benchmark):** When `AGENTS.md` contradicted working code, Claude Code followed the stale doc in **79/80** runs and Codex rewrote working code in ~1/4 runs. Adding the **Code-Wins Clause** moved both from **4% → 91%** code fidelity. *Result:* Law #1 in `CREED.md` + `Last verified` stamps on all reference docs.
- **Tight Harness Beats Bigger Model (2026 Design-System Eval):** Generated source docs + deterministic checkers lifted a smaller model (Haiku) from **26/40 → 36/40**, outperforming a frontier model with no harness (**32/40**). *Result:* Law #2 (`Exit codes outrank paragraphs`) + silent-when-green hooks.
- **Silent `CLAUDE.md` Shadowing Trap (2026):** Adding `CLAUDE.md` or `CLAUDE.local.md` causes Claude Code to stop loading root `AGENTS.md` unless `CLAUDE.md` imports `@AGENTS.md` or config enables both. *Result:* [templates/CLAUDE.repo.md](templates/CLAUDE.repo.md) is a 3-line `@AGENTS.md` shim.
- **Worktrees Do Not Isolate Shared Pipes (2026 Multi-Agent Field Notes):** Worktrees prevent file collisions but share localhost ports, dev databases, Docker/Colima VMs, and semantic contracts across concurrent branches. *Result:* Explicit shared-pipe and serialized merge-queue rules in [sop/branching-and-merging.md](sop/branching-and-merging.md).
