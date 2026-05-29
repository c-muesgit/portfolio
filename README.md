# Portfolio

Caleb Mueller — portfolio site, deployed to GitHub Pages at [cmueller.ca](https://cmueller.ca).

The site is built by the reusable [`ahzs645/portfolioThemes`](https://github.com/ahzs645/portfolioThemes)
engine. This repo only holds the content (`CV.yaml`) and a thin workflow that calls the engine.

## How it works

- `CV.yaml` — all portfolio content. Edit this to update the site.
- `.github/workflows/deploy.yml` — on every push to `main`, checks out the engine, builds the
  site, and deploys it to GitHub Pages on the custom domain `cmueller.ca`.

The deploy uses a random theme on every fresh load, with no theme bar, locked to the root path:

```
VITE_THEME_SELECTION_MODE=random   # random theme on every fresh load
VITE_SHOW_THEME_BAR=false          # no top bar
VITE_LOCK_ROUTE=true               # pin URL to "/", no theme-slug sub-pages
```

## Setup (one time)

1. In the repo on GitHub: **Settings → Pages → Build and deployment → Source = GitHub Actions.**
2. Under **Settings → Pages → Custom domain**, set `cmueller.ca` (the workflow also writes a
   `CNAME` file on each build).
3. At your DNS provider, point `cmueller.ca` at GitHub Pages:
   - Apex `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - (optional) `CNAME` for `www` → `<username>.github.io`

After that, every push to `main` redeploys. You can also trigger it manually from the
**Actions** tab (Deploy Portfolio → Run workflow).

## Updating content

Edit `CV.yaml`, commit, and push to `main`.
