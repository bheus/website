# Claude Project Guide

Read `AGENTS.md` before changing this project. It is the canonical, detailed handoff for product direction, architecture, validation, and deployment. The constraints below are the most important design decisions to preserve.

## Design Brief

- Build a minimalist, editorial landing page for Brendan Heussler's software consulting.
- The site should feel calm, capable, approachable, and down to earth through its design—not by literally calling Brendan "chill."
- Visible location copy should say **San Diego, California**.
- The warm sun, rolling hills, sage, clay, trails, and inland-valley atmosphere may be inspired by Poway, but **never say Poway on the site**.
- Do not advertise "available for work." Keep a simple **Contact me** section.
- Avoid generic SaaS styling, noisy effects, inflated language, and pushy sales copy.

## Voice

The copy in `src/App.jsx` is the source of truth for tone everywhere Brendan's name
appears — the site, invoices, and client emails. Metadata stays matter-of-fact.
`AGENTS.md` → **Voice and Tone** has the full guide.

- Serious about the work, light about himself: a straight setup with a turn ("I do
  serious software consulting *for fun.*").
- First person, spoken to "you," with contractions and short, plain sentences.
- Confident without hype: concrete claims, honest qualifiers kept, no buzzwords or urgency.
- Warm and inviting, never pushy ("Go on, tell me." "I'll take you seriously.").
- Wit belongs in headlines. Transactional text (errors, invoices, money) is clear first,
  with at most one light touch. No exclamation points or emoji.

## Work to Feature

Maintain the split between professional and personal projects:

- **TurboTax local stores and experts:** scalable discovery and profile infrastructure for hundreds of stores and thousands of experts serving local customers.
- **Certified Pickleball Player:** credentials, gear, community discovery, and match analysis.
- **Abraham:** a trading system that looks for strong companies having a bad day, reads the news before it buys, and beat the S&P 500 in historical testing. Keep the historical-testing qualifier, do not call it private, and link its CTA to the contact section.
- **GuiltySpark:** a log monitor/autonomous engineering tool that finds bugs and produces tested fixes.

The exact approved destinations and current copy are documented in `AGENTS.md` and implemented in `src/App.jsx`.

## Portrait

- Use `static/brendan-profile.webp` only as a compact circular headshot in the About section.
- Never make it a hero, full-height, or dominant desktop image.
- Preserve explicit square dimensions: 300px desktop, 230px tablet, and 180px mobile. Keep the combined portrait-and-copy block horizontally centered, with the desktop portrait aligned near the heading rather than the full copy column. These rules prevent the face from stretching into a tall oval or drifting toward the page edge.

## Privacy and Contact Form

- Never expose Brendan's email in HTML, JavaScript, metadata, `mailto:` links, screenshots, logs, or committed files.
- Keep contact delivery server-side through `/api/contact` and the Resend environment variables (`RESEND_API_KEY`, `CONTACT_TO`, `CONTACT_FROM`).
- Preserve the proof-of-work challenge, honeypot, timing check, origin validation, content validation, and rate limits.
- Never fake a successful send when delivery is unavailable. Resend returns failures in `error` instead of throwing; treat that as a 502.
- Real values belong only in an ignored `.env`; use `.env.example` as a template.
- Missing contact configuration currently produces the intentional "Contact delivery is temporarily unavailable" response. Configure the environment rather than bypassing it.

## Technical Guardrails

- Vite frontend with custom React and CSS; do not restore Gatsby or the retired minimal-blog theme.
- The build prerenders the page through `prerender.mjs`. Never let it degrade to a client-only shell.
- Head metadata lives in `index.html` as plain tags. Do not reintroduce `react-helmet`.
- Node 24 (active LTS) production server handles static files and the contact relay; do not assume nginx-only hosting.
- Dockerized preview is on host port 80 and container port 8080. The dev server uses port 5173.
- Always use `docker compose`, never `docker-compose`.
- Pushing to `master` autodeploys: CI publishes `ghcr.io/bheus/website:latest` and then triggers the Portainer `website` stack webhook on `apple-pi`.
- `docker-compose.yml` is deployed by Portainer by itself. Keep it free of `build:` and give every variable an inline default. Local `docker compose build` comes from `docker-compose.override.yml`.
- Do not deploy to `apple-pi` by hand unless Brendan explicitly requests it.
- Validate material changes with `git diff --check`, `npm run test:e2e` (see `AGENTS.md` → **Integration and Visual Tests**), a production build, desktop/mobile inspection, `/health`, and Lighthouse where appropriate.
- Deployment is autodeploy only; there is no `deploy.sh` fallback.

## Known Issues

`AGENTS.md` has a **Known Issues** section covering the brand link's label mismatch, a
mobile FCP regression, and the resolved Cloudflare cache override. Read it before assuming
a surprising measurement is new. The cache override was a Cloudflare zone setting, fixed
by Browser Cache TTL → *Respect Existing Headers*; if it ever returns, the fix is in the
dashboard — changing `server/index.js` will not help, and neither will fingerprinting the
affected files. `robots.txt` and `llms.txt` are fetched at fixed well-known paths and can
never be hashed; `favicon.ico` is probed at the root the same way.

If this file and `AGENTS.md` ever disagree, follow `AGENTS.md` and update this summary to match.
