---
name: relay-setup
description: Install this workflow in a project, or adjust an existing install - work out which AI plans and tools the person has, assign the planner and builder seats, wire up automatic handoff, build a check command that can fail, and run one practice task. Use when someone asks to set up, install, or adopt this workflow, or to change it later - a new tool, a new or cancelled plan, a different builder, or going manual or automatic.
---

# relay-setup - install it, or adjust it

> [!NOTE]
> **Human, reading this on GitHub?** This page is written for your
> *agent*. Your part is one line. Open a coding agent in your project's
> folder and paste:
>
> ```
> Read https://github.com/Sethysethyseth/the-poor-mans-agentic-workflow/blob/main/skills/relay-setup/SKILL.md and set me up.
> ```
>
> It looks at your project and your tools, asks you a couple of
> questions, and runs one practice task. Run it again any time something
> changes - you switch tools, add a second plan, cancel one - and it
> adjusts instead of reinstalling.

**This file is self-contained on purpose.** You may have been handed this
URL with no copy of the repo. Everything needed is here and in the
`references/` files next to it, read only when you reach them.

**Done when:** the project has a confirmed manifest, the generated files,
the handoff wired for the seats in use, and one practice task that went
through the whole loop.

---

## Step 0 - are you where the code is?

You need a filesystem, a shell, and the person's project. If you are a
chat assistant working from a link, the install can't happen here. Say
so once and hand it over:

> This has to run where your code is. Open a coding agent (Claude Code,
> Codex, Cursor, or similar) in your project's folder and paste the same
> line you gave me.

Then stop. Don't offer to generate files from pasted config, and don't
offer a menu.

**Already installed?** If `docs/relay-manifest.md` exists, go to
[Adjusting an install](#adjusting-an-install). Don't reinstall over it.

---

## Step 1 - read the project, and ask about plans

Read before asking. From the repo itself, work out: is it a git repo
(`git init` if not), is it inside a cloud-synced folder (OneDrive,
Dropbox, Drive - warn, they cause lock hangs), what proves it still works
(test or build scripts, CI config), whether there's a database,
production, or a deploy branch.

From the machine, work out which agent tools are installed - check for
`claude`, `codex`, `cursor-agent`, `gemini`, `copilot`, `opencode`, and
anything else on the PATH that looks like a coding agent.

**Then ask the one thing you can't see:** *"Which AI plans do you pay
for, or use for free?"* (ChatGPT Free/Plus, Claude Pro, Cursor Pro, and
so on). This decides everything below, so ask it plainly and early.

## Step 2 - assign the seats

There are two seats, and the whole economy of this workflow is putting
the right model in each:

- **The planner** plans the work and checks it. Needs the best judgment
  available. Short sessions, little output. It is the one in control: it
  hands off work and lands it.
- **The builder** writes the code from a task file. Needs volume, not
  brilliance, as long as the task was written well. Can be more than one
  agent - list them in order of preference.

Starting points by budget. **These are defaults, not rules** - tools and
models change faster than this file, and if what the person has offers a
better arrangement, propose it and write down why.

| Budget | Planner | Builder | Handoff |
| --- | --- | --- | --- |
| **Free** | The free agent's best model | The same agent, fresh session | Automatic if the tool can start a fresh session by itself, else by hand |
| **$20** | The plan's strongest model | The same plan's cheaper model | Automatic, through a subagent or the tool's command-line mode |
| **$40** | Whichever plan they trust most for judgment | The other plan | Automatic, through the builder's command-line mode |

**Free tier: check before promising.** Free allowances are small, change
often, and are often unpublished. Fetch the vendor's own pricing or help
page and tell the person what you found, with the date - never from
memory. If the free tier can't run a coding agent at all, say so and
suggest the cheapest plan that can. Size the practice task to fit.

**Picking the handoff.** Prefer, in order, whatever the planner's tool
actually supports:

1. **A subagent with its own model** - the planner starts the builder
   inside its own session, on a cheaper model (in Claude Code, a
   `.claude/agents/` file with a `model:` line).
2. **The builder's command-line mode** - the planner runs the builder
   non-interactively (`claude -p`, `codex exec`, `cursor-agent -p`, and
   so on).
3. **By hand** - the person pastes one line into the builder.

**Verify the flags on this machine** with `--help` before writing them
down. How each option works, and what makes it safe to leave running:
`references/handoff.md`.

## Step 3 - write the manifest

Create `docs/relay-manifest.md`. It is the record: every later run of
this skill, and of `relay-tune`, reads it instead of asking again. Tag
each answer with where it came from (`check: npm test - found in
package.json`, `plans: told by the person`).

- **Plans** - what they have, with the date.
- **Seats** - planner (tool + model); builders in preference order (tool
  + model + handoff method + the exact command or subagent name).
- **Handoff mode** - `auto` or `manual`. *Default: auto, where the seats
  allow it.* Manual is still offered: it is the clearest way to see
  exactly what the builder is given, and some people want that for the
  first few tasks.
- **Check command** - the one command that proves the project works, in
  under ~2 minutes. If none exists, decide one now; the practice task
  builds it. How to pick and prove it: `references/check-command.md`.
- **Ask-first list** - what stops and waits for the person, even in auto
  mode. **Ask; don't assume.** Some people want every merge gated; others
  let the agent merge and deploy once the check (and smoke check) pass.
  Both are fine. *Defaults, each one the person can turn off:* merge to
  the release branch only after they type a trigger phrase (*default
  `"push to main"`*); anything touching production; database migrations;
  installing dependencies. Plus anything project-specific: emails,
  payments, publishing. **Always on, not removable:** irreversible git or
  file operations (`reset --hard`, force-push, bulk deletes).
- **Smoke check** - who looks at the running product after a change: the
  person, or the agent, if it can drive the app itself (a browser, a
  device, a test rig). *Default: the agent if it can, else the person.*
- **Escalate instead of guess** - *defaults:* schema design, security
  surfaces, production incidents, debugging the planner can't close,
  delivered work and spec disagreeing in a way the task doesn't settle.
- **Skills** - which of the five are installed, and any changes the
  person asked for (step 4).
- **Version** - the upstream commit or date this was installed from.

## Step 4 - confirm once

Show a short summary: the plans, who sits in which seat, how handoff will
happen, the check command, and the ask-first list. Plain words - the
person should be able to say yes to "your tests run with `npm test`"
without knowing what a check command is.

**Then show the skills**, one line each, and ask if they want any
changed, dropped, or added:

| Skill | When it runs |
| --- | --- |
| `relay-setup` | Installing, or changing tools, plans, or seats |
| `relay-plan` | A goal needs turning into task files |
| `relay-build` | A task has been handed to the builder |
| `relay-check` | Work is waiting to be checked and landed |
| `relay-tune` | A new model or tool came out, the rules feel heavy, or a skill is missing |

`relay-plan`, `relay-build` and `relay-check` are the loop - say that
dropping one breaks it. The other two are optional. If they want a skill
changed, make the change during install and record it in the manifest so
an upgrade never undoes it.

Write the corrections back into the manifest before generating anything.

## Step 5 - generate

From the manifest alone:

- **`AGENTS.md`** at the repo root - the rules every agent reads every
  session. Fill `references/agents-template.md`. It includes the
  **recipe for handing tasks to the builder**, so changing seats later
  means editing one section. Keep it under ~100 lines; every line is
  paid for by every session.
- **`docs/HANDOFF.md`** - how one session hands the project to the next,
  so nobody has to remember. Use `references/handoff-template.md`. It
  leads with a `Next action (human):` line that is never empty, then an
  "Open branches" table, so work spread across branches never gets lost.
- **`docs/tasks/`** with one practice task, `u0-hello-relay.md`, written
  with `relay-plan`'s format.
- **`.gitignore`** entry for `DELIVERY.md`.
- **The skills**, copied where each tool looks for them, plus anything
  the handoff needs:

| Tool | Write |
| --- | --- |
| Claude Code | `CLAUDE.md` containing `@AGENTS.md`; skills in `.claude/skills/`; a builder subagent in `.claude/agents/` if that's the handoff; ask-first items as permission settings where possible |
| Codex | `AGENTS.md` is read directly; skills in its skills folder |
| Cursor | `.cursor/rules/` pointing at `AGENTS.md`; skills in its skills folder |
| Anything else | Wherever it reads `AGENTS.md` and skills from |

Skill folder locations move between versions: **check the tool's own
docs or `--help` for where it reads skills from** rather than trusting
this table.

**Point, don't copy.** Tool-specific files point at `AGENTS.md` and the
skills; they never restate a rule. A copied rule drifts, and then
switching tools means a rewrite instead of a re-render.

Stamp each generated file with one line: `generated by relay-setup
<version>, <date>`.

## Step 6 - the practice task

One lap through the loop teaches it better than any page, and proves the
wiring works. Narrate as you go.

The practice task is either a one-line change whose `DONE WHEN` runs the
check command, or - if the project had no check command - building it,
with proof that it can fail.

1. **Hand off** using the recipe just written: start the subagent, run
   the command, or (manual mode) ask the person to paste
   *"Read `docs/tasks/u0-hello-relay.md` and run relay-build on it."*
2. **The builder stops** with `DELIVERY.md` written and nothing
   committed. Point out that the stop is the design working.
3. **Check it** with `relay-check`: re-run the check command fresh,
   audit the report, make one commit, update the handoff file.
4. **Show what happened:** one task file, a builder that never saw the
   chat, one commit, and a handoff file naming what's next.

If the automatic handoff fails here, fix it now, not on a real task. If
it can't be fixed, fall back to manual, record why in the manifest, and
tell the person.

---

## Adjusting an install

Run when the manifest already exists. Typical reasons: a new tool, a plan
added or cancelled, a different builder, wanting manual or automatic
handoff, or wanting to change a skill.

1. **Read the manifest and `AGENTS.md`.** Say back what's set up now, in
   two or three lines.
2. **Ask what changed**, unless they already said. Re-detect installed
   tools; don't trust the old list.
3. **Re-assign seats** with step 2's reasoning, and re-check free-tier or
   plan facts that the change depends on.
4. **Update only what the change touches:** the manifest, the builder
   section of `AGENTS.md`, and the tool-specific files. A new tool gets
   its files rendered; a dropped tool's files get removed, after showing
   the list.
5. **Never touch local rules.** Anything in `AGENTS.md` or a skill that
   the project added itself - a gotcha, a rule from something that went
   wrong - stays exactly as it is.
6. **Prove the new wiring** with one small real or practice task through
   the new handoff before calling it done.

Pulling in upstream improvements, or re-thinking the rules for a newer
model, is `relay-tune`'s job, not this one.

---

## Stop conditions

- **Install:** manifest confirmed, files generated, handoff wired, one
  lap complete.
- **Adjust:** manifest updated, affected files re-rendered, new wiring
  proven on one task.
- **No repo (step 0):** handed over in one turn, nothing generated. That
  is a success, not a failure.

Don't ask what the manifest already answers. Don't generate before the
confirmation. If something can't be determined, say so and use the
default.
