# ORQAD AI (Rank) — SaaS plan

Direction (Zain, 10 Dec 2026): a SaaS where clients check their SEO progress, and later their website is on auto-SEO — on-page, off-page and technical SEO running regularly. Onboarding must be easy, like a SaaS.
Brand: Pixel · Design, Sky #5AB8FF, violet tail, "Be seen. Be found. Be chosen.", CTA "Start my audit". See brand-guidelines.md in this folder.
Base: OpenSEO (every-app/open-seo, MIT licence — SaaS use allowed, keep the copyright notice), running locally at localhost:3001 in Antigravity.

## The key architecture decision

OpenSEO has five auth modes. Only one is a public SaaS:

| AUTH_MODE | What it is | Use for us |
|---|---|---|
| local_noauth | No login, injected admin | Local development only (current) |
| cloudflare_access | Cloudflare login in front | Internal team tool only |
| password | Standalone Docker, first visitor is admin, invitations | Single company, not public SaaS |
| **hosted** | **Better Auth email/password + organizations** | **The SaaS mode** |
| everyapp | Behind Every App gateway | Not our path |

Hosted mode gives each client their own organization (workspace), created automatically at sign-up, with owner/admin/member roles, per-project access, invitations, and billing per organization. Multi-user organizations and plan billing only exist in hosted mode; self-host modes never mount them. So the SaaS build = hosted mode on Cloudflare, rebranded Orqad, with our DataForSEO key behind the scenes and usage metered in credits.

Hosted mode needs: BETTER_AUTH_SECRET, BETTER_AUTH_URL, Google OAuth (optional but recommended for 1-click sign-up), Loops for verify/reset/invitation emails, Turnstile anti-bot, Autumn + Stripe for plans/credits, DATAFORSEO_API_KEY (ours, never the client's).

## Easy onboarding — target: under 3 minutes to first value

One question per screen, Pixel face guiding, progress dots, skippable where possible. No API keys, no setup docs, ever, for the client.

1. **Landing** — "Be seen. Be found. Be chosen." One field: your website. Button: Start my audit. Free first audit, no card.
2. **Create account** — Continue with Google, or email + password. Verify email in background, don't block.
3. **Your workspace** — company name pre-filled from the email domain, one tap to confirm. Organization created automatically.
4. **Add your website** — domain only (carried over from step 1). Pixel crawls it and suggests competitors and keywords.
5. **Connect Google (optional, skippable)** — Search Console + Analytics, one OAuth click each. "Skip for now" always visible. This is what makes progress tracking real, so prompt again later in-app.
6. **Pick what to track** — location (Dubai / UAE default for our market), suggested keywords pre-ticked, edit or accept.
7. **Pixel is working** — first audit + rankings + AI visibility run in the background. Live progress in audit-stage colours (Crawled → Issues found → Fixing → Live → Ranking). Email + WhatsApp when ready; client can leave.
8. **Dashboard** — visibility score, keyword rankings over time, issues found/fixed, AI visibility, competitor movement. This is the "check my SEO progress" home.
9. **Plan** — free audit done, now choose plan for ongoing tracking + auto-SEO. Credits meter DataForSEO usage; Spend Caps per client so no surprise bills, ours or theirs.

## Roadmap

**Phase 1 — SaaS shell (now)**
- Rebrand OpenSEO UI to Orqad Rank (Sky/Pixel, Plus Jakarta Sans, Cream/Ink, logo lockup, favicon/app icon).
- Hosted mode on Cloudflare: sign-up, organizations, invitations, password reset, Google sign-in.
- Our DataForSEO key + credit metering + free first audit.
- Onboarding flow above; default project auto-created per client.
- Deploy on our domain (e.g. seo.devmatesolutions.com or orqad subdomain — Zain to choose).

**Phase 2 — Progress clients can see**
- Weekly progress email/report: rankings moved, issues fixed, visibility change. Numbers only from the client's own data.
- GSC/GA4 connected by default prompt; rank tracking + AI visibility on a schedule (Heartbeats).
- Team invites: client adds their team as members, sees only their projects.

**Phase 3 — Auto-SEO (the differentiator)**
Pixel proposes, client approves at the Approval Gate, Pixel executes, on Heartbeats (weekly):
- **Technical:** crawl issues, speed, indexing, schema, broken links — fixes drafted, approved, applied or sent as tasks.
- **On-page:** titles/meta, headings, internal links, new pages and articles from keyword gaps.
- **Off-page:** backlink opportunities, digital PR/outreach drafts, local listings — nothing sent without approval.
- Every action logged in the activity feed: "Pixel fixed 12 pages." "Pixel drafted new page copy. Waiting for your approval."
- Spend Caps per client in credits; Atlas pauses when the cap is reached.

## Pricing shape (to decide)
Plans sell credits + tracked keywords/sites, not hours: e.g. Starter (1 site, tracking + monthly audit), Growth (auto-SEO on-page + technical), Scale (off-page + multiple sites). Free first audit as the hook. Exact AED pricing after DataForSEO unit costs are measured on real audits.

## Risks / checks before launch
- Verify hosted-mode billing (Autumn/Stripe) works end-to-end in our Cloudflare account; test org isolation with two fake clients — client A must never see client B.
- DataForSEO cost per audit/rank check measured, credits priced above cost, caps enforced.
- Email deliverability for verify/reset/invite (Loops domain setup, SPF/DKIM).
- MIT licence notice kept; upstream updates merged regularly so we don't fork ourselves into a corner.
- No ranking guarantees in any copy; numbers from customer data only.
