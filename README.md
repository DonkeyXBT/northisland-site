# northisland.nl

The website of North Island: a home page with the projects, and a page per project.
Plain HTML and one stylesheet, no build step. GitHub Pages publishes the `main`
branch to https://northisland.nl (see `CNAME`).

```
index.html            home page (Dutch): projects, about, contact
404.html              page for unknown addresses
assets/site.css       shared styles for every page (colours, header, cards, footer)
assets/logo.svg       the North Island mark (also the favicon); apple-touch-icon.png is the square version
assets/home/          the home page's hero picture (1400 and 2400 wide) and og.jpg, the picture shown when the site is shared
rumi/index.html       Rumi | Learn Farsi: about the app and support (App Store support URL)
rumi/privacy/         Rumi's privacy policy, English and Dutch (App Store privacy URL)
assets/rumi/          Rumi's icon, header picture, mascots and screenshots
assets/cyfenced/      Cyfenced's logo (from cyfenced.com); its card links to that site
assets/tamasa/        Tamasa's app icon; no page yet (it will need support and privacy pages, like Rumi, before it goes to the App Store)
assets/veiligheidcursus/  Veiligheidcursus's logo (from veiligheidcursus.com); its card links to that site
assets/pulse/         Pulse's icon; a card only, no page and no link (the app itself is private)
```

## Adding a project

1. Make a folder for it, for example `cardgame/`, with an `index.html`. Copy
   `rumi/index.html` as a start: keep the `<header>`, `<footer>` and the
   `assets/site.css` link, and replace the content.
2. Put its images in `assets/<project>/`.
3. On the home page, copy the Rumi card (the `<a class="card project">` block in
   `index.html`) and change the link, image, title, text and tags. Remove the dashed
   "Volgende project" card when it is no longer needed.
4. Commit and push to `main`; the site updates within a minute or two.

Do not move or rename `rumi/` or `rumi/privacy/`: App Store Connect links to them.

## Previewing

Open the folder with any static server, for example `python3 -m http.server 8000`,
and go to http://localhost:8000. (Opening the files directly breaks the links that
start with `/`.)
