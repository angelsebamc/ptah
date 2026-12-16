# Project config

The project config is `.ptah/ptah.yml` at the project root, created by `/ptah:config`:

```yaml
commands:
  implement:
    review: false
  fix:
    mode: plan

tickets:
  server: claude_ai_Linear
```

## Keys

| Key | Required | Written by | Read by | Meaning |
|-----|----------|------------|---------|---------|
| `commands.fix.mode` | yes | `/ptah:config` | `/ptah:fix` | Fix mode, one of the fix modes in [`vocabulary`](./vocabulary.md). A flag overrides it for one run. |
| `commands.implement.review` | no | `/ptah:config` | `/ptah:implement` | Whether `/ptah:implement` runs `/ptah:review` once the implementation is complete. Unset means `false`. |
| `tickets.server` | no | `/ptah:config` | `/ptah:spec`, `/ptah:review` | Full name of the MCP server that `/ptah:spec <ticket-id>` and `/ptah:review` without a Ptah spec fetch tickets from, and that `/ptah:spec` files a spec on. Unset, `/ptah:spec <ticket-id>` stops and asks for `/ptah:config`, `/ptah:spec` without a ticket can't file the spec, and `/ptah:review` handles it per its Step 3. |

A command changes only the keys it writes and leaves every other key exactly as it was.

## Required keys

A command that checks the config reads `.ptah/ptah.yml` and stops when it can't run on it, telling the user what's wrong and what to run next.

In a linked worktree (`git rev-parse --path-format=absolute --git-dir` and `--git-common-dir` differ), a missing file means `.ptah/` was kept out of git, so say so and name both fixes: `/ptah:config` here, or keep `.ptah/` in git.
