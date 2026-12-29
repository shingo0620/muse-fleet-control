# Review routing for a Muse fleet

This is a lightweight design reference for personal Muse fleets. Keep your
own project, client, and account details out of this public document. The
repository's experimental and personal-use disclaimer still applies.

## Dispatch card

Create a task card in the handoff issue when dispatching. Use one source of
truth for these fields:

- Implementer and model
- Reviewer and model, or a concrete review-exemption reason
- Owner approval point (write `none` when no approval is needed)
- Risk tier and success criteria / deliverable
- Models and subagents expected, with their roles; the implementer reports
  the complete actual list at delivery
- Review status (`not required`, `pending`, `pass`, `fail`, or `unreviewed`),
  conclusion, and reviewed version (commit SHA or draft revision)

Workers report any additional model or subagent use with its role when they
deliver. The conductor records that report in the handoff; it must not invent
or fill in model usage that was not reported. Reviewers report their model,
scope, findings, conclusion, and the exact version reviewed.

The dispatch card exists from dispatch. Post a handoff comment when there is
a delivery, decision, or archival event, and include the review fields above.

## Conductor acceptance and independent review

Conductor acceptance checks completeness, constraints, and whether evidence
supports the delivery. It is not an independent review and cannot substitute
for one. An implementer cannot review their own work. An independent reviewer
must use a model different from every model that contributed to the output,
including subagents. If the participant list or reviewer model cannot be
verified, mark the delivery `unreviewed`.

## Risk tiers

Choose the tier from the deliverable type below. An explicit no-review case
takes precedence over a broader row. A must-review task needs an independent
reviewer, but does not by itself require the heavy process.

| Tier | Rule | Handling |
|---|---|---|
| Light, no review | A reversible mechanical change with no substantive judgment; a collection-only list; ordinary formatting, summary, or document organization | Record the concrete exemption; conductor accepts |
| Light, review required | A deliverable below requires review and heavy-process triggers do not both apply | One qualified reviewer plus conductor acceptance |
| Heavy | Both risk and uncertainty signals in [heavy process](heavy-process.md) apply | Use its design discussion and two-reviewer process |

For code, a mechanical change is exempt only when it is reversible and has
no substantive judgment; otherwise review the diff. Review external-message
and PR/issue drafts, decision briefs, and architecture or security conclusions.
Review research when it can affect a choice, cost, or subsequent work. A
collection-only list is exempt. Ordinary document cleanup is exempt unless it
will become policy, an external position, or a decision input.

## Review gate

Do not present a review-required deliverable to the owner for a decision or
send it externally until the reviewer passes it. Bind the pass to the exact
commit SHA or draft revision. Any content change invalidates the pass and
requires re-review. After a fail, the implementer fixes the findings and the
reviewer checks the revised version against the original scope. If no
qualified reviewer is available, or model identity cannot be verified, mark
the item `unreviewed` and ask the owner; never silently waive the gate.

## Disclosure

For work presented to the owner or prepared for external delivery, the
handoff states implementer/reviewer roles, review status and conclusion,
reviewed version, unverified items, and the total number of participating
models. Count the conductor when it used a model to contribute to the output;
list the conductor's role so the count is clear. State limitations plainly
and make no unsupported quality claims.

## Dispatch bridge

The bridge carries the original card, worker reports, reviewer result, and
status. It does not judge quality, add unreported model usage, or replace
owner approval.
