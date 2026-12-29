---
name: slice
description: 'Splits a Ptah spec into vertical slices the user approves, each worked on its own, and writes a SLICE.md for each in slices/<nn>-<slug>/'
argument-hint: '[<spec-id>]'
disable-model-invocation: true
---

# /slice

`RULES.md` is `../../RULES.md`. Read it before you start unless its full text is already in your context. Read `../../guides/slices.md` too: it defines the slice folders, the `SLICE.md` format and slice state.

Resolve `<spec-id>` per `../../guides/spec-identifiers.md`. If `.ptah/specs/<feature-name>/SPEC.md` is empty or missing, stop and tell the user no spec was found for `<spec-id>`.

Two things have to be settled before a spec can be sliced. Its code must be committed, because slicing may discard the plans and summaries that describe it: if `git status --porcelain` shows anything outside `.ptah/`, stop, telling the user to commit or discard that work first and then run `/ptah:slice <id>` again. And no slice may be in progress, because re-slicing renumbers the slices and would strand that slice's branch and worktree: if any slice is started but not merged, per **Slice state** in the slices guide, stop, naming those slices and telling the user to merge them first. Go on once the spec has content and neither stop applies.

## Cutting the spec

A slice is a product cut: a behaviour that works end to end and can be checked, taken from the spec's user stories. Make each one **vertical**, a thin path through every layer it needs (data, backend, UI), so the first slice already puts the core rules in front of a real database and screen, and integration starts with it. The one exception is a preparatory refactor slice that makes later slices easy. Each slice fits in one `/ptah:implement` run, one fresh context.

Read `SPEC.md`, and see what the spec folder already holds: a flat spec's root `PLAN.md`, `IMPLEMENTATION-SUMMARY.md` and `REVIEW.md`, or an earlier slicing's folders and the state `LOGS.md` gives them. In the code, look up only the facts that shape the cut: which layers a story touches, and what already exists. How to build a slice belongs to `/ptah:plan`.

Write each slice **self-contained**, per the slices guide, so that it reads like a spec of its own. Its **What to build** is detailed and names the user stories it covers. Its **Criteria** are testable conditions, each one a spec acceptance criterion or the part of one that this slice proves. Its **Blocked by**, per the slices guide, leaves independent slices free to be worked at the same time. Order the slices so each comes after every slice it builds on; among the slices free to go next, the riskiest rules come first.

The cut is done when every user story and acceptance criterion in `SPEC.md` is covered by at least one slice's **What to build** or **Criteria**, every slice is vertical (or the one preparatory refactor), fits one run and is self-contained, and every **Blocked by** names only lower-numbered slices that slice builds on.

## Agreeing on the list

Show the user the numbered list: each slice's title, what it builds, what it's blocked by, and its criteria. Name any user story or acceptance criterion the slices leave uncovered. Ask whether any slice is too big or too small, whether to merge or split any, and whether any blocker is missing or unneeded.

When the spec folder already holds work, the user is also approving what happens to it, so the list says what will be discarded: existing slice folders with the plans, summaries and reviews in them, or a flat spec's root `PLAN.md`, `IMPLEMENTATION-SUMMARY.md` and `REVIEW.md`. An existing slice that comes through unchanged can keep its folder, renamed if it's renumbered. Propose, as part of the same list, which new slices the committed code already delivers.

Revise the list from each reply and show it again. It's agreed when the user approves the list as shown, with every user story and acceptance criterion covered.

## Writing the slices

Delete what the approved list discards, then make `slices/` match it, with one `slices/<nn>-<slug>/` per slice holding its `SLICE.md`. The slices are written when nothing the list discards remains, `slices/` holds exactly the approved slices, numbered in order, and each `SLICE.md` says what the list said.

## Logging and handing off

Append `/slice completed` to `LOGS.md` per `../../guides/logs-format.md`. Its `Done:` names the slices the user agreed the committed code already delivers.

Hand off per `../../guides/result-format.md`, with `.ptah/specs/<feature-name>/slices/` as the artifact. The key facts are how many slices there are, which are done, and which are ready to plan. Add a `Slices` list, one line per slice with its number, title and blockers.

The command is done when the entry is in `LOGS.md` and the hand-off lists every slice in `slices/`.
