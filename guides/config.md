# Project config

The project config is `.ptah/ptah.yml` at the project root, created by `/ptah:config`:

```yaml
commands:
  spec:
    worktree: true
  implement:
    review: false
    tdd: true
  fix:
    mode: plan
    tdd: true

tickets:
  server: claude_ai_Linear

worktrees:
  setup: npm install
  copy:
    - .claude/settings.local.json
```

## Keys

| Key | Required | Written by | Read by | Meaning |
|-----|----------|------------|---------|---------|
| `commands.fix.mode` | yes | `/ptah:config` | `/ptah:fix` | Fix mode, one of the fix modes in [`vocabulary`](./vocabulary.md). A flag overrides it for one run. |
| `commands.fix.tdd` | no | `/ptah:config` | `/ptah:fix` | Whether `/ptah:fix` fixes findings that change behavior test first, with `/ptah:tdd`. `true` or `false`; unset means `false`. |
| `commands.implement.review` | no | `/ptah:config` | `/ptah:implement` | Whether `/ptah:implement` runs `/ptah:review` once the implementation is complete. `true` or `false`; unset means `false`. |
| `commands.implement.tdd` | no | `/ptah:config` | `/ptah:implement`'s subagent | Whether the plan is built test first, with `/ptah:tdd`. `true` or `false`; unset means `false`. |
| `commands.spec.worktree` | no | `/ptah:config` | `/ptah:spec` | Whether `/ptah:spec` creates a branch and a git worktree for each new spec, per [`worktrees`](./worktrees.md). `true` or `false`; unset means `false`. |
| `tickets.server` | no | `/ptah:config` | `/ptah:spec`, `/ptah:review` | Full name of the MCP server that `/ptah:spec <ticket-id>` and `/ptah:review` without a Ptah spec fetch tickets from, and that `/ptah:spec` files a spec on. Unset, `/ptah:spec <ticket-id>` stops and asks for `/ptah:config`, `/ptah:spec` without a ticket can't file the spec, and `/ptah:review` handles it per its Step 3. |
| `worktrees.setup` | no | `/ptah:config` | `/ptah:spec`, `/ptah:plan` | Shell command that gets a new worktree, a spec's or a slice's, ready to work in, such as installing dependencies. |
| `worktrees.copy` | no | `/ptah:config` | `/ptah:spec`, `/ptah:plan` | List of files and folders git ignores that a new worktree needs, relative to the project root. Unset, none are copied. |

A command changes only the keys it writes and leaves every other key exactly as it was.

## Required keys

A command that checks the config reads `.ptah/ptah.yml` and stops if the file is missing, isn't valid YAML, lacks a required key, or gives any key a value its **Meaning** doesn't allow, even a key the command itself doesn't read. Tell the user what's wrong, naming the key and value, and that `/ptah:config` fixes it.

In a linked worktree (`git rev-parse --path-format=absolute --git-dir` and `--git-common-dir` differ), a missing file means `.ptah/` was kept out of git, so say so and name both fixes: `/ptah:config` here, or keep `.ptah/` in git.
