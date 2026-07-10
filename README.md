# DAOT Ranked — Danny's AOT combat records

The ranked website for the **Danny's AOT Ranked** Attack on Titan Minecraft server.
Plain HTML/CSS/JS — no frameworks, no build step. A handful of vanilla JS
serverless functions (`api/`) receive combat events from the game server,
score them, and serve the leaderboards.

```
index.html / rankings.html / player.html / leaderboards.html / admin.html
css/style.css            the whole design system
js/                      page scripts (ES modules)
api/                     serverless functions (Vercel) — ingest, reads, admin
db/schema.sql            run once in Supabase to create the database
mod/                     daot-link Fabric mod (streams kills to /api/ingest)
scripts/dev-server.mjs   zero-dependency local server
```

## Run it locally

Needs only Node 18+ (no npm install):

```
node scripts/dev-server.mjs
```

Open **http://localhost:3000**. Without a database configured, every page runs
on built-in sample data (a banner says so) — the full design works out of the box.

## Going live

1. **Database** — create a free project at supabase.com, open the SQL editor,
   and run `db/schema.sql` once.
2. **Deploy** — push this folder to a Git repo and import it into Vercel
   (no framework preset needed). Set these env vars on the project:
   - `SUPABASE_URL` — Supabase → Settings → API → Project URL
   - `SUPABASE_SERVICE_ROLE_KEY` — same page, service_role key (keep secret)
   - `DAOT_INGEST_SECRET` — any long random string; shared with the mod
   - `ADMIN_KEY` — the key staff use to unlock `/admin`
   - `NODEJS_HELPERS` — set to `0` so Vercel passes raw request bodies
     through (required for the ingest signature check)
3. **Minecraft link** — build and install the Fabric mod in `mod/`
   (see `mod/README.md`), then put the site URL + `DAOT_INGEST_SECRET`
   in `config/daot-link.json` on the server. Kills, deaths, and titan
   takedowns start flowing into the site automatically.

For local testing with a real database, copy `.env.example` to `.env`,
fill it in, and restart the dev server. Simulate the mod with:

```
DAOT_INGEST_SECRET=<secret> node scripts/simulate-ingest.mjs          # normal batch
DAOT_INGEST_SECRET=<secret> node scripts/simulate-ingest.mjs --farm   # anti-farm path
```

## How scoring works

- The mod posts signed batches to `POST /api/ingest`
  (`x-daot-signature: sha256=<hmac_sha256(secret, body)>`). Each event carries
  a unique `idempotency_key`, so retries never double-count.
- Points come from the `scoring_rules` table (editable in `/admin`):
  by default +25 player kill, −15 death, +30/+40/+60 pure/abnormal/shifter titan.
- **Anti-farm**: killing the same victim repeatedly within 10 minutes scores
  half points (3rd–4th kill), then zero + flagged for staff review (5th+).
- **Tiers** (HT1–LT5 per mode: ODM / Shifter / Titan) stay hand-assigned by
  staff testers in `/admin` — separate from combat points.
- **Seasons**: season standings sum the points ledger; starting a new season
  in `/admin` resets the season board but keeps all-time records.

## Tests

```
npm test        (runs node --test — scoring, validation, HMAC, tiers)
```
