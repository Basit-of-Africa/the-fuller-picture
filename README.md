# The Fuller Picture

A one-page, fully sourced website showing what Nigeria has built since 2020 — economy, infrastructure, energy, tech, students, culture and sport — alongside an honest section on what is still broken.

Every figure on the page links to a named, checkable source (CBN, NBS, FATF, NERC, World Bank, ACLED and major outlets). The full list is in the "Sources and method" section at the bottom of the page.

## Run it

It is a single static file with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Any static host works: GitHub Pages (Settings → Pages → deploy from `main`, root folder), Netlify or Cloudflare Pages.

## Before sharing publicly

- Fill in who runs and funds the site in the footer.
- Re-check figures that change over time (inflation, reserves, GDP) and update the "Last checked" date.
- Facts that rest on news reports rather than official data: Flutterwave's valuation (via TechCabal), the NELFUND loan totals (TVC News) and Lagos Blue Line ridership (LAMATA, via Heinrich Böll Stiftung).

## Editing

Content lives in `index.html`. The timeline, tech cards and people cards are arrays near the bottom of the file; the source list is built automatically from every link on the page.
