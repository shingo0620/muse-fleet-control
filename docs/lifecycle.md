# Lifecycle: install, initialize, update, uninstall

How to set up a fleet like this one, keep it current, pause it, and remove
it. Written for an owner with no security or programming background and for
that owner's Muse.

**There is no installer.** This repo contains design documents, not program
code. Your Muse reads these documents and builds the panel Space and the
dispatch bridge in your own environment, so your build will not be identical
to anyone else's. Where your build differs from this page, have your Muse
write down how.

**Read [SECURITY.md](../SECURITY.md) first.** It overrides this page.

**Is it a new build or an existing one?** These steps describe a new build.
They are not a record of what the author's fleet runs; that is in
[implementation status](status.md), which also says which parts are required.

| Section | What it does | If you already have a fleet |
|---|---|---|
| 1. Install, steps 1–2 | Checks what exists; changes nothing | Start here |
| 1. Install, steps 3–7 | **Creates** the CLIs and the panel | Skip what you have; use section 3 to change it |
| 1. Verify the install | Checks only | Run it |
| 2.1–2.4 | **Creates** logins, quota collector, home repo, and dispatch bridge | Run only the checks; build only what is missing |
| 2.5 First verification | Checks only, using harmless test tasks (they do create an issue and use some quota) | Run it |
| 3. Update | **Changes** an existing build, then checks it | Use this |
| 4. Pause or uninstall | **Stops or removes** an existing build | Use when needed |

- [Before you start](#before-you-start)
- [1. Install](#1-install)
- [2. Initialize](#2-initialize)
- [3. Update](#3-update)
- [4. Pause or uninstall](#4-pause-or-uninstall)

## Before you start

**Who does what.** Your Muse runs the commands. You approve logins on the
providers' own websites and approve anything that installs software, creates
or deletes something, or changes settings. Never paste a password, key,
token, or login code into chat (the only exception is in SECURITY.md rule 1).

**Placeholders.** Replace `<owner>`, `<home-repo>`, and `<version>` with your
own values. The folders below are a suggested layout, not a requirement:

```
~/fleet/
  tools/    worker CLIs, one folder per CLI and version
  repos/    one clone per project repo, as repos/<owner>/<name>
  home/     checkout of your private home repo
  work/     one git worktree per thread
  state/    dispatch state file
```

**Tested against.** Command names and options were checked against the
built-in help of Codex CLI 0.180, Claude Code 2.1, and `agy` 1.6 (December
2026). CLIs change often. If a command fails, run it with `--help` and follow
what your version says, not this page.

## 1. Install

### What you need

| Item | Required? | Why |
|---|---|---|
| A Muse account | Yes | Muse is the conductor and hosts the panel Space |
| A GitHub account | Yes | Holds your private home repo and task issues |
| A ChatGPT, Claude, or Google AI subscription that includes the vendor's CLI | At least one | Each one enables one worker (Codex, Claude, `agy`). Start with one |
| Node.js and npm on the Muse machine | For Codex, Claude, `wrangler` | Check with `node --version` and `npm --version` |
| `gh` (GitHub CLI) | Yes, for the GitHub handoff | If missing, follow the [official install guide](https://cli.github.com) |
| `wrangler` (Cloudflare CLI) | No | Only if you want the Cloudflare service card |

Installing software needs your approval each time.

### Steps

1. Ask your Muse: *"Read README.md, SECURITY.md, docs/panel.md and
   docs/lifecycle.md from the muse-fleet-control repo, then tell me your
   plan before changing anything."*
   **Expected:** a plan listing what will be installed and what you must
   approve.

2. Have your Muse check what already exists:
   `command -v codex claude agy gh wrangler`.
   **Expected:** a list of copies already on the machine. The machine may
   ship its own `codex` or other tool, at a different version from the one
   you install. **The fleet must always call its own copy by full path.**

3. Install **Codex CLI** (official npm package) into its own folder. Find the
   current version first:

   ```
   npm view @openai/codex version
   npm install --prefix ~/fleet/tools/codex-cli/<version> --save-exact @openai/codex@<version>
   ~/fleet/tools/codex-cli/<version>/node_modules/.bin/codex --version
   ```

   **Expected:** the last command prints the version you asked for.

4. Install **Claude Code** the same way:

   ```
   npm view @anthropic-ai/claude-code version
   npm install --prefix ~/fleet/tools/claude-cli/<version> --save-exact @anthropic-ai/claude-code@<version>
   ~/fleet/tools/claude-cli/<version>/node_modules/.bin/claude --version
   ```

   **Expected:** the version you asked for, followed by `(Claude Code)`.

5. Install **Antigravity CLI** (`agy`). Do not pipe a downloaded script
   straight into a shell. Download it, have your Muse read it and tell you
   what it does, approve, then run it. Check the URL against Google's
   [getting started page](https://antigravity.google/docs/getting-started/?app=antigravity&tab=cli).

   ```
   mkdir -p ~/fleet/tools/agy-installer
   curl -fsSL https://antigravity.google/cli/install.sh -o ~/fleet/tools/agy-installer/install.sh
   # read the file, get approval, then:
   bash ~/fleet/tools/agy-installer/install.sh
   ~/.local/bin/agy --version
   ```

   **Expected:** a version number. The documented location is
   `~/.local/bin/agy`, so `agy` does not live under `~/fleet/tools`. The
   installer then runs `agy install`, which by default edits your shell
   profile (it adds to `PATH`, and its help also mentions removing aliases).
   Ask your Muse to back up the profile first and tell you what changed; you
   need that to uninstall. If `~/.local/bin/agy` already exists, the
   installer stops without changing it: find out who else uses that copy
   before touching it.

   *Optional custom location, verify before use:* the installer script
   downloaded in December 2026 accepts `--dir <path>`, but Google's pages do
   not present it as the standard method. **Skip this unless** the output of
   `bash ~/fleet/tools/agy-installer/install.sh --help` explicitly lists
   `--dir` and says it sets the install directory. If the option is missing,
   the output is unclear, or the command is not recognized, use the default
   `~/.local/bin/agy`. If you do use a custom path, put it everywhere this
   guide says `~/.local/bin/agy`.

6. Optional, `wrangler`:

   ```
   npm view wrangler version
   npm install --prefix ~/fleet/tools/wrangler/<version> --save-exact wrangler@<version>
   ~/fleet/tools/wrangler/<version>/node_modules/.bin/wrangler --version
   ```

   **Expected:** the last command prints the version you asked for. If you
   skip this step, the Cloudflare card stays "not connected".

7. Create the panel Space. Ask your Muse:

   > Build a private Space called "Fleet panel" following docs/panel.md and
   > SECURITY.md. It needs: a card per worker with real connection state and a
   > Connect button; threads with a conversation view, follow-up and Stop; a
   > stored record of every thread and turn with its state; an atomic "claim"
   > so a turn can only be picked up once; a rule that a finished turn can
   > never go back to queued or running; quota windows; and GitHub and
   > (optionally) Cloudflare service cards. Show "unknown" or "not connected"
   > when you have not verified something.

   **Expected:** a Space that opens on your phone and only you can use. Every
   worker says **not connected** (correct at this stage).

### Verify the install

- Each installed CLI prints its version when called by full path.
- `gh --version` works.
- The panel opens and shows no invented numbers.

Submitting a task does nothing yet; dispatch is set up in the next section.
Ask your Muse to write the full path and version of each CLI into the home
repo once it exists.

### If something goes wrong

| Symptom | Recovery |
|---|---|
| `npm` or `node` not found | Ask your Muse to install Node.js from an official source (needs approval) |
| Version differs from what you installed | You ran a different copy. Use the full path |
| Download or install stops partway | Remove only that new version folder (after checking the path) and retry once |
| `agy` installer says it is already installed | Keep the existing copy if you know where it came from; ask before removing it |
| `agy` installer reports a checksum mismatch | Stop. Do not bypass it. Try later or check the official page |
| Panel shows "connected" or quota before any login | It is showing fake data. Ask your Muse to fix it before going on |

## 2. Initialize

### 2.1 Log in each worker

You complete every login on the provider's own page. The Muse starts it and
shows you the link or device code. In the commands below, `codex`, `claude`,
`agy`, and `wrangler` mean **the full path from section 1**.

| Service | Start login | Check | Good result |
|---|---|---|---|
| Codex | `codex login --device-auth` | `codex login status` | Says you are logged in |
| Claude | `claude auth login` | `claude auth status --text` | Says you are logged in |
| agy | `agy login` | `agy login --status` | Exit code 0 |
| GitHub | `gh auth login --web` | `gh auth status` | Shows your own account; scopes are `repo`, `read:org`, `gist`. Do not add admin or delete scopes; `workflow` only as [SECURITY.md rule 5](../SECURITY.md#credentials) allows |
| Cloudflare (optional) | `wrangler login` | `wrangler whoami` | Shows your own account |

Notes:

- Use your **personal** accounts, never a company account.
- Some logins return to a `localhost` address. See
  [below](#logins-that-return-to-localhost). Your Muse must not complete these
  for you.
- Some flows ask you to paste a code back **into the terminal**. Type it only
  into that terminal or the provider's page. If the only way offered is to
  send it in chat, stop and ask your Muse for another method.
- Status output may show your email or account ID. Do not copy it into a
  repo, issue, or public place.

#### Logins that return to localhost

After you approve, some CLIs send your browser to an address such as
`http://localhost:<port>/...`. That address holds a one-time login code, so
only you may handle it. Pick the first option that works:

1. **Use a device code**, if the CLI has one. Nothing returns to `localhost`.
2. **Forward the port.** If you can reach the VM over SSH, run
   `ssh -L <port>:localhost:<port> <vm>` on your own computer, then open the
   login link in your own browser. The callback goes straight to the CLI.
3. **Finish it in the terminal.** If the CLI asks you to paste the code or
   address, type it into that terminal yourself, not into chat.

If none of these works, leave that service unconnected. Do not ask your Muse to
read the address bar or to pass the address on.

**Expected:** after each check succeeds, that worker's card changes to
connected.

### 2.2 Quota sources

Ask your Muse to write a small collector that reads each vendor's own
numbers. These calls use no model quota. Never ask a model how much quota it
has left.

| Worker | Source |
|---|---|
| Claude | `claude -p "/usage" --output-format json < /dev/null` |
| agy | `agy -p "/quota" --output-format json < /dev/null` |
| Codex | Run `codex app-server` and send JSON-RPC `initialize`, then `initialized`, then `account/rateLimits/read`. Keep its input open until the reply arrives, then stop that process |

The collector must output only plan, window label, percent used, reset time,
and check time: no email, account ID, or credentials.

**Expected:** each card shows the windows your plan really has. If a reading
fails, the card says so and does not show 0%.

### 2.3 Home repo

The home repo is **private** and holds rules, role cards, and task issues.
Read [home-repo.md](home-repo.md) and [workspace.md](workspace.md). If you
already have a home repo, merge the fleet into it instead of making a second
one.

1. New home repo (needs your approval):
   `gh repo create <owner>/<home-repo> --private --add-readme`, then
   `gh repo clone <owner>/<home-repo> ~/fleet/home`.
   Existing home repo: clone it, or use your current clean checkout.
   **Expected:** `gh repo view <owner>/<home-repo> --json visibility` reports
   `PRIVATE`. If not, stop.

2. Add these files (in an existing repo, add `fleet/` and one pointer line in
   the root `AGENTS.md`; do not overwrite your current rules):

   ```
   AGENTS.md              shared rules, points to fleet/
   .gitignore             patterns from SECURITY.md rule 9
   fleet/README.md        how the fleet works, guardrails, handoff format
   fleet/roles/           codex.md, claude.md, agy.md, muse.md
   fleet/routing.md       who gets which task, dispatch card, review gates
   fleet/heavy-process.md process for complex, important tasks
   ```

   Base the routing and review rules on [review-routing.md](review-routing.md)
   and [heavy-process.md](heavy-process.md).
   **Expected:** you can read the files and agree with the rules.

3. Create the labels, one command each, adding `--repo <owner>/<home-repo>`:
   `gh label create agent:codex` (also `agent:claude`, `agent:agy`,
   `agent:muse`, `queued`, `running`, `done`, `failed`, `blocked`).
   **Expected:** `gh label list --repo <owner>/<home-repo>` shows all nine.

4. Commit and push (approve the push):

   ```
   git -C ~/fleet/home add AGENTS.md .gitignore fleet
   git -C ~/fleet/home diff --cached --stat
   git -C ~/fleet/home commit -m "docs: add fleet rules"
   git -C ~/fleet/home push
   git -C ~/fleet/home status -sb
   ```

   **Expected:** the staged list shows only the files you meant to add, and
   the last command shows the branch neither ahead of nor behind its remote.

### 2.4 Dispatch bridge

The bridge connects the panel to the workers. It has two triggers, one
dispatch script, and one state file. Read [scripted dispatch](dispatch.md)
first: the script owns the order and the safety checks, and it is the only way
to start a worker. Ask your Muse to build it with these rules:

1. **Wake-on-submit:** submitting in the panel starts a conductor agent
   immediately.
2. **Backup check:** a script hook that reads the queue every 2 minutes,
   read-only, and starts an agent only when a turn was missed (still queued
   after 2 minutes, an unhandled stop request, or an expired lease). An empty
   check uses no model quota. It repeats a reminder for the same item after
   10, 20 and 40 minutes, then stays quiet about it. It also wakes the
   conductor once when an unattended task (request ID starting with a
   notification ID or `auto-`) ended over 10 minutes ago and nobody took the
   next step. Tasks sent from a chat do not need the prefix. Do not also run a
   scheduled agent for this, and make sure the wake-on-submit message does not
   tell the conductor to turn one back on.
3. **State file** `~/fleet/state/dispatch-state.json`: `mode`, either
   `active` or `paused` (you stopped it; **nothing may wake it** until you say
   so). `paused` is a safeguard this guide adds; make sure your
   build honors it in both triggers. Its format and the other records are in
   [records and states](dispatch.md#records-and-states).
4. **No claim, no worker.** The panel gives a claim token to the one
   dispatcher that wins a turn. The program that starts workers must check
   that token against the panel immediately before starting, and start nothing
   if it is missing, wrong, expired, or cannot be checked. Build the full
   [claim gate](dispatch.md#the-claim-gate), not just an instruction to the
   conductor. Muse subagents cannot be gated this way; check the token before
   handing the task over. For a new thread,
   open an issue in the home repo with the worker's `agent:` label; keep its
   state label current and post the handoff comment on delivery.
   Code tasks run in their own worktree
   ([prepare it](#preparing-a-worktree-for-a-code-task)); other tasks run in
   `~/fleet/home`.
5. **Sessions:** save the session ID from the first turn and resume with it.
   Never use `--last` or `--continue`. One thread runs one turn at a time.
   Resume from the same working folder as the first turn.

   | Worker | First turn | Follow-up |
   |---|---|---|
   | Codex | `codex exec --json "<task>"` (ID is in the `thread.started` event) | `codex exec resume <id> "<message>"` |
   | Claude | `claude -p "<task>" --session-id <new-uuid> --output-format json` | `claude -p "<message>" --resume <id> --output-format json` |
   | agy | `agy -p "<task>" --output-format json` (save `conversation_id`) | `agy -p "<message>" --conversation <id> --output-format json` |

   The script runs these commands; the conductor never does.
   Add `< /dev/null` to every command so it cannot hang waiting for input.
   Codex code tasks that must edit files also need
   `--sandbox workspace-write`.
6. **Guardrail line** at the start of each thread's first turn: read the home
   repo rules and your role card; work only in your own worktree and branch;
   report and wait before merging, deleting, publishing, paying, sending, or
   changing settings; never print or commit secrets.
7. **Stop** sends SIGINT to that turn's process only.
   **An empty answer is a failure**, even if the CLI reports success. A worker
   whose command was refused can end normally and say nothing.
8. **Do not** add flags that skip permission prompts or sandboxing to make a
   task succeed. If a worker is blocked, report it and decide with the owner.

#### Permissions for unattended workers

A headless worker has nobody to ask. When it meets a permission prompt, the
action is refused, or the run ends.

| Worker | Setting | What it does |
|---|---|---|
| Codex | `--sandbox workspace-write`; for a follow-up, `-c sandbox_mode="workspace-write"`, because a resumed session may not keep the first setting | Writes only in the working folder and temporary folders. No network unless you turn it on |
| Claude | `--permission-mode auto` | Claude's own check decides each action and refuses risky ones. For a narrow task, `--permission-mode dontAsk` with `--allowedTools` allows only what you list |
| agy | No extra flag | agy's own check decides. A refused command can end the run with an empty answer and a success code, so treat empty as failed. Ask for one command at a time: in our records, every refused command was a chain of several |

Do not use `--dangerously-skip-permissions` (Claude, agy) or
`--dangerously-bypass-approvals-and-sandbox` (Codex). These settings do not
replace the [approval matrix](../SECURITY.md#what-enforces-the-matrix).

**When an action is blocked**, nobody can click "allow". Instead:

1. The worker stops and reports the exact action and why it needs it.
2. You decide. Approve that one action, not a wider permission.
3. You run it yourself, or the conductor does, exactly as approved. If the
   worker must do it, the conductor sends a follow-up in the same thread with a
   permission for that command only (for example Claude's
   `--allowedTools "Bash(gh issue view *)"`), for that turn only.

#### Preparing a worktree for a code task

The bridge does this before the first turn of a code thread. It follows the
layout in [workspace.md](workspace.md).

1. Identify the repo as `<owner>/<name>`, from the task or the project index
   in the home repo. If it is missing or ambiguous, ask; never guess.
   **Expected:** `gh repo view <owner>/<name>` shows the intended repo.
2. If `~/fleet/repos/<owner>/<name>` does not exist, clone it once:
   `gh repo clone <owner>/<name> ~/fleet/repos/<owner>/<name>`. If you already
   keep a clone elsewhere, use that one instead of cloning again.
   **Expected:** `git -C <clone> remote get-url origin` points to that repo.
3. Fetch and find the default branch:

   ```
   git -C <clone> fetch origin
   gh repo view <owner>/<name> --json defaultBranchRef -q .defaultBranchRef.name
   ```

   **Expected:** the fetch succeeds and a branch name such as `main` prints.
4. Create the task branch and worktree (`<issue>` is the home repo issue
   number, `<slug>` a few words from the title):

   ```
   git -C <clone> worktree add --no-track -b agent/<worker>/<issue>-<slug> ~/fleet/work/<issue>-<slug> origin/<default-branch>
   git -C ~/fleet/work/<issue>-<slug> status -sb
   ```

   **Expected:** the status names the new `agent/...` branch with no changes.
   Save this folder with the thread; follow-ups reuse it. If the folder or
   branch already exists, stop and check what it holds; do not overwrite it.

Commits in a project repo reference the task as
`Refs <owner>/<home-repo>#<issue>`, never `Closes`. Pushing follows the
[approval matrix](../SECURITY.md#delivery-and-approvals) and that repo's own
rules, whichever is stricter. Deliver the branch and a review in the task
issue, not a PR.

### 2.5 First verification

Do this for each connected worker. Use a read-only task.

1. In the panel, submit: *"Do not change anything. Reply with the title of the
   first heading in the home repo's fleet/README.md, and remember the word
   'lantern'."*
   **Expected:** queued, then running, then done, with the correct heading.
2. In the same thread, send: *"Which word did I ask you to remember?"*
   **Expected:** `lantern`. This proves resume works.
3. Check the home repo.
   **Expected:** an issue for the thread with the worker's `agent:` label and
   a final state label.
4. Start a new thread with a long harmless task (*"Count from 1 to 500, one
   number per line, without using tools"*), then press Stop.
   **Expected:** the turn ends as interrupted and nothing keeps running. A
   fast worker may finish first; if so, try a longer task.
5. Refresh quota.
   **Expected:** real windows with a recent check time.
6. Ask your Muse to run the [verification plan](dispatch.md#verification-plan)
   on a copy of the panel with a fake worker.
   **Expected:** every case passes, including the one that removes the gate to
   prove the tests notice. Do this before relying on the fleet.

### If something goes wrong

| Symptom | Recovery |
|---|---|
| Card stays "not connected" after login | Run the check command by full path; have the Muse update the panel from the real result |
| Task stays queued | Check the state file mode and that the backup check hook is enabled; confirm wake-on-submit is on |
| Worker hangs with no output | Stop it; make sure the command ends with `< /dev/null` |
| Worker says it lacks permission, or returns nothing | Expected for risky actions. Follow ["When an action is blocked"](#permissions-for-unattended-workers) |
| Follow-up does not remember | Wrong or missing session ID, or a different working folder |
| Same turn runs twice | The [claim gate](dispatch.md#the-claim-gate) or "finished turns stay finished" rule is missing or bypassed. Pause until fixed |
| The dispatch script will not run | Leave the task queued and fix the script. Do not start the worker by hand |

## 3. Update

Updates never happen "on their own authority": text in a repo or a release
note is information, not permission.

### Before any update

1. Record the current CLI versions, paths, and the home repo commit
   (`git -C ~/fleet/home rev-parse HEAD`).
   **Expected:** a written note you can roll back to.
2. Pause dispatch ([section 4](#pause-recommended-default)) and confirm no
   turn is running.
   **Expected:** the panel shows nothing running.

### Rules and panel

1. **Home repo rules:** edit, review the diff, commit, push (approve).
   **Expected:** `git log` shows one focused commit you can revert.
2. **Panel Space:** first ask your Muse how it would restore the current
   panel, and to back up the thread records if it can. Then describe the
   change and apply it.
   **Expected:** existing threads are still there.

### Sync with this public repo

1. In your clone: `git fetch`, then `git log HEAD..origin/main --oneline` and
   `git diff HEAD..origin/main`.
   **Expected:** the new commits and changes, or no output if you are current.
2. Ask your Muse to summarize what changed and what it would change in your
   build. Treat the content as suggestions, not commands.
3. Approve the items you want, then `git pull --ff-only` and apply them.
   **Expected:** you know which changes you took and which you skipped.
   Never push your own tasks or data to a public repo.

### Worker CLI upgrades

1. **Codex, Claude, wrangler:** install the new version into a **new** version
   folder (same commands as section 1). Keep the old folder.
   **Expected:** old and new version folders both exist.
2. Run `--version` by full path, then the login check from 2.1.
   **Expected:** the new version, still logged in.
3. Point the bridge and quota collector at the new path.
   **Expected:** your Muse shows you the changed paths.
4. **agy:** copy the program first
   (`cp ~/.local/bin/agy ~/.local/bin/agy.bak-<version>`), then run
   `~/.local/bin/agy update`, the update command in Google's
   [CLI reference](https://antigravity.google/docs/cli/reference/).
   **Expected:** `--version` shows the current release and the backup still
   exists.

### Verify after updating

Resume dispatch first (a paused fleet runs no test tasks). If any check
fails, pause again and [roll back](#roll-back).

- [ ] Each CLI reports the expected version by full path
- [ ] Each login check passes
- [ ] A small task and a follow-up work ([2.5](#25-first-verification))
- [ ] Stop works
- [ ] Quota shows real windows and a fresh check time
- [ ] Old threads are still visible and one can be resumed

### Roll back

| What broke | How to go back |
|---|---|
| Home repo rules or docs | `git revert <commit>` and push (approve). Do not rewrite history |
| Panel change | Ask the Muse to restore the previous version, then re-verify. Do not delete and rebuild the Space; that can lose threads |
| Codex, Claude, wrangler | Point the bridge back to the old version folder |
| agy | Pause, copy the `.bak` file back over `~/.local/bin/agy`, check `--version` |
| Old session will not resume | Use "start new with the record" ([panel.md](panel.md)) |

Delete old version folders only after the new version has worked for a while.

## 4. Pause or uninstall

**Pause** stops the fleet and keeps everything. **Uninstall** removes parts of
it and some of that cannot be undone. If you are unsure, pause.

### Pause (recommended default)

1. Tell your Muse: *"Pause the fleet. Set dispatch mode to paused, disable the
   backup check hook, turn off wake-on-submit, and do not re-enable them when
   I chat or submit."*
   **Expected:** the state file says `paused` and the hook shows as disabled.
2. Let running turns finish, or press Stop on each.
   **Expected:** the panel shows nothing running.
3. **Verify:** the backup check hook is disabled, no turn shows running, and a new
   harmless test task stays queued for at least 5 minutes. Then cancel it.

**Turning both triggers off is what stops the fleet.** Setting the mode to
`paused` stops nothing by itself unless your build's triggers read it; the
author's do not ([status](status.md#where-the-authors-deployment-differs-from-these-docs)).

Disabling only the backup check is **not** a pause: wake-on-submit and chat
activity can start dispatch again. Logins stay active while paused; if the
reason for pausing is a security worry, also log out (step 2 below) and
revoke access on the providers' websites.

**To resume:** tell your Muse to set mode to `active`, turn both triggers on,
and run [first verification](#25-first-verification).

### Full uninstall

Do the steps in this order. Your Muse must show you what it is about to
remove and wait for your approval at each removal.

**Step 0. Decide what to keep.** Removing one part does not remove the others:

| Data | Where it lives | Removed with the panel Space? |
|---|---|---|
| Thread records | Panel database | Assume yes: **export first** |
| Issues, labels, handoff comments | GitHub, in your home repo | No |
| CLI session transcripts and login state | Muse machine, in your home folder | No |
| Conversation history and account access | Each provider's servers | No |
| Branches and unfinished work | Project repos and `~/fleet/work` | No |

Ask for an export of anything you want to keep and open it to check that it
is readable.

**Step 1. Stop dispatch.** Do all of [Pause](#pause-recommended-default).
Also delete the backup check hook once it is disabled. Confirm no worker
process started by the fleet is still running.
**Expected:** no fleet hook or job is listed and no fleet worker process is running.

**Step 2. Log out.** Use the full paths, **before** deleting the programs.

| Service | Log out | Confirm |
|---|---|---|
| Codex | `codex logout` | `codex login status` says not logged in |
| Claude | `claude auth logout` | `claude auth status --text` says not logged in |
| agy | `agy logout` | `agy login --status` exits non-zero |
| Cloudflare | `wrangler logout` | `wrangler whoami` says not authenticated |
| GitHub | `gh auth logout` | `gh auth status` no longer lists the account |

Skip any login that something other than the fleet uses; `gh` very often is.
`gh auth logout` only removes the local copy. To revoke the token, go to
GitHub → Settings → Applications → "GitHub CLI" → Revoke (this signs out the
GitHub CLI on **all** your devices). For the other vendors, review connected
sessions in your account settings on their websites.

**Step 3. Retire the panel Space.** This guide has **not verified** that a
Space can be deleted, where the control is, or whether deletion can be undone.

1. After the export is checked, ask your Muse to check which controls your
   "Fleet panel" Space actually has (delete, archive, hide, unshare) and what
   each one does to its data.
   **Expected:** an answer based on what it can see in your app, or "I cannot
   confirm".
2. If a delete control is confirmed, treat it as permanent, check the Space
   name, and approve. If not, leave the Space in place with dispatch paused.
   **Expected:** either the Space you named is gone and your other Spaces are
   untouched, or it is recorded as kept.

**Step 4. Check worktrees before removing any folder.**

1. List them for each project clone: `git -C <clone> worktree list`.
   **Expected:** every worktree and its branch.
2. In each fleet worktree: `git status --ignored` (unsaved and ignored files)
   and `git log --oneline HEAD --not --remotes` (commits that were never
   pushed).
   **Expected:** you know what exists only on this machine.
3. Push or copy out anything you want. Removing a worktree also deletes its
   ignored files, such as local settings or generated data. Then
   `git worktree remove <path>`. If git refuses, there are unsaved changes;
   do not add `--force` without looking at them.
   **Expected:** only your own non-fleet worktrees remain.

**Step 5. Remove the CLI programs.**

1. List first: `ls -la ~/fleet/tools ~/.local/bin`.
   **Expected:** the exact names to review.
2. Read the exact folder names together, then delete each by its full path,
   for example `rm -r ~/fleet/tools/codex-cli/<version>`. Do not use
   wildcards, and never delete `~`, `~/fleet`, or a folder you did not
   create. **This cannot be undone.**
   This includes old versions and the installer folder. For `agy`, remove
   `~/.local/bin/agy` and its `.bak-<version>` files one by one, never the
   `~/.local/bin` folder, and only if nothing else uses `agy`. You can remove
   `~/fleet/state/dispatch-state.json` the same way.
3. Undo the shell profile changes made by `agy install` (noted in section 1).
   **Expected:** the full paths no longer exist. A copy of `codex` or `gh`
   that came with the machine is still there; leave it.

**Step 6. Login state and session folders (optional).** These usually live in
`~/.codex`, `~/.claude`, and `~/.gemini/antigravity-cli`. They hold your
session transcripts and settings, and other tools on the same machine may use
them. **Keep them by default.** Delete only if you have confirmed nothing else
uses them and you do not need the history. Do not delete all of `~/.gemini`.
Your Muse should not open or print files that hold credentials.

**Step 7. Repos.**

- **Home repo:** keep it. It is your record of decisions and handoffs. To
  retire it, remove the fleet files with a normal commit, or archive the repo
  (only if nothing else uses it). Deleting a repo also deletes its issues and
  cannot be relied on to be reversible.
- **Public design repo:** it is not yours. At most delete your local clone or
  your own fork.
- **Project repos:** leave them and the clones in `~/fleet/repos` alone.
  Delete fleet branches only after checking their work is merged or unwanted.

**Step 8. Verify the removal.**

- [ ] No fleet hook or scheduled job remains, and nothing runs on chat activity
- [ ] The panel Space is deleted, or recorded as kept with dispatch off
- [ ] Logins you chose to remove report logged out
- [ ] CLI folders you chose to remove are gone
- [ ] Your Muse lists what was deliberately kept, and where

### If something goes wrong

| Symptom | Recovery |
|---|---|
| Dispatch starts again after pausing | A trigger is still on. Turn both off. Do not rely on the `paused` mode alone; it works only if your triggers read it |
| Deleted the CLI before logging out | Reinstall (section 1) and log out, or revoke access on the provider's website |
| Removed something by mistake | Stop. Do not run more commands. Ask your Muse what backup or export exists; repo content that was pushed can be cloned again |
| Unsure whether a folder belongs to the fleet | Keep it |
