# Agent Memory System: User Guide

This directory is the **repo-local “long-term memory”** for a project. It is designed to bridge the context gap between AI sessions and human developers, keeping goals, decisions, terminology, and operational facts consistent over time.

This folder is meant to be committed to the target repository and treated as a shared source of truth for humans and agents.

---

## Directory Structure & File Reference

| File | Purpose | When to Update |
| :--- | :--- | :--- |
| **`product_scope.md`** | **Project Vision & Roadmap**. Tracks the problem, end goals, and current phase. | When project goals shift, or when advancing to a new implementation phase. |
| **`tech_stack.md`** | **The Single Source of Truth** for libraries, versions, and tools. | When adding a library, upgrading a version, or changing a tool. |
| **`decisions.md`** | **Architectural Decision Records (ADRs)**. The "Why" behind the code. | When making a significant technical choice (e.g., "Choose option A over option B"). |
| **`bugs.md`** | A knowledge base of **fixed bugs** and their solutions. | After fixing a tricky, recurring, or complex bug to prevent regression. |
| **`key_facts.md`** | Critical **non-sensitive** configuration facts and constraints. | When environment setups, port numbers, or path conventions change. |
| **`glossary.md`** | **Domain Dictionary**. Maps business terms to code variables. | When introducing new business logic or clearing up ambiguous terms. |
| **`security.md`** | Security vulnerability logs, patches, and policies. | When patching a vulnerability or implementing a new security control. |
| **`testing.md`** | Testing strategies, manual QA scripts, and coverage goals. | When adding a new test suite or changing testing frameworks. |
| **`issues.md`** | A high-level **Work Log** of completed tasks/tickets. | After completing a feature or a significant chunk of work. |
| **`references/`** | **Templates** for the files above. | Generally never, unless you are improving the memory system structure itself. |
| **`archive/`** | Historical data. | When a file becomes too large, move old entries here. |

---

## How To Use This System (Optimal Workflow)

This system works best when it is part of a consistent loop: **Read-first → Work → Update-last**.

### Start of a Session (Read-First)

Read these before proposing changes or writing code:

- `product_scope.md` (what success means, what phase we are in)
- `tech_stack.md` (what tools we are using, versions, constraints)
- `decisions.md` (why the code is shaped this way)

Depending on the task, also read:

- `key_facts.md` (ports, URLs, paths, non-sensitive constants)
- `testing.md` (how to run tests, how to do manual QA)
- `glossary.md` (canonical domain terms and naming)
- `security.md` (known security constraints or prior fixes)

### During Work (Consult + Stay Aligned)

- If a choice affects architecture, check `decisions.md` and record a new ADR if it’s a meaningful fork.
- If you learn a new invariant (ports, paths, service names), add it to `key_facts.md`.
- If you introduce a new domain concept or canonical name, add it to `glossary.md`.
- If you change how the system is tested, update `testing.md`.
- If you fix a non-trivial bug, record it in `bugs.md` with root cause + prevention.

### End of a Session (Update-Last)

Make the memory “pay rent” by recording what changed:

- Scope/phase changed: update `product_scope.md`
- Decision made: update `decisions.md`
- Bug fixed: update `bugs.md`
- Work completed: update `issues.md`
- Tooling/deps changed: update `tech_stack.md`
- Tests/QA changed: update `testing.md`
- Security fix: update `security.md`

---

## Writing Rules (So It Stays Useful)

- Prefer short, factual bullet points over prose.
- Always include dates for time-dependent entries (YYYY-MM-DD).
- Link to tickets/PRs/issues/docs when possible.
- Record outcomes and constraints; avoid speculation.
- Keep “active” files scannable; archive older content when they grow large.

### Security Rule (Non-Negotiable)

Never store secrets in this folder:

- No passwords, API keys, tokens, private keys, cookies, or session identifiers.
- Use `.env` and a secret manager for secrets.

---

## Canonical References (Templates)

To keep rules consistent over time, treat these as the canonical sources inside this folder:

- How to structure each memory file: `references/` (templates)
- Default workflow: `product_scope.md` + `tech_stack.md` + `decisions.md` first, update relevant files last

---

## What Goes Where (With Examples)

All examples are intentionally non-sensitive.

### product_scope.md (Vision, Goals, Phases, Current Focus)

Use this to anchor development to outcomes and to avoid “feature drift”.

Example snippet:

```md
## 1. Problem Statement & Vision

- **Problem**: Users cannot reliably share project context across AI sessions, leading to rework and inconsistent decisions.
- **Vision**: A repo-local memory system that keeps project goals, decisions, and key facts consistent for humans and agents.

## 4. Implementation Phases

| Phase | Name/Focus | Status | Key Deliverables |
| :--- | :--- | :--- | :--- |
| Phase 1 | Foundation & MVP | ✅ Done | Memory files + templates + basic workflow |
| Phase 2 | Agent Integration | 🔄 In Progress | Skill instructions + read/update playbooks |
| Phase 3 | Hardening | ⏳ Pending | Archiving guidance + quality rules + examples |

## 5. Current Focus

- **Active Phase**: Phase 2
- **Current Milestone/Task**: Ensure docs and templates are aligned and easy to adopt in other repos.
```

### tech_stack.md (Single Source of Truth for Tech Choices)

Use this to stop “drive-by dependency drift” and to keep agent suggestions realistic.

Example snippet:

```md
## Tooling

- Package manager: npm
- Lint/format: eslint + prettier
- Test runner(s): vitest
```

### decisions.md (Architectural Decision Records)

Record decisions that change how the system is built or constrained. One ADR per meaningful decision.

Example ADR:

```md
### ADR-002: Add Product Scope Memory File (2026-04-13)

**Status:**
- Accepted

**Context:**
- Agents could follow code conventions but lacked a durable “why/what are we building” reference.

**Decision:**
- Add `product_scope.md` as a read-first file to capture vision, goals, phases, and current focus.

**Consequences:**
- ✅ Agents can align work to outcomes and current phase.
- ❌ Requires lightweight maintenance as phases and milestones change.
```

### key_facts.md (Non-Sensitive Configuration Facts)

Use this for stable, referenced “constants” that are easy to forget and expensive to rediscover.

Good examples:

```md
- 2026-04-13: Dev server runs on http://localhost:5173 by default
- 2026-04-13: Service name in docker-compose is `api` (do not rename without updating CI)
```

### glossary.md (Domain Dictionary)

Use this to map business/product terms to code and to keep naming consistent.

Example:

```md
- "Scope": The documented product goal + phase plan in `product_scope.md`.
- "ADR": An Architectural Decision Record entry in `decisions.md`.
```

### testing.md (How to Validate Changes)

Keep it “copy/paste runnable” and include both automated and manual checks.

Example:

```md
## Automated
- npm test

## Manual QA
- Start the app, create a new ADR entry, verify formatting stays consistent.
```

### bugs.md (Bug Knowledge Base)

Only record bugs that are non-trivial, recurring, or easy to reintroduce.

Example:

```md
## 2026-04-13: Template Alignment Drift

- Symptom: Memory files drifted from templates after edits.
- Root cause: Template updated but active file wasn’t updated in tandem.
- Fix: Align active file structure to template sections and headings.
- Prevention: When changing a template, immediately update the active file and reference docs.
```

### issues.md (Work Log)

Use this as a lightweight changelog and “what was accomplished”.

Example:

```md
- 2026-04-13: Added product scope memory and integrated it into read-first workflow. (PR: <link>)
```

### security.md (Security Notes and Fixes)

Use this for threat-relevant constraints and remediation notes.

Example:

```md
- 2026-04-13: Added rule: never store secrets in memory files; use secret manager + .env.
```

---

## Archiving (When Files Get Too Large)

If a file becomes hard to scan (rule of thumb: ~500+ lines), archive older entries:

1. Move older entries into a dated file in `archive/` (example: `issues_2026-04.md`).
2. Keep the active file focused on recent or still-relevant entries.
3. When searching for context, check both the active file and relevant archives.

---

## AI Agent Instructions (Drop-In Snippet)

If your agent/tool supports instruction files, this snippet is a good baseline:

```text
Project uses a repo-local memory system in agent-memory-system/.
At the start of work, read agent-memory-system/product_scope.md, agent-memory-system/tech_stack.md and agent-memory-system/decisions.md.
Use agent-memory-system/key_facts.md for non-sensitive config facts and agent-memory-system/testing.md for commands.
When you change scope/phase, fix bugs, make decisions, learn key facts, change testing, or complete work, update the relevant agent-memory-system/*.md file with concise, dated entries.
Never store secrets in agent-memory-system/.
```

---

## Quick Rules (Short Version)

- Start of work: read `product_scope.md`, `tech_stack.md` and `decisions.md`
- End of work: update the relevant memory file(s) with concise, dated entries
- Never store secrets (passwords, API keys, tokens, private keys) in this folder
