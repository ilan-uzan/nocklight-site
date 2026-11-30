# dawnstring-site

The public website for **Dawnstring** (iOS, bundle `dev.ilanuzan.dawnstring`), served by GitHub Pages from `main` at
https://ilan-uzan.github.io/dawnstring-site/

| Path | What | Used by |
|---|---|---|
| `/` | Home | App Store Connect › Marketing URL |
| `/support/` | Support and FAQ | App Store Connect › Support URL, in-game Settings |
| `/privacy/` · `/privacy/fr/` | Privacy Policy (EN, FR) | App Store Connect › Privacy Policy URL, in-game Settings |
| `/terms/` · `/terms/fr/` | Terms of Use (EN, FR) | in-game Settings |

Plain static HTML, no build step. Fonts (Bodoni Moda, Archivo, both OFL) are self-hosted so the site loads nothing from third parties; the privacy policy says so. Images are web-sized copies of the paintings in the app's `Assets.xcassets/Art`.

When the app's data handling changes (a new SDK, analytics, a server), update **both** policy languages, bump the effective date, and update the App Privacy answers in App Store Connect in the same change. The French text prevails for Quebec residents, so keep the two in step.
