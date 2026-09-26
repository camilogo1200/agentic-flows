# Custom SDD Flow: Spec-Driven Development with AI Coding Agents

> **What this document is:** the full, reusable description of the spec-driven development (SDD) flow we designed while building **AgentClinic**. It explains the idea, the phases, the files, the roles, the rules and the reasons behind them, in enough detail that a person or an AI agent can **rebuild the flow from scratch in a new project**. It ends with research-backed **improvements** to adopt in a future session.
>
> **Status:** v1, 2026-09-26. Reference example: [`specs/2026-09-26-00-nextjs-scaffold/`](specs/2026-09-26-00-nextjs-scaffold/).

---

## Table of contents

1. [The main idea](#1-the-main-idea)
2. [Principles](#2-principles)
3. [Roles](#3-roles)
4. [Repository organization](#4-repository-organization)
5. [The lifecycle, phase by phase](#5-the-lifecycle-phase-by-phase)
6. [The constitution files](#6-the-constitution-files)
7. [The feature spec folder and its six files](#7-the-feature-spec-folder-and-its-six-files)
8. [The parallel execution model](#8-the-parallel-execution-model)
9. [Quality, security and validation gates](#9-quality-security-and-validation-gates)
10. [Conventions and constraints checklist](#10-conventions-and-constraints-checklist)
11. [Prompt catalog: how to replay this flow](#11-prompt-catalog-how-to-replay-this-flow)
12. [Lessons learned while building the flow](#12-lessons-learned-while-building-the-flow)
13. [Improvements to the current flow](#13-improvements-to-the-current-flow)
14. [Sources](#14-sources)

---

## 1. The main idea

AI coding agents are very good at writing code and bad at guessing what you meant. This flow moves the human's effort **upstream**, into written, reviewable specifications, and makes the agents' work **downstream** predictable, parallel and checkable.

The flow has three layers:

```
┌────────────────────────────────────────────────────────────────────┐
│ 1. CONSTITUTION (once per project, amended rarely)                 │
│    specs/mission.md · specs/tech-stack.md · specs/roadmap.md       │
│    "Why we build, what we build it with, in what order"            │
├────────────────────────────────────────────────────────────────────┤
│ 2. FEATURE SPEC (once per roadmap phase)                           │
│    specs/<date>-<NN>-<name>/                                       │
│      README · context · plan · quality_assurance ·                 │
│      security_assurance · validation                               │
│    "Exactly what changes, who does it, how we know it's right"     │
├────────────────────────────────────────────────────────────────────┤
│ 3. EXECUTION (agents)                                              │
│    One git branch per phase · a dependency tree of changes ·       │
│    parallel subagents per subtree · QA → security → validation     │
│    gates · a fix loop until everything is green                    │
└────────────────────────────────────────────────────────────────────┘
```

Two ideas make this flow different from a plain "write a spec, then code" approach:

1. **Every spec carries its own quality, security and validation plan.** "Done" isn't "the code compiles". It's "the roadmap scope is met, QA passed, security passed, and validation signed off", and the fix loop is spelled out ahead of time.
2. **Every plan is a dependency tree with file ownership.** That makes it safe to hand whole subtrees to parallel subagents without orphaned tasks or file conflicts.

---

## 2. Principles

| # | Principle | What it means in practice |
|---|---|---|
| P1 | **Specs before code** | No implementation starts without a feature spec folder that the human has reviewed. |
| P2 | **Ask before writing** | Decisions that belong to the human (tone, stack, scope, granularity, format) are gathered with grouped `AskUserQuestion` calls **before** anything is written to disk. |
| P3 | **Small phases** | The roadmap is split into tiny, shippable phases, each doable in one short session, each leaving the app working and green. |
| P4 | **One branch per phase** | Each roadmap phase is developed on its own branch (`phase-<N>-<slug>`). |
| P5 | **Research is current** | Security and version facts are researched on the web **at spec time** and **re-checked at validation time**, because advisories come out monthly. |
| P6 | **Impact-ordered plans** | Changes are ordered from highest to lowest impact, and each one names the agent expertise it needs. |
| P7 | **Trees, not lists** | Changes form a dependency tree. An agent that takes a node also takes its whole subtree, so no task is left without an owner. |
| P8 | **Single ownership** | Every file has exactly one owning change, and changes that run in parallel never share a file. |
| P9 | **Shared resources are serialized** | Package installs, builds, dev servers and repo-wide formatting happen in exactly one designated change (the trunk or the join). |
| P10 | **Gates, not vibes** | QA, security and validation are explicit documents with pass/fail criteria and evidence columns. |
| P11 | **Fix loop by impact** | Failures are prioritized (security, then goal-blocking, then scope, then QA, then minor issues), routed to the owning change, and re-validated. |
| P12 | **Stay in scope** | Anything outside the spec goes into `validation.md` as a note or an accepted risk, never silently into the code. |
| P13 | **Playful product, serious engineering** | (Project-specific) The humor lives in the content, never in the quality. |

---

## 3. Roles

| Role | Who | Responsibilities |
|---|---|---|
| **Stakeholders** | Humans (e.g. Mary in engineering, Susan in product, Steve in marketing) | Provide the raw input in the root `README.md`. |
| **Human lead** | The developer driving the session | Answers the `AskUserQuestion` prompts, approves specs, decides on scope and accepted risks, approves commits and merges. |
| **Orchestrator** | The main agent session | Reads input, writes the constitution and specs, creates branches, runs trunk and join changes, spawns subagents, runs gates, keeps memory. |
| **Subagents** | Parallel agents spawned by the orchestrator | Each takes **one subtree** of the plan, edits only the files it owns, runs its verify steps, and reports back. |
| **QA agent** | A subagent with a fresh context (recommended) | Runs `quality_assurance.md` and records evidence in `validation.md`. |
| **Security agent** | A subagent with a fresh context (recommended) | Refreshes the advisory research, runs `security_assurance.md`, and files `SEC-<NN>-<n>` findings. |
| **Validator** | The orchestrator or a tech-lead subagent | Fills in `validation.md`, runs the fix loop, and signs off. |

Each change in `plan.md` defines an **agent profile**: the specialization and expertise the implementing agent needs, for example "a senior Node/Next.js engineer who is aware of supply-chain risk" or "an engineer who knows HTTP security headers". Use it as the system prompt or description when spawning that subagent.

---

## 4. Repository organization

```
<project-root>/
├── README.md                     # Stakeholder input (never overwritten by tooling)
├── custom-sdd-flow.md            # THIS document: how we work
├── prompts.md                    # (optional) prompt log / course prompts
├── specs/
│   ├── mission.md                # Constitution: why and for whom
│   ├── tech-stack.md             # Constitution: with what and how
│   ├── roadmap.md                # Constitution: in what order (tiny phases)
│   ├── 2026-09-26-00-nextjs-scaffold/    # Feature spec for roadmap phase 0
│   │   ├── README.md
│   │   ├── context.md
│   │   ├── plan.md
│   │   ├── quality_assurance.md
│   │   ├── security_assurance.md
│   │   └── validation.md
│   └── <YYYY-MM-DD>-<NN>-<slug>/         # One folder per later phase…
└── src/ …                        # The application
```

### Naming rules

| Item | Format | Example |
|---|---|---|
| Spec folder | `<YYYY-MM-DD>-<NN>-<meaningful-kebab-name>` | `2026-09-26-00-nextjs-scaffold` |
| `<YYYY-MM-DD>` | The date the spec was created | `2026-09-26` |
| `<NN>` | Two-digit spec number, **equal to the roadmap phase number** | `00`, `07` |
| `<slug>` | What the spec achieves, not just "phase-N" | `nextjs-scaffold`, `book-appointment` |
| Branch | `phase-<N>-<slug>` | `phase-0-scaffold` |
| Change IDs | `C1…Cn` inside a spec; tasks `C<n>.<m>` | `C4.2` |
| Security findings | `SEC-<NN>-<n>` | `SEC-00-3` |
| Scope items | `S<n>` in `validation.md` | `S7` |

Links from inside a spec folder to the constitution files use `../` (for example `../roadmap.md#phase-0-scaffold`).

---

## 5. The lifecycle, phase by phase

```
 ┌──────────┐   ┌──────────────┐   ┌────────────┐   ┌──────────┐   ┌──────────────┐
 │ A Intake │──▶│ B Constitution│──▶│ C Pick     │──▶│ D Clarify│──▶│ E Author spec│
 └──────────┘   └──────────────┘   │ phase +    │   │ (Ask)    │   │ (6 files)    │
                        ▲          │ branch     │   └──────────┘   └──────┬───────┘
                        │          └────────────┘                         │
                        │ amend                                           ▼
 ┌──────────┐   ┌──────────────┐   ┌────────────┐   ┌──────────┐   ┌──────────────┐
 │ J Close  │◀──│ I Validate + │◀──│ H Security │◀──│ G QA     │◀──│ F Execute    │
 │ & merge  │   │ fix loop ↺   │   │ review     │   │          │   │ (waves)      │
 └──────────┘   └──────────────┘   └────────────┘   └──────────┘   └──────────────┘
```

### Phase A: Intake
- **Input:** the root `README.md` with stakeholder notes.
- **Agent does:** reads the repo (`git ls-files`, config files, source), summarizes what each stakeholder wants and what that means for the software, lists the current state of the code and the open questions (framework, persistence, auth, scheduling rules, audience).
- **Agent must not:** write files or make decisions. Intake is read-only.
- **Output:** a chat summary: a stakeholder table, the current repo state, and open questions.

### Phase B: Constitution
- **Trigger:** "Create a constitution in a specs directory: mission, tech-stack, roadmap."
- **Mandatory:** **one grouped `AskUserQuestion` call** with one question per constitution file (tone of the mission, choice of stack, size of roadmap phases), each with a recommended option first, **before** writing to disk.
- **Output:** `specs/mission.md`, `specs/tech-stack.md`, `specs/roadmap.md` (see [§6](#6-the-constitution-files)).
- **Amendments:** later prompts may amend the constitution ("add SQLite to the tech stack", "add a target audience to the mission"). When amending, also update every **dependent** place. For example, adding SQLite also updated roadmap Phase 6 so it no longer said "choose the database".

### Phase C: Pick the next phase and branch
- Read `roadmap.md` and find the first phase that isn't done.
- Create the branch `phase-<N>-<slug>` from `main`. Uncommitted specs carry over to the new branch.
- Tell the human which phase it is and quote its roadmap entry.

### Phase D: Clarify the feature
- **One grouped `AskUserQuestion` call** covering the decisions that are really open for this phase (for example: how to scaffold, what the first page shows, what the first test covers, the spec format). Recommended option first.
- Don't ask about things the constitution already decided or that have a clear conventional default.

### Phase E: Author the feature spec
- Create `specs/<date>-<NN>-<slug>/` and **all six files** (see [§7](#7-the-feature-spec-folder-and-its-six-files)).
- **Research first:** check current package versions (`npm view <pkg> version`) and search the web for current security advisories on the stack. Put the facts, with dates, into `context.md` and `security_assurance.md`.
- Build the **dependency tree and file ownership** in `plan.md` before writing the tasks, and fix any conflicts (for example, move all `npm install` steps into a single change).
- **Present the spec for review.** Implementation waits for the human's go-ahead.

### Phase F: Execute
- Follow the **waves** in `plan.md` ([§8](#8-the-parallel-execution-model)): the trunk runs in sequence, branches run in parallel subagents that each take a whole subtree, and the join/integration change comes last.
- Tick the checkboxes in `plan.md` as tasks finish; make one commit per change.

### Phase G: Quality assurance
- Run `quality_assurance.md`: automated checks from a **clean install**, the code-review checklist, test-quality checks (a mutation check), then manual flows (common, error, exceptional/boundary, accessibility).
- Record evidence in `validation.md` §3.

### Phase H: Security review
- **Refresh the advisory research** (the date is recorded in validation), then run the checks for supply chain, misconfiguration and headers, secrets, injection and XSS, and integrity.
- File findings as `SEC-<NN>-<n>` in `validation.md`.

### Phase I: Validate and run the fix loop
- Fill in the scope check (each roadmap item with evidence), the QA gate and the security gate.
- If anything fails, run the **fix loop** ([§9.4](#94-the-fix-loop)) until every gate is green or the item is a documented accepted risk.

### Phase J: Close
- Tick sign-off, mark the phase done in `roadmap.md`, set the spec README status to *Done*, merge the branch, and update memory with anything durable that was learned. Then go back to Phase C for the next phase.

---

## 6. The constitution files

### 6.1 `specs/mission.md`
**Purpose:** why the product exists and for whom. Every spec is checked against it.

Required sections:
- **Mission statement:** one bold sentence.
- **Narrative:** a short paragraph that sets the tone (for AgentClinic: "playful but real").
- **Who it serves:** user roles (for example, agents as patients, and staff).
- **Stakeholder needs:** a table mapping each stakeholder to their need.
- **Core concepts:** the domain glossary (Agent, Ailment, Therapy, Appointment).
- **Principles:** 4–6 numbered, testable principles.
- **Out of scope:** explicit exclusions.
- *(Optional, recommended)* **Target audience** of the project itself, for example course students learning SDD, or developers giving demos.

### 6.2 `specs/tech-stack.md`
**Purpose:** the technical decisions every agent must follow.

Required sections:
- **Core table:** concern / choice / notes (language, framework, UI, styling, mutations, validation, runtime, package manager).
- **Data table:** database, driver, schema/migrations tool, plus conventions (where data access lives, the test database strategy).
- **Quality table:** unit, end-to-end, lint and format tools.
- **Conventions:** folder layout, where types live, the data-access boundary, accessibility requirements, browser support.

### 6.3 `specs/roadmap.md`
**Purpose:** the order of implementation, in **tiny** phases.

Each phase has:
- `## Phase N: Title`
- 1–3 bullets of scope
- **Done when:** one observable, testable completion criterion

Rules: phases are numbered from 0; every phase leaves the app working; early phases put infrastructure and read-only views before persistence, writes, dashboards, auth, then polish.

---

## 7. The feature spec folder and its six files

Every spec folder contains **exactly** these six files, each with a distinct job:

| # | File | Answers | Main reader |
|---|---|---|---|
| 1 | `README.md` | *What* are we building and *why*? | Everyone |
| 2 | `context.md` | *Where* are we now, where are we going, *what is affected*? | Implementers, reviewers |
| 3 | `plan.md` | *How*, in what order, by whom, and what can run in parallel? | Orchestrator, subagents |
| 4 | `quality_assurance.md` | How do we know it *works*? | QA agent, tester |
| 5 | `security_assurance.md` | How do we know it's *safe*? | Security agent |
| 6 | `validation.md` | Is it *done*? If not, what's the fix plan? | Validator, human lead |

### 7.1 `README.md`: the goal
- A metadata table: spec #, date, branch, a roadmap link, **status** (Planned, In progress, Done).
- **Goal:** one paragraph.
- **What we're going to build:** bullets.
- **Why:** which stakeholder need or mission principle this serves.
- **Out of scope:** each item mapped to the roadmap phase that owns it.
- **Files in this spec:** a table linking to the other five.
- **Definition of done:** 3–5 measurable bullets, ending with "every item in validation.md is checked".

### 7.2 `context.md`: detailed description and impact analysis (verbose on purpose)
1. **Background:** mission and stack recap, plus **dated version facts** (a package/version/notes table), plus framework behaviors that affect this spec (for example "`next lint` removed in Next 16", "`create-next-app` refuses non-empty directories").
2. **Current state:** an annotated file tree **before** the change.
3. **Target state:** an annotated file tree **after** the change.
4. **Impact analysis:** a table (area, impact, risk, why) and "who depends on this" (which later phases rely on it).
5. **Component-by-component changes:** for **every** file, class or component, give its name, what it does **now**, and what it will do **after**, conceptually (for example "`RootLayout`: does not exist → Server Component that renders `<html lang="en">`…"). Include deleted and unchanged items.
6. **Assumptions and open questions.**

### 7.3 `plan.md`: changes, the dependency tree, and parallelization
(Previously named `changes.md`.)

- **Header:** explains the fields every change carries.
- **Dependency tree:** an ASCII tree showing the trunk, branches, leaves, independent roots and the join node.
- **Overview table:** #, change, impact, depends on, unblocks, parallel, subtree, expertise.
- **One section per change, ordered by impact, each with:**

  | Field | Meaning |
  |---|---|
  | **Impact** | High, Medium or Low, plus why |
  | **Parallel** | ✅ / ❌, and alongside which changes |
  | **Depends on** | Changes that must be done first |
  | **Unblocks** | Changes waiting on this one |
  | **Subtree** | This change plus all its descendants; **the agent takes the whole subtree** |
  | **Owns** | The files only this change may edit |
  | **Agent profile** | The specialization and expertise needed |
  | **Tasks** | Checkboxes `C<n>.<m>` with concrete commands and code snippets |
  | **Watch out for** | Pitfalls, traps and scope creep to avoid |
  | **Best practices** | (optional) practices to enforce |
  | **Verify** | A cheap check the agent runs itself, safe to run in parallel |

- **Best practices for every change:** strict typing, stay inside owned files, one commit per change, stay in scope.
- **Parallel execution analysis (always the last section):** the subagent rules, the waves table, a timeline diagram, the agent assignment table (agent, subtree, expertise, owned files), the **critical path**, and an honest "is parallel worth it?" verdict.

### 7.4 `quality_assurance.md`: QA instructions
- **QA agent profile.**
- **Part A: Code quality**
  - A1 automated checks from a **clean install** (`rm -rf node_modules .next && npm ci && lint && format:check && tsc --noEmit && test && build`), each with pass criteria.
  - A2 code review checklist (strictness, no leftovers, no unlisted dependencies, commit grouping).
  - A3 test quality: tests query by role; a **mutation check** (break the code, the test must fail, then revert); an alias or wiring check.
- **Part B: End-result testing** in modern browsers:
  - B1 **common flows** (the happy path)
  - B2 **error flows** (404, type errors, lint failures, port conflicts, missing build)
  - B3 **exceptional and boundary flows** (320px viewport, 200% zoom, JavaScript off, dark mode, keyboard-only, the lowest supported Node, odd `Accept` headers, very long URLs)
  - B4 accessibility (Lighthouse, heading structure)
- **Exit criteria:** everything passes; failures are logged in validation and routed to the owning change.

### 7.5 `security_assurance.md`: security instructions
- **Security agent profile.**
- **§1 Research step (every time):** official advisory feeds, the GitHub Advisory Database, `npm audit`, installed versions compared with patched versions.
- **§2 Known vulnerabilities table:** ID, component, severity, summary, fixed in, why it matters **here**. Record what the research found, with dates, and state the **required outcome** (minimum versions, audit thresholds).
- **§3 Checks,** mapped to **OWASP Top 10 (2025)** categories: supply chain, misconfiguration and headers, secrets, injection and XSS, integrity.
- **§4 Practices to avoid:** an avoid / why / do-instead table that looks ahead to later phases.
- **§5 Report format:** `SEC-<NN>-<n>`, severity, reference, location, description, recommendation, owning change.
- **Exit criteria:** no open Critical or High findings; every Medium is either fixed or an accepted risk.

### 7.6 `validation.md`: the final gate and the fix loop
- **Procedure:** start from a clean checkout and install; fill every table **with evidence**.
- **§2 Roadmap scope check:** each roadmap bullet and "Done when" as `S<n>` rows, plus "nothing out of scope was built".
- **§3 QA gate** and **§4 Security gate:** result tables and a findings table.
- **§5 Fix loop:** see [§9.4](#94-the-fix-loop); includes the **fix plan** table and the **accepted risks** table.
- **§6 Sign-off:** gates, an empty fix plan, roadmap updated, branch ready to merge; validator, date and commit SHA.

---

## 8. The parallel execution model

### 8.1 Building the tree
1. List every change and the files it touches.
2. **Resolve shared files first.** If two changes touch the same file, either give the file to one of them (and move the other change's edits into it) or make one change depend on the other. In spec 00:
   - All `npm install` steps and **all** `package.json` scripts moved into C2 (the trunk).
   - `.gitignore` belongs only to C6.
   - A **join change (C8)** was added to own builds, dev servers and repo-wide formatting.
3. Draw edges: "B depends on A" if B needs A's files or A's installed state.
4. Find the **trunk** (the sequential root chain), the **branches** (independent subtrees below the trunk), **independent roots** (things that depend on nothing) and the **join** (it depends on everything).

Spec 00's tree:
```
C1 Generate app ─▶ C2 Dependencies & scripts          [trunk]
                   ├─ C3 Home page ─▶ C4 Tests        [branch A]
                   ├─ C5 Lint/format config           [branch B]
                   └─ C7 Security headers             [branch C]
C6 .gitignore                                         [independent root]
C8 Integration                                        [join]
```

### 8.2 Rules for subagents
1. **Take the whole subtree.** Children are never handed to a different agent, so nothing is orphaned.
2. **Only edit the files you own.** If you need another owner's file, stop and report.
3. **Only the designated change installs packages** (parallel installs corrupt the lockfile and `node_modules`).
4. **No builds or dev servers in branches** (they share `.next/` and the port). Branches check their work with `tsc`, unit tests and lint only.
5. **No repo-wide formatting in branches.** Only the join change runs it.
6. **Report back:** change IDs completed, files touched, verify results, blockers.

### 8.3 Waves
| Wave | Runs |
|---|---|
| 0 | The trunk (sequential), plus any independent roots in parallel |
| 1 | All branches in parallel, one subagent per subtree |
| 2 | The join: integration, full checks, build, run |

The **critical path** (the longest chain) sets the minimum total time. Branches off the critical path have slack.

### 8.4 When to parallelize
Parallelize when branches are **substantial** and **independent** (for example the ailments, therapies and agents pages). For tiny phases, one agent working through the tree in order is fine; the tree still sets the order of work and commits. Guideline: 3–5 parallel agents; beyond that, reviewing the output becomes the bottleneck.

### 8.5 How to spawn (Claude Code)
- Use the **Agent** tool, one call per subtree, **all in a single message** so they run at the same time.
- Each prompt contains: the spec folder path, the subtree's change IDs, the **agent profile** as its role, the **Owns** list, the rules from §8.2, and the expected report format.
- Consider `isolation: "worktree"` for substantial branches (see [improvements](#13-improvements-to-the-current-flow)).

---

## 9. Quality, security and validation gates

### 9.1 Order
`Execute → C<join> integration → QA → Security → Validation`. QA and security can run **in parallel** (they are read-mostly), and validation joins them.

### 9.2 Evidence over ticks
Every gate row needs **evidence**: command output, a curl response, a screenshot note or a version string. A tick alone doesn't count.

### 9.3 Re-research
Security facts go stale quickly (spec 00 was written four days after a critical Next.js RCE fix). The security gate records the **date** its research was refreshed.

### 9.4 The fix loop
1. **Collect** every failed S, QA and SEC item into the fix plan.
2. **Prioritize:**
   1. Security Critical/High (blocks everything)
   2. Anything that blocks the spec goal ("Done when", a broken build, lint or tests)
   3. Scope gaps
   4. QA failures by user impact: error flows, then common flows, then boundary flows
   5. Security Medium/Low and minor issues
3. **Map** each item to the change that **owns** the affected file. If there is none, add change **C(n+1)** with the full field set, and insert it into the tree and the waves.
4. **Execute** with the matching agent expertise, following the parallel rules. Fixes for different owners can run in parallel.
5. **Re-validate** only the failed gates, plus the automated checks as a regression guard.
6. **Repeat** until everything is green, or record an **accepted risk** (severity, reason, owner, target phase) and push it to the roadmap.

---

## 10. Conventions and constraints checklist

**Process**
- [ ] Human decisions are gathered with **grouped** `AskUserQuestion` calls, recommended option first, **before** writing.
- [ ] One branch per roadmap phase; never implement on `main`.
- [ ] Commit or push only when the human asks; commits end with the agreed co-author line.
- [ ] Specs are written **before** code and reviewed by the human.
- [ ] Every spec folder has the six files, with the exact names.
- [ ] Constitution amendments update every dependent reference (roadmap phases, spec links).

**Content**
- [ ] Version and security facts carry dates and come from real research (`npm view`, web search).
- [ ] Every component in `context.md` has a now → after description.
- [ ] Every change in `plan.md` has impact, parallel, depends on, unblocks, subtree, owns, profile, tasks, watch out for, verify.
- [ ] `plan.md` ends with the parallel execution analysis.
- [ ] QA covers common, error, exceptional/boundary and accessibility flows.
- [ ] Security maps checks to OWASP 2025 and lists practices to avoid.
- [ ] Validation has scope, QA and security gates, a fix plan, accepted risks and sign-off.

**Engineering (AgentClinic stack)**
- [ ] TypeScript strict; no `any` or `@ts-ignore`.
- [ ] Next.js ≥ the latest patched release; React on a patched 19.x.
- [ ] No authorization in `proxy.ts` (middleware) **alone**; also check in Server Actions and data access.
- [ ] Server Action inputs validated with Zod.
- [ ] Secrets never in `NEXT_PUBLIC_*`; `.env*` and `*.db` gitignored.

**Agent memory**
- [ ] Durable workflow preferences (like this folder layout) are saved to the agent's memory so future sessions follow them automatically.

---

## 11. Prompt catalog: how to replay this flow

These are the prompts that built this flow, in order. Replaying them in a new project (with that project's stakeholder README) rebuilds the same structure.

| # | Prompt (summary) | Result |
|---|---|---|
| 1 | "We are writing AgentClinic… Look in the README.md for input from stakeholders." | Intake summary: stakeholder table, repo state, open questions. No files written. |
| 2 | "Create a 'constitution' in a specs directory: mission.md, tech-stack.md, roadmap.md (very small phases). You *must* use AskUserQuestion, grouped on these 3, before writing." | Three grouped questions (mission tone, stack, phase size), then the three files. |
| 3 | "In tech stack add that we use SQLite." | SQLite + better-sqlite3 + Drizzle added; roadmap Phase 6 updated to match. |
| 4 | "Find the next phase in roadmap.md, make a branch, and ask me about the feature spec." | Branch `phase-0-scaffold`; grouped questions (scaffold method, first page, first test, spec format). |
| 5 | "Every time, create a folder `<date>-<spec#>-<meaningful name>` and put the spec files in it." | The spec moved into `specs/2026-09-26-00-nextjs-scaffold/`; rule saved to memory. |
| 6 | "Every spec folder should contain: README, context, changes, quality_assurance, security_assurance, validation…" (with a detailed description of each) | The six-file structure, with web research on Next.js/React CVEs. |
| 7 | "Rename changes.md to plan.md; mark what can run in parallel; always build a dependency tree so an agent takes the whole tree; put the analysis at the end." | Tree, ownership, waves, critical path; shared-file conflicts resolved (C2 owns installs, C8 join added). |
| 8 | "Create custom-sdd-flow.md at the root describing the whole flow… research current trends and add 'improvements to the current flow'." | This document. |

Prompts in the course list that are not yet applied: *"Use server-side TypeScript and recommend a framework"* (effectively covered by the Next.js choice) and *"Add a target audience to the mission: course students… and developers giving conference demos"* (**pending**; add it to `mission.md`).

---

## 12. Lessons learned while building the flow

| Lesson | Where it showed up | Rule it produced |
|---|---|---|
| Scaffolding tools often refuse non-empty repos | `create-next-app` conflicts with `package.json`, `src/` and `README.md` | Generate in a scratch directory and merge by hand (C1) |
| Parallel `npm install` corrupts the lockfile | C2, C4 and C5 all installed packages in the first draft | A single change owns every install (C2) |
| Two changes editing one file conflict | `.gitignore` in C1 and C6; `package.json` scripts in C2, C4 and C5 | The **Owns** field; one owner per file |
| Builds and dev servers share state | `.next/` and port 3000 | Only the join change (C8) builds and serves |
| Repo-wide formatting rewrites other agents' files | `npm run format` in C5 | Only the join change formats |
| Security facts go stale within days | Next.js 16.3.6 fixed a critical RCE on 2026-09-22 | Research at spec time **and** at validation time, with dates |
| A roadmap line can hide real scope | "Scaffold" turned into 8 changes | `context.md` lists every component's before and after |
| Shell quoting in bulk `sed` edits is fragile | A stray `validation.md"''"` file was created | Prefer the Edit tool for exact multi-line or quoted replacements; check `ls` afterwards |
| Changing a decision ripples | SQLite changed tech-stack **and** roadmap | Amendments update every dependent reference |

---

## 13. Improvements to the current flow

This section compares our flow with current (2026) SDD and agentic-coding practice: GitHub Spec Kit, AWS Kiro, OpenSpec, Martin Fowler/Birgitta Böckeler's SDD levels, context engineering and Agent Skills, Claude Code subagents, worktrees and hooks, and recent research on agent verification loops. For each difference it gives a recommendation. **Nothing here is adopted yet**; refine and adopt in a future session.

### 13.1 How our flow compares with the main tools

| Aspect | Our flow | GitHub Spec Kit | AWS Kiro | OpenSpec |
|---|---|---|---|---|
| Project principles | `mission.md` + `tech-stack.md` + `roadmap.md` | `constitution.md` (non-negotiable principles), checked at each step | "Steering" files (product, tech, structure) | `project.md` context |
| Pipeline | intake → constitution → clarify → 6-file spec → execute → QA → security → validate | constitution → specify → **clarify** → plan → tasks → **analyze** → implement | requirements → design → tasks → execute | propose → apply → **archive** |
| Requirements format | Prose + "Definition of done" | User stories + acceptance scenarios | **EARS** (`WHEN … THE SYSTEM SHALL …`) | Requirements + scenarios in delta specs |
| Task structure | Dependency tree + ownership + waves | Ordered tasks with `[P]` parallel markers | Sequenced tasks with dependencies | Task checklist |
| Security / QA | **Dedicated files and gates** (our strength) | Via constitution principles | Tasks include tests and error handling | – |
| Spec lifetime | Written per phase; not updated afterwards | Per feature branch | Living, can be updated | **Deltas merged into living specs on archive** |
| Automation | Manual prompts | Slash commands + templates + scripts | Built into the IDE, hooks | CLI + slash commands |

**Our strengths to keep:** security and QA as first-class files, impact ordering, agent profiles per change, explicit file ownership and subtree assignment (more rigorous than Spec Kit's `[P]` markers), and an explicit fix loop.

### 13.2 Improvements, ordered by value

#### I-1 Make specs *living*: spec-anchored with a delta or archive step (**High**)
- **Trend:** Fowler/Böckeler describe three levels: spec-first, **spec-anchored** and spec-as-source. The consensus in 2026 is to aim for **spec-anchored**: specs stay in sync with the code, and code plus tests remain the enforcers. OpenSpec does this with **delta specs** (ADDED / MODIFIED / REMOVED) that are merged into living capability specs when the change is archived.
- **Gap:** our spec folders are written once and never updated. After ten phases there's no single current description of "how booking works"; you'd have to replay ten folders.
- **Recommendation:** add `specs/capabilities/<capability>.md` (for example `ailments.md`, `booking.md`) as the living truth. Each feature spec gets a **Spec delta** section (in `context.md` or a seventh file, `delta.md`) listing what it ADDS, MODIFIES or REMOVES. Phase J (Close) merges the delta into the capability files and marks the spec folder *Archived*.

#### I-2 Testable requirements with EARS and traceability IDs (**High**)
- **Trend:** Kiro and most 2026 guides write acceptance criteria in **EARS**: `WHEN <trigger> [WHILE <state>] THE SYSTEM SHALL <response>`. The criteria are unambiguous and map directly to tests.
- **Gap:** our README "Definition of done" is prose, and there's no ID chain from requirement to task to test to validation.
- **Recommendation:** add a `## Requirements` section to `README.md` with IDs `R<NN>-<n>` in EARS form. Every task in `plan.md` references the R-IDs it satisfies, every QA flow references R-IDs, and `validation.md` §2 becomes a **traceability matrix** (R-ID, tasks, tests, evidence). Validation then flags any requirement without a test and any task without a requirement.

#### I-3 Add a *clarify* pass and an *analyze* (consistency) pass (**High**)
- **Trend:** Spec Kit added `/clarify` (structured questions about ambiguities, with the answers written into the spec) and `/analyze` (a cross-artifact consistency check between spec, plan and tasks before implementing).
- **Gap:** we clarify before writing (Phase D) but never check the six files against each other. While writing spec 00 there were real inconsistencies: `.gitignore` edited in two changes, `npm install` in three, and the "C1…C7" references going stale after C8 was added.
- **Recommendation:** add **Phase E.5 "Analyze"**: a fresh-context subagent reads all six files and the constitution and reports orphan tasks, files without an owner or with two owners, requirements without tests, stale IDs and links, scope contradictions, and constitution violations. The spec can't move to Execute until this report is clean.

#### I-4 Writer/reviewer separation with fresh-context verifier agents (**High**)
- **Trend:** agents are biased toward the code they just wrote. The pattern in 2026 is **separate writer and reviewer**: a reviewer subagent with a fresh context sees only the diff and the criteria. Recent research (2026) shows long agent loops mistake stagnation for progress when they grade themselves, and recommends **externally grounded verification**, meaning deterministic checks first and an LLM judge second.
- **Gap:** our QA and security gates can be run by the same agent that implemented the change.
- **Recommendation:** require QA, security and validation to run in **fresh subagents** that receive only the spec, the diff and the gate file. Deterministic evidence (exit codes, audit JSON, curl output) comes first; LLM judgement only covers what machines can't check. Add the rule to §9.

#### I-5 Enforce the gates with hooks and CI, not just prose (**High**)
- **Trend:** "harness engineering": the loop is enforced by tooling (Claude Code hooks, CI, pre-commit), and agents can't mark a task done while checks are red.
- **Gap:** every gate in our flow is manual and trusted.
- **Recommendation:**
  - A GitHub Actions workflow running `npm ci && lint && format:check && tsc && test && build && npm audit --omit=dev --audit-level=high` on every PR.
  - A Claude Code **`Stop`/`SubagentStop` hook** that runs the fast checks (`tsc`, `vitest run`) and blocks "done" if they fail.
  - A **`PreToolUse` hook** that stops branch subagents from running `npm install`, `next build` or `prettier --write .`, which enforces rules 3–5 from §8.2 mechanically.
  - Optional: `gitleaks` or secret scanning in pre-commit.

#### I-6 Worktree isolation for parallel branches (**Medium–High**)
- **Trend:** the 2026 playbook for parallel Claude Code agents is **one git worktree per agent** (the Agent tool supports `isolation: "worktree"`), with 3–5 agents and merging at the join.
- **Gap:** we rely on file ownership inside **one** working tree. That works, but it forbids builds and dev servers in branches and is vulnerable to mistakes.
- **Recommendation:** for substantial phases, run each branch in its own worktree and branch (`phase-N/branch-a`). The join change (C8) merges the branches in tree order. Keep the **Owns** field anyway, because it guarantees conflict-free merges. Each worktree needs its own `npm ci`; account for that cost.

#### I-7 Package the flow as reusable skills, slash commands and agent definitions (**Medium–High**)
- **Trend:** Spec Kit, cc-sdd and OpenSpec ship the flow as commands and templates. Claude Code **Skills** use progressive disclosure: only the name and description load up front, and the body loads on demand.
- **Gap:** this flow lives in prose and memory; each step is started with a hand-written prompt.
- **Recommendation:**
  - `.claude/skills/sdd-constitution/`, `sdd-spec/`, `sdd-analyze/`, `sdd-execute/`, `sdd-validate/`, each with a `SKILL.md` and templates for the six files.
  - `.claude/agents/sdd-qa.md`, `sdd-security.md`, `sdd-validator.md`, `sdd-implementer.md`: subagent definitions with fixed tools and profiles.
  - Slash commands: `/sdd:next-phase`, `/sdd:spec`, `/sdd:analyze`, `/sdd:run`, `/sdd:validate`, `/sdd:close`.
  - Keep this document as the human-readable reference; the skills become the executable version.

#### I-8 Add a short root `CLAUDE.md` / `AGENTS.md` that points agents to the flow (**Medium**)
- **Trend:** context engineering. A short root file (about 50 lines or fewer) with "read X before doing Y" pointers; `AGENTS.md` is becoming the vendor-neutral standard.
- **Gap:** a fresh agent only discovers the flow if memory or the human points it here.
- **Recommendation:** create `AGENTS.md` (and a `CLAUDE.md` that imports it) containing: the stack in one line, the commands (`dev`, `test`, `lint`, `build`), "Before any feature work read `custom-sdd-flow.md` §5 and the current spec folder", and "Never edit files outside your change's **Owns** list". Keep memory for personal preferences only.

#### I-9 Right-size the ceremony (**Medium**)
- **Trend:** a common criticism of SDD in 2026 is that it becomes "waterfall with markdown". Fowler's point is that a worthwhile spec depends on learning during development. Tools now offer light and full modes.
- **Gap:** six verbose files for a scaffold phase is a lot of text to review; review becomes the bottleneck.
- **Recommendation:** define two **spec tiers**:
  - **Lite** (low-risk phases, under about 5 changes): the six files are still present, but `quality_assurance.md` and `security_assurance.md` may reference a **shared baseline** (`specs/_baseline/qa.md`, `specs/_baseline/security.md`) and list only the deltas.
  - **Full** (new surface area, auth, data, payments): everything written out, as in spec 00.
  Put the chosen tier in the README metadata.

#### I-10 Test-first inside the plan (**Medium**)
- **Trend:** pairing agents so that one writes the tests from the spec and another writes the code to pass them. Tests act as an executable form of the spec.
- **Gap:** our tests are written inside the same branch as the feature (C3 → C4), after the code.
- **Recommendation:** for feature phases, add a test change that depends only on the requirements (R-IDs), not on the implementation, and run it **in parallel** with the implementation change. The join checks that the implementation passes tests written independently. This turns acceptance criteria into executable checks.

#### I-11 Shared, reusable security and QA baselines (**Medium**)
- **Gap:** every spec re-derives the same headers, secrets checks and audit thresholds.
- **Recommendation:** move the stable parts (the OWASP mapping, practices to avoid, the report format, the clean-install check commands) into `specs/_baseline/`. Each spec's security file then only needs the **fresh research** (§1–§2) plus spec-specific checks. Keep a running `specs/_baseline/advisories.md` log of CVEs and dates across phases.

#### I-12 Decision records and a progress log (**Medium–Low**)
- **Trend:** long-running agent work needs durable state outside the chat: decision logs, progress files and handoff notes, so sessions can resume after the context is summarized.
- **Gap:** decisions (Next.js over Hono, SQLite + Drizzle, tiny phases) live only in the chat history and are scattered through the constitution.
- **Recommendation:** add `specs/decisions/NNNN-<title>.md` (lightweight ADRs: context, options, decision, consequences) for each `AskUserQuestion` outcome that shapes the architecture, and a `## Progress log` at the bottom of `plan.md` where each agent appends timestamp, change ID, result and blockers.

#### I-13 Human approval checkpoints stated explicitly (**Low**)
- **Trend:** "agents draft and verify, senior engineers set intent and sign off".
- **Recommendation:** make three explicit checkpoints: (1) after the constitution, (2) after the spec plus the analyze report, (3) at validation sign-off before merge. Record who approved and when in the spec README.

#### I-14 Measure the flow (**Low**)
- **Trend:** agent evaluation looks at outcome metrics (pass@k) and **trajectory** quality.
- **Recommendation:** per phase, record in `validation.md`: the number of fix-loop iterations, the gates that failed on the first try, the number of agents used, and wall-clock time. After three to five phases, review which spec sections actually prevented defects and trim the rest (this feeds I-9).

### 13.3 Suggested adoption order
1. **Now (cheap, high value):** I-3 Analyze pass, I-4 fresh-context verifiers, I-8 `AGENTS.md`, add the pending target-audience amendment.
2. **Next phase:** I-2 EARS + traceability, I-5 CI + hooks, I-11 shared baselines.
3. **When phases get bigger (Phase 3+):** I-6 worktrees, I-10 test-first, I-9 spec tiers.
4. **Once the flow is stable:** I-7 package it as skills and commands, I-1 living capability specs with a delta/archive step, I-12 ADRs and a progress log, I-13 checkpoints, I-14 metrics.

### 13.4 Open questions for the refinement session
- Should the living capability specs (I-1) replace `context.md`'s "after" state, or sit alongside it?
- Should EARS requirements live in `README.md` or in a seventh `requirements.md` file (which would break the fixed six-file rule)?
- Do we adopt Spec Kit or OpenSpec as tooling and map our six files onto it, or keep a custom skill set (I-7)?
- What's the right threshold for Lite versus Full specs (I-9)?

---

## 14. Sources

Research for §13 and for spec 00's security section:

- [GitHub Spec Kit](https://github.com/github/spec-kit) and [spec-driven.md](https://github.com/github/spec-kit/blob/main/spec-driven.md) · [Spec Kit quickstart](https://github.github.com/spec-kit/quickstart.html) · [Microsoft: Diving into SDD with Spec Kit](https://developer.microsoft.com/blog/spec-driven-development-spec-kit/)
- [Kiro: Specs](https://kiro.dev/docs/specs/) · [Kiro: Feature specs](https://kiro.dev/docs/specs/feature-specs/)
- [OpenSpec concepts](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) · [OpenSpec in existing projects](https://openspec.dev/docs/existing-projects) · [OpenSpec vs Spec Kit](https://codemyspec.com/blog/openspec-vs-spec-kit)
- [Spec-driven development (Wikipedia)](https://en.wikipedia.org/wiki/Spec-driven_development) · [SDD Deep Dive (levels, Fowler/Beck critique)](https://hazar-nazari.medium.com/spec-driven-development-deep-dive-c01e597e92bf) · [SDD: It Looks Like Waterfall](https://rogerwong.me/2026/03/spec-driven-development)
- [SDD in 2026: tooling and how teams use it](https://dev.to/krlz/spec-driven-development-in-2026-what-it-is-the-tooling-and-how-teams-actually-use-it-2fk2) · [Augment: What is SDD](https://www.augmentcode.com/guides/what-is-spec-driven-development) · [DeepLearning.AI: SDD with Coding Agents](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)
- [Claude Code: Run agents in parallel](https://code.claude.com/docs/en/agents) · [Git worktrees + Claude Code playbook](https://www.developersdigest.tech/blog/git-worktrees-claude-code-parallel-agents-guide) · [Claude Code multi-agent orchestration guide](https://www.tembo.io/blog/claude-code-multi-agent-orchestration)
- [Anthropic: Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) · [Red Hat: AGENTS.md and Agent Skills](https://developers.redhat.com/articles/2026/07/27/standardize-project-context-agentsmd-and-agent-skills) · [Progressive disclosure in agents](https://www.mindstudio.ai/blog/progressive-disclosure-ai-agents-context-management)
- [Agentic coding workflow 2026](https://www.futureproofing.dev/resources/ai-native-team/agentic-coding-workflow-2026) · [LangChain: The Art of Loop Engineering](https://www.langchain.com/blog/the-art-of-loop-engineering) · [Self-evaluation bias in long-running agent loops (arXiv)](https://arxiv.org/pdf/2607.25152) · [Awesome harness engineering](https://github.com/ai-boost/awesome-harness-engineering)
- Security: [Next.js Aug 2026 security release](https://nextjs.org/blog/august-2026-security-release) · [Next.js Jul 2026 security release](https://nextjs.org/blog/july-2026-security-release) · [CVE-2026-94545](https://securityonline.info/nextjs-rce-vulnerability-cve-2026-94545/) · [React: RSC critical vulnerability](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
