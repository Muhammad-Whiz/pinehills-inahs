# One Nation Pakistan — Deployment Runbook (Dec 2026)

## Current state — LIVE and verified

- Production: Cloudflare Worker `one-nation-pakistan` on `1nationpakistan.org` (+ www).
- Database: **Cloudflare D1** `one-nation-db` (id `e4aeb84b-974b-4b74-8fbb-b9c4f28b95b0`), binding `DB`.
  - Migrated from Turso on 1 Dec 2026 because worker→Turso (AWS Tokyo) pipeline calls
    hung 25–45 s per query from Workers. D1 is same-account: every page now serves < 1 s.
  - All production data was dumped via a one-time gated route and imported to D1
    (users, page content, 19 journal posts, team, messages, 13 applications, 64 image metas).
- Bootstrap content applied to D1 (idempotent, ran once):
  - 6 sign-in accounts (admin/HR/members) — see `1NP-LOGIN-CREDENTIALS.md`
  - Leadership team rows with the NEW Mushtaq/Harmain Ghani photos
  - "Pioneer Night 2026" journal post (thumbnail + body image `/assets/pioneer-night.jpeg`)
  - Events (Pioneer Night) and site settings (contact links)
- The one-time `/api/bootstrap` route stays in the code but is permanently disabled:
  it requires the `BOOTSTRAP_TOKEN` worker secret which was deleted after use (verified 403).

## Local development

```bash
bun run dev          # port 3000 — uses db/custom.db (SQLite file) automatically
bun run lint
bunx tsc --noEmit
bunx prisma db push && bunx tsx scripts/seed.ts   # reset + reseed local DB
```

`src/lib/db.ts` resolves the client in order: D1 binding `DB` (production) →
Turso (`TURSO_*` env) → local SQLite file (`DATABASE_URL`).

## Deploy

```bash
export CLOUDFLARE_API_TOKEN=...   # token with Workers Scripts:Edit + D1:Edit
export CLOUDFLARE_ACCOUNT_ID=03718430ffdc4880529e6433bedde3c7
CI=1 bunx opennextjs-cloudflare build
npx wrangler deploy               # secrets persist; custom domains survive deploys
```

Config lives in `wrangler.jsonc` (worker name, assets binding `ASSETS`,
`send_email` binding `EMAIL_SENDER`, D1 binding `DB`, compatibility flags
`nodejs_compat`, `global_fetch_strictly_public`).

Existing worker secrets (JWT_SECRET, ADMIN_EMAIL/ADMIN_PASSWORD legacy, R2 keys,
EMAIL_SENDER, GOOGLE_*, OPENROUTER_API_KEY, TURSO_*) are preserved across deploys.

## Notes

- Old worker versions can be restored with `npx wrangler rollback` if ever needed.
- Turso secrets remain set but are unused by the site now (only a dormant fallback).
- Media: `/api/images` uploads store base64 in D1 `CmsImage.data` and are served by
  `/api/images/[id]/raw`; static assets ship with the deploy in `.open-next/assets`.

## Dec 2026 — Beauty & Power release (v2)

- **Themes**: Light (default) + Dark, toggle in the header (next-themes, class-based).
- **Stats**: 200+ Volunteers · 6+ Projects · 2 Cities · 83,320+ Lives Impacted
  (CMS-editable via Admin → Page Content → home/stats).
- **Site Settings**: maintenance mode toggle (CMS: Admin → Site Settings).
- **Announcement popup + campaign banner: RETIRED (Dec 2026)** — the popup,
  campaign banner, popup CMS panel and all Youth Club event content were fully
  removed at the owner's request (DB rows deleted, images deleted, code removed).
- **HR powers**: HR can now create/edit journal posts and upload media
  (Admin-only: deleting posts/images + accounts + page content).
  Middleware allows HR on `/api/admin/blog` and `/api/admin/images` only.
- **Login page**: dual portals — Admin "قوم و مقصد", HR "ایک" (same endpoint,
  cosmetic branding as requested; نصبَت → مقصد everywhere).
- **PWA**: manifest + icons (192/512/maskable) — installable, One Nation logo.
- **SEO**: metadata + OG/Twitter, NGO JSON-LD on home, sitemap.xml, robots.txt.
- **Security headers**: HSTS, nosniff, frame SAMEORIGIN, permissions-policy,
  referrer-policy (via next.config headers()).
- **Resilience**: DB reads wrapped in try/catch with fallbacks (prevents Error
  1101), error boundary auto-retries once, custom 404, maintenance mode toggle
  (Admin → Site Settings → Maintenance mode) with a branded maintenance page.
- **Instagram**: @1nation_pk in header, footer, floating dock. WhatsApp dock
  button (wa.me/923435707812) on every page.

## Dec 2026 — Youth Club event fully removed (owner request)

Every trace of the Youth Club Abbottabad event was removed from the One Nation
Pakistan website:

**Database (live scrub, done 8 Dec):**
- D1 (1nationpakistan.org): deleted `Event` row `event-youth-club-abbottabad`;
  blanked + disabled `event_popup`; set `popups` = `[]` → the announcement popup,
  campaign banner and event card no longer render on the live apex.
- Turso (one-nation-pk.vercel.app data): verified — no popup rows existed;
  created the missing `Event` table + seeded Pioneer Night (fixes a /events 500
  that predated this change); blog + page content scanned — zero Youth Club rows.

**Code (this repo, deployed to Vercel):**
- Deleted: `event-popup.tsx`, `popup-settings.ts`, `event-date.ts`,
  `campaign-banner.tsx`, `popup-panel.tsx` (admin), `/api/settings` popup route,
  `src/lib/yca/` (Youth Club Abbottabad registration lib), popup SQL/mjs scripts,
  all `/campaigns/youth-club-*` poster images, popup verification screenshots.
- Edited: `(site)/layout.tsx` + home page (popup/banner rendering removed),
  bootstrap + seed scripts (youth club seeds removed), events page (FAQ,
  metadata, keywords, OG image), root layout keywords (Youth Club + speaker
  names removed), projects page (Youth Development card re-imaged with the
  1NP 2nd-anniversary photo), admin login subtitle, events-panel placeholder,
  how-to guide (popup guide → Site Settings guide).
- Admin CMS: "Popup Settings" panel replaced by a "Site Settings" panel
  (maintenance mode toggle moved there).
- `/events` page + `/api/events` now fail-safe (never 500 on DB hiccups).
- New production deployment: one-nation-pk.vercel.app (verified clean).

**Pending — needs a fresh Cloudflare API token (old one revoked):**
The apex worker (`one-nation-pakistan`, 1nationpakistan.org) still runs the
Dec 1 build. Its visible popup/banner/event are already gone (DB scrub above),
but the old build's HTML still contains hardcoded Youth Club SEO metadata,
events-page FAQ text and the old OG image URL. One redeploy purges them:
`CI=1 bunx opennextjs-cloudflare build && npx wrangler deploy` (see Deploy above).
