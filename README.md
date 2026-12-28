# Develop With Aman — Complete Business Website, E-Commerce & CRM Ecosystem

Unified Next.js 16 (App Router, TypeScript) + Tailwind CSS + Prisma ORM application connecting a 15-page public business website, an online store with 40/30/30 milestone UPI & gateway support, and a role-protected Admin & CRM dashboard through one centralized relational database.

## Business Profile
- **Brand**: Develop With Aman (Tyson Coder / Tyson Game Studio)
- **Founder**: Aman (`@tyson_owner` on Telegram)
- **Location**: Patna, Bihar, India
- **Contact**: `+91 80920 43236`, `dineshgupta789@gmail.com`

## Architecture Overview
- **Frontend**: 15 public website pages (`/`, `/about`, `/products`, `/categories`, `/products/[slug]`, `/services`, `/gallery`, `/contact`, `/enquiry`, `/testimonials`, `/faq`, `/privacy-policy`, `/terms`, `/shipping-policy`, `/refund-policy`) plus `/cart`, `/checkout`, `/track-order`, `/account`, `/login`, `/register`, `/forgot-password`, `/reset-password`, and `/admin`.
- **Backend APIs**: Next.js Route Handlers under `src/app/api/**` including `/api/health`, auth, storefront, checkout, webhook verification, and RBAC-protected `/api/admin/**`.
- **Centralized Database**: Prisma schema (`prisma/schema.prisma`) with SQLite (`prisma/dev.db`) for local development and PostgreSQL compatibility for production.

## Local Setup (Windows PowerShell)

```powershell
# 1. Copy environment template
Copy-Item .env.example .env

# 2. Install dependencies
npm install --legacy-peer-deps

# 3. Generate Prisma client, apply migrations, and seed initial data
npx prisma generate
npx prisma migrate dev --name init
npm run db:seed

# 4. Run development server
npm run dev
```

## Verification & Testing Commands

```powershell
npm run typecheck
npm run test
npm run lint
npm run build
```

## Database Backup & Restore Verification

```powershell
# Create a SHA-256 verified backup in backups/
powershell -ExecutionPolicy Bypass -File scripts\backup-db.ps1
```

To restore in staging, stop the app server and copy the verified `.db` snapshot back to `prisma\dev.db`, then verify `/api/health`.

## Production Deployment Checklist
1. Set a strong 32+ character `SESSION_SECRET` and production `NEXT_PUBLIC_APP_URL` in `.env`.
2. Switch `DATABASE_URL` to managed PostgreSQL (or keep persistent volume for SQLite) and run `npx prisma migrate deploy`.
3. Configure real `PAYMENT_GATEWAY_PROVIDER`, `PAYMENT_GATEWAY_KEY_ID`, `PAYMENT_GATEWAY_KEY_SECRET`, and `PAYMENT_WEBHOOK_SECRET` before enabling online card/gateway checkout.
4. Change default seeded passwords immediately after first sign-in.
5. Run behind HTTPS reverse proxy (Nginx/Caddy/Cloudflare) and monitor `/api/health`.
