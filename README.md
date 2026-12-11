# manedwolfgames.com

The website of Maned Wolf Games: a plain static site (HTML + one CSS file, no build step),
served by GitHub Pages.

- `index.html` — studio home page
- `arithal/index.html` — the Arithal page (Steam links here, so keep this path)
- `css/style.css` — all styles
- `img/` — web-sized images exported from the Arithal project

Preview locally: open `index.html` in a browser, or run `python -m http.server` here and
visit http://localhost:8000 (the 404 page needs a server).

## Domain

Live at https://www.manedwolfgames.com (custom domain set 2026-12-11; `CNAME` holds it).
DNS is at Squarespace Domains: `www` is a CNAME to `hbraun87.github.io`, and the bare
domain has GitHub Pages' four A records (185.199.108-111.153). The domain is verified in
GitHub (account Settings → Pages); keep the `_github-pages-challenge-hbraun87` TXT record.
Leave the Google email records (MX, SPF, DKIM, site verification) alone.
