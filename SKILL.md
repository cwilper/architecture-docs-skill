---
name: architecture-docs
description: Create, maintain, and update technical architecture documentation following a lightweight C4-based pattern. Use this skill whenever the user asks about the system's architecture, wants an overview or specific detail of the design, asks why a design choice was made, requests architecture or technical documentation in any form, or asks to update or generate architecture docs. Also use this skill proactively, without being asked, whenever code is written or modified that affects the architecture in any significant way — new services, new external dependencies, changed data flows, deployment topology changes, technology swaps, or any decision worth remembering six months later. The skill enforces a strict layout under `docs/architecture/` with prescribed sections and an append-only decisions log.
---

# Architecture Documentation

This skill maintains a small, opinionated set of architecture documents that stay accurate, concise, and useful for both humans and agents.

## When to use

Three situations trigger this skill:

1. **The user is asking about the architecture.** Any question about system design, structure, components, deployment, or the rationale behind a design choice. Read the docs under `docs/architecture/` and answer from them first — they exist precisely so you don't have to re-derive the architecture from code every time.

2. **The user asks to create or update architecture docs.** Even when they don't say "C4" or "architecture docs", phrases like "document the system", "write up the design", "we need a design doc", or "record this decision" trigger the skill.

3. **Code changes affect architecture.** When code has just been written or modified in a way that changes the system architecturally (see the checklist below), update the docs in the same response. This is not optional — stale architecture docs are worse than missing ones, because they actively mislead.

## What is architecturally significant?

Any one of these triggers an update:

- A new deployable unit (service, daemon, database, queue) is added or removed
- An external system, API, or dependency is added or removed
- A meaningful data flow between containers changes
- The deployment topology changes (host, tunnel, reverse proxy rule, network boundary)
- A core technology choice is made or swapped (database engine, language runtime, framework)
- A decision is made that the team would want to remember six months later

Explicitly *not* triggers: internal refactors within a single container, bug fixes, minor dependency bumps, code style changes, UI tweaks.

When in doubt, lean toward updating. The cost of a small unnecessary update is much lower than the cost of a doc that has silently drifted out of sync.

## Scope

This skill maintains **only** architecture views and decisions. Out of scope: API reference docs, runbooks, onboarding guides, user-facing docs, code-level documentation. Those are managed separately — do not touch them from this skill.

## Layout

All architecture documentation lives under `docs/architecture/` relative to the repo root. The layout is fixed:

```
docs/architecture/
├── README.md              # Overview + index
├── context.md             # System in its environment (C4 Level 1)
├── containers.md          # Major deployable parts (C4 Level 2)
├── deployment.md          # How and where the system runs
└── decisions/
    ├── README.md          # Index of all decisions
    └── NNNN-slug.md       # Individual ADRs (append-only)
```

Filenames are lowercase with dashes between words. The only exception is `README.md`, where the `README` part is uppercase.

## Workflow

### Pre-flight

Before doing anything else:

1. Check whether `docs/architecture/` exists at the repo root.
2. If it does not, run the bootstrap workflow.
3. If it does, read the file or files relevant to the task before editing anything.

### Bootstrap (no docs exist yet)

When `docs/architecture/` is missing, scaffold the full structure from this skill's `templates/` directory:

- `docs/architecture/README.md` from `templates/README.md.template`
- `docs/architecture/context.md` from `templates/context.md.template`
- `docs/architecture/containers.md` from `templates/containers.md.template`
- `docs/architecture/deployment.md` from `templates/deployment.md.template`
- `docs/architecture/decisions/README.md` from `templates/decisions-README.md.template`

Fill in what you can confidently infer from the codebase. Use the literal string `TBD` for anything you can't. Do not invent — `TBD` is better than a confidently wrong placeholder.

Replace `[System Name]` throughout with the actual project name (from the repo root `README.md`, `package.json`, `pyproject.toml`, or directory name — in that order of preference).

### Update existing docs

When updating, read the existing doc first, then apply changes surgically. Preserve sections that the user or another agent has written. Prune content that no longer applies (except in `decisions/`, which is append-only).

For each document type, read the corresponding reference file before writing or editing:

| Document | Reference file | Template |
|---|---|---|
| `README.md` | (see this file) | `templates/README.md.template` |
| `context.md` | `references/context.md` | `templates/context.md.template` |
| `containers.md` | `references/containers.md` | `templates/containers.md.template` |
| `deployment.md` | `references/deployment.md` | `templates/deployment.md.template` |
| `decisions/` | `references/decisions.md` | `templates/decision.md.template` |

For diagram conventions across all documents, read `references/mermaid-patterns.md`.

### After updating

After every update, briefly summarize what changed in your response to the user. Format:

```
Architecture docs updated:
- containers.md: added Redis cache container; updated container diagram
- decisions/0017-in-memory-cache.md: new ADR; obsoletes 0005
- decisions/0005-redis-cache.md: marked Obsoleted by 0017
- decisions/README.md: updated index
```

This gives the human reviewer a clear scope check before the commit lands.

### Conflict resolution

If a change is ambiguous — for example, you're not sure whether a new piece of code introduces a new container or is just an internal refactor — make the change you believe is correct and **explicitly flag the ambiguity** in your response. Do not block on asking. Surfacing the ambiguity is enough for the human to catch it in review.

## Style

- **Concise over comprehensive.** These are reference docs, not a textbook. Aim for the shortest version that conveys the architecture accurately.
- **No dates.** Don't add "last updated" markers, freshness footers, or maintenance logs. Git history covers this.
- **No editorial padding.** Drop hedges, throat-clearing, and "this section describes…" preambles. State the architecture directly.
- **Mermaid in fenced code blocks** for every diagram, never images.
- **Plain `flowchart` or `graph` syntax.** Do not use Mermaid's experimental `C4Context` syntax — see `references/mermaid-patterns.md`.

## Cross-references

The only cross-references are **from decisions to the views they affect**. An ADR about choosing PostgreSQL may link to `containers.md`. The reverse direction (containers.md linking to ADRs) is intentionally avoided to keep views uncluttered and reduce maintenance burden.

## What the README.md should contain

The top-level `docs/architecture/README.md` is a short index. It contains:

1. `# [System Name] — Architecture` heading
2. A 1–2 sentence description of the system
3. A table of documents with one-line summaries of what each one answers
4. A short `## Conventions` section noting that diagrams are Mermaid, decisions are numbered and append-only, and docs are concise by design

No more. Resist the urge to put architecture content directly in this file — it belongs in the views.
