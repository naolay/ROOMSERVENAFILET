# Nafilet International Hotel — Room Service Platform

A multilingual, real-time hotel room service web application. Guests scan a QR code to order food and request services directly from their room. Staff manage orders and service requests in a live reception dashboard.

## Tech Stack

- **Framework**: Next.js 16 (App Router, Turbopack)
- **Database & Auth**: Supabase (Postgres + Realtime + Storage)
- **i18n**: next-intl — English (`en`), Amharic (`am`), Afaan Oromoo (`om`)
- **UI**: Tailwind CSS v4, Radix UI via Base UI, Shadcn components
- **State**: Zustand (cart)
- **QR**: qrcode.react

## Features

| Area | Details |
|---|---|
| **Guest Menu** | Mobile-first room page via QR, multilingual menu, cart, real-time order tracker |
| **Reception Dashboard** | Live order queue (PENDING → CONFIRMED → DELIVERED), service request management |
| **Admin Panel** | Rooms & QR management, menu CRUD with image upload, staff account creation, hotel settings |

## Setup

### 1. Clone and install

```bash
git clone <repo-url>
cd roomserve
npm install
```

### 2. Environment variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### 3. Database

Run `supabase_schema.sql` in your Supabase SQL editor to create all tables and policies.

Required Supabase Storage buckets:
- `foods` — food item images (public)
- `settings` — hotel logo (public)

### 4. Create first admin

In the Supabase Auth dashboard, create a user manually, then add a row to `profiles`:

```sql
INSERT INTO profiles (id, role) VALUES ('<user-uuid>', 'ADMIN');
```

### 5. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — redirects to `/en/login`.

## Deployment (Vercel)

1. Push to GitHub
2. Import project in Vercel
3. Add the three environment variables
4. Deploy — Vercel auto-detects Next.js

> **Note**: `SUPABASE_SERVICE_ROLE_KEY` is a secret and must never be exposed on the client. It's used only in server-side API routes to create staff accounts.

## Project Structure

```
src/
├── app/[locale]/
│   ├── login/          # Staff login
│   ├── admin/          # Admin panel (overview, rooms, menu, staff, settings)
│   ├── reception/      # Live order + service dashboard
│   ├── room/[id]/      # Guest-facing QR room menu
│   └── api/            # API routes (staff creation, settings upsert)
├── components/
│   ├── HotelLogo.tsx   # Dynamic hotel logo (from settings)
│   └── ui/             # Shadcn/Base UI components
├── i18n/               # next-intl routing + request config
├── lib/
│   ├── supabase/       # Client, server, middleware helpers
│   └── types.ts        # Shared TypeScript types + utilities
├── store/
│   └── useCartStore.ts # Zustand cart store
└── proxy.ts            # Next.js middleware (auth guard + i18n routing)

messages/               # Translation files (en.json, am.json, om.json)
supabase_schema.sql     # Database schema
```
