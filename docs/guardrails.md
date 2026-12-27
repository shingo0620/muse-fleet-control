# Guardrails

Rules the conductor enforces on every dispatched task:

- **No automatic irreversible actions.** Spending money, sending external
  messages, deleting data, merging PRs, deleting branches/repos, and
  changing repo settings require explicit owner confirmation. Such tasks
  are marked blocked/failed with a note instead of executing.
- **Agents work only in their own worktree and branch.** No direct pushes
  to `main`, no self-merging.
- **Secrets never enter any repo** and are never printed in task output
  or handoff comments. Credentials live only in each CLI's own login
  state on the VM.
- **Honest status.** The panel shows real connection state and real
  token counts; unknown is shown as unknown, never as zero or success.
- **Low dispatch volume** on subscription-backed workers; quota is the
  owner's and drains fast under agent workloads.
- **Public/private split.** This documentation repo is public and contains
  design only. The fleet home repo, task issues, and handoffs are private.
