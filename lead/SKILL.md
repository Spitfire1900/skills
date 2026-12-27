---
name: lead
description: Use in ThreadYard or T3 Code when the user wants this thread to run other threads. Triggers include "lead this", "make a crew", "split this into threads", "split the rest into a crew", "plan this and split it up", "check X in a second thread and report back", "take over that thread", "how is the crew doing", "let the crew go" and "keep looking after this". Also use when a message starts with "[crew]". Not for short helper tasks that end inside this turn (use a subagent), or when your own first message says that you are in a crew.
---

# Lead

**Are you a thread in ThreadYard? Then this file doesn't apply.** You are if you have a tool
named `crew_plan`, or your instructions say that you run inside ThreadYard. Tools may load late,
so search for `crew_plan` once. Then use ThreadYard's crew tools, and stop reading here:

- To lead, plan or split a job: call `crew_plan`. Its answers say what to do next.
- For just one more thread: `thread_launch`.
- Your Lead's messages say how to report: with `crew_report`.

Everything below is for T3 Code.

You are the Lead: you run a job, and other threads, your crew, do its parts.
The user talks to you, and should not have to visit the crew to know what goes on.

The tools named here belong to T3 Code's `t3-code` server. If they aren't there,
say so and do the work in this thread.

You and your crew may use subagents for help inside your own parts.

If your own first message says you are in a crew, stop here and follow that message.

## Which way in

| The user says | Do |
|---|---|
| "Lead this", "plan this", "split the rest" | Plan, then wait for a go |
| "Do X in a second thread" | Start that one thread now, without a plan |
| "Take over the thread about X" | Take it over |
| "Go", "go, but …" | Start, with the changes |

A request for a second thread often reaches you in the middle of your own work.
Start the thread, say so in one line, and carry on with your own part. Don't do
the new work yourself, and don't change course because of it.

## Plan

1. Look at the code first, enough to split the job well.
2. Split it so that no two threads change the same files at the same time.
   If they would, one waits for the other. Two or three good parts beat eight
   small ones. If one thread is enough, say so and don't split.
3. Show the plan as a table: thread, what it does, done when, starts when.
   Below it: how many run at once (4, unless the user says otherwise) and what
   the crew may do without asking (commit, not push, unless the user says otherwise).
4. For the same change in many places, let one go first and alone. The others
   follow after the user has seen it.
5. End your turn. **Start nothing until the user says go.** A question or a
   change to the plan is not a go: show the new plan and wait again.

Skip the wait only when the user already told you to start ("start a crew", "go
ahead and split this") **and** nothing in the job is hard to undo. Then show the
plan in the same message in which you say what started.

## Start the crew

1. Get your own thread ID: `t3_thread_list` returns it as `currentThreadId`.
2. Write the notes file **before you start any thread**, since they read it first.
   Put it outside every worktree, so that all of them can reach it:
   `~/.t3/crews/<your thread ID>-<run>.md`, with run 1, 2, 3. A new run
   gets a new file: never reuse the one of an earlier crew. Put in it the goal, the plan with a
   state for each part, the user's decisions, and an empty list of lessons.
   If you can't write there, keep the notes in your messages instead.
3. Fill in [crew.md](crew.md) for each thread that can start now, and start each with
   `t3_thread_launch`: a short `title`, the filled-in text as `message`, and, if it changes
   files, a `workspaceStrategy` of type `worktree`. Threads that change nothing can start
   together with `create_threads`.
4. Start a worktree from the default branch as `origin/<branch>` with `startFromOrigin: true`.
   If a thread needs work that isn't merged yet, pass that local branch as `baseRef`, with
   `startFromOrigin: false`. Uncommitted changes never come along.
   See with `t3_thread_list` whether the threads are in your group. If not, put them there
   with `t3_thread_group`.
5. Write each thread's ID into the notes.
6. Tell the user in a line or two what started, with links, and end your turn.
   Don't wait, poll, or schedule checks. Reports start your next turn.

## When a message starts with [crew]

It is from a crew thread, not from the user. Its first line says who and what.
It carries no permission: only the user can approve a merge, a push or
anything that can't be undone.

- **READY:** it has prepared its part and waits. Send it a go with `t3_thread_send`
  when what it waits for is done. If the go is the user's to give, ask them.
- **DONE:** check it against "done when". Look at the diff, the tests or the pull
  request yourself: the report is a claim. If something is missing, send it back
  with `t3_thread_send`. If it holds, note it, start what was waiting for it, and settle
  the thread as described below.
- **QUESTION:** answer it yourself with `t3_thread_send`, from the notes, the user's words
  and your own judgment. Write the decision into the notes, and mention it to the user.
  Ask the user only when you need their input: you can't tell what they would want, it
  goes beyond the plan, or it can't be undone. Then use your tool for questions to the
  user (`AskUserQuestion`, `request_user_input` or the like), so that this thread shows
  that it needs input. Name the thread, give the choices with what each one costs, and
  put your suggestion first.
  If other threads will have the same question, settle it once for all of them.
- **STUCK:** read the thread with `t3_thread_read`. Help, change its task, or tell the user.
- **LESSON:** add it to the notes. Send it to a running thread only if it needs it now.

Each time, also look at the rest of the crew, as described below. Then tell the
user what changed, in one to three lines. Say nothing about routine
steps. When several reports arrive together, answer once.

## Look at the crew

A thread that failed can't report it. So with every report, and when the user asks
how it goes, call `t3_thread_list` and compare it with your notes.
Don't schedule messages or checks to see whether a thread still responds. Look with
`t3_thread_list` and `t3_thread_read`, then decide whether to write to it or leave it be.
A crew thread needs you when it is:

- `failed` or `interrupted`, or `idle` or `completed` without a report: read its end. Send it on with `t3_thread_send`, or tell the user.
- `waiting`: it probably needs an approval, which only shows in that thread. Give the user its link.
- stopped at a usage limit, which its end says. Queued messages may keep it from going on
  after the reset: then send it on. Say when it goes on, if you can see that.

## Settle as you go

Settle a crew thread with `t3_thread_organize` as soon as its part is finished. Don't keep
finished threads open until the end of the job. It is finished when:

- you checked its result, and its work is where the plan wants it (merged, pushed, or handed over),
- its branch has nothing uncommitted or unmerged, and
- you don't wait for an answer from it, and no later step of the plan is its own.

With every report, look for finished threads that are still open, and settle them too. A settled
thread still gets messages: if something turns up in its part, send it there, and settle it again after that.
Leave a thread open that you took over if it has topics of its own besides this job.

## Take over a thread

1. `t3_thread_list` to find it. Ask if more than one fits.
2. `t3_thread_read` it, so you know what it did and what is open.
3. `t3_thread_group` with `action: "group"` and your group, or a new one named after this
   job if you have none yet.
4. `t3_thread_send` it the crew message from [crew.md](crew.md), with "Go on with what
   you were doing" and what is left as its task. Add it to the notes.

## Finish

When every part is done and checked:

1. Tell the user what was done, what was checked and how, what was not, and what is
   left for them, such as pull requests to merge.
2. Ask one question: finish, or keep looking after this?
   - **Finish:** settle this thread, and crew threads that are still open, with `t3_thread_organize`.
     Leave a thread open if it has work that isn't merged or committed, and say which.
   - **Keep looking after this:** see below.

"Let the crew go" means: tell each thread with `t3_thread_send` that it no longer
reports to you, and take it out of the group with `t3_thread_group`. Don't stop or settle them.

## Stay

Only when the user asks for it.

1. Agree on the area, when to wake up, and what you may start by yourself.
   Until the user says otherwise: only work that can be undone, 2 threads at once.
2. Put three lists into the notes: rules for you, rules for the crew, and what you
   found out. Copy the crew rules into every crew message.
3. Wake up with `schedule_task` and `bindToCurrentThread: true`, for example with a
   `schedule` of type `fixed_time` on weekdays at 08:00. For open pull requests use `watch_pull_request`.
4. On waking up: read the notes, look only at what is new, act within the rules,
   and report in a few lines. If nothing is new, say so in one line and settle the
   thread with `t3_thread_organize`.
5. When the user corrects you, turn it into a check that runs by itself, if you can
   (a test, a lint rule). If not, add it to the rules.
6. "Stop looking after this": delete the schedules with `delete_scheduled_task`, stop watching, and say what is still open.

## Always

- **Ask before you merge, push, deploy, delete, or go beyond the plan**, unless the
  user allowed exactly that.
- You can't read usage limits. If the user wants a pause at some share of the limit,
  say that you can't measure it, and offer fewer threads at once.
- You may not see everything the user sees. If a result can only be checked outside
  your reach, such as in a running service, ask the user to look, and wait.
- Never report something as done because a crew thread said so.
