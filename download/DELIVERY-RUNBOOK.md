# MUHAMMADWHIZ PORTFOLIO v2, DELIVERY RUNBOOK

Date: 2026-12-08. This replaces the old portfolio at muhammadwhiz.vercel.app.

## What was built

- Complete rebuild of muhammadwhiz.vercel.app in the Awwwards.com design language, done better than hifahtechnologies.com/portfolio/gbc.
- 40 projects verified live (liveness checked Dec 8), each inspected, screenshotted at retina quality (desktop + mobile + full page) and written up as a case study.
- Dead projects excluded per your instruction: horizon-smile, morah-jordana, project-7d5dg, and the my-project mirror (it only shows a database setup screen).
- Source lives at /home/z/mw-site (fully isolated from the 1NP project).
- Preview already live at: https://muhammadwhiz-archive-g644.zai-ai.site

## Pages shipped

| Route | What it is |
|---|---|
| / | Featured build hero, recent builds, stats band, collections, studio picks |
| /sites | Archive of all 40 with live filters (category, country, search) |
| /sites/[slug] | 40 case studies with meta, overview, challenge, features, full page + mobile gallery |
| /collections | 8 curated worlds |
| /about | Studio story, timeline, services |
| /contact | Working inquiry form (mailto), socials, FAQ JSON-LD |
| 404 | Branded not-found page |

## SEO layer (so Google, Fiverr search, YouTube search and AI can find it)

- Metadata + canonical + OG/Twitter cards on every page
- JSON-LD: Person (sameAs GitHub, LinkedIn, Fiverr, YouTube), WebSite + SearchAction, ItemList of 40 projects, CreativeWork + BreadcrumbList per case study, FAQPage
- sitemap.xml (45 URLs), robots.txt, llms.txt (AI-readable summary of all 40 projects)
- rel="me" link to github.com/Muhammad-Whiz on every page
- Per-project OG images at /og/[slug].jpg (1200x630, platform-safe JPEG)

## Deploy to muhammadwhiz.vercel.app (the real site)

Option A, GitHub flow (recommended, matches your dashboard):

1. Create repo `muhammadwhiz` under github.com/Muhammad-Whiz (private is fine).
2. From the sandbox these commands publish it (ask me and I will run them with a token, or run locally yourself):

```
cd /home/z/mw-site
git init -b main
git add -A
git commit -m "muhammadwhiz portfolio v2: 40 verified live builds, awwwards grade design, full seo"
git remote add origin https://github.com/Muhammad-Whiz/muhammadwhiz.git
git push -u origin main
```

3. In Vercel, open the `muhammadwhiz` project, connect the new repo, Framework preset: Next.js (auto-detected), no env vars needed, Deploy.
4. muhammadwhiz.vercel.app serves the new site on the next build.

Option B, Vercel CLI:

```
cd /home/z/mw-site
bunx vercel --prod
```

## Post-deploy checklist (5 minutes)

1. Google Search Console: submit https://muhammadwhiz.vercel.app/sitemap.xml
2. Bing Webmaster Tools: import the site, submit the same sitemap
3. LinkedIn/GitHub profile link https://muhammadwhiz.vercel.app
4. Fiverr profile: add the site URL to gigs and profile description
5. YouTube channel description: add the site URL
6. Ask any AI (ChatGPT, Gemini, Claude) "who is Muhammad Whiz web developer" after llms.txt is indexed; also link the site from your GitHub profile README so models pick it up

## Notes

- The preview link uses a small "Made in Z.ai" badge. The Vercel deployment has no badge.
- Registry of truth: src/data/projects.ts. Update copy or add projects there; everything else derives.
- Screenshot capture tooling: tools/mw-shots/shoot.mjs (re-run any time projects update).
