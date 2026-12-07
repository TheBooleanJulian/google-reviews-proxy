<p align="center"><img src=".github/assets/hero.png" alt="Google Reviews Proxy: Serverless proxy for the Google Places API that serves Accurova's Google reviews to the website" width="100%"></p>

# Google Reviews Proxy

**Shows Accurova's Google reviews on the website without putting the Google API key in the browser.**

## What it does

A small set of Vercel serverless functions that call the Google Places API with a server-side key and return the result as JSON with CORS enabled, so a static site can fetch it directly.

| Endpoint | Purpose |
|---|---|
| `GET /api/reviews` | Place details and reviews for `GOOGLE_PLACE_ID` |
| `GET /api/find-place` | Runs a few fixed text searches for Accurova to look up its Place ID (setup helper) |
| `GET /api/ping`, `/api/hello`, `/api/test` | Health and configuration checks |

## Quick start

```bash
npm install
cp .env.example .env    # set GOOGLE_PLACES_API_KEY and GOOGLE_PLACE_ID
npx vercel dev          # http://localhost:3000/api/reviews
```

In production, set the same variables in the Vercel project settings.

## Stack

- Node.js 18+ serverless functions (Vercel), `node-fetch`
- Google Places API (Place Details, Text Search)

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->
