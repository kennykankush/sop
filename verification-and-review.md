# SOP: verification, harness discipline and code review

How to reference this: tell the agent `"follow sop/verification-and-review.md"`.
Governs how changes are verified, how failures feed back into the harness, and how reviews separate building from certifying.

## 1. Exit codes outrank paragraphs (The Rule of One Mistake)

- Prose rules in Markdown are soft suggestions that decay under context load. Deterministic checks that exit non-zero are steel.
- **When an agent makes the same mistake twice:** delete or shorten the prose reminder and encode the invariant as a compiler rule, linter rule, database `CHECK`/RLS constraint, automated test, or pre-commit hook whose failure output explains the exact fix.
- **Keep hooks silent when green.** A post-edit or pre-commit check that prints walls of noise on success wastes context tokens; emit output only on failure.

## 2. Builder ≠ Reviewer (Separation of Powers)

- An agent that authored a non-trivial change must not be the sole certifier of its own work.
- For meaningful features, schema/security changes, or refactors, have a **fresh context or second model/reviewer** inspect the **actual git diff and test evidence** — never just the builder's prose summary.
- **Evidence over prose in PRs:** reviewers (human or AI) should verify concrete artifacts: exact command outputs (`lint`, `typecheck`, `unit/db tests`), negative/adversarial test cases, and for UI changes, real rendered screenshots or browser checks — never an unbacked *"all tests pass"* claim.
- **An AI reviewing an AI is a defect-finder, not accountability.** Humans own final merge accountability (and even when a principal explicitly delegates PR merges for a run, very high-stakes merges still stop for human sign-off per `sop/authorization-and-spend.md`).

## 3. Honesty of status and fixtures

- Report every check explicitly as **`passed`**, **`failed`**, **`not applicable (reason)`**, or **`not run (reason)`**. Never silently upgrade an unexecuted check to "done".
- **Separate `confirmed` from `suspected`:** a bug or fix is `confirmed` only after a deterministic repro or test actually executed against the target code; static reading alone is `suspected` paired with the exact command needed to settle it.
- **The Fixture Honesty Rule:** before drawing a conclusion from a partial test pass or mock failure, prove the test fixture can actually exercise the claimed behavior (a negative control that fails when the invariant is broken). Never mistake a broken mock or stub for a product finding or a clean pass.
- **Test production builds, not dev mode alone:** frameworks (such as Next.js caching/SSR or compiled bundles) disable critical production behaviors in dev mode. Verify release-bound changes against the real production build.

## 4. Definition of Done (before opening a PR)

1. The repo's single canonical verify command (e.g. `pnpm check`, `pytest`, `cargo test`) exits `0` on the final diff.
2. Database/schema changes include positive **and** negative access/constraint tests (proving both who *can* and who *cannot* read/mutate rows).
3. Any doc touched or contradicted by the code is updated or flagged explicitly (`CREED.md` Law #1).
4. Zero debug logs, leftover mock tags, secrets, or stray untracked files remain in the diff.

## Why

In a measured 2026 harness benchmark, deterministic checks plus generated source docs lifted a small model from 26/40 to 36/40 — beating a frontier model without a harness (32/40). Conversely, teams that relied on growing `CRITICAL: ALWAYS` lists and unverified *"done"* summaries accumulated silent regressions, broken mocks masquerading as passing tests, and dev-only passes that failed immediately in production.
