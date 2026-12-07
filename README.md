# MentaSkills

A set of AI skills that make an AI assistant work the way software developers do: decide
first, draw second, code last.

## `start-project`

Starts a new app or project **without writing any code**. Instead, the AI:

1. reads the repository;
2. interviews you, **one question at a time**, about the big picture (purpose, users,
   features, platforms), and writes `documentation/design.md`;
3. interviews you in full about the first feature, and writes its specification;
4. interviews you about the tools of each platform (UI framework, backend, database,
   XcodeGen…), and writes `documentation/specifications/tools.md` and a decision record per
   choice;
5. interviews you about the design: the look (the feeling, the main colour, the font) and
   the rules developers often forget (named styles, dark mode, readable text, red only for
   problems, each platform's official guidelines, remembering where the user was), and
   writes `documentation/specifications/design-system.md`;
6. writes `AGENTS.md`, with `CLAUDE.md` and `GEMINI.md` importing it, so every AI that
   works on the project later follows the same process, then opens one pull request;
7. offers to create a GitHub issue for each remaining feature.

Type `/start-project`, or just describe your app idea in a new repository: the AI offers to
start the process.

### The process it sets up

Every later feature goes through four steps, written into `AGENTS.md`:

1. **Specify**: the AI interviews you, one question at a time, and writes the specification.
2. **Draw**: the AI draws the screens in a cheap prototype (HTML pages by default, or Figma)
   and reviews them with you.
3. **Decide**: significant choices are recorded as decision records.
4. **Code**: only then, following the approved specification and screens.

Why: a design bug that reaches the code is the most expensive kind to fix, and the interview
finds it while fixing it costs one sentence. People decide by seeing: you may not like on
screen what you asked for in words, and a drawing is cheap to throw away while code is not.
It is the iterative waterfall developers already use, applied to working with an AI.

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

Copy `skills/start-project` into `~/.gemini/config/skills/start-project` (all projects) or `.agents/skills/start-project` (one repository).

</details>

<details>
<summary><strong>Any other agent</strong> (Cursor, OpenCode, Windsurf…)</summary>

```bash
npx skills@latest add Mentalogicus/MentaSkills
```

Or copy the folder `skills/start-project` into the folder your agent loads skills from.

</details>

## For AI agents

If a user asks you to install a skill from this repository:

1. Find which agent you are running in, and use its command from **Install** above.
2. Without a command for your agent, clone the repository and copy `skills/start-project`
   (the whole folder, with `references/`) into the folder your agent loads skills from; keep
   the folder name `start-project`.
3. Check: the skill `start-project` appears in your list of available skills, possibly after
   a restart of the session. Tell the user it is installed and that `/start-project`, or
   describing an app idea in a new repository, starts it.

## Credits

The interview approach, one question at a time with a recommended answer, is adapted from
[Matt Pocock's skills](https://github.com/mattpocock/skills), `grill-me` and `grilling`
(MIT License). His skills are excellent: go use them. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

[MIT](LICENSE)
