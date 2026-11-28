# MaxMen — placeholder site

Static landing page for maxmen.in. No build step.

- `index.html`, `styles.css`, `favicon.svg`
- `vercel.json`: clean URLs + basic security headers

## Run locally

```
python -m http.server 5173
```

## Deploy

Import this repo in Vercel (Framework preset: **Other**, no build command, output directory `./`), then add `maxmen.in` and `www.maxmen.in` under Project → Settings → Domains.
