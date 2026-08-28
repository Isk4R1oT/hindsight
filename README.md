# hindsight

**Your CLAUDE.md says what the project is. It doesn't say how to run anything.**

I measured this across 15 repositories: **37 operational primitives — how to run
the tests, what blocks a commit, which files must never be hand-edited — and
exactly one of them had its actual command written down for the agent.**

One of those repos has a 723-line CLAUDE.md. It contains `pytest` zero times,
`mypy` zero times, `uv run` zero times. All four of its code blocks are
architecture diagrams and a directory tree.

`hindsight` reads the repository the way a new engineer would on day one — CI
workflows, Makefile targets, hooks, generated-file headers — and proposes the
skills your agent is missing, each one carrying the file it came from.

```bash
/plugin marketplace add Isk4R1oT/hindsight
/plugin install hindsight
```

Then, in the repository you want skills for:

```
/hindsight:init
```

## What it finds

```
✗ tests      uv run pytest                     ← .github/workflows/ci.yml
✗ lint       uv run ruff check src tests       ← .github/workflows/ci.yml
✗ types      uv run mypy src/prefixcash        ← .github/workflows/ci.yml
✗ sequence:publish   8 steps, including the tag/version check
✗ commit-gates       .pre-commit-config.yaml
✗ generated-files    3 files whose header says "do not edit"
```

| primitive | where it comes from |
|---|---|
| tests, lint, types, build, deploy, migrate | CI workflows, Makefile, justfile, npm scripts |
| multi-step sequences | a CI job or make target, in order — deploy is rarely one command |
| commit gates | pre-commit, husky, lefthook, `.githooks` |
| files you must not hand-edit | `do not edit` / `@generated` headers |
| contradictions | agent docs pointing at files that no longer exist |

Coverage is judged by the **command**, not the topic. "Run the tests" gets an
agent nowhere; `uv run pytest` gets it somewhere. A skill counts as present only
if the invocation itself is in the docs.

## Why not just ask the model to do this

A fair question, and the honest answer is four things:

**Reproducibility.** The same repository gives the same candidates. Ask a model
twice and you get two different answers, with no way to diff them.

**Evidence.** Every line carries its source. `uv run pytest` ←
`.github/workflows/ci.yml` can be checked in a second. "Tests are probably run
with pytest" cannot be checked at all.

**Contradictions.** A model reads `CLAUDE.md` and *believes* it — that document
is its source of truth. It will not notice that four of the files the doc
references were deleted, because noticing requires mechanically diffing the doc
against the tree.

**Scale.** ruff has 17,000 commits and 41 workflow jobs. That does not fit in a
context window; it fits in thirteen seconds of parsing.

The output is deliberately **candidates, not conclusions**. Ranking what matters
is the model's job. Finding everything without blowing the context is this
tool's job.

## History as a second signal

`hindsight-mine` reads the other half — reverts, commits whose author explained
themselves, files whose history is mostly repair, comments that argue against a
rejected approach. Useful, but secondary: it tells you where the project has
hurt before, not how to operate it today.

```bash
hindsight-mine --repo .        # what the repository learned
hindsight-primitives --repo .  # how the repository is operated
```

Candidates are ranked, never silently truncated: the report always states how
many were found against how many are shown.

## Commands

| | |
|---|---|
| `/hindsight:init` | survey the repo, propose skills with evidence |
| `/hindsight:write` | write one skill, running every command in it first |
| `/hindsight:verify` | find skills that drifted from the repository |
| `/hindsight:export` | project skills into AGENTS.md, `.cursor/rules`, CONVENTIONS.md |

MIT. Python 3.9+, no dependencies.
