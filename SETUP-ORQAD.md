# OpenSEO — OrqadAI SEO install

Fresh copy of https://github.com/every-app/open-seo.git (v0.1.35, commit e00d5d6, 9 Dec 2026), placed here 10 Dec 2026.
Open-source alternative to Semrush/Ahrefs: keyword research, rank tracking, competitor insights, backlinks, site audits, AI visibility, MCP + agent skills.

## Install — local development path (run in Terminal)

cd "/Users/zainulabideen/Downloads/Software/OPENSOURCE/OrqadAI SEO"
corepack enable
pnpm install --frozen-lockfile
pnpm run db:migrate:local
cp -n .env.example .env.local
pnpm run dev

Requirements: Node.js 20+ (node is at /opt/homebrew/bin/node on this Mac), pnpm 10.30.1 via Corepack (bundled through Node 24; install separately on Node 25+).
If corepack is missing: npm install -g corepack, then corepack enable. Or: npm install -g pnpm@10.30.1

## Configure .env.local before real data

- DATAFORSEO_API_KEY — required for SEO data. Base64-encoded login:password:
  printf '%s' 'YOUR_LOGIN:YOUR_PASSWORD' | base64
  Or use a treg token instead. Never paste the key in chat.
- AUTH_MODE=local_noauth — for normal local development on this Mac only.
- Optional: OPENROUTER_API_KEY (SAM conversations/summaries), GOOGLE_MAPS_API_KEY (Local SEO maps), Google Search Console/Analytics OAuth.

Without a DataForSEO key the app can run locally but keyword/backlink/rank data will not load. DataForSEO is pay-as-you-go, paid directly to them.

## Alternatives in this repo

- Docker self-hosting: docs/SELF_HOSTING_DOCKER.md (needs Docker, not currently on PATH on this Mac; dashboard http://localhost:3001)
- Cloudflare / EveryApp hosting: README Self-Hosting section (Cloudflare $5/month plan)
