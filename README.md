# Deckade

Pick a decade. Build a deck. Win on plays.

Live at **https://deckade.app** (GitHub Pages, served from the root of `main`).

## What's here

| File | Purpose |
|---|---|
| `index.html` | The whole game: one self-contained page (styles, fonts link, scripts, catalogue all inline). |
| `CNAME` | Tells GitHub Pages to serve the site at `deckade.app`. Don't delete it. |
| `.nojekyll` | Serves files as-is (skips Jekyll processing). |

The page talks to the Deckade Supabase project with a **publishable** key (safe to be public). Never commit a Supabase secret / service-role key to this repo: it is public.

## How to republish

The master copy lives in the project files at `website/live/index.html`. When it changes:

1. Copy `website/live/index.html` over `index.html` in this repo (same name, repo root).
2. Commit and push to `main` (or merge a PR into `main`).
3. GitHub Pages rebuilds automatically in a minute or two. Hard-refresh deckade.app to see it.

Leave `CNAME` and `.nojekyll` untouched.

## GitHub Pages settings

Settings → Pages:
- Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
- Custom domain: `deckade.app`, then tick **Enforce HTTPS** once the certificate is issued.

## DNS (GoDaddy)

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | alexfloyd42.github.io |

Remove any other A record on `@` (e.g. GoDaddy's parked/forwarding record).
