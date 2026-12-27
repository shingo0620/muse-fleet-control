# Fleet panel

The control surface is a hosted web app (a Muse Space), designed
phone-first with a wearable glance preview.

## Fleet status

Three switchable views, preference persisted:

1. **Single card** — one worker at a time, swipe or tap dots to switch.
2. **Card list** — all workers stacked.
3. **Table** — worker / status / last activity.

Cards are minimal: name, status, one activity line. Tapping a card opens
the worker detail page.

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

## Worker detail

- Task list for that worker, newest first.
- Each task expands to full input, output, status, tokens, timestamps.
- A dispatch box pinned at the bottom submits directly to that worker.

## Connection state

Connection state is data-driven and written by the conductor after
verifying each CLI's login. An unconnected worker's card shows only its
name, "not connected" status, and a **Connect** button — tapping it
dispatches the conductor to install/log in/verify that unit. The GitHub
status row behaves the same way.

## Wearable preview

A square glance layout (2-inch class display): worker statuses in a 2×2
grid, queue count, latest task; tap flips to recent tasks. This is the
stage-2 target form factor (Muse Charm / ESP32 gadget), previewed in-app
before hardware exists locally.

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
