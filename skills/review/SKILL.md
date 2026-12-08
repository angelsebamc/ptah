---
name: review
description: 'Reviews code on three axes (spec, standards, correctness), one reviewer subagent per axis, and writes REVIEW.md. Use only when the user asks to review a Ptah spec, a ticket''s branch, or the current branch: each run costs up to three subagents.'
argument-hint: '[<spec-id> | <ticket-id>] [<slice>] [--base <ref>]'
---

# /review

Review the code on the axes its review target needs — spec, standards, correctness — and write `REVIEW.md`.

`RULES.md` is `../../RULES.md`. Read it before Step 1 unless its full text is already in your context.

`/review` is a thin dispatcher: the review happens in isolated `reviewer` subagents, one per axis, per `../../guides/delegated-work.md`.

## Step 1 — Parse command arguments

The raw arguments are `$ARGUMENTS`, trimmed. A `--base <ref>` pair anywhere in them sets `<base-ref>` to `<ref>`; take both tokens out. Take any `<slice>` number out too, wherever it sits, per **Picking the slice** in `../../guides/slices.md`. What's left is either empty or one token, `<spec-id>`. Anything else, including a `--base` with no ref after it, is a usage error: show these examples and stop.
- `/ptah:review`: the spec, ticket or branch the current branch names
- `/ptah:review k3f9`: the spec `k3f9`
- `/ptah:review k3f9 2`: slice 2 of the spec `k3f9`
- `/ptah:review PROJ-45`: the spec for `PROJ-45`, or with no Ptah spec, the current branch against ticket `PROJ-45`
- `/ptah:review --base develop`: compare against `develop` instead of the branch this one was cut from

---

## Step 2 — Resolve the review target

The **review target** is what the code is reviewed against, and it decides which axes run:

| Target | Reviews against | Axes |
|---|---|---|
| `spec` | The Ptah spec's `SPEC.md` | `spec`, `standards`, `correctness` |
| `ticket` | A ticket, saved as `TICKET.md` | `spec`, `standards`, `correctness` |
| `branch` | Nothing | `standards`, `correctness` |

`<branch>` is the current branch.

**With a `<spec-id>`**, look for the spec per **Resolving an identifier** in `../../guides/spec-identifiers.md`. A match makes the target `spec`, and that guide goes on to offer the spec's branch. Without a match, a `<spec-id>` shaped like a ticket id, per **Ticket ids** in that guide, makes the target `ticket`, with `<ticket-id>` = `<spec-id>` uppercased, from the argument. Otherwise stop and tell the user no spec was found for `<spec-id>`.

**Without one**, try only the first two sources in **When the identifier is omitted** in that guide, the branch and this session's last hand-off: a review runs fine without a spec, so the user isn't asked to pick one. If either names a spec, resolve it per **Resolving an identifier** and the target is `spec`. If neither does:

- On a detached `HEAD`, stop, telling the user to check out a branch or pass a spec id.
- If the branch names a ticket, per **A ticket id from the branch** in that guide, the target is `ticket`, with `<ticket-id>` from the branch.
- Otherwise the target is `branch`.

A `<slice>` number on a `ticket` or `branch` target is a usage error: stop, saying slice numbers belong to sliced Ptah specs.

On a sliced `spec`, per `../../guides/slices.md`, the review is a **slice review** of the slice picked per **Picking the slice**, run on its worktree per **The slice's worktree**, or the **final review** once the feature is finished. A slice that is already approved, per **Slice state**, keeps its review: skip Steps 3 to 7, offer the merge per **Merging a slice**, and hand off.

On `spec`, if `IMPLEMENTATION-SUMMARY.md` in the work folder is empty or missing, stop: tell the user `<spec-id>` has no implementation yet and to run `/ptah:implement <id>` first.

The final review skips this check, since every slice is merged. The check only confirms the implementation happened: the reviewers judge the code itself, not `IMPLEMENTATION-SUMMARY.md`.

`<review-folder>` is the work folder on `spec`, otherwise `.ptah/reviews/<branch-folder>/` per **Path conventions** in `RULES.md`.

You're done when the target, its axes and `<review-folder>` are set.

---

## Step 3 — Load the ticket (`ticket` only)

Fetch `<ticket-id>` with the MCP tools of `<server>`, the `tickets.server` in `.ptah/ptah.yml`.

If the ticket can't be loaded, where the id came from decides what happens. An id the user passed is a hard stop, telling the user which of these happened and what to do:

- No ticket server is set: run `/ptah:init` to choose one.
- MCP server `<server>` isn't available: install or enable it, or run `/ptah:init` to choose another.
- `<ticket-id>` wasn't found on `<server>`.

An id read from the branch name was only a guess, so the target becomes `branch`. Tell the user which ticket the branch names, why it couldn't be loaded (no ticket server set, the MCP server unavailable, or the ticket not found), and that the branch is reviewed without a spec, then go on to Step 4.

Once the ticket is loaded, write `<review-folder>TICKET.md`, replacing any earlier one:

````
# TICKET — <ticket-id>: <ticket title>

**Source:** [<ticket-id>](<ticket-url>)

## Description
<the ticket's description, verbatim>

## Acceptance criteria
- <each acceptance criterion the ticket states, verbatim, in order>
````

The section holds only the criteria the ticket itself states. With none, it is `None.`.

You're done when `TICKET.md` holds the loaded ticket, or the target has fallen back to `branch`.

---

## Step 4 — Resolve the base

Tell the user what's being reviewed. On `spec`, **When the identifier is omitted** in `../../guides/spec-identifiers.md` already covers it. On `ticket`, say the branch has no Ptah spec and is reviewed against `<ticket-id>`. On `branch`, unless Step 3 already said why, say the branch has no spec and is reviewed without one.

Then resolve `<base>` and its `<source>` per **Resolving the base** in `../../guides/base-branch.md`, with `<base-ref>` as `--base` if Step 1 set it. On `ticket` or `branch`, when there are no changes per **The changes** in that guide, stop and tell the user `<branch>` has no changes against `<base>`.

You're done when the user knows what's being reviewed and `<base>` and `<source>` are set.

---

## Step 5 — Dispatch the reviewers

Invoke the `ptah:reviewer` subagent once for each of the target's axes from Step 2, all in one message, in the foreground. Each prompt is **only** these lines, with `<plugin-root>` per `../../guides/delegated-work.md` and `<first line>` from the target, plus the `Slice:` and `Worktree:` lines on a slice review:

```
<first line>
Plugin root: <plugin-root>
Axis: <axis>
Base: <base>
Slice: <review-folder>
Worktree: <slice-worktree>
```

| Target | `<first line>` |
|---|---|
| `spec` | `Review the Ptah spec at .ptah/specs/<feature-name>/` |
| `ticket` | `Review the branch <branch> against the ticket at <review-folder>TICKET.md` |
| `branch` | `Review the branch <branch>, which has no spec` |

You're done when every dispatched reviewer has returned.

---

## Step 6 — Check the results

Check each result per **Handling the result** in `../../guides/delegated-work.md`, up to acting on its status. A reviewer's result also has a fatal problem if its `Axis:` isn't the axis it was dispatched with, or its status is anything but `complete` or `error`.

The review goes on only when every axis returned a `complete` with no fatal problem. A review missing an axis would look complete when it isn't, so if any result is `error` or still fatal, the run ends here, before Step 7 writes anything. On `spec`, append `/review failed` per `../../guides/logs-format.md`, with a `Reason:` that names each failed axis and why. Hand off as failed, naming the same, and if a result was malformed, offer to show the raw response.

---

## Step 7 — Write `REVIEW.md`

Write `<review-folder>REVIEW.md`, replacing any earlier one:

````
# REVIEW — <feature-name on spec, otherwise branch>

Compared against `<base>` (<source>).
Reviewed against: <`SPEC.md` | `SPEC.md` and slice <n>'s `SLICE.md` | ticket [<ticket-id>](<ticket-url>), saved in `TICKET.md` | no spec>

## Summary
<2–3 sentences across the axes: is the code solid, and what's the main concern?>
- Spec: <d> defects, <j> judgements
- Standards: <d> defects, <j> judgements
- Correctness: <d> defects, <j> judgements

## Spec
<the spec axis's ===FINDINGS=== block>

## Standards
<the standards axis's ===FINDINGS=== block>

## Correctness
<the correctness axis's ===FINDINGS=== block>

## Acceptance criteria check
<the spec axis's ===CRITERIA=== block>

## Verdict
<`fix-needed` — <n> defects | `approved` — no defects>
````

On `branch`, leave out the Summary's Spec line and the **Acceptance criteria check**, and the Spec section reads: "No spec available: the spec axis was skipped."

**Findings** go in as each axis returned them, under that axis's section and in its order. Give each finding its code per **Finding codes** in `../../guides/vocabulary.md`, and turn the numbers the criteria check mentions into the same codes.

When two findings on different axes describe the same problem at the same place in the code, keep both and add `Same as: <code>` as the last line of the one on the later axis (spec, then standards, then correctness), naming the earlier one, so it gets fixed once.

**Acceptance criteria check** is the spec reviewer's own, copied as it returned it apart from the codes. If it leaves out a criterion of `SPEC.md`, of the slice's **Criteria** on a slice review, or of `TICKET.md` on `ticket`, the spec result has a fatal problem: handle it per Step 6. A ticket with no acceptance criteria gets the single line "The ticket lists no acceptance criteria."

**Verdict** is per **Review verdict** in `../../guides/vocabulary.md`, from the defects across all the axes. Its `<n>` leaves out a defect whose `Same as:` names another defect; the Summary's per-axis counts still include it.

`REVIEW.md` is done when every finding from every axis appears exactly once, in the order its axis returned it, its code is its axis's prefix and its position in that axis, and the counts and verdict agree with them.

---

## Step 8 — Log and hand off

On `spec`, append `/review completed` per `../../guides/logs-format.md`: each axis's counts from its result, `Acceptance criteria:` counted from the criteria check, the verdict, and any `Result corrections:`, each naming its axis.

Hand off per `../../guides/result-format.md`, with the base among the key facts, plus `Ticket: <ticket-id>` on `ticket`. A `Next:` recommends `/ptah:fix` only on `spec`: on `ticket` or `branch` there's no spec for it to work from. When a slice review is `approved`, offer the merge per **Merging a slice** in `../../guides/slices.md` once `/review completed` is logged.
