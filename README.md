# mamubeenkhan.github.io — personal site

Static site. No build step, no framework, no dependencies. Open
`index.html` in a browser and it works.

## Layout

```
index.html          home: hero + product dock, numbers, products (B2B), also shipped,
                    services + process, about, contact
style.css           the entire design system, mobile first
work/*.html         one case study per product
images/apps/        app icons and screenshots
images/mubeen.png   portrait
build-cases.py      one-off generator that produced work/*.html
```

## Editing

Edit the HTML directly. `build-cases.py` created the case-study pages so they
started out identical; it is not a build step and you do not need to run it
again. Its copy is now older than the pages (the December 2026 copy edit and
the Longrun launch were made in `work/` directly), so **do not run it**: it
**overwrites** everything in `work/`.

**Images.** Pages load `.webp` copies sized for display (icons 144px, phone
screens 400px wide, portrait 128px); the full-size originals sit beside them
and are kept for the store listings, `og:image` and JSON-LD. When you replace
an image, make a new `.webp` copy at the same size, or the page will keep
showing the old one. The CuePaste screenshots stay as JPEG: they are desktop
captures and become unreadable at 400px.

To add a product, copy an existing file in `work/`, then add a card to the grid
in `index.html`.

## Things that are deliberate

- **Mobile first.** Every base rule in `style.css` targets a phone. Media
  queries only ever add — `min-width`, never `max-width`. Check any change at
  360px wide before anything else.
- **A sticky action bar on phones only.** WhatsApp and email, always reachable,
  hidden above 760px where the header is already visible.
- **Light only.** Every visitor sees the same site whatever their system
  preference. Every colour is a custom property at the top of `style.css`;
  the old dark palette is kept there too, one `data-theme="dark"` away.
- **Modelled on indie-maker homepages** (levels.io, marclou.com, paco.me): a
  face and one sentence at the top, every shipped product in the hero dock,
  numbers instead of adjectives, products as scannable rows. Fonts are Geist
  and Geist Mono. The orange is a deeper burnt orange (#c2410c) so white
  button text passes contrast.
- **The dock** in the hero lists every product on the site. Add a new
  product there as well as in `#products` or `#work`.
- **48px minimum touch targets** on every button and link in the bar.
- **Products with no artwork get a monogram tile** (`.mono-tile`), rather
  than borrowing another app's icon.

## Positioning

The site leads with **indie B2B tools** — Screenshotline for developers,
AdLib for marketers — because two tools for people at work are a stronger
identity than a list of unrelated consumer apps. Those two are featured in
`#products`; everything else lives in `#work` as the track record. Keep new
B2B products in `#products` and consumer apps in `#work`.

`work/screenshotline.html` was written by hand, not by `build-cases.py`, and
the hero image `images/apps/screenshotline-home.png` was captured by
Screenshotline itself. Re-capture it when the screenshotline.com home page
changes: `curl -o images/apps/screenshotline-home.png
"https://screenshotline.com/demo?url=https%3A%2F%2Fscreenshotline.com"`.

## To update

- **Contact details** appear in `index.html` and in every `work/*.html` (the
  mailto and the `wa.me` link). Change them everywhere, or edit
  `build-cases.py` and regenerate.
- **A custom domain**: add a `CNAME` file containing the bare domain, point the
  DNS at GitHub Pages, then update the `canonical` and `og:url` tags in
  `index.html`.
- **The gym client is anonymous** at their request. If they agree to be named,
  update `work/gym-management.html`.
