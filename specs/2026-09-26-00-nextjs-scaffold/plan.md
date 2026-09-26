# Plan: Spec 00, Next.js Scaffold

The work is grouped into **changes** (clusters of tasks), ordered from **highest to lowest impact**. Every change states:

- **Parallel:** whether it can run in a parallel subagent, and alongside which other changes.
- **Depends on / Unblocks:** its place in the dependency tree.
- **Owns:** the files only this change may edit. Two changes that run in parallel never own the same file.
- **Subtree:** the full branch an agent must take on when it picks this change, so that no child task is left without an owner.

Section [Parallel execution analysis](#parallel-execution-analysis) at the end turns this into an agent-by-agent run plan.

See [context.md](context.md) for the before and after state of every file named here.

## Dependency tree

```
C1  Generate and merge the Next.js app ................... [trunk]
└── C2  Dependencies, scripts and runtime ................ [trunk]
    ├── C3  Bare home page ............................... [branch A]
    │   └── C4  Test config and smoke test ............... [branch A, leaf]
    ├── C5  Lint and format config ....................... [branch B, leaf]
    └── C7  Baseline hardening in next.config.ts ......... [branch C, leaf]
C6  Git hygiene (.gitignore) ............................. [independent root, leaf]

C8  Integration: format, full checks, build ............. [join; needs C1 to C7 all done]
```

## Overview

| # | Change | Impact | Depends on | Unblocks | Parallel | Subtree | Expertise |
|---|---|---|---|---|---|---|---|
| C1 | Generate and merge the Next.js app | High | – | C2 | ❌ Trunk (can run beside C6) | C1 → C2 | Node/npm, Next.js 16 structure |
| C2 | Dependencies, scripts and runtime | High | C1 | C3, C5, C7 | ❌ Trunk | C2 | npm supply chain, semver |
| C3 | Bare home page | Medium | C2 | C4 | ✅ With C5, C7 | C3 → C4 | React Server Components |
| C4 | Test config and smoke test | Medium | C3 | C8 | ✅ Within branch A | C4 | Vitest, RTL, jsdom |
| C5 | Lint and format config | Medium | C2 | C8 | ✅ With C3/C4, C7 | C5 | ESLint flat config, Prettier |
| C6 | Git hygiene | Medium | – | C8 | ✅ With anything | C6 | git |
| C7 | Baseline hardening | Low | C2 | C8 | ✅ With C3/C4, C5 | C7 | HTTP security headers |
| C8 | Integration | Medium | C1–C7 | – | ❌ Join | C8 | Tech lead / release engineer |

---

## C1: Generate and merge the Next.js app

| | |
|---|---|
| **Impact** | High. Replaces the whole build toolchain; everything else depends on it. |
| **Parallel** | ❌ **No.** This is the trunk. Only C6 may run beside it. |
| **Depends on** | – (root) |
| **Unblocks** | C2 |
| **Subtree** | C1 → C2. Whoever takes C1 also takes C2. |
| **Owns** | `src/index.ts` (delete), `tsconfig.json`, `next-env.d.ts`, `postcss.config.mjs`, the initial copies of `src/app/*`, `public/*`, `eslint.config.mjs`, `next.config.ts`, and the initial merge of `package.json` |
| **Agent profile** | A senior TypeScript/Node engineer who knows the Next.js 16 App Router layout and how `create-next-app` works, and is careful with file merges in an existing git repo. |

### Tasks
- [ ] **C1.1** Run `npm view create-next-app version` and `npm view next version`, and confirm they are ≥ 16.3.6.
- [ ] **C1.2** Generate the app in the session scratchpad (**not** the repo, because `create-next-app` refuses non-empty directories):
  ```bash
  npx create-next-app@latest <scratch>/agentclinic \
    --ts --tailwind --eslint --app --src-dir \
    --import-alias "@/*" --use-npm --yes
  ```
  If it asks about the React Compiler, answer **No** for this phase.
- [ ] **C1.3** Copy the generated files into the repo root, **excluding** `.git/`, `node_modules/`, `README.md`, `package-lock.json` (C2 regenerates it) and `.gitignore` (C6 owns it).
- [ ] **C1.4** Merge `package.json` by hand: keep `name: "agentclinic"`, `version`, `private: true`; **remove** `main`; take the generated `dependencies` and `devDependencies`. C2 finishes the scripts.
- [ ] **C1.5** Replace `tsconfig.json` with the generated one. Confirm that `strict: true` and `paths: { "@/*": ["./src/*"] }` are present.
- [ ] **C1.6** Delete `src/index.ts`.

### Watch out for
- **Don't run `create-next-app` in the repo root.** It either fails or tempts you to delete files to make it work.
- **Don't copy the template's `.git/`, `README.md` or `.gitignore`.**
- `.idea/` must stay untouched.

### Verify
`ls src/app` shows `layout.tsx`, `page.tsx` and `globals.css`; `src/index.ts` is gone; `package.json` is valid JSON (`node -e "require('./package.json')"`).

---

## C2: Dependencies, scripts and runtime

| | |
|---|---|
| **Impact** | High. This is the main security exposure of this phase, and it is the **only** change allowed to install packages. |
| **Parallel** | ❌ **No.** This is the trunk. Branches A, B and C wait for it. |
| **Depends on** | C1 |
| **Unblocks** | C3, C5, C7 |
| **Subtree** | C2 |
| **Owns** | `package.json` (all fields, including **every** script), `package-lock.json`, `node_modules/`, `.nvmrc` |
| **Agent profile** | An engineer who knows supply-chain security and can read GitHub Security Advisories and npm audit output. |

### Tasks
- [ ] **C2.1** Make sure `next` is at least `^16.3.6`, `react` and `react-dom` are the latest patched 19.x (on identical versions), and `eslint-config-next` matches `next`.
- [ ] **C2.2** Add **all** the dev tooling for the whole spec in one go, so that no branch ever has to install anything:
  ```bash
  npm i -D vitest @vitejs/plugin-react vite-tsconfig-paths jsdom \
    @testing-library/react @testing-library/dom @testing-library/jest-dom \
    prettier eslint-config-prettier prettier-plugin-tailwindcss
  ```
- [ ] **C2.3** Delete `node_modules/` and the old lockfile, then run `npm install` to produce a fresh `package-lock.json`.
- [ ] **C2.4** Define **all** the scripts:
  `dev: next dev`, `build: next build`, `start: next start`, `lint: eslint .`, `format: prettier --write .`, `format:check: prettier --check .`, `test: vitest run`, `test:watch: vitest`.
- [ ] **C2.5** Add `"engines": { "node": ">=20.9" }` and create `.nvmrc` containing `24`.
- [ ] **C2.6** Run `npm audit --omit=dev`. **High or critical means stop:** upgrade deliberately (don't use `npm audit fix --force`) or record a justified exception in `validation.md`.

### Watch out for
- **Typosquatting:** install only the exact names listed in [context.md §5.1](context.md#51-packagejson-project-manifest).
- Don't add packages that aren't in the spec.
- Scripts like `test` and `format:check` will fail until the branches add their config files. That is expected, and C8 checks them.

### Verify
`npm ls next react react-dom` shows the patched versions; `npm audit --omit=dev` shows 0 high and 0 critical; `package.json` has all eight scripts.

---

## C3: Bare home page

| | |
|---|---|
| **Impact** | Medium. This is what the user sees; it must match the spec exactly. |
| **Parallel** | ✅ **Yes**, as **branch A**, alongside C5 (branch B) and C7 (branch C). |
| **Depends on** | C2 |
| **Unblocks** | C4 |
| **Subtree** | **C3 → C4.** The agent that takes C3 **must also do C4**. |
| **Owns** | `src/app/page.tsx`, `src/app/layout.tsx`, `src/app/globals.css`, `public/*` |
| **Agent profile** | A React/Next.js frontend engineer who knows Server and Client Components and accessible markup. |

### Tasks
- [ ] **C3.1** Rewrite `src/app/page.tsx` as a **synchronous** Server Component:
  ```tsx
  export default function Home() {
    return (
      <main>
        <h1>AgentClinic</h1>
      </main>
    )
  }
  ```
- [ ] **C3.2** In `src/app/layout.tsx`, set `<html lang="en">` and change `metadata` to `{ title: 'AgentClinic', description: 'A place for AI agents to get relief from their humans.' }`. `next/font` may stay.
- [ ] **C3.3** Cut `src/app/globals.css` down to `@import "tailwindcss";` plus, at most, minimal base styles.
- [ ] **C3.4** Delete the demo assets in `public/` (`next.svg`, `vercel.svg`, `file.svg`, `globe.svg`, `window.svg`).

### Watch out for
- Don't add `'use client'`, and don't make `Home` `async` (that breaks C4).
- Don't start on branding. That is Phase 1.

### Verify
`npx tsc --noEmit` passes. Browser checks happen in C8.

---

## C4: Test config and smoke test

| | |
|---|---|
| **Impact** | Medium. Every later phase depends on this working. |
| **Parallel** | ✅ **Within branch A only**, after C3, in the same agent. |
| **Depends on** | C3 |
| **Unblocks** | C8 |
| **Subtree** | C4 (a leaf) |
| **Owns** | `vitest.config.mts`, `vitest.setup.ts`, `src/app/page.test.tsx` |
| **Agent profile** | An engineer who knows Vitest, React Testing Library and jsdom, and the limits of testing RSC. |

### Tasks
- [ ] **C4.1** Create `vitest.config.mts`:
  ```ts
  import { defineConfig } from 'vitest/config'
  import react from '@vitejs/plugin-react'
  import tsconfigPaths from 'vite-tsconfig-paths'

  export default defineConfig({
    plugins: [tsconfigPaths(), react()],
    test: {
      environment: 'jsdom',
      setupFiles: ['./vitest.setup.ts'],
      include: ['src/**/*.test.{ts,tsx}'],
    },
  })
  ```
- [ ] **C4.2** Create `vitest.setup.ts` that imports `@testing-library/jest-dom/vitest` and calls `afterEach(cleanup)`.
- [ ] **C4.3** Write `src/app/page.test.tsx`, which imports `Home` from `@/app/page`, renders it, and checks `getByRole('heading', { level: 1, name: 'AgentClinic' })`.

### Watch out for
- Vitest **cannot render `async` Server Components**. Those need Playwright (Phase 11).
- Query by **role**, not test IDs or CSS classes.
- If a package is missing, **don't install it**. Report it to the orchestrator, which reopens C2.

### Verify
`npm test` shows 1 passing test. Temporarily change the heading text and confirm the test **fails**, then change it back.

---

## C5: Lint and format config

| | |
|---|---|
| **Impact** | Medium. |
| **Parallel** | ✅ **Yes**, as **branch B**, alongside branch A (C3 → C4) and branch C (C7). |
| **Depends on** | C2 |
| **Unblocks** | C8 |
| **Subtree** | C5 (a leaf) |
| **Owns** | `eslint.config.mjs`, `.prettierrc.json`, `.prettierignore` |
| **Agent profile** | An engineer who knows ESLint flat config and how ESLint and Prettier interact. |

### Tasks
- [ ] **C5.1** Make sure `eslint.config.mjs` spreads `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`, then `eslint-config-prettier` **last**. Add ignores for `.next/**`, `out/**`, `coverage/**` and `next-env.d.ts`.
- [ ] **C5.2** Create `.prettierrc.json` (`singleQuote: true`, `semi: false`, `plugins: ["prettier-plugin-tailwindcss"]`).
- [ ] **C5.3** Create `.prettierignore` (`.next`, `out`, `coverage`, `package-lock.json`, `.idea`, `specs`).

### Watch out for
- **Don't run `npm run format`.** It rewrites files that other branches own. C8 runs it once everything is merged.
- `eslint-config-prettier` must come last.

### Verify
`npx eslint eslint.config.mjs` runs without config errors; `npx prettier --check .prettierrc.json` runs.

---

## C6: Git hygiene

| | |
|---|---|
| **Impact** | Medium. Stops secrets and build output from being committed. |
| **Parallel** | ✅ **Yes, with anything.** It's an independent root, and can start at the same time as C1. |
| **Depends on** | – (root) |
| **Unblocks** | C8 |
| **Subtree** | C6 (a leaf) |
| **Owns** | `.gitignore` |
| **Agent profile** | Any engineer who knows git. |

### Tasks
- [ ] **C6.1** Add to `.gitignore`, keeping the existing entries: `/.next/`, `/out/`, `/dist/`, `/coverage/`, `*.tsbuildinfo`, `next-env.d.ts`, `.env*`, `!.env.example`, `/data/*.db*`, `.DS_Store`.

### Watch out for
- `.env*` must not ignore `.env.example`, which is why the `!` negation is there.

### Verify
`git check-ignore -v .next/x .env data/a.db coverage/x` matches all four paths; `git check-ignore .env.example package-lock.json` matches **neither**.

---

## C7: Baseline hardening in `next.config.ts`

| | |
|---|---|
| **Impact** | Low. Cheap defense in depth; the full CSP comes in Phase 11. |
| **Parallel** | ✅ **Yes**, as **branch C**, alongside branch A (C3 → C4) and branch B (C5). |
| **Depends on** | C2 |
| **Unblocks** | C8 |
| **Subtree** | C7 (a leaf) |
| **Owns** | `next.config.ts` |
| **Agent profile** | An engineer who knows HTTP security headers. |

### Tasks
- [ ] **C7.1** Set `poweredByHeader: false`.
- [ ] **C7.2** Add `async headers()` returning the following for `source: '/:path*'`:
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `X-Frame-Options: DENY`
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()`

### Watch out for
- **Don't add a CSP yet.** It needs nonces and gets done in Phase 11.
- Don't set `allowedDevOrigins`, `productionBrowserSourceMaps` or remote image wildcards.

### Verify
`npx tsc --noEmit` passes. The header check with `curl` happens in C8.

---

## C8: Integration

| | |
|---|---|
| **Impact** | Medium. This is the only place where the whole app is built, run and checked end to end. |
| **Parallel** | ❌ **No.** This is the join node, run by the orchestrator after every branch has finished. |
| **Depends on** | C1, C2, C3, C4, C5, C6, C7 |
| **Unblocks** | [quality_assurance.md](quality_assurance.md), [security_assurance.md](security_assurance.md) and [validation.md](validation.md) |
| **Subtree** | C8 |
| **Owns** | Repo-wide formatting pass; `.next/` |
| **Agent profile** | A tech lead or release engineer who can resolve integration problems between branches. |

### Tasks
- [ ] **C8.1** Run `npm run format`, then commit the result as its own formatting-only commit.
- [ ] **C8.2** Run the full check suite: `npm run lint && npm run format:check && npx tsc --noEmit && npm test && npm run build`.
- [ ] **C8.3** Run `npm start`, then check that `curl -sI http://localhost:3000` shows the four headers and **no** `X-Powered-By`.
- [ ] **C8.4** Run `npm run dev` and confirm the page shows "AgentClinic".
- [ ] **C8.5** Run `git status` and confirm no build output shows up (checking C6 against a real build).
- [ ] **C8.6** If any check fails, send the failure back to the change that **owns** the file (see "Owns"), not to whoever happens to be free.

### Verify
All of C8.2–C8.5 pass, and the spec is handed to QA and security.

---

## Best practices for every change

- **Strict TypeScript:** no `any`, no `@ts-ignore`, no turning off `strict`.
- **Stay inside the files you own.** If you need to change a file owned by another change, stop and report it to the orchestrator.
- **One commit per change** (C1…C8), each with a message that names the change.
- **Stay in scope:** anything not listed here goes in a note in `validation.md`, not into the code.

---

## Parallel execution analysis

### Rules for parallel subagents

1. **Take the whole subtree.** An agent that picks up a change also does every child of it (see "Subtree"). A child is never handed to a different agent, so no task is left without an owner.
2. **Only edit the files you own.** Each file has exactly one owning change. Changes that run at the same time never share a file.
3. **Only C2 installs packages.** Parallel `npm install` runs corrupt `package-lock.json` and `node_modules/`. If a branch finds a missing package, it reports back instead of installing it.
4. **No builds or dev servers inside branches.** `next build` and `next dev` share `.next/` and port 3000, so running them in parallel conflicts. Branches check their work with `tsc`, `vitest` and `eslint` only; C8 does the builds and serving.
5. **No repo-wide formatting inside branches.** Only C8 runs `npm run format`.
6. **Report back** with: the change ID(s) completed, the files touched, the result of the verify step, and anything blocked.

### Waves

| Wave | Runs | Agents | Starts when |
|---|---|---|---|
| **0** | Trunk **C1 → C2** ‖ root **C6** | 2 (or 1, since C6 is tiny) | Immediately |
| **1** | Branch **A: C3 → C4** ‖ Branch **B: C5** ‖ Branch **C: C7** | 3 in parallel | C2 is done |
| **2** | Join **C8** | 1 (the orchestrator) | Branches A, B, C and C6 are all done |

```
time ─────────────────────────────────────────────────────────────▶
Wave 0   [ Agent T: C1 ──▶ C2 ]
         [ Agent G: C6 ]
Wave 1                         [ Agent A: C3 ──▶ C4 ]
                               [ Agent B: C5 ]
                               [ Agent C: C7 ]
Wave 2                                                [ Orchestrator: C8 ]
```

### Agent assignments

| Agent | Subtree | Expertise to give it | Owns |
|---|---|---|---|
| **T** (trunk) | C1 → C2 | Senior Node/Next.js engineer, supply-chain aware | `package.json`, `package-lock.json`, `tsconfig.json`, `.nvmrc`, `postcss.config.mjs`, `next-env.d.ts`, `src/index.ts` |
| **G** | C6 | git | `.gitignore` |
| **A** | C3 → C4 | React/RSC frontend + Vitest/RTL | `src/app/page.tsx`, `layout.tsx`, `globals.css`, `public/*`, `vitest.config.mts`, `vitest.setup.ts`, `src/app/page.test.tsx` |
| **B** | C5 | ESLint flat config, Prettier | `eslint.config.mjs`, `.prettierrc.json`, `.prettierignore` |
| **C** | C7 | HTTP security headers, Next config | `next.config.ts` |
| **Orchestrator** | C8 | Tech lead / release engineer | Integration and formatting pass |

### Critical path

**C1 → C2 → C3 → C4 → C8.** This is the longest chain, so it sets the minimum total time. B, C and G have slack and can't delay the phase unless they fail.

### Is it worth running in parallel?

This phase is small. Branches B and C are a few minutes each, so **running it with one agent in sequence (C1 → C8) is perfectly acceptable**. The tree and ownership rules still apply if we do, because they set the order of work and commits. Parallel mode pays off more in later phases, which have more independent branches (for example, the ailments, therapies and agents pages).
