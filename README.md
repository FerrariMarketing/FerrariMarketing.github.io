# Xhulio Broshka — Portfolio

Static personal portfolio (plain HTML + CSS, no build step), published on GitHub Pages.

## Edit the site

1. Change content in `index.html` (or `privacy.html` / `assets/css/style.css`).
2. From this folder:

```powershell
git add .
git commit -m "Describe your change"
git push
```

The live site updates in about a minute.

## Add a project screenshot

1. Export a WebP image, ≤ 200 KB, width 1200px.
2. Put it in `assets/img/`.
3. Reference it in the matching project card in `index.html` with an `alt` attribute that describes the screenshot.

## Optional custom domain

1. Add a `CNAME` file in the repo root containing your domain (e.g. `www.example.com`).
2. In Cloudflare DNS, create a CNAME pointing to `<username>.github.io`.
3. Keep the record DNS-only (grey cloud) until GitHub issues the TLS certificate.
4. In the repo: **Settings → Pages → Enforce HTTPS**.
