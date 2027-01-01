# AGENTS.md — `ui/src/css`

Stylesheets of the documentation UI. `site.css` is the entry point; it `@import`s most other files in cascade order. Shared colours, sizes and z-index values are `--` custom properties defined in `vars.css`; some files also hard-code colours and sizes.

| File | Purpose |
| --- | --- |
| `base.css` | Reset: `box-sizing` inherit, `html` font-size from `--body-font-size` (desktop size at 1024px), `body` `word-wrap: anywhere`, `table` `border-collapse`, `summary` and `button` cursor. Thin scrollbars via `scrollbar-width`. |
| `body.css` | Makes `.body` a flex row at 1024px and up, so nav, main and toc sit side by side. Below 1024px the rule does not apply. Single media-query rule. |
| `breadcrumbs.css` | Styles `.breadcrumbs`: hidden below 1024px, `display: block` from 1024px. Separators are `/` from `li::after`; the last item has none. |
| `doc.css` | Styles article body under `.doc`: orange headings, admonitions, tables, lists, `details`, code blocks and the `.source-toolbox` copy button. `.doc ul.circle` and `.doc ul.disc` both set `list-style-type: square`, so `circle` never renders as a circle. |
| `footer.css` | Styles `footer.footer` with a gradient and an inline SVG data URI; the SVG is one long line 5; the file is not minified. The first `background` declaration is overridden by the next one. `--footer-background` is commented out. |
| `header.css` | Styles `.navbar`, `.navbar-brand`, `.navbar-burger` and `.navbar-dropdown`: fixed top bar of `--navbar-height`; menu collapses below 1024px. Judo block at the end: `img.github-link`, `div.navbar-item.search`. |
| `highlight.css` | highlight.js GitHub theme for `.hljs-*`, then `pre code.language-jsl` overrides between the `JUDO JSL HIGHLIGHT` markers. `.hljs-subst` is set bold and then reset to `font-weight: normal` in the same file. |
| `main.css` | Layout for `main`, `main > .content` and `aside.toc` sidebar/embedded. Breakpoints 1023.5px, 1024px and 1216px. Below 1024px the sidebar toc is `display: none`. Widths from `--toc-width` and `--toc-width--widescreen`. |
| `nav.css` | Side navigation: `.nav-container`, `.nav`, `.nav-panel-menu`, `.nav-panel-explore`, `.nav-item` and `.nav-item-toggle` (caret `../img/caret.svg`). Visibility toggled by `is-active`; `is-clipped--nav` on `html` locks scrolling. |
| `page-versions.css` | Version switcher `.page-versions`: `.version-menu-toggle` chevron button and absolutely positioned `.version-menu`, shown when `.page-versions.is-active`. `.version.is-current` is hidden; `.version.is-missing` is grey italic. |
| `pagination.css` | Prev/next footer `nav.pagination`. Labels come from `::before` content `Prev` and `Next`; arrows are `\2039` and `\203a`. The prev arrow uses `transform: translateX(-100%)`. |
| `print.css` | `@page` margin 0.5in and `@media print` rules: hides `.hide-for-print`, `.navbar` children other than `.navbar-brand`, `.nav-container`, `.toolbar`, `aside.toc` and `nav.pagination`; `body` padding-top 2rem. Uses `--body-font-size--print`. |
| `site.css` | Entry stylesheet: `@import`s most other files in cascade order, from `typeface-roboto.css` to `print.css`. A CSS file that is not `@import`ed here is not included by this file. |
| `toc.css` | Table of contents `.toc .toc-menu`. Sidebar variant is sticky at `--toc-top` with a `--toc-height` scroll area. `li[data-level]` indents levels 2 and 3. `.is-hidden-toc` uses `!important`. |
| `toolbar.css` | Toolbar `.toolbar`, sticky under the navbar. `.nav-toggle` uses `menu.svg` and `back.svg`; `.home-link` uses `home-o.svg` and `home.svg`. `.edit-this-page` is hidden below 1024px. |
| `typeface-roboto-mono.css` | `@font-face` for `Roboto Mono`, weights 400 and 500, normal style only. Each rule lists `local()` first, then woff2 and woff from `~typeface-roboto-mono/files/`. |
| `typeface-roboto.css` | `@font-face` for `Roboto` 400 and 500, normal and italic, from `~typeface-roboto/files/`. The `~` prefix in `url()` is not plain CSS; a bundler must resolve it. |
| `typeface-source-sans-pro.css` | `@font-face` for `SourceSansPro-Regular` (400) and `SourceSansPro-Bold` (900), woff only, no woff2. `vars.css` uses the family names, but `site.css` does not `@import` this file. |
| `vars.css` | Design tokens on `:root`: `--color-*`, admonition colours, `--rem-base: 18`, font sizes, layout sizes such as `--nav-width` and `--doc-max-width`, and the `--z-index-*` stack. Values are not checked here. |
