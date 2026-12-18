# rStack

## 0.5.0

### Minor Changes

- ce4862a: Add the catch-up skill. It checks old threads against live GitHub state, reports only what is left, proposes dropping obsolete work, resumes the rest, and cleans up and settles finished threads.

## 0.4.1

### Patch Changes

- bb098cb: babysit no longer posts messages when a wake needs no action, asks each pending decision and reports each failure once, keeps watching while it waits on a decision or someone else, and also watches the other PRs the session opened.
- 9b03c8f: yeet now runs no-comments before committing instead of skipping it. no-comments can be loaded by the agent, and yeet reports when it cannot load the skill.

## 0.4.0

### Minor Changes

- c662bab: yeet now opens work that builds on another open PR, or splits into several PRs, as a stack with gh-stack instead of separate PRs off the default branch.

### Patch Changes

- c2ae0b9: babysit now replies on and resolves review threads it fixed, and closes wrong or pre-existing findings with a one-line reason instead of leaving them open.
- 0cd5616: babysit now retargets and rebases a stacked PR as soon as the PR below it merges, so no PR merges into another PR's branch. It uses gh-stack when installed.
- 2f041ff: babysit and yeet now update the PR title and body when a pushed change alters what the PR does, so the description matches the current diff.

## 0.3.0

### Minor Changes

- 9789c8d: yeet now runs no-comments on the change before committing, when that skill is installed.

## 0.2.1

### Patch Changes

- b99088d: babysit now fixes failing CI and rebases away merge conflicts on ready and approved PRs without waiting, and asks only when it is unsure of the fix.

## 0.2.0

### Minor Changes

- 4c73310: Add the babysit skill. Say "babysit" to watch an existing PR: keep CI green and the branch current, fix agreed review findings, and surface only feedback that needs your judgment. yeet now opens the draft PR and hands it to babysit, so install both.
- b521a2e: Add the council skill. Say "council" to get review from Claude Opus, GPT Sol, and Grok, preferably run through Cursor, and loop until they agree.
- 81f6aea: yeet now fixes clearly correct review findings right away, including ones from bots and review agents, and asks the user only about debatable feedback.
- 790f00b: yeet now stays quiet when nothing needed action, rebases the PR onto its base when it falls behind or conflicts, and fixes AI review findings it agrees with without asking.

### Patch Changes

- 6dc5772: yeet now treats the authenticated GitHub account as the user's review account and asks only when that account looks like a bot or is not the PR author.
- afa7204: yeet no longer includes commit signing instructions.
- 19c6974: Trim the yeet skill instructions without changing its behavior.

## 0.1.0

### Minor Changes

- fb435ff: Package the unslop, no-comments, and yeet skills for installation through skills.sh. Yeet keeps the draft PR's CI green, fixing failing checks until every required check passes on the latest commit.
