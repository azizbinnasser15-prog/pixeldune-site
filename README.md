# pixeldune-site

Static website for **Pixel Dune Games**, served by GitHub Pages at <https://pixeldunegames.com>.
Plain HTML + CSS: no framework, no build step, no analytics. Everything in `main` is published as-is.

## Layout

```
/                         index.html (studio home + games grid)
/games/                   games list
/games/<slug>/            one page per game
/privacy/                 index of per-game privacy policies
/privacy/<slug>/          one privacy policy per game
/snugly/privacy/          Snugly privacy policy (exception to the /privacy/<slug>/ pattern; linked in every footer)
/terms/                   terms of use
/app-ads.txt              ad-network authorized sellers (root, plain text)
/assets/style.css         the only stylesheet
favicon.svg, 404.html, robots.txt, sitemap.xml, CNAME, .nojekyll
```

All internal links are root-absolute (`/privacy/...`), which works because the site is served from the custom domain root.

## Add a new game

1. Pick a URL slug, e.g. `desert-drift`.
2. Copy the folders:
   ```sh
   cp -r games/night-parking-3d   games/desert-drift
   cp -r privacy/night-parking-3d privacy/desert-drift
   ```
3. Edit `games/desert-drift/index.html`: title, description, canonical URL, text, Google Play link (`?id=<package>`), and the privacy link `/privacy/desert-drift/`.
4. Edit `privacy/desert-drift/index.html`: app name, package name, effective date, canonical URL, and the **third-party SDK table** so it matches exactly what that game ships with.
5. Add the game to the lists:
   - a new `<article class="card">` in `index.html`
   - a `<li>` in `games/index.html`
   - a `<li>` in `privacy/index.html`
6. Add both new URLs to `sitemap.xml`.
7. Commit and push to `main`; Pages redeploys in about a minute.

In Google Play Console set the game's privacy policy URL to `https://pixeldunegames.com/privacy/<slug>/` and the developer website to `https://pixeldunegames.com`.

## Edit app-ads.txt

`app-ads.txt` must stay at the site root and be plain text. Each ad network gives you its line(s) in its dashboard; append them one per line below the header, exactly as given:

```
# app-ads.txt for pixeldunegames.com - Pixel Dune Games
<ad system domain>, <your publisher/account ID>, DIRECT|RESELLER[, <certification authority ID>]
```

Only add lines copied from your own network dashboards (LevelPlay/ironSource, Unity Ads, AppLovin, Mintegral, Moloco, …) — never invented IDs. After pushing, check <https://pixeldunegames.com/app-ads.txt>; ad networks re-crawl it within about 24 hours. The domain must match the "Website" field on the Google Play store listing.

## Deploy settings

- GitHub Pages: branch `main`, folder `/` (root). Custom domain from the `CNAME` file. "Enforce HTTPS" on.
- DNS (Porkbun): `A @` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; `CNAME www` → `<github-username>.github.io`.
