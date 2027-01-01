# Design decisions

## Rejected: Orca on the VM

Orca (stablyai/orca) is the reference design for worktree-native agent
fleets, and it does support headless serving. Measured on the target VM
(4 vCPU, ~600 MB available RAM), it would run only marginally:
single agent, on-demand, no resident fleet. Verdict: borrow the ideas
(worktree isolation, approval gates), skip the runtime.

## Rejected: Hermes / OpenClaw as the shell

Both are capable agent shells with swappable backends. But Muse itself
cannot swap its backend (it is a fixed product), so adopting a shell would
mean running a second conductor beside Muse rather than extending it.
The chosen design keeps Muse as the only conductor and treats other
agents as workers.

## Chosen: official CLIs, direct-run

Codex, Claude Code, and Antigravity all ship official CLIs with headless
modes that draw on the owner's subscription. Direct invocation is the
lightest possible integration: no daemon, no protocol, version-pinned
installs in a workspace directory.

## Chosen: wake-on-submit + zero-token queue watch

Fixed-interval polling either wastes scheduled-agent budget or adds
latency. Instead:

- Panel submit spawns the conductor immediately.
- A script hook checks the queue every 2 minutes and starts an agent only
  when something was missed.

This replaces an earlier half-life backup scan (2 → 64 minutes, then
silent). Each of those checks started a full agent just to find an empty
queue, and once silent it could not notice a missed task. With a script
doing the check, the interval can stay short and only the reminders for
the same unhandled item need to back off.

The watch also reports finished tasks, but only unattended ones with no
follow-up after 10 minutes. Waking on every finished task would cost more than
the polling it replaced, and a grace period alone still fires whenever the
owner takes longer than that to reply in a chat.

## Chosen: a script owns dispatch order, the conductor owns judgement

The conductor first followed a written procedure. Two things went wrong: steps
were skipped, and an agent that lost a claim started a worker anyway. Now a
script decides the order and a claim token is needed to start a worker.

Rejected: keeping the manual procedure as a fallback. A fallback that skips the
gate is a way around the gate. Also rejected: letting the script judge the task
itself. Choosing a worker, asking the owner, and accepting the result need
context a script does not have. See [scripted dispatch](dispatch.md).

## Chosen: GitHub as the handoff hub

Rather than building a task ledger, use GitHub primitives: Issue = task,
labels = assignee + state, comments = handoffs, work branch + issue review =
delivery (no PR — see [delivery and approvals](../SECURITY.md#delivery-and-approvals)),
and a private home repo holding `AGENTS.md` as the single source of shared
rules (with `CLAUDE.md` bridging via `@AGENTS.md`).

## Panel design rules learned by iteration

- One primary color across the whole panel; amber reserved for warnings.
- Cards show name + status + one line; detail lives on the detail page.
- Unconnected units show only status and a "connect" button that
  dispatches the conductor to perform the connection.
- Worker labels are single words: Codex, muse, Claude, agy.
- Three fleet views (single-card swipe / list / table), user-selectable,
  preference persisted server-side.
