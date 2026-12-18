# d-form

ajax form container with automatic csrf token injection, client side validation, inline field error rendering, and response routing.

```html
<d-form action="/register" method="POST" rules='{"email": "required|email"}' class="flex-column g-1">
  <input type="email" name="email" placeholder="email address">
  <input type="password" name="password" placeholder="password">
  <button type="submit" class="btn">register</button>
</d-form>
```

<a name="attributes-and-properties-d-form"></a>

## attributes and properties

| attribute      | property      | type      | default  | form | description                                                        |
| :------------- | :------------ | :-------- | :------- | :--- | :----------------------------------------------------------------- |
| `action`       | `action`      | `string`  | `""`     | no   | submission destination url                                         |
| `method`       | `method`      | `string`  | `"POST"` | no   | http request method (`GET`, `POST`, `PUT`, `DELETE`)               |
| `rules`        | `rules`       | `string`  | `""`     | no   | json string of client side validation rules (plain object assignment in js serializes automatically) |
| `target`       | `target`      | `string`  | `""`     | no   | comma separated css selectors of elements to swap when server returns html (defaults to resolved `dSPA.targets`) |
| `navigate`     | `navigate`    | `boolean` | `false`  | no   | updates browser history and uses spa router when html is returned  |
| `force-reload` | `forceReload` | `string`  | `null`   | no   | reload condition (`""`, `"true"`, `"all"`, `"success"`, `"error"`, `"false"`) |
| `callback`     | `callback`    | `string`  | `""`     | no   | name of global window function executed after successful response  |
| `haptic`       | `haptic`      | `string`  | `""`     | no   | disables tactile vibration when set to false                       |

all configuration attributes are reflected as `dComponent` properties, and mutating `action` or `method` updates the wrapped `<form>` element automatically.

<a name="programmatic-api-d-form"></a>

## programmatic api

```javascript
const form = select('d-form');

// submit form programmatically
form.submit();

// retrieve form data
const formData = form.serialize();

// display validation errors manually (pass false as second arg to preserve existing errors)
form.showErrors({ email: ['invalid address'] }, true);

// clear active errors
form.clearErrors();

// disable or enable form controls
form.setDisabled(true);
```

<a name="events-d-form"></a>

## events

| event        | detail               | bubbles | description                                              |
| :----------- | :------------------- | :------ | :------------------------------------------------------- |
| `d-submit`   | none                 | yes     | cancelable, dispatched before submission starts          |
| `d-success`  | `object` or `string` | yes     | dispatched when request succeeds                         |
| `d-error`    | `object` or `string` | yes     | dispatched when request fails or validation errors occur |
| `d-response` | `object` or `string` | yes     | dispatched on every completed response                   |

<a name="behavior-d-form"></a>

## behavior

- binds capture phase submit interception immediately on connection and wraps or injects the internal `<form>` element on mount (or synchronously via `mountSync()` if a submit button is clicked or activated before initial animation frame mount), preserving server rendered child controls.
- injects `X-Requested-With: dSPAHttpRequest` and `X-CSRF-TOKEN` headers automatically.
- disables enabled inputs, buttons, and top level form associated or interactive custom controls (such as `<d-hold-button>`, `<d-icon-button>`, `<d-calendar>`, `<d-menubar>`, and `<d-navmenu>`) during in flight submission (preserving controls already disabled and letting composite controls manage their own inner elements) to prevent duplicate requests, and restores them if removed during submission.
- evaluates client side rules if defined (prevents submission and injects inline field errors if validation fails).
- delegates field errors to `static form = true` custom components or controls implementing `showError()` (marking and shaking all peers in a `<d-radiobutton>` group and rendering `.error-message` on the last peer), triggers error haptic feedback on mobile, and scopes `clearErrors()` cleanup to tracked errors, form controls, `.input-wrapper.error`, named `[error]` elements, and direct `.error-message` children.
- for file uploads, sends `multipart/form-data` (for standard fields, sends `application/x-www-form-urlencoded`).

<a name="response-lifecycle"></a>

## response lifecycle

| controller return                  | status / type                             | default behavior (no force-reload)                                                                                                   | behavior with force-reload                                                                    |
| :--------------------------------- | :---------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- |
| `return json({ data })`            | `200` (`application/json`)                | parses payload, dispatches `d-success` and `d-response`, executes `callback` if defined, reenables form controls without reload          | reloads page if set to `force-reload`, `all`, or `success` (ignored on `error`)               |
| `return json({ redirect })`        | `200` (`application/json`)                | navigates via `dSPA.navigate(redirect)` without reload (executes full page redirect if `force: true` or `X-Redirect-Force` is set)   | navigates via spa router (or hard redirect if `force: true`)                                  |
| `return json().withErrors(errors)` | `422` (`application/json`)                | delegates to `showError()` on custom form components or marks native inputs with `.error` and `.error-message` (or `.error-banner` at top), dispatches `d-error` and `d-response`, reenables form controls | reloads page if set to `force-reload`, `all`, or `error` (retains inline errors on `success`) |
| `validate()` failure               | `422` (`application/json`)                | renders field validation errors inline, dispatches `d-error` and `d-response`, keeps form state intact, reenables form controls        | reloads page if set to `force-reload`, `all`, or `error` (retains inline errors on `success`) |
| `return abort(status, message)`    | `4xx` or `5xx` (`application/json`)       | displays `.error-banner` at top of form, dispatches `d-error` and `d-response`, reenables form inputs                                | reloads page if set to `force-reload`, `all`, or `error` (displays banner on `success`)       |
| `return render(view, data)`        | `200` (`text/html`)                       | swaps returned markup into resolved target selector (explicit `target` attribute, or across `dSPA.targets`, `#spa-container`, `main`, `body`), runs scripts, dispatches `d-success` (updates url if `navigate` is set) | reloads page if set to `force-reload`, `all`, or `success` (proceeds with swap on `error`)    |
| unexpected server error            | `500` (`text/html`)                       | invokes `dSPA.onServerError` if defined, otherwise always renders the full 500 error page via `document.write`, ignoring `force-reload`          | displays 500 error page via `document.write` (force-reload is not honored for html 500)       |
| unexpected server error            | `500` (`application/json`)                | shows the payload errors via `showErrors()` when it has `errors`, `error`, or `message`; without those fields it dispatches `d-error` with no banner | reloads page if set to `all` or `error` (error handling otherwise)                              |
| unexpected 404 error               | `404` (`text/html` or `application/json`) | swaps target with returned html markup (or displays error banner for json), dispatches `d-error`                                    | reloads page if set to `all` or `error` (preserves view on `success`)                         |
