<!--
Template for the project's AGENTS.md. Replace every <placeholder>, keep the Process section
whole (adapting step 2 to the chosen prototype tool), list only the house rules the user kept,
omit the references to `design-system.md` if step 3 (Design) was skipped (no screens),
and delete this comment. Write it in the chosen document language.
-->
# <App name>: instructions for AI assistants

<One paragraph: what the app is and for whom.> Platforms: <platforms>.

Read `documentation/design.md` first. Tools and versions: `documentation/specifications/tools.md`.
How screens look: `documentation/specifications/design-system.md`.

## The process

Every new feature or change of behaviour follows four steps, in order. An idea from the user,
however detailed, starts at step 1, never at code.

1. **Specify.** Interview the user one question at a time, each with a recommended answer,
   until no part of the feature is left assumed. Then write or update
   `documentation/specifications/<feature>.md`.
2. **Draw.** Draw the new or changed screens in the prototype (<prototype tool and location,
   for example: HTML pages in `documentation/prototype/`, one page per screen>), following
   `documentation/specifications/design-system.md`. Use the `design-ui` skill (from
   [MentaSkills](https://github.com/Mentalogicus/MentaSkills)); without it, hold to its core:
   give each screen one job and one primary action, tuck away or cut what does not serve that
   job, then look at the rendered screen and remove again. Show the screens to the user, with
   what was tucked away or cut, and revise until the user approves them.
3. **Decide.** Record each significant choice made on the way (a tool, an architecture
   change, a rule) as `documentation/decisions/NNNN-<title>.md`.
4. **Code.** Build what the approved specification and screens describe, and only that, with
   tests and all checks passing. When the code needs an answer the specification does not give,
   go back to step 1 for that answer.

A small fix that changes neither behaviour nor screens (a typo, a bug against the
specification) goes straight to step 4.

### Why

- **Design bugs are the costliest bugs.** A wrong idea that reaches the code is expensive to
  find and to undo. The interview forces each decision into the open while changing it
  costs one sentence.
- **People decide by seeing.** A user who asked for something in the specification may not
  like it once it is drawn. A drawing is cheap to throw away; code is not. Reviewing screens
  before coding saves time and tokens.
- **Iterative, not one big plan.** Only the big picture and the next feature are specified
  ahead; each later feature goes through the four steps when its turn comes. The next
  feature is the first unbuilt one in the build order of `documentation/design.md`<, or the
  open issue labelled `needs specification` that the user picks>.

## Layout

<The folders of the repository and what each holds, for example:>

| Folder | What it holds |
| --- | --- |
| `documentation/` | Design, specifications, decisions<, prototype> |
| <`web/`> | <The web app> |

## Commands

<How to install, run, test and check each part. Leave out what a part's own configuration
already says plainly (scripts in `package.json`, a `Makefile`); write down what cannot be
found by looking.>

## House rules

<Only the rules the user kept, one bullet each.>
