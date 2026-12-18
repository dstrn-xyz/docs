# d-link

client side navigation link component and directive that intercepts clicks, fetches content asynchronously, and performs dom swaps without full page reloads.

```html
<!-- custom element -->
<d-link href="/dashboard" class="nav-link">dashboard</d-link>

<!-- anchor directive alias -->
<a d-link href="/settings" target="#settings-panel" mode="inner">settings</a>
```

<a name="attributes-and-properties-d-link"></a>

## attributes and properties

| attribute         | property         | type      | default   | form | description                                                            |
| :---------------- | :--------------- | :-------- | :-------- | :--- | :--------------------------------------------------------------------- |
| `href`            | `href`           | `string`  | `""`      | no   | target destination url                                                 |
| `target`          | `target`         | `string`  | `""`      | no   | comma separated css selectors of elements to swap in current page      |
| `src`             | `src`            | `string`  | `""`      | no   | comma separated css selectors of elements to extract from fetched page |
| `mode`            | `mode`           | `string`  | `""`      | no   | content swap mode (`"inner"`, `"outer"`, `"append"`, `"prepend"`, defaults to `"inner"`) |
| `preserve-scroll` | `preserveScroll` | `boolean` | `false`   | no   | preserves window scroll position across navigation                     |
| `d-full-reload`   | `fullReload`     | `boolean` | `false`   | no   | bypasses client side router and triggers standard browser reload       |
| `d-nav-url`       | none             | `string`  | `""`      | no   | route prefix or url path to match for active link styling (defaults to `href`) |
| `d-nav-active`    | none             | `string`  | `""`      | no   | space separated css classes toggled when the current route matches     |
| `d-nav-exact`     | none             | `boolean` | `false`   | no   | requires an exact path match instead of prefix matching                |

<a name="programmatic-api-d-link"></a>

## programmatic api

```javascript
// trigger navigation from the d-link element
const link = select('d-link');
link.navigate();

// navigate programmatically using dSPA
await dSPA.navigate('/dashboard', {
  targets: ['#content'],
  mode: 'inner',
  preserveScroll: true
});
```

<a name="behavior-d-link"></a>

## behavior

- intercepts same origin clicks on `<d-link>` elements and `<a d-link>` anchors to perform async dom swaps without full page reloads.
- ignores unsafe pseudo protocols (`javascript`, `data`, `vbscript`): an unsafe href never navigates, and the `href` setter strips unsafe values outright. modifier clicks behave per case: shift or alt clicks on their own simply return without navigation on a `<d-link>` element (combined with control or meta, the control/meta branch below wins instead) (on an `<a d-link>` anchor the native new window behavior still runs, since the handler returns without preventing the default), control or meta clicks on a `<d-link>` element open the href in a new tab via `window.open`, and on an `<a d-link>` anchor they fall through to native anchor behavior. for `<a d-link>`, `_blank`, hash links, `mailto`/`tel`, and cross origin URLs are also skipped so native anchor navigation runs; a `_blank` `<d-link>` opens via `window.open` instead.
- falls back to full browser navigation if network fetch fails.
