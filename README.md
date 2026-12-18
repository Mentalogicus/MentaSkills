# MentaSkills

A set of AI skills that make an AI assistant work the way software developers do: decide
first, draw second, code last.

## `start-project`

Starts a new app or project **without writing any code**. Instead, the AI:

1. reads the repository;
2. interviews you, **one question at a time**, about the big picture (purpose, users,
   features, platforms), and writes `documentation/design.md`;
3. interviews you about the design: the look (the feeling, the main colour, the font) and
   the rules developers often forget (named styles, dark mode, readable text, red only for
   problems, each platform's official guidelines, remembering where the user was), and
   writes `documentation/specifications/design-system.md`;
4. interviews you in full about the first feature, and writes its specification;
5. interviews you about the tools of each platform (UI framework, backend, database,
   XcodeGen…), and writes `documentation/specifications/tools.md` and a decision record per
   choice;
6. writes `AGENTS.md`, with `CLAUDE.md` and `GEMINI.md` importing it, so every AI that
   works on the project later follows the same process, then opens one pull request;
7. offers to create a GitHub issue for each remaining feature.

Type `/start-project`, or just describe your app idea in a new repository: the AI offers to
start the process.

### The process it sets up

Every later feature goes through four steps, written into `AGENTS.md`:

1. **Specify**: the AI interviews you, one question at a time, and writes the specification.
2. **Draw**: the AI draws the screens in a cheap prototype (HTML pages by default, or Figma),
   using [`design-ui`](#design-ui) to keep them simple, and reviews them with you.
3. **Decide**: significant choices are recorded as decision records.
4. **Code**: only then, following the approved specification and screens.

Why: a design bug that reaches the code is the most expensive kind to fix, and the interview
finds it while fixing it costs one sentence. People decide by seeing: you may not like on
screen what you asked for in words, and a drawing is cheap to throw away while code is not.
It is the iterative waterfall developers already use, applied to working with an AI.

## `design-ui`

Makes the AI design **calm, focused screens** instead of crowded ones. Left alone, an AI adds
every control and number it can think of; this skill makes it remove before it draws. The AI:

1. names the one job of each screen, and its one primary action;
2. gives every element a verdict: show, tuck away, automate or cut;
3. groups and ranks what is left, before any colour;
4. draws the screen, with its empty, loading and error states;
5. looks at the result and removes again, then tells you what it cut so you can bring it back.

The 30 principles of [Laws of UX](https://lawsofux.com/) come with it, sorted by the problem
they solve.

Type `/design-ui`, or just ask for a screen, or for a crowded one to be simplified.

## Install

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add Mentalogicus/MentaSkills
claude plugin install mentaskills@mentaskills
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add Mentalogicus/MentaSkills
codex plugin add mentaskills@mentaskills
```

</details>

<details>
<summary><strong>GitHub Copilot</strong> (CLI)</summary>

```bash
copilot plugin marketplace add Mentalogicus/MentaSkills
copilot plugin install mentaskills@mentaskills
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini skills install https://github.com/Mentalogicus/MentaSkills.git --path skills
```

Re-run to update.

</details>

<details>
<summary><strong>Antigravity</strong></summary>

Copy each folder of `skills/` into `~/.gemini/config/skills/` (all projects) or `.agents/skills/` (one repository).

</details>

<details>
<summary><strong>Any other agent</strong> (Cursor, OpenCode, Windsurf…)</summary>

```bash
npx skills@latest add Mentalogicus/MentaSkills
```

Or copy each folder of `skills/` into the folder your agent loads skills from.

</details>

## For AI agents

If a user asks you to install a skill from this repository:

1. Find which agent you are running in, and use its command from **Install** above.
2. Without a command for your agent, clone the repository and copy each folder of `skills/`
   (the whole folder, with `references/`) into the folder your agent loads skills from; keep
   the folder names.
3. Check: `start-project` and `design-ui` appear in your list of available skills, possibly
   after a restart of the session. Tell the user they are installed and how each one starts:
   `/start-project`, or describing an app idea in a new repository; `/design-ui`, or asking
   for a screen.

## Credits

The interview approach, one question at a time with a recommended answer, is adapted from
[Matt Pocock's skills](https://github.com/mattpocock/skills), `grill-me` and `grilling`
(MIT License). His skills are excellent: go use them. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The principles in `design-ui` were collected by Jon Yablonski at
[Laws of UX](https://lawsofux.com/). The skill restates them in its own words and links to each
original page: read them, and his book, for the research and the examples.

## License

[MIT](LICENSE)
