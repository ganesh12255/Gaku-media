# Gaku Media — Vercel Deployment Guide

## What's Inside

```
gaku-media/
├── public/          ← Built frontend (React static files)
├── src/             ← Backend Node.js source (TypeScript)
├── package.json     ← Dependencies and scripts
├── vercel.json      ← Vercel routing configuration
├── build.mjs        ← Build script (esbuild)
├── drizzle.config.ts ← Database schema config
└── .env.example     ← Environment variables template
```

---

## Step 1: Set Up PostgreSQL Database

You need a PostgreSQL database. Recommended free options:
- **Neon** — https://neon.tech (free tier, serverless Postgres)
- **Supabase** — https://supabase.com (free tier)
- **PlanetScale** — if you prefer a MySQL alternative

After creating the database, copy the connection string. It looks like:
```
postgresql://username:password@host:5432/database_name
```

---

## Step 2: Set Up Vercel Project

1. Go to https://vercel.com and sign in
2. Click **"Add New Project"**
3. Choose **"Import Git Repository"** OR **"Browse"** to upload files directly
4. If uploading directly: zip this entire folder and upload it

---

## Step 3: Configure Environment Variables in Vercel

In your Vercel project settings → **Environment Variables**, add:

| Variable | Value |
|---|---|
| `DATABASE_URL` | Your PostgreSQL connection string |
| `SESSION_SECRET` | A long random string (min 32 characters) |
| `NODE_ENV` | `production` |
| `ADMIN_EMAIL` | `ganeshkushawah32@gmail.com` |
| `ADMIN_PASSWORD` | `Admin@gakumediaganesh` |

**Generate a SESSION_SECRET:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## Step 4: Configure Build Settings in Vercel

In Vercel project settings → **Build & Development Settings**:

| Setting | Value |
|---|---|
| Framework Preset | **Other** |
| Build Command | `npm run build` |
| Output Directory | *(leave empty)* |
| Install Command | `npm install` |

---

## Step 5: Set Up the Database Schema

After first deployment, run the database migration using Vercel CLI or locally:

**Option A — Run locally (recommended):**
```bash
# Clone your vercel project locally
npm install
DATABASE_URL="your-database-url" npm run db:push
```

**Option B — Use Vercel CLI:**
```bash
npx vercel env pull .env.local
npm run db:push
```

The schema creates two tables:
- `users` — user accounts
- `activity_logs` — activity tracking
- `user_sessions` — session storage (created automatically)

---

## Step 6: Connect Your Custom Domain

In Vercel project settings → **Domains**:
1. Click **"Add"**
2. Enter your domain name (e.g., `gakumedia.com`)
3. Update your domain's DNS records as instructed by Vercel
4. Vercel handles SSL/HTTPS automatically

---

## Step 7: Deploy

Push to your connected Git repository OR click **"Redeploy"** in Vercel dashboard.

On first start, the server **automatically creates the admin account**:
- **Email:** ganeshkushawah32@gmail.com  
- **Password:** Admin@gakumediaganesh

---

## Admin Access

After deploying, visit `https://yourdomain.com` and log in with:
- Email: `ganeshkushawah32@gmail.com`
- Password: `Admin@gakumediaganesh`

The admin can:
- View all users and their activity
- Promote any user to admin
- Deactivate or delete users
- See full activity logs with timestamps

---

## API Endpoints Reference

All API routes are under `/api`:

| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/auth/me` | Get current user |
| POST | `/api/users/register` | Register new user |
| GET | `/api/users` | List all users (admin) |
| PATCH | `/api/users/:id` | Update user (admin) |
| PATCH | `/api/users/:id/promote` | Promote to admin |
| DELETE | `/api/users/:id` | Delete user (admin) |
| GET | `/api/activity` | Activity logs (admin) |
| GET | `/api/activity/stats` | Activity stats (admin) |

---

## Troubleshooting

**Sessions not persisting:**
- Make sure `SESSION_SECRET` is set and at least 32 characters long
- Ensure the `user_sessions` table was created (it's automatic on first run)

**Database connection errors:**
- Verify your `DATABASE_URL` is correct
- Check that your database allows connections from Vercel's IP ranges

**Admin account not created:**
- Make sure `ADMIN_EMAIL` and `ADMIN_PASSWORD` env vars are set
- Or visit `/api/auth/me` — if you get 401, the server is running but admin seeding may have failed

**"Cannot find module" errors:**
- Delete `node_modules` and run `npm install` again
