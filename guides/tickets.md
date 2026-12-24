# Tickets

How a command gets a ticket from the project's ticket server, reads what it links to, and saves what the feature needs from it.

## Fetching a ticket

`<server>` is `tickets.server` in `.ptah/ptah.yml`. Stop with the message that fits when:

- it's unset: "No ticket server is set for this project. Run `/ptah:config` to choose one."
- no MCP server named `<server>` is available in this session, listing the ones that are: "MCP server `<server>` isn't available. Available servers: <list>. Install or enable it, or run `/ptah:config` to choose another."
- a folder matching `.ptah/specs/<ticket-id>-*` (case-insensitive) already exists in the current checkout, since a ticket gets exactly one spec folder: "Ticket `<ticket-id>` already has a spec at `.ptah/specs/<folder>/`. Run `/ptah:resume <ticket-id>`." A missing `.ptah/specs/` is no match; if the check itself fails, stop and show its error.
- another worktree holds that folder, per **Finding a spec in another worktree** in [`worktrees`](./worktrees.md). The command to run there is `/ptah:resume <ticket-id>`.

Then fetch `<ticket-id>` with `<server>`'s MCP tools. If it doesn't exist, stop: "Ticket `<ticket-id>` wasn't found on `<server>`."

## Reading what a ticket links to

A ticket's **sources** are what it links to or attaches: documents, designs, a design system, a parent issue, files. Read every source that bears on the feature, with whichever of this session's tools opens it; in a large one, such as a design system, read the parts the feature touches. Go one level deep: the links inside a source stay unread.

What a source settles counts as settled by the ticket. Where it contradicts the ticket or another source, that point is open.

When a source that may bear on the feature can't be opened, name it with the reason, and ask the user to supply its content or go on without it; ask about all of them at once. Supplied content is read like any other source. One they go on without is an **unread source**.

Reading is done when every source has been read, judged unrelated to the feature, or left unread by the user's choice.

## Saving sources

The agents that run later can't open a source, so what they need from it goes in the spec's `refs/`: one `.md` file per source that holds detail the feature needs, with the relevant excerpts in the source's own words. For an image, save the image beside its `.md` file, or describe what it shows in that file when no tool can write it to disk.

Each `.md` file opens with where its content came from:

```markdown
> **Source:** [<title>](<url>)
> **Fetched:** <date>
```

`<date>` comes from the shell: `date '+%Y-%m-%d'` (POSIX) or `Get-Date -Format 'yyyy-MM-dd'` (PowerShell). For content the user supplied, add `, supplied by the user` after it.
