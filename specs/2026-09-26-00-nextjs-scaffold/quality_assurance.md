# Quality Assurance: Spec 00, Next.js Scaffold

This is the QA process for the scaffold. Part A covers the **code**, meaning the checks a reviewer or agent runs. Part B covers the **result**, meaning what a tester does by hand. Record every result in [validation.md](validation.md).

**QA agent profile:** A QA or test engineer who knows Next.js and the command line, and is comfortable with browser dev tools.

---

## Part A: Code quality

### A1. Automated checks (all must exit 0)

Run these from a **clean install** so nothing left over locally hides a problem:

```bash
rm -rf node_modules .next
npm ci
npm run lint
npm run format:check
npx tsc --noEmit
npm test
npm run build
```

| # | Check | Pass criteria |
|---|---|---|
| A1.1 | `npm ci` | Succeeds using only the lockfile |
| A1.2 | `npm run lint` | 0 errors and 0 warnings |
| A1.3 | `npm run format:check` | All files formatted |
| A1.4 | `npx tsc --noEmit` | 0 type errors, including in test files |
| A1.5 | `npm test` | At least 1 test and all passing |
| A1.6 | `npm run build` | Succeeds; `/` is listed as a static route (○) |

### A2. Code review checklist

- [ ] `tsconfig.json` has `"strict": true` and the `@/*` alias.
- [ ] There is no `any`, `@ts-ignore`, `eslint-disable` or `console.log` in `src/`.
- [ ] `src/app/page.tsx` is a synchronous Server Component without `'use client'`.
- [ ] `src/app/layout.tsx` sets `lang="en"`, `title` and `description`.
- [ ] No template leftovers: demo SVGs, Vercel links, "Get started by editing…" text, or unused CSS variables.
- [ ] `src/index.ts` is gone.
- [ ] `eslint-config-prettier` comes last in the ESLint config.
- [ ] `package.json` has no `main` field, and has `engines` and all eight scripts (`dev`, `build`, `start`, `lint`, `format`, `format:check`, `test`, `test:watch`).
- [ ] No packages that the spec doesn't list (compare `package.json` against [context.md §5.1](context.md#51-packagejson-project-manifest)).
- [ ] Commits are grouped by change cluster (C1…C8).

### A3. Test quality

- [ ] The smoke test queries by **role** and accessible name, not by class or test ID.
- [ ] **Mutation check:** change the `<h1>` text to "AgentClinik". `npm test` must **fail**. Then revert it.
- [ ] **Alias check:** the test imports `Home` through `@/app/page`, so it would break if the alias did.

---

## Part B: End-result testing (manual)

Use a current evergreen browser (Chrome, Firefox or Safari), per the mission's "modern browsers only" principle.

### B1. Common flows (happy path)

| # | Steps | Expected |
|---|---|---|
| B1.1 | `npm run dev`, then open `http://localhost:3000` | The page shows a single "AgentClinic" heading |
| B1.2 | Look at the browser tab | The title is "AgentClinic" |
| B1.3 | Edit the `<h1>` text while the dev server runs | The page updates without a full reload (Fast Refresh), then revert |
| B1.4 | `npm run build && npm start`, then open `/` | Same page as in dev |
| B1.5 | Dev tools, Console | No errors or warnings; no 404s for removed assets |
| B1.6 | View source | `<html lang="en">` and a `<meta name="description">` are present |

### B2. Error flows

| # | Steps | Expected |
|---|---|---|
| B2.1 | Open `http://localhost:3000/does-not-exist` | Next's default 404 page, **HTTP 404** status (check the Network tab), no stack trace |
| B2.2 | Put a type error in `page.tsx` (e.g. `const x: number = 'a'`), then run `npm run build` | The build **fails** with a clear TypeScript error; then revert |
| B2.3 | Put a lint violation in `page.tsx` (e.g. an `<img>` without `alt`), then run `npm run lint` | Lint **fails**; then revert |
| B2.4 | Start `npm run dev` while port 3000 is already taken | Next picks another port or reports the conflict clearly; no crash loop |
| B2.5 | Run `npm start` without building first | A clear "could not find a production build" error |

### B3. Exceptional and boundary flows

| # | Steps | Expected |
|---|---|---|
| B3.1 | Resize the viewport to 320px wide | Heading visible, no horizontal scroll |
| B3.2 | Zoom the browser to 200% | Heading still readable, no overlap |
| B3.3 | Turn JavaScript off and reload | The heading still renders, because it's server-rendered HTML |
| B3.4 | Turn on the OS dark mode | Text stays readable (good contrast) |
| B3.5 | Tab through the page | No focus traps and no invisible focus |
| B3.6 | Run `nvm use 20.9` (or the lowest Node allowed by `engines`), then `npm ci && npm run build` | The build succeeds on the minimum supported Node |
| B3.7 | `curl -s http://localhost:3000/ -H 'Accept: application/json'` | Still returns HTML, with no crash |
| B3.8 | Request a very long path (a 5,000-character URL) | A 404 or 414, with no server crash |

### B4. Accessibility spot check

- [ ] Lighthouse (Chrome dev tools) Accessibility score is 100 on `/` in a production build.
- [ ] Exactly one `<h1>` on the page.

---

## Exit criteria

QA passes when **every item in A1–A3 and B1–B4 passes**. Any failure is logged in [validation.md](validation.md) with its steps, what was expected, what actually happened and its severity, and gets routed back to the matching change in [plan.md](plan.md).
