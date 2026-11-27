# EMQ Stats

Next.js app for tracking EMQ team-battle attack/block stats.

## Sections

- **Viewer** (`/`, `/matches/[id]`, `/players`, `/players/[name]`) — public. Lists current and past tournaments, shows the full stats table (Correct / Attacks / Blocks / Effective variants), per-player pages with Guess Rate, Winrate, Tier Assignment, Synergy, and VN play history, plus a click-through modal listing every song a player attacked.
- **Admin** (`/admin`, `/admin/players`) — password-protected.
  - **Tour Manager** — create/edit/delete tournaments, set team rosters, paste or upload raw EMQ song-history JSON exports, and export every stored export back out as an archive.
  - **Player Manager** — per-gamemode ladder management: Set Rank vs. computed Expected Rank and promotion Expectation, plus a tab tagging usernames globally as Player or Bot.

## Tech stack

- Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS
- libSQL (SQLite via Turso; falls back to a local `./local.db` file in development — no Turso account needed locally)
- Deployed on its own subdomain behind `next start` + nginx (also deployable to Vercel)

## Local development

```bash
cp .env.example .env.local   # fill in ADMIN_PASSWORD / ADMIN_SESSION_SECRET
npm install
npm run dev
```

Visit `http://localhost:3000` for the viewer and `/admin` for the admin panel. The database schema is created automatically on first use — no migration step.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `ADMIN_PASSWORD` | Yes | Single shared password compared at the admin login door. |
| `ADMIN_SESSION_SECRET` | Yes | Session secret; changing it expires all sessions immediately. Never derived from the password. |
| `TURSO_DATABASE_URL` | No (dev) | Turso database URL. Falls back to `./local.db` when unset. |
| `TURSO_AUTH_TOKEN` | No (dev) | Turso auth token. |

Set all four on your production host (Vercel Project Settings → Environment Variables, or your server's env).

## Deployment

### Vercel

1. Push this repo to GitHub and import it in Vercel.
2. Add the environment variables above.
3. Deploy.

### Self-hosted (`next start` behind nginx)

Production runs `next start` behind nginx on the same host. Key nginx settings:

```nginx
server {
  server_name stats.serecola.com;
  client_max_body_size 64m;
  proxy_read_timeout 300s;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

- `client_max_body_size` must be raised above nginx's 1 MB default — tournament saves carry raw JSON exports (~2 MB each).
- `proxy_read_timeout` needs headroom for large-bracket saves that rebuild the player/song catalog.
- The `Host`/`X-Forwarded-*` headers tell the app which address the visitor used; without them absolute URLs point at `localhost:3000`.

Old `https://serecola.com/emq-stats/...` links redirect (308) to `https://stats.serecola.com/...` via `next.config.mjs`, so existing bookmarks keep working.

## Project structure

```
app/        — Next.js App Router pages and route handlers
components/ — React components
lib/        — data layer, stats, auth, caching, exports
docs/       — detailed implementation notes (see INTERNALS.md)
public/     — static assets
```

## Detailed implementation notes

The full internal design document — data layer and caching, authentication, export archive format, player-stats derivation, autodraft ranking, substitutes, VN plays, and more — lives in [`docs/INTERNALS.md`](docs/INTERNALS.md).