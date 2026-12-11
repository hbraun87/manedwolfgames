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

Live at https://www.manedwolfgames.com (`CNAME` holds it). DNS is at Squarespace Domains:

- `www` is a CNAME to `hbraun87.github.io`; GitHub serves it with its own certificate.
- The bare `manedwolfgames.com` uses Squarespace domain forwarding (Website → Domain
  forwarding): `@` → `https://www.manedwolfgames.com`, temporary (302), paths kept.
  Squarespace manages its A records; do not add GitHub A records while it is on.
- The domain is verified in GitHub (account Settings → Pages); keep the
  `_github-pages-challenge-hbraun87` TXT record.
- Leave the Google email records (MX, SPF, DKIM, site verification) alone, and never
  click Squarespace's "Update DNS records" / Squarespace Defaults, which would replace `www`.
