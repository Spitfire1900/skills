---
name: catch-up
description: Trigger this if the user says 'catch up', 'catch me up', or asks for a status check on an old thread ("where are we", "check pr too"). Not for "resume" or "continue where you left off", which mean keep working.
---

# Catch Up

Get the user back into this thread in 15 seconds. Adapted from
t3dotgg/tstack `catch-up`.

Context: the user is an outside contributor to a number of codebases, and
there maintainers' PRs win. They also maintain their own repos, where they
make the calls. Many threads have no PR at all: research, infra, or personal
projects.

A "catch up" request authorizes reading, rebasing with `--force-with-lease`,
and turning a PR watch back on if the harness has one. Nothing else: no
closing, commenting, cleanup or settling. If those look right, recommend them
in the summary. Never merge. Never delete backups, rollback copies or user
data.

## 1. Work out what this thread produced

Skim the thread from the start and list what it left behind. A thread can
have several:

- **PRs:** take the repo from each PR URL, which may differ from the thread's
  working folder.
- **Issues:** ones it filed, commented on or set out to fix.
- **Local branches or worktrees:** with unpushed or uncommitted work. Note
  each path.
- **Deliverables:** an answer, a report or page, pushed commits, an install
  or a running service.
- **Open question:** the thread was waiting on the user.

If the thread did code work, find the local checkout it used: the worktree or
path named in the thread, otherwise the working folder if it's a clone of
that repo. Don't clone anything new.

## 2. Find out where things really are

Never trust the thread's own record or earlier messages for state; it goes
stale. Check live, and only what applies:

- **PRs:** `gh pr view <url>`, or the forge's equivalent, for state,
  mergeability, checks, reviews and last update.
  - Did the problem get fixed, removed or replaced on the default branch?
  - On someone else's repo: does a maintainer's open or merged PR cover it?
    Search `gh pr list --repo <owner/name> --state all --search "<keywords>"`.
    Keyword search ranks poorly and misses PRs, so also list what merged into
    the PR's own files since the thread's work began:
    `git log <base> --since="<YYYY-MM-DD> 00:00" --oneline -- <files>` (a bare
    date means that day at the current time, which drops commits). Read the
    ones that change the same function or behavior.
  - Does the repo cap open PRs per contributor (check CONTRIBUTING)? If so,
    count the user's open PRs against the cap.
- **Issues:** is each one still open? If closed, find the PR that did it:
  `gh issue view <n> --repo <owner/name> --json state,closedByPullRequestsReferences`.
  Read that PR even if this thread already mentioned it or its number.
- **Related PRs you found:** for each, work out what it covers, what it leaves
  to this thread, whether the two conflict, and whether its testing proves
  something this thread couldn't.
- **Local branches:** `git fetch` in that checkout. Did the default branch
  absorb or obsolete the work?
- **Deliverables:**
  - Is the answer still true? Re-check the time-sensitive facts it relied on
    (versions, prices, deprecations, open issues) if that's cheap.
  - Is the pushed work still on the branch?
  - Is the install or service still up? Use read-only checks only.
- Other threads about the same issue: Analyze which one makes the most sense
  to keep.

If the work is clearly no longer needed (PR merged, fix on main, a
maintainer's PR covers it, or the thread delivered what was asked and nothing
is waiting on the user), skip step 3 and recommend settling in step 4.

## 3. Modernize (code work still needed)

Work in the checkout found in step 1. If there isn't one, skip the rebase
and say so.

- Check base-branch changes since the branch diverged for conceptual
  conflicts. A clean rebase does not prove the change still fits.
- If the goal holds but the implementation no longer fits, stop before
  pushing and describe the smallest rewrite.
- **PR branch:** rebase onto the fetched base. Use a disposable worktree if
  the checkout has uncommitted user edits. Check with `git range-diff`, run
  focused checks, and push with `--force-with-lease` against the pre-rebase
  SHA.
- **Local branch with no PR:** rebase it only if it's clean. Leave dirty
  edits untouched and note them.
- If CI is red, say whether the same failure is on main before blaming the
  PR.
- If the PR is waiting on review or CI, the harness can watch PRs, and the
  watch is gone, turn the watch back on.

## 4. Summarize

Leave the thread open; don't settle or archive it. Write in plain English, no
commit logs:

- **What this is:** one sentence on the problem and whether it still matters.
- **Where it's at:**
  - For code: PR or branch link, rebase status, live CI and review state, and
    the open PR count against the cap if the repo has one.
  - For everything else: what was delivered, where it lives, and whether it
    still holds.
- **Related work:** only if step 2 found any. Link each PR that fixed part of
  this, overlaps it or competes with it, and say in one sentence what that
  means for this thread. Include ones already merged.
- **What's left:** 1–3 bullets on real blockers.
- **Next step:** one action or one decision, recommendation first. If the
  thread was waiting on the user, repeat that exact question. When the work
  is no longer needed, start with `Settle:` (settle or archive the thread),
  give the reason, and list what wrapping up would involve: PRs to close (and
  whether that frees a capped slot), PR watches, scheduled tasks tied to this
  thread, and processes or worktrees it started. Do none of it.
