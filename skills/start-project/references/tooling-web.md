# Tooling: web

Topics to settle for a web app. They name the decision, never a fixed answer: recommend from the project and current practice. Ask high-leverage choices one question at a time; routine defaults may be proposed together as one confirm-or-override question. Skip topics that do not apply (such as Data from the server when there is no backend) and say why in `tools.md`.

| Topic | What to settle |
| --- | --- |
| Devices | Desktop only, mobile too, or mobile first |
| Language | TypeScript or JavaScript, and its strictness |
| UI framework | React, Angular, Vue, Svelte, server-rendered pages (HTMX, Rails, Django templates)… |
| Rendering and routing | Single-page app, server-side rendering, static site; the framework around it if any (Next.js, Nuxt, SvelteKit, Astro…) |
| Styling | Tailwind, CSS modules, Sass, a design system's tokens |
| Component library | One (shadcn/ui, Angular Material, Vuetify…) or components written by hand |
| Data from the server | How the app calls the backend: client generated from the API contract, a query library, plain `fetch` |
| State | Where the app's state lives beyond the components |
| Online or offline | Online only, or offline support (service worker, local storage) |
| Package manager | npm, pnpm, Yarn, Bun |
| Build tool | Vite, the framework's own, other |
| Unit tests | Vitest, Jest, the framework's own |
| End-to-end tests | Playwright, Cypress, none for now |
| Lint and format | ESLint, Biome, Prettier, and their rules |
| Accessibility | The level aimed at (for example WCAG 2.2 AA) and how it is checked |
| Localization | One language or several, and the library |
