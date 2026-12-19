# lumaemusic.app

The website is the `docs/` folder: plain HTML, one stylesheet, one small script,
self-hosted fonts and images. There is no build step to publish it and it loads
nothing from other sites.

| Page | File |
| --- | --- |
| Lumae Music | `docs/index.html` |
| Lumae guide (setup, offline, speakers, car, widgets, sound, AI, Undertone) | `docs/guide/index.html` |
| Preparing music for Undertone, with its blank template | `docs/guide/undertone/index.html`, `docs/assets/undertone/undertone-details-template.csv` (a copy of the app repo's `docs/templates/undertone-details-template.csv`) |
| Lumae Radio | `docs/radio/index.html` |
| Lumae Radio guide (install, Home Assistant, API) | `docs/radio/docs/index.html` |
| Lumae Books (in testing; screens from the Android test build, `docs/assets/img/screens/books-*.webp`, with public-domain books and made-up podcasts; no share image yet) | `docs/books/index.html` |
| Lumae Web (screens from the dev stack's made-up library in headless Edge at 1280×800, 2×, saved as 1920×1200 WebP, `docs/assets/img/screens/web-*.webp`; no share image yet) | `docs/web/index.html` |
| What's new (changelog) | `docs/changelog/index.html` and `feed.xml`, built from `CHANGELOG.md` |
| Privacy | `docs/privacy/index.html`, built from `PRIVACY.md` |
| Lumae Books privacy | `docs/books/privacy/index.html`, built from `BOOKS-PRIVACY.md` |
| Not found | `docs/404.html`, built |

## Preview

```sh
node tools/serve.mjs
```

Then open http://127.0.0.1:8095/. It serves `docs/` the way GitHub Pages does.

## After editing

- **The header or footer:** edit them in `docs/index.html` only, between the
  `site-header` and `site-footer` markers, then run `node tools/build-site.mjs`
  to copy them into the other pages.
- **The privacy policies:** edit `PRIVACY.md` or `BOOKS-PRIVACY.md`, then run
  `node tools/build-site.mjs`.
- **What's new:** add a release to `CHANGELOG.md` (newest first, under its
  product), then run `node tools/build-site.mjs`. Each release is a
  `### Name {#id}` heading with a `> ` meta line under it, and names its date
  ("November 7, 2026") in one of the two. List only what a build or update has
  actually delivered. Write links to the site in full
  (`https://lumaemusic.app/...`); the page makes them relative.
- **Before publishing:** run `node tools/check-site.mjs`. It checks every link,
  image, font and `#anchor`, alt text, ids, and that nothing loads from another
  site. The app repository's tests run both scripts.

Screenshots in `docs/assets/img/screens/` come from the app's design harness
with made-up music. To replace one, keep the name and size (780×1688 WebP).
Capture with the browser window exactly 390×844 at 2× and the harness sidebar
hidden, so the phone fills the window: sheets that open as modals then land on
the phone, and screens see a phone-sized window. The harness frame draws the
iPhone status bar; set the clock to 9:41.

`docs/assets/img/og/` holds the 1200×630 images shown when a page is shared.
They're drawn by `tools/og/og.html` from the screenshots: open it from disk at
1200×630 with `?kind=music` or `?kind=radio`, capture the page, and save it as a
JPEG (`og-music.jpg`, `og-radio.jpg`).

## Publish with GitHub Pages

1. In this repository on GitHub: **Settings → Pages → Build and deployment →
   Deploy from a branch**, branch `main`, folder `/docs`.
2. `docs/CNAME` already holds `lumaemusic.app`. At your domain registrar, point
   the apex domain at GitHub Pages with four `A` records (`185.199.108.153`,
   `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and, for IPv6, four
   `AAAA` records (`2606:50c0:8000::153` to `2606:50c0:8003::153`). Optionally
   add `www` as a `CNAME` to `rendyhd.github.io`.
3. Verify the domain under your GitHub account's **Settings → Pages**, then tick
   **Enforce HTTPS** once the certificate is issued.

The privacy policy's "This website" section says the site is hosted on GitHub
Pages. If you host it elsewhere, update that sentence.
