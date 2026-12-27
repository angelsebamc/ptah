# Slices

A large spec can be split into **slices**: vertical cuts of the feature, each planned, built, reviewed and merged on its own, in its own worktree. A slice can start once the slices it builds on are merged, so independent slices are worked at the same time. `/ptah:slice` creates them. This guide defines how every other command tells where a sliced spec stands, which slice it works on, and where that slice's code lives.

## Sliced or flat

A spec is **sliced** when its folder holds a `slices/` folder. Otherwise it's **flat**, with one `PLAN.md`, `IMPLEMENTATION-SUMMARY.md` and `REVIEW.md` at its root.

```
.ptah/specs/<spec>/
├── SPEC.md                    one contract per spec
├── LOGS.md                    the only log
├── REVIEW.md                  the final review of the whole feature
└── slices/
    ├── 01-root-batch/
    │   ├── SLICE.md
    │   ├── PLAN.md
    │   ├── IMPLEMENTATION-SUMMARY.md
    │   └── REVIEW.md
    └── 02-company-overrides/
```

Each slice folder is `slices/<nn>-<slug>/`: `<nn>` is the slice's number in two digits, which sets its order, and `<slug>` is its title in kebab-case per [`spec-identifiers.md`](./spec-identifiers.md). The `slices/` folder is the list of slices; no other file lists them.

## SLICE.md

```markdown
# SLICE <n> — <title>

Blocked by: <comma-separated slice numbers, or none>

## What to build
<the behaviour that works end to end once the slice is done>
Covers: <the user stories it covers, e.g. US1, US3 (create only)>

## Criteria
- <a testable condition the slice meets>
```

**Blocked by** names the lower-numbered slices that genuinely gate this one, because it builds on their code or their design. Coming later in the list is no reason on its own: two slices that each need only slice 1 are both blocked by 1 and nothing else. The slices a slice **builds on** are its blockers, their blockers, and so on.

A slice is **self-contained**: an agent plans and builds it from `SPEC.md`, its own `SLICE.md` and what the slices it builds on built, never from another slice's `SLICE.md`. **What to build** is a paragraph in the domain's words, not a list of layers or files: what a user or developer can do or check once the slice is done, and what it relies on from the slices it builds on.

## Slice state

A slice's state comes from `LOGS.md` and its `SLICE.md`. Every entry that belongs to a slice carries `Slice: <n>`, per [`logs-format.md`](./logs-format.md). Go only by entries after the newest `/slice completed`: a re-slice renumbers the slices, so older tags name old numbers.

- **Started:** the slice has an entry. `/plan` starts it.
- **Merged:** the slice has a `/merge completed`, or the newest `/slice completed` lists it in `Done:`.
- **Ready:** every slice in its **Blocked by** is merged.
- **Approved:** its newest `/review completed` has `Verdict: approved`, and no later entry for that slice changed code. A `/fix completed` after an approved review fixes only judgements, so it keeps the slice approved.

The **feature is finished** when every slice is merged. From then on, `/review` reviews the whole feature, the **final review**: the spec branch, against `SPEC.md` alone.

The **work folder** is where a command reads and writes `PLAN.md`, `IMPLEMENTATION-SUMMARY.md` and `REVIEW.md`: the folder of the slice it works on, the spec folder for the final review, and the spec folder on a flat spec.

## Picking the slice

`/ptah:plan`, `/ptah:implement`, `/ptah:review` and `/ptah:fix` take an optional **slice number**: a positional of one or two digits, such as `/ptah:plan 3` or `/ptah:review k3f9 3`. Spec codes have four characters and ticket ids have letters, so neither is ever taken for one. A slice number on a flat spec, or one that names no slice, is an error: stop, saying so. A merged slice takes no more work: stop, saying it's merged. Once the feature is finished, `/review` and `/fix` work on the final review and take no slice number.

With a number, the command works on that slice. Without one, it picks from what each slice's entries say it's waiting on:

| Command | Picks, without a number |
|---|---|
| `/plan` | Started slices whose newest command entry is `/plan paused` or `failed`; with none, the lowest-numbered slice that is ready and not started |
| `/implement` | Started slices whose newest command entry is `/plan completed`, or `/implement paused` or `failed` |
| `/review` | Unmerged slices that are approved; whose newest command entry is `/implement completed`, `/fix completed`, `/review failed`, or `/merge paused` or `failed`; or that have a change entry that changed code after their newest `/review completed` |
| `/fix` | Unmerged slices whose newest command entry is a `/review completed` with any defect or judgement |

When one slice qualifies, work on it and tell the user which slice that is. When several do, list them with where each stands and ask which. When none does, stop, saying where each started, unmerged slice stands and which slices are ready. If every slice is merged, `/plan` and `/implement` stop, telling the user to run `/ptah:review <id>` for the final review.

## The slice's worktree

Each slice is built in its own git worktree, on its own branch, cut from the spec branch:

- The **repo folder** is the session's working directory. It's the only place the user works.
- The **spec branch** is the branch the repo folder has checked out, which names the spec per **The git branch** in [`spec-identifiers.md`](./spec-identifiers.md). Every slice command needs it: when the current branch doesn't name the spec, stop, telling the user to switch the repo folder to the spec's branch and run the command again.
- The **slice branch** is `<spec-branch>-slice-<n>`.
- The **slice worktree** is `../<repo>-<id>-slice-<n>`, beside the repo folder, with `<repo>` and the display id `<id>` per `spec-identifiers.md`. To find an existing one, take the worktree that `git worktree list --porcelain` shows with the slice branch checked out.

`/plan` creates both when it starts a slice:

```
git worktree add -b <slice-branch> <slice-worktree> <spec-branch>
```

Then it prepares the new worktree per **Preparing a worktree** in [`worktrees.md`](./worktrees.md).

A slice worktree holds code only. The spec folder, `LOGS.md` and every Ptah artifact live in the repo folder, never in the copy of `.ptah/` a worktree may hold. So work given a `Worktree:` line reads and writes code and runs its shell commands (builds, tests, `git status`, diffs) in that worktree, and resolves every `.ptah/` path against the repo folder.

## Base commit

The first `/plan completed` of a slice records `Branch:`, its slice branch, and `Base commit:`, the output of `git rev-parse <slice-branch>`. The slice branch gets no commit until the slice is merged, so that is the spec branch's tip when the worktree was made.

## Merging a slice

An approved slice is merged into the spec branch only when the user says yes. Ask whether to merge slice `<n>` now, saying what the merge does: commit the slice on its branch, merge the spec branch into it, then merge it into the spec branch, and remove its worktree. On no, stop there, saying that `/ptah:fix` can fix any judgements first and that `/ptah:review <id> <n>` brings the offer back.

On yes, dispatch the `ptah:merger` subagent per [`delegated-work.md`](./delegated-work.md). Its prompt is only these lines:

```
Merge slice <n> of the Ptah spec at .ptah/specs/<feature-name>/
Plugin root: <plugin-root>
Slice: .ptah/specs/<feature-name>/slices/<nn>-<slug>/
Worktree: <slice-worktree>
Spec branch: <spec-branch>
```

Handle its result per **Handling the result** in that guide, logging `/merge` entries with `Slice: <n>`. On `complete`, remove the slice worktree (`git worktree remove <slice-worktree>`) and delete its branch (`git branch -d <slice-branch>`). If either fails, show the error and say what's left to clean up: the slice is merged all the same.

The merge gets its own hand-off, after the offering command's, with `/merge <id> <n> <status>` as its first line, the merged commit among its key facts, and the slices the merge made ready.

## Shared design

A design decision lives in the plan of the first slice that needs it. The plans of slices that build on that slice link to it by path and section, and never copy it.

## Changes across slices

Before the feature is finished, a change between commands goes into a started, unmerged slice and is made in its worktree: the slice the user names, or ask which when more than one qualifies. With none started, the change waits for a slice: hand off to `/ptah:plan <id>`. A change to a merged slice is work in the slice it goes into: its `Impact:` names the merged slice, and that slice's `SLICE.md` or `PLAN.md` is updated if the change contradicts them. Once the feature is finished, a change belongs to the final review and is made on the spec branch, in the repo folder.

A change that affects a slice not yet merged updates that slice's `SLICE.md` in the same step. When a change adds a user story no slice covers, the hand-off recommends running `/ptah:slice` again.
