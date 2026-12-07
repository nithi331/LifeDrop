# LifeDrop

A blood donor and emergency blood availability portal connecting voluntary donors, patients/caregivers, hospitals, and blood banks with privacy-first workflows, role-based dashboards, and real-time alerts.

> **Disclaimer:** LifeDrop provides informational blood availability search and coordination only. It does not guarantee blood unit reservation, delivery, or emergency medical dispatch. In urgent situations, contact your nearest hospital blood bank or emergency services directly.

## Features

- **Blood Availability Search** (`/find-blood`) and **Blood Banks Directory** (`/blood-banks`)
- **Emergency Blood Requests** (`/emergency-request`) with matching and real-time notifications
- **Donor Onboarding** (`/become-donor`)
- **Role-Based Dashboard** (`/dashboard`) backed by Supabase Auth & Row Level Security (RLS)

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, React Router, React Hook Form + Zod
- **Backend:** Supabase (Postgres, Auth, RLS, Realtime, Edge Functions)
- **Testing:** Vitest, Testing Library

## Quick Start

1. **Clone & install dependencies**
   ```bash
   git clone https://github.com/nithi331/LifeDrop.git
   cd LifeDrop
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Fill in `.env.local`:
   ```env
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-supabase-anon-or-publishable-key
   VITE_INVENTORY_STALE_HOURS=24
   ```

3. **Set up Supabase**
   - Run the SQL files in `supabase/migrations/` in numerical order (`0001`–`0006`; `0004_seed_demo_data.sql` is optional sample data for dev).
   - *(Optional)* Deploy the Edge Functions in `supabase/functions/` (`emergency-request-notify`, `account-delete`).

4. **Run locally**
   ```bash
   npm run dev
   ```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start local Vite dev server |
| `npm run build` | Type-check and build for production (`dist/`) |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest unit & component tests |

## Deploying to Vercel

1. Import the GitHub repository in Vercel and set **Framework Preset** to **Vite**.
2. Set **Build Command** to `npm run build` and **Output Directory** to `dist`.
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in **Environment Variables**.
4. In Supabase **Authentication → URL Configuration**, add your Vercel URL and redirect paths (`/login?verified=1` and `/reset-password`).
