# request lifecycle

- [introduction](#introduction)
- [single application instance](#single-application-instance)
- [lifecycle overview](#lifecycle-overview)

  - [the fast path](#the-fast-path)
  - [the request pipeline](#the-request-pipeline)
  - [static files and assets](#static-files-and-assets)
  - [routing and middleware](#routing-and-middleware)
  - [dispatching to controllers](#dispatching-to-controllers)

<a name="introduction"></a>

## introduction

understanding how requests flow through dframework is critical for building predictable applications. the framework operates as a closed loop. every incoming http request is intercepted parsed and routed internally by the framework engine. you do not need to configure external web servers for basic request handling during development.

<a name="single-application-instance"></a>

## single application instance

dframework enforces a single application instance per node process. the application container manages process level singletons including configuration, storage disks, database connection pools, and loggers.

attempting to instantiate multiple application instances concurrently within the same process throws an error.

application properties such as `db`, `queue`, `router`, and `logger` are read only after construction. configure the logger through the application options instead of replacing it afterwards.

<a name="lifecycle-overview"></a>

## lifecycle overview

when a request enters the application it first hits the central application handler. the handler boots the application if necessary and hands the request to the request pipeline.

<a name="the-fast-path"></a>

### the fast path

static routes registered on the router are compiled into `.rc` handlers during application startup in production, without requiring a manual build step. when the request pipeline hands the request to the router, the router checks the compiled static routing table first. a matching static route runs its compiled handler directly, and sync handlers stay synchronous. the framework only pays for request context storage when a handler actually yields. requests without a static match fall through to dynamic route matching.

```javascript
// conceptual shape of the router fast path
const route = routingTable.match(req.method, req.path);
if (route) return route.handler(req, res);
return dispatchDynamic(req, res);
```

<a name="the-request-pipeline"></a>

### the request pipeline

if the fast path is not applicable the request enters the request pipeline. the pipeline is a specialized component that evaluates the request against internal stages before it ever reaches your application logic.
it first checks if the request is asking for internal assets like the debug bar or the shield security scripts. if a match is found the pipeline serves the asset directly from memory.

<a name="static-files-and-assets"></a>

### static files and assets

next the pipeline evaluates static files. if static file serving is enabled the pipeline checks the `public` directory. if a valid file exists it streams the file back to the client with the appropriate caching headers. if the request does not match any static files the pipeline hands control over to the application router.

> [!NOTE]
> during local development the internal server acts as a fully capable static file server. in production it is recommended to let nginx or a cdn handle static assets.

<a name="routing-and-middleware"></a>

### routing and middleware

the router is the core decision making engine. it receives the raw request wraps it in a managed request context and matches the url against your defined routes.

once a route is matched the router begins processing middleware. middleware forms an execution chain that the request must pass through. if any middleware aborts or returns a response the chain halts immediately and the response is sent back to the client.

<a name="dispatching-to-controllers"></a>

### dispatching to controllers

finally if all middleware passes the request reaches your designated controller. controllers in the framework are simple classes defining async methods. arguments like the request and response are optional making your business logic extremely clean. the result is then transformed into a managed response object which is ultimately flushed back to the client completing the lifecycle.

```javascript
// controllers/UserController.js
export default class UserController {
  async show(req) {
    const user = await User.find(req.params.id);
    
    // the json response is flushed directly back to the client
    return json({ user });
  }
}
```