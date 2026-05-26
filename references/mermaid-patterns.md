# Mermaid Diagram Patterns

All architecture diagrams use Mermaid in fenced code blocks. Use plain `flowchart` or `graph` syntax — not the experimental `C4Context` syntax, which renders inconsistently across viewers (GitHub, GitLab, MkDocs Material, IDE plugins).

## Direction

- `flowchart LR` (left-to-right) for context diagrams and most container diagrams
- `flowchart TD` (top-down) for deployment diagrams and any time there are clear "layers"

Pick whichever produces a more readable diagram; consistency within a diagram matters more than across diagrams.

## Node shapes by role

Recommended (not strict) shape conventions to visually distinguish node types within a diagram:

### Context diagram

- The system itself: rectangle — `system[System Name]`
- Human actors: stadium shape — `user([End User])`
- External systems and APIs: rounded rectangle — `pay(Payment Provider)`

Example:

```mermaid
flowchart LR
  user([End User]) --> system[Order System]
  system --> pay(Payment Provider)
  system --> email(Email Service)
  pay -.->|webhook| system
```

### Container diagram

- Application containers: rectangles, optionally with technology on a second line — `api[API Server<br/>Go]`
- Databases: cylinder — `db[(PostgreSQL)]`
- Queues and message brokers: subroutine — `queue[[Job Queue]]`

Example:

```mermaid
flowchart LR
  ui[Web UI<br/>React] --> api[API Server<br/>Go]
  api --> db[(PostgreSQL)]
  api --> queue[[Job Queue<br/>Redis]]
  queue --> worker[Worker<br/>Go]
```

### Deployment diagram

- Group containers by host, cluster, or region with `subgraph` blocks
- Show network boundary elements (reverse proxies, tunnels, load balancers, CDNs) as explicit nodes between users and the system

Example:

```mermaid
flowchart TD
  user([End User]) --> tunnel(Cloudflare Tunnel)
  tunnel --> caddy(Caddy Reverse Proxy)
  subgraph host[Ubuntu Host]
    caddy --> api[API Server]
    api --> db[(PostgreSQL)]
  end
```

## Arrow styles

- `-->` solid arrow for synchronous calls or the primary flow
- `-.->` dashed arrow for asynchronous, webhook, or callback flows
- `==>` thick arrow for "hot path" emphasis — use sparingly, ideally not at all in a diagram with more than five nodes

Label every arrow that crosses a major boundary (system ↔ external, host ↔ host, network zone ↔ network zone):

```mermaid
flowchart LR
  api -->|HTTPS/JSON| pay
  pay -.->|webhook| api
```

## Styling

Avoid color, CSS, and class definitions. Plain Mermaid renders identically across all major viewers. Custom styling regularly breaks somewhere — GitHub may render one way, MkDocs another, an IDE plugin a third.

## Sanity checks before saving

Run through this list before considering a diagram done:

- Every container in `containers.md`'s table appears in the container diagram, and vice versa.
- Every external entity in `context.md`'s table appears in the context diagram, and vice versa.
- Arrow directions reflect who initiates the interaction — not who "owns" the data.
- No diagram exceeds roughly 12 nodes. If it does, the document is probably mixing levels (container concerns leaking into the context view, or deployment detail leaking into containers).
