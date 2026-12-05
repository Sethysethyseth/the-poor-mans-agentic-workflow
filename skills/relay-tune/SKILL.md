---
name: relay-tune
description: Keep this workflow current - when a new model or tool comes out, re-think which model sits in which seat and which rules a stronger model no longer needs, pull in upstream improvements without losing local edits, and review, add, or remove skills. Use when a new model or tool is released, when the rules feel heavy or the loop feels slow, when asked what skills exist or to make a new one, or every month or two as a check-up.
---

# relay-tune - keep the workflow fitting the models

Every rule in this workflow was written against a model of a certain
strength. Models get better, so rules that were load-bearing for one can
be dead weight for the next - and a workflow that never sheds them ends
up holding a strong model back. This skill is the check-up that stops
that from happening, the way a new model release usually comes with
advice to loosen the prompts written for the old one.

**It proposes; the person decides.** Nothing changes without their yes,
and every change is recorded in `docs/relay-manifest.md` with the date
and the reason.

**Done when:** the person has seen a short report - seats, rules,
upstream, skills - and every change they approved is made, recorded, and
proven on one task.

---

## 1. What prompted this?

Ask, unless they said: a new model, a new tool, the loop feeling slow or
heavy, a run of send-backs, or a routine check-up. Then read
`docs/relay-manifest.md`, `AGENTS.md`, the installed skills, and the
incident log (`docs/scar-tissue.md` by default), and look at the last
few weeks of `docs/tasks/` - what landed, what bounced, which builder
delivered.

## 2. Are the seats still right?

Check what models and tools the person has **now**, from the vendors' own
pages and the tools' `--help` - never from memory, which is exactly the
kind of fact a model's training gets wrong. Then ask:

- **Could a cheaper model build more?** If a new small model is strong,
  more tasks can be marked `cheap`, and the planner's usage stretches
  further.
- **Should the planner move?** A new top model may be worth putting in
  the planner seat, even if it lives on a different plan.
- **Is there a better handoff now?** A tool may have gained subagents, a
  command-line mode, or a model flag it didn't have at install.

Seat and handoff changes are applied by `relay-setup` (its "Adjusting an
install" section). Hand them over with what you found.

## 3. Which rules has the model outgrown?

Go through `AGENTS.md`, the skills, and the task format. Sort each rule:

- **Structural - keep regardless of model.** The check re-runs the tests
  itself. The builder never commits. One writer for git and state. Task
  files are self-contained. Irreversible operations wait for the person. These
  aren't patches for a weak model; they're what makes the work checkable
  at all, and they hold for any model.
- **Compensating - candidates to loosen.** Rules that exist because a
  model was weak at something: very detailed task files, tiny task
  sizes, step-by-step instructions where an outcome would do, repeated
  warnings. Ask whether today's model still has that weakness.
- **Dead - delete.** A rule nobody can trace to a real incident.

For each "loosen", propose a **trial**: relax it for the next few tasks,
watch the send-back rate, then keep the change or put the rule back.
Write the trial and its result into the incident log either way. Never
loosen a structural rule because a model seems trustworthy - confident
and wrong is exactly what the check step exists to catch.

## 4. Upstream improvements

If the workflow's own repo has moved on, pull the changes in without
destroying local edits: `references/upgrading.md`. Same place for
re-checking dated facts - plan prices, free-tier limits, tool features.

## 5. The skills

List every skill installed in the project, from the files on disk -
never from this workflow's docs or from memory. For each: its trigger
(the `description`), its size, whether it was shipped or written here.
Then say:

- **Overlapping triggers** - two skills that fire at the same moment get
  chosen between arbitrarily.
- **Triggers that aren't moments** - "when working on the frontend" is a
  preference, not a moment. One-line fix.
- **Too long** - a skill past ~150 lines is one nobody reads to the end.
- **Never fired** - wrong trigger, or not needed?

If the person asks, also render the set as one self-contained HTML page:
no external requests, grouped in loop order, the trigger as the main text
of each card, readable in light and dark, stamped with the date.

### Adding a skill

The default answer is **no** - most needs belong inside a skill that
already exists. Add one only if all three hold:

1. **Nothing existing covers it** - read every description first.
2. **It has a real trigger** - one sentence starting with "when".
3. **It has actually happened** - an incident, or the third time someone
   typed the same instruction by hand.

If it fails the third test but is clearly real, write it down somewhere
cheap (a line in the gotchas file) and wait for it to come back.

Format: frontmatter with `name` and a `description` that says what it
does and when to use it; then the failure it prevents, a `**Done
when:**` line, the steps, and what it must never do. It must make sense
read alone, with no repo and no context. Copy it where each tool in the
manifest reads skills, and record it in the manifest.

**Never add a skill without asking whether another should go.** The set
stays small by subtraction as well as refusal.

## 6. Report and record

One short report: what you checked, what you propose, what you'd leave
alone and why. After the person decides, make the approved changes,
record each in the manifest with the date and the reason, and run one
real task through the loop to prove nothing broke.

## What this skill must never do

- **Change anything without a yes.** It proposes.
- **Loosen a structural rule** - the check, the single writer,
  irreversible operations waiting for the person.
- **Trust memory about models, prices or tools.** Check first-party
  sources, and say when you couldn't.
- **Overwrite a local rule** with an upstream one. Local rules usually
  exist because something went wrong in this project.
