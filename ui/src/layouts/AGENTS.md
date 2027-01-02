# AGENTS.md — `ui/src/layouts`

Handlebars page layouts of the documentation UI. Each layout is a full HTML document that includes the `head`, `header`, `body` and `footer` partials from `ui/src/partials`.

| File | Purpose |
| --- | --- |
| `404.hbs` | Layout for missing pages: `<body class="status-404">`, head title default `Page Not Found`. Includes the `header`, `body` and `footer` partials in that order. |
| `default.hbs` | Default layout: `<body class="article">` plus the `role` from `page.attributes.role` or `page.role`. Head title default `Untitled`. Includes the `header`, `body` and `footer` partials. |
