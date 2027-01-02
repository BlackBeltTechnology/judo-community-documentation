# AGENTS.md — `ui/src/helpers`

Handlebars helper functions of the documentation UI. Each file exports one function as `module.exports`.

| File | Purpose |
| --- | --- |
| `and.js` | Handlebars `and` helper. Three arguments (two values plus options) return `args[0] && args[1]`. Fewer than three arguments throw `Error`. More: pops the options and returns `every` truthy. |
| `detag.js` | Removes all tags with `TAG_ALL_RX` (`/<[^>]+>/g`). It is a regex, not an HTML parser. Falsy input is returned unchanged. |
| `eq.js` | Handlebars `eq` helper: `a === b`, strict equality. `1` and `'1'` are not equal. |
| `increment.js` | Returns `(value || 0) + 1`. Falsy input counts as 0. A string value concatenates instead of adding. |
| `ne.js` | Handlebars `ne` helper: `a !== b`, strict inequality. Negation of `eq.js`. |
| `not.js` | Returns `!val`. Every falsy value, including `0` and `''`, gives boolean true. |
| `or.js` | Handlebars `or` helper, mirror of `and.js`. Three arguments return `args[0] || args[1]`. Fewer than three throw `Error`. More: pops the options and returns `some` truthy. |
| `relativize.js` | `relativize(to, from, ctx)` makes site-absolute `to` relative to page `from`. Without `ctx` (two arguments) the second argument is the context and `from` is `ctx.data.root.page.url`; passing `from` explicitly is the legacy form. Keeps the `#hash`; falsy `to` gives `#`. |
| `year.js` | Returns the current year as a string from `new Date().getFullYear()`. Ignores its arguments; evaluated on each call. |
