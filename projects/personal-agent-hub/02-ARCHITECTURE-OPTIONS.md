# Architecture Options

> Technical architecture brainstorm for the Personal Agent Hub platform.

---

## High-Level Architecture

```
                    +---------------------------+
                    |    PAH Cloud Control Plane |
                    |  (Auth, Billing, Registry) |
                    +------------+--------------+
                                 |
                    +------------+--------------+
                    |   Agent Marketplace / CDN  |
                    +------------+--------------+
                                 |
               +-----------------+-----------------+
               |                                   |
    +----------v-----------+          +------------v-----------+
    |  Managed Cloud Mode  |          |   Self-Hosted Mode     |
    |  (Platform runs it)  |          |  (User's hardware)     |
    |                      |          |                        |
    |  +----------------+  |          |  +------------------+  |
    |  | Agent Runtime  |  |          |  | Agent Runtime    |  |
    |  | (Containers)   |  |          |  | (Docker/Podman)  |  |
    |  +----------------+  |          |  +------------------+  |
    |  +----------------+  |          |  +------------------+  |
    |  | MCP Server Hub |  |          |  | MCP Server Hub   |  |
    |  +----------------+  |          |  +------------------+  |
    |  +----------------+  |          |  +------------------+  |
    |  | Event Bus      |  |          |  | Event Bus        |  |
    |  +----------------+  |          |  +------------------+  |
    +----------------------+          +------------------------+
               |                                   |
               +------------ Tailscale Mesh -------+
               |           or CF Tunnel            |
               +-----------------------------------+
                                 |
                    +------------+--------------+
                    |   User Dashboard (Web UI) |
                    +---------------------------+
```

---

## Option 1: Hono + Deno Deploy (Cloud-Native)

**Stack:**
- **Runtime:** Deno Deploy (V8 isolates, sub-second cold starts)
- **Framework:** Hono (ultrafast, Web Standards, middleware for auth/rate-limiting)
- **Agent Runtime:** Deno subprocesses or Deno KV-backed task queues
- **Database:** Deno KV (user state) + Turso/LibSQL (relational) + Vectorize (embeddings)
- **Storage:** Cloudflare R2 (S3-compatible, zero egress)
- **Auth:** Tailscale OIDC or Lucia Auth
- **Frontend:** SvelteKit or Next.js (deployed to CF Pages or Deno Deploy)

**Pros:**
- Extremely fast cold starts, serverless scaling
- Hono runs anywhere (Deno, CF Workers, Bun, Node) -- no lock-in
- Deno KV provides built-in state without external DB
- Low operational overhead

**Cons:**
- Agent runtimes are constrained (V8 isolate limits)
- Long-running agents need a different model (queues + workers)
- Less mature ecosystem than Node

**Best for:** MVP, rapid iteration, low infrastructure cost

---

## Option 2: Docker Containers + Tailscale Sidecar (Self-Hosted Focus)

**Stack:**
- **Runtime:** Docker containers per agent (full isolation)
- **Orchestration:** Docker Compose (single node) or K3s (multi-node)
- **Framework:** Hono or Fastify for the API gateway
- **Networking:** Tailscale sidecar container (each hub gets a tailnet identity)
- **Database:** SQLite (embedded, per-user) + LanceDB (vector, embedded)
- **Storage:** Local filesystem + S3-compatible adapters
- **Auth:** Tailscale device identity (zero-config for tailnet users)
- **Frontend:** SvelteKit SSR

**Pros:**
- Full agent isolation (each agent is a container)
- Users can run on their own hardware (Mac Mini, NAS, Raspberry Pi)
- No cloud dependency for core functionality
- Tailscale identity = authentication for free
- SQLite per user = perfect data isolation

**Cons:**
- Users need Docker installed (or platform provides a one-click installer)
- Resource management (RAM/CPU) becomes user's problem in self-hosted mode
- Harder to do managed hosting at scale

**Best for:** Privacy-focused users, power users, the "own your data" narrative

---

## Option 3: Hybrid (Recommended)

**Control plane in the cloud, agent runtime wherever the user wants.**

**Cloud Layer (mandatory for all users):**
- User accounts, billing, marketplace registry
- Agent package repository (OCI images or Wasm bundles)
- Dashboard web app (SvelteKit on CF Pages)
- Tailscale coordination (or CF Access for tunnel users)

**Runtime Layer (user's choice):**

| Mode | Where Agents Run | Who Manages |
|------|-----------------|-------------|
| **Managed** | Platform's cloud infrastructure | Platform |
| **Self-hosted** | User's machine (Docker) | User (guided) |
| **Hybrid** | Some cloud, some local | Mixed |

**Stack for hybrid:**
- **Control Plane:** Hono on Deno Deploy or CF Workers
- **Agent Runtime:** OCI containers (Docker) or Wasm sandboxes (Extism/Spin)
- **MCP Hub:** Central MCP server registry, per-user MCP client in their runtime
- **Event Bus:** NATS (lightweight, embeddable, supports JetStream for persistence)
- **Database:** Turso (LibSQL, edge-replicated) for control plane; SQLite for local
- **Vector Store:** LanceDB (embedded) or Turbopuffer (hosted)
- **Storage Abstraction:** OpenDAL (Rust lib with bindings) -- supports S3, GCS, Azure, local, HDFS, etc.
- **Auth:** Tailscale OIDC + platform JWT tokens
- **Frontend:** SvelteKit (SSR on CF Pages, client-side for dashboard)

**Why Hybrid wins:**
- Non-technical users get managed mode (zero setup)
- Technical users get self-hosted mode (full control)
- Same agent packages work in both modes (OCI/Wasm portability)
- Cloud control plane handles the hard parts (auth, billing, marketplace)

---

## Agent Runtime Deep Dive

### How an Agent Actually Runs

```
User clicks "Install" on Social Media Manager agent
    |
    v
Platform pulls agent package (OCI image or Wasm bundle)
    |
    v
Agent runtime spins up in user's chosen mode:
    - Managed: Container in platform cloud
    - Self-hosted: Docker container on user's machine
    |
    v
Agent registers with MCP Hub (advertises its tools/resources)
    |
    v
Agent connects to Event Bus (subscribes to relevant events)
    |
    v
Agent reads config from user's preferences (API keys, schedules, etc.)
    |
    v
Agent is LIVE -- processing events, responding to API calls, running schedules
```

### Agent Package Format

```yaml
# agent.yaml -- Agent manifest
name: social-media-manager
version: 1.2.0
author: creator-handle
description: Manage and automate social media across platforms
runtime: docker  # or wasm
image: registry.pah.dev/social-media-manager:1.2.0

# What this agent needs
requires:
  credentials:
    - bluesky (optional)
    - mastodon (optional)
    - x-twitter (optional)
  mcp_tools:
    - content-generator
    - image-resizer
    - scheduler
  storage: 500mb
  memory: 256mb

# What this agent exposes
provides:
  mcp_tools:
    - social-post
    - social-analytics
    - social-schedule
  events:
    publishes:
      - post.created
      - post.published
      - engagement.update
    subscribes:
      - content.ready
      - schedule.trigger

# Canned flows included
flows:
  - name: daily-post
    description: Auto-generate and post daily content
    trigger: cron("0 9 * * *")
  - name: engagement-monitor
    description: Track and report engagement metrics
    trigger: event("post.published")
```

---

## Networking Architecture

### Tailscale Mode (Default / Recommended)

```
User's Devices          PAH Control Plane         User's Agent Runtime
+-------------+        +----------------+        +------------------+
| Phone       |<------>|                |<------>| mac-m4.tail...   |
| Laptop      |  TS    | pah.tail...    |  TS    | Docker agents    |
| Tablet      |  Mesh  | (dashboard)    |  Mesh  | MCP Hub          |
+-------------+        +----------------+        +------------------+
                              |
                        +-----+------+
                        | Marketplace |
                        | (public)    |
                        +------------+
```

- All user<->agent communication is over Tailscale (WireGuard encrypted)
- Dashboard accessible from any device on user's tailnet
- No public IP needed
- Tailscale Funnel for specific public-facing endpoints (e.g., webhook receivers)

### Cloudflare Tunnel Mode (Alternative)

```
User's Browser          Cloudflare Edge          User's Agent Runtime
+-------------+        +----------------+        +------------------+
| Any browser |<-HTTPS->| CF Access     |<-Tunnel>| cloudflared      |
|             |         | (auth layer)  |         | Docker agents    |
+-------------+        +----------------+        +------------------+
```

- `cloudflared` runs alongside agents
- CF Access handles authentication
- Automatic HTTPS, DDoS protection
- Better for users who don't want Tailscale

---

## Technology Evaluation Matrix

| Component | Option A | Option B | Recommendation |
|-----------|----------|----------|----------------|
| API Framework | Hono | Fastify | Hono (runs everywhere) |
| Runtime | Deno | Node + Docker | Both (Deno for control plane, Docker for agents) |
| Database | Turso/LibSQL | PlanetScale | Turso (edge-replicated, SQLite-compatible) |
| Vector Store | LanceDB | Qdrant | LanceDB (embedded, no server needed) |
| Event Bus | NATS | Redis Streams | NATS (lighter, embeddable) |
| Storage Abstraction | OpenDAL | Custom S3 | OpenDAL (supports 40+ backends) |
| Container Registry | Own OCI registry | GitHub Packages | Own registry (control + branding) |
| Frontend | SvelteKit | Next.js | SvelteKit (lighter, faster, less complexity) |
| Auth | Tailscale OIDC | Auth.js | Both (TS for self-hosted, Auth.js for managed) |
| MCP SDK | TypeScript SDK | Python SDK | TypeScript (aligns with Hono/Deno stack) |
