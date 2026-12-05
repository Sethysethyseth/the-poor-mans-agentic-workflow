# The Poor Man's Agentic Workflow

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-any%20skills--compatible%20agent-blue.svg)](https://agentskills.io)
[![Runs on](https://img.shields.io/badge/runs%20on-%240--40%2Fmo-brightgreen.svg)](#pick-your-tier)

**Get the most out of a $20 AI plan for coding - or two of them -
without the AI quietly shipping work it didn't finish.**

A strong model plans the work and checks it. A cheaper model writes the
code. The check **re-runs the tests itself** instead of believing the
builder's report, so nothing lands just because an agent said "done". The
handoffs run themselves; you approve anything that merges or deploys.

Nothing lives in anyone's chat history. Each task is a file, and a
handoff file (`docs/HANDOFF.md`) tells the next session - any agent, any
tool - what's done, what's in flight on which branch, and what to do
next. So you can close the laptop, switch tools, or juggle five branches
without losing the thread.

It isn't an app. It's [five skills](#the-skills) - instruction files your
coding agent reads when it needs them - and your agent does the setup.

<a href="https://sethysethyseth.github.io/the-poor-mans-agentic-workflow/how-it-works.html">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/relay-line-dark.svg?v=4">
    <img alt="One task traveling five stops: Plan on the smart model, Hand off automatically, Build on the cheap model, Check on the smart model, Land with your say-so for merges - with a send-back arc from Check to Build." src="docs/relay-line.svg?v=4" width="100%">
  </picture>
</a>

<sup>**[▶ Click the diagram](https://sethysethyseth.github.io/the-poor-mans-agentic-workflow/how-it-works.html)** for what happens at each stop.</sup>

## Pick your tier

<a href="https://sethysethyseth.github.io/the-poor-mans-agentic-workflow/pick-your-level.html">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/levels-dark.svg?v=2">
    <img alt="Three tiers. Free: one free agent plays every role in fresh sessions, to try the loop. Twenty dollars: one plan's strong model plans and checks while its cheaper model builds, handed off automatically. Forty dollars: a second plan builds, so planning and building have separate usage limits." src="docs/levels.svg?v=2" width="100%">
  </picture>
</a>

| Tier | Planner (plans + checks) | Builder | Good for |
| --- | --- | --- | --- |
| **Free** | Your free agent | The same agent, fresh session | Trying the loop on a few small tasks |
| **$20** | Your plan's strongest model | The same plan's cheaper model | Most people. The split stretches one limit |
| **$40** | Whichever plan you trust most | Your other plan - any company | Two separate limits, and a second opinion |

Mix and match: a ChatGPT plan and a Claude plan, Cursor and Codex,
whatever you have. Setup asks what you pay for and proposes the seats.
When you're hitting limits weekly even at $40, buy the bigger plan -
outgrowing this is a graduation. Costs in detail:
[docs/economics.md](docs/economics.md).

## Set it up

Open a coding agent (Claude Code, Codex, Cursor, or anything that reads
skills) in your project's folder - an empty folder is fine - and paste:

```
Read https://github.com/Sethysethyseth/the-poor-mans-agentic-workflow/blob/main/skills/relay-setup/SKILL.md and set me up.
```

It reads your project, asks which plans you have, shows you what it
plans to do, then runs one practice task end to end. Prefer files? Clone
this repo and tell your agent to run `relay-setup` from it.

**Run it again whenever something changes** - you switch tools, add or
cancel a plan, want a different builder, or want to paste handoffs by
hand for a while. It adjusts the install instead of redoing it.

## The skills

| Skill | Runs when |
| --- | --- |
| [`relay-setup`](skills/relay-setup/SKILL.md) | You install this, or change tools, plans, or seats |
| [`relay-plan`](skills/relay-plan/SKILL.md) | A goal needs turning into task files someone else could build from |
| [`relay-build`](skills/relay-build/SKILL.md) | A task is handed to the builder: build it, prove it, report, stop |
| [`relay-check`](skills/relay-check/SKILL.md) | Work is waiting: re-run the tests, land it or send it back, hand off the next |
| [`relay-tune`](skills/relay-tune/SKILL.md) | A new model or tool comes out, the rules feel heavy, or a skill is missing |

Skills are an [open standard](https://agentskills.io), so the same files
work across tools. Setup shows you the list and lets you change it.

**Built to change with the models.** `relay-tune` re-checks which model
belongs in which seat, and which rules a newer model no longer needs, so
the workflow doesn't hold a better model back. A few rules never loosen:
the check re-runs the tests, the builder never commits, and merges,
deploys and anything destructive wait for you.

## The honest trade

- **You pay in attention, not just money.** You still read results, run
  a smoke check, and approve merges.
- **Usage limits are real.** At $20 everything shares one limit; a heavy
  week can still lock you out.
- **Everything has to be written down.** The builder starts cold on
  purpose, and the task file and handoff file are all it gets. That's
  what keeps the work checkable and the sessions untangled - but a thin
  task file means a wrong build.
- **Bad at open-ended work.** "Figure out why it's slow" doesn't split
  into tasks; it lands on your planner and eats its limit.
- **It only works if the check happens.** Skip it and this becomes cheap
  unreviewed AI code - worse than either alternative.

## The receipts

<a href="docs/receipts.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/receipts-chart-dark.svg">
    <img alt="Code commits per month on a production app, July to November 2026: the cheap builder wrote 160 of 253, most of them from July to October; in November most work moved to the planner building directly." src="docs/receipts-chart.svg" width="100%">
  </picture>
</a>

Four months on a production app, two $20 plans: **183 tasks** landed
through the loop, **119** of them handed off automatically, and **9**
sent back by the check before they could land. In the first ten days
alone, the loop caught two bugs that would have broken production. In November most work moved to the planner building
directly, and the receipts say so. Every number, and how it was counted:
[docs/receipts.md](docs/receipts.md). Every rule and the incident that
caused it: [docs/scar-tissue.md](docs/scar-tissue.md).

## License

[MIT](LICENSE) - copy it, change it, ship it.
