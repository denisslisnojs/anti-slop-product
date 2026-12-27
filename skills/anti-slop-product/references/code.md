# Code, changes and reports

## Writing

- Comments say why, not what. Delete `// Get file icon` above `getFileIcon`.
- Search the project before writing a helper. One rule lives in one place.
- Write the simplest thing that solves the task. No layers or options for a single caller or an imagined future.
- Do not guard against the impossible. Validate at the edges: user input, files, network.
- An empty `catch` needs a comment saying why the loss does not matter.
- Keep it readable: one idea per line, words for names. Code compressed until nobody can review it is slop too.
- Clean up: unused files and dependencies, scaffolding, `console.log`, the template's README.

## Changing an existing project

- Read the file, its imports and its callers first.
- Keep the diff to the task. No unasked refactoring, renaming, extra files or dependency changes. If a change cannot be explained in two sentences, split it.
- Fix the cause, not the place where it surfaced. No `setTimeout` as a plaster, no deleting the method that is in the way.
- No package installs, `git reset`, `git checkout` over changes, or deletions unless the task needs them. Look at what you are about to overwrite.
- If the same command fails twice in the same way, stop repeating it and find out why.
- If a fix touches one of several places that do the same thing, find the others.

## Checks and hooks

A failing test, type error, linter rule or hook is a finding. Do not edit, skip, silence or route around it to get green. If you believe the check is wrong, say why and ask.

## Reporting

Generated work reports often claim more than was checked. So:

| Claim | Needs |
|---|---|
| "Written" | the files exist |
| "Builds" | the build ran, and you read its result |
| "Tests pass" | they ran now, on this code; give the count |
| "Fixed" | the failure was reproduced first and is gone |
| "Pushed", "deployed" | you looked at the branch, pull request or live address |
| "Works for the user" | you walked the path in the running product |

Name the branch, file or environment a claim covers. Call a cause a hypothesis until something isolates it. List what was skipped and anything you changed beyond the request.
