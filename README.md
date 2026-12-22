<div align="center">

<img src="assets/banner.svg" alt="Pine Hills INAHS Platform" width="100%" />

# Pine Hills INAHS Platform

> Institutional intelligence platform — intel map, registers and public accountability

![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge) ![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel)

</div>

<div align="center">

### Live demo

**[Open the live site here](https://pinehills-inahs.vercel.app)**

</div>

## About

The Pine Hills INAHS institutional platform: a MapLibre-based intel map with district polygons and settlement registers, verified officeholder and tenure registers, accountability chains, employment observatory and a machine-generated public audit. Data-first design: every row carries sources and retrieval dates; missing values are stored as unknown — never estimated.

## Features

- Live intel map (60 district polygons, 494 settlement points)
- Verified political registers with sources + retrieval dates
- Accountability chain: PROMISE → DOCUMENT → BUDGET → RESULT
- Employment observatory & forecast engine
- Machine-generated audit endpoint (/api/civitas/audit)
- Zero-fabrication data policy enforced by design

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 · TypeScript · MapLibre GL · Tailwind CSS · shadcn/ui |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS |
| Hosting | Vercel |

## Getting started

```bash
# clone
git clone https://github.com/Muhammad-Whiz/pinehills-inahs.git
cd pinehills-inahs

# install
npm install

# run the dev server
npm run dev

# production build
npm run build
```

## Environment

No real credentials are stored in this repository. If the app needs environment
variables, copy `.env.example` (placeholders only) and fill in your own values:

```bash
cp .env.example .env   # if provided
```

## Project structure

```
pinehills-inahs/
├── src/            # application source (Next.js App Router)
├── public/         # static assets
├── package.json
└── README.md
```

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

Built by **[Muhammad Hammad](https://github.com/Muhammad-Whiz)** · Islamabad / Abbottabad, Pakistan

</div>
