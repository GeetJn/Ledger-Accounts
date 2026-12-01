# Ledger Accounts

Full-stack business accounting application built with Next.js, TypeScript and Supabase.

## Project location

The deployable Next.js application is in **`ledger-accounts/`**. Keep this folder as the Vercel project root.

## Deploy with Vercel

1. Import this GitHub repository: `GeetJn/Ledger-Accounts`.
2. Set **Root Directory** to `ledger-accounts`.
3. Framework preset: **Next.js**.
4. Build command: `npm run build` (default).
5. Install command: `npm install` (default).
6. Add the required environment variables from `ledger-accounts/.env.example` in Vercel Project Settings. Use the real values from your own Supabase and AI provider configuration; never commit secrets.
7. Deploy.

Do not set the Root Directory to `src`, `app`, or a duplicate/backup folder.

## Local development

```bash
cd ledger-accounts
npm install
cp .env.example .env.local
npm run dev
```

Before production use, configure Supabase, apply the SQL migrations in `ledger-accounts/supabase/migrations/`, and complete authentication, data-isolation, billing and security testing.

## Checks

```bash
npm run typecheck
npm test
npm run build
```

A successful GitHub commit or Vercel configuration does not by itself prove that production deployment or all business workflows are working. Verify the deployment and test the app before entering real accounting records.
