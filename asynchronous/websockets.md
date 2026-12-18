# websockets

- [websockets](#websockets)
  - [introduction](#introduction)
  - [how it works](#how-it-works)
  - [defining socket events](#defining-socket-events)
    - [event handlers](#event-handlers)
    - [inline handlers](#inline-handlers)
    - [controller handlers](#controller-handlers)
  - [middleware](#middleware)
    - [inline middleware](#inline-middleware)
    - [grouped middleware](#grouped-middleware)
  - [responding to events](#responding-to-events)
    - [rendering html](#rendering-html)
    - [sending json](#sending-json)
    - [redirects](#redirects)
    - [aborting](#aborting)
    - [cookies](#cookies)
  - [target restrictions](#target-restrictions)
  - [broadcasting](#broadcasting)
  - [targeted delivery](#targeted-delivery)
    - [sending to a specific user](#sending-to-a-specific-user)
    - [sending to multiple users](#sending-to-multiple-users)
    - [sending to a session](#sending-to-a-session)
    - [fluent targeting](#fluent-targeting)
    - [multi guard targeting](#multi-guard-targeting)
  - [the socket facade](#the-socket-facade)
  - [client side usage](#client-side-usage)
    - [connecting](#connecting)
    - [emitting events](#emitting-events)
    - [listening for events](#listening-for-events)
  - [origin protection](#origin-protection)
  - [debug mode](#debug-mode)

<a name="introduction"></a>

## introduction

dframework ships with a fully integrated socket layer. it provides a dedicated event router that mirrors the http `Route` architecture, complete with middleware support, controller resolution, session authentication, and html rendering. the socket server boots automatically alongside your http server. there is nothing to install separately.

on the client side, the framework's frontend runtime exposes a global `Socket` facade that manages the connection, event emission, and event listening. the socket connection is established automatically when the spa router initializes.

for information on `d-wire` and `d-live` reactive elements that build on top of this socket layer, see the [reactivity](../frontend/reactivity.md) documentation.

<a name="how-it-works"></a>

## how it works

when your application starts, the framework attaches a socket upgrade handler to the http server on the `/ws` path. when a browser opens a websocket connection, the framework creates a full `Request` object from the upgrade request, giving you access to cookies, sessions, headers, and the authenticated user inside your socket event handlers.

incoming messages are expected as json objects with an `event` property. the socket router looks up the registered handler for that event name and runs it through the middleware pipeline, exactly as an http route would be processed.

<a name="defining-socket-events"></a>

## defining socket events

socket events are defined in your route files, typically `routes/wire.js`. you register events using the global `Socket` facade, which delegates to the underlying `SocketRouter` instance.

<a name="event-handlers"></a>

### event handlers

the `Socket.on()` method registers a handler for a named event. the event name uses colon separated namespacing by convention.

```javascript
Socket.on('chat:message', (req) => {
  const { text } = req.body;
  return json({ received: true, text });
});
```

the handler receives the same arguments as an http route handler. `req` contains the full request object with access to `req.body` (the event payload), `req.user`, `req.session`, `req.cookies`, and all standard request methods. the global response helpers (`render()`, `json()`, `redirect()`, `abort()`, `cookie()`) work inside socket handlers exactly as they do in http controllers.

if the handler returns a value without calling any response method, the framework automatically wraps it in a json response with a 200 status code.

<a name="inline-handlers"></a>

### inline handlers

for simple events, you can use an inline function directly.

```javascript
Socket.on('ping', () => {
  return json({ pong: true, time: Date.now() });
});
```

<a name="controller-handlers"></a>

### controller handlers

for complex logic, reference a controller method using the familiar `Controller@method` string syntax. the framework resolves and imports the controller dynamically.

```javascript
Socket.on('chat:message', 'ChatController@onMessage');
Socket.on('chat:typing', 'ChatController@onTyping');
```

```javascript
export default class ChatController {
  async onMessage(req) {
    const { text } = req.body;
    await Message.create({ user_id: req.user.id, text });
    Socket.broadcast('chat:new', { text, user: req.user.name });
  }

  onTyping() {
    return json({ typing: true });
  }
}
```

socket wire controllers are stored in the same `controllers` directory as http controllers and follow the same conventions. a single controller can handle both http routes and socket events.

<a name="middleware"></a>

## middleware

socket events support the same middleware system as http routes. middleware functions receive `req` and `next`, and must call `next()` to proceed to the handler.

<a name="inline-middleware"></a>

### inline middleware

you can attach middleware to a single event by passing an array where the last element is the handler and all preceding elements are middleware references.

```javascript
Socket.on('admin:action', ['AuthMiddleware@requireAuth', 'AdminController@execute']);
```

<a name="grouped-middleware"></a>

### grouped middleware

the `Socket.group()` method applies shared middleware to multiple events at once.

```javascript
Socket.group({ middleware: 'AuthMiddleware@requireAuth' }, (auth) => {
  auth.on('profile:update', 'ProfileController@update');
  auth.on('profile:avatar', 'ProfileController@avatar');
});
```

you can also chain middleware using the `Socket.middleware()` method for a more fluent api.

```javascript
Socket.middleware('AuthMiddleware@requireAuth').group({}, (auth) => {
  auth.on('dashboard:refresh', 'DashboardController@refresh');
});
```

here is how socket events look in a real application:

```javascript
Socket.on('pair:status', 'auth.AuthController@wire_status').targets(['#qr-box']);

Socket.group({ middleware: ['AuthMiddleware@requireAuth'] }, (auth) => {
  auth.on('follow:toggle', 'app.FriendsController@toggle').targets(['#leaderboard-list', '#friends-list-container']);
  auth.on('friends:tab', 'app.FriendsController@friends_tab').targets(['#friends-list-container']);
  auth.on('playback:heartbeat', 'app.PlaybackController@handleHeartbeat');
});
```

<a name="responding-to-events"></a>

## responding to events

socket handlers use the same global response helpers available in http controllers. all responses are delivered over the socket connection.

<a name="rendering-html"></a>

### rendering html

the `render()` helper compiles a view template and sends the resulting html to the client. the framework morphs the html into the specified target element on the client side without a page refresh.

```javascript
Socket.on('feed:refresh', async () => {
  const posts = await Post.latest(20);
  return render('partials.feed', { posts });
});
```

the rendered html is sent as a `d-wire:render` event. the client side runtime parses it and morphs the target dom element, preserving focus state, input values, and scroll positions.

the framework uses payload hashing to prevent redundant dom updates. if the rendered html produces the same hash as the previous render for that target, the update is silently skipped.

<a name="sending-json"></a>

### sending json

the `json()` helper sends a json payload back to the client.

```javascript
Socket.on('stats:fetch', async () => {
  const count = await User.count();
  return json({ users: count });
});
```

<a name="redirects"></a>

### redirects

the `redirect()` helper sends a redirect instruction to the client. the browser will navigate to the specified url.

```javascript
Socket.on('session:expired', () => {
  return redirect('/login');
});
```

<a name="aborting"></a>

### aborting

the `abort()` helper sends an error response with a status code and optional message.

```javascript
Socket.on('admin:action', (req) => {
  if (!req.user?.isAdmin) {
    return abort(403, 'forbidden');
  }
});
```

the default status messages are `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests`, and `500 Internal Server Error`.

<a name="cookies"></a>

### cookies

you can set cookies from a socket handler using the `cookie()` helper. the cookies are sent alongside the response and the client side runtime applies them to the browser.

```javascript
Socket.on('theme:set', (req) => {
  cookie('theme', req.body.theme, { path: '/', sameSite: 'Lax' });
  return json({ ok: true });
});
```

<a name="target-restrictions"></a>

## target restrictions

you can restrict which dom target selectors an event is allowed to render into using the `targets()` chain method. if the client sends a target that is not in the allowed list, the event is silently rejected. a missing target is rejected the same way, so when `targets()` is set the client must always send one of the allowed targets.

```javascript
Socket.on('sidebar:update', 'SidebarController@render').targets('#sidebar');
Socket.on('panel:refresh', 'PanelController@render').targets(['#left-panel', '#right-panel']);
```

<a name="broadcasting"></a>

## broadcasting

the `Socket.broadcast()` method sends an event to all connected websocket clients. you can optionally exclude a specific connection (typically the sender).

```javascript
Socket.on('chat:send', (req) => {
  const message = { text: req.body.text, user: req.user.name };
  Socket.broadcast('chat:new', message, req.ws);
  return json({ sent: true });
});
```

the third argument is the websocket connection to exclude from the broadcast. passing the current `req.ws` prevents the sender from receiving their own message.

you can also call `Socket.broadcast()` and `Socket.setState()` directly from background jobs in `jobs/`. worker threads automatically relay socket events to the main process without requiring external brokers like redis.

```javascript
// inside any background job
Socket.broadcast('task:complete', { taskId: 42 });
Socket.setState('#task-status', { done: true });
```

<a name="targeted-delivery"></a>

## targeted delivery

when you need to send messages to specific clients instead of broadcasting to everyone, dframework provides targeted methods on the `Socket` facade. connections automatically track authenticated user identities and session ids upon connection and during authenticated socket requests.

<a name="sending-to-a-specific-user"></a>

### sending to a specific user

the `Socket.toUser()` method sends an event to all open websocket connections belonging to a user id or user model instance.

```javascript
// using numeric user id
Socket.toUser(42, 'notification:new', { text: 'you received a payment' });

// using model instance
Socket.toUser(user, 'notification:new', { text: 'profile updated' });

// push component state directly
Socket.toUserState(42, '#cart-count', { count: 3 });

// fluent chaining syntax
Socket.toUser(42).emit('notification:new', { text: 'order shipped' });
Socket.toUser(42).setState('#cart-count', { count: 3 });
```

<a name="sending-to-multiple-users"></a>

### sending to multiple users

the `Socket.toUsers()` method dispatches an event to a list of user ids or user model instances:

```javascript
// dispatch event to multiple users
Socket.toUsers([1, 2, 3], 'room:update', { active: true });

// push component state directly to multiple users
Socket.toUsersState([1, 2, 3], '#status', { online: true });

// fluent chaining syntax
Socket.toUsers([1, 2, 3]).emit('room:update', { active: true });
Socket.toUsers([1, 2, 3]).setState('#status', { online: true });
```

<a name="sending-to-a-session"></a>

### sending to a session

the `Socket.toSession()` method targets all connections matching a specific session id:

```javascript
// dispatch event to specific session
Socket.toSession(sessionId, 'session:revoked', { reason: 'logged in from new device' });

// push component state directly to specific session
Socket.toSessionState(sessionId, '#auth-panel', { authenticated: false });

// fluent chaining syntax
Socket.toSession(sessionId).emit('session:revoked', { reason: 'logged in from new device' });
Socket.toSession(sessionId).setState('#auth-panel', { authenticated: false });
```

<a name="fluent-targeting"></a>

### direct socket targeting

the `Socket.to()` helper targets a websocket instance directly:

```javascript
Socket.to(ws).emit('direct:message', { ok: true });
Socket.to(ws, 'direct:message', { ok: true });
Socket.to(ws).setState('#chat-box', { focused: true });
```

<a name="multi-guard-targeting"></a>

### multi guard targeting

if your application defines multiple authentication guards in `config/auth.js` (for example `web`, `admin`, `partner`), connections automatically track identities across all configured guards.

`Socket.toUser(id)` matches only the default guard user id, so users authenticated only on a non default guard receive nothing from it. use the `toGuardUser` family (or `Socket.guard(name)`) for non default guards:

```javascript
// target single user or multiple users through the guard scope
Socket.guard('admin').toUser(5, 'admin:alert', { text: 'server restart scheduled' });
Socket.guard('admin').toUsers([5, 6], 'admin:alert', { text: 'maintenance incoming' });

// fluent state updates scoped by guard
Socket.guard('admin').toUser(5).setState('#admin-panel', { status: 'maintenance' });
Socket.guard('admin').toUsers([5, 6]).setState('#admin-panel', { status: 'maintenance' });

// direct guard dispatch methods
Socket.toGuardUser('admin', 5, 'admin:alert', { text: 'server restart scheduled' });
Socket.toGuardUsers('admin', [5, 6], 'admin:alert', { text: 'server restart scheduled' });

// direct guard component state updates
Socket.toGuardUserState('admin', 5, '#admin-panel', { status: 'maintenance' });
Socket.toGuardUsersState('admin', [5, 6], '#admin-panel', { status: 'maintenance' });

// fluent chaining on direct guard methods
Socket.toGuardUser('admin', 5).emit('admin:alert', { text: 'server restart scheduled' });
Socket.toGuardUser('admin', 5).setState('#admin-panel', { status: 'maintenance' });
Socket.toGuardUsers('admin', [5, 6]).emit('admin:alert', { text: 'server restart scheduled' });
Socket.toGuardUsers('admin', [5, 6]).setState('#admin-panel', { status: 'maintenance' });
```

<a name="revoking-user-connections"></a>

### revoking user connections

the `Socket.revokeUser()` method immediately deauthenticates active socket connections for a user across all guards or a specific guard:

```javascript
// revoke user on all guards
Socket.revokeUser(userId);

// revoke user only on a specific guard
Socket.revokeUser(adminId, 'admin');
```

all targeted methods (`toUser`, `toUserState`, `toUsers`, `toUsersState`, `toSession`, `toSessionState`, `to`, `guard`, `toGuardUser`, `toGuardUserState`, `toGuardUsers`, `toGuardUsersState`, `revokeUser`) work seamlessly across http controllers, wire handlers, and background jobs.

<a name="the-socket-facade"></a>

## the socket facade

the `Socket` facade is available globally without imports and delegates all method calls to the application's `SocketRouter` instance.

```javascript
Socket.broadcast('orders.created', { orderId: 10 });
```

the facade exposes all methods: `on()`, `group()`, `middleware()`, `broadcast()`, `setState()`, `to()`, `toUser()`, `toUserState()`, `toUsers()`, `toUsersState()`, `toSession()`, `toSessionState()`, `guard()`, `toGuardUser()`, `toGuardUserState()`, `toGuardUsers()`, `toGuardUsersState()`, `revokeUser()`, and `liveNotify()`.

<a name="live-subscriptions"></a>

## live subscriptions

`Socket.liveNotify(table, action, changedData)` notifies clients subscribed to a table through `d-live` or `d-live-model`. it sends a `live:<table>` event to subscribed connections whose subscription filter matches `changedData`, carrying only the action name. model writes call this internally, and jobs can call it directly:

```javascript
Socket.liveNotify('posts', 'created', { id: 42, status: 'published' });
```

<a name="client-side-usage"></a>

## client side usage

the framework's frontend runtime provides a global `Socket` object on the `window` that manages the websocket connection.

<a name="connecting"></a>

### connecting

the websocket connection is established automatically when the spa router initializes. you can also connect manually.

```javascript
await Socket.connect();
```

the connection url defaults to `/ws` and automatically uses `wss:` on secure pages and `ws:` on insecure ones. the full uri is constructed from the current page's `location.host`.

the `Socket` frontend object is a global assigned on `window` when the client bundle initializes, so it is available everywhere, including plain page scripts. scoped scripts (`type="text/dspa"`, inline page scripts, and module scripts with `d-spa-scope`) additionally receive a scoped `Socket` binding through the scope object. the global is not scoped-only.

<a name="emitting-events"></a>

### emitting events

use `Socket.emit()` to send an event to the server. you can pass a data payload and an optional target selector.

```javascript
Socket.emit('chat:send', { text: 'hello world' });
```

```javascript
Socket.emit('dashboard:refresh', { filter: 'today' }, '#dashboard');
```

when a target is specified, the server handler's rendered output will be morphed into that specific dom element.

<a name="listening-for-events"></a>

### listening for events

use `Socket.on()` on the client side to listen for events pushed from the server.

```javascript
Socket.on('chat:new', (data) => {
  appendMessage(data.text, data.user);
});
```

for broadcast events, the callback receives the data payload directly.

<a name="origin-protection"></a>

## origin protection

> [!IMPORTANT]
> when an upgrade request carries an `Origin` header, the socket server validates it against `APP_URL` and immediately rejects mismatched origins to prevent cross site websocket hijacking (cswsh) attacks. requests with no `Origin` header at all are allowed: the check only runs when `Origin` is present, so non browser clients that send no origin are not rejected by this mechanism. do not rely on the origin check to keep non browser clients out.

in the `local` environment, local and lan origins (`localhost`, loopback, `.local` names, and private ranges) are allowed regardless of the configured url.

<a name="debug-mode"></a>

## debug mode

in the `local` environment with debug mode enabled, the socket router attaches detailed timing and query information to every response. the debugbar on the client side displays the elapsed time, executed queries, and request headers for each socket event, providing the same level of visibility as http requests.