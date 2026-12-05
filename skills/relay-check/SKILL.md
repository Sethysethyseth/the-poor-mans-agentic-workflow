---
name: relay-check
description: Check delivered work against its task file and the actual tree, re-run the checks fresh, then land it with one commit or send it back - and, in auto mode, hand off the next task and keep the loop running. Use when a builder has stopped, when told to run the loop, when a batch is ready to merge or deploy, or after something went wrong.
---

# relay-check - check it, land it, keep the loop moving

Run this on every delivery, every time, whoever plays planner. When the
loop runs itself, the same steps run unchanged - **automation never skips
a step.**

The delivery report turns checking into **auditing a claim instead of
reconstructing a tree.** That's cheap enough that skipping it is never
worth it. Skipping it quietly turns this workflow into unreviewed AI
code.

**Inputs:** the task file, `DELIVERY.md`, the working tree.

**Done when:** the task is `LANDED <sha>` with the handoff file rewritten,
or `BOUNCED` with the task file saying what to fix - and, in auto mode,
the loop has reached one of its stops.

---

## 1. Re-run the checks yourself

Never take the report's word for a green. *"The builder says done when
it isn't"* is why this workflow exists. Run the check command now, fresh.
With no check command yet, re-run the report's "show it running"
commands.

If the task created or changed the check command, re-run **both halves**
of the proof: red against a deliberate break, green once reverted.

## 2. Audit the report against the tree and the task

- **Scope** - every changed file is in `FILES TO TOUCH` or explained in
  the report. Use `git status --untracked-files=all`; plain status hides
  new files inside new folders. An unexplained file is a send-back.
- **DONE WHEN** - every line has evidence; spot-check it against the
  real tree. A line met only in prose isn't met.
- **Deviations** - each declared one is accepted (say why) or sent back.
  One you found that wasn't declared is worse; say so.
- **The stop** - nothing committed, no handoff or queue files touched, no
  dependencies added. If the builder committed anyway:
  `references/when-it-goes-wrong.md`.

## 3. Fix, send back, or escalate

- **Trivia** - a name, a missed comment, a one-line gap: fix it yourself
  and note it on the task.
- **Anything real** - send it back. Write what to fix and why into the
  **task file**, set `STATUS: BOUNCED`, and hand it off again. Never
  coach the builder through chat; the task file stays the contract.
- **Delivered work and spec disagree in a way the task doesn't settle**
  - that's an escalation, not your call. Stop and ask the person.

## 4. Land it

- Stage files by name - never `git add .`.
- One commit per task, so history stays bisectable.
- `git log --oneline -1` after committing: confirm it exists and says
  what you meant.
- Push the working branch and confirm it arrived
  (`git log origin/<branch> -1`).

## 5. Update the handoff

You are the only writer. `docs/HANDOFF.md` is how the next session -
any agent, any tool - picks up without you, so write it for someone who
wasn't here.

- Set the task to `LANDED <sha>`. If a different builder than planned
  delivered it, note who.
- Rewrite `docs/HANDOFF.md` in place: `Next action (human):` first,
  **never empty**; then what landed, what's in flight, and on which
  branch. If this branch isn't merged yet, its row in "Open branches"
  says what's on it and what happens next. Notes that are no longer
  current move word for word to `docs/HANDOFF-ARCHIVE.md`.
- Smoke check: 3-6 concrete things to look at on the running product.
  Checks prove the code; only eyes prove the product. If `AGENTS.md`
  says the agent smokes, run it yourself and record what you saw;
  otherwise hand the list to the person.
  Once a task passed an 11-line audit clean and the smoke check still
  found two live bugs. In auto mode, collect these and hand them over
  once per batch.

**Before any session ends** - even one that landed nothing - the
handoff is current. A session that leaves work on a branch without a row
in "Open branches" has hidden it from every future session.

---

## 6. In auto mode: hand off the next task

If `AGENTS.md` says handing tasks to the builder is automatic, keep going instead of
stopping:

1. Pick the next `QUEUED` task whose files don't collide with anything
   in flight. **If you're unsure whether two tasks collide, they do** -
   one at a time.
2. Hand it to the builder with the recipe in `AGENTS.md` - its timeout, its model
   flag, no exceptions. Wait for the builder to stop (use scheduled
   wake-ups if the tool has them, rather than polling in a tight loop).
3. Run steps 1-5 on the delivery. Repeat.

**Stop the loop and tell the person when:**

- the queue is empty, or the batch is done - smoke it, or hand over the
  smoke list;
- one task has been sent back **twice** - something about it needs a
  human or a better task file;
- an escalation trigger fires;
- a task needs anything on the ask-first list;
- every builder is out of usage, after the fallbacks in `AGENTS.md`.

The person can take over at any moment by handing a task off by hand.
Both paths run the same task files; nothing needs changing to switch.

---

## Before anything merges or deploys

Per-task checks can't see problems *between* tasks. Before a batch
merges, run the release review in `references/release-gate.md`. Then
follow `AGENTS.md`: if merging is on the ask-first list, **wait for the
person's trigger phrase, word for word** - never "looks good", never
your own confidence. If they chose automatic merges, merge once the
review and smoke check pass, and report exactly what merged.

## When something goes wrong

A send-back, an incident, or a near miss is the moment this workflow
improves: turn it into a rule, with its downside written next to it.
How: `references/when-it-goes-wrong.md`.
