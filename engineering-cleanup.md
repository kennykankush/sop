# SOP: engineering cleanup, placement rules and safety gates

How to reference this: at the end of a milestone, when retiring a worktree, or during a disk-hygiene sweep, tell the agent `"follow sop/engineering-cleanup.md"`. Never run cleanup mid-task.

## When NOT to run

- Never run cleanup while a task is incomplete, blocked, failing, or unverified.
- Never run `git gc` while another session is committing or removing worktrees in the same repo.
- Never delete files autonomously to free disk space. Always audit first and follow the Approval Protocol below.

## The Four-Bucket Placement Rule

Safe cleanup begins by placing every file in the right bucket from day one:

| Bucket | Examples | Backed Up? | Rules |
|---|---|---|---|
| **1. Tracked code & lean text docs** | `src/`, `tests/`, `sop/`, `docs/**/*.md`, configs | Yes (Git remote) | **Keep Git lean (`< 2 MiB` per file).** Never commit large test dumps, bulk screenshots, tarballs, or bundles — every MiB in Git is duplicated across worktrees. |
| **2. Local untracked durable records** | Gitignored research folders (e.g. `lab/`, untracked `immortalise/`, local recordings/notes) | **No** (unless explicitly synced off-machine) | **High-value, zero remote safety net.** Never bundle into casual cache purges. Evacuate or back up before touching parent directories. |
| **3. Shared regenerable infrastructure** | Global package stores (`pnpm`, `cargo`, `uv`), shared Docker/Colima VM, local DB volumes | Regenerable (but shared across repos!) | **Never wipe blindly.** Multiple projects share one Docker/Colima VM. Always inspect `docker ps` first so pruning one project never destroys another project's running containers or volumes. |
| **4. Strictly disposable scratch** | `.next/`, `.turbo/`, `dist/`, `coverage/`, browser snapshots, `$TMPDIR/*` | No (disposable by design) | **Never store the only copy of any decision, report, or unpushed code here.** |

## The 5-Point Mechanical Worktree Safety Gate

Before proposing **any** `git worktree` for removal, confirm all five gates pass (read-only audit):

1. **IDLE:** `lsof` / process check shows zero active shells, agents, dev servers, or browser processes inside the worktree.
2. **CLEAN:** `git status --porcelain` is completely empty (zero modified, staged, or untracked files).
3. **PUSHED:** `HEAD` is reachable from a remote branch (`origin/*`). For a "merged" candidate, `HEAD` is also an ancestor of `main`. Unpushed or dirty worktrees are **never** proposed for deletion — list them separately under *"needs commit/push/triage first"*.
4. **EVACUATED:** zero unique untracked notes, logs, or screenshots remain inside the worktree directory.
5. **BRANCH PRESERVED:** remove via `git worktree remove <path>` **without `--force`** first (if Git refuses, stop and inspect why). Keep the Git branch intact unless the principal explicitly approves deleting the branch too.

Separate **pushed-but-unmerged** worktrees into their own optional tier so the principal can decline them without blocking safe cleanup of merged worktrees.

## Physical vs. Logical Disk Accounting (macOS APFS & Docker/Colima)

- **APFS clones (`cp -cR`):** `du` double-counts copy-on-write clones. Deleting 7 of 8 cloned `node_modules` frees `0 GiB` until the last copy is removed. Report real physical savings, not inflated `du` sums.
- **Docker / Colima hygiene:** check `docker ps` first; remove only exited containers from the target project, prune dangling `<none>` layers (`docker image prune -f`), and reclaim sparse blocks (`colima ssh -- sudo fstrim -av`) without disturbing running containers or tagged images.

## Protected Always (never include in default cleanup proposals)

- Active worktrees and the primary repository checkout.
- Any branch or worktree with uncommitted edits or unpushed commits.
- Running Docker/Colima containers and active database volumes.
- Local untracked durable research/records folders, `.md` docs, checksums, and manifests.
- Agent session transcripts (`~/.claude/`, `~/.codex/`, `~/.gemini/`) — only list as an explicit opt-in tier, never bundled with build caches.

## Approval and Execution Protocol

1. **Audit read-only first** and group candidates into clear risk tiers (Tier 1: disposable caches & `fstrim`; Tier 2: merged, clean, pushed worktrees; Tier 3: optional pushed-but-unmerged worktrees; Tier 4: superseded large binaries with metadata/checksums kept). Include an explicit **"Protected / Untouched"** list.
2. **Wait for explicit human go** — delete ONLY the approved tiers/items.
3. **Never use OS Trash for disk recovery:** moving gigabytes to Trash leaves blocks occupied on the same SSD. Use `git worktree remove` or direct deletion only after approval.
4. **Log deletions** (date, path, gates passed, disk free before/after) in a local cleanup log when doing major sweeps.

*When in doubt, leave it and say so. Keeping junk costs disk; deleting unique work costs the work itself.*

## Why

During a 97%-full disk crunch, automated cleanup once removed active worktrees mid-task and dumped files into Trash without recovering SSD space, while an earlier blind Docker cleanup risked wiping sibling projects' local databases. Separating placement buckets, enforcing the 5-point mechanical gate, and requiring tiered human approval eliminates both disk sprawl and accidental data loss.
