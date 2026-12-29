# LOGS.md format

Every command appends an entry to `LOGS.md` when it completes, pauses, or fails, and **change entries** are appended in between as work happens. This guide defines the schema every entry follows. When to log lives in [`RULES.md`](../RULES.md) under "Logging discipline", and every fixed value in [`vocabulary.md`](./vocabulary.md).

---

## Required structure

```
## #<n> — <YYYY-MM-DD HH:MM:SS> — /<command> <status>
- <field>: <value>
- <field>: <value>
- ...
```

## Rules

1. **Heading** — `H2` (`##`), exact format: `#<n> — <YYYY-MM-DD HH:MM:SS> — /<command> <status>`
   - `#<n>` is the entry's id: the number of `## ` headings in `LOGS.md` plus 1. The timestamp is 24-hour local time, e.g. `2026-05-08 14:32:07`. Never write either yourself: the command in **Appending an entry** below fills both in
   - `<status>` is a **command status** from `vocabulary.md`
   - An entry written before ids has no `#<n>`; refer to it by its timestamp
2. **Body** — unordered list (`-`), one field per line, in the order defined below
3. **One line per value** — no value spans lines, is empty, or has leading or trailing whitespace; lists inside a value are comma-separated
4. **Separator** — one blank line between entries, no horizontal rules
5. **Order** — newest entries appended to the bottom (chronological), not the top
6. **Append-only** — past entries are never edited, reordered, or deleted, even when a later step makes one look wrong. To revert or restore something an earlier entry recorded, append a `correction` change entry
7. **No prose** — entries are bullets only, no paragraphs
8. **Slice** — on a sliced spec, per [`slices.md`](./slices.md), an entry that belongs to a slice has `Slice: <n>` as its first field. The entries that belong to no slice leave it out: `/spec`, `/slice`, the final review, its fixes, a merge of the base, and changes made once the feature is finished

---

### Value shapes

| Field | Shape |
|---|---|
| Counts | digits only, e.g. `3` |
| `Open questions`, `Concerns` | a count, or `none` |
| `Acceptance criteria` | `<X> of <Y> met` |
| `Spec`, `Standards`, `Correctness` | `<d> defects, <j> judgements`, counts of that axis's findings |
| `Deviations from plan` | `no`, or `yes — see change entries above` |
| `Known issues`, `New issues found` | `no`, or `yes — <note>` |
| `Tests` | `<p> passed, <f> failed` from the last run of the project's test suite, `TDD off`, or `none — <why>` when TDD was set on but not used, or a merge had no tests to run |
| `Clashes` | `none`, or `<n> — see change entries above`, counting the clashes a merge settled by more than keeping both sides as they were |
| `Files touched` | comma-separated paths, or `none` |
| `Source` | a ticket id, or `none` |
| `Mode` | a fix mode from `vocabulary.md` |
| `Verdict` | a verdict from `vocabulary.md` that is valid for the command |
| `Skipped by user`, `Deferred` | a count, or `none` |
| `Manual steps` | `none`, or comma-separated, each item one action the user takes before continuing, such as restarting a local service or renaming a file before handing it on |
| `Result corrections` | comma-separated, each item one correction the dispatcher made to a subagent's result, per **Malformed results** in [`result-format.md`](./result-format.md) |
| `Slice` | a slice number, digits only |
| `Slices` | a count |
| `Done` | comma-separated slice numbers, or `none` |
| `Branch` | a branch name, as `git branch --show-current` prints it, or `origin/<branch>` for a remote copy |
| `Base commit`, `Commit` | a full commit id, as `git rev-parse` prints it |

A field copied from a subagent result reads `unreadable` instead when the dispatcher couldn't read it. A `completed` or `paused` entry written from a subagent result ends with `Result corrections:` when the dispatcher corrected that result, and leaves it out otherwise.

---

## Appending an entry

Write every entry, command or change, with one of these commands, run from the project root with `<log>` the spec's `LOGS.md` path. It appends the whole entry, id, timestamp and the blank line before it included, in one write, so two sessions working on the same spec never interleave their entries.

Between the markers goes the entry as it reads after the timestamp: the first line is `/<command> <status>` or `change`, then one `- <field>: <value>` line per field.

```sh
# POSIX
log='<log>'; entry=$(cat <<'PTAH'
/<command> <status>
- <field>: <value>
PTAH
); n=$(( $(grep -c '^## ' "$log" 2>/dev/null) + 1 )); ts=$(date '+%Y-%m-%d %H:%M:%S'); sep=''; [ -s "$log" ] && sep='\n'; printf "$sep## #%s — %s — %s\n" "$n" "$ts" "$entry" >> "$log"
```

```powershell
# PowerShell: '@ stays at the start of its line
$log = '<log>'; $entry = @'
/<command> <status>
- <field>: <value>
'@
$p = [IO.Path]::Combine((Get-Location).Path, $log); $n = 1; $sep = ''; if (Test-Path $p) { $n = @(Select-String -Path $p -Pattern '^## ').Count + 1; if ((Get-Item $p).Length -gt 0) { $sep = "`n" } }; $d = [char]0x2014; $ts = Get-Date -Format 'yyyy-MM-dd HH:mm:ss'; [IO.File]::AppendAllText($p, "$sep## #$n $d $ts $d $($entry -replace "`r", '')`n", (New-Object Text.UTF8Encoding $false))
```

---

## `paused` and `failed` — any command

These two have the same fields whichever command wrote them.

### `/<command> paused`
- Blocked on (one line — what needs the user's input)
- Progress (one line — what's finished so far, or `none`; for `/implement` with a test list, also the scenarios left and the tests that already failed)
- Files touched

The user's answers follow as `decision` / `deviation` / `scope-change` change entries, and a re-run picks up from there. An answer the user can't give yet starts its `What:` with the `not-answered-yet:` marker.

### `/<command> failed`
- Reason (one line)

No artifact is written for a failed run. For `/review`, the Reason names each axis that failed.

---

## `completed` — per-command fields (required, in order)

Each value takes its shape from **Value shapes** above.

### `/spec completed`
- Feature
- Source
- Key decisions

### `/slice completed`
- Slices
- Done

### `/plan completed`
- Approach
- Key decisions
- Open questions
- Concerns
- Manual steps
- Branch, Base commit (a slice's first `/plan completed` only)

### `/implement completed`
- Summary
- Files created (count)
- Files modified (count)
- Tests
- Deviations from plan
- Known issues
- Manual steps

### `/review completed`
- Spec
- Standards
- Correctness
- Acceptance criteria
- Verdict

### `/fix completed`
- Mode
- Defects fixed (count)
- Judgements fixed (count)
- Skipped by user (includes findings marked already fixed)
- Deferred (findings left out by the codes given)
- Tests
- New issues found

### `/merge completed`
- Branch (what was merged into the spec branch: the slice branch, or the base)
- Commit (the spec branch's tip after the merge)
- Clashes
- Tests

---

## Change entries

Between command entries, the agent appends a **change entry** for each mid-session event that matches a change type in `vocabulary.md`. Change entries are the canonical record of those events; completion entries reference them rather than restating them.

Heading uses `change` instead of `/<command> <status>`:

```markdown
## #<n> — <YYYY-MM-DD HH:MM:SS> — change
- Trigger: <user-request | agent-decision>
- Type: <decision | deviation | scope-change | blocker | correction>
- What: <one-line description>
- Why: <reason>
- Impact: <files, decisions, or downstream steps affected; or "none">
- Corrects: <#<n> | <timestamp> | none>
```

All fields are required, in the order shown, after any `Slice:`, except `Corrects:`, which every `correction` has and no other type does: the id of the entry it corrects (its timestamp for an entry written before ids), or `none` when it corrects something done rather than something logged. The correction restates whatever in the corrected entry still holds.

---

## Example

```markdown
## #1 — 2026-04-23 09:14:22 — /spec completed
- Feature: account creation with excluded from net worth toggle
- Source: PROJ-42
- Key decisions: toggle defaults to false

## #2 — 2026-04-23 11:47:03 — /plan completed
- Approach: new boolean field on accounts table + UI toggle in form
- Key decisions: reuse existing form component
- Open questions: none
- Concerns: none
- Manual steps: none

## #3 — 2026-04-23 14:22:18 — /implement paused
- Blocked on: whether archived accounts count toward net worth
- Progress: form component and schema change written
- Files touched: src/accounts/AccountForm.tsx, db/schema/0042_archived.sql

## #4 — 2026-04-23 14:25:40 — change
- Trigger: user-request
- Type: scope-change
- What: archived accounts are excluded from net worth and hidden by default
- Why: resolves "should archived accounts still count toward net worth?"
- Impact: PLAN.md updated, the schema needs an `archived` column

## #5 — 2026-04-23 16:05:33 — /implement completed
- Summary: account creation form with excluded-from-net-worth toggle
- Files created: 3
- Files modified: 4
- Tests: 42 passed, 0 failed
- Deviations from plan: yes — see change entries above
- Known issues: no
- Manual steps: none

## #6 — 2026-04-23 16:40:12 — change
- Trigger: user-request
- Type: correction
- What: archived accounts stay visible in the account list and are only excluded from net worth
- Why: the user wants to see archived accounts; hiding them was never intended
- Impact: src/accounts/AccountList.tsx, PLAN.md (archived accounts visible), IMPLEMENTATION-SUMMARY.md under Changes after implementation
- Corrects: #4
```