# Fleet panel

The control surface is a hosted web app (a Muse Space), designed
phone-first with a wearable glance preview.

This page is the design. What is really running, and how we know, is only in
[implementation status](status.md).

## Fleet status

One fleet view: a card list. (An earlier three-view switcher — single
card / list / table — was removed: choice the owner never changes is
clutter. The wearable keeps single-worker swipe, where screen size
forces it.)

## Avatars

Each worker has an original geometric mascot avatar (no vendor logos),
rendered with lightweight SVG + CSS 3D transforms — gradients, soft
ground shadow, squash-and-stretch — not a heavy 3D engine, so phones
stay smooth. Avatars animate by real status: idle breathes and blinks;
working has a per-character motion (visor scan, conducting bounce, head
tilt, orbit speedup); queued looks around; failed droops; unconnected
is grayscale and asleep. Small sizes use simplified motion;
`prefers-reduced-motion` is respected. Avatar hues are identity accents;
the UI primary color stays unified.

## Reading protection

Dispatching a task and background data refreshes must never reset the
screen: view mode, open detail page, scroll position, and expanded
tasks are preserved; new tasks appear in place. A panel that jumps
while the owner reads it is broken, however fresh its data.

## Threads: a remote window onto CLI sessions

Work is organized as threads, not one-shot tasks. The panel mirrors the
original CLI tools' session experience — open a session, converse,
interrupt, resume it later — because the owner already knows that model.
The panel's added value is only information and reminders the terminal
cannot give: how many threads are active, who is waiting on you, quota
and context state, and a completion notice.

- Overview header: "active N · running N · waiting N". Worker cards
  carry their active-thread count; a dot marks threads with unread
  results.
- Soft thread cap: no standing warning. The cap counts only threads
  that are unarchived *and* had a turn in the last 3 days — a thread
  parked for two weeks does not occupy attention (the overview header
  still shows the unarchived total). Only when that recent count
  already exceeds the cap (5) and the owner is about to open another
  new thread does a confirmation appear, with "open anyway" / "see
  list" / "not now". Confirming proceeds as normal (never a hard
  block) and is remembered in the panel database, so crossing the cap
  warns once, not on every new thread; it re-arms only after the
  recent count falls back to the cap or below. "Not now" records
  nothing. "See list" scrolls to the thread list with the draft
  intact, to continue or archive an old thread instead. Continuing
  an existing thread never triggers it. The cap is a named constant,
  tuned by use.
- One thread list, most-recently-used first, waiting threads dotted
  (sorting does not change while you look at it). Archived threads
  collapse at the bottom. Worker detail is the same list filtered.
- Dispatch defaults to a new thread; the same list doubles as the
  resume picker (like `/resume`). Picking a thread locks its worker —
  auto-routing only applies to a thread's first turn.
- Continuation hint: when the draft looks like a follow-up to an old
  thread, one tappable line appears above the dispatch box —
  "↳ Continue '<title>'? Codex · 3m ago". Matching is local and
  free (no model call): strong signals first (same issue/PR number,
  URL, branch, or filename appearing in a thread), then reference
  words ("continue", "just now", "that one too") pointing at the
  most recent thread. Scope is unarchived plus archived within
  30 days; only the best match shows. Tapping opens that thread with
  the draft carried over — sending there continues it, going back or
  ignoring the hint and sending starts new. It never auto-continues
  (a wrong merge pollutes a session irreversibly; a missed hint only
  opens one extra thread), never blocks, and stays away once the
  user has explicitly chosen new/continue or dismissed it for that
  draft. Hint shown/opened/outcome is logged so noisy rules can be
  deleted after a couple of weeks. The conductor only stops to ask
  when a new task is unexecutable without prior context (marked
  waiting, candidate attached); merely similar means proceed as new.
- Thread page is a conversation: your turns and the worker's replies,
  long output folded. The input box always continues that thread;
  while a turn runs, an empty input turns the send button into Stop
  (SIGINT, like Ctrl+C), and typing queues the next turn. Queued
  messages can be taken back and edited.
- Each thread stores the worker CLI's real session id (captured on the
  first turn: Codex `thread.started`, Claude `--session-id`, agy
  `conversation_id`) and follow-ups resume by explicit id, sending only
  the owner's words. Never `--last`/`--continue` — parallel dispatch
  would cross sessions. Same-thread turns queue strictly; different
  threads run in parallel.
- Ended turns are history: the dispatch bridge refuses to move a
  done/failed/interrupted/cancelled turn back to queued/running, and
  refuses to overwrite a thread's recorded session id. Atomic claim alone
  is not enough here, because a requeued turn can be claimed again. Nor does
  it stop an agent that ignores a lost claim, so updates to a running turn
  also need the [claim token](dispatch.md#the-claim-gate). Manual
  requeue stays an explicit owner action, separate from the bridge. All
  allowed changes are in [turn states](dispatch.md#turn-states).
- Stop works like this: request stop → conductor wakes → SIGINT → turn
  settles as interrupted or cancelled → a follow-up resumes the same session.
- Context compaction is the CLI's job; the panel only shows context
  usage where the CLI reports it honestly (>80% gets a hint line, never
  a block, never an estimate dressed as a measurement).
- If a session is gone, the panel says so and offers "start new with
  the record": recent turns plus issue/PR links prefilled into a new
  thread's first message, editable before sending. That is also the
  only path for switching workers mid-topic.
- A menu item copies the resume command so the owner can take over the
  same session in a terminal on the fleet machine.
- Completion/failure notices go through the conductor's chat, at most
  one per turn, and not while the owner is looking at that thread.

## Connection state

Connection state is data-driven and written by the conductor after
verifying each CLI's login. An unconnected worker's card shows only its
name, "not connected" status, and a **Connect** button — tapping it
dispatches the conductor to install/log in/verify that unit. The GitHub
status row behaves the same way.

## Wearable preview

A square glance layout (2-inch class display): one worker at a time,
swipe left/right (or prev/next, dots) between workers, showing avatar,
status, quota windows, and latest task. This is the stage-2 target
form factor (Muse Charm / ESP32 gadget), previewed in-app before
hardware exists locally.

## Quota windows

Subscription users care about windows, not token counts: 5-hour usage,
weekly usage, reset time. Each card shows the worker's real windows as
compact bars (label, used %, thin bar, amber >80%, red >95%, relative
reset time); the detail page adds plan and last-checked time; the
wearable shows each worker's tightest window.

Quota comes from account-level local commands, never from asking a
model: Claude Code `/usage`, Antigravity `/quota`, Codex app-server
`account/rateLimits/read` — all zero model cost, and all work while
that worker is mid-task (separate process). Windows differ by plan
(some are a single long window); display what exists, never fabricate
a split. A refresh button dispatches the conductor to re-collect and
backfill; dispatch also refreshes quota opportunistically.

## Auto-routing

Dispatch defaults to **auto**: the owner describes the task, the
conductor chooses agent and model. Routing weighs task nature first
(code, writing, quick lookup, needs conductor memory), then quota
windows (>80% avoid, >95% reroute), then cost (cheap model for
mechanical work, top model only for hard or irreversible-adjacent
analysis). The decision and its reason are recorded on the task
("auto → Claude · Sonnet (writing task, 5h quota ample)") so routing
is auditable, not magic. Owner-specified workers are never rerouted.

## Service cards

Beyond workers, the panel carries service connection cards (GitHub,
Cloudflare) with the same pattern: data-driven state written by the
conductor after verifying the CLI login, unconnected shows a Connect
button that dispatches the conductor, never a fake "connected".
Connect only starts the login. If a CLI's login returns to a `localhost`
address, the owner completes it; the conductor never reads or passes on
that address ([how](lifecycle.md#logins-that-return-to-localhost)).
Authorize only the owner's personal account, never a company account,
into the fleet.
