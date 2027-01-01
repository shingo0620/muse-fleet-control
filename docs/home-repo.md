# Home repo design

The fleet's shared brain is a **private home repo**: one place every agent
session starts from, holding navigation, shared rules, and task issues —
never product code, never secrets.

If the owner already has a home repo (many developers do), **merge the
fleet into it as one domain** instead of creating a second home. Two homes
means two rule sets that will eventually contradict each other. A fleet
section (`fleet/` with rules + role cards, one pointer line in the root
`AGENTS.md`) keeps non-fleet sessions' context clean.

## Rules that earned their place

These come from a home repo that ran for a month across devices and
runtimes before the fleet existed:

- **Identity by remote, path is only a hint.** Index entries name a repo
  by its git remote, never by local path. Paths differ per machine and go
  stale; lookup derives `<root>/<owner>/<repo>` and falls back to a
  shallow scan matching remotes. "Path not found" never means "repo
  doesn't exist".
- **Progressive disclosure.** The root `AGENTS.md` lists domains only;
  details live in per-domain files read on demand. Context is a budget.
- **Fetch before citing.** Before using a project repo as evidence,
  `git fetch` and read from `origin/<default-branch>`. If the working
  tree is dirty or off-branch, don't touch it — report its state instead.
  Agents deciding from stale clones is a real failure mode.
- **Main clone stays clean.** Parallel work happens in worktrees, one
  worktree per concern, one session per worktree. Each repo is cloned
  once per machine.
- **Push authorization is per-repo.** The home repo may allow agents to
  push its own `main` (handoffs shouldn't wait on the owner); other repos
  follow their own rules, defaulting to work branches only. Force-push,
  merging, and branch deletion always need the owner, and so does any push
  to a public repo. See the
  [approval matrix](../SECURITY.md#delivery-and-approvals).
- **Decided rules vs unverified assumptions, kept separate.** A document
  may record hypotheses, but they are labelled unverified with a way to
  test them, and never treated as rules until verified.
- **Task state with executable acceptance criteria.** Long tasks get a
  `STATE.md`: goal, acceptance criteria that can be run or observed,
  explicit out-of-scope, attempt log, handoff notes. Short tasks live as
  issues. The two complement each other.
- **Read-only health check.** One script verifies first-run state, index
  format, and that no secret files are tracked. It writes nothing.
- **AI disclosure headers** on agent-authored docs: model, collaboration
  mode, what the human actually decided.
- **Conventions only when truly cross-repo.** A rule that applies to one
  project belongs in that project's own instruction file, not the home.

## What not to copy

- Runtime-specific orchestration rules (a particular desktop app's
  project model) — keep them scoped to that runtime's section.
- Unverified memory-sync schemes. If a sync mechanism hasn't been
  tested end-to-end, it stays in the unverified list.
- Client or company content. The home repo is personal infrastructure;
  fleet tasks inherit whatever lives there.
