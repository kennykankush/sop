# SOP: engineering journal and signed records

How to reference this: tell the agent `"follow sop/engineering-journal.md"` at the start of any multi-session epic or investigation.
The goal: any human or incoming agent can open the repo and immediately see what was done, why, whether it was actually verified, and who held custody — without reading a chat transcript.

## Two kinds of document (never confuse them)

1. **Reference pages (the manual):** `AGENTS.md`, `ARCHITECTURE.md`, `README.md`, and an epic's `status.md`.
   - No date in the filename; **edited in place** so they stay true (git holds their history).
   - Stamp the top lines whenever you verify the page against the running system (not merely when editing prose):
     ```text
     Last verified: <YYYY-MM-DD>, <agent> (<model>), at <commit-sha>
     ```
2. **Records (the diary):** dated journal entries, `log.md`, `decision-log/`, `HANDOVERS.md`, dated post-mortems, and `immortalise/` research freezes.
   - **Dated and append-only — never rewritten.** A later correction or reversal is a new dated entry referencing the old one. Never erase a failed run after a later pass.

*Rule of thumb: it is a reference page if someone will edit it later to keep it true, and a record if it states what happened on a day.*

## Recommended layout (scale to project size)

Keep small repos lightweight; expand only when an epic spans multiple sessions or agents:

- **Per-epic folder (`docs/epics/<goal>/`):**
  - `brief.md` — what and why, written once (link to existing specs rather than duplicating).
  - `status.md` — single live board (`not started | in progress | blocked [owner] | done [evidence]`). Incoming agents read this first.
  - `log.md` — append-only dated & signed entries per work shift.
- **Decisions (`docs/decisions/<YYYY-MM-DD>-<slug>.md`):** one file per consequential choice — captures *why*, rejected alternatives, and what evidence would flip it.
- **Chain of custody (`docs/HANDOVERS.md`):** one-line table tracking shift transfers (`date | from -> to | branch | SHA | reason`).
- **Pre-build / research freezes (`immortalise/<YYYY-MM-DD>-<slug>.md`):** dense, substantiated captures of scours, falsifications, and locked specs (tracked or untracked per repo policy).

## Compact signed log entry

```markdown
## <YYYY-MM-DD>, <agent> (<model>)
Did: <what changed, in plain sentences>
Evidence: <commit SHAs, exact test pass/fail counts, file paths>
Effort: <sessions or duration>, <commits>, <paid API spend or US$0>
Open: <what is unverified, not run, or blocked on whom>
Signed: <agent> (<model>), <YYYY-MM-DD>.
```

## Rules that keep the journal honest

- **Status is measured, not asserted.** "Ready" or "complete" requires concrete evidence in the same entry.
- **Record failures and `not run` honestly.** Never delete a failed test entry after fixing it — the failure + fix pair is institutional memory that stops the next agent from repeating the mistake.
- **Match git trailers.** Every commit carries `Co-Authored-By:` or `Signed-off-by:`; the journal is the human-readable twin of that git trail.
- **Verify fixtures before writing product conclusions.** Prove a test fixture exercises the claimed surface before logging a finding (`sop/verification-and-review.md`).

## Why

Across multi-agent, multi-week builds, losing track of *what was actually run* versus *what an agent assumed* causes endless re-derivation, duplicated experiments, and wrong claims reaching decision-makers. Writing a 6-line signed entry takes one minute; reconstructing unrecorded context costs hours.
