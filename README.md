# swissmiddleearth-website

Website for [swissmiddleearth.com](https://swissmiddleearth.com) — a field guide to Switzerland's high routes, villages, and the detail guidebooks leave out.

The site is a single Cloudflare Worker that serves a minimal "under construction" landing page. There is no framework, no build step, and no server-side runtime other than the Workers runtime.

## Tech stack

- **Cloudflare Workers** — the entire site is one Worker (`src/index.js`).
- **Wrangler** — used for local preview and deployment (`wrangler.toml`).
- No bundler, no dependencies, no frontend framework. The HTML is an inlined string literal.

## Project structure

```
.
├── README.md
├── wrangler.toml      # Worker name, entry point, compatibility date
└── src/
    └── index.js       # The Worker: request handling, redirects, HTML response
```

## Worker behavior

The Worker's default export implements a `fetch` handler with three responsibilities:

1. **Apex redirect.** Requests to `www.swissmiddleearth.com` are redirected (HTTP 301) to the apex `swissmiddleearth.com`, preserving the path and query string.
2. **Landing page.** A `GET /` request returns the inlined HTML landing page with a 200 status.
3. **404.** Any other path returns a plain-text `Not found` with a 404 status.

Response headers (`content-type`, `cache-control: max-age=300`, `x-content-type-options: nosniff`) are applied to all responses.

## Configuration

`wrangler.toml`:

| Field | Value | Purpose |
|---|---|---|
| `name` | `swissmiddleearth` | Worker name on Cloudflare |
| `main` | `src/index.js` | Entry point |
| `compatibility_date` | `2026-12-26` | Workers runtime version pin |

## Local development

Install Wrangler (if not already available) and start a local dev server:

```bash
npx wrangler dev
```

This serves the Worker at `http://localhost:8787` with live reload on edits to `src/index.js`.

## Deploy

```bash
npx wrangler deploy
```

Deployment publishes the Worker to the `swissmiddleearth` name defined in `wrangler.toml` under the currently authenticated Cloudflare account (`npx wrangler login` to authenticate).

## Routes

Cloudflare route binding (`www.swissmiddleearth.com/*` and `swissmiddleearth.com/*`) is configured in the Cloudflare dashboard or via Wrangler's `routes` field; this repo relies on the Worker being attached to the domain's route in the account.

## Contact

Write to [hello@swissmiddleearth.com](mailto:hello@swissmiddleearth.com).
