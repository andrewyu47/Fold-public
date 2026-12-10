# Fold

**Event management and ride coordination for student organizations, with attendee analytics and AI built in.**

I built Fold so campus ministries and student groups have a single dashboard for tracking who shows up and who invites whom, plus how to follow up. You can paste a messy attendance list for the AI to parse, or ask questions in plain English.

## What it does

- **Dashboard**: A 30-day snapshot of events hosted, total check-ins, unique attendees, and new students. Interactive charts plot attendance trends and engagement funnels alongside demographic breakdowns.
- **Events**: Create events and mark attendance with a quick-add form. Per-event breakdowns show first-timers versus returners and gender split, along with invite chains.
- **Students**: A searchable roster with health metrics for each person, covering attendance frequency, who invited them, who they've brought, and how many contact attempts have been made. A "Gone Cold" tab lists students who haven't shown up in 30+ days.
- **Smart Intake**: Paste unstructured text in whatever format you collected it (names and phone numbers, or Instagram handles) and AI extracts structured student records with duplicate detection built in.
- **Engagement Funnel**: Track students across stages from "new" to "engaged." You can filter by stale responses or missing contact attempts, or look up inactive status, while an automated sweep moves students between stages based on activity.
- **Ride Coordination**: Create carpool sessions for each event, such as rides there and back or Sunday morning. You can assign drivers and riders while managing seat constraints.
- **Natural Language Queries**: Ask questions like "who came to the last 3 events but not this week" or "all freshmen who were invited by someone" and get the results back as a table.

## Tech Stack

- **Next.js 15** (App Router, Turbopack)
- **Turso** (hosted SQLite) + Drizzle ORM
- **Claude API** (Haiku for parsing and insights)
- **Tailwind CSS** + Recharts
- **TypeScript** end-to-end

## Getting Started

```bash
# Clone and install
git clone https://github.com/andrewyu47/Fold-public.git
cd Fold-public
npm install

# Configure environment
cp .env.example .env.local
# Add your ANTHROPIC_API_KEY, TURSO_DATABASE_URL, and TURSO_AUTH_TOKEN

# Create a Turso database (free tier)
# turso db create fold
# turso db tokens create fold

# Set up the database
npx tsx scripts/migrate.ts
npx tsx scripts/seed.ts

# Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and sign in with `admin@example.com` / `password123`.

## Authentication

Fold uses **per-person email + password** accounts through [Better Auth](https://better-auth.com), with bcrypt password hashing and DB-backed cookie sessions on a 30-day TTL. Out of the box there is no SSO or OAuth, and no magic-link login either, though Better Auth can add them later in a few lines.

- Each user signs up at `/signup` with their own email and password.
- Set `ALLOWED_DOMAIN=yourchurch.org` to restrict signups to a single email domain, or leave it blank to allow any email.
- The seed creates an initial `admin@example.com` / `password123` account. **Change the password (or delete the user) before going to production.**
- `AUTH_SECRET` needs to be a long random string. Generate one with `openssl rand -hex 32`.

## Deploying Your Own Copy

For a single ministry or student group, the simplest path is to fork this repo and deploy your own instance. Your data stays in your own Turso database, and you use your own Anthropic key.

> **Not technical?** [`SELF_HOST.md`](./SELF_HOST.md) is a single file you can paste into Claude or ChatGPT so it walks you through the whole setup.

### Option A — Vercel (recommended)

1. **Fork** this repo on GitHub.
2. **Create a Turso database** (free tier):
   ```bash
   brew install tursodatabase/tap/turso   # or see https://docs.turso.tech
   turso auth signup
   turso db create fold
   turso db show fold --url               # → TURSO_DATABASE_URL
   turso db tokens create fold            # → TURSO_AUTH_TOKEN
   ```
3. **Import the fork into Vercel** at [vercel.com/new](https://vercel.com/new). The framework preset auto-detects as Next.js.
4. **Add environment variables** in the Vercel project settings:
   - `ANTHROPIC_API_KEY`, from [console.anthropic.com](https://console.anthropic.com)
   - `AUTH_SECRET`, generated with `openssl rand -hex 32`
   - `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`, from step 2
   - `ALLOWED_DOMAIN` (optional), such as `yourchurch.org`
5. **Deploy.** After the first build, run the migration once against your Turso DB from your local machine:
   ```bash
   TURSO_DATABASE_URL=... TURSO_AUTH_TOKEN=... npx tsx scripts/migrate.ts
   TURSO_DATABASE_URL=... TURSO_AUTH_TOKEN=... npx tsx scripts/seed.ts
   ```
6. Open your Vercel URL and sign in with the seed account. Change the password, then invite your team to sign up.

### Option B — Cloudflare Pages

Cloudflare Pages can run Next.js through the official adapter, though it takes slightly more setup than Vercel.

1. Fork the repo and set up Turso the same way as above.
2. Install the Cloudflare adapter in your fork:
   ```bash
   npm install --save-dev @cloudflare/next-on-pages
   ```
3. In **Cloudflare → Workers & Pages → Create → Pages → Connect to Git**, pick your fork.
4. Build settings:
   - **Build command:** `npx @cloudflare/next-on-pages@1`
   - **Build output directory:** `.vercel/output/static`
   - **Compatibility flags:** `nodejs_compat`
5. Add the same environment variables from the Vercel section.
6. Run the migration and seed scripts against your Turso DB from your local machine using the same commands as above.

> **Note:** I test this codebase primarily on Node-runtime Next.js. If you run into issues with Node-only APIs on Cloudflare's edge runtime, Vercel is the easier path.

### Custom domain

Both Vercel and Cloudflare let you attach a custom domain in the project settings. Point a CNAME from your DNS provider to the platform's target.

## Configuration

| Variable | Description | Default |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | Claude API key (required for AI features) | none |
| `AUTH_SECRET` | Session signing secret | none |
| `TURSO_DATABASE_URL` | Turso database URL | none |
| `TURSO_AUTH_TOKEN` | Turso auth token | none |
| `ALLOWED_DOMAIN` | Restrict signups to a specific email domain | any |
| `HOST` | Bind address | `127.0.0.1` |
| `DEMO_MODE` | `1` to bypass login and mock AI insights for a public demo. **Never set this on a real ministry instance.** | unset |

## Project Structure

```text
src/
  app/           # Next.js pages and API routes
    api/         # Backend endpoints (intake, rides, funnel, query)
    events/      # Event CRUD and attendance
    students/    # Student profiles and contact logs
    funnel/      # Engagement pipeline
    query/       # Natural language search
  lib/           # Shared utilities
    rides/       # Carpool solver and constraints
    funnel/      # Stage management and dedup
  components/    # Reusable UI (RideSessionEditor)
drizzle/         # Schema and migrations
scripts/         # Seed data, dev fixtures, smoke tests
```

## License

MIT
