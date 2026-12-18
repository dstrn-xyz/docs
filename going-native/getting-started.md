# native applications

- [native applications](#native-applications)
  - [introduction](#introduction)
  - [supported platforms](#supported-platforms)
  - [configuration](#configuration)
    - [basic setup](#basic-setup)
    - [application identity](#application-identity)
    - [url configuration](#url-configuration)
    - [static fallback](#static-fallback)
  - [development workflow](#development-workflow)
    - [simulation](#simulation)
    - [building](#building)
  - [runtime lifecycle](#runtime-lifecycle)
    - [runtime copies and injection](#runtime-copies-and-injection)
    - [source of truth](#source-of-truth)
  - [project structure](#project-structure)

<a name="introduction"></a>

## introduction

dframework allows you to package your web application as native apps for ios, android, and desktop platforms. the native layer is a lightweight webview wrapper that provides device api access through a javascript bridge while keeping your application logic entirely web based.

unlike hybrid frameworks that require separate codebases or complex build configurations, dframework maintains a single source of truth. your routes, controllers, models, and views work identically across web and native environments.

<a name="supported-platforms"></a>

## supported platforms

the framework provides native runtimes for three platforms:

- **ios** - native swift application using wkwebview
- **android** - native kotlin application using android webview
- **desktop** - cross platform application using tauri (rust + webview)

each runtime includes automatic network adaptation, javascript polyfills, and a unified bridge api. no platform specific code is required in your application unless you need custom native plugins.

<a name="configuration"></a>

## configuration

<a name="basic-setup"></a>

### basic setup

native configuration lives in [`config/native.js`](../getting-started/configuration.md#config-native) at your project root. the framework merges your configuration with sensible defaults.

```javascript
export default {
  name: 'myapp',
  identifier: 'com.example.myapp',
  version: '1.0.0',
  build: 1,
};
```

if you omit the `name` field, the framework uses [`Config('app.name')`](../getting-started/configuration.md#app-config) as the fallback.

the full `config/native.js` reference, with the defaults the framework merges underneath your values:

| key | default | description |
| --- | --- | --- |
| `name` | `null` (falls back to `app.name`) | display name on the home screen and window title |
| `index` | `null` (url constructed from `app.url`) | initial web route loaded by the native container |
| `ios.index` | `null` (falls back to `index`) | ios override for the initial web route |
| `android.index` | `null` (falls back to `index`) | android override for the initial web route |
| `desktop.index` | `null` (falls back to `index`) | desktop override for the initial web route |
| `identifier` | `'com.dframework.app'` | bundle identifier for apple and android packages |
| `version` | `'1.0.0'` | user facing application version string |
| `build` | `1` | incremental build number / android version code |
| `fallback` | `'native/static/index.html'` | defined in the defaults but never read; the `native/static/` site is copied whenever the directory exists and loads when the remote url is empty or unreachable |
| `allowedOrigins` | the resolved target url origin | extra origins added to the bridge allowlist |
| `timeout` | `30000` | native layer response timeout in milliseconds |
| `icon.source` | `'native/assets/icon.png'` | global source icon image path |
| `ios.icon.source` | `null` (falls back to `icon.source`) | ios icon source; also accepts an icon composer `.icon` bundle |
| `android.icon.source` | `null` (falls back to `icon.source`) | android icon source, raster image only |
| `desktop.icon.source` | `null` (falls back to `icon.source`) | desktop icon source, raster image only |
| `icon.background` | `'#ffffff'` | adaptive icon background color |
| `icon.padding` | `0` | icon inset padding ratio |
| `splash.enabled` | `true` | enables the native launch splash (ios overlay, android window background) |
| `splash.background` | `'#0a0a0a'` | splash background color; fallback launch background when `theme.background` is unset |
| `splash.icon` | `'native/assets/icon.png'` | ios splash overlay icon |
| `splash.iconSize` | `0.3` | ios splash icon scale relative to screen bounds |
| `splash.fadeOut` | `300` | ios splash overlay dismissal transition duration in ms |
| `theme.statusBar` | `'light'` | native status bar icon appearance |
| `theme.primary` | `'#d3ac5f'` | primary brand accent color |
| `theme.background` | `'#0a0a0a'` | webview and window container background color; also the launch background on ios, android, and desktop even when `splash.enabled` is false |
| `theme.navigationBar` | `'#0a0a0a'` | android bottom system navigation bar color |
| `theme.safeArea` | `true` | webview content respects device safe area insets |
| `ios.orientation` | `'all'` | allowed device screen orientations on ios |
| `ios.statusBarHidden` | `false` | hides the ios status bar |
| `ios.teamId` | `null` | apple development team id written into the ios project for device signing |
| `android.orientation` | `'unspecified'` | allowed screen orientation on android |
| `android.minSdk` | `24` | minimum supported android sdk version |
| `android.targetSdk` | `34` | target android sdk version |
| `android.permissions` | `['INTERNET']` | permissions declared in the android manifest |
| `desktop.width` | `1280` | default desktop application window width |
| `desktop.height` | `720` | default desktop application window height |
| `desktop.resizable` | `true` | allow user resizing of the desktop window |
| `desktop.minWidth` | `800` | minimum allowed desktop window width |
| `desktop.minHeight` | `600` | minimum allowed desktop window height |
| `desktop.titleBarStyle` | `'default'` | desktop window title bar appearance |

icon sources resolve per platform: `ios.icon.source`, `android.icon.source`, or `desktop.icon.source` when set, then the global `icon.source`, then `native/assets/icon.png`, then the framework default icon. ios also accepts an icon composer `.icon` bundle (a directory whose name ends in `.icon` with a valid `icon.json`): the framework places it loose in the ios source folder as `AppIcon.icon`, registers it in the xcode project resources and names it as the app icon, and also generates the classic appiconset from the fallback raster for older xcode and ios versions. a malformed bundle warns and falls back to the generated sizes alone. android and desktop need a raster image. run `dstrn native:status` to print the configured icon source and its status for each platform.

<a name="application-identity"></a>

### application identity

> [!IMPORTANT]
> the `identifier` in `config/native.js` must follow reverse domain notation (e.g. `com.example.myapp`). this value cannot be changed after distribution without publishing a new app listing.

```javascript
export default {
  identifier: 'com.example.myapp',
  version: '2.1.0',
  build: 42,
};
```

the `version` string is user facing. the `build` number must increment with every release and is used by app stores to differentiate versions.

<a name="url-configuration"></a>

### url configuration

by default, native apps load content from [`Config('app.url')`](../getting-started/configuration.md#app-config), with [`Config('app.port')`](../getting-started/configuration.md#app-config) appended when the url has no explicit port and the port is not the scheme default (`443` for https, `80` for http). you can override this behavior by setting the `index` field.

```javascript
export default {
  index: 'https://myapp.com',
  android: { index: 'https://myapp.com/m' },
};
```

`ios.index`, `android.index`, and `desktop.index` override the global `index` for one platform: a value resolves from the platform key, then `index`, then the url built from `app.url` and `app.port`.

when neither the platform nor the global `index` is set, the framework constructs the url from your primary application config. this ensures that changing your api url automatically updates native builds without manual synchronization.

during simulation, the framework injects the development server url via environment variable, allowing you to test against localhost regardless of your production configuration.

<a name="static-fallback"></a>

### static fallback

you can bundle a static html site inside your native application as a fallback when the remote url is unreachable. this enables offline functionality or provides an error page with retry logic.

```javascript
export default {
  index: 'https://api.myapp.com',
};
```

the bundled `native/static/` site is copied into the native bundle automatically when the directory exists, there is no config key that enables it.

the static site has full access to the bundled dframework css and javascript runtime. reference `/css/dstrn.css` and `/js/dstrn.js` in the fallback page to use the bundled assets, which the framework copies in (framework fonts included) when referenced. place your static files in the [`native/static/`](../getting-started/project-structure.md#native-static) directory. the framework copies this directory into the native bundle during build. edit only this directory: the per platform copies inside `native/runtimes/` are overwritten on every simulate and build (see [source of truth](#source-of-truth)).

a minimal fallback page might display a network error with a reload button:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="/css/dstrn.css">
  <title>offline</title>
</head>
<body class="bg-container flex-center" style="height: 100vh;">
  <div class="flex-column g-2 text-center p-2">
    <h1>no connection</h1>
    <p class="text-content-secondary">
      please check your internet connection and try again
    </p>
    <button onclick="location.reload()">retry</button>
  </div>
  <script src="/js/dstrn.js"></script>
</body>
</html>
```

the native runtime automatically attempts to load the fallback when the primary url fails. setting `index` to null does not make the app offline: null falls back to the url constructed from `app.url`, and ios loads that remote url first, using the static site only on empty or failed urls. build a fully offline application by pointing `index` at an unreachable url and providing a complete static implementation, so every load fails over to the bundled site.

<a name="development-workflow"></a>

## development workflow

<a name="simulation"></a>

### simulation

use the `simulate` command to test your application in a native environment during development. the framework starts your server automatically if it is not already running.

```bash
dstrn simulate --ios
dstrn simulate --android
dstrn simulate --desktop
dstrn simulate --ios --device="iphone 15"
```

pass `--device=<name|udid|serial>` to target a specific simulator, emulator, or connected physical device on ios and android. without it, an interactive terminal prompts when more than one target is usable; ios collapses its simulators to the best one first, so several simulators alone never prompt. a non interactive run keeps a deterministic default: the best simulator or the first usable android target, falling back to a sole usable physical ios device when no simulator exists.

the target device or simulator connects to your local development server. changes to your application code are immediately visible after refresh, just as they are in the browser.

press `r` to refresh the native app. press `q` to quit.

<a name="building"></a>

### building

the `build` command compiles a production ready binary for distribution. builds are written to [`native/builds/`](../getting-started/project-structure.md#native-builds) organized by platform.

```bash
dstrn build --ios
dstrn build --android
dstrn build --desktop
```

production builds use the configured `index` url. if you have not set an explicit value, the framework uses your production api endpoint from [`config/app.js`](../getting-started/configuration.md#app-config).

builds require platform specific toolchains. see the [build and distribution documentation](build-distribution.md) for environment setup instructions.

<a name="runtime-lifecycle"></a>

## runtime lifecycle

<a name="runtime-copies-and-injection"></a>

### runtime copies and injection

native builds involve three distinct locations. confusing them is the most common native mistake, so keep them separate:

1. **framework runtime templates** ship inside the framework package under `runtimes/<platform>` in `node_modules/@dstrn/framework/runtimes/` (or the framework repository). these are the master ios, android, and desktop shell projects.
2. **project runtime copy** lives at `native/runtimes/<platform>` in your project. the framework copies the master template here once, when the copy is missing: during `dstrn init`, or on the first `simulate` or `build` for that platform. an existing copy is never recopied over, although a few framework owned files inside it are still updated in place on simulate and build (the android gradle and wrapper versions, and the ios entitlements file when missing). this is the only user copy: template files are directly editable and your edits persist across simulate and build, while injection owned files are regenerated. a manifest at `native/runtimes/<platform>/.dframework-runtime.json` records the template file hashes and must never be hand edited. the default project gitignore excludes the directory from version control, so keep important local edits somewhere durable before deleting the copy.
3. **build outputs** live in `native/builds/<platform>` after compilation. also generated output.

on every `simulate` and `build`, the framework injects your project configuration into the project runtime copy in place, then compiles it. injection owns and overwrites its files, including app identity (name, identifier, version, build, orientation, android permissions), theme colors, splash settings, target url and allowed origins, every icon size generated from the resolved per platform icon, the complete `native/static/` site copied into each platform static directory (rewriting asset paths and shipping the compiled `dstrn.css` and `dstrn.js` when referenced), the generated bridge polyfill and plugin dispatchers from `native/plugins/`, and the identity or shell values spliced into `Info.plist`, `project.pbxproj`, `AndroidManifest.xml`, `build.gradle`, `strings.xml`, `themes.xml`, `colors.xml`, `tauri.conf.json`, `ViewController.swift`, and `MainActivity.kt`. direct edits to those files are overwritten; edits to the other template files persist.

> [!IMPORTANT]
> never edit the injection owned files under `native/runtimes/`. these include identity files (`Info.plist`, `project.pbxproj`, `AndroidManifest.xml`, `build.gradle`, `strings.xml`, `themes.xml`, `tauri.conf.json`), injected shell values in `ViewController.swift` and `MainActivity.kt`, the per platform static copies (`static/index.html` in the ios source folder, `assets/static/index.html` on android, `dist/` on desktop), generated icon outputs, and generated files (`bridge.js`, `Plugins.swift`, `Plugins.kt`, `plugins.rs`). injection overwrites them on the next `simulate` or `build`, so editing them is futile. every other file in the copy is a template file you can edit directly: your edits persist, and `dstrn native:update` reconciles them with upstream template changes. never hand edit `native/runtimes/<platform>/.dframework-runtime.json`; it records the template hashes used for that reconciliation.

for changes to the runtime shell itself, edit the matching template file directly in `native/runtimes/<platform>/` (for example the `AppDelegate.swift` in your ios source folder, which init names after your app), except the injection owned files listed above. direct edits persist across `simulate` and `build`. a manifest at `native/runtimes/<platform>/.dframework-runtime.json` records the template hashes and must never be hand edited. `dstrn native:update` performs a three way reconciliation against the shipped templates: files you did not touch refresh to the shipped version, files you modified stay untouched and are reported as conflicts when upstream also changed (exit 1) so you can merge them by hand, new upstream files are copied in (an existing different local file is a conflict), upstream deleted files you did not touch are removed (a deleted file you modified is kept and reported as a conflict), and missing files you deleted are reported rather than silently restored. projects migrating from the removed `native/patches/` overlay: copy each patch file over its matching runtime path once, then delete `native/patches/`; those files now count as direct edits, but this only works for non exempt template files, since patches targeting injection owned files no longer win over injection.

<a name="source-of-truth"></a>

### source of truth

| change | edit this | never this |
| ------ | --------- | ---------- |
| app name, identifier, version, build, orientation, permissions, theme, splash, target url | `config/native.js` | `Info.plist`, `build.gradle`, `AndroidManifest.xml`, `strings.xml`, `themes.xml`, `tauri.conf.json` |
| app icon | `config/native.js` icon blocks or `native/assets/icon.png` | generated icon sizes inside the runtime copy |
| offline or static fallback page | `native/static/index.html` (one copy for all platforms) | per platform `static/index.html` inside `native/runtimes/` |
| new native capability | `native/plugins/<name>/` four file convention | generated `Plugins.*` dispatchers inside the runtime copy |
| runtime shell or webview customization | the matching template file in `native/runtimes/<platform>/` (direct edit, kept across simulate and build) | injection owned files (identity, generated, static copies, icon outputs) |
| native shell or webview behavior itself | framework runtime template in the framework package; pull it with `dstrn native:update` | injection owned files under `native/runtimes/` in your project |

<a name="project-structure"></a>

## project structure

native assets and configuration live in the `native` directory at your project root:

```
native/
├── assets/
│   └── icon.png       # default application icon
├── plugins/           # your native plugins (four file convention)
├── static/            # optional static fallback site
│   ├── index.html
│   ├── css/
│   └── js/
├── runtimes/          # project runtime copy (gitignored, injection owned files overwritten)
│   ├── ios/
│   ├── android/
│   └── desktop/
└── builds/            # compiled binaries (gitignored)
    ├── ios/
    ├── android/
    └── desktop/
```

the framework copies the runtime templates into `native/runtimes/` once when missing and generates the `builds` directory during compilation. `native/builds/` is generated output, and the default project gitignore excludes both directories from version control. the runtime copy holds injection owned files, which are regenerated, plus your direct template edits: edit the template files freely and let `dstrn native:update` reconcile them (see [runtime lifecycle](#runtime-lifecycle)).

a raster icon should be at least 1024x1024 pixels. the framework automatically generates all required sizes and formats for each platform during the build process. ios can use an icon composer `.icon` bundle instead (see [configuration](#configuration)).
