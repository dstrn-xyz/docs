# middleware

- [introduction](#introduction)
- [defining middleware](#defining-middleware)
- [the next function](#the-next-function)
- [halting the chain](#halting-the-chain)
- [registering middleware](#registering-middleware)
- [middleware parameters](#middleware-parameters)
- [hot reloading](#hot-reloading)

<a name="introduction"></a>

## introduction

middleware provides a convenient mechanism for inspecting and filtering http requests entering your application. for example an authentication middleware might verify the user is logged in. if they are not the middleware redirects them to the login screen. if they are authenticated the middleware allows the request to proceed deeper into the application.

<a name="defining-middleware"></a>

## defining middleware

all custom middleware lives in the `middlewares` directory. you define middleware as a class. each method acts as an independent middleware handler.

```javascript
// middlewares/AuthMiddleware.js
export default class AuthMiddleware {
  requireAuth(req, res, next) {
    if (!Auth.check()) {
      return redirect('/login', true);
    }
    return next();
  }

  requireGuest(req, res, next) {
    if (Auth.check()) {
      return redirect('/home', true);
    }
    return next();
  }
}
```

you can generate a middleware stub using the cli.

```bash
dstrn make:middleware AuthMiddleware
```

<a name="the-next-function"></a>

## the next function

middleware methods receive `req`, `res`, and `next` by declared parameter name, in any subset or order, parsed once when the handler is resolved. `(next)`, `(req, next)`, `(res, req, next)`, and `(req, res, next)` all deliver the named values, so declare only what you use. when the parameter names cannot be parsed or are not recognized values (bound, wrapped, or minified handlers, destructuring, rest parameters, or other parameter names), the runner falls back to arity by position: one parameter receives `(req)`, two parameters receive `(req, next)`, and three or more receive `(req, res, next)`. `next()` is a flag, not a continuation: the runner advances only after the current handler returns, so code placed after a `next()` call runs before downstream handlers, never after them. passing an `Error` to `next(err)` throws that error. if a non terminal middleware returns without calling `next()` and without ending or returning the response, the runner throws a diagnostic error (`next() was not called by middleware "<name>"`). halting cleanly means returning a response helper or ending the response instead of calling `next()` (see [halting the chain](#halting-the-chain)). the last handler in a chain may return without calling `next()`.

### passing data to controllers and views

you can pass data downstream to both controllers and views by providing an object payload to `next()`, or by chaining `.with()`:

```javascript
export default class AuthMiddleware {
  async requireAuth(req, res, next) {
    if (!Auth.check()) {
      return redirect('/login', true);
    }

    const devices = await Device.where({ user_id: Auth.user().id, revoked: false });

    // passes data to req.devices and merges it into all view templates
    return next({ devices });
  }
}
```

you can also use the chainable `.with()` syntax:

```javascript
return next().with({ devices, currentDevice });
```

any data passed via `next(data)` or `next.with(data)` is automatically:
- merged onto the `req` object for downstream controllers (accessible as `req.devices`)
- merged into the view context for view templates (accessible directly as `devices` in `.d` templates)

built in request properties are read only. `headers`, `ip`, `isNative`, `isSPA`, `isAjax`, `query`, `cookies`, `page`, `socket`, `trackingId`, `session`, `app` and `res` cannot be assigned or passed through `next()`, and doing so throws a diagnostic error. `res` is bound once by the framework when the response is created. name custom payload keys explicitly instead.

handlers receive only the arguments they declare by name, as described under [the next function](#the-next-function).

```javascript
export default class CustomMiddleware {
  intercept(req, res, next) {
    res.set('X-Custom-Header', 'dstrn');
    return next();
  }
}
```

<a name="halting-the-chain"></a>

## halting the chain

to halt the request and prevent it from reaching the controller, return a response helper like `redirect()`, `abort()`, or `json()` instead of calling `next()`, or end the response directly through `res`. returning without `next()` and without a response only halts cleanly for the last handler in a chain. for any earlier handler the runner throws a diagnostic error naming the middleware.

```javascript
// middlewares/AdminMiddleware.js
export default class AdminMiddleware {
  requireAdmin(req, res, next) {
    if (!Auth.check()) return redirect('/login');
    if (Auth.user().power < 5) return abort(403, 'unauthorized access');
    
    return next();
  }
}
```

> [!IMPORTANT]
> the middleware runner strictly monitors the response state. if a middleware sends headers or ends the writable stream the chain is immediately broken even if `next()` was accidentally called.

<a name="registering-middleware"></a>

## registering middleware

middleware is not registered globally. you attach it directly to your routes using the string syntax `ClassName@method`. the router resolves these strings automatically.

you can apply middleware to a single route.

```javascript
Route.middleware('AuthMiddleware@requireAuth').get('/profile', 'app.UserProfileController@show');
```

you can apply middleware to a group of routes.

```javascript
Route.group({ middleware: ['AuthMiddleware@requireAuth'] }, (auth) => {
  auth.get('/dashboard', 'app.IndexController@dashboard');
  auth.get('/library', 'app.IndexController@library');
});
```

you can chain multiple middleware by providing an array.

```javascript
Route.group({ middleware: ['AuthMiddleware@requireAuth', 'AdminMiddleware@requireAdmin'] }, (admin) => {
  admin.get('/users', 'admin.AdminController@list');
});
```

you can also define routes using an inline array where all items except the last are treated as middleware.

```javascript
Route.post('/device/approve', ['AuthMiddleware@requireAuth', 'auth.AuthController@approvePost']);
```

<a name="middleware-parameters"></a>

## middleware parameters

dframework does not support passing parameters directly through the middleware string syntax. if your middleware requires dynamic configuration you should define separate methods on the class or pass data via the `req` object.

```javascript
export default class DeviceMiddleware {
  async verifyDevice(req, res, next) {
    const devices = await Device.where({ user_id: Auth.id(), revoked: false });
    
    // attach data to the request for controllers and views
    return next({ devices });
  }
}
```

<a name="hot-reloading"></a>

## hot reloading

in the `local` environment the framework watches the `middlewares` directory. when you modify a middleware file the runner automatically invalidates its cache and reloads the class. this means your middleware logic hot reloads instantly without requiring a server restart.

<a name="rate-limiting"></a>

## rate limiting

the built in `RateLimiter` uses a fixed window algorithm. it tracks request counts per key within a configurable time window that resets when the window expires, and automatically cleans up expired entries.

```javascript
import { RateLimiter } from 'dframework';

const limiter = new RateLimiter({
  windowMs: 60 * 1000, // 1 minute
  max: 60,             // 60 requests per window
  message: 'too many requests, please slow down',
});

Route.middleware(limiter).group({ prefix: '/api' }, (Route) => {
  Route.post('/messages', 'MessageController@store');
  Route.post('/uploads',  'UploadController@store');
});
```

when the limit is exceeded, the response includes `Retry-After`, `X-RateLimit-Limit`, and `X-RateLimit-Remaining` headers alongside a `429` status. those three headers appear only on the reject path. on the success path the limiter sends no rate limit headers unless the `headers` option is `true`, and even then it sends only `X-RateLimit-Limit` and `X-RateLimit-Remaining` (never `Retry-After`).

| option           | default               | description                                        |
| ---------------- | --------------------- | -------------------------------------------------- |
| `windowMs`       | `60000`               | time window in milliseconds                        |
| `max`            | `60`                  | maximum requests per window                        |
| `message`        | `'Too many requests'` | message returned on limit exceeded                 |
| `keyGenerator`   | client ip             | `(req) => string`, custom grouping key             |
| `trustedProxies` | `[]`                  | trusted proxy ips for `x-forwarded-for` resolution |
| `maxEntries`     | `100000`              | maximum distinct tracked keys before lru eviction  |
| `headers`        | `false`               | send quota headers on non exceeded requests        |

a custom `keyGenerator` is useful for per user limiting:

```javascript
const limiter = new RateLimiter({
  windowMs: 60 * 1000,
  max: 20,
  keyGenerator: (req) => Auth.id(),
});
```