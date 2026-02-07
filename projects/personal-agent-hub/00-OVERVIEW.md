# Personal Agent Hub - Project Overview

**Codename:** Personal Agent Hub (PAH)
**Status:** Brainstorming / Concept Phase
**Origin Node:** `mac-m4.tailcf98b3.ts.net`

---

## The Vision

A SaaS platform that gives every person -- especially non-technical users -- their own **personal API and agent hosting environment**. Users sign up, get a private endpoint secured via Tailscale or Cloudflare Tunnel, and immediately have access to:

- A **marketplace** of pre-built AI agents they can install with one click
- **Canned workflow templates** (lead gen, social posting, CRM sync, data backup, etc.)
- A **visual dashboard** to interact with their agents, data, and integrations
- **Multi-storage backends** they control (local NAS, S3, Cloudflare R2, etc.)
- **Federation/protocol support** for social (AT Protocol, ActivityPub, Nostr) and AI (MCP)

Think of it as **"Heroku meets an App Store, but for personal AI agents"** -- your own private cloud operator that runs agents on your behalf.

---

## Core Principles

1. **Non-technical first** -- If a user can install a phone app, they can run an agent
2. **Private by default** -- Tailscale mesh or CF Tunnel; no ports exposed unless opted in
3. **Own your data** -- Users pick where data lives (local, cloud, multi-region)
4. **Open protocols** -- MCP for AI tooling, AT Protocol / ActivityPub for social, standard APIs everywhere
5. **Marketplace-driven** -- Community-built agents and flows, not just first-party

---

## What Problem Does This Solve?

| Who | Problem Today | PAH Solution |
|-----|--------------|--------------|
| Non-technical users | Can't self-host AI tools, APIs feel impossible | One-click agent installs, visual dashboard |
| Small business owners | Pay for 10+ SaaS tools that don't talk to each other | Unified hub with agents that bridge everything |
| Creators / Influencers | No control over social media data, no automation | Federated social agents + CRM + content pipelines |
| Privacy-conscious users | Cloud services see all their data | Private mesh networking, user-controlled storage |
| AI enthusiasts | Setting up LangChain/CrewAI requires dev skills | Pre-configured agent runtimes with marketplace |

---

## Key Differentiators

- **Not another chatbot wrapper** -- This is an infrastructure platform with agents as first-class citizens
- **Not just an API gateway** -- It's a full personal operating environment
- **Network-native privacy** -- Tailscale/CF Tunnel baked in, not bolted on
- **Agent-framework agnostic** -- Supports LangChain, CrewAI, AutoGen, OpenAI Agents SDK, and more under one roof
- **MCP as the backbone** -- Model Context Protocol as the universal connector between agents, tools, and data

---

## Document Index

| Doc | Purpose |
|-----|---------|
| [01-IDEAS-AND-CONCEPTS.md](./01-IDEAS-AND-CONCEPTS.md) | Full list of ideas and concepts to narrow down |
| [02-ARCHITECTURE-OPTIONS.md](./02-ARCHITECTURE-OPTIONS.md) | Technical architecture brainstorm |
| [03-AGENT-MARKETPLACE.md](./03-AGENT-MARKETPLACE.md) | Agent hub, marketplace, and canned flows |
| [04-PROTOCOLS-AND-INTEGRATIONS.md](./04-PROTOCOLS-AND-INTEGRATIONS.md) | Protocol and integration research |
| [05-PHASES-AND-ROADMAP.md](./05-PHASES-AND-ROADMAP.md) | Phased build plan and roadmap |
| [06-CANONICAL-DATA-HUB.md](./06-CANONICAL-DATA-HUB.md) | Single source of truth architecture -- AI crawling, data sovereignty, identity, POSSE |
