# fritjofsson.com

One static page. No build step, no server code.

```
public/index.html      the whole site
public/companies.json  the CF-03 "companies backed" list (the CF-02 knob counts it)
public/c-legs.jpg      the C.legs photo in CF-04
public/og.png          link preview image
wrangler.jsonc         Cloudflare config (Worker "dotcom", serves ./public)
```

## Deploy

Every commit to `main` on GitHub goes live in about a minute (Cloudflare Workers Builds runs `npx wrangler deploy`).
GitHub is the only source of truth: never deploy from a local copy, and pull before editing.

## Add a company

Open `public/companies.json` on GitHub, click the pencil, copy an existing entry and change it:

```json
{
  "name": "Example",
  "url": "https://example.com",
  "description": "one line shown on hover",
  "colour": "#5B63D3"
},
```

Every entry ends with `},` except the last one, which ends with `}`. Order doesn't matter (the site sorts A-Z).
Leave `url` as `""` for a tile without a link. Commit, and it's live in about a minute.
