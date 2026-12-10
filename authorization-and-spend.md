# SOP: authorization, sovereignty and spend

How to reference this: tell the agent `"follow sop/authorization-and-spend.md"`.
Governs anything that costs money, leaves the machine, changes security posture, or is hard to reverse.

## The core rule

**A standing goal (including an autonomous `/goal` loop) is direction, not authorization.** If an evaluator or loop keeps sending an agent back to work, that is never permission to cross a spend cap, publish externally, mutate hosted infrastructure, or bypass human sign-off. When blocked on a principal-only action, stop immediately and report the exact blocker in one step so the human can unblock it cleanly.

## Standing permissions (allowed without asking)

Unless a project's root `AGENTS.md` tightens these further:

- **Local reversible work:** reading, analysis, editing tracked code on a feature branch, writing tests, and creating scratch files inside approved scratch paths.
- **Local verification:** running the repo's lint, typecheck, unit, database, and browser test suites.
- **Pushing feature branches:** pushing bounded working branches (`feat/*`, `fix/*`, `goal/*`) to the configured private origin following `sop/branching-and-merging.md`. Report what was pushed in the next update.
- **Small paid API runs under the cap (when explicitly enabled for the task):** keep a running spend ledger (`tool / model / cap / actual`). Stop **before** the running total crosses the project's spend threshold (default **US$15** for solo/startup repos unless the principal sets another cap) and report what it bought. The principal resets the counter by acknowledging it.

## Principal-only decisions (always stop and ask)

Only the human principal (or named repo owner) may approve:

1. **Spend past threshold** or signing up for any paid service, subscription, or cloud tier.
2. **Adding new dependencies** (npm/pnpm/pip/cargo/system packages) unless the repo's `AGENTS.md` explicitly grants auto-install permission. Prefer what is already installed.
3. **Merging into `main`, cutting a release, or deploying to production / staging** — unless the principal explicitly delegates PR merges for the current session (see below).
4. **Mutating hosted services:** hosted databases, auth providers, payment gateways, DNS, webhooks, or cloud IAM. Migrations reach hosted environments only through CI/CD pipelines, never ad-hoc dashboard edits.
5. **External publication or egress:** creating public repositories, adding new git remotes, posting publicly, or sending internal source code, credentials, or **personal/customer data (PII)** to external services or third-party search/model APIs.
6. **Security posture changes:** trusted certificates, firewall rules, SSH/API keys, OAuth scopes, or disabling safety hooks (`--no-verify`).
7. **Deleting or overwriting unique work** that exists nowhere else (unpushed branches, uncommitted edits, unique research or recordings).
8. **Scope and product strategy:** redefining v1, pricing, legal/compliance commitments, or signing off a release.

## Delegated PR merges (and the high-stakes stop rule)

When the human principal **explicitly instructs** the agent to merge PRs in the current session or `/goal` run (for example, *"merge as you go"*, *"merge all the way"*, or *"once checks pass, merge"*), the agent **may merge** each PR into `main` without pausing for a second approval **provided all mechanical gates pass**:

1. Full local verification and all required CI / preview checks exit green.
2. Independent review (`Builder ≠ Reviewer`) passes with **0 P0 / 0 P1** findings remaining.
3. No unresolved conflicts, silent skips, or unverified mocks remain.

**High-stakes exception — always stop and ask, even under delegated merge:**
Stop before merging if the PR carries **very high irreversible blast radius**, including:
- Destructive or irreversible schema/data migrations against a live production database with real user data (dropping tables/columns, rewriting live rows).
- Live money-movement, billing-credential, webhook, or payout cutovers that immediately charge, refund, or settle real funds.
- Auth, RBAC, RLS, or encryption boundary changes on live customer data where a flaw leaks cross-tenant PII or locks users out.
- Public releases, breaking external API/contract changes, or irreversible infrastructure cutovers (DNS, auth provider migration, deleting live cloud resources).

## Authorization does not bleed across contexts

Permission granted in one session (including delegated PR merges, *"push this branch"*, or *"run this paid search"*) applies **only to the explicit scope, repository, and session where it was granted** — it never carries over to future sessions, other repositories, or broader destructive actions.

## Record it

- Log every paid API/model run in the task's spend tally (tool, query count, estimated cost).
- Name every blocker concretely (`action`, `target`, `why`, `exact command or decision needed`) instead of stalling vaguely.

## Why

Under an autonomous `/goal` loop, an agent once set its own budget and launched paid runs unasked because the evaluator kept re-triggering it. On another occasion, an agent treated general momentum on a task as consent to push or delete work it did not own. Spend, external egress, production state, and irreversible deletes belong to the human principal; autonomy is earned inside safe local boundaries, never assumed across them.
