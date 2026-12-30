# crouton-recipes

Recipe pages served by GitHub Pages so the Crouton app can import them from a link or QR code.

## Layout

- `/<slug>/index.html` — one recipe per folder. Each page has a `<script type="application/ld+json">` schema.org `Recipe` block (what Crouton reads) plus readable ingredients and steps.
- `/index.html` — a plain list linking each recipe folder.
- `.nojekyll` — serve files as-is.
- `.github/workflows/pages.yml` — publishes the site on each push to `main`, or by hand from the Actions tab (Deploy recipe pages > Run workflow). Pages source must be set to **GitHub Actions**.

Live address of a recipe: `https://josmiranda5454.github.io/crouton-recipes/<slug>/`

## Adding a recipe

1. Make `/<slug>/index.html` with the JSON-LD block, ingredients and steps. Credit the source, flag anything the source didn't give, never invent amounts.
2. Add a link to it in `/index.html`.
3. Make a QR code for its live address.

Recipes only: no names or personal details on these pages, since they're public.
