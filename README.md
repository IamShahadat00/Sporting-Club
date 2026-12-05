# 🏆 BADC Sporting Club — Tournament & Match Analytics Platform

![Next.js](https://img.shields.io/badge/Next.js_16-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_5-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

An enterprise-grade, full-stack football tournament management and match analytics web application built for the **BADC Sporting Club**. Designed for competitive 8-a-side football tournaments, the platform combines real-time match tracking, interactive pitch tactical formations (Sofascore/FotMob inspired), statistical leaderboards, dynamic sponsorships, and multi-tier role-based administrative control.

🔗 **Live Deployment:** [sporting-club-two.vercel.app](https://sporting-club-two.vercel.app)  
📁 **Repository:** [github.com/IamShahadat00/Sporting-Club](https://github.com/IamShahadat00/Sporting-Club)

---

## 📖 Table of Contents

- [Key Architectural Features](#-key-architectural-features)
  - [1. Sofascore-Style Interactive Pitch Formation](#1-sofascore-style-interactive-pitch-formation)
  - [2. Democratic Player Rating Engine (0–10 ★)](#2-democratic-player-rating-engine-010-)
  - [3. 45-Minute Tournament Clock Engine](#3-45-minute-tournament-clock-engine)
  - [4. Tournament Hub Analytics & Leaderboards](#4-tournament-hub-analytics--leaderboards)
  - [5. Role-Based Access Control (RBAC) & Security](#5-role-based-access-control-rbac--security)
  - [6. Sponsorship & Commercial Advertisement Suite](#6-sponsorship--commercial-advertisement-suite)
- [Tech Stack Architecture](#-tech-stack-architecture)
- [Database Schema (Prisma ORM)](#-database-schema-prisma-orm)
- [Getting Started Locally](#-getting-started-locally)
  - [Prerequisites](#prerequisites)
  - [Installation & Environment Setup](#installation--environment-setup)
  - [Database Migration & Seeding](#database-migration--seeding)
  - [Running the Project](#running-the-project)
- [Vercel Cloud Deployment Guide](#-vercel-cloud-deployment-guide)
- [Directory Structure](#-directory-structure)
- [License & Acknowledgements](#-license--acknowledgements)

---

## 🌟 Key Architectural Features

### 1. Sofascore-Style Interactive Pitch Formation
- **8-a-Side Tactical Alignment:** Default **1-3-2-2** formation (1 Goalkeeper, 3 Defenders, 2 Midfielders, 2 Forwards) + 4-player substitutes bench.
- **Guaranteed Starter Backfill:** Intelligent fallback logic dynamically promotes bench players if specific registered positions are lacking, preventing tactical deficits (e.g., guarantees all 8 slots are populated).
- **Tactical Formation Manager:** Supports one-click formation shifts between `1-3-2-2`, `1-2-3-2`, `1-3-3-1`, and `1-2-2-3`.
- **Drag-and-Drop & Touch-Swap:** Desktop mouse drag-and-drop or mobile tap-to-swap allowing managers to rotate on-pitch starters with substitutes. Changes are saved directly to match state.
- **Match Incident Badges:** Dynamic visual markers layered over on-pitch player avatars for goals (⚽), yellow cards (🟨), red cards (🟥), and injury status (🩹).

### 2. Democratic Player Rating Engine (0–10 ★)
- **Community Voting:** Supporters can evaluate individual player performances on a calibrated scale from **0 to 10 stars** with a default unvoted score of `0.0 ★`.
- **Anti-Spam Fingerprinting:** Enforces client session and IP identification to prevent vote manipulation while recalculating weighted averages in real time.
- **Dynamic Team Averages:** Aggregates real-time squad ratings on both sides of the pitch header.

### 3. 45-Minute Tournament Clock Engine
- **Tournament Regulation Timing:** Modeled around official 45-minute league games:
  - `0' – 20'`: 1st Half (20 mins)
  - `20' – 25'`: Halftime Break (5 mins)
  - `25' – 45'`: 2nd Half (20 mins)
  - `45'+`: Full Time (FT)
- **Automated Lifecycle Transitions:** Transitions fixtures across `SCHEDULED` ➔ `LIVE` ➔ `FINISHED`.
- **Human-Readable Slugs:** Friendly URLs (`/match-center/match-01`, `/match-center/match-02`) with automated backward-compatible database ID resolution.
- **Post-Match Media Highlights:** Built-in video player for completed matches supporting YouTube embeds and direct MP4 replay uploads.

### 4. Tournament Hub Analytics & Leaderboards
- **Golden Boot:** Aggregates goals directly from verified match incident records (`match.events`) with club crests and goal tallies.
- **Player of the Week (POTW):** Algorithmic weekly evaluation tracking fixtures played on **Friday and Saturday** (official matchdays) to determine the highest-rated weekend athlete.
- **Verified MVP Card:** Spotlights Man of the Match honorees with branded team frames, filtering out zero-award profiles.
- **League Standings:** Real-time table tracking Matches Played (P), Won (W), Drawn (D), Lost (L), Goals For (GF), **Goals Conceded (GA)**, Goal Difference (GD), Points (PTS), and Last-5 Form history (`W`/`D`/`L`).

### 5. Role-Based Access Control (RBAC) & Security
- **Multi-Tier Authorization:** Implemented via NextAuth.js (Auth.js) v5, JWT sessions, and bcrypt password hashing across `ADMIN`, `MANAGER`, `EDITOR`, and `VIEWER` roles.
- **Manager Approval Pipeline:** Incoming manager applicants register at `/register` (`isApproved: false`). Administrators approve or reject candidate access from `/admin/users` before accounts are unlocked.
- **Zero-Bypass Server Guards:** Server Component layout guards (`admin/layout.tsx`) paired with edge routing (`src/middleware.ts`) redirect unauthorized requests to `/login`.

### 6. Sponsorship & Commercial Advertisement Suite
- **Tiered Presentation:** Prominent Title Sponsor hero section, large gold-bordered official partner cards, and collapsible top-bar notices.
- **Skyscraper Ad Gutters:** Side banners on ultra-wide desktop viewports (≥1536px) that stay fixed without obstructing core content.
- **Theme Consistency:** High-contrast Tailwind CSS v4 design system adapting between dark midnight modes and clean light modes.

---

## 🛠️ Tech Stack Architecture

| Layer | Technology |
| :--- | :--- |
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router, Server & Client Components, Turbopack) |
| **UI Library** | [React 19](https://react.dev/), [Base UI](https://base-ui.com/), [shadcn/ui](https://ui.shadcn.com/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/), `@tailwindcss/postcss`, `tw-animate-css` |
| **Animations** | [Framer Motion](https://www.framer.com/motion/) |
| **Language** | [TypeScript 5](https://www.typescriptlang.org/) |
| **Authentication** | [NextAuth.js v5 (Auth.js)](https://authjs.dev/) + `@auth/prisma-adapter` + `bcryptjs` |
| **Database ORM** | [Prisma ORM 5](https://www.prisma.io/) |
| **Database** | [PostgreSQL via Supabase](https://supabase.com/) |
| **Cloud Storage** | Supabase Storage Buckets (`player-photos`, `banners`) |
| **Form Validation**| [Zod](https://zod.dev/) + [React Hook Form](https://react-hook-form.com/) |
| **Notifications** | [Sonner](https://sonner.emilkowal.ski/) |
| **Deployment** | [Vercel](https://vercel.com/) |

---

## 🗄️ Database Schema (Prisma ORM)

```text
User ──────────────< Match (CreatedBy)
                      │
                      ├───< PlayerRating >─── Player
                      │                         │
                      ├───- MvpAward ----------─┤
                      │                         │
Season ───────< Match ├───< BracketMatch        ├───< Registration
  │                   │                         │
  ├───< Standing >────┴──────────── Team ───────┘
  └───- Bracket  ───────< BracketMatch

User: Authentication, role assignment (ADMIN, MANAGER, EDITOR, VIEWER), and approval states.
Season: Tournament tracking (UPCOMING, ACTIVE, COMPLETED), dates, and banner art.
Team: Club metadata, logos, squad associations, mentorship, and titles won.
Player: Roster details, positions, jersey numbers, injury flags, and goal tallies.
Match: Fixture scheduling, live scores, 45m timer phases, incident JSON logs, lineup JSON, and highlights.
PlayerRating: 0–10 star community rating tracking per player per match.
Standing: Points, goal metrics (GF/GA/GD), and form calculation.
Bracket & BracketMatch: Tournament elimination tree management.
Sponsor & Banner: Multi-tier advertising system and scheduler.

🚀 Getting Started Locally
Prerequisites
Node.js v20.x or later
npm or pnpm
A running PostgreSQL database (e.g., Supabase, Neon, or local PostgreSQL)

git clone https://github.com/IamShahadat00/Sporting-Club.git
cd Sporting-Club
npm install

# PostgreSQL Connection (Supabase or Local)
DATABASE_URL="postgresql://user:password@host:6543/postgres?pgbouncer=true&connection_limit=20"
DIRECT_URL="postgresql://user:password@host:5432/postgres"

# Supabase Storage & Public Keys
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="your-anon-key"
SUPABASE_SERVICE_ROLE_KEY="your-service-role-key"

# Authentication Secret
AUTH_SECRET="your-secure-random-secret-key"

# NextAuth Local Base URL
AUTH_URL="http://localhost:3000/api/auth"
NEXTAUTH_URL="http://localhost:3000/api/auth"

npx prisma db push
npx prisma generate
npx prisma db seed

☁️ Vercel Cloud Deployment Guide
When deploying this project to Vercel, use the following configuration:
Build and Output Settings:
Build Command: npx prisma generate && next build
Output Directory: Next.js default
Install Command: npm install
Environment Variables on Vercel:
DATABASE_URL = (Your pooled connection string)
DIRECT_URL = (Your direct connection string)
AUTH_SECRET = (Your generated secret)
NEXT_PUBLIC_SUPABASE_URL = (Your Supabase URL)
NEXT_PUBLIC_SUPABASE_ANON_KEY = (Your Supabase anon key)
SUPABASE_SERVICE_ROLE_KEY = (Your Supabase service role key)


├── prisma/
│   ├── schema.prisma               # Prisma data models & relation mapping
│   └── seed.ts                     # Database seeding script for admin credentials
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx      # System login with credentials
│   │   │   └── register/page.tsx   # Manager applicant onboarding
│   │   ├── (public)/
│   │   │   ├── tournament-hub/     # Hub, standings, brackets, registration
│   │   │   ├── match-center/       # Match center listings & detail view
│   │   │   ├── teams/              # Official club & team profile dossiers
│   │   │   ├── players/            # Athlete roster with team filters
│   │   │   ├── hall-of-fame/       # Historical legends & honors
│   │   │   ├── directors/          # Executive board profiles
│   │   │   └── news/               # News, updates, and match bulletins
│   │   ├── admin/
│   │   │   ├── layout.tsx          # Server-side auth guard & layout
│   │   │   ├── AdminSidebar.tsx    # Responsive admin navigation drawer
│   │   │   ├── dashboard/          # Platform overview & metrics
│   │   │   ├── matches/            # Match CRUD & live console
│   │   │   ├── ratings/            # Player ratings, goal, and MVP database
│   │   │   └── users/              # Manager approval & permission controls
│   │   ├── api/                    # Next.js Serverless Route Handlers
│   │   ├── layout.tsx              # Root HTML layout & global providers
│   │   └── page.tsx                # Landing hero, stats, and commercial showcase
│   ├── components/
│   │   ├── match-center/           # Sofascore pitch, live scoreboard, timer
│   │   ├── layout/                 # Navbar, footer, banner, ad gutters
│   │   └── ui/                     # UI components (Button, Dialog, Badge, Table)
│   ├── hooks/                      # Custom React hooks (useLiveMatch, useRole)
│   ├── lib/                        # Prisma client, auth options, utilities
│   └── middleware.ts               # Edge route protection for /admin routes
├── components.json                 # shadcn/ui configuration
├── next.config.ts                  # Next.js compiler & remote image patterns
└── package.json                    # Project dependencies and run scripts

📄 License & Acknowledgements
Organization: BADC Sporting Club
Developed By: Shahadat Hossain Sakib
