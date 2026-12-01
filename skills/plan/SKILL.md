---
name: plan
description: 'Writes the implementation plan for a Ptah spec, or for one of its slices, in PLAN.md.'
argument-hint: '[<spec-id>] [<slice>]'
disable-model-invocation: true
---

# /plan

Write the technical plan for a spec in `PLAN.md`, or on a sliced spec, for one slice.

`RULES.md` is `../../RULES.md`. Read it before Step 1 unless its full text is already in your context.

`/plan` is a thin dispatcher: the planning happens in the `architect` subagent's own context. See `../../guides/delegated-work.md`.

## Step 1 — Resolve the spec

Take any slice number out of `$ARGUMENTS`, per **Picking the slice** in `../../guides/slices.md`, then resolve `<spec-id>` per `../../guides/spec-identifiers.md`.

If `.ptah/specs/<feature-name>/SPEC.md` is empty or missing, stop and tell the user no spec was found for `<spec-id>`.

The step is done when `<spec-id>` resolves to a spec folder whose `SPEC.md` has content.

---

## Step 2 — Pick and start the slice (sliced spec only)

On a sliced spec, pick the slice per **Picking the slice** in `../../guides/slices.md`. A slice named by number must be ready, per **Slice state** there, unless it's already started, since planning a started slice again is fine; otherwise stop, naming its blockers that aren't merged yet.

Set up the slice's worktree per **The slice's worktree** in that guide, its spec-branch check included: reuse the one an earlier run created, or create it with the command there, stopping with the error if that fails. When the slice has no `/plan completed` yet, take `<base-commit>` now, per **Base commit** in that guide.

The step is done when the slice is picked, its worktree exists, and on its first plan `<base-commit>` is taken.

---

## Step 3 — Dispatch to the architect subagent

Invoke the `ptah:architect` subagent. Its prompt must contain **only** these lines, with `<plugin-root>` per `../../guides/delegated-work.md`, plus the `Slice:` and `Worktree:` lines on a sliced spec:

```
Plan the Ptah spec at .ptah/specs/<feature-name>/
Plugin root: <plugin-root>
Slice: .ptah/specs/<feature-name>/slices/<nn>-<slug>/
Worktree: <slice-worktree>
```

The step is done when the architect returns its result.

---

## Step 4 — Handle the result

Handle the result per **Handling the result** in `../../guides/delegated-work.md`. On `complete`, the artifact goes to `PLAN.md` in the work folder, and on a slice's first `/plan completed` the entry adds `Branch: <slice-branch>` and `Base commit: <base-commit>`.

When `Open questions` isn't `none`, ask PLAN.md's **Open questions** in order once `/plan completed` is logged, and update `PLAN.md` to match each answer per **Artifact ownership** in `RULES.md`. A question the user defers stays in **Open questions** as written. When `Concerns` isn't `none`, the hand-off adds a `Concerns` list with PLAN.md's **Concerns** copied verbatim.

The step is done when the hand-off is given, after every open question has been answered into `PLAN.md` or deferred.
