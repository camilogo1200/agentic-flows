# Tech Stack

The goal is a popular, well-supported TypeScript stack (Mary's request) that also makes it easy to build an attractive, modern UI (Steve's request).

## Core

| Concern | Choice | Notes |
|---|---|---|
| Language | **TypeScript** (strict mode) | Used everywhere; avoid `any` |
| Framework | **Next.js** (App Router) | One codebase for public pages, dashboards and server logic |
| UI | **React** with Server Components | Client components only where interactivity needs them |
| Styling | **Tailwind CSS** | Utility-first, with a consistent design scale |
| Mutations | **Server Actions** | Route handlers (`app/api/*`) only where an HTTP API is really needed |
| Validation | **Zod** | Checks form and action input on the server |
| Runtime | **Node.js LTS** | |
| Package manager | **npm** | Matches the existing `package-lock.json` |

## Data

| Concern | Choice | Notes |
|---|---|---|
| Database | **SQLite** | A single file (`data/agentclinic.db`, gitignored); no separate server to run |
| Driver | **better-sqlite3** | Synchronous and fast; runs on the server only |
| Schema and queries | **Drizzle ORM** + drizzle-kit | Typed schema in TypeScript, with versioned migrations |

- All database access lives in `src/lib/data/` and is only ever called from server code.
- Tests run against a fresh in-memory SQLite database (`:memory:`).
- Before the persistence phase, the app uses typed in-memory seed data behind the same data-access interface.

## Quality

| Concern | Choice |
|---|---|
| Unit and component tests | **Vitest** + React Testing Library |
| End-to-end tests | **Playwright** (current Chromium, Firefox and WebKit) |
| Linting | **ESLint** (Next.js config) |
| Formatting | **Prettier** |

## Conventions

- Source lives under `src/` (`src/app`, `src/components`, `src/lib`).
- Domain types (`Agent`, `Ailment`, `Therapy`, `Appointment`) live in `src/lib/types.ts`.
- All data access goes through `src/lib/data/`; pages never reach storage directly.
- Accessible markup is required: semantic HTML, labelled form controls, visible focus styles.
- Only current evergreen browsers are supported; there are no legacy polyfills.
