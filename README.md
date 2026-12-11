# manedwolfgames.com

The website of Maned Wolf Games: a plain static site (HTML + one CSS file, no build step),
served by GitHub Pages.

- `index.html` — studio home page
- `arithal/index.html` — the Arithal page (Steam links here, so keep this path)
- `css/style.css` — all styles
- `img/` — web-sized images exported from the Arithal project

Preview locally: open `index.html` in a browser, or run `python -m http.server` here and
visit http://localhost:8000 (the 404 page needs a server).

## Going live on manedwolfgames.com

Until the domain moves from Google Sites, the site is served at
https://hbraun87.github.io/manedwolfgames/. To switch:

1. Add a `CNAME` file containing `www.manedwolfgames.com` (or set the custom domain in
   the repo's Settings → Pages).
2. At the domain registrar, point `www` (CNAME record) to `hbraun87.github.io`, and the
   bare domain (A records) to GitHub Pages' addresses.
3. Tick "Enforce HTTPS" in Settings → Pages once the certificate is issued.

`404.html` uses root paths (`/css/...`), so it only looks right once the site is at the
domain root.
