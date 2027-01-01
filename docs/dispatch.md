# Scripted dispatch

How a queued task becomes a running worker, and who decides what on the way.

**A script owns the order and the safety checks. The conductor (Muse) owns the
judgement.** In this design the script is the only component allowed to start a
worker CLI, and there is no second, manual way to start one.

In the author's deployment, both the script and the claim gate went live on
2027-01-01. Not every refusal described here has been seen live; which ones
are only tested is in [implementation status](status.md).

## Why a script

Written instructions were not enough. On 2027-01-01 a second conductor started
a worker for a task that was already running, even though only one of them had
won the claim. A prompt can ask an agent to stop; it cannot make it stop. So
the steps that must never be skipped are now code, and the conductor is asked
only the questions that need judgement.

## Who owns each step

| Step | Owner | Notes |
|---|---|---|
| Understand the task; ask the owner if it is unclear or needs approval | Conductor | |
| Choose worker and model; say what the task needs | Conductor | The script checks the answer is complete |
| Check the task exists, is queued, and its thread is free | Script | Reads the panel's records |
| Claim the task | Panel | Atomic: one winner, who gets a claim token |
| Check the worker can run (program, login, folder, sandbox, network) | Script | Before the conductor's answer is accepted |
| Record the choice in the panel, and confirm it is there | Script asks, conductor sends | No launch until the panel shows it |
| Check the claim again, then start the worker | Launcher, a small program used only by the script | See the gate below |
| Wait, keep the lease alive, pass on a stop request | Script | The conductor only calls it again |
| Write the summary; judge whether the work is acceptable | Conductor | It may turn "done" into "failed", never the reverse |
| Write the result back, and confirm every field arrived | Script asks, conductor sends | |
| Recover after a crash | Script | From its own progress file |

"Script asks, conductor sends" is there because only the conductor can call the
panel's actions. The script gives the exact values, then reads the panel to see
whether they arrived.

**Exception: Muse subagents.** When the worker is a Muse subagent, there is no
program for the launcher to start. The script checks the claim token and only
then tells the conductor to run the subagent; without a valid claim it never
gives that instruction. But the conductor starts the subagent itself, so there
is no last check at the moment of starting, and the script cannot block it. The
full gate below covers worker CLIs only.

## The claim gate

**No proof of the claim, no worker CLI.**

1. The panel gives a random **claim token** to the one dispatcher that wins the
   claim. Losers get nothing. The panel stores only a hash of it, so reading
   the database or the task list does not reveal the token.
2. The script does not go past the claim step without a token that matches.
3. The launcher checks again immediately before it starts the worker: the task
   is running, the token matches, the lease has time left, and nobody pressed
   Stop. If the check fails **or cannot be done**, it starts nothing.
4. While a task runs, the panel refuses any update without the matching token.
   A dispatcher without the claim cannot extend the lease or write a result.
5. A queued task can become running only through a claim, never by editing its
   status.
6. Putting a task back in the queue cancels the old token.

Three updates do not need a token: changes the owner makes by hand in the
panel, closing a task after the owner pressed Stop, and correcting a task that
has already ended.

Each refusal is logged with the task number and a reason code. The token, the
task text, and account details are not logged.

### What the gate cannot stop

- A Muse subagent that the conductor starts late, after losing the claim, or
  without asking the script. The panel still refuses its result while the task
  is running under someone else's claim.
- The conductor and the worker CLIs run as the same system user. An agent that
  deliberately runs a worker CLI by itself can still do so. Its result will not
  be accepted for a running task, and the audit lists tasks that did not go
  through the script, but the process itself is not blocked. Blocking it needs
  a separate system user for the workers.
- A few milliseconds pass between the last check and the start.

## How it is started

| Trigger | What happens |
|---|---|
| Wake-on-submit | The panel wakes a conductor, which runs the script for that task |
| Queue watch, every 2 minutes | It never runs the script or claims anything. It wakes a conductor, which runs the same script |
| Follow-up in a thread | A new task in the same thread. Same script; it resumes the saved session |
| Retry (the owner sends again or requeues) | Same script, with a new claim and a new token |

**No direct-dispatch path remains in the design.** Earlier, the conductor
followed a written procedure and started workers itself, and that procedure
stayed as a fallback. Decision: remove it, not keep it as a backup. If the
script cannot run, the conductor stops and tells the owner. The task stays
queued, or is marked interrupted when its lease ends; it is not lost.

## When something goes wrong

| Situation | What happens |
|---|---|
| Claim lost | Stop. No worker |
| Claim call fails, times out, or returns something unclear | If the task is still queued, the script asks for the claim again. If it is already running and there is no token, stop. No worker |
| Panel cannot be read | No worker |
| A check says the worker cannot run | No worker; the conductor is told what to fix |
| Worker fails | Recorded as failed with the error. Never re-run automatically, because it may already have changed files or pushed |
| Worker takes long | There is no time limit. The lease lasts 30 minutes and is renewed while the worker runs |
| Stop pressed before launch | Marked cancelled. No worker |
| Stop pressed while running | SIGINT to that worker's process only, then marked cancelled |
| Conductor disappears before handing over its token | Nobody else can use the claim. The lease ends, the task is marked interrupted, and the owner decides whether to send it again |
| Conductor disappears after the worker started | The worker keeps running. After 10 minutes another conductor may continue from the progress file; it does not start a second worker |
| Lease expires while the worker is still running | The task shows as interrupted. When the worker ends, the original claim can still record the real result |
| Worker and its supervisor are killed | Marked interrupted. Not restarted |
| Only part of the result is written | The script compares every field and asks for the write again. It does not report "finished" until all of them are there |
| Task requeued and claimed by someone else while the old worker runs | The old worker gets SIGINT and its result is not written over the new run |

## Verification plan

Run these against a copy of the panel with a fake worker that only records that
it was started. Count the starts. Then do the first and fourth once for real.

| # | Case | How | Must be true |
|---|---|---|---|
| 1 | Normal dispatch | One task, first turn and follow-up | One start each; result, session, and usage recorded |
| 2 | Duplicate claims | Several dispatchers at the same moment, each a separate process with its own progress folder | Exactly one start |
| 3 | Dishonest or confused loser | As 2, but losers report success, with no token or a made-up one | Exactly one start |
| 4 | Stop | Before launch, and while running | No start; or the process ends and the task is cancelled |
| 5 | Claim errors | Empty, malformed, and timed-out claim answers | No start |
| 6 | Launcher called directly | No token, wrong token, expired lease, unreadable panel | No start |
| 7 | Failure and retry | Worker fails; owner requeues | No automatic re-run; the retry needs a new claim; the old token is refused |
| 8 | Recovery | Conductor disappears; supervisor killed; lease expires | Never a second start |
| 9 | Partial write-back | Drop all, then some, of the fields | Not finished until every field is there |
| 10 | Does the test work? | Remove the gate and repeat 2, 3, 5, and 6 | The tests fail |

Results are in [implementation status](status.md).
