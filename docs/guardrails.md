# Guardrails

Rules the conductor enforces on every dispatched task:

- **No automatic irreversible actions.** Spending money, sending external
  messages, deleting data, merging, deleting branches/repos, and
  changing repo settings require explicit owner confirmation. Such tasks
  are marked blocked/failed with a note instead of executing. Every action
  is listed in the [approval matrix](../SECURITY.md#delivery-and-approvals).
- **Agents work only in their own worktree and branch.** No direct pushes
  to a default branch such as `main` (the matrix has one exception for the
  home repo), no self-merging.
- **Secrets never enter any repo** and are never printed in task output
  or handoff comments. Credentials live only in each CLI's own login
  state on the VM.
- **Honest status.** The panel shows real connection state and real
  token counts; unknown is shown as unknown, never as zero or success.
  Data cited in deliveries and reports as the basis for a ranking or a
  conclusion is labelled either "verified live" or "snapshot, for reference
  only"; unverified data is not used to rank or to draw conclusions.
- **Retry with a change.** A transient failure gets one in-place retry, and
  only after changing the handoff or the approach; re-running it unchanged is
  gambling, not retrying. When the same failure mode appears a second time,
  switch worker or method (ask the owner before switching a worker the owner
  chose). If the spec is unclear, stop and ask the first time; do not wait
  for a count. Review fix-round limits are set separately in the
  [heavy process](heavy-process.md).
- **Low dispatch volume** on subscription-backed workers; quota is the
  owner's and drains fast under agent workloads.
- **Public/private split.** This documentation repo is public and contains
  design only. The fleet home repo, task issues, and handoffs are private.
