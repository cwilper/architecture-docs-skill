# deployment.md — Deployment

The deployment document answers: *where and how does this actually run?* It maps containers to the infrastructure that hosts them.

This document can and should start thin. For a project running on a single Docker host, three sentences and one diagram may be the entire document. Resist filling it with operational detail that belongs elsewhere.

## Required sections, in this exact order

1. `# [System Name] — Deployment` (top-level heading)
2. `## Overview` — 2–4 sentences describing the deployment model (single host, multi-region, serverless, hybrid, etc.)
3. `## Environments` — table of every distinct environment
4. `## Deployment Diagram` — Mermaid flowchart showing containers mapped to infrastructure
5. `## Operational Notes` — optional; items that affect architecture (networking boundaries, TLS termination, tunnels, etc.). Omit the heading entirely if there's nothing to say.

## Environments table

| Name | Purpose | Infrastructure |
|---|---|---|
| Production | Live user traffic | Single Ubuntu host, Docker Compose, Caddy reverse proxy |
| Staging | Pre-release validation | Same host, separate Compose project |
| Local | Developer workstation | Docker Compose with mock external services |

Column conventions:

- **Name** — Environment name.
- **Purpose** — One sentence.
- **Infrastructure** — Where it runs and how, in one line.

## Diagram conventions

- Use `subgraph` blocks to group containers inside infrastructure boundaries (host, cluster, cloud region).
- Show external networking concerns as explicit nodes — reverse proxies, tunnels, load balancers, CDNs — placed between users and the system.
- Label network connections with protocol or port where useful.
- See `mermaid-patterns.md` for examples.

## Operational Notes

Include only items that affect *architecture*. Examples that belong here:

- "Inbound traffic terminates TLS at Caddy; backend services are HTTP-only on the docker network."
- "External access is routed through Cloudflare Tunnel; the host has no public IP."
- "Database backups run nightly to S3-compatible storage."

Items that do **not** belong here:

- Runbooks, on-call procedures, alert thresholds — these belong in operational docs, separately managed
- Deployment scripts, CI/CD pipeline details — separately managed
- Secrets management procedures, credential rotation — separately managed

If you find yourself writing more than one short paragraph of operational notes, ask whether the content really belongs here or in an operations doc outside this skill's scope.

## When this document changes

Update `deployment.md` whenever:

- A new environment is added or removed
- The hosting model changes (new host, new cloud, cluster move, serverless migration)
- A new piece of routing, proxy, or network infrastructure is added or removed
- The reachability boundary changes (e.g., something previously internal becomes publicly reachable)
