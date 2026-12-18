# configuration

- [introduction](#introduction)

- [environment file](#environment-file)

- [config files](#config-files)

  - [config/app.js](#config-app)
  - [config/tls.js](#config-tls)
  - [config/auth.js](#config-auth)
  - [config/database.js](#config-database)
  - [config/session.js](#config-session)
  - [config/storage.js](#config-storage)
  - [config/socket.js](#config-socket)
  - [config/native.js](#config-native)
  - [config/view.js](#config-view)
  - [config/tracking.js](#config-tracking)
  - [config/queue.js](#config-queue)
  - [config/mail.js](#config-mail)

- [accessing configuration values](#accessing-configuration-values)

- [accessing environment values](#accessing-environment-values)

- [hot reloading configuration](#hot-reloading-configuration)

- [configuration validation](#configuration-validation)

<a name="introduction"></a>

## introduction

all application configuration lives in two places: the `.env` file at the project root and the `config` directory. the `.env` file holds environment specific values such as secrets and database credentials. the `config` directory holds structured javascript files that read from the environment and expose typed values to the rest of the application. the framework loads both automatically at boot.

<a name="environment-file"></a>

## environment file

the `.env` file sits at the root of your project and contains raw environment variable assignments. you copy the provided `.env.example` to `.env` and fill in your values. the `.env` file is never committed to version control.

parsing rules worth knowing upfront:

- unquoted values convert `true`/`false` to booleans, `null` to null, and plain integers to numbers. an all digit password therefore arrives as a number unless you quote it.
- empty values are empty strings, not unset variables. most options document empty as automatic behavior, but a value that must be truly absent should be omitted rather than left blank.
- single quoted values are literal. double quoted values interpret `\n`, `\r` and `\t` escapes.
- inline comments after unquoted values (`KEY=value # note`) are stripped.
- an optional `export ` prefix is accepted (`export KEY=value` loads like `KEY=value`).
- a double quoted value may span multiple lines. the value ends at the closing quote, and scanning stops at the next entry shaped line so following keys are never swallowed.
- only safe integers convert to numbers. a digit string outside the safe integer range stays text, decimal values are never converted, and a digit string with a leading zero (such as `00123`) stays a string so codes survive intact.
- the loaded file is chosen deterministically from the host process `APP_ENV` variable: when the host sets `APP_ENV=testing` only `.env.testing` is loaded and `.env` is ignored completely, and for every other host value only `.env` is loaded. setting `APP_ENV=testing` only inside `.env` does not switch the file, because the file must be chosen before it can be read. app boot, the cli kernel, job workers, and the test runner all use this same rule.
- quoted values only lose their quotes when the closing quote ends the line or is followed by a comment. a quote in the middle of a value is kept literally.
- variables already present in the host environment take precedence over the `.env` file. when both define the same key, the file value is ignored.

node version support is part of configuration too: engines require node >= 22, the sqlite driver requires node >= 22.5 and is flag gated (`--experimental-sqlite`) on some supported versions (the `dstrn` cli adds the flag automatically to spawned child processes on affected versions; in process commands need `NODE_OPTIONS=--experimental-sqlite` there), and native transport prebuilds ship for node 22, 23, 24, 25 and 26 (tested). prebuilds cover darwin arm64 and x64, linux arm64 and x64 (glibc only, musl targets build from source), and win32 x64 only. on unsupported versions the framework falls back to the node http transport at boot with a warning instead of failing, unless `app.transport` is set to `'native'`, which throws at boot when the addon is missing or unusable. binary downloads over tls carry no checksum manifest and are not verified against one. the addon exports a `version` string the framework logs at debug level when present.

```bash
APP_NAME=dframework
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost
APP_HOST=null
APP_PORT=8250
APP_LOCALE=en
APP_KEY=
APP_TRANSPORT=null
HASH_FIELDS=password

MAX_BODY_SIZE=1
MAX_UPLOAD_SIZE=50
TRUST_PROXY=false

SHIELD_ENABLED=false
SHIELD_DIFFICULTY=4
SHIELD_THRESHOLD=70

MAX_COMPILED_CACHE_SIZE=500
MAX_TEMPLATE_SOURCE_CACHE_SIZE=500

STATIC_FILE_CACHE_MAX_FILES=100
STATIC_FILE_CACHE_MAX_SIZE=1048576
STATIC_FILE_CACHE_MAX_TOTAL_BYTES=33554432

OPTIMIZE_CSS=true

TLS_CERT=null
TLS_KEY=null
TLS_CA=null
TLS_REDIRECT=true

QUEUE_MAX_WORKERS=4
QUEUE_TIMEOUT=60000
QUEUE_SHUTDOWN_TIMEOUT=30000

DB_DRIVER=sqlite
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASS=
DB_NAME=database/database.sqlite

SESSION_DRIVER=memory
SESSION_COOKIE=sid
SESSION_LIFETIME=120
SESSION_DOMAIN=null
SESSION_PATH=/
SESSION_SAME_SITE=Lax
SESSION_HTTP_ONLY=true
SESSION_SECURE=null
SESSION_MAX_SESSIONS=10000

STORAGE_ROOT=./storage/local
STORAGE_PUBLIC=./storage/public
```

the framework parses this file on startup. unquoted integer strings (such as `8250` or `-5`) are cast to safe integers. unquoted values of `true`, `false`, and `null` are cast to their boolean and null primitives. quoted values (wrapped in single or double quotes) are always preserved strictly as strings, protecting numeric passwords, hashes, tokens, or strings with leading zeros from being coerced. values are immediately available via `Env.value()` throughout your config files.

> \[!IMPORTANT]
> if you change the `.env` file while the application is running in the `local` environment the framework will restart the server entirely to pick up the new values.

<a name="config-files"></a>

## config files

each file in the `config` directory exports a default plain object and uses `Env.value()` to pull values from the environment. the filename becomes the configuration namespace used for all dot notation lookups throughout the application.

<a name="config-app"></a>

### config/app.js

the primary configuration file defines the core runtime behavior of the application.

```javascript
// config/app.js
import { Env } from 'dframework';

export default {
  name: Env.value('APP_NAME', 'dframework'),
  env: Env.value('APP_ENV', 'production'),
  debug: Env.value('APP_DEBUG', false),
  url: Env.value('APP_URL', 'http://localhost'),
  host: Env.value('APP_HOST', null),
  port: Env.value('APP_PORT', 8250),
  locale: Env.value('APP_LOCALE', 'en'),
  basePath: Env.value('APP_BASE_PATH', null),
  langPath: Env.value('APP_LANG_PATH', null),
  key: Env.value('APP_KEY'),
  hashFields: (Env.value('HASH_FIELDS') || 'password').split(',').map(s => s.trim()).filter(Boolean),

  maxBodySize: Env.value('MAX_BODY_SIZE', 1),
  maxUploadSize: Env.value('MAX_UPLOAD_SIZE', 50),
  trustProxy: Env.value('TRUST_PROXY', false),
  transport: Env.value('APP_TRANSPORT', null),

  shield: Env.value('SHIELD_ENABLED', false),
  shield_difficulty: Env.value('SHIELD_DIFFICULTY', 4),
  shield_threshold: Env.value('SHIELD_THRESHOLD', 70),

  maxCompiledCacheSize: Env.value('MAX_COMPILED_CACHE_SIZE', 500),
  maxTemplateSourceCacheSize: Env.value('MAX_TEMPLATE_SOURCE_CACHE_SIZE', 500),

  staticFileCache: {
    maxFiles: Env.value('STATIC_FILE_CACHE_MAX_FILES', 100),
    maxSize: Env.value('STATIC_FILE_CACHE_MAX_SIZE', 1024 * 1024),
    maxTotalBytes: Env.value('STATIC_FILE_CACHE_MAX_TOTAL_BYTES', 32 * 1024 * 1024),
  },

  css: {
    optimize: Env.value('OPTIMIZE_CSS', true),
    safelist: [],
  },

  queue: {
    maxWorkers: Env.value('QUEUE_MAX_WORKERS', 4),
    timeout: Env.value('QUEUE_TIMEOUT', 60000),
    bootstrapTimeout: Env.value('QUEUE_BOOTSTRAP_TIMEOUT', 30000),
    shutdownTimeout: Env.value('QUEUE_SHUTDOWN_TIMEOUT', 30000),
  },
};
```

<a name="config-tuning"></a>

| key                             | env variable                        | accepted values                                | default                                      | description                                                                          |                                                                 |
| ------------------------------- | ----------------------------------- | ---------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `name`                          | `APP_NAME`                          | string                                         | `'dframework'`                               | application name, used as the native display name fallback when `native.name` is unset |                                                                 |
| `env`                           | `APP_ENV`                           | `'production' \| 'local' \| 'testing'`         | `'production'`                               | runtime environment mode                                                             |                                                                 |
| `debug`                         | `APP_DEBUG`                         | boolean (`true \| false`)                      | `false`                                      | enables detailed error diagnostic traces in local or testing mode                     |                                                                 |
| `url`                           | `APP_URL`                           | string (valid url)                             | `'http://localhost'`                         | base url for links redirects and cli banners                                         |                                                                 |
| `host`                          | `APP_HOST`                          | string                                         | null (e.g. `'0.0.0.0'`, `'127.0.0.1'`, null) | `null`                                                                               | host address to bind http server (null binds to all interfaces) |
| `port`                          | `APP_PORT`                          | integer (1 to 65535)                           | `8250`                                       | tcp port number for the http server                                                  |                                                                 |
| `locale`                        | `APP_LOCALE`                        | string (iso language code e.g. `'en'`, `'fr'`) | `'en'`                                       | default language for view localization                                               |                                                                 |
| `basePath`                      | `APP_BASE_PATH`                     | string (directory path) \| null                | `process.cwd()`                              | custom root directory for controllers jobs and middlewares                           |                                                                 |
| `langPath`                      | `APP_LANG_PATH`                     | string (directory path) \| null                | `null` (resolves to `lang` under base path)  | custom directory containing localization dictionaries                                |                                                                 |
| `key`                           | `APP_KEY`                           | string (non empty, no minimum length enforced) | none (required in production)                | application secret used for session signing and hashing. `dstrn key:generate` writes a fresh 64 character hex key, replaces the first `APP_KEY` line, drops later duplicates, and keeps the `.env` file at mode `0600` |                                                                 |
| `hashFields`                    | `HASH_FIELDS`                       | array of strings (comma separated in env)      | `['password']`                               | request parameters automatically hashed during database operations                   |                                                                 |
| `maxBodySize`                   | `MAX_BODY_SIZE`                     | integer (megabytes)                            | `1`                                          | maximum incoming request payload body size in mb                                     |                                                                 |
| `maxUploadSize`                 | `MAX_UPLOAD_SIZE`                   | integer (megabytes)                            | `50`                                         | maximum multipart file upload payload size in mb                                     |                                                                 |
| `trustProxy`                    | `TRUST_PROXY`                       | boolean \| string \| string[] \| number \| Function | `false`                                      | trust x-forwarded-for and x-forwarded-proto proxy headers. `true` trusts private and loopback ranges, a string or string array lists trusted proxies (comma separated in env, `loopback` and `private` keywords and cidr ranges accepted), a number trusts that many hops, and a function is a predicate `(ip) => boolean` |                                                                 |
| `transport`                     | `APP_TRANSPORT`                     | `null \| 'http' \| 'native'`                   | `null`                                       | http server transport engine. `null` uses the native dfws addon when available and falls back to node http with a warning when it is not. `'http'` forces the node http transport. `'native'` is strict: boot throws when the addon is missing or unusable instead of falling back |                                                                 |
| `shield`                        | `SHIELD_ENABLED`                    | boolean (`true \| false`)                      | `false`                                      | enables antibot proof of work challenge protection                                   |                                                                 |
| `shield_difficulty`             | `SHIELD_DIFFICULTY`                 | integer (positive integer)                     | `4`                                          | leading hex zero difficulty for proof of work puzzle                                 |                                                                 |
| `shield_threshold`              | `SHIELD_THRESHOLD`                  | integer (0 to 100)                             | `70`                                         | proof of work pass score                                                             |                                                                 |
| `maxCompiledCacheSize`          | `MAX_COMPILED_CACHE_SIZE`           | integer (positive integer)                     | `500`                                        | maximum compiled view functions cached in memory                                     |                                                                 |
| `maxTemplateSourceCacheSize`    | `MAX_TEMPLATE_SOURCE_CACHE_SIZE`    | integer (positive integer)                     | `500`                                        | maximum raw view template files cached in memory                                     |                                                                 |
| `staticFileCache.maxFiles`      | `STATIC_FILE_CACHE_MAX_FILES`       | integer (positive integer)                     | `100`                                        | maximum number of static public assets held in memory                                |                                                                 |
| `staticFileCache.maxSize`       | `STATIC_FILE_CACHE_MAX_SIZE`        | integer (bytes)                                | `1048576` (1 mb)                             | maximum individual file size eligible for static cache                               |                                                                 |
| `staticFileCache.maxTotalBytes` | `STATIC_FILE_CACHE_MAX_TOTAL_BYTES` | integer (bytes)                                | `33554432` (32 mb)                           | total static file memory cache allocation limit                                      |                                                                 |
| `css.optimize`                  | `OPTIMIZE_CSS`                      | boolean (`true \| false`)                      | `true`                                       | enables css purging and minification during production builds                        |                                                                 |
| `css.safelist`                  | none                                | array of strings                               | `[]`                                         | css class names protected from purge removal                                         |                                                                 |
| `queue.maxWorkers`              | `QUEUE_MAX_WORKERS`                 | integer (positive integer)                     | `4`                                          | maximum concurrent background queue worker processes                                 |                                                                 |
| `queue.timeout`                 | `QUEUE_TIMEOUT`                     | integer (milliseconds)                         | `60000`                                      | execution timeout per queued job before termination                                  |                                                                 |
| `queue.bootstrapTimeout`        | `QUEUE_BOOTSTRAP_TIMEOUT`           | integer (milliseconds)                         | `30000`                                      | startup timeout for a new queue worker to finish bootstrapping before termination    |                                                                 |
| `queue.shutdownTimeout`         | `QUEUE_SHUTDOWN_TIMEOUT`            | integer (milliseconds)                         | `30000`                                      | graceful shutdown drain timeout for queue workers                                    |                                                                 |

<a name="config-tls"></a>

### config/tls.js

tls is configured in its own file and read under the `tls` namespace.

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

| key            | env variable   | accepted values                   | default | description                                                                          |
| -------------- | -------------- | --------------------------------- | ------- | ------------------------------------------------------------------------------------ |
| `tls.cert`     | `TLS_CERT`     | string (file path) \| null        | `null`  | path to tls ssl certificate file. when unset, tls still enables via certificate discovery under `storage/certs` |
| `tls.key`      | `TLS_KEY`      | string (file path) \| null        | `null`  | path to tls private key file                                                         |
| `tls.ca`       | `TLS_CA`       | string (file path) \| null        | `null`  | path to intermediate certificate authority bundle file                               |
| `tls.redirect` | `TLS_REDIRECT` | boolean (`true \| false`)         | `true`  | automatically redirect cleartext http traffic to https                               |

<a name="config-auth"></a>

### config/auth.js

the authentication config registers the models and guards the framework uses to resolve authenticated users.

#### single model authentication

for standard single model setups where one model handles authentication across the application:

```javascript
// config/auth.js
export default {
  model: 'User',
};
```

#### multi guard authentication

when your application uses multiple user entities (such as standard users and administrators), configure explicit guards:

```javascript
// config/auth.js
export default {
  default: 'web',
  guards: {
    web: {
      model: 'User',
      sessionKey: 'userId',
    },
    admin: {
      model: 'Admin',
      sessionKey: 'adminId',
    },
  },
};
```

#### http basic authentication

to enable basic auth headers on protected routes, define credentials under the `basic` key:

```javascript
// config/auth.js
export default {
  model: 'User',
  basic: {
    username: 'admin',
    password: 'password',
    realm: 'admin area',
  },
};
```

| key                        | env variable | accepted values                        | default                                            | description                                                 |
| -------------------------- | ------------ | -------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------- |
| `model`                    | none         | string (model class name in `models/`) | `'User'`                                           | primary model class used for single guard authentication    |
| `default`                  | none         | string (guard name)                    | `'web'`                                            | default guard used when resolving authenticated users       |
| `guards`                   | none         | object of guard definitions            | `{ web: { model: 'User', sessionKey: 'userId' } }` | mapping of guard names to model and session key             |
| `guards.<name>.model`      | none         | string (model class name in `models/`) | `'User'`                                           | model class resolved for this guard                         |
| `guards.<name>.sessionKey` | none         | string (session key name)              | `'userId'` (for web/default) or `<name>Id`         | session key storing the authenticated user id               |
| `basic.username`           | none         | string                                 | none                                               | username required for http basic authentication             |
| `basic.password`           | none         | string                                 | none                                               | password required for http basic authentication             |
| `basic.realm`              | none         | string                                 | `'Restricted'`                                     | realm prompt string returned in 401 www-authenticate header |

<a name="config-database"></a>

### config/database.js

the database configuration defines the dialect driver, connection credentials, and pool limits:

the template falls back to mysql values when the env variables are unset; the scaffolded `.env.example` sets `DB_DRIVER=sqlite` (file at `database/database.sqlite`) so a fresh project runs without a database server. when switching to `pgsql`, set `DB_PORT`, `DB_USER`, and `DB_NAME` explicitly, since the template fallbacks stay mysql oriented:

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

a non `:memory:` relative sqlite `name` resolves against the project base path, so `DB_NAME=database/database.sqlite` places the file at `database/database.sqlite` in the project root. set `DB_NAME` explicitly when you want a persistent sqlite file.

| key                     | env variable                 | accepted values                  | default                                               | description                                          |
| ----------------------- | ---------------------------- | -------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| `driver`                | `DB_DRIVER`                  | `'mysql' \| 'pgsql' \| 'sqlite'` | `'mysql'`                                             | database engine dialect driver                       |
| `host`                  | `DB_HOST`                    | string (hostname or ip)          | `'localhost'`                                         | database server host address (not used by sqlite)    |
| `port`                  | `DB_PORT`                    | integer (1 to 65535)             | `3306`                                                | database server port                                 |
| `user`                  | `DB_USER`                    | string                           | `'root'`                                              | database user account                                |
| `pass`                  | `DB_PASS`                    | string                           | `''`                                                  | database user password                               |
| `name`                  | `DB_NAME`                    | string                           | `'dframework'`                                        | database name or sqlite database file path           |
| `connectionLimit`       | `DB_CONNECTION_LIMIT`        | integer (positive integer)       | `10`                                                  | maximum simultaneous database connections in pool    |
| `maxIdle`               | `DB_MAX_IDLE`                | integer (positive integer)       | `5`                                                   | maximum idle connections retained in pool            |
| `idleTimeout`           | `DB_IDLE_TIMEOUT`            | integer (milliseconds)           | `60000`                                               | duration before closing idle connections             |

the database layer additionally reads `queryCache.maxEntries` (`DB_QUERY_CACHE_MAX_ENTRIES`, default `200`) and `queryCache.maxRows` (`DB_QUERY_CACHE_MAX_ROWS`, default `1000`) when they are set; the template does not set them, so the defaults apply.

<a name="config-session"></a>

### config/session.js

the session configuration defines the driver, cookie name, lifetime, and cookie parameters for user sessions:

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
  maxSessions: Env.value('SESSION_MAX_SESSIONS', 10000),
};
```

| key           | env variable           | accepted values                           | default    | description                                                       |
| ------------- | ---------------------- | ----------------------------------------- | ---------- | ----------------------------------------------------------------- |
| `driver`      | `SESSION_DRIVER`       | `'memory' \| 'database' \| 'stealth'`     | `'memory'` | session storage mechanism backend                                 |
| `cookie`      | `SESSION_COOKIE`       | string (valid cookie name)                | `'sid'`    | name of session id cookie sent to client                          |
| `lifetime`    | `SESSION_LIFETIME`     | integer (minutes)                         | `120`      | session lifespan in minutes before expiration                     |
| `domain`      | `SESSION_DOMAIN`       | string \| null                            | `null`     | domain scope for the session cookie                               |
| `path`        | `SESSION_PATH`         | string                                    | `'/'`      | path scope for the session cookie                                 |
| `same_site`   | `SESSION_SAME_SITE`    | `'Lax' \| 'Strict' \| 'None'`             | `'Lax'`    | samesite cookie policy                                            |
| `http_only`   | `SESSION_HTTP_ONLY`    | boolean (`true \| false`)                 | `true`     | prevents javascript access to session cookie                      |
| `secure`      | `SESSION_SECURE`       | boolean \| null (`true \| false \| null`) | `null`     | require https for session cookie (null means true in every non local environment, including testing, with no protocol detection) |
| `maxSessions` | `SESSION_MAX_SESSIONS` | integer (positive integer)                | `10000`    | maximum active sessions retained by memory driver                 |

<a name="config-storage"></a>

### config/storage.js

the storage configuration defines the disks available through the storage facade:

```javascript
// config/storage.js
import { Env } from 'dframework';

export default {
  default: 'public',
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

| key                          | env variable                           | accepted values                    | default                                    | description                                             |
| ---------------------------- | -------------------------------------- | ---------------------------------- | ------------------------------------------ | ------------------------------------------------------- |
| `default`                    | none                                   | string (disk name)                 | `'public'`                                 | default storage disk name used when omitted in disk()   |
| `disks`                      | none                                   | object of disk definitions         | `{ local: ..., public: ..., secure: ... }` | map of disk names to configuration objects              |
| `disks.<name>.root`          | `STORAGE_ROOT`, `STORAGE_PUBLIC`, etc. | string (directory path)            | none (required per disk)                   | local filesystem directory path for disk root           |
| `disks.<name>.encryptionKey` | `APP_KEY` or custom secret             | string \| null (any non empty string, no minimum length enforced) | `null`                                     | key for aes-256-gcm automatic encryption and decryption. a set key is sha256 hashed to a valid encryption key, so any non empty string works |

<a name="config-socket"></a>

### config/socket.js

the socket configuration controls real time websocket behavior and connection limits:

```javascript
// config/socket.js
import { Env } from 'dframework';

export default {
  maxPayload: Env.value('SOCKET_MAX_PAYLOAD', 1),
};
```

| key          | env variable         | accepted values    | default | description                                       |
| ------------ | -------------------- | ------------------ | ------- | ------------------------------------------------- |
| `maxPayload` | `SOCKET_MAX_PAYLOAD` | integer (megabytes) | `1`     | maximum websocket frame payload size in integer megabytes (fractions truncate, so `1.5` becomes `1`) |

<a name="config-native"></a>

### config/native.js

the native config defines everything related to building your application for native mobile and desktop targets. this file is loaded by the cli kernel in addition to `config/app.js`.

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
  ios: { index: null, orientation: 'all', statusBarHidden: false },
  android: { index: null, orientation: 'unspecified', minSdk: 24, targetSdk: 34, permissions: ['INTERNET'] },
  desktop: { index: null, width: 1280, height: 720, resizable: true, minWidth: 800, minHeight: 600, titleBarStyle: 'default' },
};
```

| key                     | accepted values                              | default                           | description                                               |
| ----------------------- | -------------------------------------------- | --------------------------------- | --------------------------------------------------------- |
| `name`                  | string \| null                               | `null` (falls back to `app.name`) | display name on home screen and application window title  |
| `index`                 | string (url path) \| null                    | `null`                            | initial web route loaded by native container              |
| `ios.index`             | string (url path) \| null                    | `null` (falls back to `index`)     | ios override for the initial web route                    |
| `android.index`         | string (url path) \| null                    | `null` (falls back to `index`)     | android override for the initial web route                |
| `desktop.index`         | string (url path) \| null                    | `null` (falls back to `index`)     | desktop override for the initial web route                |
| `fallback`              | string (file path)                           | `'native/static/index.html'`      | defined in the defaults but never read; the `native/static/` site is copied whenever the directory exists, the bundled fallback loads when the remote url is empty or unreachable |
| `identifier`            | string (reverse domain format)               | `'com.dframework.app'`            | unique bundle identifier for apple and android packages   |
| `version`               | string (semantic version)                    | `'1.0.0'`                         | user-facing application version string                    |
| `build`                 | integer (positive integer)                   | `1`                               | incremental build number / android version code           |
| `icon.source`           | string (file path)                           | `'native/assets/icon.png'`        | source icon image path (1024x1024 png)                    |
| `icon.background`       | string (hex color)                           | `'#ffffff'`                       | adaptive icon background color for android                |
| `icon.padding`          | number (0 to 1 float)                        | `0`                               | icon inset padding ratio                                  |
| `splash.enabled`        | boolean (`true \| false`)                    | `true`                            | enables native launch splash (ios overlay, android window background) |
| `splash.background`     | string (hex color)                           | `'#0a0a0a'`                       | splash background color; fallback launch background when `theme.background` is unset |
| `splash.icon`           | string (file path)                           | `'native/assets/icon.png'`        | ios splash overlay center icon image path                 |
| `splash.iconSize`       | number (0 to 1 float)                        | `0.3`                             | ios splash icon scale relative to screen bounds           |
| `splash.fadeOut`        | integer (milliseconds)                       | `300`                             | ios splash overlay dismissal transition duration in ms    |
| `theme.statusBar`       | `'light' \| 'dark'`                          | `'light'`                          | native status bar icon appearance                         |
| `theme.primary`         | string (hex color)                           | `'#d3ac5f'`                       | primary brand accent color                                |
| `theme.background`      | string (hex color)                           | `'#0a0a0a'`                       | webview and window container background color; also the launch background on ios, android, and desktop even when `splash.enabled` is false |
| `theme.navigationBar`   | string (hex color)                           | `'#0a0a0a'`                       | android bottom system navigation bar color                |
| `theme.safeArea`        | boolean (`true \| false`)                    | `true`                            | webview content respects device safe area insets          |
| `ios.orientation`       | `'all' \| 'portrait' \| 'landscape'`         | `'all'`                           | allowed device screen orientations on ios                 |
| `ios.statusBarHidden`   | boolean (`true \| false`)                    | `false`                           | hides the ios status bar                                  |
| `android.orientation`   | `'unspecified' \| 'portrait' \| 'landscape'` | `'unspecified'`                   | allowed screen orientation on android                     |
| `android.minSdk`        | integer (sdk api level)                      | `24`                              | minimum supported android sdk version                     |
| `android.targetSdk`     | integer (sdk api level)                      | `34`                              | target android sdk version                                |
| `android.permissions`   | array of strings                             | `['INTERNET']`                    | permissions declared in android manifest                  |
| `desktop.width`         | integer (pixels)                             | `1280`                            | default desktop application window width                  |
| `desktop.height`        | integer (pixels)                             | `720`                             | default desktop application window height                 |
| `desktop.minWidth`      | integer (pixels) \| undefined                | `800`                             | minimum allowed desktop window width                      |
| `desktop.minHeight`     | integer (pixels) \| undefined                | `600`                             | minimum allowed desktop window height                     |
| `desktop.resizable`     | boolean (`true \| false`)                    | `true`                            | allow user resizing of desktop window                     |
| `desktop.titleBarStyle` | `'default' \| 'hidden'`                      | `'default'`                       | desktop window title bar appearance                       |

<a name="config-view"></a>

### config/view.js

dframework supports an optional `config/view.js` configuration file for view engine settings.

```javascript
// config/view.js
import { Env } from 'dframework';

export default {
  maxYieldDepth: Env.value('VIEW_MAX_YIELD_DEPTH', 30),
};
```

| key | env variable | accepted values | default | description |
| --- | --- | --- | --- | --- |
| `maxYieldDepth` | `VIEW_MAX_YIELD_DEPTH` | integer (positive integer) | `30` | maximum recursion depth for nested `@yield` section resolution |

<a name="config-tracking"></a>

### config/tracking.js

the tracking configuration controls request telemetry mode and export sinks:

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

| key | env variable | accepted values | default | description |
| --- | --- | --- | --- | --- |
| `mode` | `TRACKING_MODE` | `'off' \| 'errors' \| 'all'` | `'off'` | global request telemetry capture mode |
| `sinks.file.enabled` | `TRACKING_FILE_ENABLED` | boolean (`true \| false`) | `false` | enable ndjson file export sink |
| `sinks.file.path` | `TRACKING_FILE_PATH` | string (file path) | `'storage/framework/tracking/requests.ndjson'` | path to ndjson telemetry log file |
| `sinks.otlp.enabled` | `TRACKING_OTLP_ENABLED` | boolean (`true \| false`) | `false` | enable opentelemetry otlp trace export sink |
| `sinks.otlp.endpoint` | `OTEL_EXPORTER_OTLP_ENDPOINT` | string (url) | `'http://localhost:4318/v1/traces'` | otlp collector http endpoint url |
| `sinks.otlp.serviceName` | `OTEL_SERVICE_NAME` | string | `'dframework-app'` | service name attribute attached to otlp spans |

<a name="config-queue"></a>

### config/queue.js

the queue configuration controls the background worker driver, concurrency, and timeouts: when both `config/queue.js` (`queue.*`) and the `app.queue` alias in `config/app.js` set the same key, `config/queue.js` wins.

```javascript
// config/queue.js
import { Env } from 'dframework';

export default {
  driver: Env.value('QUEUE_DRIVER', 'memory'),
  maxWorkers: Env.value('QUEUE_MAX_WORKERS', 4),
  timeout: Env.value('QUEUE_TIMEOUT', 60000),
  bootstrapTimeout: Env.value('QUEUE_BOOTSTRAP_TIMEOUT', 30000),
  shutdownTimeout: Env.value('QUEUE_SHUTDOWN_TIMEOUT', 30000),
  pollInterval: Env.value('QUEUE_POLL_INTERVAL', 1000),
  retryAfter: Env.value('QUEUE_RETRY_AFTER', 90000),
};
```

| key | env variable | accepted values | default | description |
| --- | --- | --- | --- | --- |
| `driver` | `QUEUE_DRIVER` | `'sync' \| 'memory' \| 'database'` | `'memory'` | queue processing driver |
| `maxWorkers` | `QUEUE_MAX_WORKERS` | integer | `4` | maximum concurrent worker threads (`0` pauses the queue) |
| `timeout` | `QUEUE_TIMEOUT` | integer (ms) | `60000` | execution timeout per job |
| `bootstrapTimeout` | `QUEUE_BOOTSTRAP_TIMEOUT` | integer (ms) | `30000` | worker thread initialization timeout |
| `shutdownTimeout` | `QUEUE_SHUTDOWN_TIMEOUT` | integer (ms) | `30000` | graceful shutdown timeout |
| `pollInterval` | `QUEUE_POLL_INTERVAL` | integer (ms) | `1000` | database queue polling frequency |
| `retryAfter` | `QUEUE_RETRY_AFTER` | integer (ms) | `90000` | reclaim timeout for stalled reserved jobs |

<a name="config-mail"></a>

### config/mail.js

the mail configuration manages mail delivery transports and sender identities:

```javascript
// config/mail.js
import { Env } from 'dframework';

export default {
  default: Env.value('MAIL_MAILER', 'log'),
  mailers: {
    log: {
      transport: 'log'
    },
    smtp: {
      transport: 'smtp',
      host: Env.value('MAIL_HOST', '127.0.0.1'),
      port: Env.value('MAIL_PORT', 587),
      encryption: Env.value('MAIL_ENCRYPTION', 'tls'),
      username: Env.value('MAIL_USERNAME'),
      password: Env.value('MAIL_PASSWORD')
    },
    ses: {
      transport: 'ses',
      region: Env.value('AWS_DEFAULT_REGION', 'us-east-1'),
      key: Env.value('AWS_ACCESS_KEY_ID'),
      secret: Env.value('AWS_SECRET_ACCESS_KEY'),
      endpoint: Env.value('MAIL_ENDPOINT')
    },
    webhook: {
      transport: 'webhook',
      url: Env.value('MAIL_WEBHOOK_URL')
    }
  },
  from: {
    address: Env.value('MAIL_FROM_ADDRESS', 'hello@example.com'),
    name: Env.value('MAIL_FROM_NAME', 'dframework')
  }
};
```

the values below are the example configuration defaults shown in the snippet above, not framework fallbacks. when `from.address` and the smtp encryption are unset in code, the framework fallbacks are `no-reply@localhost` and `null` encryption (`ssl` only on port `465`).

| key | env variable | accepted values | default | description |
| --- | --- | --- | --- | --- |
| `default` | `MAIL_MAILER` | string | `'log'` | default mail transport channel |
| `mailers` | | object | | configured transport definitions |
| `from.address` | `MAIL_FROM_ADDRESS` | string | `'hello@example.com'` (example; framework fallback `no-reply@localhost`) | default global sender email |
| `from.name` | `MAIL_FROM_NAME` | string | `'dframework'` | default global sender display name |

<a name="accessing-configuration-values"></a>

## accessing configuration values

dframework provides a global `Config` facade available in every context. you retrieve values using dot notation where the first segment is the config filename and the remainder is the key path within that file.

```javascript
const env = Config.get('app.env');
const dbName = Config.get('database.name');
const authModel = Config.get('auth.model', 'User');

if (Config.has('database.host')) {
  // configuration key is defined
}
```

the second argument to `Config.get` is an optional fallback returned when the key does not exist. if no fallback is provided and the key is missing the method returns `null`. use `Config.has` to check whether a configuration key is defined.

<a name="accessing-environment-values"></a>

## accessing environment values

inside your config files you use `Env.value()` to read from the parsed `.env` file. you can also use it anywhere you need a raw environment value without going through the config system.

```javascript
import { Env } from 'dframework';

const port = Env.value('APP_PORT', 8250);
const dbHost = Env.value('DB_HOST', 'localhost');
```

<a name="hot-reloading-configuration"></a>

## hot reloading configuration

in the `local` environment the framework watches the entire `config` directory for file changes. when you save a config file or `.env`, the watcher detects the change and restarts the server process so updated configuration values take effect immediately.

<a name="configuration-validation"></a>

## configuration validation

dframework validates required configuration values during application bootstrap. by default it verifies valid environment identifiers, application keys in production, supported database drivers and hosts, session drivers, queue drivers, and mail configurations. if any required setting is invalid or missing, bootstrap halts immediately with an actionable `DiagnosticError`.
