# decisions/ — Architecture Decision Records

Decisions are recorded chronologically as numbered Markdown files. The directory has its own `README.md` index. **Decision files are append-only** — once written, a file is never edited except to update its `Status` or `Relationships` section in response to a later decision.

## File naming

`NNNN-short-slug.md` where:

- `NNNN` is a four-digit zero-padded sequence number, starting at `0001`
- `short-slug` is a lowercase, dash-separated phrase summarizing the decision

Examples:

- `0001-use-postgresql.md`
- `0014-adopt-server-side-rendering.md`
- `0027-replace-redis-with-in-memory-cache.md`

The number is sequential across all ADRs ever written, regardless of status. Never reuse a number.

## Required sections in each ADR, in this exact order

1. `# NNNN. [Title]` — top-level heading; title is human-readable (e.g., `# 0001. Use PostgreSQL for primary storage`)
2. `## Status` — a single line: `Proposed`, `Accepted`, or `Deprecated`
3. `## Relationships` — optional; present only when this ADR has relationships with other ADRs
4. `## Context` — the situation and forces that prompted the decision; 1–3 short paragraphs
5. `## Decision` — what was decided, stated as a clear declarative statement; 1–2 paragraphs
6. `## Consequences` — what becomes easier and what becomes harder as a result; bulleted list of trade-offs
7. `## Alternatives Considered` — optional; present only when real alternatives were weighed. Omit entirely otherwise.

## Status values

- `Proposed` — under discussion, not yet committed to
- `Accepted` — adopted and in effect
- `Deprecated` — no longer in effect, with no specific newer ADR replacing it

For "replaced by a newer ADR" or "refined by a newer ADR", do **not** use a status value — use the `Relationships` section instead. The status on the older ADR stays as it was (typically `Accepted`).

## Relationships

When a newer ADR supersedes or refines an older one, **both files are updated** in the same operation.

In the **newer** ADR, in its `## Relationships` section:

- `Obsoletes: [NNNN](NNNN-slug.md)` — this ADR fully replaces NNNN
- `Updates: [NNNN](NNNN-slug.md)` — this ADR partially refines NNNN

In the **older** ADR, in its `## Relationships` section, add the reverse:

- `Obsoleted by: [MMMM](MMMM-slug.md)`
- `Updated by: [MMMM](MMMM-slug.md)`

Adding a reverse-relationship line is the **only** permitted edit to a written ADR. Do not edit `Context`, `Decision`, `Consequences`, or `Alternatives Considered` — those are the historical record and must remain intact even when later events make them look wrong in hindsight.

An ADR may have multiple Relationships entries if it relates to more than one other ADR.

## Cross-references to architecture views

An ADR may link to the view it affects, in prose, where it helps the reader:

> This decision affects [containers.md](../containers.md) (PostgreSQL row).

This is the only cross-reference direction in the entire skill. The views themselves do not link back to ADRs.

## decisions/README.md format

The index has a brief intro followed by a single table.

```markdown
# Architecture Decisions

Numbered records of significant architectural decisions, in chronological order.

| # | Title | Status | Summary |
|---|---|---|---|
| 0001 | Use PostgreSQL for primary storage | Accepted | Chose PostgreSQL over MySQL for JSONB and PostGIS support. |
| 0005 | Redis caching layer | Obsoleted by 0017 | Added Redis as cache for hot reads. Replaced by in-memory cache in 0017. |
| 0017 | In-memory caching | Accepted (obsoletes 0005) | Moved to process-local cache after measuring Redis overhead. |
```

The `Status` column carries the relationship state in a compact form:

- `Accepted`, `Proposed`, or `Deprecated` for standalone decisions
- `Obsoleted by NNNN` or `Updated by NNNN` for older decisions that have been superseded or refined
- `Accepted (obsoletes NNNN)` or `Accepted (updates NNNN)` for newer decisions that supersede or refine others

The `Summary` column is one sentence and should mention the relationship in prose when one exists, so the index alone gives enough context to decide whether to open the full ADR. This supports progressive disclosure: a reader skims the index and only loads the ADRs that matter for the current question.

When the index has no entries yet, place a single italicized line below the table headers: `_No decisions recorded yet._` Remove it when the first row is added.

## When to write a new ADR

Write a new ADR whenever an architecturally significant decision is made — see the trigger checklist in `SKILL.md`. The bar is roughly: *would the team want to remember in six months why this was decided this way?* If yes, write it.

Do **not** write ADRs for routine implementation details, code style choices, library version pins, or transient choices that may change next sprint. An ADR is a load-bearing record; treat it as such.
