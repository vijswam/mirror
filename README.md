<div align="center">

[![Mirror — Open-Source AI Marketing Platform for AI Search Visibility](.github/assets/mirror-readme-banner.png)](https://github.com/vijswam/mirror)

# Mirror

### Open-Source AI Marketing Platform for AI Search Visibility

See how AI search engines reflect your brand across ChatGPT, Gemini, Google AI Overviews, Claude, Perplexity, Copilot, and Grok.

**Track your AI visibility -> discover growth opportunities -> take action -> measure real impact.**

[![GitHub Repository](https://img.shields.io/badge/GitHub-vijswam%2Fmirror-1c1a17?style=for-the-badge&logo=github)](https://github.com/vijswam/mirror)
[![MIT License](https://img.shields.io/badge/License-MIT-e3b66a?style=for-the-badge)](LICENSE)
[![Docs](https://img.shields.io/badge/Docs-Mintlify-6366f1?style=for-the-badge)](docs/introduction.mdx)

[Brand Guidelines](BRANDING.md) · [Setup & Deployment Guide](SETUP_AND_DEPLOYMENT.md) · [Mintlify Docs](docs/introduction.mdx) · [Connectors](CONNECTORS.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

</div>

---

## Overview

Customers increasingly ask ChatGPT, Gemini, Google AI Overviews, Claude, and Perplexity which products to buy. **Mirror** tracks how your brand appears in those AI-generated answers, benchmarks you against competitors, surfaces prioritized growth actions, and measures the revenue impact of every change.

Mirror is self-hostable under the MIT license and preserves the refined warm-stone, warm-ink, and signature-gold visual system while shipping with complete Mirror brand assets and documentation.

---

## Core Capabilities

- **Prompt & Visibility Tracking** — Run customer questions daily across 13+ AI search engines and monitor visibility score, brand mentions, citations, and ranking position.
- **Competitor Benchmarking & Citation Gaps** — Compare share of voice against competitors and pinpoint the exact sources citing them instead of you.
- **Action Center & Impact History** — Convert daily visibility shifts into a prioritized action queue, approve what goes live, and measure the lift of every completed action.
- **Content Agent & Editor** — Draft and optimize pages from tracked prompts, fan-out queries, and cited sources, fact-checked against your brand knowledge base.
- **Interactive Chat & Scheduled Agents** — Ask questions about visibility movements with full supporting proof, or schedule autonomous monitoring agents with human-in-the-loop approval.
- **AI Traffic Analytics** — Connect AI answer visibility directly to website visits, conversions, and revenue.
- **MCP Server** — Connect Claude, ChatGPT, Cursor, and other MCP-compatible clients to query your Mirror workspace and generate content drafts directly.

---

## Supported AI Platforms

Mirror tracks daily brand visibility across:

| Engine | Coverage |
|--------|----------|
| **ChatGPT** | AI Visibility & AI Shopping Tracker |
| **Google AI** | Google AI Overviews & Google AI Mode |
| **Google Gemini** | Gemini AI Visibility Tracker |
| **Anthropic Claude** | Claude AI Visibility Tracker |
| **Perplexity** | Perplexity AI Visibility Tracker |
| **xAI Grok** | Grok AI Visibility Tracker |
| **Microsoft** | Copilot & Bing AI Mode |
| **Additional Engines** | Meta AI, Naver AI, ERNIE, DeepSeek (upcoming) |

---

## Quick Start

### Option 1: Try Locally in One Command (Demo Mode)

With Docker and Node.js 20+ installed:

```bash
git clone https://github.com/vijswam/mirror.git
cd mirror
bash scripts/quickstart.sh
```

This boots a local database seeded with a sample brand, starts the web app and backend server, and prints the local demo credentials (`demo@mirror.local` / `demo123`). No external API keys are required for demo mode.

### Option 2: Full Self-Hosted Setup

For production or live brand tracking, follow the complete step-by-step instructions in **[SETUP_AND_DEPLOYMENT.md](SETUP_AND_DEPLOYMENT.md)**.

At a glance, you will configure:
1. **Supabase** — PostgreSQL database, authentication, and storage (`supabase/`).
2. **AI Provider** — At least one of OpenAI, Google Gemini, or Anthropic.
3. **Platform Tracking Provider** — Cloro or Anakin (`PLATFORM_PROVIDER`).
4. **Optional Integrations** — DataForSEO (prompt volumes), Firecrawl / Scrape.do (Site Audit), OpenRouter (multi-model chat & analysis), and Stripe (cloud billing mode).

```bash
git clone https://github.com/vijswam/mirror.git
cd mirror

cp web/.env.example web/.env.local
cp server/.env.example server/.env
# Fill in Supabase, AI provider, and tracking provider keys

# Start with Docker Compose
docker compose up -d --build
```

---

## Repository Architecture

```text
mirror/
├── web/                  # Next.js web application (App Router, Tailwind, next-intl)
├── server/               # Node.js backend API, tracking jobs, and Socket.io server
├── supabase/             # Database migrations, schemas, and Supabase configuration
├── docs/                 # Mintlify documentation site (mint.json + 47 MDX guides)
├── integrations/         # Connector definitions and third-party integration modules
├── skills/               # Agent skills and automation playbooks
├── scripts/              # Local quickstart and version management scripts
├── docker-compose.yml    # Production multi-service container orchestration
├── BRANDING.md           # Mirror Brand System, color tokens, and logo asset guide
└── SETUP_AND_DEPLOYMENT.md # Complete environment, database, and deployment guide
```

---

## Documentation & Brand Resources

- **[BRANDING.md](BRANDING.md)** — Full Mirror brand identity, SVG/PNG logo suite, preserved warm-stone/warm-ink/gold color tokens, typography, and white-label instructions.
- **[SETUP_AND_DEPLOYMENT.md](SETUP_AND_DEPLOYMENT.md)** — End-to-end local setup, Supabase configuration, environment variable reference, Docker Compose deployment, and cloud hosting guide.
- **[docs/](docs/)** — Full Mintlify documentation portal covering AEO/GEO concepts, platform guides, self-hosting, and API reference.
- **[CONNECTORS.md](CONNECTORS.md)** — Supported CMS, analytics, and data connectors.

---

## License & Attribution

Mirror is released under the [MIT License](LICENSE). Built upon the open-source [Ansvisor](https://github.com/ansvisor/ansvisor) platform.
