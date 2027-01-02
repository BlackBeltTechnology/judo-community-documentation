# AGENTS.md — `ui/src/partials`

Handlebars partials of the documentation UI, included by the layouts in `ui/src/layouts` with `{{> name}}`. Partials are grouped by region: `head-*`, `header-*`, `nav-*`, `toolbar`, `article`, `footer-*`. Nothing here is a full HTML document.

| File | Purpose |
| --- | --- |
| `article-404.hbs` | Body of the 404 page: `article.doc` with `h1.page` from `page.title`, default `Page Not Found`. Links to `site.homeUrl` when set. Text asks the reader to report the broken link. |
| `article.hbs` | Article body: `article.doc` with `h1.page` when `page.title` is set, then `page.contents` unescaped, then the `pagination` partial. |
| `body.hbs` | Wrapper `div.body` around the `nav` and `main` partials. `body.css` makes it a flex row at 1024px and up. |
| `breadcrumbs.hbs` | `nav.breadcrumbs` from `page.breadcrumbs`. The first item is `page.componentVersion.title` unless it equals `@root.page.breadcrumbs.0.content`. Internal items link through `relativize`. |
| `footer-content.hbs` | `footer.footer` with a copyright line: `year` helper and the hard-coded name `BlackBelt Holding Zrt.`. The name is not read from `site`. |
| `footer-scripts.hbs` | Loads `js/site.js` and async `js/vendor/highlight.js`. Includes `search-scripts` only when `env.SITE_SEARCH_PROVIDER` is set; that partial is not in this directory. Vendor source lives in `ui/src/js/vendor/`. |
| `footer.hbs` | Footer shell: includes `footer-content` and then `footer-scripts`. No markup of its own. |
| `head-icons.hbs` | `link rel="icon"` to `img/judo-ico-s.png`, path prefixed by `uiRootPath`. |
| `head-info.hbs` | Page head metadata: `canonical` link from `page.canonicalUrl`; `prev` and `next` links when `page.attributes.pagination` is set; `description` and `keywords` meta; Antora `generator` meta. |
| `head-meta.hbs` | Contains only the comment `Add additional meta tags here`, so it emits no tags. The charset and viewport tags are in `head-prelude.hbs`. |
| `head-prelude.hbs` | Emits `meta charset="utf-8"` and the viewport meta. `head.hbs` includes it first. |
| `head-scripts.hbs` | Inline head scripts: Google Analytics loader when `site.keys.googleAnalytics` is set, and `var uiRootPath`. `uiRootPath` is printed with triple-stash and is not escaped for JavaScript. |
| `head-styles.hbs` | Links `css/font-awesome/font-awesome.min.css` and `css/site.css` from `uiRootPath`, in that order. No other stylesheet is linked here. |
| `head-title.hbs` | `title` from `page.title` or `defaultPageTitle`, stripped with the `detag` helper. Appends ` :: ` and `site.title` when set. |
| `head.hbs` | Includes `head-prelude`, `head-title`, `head-info`, `head-styles`, `head-meta`, `head-scripts` and `head-icons`, in that order. Order sets the CSS and script load order. |
| `header-content.hbs` | `header.header` with the brand SVG linked to `site.url` or `siteRootUrl`, an optional `search-input` when `env.SITE_SEARCH_PROVIDER` is set, and a `navbar-burger` targeting `topbar-nav`. Menu links to judo.codes and GitHub are hard-coded. |
| `header-scripts.hbs` | Contains only the comment `Add header scripts here`. Emits no script. |
| `header.hbs` | Includes `header-scripts` and then `header-content`. The `header.header` element itself is emitted by `header-content`, not by this file. |
| `main.hbs` | `main.article` with `toolbar`, then `div.content`. For `page.layout` `404` it renders `article-404`; otherwise `toc` and `article`. |
| `nav-explore.hbs` | `div.nav-panel-explore` with `data-panel="explore"`: component title and version context, then every `site.components` entry with its versions. Marks `is-current` and `is-latest`. |
| `nav-menu.hbs` | `div.nav-panel-menu` with `data-panel="menu"`, rendered only when `page.navigation` is set. Fills it with `nav-tree`. The component title heading is commented out. |
| `nav-toggle.hbs` | Empty `button.nav-toggle`. Its icon is set by the toolbar stylesheet. |
| `nav-tree.hbs` | Recursive `ul.nav-list` over `navigation`. Each `li.nav-item` has `data-depth`; items with children get the `judo-nav-toggle` class, and a `nav-item-toggle` button only when they also have `content`. Items with content but no URL render as `span.nav-text`, even with children. |
| `nav.hbs` | `div.nav-container` with `data-component` and `data-version` when `page.component` is set. Wraps `nav-menu` and `nav-explore` in `aside.nav`. |
| `page-versions.hbs` | Version switcher from `page.versions`: `button.version-menu-toggle` shows `displayVersion`; an `a.version` gets `is-current` when it is the page version and `is-missing` when `missing` is set. Renders nothing when `page.versions` is empty. |
| `pagination.hbs` | `nav.pagination` with `page.previous` and `page.next`. Shown only when `page.attributes.pagination` is set and at least one link exists. |
| `toc.hbs` | Empty `aside.toc.sidebar` with `data-title` and `data-levels` from `toctitle` and `toclevels` page attributes (default 2). Its menu is filled by the on-this-page script. |
| `toolbar.hbs` | `div.toolbar` with `nav-toggle`, home link from `site.homeUrl`, `breadcrumbs`, `page-versions`, and an `Edit this Page` link. The link uses `page.fileUri` unless `env.CI` is set; else `page.editUrl`, only if not private or `env.FORCE_SHOW_EDIT_PAGE_LINK`. |
