# Contributing

These are the conventions every repository in this organisation inherits. A repo
with its own `CONTRIBUTING.md` overrides this one; most won't bother.

## Before you write code

**Open an issue first** for anything beyond a typo. Not bureaucracy — it's so you
don't spend an evening on something already half-built on a branch, or on a change
that won't be taken for a reason that isn't visible from outside.

For the game tools specifically: **say which book and which printing** you're
working from. Rules differ between editions, and a change that's correct in one is
a bug in another.

## Branches and pull requests

- Default branch is `main` in every repository here.
- Branch from `main`, one topic per branch.
- PR titles describe the change, not the ticket.
- Explain *why* in the description. The diff already says what.
- Green CI is the bar. If a check is failing for reasons unrelated to your change,
  say so in the PR rather than leaving it for someone to rediscover.

## Commit messages

A summary line that reads as an instruction (`Fix the rank cap on Gear`, not
`fixed stuff`), then a body explaining the reasoning where it isn't obvious.
Reference issues as `#123`.

Nobody is checking these against a linter. The point is that `git log` stays
readable a year from now.

## Tests

Anything that changes behaviour needs a test that fails without the change. That
rule has one exception — a change that is genuinely untestable — and "it's hard to
test" isn't it. Say so in the PR and we'll work out what to do.

## Rules data in the game tools

Rules content is derived from published books. Two things follow:

- **Don't paste rulebook prose into code, comments or commit messages.** Where a
  tool needs to reference a rule, it cites the page.
- **Don't add data extracted from a book you don't own.** If a repo ships an
  extractor, run it against your own copy.

If you're unsure whether something crosses that line, ask in the issue before
writing it, not in the PR after.

## Reviews

Expect a response within a week or so. If a PR goes quiet longer than that, nudge
it — it's been lost, not rejected.
