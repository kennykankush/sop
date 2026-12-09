# SOP: commit discipline

How to reference this: tell the agent `"follow sop/commit-discipline.md"` for any build task.
Governs when to commit, what goes into a commit, and how often to push.

## The rules

1. **Commit working checkpoints immediately.** As soon as one coherent piece works and its relevant checks pass, commit it. Never sit on hours of finished work uncommitted while chasing the next task.
2. **Never gate commits on an endless "perfect" review.** An adversarial reviewer will always find one more edge case. Commit the verified working version first, then land hardening fixes as clean follow-up commits.
3. **One coherent change per commit.** Each commit holds one logical unit plus its tests — not a day's worth of unrelated edits mixed together.
4. **Run verification before every milestone commit.** Run the repo's lint, typecheck, and relevant tests before committing. If a check could not run (for example, Docker stopped), state plainly in the commit body or journal what did not run — never imply a pass.
5. **Push working branches often.** Push to the private remote after milestone commits so a crash, quota limit, or context reset never loses finished work and teammates can inspect progress.
6. **Protect the repository.** Never force-push shared branches, never push directly to `main`, never bypass hooks with `--no-verify`, and never commit secrets (`.env*`, `*.pem`, keys), bulk binaries (`> 2 MiB`), `node_modules/`, or local-only research/scratch directories.

## Why

An agent once held 32 hours and 50+ changed files uncommitted because it refused to commit until an independent review returned zero findings; the review kept finding refinements, leaving every line one crash away from total loss. Tested working code belongs in git history immediately; polishing continues in the next small commit.
