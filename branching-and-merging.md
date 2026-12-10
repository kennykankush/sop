# SOP: branching, worktrees, merging and agent handovers

How to reference this: tell the agent `"follow sop/branching-and-merging.md"`.
Governs branches, parallel `git worktree` isolation, merges, releases, and shift handovers across humans and agents.

## The model: Lean Trunk-Based Development

- **`main`** = the single active trunk and release line. Protected: **no direct pushes, PR-only**, merged by a human (or by an agent under explicit session delegation per `sop/authorization-and-spend.md`). Every commit on `main` must pass the repo's full verification command.
- **Short-lived work branches** = branched fresh from the current tip of `main` for one bounded task (`feat/<short-name>`, `fix/<short-name>`, `goal/<short-name>`, `docs/<short-name>`, `hotfix/<short-name>`).
- **Releases are immutable tags**, not long-lived drift branches (`v1.0.0`, `v1.1.0`, `v1.1.1`). Use feature flags on `main` rather than keeping side branches alive for weeks.
- **Never name branches after agents or models** (no `claude/*`, `codex/*`, `opus/*`). Name the branch for the **work**; track **who** did the work via commit trailers and the custody ledger below.

## The collision rule

- **Sequential handover (Agent A stops, Agent B takes over): stay on the SAME branch.** Never fork a branch just because the model or harness changed.
- **Parallel work (two agents or competing approaches at once): separate branches AND separate `git worktree` directories.** Two agents editing the same checkout directory corrupt each other's files, watchers, and staging area.

## Multi-agent worktree hygiene (and shared-pipe rules)

1. **Always branch from current `main`:** never stack an unrelated epic onto an old unmerged feature branch.
2. **Isolate files in a sibling worktree directory:**
   ```bash
   git worktree add ../<repo>-worktrees/<slug> -b feat/<slug> main
   ```
   Reuse global package stores (e.g. `pnpm` store) or APFS clones (`cp -cR`) when lockfiles match instead of duplicating gigabytes blindly.
3. **Isolate shared pipes (worktrees do NOT isolate these):**
   - **Ports:** assign distinct local ports per active worktree (`PORT=3001`, `3002`, ...) so dev servers never collide on `:3000`.
   - **Local databases & Docker VMs:** never run destructive `db reset` or container wipes from one worktree while another worktree or project uses the same local DB instance.
   - **Shared contracts & lockfiles:** only one active branch at a time should refactor shared database schemas, core type packages, or lockfiles — or serialize those PRs first.
4. **Serialize merges through a queue:** two branches that are both green in isolation can break `main` when merged together (for example, one renames a field the other calls). Rebase or merge latest `main` and re-run the verify command before final PR merge.
5. **Retire worktrees safely on merge:** once merged and pushed, pass all 5 gates in `sop/engineering-cleanup.md` before removing the worktree.

## Merging and code review

- Merge PRs with a visible **merge commit** (`--no-ff` or standard GitHub merge commit) or the repo's explicit merge policy; never force-push shared branches or rewrite shared history.
- **Humans own `main`:** by default, an agent opens a PR, addresses review feedback, and confirms CI is green while a human approves and merges. If the principal **explicitly delegates merging** for the current session or `/goal` run (e.g. *"merge all the way"* or *"merge once checks pass"*), the agent may merge each PR once all checks and independent review (0 P0 / 0 P1) pass — **except for very high-stakes irreversible merges**, which always stop for explicit human sign-off (see `sop/authorization-and-spend.md`).
- **An AI reviewing an AI is a check, not accountability.** Treat automated reviews as defect-finding passes; inspect real verification evidence (test output, diffs, live checks) before merging.

## Three-layer agent handovers and signatures

When work passes between models, harnesses, or teammates, custody is recorded in three places:

1. **Commit trailer (enforced by `hooks/commit-msg` when installed):**
   - Agent commits carry `Co-Authored-By: <agent> (<model>) <agent@local.invalid>`.
   - Human-authored commits carry `Signed-off-by:` (`git commit -s`).
   - Because every commit shares the human's git author, the trailer is the exact timestamped boundary where agent custody changed. Never bypass with `--no-verify`.
2. **Signed journal entry:** the outgoing agent writes a dated entry per `sop/engineering-journal.md` (`Did`, `Evidence`, `Open`, `Read-first`, `Signed`).
3. **`HANDOVERS.md` chain-of-custody ledger** (for multi-agent epics): append one line — `date | from -> to | branch | commit SHA | why` (for example, `"context >50%, clean shift relief"` or `"switched model for adversarial security review"`).

### The handover ritual

**Outgoing agent:**
1. Commit and push all working changes (nothing left uncommitted or untracked in the worktree).
2. Write the signed journal entry naming exact verification status (`passed / failed / not run`) and the 2–5 files to read first.
3. Append one line to `HANDOVERS.md` with the current commit SHA and reason. Stop.

**Incoming agent:**
1. Check out the **same branch** (do not fork).
2. Read the handover entry, journal, and `read-first` files — and verify against live code (`CREED.md` Law #1).
3. State in one sentence what you understood and what you will verify first before editing anything.
4. Continue committing under your own `Co-Authored-By:` trailer.

## Why

Multi-agent sprints without worktree rules and custody trails collapse into agent-named drift branches, overwritten files, port/DB collisions, and silent handoffs where the incoming model re-derives everything from scratch or repeats failed attempts. Naming branches for work, isolating checkouts and shared pipes, and stamping custody in trailers + `HANDOVERS.md` keeps history black-and-white.
