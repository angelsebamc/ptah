# Worktrees

How Ptah keeps one spec per git worktree: finding a spec that lives in another one, and creating a spec's worktree.

`git worktree list --porcelain` lists every worktree of the repository, with its folder on the `worktree <path>` line and its branch on `branch refs/heads/<branch>`. The first one is the **main checkout**. Skip any marked `bare` or `prunable`, and every slice worktree: its branch is another local branch's name plus `-slice-<n>`, and it holds only code, per **The slice's worktree** in [`slices`](./slices.md), so a spec folder in it is a stale copy. `git rev-parse --show-toplevel` prints the current one.

Ptah works on a spec only from the worktree that holds it. The user opens that folder with their agent; a command never changes folder to carry on there.

## Finding a spec in another worktree

When a spec isn't in the current checkout, look for it by the same match in the `.ptah/specs/` of each of the other worktrees. When several hold the same spec, it belongs to the one whose branch names it by the rule in **The git branch** in [`spec-identifiers`](./spec-identifiers.md); if that doesn't leave exactly one, list them all. When the match gives different specs, stop, list them with their folders, and ask for the full folder name.

A spec found this way stops the command: name the spec and the worktree's folder, and tell the user to open that folder with their agent and which command to run there.

## Creating the spec's worktree

This ends with `<spec-root>`, the root of the checkout the spec is written in.

**Reuse before creating.** Look for local branches that name the spec by the rule in **The git branch** in [`spec-identifiers`](./spec-identifiers.md), leaving out slice branches; with several, ask which one to use. If that branch is checked out in a worktree, the current one included, that worktree is `<spec-root>`: create and prepare nothing.

**Create.** The folder is `<repo>-<id>`, beside the main checkout's folder, with `<id>` the spec's display id. If it already exists, ask for another. For a branch that exists, run `git worktree add <folder> <branch>`. Otherwise settle the name and base, and fetch the base, per **Creating the spec's branch** in [`spec-identifiers`](./spec-identifiers.md), even with uncommitted changes, since the current checkout isn't touched. Then, in place of its `git switch`, run:

```sh
git worktree add --no-track -b <name> <folder> origin/<base-branch>
```

The new folder is `<spec-root>`. If the user skips the branch, `<spec-root>` is the current checkout. If the worktree can't be created, or the base can't be fetched and the user turns down the last fetched one, show the error and ask whether to try again or write the spec in the current checkout, so the confirmed spec isn't lost.

**Prepare.** Git brings only tracked files, so a new worktree needs the rest before anyone can work in it. Copy `.ptah/ptah.yml` from the current checkout, and each path in `worktrees.copy` from the main checkout to the same relative path, leaving alone whatever the worktree already has. A path that is missing from the main checkout or leads outside the repository is skipped and reported to the user. Then run `worktrees.setup`, if set, from the worktree's root. A setup that fails doesn't stop the command, since the spec doesn't depend on it: show its error and keep the worktree.

The worktree is ready when `ptah.yml` is there, every path in `worktrees.copy` is there or reported, and the setup command has succeeded or its error has been shown.
