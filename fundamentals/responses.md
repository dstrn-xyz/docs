# responses

- [responses](#responses)

  - [introduction](#introduction)
  - [basic responses](#basic-responses)
  - [headers and cookies](#headers-and-cookies)
  - [json responses](#json-responses)
  - [rendering views](#rendering-views)
  - [streaming responses](#streaming-responses)
  - [redirects](#redirects)
  - [error responses](#error-responses)

<a name="introduction"></a>

## introduction

the `Response` class wraps the raw node http response. however, you almost never interact with the response object directly. instead, controllers return one of the globally available response helpers: `render()`, `json()`, `redirect()`, `back()`, `abort()`, `status()`, `cookie()`, or `stream()`.

dframework detects the returned helper and finalizes the http response automatically. the response is paired with its request once, when the framework creates it, and `res.req` is read only after that point.

<a name="basic-responses"></a>

## basic responses

the `status()` helper is used to set the http status code. it returns a chainable response object. you can chain `.json()` or `.send()` onto it.

```javascript
export default class WebhookController {
  handle() {
    // responds with a 202 accepted and empty body
    return status(202).send('');
  }
}
```

<a name="headers-and-cookies"></a>

## headers and cookies

you can attach headers and cookies to the response before finalizing it. these methods are chainable.

```javascript
export default class DownloadController {
  async export() {
    const csv = await generateCsv();
    return status(200)
      .set('Content-Disposition', 'attachment; filename="export.csv"')
      .type('text/csv')
      .send(csv);
  }
}
```

to set a cookie, use the `.cookie()` method. the `maxAge` option sets the `Max-Age` header in seconds (passing a boolean or an empty string is safely ignored so the cookie remains a standard session cookie). the `sameSite` option configures cookie isolation (`'lax'`, `'strict'`, `'none'`, or a boolean where `true` resolves to `SameSite=Strict`).

```javascript
export default class ThemeController {
  update() {
    return status(200)
      .cookie('theme', 'dark', { httpOnly: false, path: '/', maxAge: 31536000, sameSite: 'lax' })
      .json({ success: true });
  }
}
```

<a name="json-responses"></a>

## json responses

the `json()` helper automatically sets the `Content-Type` to `application/json` and serializes the provided object. JSON is UTF-8 by default per RFC 8259, no explicit charset needed.

```javascript
export default class ApiController {
  async user(req) {
    const user = await User.find(req.params.id);
    return json({ success: true, user });
  }
}
```

if validation errors were bound to the response via `.withErrors()`, the framework automatically injects them into the json payload. if the application is running in a local or testing environment with the debugbar enabled, performance metrics are also automatically injected into the json payload.

<a name="rendering-views"></a>

## rendering views

the `render()` helper evaluates a view template and sends the resulting html. rendering is scheduled asynchronously, which allows you to chain data binding methods before the html is actually compiled.

```javascript
export default class ProfileController {
  show() {
    const user = Auth.user();
    
    return render('app.profile.show', { user })
      .withData({ title: 'my profile' });
  }
}
```

if a form submission fails, you can flash the validation errors and the old input back to the view using `.withErrors()` and `.withInput()`. you can also flash custom key/value pairs using `.with(key, value)`.

```javascript
export default class SettingsController {
  update(req) {
    const validation = validate(req.body, rules);
    
    if (validation.fails()) {
      return back().withErrors(validation.errors()).withInput(req.body).with('toast', 'settings could not be saved');
    }
    
    // ...
  }
}
```

<a name="streaming-responses"></a>

## streaming responses

the `stream(writer)` helper sends a response body in chunks with backpressure support. it receives a synchronous or async function `(write, close)` where `write(chunk)` sends a chunk and returns a promise that resolves when the transport is ready for more data, and `close()` ends the response.

streaming is ideal for proxying large files (audio, video, documents) without buffering the entire payload in memory. set headers (content type, range, cache control) before calling `stream()`, just like any other response method.

dframework handles backpressure automatically. if the client or transport cannot keep up, `write()` will wait until the socket is writable again before resolving.

> [!NOTE]
> the response pool is not released until `close()` is called, ensuring long running streams do not interfere with internal object reuse. if the writer function returns without calling `close()`, the framework calls it automatically.

```javascript
export default class StreamController {
  async audio(req) {
    const file = await AudioFile.find(req.params.id);
    if (!file) return abort(404);

    const upstream = await fetch(file.url, {
      headers: { range: req.headers['range'] }
    });

    return status(upstream.status)
      .set('accept-ranges', 'bytes')
      .set('content-range', upstream.headers.get('content-range'))
      .type('audio/mpeg')
      .stream(async (write, close) => {
        const reader = upstream.body.getReader();
        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          await write(Buffer.from(value));
        }
        close();
      });
  }
}
```

if the writer throws an error, the response is ended and the pool is released immediately.

<a name="redirects"></a>

## redirects

the `redirect(url, code = 302, force = false)` helper creates a redirect response.

as noted in the [controllers documentation](controllers.md), the dframework redirect helper is strictly protected against open redirect vulnerabilities. protocol relative urls always throw, in every environment, with no local exception. an absolute cross origin url throws unless it matches the `APP_URL` origin, or the app runs in the `local` environment and the target host is `localhost`, loopback, a `.local` name, or a private lan range. `code` may be a boolean, read as `force` with the status staying `302`.

it is spa aware only together with `force`. if the request was made by the client side router (`dSPAHttpRequest`) and `force` is true, it returns a json instruction `{ redirect, force: true }` for the frontend router instead of issuing a standard redirect. without `force` the redirect is always flushed as a normal http response with its status code and `Location` header, spa request or not. setting `force` to `true` forces the spa router to perform a hard page reload.

```javascript
export default class AuthController {
  async logout() {
    await Auth.logout();
    return redirect('/home');
  }
}
```

the `back()` helper redirects the user to their previous location. it resolves the destination in the following order:

1. the session recorded previous url (`req.previousUrl` from the preceding successful GET request)
2. the incoming HTTP `Referer` header (validated to ensure origin matches the host)
3. the provided `fallback` url (defaults to `'/'`)

```javascript
export default class PostController {
  async destroy(req) {
    await Post.where('id', req.params.id).delete();
    return back('/fallback-url');
  }
}
```

you can also pass a custom status code and force a full page redirect:

```javascript
return back('/home', 303, true);
```

<a name="error-responses"></a>

## error responses

the `abort(code, message)` helper schedules an error response and returns the response. it never throws and does not halt execution: code after a bare `abort(...)` call still runs, so you must `return abort(...)` for the error response to take effect. it is context aware: if the request was made via ajax, it automatically returns a json error payload. if it was a standard browser request, it passes the error to the global error handler which renders the appropriate html error page (e.g. 404, 500).

```javascript
export default class FileController {
  async show(req) {
    const file = await File.find(req.params.id);
    
    if (!file) {
      return abort(404, 'file not found');
    }
    
    if (file.owner_id !== Auth.user().id) {
      return abort(403, 'unauthorized access');
    }
    
    return json({ file });
  }
}
```