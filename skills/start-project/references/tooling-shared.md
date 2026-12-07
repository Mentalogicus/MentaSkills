# Tooling: shared topics

Decisions made once for the whole project, before any platform. Recommend an answer from what the repository already holds and from the platforms chosen. Ask high-leverage topics one question at a time; routine defaults may be proposed together as one confirm-or-override question.

| Topic | What to settle |
| --- | --- |
| Repository layout | One repository for every part (a monorepo, with one folder per part: `server/`, `web/`, `ios/`…) or one repository per part |
| Prototype tool | Where screens are drawn before they are built (process step 2). Recommend **plain HTML pages** in `documentation/prototype/`, one page per screen, no build step, phone screens in a phone-sized frame: cheap, any AI can write them, opened in any browser. Alternatives: Figma (needs an account and its MCP connection for an AI to draw), the platform's own previews (SwiftUI, Jetpack Compose, Storybook: closer to the app but already code) |
| Backend | Whether the app needs a server at all, and if so, one server shared by every platform: language, framework, API style (REST with OpenAPI, GraphQL…), where its contract lives |
| Database | Which one, where it runs, how its schema changes (migrations) |
| Backend tests | If there is a backend: testing depth — unit + API integration tests against a real test database (recommended), unit + API tests with a mocked or in-memory database, or unit tests only for version 1 (the AI picks the language's standard test framework, and includes contract checks when there is an API contract and auth/permission tests when there is authentication) |
| Authentication | Who signs in and how: none, username and password, a provider (Apple, Google, an identity service) |
| Hosting | Where the server and the web app run: a home server, a cloud platform, a serverless host |
| Version pinning | Where versions of runtimes and tools are pinned (for example `mise`, `asdf`, `.nvmrc`, `.python-version`) |
| Checks | Which checks run (format, lint, type check, tests, coverage) and where: locally via git hooks, on continuous integration, or both (the AI picks the hook mechanism; do not ask the user to choose between hook tools) |
| Continuous integration | If checks run on CI: which provider (GitHub Actions, Xcode Cloud, GitLab CI…), when it runs (every pull request, default branch), whether passing CI gates merge, and any runner constraints (for example macOS runners for Apple platforms) |
| Secret scanning | Whether CI (and optionally git hooks) scans the code for leaked secrets, passwords, API keys or other sensitive information and blocks CI if any appear (recommended when there is a backend, authentication or external services; the AI picks the scanner tool, and if enabled adds a no-secrets rule to `AGENTS.md`) |
| Releases | How each part is versioned and shipped |

Skip a topic that does not apply (no backend means no database question), and say why in `tools.md`.
