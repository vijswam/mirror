# Mirror — Setup & Deployment Guide

This guide covers everything required to run **Mirror** locally, configure Supabase and AI/tracking providers, and deploy to production.

---

## 1. Prerequisites

- **Node.js** `>= 20.x`
- **Yarn** (used by `web/`) and **npm** (used by `server/`)
- **Docker & Docker Compose** (for one-command local demo or containerized production)
- **Supabase Project** (free tier works for getting started)

---

## 2. Fast Local Demo (Zero API Keys Required)

To explore Mirror locally with a seeded sample brand:

```bash
git clone https://github.com/vijswam/mirror.git
cd mirror
bash scripts/quickstart.sh
```

- Starts a local database and boots both `web` (port `3000`) and `server` (port `80`).
- Demo login: `demo@mirror.local` / `demo123`.

---

## 3. Required Services for Live Tracking

| Service | Purpose | Link |
|---------|---------|------|
| **Supabase** | PostgreSQL database, Auth, Row-Level Security | [supabase.com](https://supabase.com/) |
| **AI Provider** (at least one) | Analysis, Content Agent, Chat, Sentiment | [OpenAI](https://platform.openai.com/) / [Google Gemini](https://ai.google.dev/) / [Anthropic](https://console.anthropic.com/) |
| **Cloro** or **Anakin** | Runs daily prompts across ChatGPT, Google AI Overviews, Gemini, Perplexity, etc. (`PLATFORM_PROVIDER`) | [cloro.dev](https://cloro.dev/) / [anakin.io](https://anakin.io/) |

### Optional Services

| Service | Purpose |
|---------|---------|
| **DataForSEO** | Prompt search volume and keyword metrics |
| **Firecrawl** or **Scrape.do** | Page fetching & JS rendering for Site Audit |
| **OpenRouter** | Multi-model Chat selector and AI image generation |
| **Tavily** | Web research fallback for suggestion flows |
| **Stripe** | Subscription billing (cloud mode only; not needed for self-hosting) |

---

## 4. Supabase Database Setup

1. Create a new project in [Supabase](https://supabase.com/dashboard).
2. From **Project Settings -> API**, copy:
   - `Project URL` (`NEXT_PUBLIC_SUPABASE_URL` / `SUPABASE_URL`)
   - `anon public` key (`NEXT_PUBLIC_SUPABASE_ANON_KEY` / `SUPABASE_ANON_KEY`)
   - `service_role` key (`SUPABASE_SERVICE_ROLE_KEY` — server-only, never expose to the browser)
3. Push the database migrations in `supabase/`:
   ```bash
   npx supabase login
   npx supabase link --project-ref <your-project-ref>
   npx supabase db push
   ```
4. In Supabase **Authentication -> URL Configuration**, set your Site URL (e.g. `http://localhost:3000` for local dev or `https://app.yourdomain.com` for production) and add `/auth/callback` to Redirect URLs.

---

## 5. Environment Variables Reference

Copy the example files first:

```bash
cp web/.env.example web/.env.local
cp server/.env.example server/.env
```

### Web App (`web/.env.local`)

| Variable | Required | Description |
|----------|----------|-------------|
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | Supabase anonymous public key |
| `NEXT_PUBLIC_APP_URL` | Recommended | Public URL of your Mirror web app (used for metadata & auth redirects) |
| `OPENAI_API_KEY` | At least 1 AI key | OpenAI API key |
| `GOOGLE_GEMINI_API_KEY` | At least 1 AI key | Google Gemini API key |
| `ANTHROPIC_API_KEY` | At least 1 AI key | Anthropic Claude API key |
| `OPENROUTER_API_KEY` | Optional | Enables multi-model Chat picker and image generation |
| `ANSVISOR_ENCRYPTION_KEY` | Cloud/BYOK | 32-byte base64 AES-256-GCM key (`openssl rand -base64 32`) — kept under this env name for code compatibility |

### Backend Server (`server/.env`)

| Variable | Required | Description |
|----------|----------|-------------|
| `NODE_ENV` | Yes | `development` locally, `production` when deployed |
| `PORT` | Yes | Server listening port (default `80`, or `4000` locally) |
| `SUPABASE_URL` | Yes | Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | Supabase anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Supabase service role key (full backend access) |
| `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GOOGLE_GENERATIVE_AI_API_KEY` | At least 1 | AI provider keys for server-side tracking & analysis |
| `PLATFORM_PROVIDER` | Yes | `cloro` or `anakin` |
| `CLORO_API_KEY` / `ANAKIN_API_KEY` | Yes (matching provider) | API key for the chosen AI platform tracking provider |
| `TAVILY_API_KEY` | Optional | Web research fallback for suggestion pipelines |
| `DATAFORSEO_LOGIN` / `DATAFORSEO_PASSWORD` | Optional | Keyword & prompt volume enrichment |
| `FIRECRAWL_API_KEY` / `SCRAPEDO_API_KEY` | Optional | Site Audit page fetching |

---

## 6. Running in Development

Start the backend server and Next.js frontend in two terminals:

```bash
# Terminal 1 — Backend Server
cd server
npm install
npm run dev

# Terminal 2 — Next.js Web App
cd web
yarn install
yarn dev
```

Open `http://localhost:3000`.

---

## 7. Production Deployment

### Docker Compose (Recommended Self-Hosted)

Ensure `web/.env` and `server/.env` are populated with your production values, then run:

```bash
docker compose up -d --build
```

- `web` runs on port `3000`
- `server` runs on port `80`
- Place a reverse proxy (Caddy, Nginx, or Cloudflare Tunnel) in front with TLS termination.

### Mintlify Documentation Deployment

The `docs/` directory is a complete Mintlify site (`docs/mint.json`):

```bash
# Preview docs locally
cd docs
npx mintlify dev
```

To publish, connect `vijswam/mirror` to [Mintlify](https://mintlify.com/) and set the documentation root directory to `/docs`.

---

## 8. Troubleshooting

- **Auth redirect fails after login:** Verify `NEXT_PUBLIC_APP_URL` matches the URL configured in Supabase **Authentication -> URL Configuration**.
- **Tracking jobs return empty results:** Confirm `PLATFORM_PROVIDER` (`cloro` or `anakin`) matches the API key set in `server/.env`.
- **Database tables missing:** Run `npx supabase db push` from the repository root after linking your Supabase project.
