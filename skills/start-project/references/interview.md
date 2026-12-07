# How to interview

The interview is where design bugs are found: each question makes the user think through a part of the app they had not yet decided, before any code exists to rewrite.

This approach is adapted from Matt Pocock's `grill-me` and `grilling` skills (<https://github.com/mattpocock/skills>, MIT License). Full credit to him for the idea.

## Rules

- **One question at a time.** Ask it, then wait for the answer. Never a batch: a list of questions overwhelms, and the answers to one change the next.
- **A recommended answer with every question**, with its reason in a sentence. The user can accept, adjust or reject it.
- **"Yes" accepts the recommendation.** Word each question so that agreeing never means answering "no".
- **Options when there are real alternatives**, lettered (a), (b), (c), with what each one costs.
- **Facts are yours to find; decisions are the user's.** Anything the repository, the tools or the documentation can answer (a version, a file, what a framework supports), look up yourself. Ask only what the user must decide.
- **Follow the tree.** Each answer opens the questions that depend on it and closes others. Ask next the question whose prerequisites are all settled.
- **Write the answer down** in the document of the step as soon as it is settled, so an interrupted session loses nothing.

## Format

```
**Q<n>: <short title>**

<the question, with its options if any>

Recommended: <answer>, because <reason>.
```

## When a step's interview is over

When every branch of the step is visited and nothing is left silently assumed, summarize the decisions in a few lines and ask the user to confirm them before writing the document.
