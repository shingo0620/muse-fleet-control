# Architecture

## Components

| Component | Role |
|---|---|
| Muse | Conductor: understands tasks, picks worker and model, judges results, reports |
| Dispatch script | Owns the order of every dispatch and the safety checks; by design, the only thing that starts a worker CLI ([details](dispatch.md), [what is live](status.md)) |
| Fleet panel | Web control surface (phone/web), plus a wearable glance preview |
| Codex CLI | Worker, official binary, ChatGPT subscription login |
| Claude Code | Worker, official binary, Claude subscription login |
| Antigravity CLI (`agy`) | Worker, official binary, Google AI subscription login |
| muse subagents | Worker for tasks that need Muse's own tools/context |
| `gh` CLI | Shared GitHub access for the whole fleet |

## Task flow

1. Owner submits a task in the panel (global form, or from a worker's
   detail page where the worker is preselected).
2. The panel backend saves the queued task and **spawns a conductor agent
   immediately** — no waiting for a polling interval.
3. The conductor runs the [dispatch script](dispatch.md), which has it claim
   the task atomically, asks it for the judgement calls, checks the worker,
   and starts the worker CLI headlessly (stdin redirected from `/dev/null`;
   without this, some CLIs hang waiting for input). Without proof of the
   claim, nothing starts.
4. On completion the conductor writes the summary, and the script makes sure
   the result and token usage reach the panel; failures report the reason.
5. A **zero-token queue watch** is the safety net. A script hook reads the
   queue every 2 minutes, read-only, and wakes the conductor only for work
   nobody picked up: a claimable queued task, an unhandled stop request, or
   an expired lease. It waits 2 minutes first, so the normal wake-up path
   goes first. It never claims tasks or starts workers; the conductor it
   wakes runs the same script. An unhandled item is raised again after 10, 20 and
   40 minutes, then goes quiet. Repeated read failures also wake the
   conductor, so the watch cannot fail silently.

   It also covers **unattended tasks**: ones dispatched by a patrol or a
   wake-up, with nobody waiting in a chat. The request ID marks them (a
   notification ID or an `auto-` prefix). If such a task ends and 10 minutes
   pass with no follow-up, the watch wakes the conductor once. A later turn in
   the same thread, a task named `auto-<task id>-…`, or an archived thread
   counts as a follow-up. Tasks dispatched from a chat, and tasks the owner
   stopped, never trigger this.

## Resource constraints

The host VM has roughly 600 MB of available RAM. Consequences:

- No resident orchestration daemon, no Electron apps.
- Workers run one task at a time per CLI; heavy parallelism is queued.
- The panel is a hosted web app, not a process on the VM.

## Authentication model

Each worker CLI is logged in once by the owner (device-code / OAuth flow)
and keeps its own login state on the VM. The conductor never sees or
handles passwords, tokens, or login callback addresses
([rule 3](../SECURITY.md#credentials)). `gh` is logged in the same way and shared by
all workers.

> Note on Claude Code: only the genuine official binary with the owner's
> own login is used. Third-party harnesses impersonating Claude Code to
> draw on subscription quota are prohibited by Anthropic and are not used.
> Dispatch volume is kept low.
