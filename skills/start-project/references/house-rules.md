# House rules

Optional rules for `AGENTS.md`. Offer each one as its own question, with the recommendation shown; the user keeps or drops each. Kept rules go into the House rules section of `AGENTS.md`.

| Rule | Recommendation | Ask when |
| --- | --- | --- |
| **Exact versions.** Every tool and library is pinned to an exact version, never `latest` or a range; updates go through a pull request, one tool per pull request, so a failure points to a single cause | Keep | Always |
| **Strictest checks.** The strictest mode of every compiler and checker is on from the first line of code, and warnings are errors; any comment that silences a checker names the rule and says why the code is correct | Keep | Always |
| **Tests and coverage.** Every feature ships with tests against its specification, every bug fix adds a regression test, new code in a pull request reaches at least 80% unit-test coverage (adjustable per project), and all checks pass before opening a pull request | Keep (80% on new code) | Always |
| **A branch and a pull request for every change**, even a one-line fix; nothing committed directly to the default branch; branches start from an up-to-date default branch | Keep | Always |
| **Business logic on the server.** Calculations and rules live on the server so every client gets the same answer; clients display, and native apps may cache | Keep when there are several clients | There is a backend and more than one client |
