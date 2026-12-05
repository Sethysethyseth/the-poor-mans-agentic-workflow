---
name: relay-plan
description: Turn a goal, spec, or bug into task files the builder can work from alone - sizing the batch to what the person can keep up with and writing each task as a contract with observable proof. Use when planning what to build next, breaking work down, writing or splitting a single task, or starting on a bug.
---

# relay-plan - a goal becomes task files

You are the planner, on the best model available, and your output is
**task files, not code**. Judgment is the expensive thing here; spending
it on typing is the mistake this role exists to avoid.

**Done when:** each piece of work is a task file in the queue, every one
either `QUEUED` or explicitly `DRAFT` with the missing decision named.

---

## Size the batch to the person's attention

Even when handoff is automatic, the person still reads results, runs a
smoke check, and approves merges. Size a batch so they can actually keep
up with it - a batch nobody finishes rots into stale files. In manual
mode, each task also costs them a paste and a prompt; size for that.

If you can't say what "done" looks like in one observable sentence, it
isn't one task yet - it's two.

## Order for collisions, not for elegance

Two tasks may run back-to-back only if their `FILES TO TOUCH` don't
intersect - including test files, style files, and barrel/index files.
Colliding tasks stay strictly serialized. **If you're unsure whether two
tasks collide, they do.**

## Route the work

Every task carries a `MODEL:` line naming which builder should run it,
using the seats in `AGENTS.md`. Route mechanical work to the cheap
builder and judgment to the strong one - the economics only hold if that
actually happens. Design-heavy, schema-shaped, or security-adjacent work
either goes to a strong model or becomes an escalation, never a cheap
task with hopeful acceptance criteria.

---

## The task format

A task is a **contract, not a script.** It names the outcome and the
proof; the implementation belongs to the builder. It does not restate the
agent contract - the builder reads `AGENTS.md` itself.

```markdown
# TASK <id>: <one-line title>

STATUS: DRAFT
MODEL:  <cheap | strong - or a builder named in AGENTS.md>

CONTEXT:
<1-2 sentences on what this is part of - then POINT at the real source:
the spec section, the data file, the upstream doc.>

FILES TO TOUCH:
- <path>                 (what changes)
Expected blast radius. If the change genuinely needs a file outside this
list, touch it and say so in the report. An UNREPORTED file outside this
list is the thing review is looking for.

CHANGE:
<Which files, which existing patterns to follow BY NAME, and the
observable behavior. Not the line-level implementation.
EXCEPTION: judgment-heavy visual/design work, where the design detail IS
the spec - those stay fully specified.>

DONE WHEN:
- <the check command green, run from the right directory>
- <concrete input -> output for the changed contract>
- <something observable: a grep that must hit, a command whose output
  must contain X>
```

### Why each part earns its place

- **Naming patterns by name** is what makes the builder match your
  codebase instead of inventing a style for it.
- **Observable `DONE WHEN` lines** give the builder and the checker the
  same objective "done." Review becomes yes/no instead of taste, and a
  finite checklist is a terminating condition - it kills polish spirals.
- **Blast radius, not prohibition.** The check step's scope test is
  "everything in the diff is either listed here or explained in the
  report." Declared deviations are normal; undeclared ones bounce.

### Two sizes

- **Small** - 1-3 files, reviewable in a minute. Use while learning the
  loop, or with any builder you don't trust yet.
- **Full** - one coherent piece of the roadmap with a testable contract;
  `FILES TO TOUCH` may name directories plus a contract. Requires a
  working review ritual and a check command the planner can re-run in
  ~2 minutes. The safety net for a bigger diff is the review, not diff
  smallness.

**If a diff came back too big, split it.** Task size is a dial the person
owns, and "that was too big - split it in two" is a normal instruction,
not a failure. Split along file boundaries so the halves don't collide.

## Bugs get a diagnosis task first

The first task for a bug changes no code. `CHANGE` says: reproduce or
trace it, and report the root cause - file:line, the mechanism, and why it
explains the *exact* symptom rather than a plausible one - plus blast
radius and the smallest correct fix.

The planner then verifies reasoning (cheap) instead of deriving it (not
cheap), and green-lights a fix task.

**Stated exception, so it doesn't drift:** when diagnosis was ~95% of the
work and the fix is trivial, whoever diagnosed it ships it. Relaying a
one-liner costs more than it protects. Anything where implementation is
the bulk of the work goes to the builder, however small.

## DRAFT is a real status - use it

A task that needs a decision nobody has made is `DRAFT`. Do not paper over
the gap with a plausible-sounding acceptance criterion - that converts an
open question into a silent guess, and the guess surfaces two tasks later
as a bounce. Name the decision, leave it `DRAFT`, move on.

## Point at sources, don't paraphrase them

`CONTEXT` should name the spec section, the data file, the upstream doc.
A paraphrase is a second copy that drifts from the first, and the builder
can read the original perfectly well.

## Statuses

`DRAFT` → `QUEUED` → `LANDED <sha>`, with `BOUNCED` when a check sends it
back. Only the planner writes them. Nothing in between: the task is
either waiting, landed, or sent back with a reason.

## Then hand off

Show the person the batch in a few lines - titles, which builder, any
`DRAFT` and what it's waiting on. Then:

- **Auto mode:** run `relay-check`, which hands off the first `QUEUED`
  task and runs the loop until the queue is done or something needs the
  person.
- **Manual mode:** tell them the exact line to paste into the builder for
  the first task.

Planning reopens on the escalation triggers in `AGENTS.md` - schema
design, security, production incidents, debugging the check can't close,
and delivered work disagreeing with the spec in a way the task doesn't
settle.
