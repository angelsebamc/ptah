# Tickets

How a command gets a ticket from the project's ticket server.

## Fetching a ticket

`<server>` is `tickets.server` in `.ptah/ptah.yml`. Stop, telling the user which of these happened and what to do, when:

- it's unset: run `/ptah:config` to choose one.
- no MCP server named `<server>` is available in this session: list the ones that are, and tell the user to install or enable `<server>`, or run `/ptah:config` to choose another.
- a folder matching `.ptah/specs/<ticket-id>-*` (case-insensitive) already exists in the current checkout, since a ticket gets exactly one spec folder: name that folder and point to `/ptah:resume <ticket-id>`. A missing `.ptah/specs/` is no match; if the check itself fails, stop and show its error.
- another worktree holds that folder, per **Finding a spec in another worktree** in [`worktrees`](./worktrees.md). The command to run there is `/ptah:resume <ticket-id>`.

Then fetch `<ticket-id>` with `<server>`'s MCP tools. If it doesn't exist, stop and tell the user `<ticket-id>` wasn't found on `<server>`.
