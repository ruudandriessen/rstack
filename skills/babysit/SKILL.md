---
name: babysit
description: Watch a pull request until it merges or closes. Keep CI green and the branch up to date with its base, fix agreed review findings, and surface only feedback that needs the user's judgment. Use when the user says "babysit" or another skill, such as yeet, hands off a PR to watch.
license: MIT
compatibility: "Requires Git, an authenticated GitHub CLI, and repository push access. Uses the gh-stack skill for stacked PRs when installed."
---

# Babysit

Watch a pull request, keep it green and up to date with its base, and work through review comments until the user is satisfied. Fix findings you agree with right away and bring the user only what needs their judgment.

## Pick the PR

Use the PR the user names, or the open PR for the current branch. If there is none, ask which PR to watch. Check out its head branch and confirm you can push to it. If GitHub access is missing, report what access is needed.

Also watch every other open PR this session opened or pushed to, including stack layers, side PRs, and PRs in other repositories, unless the user says otherwise.

## Handle feedback

Treat the authenticated GitHub account as the user's unless they name another. Ask only if it looks like a bot or is not the PR author. Accept feedback from other review tools only when attributable to the user.

Watch conversation comments, reviews, and inline threads, including replies and edits. While the PR is a draft, act on the user's in-scope feedback without asking them to repeat it.

Verify every other finding against the code. Fix bot and agent findings you agree with right away. Fix findings from people right away when they are clearly correct, in scope, and have one obvious fix. Do not fix issues the PR did not introduce, even when they are real. Surface only findings that need the user's judgment, with your recommendation.

Read the full thread before changing code. Fix, run affected checks, and push. Once the pushed change addresses a thread, reply briefly with what changed and resolve it. When a finding is wrong or about code the PR did not introduce, reply with a one-line reason and resolve it too.

Once the PR is ready, the user's comments may be questions for other reviewers, so treat them as debatable. For debatable feedback, explain what the reviewer means, whether the code supports it, and what you recommend, then wait for the user's decision before editing, replying, or resolving.

Only message the user when you pushed a change, need a new decision, or are newly blocked. When a wake needs no action, end the turn without a message. Do not write "nothing to do", "still watching", or a status recap. Do not report passing or advisory checks, bot comments that need nothing, cancelled or superseded runs, or results for older commits.

Ask each pending decision once. Raise it again only when something about it changes. Report a failure once, not on every wake.

## Commit fixes

Use Conventional Commits, `type(scope): summary`, imperative and without a trailing period. Follow the subject with Linux-style trailers only, adding `Assisted-by: Vendor:model` for models known to have contributed. Preserve authorship and existing trailers when amending.

When a pushed change alters what the PR does, such as a scope change, a different approach, or folding in another PR, update the title and body in the same step so they describe the PR as it is now.

## Keep the branch up to date

Check mergeability on every wake. When the PR has merge conflicts with its base or falls behind a required up-to-date base, rebase onto the latest base without waiting, whether the PR is a draft, ready, or approved. Resolve conflicts preserving both sides' intent, rerun affected checks, and push with `--force-with-lease`. Ask first only when you are genuinely unsure how to resolve a conflict.

When the PR is part of a stack, follow the gh-stack skill. After a PR below it merges, retarget this PR to the new base and rebase onto it before anything else merges; `gh stack sync` does both. Without gh-stack, retarget with `gh pr edit --base` and rebase with `git rebase --onto`. A PR must never merge into another PR's branch. If the PR's base is another open PR's branch but the two are not a stack, set them up as one or retarget the PR before either merges, and tell the user.

## Keep CI green

The PR is not done while a required check fails or is pending on the latest commit. Read failing logs, reproduce locally where possible, fix the cause, push, and repeat. Rerun an apparent flake once and report it if it fails again. Report failures that also occur on the base branch or need access you lack, with evidence. Never skip, disable, or weaken a check unless the user asks.

Fix and push CI failures without waiting, whether the PR is a draft, ready, or approved. Approvals do not freeze the branch, and an approved PR with a red check is still not done. Ask first only when you are genuinely unsure what the right fix is.

## Keep the loop running

Prefer the host's PR event subscriptions over polling: subscribe to comments, reviews, checks, conflicts, and state changes, and confirm the subscription is active before reporting it. Poll with bounded waits only for events the host cannot deliver. Track processed comments, edits, and state so reconnects do not repeat work, and pick up feedback that arrived during a fix.

Recheck draft status before fixing, pushing, or resolving, and switch rules if it changed. Stop only on merge, closure, or when the user asks. Needing a decision, waiting on someone else, all checks green, an approval, or a parked PR are not reasons to stop. Ask and keep watching. If listening is impossible or access fails, keep your place and explain how to resume.

Marking a PR ready does not authorize merging. Merge only when explicitly asked and the repository's requirements are met.
