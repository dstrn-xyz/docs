# routing

- [routing](#routing)
  - [introduction](#introduction)
  - [basic routes](#basic-routes)
    - [available methods](#available-methods)
  - [route parameters](#route-parameters)
  - [named routes](#named-routes)
  - [route groups](#route-groups)
    - [prefix](#prefix)
    - [middleware](#middleware)
    - [combined attributes](#combined-attributes)
    - [middleware ordering](#middleware-ordering)
  - [domain and port routing](#domain-and-port-routing)
    - [domain routing](#domain-routing)
    - [port routing](#port-routing)
    - [chainable builders](#chainable-builders)
    - [parameterized domains](#parameterized-domains)
    - [overlapping route names across domains](#overlapping-route-names-across-domains)
  - [inline middleware chains](#inline-middleware-chains)
  - [route modifiers](#route-modifiers)
    - [csrf](#csrf)
    - [shield](#shield)
    - [middleware](#route-level-middleware)
    - [log](#log)
    - [track](#track)
    - [views](#views)
    - [profile](#profile)
    - [basic auth](#basic-auth)
  - [controller string syntax](#controller-string-syntax)
  - [multiple route files](#multiple-route-files)

<a name="introduction"></a>

## introduction

routes are defined in the `routes` directory. dframework automatically discovers and loads every `.js` file in that directory at boot time without any manual imports. inside each route file you have access to the global `Route` facade which proxies directly to the internal router instance.

<a name="basic-routes"></a>

## basic routes

the simplest route accepts a url path and a controller string pointing to the method that should handle it.

```javascript
// routes/web.js
Route.get('/dashboard', 'app.IndexController@dashboard');
Route.post('/register', 'auth.AuthController@register');
Route.put('/profile', 'app.UserProfileController@update');
Route.patch('/profile/avatar', 'app.UserProfileController@updateAvatar');
Route.delete('/session', 'auth.AuthController@logout');
```

<a name="available-methods"></a>

### available methods

the router supports standard http verbs.

```javascript
Route.get(path, handler);
Route.post(path, handler);
Route.put(path, handler);
Route.patch(path, handler);
Route.delete(path, handler);
Route.head(path, handler);
Route.options(path, handler);
```

when a path matches a registered route but not the request method, the router answers `405 Method Not Allowed` with an `Allow` header listing the methods registered for that path (with `HEAD` added automatically next to `GET`, and `OPTIONS` always listed last). an `OPTIONS` request to such a path with no explicit `OPTIONS` route registered gets `204` with the same `Allow` header and an empty body. an explicit `OPTIONS` route, when registered, takes over handling as usual. a `HEAD` request with no explicit `HEAD` route falls back to the `GET` handler for the path.

<a name="route-parameters"></a>

## route parameters

dynamic url segments are prefixed with a colon. the router extracts and decodes these values and makes them available on `req.params` inside your controller.

decoding is per segment, with encoded separators protected: `%2F` and `%5C` stay percent-encoded inside params and never become path separators, so a request for `/files/report%2Fevil` matches `/files/:name` with `name` equal to `report%2Fevil`, while `%2e%2e` arrives as `..`. static segments are decoded per segment before matching, so an encoded spelling such as `/%61bout` matches `/about`. consecutive slashes are not collapsed (`/users//42` does not match `/users/:id`). treat route params as untrusted input exactly like query values, especially before using them as filesystem paths (the storage disk API already rejects traversal for you).

```javascript
Route.get('/user/:id', 'app.IndexController@user');
Route.get('/admin/:entity/:id/edit', 'admin.AdminController@editForm');
```

a parameter must occupy a whole segment and be a valid identifier (`:id`, never a suffix such as `/files/:name.:ext`). registration throws a diagnostic error for an invalid or suffixed parameter name, for the reserved name `:__proto__`, and for a parameter name used twice in one path.

a trailing `/*` segment is a catch-all: it matches the rest of the path, including nothing, and the remainder arrives on `req.params['*']` (an empty string when the request path ends at the prefix). generating a url for a catch-all named route requires the wildcard entry, as in `route('files', { '*': 'a/b.txt' })`.

```javascript
Route.get('/files/*', 'app.FilesController@show');
```

```javascript
// controllers/app/IndexController.js
export default class IndexController {
  async user(req) {
    const user = await User.find(req.params.id);
    return json({ user });
  }
}
```

> [!NOTE]
> a compiled handler classified as sync that returns a promise throws a diagnostic error (`sync-classified compiled route handler returned a promise and cannot run on the sync path, declare the handler async`). declare the handler `async` so it runs on the async path. promises produced by framework finalize work internally (a flushed redirect, a cold view render, session work) are promoted and awaited by the pipeline instead and do not throw.

<a name="parameter-constraints"></a>

### parameter constraints

you can constrain the format of route parameters using the `.where()` method on a route definition. the `.where()` method accepts the name of the parameter and a regex pattern string, numeric value, a `RegExp`, a predicate function receiving the param value, or an object of constraints built from any of those. numeric and string constraints are automatically compiled into strict exact match regular expressions:

```javascript
Route.get('/user/:id', 'app.IndexController@user').where('id', '[0-9]+');
Route.get('/user/:name', 'app.IndexController@show').where('name', '[a-zA-Z]+');

// numeric values compile to strict regex
Route.get('/special/:id', 'app.IndexController@special').where('id', 42);

// object syntax for multiple parameters
Route.get('/posts/:year/:slug', 'app.PostController@show').where({
  year: '^[0-9]{4}$',
  slug: '^[a-z0-9-]+$'
});
```

<a name="named-routes"></a>

## named routes

you give a route a name by chaining `.name()` after its definition. named routes allow you to generate urls programmatically without hardcoding paths.

```javascript
Route.get('/dashboard', 'app.IndexController@dashboard').name('dashboard');
Route.get('/user/:id', 'app.IndexController@user').name('app.user.profile');
```

to generate a url from a named route you use the global `route()` helper.

```javascript
const dashboardUrl = route('dashboard');
const profileUrl = route('app.user.profile', { id: 42 });
```

<a name="route-groups"></a>

## route groups

groups allow you to share attributes like prefixes and middleware across a set of routes without repeating yourself on every definition.

<a name="prefix"></a>

### prefix

```javascript
Route.group({ prefix: '/faq' }, (faq) => {
  faq.get('/', 'app.IndexController@faq').name('app.faq');
  faq.get('/tos', 'app.IndexController@faq_tos').name('app.faq.tos');
  faq.get('/privacy', 'app.IndexController@faq_privacy').name('app.faq.privacy');
});
```

<a name="middleware"></a>

### middleware

```javascript
Route.group({ middleware: ['AuthMiddleware@requireAuth'] }, (auth) => {
  auth.get('/home', 'app.HomeController@home').name('app.home');
  auth.get('/library', 'app.IndexController@library').name('app.library');
});
```

<a name="combined-attributes"></a>

### combined attributes

prefix, middleware, shield, and csrf options can be configured together in a single group definition. groups also accept `name` (alias `as`) and `basicAuth` and `log` attributes. `name`/`as` prefixes the name of every route registered inside the group, so `.name('dashboard')` inside a group with `name: 'admin.'` registers the route as `admin.dashboard`:

```javascript
Route.group({ name: 'admin.', basicAuth: true }, (admin) => {
  admin.get('/metrics', 'admin.AdminController@metrics').name('metrics');
  admin.get('/health', 'admin.AdminController@health').name('health');
});
```

the `basicAuth` group attribute accepts the same credential forms as the route level `.basicAuth()` (explicit credentials, an options object, or `true` for the configured defaults) and applies that protection to every route in the group. the `log` group attribute enables request logging for every route in the group, the same effect as chaining `.log()` on each route.

```javascript
Route.group({
  prefix: '/admin',
  middleware: ['AuthMiddleware@requireAuth', 'AdminMiddleware@requireAdmin'],
  shield: true,
  csrf: true
}, (admin) => {
  admin.get('/', 'admin.AdminController@index').name('admin.index');
  admin.get('/:entity', 'admin.AdminController@list').name('admin.list');
  admin.post('/:entity', 'admin.AdminController@store').name('admin.store');
});
```

### shield and csrf group deactivation

for webhook endpoints, public apis, or third party callbacks, you can disable shield and csrf verification across all routes in a group:

```javascript
Route.group({ prefix: '/webhooks', csrf: false, shield: false }, (hooks) => {
  hooks.post('/stripe', 'StripeController@handle');
  hooks.post('/github', 'GitHubController@handle');
});
```

you can also use fluent chainable builders:

```javascript
Route.prefix('/webhooks')
  .shield(false)
  .csrf(false)
  .group((hooks) => {
    hooks.post('/stripe', 'StripeController@handle');
  });
```

groups can be nested. an inner group inherits shield and csrf settings from its parent and can explicitly override them if needed.

```javascript
Route.group({ middleware: ['AuthMiddleware@requireAuth'] }, (auth) => {
  auth.group({ prefix: '/api/preferences' }, (prefs) => {
    prefs.get('/', 'app.PreferencesController@index').name('api.preferences.index');
    prefs.put('/:key', 'app.PreferencesController@update').name('api.preferences.update');
  });
});
```

<a name="middleware-ordering"></a>

### middleware ordering

when a route sits inside one or more groups, the runtime middleware stack is `outer group middleware, inner group middleware, route level middleware, controller`. group middleware is prepended to the route's own handler chain at registration time, in declaration order, so nested groups run their parents' middleware before their own.

```javascript
Route.group({ middleware: [a] }, (g1) => {
  g1.group({ middleware: [b] }, (g2) => {
    g2.middleware(c).get('/path', 'Ctrl@index');
  });
});
// runtime stack for GET /path: [a, b, c, Ctrl@index]
```

middleware that returns a response without calling `next()` (such as the built in `RateLimiter` rejecting a request) short circuits the rest of the chain: the controller never runs and any later middleware never executes. this matters specifically when both a group and a route inside it apply a `RateLimiter`. the two limiters do not coordinate: each tracks its own window and its own count, whichever limit trips first wins, and reusing the same `RateLimiter` instance across both layers doubles the per request increment (so the effective limit becomes `max / 2`). see the [layered rate limiters](../security/security.md#layered-rate-limiters-group-plus-route) section in the security docs for the full interaction model.

<a name="domain-and-port-routing"></a>

## domain and port routing

dframework supports domain separated and port separated route registration. you can constrain routes to specific hosts subdomains or ports using either group attributes or chainable builder methods.

<a name="domain-routing"></a>

### domain routing

to restrict routes to a specific host or subdomain pass the `domain` option to `Route.group()` or call `Route.domain()`.

```javascript
Route.group({ domain: 'admin.example.com' }, (admin) => {
  admin.get('/dashboard', 'admin.AdminController@index').name('admin.dashboard');
});

Route.domain('api.example.com', (api) => {
  api.get('/v1/users', 'api.UserController@index').name('api.users');
});
```

<a name="port-routing"></a>

### port routing

you can also constrain routes to a specific listening port using the `port` option or `Route.port()`. port matching checks the host header or local server socket port.

```javascript
Route.group({ port: 8080 }, (metrics) => {
  metrics.get('/health', 'app.HealthController@check');
});

Route.port(9090, (internal) => {
  internal.get('/metrics', 'app.MetricsController@export');
});
```

<a name="chainable-builders"></a>

### chainable builders

`.domain()`, `.port()`, `.basicAuth()`, and `.middleware()` are fully chainable builders and can be composed in any order before registering endpoints or groups.

```javascript
Route.domain('shop.example.com').get('/cart', 'shop.CartController@index');

Route.basicAuth('admin', 'secret')
  .port(8080)
  .get('/metrics', 'app.MetricsController@export');

Route.domain('secure.example.com')
  .port(8443)
  .middleware('AuthMiddleware@requireAuth')
  .get('/data', 'app.DataController@show');

Route.domain('admin.example.com')
  .port(8080)
  .group({ prefix: '/v1' }, (v1) => {
    v1.get('/users', 'admin.UserController@index');
  });
```

<a name="parameterized-domains"></a>

### parameterized domains

domain definitions support dynamic parameter placeholders using either `:param` or `{param}` syntax. extracted domain parameters are automatically made available on `req.params` alongside path parameters.

```javascript
Route.domain(':subdomain.example.com', (tenant) => {
  tenant.get('/users/:id', 'app.TenantController@showUser');
});

Route.domain('{tenant}.myapp.com', (app) => {
  app.get('/settings', 'app.SettingsController@show');
});
```

```javascript
// GET http://acme.example.com/users/42
// req.params.subdomain === 'acme'
// req.params.id === '42'
```

<a name="overlapping-route-names-across-domains"></a>

### overlapping route names across domains

> [!WARNING]
> route names registered with `.name()` reside in a global lookup table. if two routes on different domains share the exact same name, the later definition overwrites the existing entry. always prefix route names with the target domain or section name (e.g. `admin.dashboard` and `app.dashboard`).

```javascript
Route.domain('admin.example.com').get('/dashboard', 'AdminController@dash').name('admin.dashboard');
Route.domain('app.example.com').get('/dashboard', 'AppController@dash').name('app.dashboard');

// route('admin.dashboard') // '//admin.example.com/dashboard'
// route('app.dashboard') // '//app.example.com/dashboard'
```

when generating a url for a domain bound route using `route(name, params)`, the framework automatically returns a protocol relative absolute url (such as `//admin.example.com/dashboard`), filling in any domain parameters from the supplied `params` object.

<a name="inline-middleware-chains"></a>

## inline middleware chains

instead of a single controller string you can pass an array as the handler. the framework treats all entries before the last as middleware and the final entry as the controller.

```javascript
Route.post('/approve', ['AuthMiddleware@requireAuth', 'auth.AuthController@approvePost']).name('approve.post');
```

you can also apply middleware to a single route without a group by calling `.middleware()` before or after the route definition.

```javascript
// prefixed builder
Route.middleware(authLimiter).post('/register', 'auth.AuthController@register');

// or chained directly on the route definition
Route.post('/register', 'auth.AuthController@register').middleware(authLimiter);
```

<a name="route-modifiers"></a>

## route modifiers

every route definition returns a chainable object that exposes several modifiers to control framework behavior on that specific route.

<a name="csrf"></a>

### csrf

csrf verification is enabled by default on all `post`, `put`, `patch`, and `delete` routes. you can disable it for a specific route by chaining `.csrf(false)`.

```javascript
Route.post('/magic/:token', 'auth.AuthController@magicConsume').csrf(false);

Route.csrf(false, (hooks) => {
  hooks.post('/stripe/webhook', 'StripeController@handle');
});
```

<a name="shield"></a>

### shield

when the shield security system is active it validates incoming mutation requests. you can opt a route out by chaining `.shield(false)` or wrapping routes in `Route.shield(false, callback)`.

```javascript
Route.post('/magic/:token', 'auth.AuthController@magicConsume').shield(false);

Route.shield(false, (publicApi) => {
  publicApi.post('/api/external', 'ExternalController@handle');
});
```

<a name="route-level-middleware"></a>

### middleware

you can attach route level middleware by chaining `.middleware()` directly onto any route definition. it accepts a middleware string, an array of middleware, or a `RateLimiter` instance. multiple `.middleware()` calls can also be chained sequentially.

```javascript
Route.get('/profile', 'ProfileController@show').middleware('AuthMiddleware@requireAuth');

Route.post('/orders', 'OrderController@store').middleware(['AuthMiddleware@requireAuth', orderLimiter]);

Route.get('/settings', 'SettingsController@index')
  .middleware('AuthMiddleware@requireAuth')
  .middleware('TwoFactorMiddleware@require2fa');
```

<a name="log"></a>

### log

request and response logging is automatic in the `local` environment. you can force logging for a specific route in production by chaining `.log()`.

```javascript
Route.post('/api/playback/track', 'app.PlaybackController@get_track').name('api.playback.track').log();
```

<a name="track"></a>

### track

the `.track()` modifier enables high performance request tracking with a unique correlation uuid. when tracking is active, the framework generates a request id, sets the `X-Request-Id` response header, correlates database queries and log output, and includes the tracking id in error views and json error payloads.

```javascript
Route.post('/checkout', 'CheckoutController@process').track();
```

you can also enable tracking across an entire route group:

```javascript
Route.group({ track: true }, () => {
  Route.post('/payments/charge', 'PaymentController@charge');
  Route.get('/payments/status', 'PaymentController@status');
});
```

or wrap a callback block using `Route.track`:

```javascript
Route.track(true, (group) => {
  group.post('/payments/charge', 'PaymentController@charge');
  group.get('/payments/status', 'PaymentController@status');
});
```

<a name="views"></a>

### views

the `.views()` modifier tells the route compiler exactly which view templates this route renders. during the production build the compiler analyzes those templates to determine what session data locale detection and body parsing the compiled handler actually needs. providing explicit view names is an optimization hint that removes ambiguity from the static analysis step.

dynamic view names (such as rendering through a variable) cannot be statically inspected by the compiler. dynamic view names are discouraged in performance sensitive routes. when dynamic view rendering is required, you must supply `.views(['template.name'])` with all possible view names so the compiler can detect translation tags, layout dependencies, and middleware requirements.

```javascript
Route.get('/dashboard', 'app.IndexController@dashboard').name('dashboard').views(['app.home.index']);
```

<a name="profile"></a>

### profile

the `.profile()` modifier lets you override the behavior profile the compiler derives from its static analysis of the route. you pass an object whose keys replace the analyzed values. this is an advanced escape hatch for routes where the automatic analysis produces an incorrect or suboptimal compiled handler.

the available profile keys are:

- `needsSession`: boolean
- `needsPreviousUrl`: boolean
- `needsFlash`: boolean
- `needsBody`: boolean
- `needsLocale`: boolean
- `hasCsrf`: boolean
- `hasShield`: boolean

```javascript
Route.get('/feed', 'app.FeedController@index').profile({ needsSession: true, needsFlash: true });
```

for mutating routes (`POST`, `PUT`, `PATCH`, `DELETE`) with both `.csrf(false)` and `.shield(false)`, the production route compiler only parses the request body when static analysis detects body access (`req.body`, `req.files`, `req.file()`, `req.hasFile()`, `req.input()`, `req.all()` or `validate()`). indirect patterns such as passing `req` directly into a `Model` method (`await Post.createFromRequest(req)`), nested destructuring before `body` or `files` (`async update({ params: { id }, body })`), or aliasing `req` locally before calling `.input()` or `.all()` (`const r = req; r.input('name')`) are discouraged because the analyzer does not treat them as body access.
if you intentionally rely on any of those patterns on a route where csrf and shield are disabled, enforce body parsing explicitly with `.profile({ needsBody: true })`:

```javascript
Route.post('/api/posts/:id', 'ApiPostController@update')
  .csrf(false)
  .shield(false)
  .profile({ needsBody: true });
```

> [!NOTE]
> in local development, mutating routes always parse the request body unconditionally (returning `400` on malformed json and `413` on payloads exceeding `app.maxBodySize`). in production, compiled routes with `.csrf(false)` and `.shield(false)` that neither access the body nor set `.profile({ needsBody: true })` skip body parsing entirely, so malformed json or oversized bodies sent to those endpoints will not trigger automatic `400` or `413` responses.

<a name="basic-auth"></a>

### basic auth

you can protect a specific route with http basic authentication by chaining `.basicAuth()`. it accepts explicit credentials, a custom validator callback, an options object with custom realm, or defaults to values configured in `config/auth.js` (`auth.basic`). a single function argument is always treated as the validator, never as a group callback. the group form (`.basicAuth(...)` followed by a callback receiving the group router) therefore requires the trailing callback explicitly, as in `Route.basicAuth('admin', 'secret', (group) => { ... })`.

```javascript
Route.get('/secret', 'app.SecretController@show').basicAuth('admin', 'secret');
Route.get('/admin', 'app.AdminController@index').basicAuth();
Route.get('/users', 'app.UserController@index').basicAuth(async (user, pass) => user === 'admin' && pass === 'secret');
```

<a name="controller-string-syntax"></a>

## controller string syntax

controller strings follow the `directory.ControllerName@method` convention. the directory segment maps to a subdirectory inside `controllers/`. a controller at `controllers/app/IndexController.js` is referenced as `app.IndexController@index`. a controller at `controllers/auth/AuthController.js` is referenced as `auth.AuthController@register`.

```javascript
Route.get('/dashboard', 'app.IndexController@dashboard');
Route.post('/register', 'auth.AuthController@register');
```

for controllers sitting directly in the `controllers/` root with no subdirectory you omit the directory prefix entirely.

```javascript
Route.get('/locale/:locale', 'LocaleController@set');
```

<a name="multiple-route-files"></a>

## multiple route files

you may split your routes across as many files as you like inside the `routes` directory. the framework loads all `.js` files it finds there automatically. the order of loading follows the filesystem sort order.

```javascript
// routes/web.js (http routes)
// routes/wire.js (socket routes)
```