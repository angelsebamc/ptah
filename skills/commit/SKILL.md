---
name: commit
description: 'Commits staged or working-tree changes in any git repo with a Conventional Commits 1.0.0 message that follows the project''s own commit rules. Use when the user asks to commit, stage and commit, split changes into commits, write or check a commit message, or mentions conventional commits, or when a Ptah command calls it.'
argument-hint: '[<hint about the change>]'
---

# /commit

`$ARGUMENTS`, if given, is the user's hint about what the change is. Use it, but the diff decides.

A Ptah command that calls this skill says which folder and changes to commit. What the user asked of that command is the go-ahead, so nothing here waits for another.

## Writing the message

Messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). The project's written rules win wherever they differ: a commit section in its `CLAUDE.md`, `AGENTS.md` or `CONTRIBUTING.md`, or a commitlint config. Its log only supplies names, such as scopes and ticket ids, never a format the spec doesn't allow.

The type comes from what the change does, not from the file's extension. A prompt, config or template that changes how something behaves is a `feat` or `fix`, even in Markdown; `docs` is for text that only people read. The scope is optional: the narrowest name that covers the whole change, reusing one from the log when it fits, and left out when the change spans several areas.

The description is imperative and lowercase with no trailing period, and the whole first line stays within 72 characters. It says what changes for whoever uses the code, not which file was edited: `fix(auth): keep the session when the token refreshes`. Add a body, wrapped at 72 characters, only for a why the description doesn't make obvious, or as a short bullet list when several files changed.

Footers are one block after a blank line, with no blank lines inside it, because Git reads only the last paragraph. Each is `Token: value`, with wrapped lines indented. A ticket goes in as `Refs: <ticket-id>`, and a `revert` names the commits it undoes in `Refs:` too.

A change is breaking when upgrading stops someone's existing data, calls, config or habits from working. Mark it with `!` before the colon and a `BREAKING-CHANGE:` footer that says what they must do. Keep the hyphen: with a space, Git reads none of the footers.

## Choosing what goes in

Never commit to the repo's default branch: when it's the current one, stop and ask for a branch name. Go on once the current branch is a working branch.

Then read the change: the status, the staged and unstaged diffs, any untracked files, the recent log and the project's commit rules. Diff with `--ignore-cr-at-eol`, because Windows checkouts can show files as modified when only their line endings differ, and those files stay out of the commit.

When a Ptah command named the changes, those are the commit; if a secret is among them, stop and ask. Otherwise, if something is staged, that is the commit. If nothing is, pick the files to propose, leaving out secrets, scratch files and machine-local settings.

Make one commit per intent. When the change holds more than one, such as a fix and an unrelated docs edit, propose a split and say which files go where.

The choice is made when you can say what every changed file is for and whether it goes in, and every file that does belongs to exactly one commit.

## Committing

Show the user each message with the files it covers, and wait, unless a Ptah command called this skill. On a go-ahead, make the index hold exactly what that commit covers, leaving unstaged edits to an already staged file out, and commit with a heredoc so the message keeps its newlines:

```bash
git commit -F - <<'EOF'
<message>
EOF
```

Push, amend or skip hooks only when the user asks.

The work is done when the log shows every agreed commit with the intended files, and you have reported each one's hash and subject.
