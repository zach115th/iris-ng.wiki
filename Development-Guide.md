# Development Guide

## Dev loop

**On Windows,** run every `docker compose ... build` below after a `cd` into the clone: a Compose build started in a
folder whose drive letter is lower case (`c:\...`) is refused by Buildx Bake. The images can also be built without
Compose - [Getting Started](Getting-Started#building-the-images-without-compose).

### After editing a Jinja template

```powershell
docker restart iriswebapp_app
```

Gunicorn caches templates; `auto_reload = False` in the dev compose. A hard browser
reload alone is useless — the server keeps sending the cached template.

### After editing Python source (volume-mounted)

```powershell
docker restart iriswebapp_app iriswebapp_worker iriswebapp_ai_worker
```

Python files under `source/app/` are volume-mounted — edits are live in the container.
A restart picks them up without a rebuild.

**Exception:** if you edited `docker/webApp/iris-entrypoint.sh` or gunicorn settings,
you need a rebuild (the entrypoint is baked into the image).

Since `IRIS-NG-v2.16.1` the entrypoint `exec`s celery and gunicorn, so the process is the
container's main process: when it exits - an error at import, or the database not reachable
within `DB_RETRY_COUNT` x `DB_RETRY_DELAY` - the container stops and `restart: always` starts it
again. Such a fault shows as a restart loop (`docker ps`, `docker logs`), not as an *Up* container
with nothing inside. A `docker stop` reaches celery and gunicorn themselves, which shut down
cleanly within compose's 10-second grace.

### After editing a static asset (`ui/public/assets/`)

Static assets are **baked into the image** at build time, not volume-mounted. Two steps:

```powershell
# 1. Deploy to running container immediately
docker cp ui/public/assets/<path> iriswebapp_app://iriswebapp/static/<path>
# Always use PowerShell — Bash/MSYS translates paths incorrectly

# 2. Also edit the source file so the fix survives the next rebuild
```

Verify the cp landed before restarting:
```powershell
docker exec iriswebapp_app grep -c '<something>' /iriswebapp/static/<path>
```

### After editing a Vite-bundled JS file (`ui/src/pages/`)

```powershell
cd ui && npm run build
docker compose -f docker-compose.dev.yml build app worker ai_worker
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps app worker ai_worker
```

Bundled JS (e.g. `case.asset.js`, `case.rfiles.js`) is compiled by Vite → baked into
the image. No shortcut — full rebuild required.

**Exception:** `ui/public/assets/js/iris/case.time.js` is a static file (uses Vite
`publicDir`), so it deploys via `docker cp` like any other static asset.

### After adding an Alembic migration

```powershell
docker exec iriswebapp_app alembic -c /iriswebapp/app/alembic.ini upgrade head
```

Or just restart — `db.create_all()` runs before Alembic and handles new tables. Column
additions on existing tables still need Alembic to run.

### After editing the nginx conf

nginx conf is baked into the nginx image with `envsubst` substituting `${VAR}` placeholders.
Do **not** `docker cp` the raw source file — it contains literal `${VAR}` which crashes nginx.

```powershell
docker compose -f docker-compose.dev.yml build nginx
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps nginx
```

### Full image rebuild + DB-preserving recreate

```powershell
docker compose -f docker-compose.dev.yml build app worker ai_worker
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps app worker ai_worker
```

`--no-deps` keeps the DB and RabbitMQ containers running so no data is lost.

### Upgrade (pull + rebuild)

```powershell
git pull
docker compose -f docker-compose.dev.yml up -d --build --force-recreate
```

**Always include `--force-recreate`** — a plain `up --build` can leave `worker` / `ai_worker`
on the old container while only `app` is rebuilt, causing `NotImplementedError` in
`task_hook_wrapper` before any module runs.

---

## Load-bearing gotchas

### Import-free JS belongs in `ui/public/`, not `ui/src/pages/`

Vite 8 / rolldown 1.1.4 silently drops function declarations that have no callers
within their own module — functions referenced only from HTML `onclick` handlers
are treated as dead code.

**Rule:** any JS file with zero ES6 `import` statements belongs in
`ui/public/assets/js/iris/`. Vite copies `public/` verbatim; nothing is tree-shaken.
JS files that `import` from `$lib` or npm packages belong in `ui/src/pages/`.

Every npm package referenced by a `vite-plugin-static-copy` target must also be
declared in `package.json` — `npm ci` will not install transitive deps, and the
plugin silently skips missing source paths (producing CDN 404s at runtime).

Use `vite-plugin-static-copy ^3.3.0` or later for Vite 8 compatibility — 1.x and 2.x
declare `peer vite: "^5.0.0 || ^6.0.0"` and fail to install against Vite 8.

**When a file cannot move to `ui/public/`, expose its functions on `window`.**
`case.summary.js` imports `crc32`, so it must stay in `ui/src/pages/` and the
verbatim-copy escape route is unavailable. Rolldown tree-shook its
`onclick`-only functions and the Generate-report button silently died
(`report_template_selector is not defined`). The fix is an explicit window
assignment at the end of the file:

```js
Object.assign(window, {
    report_template_selector, act_report_template_selector,
    gen_report, gen_act_report,
});
```

The assignment is itself an in-module use, so rolldown keeps the functions, and
it makes them the globals the inline handlers resolve against. Note that
`rollupOptions.treeshake: false` does **not** save uncalled declarations under
rolldown — do not rely on it.

### Jinja `{%` inside `<script>` blocks

Jinja processes `{%` delimiters everywhere in the template file, including inside
`<script>` tags and `/* */` JS comments. Writing `{% block javascripts %}` in a JS
comment causes `TemplateSyntaxError`. Write it in plain English.

### jQuery load order

`<script>` blocks in `{% block content %}` run at browser parse time — before
`{% block javascripts %}` where jQuery loads. Calling `$()` directly at IIFE top level
throws `ReferenceError: $ is not defined`. Wrap jQuery wiring in:

```js
document.addEventListener('DOMContentLoaded', function() {
  // $ is available here
});
```

Vanilla JS (`document.getElementById`, `fetch`, `MutationObserver`) is safe at IIFE top level.

### jQuery is 4.1: what it removed and what it changes

Since `IRIS-NG-v2.35.0` every page loads jQuery 4.1.0 as `js/core/jquery.min.js` (3.8.0 before). What a script of
IRIS's, or of your own, has to know:

- **The removed helpers throw.** `$.trim`, `$.isNumeric`, `$.isArray`, `$.parseJSON`, `$.type`, `$.isFunction`,
  `$.isWindow`, `$.camelCase`, `$.nodeName`, `$.now` and `$.unique` are gone, and so are `.push()`, `.sort()` and
  `.splice()` on a jQuery object. IRIS writes `String(x ?? '').trim()` where it called `$.trim(x)` - the same result
  for every value its calls receive, `null` and `undefined` giving `''`. Use `Array.isArray()`, `JSON.parse()`,
  `typeof` and `Date.now()` for the others, and sort elements as an array: `$($x.get().sort(cmp))`.
- **`.css(property, number)` adds `px` only to sizes** - `width` / `height` and their min / max, margins, paddings,
  border widths and `top` / `right` / `bottom` / `left`. For any other property a bare number is dropped as invalid
  CSS: `.css('font-size', 12)` sets nothing, so IRIS writes `'12px'`.
- **`.attr(name, false)` removes the attribute** - jQuery 3 wrote the string `"false"`. Write `.attr(name, 'false')`
  to keep it, as the escalate dialog does for its button's `data-merge`.
- **Focus events run in the browser's order**: blur, focusout, focus, focusin. jQuery 3 ran its own focusout before
  blur and focusin before focus. IRIS's saves made when a field loses focus, and its dialogs' focus handling, behave
  as before.
- **Deprecated but still there:** the event shorthands (`.click(fn)`, `.submit()`, `.keyup()`, ...), `.hover()`,
  `.bind()` / `.unbind()`, `$.proxy()` and the positional selectors (`:first`, `:eq()`, `:even`). IRIS still uses
  them; in new code prefer `.on()` and `.first()` / `.eq()`.
- **The tag widget is IRIS's patched copy.** `js/plugin/tagsinput/suggesttag.js` (Amsify Suggestags) called
  `$.trim`, `$.isNumeric` and `.sort()` on a jQuery object; IRIS patches it in place and its header says how. A fresh
  copy of the plugin from its author would break tag entry again.
- **To check a page of your own,** load jQuery Migrate 4 (its unminified `jquery-migrate.js`) after jQuery while you
  develop: it puts back what jQuery 4 removed and warns in the console at each call. IRIS does not ship it.

### The Settings menu is one list: `business/settings_nav.py`

Since `IRIS-NG-v2.41.0` the sidebar's **Settings** entry is a menu of the administration pages, drawn by
`includes/sidenav.html` from `GROUPS` in `business/settings_nav.py` (through the context processor
`settings_nav(cid)`). A new settings page is one `Item` there - key, label (sentence case), `href`, the permissions
that open it (any of them, the same ones its route's decorator names), an icon - and nothing else: the menu shows it
to whoever may open it and marks it on its page. Server settings is one page: an item with a `tab` opens that tab
(`?tab=`), and the page script follows the open tab in the menu and the address. No settings page includes a rail
any more. A Jinja loop reads `group.entries`, never `group.items` (that is the dict's method).

### Two navigation templates

The header exists twice, and both are live:

| Template | Used by |
|---|---|
| `includes/navigation.html` | Home, manage and admin pages |
| `includes/navigation_ext.html` | Case pages (timeline, IOCs, notes, assets, tasks, evidence, graph) |

Adding a header element to only one makes it vanish across half the application —
and the case pages are where analysts spend most of their time, so testing on
Home alone will not catch it. Put shared header UI in a partial and include it
from both, as `case_notifications_bell.html` does.

Both navigation templates render **before** jQuery loads, so any behaviour attached
there must be vanilla JS wired from `DOMContentLoaded` (see
[jQuery load order](#jquery-load-order)).

The top strips (the newer-release notice and the Settings → Banners announcements) are
built by `includes/update_banner.html` and `includes/announcement_banners.html`, which the
navs include, but since `IRIS-NG-v2.8.10` they are drawn by `includes/top_strips.html`: every
page that includes a nav opens its `<div class="content" role="main">` with
`{% include 'includes/top_strips.html' %}` as the first child. `layouts/default.html` does it,
and each case page opens its own `.content`, so a new page or layout that opens `.content`
itself must do the same — without it the strips fall back to being inserted after load,
pushing the page down.

### State a page needs on its first paint belongs in the page

A panel that fetches its first state after load moves the page under the reader when the
answer lands — Lighthouse counts it as a layout shift, and an empty-state message shown in
the meantime ("No AI summary yet") is a claim nobody checked. Embed what the GET would
answer instead, as the case page does with `#iris-ai-initial` and the strips with
`top_strips_state()`: render it with `{{ value|tojson }}` (Flask's `tojson` escapes every
`<`, `>` and `&`, so model or admin text cannot close the `<script>`), draw it from an inline
script right after the markup, and keep the fetch for when the server could not answer —
`null` means "did not look", not "nothing there". Two traps from doing this: a browser can
paint before the parser reaches a row's second item, and a flex row then gives the first
item the whole row (the case Summary row is a grid of fixed tracks for that reason); and an
icon whose font has not loaded yet has no width, which can re-wrap a tight header (give the
icon's box a fixed `width: 1em`).

### CSRF on multipart requests

The JSON-body CSRF rule extends to `multipart/form-data`. IRIS-NG's CSRF validator reads
`request.form` only; append `csrf_token` as a form field in `FormData`:

```js
const body = new FormData();
body.append('file', file);
body.append('csrf_token', document.getElementById('csrf_token').value);
```

### CSRF on pages with no WTForms form

To get a `#csrf_token` input on a page that has no WTForms form, pass a bare `FlaskForm()`
to the template and render:

```html
<form style="display:none;">{{ form.hidden_tag() }}</form>
```

`{{ csrf_token() }}` is not a Jinja global in this app — it renders empty.

### `.data()` vs `.attr()` for numeric-looking `data-*` values

jQuery `.data('cluster-id')` auto-casts numeric-looking strings to integers. Use `.attr('data-cluster-id')` when the value needs to stay a string for `===` comparison against server-returned strings.

### Inline `onclick` with user values

Never embed user-controlled values inside `onclick="fn('...')"` string literals.
Any `.replace()` applied after HTML-escaping misses backslashes and other metacharacters.
Use `data-*` attributes + a delegated handler instead:

```html
<button data-case-id="{{ case.case_id }}">Click</button>
```

```js
document.addEventListener('click', function(e) {
  const btn = e.target.closest('[data-case-id]');
  if (!btn) return;
  const id = btn.getAttribute('data-case-id');  // .attr(), not .data()
});
```

Escaping the value does not help: the browser decodes `&#39;` and `&quot;` in an attribute before the
handler's JavaScript runs, so a quote Jinja escaped still ends the string - until `IRIS-NG-v2.16.4` an
asset name such as `x'); ...; //` ran from the asset editor's Minimize button. Since 2.16.4 `common.js`
has shared listeners for the patterns the pages use: `data-iris-minimize` + `data-iris-minimize-title`
(a modal's Minimize button), `data-iris-dim-task` (a DIM task link), `data-iris-module-id` +
`data-iris-module-param` (a module's parameter link). A control built in JavaScript keeps its values
in the click handler it attaches (the module hook menu does).

### String `.replace()` in normalization/sanitization

`str.replace('x', 'y')` only replaces the **first** occurrence. Use `/regex/g`:

```js
phaseName.replace(/&/g, 'and')
```

### `label for=` must match input `id=` exactly

Mismatches break autofill, a11y, and click-to-focus. Always set `for=` to the input's
`id=`, not a descriptive name.

### `filterXSS` / `sanitizeHTML` is not an attribute escape

`filterXSS` sanitizes HTML tag/attribute names, and it and `sanitizeHTML` escape `<` and `>` in
text — neither escapes `"` or `'` inside an attribute value. Since `IRIS-NG-v2.16.1` the one
escaper for a value written into any attribute (`title`, `data-*`, `class`, `style`, a popover's
`data-content`) is `iris_escape()`: it escapes `& < > " '`, lives in
`ui/public/assets/js/iris/iris_escape.js` and is loaded in `<head>` of the four layouts (default,
default_centered, default_ext and portal), so it exists before any page script runs. A page's own
escape helper (`esc`, `iris_corr_esc`, `iris_home_esc` and the like) just returns `iris_escape(s)`. When the escaped text becomes the
replacement string of `String.replace`, double its `$` as well (`.replace(/\$/g, '$$$$')`):
`$&` there means the match. (`irisAttrEscape()` in `suggesttag.js` predates it.)

### A Markdown renderer subclass is safe only for what it overrides

`render_markdown_safe()` (`iris_engine/safe_markdown.py`) renders server-side Markdown through `SafeHTMLRenderer`, a
subclass of mistletoe's `HtmlRenderer` that shows raw HTML as text and drops unsafe link targets. Until
`IRIS-NG-v2.37.1` it did not override images, and mistletoe 0.7.2 writes an image's address into `src` as typed:
`![x](a"onerror="...)` became an event handler on every page that inserts the HTML. Since then every attribute the
renderer writes is escaped - an image's `src` (as mistletoe 1.6.0 escapes it: entities decoded, the address
percent-encoded outside RFC 3986's reserved characters and `%`, then HTML-escaped) and `title`, a link's `href` and
`title`, a code fence's language - or is a number or a fixed word (an ordered list's `start`, a table cell's
alignment). A new override, or a new mistletoe version, gets the same check: put a double quote into every attribute
it writes and parse the output, rather than reading the template.

### mistletoe's token types are shared by every renderer in the process

mistletoe keeps the token types it parses in module-level lists, and a renderer adds its own types to them while it
is open - `HtmlRenderer` adds two HTML tokens unless it is created with `process_html_tokens=False`. Every renderer in
the process parses with the same lists, so until `IRIS-NG-v2.42.0` a page rendered while a .docx report was rendering
could hand the report's renderer an HTML token it has no method for, and the report failed. Neither adds a type now:
`SafeHTMLRenderer` forces `process_html_tokens=False` (raw HTML is text, escaped as text) and the report's
`DocxRenderer` is a `BaseRenderer`, which adds none. A new renderer adds none either. The ` =WxH` size the browser
editor once wrote after an image's address is removed before parsing by `strip_image_sizes()` (`safe_markdown.py`),
never inside code, for the pages and for the report's `markdown` filter.

### A `.docx` report is rendered again: case content is printed as text

docx_generator renders a report, saves it, and renders the result again while any paragraph still holds `{{ }}` or
`{% %}` - so that a sub-document a template inserts (`addSubDocument`) can carry tags of its own. That second pass also
read every case value the first pass had printed, so case content ran as template code; and before each pass docxtpl
removes the XML tags between a `{` and a following `{`, `%` or `#`, so a tag split across Markdown runs, table cells or
two neighbouring values was joined first. Since `IRIS-NG-v2.37.3` reports render through `IrisDocxGenerator`
(`iris_engine/reporter/report_render.py`), which gives every pass's Jinja environment a `finalize`: each printed value
gets a zero-width space after any `{` a tag could start from - before `{`, `%` or `#`, across XML tags in Markup (the
markdown filter's runs) and in docxtpl's `RichText`, and at the end of the value. The template's own tags and
sub-documents are untouched. A new way to print values into a report goes through that `finalize`, and a template
function never takes a path or a URL from case content. Report images: `ImageHandler` adds only a datastore file of the
report's own case and writes a note in place of anything else.

### The report engine is IRIS's source: `source/docx_generator/`

Since `IRIS-NG-v2.38.0` the .docx engine is a package of the source tree, not an installed wheel: the code of the
docx_generator 0.8.0 wheel IRIS shipped (the public `dfir-iris/docx-generator` at 0.8.0 plus a sandboxed Jinja
environment), file for file, with two fixes from 0.9.1 - `addPicture` creates its images folder with its parents,
and a `RenderingError` raised while rendering is re-raised as it is. It keeps its package name and its imports
(`from docx_generator.x import ...`) and is read from the application folder, like the MISP modules;
`docker-compose.dev.yml` mounts it. IRIS's own behaviour stays in `iris_engine/reporter/`: `IrisDocxGenerator`
overrides `_set_jinja2_custom_environment` (keep that method's name and arguments when the engine changes), and
`ImageHandler` patches `PictureGlobals.__init__`. Since a template's sub-document can now call `addPicture` in the
second pass, the `finalize` above is what keeps case content from calling it. A change to the engine, or a move
of python-docx or docxtpl, is checked by rendering reports before and after and comparing them part for part.
Since `IRIS-NG-v2.42.0` the engine's Markdown renderer (`adapters/mistletoe/DocxRenderer.py`, on mistletoe 1.6.0's
tokens) writes every text through one escaped `make_run` (`adapters/docx/docx_adapter.py`), a link's text included -
before, a link's text reached the document unescaped. A new token's render method writes its text the same way,
never as XML built from the text.

### A standard-library TLS client checks only what its context asks

`imaplib.IMAP4_SSL()` given no context builds one that checks neither the server's certificate nor its host name:
until `IRIS-NG-v2.37.2` the mail poller (`iris_engine/mail/mail_client.py`) sent the mailbox password to whatever
answered on the server's address. Every TLS connection IRIS opens through the standard library passes
`ssl.create_default_context()` - the image's trust store and `SSL_CERT_FILE`, the host name checked and, on Python
3.13 and later, RFC 5280's extensions - as the SMTP sender (`mail_sender.py`) does, with no setting that turns it
off. A new client gets the same proof: run it against a local server whose certificate comes from an authority the
image does not trust, and against one whose certificate names another host, and check that the login never reaches
either.

### DataTables writes a cell with `innerHTML`

A DataTables column without a `render` - or with one that returns the value as it is - puts the value
into the page as HTML. Give every text column `"render": iris_dt_text()` (since `IRIS-NG-v2.16.5`, in
`iris_escape.js`): it has the shape of `$.fn.dataTable.render.text()` but escapes through `iris_escape()` -
DataTables 1.10.16's `render.text()`, shipped until `IRIS-NG-v2.24.0`, left `&` alone, so a stored `&amp;`
showed as `&`; DataTables 3's escapes it too, and the columns keep `iris_dt_text()`.
Sorting and search keep the raw value. A render that returns a property (`data.user_name`) escapes it
itself for the `display` type.

### Tables are DataTables 3, drawn as DataTables 1.10.16 drew them

Since `IRIS-NG-v2.24.0` every page layout but the guest portal's loads DataTables 3
(`js/plugin/datatables/dataTables.min.js`), its Bootstrap 5 integration (`dataTables.bootstrap5.min.js`; the
Bootstrap 4 one until `IRIS-NG-v2.34.0`) and then
`js/iris/datatables_compat.js`, before any page script; a page that uses an extension loads
`dataTables.buttons.min.js` (copy, CSV, column visibility and print included), `dataTables.responsive.min.js`,
`dataTables.select.min.js` or `dataTables.rowGroup.min.js`. DataTables 3 needs no jQuery, but with jQuery loaded it
registers `$.fn.dataTable` / `$.fn.DataTable` and sends its events through jQuery, so `$('#t').DataTable({...})`,
`.on('draw.dt', ...)` and the old option names (`aaData`, `aoColumns`, `bSort`) work as before. The compatibility
layer gives every table 1.10.16's defaults; an option a table sets itself wins:

- **Class names:** each generated element keeps DataTables 3's class and gets 1.10.16's beside it
  (`dataTables_wrapper`, `dataTables_length`, `dataTables_filter`, `dataTables_info`, `dataTables_paginate`;
  `sorting`, `sorting_asc` and `sorting_desc` on the header cells; `odd` / `even` on the rows), which `iris-theme.css`
  and the dark theme style. Write rules against the 1.10.16 names.
- **The layout and texts:** 1.10.16's Bootstrap 4 `dom`, "Show _MENU_ entries", "Showing _START_ to _END_ of
  _TOTAL_ entries", Previous / Next, and `simple_numbers` paging with unformatted page numbers. Each pager button is
  1.10.16's `<a class="page-link">`, which the theme's pager rules name (the Bootstrap 5 integration builds a
  `<button>`), and the container carries `dt-bootstrap5`.
- **Ordering:** a header click toggles ascending and descending (DataTables 3 adds an unordered third step); text
  holding non-ASCII characters orders as plain strings (DataTables 3's `-utf8` types, which ignore spaces and
  punctuation, are never detected); a descending sort keeps equal values in their loaded order; every row is drawn
  when the data is added (`deferRender` off).
- **Column widths:** 1.10.16's measure - the header cells, or a hidden copy of the table holding each column's
  longest value - at the moments 1.10.16 measured.
- **The extensions:** Responsive's `tableAll()` renderer lists every column (title, colon, value); RowGroup's group
  row is a `td` with the group name as text; a copy or CSV export has no footer row, no trailing line break and one
  header row where a table has a per-column filter row; the column-visibility button has no drop-down arrow. Select,
  Responsive and RowGroup are styled by `css/datatables_compat.select.css`, `.responsive.css` and `.rowgroup.css`
  (their stylesheets of 1.10.16's time), Buttons by `css/buttons.bootstrap5.min.css` (`buttons.bootstrap4.min.css`
  until `IRIS-NG-v2.34.0`).
- **Requests and events:** DataTables 3 makes an Ajax table's requests with its own `XMLHttpRequest`, not jQuery's, so
  a global jQuery hook (`ajaxSetup`, `ajaxError`) never sees them; IRIS sets none. Its error event is `dt-error`
  (`error.dt` never fires). A reply that is not JSON - an HTML error page included, whatever its status - shows the
  warning *Invalid JSON response*; *Ajax error* is left for an error reply that is JSON.
- **A cell edited through a select:** `IrisCellEdit.attach(table, {columns: [i], options: [{value, display}],
  onUpdate: function (cell, row, oldValue) {...}, allowNull, inputCss, confirmCss, cancelCss, errorClass})` from
  `js/iris/dt_cell_edit.js` (the Tasks page's status column) replaces CellEdit: a click on a cell of `columns` puts a
  select, with the cell's value selected, and Confirm / Cancel into it; Confirm writes the value, calls `onUpdate` and
  redraws the page the table is on; changing the select alone does nothing. `IrisCellEdit.detach(table)` removes it.

The compatibility layer reaches into DataTables 3's settings object and Responsive's internals: a DataTables update
is checked table by table against the version before.

### A value inside an inline `<script>` goes through `|tojson`

`{{ value }}` escapes for HTML, not for JavaScript. Inside a `<script>` no entity is decoded, so a name written as
`label: "{{ name }}"` shows `&#34;` for a quote, and a name ending in a backslash escapes the closing quote and breaks
the whole script (the access-control modals did until `IRIS-NG-v2.16.8`). Write `label: {{ name|tojson }}`: Flask's
`tojson` gives a JSON string literal with `<`, `>`, `&` and `'` escaped, safe in a script and in HTML. A
multiselect label is set as text (bootstrap-multiselect's `enableHTML` was off; `picker_compat.js`, since
`IRIS-NG-v2.32.0`, has no such option).

### Custom attribute fields of type `html` and `raw` are module-only

The attribute tabs draw an `html` field's value as HTML. Since `IRIS-NG-v2.16.8` `merge_custom_attributes()`
(`datamgmt/manage/manage_attribute_db.py`) ignores a request's value for a field whose type is in
`MODULE_ONLY_FIELD_TYPES` (`html`, `raw`), on create and update, and a request naming an object that does not exist
gets the default fields. A module writes these fields with `add_tab_attribute_field(obj, tab_name, field_name,
field_type, field_value)`; a page drawing custom attributes draws `html` as HTML and everything else as text.

### Highlighting values in rendered HTML

Never run a pattern over an HTML string to wrap values in markup: it reaches attribute values, tag names and
entities (the timeline's IOC highlighting did until `IRIS-NG-v2.16.7`). Parse the sanitized HTML into a
`<template>`, walk its text nodes, and build the wrapper with `document.createElement`, `textContent` and
`setAttribute` - `match_replace_ioc()` in `case.timeline.js`, `IrisMentionPalette.highlightHtml()` in
`mention_palette.js`. A pattern built from stored values with the `u` flag (for `\p{L}` boundaries) may escape only
the syntax characters - `u` refuses `\-`, `\,`, `\#` and an escaped space - and must hold no empty alternative:
a zero-length match leaves `lastIndex` where it was, and an `exec` loop on it never ends. The Stream's *Show in
activity* links are built the same way since `IRIS-NG-v2.16.10` (`activityLinks()` in `war_room_stream.js`), and
text already inside a link is left alone.

### A vis-network `title` is text, a vis-timeline string is HTML

Since `IRIS-NG-v2.21.0` the case Graph tab and the alert Relationships graph are drawn by vis-network 10 and the
visual timeline by vis-timeline 8 (vis 4.21 before, which read every one of the strings below as HTML).
vis-network shows a node's or an edge's string `title` as text - it sets the tooltip's `innerText` - so the routes
pass stored text through `vis_plain()` (`source/app/iris_engine/utils/vis_text.py`: the text as typed, line breaks
as `\n`, `None` stays `None`); escaped, a title would show its entities. To show markup, hand vis an element
instead of a string. vis-timeline still writes an item's `content` and `title` and a group's `content` as HTML,
after its own XSS filter, so those go through `vis_text()` (escaped, line breaks as `<br>`). A network `label` is
drawn on the canvas as text and goes through neither. A timeline item's `style` is CSS: write it only from a
validated value (`_event_style()` in `case_timeline_routes.py` takes a hex colour, nothing else). vis-network
honours an icon node's `icon.weight`, which 4.21 ignored: leave it out, or the glyph is drawn bold - and as the
FontAwesome faces in `fonts.css` are normal weight only, the bold is faked.

The pages load the two libraries' standalone builds, which the UI build copies from `standalone/umd/`:
`js/plugin/vis/vis-network.min.js` and `js/plugin/vis/vis.graph.js` (vis-timeline-graph2d). Each carries its own
styles - there is no stylesheet to link - and the timeline build its own moment (2.30.1, as `vis.moment`); it does
not read the page's `window.moment`.

### The case graph is Cytoscape; its logic lives apart from the page

Since `IRIS-NG-v2.41.0` the case Graph tab is drawn with Cytoscape.js (`js/plugin/cytoscape/cytoscape.min.js`,
copied from npm by the UI build); the alert Relationships graph and the visual timeline stay on vis. What is
drawn is decided in `js/iris/graph_core.js` (`IrisGraphCore`: the search language, the canvas membership,
bundling, fan-out folding, the path finder, the chronological and grouped positions) - no DOM and no Cytoscape,
so a suite runs it in node's vm - and `js/iris/case.graph.js` draws it. A node's face is one SVG data URI built
per node (the CSP allows `data:` images), so overlays need no extra elements and a PNG export carries them.
Labels are canvas text; tooltips and the details panel are built with `textContent` / `esc()`.

A relation's ends are two pairs of nullable foreign keys (`source_asset_id` / `source_ioc_id`, the same for the
target) with a CHECK that exactly one of each is set: deleting the asset, the IOC or the case deletes the relation
in the database, whatever path deleted it (case deletion uses bulk `Query.delete()`, which skips ORM cascades).
An undirected relation is stored with its ends in a fixed order (`normalise_ends()`), so the unique index sees a
reversed duplicate. A new data layer is a query in `datamgmt/case/case_graph_relations_db.py`, a branch of
`_layer()` in `business/case_graph.py`, a name in `LAYERS` (`models/graph_relation_vocab.py`) and one in the page
script's `LAYERS`.

A stored relation's supporting events are rows of `case_graph_relation_event` (since `IRIS-NG-v2.41.1`), both
foreign keys `ON DELETE CASCADE`, so deleting an event or a relation needs no clean-up in code; the graph payload
sends event ids and one `events` map the page reads titles and dates from. Paste indicators
(`business/indicator_paste.py`) creates each IOC through `iocs_create()` - the IOC page's path, with its validation
and hooks - and commits item by item, so one refused leaves the others in place.

Since `IRIS-NG-v2.43.0` an end can also be a free node (`source_node_id` / `target_node_id`, `ON DELETE CASCADE`):
the CHECK and the unique index count three kinds of end. Every write the page can undo checks what it changes: a
stored relation and a free node carry a `stamp` (when they last changed), and a `PUT` with `expect` or a `DELETE`
with `?expect=` answers 409 `changed` instead of writing over someone else's change. An undone delete comes back from
the snapshot the delete answered (`?restore=true`): signed with `SECRET_KEY` (`URLSafeTimedSerializer`), bound to its
case and kept 12 hours - the server never takes a client's copy of a deleted row (`case_graph_undo.py`).

A rule that refuses a key by its presence refuses the page's own defaults: while the saved views were written, the
route refused any `is_default` without full access, and the page always sent `is_default: false`, so no reader could
save a view. Refuse a change, not a key - a value that changes nothing is anyone's (`case_graph_views.py`).

A delegated click handler that looks for the nearest `[data-x]` finds the container when the container carries the
attribute too: Settings -> Graph relations' list carries `data-gr="list"`, so on 2.41.0 a click on a row reached the
list, was taken for an action button and selected nothing (fixed in 2.41.1 by looking for `button[data-gr]`). Name
the element in the handler's selector, or keep the attribute off containers.

### Nothing may run a string as code

Since `IRIS-NG-v2.21.0` the Content-Security-Policy's `script-src` has no `'unsafe-eval'` (`docker/nginx/nginx.conf`
and `nginx-newui.conf`): on every page `eval` and `new Function` throw an `EvalError` (in Chrome: *Evaluating a
string as JavaScript violates the following Content Security Policy directive ...*). A library added to the UI must
not need them; check a candidate on the pages that load it before adding it - a library that catches the error
fails quietly, so look for a `securitypolicyviolation` event rather than only for errors in the console.

### Dialogs: `swal()` is sweetalert 2.1.2's API, drawn by sweetalert2

Since `IRIS-NG-v2.22.0` every page loads sweetalert2 11 (`js/plugin/sweetalert2/sweetalert2.min.js`,
`css/sweetalert2.min.css`) and then `js/iris/swal_compat.js`, which replaces the `swal` sweetalert2 defines with one
taking sweetalert 2.1.2's arguments: `swal(text)`, `swal(title, text[, icon][, options])`, `swal(options)`; `button`
or `buttons` (`true`, `false`, `[cancel, confirm]` or `{key: true | text | {text, value, visible, className,
closeModal}}`, shown in that order); `content: 'input'`; `dangerMode`, `closeOnEsc`, `closeOnClickOutside`, `timer`,
`className`. The promise resolves with the clicked button's value (confirm `true`, cancel `null`, another key its own
name unless it sets `value`); Escape, a click outside, the timer and `swal.close()` resolve with the cancel key's
value, shown or not; an input resolves with the typed text (`''` when nothing was typed). A dialog opened over
another leaves the first one's promise pending, as 2.1.2 did. Arguments 2.1.2 refused still throw - a string, as
2.1.2 threw it - so `swal("Oh no !", data.message, "error")` with no `message` opens nothing.

- **Text stays text with `swal()`:** the title, the text and every button label are written as text. sweetalert2's
  own `Swal.fire()` writes `title`, `html` and the button texts as HTML: with it, pass `titleText` and `text`, and
  escape a label built from stored text with `iris_escape()`.
- **Options of sweetalert2's that `swal()` honours:** `confirmButtonText` and `cancelButtonText` (the label of a
  confirm or cancel the call did not label itself) and `allowOutsideClick`. The button colours are ignored
  (`dangerMode` makes the confirm red). sweetalert2 has three button places: a dialog with more shows the first and
  the last two.
- **The look and the motion** come from `css/swal_compat.css`, linked first in every layout's head - where 2.1.2 put
  its own stylesheet - so the theme's `.swal-*` rules in `iris-theme.css` and `dark-theme.css` override it as before:
  the compatibility layer gives sweetalert2's popup, title, text, button row, buttons and input 2.1.2's class names.
  sweetalert2's rules sit inside `:where()` (no specificity), except a few such as `div:where(.swal2-container)
  .swal2-input` (0,1,1).
- **A closing dialog lets clicks through** at once, as 2.1.2's did: sweetalert2 keeps its container over the page for
  its close animation, and `css/swal_compat.css` turns its pointer events off meanwhile.
- **A test that clicks a dialog's button** waits for the dialog to be shown (`.swal2-popup.swal2-show`), not for the
  button to exist: sweetalert2 lays a new popup out invisibly for 10 ms before it animates in, and a click measured in
  that window can land on the backdrop and dismiss the dialog.

### Bootstrap's script is 5.3: `bootstrap_defaults.js`

Since `IRIS-NG-v2.33.0` every layout loads Bootstrap 5.3.9's bundle (`js/core/bootstrap.bundle.min.js`, Popper 2
inside) and right after it `js/iris/bootstrap_defaults.js`, before any page script. Since `IRIS-NG-v2.34.0` the
stylesheet is Bootstrap 5.3.9's too (below); in 2.33.0 and 2.33.1 the script ran on Bootstrap 4.6.2's.

- **Markup speaks `data-bs-*`.** Bootstrap 5 reads `data-bs-toggle`, `data-bs-target`, `data-bs-dismiss`,
  `data-bs-backdrop`, `data-bs-content`, `data-bs-placement`, ...; a `data-toggle` does nothing. (The war room's
  Stream composer has a `data-target` of IRIS's own on its topic buttons - not Bootstrap's, so it keeps its name.)
- **Open a dialog with `'show'`**: `$(el).modal('show')` or `bootstrap.Modal.getOrCreateInstance(el).show()`.
  `.modal({show: true})` and `.modal()` open nothing, and an options object (`{backdrop: 'static'}`) configures an
  instance only when it makes it: `$m.modal({backdrop: 'static'}).modal('show')`, or `data-bs-backdrop` on the
  dialog.
- **Bootstrap's jQuery plugins exist from DOMContentLoaded.** `$.fn.modal`, `$.fn.tab`, `$.fn.tooltip`, ... are
  added when the page has parsed: an inline script that runs earlier and calls one throws `... is not a function`
  (Settings' remembered tab did). There, use Bootstrap's own API, which exists as soon as the bundle has run:
  `bootstrap.Tab.getOrCreateInstance(el).show()`.
- **Read an instance from Bootstrap**: `bootstrap.Modal.getInstance(el)` (and `Tooltip`, `Popover`, `Dropdown`,
  ...); `$(el).data('bs.modal')` is empty under Bootstrap 5.
- **`bootstrap_defaults.js` keeps what Bootstrap 4's script did.** Tooltips, popovers and dropdown menus are placed
  by Popper 1's rules - a tooltip without a gap, a popover 10px from its anchor, a menu its own margin away; a flip
  to the opposite side and a slide along both axes, 5px from the edge; its rounding; its measuring of the anchor and
  of the element with its side marked; the arrow placed by its side - so a new one needs nothing of its own. An
  open menu's parent is marked `.show` (`bootstrap_compat.css` and the theme draw an open toggle through
  `.show > .btn`); a dialog
  finds its `.modal-dialog` again before it is shown (a shared container filled with `.load()` after the instance
  was made); with one dialog open over another, the lower one stops taking the focus, and focus that leaves an
  open dialog goes back to the dialog itself; a key pressed in a `.dropdown-menu` without a toggle (a picker's
  list) is left alone.
- **`bootstrap_defaults.js` relies on three of Bootstrap 4.6.2's rules**, which `css/bootstrap_compat.css` restates
  on 5.3's stylesheet: a tooltip padded on its arrow's side only, a right-aligned menu (`.dropdown-menu-end`) at
  `right: 0`, and the menus' margins.
- **What 5.3 does differently, on purpose:** a tab list carries the ARIA tab roles (`aria-selected`, `tabindex -1`
  on the inactive tabs) and the arrow keys move between its tabs; Escape in an open dropdown inside a dialog closes
  the menu only; a dialog closed over another keeps the body's `overflow: hidden`; the body takes an inline
  `padding-right` while a dialog is open.

### Bootstrap's stylesheet is 5.3, drawn as 4.1.3 drew it

Since `IRIS-NG-v2.34.0` `css/bootstrap.min.css` is npm's Bootstrap 5.3.9 (4.6.2 from `IRIS-NG-v2.26.0`, a
hand-copied 4.1.3 before), and `css/bootstrap_compat.css`, linked right after it wherever it loads - before
`iris-theme.css` and `dark-theme.css`, which override it as they override Bootstrap - keeps 4.1.3's look, measured
element by element on every page against the build before each move.

- **Write Bootstrap 5's class names.** Templates, scripts and IRIS's stylesheets use them (`ms-2`, `float-end`,
  `text-bg-danger`, `form-select`, `rounded-pill`, `visually-hidden`, ...); Bootstrap 4's names that 5 dropped are
  used nowhere, and nothing aliases them. An input group holds its buttons and texts directly (no `-prepend` /
  `-append` wrapper). IRIS's own classes, kept: `.close` (4.6.2's look; Bootstrap 5's `.btn-close` is not used),
  `.form-group` (the theme's spacing), `.placeholder` (the case pages' empty states; 5.3's loading placeholder of that
  name is undone) and `fw-semibold` for the theme's 600 weight - `.fw-bold` is Bootstrap's 700.
- **The compatibility sheet sets 5.3's variables first, then the rules no variable reaches.** At `:root` the colours,
  the link, border-radius, focus-ring and secondary text values; on each component its own variables (the buttons,
  menus, navs and alerts) and the layers - modal 1050, backdrop 1040, popover 1060, tooltip 1070, Bootstrap 4's
  z-indexes, between which the war room's and the tutorials' layers sit. Then: 5.3's reboot additions undone (links
  underlined only on hover, `hr`, `legend`, the headings' sizes, smooth scrolling), every table cell's own colour and
  background cleared, and 4.6.2's grid and table rules verbatim - rows keep the 30 px gutter, so Bootstrap 5's
  gutter classes have no effect (`gx-2` is IRIS's 10 px form row, Bootstrap 4's `.form-row`), and a row's child that
  is not a column keeps its own width.
- **A rule restoring 4.1.3 goes in `bootstrap_compat.css`**, with a selector no more specific than Bootstrap's, so
  `iris-theme.css` and the pages keep winning. Where 5.3 reads a variable, set the variable rather than the property.
  To undo a declaration 5.3 adds, restate what 4.1.3's cascade produced: `inherit` for an inherited property (cards,
  dialogs and list items take the colour around them), the initial value, or `revert` where the browser's default
  was in effect (a `.btn` with no Bootstrap variant class keeps the browser's button colours - through `:where()`, so
  the variant classes still win).
- **Checkboxes and radios are the browser's own**: 5.3 draws every `.form-check-input` itself, and the compatibility
  sheet undoes that. IRIS's custom checkbox and switch - Bootstrap 4's `.custom-control`, renamed - are a
  `<div class="iris-check">` (with `form-switch` for a switch) around a `.form-check-input` and its
  `.form-check-label`, drawn as 4.1.3 drew them. Not `.form-check`: the theme moves any checkbox inside `.form-check`
  off-screen, for its own checkbox drawn by a `.form-check-sign` label.
- **A nav link's colours are IRIS's** (since `IRIS-NG-v2.34.0`): Bootstrap 5 colours `.nav-link` itself, where
  Bootstrap 4 left it to the link rules, so `iris-theme.css` gives `.nav-link` the link colours and `dark-theme.css`
  the dark one (`body .nav-link`). A block that colours its links with a rule of its own (`.my-panel a`) needs
  `.my-panel .nav-link` beside it.
- **An input group reaches every child.** 5.3 overlaps each child after the first by 1 px and squares the joined
  corners of every child, where 4.6.2 named only the group's own items: something else inside a group restates its
  margin and shape (the help icon does, in `help_tips.css`).
- **A cursor on a `<button>` needs the weight of two.** Bootstrap gives every enabled button `cursor: pointer`
  through `button:not(:disabled)` and `[type="button"]:not(:disabled)`, both more specific than one class; IRIS's own
  (the help icon's `help`, the alert chips' `text`) are written `button.x, [type="button"].x` and load after Bootstrap.
- **A field's validation state is 4.1.3's** (since `IRIS-NG-v2.26.1`): a field marked `.is-invalid` or `.is-valid`,
  or inside a `.was-validated` form, only changes its border colour. Bootstrap (4.6 and 5.3) also widens such a
  field's right padding with `!important` and draws an icon in it, so `bootstrap_compat.css` restates each kind of
  field's padding with `!important` at the same or a higher weight - `.form-control` 1rem (`iris-theme.css`'s),
  `-sm` .5rem, `.form-select` 1.75rem, the sign-in form 12px, 0 on the select a picker hides - and gives a textarea
  its own background back (`dark-theme.css` already clears every input's and select's). A new rule that gives a
  `.form-control` a right padding of its own needs a line beside them, such as
  `.my-field.form-control.is-invalid, .my-field.form-control.is-valid { padding-right: 2rem !important; }`, or the
  field takes its kind's padding while it is marked.
- **A marked checkbox, switch, radio or file field is drawn as before 5.3 too** (since `IRIS-NG-v2.43.3`).
  `propagate_form_api_errors()` puts the message (`.invalid-feedback`) right after the field, so in an `.iris-check`
  it stands before the label, where 5.3 would leave the box above the message: the compat sheet lays such an
  `.iris-check` out in rows (message, label) with the box on the label's row - the input must be followed directly by
  its message for that. It fills a marked unchecked box light red or green with a ring of the same colour, colours a
  switch's border, keeps an inline radio's message unindented, and leaves a `.form-control` file field's button the
  browser's own.
- **What IRIS does not use draws as Bootstrap 5.3 documents it** (`.btn-close`, `.form-floating`, `.form-range`,
  ...); restyle it in a stylesheet of your own, loaded after `bootstrap_compat.css`.

### The theme is IRIS's own: `css/iris-theme.css` and `js/iris/theme.js`

Since `IRIS-NG-v2.30.0` the theme's stylesheet is `css/iris-theme.css`, which began as the Atlantis theme's
`atlantis.css` (ThemeKita's notice is kept at its top). It holds the rules that can style something IRIS renders, each
in Atlantis's text and in Atlantis's order, so the cascade is the one it was. `css/dark-theme.css` still loads after
the pages' own stylesheets. The theme's script is `js/iris/theme.js`.

- **Edit `iris-theme.css` itself.** There is no Sass source. IRIS's own rules sit at the end of the file, under their
  banner. A rule went when each of its selectors needs a class, id or attribute value that no template, script or
  module of IRIS's has, so a class of Atlantis's that IRIS never used has no rule: check the file before giving markup
  an Atlantis class.
- **Keyboard focus.** Atlantis's `*:focus { outline: 0 !important; box-shadow: none !important }` stays, so a mouse
  click shows no indicator; a focus the browser marks `:focus-visible` gets a 2 px `#a78bfa` outline (with
  `!important`) from a rule at the end of the file. Text fields, textareas and selects are left out - they match
  `:focus-visible` on a mouse click too, and show their own focus border - and so is an element with
  `tabindex="-1"`, which only a script focuses.
- **The sidebar scrolls natively.** `.sidebar .sidebar-wrapper` scrolls itself with its 9 px scrollbar gutter always
  reserved (`scrollbar-gutter: stable`), and each of its direct children has `margin-right: -9px`, so the content keeps
  the sidebar's width and runs under the bar. jquery.scrollbar is gone: there is no `$.fn.scrollbar`, and nothing
  builds `.scroll-wrapper` or `.scroll-element`.
- **The theme's handlers bind once, at load,** to the elements present then (in a ready callback nested in another,
  as Atlantis's were): a toggler, `.sidebar` or `.nav-item a` that a script adds later gets no handler. A click on any
  `.nav-item`'s link marks the item `.submenu` unless a `.collapse` inside it is shown. The quick sidebar opens with
  its toggler and closes with its close button or a click anywhere else in `.wrapper`.

### Toasts are IRIS's own: `IrisToast` and `$.notify`

Since `IRIS-NG-v2.31.0` the toasts - the notices at a corner of the page that close by themselves - are drawn by
`js/iris/toast.js`, which the five layouts load where they loaded bootstrap-notify; the plugin is gone.

- **Use the wrappers.** `notify_success(text)`, `notify_error(text)` and those built on them in `common.js`
  (`notify_auto_api`, `api_request_failed`, `ajax_notify_error`) give a toast IRIS's look, place and timing: at the
  bottom left, 16 s for an error, 7.5 s for a success. For anything else, `IrisToast.show({type, title, message,
  icon, placement, offset, spacing, zIndex, duration, dismiss, animate})` returns `{el, close(), update()}`;
  `duration: 0` keeps the toast until it is closed.
- **`notify_error()` takes a text, a list or an object.** A list is joined by spaces. Since `IRIS-NG-v2.43.3` an
  object - an XHR, an API reply - shows its `message`, else its reply's (`responseJSON.message`), else *Request
  failed (status N)* for an XHR (*Request failed (no answer from the server)* for status 0); before, its field names
  were shown run together. `ajax_notify_error(xhr, url)` remains the call for a failed request.
- **Text only.** A title and a message are set as text, so never build HTML for a toast. A message sits in a `<p>`
  unless `paragraph: false`.
- **The countdown stops** while the pointer is over a toast or focus is inside it, and goes on when they leave.
- **Roles and names.** A `danger` or `warning` toast is `role="alert"`, any other `role="status"`; each is named by
  its title and message (`aria-labelledby`), and its Close button by `aria-label`. An end-to-end test can find an
  error toast by its role and text: `getByRole('alert', { name: 'Invalid data type' })`.
- **The look** is `.iris-toast`, its parts (`.iris-toast-close`, `-icon`, `-title`, `-message`) and its types
  (`.iris-toast-success`, `-danger`, ...), at the end of `css/iris-theme.css`; a closing toast also has
  `.iris-toast-closing`. No Bootstrap class is involved.
- **`$.notify` is a shim** for pages and modules of one's own. It takes bootstrap-notify 3.1's options (type,
  placement, offset, spacing, z_index, delay and timer, allow_dismiss, animate and the four callbacks), closes a toast
  when the plugin closed it, and shows markup in a title or message as its text (a `<p>` stays a paragraph). `url`,
  `target`, `icon_type: 'image'`, the progress bar and `newest_on_top` are not supported. New code calls
  `IrisToast.show()`.

### Pickers are Tom Select behind the plugins' API: `picker_compat.js`

Since `IRIS-NG-v2.32.0` the select pickers - bootstrap-select's (`.selectpicker`, and the case searches of *Switch
case* and the alerts merge dialog) and bootstrap-multiselect's (the access-control dialogs) - are drawn by Tom Select
2.7 (`js/plugin/tom-select/tom-select.complete.min.js`) through `js/iris/picker_compat.js`, which the four layouts load
where they loaded bootstrap-select; the three plugins are gone.

- **Call them as before.** `$(sel).selectpicker(options)` or `('val' | 'refresh' | 'destroy' | ...)`, a `.selectpicker`
  class with `data-*` options (started at window load), `.ajaxSelectPicker(options)` on a picker, and
  `$(sel).multiselect(options)` or `('dataprovider' | 'select' | 'refresh' | 'rebuild' | 'disable' | 'enable' | ...)`.
  Only the options and methods IRIS uses were compared with the plugins: `selectpicker` throws `Unknown method:
  <name>` for a method it lacks, `multiselect` ignores one. An option's `data-subtext` and `data-tokens` are read;
  bootstrap-select's `data-content` and `data-icon` are not drawn (IRIS uses neither).
- **The `<select>` is the source of truth.** A choice sets its options' `selected` and fires its native `change` and,
  for a selectpicker, `changed.bs.select` with the clicked index, the new state and the previous value. After changing
  the `<select>` yourself, call `'refresh'` (or set it through `'val'`), as with bootstrap-select. Tom Select never
  writes the `<select>`. bootstrap-select's other events - `show`, `shown`, `hide`, `hidden`, `loaded`, `rendered`,
  `refreshed` (`.bs.select`) - fire as they did.
- **Text is text.** Option texts, multiselect labels and an ajax search's entries are set as text: pass names as they
  are - an escaped name shows its entities, as the case searches' did before 2.32.0.
- **The markup is the plugins'**: the `<select>` inside `div.bootstrap-select` (or `span.multiselect-native-select`), a
  `.dropdown-toggle` control - a `<div>`, not a `<button>` -, a `.dropdown-menu` with `.bs-searchbox` and `div.inner >
  ul > li > a`. An open picker has `.show` on its wrapper and its menu and `aria-expanded="true"` on its control. It is
  drawn by `css/picker_compat.css` (bootstrap-select 1.13.18's stylesheet) or `css/multiselect_compat.css`
  (bootstrap-multiselect 1.1.1's); Tom Select's own stylesheet is not loaded. A test opens a picker by clicking
  `.bootstrap-select > .dropdown-toggle` and waits for `.dropdown-menu.show`.
- **A selectpicker's keys and closing are bootstrap-select's** (a multiselect keeps bootstrap-multiselect's): the
  arrow keys wrap around, Tab in the search box moves to the next option, Enter or Space chooses, and a letter, a digit
  or an arrow key on the closed control opens it, into its search box. A menu closes on a click outside it, Tab leaving
  it, its control, Escape or a choice - not when focus moves elsewhere - and Escape in a picker inside a dialog also
  closes the dialog, as it did.

### jQuery UI is IRIS's build of the widgets it calls

Since `IRIS-NG-v2.25.0` every layout loads `js/plugin/jquery-ui/jquery-ui.js`, which `ui/build/jquery-ui-join.mjs`
joins when the image is built from the `ui/` modules of the npm package `jquery-ui`: draggable and resizable (a
dialog dragged by its header, the comments panel, the notes pane, the theme's `.scroll-bar`) and every module they
name in their own `define([...])` lists, dependencies first - version, widget, widgets/mouse, data, plugin,
scroll-parent, widgets/draggable, disable-selection, widgets/resizable. Each module runs against the global jQuery
the layout loads before it, and touch-punch patches the `$.ui.mouse` it holds.

- **A widget of jQuery UI's that IRIS does not call is not on the page.** To use one, add it to `entries` of
  `jqueryUiJoinPlugin` in `ui/vite.config.js` (`'widgets/sortable'`) and rebuild. A module that cannot be found, a
  dependency list that cannot be read, or a cycle stops the build.
- **Do not load npm's full `dist/jquery-ui.min.js` instead.** Its `tooltip` and `button` widgets take the names of
  Bootstrap's `$.fn.tooltip` and `$.fn.button`, and its effects wrap `.show()`, `.hide()`,
  `.addClass()` and `.animate()` on every page.

### An ajax picker's `preprocessData` returns the options; it never touches the select

`.ajaxSelectPicker()` (ajax-bootstrap-select 1.4.5's logic, in `picker_compat.js` since `IRIS-NG-v2.32.0`) calls
`preprocessData(data)` in the middle of its own update of the picker and replaces the select's options with the list
it returns. Return that list - `context_options(data)` in `common.js` builds the `{value, text}` entries of the case
searches (the case switcher and the alerts page's merge dialog), each name as it is: the entries are written as text.
Do not rebuild the `<select>` or call `selectpicker('refresh')` / `('val')` there: the list replaces the options
right after, and whatever the rebuilding function does besides runs in the middle of a search -
`context_data_parser()`, which the searches called before `IRIS-NG-v2.25.0`, opened the *Switch case* dialog over the
merge dialog (and bootstrap-select 1.13.18, until 2.32.0, threw `Cannot set properties of undefined (setting
'selected')`).

### A picked file is read at pick time, and a hash belongs to the file it read

The Add Evidence and Edit evidence dialogs hash the selected file in the browser: `getMD5(blob[, progress[,
shouldStop]])` in `js/iris/case.rfiles.js` reads it in 4 MiB pieces as ArrayBuffers into spark-md5
(`SparkMD5.ArrayBuffer`, loaded by the Evidence page only since `IRIS-NG-v2.23.0`) and resolves with lower-case hex.

- **Read a picked file's `size` in the input's `change` handler.** Chrome reports a selected file that was deleted
  afterwards as 0 bytes and reads it as empty, without an error - unless its size was read while the file was there:
  then a read fails, with `NotFoundError` for a removed file and `NotReadableError` for a changed one. Read a 0-byte
  file whole, not as a slice: a slice of a 0-byte file never reaches the disk.
- **An asynchronous result checks that it is still current before it writes:** the same run (a counter bumped on each
  press), the same input element, and the same `File` in it. A large file takes seconds to hash; meanwhile the user
  selects another file, presses again or closes the dialog, whose form reset empties the input without a `change`
  event. A stale run stops reading and writes nothing.
- **A read that returns no bytes before the file's size** ends with an error: looping on it reads the same empty piece
  forever.

### A canvas that draws with a web font waits for it

A canvas keeps what it drew: text drawn while its web font is still loading comes out in a fallback font and stays
that way when the font arrives, where the page's other text redraws by itself. A browser fetches a font the first
time the page uses it - `fonts.css`, linked in each layout's `<head>`, only declares the fonts, and only Lato is
preloaded - so the first draw in a font nothing else on the page uses meets it unloaded. The alert Relationships
graph draws its alert, IOC and case nodes as Font Awesome glyphs (`shape: 'icon'`, built in `alerts_db.py`): since
`IRIS-NG-v2.20.0` `createNetwork()` in `alerts.js` first waits for `document.fonts.load()` of each font the nodes
use, with the glyphs they draw, then draws, and a newer call for the same graph wins over an older one still
waiting. A canvas of your own that draws with a web font does the same.

### `makeHtml()` returns filtered HTML

`get_showdown_convert().makeHtml()` (`common.js`) wraps `marked.parse()`, and marked passes raw HTML
through and keeps a link's address as written, `javascript:` included. Since `IRIS-NG-v2.16.3`
`makeHtml()` filters what it returns with `do_md_filter_xss()` - the Notes page's list of elements and
attributes - so its output can go into the page as it is, and a caller's own `do_md_filter_xss()`
afterwards changes nothing. Never put `marked.parse()`'s output into a page directly. Filtering the
Markdown source as well (`makeHtml(do_md_filter_xss(text))`, as most case pages do) escapes every `>`
first, so a blockquote shows as text there. Since `IRIS-NG-v2.16.4` a table cell may carry `align`:
`onTagAttr` writes it as `left`, `center` or `right` and drops any other value. An element or attribute
added to `do_md_filter_xss()`'s list is allowed on every page that draws Markdown.

### A value read back from the page is DOM text

An attribute, a `data-*` value, an input's value or an element's `textContent` that a script reads back counts as
user-controlled for code scanning (`js/xss-through-dom`, "DOM text reinterpreted as HTML"), even when the page wrote
it itself. Never put it back into markup or a URL as it is: re-derive it into a value the code produces - a literal
from a closed set (`v === 'thread' ? 'thread' : 'main'`, the Stream's `attachSlot()`, since `IRIS-NG-v2.10.1`),
`String(parseInt(v, 10))`, a lookup in a constant table - or escape it where it is written. A test that hands the
tested value on (`/^\d+$/.test(v) ? v : ''`) still returns the page's text and does not count.

Browser storage passes that on: a value a script stores in `sessionStorage` or `localStorage` and reads back is,
to code scanning, the value it was stored from - a value taken from the page address is followed through the
storage key into markup (`js/xss`, "Client-side cross-site scripting"). Rebuild what you read back from storage
the same way: the tutorial panel parses its saved step into a whole number and keeps a saved value only under the
rules of a captured value (`readPending()`, since `IRIS-NG-v2.13.1`).

### Trim a request value before matching it

Code scanning (`py/polynomial-redos`, "Polynomial regular expression used on uncontrolled data")
flags a pattern such as `\s*\d+\s*` applied to request data, under `re.fullmatch` too. Strip the
value first and match a bounded pattern: `text = value.strip()`, then `re.fullmatch(r'\d{1,12}', text)`
(since `IRIS-NG-v2.12.0`, alerts #51-#53). It also keeps the pattern and the parser in agreement:
Python's `\s` and `str.strip()` count U+001C-U+001F as whitespace and `int()` does not, so a value
that `\s*\d+\s*` accepted could still make `int()` raise.

### Removing tags with a pattern is not a filter

`s.replace(/<.*?>/g, '')` and patterns like it remove each match once and leave whatever they do not match: here, a
tag with a line break inside (`<img`, a line break, `src=x onerror=...>`) comes through whole, as `.` does not match a
line break. Code scanning flags them (`js/incomplete-multi-character-sanitization`, "Incomplete multi-character
sanitization"). To make text safe in markup, escape it (`iris_escape()`) or run it through the HTML filter
(`do_md_filter_xss()`); never strip tags. Where only a length or a comparison is needed, compute that without building
the stripped text: `displayLength()` in `js/iris/datatables_compat.js` (since `IRIS-NG-v2.24.1`, alert #56) counts,
character by character, what DataTables 1.10.16's tag-stripping counted. Where the text itself is needed but is
never drawn as markup - a control's title, the key a search is compared against - build it by a walk that keeps
exactly what the old pattern kept: `tooltipText()` and `searchKey()` in `js/iris/picker_compat.js` (since
`IRIS-NG-v2.33.1`, alerts #57 and #58) do so for bootstrap-select's two tag strips.

### Chart.js in a hidden Bootstrap tab

Defer chart rendering to `shown.bs.tab` — hidden tab panes have `offsetWidth = 0` and
Chart.js draws all elements at `(0,0)`.

### Chart.js responsive + flip-card

In a Bootstrap flip-card back face, defer the `render()` call 50 ms after showing
the chart slot (CSS transition from `position:absolute` to normal flow takes one frame).

### Charts are Chart.js 4, drawn as Chart.js 2.9.4 drew them

Since `IRIS-NG-v2.19.0` the pages load Chart.js 4 as `/static/assets/js/core/charts.js` (it sets `window.Chart`),
followed by `/static/assets/js/iris/chart_defaults.js`, which puts back what Chart.js 2.9.4 did by default: the
axis layout (10 px tick marks, no tick padding, slanted labels measured over every tick), the grid line at 0 in
`rgba(0,0,0,0.25)`, raw numbers in tooltips and linear axis labels, doughnut and pie tooltips without a title,
index hover on bar and line charts, and the legend box of a line drawn without fill in its line colour. A page that
draws a chart loads both, in that order. What a chart still does itself:

- **An axis with a grid colour of its own** sets `border.color` to that colour (2.x drew the axis line in the
  grid colour) and takes `grid: {color: IrisChartDefaults.grid(color[, zeroColor])}` to keep the line at 0.
- **An axis whose grid is hidden** sets `border.display: false`: 2.x hid the axis line with the grid, 4.x does
  not.
- **A category axis's tick callback** receives the label's index, not the label: read it with
  `this.getLabelForValue(value)` (the callback must be a `function`, not an arrow function).
- **A horizontal bar** is `type: 'bar'` with `indexAxis: 'y'`; 2.x's `horizontalBar` listed every bar of the
  hovered row, which is `interaction: {mode: 'index', axis: 'y', intersect: true}`.
- **A plugin that reads an element's geometry** uses `element.getProps(['x', 'y', 'innerRadius'], true)` (the
  final values); 2.x's `_model` is gone.

The options are 4.x's: `scales.x` / `scales.y`, `plugins.legend`, `plugins.tooltip` (a callback takes one item:
`item.raw`, `item.label`, `item.dataset`), `ticks.color`, `ticks.font`, `grid`, `border`, `cutout: '62%'`,
`tension`. Chart.js 4 ignores 2.x option names without an error.

### Alembic `begin_transaction()`

The `begin_transaction()` wrapper in `source/app/alembic/env.py` was commented out
upstream, causing all `ALTER TABLE` migrations to silently fail. iris-ng restores it.
Watch for accidental reverts on upstream cherry-picks.

### ORM CHECK constraints belong on the model, not just the migration

`db.create_all()` runs before Alembic. If a CHECK constraint is only in the migration
file, `_has_table` guard skips `op.create_table` on fresh stacks and the constraint
never lands. Always define CHECK + UNIQUE constraints on the ORM model's `__table_args__`.

### Changing a CHECK constraint is a data migration first

Postgres validates every existing row when a CHECK is created, so a migration that widens or
renames a status vocabulary runs in three guarded steps: drop the stale constraint, move the rows
to the new values, create the new constraint — and add any column the new constraint names
before either. Creating the new CHECK before the rows move raises `CheckViolation`; moving the
rows before the old CHECK is dropped raises it too. `c4d9a2e7f1b3` (`IRIS-NG-v2.8.0`) is the
worked example: `_settle_columns()` first, then `_settle_checks()`, which drops, moves
(`resolved` → `answered`) and creates.

### Raw SQL through the session writes pending changes first

Since SQLAlchemy 2.1 (`IRIS-NG-v2.15.0`), `db.session.execute(text(...))` autoflushes the way
an ORM query does: objects added or changed in the session are written to the database
before the statement runs (on 2.0 a `text()` statement did not see them). A raw statement
that has to come first - an advisory lock, `SET LOCAL statement_timeout` - therefore runs
before the `db.session.add()` of the object it protects; otherwise the pending `INSERT` is
sent before the lock is taken, and a constraint error surfaces from the lock statement
instead of the commit. Where pending changes must not be written yet, run the statement
inside `with db.session.no_autoflush:`. The lock sites in the tree (the private
vulnerability identifier, the war-room decision number, the custom dashboards' statement
timeout) run before their object is added, or after an ORM query that flushed anyway.

### The database driver is psycopg 3: values travel with their types

Since `IRIS-NG-v2.29.0` the driver is psycopg 3 (`postgresql+psycopg`). It sends each value as a typed parameter,
and SQLAlchemy's psycopg dialect writes that type into the statement as a cast (`asset_id = $1::VARCHAR`); psycopg2
wrote the value as a literal, which PostgreSQL read as the column's type. What follows from it:

- A compared value takes its SQL type from the Python value, so `AssetsType.asset_id == "3"` would compare an
  integer with VARCHAR, which PostgreSQL refuses - and the legacy forms send every id as text (`serializeObject()`).
  IRIS keeps the column's type for a `str` compared with an integer, numeric or date / time column
  (`app/iris_engine/utils/text_comparisons.py`, installed in `app/__init__.py`), the rule SQLAlchemy already applies
  to UUID and binary columns. A boolean column is outside the rule (SQLAlchemy's `Boolean` refuses a `str` before the
  query is sent): compare it with `True` / `False`. Where a validator or a filter compares an id from a request,
  convert it anyway - `id_value()` and `bool_value()` from the same module.
- A one-element tuple bound to a scalar column is stored as the text `("x")`, or refused by an integer column: a
  stray comma after an assignment (`self.name = name,`) is a bug psycopg2 hid - it sent `('x')`, which PostgreSQL
  reads as `'x'`.
- A `text()` parameter where PostgreSQL cannot infer a type - the argument of a function taking any type, such as
  `pg_typeof(:v)` - fails with `could not determine data type of parameter $1`: cast it (`CAST(:v AS text)`).
- Raw SQL returns `bytea` as `bytes` (psycopg2: `memoryview`) and `inet` as an `ipaddress` address (psycopg2: `str`).
- Nothing is prepared on the server: every engine passes `connect_args=dict(PG_CONNECT_ARGS)`
  (`prepare_threshold=None`, in `configuration.py`), and a new `create_engine()` passes it too. Celery's result
  backend gets it through `database_engine_options`, which starts from celery's own defaults (`pool_pre_ping`,
  `pool_recycle`) because a value for the setting replaces them.

### Never hash wall-clock values into a content cache key

`input_hash` should include only what changes when the data changes, not when the clock
advances. A field like `hours_since_last_activity` (derived from `utcnow()`) changes
every call — hash the underlying `updated_at` timestamps instead.

The activity log's "last activity" timestamp is a wall-clock value in disguise: it moves on
every analyst action, including the ones the cached output itself invites — answering a review
question on the executive summary invalidated the summary's cache in `IRIS-NG-v2.8.0`'s first
live run. Hash the object data the output was built from and leave the log out
(`_hashable_payload()` in `case_summary.py` drops it).

### A structured tail on a prose answer: instruct late, parse loosely, budget for thinking

The case chat's follow-up chips ask the model to end a free-text answer with a delimited
block. Three failures, all found by reading the RAW reply instead of blaming the parser:
the instruction at the top of the system prompt was ignored (the question was ~8k tokens of
case JSON later) until it was restated on the current turn; the model wrote the delimiter
with a bracket missing, so an exact-match parser discarded a perfectly good block — match
the delimiter by shape and keep negative controls for look-alikes; and a reasoning model
spent 1 912 of 2 000 tokens before its first visible word. Return `finish_reason == 'length'`
to the UI as a fact (`truncated`) rather than showing a half answer as a whole one.

### A page global declared with `let` is not a window property

`case.notes.js` says `let note_editor;`. That is a script-scope lexical binding: visible to
every classic script on the page as a free identifier, but `window.note_editor` is
`undefined`. The first browser test of the note-to-IOC linker linked nothing — the module
reached the editor through `window`, found nothing, and reported "no unlinked mention" for
a text it never read — while every stubbed check passed, because the stub had set the
editor *as* a sandbox property, the one shape the page never has. Reach page globals as
free identifiers (`typeof note_editor !== 'undefined'`), make the vm fixture declare them
with a prior `let` script the way the page does, and prove the harness sees the defect by
running it against the old module.

### A shared AI surface keeps the budget of the day it was written

The tag suggester was written against a non-reasoning model with `default_max_tokens=1200`
and served IOC, asset, task, case and event forms for months; on a reasoning backend every
one of those calls was returning empty at `finish_reason=length` with all 1 200 tokens
counted as `reasoning_tokens`, and nobody looked until a note-sized payload made it obvious.
Read `usage.completion_tokens_details` before blaming the parser, budget the thinking step
(6 000 here, as for the chat and the task suggester), retry once with a compact instruction
when the reply is empty at `length`, and run the real backend once per slice — a stubbed
suite cannot find this. Two smaller traps from the same slice: a `str(row)` fallback on an
ORM object leaks its repr (`<Tags 6>` reached the model as a case tag), and `add_db_tag()`
commits — appending to a relationship after it is silently lost, link the row by SQL.

### A reply that is not the contract is an error, not an empty result

`validate_suggestions()` in `task_suggester.py` raises when the reply has no `suggestions`
list, and the orchestrator persists nothing. `{"suggestions": []}` is a legitimate stored
answer — the model looked and found nothing. The two must never share a code path: a
lenient parse in front of a persist turns a refusal or an auth error into a statement
about the case ("no tasks needed") that outlives the outage.

### Let the model emit structure; let the server pick the person

The task suggester's model tags the SKILLS a task needs and never sees an analyst.
`rank_assignee()` chooses among `assignable_users()` (active, human, full case access) by
overlap, then open-task load, then id — at read time, so a cached run never carries a stale
name and no staff data reaches a third-party backend. Testing note: a tie-break test needs a
fixture in which each tie-break changes the winner on its own (give the lowest id the
heaviest load), and when two guards overlap — a self-reference is caught by both the self
check and the loop check — removing one is an equivalent mutant; remove both.

### One vocabulary module per feature

The vulnerability catalogue (`models/vulnerability_vocab.py`), the asset flags /
decisions / Board / Scope (`models/asset_flag_vocab.py`) and the war-room Stream
(`models/war_room_stream_vocab.py`) each keep every closed value list in one
import-free module: the ORM CHECK constraints, the migration, the API validation, the
`/vocab` endpoints the pages render from and the help glossary all read those tuples. Add
a value there, never in one of its readers. A new value still needs a migration that
swaps the CHECK on existing databases: `create_all` builds constraints only for new tables
(see *Changing a CHECK constraint is a data migration first*).

### A war-room change logs itself — through the ORM only

Since `IRIS-NG-v2.10.0` `business/war_room_activity.py` writes a room's activity log from a
session listener: `before_flush` reads the new, changed and deleted rows of the models in
its `HANDLERS`, and `after_flush` inserts one line per change, in the same transaction. A
new room-owned table needs an entry there. A change made with a bulk `Query.update()` /
`Query.delete()` or raw SQL never reaches a flush and leaves no line: load the rows and
change or delete them through the session (detaching a case and removing a team member
became ORM deletes for that reason).

### A link inside a delegated handler must cancel its default

An `<a href="#">` item handled by a delegated jQuery listener (`$(el).on('click',
'[data-x]', …)`) still follows its `href` unless the handler calls `e.preventDefault()`:
the page jumps to the top, or — under a `<base href>` — navigates away. Use a `<button
type="button">`, or cancel the default first.

### jQuery `.trigger()` does not fire native listeners

`$(el).trigger('change')` runs handlers bound through jQuery only; a listener added with
`addEventListener` (the vanilla scripts under `ui/public/assets/js/iris/`) never sees it.
Dispatch a real event (`el.dispatchEvent(new Event('change', {bubbles: true}))`) when
code or a test must reach both kinds.

### Bootstrap ignores `.modal('hide')` while a modal is still opening

A modal closed during its opening transition stays open - a save that answers within
those ~150 ms, or a test that clicks at once. Bootstrap 5.3 keeps this: its `hide()` returns while the dialog is
still transitioning. Wait for `shown.bs.modal` (or the `show`
class) before closing it, and before driving a form in a probe.

### A hidden scroll box cannot scroll

Content rendered into a `display: none` pane keeps `scrollTop` at 0
whatever you set: the war room's Stream renders on every poll while the Board is showing. Scroll where it
matters when the pane is shown (`iris_wroom_show_pane('stream')` lands on the newest
message).

### Thread pool workers need their own Flask app context

Workers in a `ThreadPoolExecutor` do not inherit the calling thread's app context:

```python
def _worker(app, ...):
    with app.app_context():
        ...  # ORM queries here
```

Return primitive IDs from workers; re-fetch ORM objects in the main thread after the
pool completes.

### Celery fork-safety = NullPool for workers

Configured in `source/app/__init__.py` when `"worker" in sys.argv`. Do not add
per-module `db.session.remove()` shims — they detach ORM objects passed in by
`task_hook_wrapper`.

### RabbitMQ 4 needs Celery's control and event queues exclusive

`CeleryConfig` sets `control_queue_exclusive = True` and `event_queue_exclusive = True`.
Celery declares each worker's remote-control (pidbox) queue and its event queue as
transient queues that are not exclusive, which RabbitMQ 4 refuses by default (the
deprecated feature `transient_nonexcl_queues`): without the two settings every worker
stops at startup with `RestartFreqExceeded`, while the app keeps serving pages. Keep them,
and start any new worker or queue against the compose files' broker before trusting it.

### Each queue needs a worker that consumes it

`iris-worker` starts with `-Q celery` (`IRIS_WORKER_QUEUES` overrides it) and
`iris-ai-worker` with `-Q ai_queue --concurrency=1`, since `IRIS-NG-v2.14.2`; before, the
main worker consumed every queue. `task_routes` sends only `run_ai_job` to `ai_queue`. A
task routed to a queue of its own runs nowhere until a worker consumes that queue, and
nothing reports it - it waits in RabbitMQ. After any routing change:

```bash
docker exec iriswebapp_worker celery -A app.celery inspect active_queues
```

### Seed catalogs need slug-keyed upserts, not `create_safe`

`create_safe` matches on ALL kwargs; a name or description edit creates a duplicate.
Slug/key-keyed upsert:

```python
existing = db.session.query(Skill).filter_by(slug=slug).first()
if not existing:
    db.session.add(Skill(slug=slug, ...))
```

The lookup tables `post_init.py` seeds at every start (severities, alert and resolution
statuses, task statuses, evidence and IOC types, case states, classifications) did exactly
this until `IRIS-NG-v2.9.0`: a description an administrator had edited re-seeded the value
at the next restart, or failed on a unique name. They are keyed on the name now
(`get_by_value_or_create`).

### Removing an object that has links is a merge in disguise

Deleting an IOC (or any object other rows point at) without moving its links first
silently orphans timeline events, asset links and note provenance — nothing errors, the
references just vanish. The IOC dedup code (`datamgmt/case/case_iocs_db.py::transfer_ioc_links`)
is the pattern: move every link kind onto the survivor, idempotently per kind, using raw
SQL with `ON CONFLICT DO NOTHING` for association tables that have no ORM row class, and
report the counts. Only then delete. One definition of "the same indicator" lives in
`iris_engine/utils/ioc_normalise.py`, a pure module with no app import, because datamgmt
(the ingestion guard), business (the scanner) and the AI layer (the validator) all need it
and datamgmt cannot import business.

### Deleting IOC, asset and comment rows: `app/datamgmt/object_cleanup.py`

Several tables name an IOC, an asset or a comment through a foreign key that does not cascade - the six comment link
tables, `ioc_asset_link`, `case_events_ioc` / `case_events_assets`, `alert_similarity`, `misp_attribute_link` and the
legacy `ioc_link` - so a bulk delete of the row fails on them. Since `IRIS-NG-v2.44.0`, `delete_ioc_rows()`,
`delete_asset_rows()` and `delete_comments()` delete those rows first, then the rows asked for, inside the caller's
transaction: they never commit. `unheld_ioc_ids()` / `unheld_asset_ids()` pick, among given ids, the rows no case and
no alert holds, and `comment_ids_of_case()` the comments written in a case, by `comment_case_id` and by the links to its
objects (a comment may carry no case id). `delete_case()` and `delete_alerts()` are one transaction each - a helper that
commits on the way turns a later failure into a half-deleted case - and `delete_case()` removes datastore files from
the disk only after its commit. An `exists()` that names the deleted table a second time through `aliased()` is not
correlated with the row being deleted: up to 2.43.3 that kept every asset of a case once any alert held an asset.

### Seed rows inside the caller's transaction

A helper that seeds rows on creation (default war-room teams, ICS forms) should only add
to the session and let the caller commit — a room and its defaults then commit together,
and a failure leaves neither behind. Helpers in `datamgmt` that also bump case state read
`current_user`; a suite seeding fixtures outside a request uses `db.session.add` directly.

### `User.user` is the login field — there is no `User.user_login`

The `User` ORM model stores the login name in `.user`, not `.user_login`. Using
`.user_login` raises `AttributeError` at runtime (gunicorn unhandled exception → HTTP 500
before the endpoint's own error handler runs).

| Field | Meaning |
|---|---|
| `User.user` | Login name (the value used to sign in) |
| `User.name` | Display name |

This has caused two separate HTTP 500 regressions (`enqueue_ai_job` and
`suggest_analysts_for_case`). Any code that builds user-display strings from a
`User` ORM object must use `u.user` for login and `u.name` for display name.

### The `user_id` column does not mean the same thing on every object

Every case object has a `user_id`, and it is tempting to read one and assume the rest
match. They did not.

| Model | What `user_id` means |
|---|---|
| `CasesEvent` | Creator — the edit path never reassigns it |
| `CaseAssets` | Creator — assigned only in `create_asset()` |
| `Ioc` | Creator — but only from `IRIS-NG-v1.4.0`; before it, the last editor |

`iocs_update()` used to overwrite it with `current_user.id` on every save, which
contradicted its own meaning — the IOC list sorts that column as `opened_by`. It no
longer does, but rows written earlier still hold whoever last edited them, so **code that
needs an IOC's creator must not read this column**; use
`case_iocs_db.get_ioc_creator()`, which resolves an actual creation record.

Before surfacing a `user_id` as "added by" on any object, verify which it is by creating
the object as one user, editing it as another, and checking whether the column moved.
Reading the code is not enough — the write can be several layers away, and the two
conventions look identical in the database.

### A case can be closed two ways — guard both

`close_case()` has exactly two callers, and they are reached from two different controls
on the same modal:

| Route | Caller |
|---|---|
| The **Close case** button | `manage_cases_routes.py::api_case_close` |
| **State → Closed**, then Save | `business/cases.py::cases_update` |

Anything gating or reacting to a case being closed has to cover both, or the State
dropdown is a silent bypass of whatever the button enforces.

Two details worth copying if you add another such gate:

- `cases_update` only closes on a **transition** (`previous_case_state != case.state_id`).
  A gate that ignores that will also block ordinary edits to already-closed cases.
- `cases_update` applies the submitted fields **before** it evaluates the state change, so
  a single save can legitimately set a field *and* close on the strength of it. Check the
  incoming value, not the stored one, on that path.

### `track_activity()` capitalizes the message, which lowercases the rest

`track_activity()` stores `message.capitalize()`. That does two things worth knowing
before you query `user_activity`:

- The first character is uppercased, so `added ioc "..."` is stored as `Added ioc "..."`.
  A case-sensitive `LIKE 'added ioc %'` returns **zero rows** and reads as "no such
  activity was ever recorded".
- `str.capitalize()` also **lowercases everything after** the first character, so any
  value interpolated into the message is case-folded in the log. Compare
  case-insensitively.

Activity rows also store the values as they were *at the time*, so matching an object
against its own activity row fails once that value has been edited. Treat that as
unresolved rather than guessing at a near match.

### Module config schemas are frozen at first registration

IRIS caches a module's configuration schema in `iris_module.module_config` when the module
is first registered. `register_module()` returns early with *"Module already exists in
Iris"* on every later boot and never touches it again.

So **adding a parameter to a module's `module_configuration` has no effect on an existing
install**: it never appears in the admin form. Worse, `is_mod_configured()` reads
`config['mandatory']` unguarded, so any incomplete entry raises `KeyError` → HTTP 500 on
`/manage/modules/list` → an opaque *"DataTables warning … Ajax error"* alert with no clue
as to the cause.

`reconcile_module_configurations()` in `post_init.py` now runs on every boot for all
registered modules and fixes the drift: parameters declared in code but missing from the DB
are added with their default, removed ones are dropped, metadata is refreshed, and **the
admin-set `value` is always preserved**. It runs even when `prevent_post_mod_repush` is set,
since it only refreshes already-registered modules and never re-adds a deleted one.

You therefore do not need to do anything special when adding a config parameter — but if
you ever hand-edit `module_config` in the database, write a **complete** entry
(`param_name`, `param_human_name`, `type`, `default`, `mandatory`, `section`), not just
`param_name` + `value`.

### MISP analyst-data API returns a misleading 403

Two shapes MISP does not document clearly, both established against a live 2.5.34 instance.
Each returns `403 "Could not add analyst_data"`, which reads like a permissions failure and
is not:

- **The body must be wrapped**: `POST analyst_data/add/Note` requires `{"Note": {...}}`. A
  flat body is rejected.
- **`distribution` must be 0–3.** Unlike attributes and event reports, analyst data rejects
  `5` ("inherit event"), so notes cannot mirror their event and the level has to be resolved
  by the caller.

Prose belongs in an **Event Report** (`eventReports/add/<event_id>`), which renders Markdown,
rather than in a `type=comment` attribute.

### `response_api_error()` cannot set a status code

Its signature is `response_api_error(message, data=None)` and it **always** returns HTTP
400. The second positional argument is `data`, not a status — so

```python
return response_api_error("Backend unavailable", 503)   # emits 400 with data: 503
```

Several existing calls in the correlation blueprint do exactly this. When you need a
status other than 400, build the body via `response()` directly, keeping the same shape:

```python
from app.blueprints.responses import response

return response(409, data={'message': '...', 'data': {'reason': 'manual_edit_present'}})
```

### A number too large for its column is a 404: let it through a catch-all

PostgreSQL refuses a value past its column - over 2,147,483,647 for an integer, over 9,223,372,036,854,775,807
for a bigint - with SQLSTATE `22003` (numeric_value_out_of_range), which psycopg 3 raises as a `DataError`. An id
in a URL is such a value as soon as a client sends one: `<int:...>` accepts any number of digits. Since
`IRIS-NG-v2.43.2` `@app.errorhandler(DataError)` in `app/blueprints/responses.py` rolls the session back and answers
it as a missing object - an empty `404` under `/api/v2/`, `response_error("Resource not found", status=404)` for a
view under `app.blueprints.rest.`, the 404 page otherwise - and raises any other `DataError` again (a `500`). A code
path that catches every exception never lets it reach the handler, and one that answers `str(e)` sends the
database's message, statement included, to the caller. Let the refusal through first:

```python
from app.iris_engine.utils.db_errors import is_number_out_of_range

    except Exception as e:
        if is_number_out_of_range(e):
            raise
        ...
```

`db_errors.py` imports only SQLAlchemy, so the business layer uses it too (`business/notes.py`). A lookup that
returns `None` for an id that names nothing is checked before use and answered with the reply the object's other
routes give: eight `GET` routes answered `500` there before 2.43.2.

### Celery stores task results as JSON

Since `IRIS-NG-v2.18.0` (celery 5.7) the database result backend encodes each task's result with
`result_serializer`, JSON here, into the `celery_taskmeta` table of the `iris_tasks` database. Before, on
celery 5.6, it stored a pickle whatever `result_serializer` said.

- **A task returns something JSON can encode.** Module hooks, the import pipelines, the AI job runner and the
  update check return an `IIStatus` (`iris_interface.IrisInterfaceStatus`); `make_celery()` registers a kombu
  JSON type for it (`register_iistatus_json()` in `app/iris_engine/tasker/result_backend.py`) in the web
  process and both workers. It keeps the code, the message and the logs, and `data` only when it is plain
  JSON - a module hands back the ORM objects it was given, and nothing reads `data` from a stored result. Any
  other value JSON cannot encode is stored as a failure (`EncodeError`) although the task ran: return plain
  values, or register a type the same way.
- **Never unpickle a task result.** celery 5.7 still unpickles a stored result that starts with the pickle
  marker (`\x80`), in whatever process reads it - the web process, when DIM Tasks opens a task's details - so
  write access to the results database would mean code running there. `result_backend` names
  `IrisDatabaseBackend` (`app.iris_engine.tasker.result_backend:IrisDatabaseBackend+postgresql://...`; celery
  reads the class from the part before the first `+`), celery's database backend without that fallback: such
  a row, or bytes that do not decode, reads as `StoredResultNotRead`, and the details say so. Read task
  results through celery's `AsyncResult`, as the task-info modal does, never with `pickle.loads()`.
- **Do not reason about that column from `result_serializer` alone.** On celery 5.6 the setting did not
  apply to the database backend, and a comment in `dim_tasks_routes.py` that concluded from it that results
  "are never pickles" shipped a defect: every row of the DIM Tasks list rendered its raw result blob as its
  state, so every task showed the failure icon. The list stays at task level and never decodes a result.

**Checking whether a pickle sink survives needs a parser, not a grep.** `grep -c pickle` on
`dim_tasks_routes.py` counts comments explaining why not to reintroduce one, and a
pattern like `^\s*.*pickle\.loads\(` matches those comments too — `.*` swallows the `#`.
Count `ast.Import` and `ast.Call` nodes instead.

### v2 API response shape has no wrapper

`/api/v2/` returns the payload directly — no `{status, message, data}` envelope.
Reading `resp.data` on a v2 response returns `undefined`.

### Scope reads by ACL; gate *sharing* at the egress point

Access control and handling classification answer different questions, and putting one in
the other's place fails in both directions at once.

Cross-case correlation is the worked example. It used to filter its queries to TLP:GREEN
and TLP:CLEAR. Every one of those queries was *already* scoped to
`_accessible_case_ids(user_id)`, so the TLP filter only ever hid data from analysts
entitled to it — while doing nothing about redistribution, which is the thing TLP is for.
And because the IOC modal defaults new indicators to AMBER, the filter's practical effect
was to exclude most of them.

The rule:

- **Reads** — scope by what the caller has been granted. Nothing else.
- **Egress** (export, publish, push, webhook, report) — filter by classification
  **explicitly at that boundary**, not by inheriting a restriction from whatever query
  supplied the data. Inherited restrictions are invisible and silently widen when the
  supplying query changes.
- **Say what you withheld.** A partial export that looks complete is worse than a refusal.
  Use a response field where there is a body, a header where there is not.
- **Most restrictive wins** when the same object carries different labels in different
  contexts, and treat *unset* as not cleared — a field with no column default is written
  `NULL` by every API client that omits it.

### Every auto schema derives from `IrisAutoSchema`

Since `IRIS-NG-v2.17.0` the auto schemas in `app/schema/marshables.py` derive from `IrisAutoSchema`
(`app/schema/schema_base.py`), never from `ma.SQLAlchemyAutoSchema` directly. The base keeps flask-marshmallow's
placeholder session: from 1.5.0 flask-marshmallow gives auto schemas the database session, and a `load_instance`
schema given a body that names an existing row's primary key then loads that row, and the load overwrites it - a
create carrying `ioc_id` would move an IOC of another case into the caller's. With the placeholder such a load
fails before any row is read; code that updates a row passes it as `instance=`. The base also maps `bool` and
`datetime` columns to `IrisBoolean` / `IrisDateTime`, which write their values as marshmallow 3 did (marshmallow 4
passes a non-boolean value through a Boolean field and raises on a date in a DateTime field); a field declared by
hand names them. marshmallow 4 refuses a keyword argument a field does not know, where marshmallow 3 kept it as
metadata - extra information goes in `metadata={...}`.

### Marshmallow Integer fields reject empty strings

`fields.Integer(allow_none=True)` accepts `None` and valid integers but raises
`ValidationError` on `""`. Jinja renders nullable integer fields as `value="{{ x or '' }}"`
(empty string when `None`), and `serializeObject()` serializes those as `""`.

Convert empty strings to `null` in the JS before `JSON.stringify`:

```js
['retention_months', 'capacity_planning_window_months', 'some_other_int'].forEach(function(k) {
    if (data_sent[k] === '') { data_sent[k] = null; }
});
post_request_api('/manage/settings/update', JSON.stringify(data_sent), true);
```

This pattern applies to any settings form that has optional numeric fields rendered via
`value="{{ settings.x or '' }}"` in the template.

### Jinja guard for shared add/edit modals

Modals shared between `add` (`user=None`) and `edit` (`user=<dict>`) paths:
`{% if user and user.some_field is not none %}` — not just `{% if user.some_field ... %}`.
`x.attr is not none` still evaluates `x.attr` and raises `UndefinedError` when `x` is None.

### A green `docker build` does not validate a dependency bump

`setuptools >= 81` removed `pkg_resources`. Up to `IRIS-NG-v2.14.0` two dependencies
(docxcompose 1.1.2 and graphene-sqlalchemy 3.0.0rc1) still imported it at module load and a
build-time patch rewrote those imports; their current versions no longer need it, and since
`IRIS-NG-v2.14.1` the patch is gone. The trap stays: **`pip install` succeeds and even `import setuptools`
succeeds**, because `pkg_resources` is a separate module, so a dependency that imports it
again fails only when the app boots - gunicorn crash-loops with `ModuleNotFoundError: No module
named 'pkg_resources'`.

**Acceptance bar for a Python dependency bump** — "the image builds" is not enough:

1. `app`, `worker` and `ai_worker` all boot **healthy**
2. Generate a `.docx` report (the report stack)
3. Query `/graphql` and compare the printed schema (graphene, graphene-sqlalchemy,
   graphql-core)

Mentions of `pkg_resources` inside module docstrings (`click_plugins`), guarded fallbacks
(`babel`) and test apps (`werkzeug`) are not on the application path.

### `/graphql` answers from IRIS's own view

`app/blueprints/graphql/graphql_view.py` serves the endpoint over graphql-core (since
`IRIS-NG-v2.14.1`; graphql-server is not installed). What it answers is part of the API and
is what clients have always received: `400` with `errors` only for a parse, validation or
operation error, `200` with `data` and `errors` for an error on a field, a JSON
`{"errors": [...]}` body for a request it cannot run (no query, invalid JSON, a batch), JSON,
`application/graphql` and form bodies, a parameter missing from the body taken from the query
string, and `?pretty`. Change any of it only as an API change. Authentication and CSRF stay
in `graphql_route._check_authentication_wrapper`.

`app/blueprints/graphql/scalar_filters.py` keeps the input type of the `cases` date filter
named `DefaultDateTimeScalarFilter`: graphene-sqlalchemy 3.0.0rc2 registers its own
`DateTimeFilter` for DateTime columns, which would rename it and add operators.
`register_scalar_filters()` runs before any `SQLAlchemyObjectType` is defined, because the
object types look their column filters up when they are built. After a graphene,
graphene-sqlalchemy or graphql-core bump, the printed schema should not change.

### A control a tutorial points at keeps its name

The [built-in tutorials](Tutorials#names-to-point-at) (`source/app/resources/tutorials/*.json`) reach the
page through `data-tour` names and element ids: `case-quick-add`, `#case_name`, `#ioc_value`… Rename
one and the step's outline vanishes, an element step never completes and a Fill button finds nothing -
no error anywhere. Grep `resources/tutorials/` before renaming a control, and add a `data-tour` name to a
control a tutorial needs rather than relying on a class. A step that waits on a request names the path
the page sends (without its query): moving a form to another route breaks it the same way.

---

### A system prompt is read through `prompt_store.load_prompt`, never from its file

Since `IRIS-NG-v2.40.0` every AI surface gets its system prompt from
`iris_engine/ai/prompt_store.py::load_prompt('<key>')`: the customization saved in Settings -> AI prompts (the
`ai_prompt` table), else the shipped `resources/ai_prompts/<key>.md`. A surface that reads the file itself silently
ignores the administrator's text. Each key, its feature and the reply keys its parser reads are listed once in
`iris_engine/ai/prompt_registry.py` (`FEATURES`, `PROMPTS`, `REPLY_TOKENS`); the per-feature backend table, the AI
Prompts page and the suite read that list. Stamp what a prompt produces with
`prompt_stamp(<PROMPT_ID>, system_prompt, '<key>')`, from the text actually sent, and keep that text in the cache key
so a changed prompt is a cache miss. `load_prompt` reads on a connection of its own: it never flushes the caller's
session, and it works in a worker or in a thread.

## Adding new features

### New Alembic migration

```bash
docker exec iriswebapp_app alembic -c /iriswebapp/app/alembic.ini revision \
  --autogenerate -m "add_my_feature"
```

Review the generated file — autogenerate doesn't catch everything. Always define
CHECK + UNIQUE constraints on the model's `__table_args__` (not just the migration).

### New `/api/v2/` blueprint

1. Create `source/app/blueprints/rest/v2/<name>/__init__.py`
2. Register the blueprint in `source/app/__init__.py`
3. Follow the three-layer rule: blueprint → business → datamgmt
4. Return data directly (no `response_success()` wrapper)
5. Require CSRF on `POST/PUT/DELETE`
6. Check access control with the existing `ac_api_requires()` decorator
7. A route that takes files or a whole import: add its rule to `UPLOAD_RULES` in
   `blueprints/request_limits.py` (see
   [above](#a-route-that-takes-files-or-a-whole-import-belongs-in-upload_rules))

### New AI orchestrator

See [AI Features → Adding a new AI orchestrator](AI-Features#adding-a-new-ai-orchestrator).

### New working-timeline ingest source

See [Dual Timeline → Adding a new ingest source](Dual-Timeline#adding-a-new-ingest-source).

### Help icons

Definitions live in `source/app/resources/help_glossary/<area>.json` — `{"group", "order",
"terms": {"area.term": {...}}}`, one file per area. A term has a `title` (up to 80
characters) and a plain-text `text` (up to 700; a blank line starts a paragraph), and
optionally `items` (`[{"name", "text"}]`, for values fixed in code), `values` (a lookup
table whose stored descriptions explain the chosen value: `severity`, `alert_status`,
`alert_resolution`, `case_state`, `case_classification`, `ioc_type`, `asset_type`,
`evidence_type`, `task_status`), `wiki` (`Page` or `Page#anchor`), `guest` (also shown on
the guest portal), `aka` (more words for the Glossary search) and `page_only` (Glossary
only, no icon). `business/help_glossary.py` validates every term at start-up and leaves
out, with a warning in the log, any term that breaks a rule.

Place an icon with `{{ help_tip('area.term') }}` in a template — `target='#field_id'`
names the field whose chosen value a `values` term describes, `cls=` adds classes (move a
label's spacing class onto the icon) — or `IrisHelp.icon('area.term', {target, cls})` /
`IrisHelp.el(...)` in JavaScript (`ui/public/assets/js/iris/help_tips.js`, loaded in the
`<head>` of every layout; both return nothing while the icons are off). Both emit the same
markup. Call `IrisHelp.icon` with the key written out, not through a helper of the page's own, so a search
of the tree for a key finds every place its icon is drawn (the workflows page since `IRIS-NG-v2.51.2`). Put the icon **after** a label, never inside it — a button inside a `<label>` is
invalid HTML and becomes part of the field's accessible name — and never inside a link or
a button; inside a table header or a heading is fine. The button holds no text (the
stylesheet draws the "i"), so DataTables exports and column pickers read headers unchanged.

A tip builds its links only from the glossary script (`wiki_base` and each term's `key` and
`wiki`) and the page's configuration (`glossary_url`), never from the icon's attributes or
other text on the page, and `safeHref()` writes a link only for an `http(s)` URL or a
same-site path (since `IRIS-NG-v2.9.1`; code scanning `js/xss-through-dom`). Keep to that
when the popover gains a link.

### New M2M relationship (inverse-chip pattern)

The inverse-chip pattern (violet pill chips in modal B linking back to modal A) is
established across IOC↔Note and Asset↔Evidence. Chip styling:
- Background: `rgba(139, 92, 246, 0.12)`
- Border: `rgba(139, 92, 246, 0.35)`
- Text: `#d4c4ff`
- Deep-link: `?shared=<id>` auto-opens the linked modal

---

## Three rules that have each cost a debugging session

### Filter a nullable boolean with `.isnot(False)`, never `== True` or `!= False`

Columns added after rows already existed are nullable, and those older rows carry `NULL`.
Both obvious predicates silently drop them:

```python
.filter(Model.flag == True)      # drops NULL rows
.filter(Model.flag != False)     # ALSO drops them: in SQL, NULL != False is NULL
.filter(Model.flag.isnot(False)) # correct — NULL counts as "not false"
```

The failure is invisible: no error, just fewer rows than expected, and only on data old
enough to predate the column. `cases_events.event_in_summary` is the worked example.

### A failed AI call must not be persisted as a cached artifact

If an orchestrator catches a backend error and stores the message as the artifact's
content, three things follow. It **outlives the outage** — reads take the newest artifact,
so it is served until a human regenerates it. It **reaches third parties**, because
cluster narratives become the campaign name and description in the STIX export and the
MISP push. And it **reads as a live failure**, so the next person debugs a healthy
backend.

Raise on an auth, transport or parse failure and let the endpoint return an error the UI
renders as transient. Only persist output that parsed into the shape you expected.

### An `!important` stylesheet rule beats a normal inline `style` attribute

Inline styles outrank any selector on *specificity*, but importance is sorted **first** —
so an `!important` author rule wins over a normal inline declaration regardless of origin.
`dark-theme.css` carries `border: ... !important` on `.timeline-panel`, which silently
overrode the per-event colour the renderer emitted inline. If a value written inline does
not appear, look for an `!important` on that property before touching the renderer.

Second trap in the same bug: fixing the cascade may not fix the symptom. The colour was
also drawn as `2px groove`, and `groove` renders its edge in a *darkened* shade — invisible
against a near-black card. When something does not appear, confirm it would be visible
*if* it applied.

### A `z-index` on the topbar caps every dropdown inside it

`.main-header` is `position: fixed` with `z-index: 1001`. A positioned element with a
non-auto `z-index` **creates a stacking context**, so every descendant paints within it —
an open dropdown inside the topbar competes with the rest of the page at 1001, whatever
`z-index` the dropdown itself is given. Raising the panel cannot rescue it.

Any page-level element above 1001 therefore covers the top of any open topbar dropdown.
The Timeline page's filter bar sat at `1030` and hid the top ~40px of the notification
panel — its entire header strip, *Mark as read* button included — on that page only. It
affected every topbar dropdown there, not just the bell. The bar only ever needed to clear
the AI panel (910) and the working-timeline panel (920), so it now sits at 1000.

Two things this cost, worth avoiding next time:

- **Rule:** when adding a `z-index` to anything on a case page, keep it **below 1001**, or
  the topbar's dropdowns lose to it. The value should be justified by what it must clear,
  not copied from Bootstrap's `$zindex-fixed`.
- **Diagnosis:** the markup was correct, the stylesheet contained nothing that hid it, and
  the endpoints all worked — a served-HTML check confirmed the element was present, which
  ruled out everything *except* paint order. When an element is provably in the DOM and
  provably unstyled-away, the remaining explanation is that something is painting over it.

---

## GitHub Actions

Every workflow file needs an explicit `permissions:` block immediately after `on:`:

```yaml
permissions:
  contents: read
```

Add job-level `permissions:` for any job needing additional scope — don't promote to
workflow level.

Use the Node 24 majors of the actions (`actions/upload-artifact@v7`,
`actions/download-artifact@v7`) and a fixed runner label (`ubuntu-24.04`): GitHub removed
Node 20 from its runners on 2026-09-23, and `ubuntu-latest` moves to each new Ubuntu on
GitHub's schedule. download-artifact 8 waits for the switched-off test jobs (see
[Dependency Policy](Dependency-Policy#actionsdownload-artifact)).

---

## Security patterns

See [Security](Security) for the deployment-facing view — what is hardened by default,
what to change before exposing an instance, and the review history.

| Rule | File |
|---|---|
| Path injection: use allowlist dict, not f-string | `is_safe_url` |
| Tag search: `POST /tags/index` not `GET /tags/search/<term>` | `misp_sync_client.py` |
| Never log `secret[:N]` — log length instead | `seed_2025_test_case.py` |
| Strip config sub-keys from printed output | `iris_misp_sync_dev.py` |
| Open-redirect: allowlist paths starting with `/`, no scheme, no netloc, no `//` | `is_safe_url` |
| Render analyst Markdown through `render_markdown_safe`, never bare `mistletoe` | `safe_markdown.py` |
| A Markdown renderer override escapes every attribute it writes (an image's `src` was written raw until 2.37.1) | `safe_markdown.py` |
| A standard-library TLS client passes `ssl.create_default_context()` (the IMAP poller passed none until 2.37.2) | `mail_client.py`, `mail_sender.py` |
| A `.docx` report prints case values through `IrisDocxGenerator`'s `finalize`; a value is never rendered as a template | `report_render.py` |
| The report engine is `source/docx_generator/`; it, python-docx and docxtpl move only with a part-for-part comparison of rendered reports | `requirements.txt` |
| A report image comes only from the report's own case's datastore | `ImageHandler.py` |
| A .docx report's Markdown renderer writes every text through the one escaped `make_run` | `DocxRenderer.py`, `docx_adapter.py` |
| A mistletoe renderer adds no token types (`process_html_tokens=False`, or a `BaseRenderer`): every renderer in the process shares them | `safe_markdown.py` |
| Every nginx `add_header` ends with `always` | `nginx.conf`, `nginx-newui.conf` |
| Use `validate_on_submit()` — never hand-roll `is_submitted()` + `validate()` | `login_routes.py` |
| Check sign-in before anything reads the request body | `access_controls.py` |
| A route that takes files or a whole import is listed in `UPLOAD_RULES` | `request_limits.py` |
| An auto-generated schema excludes every secret column, for dumps and loads | `marshables.py` |
| A settings secret is `load_only` with a `*_set` flag, and an update keeps it on a blank value | `marshables.py`, `manage_server_settings_routes.py` |
| Text that leaves the instance passes the MISP cluster module's redaction (`_outbound_redactor()`); indicator values never | `rest/v2/correlation/__init__.py` |
| Every path that makes a case calls `apply_creation_tags(case)` once it is saved (sector tags, the CERT-XLM tag, the missing-sector warning) | `business/cases.py`, `alerts_routes.py`, `rest/v2/alert_clusters/__init__.py` |
| A route changing several rows checks every input and every row before its first write; a status that names an object is set once that object exists | `alerts_routes.py` |
| The timeline page refreshes what depends on its events from a request's success callback (`tl_data_changed()`), never by wrapping the function that starts the request | `case.timeline.js` |
| pyotp: pass `provisioning_uri(name=...)`; `TOTP(secret)` refuses a secret under 80 bits (112 before `IRIS-NG-v2.44.4`) | `login_routes.py`, `mfa_attempts.py` |
| OIDC: name the ID token's issuer and audience in `claims_options`; Authlib's default checks the audience through `azp` only | `oidc_handler.py` |
| A `proxy_set_header` in an nginx `location` drops every inherited one - restate `Host`, `X-Real-IP`, `X-Forwarded-For` | `nginx.conf` |
| A WSGI middleware the socket.io layer must see (ProxyFix) wraps `app.wsgi_app` after `SocketIO(app)`, which installs its own there | `app/__init__.py` |

### `add_header` without `always` is invisible on error responses

nginx applies `add_header` only to `200/201/204/301/302/303/304/307/308` **unless** the
directive ends with `always`. A security header without it is simply absent from every
error page — the Flask 404 in particular, which is how an external scan found `/robots.txt`
frameable while every other URL looked clean.

```nginx
add_header X-Frame-Options DENY always;
```

**There are two nginx conf files and both are live** — `nginx.conf` and `nginx-newui.conf`.
Editing one is half a fix.

### OIDC: IRIS names the ID token's issuer and audience

Sign-in goes through Authlib's Flask client (`iris_engine/access_control/oidc_handler.py`, since
`IRIS-NG-v2.27.0`), registered as `iris_oidc` - Authlib reads `<NAME>_*` keys from the Flask
config, and IRIS's own `OIDC_*` settings must not be picked up that way. `authorize_access_token()`
checks the ID token's signature, expiry and nonce, but by default names only the issuer: the
audience is then checked through `azp` alone, and a token issued to another client whose `azp`
names ours passes. `oidc_id_token_checks()` passes `iss` and `aud` explicitly; keep it on every
call. The token is checked only when the stored state carries a nonce, so code reads the claims
from `token['userinfo']` and refuses a reply without it, never from a second userinfo request.
Discovery is read through `oidc_metadata()`, which raises until the document answers and names
`OIDC_ISSUER_URL`; Authlib caches it only once it has been read. A refusal flashes its message and
redirects to `/login`, and with the local fallback off `/login` redirects to the provider - a
redirect into a page that can redirect again loops (`IRIS-NG-v2.27.0`). So a refusal and a local
logout mark the session (`show_sign_in_once()`), and `/login` takes the marker
(`take_show_sign_in_once()`) and shows the page this once (since `IRIS-NG-v2.27.1`); a new
refusal path goes through `_oidc_refused()`.

### A `proxy_set_header` in a `location` drops the inherited ones

nginx inherits `proxy_set_header` from the enclosing level only into a block that sets none
itself. `location /` gained the guest-portal marker and two forwarding headers in
`IRIS-NG-v2.4.0`, and from then until `v2.26.1` every request reached the app with
`Host: app:8000` and nginx's address as the client's - OIDC's redirect URI included. A block
that sets one header restates `Host`, `X-Real-IP` and `X-Forwarded-For`; a nested `location`
that sets none inherits its parent's. `nginx-newui.conf`'s `/api/v2/` block restates them too
since `IRIS-NG-v2.27.1`, and its nested blocks set none.

### ProxyFix goes outside the socket.io middleware

`SocketIO(app)` replaces `app.wsgi_app` with Flask-SocketIO's middleware, which answers `/socket.io/` itself and
hands every other request to the app it wrapped. A middleware applied to `app.wsgi_app` before that line ends up
inside it, and engine.io never sees what it changes. Until `IRIS-NG-v2.53.1` `ProxyFix` sat there, so engine.io
judged the browser's `Origin` against the plain http between nginx and the app; it worked only while engine.io read
`X-Forwarded-Proto` by itself, which python-engineio 4.16.0 stopped doing - behind every https proxy the socket.io
connection was refused. `ProxyFix(app.wsgi_app, x_for=1, x_proto=1)` is applied after `SocketIO(app)` since 2.53.1,
so ordinary requests and the socket.io layer both see the proxy's scheme and the client's address. Leave
`cors_allowed_origins` at `None` unless `IRIS_CORS_ALLOWED_ORIGINS` names origins: engine.io then accepts the
request's own origin only. python-engineio is pinned since `IRIS-NG-v2.53.2` (4.16.0): that check reads
`X-Forwarded-Proto` and `X-Forwarded-Host` only with `cors_trust_forwarded_headers=True`, which IRIS does not set -
the scheme comes from `ProxyFix`, the host from the `Host` header nginx passes on (`proxy_set_header Host
$http_host`). Setting it would accept again any origin a request names in `X-Forwarded-Host`, as 4.15.3 did.

### Never hand-roll `is_submitted()` + `validate()`

```python
if not form.is_submitted() and not form.validate():   # WRONG — validate() never runs
if not form.validate_on_submit():                     # right
```

`validate_on_submit()` **is** `is_submitted() and validate()`. On a POST `is_submitted()`
is `True`, so the hand-rolled `and` above short-circuits and validation — including the
CSRF check — never executes. This shipped on the login form: a POST with a valid token and
one with no token produced byte-identical responses.

The reason it survived so long is that it **fails open**. A permissive guard behaves
exactly like a working one until someone tests the negative case, so test that a request
*missing* the token is rejected, not just that a valid one is accepted.

### Check sign-in before anything reads the request body

The CSRF check parses the body (a form or JSON) whenever a POST carries a session cookie,
and `ac_requires_case_identifier` reads a JSON body to find its `cid` when the query has
none. Both used to run before sign-in, so a caller without an account could make the server
parse whatever it sent. Since `IRIS-NG-v2.15.5` `ac_api_requires`, `ac_room_api_requires`
and `ac_requires_case_identifier` check sign-in first. Read a guard at the **route**: the
outer decorator runs first, and on most legacy case routes that is
`ac_requires_case_identifier`, not `ac_api_requires`. A new decorator that reads the body
checks sign-in before it.

### A case the request names must exist

`ac_requires_case_identifier` takes the case from `?cid=`, else from a JSON body's `cid`, else from the session's
current case. An administrator's access check passes for any id, so up to `IRIS-NG-v2.43.2` an administrator's
request naming a deleted case was answered from the default case - and a write landed there. Since
`IRIS-NG-v2.43.3` a case the request itself names that does not exist answers `404` *Invalid case ID*
(`_case_named_by_request()` in `app/blueprints/access_controls.py`); only the session's current case, which can name
a case deleted since, still falls back to the user's default case. A route behind the decorator gets this as it is;
code that takes a case id another way checks that the case exists before any access check, which passes for an
administrator whatever the id.

### A route that takes files or a whole import belongs in `UPLOAD_RULES`

`MAX_CONTENT_LENGTH` (32 MB, `IRIS_MAX_REQUEST_MB`) caps every body. The routes that take
files or whole imports lift it for their own request from a `before_request` hook in
`blueprints/request_limits.py`, which runs before any view decorator reads the body. A new
upload route adds its rule to `UPLOAD_RULES`, written exactly as `url_map` shows it
(`/api/v2/war-rooms/<int:room_id>/files`); without it, uploads over 32 MB get `413`. A CSV
import sent as JSON counts as an upload.

### An auto-generated schema sends every column it is not told to leave out

`ma.SQLAlchemyAutoSchema` builds a field for every model column, and an `exclude` list is the
only thing that keeps one out - of the dump and of the load alike. A column added to a model
later lands in every reply, and every partial load, unless it is added to the lists. Until
`IRIS-NG-v2.16.0` the three user schemas returned `mfa_secrets` and `webauthn_credentials` this
way (and an update loaded them), and `user_password` - an `auto_field` without
`load_only=True` - returned the bcrypt hash. When you add a sensitive column, exclude it from
every schema of its model, and test by planting a marker value and reading the reply's keys,
aliases included.

### A schema that includes relationships creates what a nested object names

`AlertSchema` sets `include_relationships = True`, so every relationship of `Alert` is a field a request can fill,
and a nested object is loaded as a new instance. Until `IRIS-NG-v2.16.9` an alert update or create carrying
`customer: {...}` created a customer (and the alert moved into it), `severity` / `status` created lookup rows, and
`iocs` / `assets` created IOCs and assets. `business/alerts_ingest.py` keeps `ALERT_RELATIONSHIPS` - derived from the
model's mapper, so a relationship added later is covered - and `nested_alert_fields(data)`; the create and both update
routes refuse those keys before the load. A body that can change a tenant column (`alert_customer_id`) gets the new
value checked as well: the customer exists first, then `user_has_client_access()`, which answers True for an id that
does not exist.

### A filter built from a request reaches only what the reply shows

`custom_conditions` (`datamgmt/alerts/alerts_db.py`) joins the relationship a field path names and filters on its
columns, so every condition is a yes / no question about the joined row. Since `IRIS-NG-v2.16.9` a join to `cases`
also limits the cases to the caller's effective access (`UserCaseEffectiveAccess`, deny-all excluded), and `owner.*`
takes only `OWNER_CONDITION_FIELDS` (`id`, `user`, `name`, `email` - what `AlertSchema` dumps of the owner). A list of
fields to refuse misses every column added later: `hourly_rate` and the MFA counters were not on
`RESTRICTED_USER_FIELDS`. `build_condition()` compares `like` as text: PostgreSQL has no `ILIKE` for
an integer, a date or JSON, so such a column is cast first (`cast(column, Text)`, since
`IRIS-NG-v2.43.2`); the other operators keep the column's type.

### A yes / no in a reply is a read

An answer derived from rows the caller cannot read tells them about those rows. Until `IRIS-NG-v2.16.10` the
war-room Scope's staging push answered `removed` - true once every target case held the object - over every
target case, so a responder learned whether a case they cannot open holds an asset or IOC; `push_staged()` now
asks presence only of `room_visible_case_ids()` and keeps a row with any other target. Counts follow the same
rule: the asset-flag `in_use_count` spans every case and goes only to administrators, and a guest's Board card
leaves out what the guest Cases tab leaves out (`_guest_case_rows()`).

### A soft-deleted row is filtered in every reader

Deleting a war-room message sets `deleted_at` and keeps the row. Every reader filters
`WarRoomMessage.deleted_at.is_(None)` - the Stream, `list_messages()`, `chat_candidates()` and the decision
promotion, the AI room summary and SitRep payloads - and what the message carried goes with it: a file only
deleted messages name (`carried_only_by_deleted()`) is neither served nor attached again. A stored line that
quotes the message (a pin activity line keeps its first words) is redacted when it is read, not rewritten, and
the search leaves it out. A new reader of the table adds the filter (all since `IRIS-NG-v2.16.10`).

### A same-site path is judged after the browser resolves it

A test on a value's first characters (`/`, then not `/` or `\`) passes `/`, a tab, `/host`: the URL parser
drops tabs and line breaks, so the browser opens `//host`, another site. Since `IRIS-NG-v2.16.10` the help tips'
`safeHref()`, the tutorial runner's `goToHref()` and the Case Objects page's `iris_co_same_site_path()` build
`new URL(value, document.baseURI)`, require `http:` or `https:` and compare its origin with the base's. Use
`document.baseURI`, not `location.origin`: a served page saved to disk for a headless probe has a `null` origin
and a `<base href>` naming the server.

### Only put variables nginx templates in the envsubst allowlist

`docker/nginx/entrypoint.sh` lists the variables `envsubst` may substitute. Both directions
of getting that list wrong have bitten:

- **Missing** a variable nginx needs → the literal `${VAR}` is emitted into the output. For
  `ANALYTICS_ORIGIN` inside the CSP header, browsers may reject the whole policy, silently
  disabling it while nginx starts cleanly.
- **Adding** one nginx never reads → `CERT_DIR` is consumed by Docker Compose to resolve a
  bind mount. nginx always opens the fixed container path `/www/certs/`, so `CERT_DIR`
  belongs nowhere near the nginx environment. See [TLS Certificates](TLS-Certificates).

---

## Contributing

IRIS-NG is the Community Edition — community-maintained and LGPL-3.0. Contributions are
welcome.

### Branches

| Branch | Role |
|---|---|
| `main` | The active development branch. New work lands here and releases are tagged from it. **Pull requests target `main`.** |
| `upstream-fixes` | Created lazily if upstream DFIR-IRIS ships a bugfix worth cherry-picking |

An older `develop` branch exists in some clones but is **retired** — it has unrelated
history to `main` (no common ancestor) and should not be used as a PR base.

### Quote a regex `location` that contains braces

nginx reads `{` as a block opener. `location ~ ^/([a-z0-9-]{0,62})$ {` fails with
"missing closing parenthesis" and the container crash-loops; write
`location ~ "^/([a-z0-9-]{0,62})$" {`. Test with `nginx -t` inside the container before
relying on the health check.

### A long-running AI route needs `/ai/` in its path

nginx applies its ten-minute `proxy_read_timeout` only to paths matching
`^/api/v2/.+/(ai/|working-timeline/events/[^/]+/explain)`; everything else gets 90 seconds.
A synchronous AI endpoint without that segment answers 504 through the proxy while the model
call keeps running server-side (and persists its result). Name the route with `/ai/` rather
than editing nginx.

### Guests are a principal, not a user

The war-rooms blueprint runs on `ac_room_api_requires`: a user session behaves as before,
and a portal session bound to the URL's room becomes a guest principal in `flask.g`. The
resolver **denies guests unless the route passes `guests=True`**, so a new room route is
closed to guests until someone decides otherwise. Read the acting identity through the
blueprint's `_uid()` / `_gid()` helpers, never `current_user.id`, on any route that admits
guests; guest authorship goes into the `*guest_id` columns beside the user foreign keys.
Case-derived room payloads (timeline, tasks, notes, stream activity, a case note) go
through `room_visible_case_ids(room_id, viewer_id, guest=...)`: a user is bound by their
case ACL, a guest gets every attached case - none when the lead set its case access to `room` (since
`IRIS-NG-v2.39.1`) - and a caller that does not pass `guest` hands a guest nothing. Pass the guest's id
(`guest=_gid() or False`); `True` still resolves the request's guest from `flask.g`. The portal layout hides only what the API
refuses (membership, settings, publish, correlation, exports, AI); everything else the
page renders for a guest exactly as for a responder, with case deep links turned into
text because a guest holds no case session.

### A guest's topics: `guest_topics()` wherever the Stream reads or writes

Since `IRIS-NG-v2.39.1` a guest may read only some topics. `war_room_stream.guest_topics(guest_id)` answers
`None` (every topic: any user, a guest whose scope is `all`) or the set of topic names; `topic_readable(names,
name)` tests one. Every reader of `war_room_message` that a guest reaches filters by it - the stream (messages,
polls, and the activity lines whose `ref_type` is `message` or `topic`), threads, the index, files
(`_file_readable`: a live message of one of its topics carries it, or it is the guest's own upload no message
carries yet), the datastore's Stream folder, the plain message list - and a message by id goes through
`get_message(..., guest_id=)` (404). A message or a poll is posted through `admit_topic()`, which refuses a
topic the guest does not read before the archive check (so a hidden topic's state never shows) and makes a new
topic the guest's own. An email to a guest about a message (a mention, a team mention, a followed thread)
checks the topic first. New code that reads messages for a guest takes the same filter, or it leaks.

### A war-room role is the effective one, from `_resolve`

Since `IRIS-NG-v2.39.0` the war-rooms blueprint's `_resolve(room_id, min_role, guests)` answers with the role the
caller ACTS with: a member's own role raised by the roles of their teams (`effective_user_role`), a guest's own
role (observer / responder) raised by theirs and capped at responder (`effective_guest_role`), a server
administrator's `lead` in a room they are not in, and `observer` for a non-member holding `war_rooms_read_all`,
who may only GET (`flask.g.room_reads_only`). Pass that role on - to the business layer and to the page's
`my_role` - and never re-read `WarRoomMember.role` for a permission decision: it is the member's own role only.
Last-lead protection, and a tutorial's clean-up of the war room it opened, count own roles. A team that carries a role is a lead's to change
(`_assert_team_change`, `actor_role`): a team change that skips it lets a responder raise themselves.

### A permission of its own: any-of decorators, and two helpers of the same name

`ac_api_requires(*permissions)`, `ac_requires(*permissions)` and `ac_room_api_requires(*permissions)` pass when
the caller holds ANY of them: a feature's permission goes beside `Permissions.server_administrator`, so
administrators keep it. The template's `user_has_perm(*permissions)` is any-of too, but
`iris_engine.access_control.utils.ac_current_user_has_permission(permission)` takes ONE permission - two of them
raise a `TypeError` (a 500); join two calls with `or`. A new bit appears in Manage -> Groups by itself (the
group form lists `Permissions`); the built-in Administrators and Analysts groups are reset to their masks at
every start, every other group keeps what it holds - so a permission for something everyone could do needs a
migration granting it to the existing groups (`d8a3f5c1e7b2` does it for `war_rooms_create`). A help-glossary
term holds at most 24 items: `access.permissions` lists a read / write pair as one.

### A provider adapter returns the chat-completions envelope, nothing else changes

Twenty orchestrators read `choices[0].message.content` and `finish_reason`. A new backend
provider therefore subclasses `OpenAIClient` and overrides only the round trip
(`_post_chat`), mapping the provider's reply back into that envelope — the Bedrock adapter
(`bedrock_client.py`) is the model: Converse `stopReason` → `finish_reason` (`max_tokens` →
`length`), `output.message.content[].text` → `content`, provider refusal stops raised as
`AIClientError` so nothing caches them. Keep provider quirks inside the adapter too: a model
that rejects `temperature` is retried once and remembered, an already-URL-encoded model id
is decoded before it is encoded once. The OpenAI provider (`OpenAIApiClient`, since
`IRIS-NG-v2.6.0`) is the second subclass and changes one attribute — the output-limit field
is `max_completion_tokens`. Choose the scope of such memory by how clients are built: the
Bedrock adapter remembers per instance, which is fine for one job; the chat-completions
client's request-shape lessons (`max_tokens` → `max_completion_tokens`, drop `temperature`)
are remembered process-wide per `(base_url, model)` because a client is built per request
and the executive summary builds five at once — per-instance memory would pay one rejected
call per specialist on every summary.

### Retiring a declared field from an auto-schema exposes the column

`ServerSettingsSchema` is a `SQLAlchemyAutoSchema`: every model column becomes a field
unless something says otherwise. When the two AI backend slots moved into the `ai_backend`
table (`IRIS-NG-v2.7.0`), deleting the explicit `load_only` declarations of the two old
API-key columns did not remove them from the payload — the auto-schema generated plain
fields for them, and the stored keys were suddenly dumped. The suite caught it; the fix is
`Meta.exclude` naming every retired column. Rule: a column you stop declaring must be
excluded by name, and a suite asserts the retired keys are absent from the dump.

### A secret in Server settings is written, never read back

A secret column of `server_settings` is `load_only=True` in `ServerSettingsSchema`, with a `<name>_set` field
(`fields.Method`, `dump_only`) saying whether one is stored, and `manage_update_settings()` drops it from the request
when it is empty, null or `********`, so a form saved with the field blank keeps the stored value. The page shows a
*stored* badge and an empty field, never the value. The route logs its activity line from the difference between the
settings it dumped and the request, so a secret the dump carried went into the activity log - which every user with
`activities_read` reads - as well as the reply. The mail passwords were made write-only this way; the Pinecone API key
followed in `IRIS-NG-v2.44.1`. A new secret column needs all three parts, and a suite that plants a marker value and
reads the reply, the page and the activity log.

### Outbound text is redacted by one rule

The MISP cluster push and, since `IRIS-NG-v2.44.2`, both STIX exports (a correlation cluster's and a war room's)
redact the text they send through the IrisMISPCluster module: `_outbound_redactor(case_ids, protected)` in
`blueprints/rest/v2/correlation/__init__.py` reads the module's switch and terms and returns a `scrub` function and
its `stats`, with the export's IOC values as `protected` (never redacted). Before, a STIX bundle carried a
hand-edited narrative or a room's description as written while the push of the same text redacted it. A new
outbound path - an export, a push, a file sent elsewhere - takes the same function and reports what it did
(`_redaction_headers()` for a download), rather than a redaction of its own.

### A download the server may refuse is fetched, then saved

Chrome does not save an `<a download>` answered with an error status: the user sees a failed download with no
reason, and a link without `download` opens the refusal as a JSON page. The response headers - what was withheld,
what may not be redacted - reach no one either. Since `IRIS-NG-v2.44.2` the STIX exports are fetched, the body saved
through an object URL, a refusal's message shown on the page and the headers read into a warning. A new download
that the server can refuse, or that reports in its headers, does the same.

### Every path that makes a case takes the same steps

A case made from the form went through `cases_create`, which gives it the customer's sector tags, the CERT-XLM tag
of its classification and the missing-sector warning; the escalations of an alert, of several and of a cluster made
their cases through `create_case_from_alert(s)` and skipped all three. Since `IRIS-NG-v2.44.3` the steps are
`apply_creation_tags(case)` in `business/cases.py`, called once the case is saved and before
`on_postload_case_create`. `datamgmt` cannot import `business`, so the escalation routes call it rather than
`create_case_from_alert(s)`. A new path that makes a case calls it too.

### Check first, then change

An escalation without `case_tags` saved the alert *Escalated* and made the case, then failed on `None.split(',')`:
an alert linked to no case, a case with no access rows. A batch saved each alert *Merged* before checking the next
alert's customer, so a refusal stranded the alerts ahead of it. Since `IRIS-NG-v2.44.3` the routes read an absent
tag or list as empty, check the case template and every alert's customer before the first write, and set an
alert's status only once its case exists. A route that changes several rows does the same: every check before
the first commit.

### Refresh from the success callback

The AI timeline panel wrapped `update_event` / `delete_event`, so its refresh ran as a request started - before the
server answered, and while a delete's confirmation was still open, cancelled or not - and an add, made through
`event_modal.js`, never refreshed it. Since `IRIS-NG-v2.44.3` the success callbacks in `case.timeline.js` call
`tl_data_changed()` after `apply_filtering()`, and the add dialog reaches it through `window.iris_event_saved`.
Hook a view that depends on the events the same way, never by wrapping the function that starts a request.

### A JSON-contract surface calls `ask_json`, never `client.chat` directly

A reasoning model spends its output budget thinking first, so a cap written for a
non-thinking model cuts the JSON mid-string — and three surfaces reported that as a plain
"returned no JSON object" before `IRIS-NG-v2.5.2`. `iris_engine/ai/json_reply.py::ask_json`
is the one place that handles it: one call, one compact retry when `finish_reason=length`
and the reply does not parse, the suffix on the *last user turn* (the instruction has to sit
on the current turn to move a reasoning model), and `truncation_hint()` for the error text.
Pass your parser as `parse=`; a parsed `length` reply is an answer, so keep whatever
`truncated` flag your surface stores. Budget the surface at thinking **plus** output, and
test with a reply cut mid-string, not only an empty one — the two are different quadrants.

### Before opening a PR

1. Check the [roadmap](https://github.com/users/zach115th/projects/4/views/1) and
   [open issues](https://github.com/zach115th/iris-ng/issues) — the work may already be
   tracked.
2. Follow [CODESTYLE.md](https://github.com/zach115th/iris-ng/blob/main/CODESTYLE.md):
   `[ADD]` / `[FIX]` / `[IMP]` / `[DEL]` commit prefixes, f-strings only, one import per
   line, module-prefixed function names (`iocs_create`).
3. Respect the three-layer rule — blueprints → business → datamgmt. Cross-layer imports
   are forbidden; a blueprint must never `from app.datamgmt...`.
4. Schema changes ship an Alembic migration **and** define any `CHECK` constraint on the
   ORM model's `__table_args__` (see the gotcha above — `db.create_all()` runs first).
5. Confirm the change actually deploys: check the dev-loop table at the top of this page
   for whether your file needs a restart, a `docker cp`, or a full rebuild.

### Security issues

Do not open a public issue — see [Security → Reporting a vulnerability](Security#reporting-a-vulnerability).
