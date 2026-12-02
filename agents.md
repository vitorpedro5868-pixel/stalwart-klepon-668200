# Working on this site

FBZINX STORE: a single-page game catalog where every game costs R$ 5,00 and
orders are sent through WhatsApp. Static HTML with inline CSS and JavaScript.
There is no build step, no package manager, and no framework.

## Where things are

- `index.html`, the entire page (styles and script are inline).
- `favicon.svg`, the browser tab icon.

In the `<script>` block:

- `WHATSAPP` is the number orders are sent to (country code + area code, digits only).
- `PRICE` is the price per game.
- `games` is the list of 13 games (name, size, rating, cover). Each game has
  an `art` object used to draw an automatic SVG cover (colors, title lines and
  a motif key handled by `motif()`). To use a real cover photo, put the file in
  a `capas/` folder and set `capa` (e.g. `capa:"capas/gta-san-andreas.jpg"`);
  if the file fails to load, the automatic cover is shown instead.

The game cards, the table and the hero cover fan are all generated from `games`.

## Rules

Do not add a `package.json`, a lockfile, or a `netlify.toml` with a `[build]`
section. The site is published as-is, without a build.

If the number of games changes, update the "13" texts (badges, hero, combos,
table footer and totals) to match.
