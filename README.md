# fritjofsson.com

A single static page. No build step.

- `index.html`: the whole site
- `companies.json`: the CF-03 "companies backed" list
- `c-legs.jpg`: the C.legs photo in CF-04
- `.pages.yml`: optional form editor config for Pages CMS

## Add a company

Open `companies.json` on GitHub, click the pencil, copy an existing entry and change it:

```json
{
  "name": "Example",
  "url": "https://example.com",
  "description": "one line shown on hover",
  "colour": "#5B63D3"
},
```

Watch the commas: every entry ends with `},` except the last one, which ends with `}`.
Order doesn't matter (the site sorts A-Z), and the "companies backed" knob in CF-02 counts the list itself.
Leave `url` as `""` for a tile without a link. Commit, and Cloudflare publishes it in about a minute.

## Hosting

Cloudflare Pages, connected to this repo. Framework preset: None. Build command: empty. Build output directory: `/`.
