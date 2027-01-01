# Muse Fleet Control

A lightweight multi-agent control system built around [Muse](https://muse.ai):
Muse acts as the conductor, dispatching tasks to subscription-backed CLI agents
(Codex, Claude Code, Antigravity) and its own subagents, with a fleet panel
for phone/web control.

> **Status.** Two different things, easy to mix up:
>
> - **This repository** is reference documentation only. It contains no
>   program code and nothing you can install or run.
> - **The author's private fleet** is a working personal prototype, first
>   built on 2026-12-27 and in use since. Its code is not published here.
>
> Which parts are running, tested, or not built yet is listed in one place:
> **[docs/status.md](docs/status.md)**.
>
> This repo contains no credentials, task contents, or personal data; the
> status page describes the private fleet in general terms only. Every agent
> authenticates with its owner's own subscription login.

## Why

Tools like Orca and OpenClaw solve multi-agent orchestration well, but they
assume a desktop-class machine. This system targets the opposite constraint:
a small cloud VM (about 600 MB of available RAM) plus a phone. Everything is
on-demand, nothing heavy stays resident, and the control surface is a web
panel that also previews a glanceable wearable layout.

## Architecture at a glance

```
┌─────────────┐   submit task    ┌──────────────────┐
│ Fleet panel │ ───────────────► │  Muse (conductor) │
│ phone / web │ ◄─────────────── │  dispatch, verify │
└─────────────┘   result/tokens  └────────┬─────────┘
                                          │ headless CLI calls
                          ┌───────────────┼───────────────┐
                          ▼               ▼               ▼
                        Codex           Claude           agy
                     (ChatGPT sub)    (Claude sub)    (Google AI sub)
                                          │
                                     gh CLI (shared)
```

- **Panel submit wakes the conductor immediately** (server-side agent spawn),
  with an atomic task claim so that only one of the wake-up path and the
  backup check gets a given task. By design, a worker cannot be started
  without proof of that claim ([scripted dispatch](docs/dispatch.md);
  [what is live today](docs/status.md)).
- **Zero-token queue watch** as a safety net: a small script reads the queue
  every 2 minutes (read-only) and wakes the conductor only when a task was
  missed, or when an unattended task finished and nobody took the next step.
  An empty check never starts an agent.
- **GitHub as the handoff hub**: task = Issue, handoff = comment,
  delivery = work branch + issue review, no PR
  ([delivery and approvals](SECURITY.md#delivery-and-approvals)), shared
  rules in a home repo's `AGENTS.md`.

## Building your own? Read this first

This repo is meant as a reference for other Muse users. If you are a Muse
building a fleet panel for your user, **[SECURITY.md](SECURITY.md) is
mandatory reading** — it defines the safety boundaries (credentials,
public/private split, approval gates) you must enforce even when your
user has no security background. Owners: the plain-language section in
that file is written for you.
Then follow [the lifecycle guide](docs/lifecycle.md) to set it up (there
is no installer; your Muse builds it from these documents).

## Docs

- [Implementation status](docs/status.md) — what is running, tested, or not built, and what a new build needs
- [Lifecycle](docs/lifecycle.md) — install, initialize, update, pause, and uninstall, step by step
- [Architecture](docs/architecture.md) — components and how a task flows
- [Scripted dispatch](docs/dispatch.md) — who owns each dispatch step, the claim gate, and recovery
- [Design decisions](docs/decisions.md) — what was rejected and why
- [Fleet panel](docs/panel.md) — the control surface
- [Workspace design](docs/workspace.md) — shared workspace / handoff hub
- [Home repo design](docs/home-repo.md) — merging the fleet into an existing home repo
- [Guardrails](docs/guardrails.md) — safety rules for autonomous dispatch
- [Heavy process](docs/heavy-process.md) — design discussion + dual review for complex, important tasks
- [Review routing](docs/review-routing.md) — dispatch card, independent review gates, and model disclosure for everyday work

## Principles

1. **Subscription quota, not API keys** — each worker is the vendor's
   official CLI logged into the owner's own subscription.
2. **On-demand only** — no resident agent processes; workers wake per task.
3. **Honest status** — the panel never shows fake numbers; unconnected
   units say so and offer a one-tap "connect" task instead.
4. **Human merge gate** — agents deliver a work branch and a review in the
   task issue, not a PR; merging, deleting, and settings changes wait for
   the owner. The full list is the
   [approval matrix](SECURITY.md#delivery-and-approvals).
5. **Minimal text** — labels are one word where possible
   (Codex / muse / Claude / agy).
6. **Attention budget** — agents decide small reversible things alone;
   the owner is interrupted only for irreversible, expensive, or truly
   ambiguous decisions. See [SECURITY.md](SECURITY.md).
7. **Attention at the two ends** — in our experience, once agents own
   design and execution, the work quickly outruns what a human can follow.
   So human attention belongs at the two ends: confirming the requirements
   at the start, and judging the outcome and its risks at the end. Agents
   own the middle: they don't interrupt by default, but everything stays
   open to inspection. They must stop and ask before anything irreversible,
   when requirements are ambiguous, or when the work drifts from what was
   agreed — and disclose at the end every trade-off they made on the
   human's behalf. Not interrupting is not hiding; failing to interrupt
   when required is a process failure. See
   [docs/heavy-process.md](docs/heavy-process.md) for how the two ends are
   made concrete (requirement card, one-page ruling sheet).

## License

The text in this repository is licensed under
[Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You may
copy, change, and share it, also commercially, if you give credit and say what
you changed. There is no program code here. Product names and trademarks belong
to their owners.

## Disclaimer

This is a personal, experimental project shared as a reference, not a
product. It may change, break, or stop being updated at any time;
quality is whatever one person's daily use produces. Recommended for
personal tasks only — not production, not client work, not anything
where failure costs someone else money.
No warranty, no support, no liability: if your fleet burns quota,
merges the wrong branch, or develops opinions, that's on you and
your conductor. Subscription terms are between you and each vendor;
using official CLIs with your own subscription is your responsibility
to keep within their rules. Read SECURITY.md before building, and
keep a human gate on anything irreversible.
