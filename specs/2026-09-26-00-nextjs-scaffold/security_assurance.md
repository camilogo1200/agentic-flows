# Security Assurance: Spec 00, Next.js Scaffold

This file tells the security reviewer what to research, check and report for this spec. Scope: the new Next.js / React / Tailwind / tooling platform, its dependencies, its configuration and the repository's hygiene. Record results in [validation.md](validation.md).

**Security agent profile:** An application security engineer who knows Node.js supply-chain risk, React Server Components and Next.js internals, the OWASP Top 10 (2025), and HTTP security headers.

---

## 1. Research step (do this first, every time)

Advisories for this stack come out **monthly**. The list in §2 was correct on 2026-09-26, but the reviewer **must refresh it** before signing off:

1. Read the Next.js security releases: `https://nextjs.org/blog` (look for "Security Release") and `https://github.com/vercel/next.js/security/advisories`.
2. Read the React advisories: `https://github.com/facebook/react/security/advisories` and `https://react.dev/blog`.
3. Search the GitHub Advisory Database for every production dependency: `https://github.com/advisories?query=<pkg>`.
4. Run `npm audit` and `npm audit --omit=dev`.
5. Compare the installed versions (`npm ls next react react-dom`) with the "patched in" versions of every advisory found.

Add every **new** advisory you find to the table in §2.

---

## 2. Known vulnerabilities that apply to this stack

| ID | Component | Severity | Summary | Fixed in | Why it matters here |
|---|---|---|---|---|---|
| **CVE-2026-94545** | Next.js | Critical | Unauthenticated RCE through vulnerable bundled dependencies (emergency release, 2026-09-22) | **next 16.3.6** | It's the latest release; we **must** be at 16.3.6 or newer |
| CVE-2026-75604 | Next.js | Critical | Unauthenticated RCE when the Pages Router and App Router are mixed without Cache Components, on a Windows filesystem | 16.3.3 / 15.5.24 | We use the App Router only, but pin ≥ 16.3.3 anyway |
| CVE-2026-64642 | Next.js | High | Middleware/proxy bypass with Turbopack when `i18n.locales` has a single entry | 16.2.11 | Turbopack is our default; relevant once `proxy.ts` handles auth (Phase 10) |
| CVE-2026-64645 | Next.js | High | SSRF or open redirect when a `rewrites()`/`redirects()` destination host comes from the request | 16.2.11 | Never build redirect hosts from user input |
| CVE-2026-64649 | Next.js | High | SSRF when a Server Action forwards or redirects to an attacker-chosen host | 16.2.11 | Server Actions are our mutation model (Phase 7+) |
| May 2026 release (13 advisories, incl. CVE-2026-23870) | Next.js / React RSC | High–Critical | DoS, middleware/proxy bypass, SSRF, cache poisoning, XSS; an upstream RSC flaw | May 2026 patches | Covered by being on ≥ 16.3.6 |
| **CVE-2025-55182** ("React2Shell") / CVE-2025-66478 | React Server Components / Next.js | Critical (CVSS 10.0) | Pre-auth RCE through prototype pollution in the RSC "Flight" deserializer | react 19.0.1 / 19.1.2 / 19.2.1; next 16.0.7 | We use RSC; React must be beyond the vulnerable 19.0–19.2.0 range |
| CVE-2025-29927 | Next.js | Critical | Middleware auth bypass through the `x-middleware-subrequest` header | 15.2.3 | Historical lesson: **never rely only on middleware/proxy for authorization** |

**Required outcome:** `next` ≥ **16.3.6**, `react` and `react-dom` on the same patched 19.x version, and `npm audit --omit=dev` showing **0 high and 0 critical**.

---

## 3. Checks to run

### 3.1 Dependencies and supply chain (OWASP A03:2025, Software Supply Chain Failures)
- [ ] `npm ls next react react-dom` versions meet §2.
- [ ] `npm audit --omit=dev` shows 0 high and 0 critical. Dev-only findings are written down along with a risk decision.
- [ ] `package-lock.json` is committed, and `npm ci` reproduces the install.
- [ ] Every direct dependency matches [context.md §5.1](context.md#51-packagejson-project-manifest) exactly, with no typosquats (check spelling and publisher on npmjs.com).
- [ ] Review install scripts: `npm query ':attr(scripts, [postinstall])'` and `npm query ':attr(scripts, [install])'`. Every entry is expected, such as `sharp` or `@tailwindcss/oxide` native binaries.
- [ ] Every `resolved` URL in the lockfile points to `https://registry.npmjs.org/`.

### 3.2 Security misconfiguration (OWASP A02:2025)
- [ ] `curl -sI http://localhost:3000` on a **production** build (`npm start`) shows **no** `X-Powered-By`.
- [ ] These headers are present: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`, `Permissions-Policy`.
- [ ] A 404 response doesn't leak stack traces, file paths or versions.
- [ ] `next.config.ts` has no `images.remotePatterns` wildcards, no `rewrites()`/`redirects()` built from request data, and no `allowedDevOrigins`.
- [ ] Production source maps are **not** enabled (`productionBrowserSourceMaps` is absent or false).
- [ ] The dev server is not exposed on public interfaces (`-H 0.0.0.0` is not used in scripts).

### 3.3 Secrets and data exposure (OWASP A04:2025, Cryptographic Failures, and general hygiene)
- [ ] `.gitignore` covers `.env*` (except `.env.example`) and `/data/*.db*`.
- [ ] `git log -p` and the working tree contain no API keys, tokens or `.env` files (use `git grep -nE '(api[_-]?key|secret|token|password)\s*[:=]'` or `gitleaks detect` if it's available).
- [ ] No `NEXT_PUBLIC_*` variables exist yet. Remind future phases that anything with that prefix **ships to the browser**.

### 3.4 Injection and XSS (OWASP A05:2025)
- [ ] There is no `dangerouslySetInnerHTML`, `eval`, `new Function` or `innerHTML` in `src/`.
- [ ] Metadata and page content are static strings with no reflected request data.

### 3.5 Integrity and CI (OWASP A08:2025)
- [ ] Commits come from the expected author; lockfile changes appear only in C1/C2 commits.

---

## 4. Practices to avoid (now and in future phases)

| Avoid | Why | Do instead |
|---|---|---|
| Running an unpatched `next`/`react` "for now" | RSC RCEs are exploitable before login, with one HTTP request | Always ship the latest patched minor; subscribe to Next.js security releases |
| Using `proxy.ts` (middleware) as the **only** authorization layer | CVE-2025-29927 and CVE-2026-64642 both bypassed it | Also check authorization in Server Actions, route handlers and data access (Phase 10) |
| Building redirect or rewrite hosts, or `fetch` URLs, from user input | SSRF / open redirect (CVE-2026-64645, CVE-2026-64649) | Allow-list the hosts |
| Trusting Server Action arguments | Server Actions are public HTTP endpoints | Validate with Zod and authorize inside every action (Phase 7+) |
| `npm audit fix --force` | Can silently apply breaking major upgrades | Upgrade deliberately and re-test |
| Adding a CSP with `'unsafe-inline'` scripts | Makes the CSP pointless against XSS | Use a nonce-based CSP (Phase 11) |
| Committing `.env` or `*.db` files | Leaks secrets or user data | Keep them gitignored; commit `.env.example` only |
| `dangerouslySetInnerHTML` for user content | Stored XSS | Let React escape the output |
| Putting secrets in `NEXT_PUBLIC_*` variables | They get bundled into client JavaScript | Keep secrets in server-only env vars; use `import 'server-only'` in modules that use them |

---

## 5. Report format

For each finding, add a row to the **Security findings** table in [validation.md](validation.md):

| Field | Content |
|---|---|
| ID | `SEC-00-<n>` |
| Severity | Critical / High / Medium / Low / Info |
| Reference | CVE / GHSA / OWASP category |
| Location | File and line, or package@version |
| Description | What is wrong and how it could be exploited |
| Recommendation | The concrete fix |
| Maps to change | C1…C8 (the change that owns the file), or "new change" |

**Exit criteria:** no open Critical or High findings. Medium findings each have either a fix or an accepted-risk note signed off in `validation.md`.
