# When something goes wrong

Referenced by `relay-check`. Two situations: turning a failure into a
rule, and cleaning up after a builder that committed.

---

## Turn the failure into a rule

Do it now, while the cause is still visible.

1. **Find the mechanism, not the moment.** "The builder committed" is a
   moment. "The rule lived only in the task footer, and the handoff was
   retyped without it" is a mechanism. Rules written against moments read
   as scolding and get dropped the first time they're inconvenient. If you
   can't state the mechanism in one sentence that names a file or a step,
   you don't have the cause yet.
2. **Put the fix where it will be read.** A rule every agent needs every
   session goes in `AGENTS.md`, and it has to earn that place - every
   line there is paid for by every session. A rule about one step goes in
   that step's skill. A project-specific trap goes in the project's
   gotchas file, with its date.
3. **Write the downside next to it.** *"Outcome-shaped tasks get sent back
   a bit more often - the price of moving implementation thinking off the
   planner"* is a downside stated. Someone who later dislikes the
   send-back rate can see they'd be reversing a decision, not fixing a
   bug. **A change with no stated downside is usually one nobody thought
   hard about.**
4. **Record it** in the project's incident log (`docs/scar-tissue.md` by
   default): what happened, the date, the mechanism, the rule it
   produced. Newest first, never summarized away.

**The deletion rule, every time:** a rule nobody can trace to a real
incident gets deleted. Rules that came from general worry rather than a
real failure are what make the rules too long to be read - and rules
nobody reads protect nothing.

---

## If the builder committed anyway

It happens. Don't reach for destructive git - resets and force-pushes are
on the ask-first list in every setup.

1. Stop the builder; nothing else writes while you sort it out.
2. Run the normal check against the committed tree, exactly as if it were
   uncommitted. Only the state of the tree changed, not the audit.
3. **Check passes** - keep the commit, note on the task that the builder
   committed off-protocol (recorded, never silent), and carry on.
4. **Check fails** - send it back as usual, and undo it with a new
   `git revert` commit. History moves forward; nothing is rewritten.
5. Either way, find out whether the builder could actually see the rule.
   It lives in `AGENTS.md` - if that file wasn't reachable from the tool
   the builder ran in, fix the setup (`relay-setup`) rather than blaming
   the agent.
