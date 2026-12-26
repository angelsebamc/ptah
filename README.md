<p align="center">
  <img src="assets/logo.svg" alt="Ptah logo" width="140">
</p>

<h1 align="center">Ptah</h1>

<p align="center"><b>Conceived as a spec. Spoken into code.</b></p>

> [!NOTE]
> Ptah is a work in progress. Skills, files and config can change at any time.

In Egyptian mythology, Ptah is the creator god of Memphis, patron of craftsmen, architects and builders. According to the myth, he brought the world into being by conceiving it in his heart and speaking it with his tongue. Ptah, the workflow, does the same with your code: every feature is conceived as a spec, takes shape in a plan, and comes into being by the hand of an agent.

Ptah is a Claude Code plugin. You write a spec, and Ptah plans, implements, reviews and fixes it one step at a time. Every step leaves a file you can read in `.ptah/specs/<spec>/`.

![The Ptah workflow](assets/workflow.svg)

## Install

```sh
git clone https://github.com/angelsebamc/ptah.git
cd your-project
claude --plugin-dir /path/to/ptah
```

## Use

Run these inside Claude Code, in your project:

| Command | What it does | Writes |
|---------|--------------|--------|
| `/ptah:config` | One-time setup: fix defaults, whether `/ptah:implement` runs the review, whether `/ptah:implement` and `/ptah:fix` use TDD, your ticket server (optional), and whether each spec gets its own git worktree | `.ptah/ptah.yml` |
| `/ptah:grill [topic]` | Grills you about any plan, idea or decision, one round of questions at a time, until you share a design concept. Needs no spec. | nothing |
| `/ptah:spec [ticket]` | Runs `/ptah:grill` on the feature, or picks up a grill you already ran, then writes the spec. Pass a ticket id or URL to start from it: what the ticket links to is read too, and what the feature needs from it is saved in the spec's `refs/`. A ticket labeled `ready-to-develop` already holds the spec, so you're asked only about what's unclear in it. Without a ticket, you can file the spec on your ticket server, with that label, instead of creating a spec folder. | `SPEC.md`, or a ticket |
| `/ptah:plan` | Writes the technical plan | `PLAN.md` |
| `/ptah:implement` | Writes the code from the plan | code + `IMPLEMENTATION-SUMMARY.md` |
| `/ptah:tdd [task]` | Builds any change test first, one behavior at a time: test list, red, green, refactor, after Kent Beck's *Canon TDD*. Needs no spec. | code + tests |
| `/ptah:review [--base <ref>]` | Reviews the code on three axes in parallel, each in a fresh context: spec, standards, correctness. Findings are defects or judgements; the review is `approved` when there are no defects. Works without a Ptah spec too: against a ticket, or on standards and correctness alone. | `REVIEW.md` |
| `/ptah:fix` | Fixes every review finding, or only the codes you name, then run `/ptah:review` again (optional after an `approved` review, which only leaves judgements to fix) | Fix Summary in `REVIEW.md` |
| `/ptah:resume` | Shows where a spec stands | nothing |

When a review comes back `approved`, the work is ready for a PR.

`/ptah:review` compares your branch with the branch it was cut from (`main`, `develop`, a `release/*` branch), not the repo default. Pass `--base <ref>` to pick another. On a branch with no Ptah spec, it writes to `.ptah/reviews/`.

You can leave out the spec id: Ptah takes it from your git branch, or asks you to pick one. If you're not on the spec's branch, Ptah offers to switch to it, or to create it when it doesn't exist yet.

To work on several specs in parallel, turn on worktrees in `/ptah:config`. `/ptah:spec` then creates a branch and a git worktree for each new spec, in a folder beside your project, copies the ignored files you listed and runs your setup command. Open that folder with your agent to carry on. Run a command for a spec that lives in another worktree, and Ptah tells you which folder to open.

Everything that happens is logged in the spec's `LOGS.md`. Starting a new session? Run `/ptah:resume`.

## Principles

- **Every step leaves a file.** The ticket, `SPEC.md`, `PLAN.md`, the code with `IMPLEMENTATION-SUMMARY.md`, and `REVIEW.md` are the audit trail, tied together by `LOGS.md`. Steps share nothing but the spec folder and the code, so you can read exactly what each one worked from.
- **Commands are building blocks, not a pipeline.** Run any one, in any order, as often as you need. Each checks that what it needs exists.
- **A command runs another only when your config allows it.** `/ptah:implement` runs `/ptah:review`, and `/ptah:implement` and `/ptah:fix` use `/ptah:tdd`, when `.ptah/ptah.yml` says so; otherwise each command stops when its work is done.
- **Reviews start fresh.** The reviewers see only the spec (`SPEC.md`, or the ticket when there's no Ptah spec) and the code, never the plan, the implementer's summary, or the conversation that wrote it, so they can't inherit the reasons the code was written that way.
- **Fail loudly.** A command stops when something it needs is missing (the previous step's file, the ticket, the ticket server, a valid result from its agent) instead of guessing past it.
