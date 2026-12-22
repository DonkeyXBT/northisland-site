# northisland.nl

The website of North Island. GitHub Pages publishes the `main` branch to
https://northisland.nl (see `CNAME`).

Two kinds of page live here:

- **The home page is a build.** `index.html`, `assets/index-*.js`, the
  `assets/cormorant-*` fonts and `assets/still.jpg` come from the 3D river site, whose
  source is the `site/` folder of the `northisland` project. Don't edit them here.
- **The Rumi pages and the 404 page are plain HTML** with one stylesheet, and are
  edited here.

```
index.html            home page (build)
404.html              page for unknown addresses
assets/index-*.js     the 3D site (build)
assets/still.jpg      the picture shown when the site is shared (build)
assets/site.css       styles for the Rumi pages and the 404 page
assets/logo.svg       the North Island mark (also the favicon); apple-touch-icon.png is the square version
rumi/index.html       Rumi | Learn Farsi: about the app and support (App Store support URL)
rumi/privacy/         Rumi's privacy policy, English and Dutch (App Store privacy URL)
backroom/privacy/     Backroom's privacy policy, English and Dutch (App Store privacy URL; a build)
assets/rumi/          Rumi's icon, header picture, mascots and screenshots
```

`assets/home/`, `assets/cyfenced/`, `assets/tamasa/`, `assets/pulse/` and
`assets/veiligheidcursus/` belonged to the previous home page and are no longer used.

Do not move or rename `rumi/`, `rumi/privacy/` or `backroom/privacy/`: App Store Connect links to them.

## Updating the home page

1. Change the source in `site/` (names, projects and links are in `src/config.js`) and
   run `npm run build` there.
2. Here, delete `assets/index-*.js`, then copy `site/dist/index.html` over `index.html`
   and everything in `site/dist/assets/` into `assets/`. Leave the other files alone.
3. Commit and push to `main`; the site updates within a minute or two.

## Previewing

Run `python3 -m http.server 8000` in this folder and go to http://localhost:8000.
(Opening the Rumi pages directly breaks the links that start with `/`.)
