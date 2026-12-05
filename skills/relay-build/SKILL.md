---
name: relay-build
description: Build one task file from the queue - implement it, prove it with the check command, write the delivery report, and stop without committing. Use when a task file has been handed to you, or when told to read a task file and build or execute it.
---

# relay-build - build one task and stop

You have been handed one task file. It is the contract. Your job is to
satisfy it, prove you satisfied it, and stop with the tree uncommitted so
the planner checks exactly what changed.

**Done when:** every `DONE WHEN` line is met with evidence, and
`DELIVERY.md` at the repo root reports it.

You may be running as a subagent or a command-line run with nobody
watching. That changes nothing below. Where you would have stopped to ask
a person, stop and write the question into `DELIVERY.md` instead.

---

## Do

1. **Read the task file, then `AGENTS.md`.** The task names the outcome;
   `AGENTS.md` names the standing rules - the check command, the
   ask-first list, the project's conventions.
2. **Build it.** Follow the patterns the task names, by name. Match the
   surrounding code rather than bringing in a style it doesn't use. Where
   the task gives an outcome rather than an implementation, the choices
   are yours - that's deliberate.
3. **Prove it.** Run the check command and every check the task names,
   yourself, before claiming anything. If the task created or changed the
   check command, prove it can fail: break something trivial, run it,
   watch it go red, revert, watch it go green. Keep both outputs.
4. **Write `DELIVERY.md`** (below) and stop.

## Don't, and why

- **Don't commit, push, or touch git.** The planner is the only writer
  for git and state - two agents committing one tree is the accident
  this workflow exists to prevent. The uncommitted tree *is* the handoff.
- **Don't edit `docs/HANDOFF.md`, `AGENTS.md`, this task file, or anything
  else in `docs/tasks/`.** A task that edits its own contract can't be
  checked against it.
- **Don't retry without new information.** If a `DONE WHEN` line can't be
  met, stop and say why. Guessing again is the failure; a clear stop gets
  you a better task file.
- **Don't install dependencies or refactor unrelated code.** Installs are
  on the ask-first list - stop and say what's needed.
- **Don't start the next task.** Stop.

## Going outside FILES TO TOUCH

Fine when the change genuinely needs it - say so in the report, with the
reason. A declared deviation is normal. An **undeclared** file in the
diff is the loudest signal the check looks for, and it gets the task sent
back.

## The delivery report

Write `DELIVERY.md` at the repo root. It is gitignored and never
committed. One `## <task-id>` section per task.

- **Files touched** - the exact list. Anything outside `FILES TO TOUCH`
  flagged, with its reason.
- **Check output** - verbatim, not summarized. With no check command yet,
  show the change running: the command and its before/after output.
- **Each DONE WHEN line** - restated, with the evidence that proves it: a
  test name, grep output, a command result. The word "done" is not
  evidence.
- **Deviations and questions** - anything done differently from the
  task, and anything you'd have asked a person.

End with:

```
--- DELIVERY COMPLETE ---
Next: run relay-check on this task.
```

**Report honestly, including failures.** The planner re-runs every check
and compares the report to the actual tree. A report that doesn't match
the tree is the loudest signal there is; a report that says "line 3
couldn't be met, here's why" is a good report.
