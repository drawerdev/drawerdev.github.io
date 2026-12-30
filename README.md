# drawerdev.github.io

The website for drawerdev, who makes light apps for old and new Android phones. It is published with GitHub Pages at <https://drawerdev.github.io/> from the root of the `master` branch.

## Files

| Path | What it is |
|---|---|
| `index.html` | English page (default) |
| `ja/index.html` | Japanese page |
| `r/index.html` | Short URL page for the report form, for old phones |
| `hauntchat/index.html` | English page for HauntChat |
| `ja/hauntchat/index.html` | Japanese page for HauntChat |
| `kurakagi/index.html` | English page for Kurakagi |
| `ja/kurakagi/index.html` | Japanese page for Kurakagi |
| `hophutch/index.html` | English page for HopHutch |
| `ja/hophutch/index.html` | Japanese page for HopHutch |
| `news/index.html` | English page: new versions and what changed |
| `ja/news/index.html` | Japanese page: new versions and what changed |
| `install/index.html` | English page: how to install |
| `ja/install/index.html` | Japanese page: how to install |
| `safe/index.html` | English page: official sources, checksums, network use |
| `ja/safe/index.html` | Japanese page: official sources, checksums, network use |
| `about/index.html` | English page: about the author |
| `ja/about/index.html` | Japanese page: about the author |
| `img/` | Icons, screenshots and the QR code of this site |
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

## When an app is released

Update the cards, the version table and the report links on the top page, the SHA-256 and network tables on the safety page, the about page, and the page descriptions, in both languages. Take the SHA-256 and certificate values from the real APK.

Also update the What's new pages, the "Latest" line on the top page, and the app's own page (version, SHA-256, date), in both languages.

Write Android ranges with both ends (`Android 2.1–17` / `Android 2.1〜17`), not `2.1+`. When a new Android version is out and tested, update the upper end everywhere: search for `17`.

## Preview

Open `index.html` in a browser. Or serve the folder locally, for example `python -m http.server`, and open <http://localhost:8000/>.
