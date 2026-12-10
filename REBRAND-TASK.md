# Orqad Rank — rebrand + easy SaaS onboarding: apply task

Product: **Orqad AI (Rank)** — AI-Powered Search Visibility. Tagline: "Be seen. Be found. Be chosen."
Style reference: https://orqadai.devmatesolutions.com/ and the live CRM landing — same fonts and premium outlook.
Brand: Plus Jakarta Sans only (800 headlines, tracking -3/-4%, sentence case), Cream #FFF9F1 ground, Ink #1B1A2E text/main buttons, Pixel Sky #5AB8FF, Sky Deep #1769AA text/links, Sky Tint #E3F1FF panels, Squad Violet #5B3DF5 tail/links, flat colour, pill labels/buttons, white rounded cards. No gradients/shadows/glows/robot imagery.

## What the patch does (orqad-rank-rebrand.patch, built against v0.1.35 e00d5d6 — same as this folder)

348 files:
1. **Name everywhere:** OpenSEO → Orqad Rank in app, marketing web, emails, titles, manifest (1,300+ occurrences). Internal identifiers, env vars, openseo.so/github URLs and MCP tool names untouched, so nothing breaks.
2. **Logo:** new Orqad lockup SVGs (Sky Pixel face, violet tail, orqad + AI + RANK pills, black/white versions) wired into Wordmark component (sidebar, auth, status screens).
3. **Icons:** Sky app-icon tile with white face + violet tail for favicon, Apple touch, Android/PWA icons, transparent logo. Manifest theme Sky, background Cream.
4. **Premium Orqad theme:** Plus Jakarta Sans loaded and set as app + Optic font; Cream background, Ink foreground/main buttons, Sky ring/highlights, Sky Tint sidebar, Sky Deep accents/links, Ink dark ground. Matches orqadai.devmatesolutions.com outlook.
5. **Easy SaaS onboarding:** existing post-signup wizard kept and made client-friendly — steps renamed "Your website → Google → Preferences → Finish", website step copy "Pixel will start your first audit and set up rank tracking. Takes under a minute.", first audit starts in background on save, Search Console/Analytics skippable, suggested domain prefilled from landing free check.
6. **Home market default:** new projects default to United Arab Emirates (location 2784, English) instead of United States.

## Apply (Antigravity terminal, in this folder)

git apply --whitespace=nowarn orqad-rank-rebrand.patch
pnpm run dev

Then verify, screenshot each:
- http://localhost:3001 — sidebar shows Orqad lockup, Cream/Sky theme, Plus Jakarta Sans, title "Orqad Rank", Sky favicon
- Sign-up / sign-in pages — Orqad lockup, premium Cream/Ink/Sky look like orqadai.devmatesolutions.com
- Onboarding (hosted mode sign-up, or /onboarding) — 4 steps, Your website first, UAE market preselected, skip works
- Dashboard, Keyword Research, Rank Tracking — no "OpenSEO" visible anywhere

If git apply reports conflicts, stop and report them; do not force. Do not deploy, commit or push without Zain's go-ahead. Do not change AUTH_MODE, .env.local, or DataForSEO settings in this task.

## SaaS onboarding — how it runs in production (next phase, not this patch)
AUTH_MODE=hosted (Better Auth email/password + Google, per-client organization auto-created, invitations, Autumn/Stripe credits), our DataForSEO key metered in credits, free first audit from landing domain field → sign-up → wizard above → progress dashboard. Full plan: SAAS-PLAN.md in this folder.
