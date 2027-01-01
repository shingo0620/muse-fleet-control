# Implementation status

The single source of truth for what exists and what does not. Other pages
describe the design; if one of them sounds like something is running, this
page decides.

Checked against the author's deployment on **2027-01-01**. It is one person's
private setup on one small VM. Its code is not in this repository, so you
cannot check these claims from here; treat them as the author's report.

## How to read it

| Status | Meaning |
|---|---|
| **Running** | In real use in the author's deployment. |
| **Built, not proven** | Exists there, but no real case on record, or only offline tests |
| **Written only** | A rule or design. No run on record |

"New build" says what these docs ask of *you*:

- **Required**: the fleet does not work, or is not safe, without it.
- **Optional**: add it when you want it.

[SECURITY.md](../SECURITY.md) is required for every build, whatever this page
says.

## Status matrix

| Subsystem | Design page | Author's deployment | Basis | New build |
|---|---|---|---|---|
| Fleet panel: threads, follow-up, records | [panel](panel.md) | **Running** | Daily use since December 2026 | Required |
| Wake-on-submit | [architecture](architecture.md) | **Running** | Normal way tasks start | Required |
| Dispatch bridge: claim, run worker, write back | [lifecycle 2.4](lifecycle.md#24-dispatch-bridge) | **Running** | Daily use with all four worker types | Required |
| Scripted dispatch: script decides the order and starts the worker | [dispatch](dispatch.md) | **Running** | Five real tasks went through it from start to finish on 2027-01-01. Since the claim gate went live that day, it is the only instructed way to dispatch | Required |
| Claim gate: no worker CLI without the claim token (Muse subagents are only checked before hand-over) | [dispatch](dispatch.md#the-claim-gate) | **Running** | Live since 2027-01-01. First real task, same day: claimed with a token, one worker started; a second dispatch of that task while it ran was refused. Not seen live yet: the panel refusing an update without the token, and the launcher refusing to start. Both passed tests on a copy of the live panel code with a fake worker, with up to four dispatchers at once | Required |
| Resume by session ID | [panel](panel.md) | **Running** | Many threads with several turns | Required |
| Stop (SIGINT) | [panel](panel.md) | **Running** | Used on a real turn, 2026-12-28: the turn settled as interrupted, and the follow-up resumed the same session and remembered it | Required |
| The panel refuses turn changes that are not allowed: restarting an ended turn, ending a turn nobody claimed, putting a running turn back in the queue, overwriting a saved session ID | [dispatch](dispatch.md#turn-states) | **Built, not proven** | In the live panel code. Refused correctly on a copy of it, 2027-01-01; no real refusal on record | Required |
| Empty answer counts as failed | [dispatch](dispatch.md#when-something-goes-wrong) | **Built, not proven** | Tested with a fake worker, 2027-01-01; no real case on record | Required |
| Zero-token queue watch: unattended finished tasks | [architecture](architecture.md) | **Running** | Real wake-ups on 2026-12-31 | Required |
| Zero-token queue watch: missed task, stop request, expired lease | [architecture](architecture.md) | **Built, not proven** | Offline tests only; no real wake-up on record | Required |
| `paused` mode, honored by both triggers | [lifecycle 2.4](lifecycle.md#24-dispatch-bridge) | **Written only** | The state file has a mode field; neither trigger reads it | Required |
| GitHub handoff: issues, labels, handoff comments | [workspace](workspace.md) | **Running** | Issues with handoff comments since December 2026 | Required |
| Home repo | [home repo](home-repo.md) | **Running** | Holds the fleet rules and task issues | Required |
| One worktree per code thread | [workspace](workspace.md) | **Running** | Used for code and doc tasks, this page included | Required for code tasks |
| Shared caches linked into worktrees | [workspace](workspace.md) | **Written only** | The folder exists and is empty | Optional |
| Delivery by branch + issue review, no PR | [SECURITY](../SECURITY.md#delivery-and-approvals) | **Running** | Owner's decision, 2026-12-28 | Required, unless you choose PRs |
| Review routing and dispatch card | [review routing](review-routing.md) | **Running** | Followed by agents; no software blocks a skipped review | Required |
| Heavy process | [heavy process](heavy-process.md) | **Written only** | No complete run on record; the three trial runs it asks for are still to do | Optional |
| Quota windows | [panel](panel.md) | **Running** | Read from each vendor's own command | Optional |
| Auto-routing | [panel](panel.md) | **Running** | Decision and reason stored on the task | Optional |
| Service cards | [panel](panel.md) | **Running** | GitHub and Cloudflare | Optional |
| Localhost logins completed by the owner, never by the conductor | [lifecycle](lifecycle.md#logins-that-return-to-localhost) | **Written only** | Rule since 2027-01-01. It replaces an earlier design in which the conductor passed the callback on. No login done this way on record | Required |
| Avatars and status animation | [panel](panel.md#avatars) | **Running** | On every worker card in the daily-use panel | Optional |
| Reading protection: refresh does not reset the screen | [panel](panel.md#reading-protection) | **Built, not proven** | In the live panel code; no recorded check | Optional |
| Soft thread cap with a confirmation | [panel](panel.md) | **Built, not proven** | In the live panel code; no confirmation on record | Optional |
| Continuation hint above the dispatch box | [panel](panel.md) | **Built, not proven** | In the live panel code; its log has no entries | Optional |
| "Start new with the record" when a session is gone | [panel](panel.md) | **Built, not proven** | In the live panel code; no lost session on record | Optional |
| Copy-resume-command menu item | [panel](panel.md) | **Built, not proven** | In the live panel code; use is not recorded | Optional |
| Completion and failure notices | [panel](panel.md) | **Built, not proven** | An instruction to the conductor, not enforced by code; delivery is not recorded | Optional |
| Context-usage hint | [panel](panel.md) | **Running** | Usage is stored for about half of the threads, and some are over the 80% line. Not available for agy | Optional |
| Wearable layout | [panel](panel.md) | **Built, not proven** | Preview in the panel; not confirmed on a real device | Optional |
| Setup guide, start to finish | [lifecycle](lifecycle.md) | **Written only** | Commands were checked against each CLI's help; nobody has recorded a full run on a clean machine | Follow it, and expect gaps |

## Controls behind the approval matrix

What stands behind the
[approval matrix](../SECURITY.md#what-enforces-the-matrix) in the author's
deployment, checked on 2027-01-01:

| Control | Author's deployment |
|---|---|
| Codex sandbox (`workspace-write`) | **Running**, set on every run |
| Claude permission check (`--permission-mode auto`) | **Running**, set on every run |
| agy permission check | **Running**, default settings. It has refused commands in real runs |
| Separate system user for workers | None |
| Separate GitHub account or limited token for each worker | None. All workers share the owner's login. On 2027-01-01 it still had the `workflow` scope, which [rule 5](../SECURITY.md#credentials) no longer includes by default; removing it needs the owner in a browser |
| Branch rules on default branches | This repo: **Running** since 2027-01-01. `main` cannot be force-pushed or deleted, and nobody is on the bypass list. GitHub reports both rules as active; no refusal has been tried. Normal pushes are still allowed. Home repo: none |

So almost every row of the matrix that has to do with GitHub is prompt only
today. The exceptions are a sandboxed Codex without network access, and
force-pushing or deleting `main` in this repo. Even that rule stops accidents
more than intent: the shared login is an administrator and could remove it.
Limited tokens are being looked at separately.

## Where the author's deployment differs from these docs

- **Folder layout.** The fleet was merged into an existing home repo as a
  `fleet/` folder, which [home repo](home-repo.md) recommends. The folder
  trees in [workspace](workspace.md) and [lifecycle](lifecycle.md) are for a
  fresh start.
- **Pausing.** Because `paused` is not read by either trigger, the author has
  to turn the triggers off to pause. Build the check from the start.
- **Finished turns once ran again.** Before the bridge refused it, a second
  dispatcher re-ran a finished first turn and overwrote its session ID. Atomic
  claim did not stop it, because the turn had been put back in the queue.
- **Issues.** Some threads have no issue. Nothing enforces it yet.
- **State file.** The author's file also has old fields that nothing in the
  script uses.
- **The claim gate is new.** Before it, a second conductor started a read-only
  run of a task already running (2027-01-01), noticed, and stopped it. The
  [claim gate](dispatch.md#the-claim-gate) went live later that day. What it
  cannot stop is listed [here](dispatch.md#what-the-gate-cannot-stop).

## Keeping this page true

- Change a status here in the same commit as the change that causes it.
- Move something to **Running** only after a real case, and name the case or
  date under "Basis".
- Do not write statuses such as "planned" or "pending" on other pages. Link
  here instead.
