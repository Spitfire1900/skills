---
name: ship
description: Use when the user asks to land this thread's work directly on the default branch, or to wrap the thread up. Triggers include "ship it", "commit to main and push to origin then clean and settle", "push to origin/main" (or dictated "origin slash main"), "merge it to main and push", and "clean and settle". Not for opening a PR, or for a plain "commit" that doesn't mention main.
---

# Ship

Land this thread's work on the default branch, push, clean up what the thread
left behind, and settle it.

Do only the steps the user named: "push to origin/main" is steps 1 and 2,
"then settle" adds step 4, "clean and settle" alone is steps 3 and 4. A bare
"ship it" or `/ship` means all four.

The request authorizes normal pushes to the default branch and deleting what
this thread created. It doesn't authorize force-pushing the default branch,
skipping hooks, bypassing branch protection, or touching other threads' work.

## 1. Commit

- Get the picture in one go: `git fetch origin`, `git status -sb`,
  `git worktree list`, `git log --oneline HEAD..origin/<default>` and
  `git log origin/<default>..HEAD`. Check the default branch's name.
- Stage this thread's changes by path. Leave edits you don't recognize alone
  and mention them at the end.
- Check the staged diff for secrets, debug leftovers, and anything the user's
  or project's instructions ban from commits.
- If the code changed since the last test run, run the focused checks. Stop
  if this work broke them.
- Follow the repo's message style and attribution rules, and split unrelated
  changes into separate commits.
- **CI:** use `[skip ci]` only if project notes, memory or the user call for
  it, for example because Actions minutes have run out. Recent commits having
  it is a hint to look for the reason, not a reason by itself.

Nothing uncommitted is fine: go on with the unpushed commits. If there are
none either, say so and go to the next step the user asked for.

## 2. Land and push

- If `origin/<default>` moved, bring the branch up to date. Rebase, or merge
  if the branch already contains merge commits, since a rebase drops them.
  Then rerun the checks on the result. Resolve simple conflicts; ask about
  ones that need a decision.
- Every commit in `git log origin/<default>..HEAD` is about to go out. If one
  isn't from this thread, stop and ask.
- Update the local default branch as well as origin. From a worktree, with
  `M` as the main checkout and the default branch checked out there:

  ```bash
  git -C "$M" merge --ff-only <branch> && git -C "$M" push origin <default>
  ```

  If `$M` has another branch checked out, or uncommitted edits block the
  merge, use `git push origin HEAD:<default>` and say that local
  `<default>` is behind.
- Rejected because the remote moved: update and try again. Rejected by
  protection or permissions: stop, report it, and offer a PR.
- Verify: `git fetch origin`, then
  `git merge-base --is-ancestor <sha> origin/<default>`.
- If the push started CI, look at the run once. Jobs that all fail within
  seconds usually never started, often because of billing: say that, not
  "tests failed". Wait for CI only if the user asks.

## 3. Clean

Only once the work is verified on origin, or there was nothing to land. Only
things this thread created; leave other threads' branches and worktrees alone.

- Stop its dev servers, containers, PR watches and background tasks. Check a
  process is this thread's before stopping it: the user may have the
  installed app open.
- Delete its scratch files, but keep images and files linked in earlier
  replies, or those links break.
- Delete its remote branch if this thread pushed it and no open PR uses it.
- Remove its worktree and local branch last, from the main checkout:

  ```bash
  git -C "$W" status --short --ignored   # expect only caches
  cd "$M" && git worktree remove "$W" && git branch -d <branch>
  ```

  This is fine for the worktree the thread runs in, as long as nothing else
  needs that folder afterwards. Keep it if it holds uncommitted work or
  something that can't be regenerated, such as an `.env` or local data. Then
  run `git switch --detach` in it so the branch can still be deleted, and
  give the path.
- No `git worktree remove --force`, `git clean`, `git reset --hard` or
  `git stash drop`. If `git branch -d` refuses, use `-D` only when the tip is
  an ancestor of `origin/<default>`.
- Never delete backups, user data, or services the user is meant to keep.

## 4. Settle

Settle only if nothing failed and nothing is waiting on the user. Otherwise
leave the thread open and say what's needed.

In T3 Code, call `t3_thread_organize` with `action: "settle"` and no
`threadId`. It applies when the turn ends. Without such a tool, say the
thread is ready to close.

## Report

Keep it to a few lines:

- the commits (SHA and subject) and the branch they're on
- what wasn't checked: CI skipped or never started, platforms not tested
- what was cleaned up, and what was kept and why
- if the worktree is gone, that follow-ups need a new thread
