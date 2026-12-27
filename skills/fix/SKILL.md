---
name: fix
description: 'Applies the findings in a Ptah REVIEW.md, or only the codes you name, in auto, plan, or interactive mode, and appends a Fix Summary.'
argument-hint: '[<spec-id>] [<slice>] [codes…] [-a | -p | -i]'
disable-model-invocation: true
---

# /fix

Fix the findings in a spec's `REVIEW.md` and record what changed next to them.

`RULES.md` is `../../RULES.md`. Read it before Step 1 unless its full text is already in your context.

## Step 1 — Parse command arguments

The arguments are an optional spec identifier (see `../../guides/spec-identifiers.md`), then optional finding codes, then an optional mode flag. Take any slice number out first, wherever it sits, per **Picking the slice** in `../../guides/slices.md`. A finding code is `SP`, `ST`, or `CO` followed by digits. If the first positional is shaped like a code, or a comma-separated list of codes, the spec identifier was omitted and every positional is a code; otherwise the first positional is the spec identifier and the rest are codes. Commas, spaces, or both separate codes. Match codes case-insensitively everywhere, and drop duplicates.

`-a`, `-p`, `-i` pick this run's mode: `auto`, `plan`, `interactive`, per **Fix mode** in `../../guides/vocabulary.md`.

Examples:
- `/fix k3f9 CO2 -p` — fixes only CO2, in plan mode
- `/fix sp1,st2` — the spec comes from the branch or this session; fixes only SP1 and ST2
- `/fix k3f9 2` — fixes every finding in slice 2's review

Stop on any of these, telling the user what's wrong and what's valid:

- A positional after the spec identifier that isn't shaped like a code: name it, and show what a code looks like (`SP1`, `ST2`, `CO3`).
- More than one mode flag: name the conflicting flags and ask for one.
- Any other flag: name it, and list the supported flags: `-a` (auto), `-p` (plan), `-i` (interactive).

The step is done when every argument is accounted for as the spec identifier, the slice number, a code, or the mode flag.

---

## Step 2 — Resolve the spec, mode and scope

Check the config per **Required keys** in `../../guides/config.md`, then resolve `<spec-id>` per `../../guides/spec-identifiers.md`. The mode is the flag if Step 1 found one, otherwise `commands.fix.mode`. TDD is **on** when `commands.fix.tdd` is `true`.

The **review folder** is the work folder, per **Slice state** in `../../guides/slices.md`; on a sliced spec, pick the slice per **Picking the slice** there. A slice's fixes are made in its worktree, per **The slice's worktree** in that guide.

Read `REVIEW.md`, `PLAN.md` and `IMPLEMENTATION-SUMMARY.md` in the review folder. For the final review, read every slice's `PLAN.md` instead. If `REVIEW.md` is empty or missing, stop: tell the user `<spec-id>` has no review yet and to run `/ptah:review <id>` first. If a code from the arguments isn't a finding in `REVIEW.md`, stop, naming the code and listing the findings `REVIEW.md` does hold for `<id>`.

The **scope** is every finding in `REVIEW.md`, defects and judgements alike, or only the named codes when the arguments name any. A finding with `Same as: <code>` travels with the finding it names: either one in scope brings in the other. Every finding outside the scope is **deferred**. In every count this command shows or logs, leave out a `Same as:` finding when the finding it names is of the same kind, so each problem counts once.

Find the project's standards per `../../guides/project-standards.md`, reading only the parts that apply to the findings in scope. Follow them while fixing.

The step is done when the mode is set and every finding in `REVIEW.md` is either in scope or deferred.

---

## Step 3 — Apply the fixes

### Applying a finding

Apply a finding's `Fix:` at its own `file:line` and at every location on its `Also at:` line. A `Same as:` finding is fixed together with the finding it names, in one change at the locations of both, using the named finding's `Fix:` even when the two disagree, since the earlier axis outranks the later.

Stay surgical: change only what the findings in scope document, and leave the code around them as it is. A fix that removes one failure mode but creates another is a trade: say so in the plan, the interactive prompt and the Fix Summary, and keep going, even in `auto`. While applying, post at most one short progress line per finding, such as `CO1 done, running tests for CO2…`; explanations belong in the Fix Summary.

Each of these is a **Stop and ask** from `RULES.md`, in every mode including `auto`:

- A fix needs a design change.
- A fix adds a dependency `PLAN.md` doesn't list.
- A project standard conflicts with a finding's `Fix:` line.
- With TDD on, a new test won't pass. Leave the test as it is.

### With TDD on

When the project has no way to run tests, fix directly and skip the rest of this section. Otherwise run its test suite before the first fix. Tests that already fail go to **New issues found during fix**, and you leave them alone.

Apply a finding whose fix changes behavior with the `ptah:tdd` skill, as a scenario on its test list. Any other finding gets no new test.

### Directives by code

In `plan` and `interactive`, the user can steer findings by code in a free-form reply, several per message, e.g. "CO2: use the existing validator instead. ignore ST1. SP3 is already fixed."

| Directive | Effect |
|---|---|
| A different approach for a code | Replaces the finding's `Fix:` line. Recorded as user-directed. |
| Ignore / skip | Finding moves to **Skipped**: ignored by user, plus any reason given. |
| Already fixed | Finding moves to **Skipped**: already fixed (per user). Taken on the user's word. |
| Drop instances, e.g. "ST5: leave `api/b.ts:40`" | Those locations stay as they are. The rest of the finding is applied and noted as dropped by user. |

A directive for a code that isn't in scope, or one that's ambiguous about what to do, is a stop and ask.

### By mode

**`auto`**: apply every finding in scope without asking. Only the stop-and-ask cases above interrupt it.

**`plan`**: before touching any code, show a fix plan headed with the spec id. For each finding in scope, give its code and title, a one-line summary of the intended change (with any trade), and the files it will modify; when its `Also at:` isn't `none`, add the number of extra instances. Then list the deferred codes (or none), the mode, and the total per kind (e.g. 2 defects, 1 judgement), and ask whether to apply it all, inviting a "yes" or steering by code. A "yes" applies the plan as shown. A reply of directives applies the plan with them folded in: it is itself the confirmation, so re-ask only if something needs clarifying. A plain decline is a stop and ask about what to do differently.

**`interactive`**: work through the findings in scope one at a time. For each, state its code, title and `file:line`, describe the intended change in a line or two with its number of `Also at:` instances and any trade, and ask whether to apply it, skip it, or take a different approach. Wait for the reply; any directive by code applies, including ones for findings later in the list. Apply, and note the result briefly.

The step is done when every finding in scope is fixed or skipped and, with TDD on, no test fails that didn't already.

---

## Step 4 — Record the fixes

Append a Fix Summary to `REVIEW.md`, in this format:

```markdown
## Fix Summary — <date>

### Mode
<auto | plan | interactive>

### Fixed
- [x] SP1 — <title> — <brief note on how it was fixed>
- [x] CO1 — <title> — <brief note> (trades <old failure mode> for <new>)
- [x] CO2 — <title> — <brief note> (user-directed: <the approach given>)
- [x] ST2 — <title> — <brief note> (dropped by user: <file:line>, …)
- [x] CO4 — <title> — <brief note> (per <file>:<line>: <the standard>)
- [x] ST3 — <title> — fixed with CO1

### Skipped
- [ ] ST1 — <title> — ignored by user<: reason, if given>
- [ ] SP3 — <title> — already fixed (per user)
<"None" if every in-scope finding was applied.>

### Deferred
- [ ] SP2 — <title> — deferred: not named this run
<"None" if no codes were given.>

### Tests
<With TDD on: each new test with the finding it proves (CO1 — `<path>` — <test name>), each fixed finding with no new test and why, and the last run of the suite: the command and its real result; or that the project has no way to run tests. "TDD off" when the setting is off.>

### New issues found during fix
<Any new issues discovered while fixing. "None" if clean.>
```

Cite a standard on the line of each fix it shaped. Every finding in `REVIEW.md` appears exactly once, under Fixed, Skipped, or Deferred.

Update `SPEC.md`, `PLAN.md` and `IMPLEMENTATION-SUMMARY.md` per **Artifact ownership** in `RULES.md`.

Append `/fix completed` to `.ptah/specs/<feature-name>/LOGS.md` per `../../guides/logs-format.md`, with the `Slice:` of the review it fixed, if any. When that slice is still approved, per **Slice state** in `../../guides/slices.md`, offer the merge per **Merging a slice** there.

---

## Step 5 — Hand off

Hand off per `../../guides/result-format.md`, with the review folder's `REVIEW.md` (fix summary appended) as the artifact. The key facts are the mode, the fixed, skipped and deferred codes (`none` where empty), the `Tests:` value from the `LOGS.md` entry, and whether new issues were found, with a note if so.
