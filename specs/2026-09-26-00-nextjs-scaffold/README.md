# Spec 00: Next.js Scaffold

| | |
|---|---|
| **Spec #** | 00 |
| **Date** | 2026-09-26 |
| **Branch** | `phase-0-scaffold` |
| **Roadmap** | [Phase 0: Scaffold](../roadmap.md#phase-0-scaffold) |
| **Status** | Planned |

## Goal

Turn the placeholder TypeScript project into a working **Next.js (App Router) + TypeScript + Tailwind CSS** app, with linting, formatting and tests in place, so that every later phase of AgentClinic starts from a clean, green, secure baseline.

## What we are going to build

- A Next.js 16 app generated with `create-next-app`, merged into the existing repository.
- A home page that shows a single, bare **"AgentClinic"** heading. Branding comes in Phase 1.
- Tooling: ESLint (flat config), Prettier, and Vitest with React Testing Library.
- One smoke test that renders the home page and checks the heading is there.
- Safe defaults: patched framework versions, a committed lockfile, basic security headers, and a `.gitignore` that keeps build output, secrets and local databases out of git.

## Why

Mary (engineering) asked for a reliable site on a popular TypeScript stack. This spec lays that foundation and nothing more. It deliberately ships **no product features**: its value is that every later phase can assume `dev`, `build`, `lint`, `format` and `test` already work.

## Out of scope

- Branding, layout, nav and real content (Phase 1).
- Domain types and seed data (Phase 2).
- SQLite and Drizzle (Phase 6).
- Authentication (Phase 10).
- Playwright and a full Content Security Policy (Phase 11).

## Files in this spec

| File | Purpose |
|---|---|
| [README.md](README.md) | This overview: the goal and what we're building |
| [context.md](context.md) | Detailed feature description, impact analysis, and each component's current and target state |
| [plan.md](plan.md) | Changes ordered by impact, each with a parallel flag, dependencies and the files it owns; ends with a parallel execution analysis (waves and agent assignments) |
| [quality_assurance.md](quality_assurance.md) | QA process: code-quality checks, plus common, error and boundary flows to test |
| [security_assurance.md](security_assurance.md) | Security review: known CVEs, OWASP concerns, practices to avoid, and checks to run |
| [validation.md](validation.md) | Final gate: roadmap scope, QA and security sign-off, and the fix loop if anything fails |

## Definition of done

- `npm run dev` serves `http://localhost:3000` and the page shows "AgentClinic".
- `npm run build`, `npm run lint`, `npm run format:check` and `npm test` all pass.
- `npm audit --omit=dev` reports no high or critical vulnerabilities, and `next` is **≥ 16.3.6**.
- Every item in [validation.md](validation.md) is checked.
