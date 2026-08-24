# hindsight

**Turn what your repository already learned into skills your agent will actually use.**

Every repository knows things nobody wrote down for an agent: which approach was
tried and abandoned, which file keeps biting, what the obvious fix costs. That
knowledge exists — in reverts, in long commit messages, in the comments that
argue against an alternative — and it is exactly what a coding agent cannot infer
from the code in front of it.

`hindsight` mines it and writes it into project skills.

```bash
/plugin marketplace add Isk4R1oT/hindsight
/plugin install hindsight
```

Then, in the repository you want skills for:

```
/hindsight:init
```

## What makes this different from writing skills by hand

**It mines history, not structure.** Anyone can generate «tests live in
`tests/`, run them before committing». The model already sees that, and a skill
that says it is noise competing for attention with the ones that matter.

What the model cannot see:

> Never take `parse(word)[0]`. «марину» has «марин» (a man) and «марина» (a
> woman) at the SAME score of 0.500 and the winner is arbitrary; it picked the
> man, the gazetteer had no such entry, and the whole name went to the model in
> the clear.

That sentence cost somebody a day and a measurement. It is in a commit message.
`hindsight` finds it.

**Every command is run before it ships.** A skill is loaded into the model's
context and read as authority. One command that no longer works and the agent
does the wrong thing with *more* confidence than if the skill had never existed —
so an unverified skill is worse than a missing one, and the workflow enforces
execution rather than suggesting it.

**Skills decay, and decay is checked.** `hindsight-verify` runs in CI and fails
when a skill names a path that no longer exists. In the project this was built
for, two container gates went red against a *healthy* product for weeks because
they named an implementation detail that had been renamed — and a red suite
teaches people to ignore suites.

## The four skills

| | what it does |
|---|---|
| `/hindsight:init` | mines the repo and **proposes** a set of 4–8 skills with the evidence behind each. Proposes; does not write. |
| `/hindsight:write` | writes one skill, running every command in it first |
| `/hindsight:verify` | checks that skills have not drifted from the repository |
| `/hindsight:export` | projects skills into `AGENTS.md`, `.cursor/rules`, `CONVENTIONS.md` |

## The two tools underneath

Both are plain Python, no dependencies, usable without Claude Code.

```bash
bin/hindsight-mine   --repo . --limit 1500      # the report
bin/hindsight-verify --repo . --skills .claude/skills
```

`hindsight-mine` is code rather than a prompt on purpose: a skill that says «look
through the git log for lessons» burns a large context on grep and gives a
different answer every time. This gives the same repository the same candidates,
fast enough for fifty thousand commits, and the model reasons over the report.

It looks in four places, and all four are mechanical:

1. **Reverts** — a revert is a recorded mistake, with its own explanation.
2. **Long commit bodies** — somebody thought the reasoning was worth writing.
3. **Comments that argue** — «instead of», «was tried», «measured», «cost us».
   A comment explaining why the obvious alternative is wrong is scar tissue by
   construction; one explaining what the line does is not.
4. **Files whose history is mostly repair** — a *ratio*, not a count. Their
   recurring subject is the trap.

Plus the loops — CI configs, make targets, script entries — which are not
lessons but the skeleton a skill hangs on.

## `hindsight-verify` and what it refuses to do

By default it checks **references, not side effects**: every path a skill names,
every binary it invokes, every make target it calls. It does not execute what it
reads, because a skill may legitimately contain `docker compose down -v`, and a
verifier that runs what it finds is a verifier that deletes a volume during code
review.

`--run` opts in, and only for blocks the author marked:

    <!-- hindsight:run -->
    ```bash
    make test
    ```

Marking is deliberate friction. It makes the author decide, once, which of their
own commands are safe to run unattended.

Findings come in two kinds and the difference matters:

- **разошлось с репозиторием** — a path that exists nowhere. Real decay, fix the
  skill, exit code 1.
- **не на этой машине** — a binary missing from *this* `PATH`. `systemctl` is
  absent on macOS because the skill is about a production host, not because it
  is stale. Reported, never fatal.

A skill legitimately names paths that may not exist — generation targets, «if you
have one». Declare those once in `.hindsightignore`; the tool cannot read intent,
and guessing would produce exactly the noise it exists to prevent.

## Design notes

**4–8 skills, not twenty.** The model chooses by description; twenty similar
descriptions mean nothing gets chosen.

**The description is the whole interface.** The body is read only after the skill
has been selected, and selection happens on the description alone. Write reasons
to reach for it, not a topic.

**Under ~120 lines.** A skill loads whole; a long one crowds out the task it was
opened for.

## License

MIT.
