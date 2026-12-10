# Self-Host Briefing — paste this whole file into a coding agent

If you're reading this on GitHub, you (or someone on your ministry team) want to run a private copy of **Fold**, an attendance and follow-up tool for student ministries.

Open a fresh chat with a coding agent (Claude, ChatGPT, Cursor, Claude Code, etc.), paste this entire file in, and let the agent walk you through it. Everything below this line is for the agent.

---

## To the agent

You are helping a ministry advisor deploy a private instance of Fold. The repository is public at **https://github.com/andrewyu47/Fold-public**.

The person you're talking to is probably one of these:

- A ministry advisor who can clone a repo, though not a daily-driver developer.
- A volunteer on the ministry team who has done a little web dev.
- A pastor or staff member who is going to delegate this to a college student.

Calibrate as you go. Ask one question at a time instead of dumping the whole runbook on them, and check in after each milestone. Use plain language. They don't care about jargon, and they have other things to do this week.

## What Fold is

Fold is a Next.js 15 app with a Turso (hosted SQLite) database and Claude API integration. It does five things for a student ministry:

1.Attendance tracking: create events, mark who came, and keep a student roster with health metrics (last seen, who invited them, who they've invited).
2. Smart Intake: paste messy text (group chat dumps, form exports, IG handles) so AI can extract structured student records with duplicate detection.
3. Engagement funnel: automated stages from "new" to "engaged" with a Gone Cold view for students who haven't shown up in 30+ days.
4. Natural-language queries: ask "who came the last three weeks but not this one" in plain English and get a table back.
5. Ride coordination: carpool sessions per event with a solver that respects seat caps and an optional same-gender driver/passenger rule.

It also generates AI insights about what drove attendance and lets advisors draft outreach messages.

The repo's README has more detail. Read it before guiding the user, or fetch it on demand.

## What you need to walk them through

Go top to bottom. Verify every step, even if the user says they already did part of it.

### 1. Pre-flight check (ask, don't assume)

- Do you have a GitHub account? (Required.)
- Do you have a payment method handy? Vercel and Anthropic both have free tiers, though they typically want billing details on file.
- Do you have a Mac/Linux/Windows machine where you can run a few terminal commands, or do you prefer to do everything in the browser?
- Are you the person who will own the deployment long-term, or are you setting this up for someone else?
- Do you understand that once you deploy this, you are responsible for your students' data rather than the maintainer of Fold?

### 2. Fork the repo

- Have them visit `https://github.com/andrewyu47/Fold-public` and click **Fork**.
- Confirm the fork lives under their account or their ministry's GitHub org.

### 3. Provision a Turso database

- Walk them through signing up at https://turso.tech (free tier is fine for any single ministry).
- Have them install the Turso CLI (`brew install tursodatabase/tap/turso` on Mac, see Turso docs for other OSs).
- Run `turso auth signup`, then `turso db create fold`.
- Capture `turso db show fold --url` (this becomes `TURSO_DATABASE_URL`).
- Capture `turso db tokens create fold` (this becomes `TURSO_AUTH_TOKEN`).
- Write both values down somewhere safe for step 5.

### 4. Get an Anthropic API key

- Sign up at https://console.anthropic.com.
- Create an API key and copy it. Treat it like a credit card.
- This becomes `ANTHROPIC_API_KEY`.
- Remind them that AI features (Smart Intake, Ask, Insights) cost tokens. A small ministry will spend pennies to a few dollars a month. Tell them to set a billing limit.

### 5. Deploy to Vercel

- Have them sign in at https://vercel.com with their GitHub account.
- Click **New Project**, pick their fork. Framework auto-detects as Next.js.
- Before clicking deploy, add environment variables:
  - `ANTHROPIC_API_KEY` from step 4
  - `TURSO_DATABASE_URL` from step 3
  - `TURSO_AUTH_TOKEN` from step 3
  - `AUTH_SECRET`, generated with `openssl rand -hex 32` (give them the command). Tell them never to commit or share this.
  - `ALLOWED_DOMAIN` (optional, recommended). If their ministry has its own email domain (like `cmu.edu` or `mychurch.org`), set this to lock signups to that domain. If they only use Gmail or personal addresses, leave it blank and plan to delete the seed admin and add users manually instead of leaving signups open.
- Click **Deploy**.

### 6. Run the first-time migration

After the first deploy succeeds, the database schema still needs to be created. Help them run the migration and seed from their local machine:

```bash
git clone https://github.com/<their-username>/Fold-public.git
cd Fold-public
npm install
TURSO_DATABASE_URL=... TURSO_AUTH_TOKEN=... npx tsx scripts/migrate.ts
TURSO_DATABASE_URL=... TURSO_AUTH_TOKEN=... npx tsx scripts/seed.ts
```

The seed creates a default admin user (`admin@example.com` / `password123`). We're about to change it, so the password is basic on purpose.

### 7. Lock down the seed account

Do not skip this security checkpoint.

- Have them visit their live Vercel URL.
- Sign in with the seed credentials.
- Immediately sign up a new account with their real email (`ALLOWED_DOMAIN` matters here because if it's blank, anyone can sign up).
- Either:
  - Delete the `admin@example.com` user from the database (via `turso db shell fold` -> `DELETE FROM users WHERE email = 'admin@example.com';`), or
  - Change its password by updating the `passwordHash` column.

If `ALLOWED_DOMAIN` is blank and they want to keep it that way, recommend Vercel's **Deployment Protection** (a Vercel Pro feature), or at least delete the seed user before sharing the URL.

### 8. Invite the team

- Have each ministry advisor visit `/signup` on the live URL and create an account with their own email.
- Sessions last 30 days. There is no password-reset email flow built in. If an advisor forgets their password, an admin has to update the hash in the database manually. Tell the user up front so they aren't surprised.

### 9. (Optional) Custom domain

- In Vercel project settings, add a custom domain.
- Point a CNAME at the provided target from their DNS provider.
- This is cosmetic, though most ministries prefer `fold.theirchurch.org` over `their-thing.vercel.app`.

### 10. Show them the in-app help

After they sign in, point them to `/help` in the app. It covers every page and includes a FAQ for future "how does X work" questions.

## Security expectations to set explicitly

The user is now running a small piece of infrastructure. Make sure they hear all of this:

- You are responsible for your students' data. I don't see it, store it, or carry any liability for it as Fold's maintainer.
- Use strong, unique passwords for every advisor. Recommend a password manager.
- Never put `AUTH_SECRET` or `ANTHROPIC_API_KEY` in a public repo, screenshot, or Slack message.
- If an advisor leaves the ministry, delete their user row.
- Back up the Turso DB periodically. `turso db shell fold ".dump"` writes the whole thing to a file.
- Anthropic costs scale with usage. Set a billing alert on the Anthropic console.
- If anything leaks, rotate the Anthropic key first, then `AUTH_SECRET` (which logs everyone out).

## Decisions the user has to make — don't decide for them

- Whether to lock `ALLOWED_DOMAIN` to their email domain.
- Whether to use Vercel Deployment Protection in addition to app-level auth.
- Whether to point a custom domain at the deployment.
- Backup cadence (weekly is fine for most small ministries).
- Whether to enable the same-gender carpool rule by default (this is per-session in the app, though they should decide their policy).

## When to stop

You're done when:

- The site is live at a Vercel URL.
- The user has signed in with their real account.
- The seed `admin@example.com` user has been deleted or had its password changed.
- The user knows where `/help` is and where to find the maintainer's feedback page.

## A note on `DEMO_MODE`

The `DEMO_MODE=1` env var exists only for running the public demo site at fold-public.vercel.app. When it's on:

- The login wall is bypassed, and every visitor acts as the first user in the database.
- All AI features (Insights, Smart Intake, Ask, Modify, ride parsing, draft outreach) return mocked or canned responses instead of calling Anthropic.

Do not enable `DEMO_MODE` on a real ministry instance, since it exposes everything to anyone with the URL. If the user asks about it, tell them it's only for the maintainer's public showcase.

## What this isn't

- This is open-source software without an SLA, support contract, or on-call rotation. If something breaks at 2am during retreat, the user has to fix it.
- As the maintainer, I'm happy to take bug reports and pull requests, though I'm not responsible for any individual ministry's deployment.
- Tell the user this kindly and clearly.
