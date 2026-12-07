# How to interview

The interview is where design bugs are found: each question makes the user think through a part of the app they had not yet decided, before any code exists to rewrite.

This approach is adapted from Matt Pocock's `grill-me` and `grilling` skills (<https://github.com/mattpocock/skills>, MIT License). Full credit to him for the idea.

## Rules

- **One question at a time.** Ask it, then wait for the answer. Never a batch: a list of questions overwhelms, and the answers to one change the next.
- **A recommended answer with every question**, with its reason in a sentence. The user can accept, adjust or reject it. Exception: the very first question of a project, when the user has not yet described the app idea and the repository holds little context — ask openly what they picture in a few sentences, then use recommendations for every question after that.
- **Plain words.** Explain every technical term the first time it is used, with a concrete example, as if to a junior developer: "continuous integration (checks that run on GitHub at every pull request)", not "CI".
- **"Yes" accepts the recommendation.** Word each question so that agreeing never means answering "no".
- **Options when there are real alternatives**, lettered (a), (b), (c), with what each one costs.
- **Facts are yours to find; decisions are the user's.** Anything the repository, the tools or the documentation can answer (a version, a file, what a framework supports), look up yourself. Ask only what the user must decide.
- **Follow the tree.** Each answer opens the questions that depend on it and closes others. Ask next the question whose prerequisites are all settled.
- **Confirm before writing.** Keep track of settled answers as you go, then confirm the summary before writing and committing the step's document.

## Format

```
**Q<n>: <short title>**

<the question, with its options if any>

Recommended: <answer>, because <reason>.
```

## When a step's interview is over

When every branch of the step is visited and nothing is left silently assumed, summarize the decisions in a few lines and ask the user to confirm them before writing and committing the document.
