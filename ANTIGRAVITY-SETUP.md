# Run OpenSEO in Antigravity — OrqadAI SEO

Project folder: /Users/zainulabideen/Downloads/Software/OPENSOURCE/OrqadAI SEO
App: OpenSEO v0.1.35 (every-app/open-seo) — keyword research, rank tracking, backlinks, site audits, AI visibility, MCP.

## Open it

1. Antigravity IDE is already installed and running on this Mac.
2. File → Open Folder… → select "OrqadAI SEO".
3. Trust the folder if asked. Wait for indexing to finish.
4. Terminal → New Terminal. It should open inside the project folder.

## Install and run (integrated terminal)

corepack enable
pnpm install --frozen-lockfile
pnpm run db:migrate:local
cp -n .env.example .env.local
pnpm run dev

- Node 20+ required; node is at /opt/homebrew/bin/node on this Mac.
- pnpm must be 10.30.1 (packageManager in package.json). Corepack activates it.
  If corepack is missing: npm install -g corepack && corepack enable
  Or directly: npm install -g pnpm@10.30.1
- pnpm run dev starts Vite. Open the localhost URL it prints in the terminal
  (check the terminal output for the exact port; do not assume).
- Alternative: pnpm dev:agents runs via portless at http://open-seo.localhost:1355

## Configure .env.local

Set these, then restart pnpm run dev:

AUTH_MODE=local_noauth
DATAFORSEO_API_KEY=<base64 of login:password>

Generate the key value yourself:
printf '%s' 'YOUR_LOGIN:YOUR_PASSWORD' | base64

Never paste the DataForSEO key, or any secret, into chat. Put it only in .env.local.
Without DataForSEO (or a treg token) the UI runs but keyword/backlink/rank data will not load.
Optional later: OPENROUTER_API_KEY, GOOGLE_MAPS_API_KEY, Google Search Console/Analytics OAuth.

## Give this task to the Antigravity agent

Paste into the Agent panel:

"Set up and run this OpenSEO project locally on this Mac. Read AGENTS.md, README.md, docs/LOCAL_DEVELOPMENT.md and SETUP-ORQAD.md first. Use pnpm 10.30.1 via corepack, run pnpm install --frozen-lockfile, pnpm run db:migrate:local, create .env.local from .env.example with AUTH_MODE=local_noauth, then start pnpm run dev and verify the localhost URL loads. Ask me for the DataForSEO API key value to put in .env.local — do not invent one, do not print secrets, do not deploy anywhere, do not commit or push. Report the exact local URL and anything still missing."

## Guardrails

- Local only for now. Do not run deploy, deploy:selfhost, wrangler deploy, or everyapp install without Zain's explicit go-ahead.
- AUTH_MODE=local_noauth is for this Mac only — never expose that instance to the internet.
- Docker and Cloudflare/EveryApp hosting are documented alternatives (docs/SELF_HOSTING_DOCKER.md, README), not the current path.
- First real use: create a project for orqadcrm.devmatesolutions.com, then keyword research for Dubai real estate CRM terms.
