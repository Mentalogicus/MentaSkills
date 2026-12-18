---
name: start-project
description: Start a new app or software project with specifications and AI instruction files before any code is written. Use when the user wants to start a new project, or describes an app idea in a new or nearly empty repository.
---

# Start a project

Turn an app idea into the documents every later step is built from: the big picture, the design system, the first feature specified in full, the tooling of each platform, and the instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) that hold every AI working on the project to the **specify, draw, decide, then code** process.

This skill writes documents only. Its finish line is a reviewed pull request of documents and a first feature ready to be drawn; the app's code, scaffolding and prototype come later, in their own conversations, through the process it sets up.

When this skill fired on its own (the user described an idea and did not ask for it by name), first ask: "Shall we start with the project process? I'll interview you and write the specifications before any code." Continue only on a yes.

## How to interview

Every question in this skill follows [references/interview.md](references/interview.md): **one question at a time**, each with a recommended answer. Read it before step 2.

## Steps

### 1. Look

Read the repository before asking anything: `README.md`, `LICENSE`, `.gitignore`, any code, any `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and `documentation/`. Check `git status`, the remote (`git remote -v`) and whether `gh` is available.

- Not a git repository: offer `git init`.
- Documents from an earlier run of this skill exist: resume at the first step whose document is missing, and say so.
- An existing file this skill would write: never overwrite it without the user's yes. Rules found in an existing `CLAUDE.md` or `GEMINI.md` are merged into `AGENTS.md` after the user confirms the merge.

Done when you can name what the repository already holds and which step comes next.

### 2. The big picture

Interview for the whole app at overview level: its purpose, its users, the features (one paragraph each), what version 1 does and what comes later, and the build order. Stay at overview level: a feature's details belong to its own specification, later.

Near the end of this interview, ask as one multi-choice question which platforms the app targets (Web, iOS, Android, macOS, Windows, Linux, command line, other) and settle the high-level architecture. Then confirm which language the documents are written in, defaulting to the language the user writes in. Code, file names and branch names are always in English. The templates are in English: write the documents in the chosen language.

Create the branch `documentation/start-project` from an up-to-date default branch (`git fetch` first if a remote exists). Every document below is committed on it, one commit per step.

Write `documentation/design.md` from [templates/design.md](references/templates/design.md), and a short `documentation/index.md` explaining how the folder is organized (from [templates/index.md](references/templates/index.md)). Commit: `documentation: The big picture of <app>`.

Done when every feature of version 1 has its paragraph and a place in the build order, and the platforms and document language are settled.

### 3. Design

Skip this step when the app has no screens (a command-line tool, a server only), and say so.

Interview the look, then offer each design rule, from [references/design-system.md](references/design-system.md). Once the look, light/dark mode and readable-text rules are settled, build the colour list from the user's main colour and show it for approval before writing it.

Write `documentation/specifications/design-system.md` from [templates/design-system.md](references/templates/design-system.md), and a decision record for each deliberate departure from a platform's guidelines. (If named styles were kept, where the list lives in code and prototype is filled in during step 5.) Commit: `documentation: The design system`.

Done when the look is settled, every rule of `references/design-system.md` is kept or dropped, and the colour list is approved.

### 4. The first feature

Take the first feature of the build order and interview it in full: what it does and does not do in version 1, its screens (including what each screen remembers if that rule was kept in step 3), its rules, its data, and its edge cases. Every question you can still ask is a design bug found before code; keep going until no branch of the feature is left assumed.

Write `documentation/specifications/<feature>.md` from [templates/specification.md](references/templates/specification.md). Commit: `documentation: <Feature>, specified`.

Done when a developer could draw every screen of the feature from the specification alone.

### 5. Tooling

Interview the tooling in this order:

1. **Shared topics**, once for the whole project: from [references/tooling-shared.md](references/tooling-shared.md), including the prototype tool.
2. **Each platform**, from its checklist: [web](references/tooling-web.md), [iOS](references/tooling-ios.md), [Android](references/tooling-android.md). A macOS app adapts the iOS checklist. A platform with no checklist gets one you build the same way: the decisions a developer makes before writing its first line. A backend shared by several platforms is asked once.
3. **House rules**, from [references/house-rules.md](references/house-rules.md).

Skip topics that do not apply (for example, no backend means no database, sync or networking questions), and say why in `tools.md`. Ask high-leverage choices (backend, prototype tool, CI, secret scanning, UI framework, architecture, storage, distribution, house rules) one question at a time; routine defaults with an obvious standard for the chosen stack (linter, formatter, unit test framework, string catalogs, version pinning) may be proposed together as one confirm-or-override question.

Recommend answers from the project, the files already there, and current practice; check a tool's current stable version before recommending it rather than trusting memory.

Write `documentation/specifications/tools.md` from [templates/tools.md](references/templates/tools.md), and one decision record per significant choice (the platforms, each main tool, the prototype tool) in `documentation/decisions/NNNN-<title>.md` from [templates/decision.md](references/templates/decision.md). If named styles were kept in step 3, update `documentation/specifications/design-system.md` with where the token list lives in the chosen stack and prototype tool. Commit: `documentation: Tools of each platform, and the decisions behind them`.

Done when every topic of every checklist has an answer (or a reason it was skipped) in `tools.md`.

### 6. The instruction files

Write, from their templates:

- `AGENTS.md` from [templates/AGENTS.md](references/templates/AGENTS.md): the single source of truth for every AI.
- `CLAUDE.md` and `GEMINI.md`, each holding only the import line `@AGENTS.md`, plus anything specific to that tool.
- `README.md`: the app's name, its one-paragraph summary, and a pointer to `documentation/`.

Commit: `documentation: Instructions for AI assistants`.

Show the user the list of files written. Then ask before pushing the branch and opening one pull request whose body summarizes the decisions. Never merge it: the user reviews and merges.

If the user dropped the house rule on branches and pull requests, fast-forward the default branch to `documentation/start-project`, delete the branch, and still ask before pushing. With no remote, commit locally and say so.

Done when the pull request is open, or the user declined it.

### 7. The backlog

If the repository is on GitHub and `gh` works, show the remaining features and ask whether to create one issue per feature: its paragraph from `design.md`, a link to `documentation/design.md`, and the label `needs specification` (create the label if missing). Create nothing without a yes.

Otherwise, say that the feature list in `design.md` is the backlog.

### 8. Hand-off

Tell the user the project is ready and what comes next: in a new conversation, step 2 of the process, drawing the screens of the first feature in the prototype tool with the `design-ui` skill, and reviewing them. This skill stops here.
