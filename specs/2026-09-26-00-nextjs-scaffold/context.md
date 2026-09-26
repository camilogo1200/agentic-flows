# Context: Spec 00, Next.js Scaffold

This document describes the feature in detail: where the repository is today, where it needs to be when this spec is done, and exactly which files, components and configuration change and why. Read it before starting any change in [plan.md](plan.md).

---

## 1. Background

AgentClinic is a playful-but-real web app where AI agents book therapy for the ailments their humans cause them (see [mission.md](../mission.md)). The agreed stack ([tech-stack.md](../tech-stack.md)) is Next.js (App Router), React Server Components, TypeScript in strict mode, Tailwind CSS, Server Actions, Zod, SQLite with better-sqlite3 and Drizzle, and Vitest, Playwright, ESLint and Prettier.

The repository today is an **empty TypeScript shell** from the course's initial commit. It has none of that stack. Phase 0 installs the foundation that every later phase builds on, and adds no product features.

### 1.1 Versions at the time of writing (2026-09-26)

| Package | Latest | Notes |
|---|---|---|
| `next` / `create-next-app` | 16.3.6 | 16.3.6 is the emergency fix for **CVE-2026-94545** (critical RCE, 2026-09-22). Treat it as the **minimum**. |
| `react` / `react-dom` | 19.3.0 | Must be newer than the React2Shell (CVE-2025-55182) and CVE-2026-23870 vulnerable ranges. |
| `tailwindcss` | 4.3.x | Tailwind v4 is configured in CSS (`@import "tailwindcss"`), not in `tailwind.config.js`. |
| `eslint` | 10.x | Flat config (`eslint.config.mjs`). `next lint` was removed in Next 16, so the CLI is called directly. |
| `vitest` | 5.x | |
| Node.js (local) | 26.10.0 | Next 16 needs Node ≥ 20.9. The project targets the **Active LTS** line (Node 24). |

> The implementing agent must re-check these with `npm view <pkg> version` before installing. If they have moved on, use the newer patched versions and update this table.

### 1.2 Things about Next.js 16 that affect this spec

- **Turbopack is the default** bundler for `next dev` and `next build`, so no `--turbopack` flag is needed.
- **`next lint` no longer exists.** The `lint` script must run `eslint .` directly, with the flat config from `eslint-config-next`.
- **Middleware was renamed to `proxy`** (`src/proxy.ts`). Phase 0 adds neither, but future phases must use the new name.
- **Tailwind v4** plugs into PostCSS through `@tailwindcss/postcss` and is imported with `@import "tailwindcss";` in `globals.css`. There is no JS config file by default.
- **`create-next-app` refuses to run in a directory that already contains conflicting files** (`package.json`, `tsconfig.json`, `src/`, `README.md` and so on). It cannot be run directly in the repository root, which is why Change 1 generates the app in a temporary directory and merges it in.

---

## 2. Current state (before this spec)

```
agentic-flows/
├── .gitignore          # generic Node ignores; no .next/, dist/, .env*, *.db
├── .idea/              # JetBrains project files (ignored)
├── README.md           # stakeholder input
├── node_modules/       # typescript only
├── package-lock.json   # UNTRACKED; typescript 5.9.3 only
├── package.json        # name agentclinic; scripts: build = tsc
├── prompts.md          # course prompts
├── specs/              # constitution + this spec (untracked)
├── src/
│   └── index.ts        # console.log('Happy developing ✨')
└── tsconfig.json       # target es2016, module commonjs, strict
```

The app **cannot serve a web page**, has **no tests**, **no linter**, **no formatter**, and its build (`tsc`) produces CommonJS for an ES2016 target. That setup is unsuited to a React Server Components app.

---

## 3. Target state (after this spec)

```
agentic-flows/
├── .gitignore              # + .next/, out/, dist/, coverage/, .env*, data/*.db, *.tsbuildinfo, next-env.d.ts
├── .nvmrc                  # 24
├── .prettierrc.json        # Prettier config (+ tailwind plugin)
├── .prettierignore
├── eslint.config.mjs       # flat config: next core-web-vitals + typescript + prettier
├── next.config.ts          # poweredByHeader: false, baseline security headers
├── package.json            # Next/React/Tailwind deps, full scripts, engines
├── package-lock.json       # TRACKED
├── postcss.config.mjs      # @tailwindcss/postcss
├── tsconfig.json           # Next-generated: bundler resolution, @/* alias, strict
├── vitest.config.mts       # jsdom, react plugin, tsconfig paths, setup file
├── vitest.setup.ts         # jest-dom matchers + RTL cleanup
├── public/                 # (empty or favicon only; demo SVGs removed)
└── src/
    └── app/
        ├── globals.css     # @import "tailwindcss"; minimal base
        ├── layout.tsx      # RootLayout: <html lang="en">, metadata
        ├── page.tsx        # Home: <main><h1>AgentClinic</h1></main>
        └── page.test.tsx   # smoke test
```

---

## 4. Impact analysis

### 4.1 Summary

| Area | Impact | Risk | Why |
|---|---|---|---|
| Build and runtime toolchain | **High** | Medium | Replaces `tsc`/CommonJS with the Next.js compiler (Turbopack). Every later phase depends on it. |
| Dependencies and lockfile | **High** | High (security) | Brings in about 300 packages that run on the server. One of them, the RSC runtime, had several critical RCEs in 2025–2026. |
| TypeScript config | Medium | Low | Rewritten, not edited. Strict mode stays on. |
| App source (`src/`) | Medium | Low | `src/index.ts` is deleted; the App Router tree is created. |
| Quality tooling (lint, format, test) | Medium | Low | New. Sets up the checks every later phase must pass. |
| Git hygiene (`.gitignore`, lockfile) | Medium | Medium | Stops build output, `.env` secrets and database files from being committed. |
| Security headers (`next.config.ts`) | Low | Low | Cheap hardening now; a full CSP comes later. |
| Docs (`specs/`, `README.md`) | Low | None | The root `README.md` stays as stakeholder input; no changes needed. |

### 4.2 Who depends on this

Every roadmap phase from 1 to 11. In particular:
- Phases 1–5 and 7–9 need the App Router, Tailwind and the `@/*` import alias.
- Phase 2 needs Vitest.
- Phase 6 needs a `.gitignore` entry for `data/*.db`, and a Node version that better-sqlite3 has prebuilt binaries for (another reason to pin LTS in `.nvmrc`).
- Phase 11 adds Playwright on top of the scripts defined here, and replaces the baseline headers with a full CSP.

---

## 5. Component-by-component changes

Each entry names the file or component, what it does **now**, and what it will do **after** this spec.

### 5.1 `package.json` (project manifest)
- **Now:** Name `agentclinic`, version `1.0.0`, `main: dist/index.js`, one script (`build: tsc`), and one dev dependency (`typescript ^5.5.3`).
- **After:** The same name and `private: true`. **`main` is removed**, because an app has no library entry point. It gains:
  - `dependencies`: `next` (≥ 16.3.6), `react`, `react-dom` (patched 19.x).
  - `devDependencies`: `typescript`, `@types/node`, `@types/react`, `@types/react-dom`, `tailwindcss`, `@tailwindcss/postcss`, `eslint`, `eslint-config-next`, `eslint-config-prettier`, `prettier`, `prettier-plugin-tailwindcss`, `vitest`, `@vitejs/plugin-react`, `vite-tsconfig-paths`, `jsdom`, `@testing-library/react`, `@testing-library/dom`, `@testing-library/jest-dom`.
  - `scripts`: `dev` (`next dev`), `build` (`next build`), `start` (`next start`), `lint` (`eslint .`), `format` (`prettier --write .`), `format:check` (`prettier --check .`), `test` (`vitest run`), `test:watch` (`vitest`).
  - `engines`: `{ "node": ">=20.9" }`.

### 5.2 `package-lock.json` (dependency lockfile)
- **Now:** Untracked; locks TypeScript 5.9.3 only.
- **After:** Regenerated by `npm install`, **committed**, and the only source of truth for installs (`npm ci` in CI). It is what makes builds repeatable and supply-chain review possible.

### 5.3 `tsconfig.json` (TypeScript compiler config)
- **Now:** `target: es2016`, `module: commonjs`, `strict: true`, `outDir: dist`, `include: ["src"]`. It compiles to CommonJS JavaScript on disk.
- **After:** Next-generated config: `target: ES2017`, `lib: [dom, dom.iterable, esnext]`, `module: esnext`, `moduleResolution: bundler`, `jsx: react-jsx`, `noEmit: true`, `incremental: true`, `isolatedModules: true`, `resolveJsonModule: true`, `plugins: [{ name: "next" }]`, `paths: { "@/*": ["./src/*"] }`, and `strict: true`, which **must stay on**. TypeScript no longer emits anything; Next compiles the code and `tsc` only type-checks.

### 5.4 `src/index.ts` (placeholder entry)
- **Now:** Logs `Happy developing ✨` when run with Node.
- **After:** **Deleted.** An App Router app has no single entry file; routes live under `src/app/`.

### 5.5 `src/app/layout.tsx`: component `RootLayout` (new)
- **Now:** Does not exist.
- **After:** A Server Component that renders `<html lang="en">` and `<body>` around `children`, imports `./globals.css`, and exports `metadata` with `title: "AgentClinic"` and a one-line `description`. Font setup from the template may stay if it's `next/font` (self-hosted, no runtime request to Google), but branding is Phase 1's job. Every page is wrapped in this layout.

### 5.6 `src/app/page.tsx`: component `Home` (new)
- **Now:** Does not exist.
- **After:** A synchronous Server Component (the default export) that renders `<main>` with exactly one `<h1>AgentClinic</h1>`. It has no client JavaScript, no data fetching and no images. It is kept synchronous on purpose, because Vitest can't render `async` Server Components.

### 5.7 `src/app/globals.css` (global stylesheet, new)
- **Now:** Does not exist.
- **After:** `@import "tailwindcss";` plus, at most, a minimal base (for example, a readable default font stack). The template's demo CSS variables and dark-mode demo styles are removed or cut to the bare minimum.

### 5.8 `src/app/page.test.tsx`: smoke test for `Home` (new)
- **Now:** Does not exist.
- **After:** A Vitest + React Testing Library test that renders `<Home />` and asserts `screen.getByRole('heading', { level: 1, name: 'AgentClinic' })` is in the document. It is the first test in the repo and proves the whole test toolchain works (JSX transform, jsdom, `@/` alias, jest-dom matchers).

### 5.9 `vitest.config.mts` and `vitest.setup.ts` (test runner config, new)
- **Now:** Do not exist.
- **After:** The config uses the `@vitejs/plugin-react` and `vite-tsconfig-paths` plugins, sets `test.environment: 'jsdom'`, sets `setupFiles: ['./vitest.setup.ts']`, and includes `src/**/*.test.{ts,tsx}`. The setup file imports `@testing-library/jest-dom/vitest` and registers `afterEach(cleanup)`. RTL only cleans up automatically when Vitest's `globals: true` is set, and we keep globals off so imports stay explicit.

### 5.10 `eslint.config.mjs` (linter config, new)
- **Now:** No linter.
- **After:** A flat config that spreads `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`, then `eslint-config-prettier` **last**, so it switches off stylistic rules that Prettier owns. It ignores `.next/`, `out/`, `coverage/`, `next-env.d.ts` and `node_modules/`.

### 5.11 `.prettierrc.json` and `.prettierignore` (formatter config, new)
- **Now:** No formatter.
- **After:** A small config (for example `{ "singleQuote": true, "semi": false, "plugins": ["prettier-plugin-tailwindcss"] }`, matching the style of the existing `src/index.ts`). The ignore file lists build output, the lockfile, coverage and `.idea/`.

### 5.12 `postcss.config.mjs` (CSS pipeline, new)
- **Now:** Does not exist.
- **After:** Registers `@tailwindcss/postcss`. It is generated by `create-next-app` and left as generated.

### 5.13 `next.config.ts` (framework config, new)
- **Now:** Does not exist.
- **After:** A typed `NextConfig` with `poweredByHeader: false` (stops the `X-Powered-By: Next.js` header, which advertises the framework to attackers), and an async `headers()` function that applies baseline security headers to every route (`/:path*`):
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `X-Frame-Options: DENY`
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()`

  A full Content-Security-Policy is deliberately **deferred to Phase 11**, when the real scripts and styles are known.

### 5.14 `.gitignore` (git ignore rules)
- **Now:** Ignores `.idea`, `/tmp`, `/out-tsc`, `/node_modules`, npm and yarn logs, `.pnp`, and `.vscode/*`. It does **not** ignore `.next/`, `dist/`, `.env*`, `coverage/`, `*.tsbuildinfo`, `next-env.d.ts` or database files.
- **After:** Keeps the existing entries and adds `/.next/`, `/out/`, `/dist/`, `/coverage/`, `*.tsbuildinfo`, `next-env.d.ts`, `.env*` with `!.env.example` (so secrets never get committed but an example file can be), `/data/*.db*` (for SQLite in Phase 6, including `-wal` and `-shm` files), and `.DS_Store`.

### 5.15 `.nvmrc` (Node version pin, new)
- **Now:** Does not exist.
- **After:** Contains `24` (Active LTS). This documents the supported runtime and matters later for better-sqlite3's prebuilt binaries. The local Node 26 still works because it satisfies `engines`.

### 5.16 `public/` (static assets, new)
- **Now:** Does not exist.
- **After:** Created by the template. Delete the demo SVGs (`next.svg`, `vercel.svg`, `file.svg`, `globe.svg`, `window.svg`); keep only `favicon.ico` if present (it may live in `src/app/`).

### 5.17 Unchanged
- `README.md` (stakeholder input), `prompts.md`, `specs/mission.md`, `specs/tech-stack.md`, `specs/roadmap.md` and `.idea/`.

---

## 6. Assumptions and open questions

- **Assumption:** npm is the package manager, as the existing lockfile implies.
- **Assumption:** We don't need a Vercel-specific deploy setup yet.
- **Open:** Whether to keep the template's `next/font` (Geist) or switch fonts. It doesn't matter here and will be decided in Phase 1.
