# Agent Marketplace and Canned Flows

> The marketplace is the ecosystem flywheel. Users find agents, install them, and build workflows.
> This doc covers the marketplace model, agent categories, and pre-built "recipe" flows.

---

## Marketplace Model

### How It Works

```
Developer builds agent --> Publishes to PAH Marketplace --> Review/Approval
    |                                                           |
    v                                                           v
Agent gets an OCI image + manifest                    Listed in marketplace
    |                                                           |
    v                                                           v
Developer sets price (free or paid)               Users browse, install, rate
```

### Marketplace Categories

| Category | Example Agents | Target User |
|----------|---------------|-------------|
| **Social Media** | Post scheduler, engagement tracker, cross-poster, reply bot | Creators, SMBs |
| **CRM & Sales** | Contact enrichment, lead scoring, follow-up automation | Sales, freelancers |
| **Content** | Blog writer, image generator, video clipper, SEO optimizer | Creators, marketers |
| **Productivity** | Email summarizer, meeting prep, task manager, note taker | Everyone |
| **Finance** | Invoice tracker, expense categorizer, budget monitor | Freelancers, SMBs |
| **Data & Analytics** | Dashboard builder, report generator, data sync | Analysts, SMBs |
| **Health & Wellness** | Health data aggregator, workout planner, meal planner | Health-conscious users |
| **Home & IoT** | Smart home bridge, energy monitor, camera watcher | Homeowners |
| **Developer Tools** | Code reviewer, deployment agent, log analyzer | Developers |
| **Communication** | Chat bridge (Slack/Discord/Matrix), notification manager | Teams |

### Agent Tiers

| Tier | Description | Example |
|------|-------------|---------|
| **Official** | Built by PAH team, guaranteed quality | Core CRM agent, Social poster |
| **Verified** | Third-party, reviewed and approved | Popular community agents |
| **Community** | Third-party, self-published, use at own risk | Experimental/niche agents |
| **Private** | User-built, not published | Custom internal agents |

---

## Canned Workflow Templates ("Recipes")

### What's a Recipe?

A recipe is a pre-configured chain of agents + triggers + data flows that solves a specific use case. Users install a recipe and it sets up everything they need.

### Recipe Format

```yaml
# recipe.yaml
name: solopreneur-social-media-kit
description: Complete social media management for solo creators
version: 1.0.0
author: pah-official

agents_required:
  - social-media-manager
  - content-generator
  - image-resizer
  - analytics-dashboard

setup_steps:
  - prompt: "Connect your Bluesky account"
    type: credential
    service: bluesky
  - prompt: "Connect your Mastodon account (optional)"
    type: credential
    service: mastodon
    optional: true
  - prompt: "What topics do you post about?"
    type: text
    config_key: content_topics
  - prompt: "How often do you want to post?"
    type: select
    options: ["Daily", "3x/week", "Weekly"]
    config_key: post_frequency

flows:
  - name: content-pipeline
    trigger: cron_based_on(post_frequency)
    steps:
      1: content-generator.generate(topics=content_topics)
      2: image-resizer.create_social_images(content=step1.output)
      3: social-media-manager.schedule_post(content=step1, images=step2)

  - name: engagement-report
    trigger: cron("0 18 * * FRI")  # Every Friday at 6pm
    steps:
      1: social-media-manager.get_weekly_stats()
      2: analytics-dashboard.generate_report(data=step1)
      3: notify.send(report=step2, channel=email)
```

---

## Top 20 Recipe Ideas

### Tier 1: Launch Recipes (Ship with MVP)

**1. Social Media Autopilot**
- Generate content ideas based on your niche
- Create posts with images for multiple platforms
- Schedule and publish across Bluesky, Mastodon, X
- Weekly engagement report

**2. Personal CRM**
- Import contacts from Google, Outlook, CSV
- Log interactions automatically (emails, meetings, calls)
- Set follow-up reminders
- Relationship scoring (who haven't you talked to recently?)

**3. AI Research Assistant**
- Monitor topics/keywords across the web
- Summarize new articles and papers daily
- Build a personal knowledge base (RAG-enabled)
- Weekly digest email

**4. Inbox Zero Agent**
- Categorize incoming emails (urgent, FYI, newsletter, spam)
- Draft replies for common patterns
- Summarize long threads
- Daily email briefing

**5. Data Backup Guardian**
- Monitor specified folders and cloud accounts
- Sync to multiple storage backends on schedule
- Verify backup integrity
- Alert on failures

### Tier 2: Growth Recipes (Phase 2)

**6. Lead Gen Machine**
- Define ideal customer profile
- Find leads from public sources
- Enrich with company data, email, LinkedIn
- Score and add to CRM
- Draft personalized outreach

**7. Content Repurposer**
- Take a long-form blog post or video transcript
- Generate Twitter/Bluesky thread
- Create LinkedIn post
- Extract pull quotes for Instagram
- Generate newsletter snippet

**8. Meeting Prep Agent**
- Pull attendee info from LinkedIn, CRM, recent emails
- Summarize past interactions
- Generate briefing doc 30 min before meeting
- Auto-create follow-up tasks after meeting

**9. Invoice & Expense Tracker**
- Scan/photograph receipts (OCR)
- Categorize expenses automatically
- Generate monthly expense reports
- Track unpaid invoices, send reminders

**10. Freelancer Client Portal**
- Client-facing status dashboard
- Automated project updates
- Time tracking integration
- Invoice generation and tracking

### Tier 3: Advanced Recipes (Phase 3+)

**11. Smart Home Command Center**
- Bridge HomeKit, Alexa, Google Home, Zigbee
- Natural language home control via your API
- Automation rules (if motion detected + after 10pm, alert)
- Energy usage monitoring and optimization

**12. Health Dashboard**
- Pull from Apple Health, Fitbit, Garmin, Oura
- Unified health metrics dashboard
- Trend analysis and insights
- Meal planning based on goals

**13. Stock/Crypto Monitor**
- Track portfolio across brokerages
- Real-time price alerts
- News sentiment analysis for holdings
- Weekly portfolio performance report

**14. Learning Path Agent**
- Define a skill you want to learn
- Agent curates resources (articles, videos, courses)
- Spaced repetition reminders
- Progress tracking and knowledge testing

**15. E-commerce Manager**
- Monitor Shopify/Etsy/Amazon listings
- Inventory alerts
- Customer review summarization
- Pricing optimization suggestions

**16. Podcast Production Pipeline**
- Record -> transcribe -> edit transcript -> generate show notes
- Create social media clips
- Publish to podcast platforms
- Track listener analytics

**17. Legal Document Assistant**
- Contract template library
- AI review of incoming contracts (flag risky clauses)
- NDA/agreement generation
- Deadline and renewal tracking

**18. Real Estate Agent**
- Monitor MLS listings matching criteria
- Property comparison analysis
- Neighborhood data aggregation
- Auto-generate property briefs

**19. Parenting Organizer**
- Family calendar sync
- School event tracking
- Meal planning for family
- Activity/chore assignment and tracking

**20. Travel Planner**
- Monitor flight prices for saved routes
- Generate itineraries based on preferences
- Booking management and document organization
- Real-time trip alerts (delays, gate changes)

---

## Agent Development Kit (ADK)

For developers who want to build agents for the marketplace:

### SDK Components
- **PAH Agent SDK** (TypeScript/Python) -- Scaffolding, MCP integration, event bus hooks
- **Agent CLI** -- `pah init`, `pah dev`, `pah test`, `pah publish`
- **Local Dev Environment** -- Docker Compose setup that mirrors production
- **Testing Framework** -- Mock MCP servers, simulated events, snapshot testing
- **Documentation Generator** -- Auto-generate marketplace listing from agent.yaml

### Developer Revenue Model
- Free agents: developer gets visibility and reputation
- Paid agents: platform takes 20% commission, developer gets 80%
- Subscription agents: recurring revenue split same 80/20
- Tip jar: users can tip free agent developers (platform takes 5%)

---

## Competitive Landscape

| Platform | What It Does | How PAH Differs |
|----------|-------------|-----------------|
| Zapier/Make | Workflow automation | PAH runs AI agents, not just triggers/actions |
| n8n | Self-hosted workflow automation | PAH focuses on AI agents with MCP, not generic flows |
| Replit Agent | AI coding agent | PAH hosts many agent types, not just coding |
| HuggingFace Spaces | Model hosting | PAH is user-facing platform, not developer-facing |
| OpenAI GPT Store | Custom chatbots | PAH agents DO things, not just chat |
| Shopify App Store | E-commerce apps | PAH is the Shopify model but for personal AI agents |
| Umbrel / CasaOS | Self-hosted app stores | PAH is agent-specific with AI-native architecture |

**Key insight:** Umbrel/CasaOS are the closest analogy -- they let non-technical users self-host apps. PAH does the same but specifically for AI agents with MCP as the integration layer and a managed cloud option.
