# LokalVoice website

The public website for [LokalVoice](https://lokaloptima.dev/lokalvoice/), a local dictation app for macOS.

The application source lives separately in the private `LokalOptima/lokalvoice-app` repository. This repository contains only the website and its assets.

<img width="276" height="237" alt="LokalVoice menu" src="docs/dark/menu-ready.png" />

## Edit and preview

Edit the files in `docs/` directly. `index.html` holds the page, `site.css` its layout, and `animations.css` and `animations.js` the two animations. The images are in `docs/dark/`, with the logo in `docs/logo.png`. Both purchase buttons currently open `coming-soon.html`.

Open `docs/index.html` in a browser, or preview with:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory docs
```

Then visit <http://127.0.0.1:8765/>.

## GitHub Pages

Pages publishes the `docs/` directory on `main`. There is no build step; `.nojekyll` keeps the files unchanged. Push to `main` to update the site.

The project inherits `lokaloptima.dev` from the organization's main Pages site, giving it the address <https://lokaloptima.dev/lokalvoice/>. Keep this repository's custom domain unset and do not add a `CNAME` file.

## Refresh screenshots

From the app checkout's `dev-tools` branch, with the two repositories checked out beside one another:

```sh
make website-screenshots WEBSITE_DOCS=../lokalvoice/docs
```

This updates the website images, their HTML dimensions, and `docs/screenshots.json`. Commit the results in this website repository.

## License and credits

The original website source and artwork remain covered by `LICENSE`. Public availability does not change those terms. IBM Plex Mono is distributed under its separate SIL Open Font License in `docs/fonts/ibm-plex-mono-LICENSE.txt`. See `NOTICE` for credits.
