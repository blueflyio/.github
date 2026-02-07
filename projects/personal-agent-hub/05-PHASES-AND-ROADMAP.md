# Phases and Roadmap

> Phased build plan for the Personal Agent Hub.
> Each phase is a standalone deliverable that provides value on its own.

---

## Phase 0: Proof of Concept ("Can We Build It?")

**Goal:** Validate the core architecture on a single machine (your Mac M4).

### Deliverables
- [ ] Hono API server running on Deno/Bun
- [ ] One MCP server (e.g., file storage or a social media tool)
- [ ] One agent (e.g., a simple content generator) running in Docker
- [ ] Tailscale Serve exposing the dashboard to your tailnet
- [ ] Basic web UI (SvelteKit) showing agent status and output
- [ ] SQLite database for user state and agent config

### Success Criteria
- Agent runs, connects to MCP server, produces output
- Dashboard is accessible from phone via Tailscale
- End-to-end flow works: trigger -> agent -> MCP tool -> result -> dashboard

### Tech Stack for PoC
```
Runtime:     Deno (or Bun)
Framework:   Hono
Agent:       Docker container (Python or TypeScript)
MCP:         TypeScript MCP SDK
Database:    SQLite (via Drizzle ORM)
Frontend:    SvelteKit
Networking:  Tailscale Serve
Host:        mac-m4.tailcf98b3.ts.net
```

---

## Phase 1: Single-User MVP ("I Use It Every Day")

**Goal:** A self-hosted platform that one person (you) uses daily and finds valuable.

### Deliverables
- [ ] 3-5 working agents (Social Media, CRM, Research Assistant, Backup, Email)
- [ ] Agent lifecycle management (install, start, stop, update, remove)
- [ ] MCP Hub with 5+ MCP servers (social, email, storage, calendar, web search)
- [ ] OAuth credential vault (connect Google, Bluesky, etc. once)
- [ ] Event bus (NATS) for agent-to-agent communication
- [ ] Canned flows for top 5 recipes
- [ ] Dashboard with: agent status, recent activity, manual triggers, settings
- [ ] Multi-storage: local + one cloud backend (R2 or S3)
- [ ] Basic agent monitoring (logs, errors, token usage)
- [ ] Tailscale networking (Serve for dashboard, Funnel for webhooks)

### Architecture
```
mac-m4.tailcf98b3.ts.net
├── pah-core (Hono API + MCP Hub)
├── pah-dashboard (SvelteKit)
├── pah-eventbus (NATS)
├── pah-db (SQLite + LanceDB)
├── agent-social-media (Docker)
├── agent-crm (Docker)
├── agent-research (Docker)
├── agent-backup (Docker)
└── agent-email (Docker)
```

### Success Criteria
- Use at least 3 agents daily for real work
- Agents communicate via events (e.g., content agent creates post -> social agent publishes it)
- All data stays on your machine (private by default)
- Dashboard is the single place to manage everything

---

## Phase 2: Multi-User Beta ("Friends and Family")

**Goal:** 5-10 people can sign up and use their own hub.

### Deliverables
- [ ] User registration and authentication (Tailscale OIDC + email/password)
- [ ] Per-user isolation (separate databases, agent containers, MCP servers)
- [ ] Cloud control plane (Deno Deploy or CF Workers)
- [ ] Managed hosting option (platform runs agents for users who don't self-host)
- [ ] Agent marketplace v1 (curated list, install button)
- [ ] 10+ agents available
- [ ] 10+ canned recipes
- [ ] Onboarding wizard (connect accounts, pick agents, choose recipes)
- [ ] Multi-model support (Claude + GPT + one local model option)
- [ ] Personal knowledge base (vector store per user)
- [ ] Billing infrastructure (Stripe, usage tracking)

### Architecture Addition
```
Cloud Control Plane (Deno Deploy)
├── Auth service
├── User management
├── Marketplace registry
├── Billing (Stripe)
└── Agent package CDN

User's Runtime (self-hosted OR managed)
├── (same as Phase 1, but per-user isolated)
```

### Success Criteria
- New user can go from signup to working agents within 15 minutes
- Managed and self-hosted modes both work
- At least 5 beta users active weekly

---

## Phase 3: Public Launch ("Product-Market Fit")

**Goal:** Open to public, find PMF, build community.

### Deliverables
- [ ] Public marketplace with developer submissions
- [ ] Agent Development Kit (SDK + CLI + docs)
- [ ] Agent composition studio (visual flow builder)
- [ ] Developer portal and documentation site
- [ ] Community features (agent ratings, reviews, forks)
- [ ] Freemium pricing tiers live
- [ ] AT Protocol integration (Bluesky posting, PDS hosting)
- [ ] ActivityPub integration (Fediverse federation)
- [ ] Advanced monitoring (cost tracking, performance dashboards)
- [ ] Mobile-responsive dashboard
- [ ] Team/shared hub support
- [ ] Webhook marketplace (pre-built inbound/outbound webhook templates)

### Revenue Model Active
```
Free tier:     3 agents, 1 storage backend, basic recipes
Pro ($19/mo):  Unlimited agents, multi-storage, all recipes, priority support
Team ($49/mo): Shared hubs, team agents, admin controls, SSO
```

### Success Criteria
- 100+ registered users
- 20+ marketplace agents (mix of official and community)
- Revenue from Pro tier subscriptions
- Active developer community building agents

---

## Phase 4: Scale ("Ecosystem Flywheel")

**Goal:** Developer ecosystem, enterprise, and protocol depth.

### Deliverables
- [ ] Developer revenue sharing (paid agents, 80/20 split)
- [ ] Enterprise/white-label offering
- [ ] Nostr integration
- [ ] Matrix protocol for agent messaging
- [ ] Local model marketplace (download and run Llama, Phi, etc.)
- [ ] Agent-to-agent protocols (agents on different users' hubs can collaborate)
- [ ] API versioning and backwards compatibility guarantees
- [ ] SOC2 / compliance features for enterprise
- [ ] Plugin system for dashboard customization
- [ ] Internationalization (multi-language dashboard)

---

## Build Order Priority Matrix

| What to Build | Phase | Why This Order |
|---------------|-------|---------------|
| Hono API + basic routing | 0 | Foundation everything else builds on |
| Docker agent runtime | 0 | Agents need somewhere to run |
| First MCP server | 0 | Proves the MCP integration model |
| SQLite + Drizzle ORM | 0 | Data persistence |
| SvelteKit dashboard shell | 0 | Visual proof of life |
| Tailscale Serve setup | 0 | Network access without complexity |
| Agent lifecycle (install/start/stop) | 1 | Users need to manage agents |
| OAuth credential vault | 1 | Agents need API access to services |
| NATS event bus | 1 | Agents need to communicate |
| 5 core agents | 1 | Value proposition |
| 5 canned recipes | 1 | Non-technical user experience |
| Agent monitoring | 1 | Trust and transparency |
| Multi-user auth | 2 | Scale beyond one user |
| Cloud control plane | 2 | Managed hosting option |
| Marketplace v1 | 2 | Ecosystem begins |
| Billing (Stripe) | 2 | Revenue |
| Agent SDK + CLI | 3 | Developer ecosystem |
| Visual flow builder | 3 | Power user experience |
| Federated social (AT/AP) | 3 | Differentiation |
| Enterprise features | 4 | B2B revenue |

---

## Risk Register

| Risk | Impact | Mitigation |
|------|--------|------------|
| MCP standard changes | Architecture rework | Pin to stable spec version, abstract MCP layer |
| Agent security (malicious agents) | User data breach | Container sandboxing, permission system, review process |
| Tailscale dependency | Single vendor for networking | CF Tunnel as alternative, abstract networking layer |
| Model API costs | Unsustainable for free tier | Local model support, smart routing, usage limits |
| Low marketplace adoption | No ecosystem flywheel | Build 20+ official agents, seed with quality |
| Competition (Umbrel, CasaOS add AI) | Market share | Move fast, focus on AI-native, MCP advantage |
| Non-technical users still find it hard | Low retention | Invest in onboarding, recipes, and guided setup |

---

## Decision Log

| Decision | Options Considered | Chosen | Rationale |
|----------|-------------------|--------|-----------|
| API Framework | Hono vs Fastify vs Express | Hono | Runs on Deno, CF Workers, Bun, Node; lightest; Web Standards |
| Agent Runtime | Docker vs Wasm vs Deno subprocess | Docker (Phase 0-2), Wasm (Phase 3+) | Docker is proven; Wasm is future for marketplace sandboxing |
| Database | SQLite vs Postgres vs Turso | SQLite (local), Turso (cloud) | SQLite for self-hosted simplicity; Turso for managed mode |
| Event Bus | NATS vs Redis Streams vs RabbitMQ | NATS | Embeddable, lightweight, JetStream for persistence |
| Frontend | SvelteKit vs Next.js vs Astro | SvelteKit | Lighter bundle, better DX, SSR on edge |
| Networking | Tailscale vs CF Tunnel vs both | Both (TS primary) | TS for private mesh, CF for public ingress |
| MCP SDK | TypeScript vs Python | TypeScript | Aligns with Hono/Deno stack; most MCP servers are TS |
| Storage | Custom vs OpenDAL | OpenDAL | 40+ backends, maintained by ASF, Rust with bindings |

---

## Next Steps (Immediate Actions)

1. **Narrow the ideas list** -- Review 01-IDEAS-AND-CONCEPTS.md and mark YES/MAYBE/NO
2. **Set up Phase 0 project** -- Initialize Hono + Deno + SvelteKit on mac-m4
3. **Build first MCP server** -- Pick the most useful integration and build it
4. **Run first agent in Docker** -- Get a simple agent running and connected to MCP
5. **Ship the PoC dashboard** -- Minimal SvelteKit UI showing agent output
6. **Dog-food it** -- Use the PoC for your own daily workflows and iterate
