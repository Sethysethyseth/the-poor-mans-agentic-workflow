# Economics - what each tier buys, and where the money leaks

At this price point, being careful with usage limits **is** part of what
you pay with. This page explains how the limits work and how to stretch
them.

**Facts and estimates are kept apart.** Every number below is labeled as
official or as a community estimate, and dated. Vendors mostly publish
plan *multipliers* and message *ranges*, not token quotas. Any guide
quoting an exact official token budget made it up. Prices move: when this
page and a vendor's site disagree, the vendor wins, and `relay-tune`
re-checks these facts for you.

---

## The idea in one paragraph

Planning and checking need the best model but produce little text.
Building produces a lot of text but needs little judgment, as long as the
task was written down well. One model doing both charges top price for
the typing. Splitting them - a strong model plans and checks, a cheaper
one builds - matches the cost to the value. That stays true whatever the
prices are.

## The three tiers

### Free - try the loop

One free agent plays both seats, and each role runs in a fresh session.
You get the full loop, including the step where the work is checked by a
session that didn't write it. You don't get the cost split, because
there's only one model and one small allowance.

**What's actually free changes often.** As of 2026-12-05, OpenAI's help
center says Codex is included in ChatGPT Free, with an unpublished limit.
Treat that as "enough for a few small tasks", not a working budget.
Claude's free plan does not include Claude Code. `relay-setup` checks the
vendor's current page before promising anything.

### $20 - one plan, split across its models

One paid plan. Its strongest model plans and checks; a cheaper model on
the same plan builds, started automatically, usually as a subagent (in
Claude Code, a subagent file with its own `model:` line).

There's still only **one usage limit**, but cheaper models generally use
less of it per task, so the planner's share lasts longer. This is the
tier most people should be on. *The catch:* building and planning still
compete for the same allowance, so a heavy week can still lock you out.

### $40 - two plans, two limits

A second plan - from any company - becomes the builder, driven from the
planner through its command-line mode. Which plan sits in which seat is
your call: put judgment on whichever you trust most.

What it buys is **two meters that fail independently.** A planner
lockout doesn't stop a build mid-task, and an exhausted builder doesn't
touch your planning time. It's also a second company's model reading the
same task, which is a different kind of second opinion.

**The second seat must be a flat subscription, not pay-per-use API
billing.** If it's metered, the number isn't $40, it's "however much you
used". That's the whole mechanism behind the $40 creeping (below).

### Past $40 - graduate

When you're hitting limits weekly even at $40, with honest `MODEL:`
routing, buy the bigger plan. This workflow never claimed big plans are
bad. Its claim is that someone coding a couple of hours a day is paying
for headroom they can't use. If your own usage says you're not that
person, that's graduation, not failure.

## Two kinds of meter

As of mid-2026, most plans meter in one of two ways, and they ration
differently:

- **Windowed** (Claude's plans, for example): a 5-hour rolling window
  plus a weekly cap. Capacity expires whether you use it or not. The unit
  you budget is the window.
- **Monthly pool** (Cursor's plans, for example): included usage that
  resets monthly with no rollover; going over is opt-in pay-as-you-go,
  which you should leave **off**.

Community estimates, **not quotas**, for intuition only (mid-2026):
roughly 45 prompts per 5-hour window on Claude's 1x plan, ~225 at 5x,
~900 at 20x.

## Window anchoring

A 5-hour window opens on your **first** prompt and expires five hours
later, used or not. So open it on purpose: a throwaway prompt at 4pm
means a fresh window is waiting for a 9pm session. Batch work into
planned windows rather than trickling prompts across the day, and learn
when your weekly cap resets.

## Levers, in order of impact

1. **Honest `MODEL:` lines.** Mechanical work to the cheap builder,
   judgment to the strong one, decided when the task is written. This is
   where the price holds or leaks.
2. **Full-size tasks.** Every builder session pays a fixed cost to load
   the rules and look around the repo. One coherent task beats ten tiny
   ones for the same work.
3. **Short planner sessions.** Plan, check, land. A strong model sitting
   idle re-reading context is the waste on that side.
4. **The check itself.** Rework is the most expensive thing there is; the
   check stops defects before they turn into re-fix sessions.

## Where the $40 creeps

Expensive models doing the typing burn a builder's allowance fast. The
pilot's builder ran out **mid-batch**, and the biggest task was finished
by a different builder from the same task file. Great for portability;
the meter event is the lesson.

In order: route mechanical tasks cheap when writing them; leave overage
billing off, so running out means a clean refusal instead of a surprise
charge; and let the loop's fallback list handle refusals rather than
upgrading the model.

## The bookkeeping tax

About half of all commits in the pilot were state and docs upkeep. That's
the price of every step being auditable. When handoff is automatic, that
tax moves from your time to the planner's tokens - it doesn't disappear.
The ~40-line cap on the handoff file keeps it down, because every session
reads it.

## What the split actually moved (measured)

From the pilot's 37 tasks over 10 days (2026-07-02 to 07-11), on two $20
plans with handoffs pasted by hand: **78.4% of tasks and 80.7% of diff
bytes were delivered by the builder**, so the split wasn't skewed toward
small tasks. The builder's 534 KB of diff is a **floor** of roughly
127-162K tokens; with an assumed (not measured) 5-10x session overhead,
roughly 0.6-1.6M tokens of work moved off the $20 planner plan.

Caveats: the second number is an assumption-driven range, nobody ran the
counterfactual, and it excludes the tokens the planner spent checking.
Method and raw data: [receipts.md](receipts.md),
[receipts-data.json](receipts-data.json).
