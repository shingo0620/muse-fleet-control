# Heavy process for complex, important tasks

Daily tasks use light dispatch: one agent, one thread. The heavy process is
reserved for tasks where both **risk** and **uncertainty** are present.
Design discussion handles uncertainty; review handles risk. Judging them
separately keeps everything from going through the full ceremony.

Everyday review thresholds and the dispatch card are defined in
[review routing](review-routing.md). A task that requires one independent
review does not enter this heavy process unless both heavy-process signals
apply. This process adds design discussion and two reviewers; its stricter
heterogeneous-agent requirement still applies.

This process concentrates human attention at the two ends — a requirement
card at the start, a one-page ruling sheet at the end (principle in the
README). The middle (design debate, line-by-line review) is agents' work:
not pushed to the human, but kept in the issue, open to inspection at any
time. Interrupt the human only for: irreversible or outward-facing actions,
requirements with two reasonable readings, drift (acceptance criteria
unreachable, forbidden areas touched, a key premise overturned), abnormal
cost (process limits hit, quota insufficient), or security findings.
Interrupt with one question, options, and a recommendation — never with the
discussion transcript.

## Triage (conductor decides at claim time, states the matched signals)

Risk signals (any): auth/permissions/secrets/payments/personal data;
DB migration or mutating existing data; changing a public API, data format,
or cross-repo interface; not revertible by reverting one merge.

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

0. **Requirement card** — the human says one sentence; an agent drafts the
   card; the human only fixes what's wrong. Design starts only after the
   card is confirmed: this is the cheapest error-catching point in the
   process. The human personally supplies the goal and why, and what is
   unacceptable / must not be touched (may answer "nothing"). The agent
   drafts 3–5 observable acceptance criteria, scope and non-goals, and its
   assumptions for confirmation; technical constraints and risk signals it
   looks up in the repo instead of asking. At most 3 questions, asked at
   once, each with a default answer. The goal keeps the human's original
   words next to the rewrite. Once confirmed, only the human may change
   goal, scope, or criteria — agents may not loosen them to pass. Only the
   heavy process needs a card; light tasks just run.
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
   branch. Review carrier is a design choice (see "Review carrier" below):
   this project uses **issue + branch, no PR**. The foreman commits on the
   work branch and pushes it if the
   [approval matrix](../SECURITY.md#delivery-and-approvals) says "Free". If it
   says "Owner" (the repo is public, or pushing triggers a deploy), the
   conductor asks the owner and handles the push. Never push the default
   branch. Discussion and dissent live in
   issue comments — revisions are new comments, never edits over old ones;
   first-round blind reviews are collected by the conductor and posted
   together. Commit references: `Refs #n` in the same repo,
   `Refs owner/home-repo#n` across repos (a bare `#n` points at the wrong
   issue elsewhere); client repos get no reference — the home issue links
   out to the branch/compare instead.
5. **Review, max 2 fix rounds** — same pair, fresh sessions, split duties:
   reviewer A checks the branch diff against the design point by point;
   reviewer B reads only the requirement and the diff first, design after
   (so a design all three got wrong can still be caught). Re-review covers
   the original blocking items and new problems from fixes; other findings
   become separate issues, except security/data-loss which can always block.
   For when to add fresh eyes, see the exception in
   [review routing](review-routing.md): the original pair re-reviews within
   the scope above and stays heterogeneous; the added reviewer only needs to
   be qualified by its rules and is not limited to that scope; all must pass.
   Review comments go back to the task issue, each citing `file:line@SHA`, and
   the verdict states "pass <SHA>". A new commit (head SHA change) voids
   both the pass and any approval; if the base moved, tests re-run. Tests
   are run by the conductor or
   CI, never taken from an agent's self-report.
   Review findings must be commented back on the task issue in the private
   home repo (on the PR instead, if your fleet chose PRs), so the author can
   see them and knows what to change; reporting only to the conductor or owner
   is not a finished review. If the work began from an issue somewhere else,
   such as a public repo, a comment there is an external message and needs the
   owner. Each comment must be actionable: location
   (`file:line@SHA`), the problem, the suggested fix, and a severity —
   must-fix / should-fix / for-reference. Don't nitpick: a reasonable
   design passes. Judge against the requirement and the agreed design,
   never invent new requirements; harsh edge cases are not demanded
   unless they actually occur in real use or carry high cost — otherwise
   mark them for-reference or leave them out.
   Stuck (same blocking item fails twice, or 2 fix rounds used): design
   wrong → back to design (once per task); implementation short → change
   foreman or shrink scope (once); unclear requirement → escalate to owner.
6. **Acceptance and ruling sheet** — conductor verifies branch-vs-design,
   tests, no blocking items, marks "ready to merge", attaches a compare
   link for the ruling (panel shows progress and the ruling; conclusions
   are written back to the issue), and attaches a
   one-page ruling sheet (one or two phone screens; details by link. If it
   doesn't fit, the task was too big — split the task, don't delete risks).
   The human's final call is "is this what I wanted, and do I accept the
   remaining risk"; matching the reviewed SHA is the machine's job. Fields:
   - **Your call**: what to approve, options, recommendation, SHA (conductor)
   - **Acceptance criteria**: each pass / fail / unverified, with evidence;
     no evidence means unverified (conductor or CI, actually run)
   - **Deltas from the requirement**: extra work, missing work, decisions
     made on your behalf (foreman writes, reviewer checks)
   - **Standing dissent**: unadopted claims and why they were dismissed,
     quoted from their authors
   - **Risk and revert**: most likely failure, impact, how to back out,
     what cannot be undone (written by a reviewer — the foreman never
     grades their own risk; "none" is not allowed, state what was checked
     and not found; the conductor may shorten, never downgrade severity)
   - **Worth your own eyes**: at most 3 spots (reviewer)
   Leave out: discussion process, file lists, line counts, "all three
   agreed" adjectives; tokens only when abnormal.

One thread, one issue for the whole process.

## Review carrier: issue + branch (PR optional)

Two workable carriers: a PR, or issue comments + a pushed work branch.
This project chose **issue + branch, no PR**. Reason, from the two-ends
attention principle: the human rules on outcome and risk, not line by
line, so the PR's per-line comment UI serves the middle ground nobody
human is watching. The merge gate is carried by SHA checks instead —
review verdicts bind to a SHA, a head change voids approval, and the
conductor verifies the SHA before merging. The cost: per-line threads,
resolved-state, and CI-in-one-place must be maintained by the conductor
in the issue; skip a step and an unreviewed version could merge — the
SHA binding is the guard. If your owner does read diffs, a PR is the
better carrier for your fleet; keep the same SHA rules either way, and
follow "If your fleet uses PRs" in
[SECURITY.md](../SECURITY.md#if-your-fleet-uses-prs).

## Apply boundary

The conductor may: mark ready-to-merge, accept deliveries that change no
external state (analysis, drafts), send work back, open follow-up issues,
rule on reversible technical disputes.

**Always the owner's ruling**: merge, delete, publish, deploy, pay, send
externally; production/DNS/secrets/permission changes; requirement or scope
changes; blocking objections that are requirements trade-offs; process
limits reached or quota insufficient to finish. For repo and GitHub actions,
the [approval matrix](../SECURITY.md#delivery-and-approvals) is the full list.

## Validate before automating

Run 3 real tasks by hand first, no new UI. Record tokens, whether discussion
changed the design, and how many real problems review caught. If discussion
changes nothing three times, drop it and keep only independent review.
Also record two checks on the two-ends principle: did the owner have to dig
through the middle record to rule (yes = the ruling sheet is missing
something), and did anything surface after approval that would have changed
the decision (yes = the requirement card under-asked, or the sheet
under-disclosed).
