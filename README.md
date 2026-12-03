# Bounty Hunter Workflow

An open, generic workflow for using an AI agent to find, vet, build and submit
paid code bounties, hackathon entries and cash-prize contests, with a human
staying in charge of anything that costs money or touches real people.

This repo is a method, not a tool. It is a set of plain-text docs plus a
ready-to-paste agent profile (`bot/system-prompt.md`). Use it with any agent
that can browse, read repos, run tests and write code.

## Honest odds first

- Most listed bounties are stale, already paid, assigned, or buried under
  dozens of AI-written pull requests. Some maintainers have publicly closed
  bounties because the submissions were low-quality "slop".
- Prize contests are lotteries with a skill component. Registering earns
  nothing; only a complete, on-time submission counts.
- The approach that actually has a chance: pick **one** bounty that survives
  vetting, ship **one** small, focused, human-reviewed pull request with test
  evidence, and follow up. Quality over volume. Never spray PRs.
- Expect a low hit rate. Treat any payout as a bonus, not income.

## How it works

1. **Source** candidates from public boards ([docs/sources.md](docs/sources.md)).
2. **Vet** each one against the live issue and maintainer activity
   ([docs/vetting-checklist.md](docs/vetting-checklist.md)). Most die here, which is the point.
3. **Decide** go / no-go with the realistic odds and the single best next move.
4. **Build** the submission: study the repo, match the acceptance criteria
   exactly, test, record evidence, write it up
   ([docs/submission-playbook.md](docs/submission-playbook.md)).
5. **Human review** of the diff before any PR is opened.
6. **Submit** before the deadline, then **follow up** on results
   ([docs/results-follow-up.md](docs/results-follow-up.md)).

The rules the agent must always follow live in
[docs/standing-rules.md](docs/standing-rules.md).

## Contents

| Path | Purpose |
| --- | --- |
| `docs/vetting-checklist.md` | What to confirm before spending effort, and red flags |
| `docs/sources.md` | Public places to find bounties and contests |
| `docs/standing-rules.md` | Guardrails for the agent and its owner |
| `docs/submission-playbook.md` | From chosen target to submitted work |
| `docs/results-follow-up.md` | After submitting: tracking, follow-up, lessons |
| `bot/system-prompt.md` | Generic agent profile for a "Bounty Hunter" bot |

## Using it as an agent

Copy `bot/system-prompt.md` into your agent's instructions (for example as the
description of a Grok Bot), and give it the docs as reference material. Keep your
own identity details, accounts and credentials in your own private store, never in
this repo or in a public fork.

## Contributing

Issues and PRs are welcome: better vetting heuristics, more public sources,
corrections to anything that has gone stale. Please keep contributions generic
and free of personal information.

## License

MIT. See [LICENSE](LICENSE).

## Run it as a Grok Bot

Import the ready-made Bounty Hunter bot template: https://x.ai/bot/lApU6thLN5QrAzAxK4aeT
