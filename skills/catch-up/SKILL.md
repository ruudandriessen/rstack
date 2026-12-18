---
name: catch-up
description: Get the user back up to speed on an old thread, or on all open threads, from live state. Report only what is left, propose dropping obsolete work, and pick up the rest. Trigger on "catch up", "catch me up", "where are we", "what's left", or a short status question after a break.
license: MIT
compatibility: "Requires Git and an authenticated GitHub CLI. Uses T3 Code thread tools to read sibling threads, triage all threads, and settle; without them, covers the current thread and its PRs only. Hands continuing PRs to the rStack babysit skill."
---

# Catch up

Tell the user what is left on old work, using live state rather than the thread's last report. Drop work that no longer matters and get the rest moving again.

## Scope

In a thread with prior work, catch up on that thread: its PRs, issues, branches, and the work it handed to other threads. With no prior work in context, catch up on every unsettled, unsnoozed thread. Without T3 Code thread tools, ask which PRs or branches to cover.

The request authorizes reading anything, rebasing branches this thread owns, resuming stopped work, and cleaning up what the thread started. Closing PRs or issues, commenting, and changing tickets need the user's yes. One yes can cover a whole list.

## Check live state

Fetch the latest base. For each PR the thread opened or took over, check its state, CI, mergeability, unresolved review threads, and how far it is behind its base. Read sibling threads in the same group, threads watching the same PR, and threads this one delegated to; the answer often sits there.

Give each piece of work one verdict, with evidence:

- **Continue:** the problem still exists on the base branch and this approach still fits it.
- **Rework:** the goal holds, but the code it touches was moved, replaced, or redesigned. Name the smallest rewrite.
- **Drop:** already merged, fixed on the base branch, covered by a teammate's merged or further-along PR, or obsolete after a design change.

Choose Drop only on clear evidence. When unsure, choose Continue and say why.

## Report

Lead with a table of what is left, one row per PR or open item: link, state, CI, blocker, next step. Leave out finished work. Use real numbers and links, not estimates. Below the table, list each decision the user needs to make, with your recommendation first. Explain any term the user has not seen before.

For a catch-up across all threads, put one row per thread, sorted so the threads that need the user come first, and link each thread. Flag settled threads that still have open PRs or unpushed commits. Offer to start a thread for each item to continue.

## Act

Without waiting for the user:

- Resume a thread whose last run failed or stopped, from where it stopped.
- For each Continue PR, follow the babysit skill. If babysit is not installed, rebase onto the base, fix failing checks, and push with `--force-with-lease`, then say the PR is not being watched.
- For Rework, stop before pushing and wait for the user's decision.

After the user approves a Drop, close our PRs and the issues we opened with a one-line reason. If a teammate's open PR replaces ours, leave the shared issue open, and comment on their PR with a link to ours.

## Settle

When nothing is left for the thread, clean up what it started: stop PR watches, background tasks, and dev servers, then remove its worktrees and branches. Identify each one by its recorded handle, such as a task ID, a worktree path the thread created, or a branch it pushed, never by port or name pattern. Leave uncommitted user changes and shared resources in place and list them. Then settle the thread with `t3_thread_organize`. If a close, comment, or cleanup step failed, report it and leave the thread unsettled.

## Example

The user returns to a thread after three days and asks "where are we?". The agent finds one PR merged by a teammate, one PR green and waiting on review, and one PR 40 commits behind main whose touched module was replaced. It replies with a three-row table, proposes dropping the third PR with a link to the replacing commit, and hands the second PR to babysit.
