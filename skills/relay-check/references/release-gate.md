# The release gate - before anything merges or deploys

Referenced by `relay-check`. Run on the planner's strongest model, once
per batch.

Each task was already checked on its own. This pass looks for what
per-task checks structurally can't see:

- **Drift from the spec** - every task satisfied its own file, and the
  batch still isn't what the spec describes.
- **Contract damage** - a public interface changed shape across two
  tasks, each change reasonable on its own.
- **Stacked shortcuts** - three declared deviations, each fine, that are
  a problem together.
- **The seams** - behavior at the boundaries between tasks, which no
  single task owned.

## Then wait - if merging is gated

If `AGENTS.md` says merges are automatic, skip to "Once triggered" -
the review above passing is the trigger. Otherwise:

**The gate never opens on enthusiasm.** Don't start merging until the
person types the trigger phrase from `AGENTS.md`, exactly. Not "looks
good", not "ship it", not your own confidence that the batch is clean. An
agent that merges when it feels ready has removed the last human
checkpoint in the workflow, and it will feel ready at exactly the wrong
moment.

Once triggered, **one command at a time**: run it, check the result,
then run the next - and when merging is gated, get the go-ahead between
steps. A merge sequence pasted as one block can't be stopped halfway.
Afterward, report exactly what merged - commits, SHAs, the confirmed
remote head - and smoke it, or hand over the smoke list.

The trigger phrase, or an automatic merge, unlocks the merge and nothing else. Production,
migrations, irreversible operations, and dependency installs each stop
and ask on their own. **Approval for one is never approval for another.**
