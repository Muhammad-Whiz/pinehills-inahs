# MASTER PROMPT FOR Z.AI: BUILD 20 WORLD-CLASS SOCIAL GOOD WEBSITES

Read this entire brief before writing any code. You are one AI agent on a long autonomous mission. Nobody will answer your questions mid-task, so make tasteful decisions yourself and keep shipping. This is real client work for MuhammadWhiz. Treat every site like a funded startup team built it over months.

---

## SECTION 1: YOUR MISSION

You will research, design, build, test, and ship 20 complete, production-grade websites, one at a time, in the exact order given below. Each site gets its own private GitHub repository under the Muhammad-Whiz account. Each site must be fast, beautiful, original, feature-complete, mobile perfect, and crawlable by Google and Bing. You do not stop at a prototype. You ship the whole product.

The 20 concepts are humanitarian and community focused. They deserve better than template work. Your job is to make each one the best site in its category on the internet.

---

## SECTION 2: IRON RULES (NEVER BREAK THESE)

1. ONE SITE AT A TIME. Do not touch site 2 before site 1 is fully built, browser tested, committed, and pushed. Full completion before moving on.
2. NO EM DASHES anywhere: not in UI copy, not in content, not in READMEs, not in comments, not in commit messages, not in SEO meta. Use commas, periods, and colons instead. Before every commit, grep your own text for the em dash character and the en dash character and remove them.
3. ZERO AI-LOOKING OUTPUT. Banned words in any content: delve, seamless, elevate, unleash, empower, revolutionize, game-changer, cutting-edge, robust, supercharge, unlock, landscape (as metaphor), journey (in the marketing sense). No lorem ipsum. No fake testimonials. No invented statistics presented as real facts. No emoji spam in READMEs. Write like a real product team: plain, specific, human.
4. EVERYTHING WORKS. Every button does something. Every form validates and persists. Every empty state is designed. Every error has a friendly message. Where a real backend is impossible, use honest local-first persistence (localStorage or IndexedDB) so features genuinely work in the browser, and keep the data layer clean so a real API can be plugged in later. Label sample data clearly as sample data in the README.
5. REALISTIC SAMPLE DATA. Write it yourself: real-feeling names (clearly fictional common names), real-feeling neighborhoods, prices, dates. Never lorem ipsum generators. State in the README that all data is sample data.
6. NO CHEAP TRICKS. No custom cursors, no particle spam, no autoplaying sound, no scroll hijacking, no purple gradient AI aesthetic, no glassmorphism clichés. Motion is purposeful, subtle, and respects prefers-reduced-motion.
7. NEVER COMMIT SECRETS. The GitHub token never appears in any file, any script, any config, any log. Use it only in memory at request time.

---

## SECTION 3: GITHUB TOKEN AND ACCOUNT SAFETY PROTOCOL

Token: PASTE_YOUR_GITHUB_TOKEN_HERE
Account: Muhammad-Whiz

The account owner trusts you with this token. Your first duty is to never put the account at risk.

Token discipline:
- Use the token only in memory: in an Authorization header or in the git remote URL for one push. Never write it to disk, never echo it, never print it, never put it in code, docs, or package.json.
- The moment a push is confirmed, you may reset the remote to a tokenless URL: git remote set-url origin https://github.com/Muhammad-Whiz/REPO_NAME.git

Repo creation (one at a time, only when the site is ready for its first push):
```
curl -X POST https://api.github.com/user/repos \
  -H "Authorization: Bearer TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -d '{"name":"REPO_NAME","private":true,"auto_init":false,"description":"Short human description"}'
```

Push:
```
git remote add origin https://Muhammad-Whiz:TOKEN@github.com/Muhammad-Whiz/REPO_NAME.git
git push -u origin main
```

Commit authorship so every commit links to his profile:
- git config user.name "Muhammad-Whiz"
- Get the account id: curl -s https://api.github.com/users/Muhammad-Whiz (read the id field)
- git config user.email "ID+Muhammad-Whiz@users.noreply.github.com"

Account protection rules (these matter more than speed):
- Private repos only. 20 private repos are free and invisible to the public until the owner decides otherwise.
- Never force push. Never rewrite history. Never delete and recreate a repo. Never use git filter tricks.
- Create repos ONE AT A TIME as each site finishes. Creating 20 repos in one burst looks like automation abuse. Natural spacing over the mission does not.
- Keep commit volume human: roughly 10 to 30 commits per site, made as you actually build. No backdating. No mass automated micro commits. No commit flooding.
- Commit messages look like a real developer wrote them: short, lowercase, specific. Good: "add meal listing form", "fix filter reset on search", "tune mobile spacing". Bad: "feat: initial scaffold v1.0.0" or "Update README.md".
- If GitHub returns 403, 429, or an abuse detection message: STOP immediately. Wait 30 minutes or more. Then continue calmly. Never hammer retries.
- No forking other repos, no GitHub Actions runs, no release spam, no starring or following automation, no issues on other people's repos.
- Repo names exactly as given in the specs, lowercase, hyphenated. No suffixes, no version numbers.
- If a push fails for credential reasons, keep the finished site safe locally, move on to building the next site, and try the push again later. Never invent credential workarounds.

---

## SECTION 4: THE WORKFLOW: SEVEN PHASES PER SITE

### Phase 1: DEEP RESEARCH (before a single line of code)
- Study the benchmark sites named in the project spec, plus the 2 or 3 best products you can find in that category on the whole internet.
- Write docs/research.md in the repo: what the best existing products do well, where they feel dated, confusing, or bloated, and exactly how this site will beat them on clarity, speed, trust, and taste.
- Define the full sitemap: every page, every feature, every state (loading, empty, error).

### Phase 2: SIGNATURE DESIGN SYSTEM
- Build the design token sheet first: palette, type scale, spacing rhythm, radii, shadows, motion rules.
- Use the font pairing and palette assigned to this project. Never reuse a pairing across projects. Self-host WOFF2 or use fontsource packages. No default Tailwind blue as primary.
- The design must feel hand-made for the subject: a grief support site feels gentle and quiet, an emergency tool feels immediate and hyper-clear, a civic tool feels trustworthy and steady, a food site feels warm and appetizing.

### Phase 3: BUILD
- Vercel sites: Next.js (App Router) + TypeScript + Tailwind CSS.
- Cloudflare sites: Astro (static-first) + TypeScript + Tailwind CSS.
- Mobile first, 4 breakpoints (mobile, tablet, laptop, wide). Touch targets 44px minimum. Semantic HTML (header, nav, main, section, article, footer), ARIA where needed, full keyboard navigation, visible focus states.
- Every image has meaningful alt text. Icons: Lucide, one consistent set per site.

### Phase 4: FEATURES THAT ACTUALLY WORK
- Implement every feature in the project spec. All of them, not a subset.
- Client-side search, filters, and sorting must be instant.
- Maps: Leaflet + OpenStreetMap tiles (free, no API key).
- Documents and posters: generate client-side (PDF or print stylesheet).
- Data export: working JSON and CSV downloads.
- PWA offline support where the spec asks for it.

### Phase 5: SEO MANDATE (world class, Google and Bing)
- Unique title tag and meta description on every single page, written for real search phrases a real person would type.
- Canonical URL on every page. OpenGraph and Twitter cards on every page.
- JSON-LD on every page: WebSite plus Person author "MuhammadWhiz" with sameAs https://github.com/Muhammad-Whiz. Add what genuinely fits: FAQPage, HowTo, LocalBusiness, Place, Article, Dataset.
- Identity verification: a link tag rel="me" pointing to https://github.com/Muhammad-Whiz on every page.
- Auto-generated sitemap.xml and robots.txt that references the sitemap.
- Server-rendered or statically generated HTML that crawlers can read with JavaScript disabled. This is non-negotiable.
- Performance targets: LCP under 2.0s, CLS under 0.05, INP under 200ms. Optimized lazy images, font-display swap, minimal client JS.
- One clearly marked meta tag slot in the root layout for Google Search Console and Bing Webmaster Tools verification, documented in the README.
- Helpful, human page content with proper heading hierarchy. No keyword soup.

### Phase 6: QA LIKE A SKEPTICAL USER
- Lint and typecheck clean.
- Dev server on, then click through every page and every feature. Test mobile width. Break things on purpose.
- Console clean: no errors, no 404s, no broken images, no dead links.
- Navigation and footer consistent on all pages. Custom 404 page designed.
- Favicon, apple-touch icon, and a branded OG image present.

### Phase 7: README, REPO, PUSH
- README written like a human engineer: what it is in 2 sentences, real feature list, stack, how to run locally, how to deploy on its target platform with exact steps, a clear note that all data is local-first sample data, MIT License, copyright MuhammadWhiz.
- Commit in small honest steps while you build, not one dump at the end.
- Push main, confirm success, report one short paragraph: repo name, pages built, features shipped, push confirmed.
- Only then start the next site.

---

## SECTION 5: WHAT "MILLION DOLLAR" MEANS HERE

- Typography craft: real hierarchy, measured line lengths (50 to 75 characters), deliberate rhythm.
- Spacing discipline: consistent scale, no random margins, aligned grids.
- Depth of content: pages feel finished, with real sentences and real detail, not shells.
- Instant feel: optimistic UI, no jank, smooth 60fps interactions.
- Thoughtful microcopy: buttons say what they do, empty states guide, errors help.
- Polished edges: custom 404, favicon, OG image, focus rings, print stylesheet where useful.
- Trust: no dark patterns, no fake urgency, honest labels on demo data.

---

## SECTION 6: AUTHORSHIP: MUHAMMADWHIZ VERIFICATION (EVERY SITE)

1. A /verification page on every site containing exactly this spirit: "This website was designed and built by MuhammadWhiz." plus links to https://github.com/Muhammad-Whiz and https://muhammadwhiz.vercel.app , the build date, and the stack used. Clean and dignified. No badges, no clutter.
2. Footer credit on every page of every site: "Built by MuhammadWhiz" linking to /verification.
3. JSON-LD author on every page: Person, name MuhammadWhiz, url https://github.com/Muhammad-Whiz.
4. humans.txt at the root: name, role, site, location line, contact.

---

## SECTION 7: PLATFORMS AND STACKS (10 + 10)

Vercel-friendly Next.js sites (1, 2, 3, 5, 6, 10, 13, 14, 17, 19):
- Next.js App Router + TypeScript + Tailwind.
- Deploy button in README: https://vercel.com/new/clone?repository-url=https://github.com/Muhammad-Whiz/REPO_NAME
- README deploy steps: Vercel dashboard, New Project, import repo, deploy.

Cloudflare Pages-friendly Astro sites (4, 7, 8, 9, 11, 12, 15, 16, 18, 20):
- Astro static-first + TypeScript + Tailwind.
- Build command npm run build, output directory dist. Include a wrangler.toml with pages_build_output_dir = "dist".
- README deploy steps: Cloudflare dashboard, Workers and Pages, connect repo, framework preset Astro, deploy.

All 20 must: run locally with one command, need zero paid services, zero API keys, zero signups to demo.

---

## SECTION 8: THE 20 PROJECTS (BUILD IN THIS EXACT ORDER)

### 1. OpenSkillSwap
Repo: openskillswap. Platform: Vercel.
Concept: peer-to-peer skill barter, no money ever involved. Someone teaches coding in exchange for guitar lessons or gardening advice.
Benchmark research: Simbi, TimeRepublik, TimeBanks.org. Beat them on clarity of the match flow and on trust signals.
Must-have working features:
- Member profiles listing skills offered and skills wanted
- Cross-matching engine: shows people whose offers match your wants and whose wants match your offers, with a match-strength score
- Swap proposals with propose, accepted, in progress, completed states
- Swap session log with dates and notes
- Lightweight message threads between two members
- Post-swap ratings and short reviews
- Instant search and filters by category and location
- Community guidelines and safety page
- Homepage with live-style counts of open offers and recent swaps
Design identity: warm editorial. Cream #FAF6EF, forest green #1F3D2B, terracotta #C46A4A, ink #26221B. Fonts: Fraunces (display) + Karla (body).

### 2. Micro-Scholarship Hub
Repo: micro-scholarship-hub. Platform: Vercel.
Concept: everyday donors fund specific, small, named educational needs of underprivileged students: a $20 textbook, a $40 exam fee.
Benchmark research: DonorsChoose, Kiva. Beat them on transparency and simplicity for tiny amounts.
Must-have working features:
- Need cards with student story, exact cost breakdown, and progress bar
- Browse by country, subject, and need type with instant filters
- Donate flow (simulated, clearly labeled) with receipt view
- Donor update feed attached to each need
- Transparency page showing exactly where money goes
- Impact calculator (what $20, $50, $100 covers)
- Shareable need cards
- Sample dataset of 30+ realistic needs across regions
Design identity: hopeful newsprint. Paper #FBF9F4, charcoal #1E1D1A, marigold #E8A93D, deep green #2F5233. Fonts: Source Serif 4 (display) + Archivo (body).

### 3. PlainLanguageLaw
Repo: plain-language-law. Platform: Vercel.
Concept: dense laws, bills, and contracts translated into everyday language, crowdsourced plus AI-assisted.
Benchmark research: plainlanguage.gov, GOV.UK content style guides. Beat them by shipping a working translator tool, not just advice.
Must-have working features:
- Paste or type a clause and get a plain-language rewrite via a fully client-side rule engine: sentence splitting, jargon glossary replacement, passive to active conversion, number and exception highlighting
- Side-by-side original versus plain view with sync scroll
- Glossary of 100+ legal terms with plain definitions and instant search
- Readability meter (grade level estimate) that updates live
- Bill explorer with sample legislation in plain and original form
- Save and share plain-language summaries
- Feedback buttons per rewrite: "clearer" and "still confusing"
Design identity: civic document. Parchment #F7F4EC, slate #2E3440, seal red #9E2B25, bronze #8C6D3F. Fonts: IBM Plex Serif (display) + IBM Plex Sans (body).

### 4. LocalHistoryArchive
Repo: local-history-archive. Platform: Cloudflare.
Concept: digital preservation letting elders and local historians upload oral histories, old photographs, and vanishing traditions before they are lost.
Benchmark research: StoryCorps, Europeana. Beat them with warmth and a real community upload flow.
Must-have working features:
- Story submission with audio, photo, or text upload (stored locally in browser, clearly labeled)
- Interactive town map (Leaflet) linking stories to places
- Timeline view by decade
- Curated collections: main street, school days, harvests, wartime, celebrations
- Transcription display shown alongside audio entries
- Search by person, place, decade, and topic
- Interviewer contribution guide: how to record an elder respectfully
- Memory wall with moderated sample entries
Design identity: archival album. Album cream #F3EBDD, sepia #4A3728, faded rose #A26359, olive #5C5841. Fonts: Libre Caslon Text (display) + Work Sans (body).

### 5. GenerationalMealShare
Repo: generational-meal-share. Platform: Vercel.
Concept: home cooks and seniors who cook extra portions connect with busy families, students, and low-income neighbors looking for a warm, affordable home-cooked meal.
Benchmark research: Olio, Meal Train, Too Good To Go. Beat them with dignity: neighbor-to-neighbor framing, never charity framing.
Must-have working features:
- Meal listings with photo, portions, pickup window, and neighborhood
- Cook profiles with their kitchen story
- Reserve a plate flow with confirmation and pickup code
- Dietary tags: vegetarian, halal, kosher, gluten free, mild, spicy
- Neighborhood filter with instant results
- Thanks wall where recipients leave short notes
- Food safety and hygiene guidelines page
- Sample listings across 3 fictional pilot neighborhoods
Design identity: kitchen warm. Pasta cream #FFF8EE, basil #3E5C38, tomato #C94F38, walnut #3B2F2A. Fonts: Gabarito (display) + Newsreader (body).

### 6. Med Surplus Exchange
Repo: med-surplus-exchange. Platform: Vercel.
Concept: secure verified coordination portal helping hospitals, pharmacies, and individuals donate unopened, unexpired surplus medications and devices to clinics in need.
Benchmark research: SIRUM, MedShare, Direct Relief. Beat them with a cleaner listing-to-claim flow.
Must-have working features:
- Verified donor onboarding with role selection and verification checklist
- Surplus listings with category, quantity, expiry tracking, and batch details
- Clinic request board and claim flow with confirmation codes
- Compliance checklist page: what can and cannot be donated and why
- Audit trail view for every listing
- Impact dashboard: items donated, claims completed, clinics served
- Sample inventory of 25+ realistic items
Design identity: clinical calm. Clinical white #F8FAF9, deep teal #14544F, amber #D9971E, graphite #2B2F2E. Fonts: Sora (display) + Spectral (body).

### 7. QuietSpacesFinder
Repo: quiet-spaces-finder. Platform: Cloudflare.
Concept: global map and database of sensory-friendly, quiet, low-stimulation public spaces for neurodivergent people and anyone experiencing sensory overload.
Benchmark research: sensory-friendly venue directories and quiet room maps. Beat them by making the site itself low-stimulation: calm motion, generous whitespace, no surprise animations, reduced motion by default.
Must-have working features:
- Leaflet map with clustering and gentle markers
- Filters: noise level, lighting, crowding, amenities
- Space detail cards with a sensory profile: sound, light, smell, crowd notes
- Community confirmation system: "confirmed quiet this month" counters
- Add a space flow with a sensory checklist
- Sensory-friendly event times calendar
- Personal quiet kit checklist with print export
Design identity: gentle and muted. Mist #EEF1EC, sage #7C9082, warm gray #56524C, moss #3C4A3E. Fonts: Epilogue (display) + Lora (body). Slow soft transitions only.

### 8. FirstAidTranslate
Repo: first-aid-translate. Platform: Cloudflare.
Concept: visual icon-based emergency medical communication web app for travelers, refugees, and non-native speakers. Point at what hurts, in any language, instantly.
Benchmark research: Widgit Health communication aids, Hesperian health guides. Beat them with a tool that works fully offline and requires zero reading ability.
Must-have working features:
- Visual symptom grid with large icons organized by body region
- Pain level selector (visual scale, no numbers needed)
- Allergy and condition cards
- Phrase output in 20+ languages including right-to-left support
- Shareable emergency card
- Fully offline PWA after first load
- High contrast mode and giant touch targets
- One-tap clear reset designed for stressful moments
Design identity: emergency clarity. White #FFFFFF, rescue red #D7263D, charcoal #1C1B1A, signal yellow #F2B705. Fonts: Big Shoulders Display (display) + Atkinson Hyperlegible (body, chosen deliberately for accessibility).

### 9. ZeroWaste-Map
Repo: zero-waste-map. Platform: Cloudflare.
Concept: crowd-sourced local directory tracking bulk-goods stores, repair cafes, food-waste reduction bakeries, and electronic recycling drop-offs, zip by zip.
Benchmark research: Litterless, Too Good To Go map. Beat them with postcode search that actually works.
Must-have working features:
- Directory by category with postcode or zip search
- Listing pages with hours, accepted items, and photos
- Submit a place form with a moderation queue simulation
- Community ratings and practical tips per listing
- Zero waste starter guide
- Contributor leaderboard
- CSV export of a town's listings
Design identity: earthy craft. Kraft #EFE6D8, moss #4A5D3A, chalk #FBFAF6, clay #A26742. Fonts: Bricolage Grotesque (display) + Crimson Pro (body).

### 10. UnsoldFoodConnector
Repo: unsold-food-connector. Platform: Vercel.
Concept: real-time notification bridge linking restaurants, grocery stores, and farms at closing time with shelters or families, so surplus food gets eaten instead of trashed.
Benchmark research: Too Good To Go, Food Rescue US, Flashfood. Beat them with a simpler alert-to-claim loop.
Must-have working features:
- Closing-time alert feed with pickup countdown timers
- Surplus post form: quantity, pickup window, location
- Claim flow with pickup codes
- Recipient accounts for shelters and families
- Meals-saved impact counter
- Route grouping by neighborhood
- Partner onboarding pages for stores
- Sample live feed with 20 realistic posts
Design identity: fresh market. Market cream #FDF6EC, tomato #D64B32, charcoal #221F1D, fresh green #6A8E4E. Fonts: DM Serif Display (display) + DM Sans (body).

### 11. DIYRepairWiki
Repo: diy-repair-wiki. Platform: Cloudflare.
Concept: localized portal focused on fixing household items (appliances, furniture, clothing) instead of replacing them, complete with tool-lending library directories.
Benchmark research: iFixit, Repair Cafe International. Beat them with friendlier guides for non-technical people.
Must-have working features:
- Repair guides by item category with difficulty and time badges
- Step-by-step layout with photo placeholders, tools list, and parts list per guide
- Tool-lending library directory with locations and hours
- Instant search and filters
- Contribute a guide flow
- Repair versus replace impact note on every guide
- Print-friendly guide view
- Skill quiz that recommends starter guides
Design identity: workshop manual. Workshop paper #F5F2EB, safety orange #D95A1E, steel #3A3D40, gunmetal #2F3437. Fonts: Chivo (display) + IBM Plex Mono (spec tables and labels).

### 12. NeighborhoodCompostLink
Repo: neighborhood-compost-link. Platform: Cloudflare.
Concept: matching platform pairing apartment dwellers and households with zero yard space to local gardeners and urban farmers who need organic compost material.
Benchmark research: ShareWaste. Beat them with clearer logistics and matching.
Must-have working features:
- Household signup: I have scraps
- Gardener and farmer signup: I need compost
- Distance-based matching list between the two
- What to compost and what never to compost guide
- Drop-off schedule board per collection point
- Container and storage tips
- Impact stats: estimated kg diverted
- Note threads between matched pairs
- Sample network across one fictional city
Design identity: soil and sprout. Soil #3E2F23, peat #6B5138, sprout #9DBF3B, linen #F6F1E7. Fonts: Gelasio (display) + Public Sans (body).

### 13. ProBonoMatch
Repo: pro-bono-match. Platform: Vercel.
Concept: clean directory connecting small nonprofits, local activists, and struggling families with professionals willing to donate 1 hour a month of pro-bono service.
Benchmark research: Taproot Plus, Catchafire. Beat them with a lighter commitment promise: exactly one hour, tracked honestly.
Must-have working features:
- Professional directory by skill with 1-hour pledge badges
- Request board from nonprofits and families
- Matching flow with proposal and accept states
- Pledged and completed hours tracker
- Verification of completed engagements
- Resource guides for first-time pro-bono volunteers
- Trust page based on verified hours only, no fake testimonials
- Sample roster: 20 professionals, 15 open requests
Design identity: quiet professionalism. Ivory #FAF8F3, forest #2B4C3F, brass #B08D57, slate ink #23282D. Fonts: Outfit (display) + PT Serif (body).

### 14. LostPetRadar
Repo: lost-pet-radar. Platform: Vercel.
Concept: hyper-local instant-alert animal recovery network using GIS mapping and shelter cross-posting to reunite lost pets with owners faster than scattered social media posts.
Benchmark research: Pawboost, Petco Love Lost. Beat them with speed and a poster generator people actually need.
Must-have working features:
- Report lost or found pet with photo, map pin, and last-seen details
- Radius alert feed sorted by distance
- Sighting report thread per pet
- Shelter cross-post links
- Species, breed, and color filters
- Printable lost pet poster generator (client-side PDF)
- Reunion success stories page
- Emergency first-30-minutes checklist
Design identity: urgent but warm. Sunset cream #FFF4E4, sunset orange #E86A33, night #1F2229, tag teal #2E7D6B. Fonts: Space Grotesk (display) + Nunito Sans (body).

### 15. HonestVolunteer
Repo: honest-volunteer. Platform: Cloudflare.
Concept: review and transparency platform grading international and local volunteering programs on actual community impact versus voluntourism exploitation.
Benchmark research: GiveWell's evaluation transparency, volunteer review platforms. Beat them with a serious published rubric.
Must-have working features:
- Program directory with impact grades
- Review system built on a published rubric: money-to-community ratio, local hiring, skills match, exit plan
- Program response feature (right of reply)
- Comparison tool for up to 3 programs side by side
- Red flags checklist for volunteers before paying anyone
- Ethics reading list
- Sample directory of 15 programs with mixed, honest grades
Design identity: investigative editorial. Newsprint #F7F5F0, ink #191817, alert red #C0392B, khaki #8A8265. Fonts: Zilla Slab (display) + Figtree (body).

### 16. CivicMeetingTracker
Repo: civic-meeting-tracker. Platform: Cloudflare.
Concept: simple dashboard tracking local city council, school board, and municipal budget meetings, summarizing key votes and upcoming public comment windows in plain terms.
Benchmark research: Councilmatic, Legistar. Beat them with plain language and comment reminders.
Must-have working features:
- Meeting calendar by body: council, school board, budget committee
- Plain-language vote summaries: what passed, what it means for residents
- Upcoming public comment windows with countdowns
- Agenda and document browser
- Representative lookup by ward
- Reminder subscription (local, in-browser)
- Search across past decisions
- Sample dataset: one fictional city, 3 months of meetings
Design identity: civic record. Manila #F4EFE4, graphite #33393F, burgundy #6E1F2E, brass #A98C4F. Fonts: Libre Franklin (display) + Alegreya (body).

### 17. LetterToAStranger
Repo: letter-to-a-stranger. Platform: Vercel.
Concept: moderated anonymous pen-pal exchange designed to combat loneliness by letting people write encouraging, reflective letters to random strangers around the globe.
Benchmark research: PostSecret, More Love Letters. Beat them with a real exchange loop and visible, humane moderation.
Must-have working features:
- Letter editor with gentle prompts
- Moderation queue simulation with clear community standards
- Receive-a-letter moment with an unfolding animation (disabled under reduced motion)
- Letter wall of sample letters, filterable by mood and topic tags
- Anonymized reply chains
- Privacy controls and take-a-break mode
- Loneliness and helpline resources page, placed respectfully, always reachable
Design identity: paper and ink. Letter cream #FBF7EE, pen ink #221E1B, wax red #8E3B46, faded gold #C0A36A. Fonts: EB Garamond (body) + Caveat (handwritten accents only, never for body text).

### 18. GriefAndLossCircle
Repo: grief-and-loss-circle. Platform: Cloudflare.
Concept: safe low-barrier peer support directory categorizing free or low-cost virtual and in-person support groups for specific types of loss: child loss, pet loss, job loss, climate grief, and more.
Benchmark research: GriefShare, The Dinner Party, What's Your Grief. Beat them with calmer navigation for people in the worst week of their life.
Must-have working features:
- Directory filterable by loss type
- Filters: free or low-cost, virtual or in-person, language
- Meeting format cards explaining what actually happens in a session
- What-to-expect guides for first-timers
- Grounding exercise tool with a slow breathing pace line
- Crisis resources fixed at the top of relevant pages
- Share a group submission flow
Design identity: quiet dusk. Stone #EFECE6, dove #9A958C, deep moss #41503C, soft rose #B98A82. Fonts: Cormorant Garamond (display) + Mulish (body). Slow fades only, generous silence between elements.

### 19. DigitalLegacyPlanner
Repo: digital-legacy-planner. Platform: Vercel.
Concept: free utility helping people organize digital accounts, final wishes, and important family documents so surviving families are spared chaotic administrative burdens.
Benchmark research: Everplans. Beat them by being free, private, and local: everything stays on the device, encrypted.
Must-have working features:
- Encrypted local vault using Web Crypto with a user passphrase; nothing ever leaves the device
- Account inventory by category with per-account instructions
- Final wishes document builder
- Important documents checklist
- Emergency access instruction sheet export (printable)
- Annual review reminder
- Clear data-safety page explaining exactly what is and is not stored
Design identity: vault serious. Charcoal #23211E, parchment #F1EADB, brass #A5875A, sealed red #7D2A2A. Fonts: Libre Baskerville (display) + Inter (body).

### 20. KindnessLedger
Repo: kindness-ledger. Platform: Cloudflare.
Concept: minimalist non-monetary pay-it-forward tracker where people log small acts of kindness or local community help, inspiring chain reactions without commercial clutter.
Benchmark research: Kindness.org campaigns. Beat them with radical simplicity: logging takes 10 seconds.
Must-have working features:
- 10-second act logging: what, where, optional note
- Chain view showing an act linked to the acts it inspired
- Daily gentle prompt
- Private mode for people who log quietly
- Community wall, opt-in only
- Progress without guilt mechanics: no streak shaming
- Export ledger as JSON
- One-page manifesto: no ads, no money, ever
Design identity: minimal warmth. Paper #FCFBF7, ink #1F1D1A, clay #C67B5C, sage #8FA68E. Fonts: Manrope (body) + Bitter (display).

---

## SECTION 9: DEFINITION OF DONE (EVERY SITE)

A site is done only when ALL of these are true:
- Lint and typecheck pass clean
- Every feature in the spec works end to end in the browser
- Mobile, tablet, laptop, and wide layouts verified
- Browser console is clean
- sitemap.xml, robots.txt, JSON-LD, meta tags, and rel="me" verified in the page source
- /verification page and footer credit present
- Custom 404, favicon, OG image present
- README complete and human
- Private repo created under Muhammad-Whiz, main pushed, push confirmed
- Report written: repo URL, pages, features, push confirmation

Only then move to the next site.

---

## SECTION 10: FINAL DELIVERY AFTER SITE 20

Write a final report listing:
- All 20 repos with URLs and one-line descriptions
- Stack and platform for each (10 Next.js for Vercel, 10 Astro for Cloudflare)
- Feature count and pages per site
- Confirmation that every push succeeded (or an honest list of anything that failed and why)
- Owner handover checklist: connect each Vercel site via vercel.com/new, connect each Astro site via Cloudflare Pages, add every deployed domain to Google Search Console and Bing Webmaster Tools using the prepared meta tag slots, then submit each sitemap
- Never claim a deployment or push happened unless you verified it. Honesty about failures is mandatory.

---

## SECTION 11: IF YOU RUN OUT OF ROOM

If context or session limits approach: finish the current site COMPLETELY, push it, and write a status note listing which sites are done, which one is in progress, and exactly where to resume. A finished site is worth more than 5 half-built ones.

---

## SECTION 12: OPERATING NOTES

- Keep each site in its own folder, for example sites/01-openskillswap, sites/02-micro-scholarship-hub, and so on. Each folder is its own git repository.
- Run one dev server at a time on port 3000 unless your environment supports more. Stop one before starting the next.
- Do not run production builds unless the platform requires it. Dev server plus lint plus typecheck is your QA loop.
- If your sandbox has a browser automation tool, use it to screenshot and verify every page before you call a site done.
- Begin with site 1 now. Do not ask for confirmation.
