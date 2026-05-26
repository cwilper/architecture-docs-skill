# containers.md — Containers

The containers document answers: *what are the major parts of this system?* It lists the independently deployable units and shows how they relate.

A "container" in C4 terminology is any independently runnable unit: a service, a database, a message queue, a daemon, a single-page application, a mobile app. It is **not** Docker-specific — the naming collision is unfortunate but historical.

## Required sections, in this exact order

1. `# [System Name] — Containers` (top-level heading)
2. `## Overview` — 2–4 sentences naming the major parts and how they fit together at a glance
3. `## Containers` — table of every container
4. `## Container Diagram` — Mermaid flowchart showing all containers and their interactions
5. `## Key Interactions` — narrative of the most important data flows, as a short bulleted list (1–5 items)

## Containers table

| Name | Technology | Responsibility |
|---|---|---|
| Web UI | React + Vite | Browser-side rendering and user interaction |
| API Server | Go (Gin) | Request handling, business logic, persistence |
| Database | PostgreSQL 16 | Primary data store |
| Job Queue | Redis 7 | Background task coordination |
| Worker | Go | Async job execution; sends outbound webhooks |

Column conventions:

- **Name** — Display name of the container.
- **Technology** — Language, framework, or product, plus major version where the version matters architecturally.
- **Responsibility** — One sentence on what this container is *for*. Do not restate the technology.

## Diagram conventions

- One node per container. Every container in the table appears in the diagram and vice versa — this is a strict invariant.
- Arrows show the direction of calls or data flow.
- Label arrows with the protocol or purpose where useful (e.g., `HTTPS/JSON`, `writes events`).
- For larger systems, group related containers visually with `subgraph` blocks.
- See `mermaid-patterns.md` for node shapes (databases as cylinders, queues as subroutines, etc.).

## Key Interactions

Call out the few flows that matter most for understanding the system. Examples:

- User request → Web UI → API Server → Database (synchronous read/write path)
- API Server → Job Queue → Worker (asynchronous job dispatch)
- Worker → External Payment Provider (outbound webhook)

Keep this section short. If a flow needs a sequence diagram to explain it, it probably belongs in a component-level document, not here. This skill does not maintain component-level docs by default.

## When this document changes

Update `containers.md` whenever:

- A container is added or removed
- A container's technology changes meaningfully (e.g., a database engine swap, a runtime change)
- A container's responsibility changes
- A major interaction between containers is added, removed, or changes shape

Do **not** update for internal changes within a single container — refactors, library version bumps, or non-architectural code changes belong in code and commit history, not here.
