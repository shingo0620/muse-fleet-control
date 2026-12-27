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
