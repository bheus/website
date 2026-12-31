# Agent Notes

This is the canonical product, design, and implementation brief for agents working on Brendan Heussler's personal consulting website. Preserve these decisions unless Brendan explicitly changes them.

## Product Direction

- This is a minimalist, single-page landing site for Brendan's software consulting and selected work.
- The experience should feel calm, capable, personal, and down to earth. Communicate that through restraint, spacing, color, typography, and landscape motifs—not by calling Brendan "chill."
- Brendan is based in **San Diego, California**. The visual atmosphere may draw from inland North County valleys: warm sun, rolling dry hills, trails, sage, clay, and quiet residential foothills.
- Never mention **Poway** in visible site copy. It is visual inspiration only.
- Do not say Brendan is "available for work." Use a straightforward **Contact me** section and let visitors initiate a conversation.
- Avoid generic startup/SaaS aesthetics, loud gradients, excessive animation, inflated claims, and sales-heavy prose.

## Current Visual System

- The page uses a warm editorial palette defined in `src/styles/site.css`: forest green, sage, cream, paper, sand, and clay.
- Landscape elements are made with CSS so the San Diego valley atmosphere stays subtle and fast-loading.
- Typography pairs a restrained system sans-serif with an editorial serif for selected accents.
- The layout should remain spacious and composed on desktop, then stack cleanly on mobile.
- Motion is quiet and optional. Respect `prefers-reduced-motion`.

### Profile image

- Use `static/brendan-profile.webp`, derived from Brendan's supplied illustrated portrait.
- Treat it as a small profile/headshot accent in the About section, never as a hero image or full-height desktop image.
- Keep the crop circular and explicitly square to prevent grid stretching.
- Current intended sizes are 300×300px desktop, 230×230px tablet, and 180×180px mobile. The centered two-column composition and `--portrait-size` rules in `src/styles/site.css` are intentional.
- On desktop, align the portrait near the heading rather than vertically centering it against the entire copy-and-values column.
- Preserve `object-fit: cover` and the current face-centered crop unless a replacement portrait is supplied.

## Voice and Tone

The copy in `src/App.jsx` is the source of truth for how Brendan sounds. Anything written
in his name — site copy, invoices, client emails, form messages — should read as
though it came from the same person.

- **Serious about the work, light about himself.** The signature move is a straight setup
  with a turn at the end: "I do serious software consulting *for fun.*" / "My friends call
  me Moose. And when your project is a bear, you need big ideas."
- **First person, spoken to "you."** Contractions, plain words, short sentences. It reads
  like Brendan talking across a table, not a firm addressing a client.
- **Confident without hype.** Claims are concrete ("hundreds of stores and thousands of
  expert profiles") and qualifiers stay in, however short the pitch ("In historical
  testing, it beat the S&P 500"). No superlatives, buzzwords, or urgency.
- **Warm and inviting, never pushy.** "Go on, tell me." "I'll take you seriously." The
  reader is invited to start a conversation, never sold to.
- **One image at a time.** Playful imagery (a knot to untangle, a bear of a project,
  finally closing your eyes) earns its place when it is short and not stacked with others.
- **Small asides are welcome** — an em dash, a parenthetical "(basically)" — but no
  exclamation points and no emoji.

Match the register to the moment:

- Headlines and introductions carry the wit.
- Transactional text — errors, confirmations, invoices, anything about money or dates —
  is clear first. It keeps the warmth (first person, plain words, an easy offer to reply)
  but at most one light touch, and never a joke about an amount owed or a deadline.
- Metadata and machine-facing text (meta and social tags, JSON-LD, `static/llms.txt`)
  stays plainly factual and third person, but must not contradict the site's claims or
  positioning.

Avoid: "Dear valued client," "leverage," "solutions," "synergy," "please do not hesitate,"
"available for work," and anything that sounds like a template.

Brendan is a software consultant, never an "independent" or "freelance" one: he still has
a day job, so positioning that implies full-time self-employment is inaccurate.

## Content Decisions

The homepage separates **Professional work** from **Personal work**.

### Professional work

1. **TurboTax local stores and experts**
   - Explain the scalable system for hundreds of stores and thousands of expert pages that connect local customers with tax services.
   - Example destination: `https://turbotax.intuit.com/local-tax-offices/ny/new-york/d51a4afe6691489aa78ee8793a6bc278/`
2. **Certified Pickleball Player**
   - Present it as a player platform spanning credentials, personalized gear, community discovery, and match analysis.
   - Destination: `https://www.certifiedpickleballplayer.com/`

### Personal work

1. **Abraham**
   - Describe it as a trading system that looks for strong companies having a bad day and
     reads the news before it buys. Keep it to an elevator pitch.
   - Entry/exit rules, indicators, and sizing are proprietary; keep them off the site.
   - The card's $32,359 and chart line are the 70/30 median from the 2018–2025 study in the
     Abraham repo (`docs/INVESTOR_FAQ_EXTERNAL.md`, `frontend/src/assets/strategy-spy.svg`).
     Update them together.
   - The current claim is that it beat the S&P 500 **in historical testing**; preserve that qualification.
   - Do not label Abraham "private" or dwell on its access model.
   - There is no public product link. Send interested visitors to the contact section with language such as "Contact me to learn more."
2. **GuiltySpark**
   - Describe it as a log-monitoring/autonomous engineering tool that finds bugs in context and turns incidents into tested fixes.
   - Destination: `https://guiltyspark.builtbybrendan.com/`

Keep the prose confident but plainspoken. The work itself should establish credibility.

## Contact and Privacy

- Never put Brendan's email address in client HTML, JavaScript, metadata, a `mailto:` URL, or other browser-delivered assets.
- The form posts to the same-origin `/api/contact` endpoint in `server/index.js`. Destination and sender addresses exist only in server environment variables.
- Preserve the current anti-bot layers: one-time challenge, client-side SHA-256 proof of work, minimum completion time, honeypot, same-origin validation, content checks, and per-IP rate limiting.
- Delivery goes through Resend's Node SDK. The SDK reports API failures in the returned `error` rather than throwing, so the send path checks it explicitly; an unchecked call would answer 200 for a message that was never sent.
- Do not replace failed delivery with a fake success response. A submission is successful only after Resend accepts it.
- Contact configuration belongs in an uncommitted `.env`, using `.env.example` as the template. Never commit, print, or expose real credentials.
- The required variables are `RESEND_API_KEY`, `CONTACT_TO`, and `CONTACT_FROM`. `CONTACT_FROM` has no fallback, because Resend only accepts a sender on a domain verified in the account. Without all three, a valid local submission intentionally returns HTTP 503 with "Contact delivery is temporarily unavailable."
- At the time these notes were written, neither this checkout nor `/home/bheussler/website` on `apple-pi` had a real `.env`; contact delivery still requires configuration.
- HTML responses use `no-cache, max-age=0, must-revalidate` so redesigns do not remain hidden behind stale HTML. Fingerprinted JS and CSS remain immutable.

## Architecture

- **Frontend:** Vite building a custom React static page. Gatsby was removed once the page stopped using any Gatsby API; the build is `vite build` plus an SSR pass.
- **Prerendering:** `prerender.mjs` renders `src/App.jsx` to markup and injects it into `public/index.html`. The page must not ship as a client-only shell — crawlers and social unfurlers would receive an empty root element.
- **Head metadata:** plain tags in `index.html`. `react-helmet` was removed; it never worked here, because `gatsby-plugin-react-helmet` was not installed and the head block never reached the static HTML.
- **Styling:** Custom CSS in `src/styles/site.css`; the old `@lekoarts/gatsby-theme-minimal-blog` UI is no longer used.
- **Production runtime:** Node 24 (LTS) serves the generated site and implements the protected contact relay. Production is no longer nginx-only.
- **Containerization:** Docker / Docker Compose.
- **Deployment target:** Raspberry Pi.

### Primary files

- `src/App.jsx` — homepage structure, copy, project cards, and contact form client logic
- `index.html` — document shell, title, description, Open Graph, and icon links
- `vite.config.js` / `prerender.mjs` — build configuration and the static prerender pass
- `src/styles/site.css` — responsive layout and visual system
- `static/brendan-profile.webp` — optimized portrait
- `server/index.js` — static server, cache/security headers, anti-bot validation, and Resend relay
- `static/llms.txt` — plain-language summary of the practice and the four projects, for LLM agents
- `static/og-image.jpg` — 1200x630 social card; regenerate with `tools/og-image/render.sh`
- `.env.example` — server-only contact configuration template
- `docker-compose.yml` — local/production container configuration
- `DEPLOYMENT.md` — Raspberry Pi deployment instructions

### Machine-readable surface

The page is a single HTML document, so everything an agent or crawler needs has to be
carried by that document plus a few static files.

- **Structured data:** one `application/ld+json` `@graph` in `index.html` — `WebSite`,
  `Person`, `ProfessionalService`, and one node per featured project. The
  `ProfessionalService` `contactPoint` carries the `#contact` URL and no address;
  keep it that way, since the email must never reach the client. Its `sameAs` links the
  Google Business Profile by Knowledge Graph ID (`kgmid=/g/11zx_bp1j2`), not the
  `share.google` shortlink, which only redirects to it.
- **`static/llms.txt`:** the `llms.txt` convention (note the plural filename). It repeats
  the site's positioning and project descriptions as plain Markdown so an agent does not
  have to infer them from layout. It states Abraham's historical-testing qualifier
  explicitly. Keep it in step with the copy in `src/App.jsx`.
- **Social cards:** full Open Graph and Twitter tag sets in `index.html`, pointing at
  `og-image.jpg` by absolute URL. JPEG rather than WebP because several unfurlers still
  fail to decode WebP. `tools/og-image/card.html` mirrors the hero and About visual
  system; if that system changes, re-render the card.
- **Landmarks and lists:** each `section` is named via `aria-labelledby` against its own
  heading, so it is exposed as a region rather than a generic container. The disciplines
  band, both project grids, and the About values are real `ul`/`li` lists. The separator
  dots in the band come from `.intro-band li + li::before`, and `gap: inherit` keeps that
  spacing in step with the band's own gap at every breakpoint.
- **Unknown paths return 404.** `serveStatic` still serves the prerendered page for an
  extensionless miss so a visitor on a stale link can navigate, but the status is 404, not
  200. Before this, every wrong URL answered 200 with the homepage and no crawler could
  tell a real route from a typo. If real routes are ever added, that fallback needs
  revisiting.
- **`robots.txt` allows everything,** including AI crawlers, which is the pre-existing
  behavior made explicit rather than a new decision. Naming `GPTBot`, `ClaudeBot`,
  `PerplexityBot`, or `CCBot` is Brendan's call, not a default to assume.

`og-image.jpg`, `llms.txt`, `robots.txt`, and `sitemap.xml` are all non-fingerprinted,
and three of them cannot be fingerprinted even in principle — see the Cloudflare entry in
**Known Issues** for why. The zone setting that makes their short TTL stick is now in
place, so replacing one of them propagates in about five minutes with no manual purge.

## Local Development and Validation

Both `Dockerfile` stages run Node 24, the active LTS line (Krypton). Node 26 exists but is
still Current; it becomes LTS in October 2026, which is the moment to reconsider the pin.
Node 24 clears Vite's floor for the build and the `resend` SDK's `>=20` floor for the
runtime, so `server/package.json` can track `^6.25.0` rather than an exact version.

```bash
npm install
npm run dev
```

The dev server runs at `http://localhost:5173`.

For the production container:

```bash
docker compose build
docker compose up -d
```

The Dockerized site is available at `http://localhost` on host port **80**; the Node process listens on container port **8080**.

Before handing off visual changes:

1. Run `git diff --check` and `npm run test:e2e`.
2. Run a production build, preferably `docker compose build`.
3. Restart with `docker compose up -d` when local preview should reflect the change.
4. Verify `http://127.0.0.1/health` returns `{"ok":true}`.
5. Inspect both desktop and mobile layouts. Measure critical image dimensions in the browser when a crop or stretching bug is involved.
6. Run Lighthouse for material frontend changes. The redesign previously reached 98 Performance and 100 Accessibility, Best Practices, and SEO; avoid regressions.

## Integration and Visual Tests

`npm run test:e2e` builds the site and runs the Playwright suite in `e2e/` against the
real production server (`server/index.js`), with a fake Resend (`e2e/fake-resend.mjs`)
reached through `RESEND_BASE_URL`. It covers the prerendered HTML, hydration, project
destinations, the privacy and location copy rules, the portrait size, the contact
form's success, failure, unconfigured, honeypot, timing and rate-limit paths, and
exact-pixel screenshots at desktop (1440×900) and phone (390×844) sizes.

- **Container only.** `e2e/run.sh` runs everything in the pinned
  `mcr.microsoft.com/playwright` linux/arm64 image, whose tag follows the
  `@playwright/test` version in `package-lock.json`. Baselines are exact, and Chromium
  rasterizes differently elsewhere, so `playwright.config.js` refuses to run on the host.
- **Approving a visual change.** A missing or different screenshot fails the run and is
  never written automatically. When a change is intended, run
  `npm run test:visual:update`, review the PNGs in `git diff`, and commit them. A full
  run fails if a baseline is no longer used by any test; delete it.
- **Reports.** `npm run test:e2e:report` opens the HTML report, including diffs.
- **When it runs.** CI (`.github/workflows/e2e.yml`) runs it only on Dependabot PRs. The
  pre-push hook runs it before any push that touches the site; enable it once per clone
  with `git config core.hooksPath .githooks`.

## Access Logging and Traffic Dashboard

`server/index.js` emits one JSON line per completed response to stdout. Alloy collects the
container's stdout into Loki under `{container="brendan-website"}`, where Loki's configured
30-day retention expires it automatically.

Fields: `t`, `method`, `path`, `status`, `ms`, `ip`, `country`, `host`, `ua`, `referer`, `ray`.

`ip` and `country` come from Cloudflare's `CF-Connecting-IP` and `CF-IPCountry` headers, which
survive the tunnel — the socket itself only ever sees the tunnel's address, so those headers are
the only way to see the real visitor. Logging visitor IPs is deliberate: user agents are trivially
spoofed, and the IP is the only stable way to tell one scanner cycling identities from a
distributed one, or to write a WAF rule against either. Loki is not exposed to the internet.

Set `ACCESS_LOG=false` to disable. It defaults to on, with an inline default in
`docker-compose.yml`.

`TRUST_PROXY` defaults to **true**, which is what makes both the access log and the contact
rate limiters see the real visitor. Behind the tunnel every request reaches the origin from
the same container address, so with it off the limiters key every visitor to one bucket and
a single submitter locks out the whole site — five submissions per hour, globally. Turn it
off only when the origin is reachable directly by untrusted clients, since a client that can
reach it without passing through Cloudflare can forge `CF-Connecting-IP` and evade the limit.

`grafana/website-traffic.json` imports into the homelab Grafana (Loki datasource) and breaks the
traffic down by class — Uptime Kuma, crawlers, scanners, and real browser page loads. Browser page
loads are counted by requests for the fingerprinted JS bundle, which only a real browser fetches;
HTML request counts are dominated by automated clients.

Note that Cloudflare serves fingerprinted assets from its edge cache (`max-age=300`), so the origin
undercounts asset requests. HTML is `cf-cache-status: DYNAMIC` and always reaches the origin, so
page-level numbers are complete.

## Docker Compose Command

**Always use Docker Compose V2:** `docker compose`, never the deprecated `docker-compose` command.

When updating scripts or documentation, preserve this command in `DEPLOYMENT.md` and other operational files.

## Deployment Notes

- Target host: `apple-pi` / `apple-pi.lan` (Raspberry Pi)
- User: `bheussler`
- Container name: `brendan-website`
- Public host port: 80
- Container port: 8080
- Orchestrated by the Portainer stack named `website` at <http://apple-pi.lan:9000>.
- Keep the contact and Resend values in the Portainer stack's environment variables, outside the Docker image and Git repository. An optional `.env` beside the compose file is still honored.

### Autodeploy

Pushing to `master` runs `.github/workflows/ci-release.yml`, which builds a native
arm64 image, publishes `ghcr.io/bheus/website:<sha>` and `:latest`, then POSTs the
Portainer stack webhook held in the `PORTAINER_WEBSITE_WEBHOOK` repository secret.
This mirrors the pipeline in the `guiltyspark` and `abraham` repositories.

Order matters: the webhook fires only after the image push, so Portainer never
redeploys onto a stale `:latest`. If the secret is absent the workflow still
publishes the image and simply skips the redeploy.

The secret must use the tunnel hostname `https://deploy.builtbybrendan.com/api/stacks/webhooks/<uuid>`,
not the `apple-pi.lan:9000` URL Portainer's UI displays — GitHub's runners cannot
resolve `apple-pi.lan`. Cloudflare exposes only that one path and 404s everything
else on the host, so the rest of the Portainer API stays unreachable.

Contact environment variables reach the container only on redeploy; saving them in
Portainer alone changes nothing. Delivery uses Resend, whose API key is shared with
the `guiltyspark` stack — rotating it means updating both.

`docker-compose.yml` is the file Portainer deploys, so it must stand alone — no
`build:` section, and every variable needs an inline default, because Portainer
supplies no `.env` and no override file. `docker-compose.override.yml` is local
only and is what keeps `docker compose build` working on a laptop.

There is no manual deployment path any more. `deploy.sh`, `Dockerfile.simple`, and
`.dockerignore.simple` were removed with the Gatsby migration: they bypassed Portainer
and left the host on an image no commit pointed at. Deploy by pushing to `master`.

## Known Issues

Open problems, each verified against production, plus one resolved entry kept for its
reasoning. None block deployment. Confirm a finding still reproduces before acting on it.

### Cloudflare overrode the origin's cache headers (resolved 2026-08-30)

Kept because the wrong fixes are still tempting and the reasoning is not visible in the
code.

Cloudflare's **Browser Cache TTL** zone setting rewrote the origin's `max-age=300` on
every non-fingerprinted asset — a year with `immutable` when first found, later 4 hours.
Either way, replacing `favicon.ico`, `og-image.jpg`, `robots.txt`, or any sibling left
visitors on the old copy long past the origin's intent. A new `favicon.ico` once sat
behind a 13-hour-old edge entry and needed a manual purge.

**The fix was in the Cloudflare dashboard:** Caching → Configuration → Browser Cache TTL
→ *Respect Existing Headers*. Page Rules and Cache Rules both override that zone setting,
so check them first if the override ever returns. Verify:

```bash
curl -sI https://builtbybrendan.com/favicon.ico | grep -i cache-control
```

It should report the origin's `max-age=300`. A `cf-cache-status: HIT` with a small `age`
is the edge cache on that same 300s TTL, which is correct and unrelated.

`server/index.js` was never the problem. It applies `immutable` only to files matching
`\.[a-f0-9]{8,}\.(js|css)$`, so hashed bundles are immutable and `favicon.ico`,
`apple-touch-icon.png`, `android-chrome-*`, `favicon-16x16.png`, `favicon-32x32.png`,
`site.webmanifest`, `brendan-profile.webp`, `og-image.jpg`, `robots.txt`, `llms.txt`,
and `sitemap.xml` are not. **Do not "fix" a recurrence there — the change would have no
effect.**

**Fingerprinting was considered and rejected.** It only works for files reached through a
reference in a document that itself revalidates. Our HTML is `no-cache, must-revalidate`,
so `og-image.jpg`, `site.webmanifest`, and the icon PNGs *could* be hashed — but
`robots.txt` and `llms.txt` cannot be, ever: crawlers and agents fetch those at a fixed,
well-known path, and a hashed name is a file nobody requests. `sitemap.xml` is hashable in
principle and pointless in practice, because it is discovered through `robots.txt`, which
is itself unhashable, and Search Console holds a registered URL. `favicon.ico` must also
stay at the root, because browsers probe `/favicon.ico` directly whether or not a `<link>`
points elsewhere. So fingerprinting would have covered a strict subset of the problem
while the zone setting covers all of it.

If fingerprinting is ever revisited for the social card alone — unfurl caches at LinkedIn
and Facebook are sticky in ways no origin header controls, so a fresh URL is the only
reliable way to force a re-fetch — note two things: files in `static/` are copied verbatim
by Vite's `publicDir` and are never hashed, so it needs a real step in `prerender.mjs`
(hash, rename in `public/`, rewrite the references in the built HTML); and the immutable
regex in `server/index.js` matches `js|css` only, so it would need widening or the hashed
file still goes out with `max-age=300`.

### Brand link label does not match its visible text

`label-content-name-mismatch` still fails on the header brand link. Its
`aria-label="BH — Brendan Heussler, home"` does not contain the visible text, because the
em dash breaks the match. Screen reader users hear a name that does not match what
sighted users read aloud. Lighthouse 12 gives the audit no weight, so desktop
accessibility scores 100 with it failing; fix it for the users, not the score.

The other long-standing failure, `color-contrast` on `.form-note`, was fixed when the
contact section's muted text moved to `--on-dark-muted`.

### Mobile First Contentful Paint is slower than the Gatsby build

Measured over three Lighthouse runs each, against production images:

| build | FCP | LCP |
|---|---|---|
| Gatsby | ~676 ms | 1.65–2.29 s |
| Vite | ~1055 ms | 1.66–1.81 s |

Consistent, not run noise. Performance still scores 100 on mobile (Gatsby fluctuated
98–100) and LCP is both better and steadier, so this is not a regression in the score.

Unexplained. The leading suspect is script placement: Vite hoists the module script
into `<head>`, where Gatsby emitted scripts at the end of `<body>`, so the preload
scanner begins fetching the bundle before first paint. Moving it in `prerender.mjs` was
drafted and reverted unmeasured — if picked up, measure it rather than assuming, since
module scripts are deferred and should not be render-blocking.

## Working Safely

- Preserve Brendan's unrelated uncommitted changes.
- Do not deploy to the Pi unless Brendan asks for deployment.
- Do not weaken the privacy or anti-bot behavior to make local demonstrations appear successful.
- If contact credentials are missing, explain the configuration requirement instead of inventing credentials or exposing an email address.
