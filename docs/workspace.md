# Shared workspace design (planned)

Status: design approved in principle, implementation pending. This page
records the design; the home repo itself is private.

## Three layers

### 1. Home repo — shared brain

A private repo holding the fleet's shared context:

```
fleet-home/
  AGENTS.md       shared rules, single source of truth
  CLAUDE.md       one-line @AGENTS.md bridge
  projects.md     project registry (repo, path, owner agent)
  roles/          one role card per agent
  decisions.md    decision log
```

### 2. Worktree isolation — execution floor

```
~/fleet/
  home/                  home repo checkout
  work/<issue>-<slug>/   one git worktree per thread
  shared/                shared caches symlinked into worktrees
```

Each thread gets its own worktree and branch (`agent/<agent>/<issue>-<slug>`),
so parallel agents physically cannot overwrite each other's files.

### 3. GitHub handoff — task flow

| Concept | GitHub primitive |
|---|---|
| Thread | Issue (body = first turn) |
| Assignee | label `agent:codex` / `agent:claude` / `agent:agy` / `agent:muse` |
| State | label `queued` / `running` / `done` / `failed` / `blocked` |
| Handoff | Issue comment in a fixed format, posted on delivery/decision/archive — not every turn |
| Code delivery | PR (`Refs #n`, never `Closes`), owner reviews and merges |
| Non-code delivery | Conclusion comment; issue closes when the thread is archived, reopens on follow-up |

Handoff comment format:

```
## [<agent>] handoff
- Did:
- Result: PR link / conclusion
- Open / risks:
- Suggested next:
- Tokens:
```

The panel remains the remote control; GitHub is the source of truth.
