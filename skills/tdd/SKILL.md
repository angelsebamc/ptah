---
name: tdd
description: 'Builds a change test first, one behavior at a time: test list, red, green, refactor (Kent Beck''s Canon TDD). Use only when the user asks for TDD or test-first work, or when a Ptah command or agent calls it.'
argument-hint: '[<task>]'
---

# /tdd

Build the change **test first**, one behavior at a time, following Kent Beck's *Canon TDD*. When you catch yourself making one of the **mistakes** below, undo it before going on.

The task is `$ARGUMENTS`. When that's empty, it's the work already under way; when there isn't any, ask what to build. When the project has no way to run tests, say so and ask before adding one.

## Step 1 — List

Run the project's test suite before changing any code, unless you already know which tests fail. Leave those tests alone.

Write the **test list**: the scenarios the change has to handle, one line each. Cover the basic case, its variants (edge cases, failures), and the existing behavior the change could break. What can't be tested first, such as styling or config, stays off the list: build it directly.

**Mistake:** mixing in implementation design. A scenario says what should happen; how the code will do it waits until there's a test asking for it.

The step is done when you know which tests already fail, and every behavior the task asks for is on the list or can't be tested first.

## Step 2 — Red

Pick **one** scenario and turn it into a runnable test: setup, a call to the code, and assertions on the result. Writing the test is where you design the interface, from the caller's side.

**Mistakes:**

- Writing tests without assertions, just for code coverage. Start from the assertions and work backwards to the setup.
- Turning the whole list into tests, then making them pass one by one. What one test teaches you can change the rest, so they stay as lines on the list.

Run the test and watch it fail. The step is done when it fails because the behavior is missing. If it passes, either the behavior already exists and the scenario is done, or the test doesn't check it and needs fixing.

## Step 3 — Green

Change the code until this test and every earlier one genuinely pass. A case you discover on the way goes on the list.

**Mistakes:**

- Deleting assertions and pretending the test passes.
- Copying the value the code computed into the test's expected value. That throws away the double check: expected values come from the task.
- Mixing refactoring into making the test pass. Make it run, then make it right.

The step is done when a run shows this test passing and no test failing that passed before the work began. Cross the scenario off.

## Step 4 — Refactor

Now, with the tests green, improve the design of the code this work touched if it needs it, keeping its behavior.

**Mistakes:**

- Refactoring further than this work needs.
- Abstracting too soon. Duplication is a hint, not a command: leave it until the right abstraction is clear.

The step is done when the tests are still green.

## Step 5 — Repeat

Go back to **Red** with the next scenario. The work is done when the list is empty.
