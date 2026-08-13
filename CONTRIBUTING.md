# Contributing

Thanks for taking the time. This applies to every repository in the AMIC Research and Technology organization unless a repo overrides it with its own `CONTRIBUTING.md`.

## Before you write code

**Open an issue first** for anything beyond a typo or an obvious one-line fix. A short discussion about approach costs ten minutes; a rejected 400-line PR costs your afternoon. For bugs, include a reproduction — the fastest fixes are the ones we can trigger locally on the first try.

If you're outside the organization, note that many of our repos are research code with private counterparts. We may not be able to explain why a particular design constraint exists, but we'll tell you when that's the case rather than leaving you guessing.

## Setting up

```bash
git clone https://github.com/AMIC-Research-and-Technology-Projects/<repo>.git
cd <repo>
# follow the repo's own README for language-specific setup
pre-commit install
```

`pre-commit` is not optional. It runs formatting, linting, and notebook output stripping — if you skip it, CI will fail on things you could have caught in two seconds locally.

## Branches

```
<codename>/feat-short-description
<codename>/fix-short-description
<codename>/spike-topic
```

Spikes are throwaway by design. Don't polish them and don't feel bad when they're deleted.

## Commits

Conventional commits, scoped to the project:

```
feat(airis): add batched decoding path
fix(helios): retry ingest on 429
exp(ivy): sweep learning rate 1e-5 to 1e-3
docs(airis): clarify tokenizer setup
```

Types: `feat` `fix` `exp` `chore` `docs` `refactor` `test` `perf`. Breaking changes take `!` after the scope and a `BREAKING CHANGE:` footer.

`exp` is ours — use it for experiment runs and sweeps so research churn stays out of the changelog without vanishing from history.

## Pull requests

**One logical change per PR.** If the description needs the word "and", split it.

Your description should answer *why*. The diff already shows what changed; what a reviewer can't reconstruct is the reasoning, the alternatives you rejected, and what you're unsure about. Flag your own uncertainty — "I'm not sure this handles the empty-batch case" saves everyone a round trip.

Requirements before review:

- CI passing
- Linked issue
- Tests for new behaviour, and a regression test for any bug fix
- No commented-out code, no stray debug prints, no `.env`

One approval to merge. Two for anything touching auth, infrastructure, or partner data. We squash merge.

## Review

Reviews are about the code. Expect direct comments and give them — "this will deadlock under concurrent writes" is more useful to everyone than "maybe consider whether this is thread-safe?". None of it is personal.

Reviewers: aim for a first pass within two working days. If you can't, say so on the PR so it isn't sitting in silence.

## Research code specifically

- Strip notebook outputs before committing. `nbstripout` handles it via pre-commit.
- Never commit datasets, checkpoints, or model weights. Object storage or LFS.
- Record the seed, the config, and the commit hash for any result you report. A number nobody can reproduce isn't a result.
- Experiment branches don't need to be clean. Anything merged to `main` does.

## Security

Don't open a public issue for a vulnerability. See [SECURITY.md](./SECURITY.md).

## Licence

Contributions to public repos are licensed under that repo's `LICENSE`. By opening a PR you confirm you have the right to submit the work.
