# context.md — System Context

The context document answers: *what is this system and what does it interact with?* It shows the system as a single black box surrounded by its users, external systems, and APIs.

## Required sections, in this exact order

1. `# [System Name] — Context` (top-level heading)
2. `## Purpose` — 2–4 sentences explaining what the system does and who uses it
3. `## External Actors & Systems` — table of every external entity the system interacts with
4. `## Context Diagram` — Mermaid flowchart showing the system plus external entities
5. `## Notes` — optional; constraints, assumptions, or context that doesn't fit above. Omit the heading entirely if there's nothing to say.

## External Actors & Systems table

| Name | Type | Interaction |
|---|---|---|
| End User | Human | Browses catalog and places orders via web UI |
| Payment Provider | External system | Charges cards; sends webhook callbacks |
| Email Service | External API | Receives transactional email send requests |

Column conventions:

- **Name** — Display name of the actor or system.
- **Type** — One of `Human`, `External system`, `External API`, `Data source`.
- **Interaction** — One sentence describing what the actor does with the system, or what the system does to the actor.

## Diagram conventions

- Place the system itself in the center as a single node.
- External actors and systems around it.
- Arrows point in the direction of *initiation* (who calls whom).
- Label every arrow with the nature of the interaction (e.g., "places orders", "sends webhook").
- See `mermaid-patterns.md` for node-shape conventions.

## When this document changes

The context document changes when external relationships change. It does **not** change when internal structure changes — that belongs in `containers.md`. Typical triggers:

- A new external system or actor is integrated
- An external system is removed
- The system starts being used by a new class of user
- The nature of an existing external interaction changes meaningfully

If you're updating `context.md` because an internal container was added, stop — that change probably belongs only in `containers.md`.
