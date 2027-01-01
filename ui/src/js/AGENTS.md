# AGENTS.md — `ui/src/js`

Browser scripts of the documentation UI. Each file is an IIFE with `'use strict'`; the numeric prefix sets the load order. The `vendor/` subdirectory is not described here.

| File | Purpose |
| --- | --- |
| `01-nav.js` | Side navigation: `showNav` on `.nav-toggle` (calls `hideNav` when active), `hideNav` on `html` click, `toggleActive` on `.nav-item-toggle`, `onHashChange` marks the current item. `hash.indexOf('%')` is truthy for -1, so `decodeURIComponent` runs on every non-empty hash. |
| `02-on-this-page.js` | Builds the `aside.toc` menu from `article.doc` headings, depth from `data-levels` (default 2). Inserts `aside.toc.embedded` before the first content after `h1.page`, unless an element with id `toc` exists. Sets `is-active` on the current link while scrolling. |
| `03-fragment-jumper.js` | Scrolls to `#fragment` targets below the sticky `.toolbar`, on load and on click of `a[href^="#"]`. `jumpToAnchor` ignores clicks with `altKey` or `ctrlKey`. Uses `computePosition` and `window.scrollTo`. |
| `04-page-versions.js` | Toggles `.page-versions.is-active` on click of `.version-menu-toggle`. A click on `html` closes the menu; the toggle stops propagation. Returns early when no toggle exists. |
| `05-mobile-navbar.js` | Mobile `.navbar-burger` menu: toggles `is-clipped--navbar` on `html`, `is-active` on the burger and on the element whose id is `data-target`. Sets `maxHeight` to the viewport height below the menu top, when the menu opens. Returns early without a burger. |
| `06-copy-to-clipboard.js` | Adds a `.source-toolbox`, with a copy button when `navigator.clipboard` exists, to `.doc pre.highlight` and to `.literalblock pre` blocks starting with `$ `, which become console listings; other literal blocks are skipped. On copy, `extractCommands` joins console commands with ` && `. Reads `svgAs` from the `#site-script` dataset. |
