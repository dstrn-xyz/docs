# getting started

- [meet dframework](#meet-dframework)

  - [why dframework?](#why-dframework)

- [requirements](#requirements)

- [creating an application](#creating-an-application)

  - [installing the framework](#installing-the-framework)
  - [initializing a project](#initializing-a-project)
  - [booting the runtime](#booting-the-runtime)

- [your first hour](#your-first-hour)

- [your first page](#your-first-page)

- [your first model](#your-first-model)

- [configuration in 30 seconds](#configuration-in-30-seconds)

- [where to go next](#where-to-go-next)

<a name="meet-dframework"></a>

## meet dframework

dframework represents an uncompromising approach to application development. it prioritizes architectural coherence over flexibility and assumes total control over the request lifecycle. there are no competing paradigms or interchangeable layers. the framework is the application.

<a name="why-dframework"></a>

### why dframework?

modern development increasingly relies on fragmented tooling layered abstractions and interchangeable architectures. this creates configuration fatigue and architectural inconsistency. the framework takes the opposite approach by enforcing a strict integrated environment.

that tradeoff is explicit and worth knowing before you adopt it:

- routing, rendering, components, styling, assets, state, compilation, transport and native runtimes are one system. there is no partial adoption of the web stack and no third party plugin marketplace.
- directory structure, lifecycle behavior and conventions are enforced. when the framework changes direction, applications migrate forward instead of being carried by compatibility layers.
- in exchange, a new project has no architectural decisions left to make, and the framework can optimize the full request lifecycle as one runtime.

<a name="requirements"></a>

## requirements

dframework requires node >= 22.

two version details matter before you start:

- the built in sqlite driver needs node >= 22.5 (it uses `node:sqlite`). on some supported versions that module is behind the `--experimental-sqlite` flag; the `dstrn` cli adds it automatically to the child processes it spawns (`serve` worker, `simulate`, `test`), while in process commands (`migrate`, `tinker`, `queue:work`, production `serve`) need `NODE_OPTIONS=--experimental-sqlite` there or node >= 22.13. older node releases cannot use sqlite at all.
- the native transport addon is prebuilt and tested for node 22, 23, 24, 25 and 26 on macos (arm64 and x64), linux (arm64 and x64, glibc only, musl targets such as alpine build from source on the target machine), and windows x64 only (win32 arm64 is not supported). on any other node version or platform the framework automatically falls back to the node http transport with a warning at boot that names the reason (missing addon, load failure, abi mismatch, or wrong exports). nothing breaks, but the native performance characteristics in the benchmarks do not apply on the fallback. setting `app.transport` to `'native'` makes boot throw instead of falling back when the addon is unusable.

<a name="creating-an-application"></a>

## creating an application

<a name="installing-the-framework"></a>

### installing the framework

install the framework package globally via npm. this provides the `dstrn` command line tool used to initialize and manage applications. the full command reference, including `advisor`, `dispatch`, `drop`, `logs:clear`, `migrate:squash`, `queue:status`, `schedule:list`, `native:status`, `make:plugin`, and `make:test`, is in the [cli documentation](../other/cli.md).

```bash
npm install -g @dstrn/framework
```

<a name="initializing-a-project"></a>

### initializing a project

generate a new application and enter it:

```bash
dstrn init myapp
cd myapp
```

init scaffolds the base project, copies `.env.example` to `.env`, and generates an `APP_KEY` for you. the scaffold defaults to sqlite (`DB_DRIVER=sqlite`, database file at `database/database.sqlite`), so the project runs end to end with no external services. mysql and postgres remain available by changing `DB_DRIVER` (see [configuration](./configuration.md#config-database) and the [database docs](../database/database.md)).

<a name="booting-the-runtime"></a>

### serving the runtime

start the application server:

```bash
dstrn serve
```

open the url printed in your terminal. the scaffold serves the home page at the root route. if the url does not respond, check the terminal output first: the framework logs a warning at boot only when it falls back to the node http transport (a successful native choice logs nothing extra beyond a debug level addon version line) and it logs any configuration errors at boot.

<a name="your-first-hour"></a>

## your first hour

before writing application code, run the environment check once in the new project:

```bash
dstrn doctor
```

it prints one line per check and each failure comes with the exact command that fixes it:

- node version. status compares your node release against the engines range of the installed framework package. if it flags your version, install a supported release (for example `nvm install 22`).
- sqlite flag. the built in sqlite driver needs `--experimental-sqlite` only on node 22.5 through 22.12 and 23.0 through 23.3; later 22 and 23 minors need no flag. the `dstrn` cli adds it to the child processes it spawns, while in process commands (such as `migrate`, `migrate:status`, `migrate:rollback`, `migrate:squash`, `seed`, `drop`, `advisor`, `tinker`, `queue:work`, production `serve`) need it from the environment: `NODE_OPTIONS=--experimental-sqlite dstrn migrate`.
- `APP_KEY`. init generates one. if it is missing, run `dstrn key:generate`.
- native addon. the prebuilt transport addon sits at `dfws/dfws_<platform>_<arch>_<abi>.node` inside the installed package. when it is missing the framework falls back to the node http transport and warns at boot, but boot fails when `app.transport` is explicitly `native`. reinstall to rerun the download: `npm install` in the project for a local copy, `npm install -g @dstrn/framework` for the global cli.
- template cache. init copies the base project from a cached copy at `~/.dframework/templates/v<version>/` (under `DFRAMEWORK_CACHE_DIR` when set), and a cache missing its marker or `package.json` is refetched automatically. reinstalling the framework package only refetches when the marker or `package.json` is already missing, so for a corrupt cache whose marker is still present, delete that directory and scaffold into a fresh directory with `dstrn init <name>` (init refuses a non-empty target).

doctor also reports which transport boot uses (native addon or http fallback). it covers installation and environment only: `dstrn architecture` checks application architecture and `dstrn native:doctor` checks the platform toolchains. run those when the checklist is clean but something still fails.

<a name="your-first-page"></a>

## your first page

now add a page of your own: a greeting page at `/hello/:name` that says hello to whatever name appears in the url. every block below is a complete file (or a complete line to append), so you can copy each one exactly as written.

1. append this line to `routes/web.js`. a route says which incoming urls one controller method answers. `:name` captures one url segment as a parameter, so this line matches `/hello/anything`:

```javascript
Route.get('/hello/:name', 'GreetingController@hello');
```

2. create `controllers/GreetingController.js` with exactly this content. a controller is a plain class. the framework creates it and calls the method named in the route. the method receives the request as `req`, and the captured segment is available decoded at `req.params.name`. `render(view, data)` renders a view with that data and *returns* the response; controllers never write to the response object directly:

```javascript
export default class GreetingController {
  hello(req) {
    return render('greeting', { name: req.params.name });
  }
}
```

3. create `views/greeting.d` with exactly this content. a `.d` file is the html template. `@extends` fills the shared layout, `@section('content')` provides the part the layout marks with `@yield('content')`, and `{{ name }}` prints the value html escaped, so text from the url can never inject markup into the page:

```html
@extends('layouts.main')

@section('title')
hello
@endsection

@section('content')
<h1>hello {{ name }}</h1>
<p>this page came from your new route, controller and view.</p>
@endsection
```

4. open `/hello/world` on the url printed at startup. you should see a heading that says "hello world". change the name in the url and the greeting follows, because the captured segment flows url → route parameter → controller → view data → escaped output. in local mode the server picks up new and edited files without a restart.

that is the whole pattern for every page: route, controller, view. routing details, including parameters, constraints, groups and named routes, are in the [routing docs](../fundamentals/routing.md). controller conventions are in the [controllers docs](../fundamentals/controllers.md), and the full view syntax is in the [views docs](../fundamentals/views.md).

<a name="your-first-model"></a>

## your first model

next, list posts from a real table. a model is the active record class you query in code, and a migration is the file that creates its table. you will create every file yourself below; none of this exists in the scaffold yet.

1. generate a migration and a model. the generators write stub files so you edit them instead of typing boilerplate. `make:migration` creates a timestamped file in `database/migrations/`, and `make:model` creates `models/Post.js`:

```bash
dstrn make:migration create_posts_table
dstrn make:model Post
```

2. replace the whole content of the generated migration file (`database/migrations/<timestamp>_create_posts_table.js`) with this. `up()` runs when you migrate and creates the table; `down()` runs on rollback and removes it. the `Schema` builder describes each column: an auto incrementing `id`, a required `title`, a nullable `body`, and `created_at`/`updated_at` timestamps:

```javascript
export async function up() {
  await Schema.create('posts', table => {
    table.increments();
    table.string('title').notNullable();
    table.text('body');
    table.timestamps();
  });
}

export async function down() {
  await Schema.dropIfExists('posts');
}
```

3. replace the whole content of `models/Post.js` with this. the class says which table the model maps to, and `guarded` lists columns that mass assignment may never set:

the package entry point has no default export, imports are named only, as in `import { Model } from 'dframework'`:

```javascript
import { Model } from 'dframework';

export default class Post extends Model {
  static table = 'posts';
  static guarded = ['id'];
}
```

4. run the migration. this executes the pending `up()` and creates the table. with the sqlite scaffold default the database file at `database/database.sqlite` is created automatically, including its directory, and no database server is required:

```bash
dstrn migrate
```

5. show the posts. first append this route to `routes/web.js`, which answers the url `/posts`:

```javascript
Route.get('/posts', 'PostsController@index');
```

then create `controllers/PostsController.js` with exactly this content. `Post.query()` starts a query on the model, `orderBy('created_at', 'desc')` sorts newest first, and `get()` runs it and returns rows as `Post` instances:

```javascript
import Post from '../models/Post.js';

export default class PostsController {
  async index() {
    const posts = await Post.query().orderBy('created_at', 'desc').get();
    return render('posts', { posts });
  }
}
```

and create `views/posts.d` with exactly this content. `@forelse` loops over the posts and prints the `@empty` branch when there are none, which is the state you are in right after migrating:

```html
@extends('layouts.main')

@section('title')
posts
@endsection

@section('content')
<h1>posts</h1>
<ul>
@forelse (posts as post)
  <li>{{ post.title }}</li>
@empty
  <li>no posts yet</li>
@endforelse
</ul>
@endsection
```

6. open `/posts` on the url printed at startup. you should see the heading "posts" and the line "no posts yet". the page is live against a real table; adding rows later (see the [models docs](../database/models.md)) makes their titles appear here newest first.

migrations, the query builder, relationships, factories and seeders are covered in the [database docs](../database/database.md), starting with [migrations](../database/migrations.md) and [models](../database/models.md).

<a name="configuration-in-30-seconds"></a>

## configuration in 30 seconds

you rarely need to touch configuration to ship the basics:

- `.env` holds environment values and is parsed on startup. init already created it from `.env.example` and generated `APP_KEY`. run `dstrn key:generate` any time you want a fresh key.
- `config/*.js` files read those values with `Env.value()` and are the only configuration surface. hot reload applies changes in local mode.
- empty env values are empty strings, not unset. a few options treat empty as "automatic" (for example `SESSION_SECURE`, which enables secure cookies outside local environments when left empty), and the [configuration page](./configuration.md) documents which ones.
- `APP_DEBUG=true` plus a local or testing environment enables the debugbar and verbose errors. keep both off in production.

the full reference for every config file is the [configuration page](./configuration.md).

<a name="where-to-go-next"></a>

## where to go next

- [project structure](./project-structure.md): what every scaffold directory is for
- [routing](../fundamentals/routing.md) and [controllers](../fundamentals/controllers.md): request handling end to end
- [requests](../fundamentals/requests.md) and [responses](../fundamentals/responses.md): input, validation helpers, cookies, redirects
- [views](../fundamentals/views.md): templates, components and assets
- [database](../database/database.md): migrations, models, query builder, storage
- [frontend spa router](../frontend/spa-router.md): client navigation, reactivity, components and the design system
- [jobs and queues](../asynchronous/jobs-and-queues.md) and [websockets](../asynchronous/websockets.md): background work and realtime
- [security](../security/security.md): sessions, authentication, csrf, rate limiting and shield
- [native apps](../going-native/getting-started.md): ios, android and desktop builds from the same codebase
- [typescript projects](./typescript.md): optional typescript in controllers, models, middleware, jobs and more
