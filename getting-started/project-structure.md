# project structure

- [introduction](#introduction)

- [the root directories](#the-root-directories)

  - [the config directory](#the-config-directory)
  - [the console directory](#the-console-directory)
  - [the controllers directory](#the-controllers-directory)
  - [the database directory](#the-database-directory)
  - [the jobs directory](#the-jobs-directory)
  - [the lang directory](#the-lang-directory)
  - [the middlewares directory](#the-middlewares-directory)
  - [the models directory](#the-models-directory)
  - [the native directory](#the-native-directory)
  - [the public directory](#the-public-directory)
  - [the routes directory](#the-routes-directory)
  - [the storage directory](#the-storage-directory)
  - [the views directory](#the-views-directory)

<a name="introduction"></a>

## introduction

dframework enforces a deterministic application layout. you cannot configure or modify the default directory structure. this rigidity ensures that every application built with the framework is instantly familiar to any developer and that the internal engine can optimize loading and compilation paths aggressively.

> \[!NOTE]
> the directory names are fixed, but a missing directory does not fail boot: missing `routes` and `config` directories simply load as empty.

<a name="the-root-directories"></a>

## the root directories

<a name="the-config-directory"></a>

### the config directory

the `config` directory holds all of your configuration files. each file exports a default object mapped to its filename namespace.

```javascript
// config/app.js
import { Env } from 'dframework';

export default {
  name: Env.value('APP_NAME', 'dframework'),
  env: Env.value('APP_ENV', 'production'),
  debug: Env.value('APP_DEBUG', false),
  url: Env.value('APP_URL', 'http://localhost'),
  port: Env.value('APP_PORT', 8250),
  locale: Env.value('APP_LOCALE', 'en'),
  key: Env.value('APP_KEY'),
  hashFields: (Env.value('HASH_FIELDS') || 'password').split(',').map(s => s.trim()).filter(Boolean),

  maxBodySize: Env.value('MAX_BODY_SIZE', 1),
  maxUploadSize: Env.value('MAX_UPLOAD_SIZE', 50),

  shield: Env.value('SHIELD_ENABLED', false),

  queue: {
    maxWorkers: Env.value('QUEUE_MAX_WORKERS', 4),
  },
};
```

```javascript
// config/tls.js
import { Env } from 'dframework';

export default {
  cert: Env.value('TLS_CERT'),
  key: Env.value('TLS_KEY'),
  ca: Env.value('TLS_CA'),
  redirect: Env.value('TLS_REDIRECT', true),
};
```

```javascript
// config/auth.js
export default {
  model: 'User',

  // default: 'web',
  // guards: {
  //   web: {
  //     model: 'User',
  //     sessionKey: 'userId'
  //   },
  //   admin: {
  //     model: 'Admin',
  //     sessionKey: 'adminId'
  //   }
  // }
};
```

```javascript
// config/database.js
import { Env } from 'dframework';

export default {
  driver: Env.value('DB_DRIVER', 'mysql'),
  host: Env.value('DB_HOST', 'localhost'),
  port: Env.value('DB_PORT', 3306),
  user: Env.value('DB_USER', 'root'),
  pass: Env.value('DB_PASS', ''),
  name: Env.value('DB_NAME', 'dframework'),
  connectionLimit: Env.value('DB_CONNECTION_LIMIT', 10),
  maxIdle: Env.value('DB_MAX_IDLE', 5),
  idleTimeout: Env.value('DB_IDLE_TIMEOUT', 60000),
};
```

```javascript
// config/session.js
import { Env } from 'dframework';

export default {
  driver: Env.value('SESSION_DRIVER', 'memory'),
  cookie: Env.value('SESSION_COOKIE', 'sid'),
  lifetime: Env.value('SESSION_LIFETIME', 120),
  domain: Env.value('SESSION_DOMAIN', null),
  path: Env.value('SESSION_PATH', '/'),
  same_site: Env.value('SESSION_SAME_SITE', 'Lax'),
  http_only: Env.value('SESSION_HTTP_ONLY', true),
  secure: Env.value('SESSION_SECURE', null),
};
```

```javascript
// config/storage.js
import { Env } from 'dframework';

export default {
  disks: {
    local: {
      root: Env.value('STORAGE_ROOT', './storage/local'),
    },
    public: {
      root: Env.value('STORAGE_PUBLIC', './storage/public'),
    },
    secure: {
      root: './storage/secure',
      encryptionKey: Env.value('APP_KEY'),
    },
  },
};
```

```javascript
// config/native.js
export default {
  name: null,
  index: null,
  fallback: 'native/static/index.html',
  identifier: 'com.dframework.app',
  version: '1.0.0',
  build: 1,
  icon: { source: 'native/assets/icon.png', background: '#ffffff', padding: 0 },
  splash: { enabled: true, background: '#0a0a0a', icon: 'native/assets/icon.png', iconSize: 0.3, fadeOut: 300 },
  theme: { statusBar: 'light', primary: '#d3ac5f', background: '#0a0a0a', navigationBar: '#0a0a0a', safeArea: true },
  ios: { orientation: 'all', statusBarHidden: false },
  android: { orientation: 'unspecified', minSdk: 24, targetSdk: 34, permissions: ['INTERNET'] },
  desktop: { width: 1280, height: 720, resizable: true, minWidth: 800, minHeight: 600, titleBarStyle: 'default' },
};
```

```javascript
// config/tracking.js
import { Env } from 'dframework';

export default {
  mode: Env.value('TRACKING_MODE', 'off'),
  sinks: {
    file: {
      enabled: Env.value('TRACKING_FILE_ENABLED', false),
      path: Env.value('TRACKING_FILE_PATH', 'storage/framework/tracking/requests.ndjson'),
    },
    otlp: {
      enabled: Env.value('TRACKING_OTLP_ENABLED', false),
      endpoint: Env.value('OTEL_EXPORTER_OTLP_ENDPOINT', 'http://localhost:4318/v1/traces'),
      serviceName: Env.value('OTEL_SERVICE_NAME', 'dframework-app'),
    },
  },
};
```

<br />

### the console directory

background tasks and scheduling definitions are located in the `console` directory. the framework looks specifically for the schedule definition file here to configure recurring jobs and background workers. custom commands are also registered here.

```javascript
// console/Schedule.js
export default function (scheduler) {
  scheduler.command('CleanupExpiredSessions').daily();
}
```

<a name="the-controllers-directory"></a>

### the controllers directory

the `controllers` directory contains the classes that handle your incoming request logic. controllers organize your behavior into methods that are invoked automatically by the router. there is no base controller class to extend. arguments like the request and response objects are entirely optional if your logic does not require them.

```javascript
// controllers/IndexController.js
export default class IndexController {
  index() {
    return render('index');
  }
}
```

<a name="the-database-directory"></a>

### the database directory

the `database` directory holds all of your database related files including your migrations and seeders. the framework utilizes this directory when executing schema building commands allowing you to track database changes across environments.

```javascript
// database/migrations/2026_01_01_000000_create_users_table.js
export async function up() {
  await Schema.create('users', table => {
    table.increments();
    table.string('email').unique();
    table.string('password');
    table.timestamps();
  });
}

export async function down() {
  await Schema.dropIfExists('users');
}
```

```javascript
// database/seeders/DatabaseSeeder.js
export async function run() {
  await table('users').insert({
    email: 'admin@example.com',
    password: 'password' // passwords are automatically hashed
  });
}
```

<a name="the-jobs-directory"></a>

### the jobs directory

the `jobs` directory houses background job classes executed asynchronously by worker threads. every job class exports a default class with a `handle(payload)` method and is dispatched throughout the application via `Job.dispatch()`.

```javascript
// jobs/SendWelcomeEmailJob.js
import User from '../models/User.js';

export default class SendWelcomeEmailJob {
  async handle(payload) {
    const user = await User.find(payload.userId);
    await Mail.to(user.email).send('welcome', { name: user.name });
  }
}
```

<a name="the-lang-directory"></a>

### the lang directory

localization strings and translation dictionaries are stored in the `lang` directory. these are typically stored as json files inside locale specific folders. the framework automatically loads these files to provide multilingual support across your application and view templates.

```json
// lang/en/common.json
{
  "welcome": "welcome to dframework",
  "login": "log in to your account"
}
```

<a name="the-middlewares-directory"></a>

### the middlewares directory

the `middlewares` directory contains classes that filter and inspect http requests entering your application. you define custom logic here to enforce authentication rate limiting and request manipulation before it reaches your controllers.

```javascript
// middlewares/EnsureAuth.js
export default class EnsureAuth {
  handle(req, res, next) {
    if (!Auth.check()) return abort(401);
    return next();
  }
}
```

<a name="the-models-directory"></a>

### the models directory

your active record entities reside in the `models` directory. the framework relies on this exact location to dynamically resolve models during authentication flows. route parameters are plain decoded strings on `req.params`: the framework does not resolve them into model instances, so load records yourself in the controller. models represent the single source of truth for your database schema abstractions.

```javascript
// models/User.js
import { Model } from 'dframework';

export default class User extends Model {
  // model definition
}
```

<a name="the-native-directory"></a>

### the native directory

the `native` directory contains code specifically required for integrating the web application into native mobile and desktop environments. the framework handles native compilation and asset injection utilizing this directory to bridge web views with native device capabilities.

`assets/`, `static/`, `plugins/`, and the template files inside `native/runtimes/<platform>/` are the user editable sources inside `native/`, together with [`config/native.js`](#the-config-directory). `native/runtimes/<platform>` is the only project runtime copy: injection still owns and rewrites some files in it (generated bridge/polyfill, `Plugins.*` dispatchers, per platform static copies, icon outputs, and identity/shell files such as `Info.plist`, `AndroidManifest.xml`, and `build.gradle`), so never edit those; edit the remaining template files directly and your edits persist across simulate and build. `native/builds/` holds compiled binaries, and the default project gitignore excludes both directories. a manifest at `native/runtimes/<platform>/.dframework-runtime.json` records the template hashes (never hand edit it), and `dstrn native:update` reconciles your edits with the shipped templates: untouched files refresh, modified files stay and are reported as conflicts when upstream also changed (exit 1), new upstream files are copied in (an existing different local file is a conflict), upstream deleted files you did not touch are removed (a deleted file you modified is kept and reported as a conflict), and missing files you deleted are reported rather than silently restored. see [runtime lifecycle](../going-native/getting-started.md#runtime-lifecycle).

<a name="the-public-directory"></a>

### the public directory

static assets and public facing files belong in the `public` directory. the internal web server is capable of serving these files directly during local development. in production environments this directory acts as the root for your web server configuration.

<a name="the-routes-directory"></a>

### the routes directory

the `routes` directory is the entry point for all incoming requests. the framework automatically reads and registers all routing definitions found within this folder. you define your web endpoints and application logic mappings here. there is no need to manually import these files elsewhere as the framework handles discovery during the boot process.

```javascript
// routes/web.js
Route.get('/', 'HomeController@index');
```

<a name="the-storage-directory"></a>

### the storage directory

the `storage` directory is reserved for application generated files. this includes cached views temporary hot reloading data and user uploaded content. the framework automatically manages the internal structure of this directory and maintains a public symbolic link for accessible uploads.

<a name="the-views-directory"></a>

### the views directory

the `views` directory contains all frontend templates. the internal view compiler statically analyzes and optimizes these templates during the production build pipeline. you cannot place templates outside this directory as the compilation engine specifically targets this path.

```blade
<!-- views/welcome.d -->
@extends('layouts.app')

@section('content')
  <div>welcome to dframework</div>
@endsection
```