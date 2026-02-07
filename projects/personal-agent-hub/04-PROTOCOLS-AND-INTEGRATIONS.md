# Protocols and Integrations Research

> Deep dive into the protocols, standards, and integrations that make the Personal Agent Hub powerful.

---

## MCP (Model Context Protocol) -- The Backbone

### Why MCP is the Right Foundation

MCP is "USB-C for AI" -- a universal standard for connecting AI models to tools and data. For PAH, this means:

1. **Write once, run anywhere** -- An agent built with MCP tools works with Claude, GPT, Gemini, Llama, or any MCP-compatible model
2. **Tool marketplace** -- Every integration is an MCP server; installing an integration = installing an MCP server
3. **Governance built in** -- Every tool call is auditable, permission-controlled, and logged
4. **Industry adoption** -- Anthropic, OpenAI, Google, Microsoft all support MCP (as of 2025)

### MCP in PAH Architecture

```
User Dashboard  -->  PAH API (Hono)  -->  MCP Client Router
                                              |
                     +------------------------+------------------------+
                     |                        |                        |
              MCP Server:              MCP Server:              MCP Server:
              Social Media             CRM Tools                Storage Ops
              - post()                 - add_contact()          - upload()
              - get_analytics()        - search()               - sync()
              - schedule()             - enrich()               - backup()
```

### MCP Server Registry

Each user's hub maintains a registry of installed MCP servers (one per integration):

| MCP Server | Tools Exposed | Resources Exposed |
|------------|--------------|-------------------|
| `mcp-bluesky` | post, reply, like, follow, search | feed, notifications, profile |
| `mcp-google` | send_email, create_event, create_doc | inbox, calendar, drive_files |
| `mcp-salesforce` | create_lead, update_opportunity | contacts, deals, reports |
| `mcp-storage` | upload, download, sync, list | files, buckets, usage_stats |
| `mcp-database` | query, insert, update | tables, schemas, recent_queries |
| `mcp-github` | create_issue, pr_review, deploy | repos, issues, pull_requests |
| `mcp-slack` | send_message, create_channel | channels, messages, threads |
| `mcp-stripe` | create_invoice, check_payment | customers, invoices, balance |

### Prompt Templates (MCP Feature)

Pre-built prompts stored on MCP servers that agents can invoke:

```
mcp-crm-server provides prompts:
  - "weekly-pipeline-review" --> Summarize this week's sales pipeline
  - "lead-qualification" --> Score this lead based on {criteria}
  - "follow-up-draft" --> Draft a follow-up email for {contact}
```

---

## Tailscale Integration Layer

### Tailscale as Identity + Network

Tailscale isn't just networking for PAH -- it's also identity:

| Tailscale Feature | PAH Usage |
|-------------------|-----------|
| **Device Identity** | Each user's hub is a named node (e.g., `my-hub.tail1234.ts.net`) |
| **ACLs** | Control which devices can access which agents |
| **Tailscale SSH** | Direct SSH to agent containers for debugging |
| **Tailscale Serve** | Expose dashboard to tailnet devices |
| **Tailscale Funnel** | Expose specific webhooks to public internet |
| **OIDC** | Authenticate users via Tailscale identity |
| **Tailscale Services** | Advertise agent endpoints as named services |

### User Experience Flow

```
1. User signs up for PAH
2. Platform guides them to install Tailscale (if not already)
3. User's hub gets a *.ts.net hostname
4. Dashboard is immediately accessible from all their devices
5. No ports to open, no DNS to configure, no certs to manage
```

### Tailscale + Cloudflare Combo

For users who want both private AND public access:

```
Private access:  phone/laptop --> Tailscale mesh --> hub.tail1234.ts.net
Public webhook:  Stripe/GitHub --> CF Tunnel --> hub webhook endpoint
Public sharing:  hub.tail1234.ts.net --> Tailscale Funnel --> public URL
```

---

## Federated Social Protocols

### AT Protocol (Bluesky) -- Primary Social Integration

**Why AT Protocol first:**
- True data portability (users own their data in a Personal Data Server)
- Growing fast (25M+ users on Bluesky as of 2025)
- IETF standardization in progress
- Aligns with PAH's "own your data" philosophy

**PAH + AT Protocol Integration:**

| Feature | Implementation |
|---------|---------------|
| **PDS Hosting** | PAH hosts a lightweight PDS per user (or connects to existing) |
| **Identity** | User's PAH handle IS their Bluesky handle (custom domain) |
| **Agent Posting** | Agents post directly via AT Protocol (no Bluesky app needed) |
| **Feed Generation** | Custom algorithmic feeds powered by user's agents |
| **Data Export** | Full repo export at any time (AT Protocol guarantees this) |
| **Labeling** | Agents can apply labels for content moderation |

### ActivityPub (Fediverse) -- Secondary Social Integration

**PAH as a Fediverse Node:**
- Each user's hub speaks ActivityPub natively
- Content posted via PAH federates to Mastodon, Pixelfed, Lemmy, etc.
- Incoming follows/replies processed by social agents
- Bridge to AT Protocol via Bridgy Fed

### Nostr -- Tertiary / Experimental

**PAH + Nostr:**
- Keypair management (generate, backup, rotate)
- Agents publish to Nostr relays
- Lightning Network integration for receiving payments/zaps
- Censorship-resistant fallback channel

### Social Protocol Comparison for PAH

| Capability | AT Protocol | ActivityPub | Nostr |
|-----------|-------------|-------------|-------|
| Data portability | Excellent | Poor | Good |
| User adoption | High (Bluesky) | High (Mastodon) | Low |
| Self-hosting complexity | Moderate (PDS) | High (full server) | Low (relay) |
| Agent integration ease | Good (HTTP API) | Good (HTTP API) | Good (WebSocket) |
| Monetization | Limited | Limited | Lightning payments |
| PAH priority | Primary | Secondary | Experimental |

---

## Storage Integrations

### OpenDAL as the Abstraction Layer

OpenDAL (Open Data Access Layer) supports 40+ storage backends through a unified API:

**Priority Integrations:**

| Backend | Use Case | Why |
|---------|----------|-----|
| **Local Filesystem** | Self-hosted users, fast access | Default for self-hosted mode |
| **S3 / R2** | Cloud storage, backups | Industry standard, R2 has zero egress |
| **Google Drive** | Non-technical users already use it | Familiar, low friction |
| **Dropbox** | Same as above | Familiar, low friction |
| **WebDAV** | NAS devices (Synology, QNAP) | Self-hosters with NAS |
| **SFTP** | Legacy systems, custom servers | Enterprise/technical users |
| **SQLite** | Structured data, agent state | Embedded, no server needed |

### Multi-Storage Sync Model

```yaml
# User's storage config
storage:
  primary: local  # Fast access, agent working directory
  backup:
    - provider: cloudflare-r2
      bucket: my-pah-backup
      sync: every 6 hours
    - provider: google-drive
      folder: /PAH-Backup
      sync: daily
  archive:
    - provider: backblaze-b2
      bucket: my-pah-archive
      policy: move files older than 90 days
```

---

## AI Model Integrations

### Multi-Model Router Design

```
Agent requests AI completion
    |
    v
Model Router evaluates:
    - Task type (chat, code, vision, embedding)
    - User preference (cost, speed, privacy)
    - Model availability and rate limits
    |
    +-- High quality needed --> Claude Opus / GPT-4o
    +-- Fast + cheap needed --> Claude Haiku / GPT-4o-mini
    +-- Privacy needed --> Local Llama / Phi (on user hardware)
    +-- Embedding needed --> Voyage / local model
    +-- Vision needed --> Claude / GPT-4o / Gemini
```

### Supported Model Providers

| Provider | Models | Best For |
|----------|--------|----------|
| **Anthropic** | Claude Opus, Sonnet, Haiku | General intelligence, coding, analysis |
| **OpenAI** | GPT-4o, GPT-4o-mini, o1 | General, fast, widely supported |
| **Google** | Gemini 2.x | Multimodal, long context |
| **Local (Ollama)** | Llama, Phi, Mistral, Qwen | Privacy, zero cost, offline |
| **Groq** | Llama (fast inference) | Speed-critical tasks |
| **Together AI** | Open-source models | Cost-effective batch processing |

---

## CRM and Business Tool Integrations

### Priority Business Integrations

| Service | Integration Type | Agent Capabilities |
|---------|-----------------|-------------------|
| **Google Workspace** | OAuth + API | Email, Calendar, Drive, Contacts, Docs |
| **Microsoft 365** | OAuth + Graph API | Outlook, Teams, OneDrive, SharePoint |
| **Salesforce** | OAuth + REST API | CRM, leads, opportunities, reports |
| **HubSpot** | OAuth + API | CRM, marketing, sales pipeline |
| **Stripe** | API keys | Payments, invoices, subscriptions |
| **Shopify** | OAuth + API | Products, orders, customers |
| **QuickBooks** | OAuth + API | Accounting, invoicing, expenses |
| **Notion** | OAuth + API | Notes, databases, project management |
| **Linear** | OAuth + API | Project tracking, issue management |
| **Slack** | OAuth + Events API | Messaging, notifications, commands |
| **Discord** | Bot token | Community management, notifications |
| **Twilio** | API keys | SMS, voice, communication |

### Calendar and Scheduling

| Protocol | Implementation |
|----------|---------------|
| **CalDAV** | Universal calendar sync (Google, Apple, Fastmail) |
| **iCalendar (.ics)** | Import/export events |
| **Microsoft Graph** | Outlook calendar integration |
| **Calendly API** | Scheduling automation |

---

## Webhook and Event Integrations

### Inbound Webhooks (Things Triggering Agents)

PAH exposes webhook endpoints (via Tailscale Funnel or CF Tunnel) for:

- GitHub (push, PR, issue events)
- Stripe (payment events)
- Shopify (order events)
- Twilio (incoming SMS/calls)
- Custom webhooks (any service that can POST)

### Outbound Events (Agents Triggering Things)

Agents can fire outbound actions to:

- Send emails (SMTP, SendGrid, Resend)
- Send SMS (Twilio)
- Post to social media (AT Protocol, ActivityPub, X API)
- Create tasks (Linear, Notion, Todoist)
- Update CRM records
- Trigger CI/CD pipelines
