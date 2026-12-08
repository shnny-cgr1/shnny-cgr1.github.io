# Shnny.org homepage redesign

Static preview site for the Supportive Housing Network of New York homepage redesign, published with GitHub Pages at <https://shnny-web-preview.cgr.one/> (custom domain set by `CNAME`; <https://shnny-cgr1.github.io/> redirects there).

## Pages

| URL | File | Page |
| --- | --- | --- |
| [`/`](https://shnny-web-preview.cgr.one/) | `index.html` | Landing page linking to the four versions |
| [`/kinetic`](https://shnny-web-preview.cgr.one/kinetic) | `kinetic.html` | v7 Kinetic |
| [`/open-door`](https://shnny-web-preview.cgr.one/open-door) | `open-door.html` | v8 Open Door |
| [`/timeline`](https://shnny-web-preview.cgr.one/timeline) | `timeline.html` | v9 Timeline |
| [`/inspiration`](https://shnny-web-preview.cgr.one/inspiration) | `inspiration.html` | v10 Inspiration (latest) |

GitHub Pages serves `name.html` at `/name`, which gives the short URLs. The old addresses (`/v7-kinetic.dc.html`, `/v8-open-door.dc.html`, `/v9-timeline.dc.html`) are small redirect pages to the new ones. `/` used to be v10 and is now the landing page.

Each version page is a design-canvas (`<x-dc>`) document rendered in the browser by `support.js`, which loads React 18 from unpkg. Nothing needs to be built.

## Notes

- **Landing page.** `index.html` is plain HTML and CSS in the WorldsFastest.com report style: navy `#0e2537`, panel `#24415d`, cream `#f5f3ee`, muted `#a3b1c2` and gold `#f2c014`, with Michroma for headings and version names and Inter for body text (both from Google Fonts). The cheetah and the zig-zag in `wfw/` were taken from a WorldsFastest.com report PDF. A short script makes the footer cheetah sprint along the footer line once when it scrolls into view; it stays still for visitors who prefer reduced motion.
- `.nojekyll` turns off Jekyll on GitHub Pages so the `{{ … }}` template syntax in the pages is served untouched.
- Photos are resized to 2560 px on the long edge (JPEG quality 80) from the original Unsplash downloads.
- Every page carries `<meta name="robots" content="noindex, nofollow">` so this preview stays out of search results. Remove it if this becomes the production site.
- **Phone layout.** The design exports were desktop-only, so each page has a `/* Phone layout */` block in its `<style>` (below 760 px wide; a few rules also kick in below 480 px). The rules hook onto classes added to the markup: shared ones (`m-px` side padding, `m-py` section padding, `m-1`/`m-2`/`m-3` grid columns, `m-hide`/`s-hide`, `m-logo`, `m-logos`) and page-specific ones prefixed `v7`–`v10`. Above 760 px the pages render exactly as designed. Two script tweaks also only apply on phones: v8's door hero starts wider and lower, and v9's sticky year panel becomes a compact bar above the chapters.
- **Menu button.** The designs hide the header navigation below 1100 px, so each page adds a menu button (`xmenubtn`) and drop-down panel (`xmenu`) that only appear at those widths. The CSS sits under `/* Menu button and panel … */`, the markup at the end of the `<header>`, and the script in the `menu…` fields and methods of the component (`menu` in its state, `menuMount()`/`menuUnmount()` called from mount and unmount). The panel repeats the desktop nav links (v10 also lists the mega-menu sub-pages) plus Find housing, and closes on a link tap, an outside tap or Escape.
- **All versions link.** Each version page has a small fixed "← All versions" pill in the bottom-left corner that goes back to the landing page. It is plain HTML outside the `<x-dc>` template: a `<style>` block at the end of `<head>` and an `<a class="allv">` just before `</body>`.

## Updating from a new design export

1. Unzip the export somewhere outside this repo.
2. Copy each `.dc.html` page over the matching file here (v7 → `kinetic.html`, v8 → `open-door.html`, v9 → `timeline.html`, v10 → `inspiration.html`; leave `index.html`, the landing page, alone), plus `support.js`, `logos/` and any new images. A new version needs a new card on the landing page.
3. In each page, delete the `<script src="./_runtime/open-from-disk.js" …>` tag (it only matters when opening files from disk) and keep the `<title>`, description and robots tags.
4. Re-apply the `componentDidUpdate` fix if the export still has `componentDidUpdate(_, prev)`. The runtime passes only `prevProps`, so `prev` is undefined and every update throws. Add `seenState = this.state;` after the `state = { … };` field, and start the method with `componentDidUpdate() { const prev = this.seenState; this.seenState = this.state; …`.
5. Re-apply the phone layout, menu button and All versions link. A fresh export won't have the `/* Phone layout */` and menu CSS, the classes on the markup, or the menu markup and script, so carry them over from the page it replaces (`git diff` shows what was added). If the export changes the header nav, update the menu panel's links to match.
6. Resize any new photos before committing.
7. Run a local server to check (`python -m http.server`) at phone and desktop widths, then commit and push to `main`. That server doesn't do short URLs, so open `/kinetic.html` and so on locally.
