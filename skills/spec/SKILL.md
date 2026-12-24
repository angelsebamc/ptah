---
name: spec
description: 'Starts a new Ptah feature spec, optionally from a ticket: grills the developer in rounds of questions, then writes SPEC.md in a new spec folder, in its own git worktree when the config says so, or files the spec as a ticket on the ticket server.'
argument-hint: '[<ticket-id> | <ticket-url>]'
disable-model-invocation: true
---

# /spec

Grill the developer until every decision the spec needs is settled, then write `SPEC.md` in a new spec folder, or file the spec as a ticket for someone to pick up later. A ticket, when given, is the starting point.

`RULES.md` is `../../RULES.md`. Read it before Step 1 unless its full text is already in your context.

## Step 1 — Parse command arguments

Raw arguments: `$ARGUMENTS`, trimmed.

- **Empty** → a spec without a ticket.
- **One token shaped like a ticket id**, per **Ticket ids** in `../../guides/spec-identifiers.md` → a ticket spec, with `<ticket-id>` = the token.
- **One URL that gives a ticket id**, per **A ticket id from a URL** in that guide → a ticket spec, with `<ticket-id>` = that id.
- **Anything else** → show the examples below and stop.

`<ticket-id>` keeps the casing it was given in.

Examples:
- `/ptah:spec`: plain feature, no external ticket. The name comes from your answers
- `/ptah:spec PROJ-1234`: pulls context from ticket PROJ-1234 through the project's ticket server
- `/ptah:spec https://some-org.atlassian.net/browse/PROJ-1234`: the same, with the ticket id taken from the URL

---

## Step 2 — Check the config and fetch the ticket

Check the config per **Required keys** in `../../guides/config.md`.

Without a ticket, get `<repo>` now, per `../../guides/spec-identifiers.md`, so a missing git repository stops the command before the grill instead of after it.

With a ticket, fetch it per **Fetching a ticket** in `../../guides/tickets.md`, then read its sources per **Reading what a ticket links to** in that guide.

Tell the user which ticket you loaded (id and title) and which sources you read, and list what they settle together: what the feature is, why it matters, and any acceptance criteria or flows they state. Say you'll treat those as decided and ask only about what they leave open.

---

## Step 3 — Grill the developer

Grill the developer relentlessly on what the feature must do. How to build it belongs to `/ptah:plan`.

### What the spec holds

The grill fills this template. The `Source:` line is for a ticket spec only.

```markdown
# SPEC — <feature-name>

> **Source:** [<ticket-id>](<ticket-url>) — <ticket-title>

## Problem
<The problem that the user is facing, from the user's perspective>

## Solution
<The solution to the problem, from the user's perspective>

## User stories
<A list of user stories, in this format:>
- US1: As a <actor>, I want <need>, so that <benefit>.

## Acceptance criteria
<Testable conditions, each ending with the id of the story it proves:>
- <A testable condition> (US1)

## References
<Each file in refs/, what it shows and the link to its source; each source that gave only acceptance criteria, with its link; each unread source, with its link and "not read"; or "none">

## Out of scope
<What the feature deliberately leaves out>
```

The reviewers read `SPEC.md` and leave `refs/` unread, so every requirement a ticket's source states for this feature becomes an acceptance criterion.

### Running the grill

When the ticket is labeled `ready-to-develop`, its description is the spec: grill only what you find unclear in it or a source contradicts. Show the user the acceptance criteria its sources add, and wait until they confirm them. When nothing is unclear and the sources add none, tell the user the ticket is ready as it stands and go on to Step 4.

Run the `ptah:grill` skill on the feature, with the spec as the design concept it settles. Its design tree reaches every section of the template plus the existing features, data and APIs the feature touches; its frontier holds criteria back until the stories are settled. On a ticket spec, what the ticket settles is decided: ask only about what it leaves open or gets wrong against the code. Decisions the user already confirmed earlier in this conversation are settled the same way. On a spec without a ticket, a grill of this feature earlier in the conversation is the starting point: write the spec from the design concept it settled, and when it left nothing the template needs open, go straight to the summary.

On top of the grill's own done check, every story is proved by at least one acceptance criterion and every criterion proves a story. The summary the user confirms is a summary of the spec.

---

## Step 4 — Choose where the spec goes

**`<feature-name>`** is the ticket's title. Without a ticket, infer it from the Problem and Solution the grill settled, without asking: a short phrase naming what the feature does, e.g. `user login`.

A ticket spec goes to a spec folder, and so does a spec without a ticket when `<server>`, the `tickets.server` in `.ptah/ptah.yml`, is unset or isn't an MCP server available in this session: go on to Step 5. Otherwise ask the developer whether to file the spec on the ticket server or create a spec folder; on a folder, go on to Step 5.

To file it, ask where the ticket goes as an open question: the developer may name a parent issue, a project, or anything else `<server>` files issues under. Read a parent they name and file the ticket as its child, taking from the parent whatever it settles, such as its project, instead of asking for it. When what they name can't hold the ticket, such as an issue `<server>` won't nest a child under or a project that contradicts the parent's, say why and ask again. Then ask for anything else `<server>` still needs to create an issue, offering the ones it has. Create the issue with `<server>`'s MCP tools: titled `<feature-name>`, with the confirmed spec as its description, in the Step 3 template without the `# SPEC` heading and `Source:` line, its **References** linking to whatever the spec draws on, since a ticket has no `refs/`, and labeled `ready-to-develop`, creating that label on `<server>` if it doesn't exist. The issue is filed when it exists with that title, description and label, in the place the developer named. If it can't be created, stop and show the error: "Couldn't create the ticket on `<server>`: <error>."

Hand off per `../../guides/result-format.md`, with the new ticket's id as `<id>`, its URL as the artifact, and `Feature: <feature-name>` and where it was filed among the key facts. There's no `LOGS.md` entry, and the command ends here.

---

## Step 5 — Create the spec folder

Name the folder per `../../guides/spec-identifiers.md`, with `<slug>` from `<feature-name>`: `<ticket-id>-<slug>` for a ticket spec, `<repo>-<code>-<slug>` otherwise.

**`<code>`** (no ticket only) always comes from the shell, never from you. Run, in a POSIX shell:

```sh
LC_ALL=C tr -dc 'a-z0-9' </dev/urandom | head -c 4
```

or in PowerShell:

```powershell
-join (1..4 | ForEach-Object { 'abcdefghijklmnopqrstuvwxyz0123456789'.ToCharArray() | Get-Random })
```

If a folder in `.ptah/specs/`, here or in another worktree, already starts with `<repo>-<code>-`, run it again.

`<spec-root>` is where the spec is written. When `commands.spec.worktree` in `.ptah/ptah.yml` is `true`, get it per **Creating the spec's worktree** in `../../guides/worktrees.md`, with `<folder>` as `<feature-name>` in the branch name. Otherwise it's the project root.

Create `<spec-root>/.ptah/specs/<folder>/` holding `LOGS.md`, `SPEC.md`, and `refs/`. On a ticket spec, save its sources there per **Saving sources** in `../../guides/tickets.md`.

---

## Step 6 — Write, log, and hand off

Write the spec to `<spec-root>/.ptah/specs/<folder>/SPEC.md`: the one the user confirmed, in the template from Step 3. For a ticket labeled `ready-to-develop`, write the template's heading and `Source:` line, then the ticket's description word for word, changed only in **References**, in the acceptance criteria its sources added, and where the grill settled something.

Append a `/spec completed` entry to `<spec-root>/.ptah/specs/<folder>/LOGS.md` per `../../guides/logs-format.md`, with `Key decisions: none` when nothing was grilled.

Hand off per `../../guides/result-format.md`, naming the spec by its display id `<id>` per **Displaying an identifier** in `../../guides/spec-identifiers.md`. Without a ticket, include the inferred name among the key facts, e.g. `Feature: user login`.

When `<spec-root>` isn't the current checkout, the artifact is `SPEC.md`'s absolute path, the key facts name the branch and the worktree's folder, and `Next:` tells the user to open that folder with their agent and run `/ptah:plan <id>` there. If the setup command failed or a path wasn't copied, `Next:` says to fix that first.
