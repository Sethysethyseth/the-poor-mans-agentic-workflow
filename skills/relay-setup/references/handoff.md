# Handing off - how the planner gets a task to the builder

Referenced by `relay-setup` (choosing and wiring the handoff) and by
`relay-check` (running the loop). The handoff recipe chosen here gets
written into the project's `AGENTS.md`, so the loop never has to work it
out again.

**Whatever carries the task, the builder gets the same thing:** a pointer
to one task file, and nothing from the planner's conversation. That is
what keeps review honest. A builder that needed the chat to succeed means
the task file was wrong.

---

## The three ways, best first

### 1. A subagent with its own model

The planner starts the builder inside its own session, as a separate
agent with a fresh context, on a cheaper model. No second process, no
second login, and the tool handles waiting for it to finish.

In Claude Code: a file at `.claude/agents/relay-builder.md` whose
frontmatter sets `name`, a `description` that says it builds one task
file with `relay-build`, and `model:` set to the cheaper model. Its body
says: read the task file you're given, follow `relay-build`, stop when
`DELIVERY.md` is written. Check the current docs for the frontmatter
fields - they change.

Other tools with subagents work the same way. If a tool's subagents
can't use a different model, they still give a fresh context - worth
having - but no cost saving. Say that to the person.

### 2. The builder's command-line mode

The planner runs the builder as a command that takes a prompt, works,
and exits. This is how a second plan from another company becomes the
builder.

The prompt is always the same line:

```
Read docs/tasks/<task>.md and run relay-build on it. Stop when DELIVERY.md is written.
```

Before writing the command into `AGENTS.md`, run the tool's `--help` and
find, on this machine, at this version:

- the flag for one-shot, non-interactive mode;
- the flag for the model - **pass it every time.** One CLI once kept the
  last model used, and a handoff with no flag inherited an exhausted one;
- the permission or sandbox setting that lets it edit files in the
  project and run the check command, and **no more** - no network beyond
  what the check needs, no git push.

Then try it once on a trivial prompt before trusting it.

### 3. By hand

The person pastes the same line into the builder. Always available,
needs nothing installed, and shows exactly what the builder was given -
which is why some people keep it for their first few tasks. It is also
the fallback when everything automatic fails.

---

## Making an automatic handoff safe to leave running

- **A hard timeout on every run, and run it in the background.**
  Non-interactive modes of agent CLIs have had hang bugs. On a hang: kill
  it, retry once, then go down the fallback list.
- **One task at a time in one working tree.** Two agents writing the same
  tree is the worst accident this workflow has had. Parallel builders
  need separate `git worktree`s outside cloud-synced folders, and only
  the planner merges them. Start serial.
- **A dirty tree at handoff time means a delivery was never landed.**
  Stop and check it; never hand off over it.
- **The builder never commits** - in any mode. The planner is the only
  writer for git and for state.

## When a builder runs out

Usage limits are routine, not incidents. On a quota or payment refusal,
go down the list the manifest names:

```
next builder in the manifest's list
the planner builds it itself   - recorded in the queue, so the audit knows
stop and tell the person       - everything refused, or login broken
```

A task can die mid-build and simply re-run on the next step down: task
files are self-contained. **Never silently move a task to a weaker model
than its `MODEL:` line asked for** - that line was a quality decision.
Ask, or wait for the limit to reset.

Never turn on pay-as-you-go or overage billing to keep the loop running.
That is the person's money decision, not a routing decision.
