# Validation: Spec 00, Next.js Scaffold

This is the final check for this spec. It confirms that (1) everything in the roadmap phase was delivered, (2) QA passed and (3) the security review passed. If anything fails, it **plans and triggers the fixes** before the spec can be closed.

**Validation agent profile:** A tech lead or reviewer with the combined view of all three: can read the code, rerun the QA and security checks, and prioritize the fixes.

---

## 1. Procedure

1. Start from a clean checkout of `phase-0-scaffold`: `git status` must be clean. Then run `rm -rf node_modules .next && npm ci`.
2. Fill in §2 (scope), §3 (QA) and §4 (security) with **evidence**, meaning a command's output or a note of what you saw, not just a tick.
3. If every gate passes, go to §6 and close the spec.
4. If any gate fails, go to §5 (the fix loop).

---

## 2. Roadmap scope check

Source: [roadmap.md › Phase 0](../roadmap.md#phase-0-scaffold) and [README.md](README.md).

| # | Requirement | Evidence | Status |
|---|---|---|---|
| S1 | The placeholder `src/index.ts` is replaced by a Next.js App Router app | | ☐ |
| S2 | TypeScript strict, Tailwind CSS set up | | ☐ |
| S3 | ESLint set up (`npm run lint`) | | ☐ |
| S4 | Prettier set up (`npm run format:check`) | | ☐ |
| S5 | Vitest set up with a home page smoke test (`npm test`) | | ☐ |
| S6 | `.gitignore` covers `.next/`, `dist/`, `coverage/`, `.env*`, `data/*.db*` | | ☐ |
| S7 | **Done when:** `npm run dev` serves a page | | ☐ |
| S8 | **Done when:** `npm test` passes | | ☐ |
| S9 | Home page shows only a bare "AgentClinic" heading (no Phase 1 work has leaked in) | | ☐ |
| S10 | Nothing from the "Out of scope" list was built | | ☐ |

## 3. Quality assurance gate

Source: [quality_assurance.md](quality_assurance.md).

| Section | Result (pass / fail / count) | Notes |
|---|---|---|
| A1 Automated checks | | |
| A2 Code review checklist | | |
| A3 Test quality (mutation and alias checks) | | |
| B1 Common flows | | |
| B2 Error flows | | |
| B3 Exceptional and boundary flows | | |
| B4 Accessibility | | |

**QA gate:** ☐ Pass ☐ Fail

## 4. Security gate

Source: [security_assurance.md](security_assurance.md).

| Check | Result | Notes |
|---|---|---|
| §1 Advisory research refreshed (date: ____) | | |
| `next` version (must be ≥ 16.3.6) | | |
| `react` / `react-dom` versions (patched, identical) | | |
| `npm audit --omit=dev` (0 high / 0 critical) | | |
| §3.1 Supply chain | | |
| §3.2 Misconfiguration and headers | | |
| §3.3 Secrets | | |
| §3.4 Injection and XSS | | |
| §3.5 Integrity | | |

### Security findings

| ID | Severity | Reference | Location | Description | Recommendation | Maps to change | Status |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

**Security gate:** ☐ Pass ☐ Fail

---

## 5. Fix loop (run this when any gate fails)

1. **Collect** every failure from §2–§4 into the fix plan table below.
2. **Prioritize** each item with these rules, in this order:
   1. **Security Critical/High**: always first; they block everything.
   2. **Blocks the spec goal**: any failed "Done when" item (S7, S8) or a broken build, lint or test.
   3. **Scope gaps**: any other S-item that's missing.
   4. **QA failures**, by user impact: error flows, then common flows, then boundary flows.
   5. **Security Medium/Low**, and code-quality nits.
3. **Map** each item to the change in [plan.md](plan.md) that **owns** the affected file (C1…C8). If none fits, add a new change **C9+** to `plan.md` with the same structure (impact, parallel flag, depends on, unblocks, subtree, owns, agent profile, tasks, things to watch out for, verify step), then add it to the dependency tree and the waves table.
4. **Execute**: hand each item to an agent with the matching expertise, following that change's instructions and the parallel rules in plan.md (the agent takes the whole subtree, edits only the files it owns, and only C2 installs packages). Fixes that touch different owners can run in parallel.
5. **Re-validate**: rerun **only** the gates that failed, plus A1 (automated checks) as a regression guard. Update this file.
6. **Repeat** until every gate passes. If an item can't be fixed within this phase, record it as an accepted risk (with its severity, why, the owner, and the phase where it will be fixed) and move it to the roadmap.

### Fix plan

| Priority | Source (S/QA/SEC id) | Problem | Fix | Change | Agent expertise | Status |
|---|---|---|---|---|---|---|
| | | | | | | |

### Accepted risks

| ID | Severity | Why | Owner | Fix in phase |
|---|---|---|---|---|
| | | | | |

---

## 6. Sign-off

- [ ] All of §2 (scope) passes
- [ ] QA gate passes
- [ ] Security gate passes
- [ ] The fix plan is empty, or only has accepted risks
- [ ] `specs/roadmap.md` Phase 0 is marked done
- [ ] The branch `phase-0-scaffold` is ready to merge into `main`

| Validated by | Date | Commit SHA |
|---|---|---|
| | | |
