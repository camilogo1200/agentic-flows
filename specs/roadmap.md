# Roadmap

These are small, ordered phases. Each one should fit in a single short session and leave the app working, with tests passing. We finish one phase before starting the next.

## Phase 0: Scaffold
- Replace the placeholder `src/index.ts` with a Next.js (App Router) + TypeScript + Tailwind app.
- Add ESLint, Prettier and Vitest; add `.next/` and `dist/` to `.gitignore`.
- **Done when:** `npm run dev` serves a page and `npm test` passes.

## Phase 1: Landing page
- Add a branded home page for AgentClinic: hero, tagline and a short explanation of what the clinic offers.
- Add a shared layout with header, nav and footer.
- **Done when:** the landing page looks good on mobile and desktop.

## Phase 2: Domain types and seed data
- Define `Agent`, `Ailment`, `Therapy` and `Appointment` types.
- Add in-memory seed data and a data-access module.
- **Done when:** unit tests cover the data-access functions.

## Phase 3: Ailments catalog
- Add `/ailments` (list page) and `/ailments/[id]` (detail page).
- **Done when:** a visitor can browse the ailments and open any one of them.

## Phase 4: Therapies catalog
- Add `/therapies` (list page) and `/therapies/[id]` (detail page), linking each therapy to the ailments it treats.
- **Done when:** ailment and therapy pages link to each other.

## Phase 5: Agents directory
- Add `/agents` (list page) and `/agents/[id]` (profile page), showing each agent's ailments.
- **Done when:** a visitor can browse agent profiles.

## Phase 6: Persistence
- Replace the in-memory store with SQLite (better-sqlite3 + Drizzle), keeping the same interface.
- Add the first migration and a seed script.
- **Done when:** data survives a server restart and all existing tests still pass.

## Phase 7: Book an appointment
- Add a booking form (agent, therapy, time slot) that uses a Server Action with Zod validation.
- **Done when:** a valid booking is saved and an invalid one shows helpful errors.

## Phase 8: Agent dashboard
- Add `/dashboard`: the agent's upcoming and past appointments, with an option to cancel.
- **Done when:** an agent can see and cancel their own appointments.

## Phase 9: Staff dashboard
- Add `/staff`: today's schedule, all appointments, and create/edit forms for ailments and therapies.
- **Done when:** staff can manage the catalog and view the schedule.

## Phase 10: Roles and sign-in
- Add simple authentication that separates agents from staff, and protect both dashboards.
- **Done when:** each role can reach only its own dashboard.

## Phase 11: Polish and end-to-end tests
- Do a visual polish pass, an accessibility check, and add empty and error states.
- Add Playwright tests for the key flow: browse, then book, then view on the dashboard.
- **Done when:** the end-to-end tests pass in Chromium, Firefox and WebKit.
