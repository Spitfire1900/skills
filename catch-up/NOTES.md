# Maintainer notes (not loaded by the agent)

Only `SKILL.md` is loaded when the skill triggers, and it doesn't reference
this file, so agents don't read it.

## DROP: deliberately not implemented

Theo's upstream skill has a DROP branch. When the work is obsolete, it closes
the thread's own PRs and issues, notifies the teammate, cleans up by recorded
handle, unwatches, and settles the thread on its own:

https://github.com/t3dotgg/tstack/blob/b4260d887cf22bd26617cdf86847138577d46414/skills/catch-up/SKILL.md#L31-L48

That would go between step 2 (check live state) and step 3 (modernize) of `SKILL.md`. Don't add it yet. For
now the skill only recommends settling, as a `Settle:` next step. Add DROP
only if those recommendations turn out to be routinely right and accepted.
To check, search threads for `Settle:`.

Adaptations to keep if DROP is ever added:

- Ask before closing any PR in a repo that caps open PRs per contributor
  (for example, pingdotgg/t3code allows 3). Closing frees a slot, so say
  which PR could use it.
- When a maintainer's PR covers the work, leave a +1 with what we tested.
- Never stop anything by port or process name. Dev machines run live
  services (for example the T3 Code server) that share ports and process
  names with the task's own processes.
- Delete scheduled tasks bound to the thread.
- Report a missing settle or unwatch tool instead of claiming the step
  succeeded.
