# skills

Agent skills I use day to day. They work in Claude Code and OpenCode, and in
any harness that loads `SKILL.md` folders.

| Skill | What it does |
|---|---|
| `catch-up` | On "catch up", checks an old thread's work against live state: PRs, branches, deliverables. Rebases what's still needed and gives a 15-second summary, or recommends settling. Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT, see `catch-up/LICENSE`). |
| `ship` | On "ship it", "commit to main and push" or "clean and settle", lands the thread's work on the default branch, removes the worktree, branch and scratch files it made, and settles the thread. Does only the steps you name. |
| `lead` | On "lead this", "split this into threads" or "do X in a second thread", one thread runs others: it plans, waits for your go, starts its crew, checks their reports and passes on questions. Works in ThreadYard and T3 Code. |
| `agent-commit-attribution` | Adds a `Co-authored-by` trailer naming the model to commits an agent writes. |
| `docker-acquisition` | Runs a tool through Docker when it can't be installed on the host. |
| `read-image` | For models that can't see images: hands the image to Kimi K3.1 Pro (OpenCode Go) for a full, uncensored written description. |

## Install

Clone into `~/.agents/skills`. OpenCode reads that folder directly. For
Claude Code, symlink each skill into `~/.claude/skills`:

```bash
git clone git@github.com:Spitfire1900/skills.git ~/.agents/skills
mkdir -p ~/.claude/skills
for s in ~/.agents/skills/*/; do ln -sfn "${s%/}" ~/.claude/skills/; done
```

In OpenCode, don't also link into `~/.config/opencode/skills`. Two skills with
the same ID override each other.

## License

[MIT](LICENSE). `catch-up` also carries tstack's MIT notice in
`catch-up/LICENSE`.
