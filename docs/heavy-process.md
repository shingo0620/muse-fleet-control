# Heavy process for complex, important tasks

Daily tasks use light dispatch: one agent, one thread. The heavy process is
reserved for tasks where both **risk** and **uncertainty** are present.
Design discussion handles uncertainty; review handles risk. Judging them
separately keeps everything from going through the full ceremony.

## Triage (conductor decides at claim time, states the matched signals)

Risk signals (any): auth/permissions/secrets/payments/personal data;
DB migration or mutating existing data; changing a public API, data format,
or cross-repo interface; not revertible by reverting one PR.

Uncertainty signals (any): two or more viable approaches where choosing
wrong means redoing; new service/table/major dependency; spanning 2+ repos
or 3+ modules; the same problem already failed one fix.

| Risk | Uncertainty | Process |
|---|---|---|
| none | any | light: single agent |
| yes | none | light + 1 reviewer |
| yes | yes | **heavy** |

The owner can override at any time. A light task that hits the signals
midway upgrades before implementation. Outages get fixed first, reviewed after.

## Roles

- **Owner**: states the need; picks the foreman or lets the conductor assign;
  final ruling on the escalation list below.
- **Conductor** (the coordinating Muse): assigns the foreman, relays
  discussion/review dispatches verbatim, rules on reversible technical
  disputes, accepts delivery. The conductor is never a discussant or
  reviewer — it has to judge.
- **Foreman**: owns design and implementation.
- **Discussants / reviewers**: two other, different agents/models. Same
  vendor with a different model does not count as independent. Anyone whose
  quota window is over 80% is not scheduled; if three vendors cannot be
  fielded, run foreman + 1 and mark it "one short".

## Steps

1. **Design** — foreman posts a one-page design to the issue.
2. **Discussion, max 2 rounds** — discussants reply independently (blind to
   each other); after revision only blocking-objectors re-confirm.
   Anti-overdesign: every discussant must answer "what can be deleted";
   every added design element must map to a stated requirement; a blocking
   objection needs a concrete failure scenario ("might need it later" is not one).
3. **Consensus = no unresolved blocking objection**, not a vote. 2:1 cannot
   override an evidenced blocking objection; non-blocking dissent proceeds
   even at 1:2. The foreman cannot dismiss objections to their own design.
   Still blocked after round 2: test it if testable; conductor rules if
   reversible and in-scope; owner rules if hard to reverse or a requirements
   trade-off. Every objection gets one line in the issue:
   `[blocking|suggestion] author: claim | failure scenario | adopted/dismissed/watch | ruled by + why`
4. **Implementation** — foreman decides how, works in a worktree on a work
   branch, opens a PR referencing the issue.
5. **Review, max 2 fix rounds** — same pair, fresh sessions, split duties:
   reviewer A checks the PR diff against the design point by point;
   reviewer B reads only the requirement and the diff first, design after
   (so a design all three got wrong can still be caught). Re-review covers
   the original blocking items and new problems from fixes; other findings
   become separate issues, except security/data-loss which can always block.
   Review verdicts bind to a commit SHA. Tests are run by the conductor or
   CI, never taken from an agent's self-report.
   Stuck (same blocking item fails twice, or 2 fix rounds used): design
   wrong → back to design (once per task); implementation short → change
   foreman or shrink scope (once); unclear requirement → escalate to owner.
6. **Acceptance** — conductor verifies PR-vs-design, tests, no blocking
   items, marks "ready to merge" with a one-glance summary (design deltas,
   standing dissent, how to revert).

One thread, one issue for the whole process.

## Apply boundary

The conductor may: mark ready-to-merge, accept deliveries that change no
external state (analysis, drafts), send work back, open follow-up issues,
rule on reversible technical disputes.

**Always the owner's ruling**: merge, delete, publish, deploy, pay, send
externally; production/DNS/secrets/permission changes; requirement or scope
changes; blocking objections that are requirements trade-offs; process
limits reached or quota insufficient to finish.

## Validate before automating

Run 3 real tasks by hand first, no new UI. Record tokens, whether discussion
changed the design, and how many real problems review caught. If discussion
changes nothing three times, drop it and keep only independent review.
