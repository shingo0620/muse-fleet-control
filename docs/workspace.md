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
  work/<issue>-<slug>/   one git worktree per task, deleted on completion
  shared/                shared caches symlinked into worktrees
```

Each task gets its own worktree and branch (`agent/<agent>/<issue>-<slug>`),
so parallel agents physically cannot overwrite each other's files.

### 3. GitHub handoff — task flow

| Concept | GitHub primitive |
|---|---|
| Task | Issue (body = brief) |
| Assignee | label `agent:codex` / `agent:Muse` / `agent:agy` / `agent:muse` |
| State | label `queued` / `running` / `done` / `failed` / `blocked` |
| Handoff | Issue comment in a fixed format |
| Code delivery | PR, owner reviews and merges |
| Non-code delivery | Conclusion comment, issue closed |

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
