---
name: merge
description: 'Merges into a Ptah spec''s branch, never into the base: an approved slice, or the base branch with the other specs that landed on it. Resolves conflicts by what each side was for. Commits, never pushes. Use only when the user asks for the merge, or when a Ptah command or an orchestrating agent calls it.'
argument-hint: '[<spec-id>] [<slice>] [--base <ref>]'
---

# /merge

`RULES.md` is `../../RULES.md`. Read it before you start unless its full text is already in your context.

The raw arguments are `$ARGUMENTS`: a spec id per `../../guides/spec-identifiers.md`, a slice number per **Picking the slice** in `../../guides/slices.md`, and `--base <ref>`. Merge a slice while the spec has unmerged ones, and the spec itself when it's flat, its feature is finished, or `--base` is given. The current branch must be the spec's; otherwise stop and tell the user to switch to it. Go on once you know which of the two merges this is, and for which spec or slice.

## Keeping both sides working

The two **sides** are the branch being merged in and the branch receiving it. Merge with `--no-commit`, so nothing is committed until both features work. Before resolving anything, read what each side was for: the `SPEC.md`, `SLICE.md`, `PLAN.md` and `LOGS.md` of the work on both sides, or the commits when it has no spec.

Resolve each conflict so that both intents hold. When one side moved code that the other changed, the change follows it to its new place. Then look past the conflicts, because git flags only lines both sides edited: new code on one side can still break a rule the other set, or use something the other renamed or removed. When both intents can't hold, or you can't tell what one was, ask the user, saying what each side wanted and which option you recommend. If they can't answer now, run `git merge --abort` and log `/merge paused` per `../../guides/logs-format.md`.

Run the project's checks on the merged code and fix what the merge broke. Both sides work when every conflict is resolved, everything one side changed has been checked against the other's code, and no check fails that passed before the merge. Then commit the merge with the `ptah:commit` skill.

## Merging a slice

Merge a slice only when it's **Approved**, per **Slice state** in `../../guides/slices.md`. Otherwise stop and say what it's waiting on. Its branch, its worktree and the repo folder are the ones **The slice's worktree** defines in that guide.

The slice's code is still uncommitted in its worktree, so first commit it there with the `ptah:commit` skill. Then look at what else has reached the spec branch since this slice started. If another slice is being merged right now, wait for it to finish; if others already merged, their changes may conflict with this one's. Merge the spec branch into the slice branch, in the slice worktree, and settle everything there per **Keeping both sides working**. Then bring the slice into the spec branch from the repo folder with `git merge --ff-only <slice-branch>`. If that refuses because another slice landed meanwhile, merge the spec branch in again.

The slice is merged when the spec branch and the slice branch are at the same commit.

## Merging a spec

Bring the base branch into the spec's branch, never the other way: landing the spec on its base is the user's pull request. Resolve the base per **Resolving the base** in `../../guides/base-branch.md`, and fetch it first, merging `origin/<base>` when it exists, since the local copy may be behind.

Commit the spec's own pending changes with the `ptah:commit` skill, and ask about any that aren't the spec's. Then find which other specs landed on the base since this branch last had it, and which files both sides touch, before merging and settling everything per **Keeping both sides working**.

The spec is up to date when its branch contains the base's latest commit and none of its own changes are left uncommitted.

## Logging and handing off

Log the merge per `../../guides/logs-format.md`: a change entry for each clash that took more than keeping both sides, then `/merge completed`, or `/merge failed` when it couldn't be done. Update the spec's artifacts per **Artifact ownership** in `RULES.md`, and leave other specs' folders as they are. After a slice merge, remove the slice's worktree and branch.

Hand off per `../../guides/result-format.md`, with the spec's `LOGS.md` as the artifact, and what was merged into what, how each clash was settled and what the checks said. If merging a spec changed its code to settle a clash, `Next:` recommends `/ptah:review <id> --base <the base you merged>`. Never push.

The merge is done when the log and the hand-off account for every clash and, after a slice merge, the slice's worktree and branch are gone or the user knows why they aren't.
