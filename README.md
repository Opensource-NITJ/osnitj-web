<div align="center">

# Opensource @ NITJ — Web Platform

**The digital index, sprint ledger, fresher handbook, and manifesto for [Opensource @ NITJ](https://github.com/Opensource-NITJ).**

[![Next.js](https://img.shields.io/badge/Next.js-16.2.6-111111?style=for-the-badge&logo=next.js&labelColor=0B0B0B)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-111111?style=for-the-badge&logo=typescript&labelColor=0B0B0B&color=C85A41)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.2-111111?style=for-the-badge&logo=tailwindcss&labelColor=0B0B0B)](https://tailwindcss.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-postgres.js-111111?style=for-the-badge&logo=postgresql&labelColor=0B0B0B)](https://www.postgresql.org/)
[![MIT License](https://img.shields.io/badge/License-MIT-111111?style=for-the-badge&labelColor=0B0B0B&color=E7E2DA)](LICENSE)

<a href="https://blazingfast.io/" target="_blank" rel="noopener noreferrer">
  <img src="https://blazingfast.io/favicon.ico" width="28" height="28" alt="Blazing Fast" />
</a>
&nbsp;
<a href="https://blazingfast.io/" target="_blank" rel="noopener noreferrer">
  <img
    src="https://img.shields.io/badge/INFRASTRUCTURE%20SPONSOR-Blazing%20Fast-111111?style=for-the-badge&labelColor=0B0B0B&color=E7E2DA"
    alt="Infrastructure Sponsor — Blazing Fast"
  />
</a>
</div>

[Live Website](https://opensourcenitj.com) • [GitHub Organization](https://github.com/Opensource-NITJ) • [Screenshots](#screenshots) • [Getting Started](#getting-started) • [Contributors](#contributors)

---

## Overview

`osnitj-web` powers the public web presence for **Opensource @ NITJ**, a student-led open-source developer community at NIT Jalandhar. Built with **Next.js 16 (App Router)**, **React 19**, **Tailwind CSS v4**, and **PostgreSQL**, the platform pairs an editorial print/negative aesthetic (`Instrument Serif` + `JetBrains Mono`) with live GitHub organization tracking, weekly sprint boards, markdown dispatches, a searchable NITJ fresher survival guide, and an authenticated admin panel.

> **Disclaimer:** This platform is a standalone student-driven initiative and is not officially approved, endorsed, or affiliated with Dr. B. R. Ambedkar National Institute of Technology (NIT Jalandhar).

---

## Screenshots

### Print (Light) & Negative (Dark) Themes

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Print Mode (Light)</strong><br />
      <img src="docs/screenshots/home-hero-light.png" alt="Opensource @ NITJ Home Hero in Print Light Mode" />
    </td>
    <td width="50%" align="center">
      <strong>Negative Mode (Dark)</strong><br />
      <img src="docs/screenshots/home-hero-dark.png" alt="Opensource @ NITJ Home Hero in Negative Dark Mode" />
    </td>
  </tr>
</table>

### Live Repository Ledger (`02 / The Ledger`)

Live index of public repositories under `Opensource-NITJ`, showing language tags, stars, forks, and contributor counts synced via `/api/github`.

<p align="center">
  <img src="docs/screenshots/home-ledger-light.png" alt="Live Repository Ledger on Opensource @ NITJ" width="100%" />
</p>

### Active Spotlight (`03 / Active Spotlight`)

Highlights the community's current flagship build (`MUNSOC`), including project status, stack breakdown, roadmap milestones, and contributor callouts.

<p align="center">
  <img src="docs/screenshots/home-spotlight-dark.png" alt="Active Spotlight section featuring the MUNSOC project in Dark Mode" width="100%" />
</p>

### Hall of Fame & Commit Stream (`04 / Contributors` & `05 / Activity`)

Aggregates contributors across `Opensource-NITJ` repositories alongside a live commit terminal listing the latest pushes across the organization.

<p align="center">
  <img src="docs/screenshots/home-contributors-light.png" alt="Contributors Hall of Fame and Recent Commits Activity Stream" width="100%" />
</p>

### Weekly Sprints (`06 / Sprints`)

Week-by-week cycle planner with an issue switcher, 7-day status bar, and three-column project task ledger.

<p align="center">
  <img src="docs/screenshots/home-sprints-light.png" alt="Weekly Sprints ledger and cycle calendar" width="100%" />
</p>

### NITJ Fresher Survival Guide (`/faq`)

Searchable handbook covering hostels, mess, academics, campus logistics, Wi-Fi, and student clubs with category filtering and shareable question URLs (`/faq/[slug]`).

<p align="center">
  <img src="docs/screenshots/faq-light.png" alt="NITJ Fresher Survival Guide FAQ page" width="100%" />
</p>

### Admin Portal & Mobile Responsive View

<table>
  <tr>
    <td width="68%" align="center" valign="top">
      <strong>Admin Control Center Login (<code>/admin</code>)</strong><br /><br />
      <img src="docs/screenshots/admin-dark.png" alt="Admin Sign In screen in Dark Mode" />
    </td>
    <td width="32%" align="center" valign="top">
      <strong>Mobile Responsive Layout</strong><br /><br />
      <img src="docs/screenshots/home-mobile-light.png" alt="Mobile responsive view of Opensource @ NITJ homepage" width="260" />
    </td>
  </tr>
</table>

---

## Features

- **Live GitHub Organization Sync (`/api/github`)**: Fetches public repositories, contributor totals (excluding bots), and the 12 most recent commits across `Opensource-NITJ`. Uses a 15-minute in-memory and `.next/github-cache.json` file cache with stale-cache fallback if GitHub rate limits are hit.
- **Weekly Sprints Ledger (`/#sprints`, `/api/sprints`)**: Tracks retrospective, active, and upcoming sprint cycles per repository (`completed`, `in-progress`, `pending`, `carried-forward`, `rejected`), with static fallback data when the database is offline.
- **Dispatches (`/dispatches`, `/dispatch/[slug]`)**: Markdown technical posts rendered via `react-markdown` and `remark-gfm`, complete with reading progress indicator and auto-generated `##` table of contents. Legacy `/blog` and `/blog/:path*` routes permanently redirect to `/dispatches`.
- **NITJ Fresher Survival Guide (`/faq`, `/faq/[slug]`)**: Server-cached (`revalidate = 60`) campus FAQ with live search, category filters, markdown answers, and static fallback datasets.
- **Admin Control Center (`/admin`)**: Protected by PBKDF2 password verification and HMAC-SHA256 `httpOnly` session cookies (`SESSION_SECRET`):
  - **Dispatches Manager (`/admin/dispatches`, `/admin/dispatch/new`, `/admin/dispatch/[slug]`)** with ImgBB image uploads (`/api/upload`).
  - **Sprints & Goals (`/admin/sprints`)** with GitHub repository verification before adding sprint projects.
  - **FAQ Manager (`/admin/faq`)** for managing categories, Lucide icons, ordering, and markdown answers.
  - **Visitor Analytics (`/admin/analytics`, `/api/analytics/event`, `/api/analytics/stats`)** tracking pageviews, sessions, FAQ searches, and regional metadata (`Asia/Kolkata` timezone) rendered with Recharts.
- **SEO & Theme Support**: Light (`Print`) and Dark (`Negative`) modes via `next-themes`, JSON-LD organization schema, OpenGraph metadata, and automated sitemap/robots generation (`next-sitemap`) on `postbuild`.

---

## Tech Stack

- **Framework**: [Next.js 16.2.6](https://nextjs.org/) (App Router) & [React 19](https://react.dev/)
- **Language**: [TypeScript 5.7](https://www.typescriptlang.org/)
- **Styling & UI**: [Tailwind CSS v4.2](https://tailwindcss.com/), `tw-animate-css`, [Radix UI / shadcn/ui](https://ui.shadcn.com/), [Lucide Icons](https://lucide.dev/), [Sonner](https://sonner.emilkowal.ski/)
- **Database**: PostgreSQL via [`postgres`](https://github.com/porsager/postgres)
- **Markdown & Charts**: `react-markdown`, `remark-gfm`, `rehype-raw`, [Recharts](https://recharts.org/)
- **Validation & Tooling**: `zod`, `react-hook-form`, `next-themes`, `next-sitemap`

---

## Project Structure

```text
osnitj-web/
├── app/
│   ├── admin/                  # Authenticated admin portal (dispatches, sprints, faq, analytics)
│   ├── api/
│   │   ├── analytics/          # Event ingestion (/event) and stats aggregation (/stats)
│   │   ├── dispatch/[slug]/    # Single dispatch endpoint
│   │   ├── dispatches/         # All dispatches endpoint
│   │   ├── github/             # Cached GitHub org repos, contributors, and commits API
│   │   ├── sprints/            # Sprints data API
│   │   └── upload/             # Authenticated ImgBB image upload endpoint
│   ├── dispatch/[slug]/        # Dispatch reader with TOC and scroll progress
│   ├── dispatches/             # Dispatches archive page
│   ├── faq/                    # Searchable NITJ Fresher Survival Guide (/faq & /faq/[slug])
│   ├── globals.css             # Tailwind v4 theme variables & marquee animation
│   ├── layout.tsx              # Root layout, Google Fonts, JSON-LD, ThemeProvider
│   └── page.tsx                # Editorial landing page (Index, Spotlight, Sprints, Manifesto)
├── components/                 # NavMenu, ThemeToggle, AnalyticsProvider, Dispatch editor, shadcn/ui
├── db/                         # SQL schemas and TypeScript migration/seeding scripts
├── docs/screenshots/           # README screenshots
├── hooks/                      # Shared React hooks (use-mobile, use-toast)
├── lib/                        # Postgres client, PBKDF2/JWT auth, and data access layers
├── public/                     # Static icons, OG image, dispatch SVGs, generated sitemap/robots
├── .env.example                # Environment variable template
├── next.config.mjs             # Next.js config and /blog -> /dispatches redirects
├── next-sitemap.config.js      # Sitemap & robots.txt configuration
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** `v20+` (or **Bun**)
- A **PostgreSQL** database (e.g., Supabase Postgres) for dispatches, sprints, FAQ storage, analytics, and admin login

### 1. Clone the Repository

```bash
git clone https://github.com/Opensource-NITJ/osnitj-web.git
cd osnitj-web
```

### 2. Install Dependencies

```bash
bun install
# or: npm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Set the required and optional variables in `.env`:

| Variable               | Required              | Description                                                                                     |
| ---------------------- | --------------------- | ----------------------------------------------------------------------------------------------- |
| `DATABASE_URL`         | Yes (for DB features) | PostgreSQL connection string (SSL required by `lib/db.ts`)                                      |
| `ADMIN_USERNAME`       | Optional              | Initial admin username used by `db/seed-admin.ts` (defaults to `opensourcenitj@gmail.com`)      |
| `ADMIN_PASSWORD`       | Optional              | Initial admin password used by `db/seed-admin.ts`                                               |
| `SESSION_SECRET`       | Recommended           | Secret used to sign HMAC-SHA256 admin session cookies (`lib/auth.ts`)                           |
| `IMGBB_API_KEY`        | Optional              | ImgBB API key used by `/api/upload` for admin dispatch/FAQ image uploads                        |
| `GITHUB_TOKEN`         | Optional              | GitHub personal access token to avoid the 60 req/hr unauthenticated rate limit in `/api/github` |
| `NEXT_PUBLIC_SITE_URL` | Optional              | Server-side base URL fallback when fetching dispatches (defaults to `http://localhost:3000`)    |

> Note: Even without a live database connection, the homepage renders fallback sprint cycles and `/faq` falls back to its built-in NITJ fresher dataset.

### 4. Initialize Database Schema & Seed Data

Apply the SQL schemas in [`db/dispatches.sql`](db/dispatches.sql) and [`db/sprints.sql`](db/sprints.sql), then run the setup scripts (using `bun` or `npx tsx`) to create the analytics/FAQ tables and seed initial data:

```bash
bun db/seed-admin.ts
bun db/seed-sprints.ts
bun db/seed-faq.ts
bun db/add-faq-slug.ts
bun db/create-analytics.ts
bun db/update-constraint.ts
```

### 5. Run the Development Server

```bash
bun run dev
# or: npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 6. Production Build

```bash
npm run build
npm start
```

`npm run build` automatically runs `next-sitemap` via the `postbuild` script to regenerate `public/sitemap.xml` and `public/robots.txt`.

---

## Contributors

### `osnitj-web` Repository Contributors

<a href="https://github.com/Opensource-NITJ/osnitj-web/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Opensource-NITJ/osnitj-web" alt="osnitj-web contributors" />
</a>

---

## Contributing

Contributions from any branch or year are welcome:

1. Fork the repository and create a branch off `main`.
2. Make focused commits and ensure the production build succeeds with `npm run build` (or `bun run build`).
3. Open a pull request against `Opensource-NITJ/osnitj-web` describing your changes.

---

## License

Licensed under the [MIT License](LICENSE) — Copyright © 2026 Opensource @ NITJ.
