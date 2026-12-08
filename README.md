# Shnny.org homepage redesign

Static preview site for the Supportive Housing Network of New York homepage redesign, published with GitHub Pages at <https://shnny-web-preview.cgr.one/> (custom domain set by `CNAME`; <https://shnny-cgr1.github.io/> redirects there).

## Pages

| URL | Design |
| --- | --- |
| [`/`](https://shnny-web-preview.cgr.one/) (`index.html`) | v10 Inspiration (current homepage) |
| [`/v7-kinetic.dc.html`](https://shnny-web-preview.cgr.one/v7-kinetic.dc.html) | v7 Kinetic |
| [`/v8-open-door.dc.html`](https://shnny-web-preview.cgr.one/v8-open-door.dc.html) | v8 Open Door |
| [`/v9-timeline.dc.html`](https://shnny-web-preview.cgr.one/v9-timeline.dc.html) | v9 Timeline |

Each page is a design-canvas (`<x-dc>`) document rendered in the browser by `support.js`, which loads React 18 from unpkg. Nothing needs to be built.

## Notes

- `.nojekyll` turns off Jekyll on GitHub Pages so the `{{ … }}` template syntax in the pages is served untouched.
- Photos are resized to 2560 px on the long edge (JPEG quality 80) from the original Unsplash downloads.
- Every page carries `<meta name="robots" content="noindex, nofollow">` so this preview stays out of search results. Remove it if this becomes the production site.
- **Phone layout.** The design exports were desktop-only, so each page has a `/* Phone layout */` block in its `<style>` (below 760 px wide; a few rules also kick in below 480 px). The rules hook onto classes added to the markup: shared ones (`m-px` side padding, `m-py` section padding, `m-1`/`m-2`/`m-3` grid columns, `m-hide`/`s-hide`, `m-logo`, `m-logos`) and page-specific ones prefixed `v7`–`v10`. Above 760 px the pages render exactly as designed. Two script tweaks also only apply on phones: v8's door hero starts wider and lower, and v9's sticky year panel becomes a compact bar above the chapters.
- **Menu button.** The designs hide the header navigation below 1100 px, so each page adds a menu button (`xmenubtn`) and drop-down panel (`xmenu`) that only appear at those widths. The CSS sits under `/* Menu button and panel … */`, the markup at the end of the `<header>`, and the script in the `menu…` fields and methods of the component (`menu` in its state, `menuMount()`/`menuUnmount()` called from mount and unmount). The panel repeats the desktop nav links (v10 also lists the mega-menu sub-pages) plus Find housing, and closes on a link tap, an outside tap or Escape.

## Updating from a new design export

1. Unzip the export somewhere outside this repo.
2. Copy the `.dc.html` page over the matching file here (`SHNNY v10 Inspiration.dc.html` → `index.html`, and so on), plus `support.js`, `logos/` and any new images.
3. In each page, delete the `<script src="./_runtime/open-from-disk.js" …>` tag (it only matters when opening files from disk) and keep the `<title>`, description and robots tags.
4. Re-apply the `componentDidUpdate` fix if the export still has `componentDidUpdate(_, prev)`. The runtime passes only `prevProps`, so `prev` is undefined and every update throws. Add `seenState = this.state;` after the `state = { … };` field, and start the method with `componentDidUpdate() { const prev = this.seenState; this.seenState = this.state; …`.
5. Re-apply the phone layout and menu button. A fresh export won't have the `/* Phone layout */` and menu CSS, the classes on the markup, or the menu markup and script, so carry them over from the page it replaces (`git diff` shows what was added). If the export changes the header nav, update the menu panel's links to match.
6. Resize any new photos before committing.
7. Run a local server to check (`python -m http.server`) at phone and desktop widths, then commit and push to `main`.
