# drawerdev.github.io

The website for drawerdev, who makes apps for old Android phones. It is published with GitHub Pages at <https://drawerdev.github.io/> from the root of the `master` branch.

## Files

| Path | What it is |
|---|---|
| `index.html` | English page (default) |
| `ja/index.html` | Japanese page |
| `r/index.html` | Short URL page for the report form, for old phones |
| `hauntchat/index.html` | English page for HauntChat |
| `ja/hauntchat/index.html` | Japanese page for HauntChat |
| `sitemap.xml` | List of pages for search engines |
| `robots.txt` | Crawler rules, and where the sitemap is |
| `style.css` | Shared stylesheet |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are (no Jekyll build) |

## Rules for this site

- Plain HTML and CSS. No build step. Pages must read fine with JavaScript off.
- No external fonts, CDNs, analytics or tracking.
- Must not break on desktop browsers or on old Firefox and the built-in browsers of Android 5–7. Keep CSS simple (no custom properties, no grid).
- Links use relative paths ending in `index.html`, so the pages also open straight from disk.
- When you change one language, change the other one too.

## Still coming soon

Search for `Coming soon` / `準備中`. These mark apps that are not released yet (status, release links, issue links and checksum rows) and GitHub Sponsors, which is shown without a link for now. When an app is released, fill in its row with values taken from the real APK.

## Preview

Open `index.html` in a browser. Or serve the folder locally, for example `python -m http.server`, and open <http://localhost:8000/>.
