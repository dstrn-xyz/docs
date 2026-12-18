# simulation and debugging

- [simulation and debugging](#simulation-and-debugging)
  - [introduction](#introduction)
  - [simulation mode](#simulation-mode)
    - [ios simulation](#ios-simulation)
    - [android simulation](#android-simulation)
    - [desktop simulation](#desktop-simulation)
  - [simulation vs production](#simulation-vs-production)
  - [debugging](#debugging)
    - [ios debugging](#ios-debugging)
    - [android debugging](#android-debugging)
    - [desktop debugging](#desktop-debugging)
  - [common issues](#common-issues)
    - [white screen on launch](#white-screen-on-launch)
    - [network requests failing](#network-requests-failing)
    - [static assets not loading](#static-assets-not-loading)
    - [javascript errors](#javascript-errors)
  - [log output](#log-output)

<a name="introduction"></a>

## introduction

the native simulation environment provides rapid iteration during development. unlike production builds, simulation targets connect directly to your local development server and support hot reloading.

<a name="simulation-mode"></a>

## simulation mode

simulation mode automatically injects your development server url into the native runtime. the framework starts your server if it is not already running.

like a production build, simulation first ensures the project runtime copy exists at `native/runtimes/<platform>` (copied once from the framework runtime templates when missing), then injects the development url, your identity, theme, splash, icons, `native/static/` site, and `native/plugins/` implementations into that copy in place, and launches. injection overwrites the files it owns (identity and shell files, generated bridge/polyfill and `Plugins.*` dispatchers, per platform static copies, and generated icons); direct edits to the remaining template files persist across simulation and build. see [runtime lifecycle](getting-started.md#runtime-lifecycle).

run `dstrn doctor` for the general environment checklist and `dstrn native:doctor --<platform>` for native toolchain checks.

<a name="ios-simulation"></a>

### ios simulation

```bash
dstrn simulate --ios
dstrn simulate --ios --device="iphone 15"
```

the framework discovers ios simulators and connected physical devices (physical devices through devicectl). when several targets are usable and the terminal is interactive, it prompts you to pick one, but simulators first collapse to the best one, so the picker only appears when physical devices are involved; it lists real devices before simulators. `--device` accepts a name, udid, or serial and errors when it matches more than one target. without `--device`, a non interactive run uses the best simulator (already booted first, otherwise the latest available iphone model), or a sole usable physical device when no simulator is available; several physical devices without a simulator is an error. physical device builds need signing, set `ios.teamId` in `config/native.js`.

requirements:
- full xcode application installed with command line tools active
- at least one ios simulator configured in xcode, or a connected and trusted physical device

on simulators, the target displays console output from both the swift runtime and your javascript application. physical ios devices do not stream logs through the command, use xcode's device console instead. press `r` to reload the webview. press `q` to terminate.

<a name="android-simulation"></a>

### android simulation

```bash
dstrn simulate --android
dstrn simulate --android --device=pixel_8
```

the framework lists android devices and emulators through adb. when several targets are usable and the terminal is interactive, it prompts you to pick one, listing real devices before emulators. `--device` accepts a name or serial and errors when it matches more than one target. without `--device`, a non interactive run uses the first usable target; when nothing is connected it boots the first configured avd automatically.

requirements:
- android sdk installed
- platform tools available (adb)
- java development kit (jdk 17 to jdk 21, or android studio bundled jbr)
- at least one avd configured in android studio, or a connected device

the emulator may take up to a minute to boot. the framework waits for the device to become ready before installing and launching your application.

> [!NOTE]
> android emulators map `localhost` to `10.0.2.2`. development servers must be accessible at this host address from within the emulator.

<a name="desktop-simulation"></a>

### desktop simulation

```bash
dstrn simulate --desktop
```

the desktop runtime opens a native window powered by the tauri webview. this behaves identically to a browser but with access to native system apis through the bridge.

requirements:
- rust toolchain installed
- tauri cli available

desktop simulation is the fastest iteration cycle. the window can be resized and responds to standard keyboard shortcuts. the console displays output from both the rust runtime and javascript environment.

<a name="simulation-vs-production"></a>

## simulation vs production

simulation and production modes differ in several critical ways:

| aspect     | simulation             | production           |
| ---------- | ---------------------- | -------------------- |
| url source | environment variable   | configured url       |
| server     | local development      | remote or static     |
| reloading  | instant via `r` key    | full app restart     |
| debugging  | console output enabled | minimal logging      |
| networking | localhost/10.0.2.2     | production endpoints |

the most important distinction is url resolution. simulation targets receive the development server url via the `DSTRN_DEV_URL` environment variable (on physical ios devices through devicectl environment variables, on android as an intent extra). production builds use the url configured in [`config/native.js`](getting-started.md#url-configuration) or fall back to your app config.

if your production builds show a white screen, verify that the configured url is reachable and returns valid html. see [common issues](#white-screen-on-launch) for troubleshooting steps.

<a name="debugging"></a>

## debugging

the framework includes an integrated debug bar that provides realtime performance monitoring, network inspection, console logs, and dom analysis. the debug bar automatically activates in local development and can be toggled via the bottom bar interface.

key features:
- server timing and query profiling
- memory leak detection and cpu monitoring
- network request inspection with full headers and payloads
- console log aggregation with stack traces
- live dom inspector with visualization
- socket event monitoring
- component state tracking

the debug bar integrates with native webviews and provides the same experience across ios, android, and desktop platforms.

<a name="ios-debugging"></a>

### ios debugging

ios webview debugging works through safari developer tools on the simulator:

1. enable develop menu in safari preferences
2. launch your app in the simulator
3. open safari develop menu
4. select simulator > your app > wkwebview

you now have full access to the javascript console, network inspector, and dom viewer. breakpoints and step debugging work as expected.

physical ios webviews are not inspectable: the runtime creates the wkwebview without enabling inspection and there is no `ios.inspectable` setting.

runtime logs from swift appear in the xcode console or terminal output where you launched the simulation command.

<a name="android-debugging"></a>

### android debugging

android webview debugging uses chrome devtools:

1. launch your app in the emulator or on a physical device
2. open chrome and navigate to `chrome://inspect`
3. find your app in the remote targets list
4. click inspect to open devtools

webview debugging is enabled automatically in debug builds. the android runtime rewrites localhost and `127.0.0.1` to `10.0.2.2` in the launch url and patches `fetch` and `WebSocket` to do the same, on emulators and physical devices alike; other localhost references in page content are not rewritten. `10.0.2.2` only reaches your machine from an emulator, so physical devices need a lan address (the framework sets up no adb reverse).

use `adb logcat` to view native runtime logs:

```bash
adb logcat -s dstrn:V
```

<a name="desktop-debugging"></a>

### desktop debugging

desktop applications support devtools through the tauri webview. right click anywhere in the window and select inspect element.

console output appears both in the devtools console and the terminal where you launched the simulation. rust logs use the `[dstrn]` prefix.

<a name="common-issues"></a>

## common issues

<a name="white-screen-on-launch"></a>

### white screen on launch

symptom: the app launches but displays only a white screen with no content.

**in simulation mode:**

verify your development server is running and accessible:

```bash
curl http://localhost:8250
```

for android, test the emulator mapping:

```bash
adb shell curl http://10.0.2.2:8250
```

if the curl succeeds but the app shows white, check the browser console for javascript errors.

**in production builds:**

the most common cause is an unreachable or misconfigured url. production builds do not receive the development url automatically.

check your native configuration:

```javascript
// config/native.js
export default {
  index: 'https://your-actual-domain.com',
};
```

if `index` is null, verify that [`Config('app.url')`](../getting-started/configuration.md#app-config) and [`Config('app.port')`](../getting-started/configuration.md#app-config) point to your production server.

if your server requires network connectivity, consider implementing a [static fallback](getting-started.md#static-fallback) so the app can function offline.

<a name="network-requests-failing"></a>

### network requests failing

**cors errors in ios:**

ios requires explicit cors headers for cross origin requests. if your api runs on a different domain than your frontend, ensure your server includes proper cors headers.

**refused to connect in android:**

android blocks cleartext http by default. if your development or production server uses http instead of https, you must enable cleartext traffic in the manifest.

the framework network security config permits cleartext only for the localhost class hosts (`localhost`, `127.0.0.1`, and `10.0.2.2`, subdomains included) in both debug and production builds, with no mode toggle. cleartext to any other host is blocked, so production servers on other hosts must use https.

**localhost not reachable:**

on android, localhost refers to the device itself, not your development machine. the runtime rewrites localhost and `127.0.0.1` to `10.0.2.2` in the launch url and in `fetch` and `WebSocket` calls on every target; other localhost references are not rewritten. `10.0.2.2` only reaches your machine from an emulator, so physical devices need a lan address (the framework sets up no adb reverse).

on ios simulators and desktop, localhost works as expected. physical ios devices have no localhost route to your machine either, set `app.url` to a lan address.

<a name="static-assets-not-loading"></a>

### static assets not loading

if your css or javascript files return 404 errors, verify the paths match your server configuration.

native webviews resolve relative urls against the page url. if your page loads from `https://api.example.com/` but your assets are served from `https://cdn.example.com/`, use absolute urls in your html.

the static fallback site resolves assets against the bundle root. paths like `/css/dstrn.css` are rewritten to relative paths at injection, so they work correctly in both remote and local mode.

<a name="javascript-errors"></a>

### javascript errors

check the javascript console for error messages and stack traces. the framework's error handler displays detailed debugging information in local mode.

common causes:
- undefined variables due to missing polyfills
- cors issues blocking network requests
- timing issues where dom elements are accessed before ready

the native bridge is available at `dNative` (or `window.dNative`) on all platforms. if your code depends on native features, verify the bridge exists before calling methods.

<a name="log-output"></a>

## log output

native runtimes emit standardized log messages:

```
[dstrn] loading remote: https://api.example.com
[dstrn] webview ready
[dstrn] load failed: network error
[dstrn] attempting fallback
```

simulation mode is more verbose than production. in production, only critical errors and state changes are logged.

you can filter native logs by platform:

```bash
# ios simulator
xcrun simctl spawn booted log stream --predicate 'process == "dframework"'
# physical ios devices are not streamed here, use xcode's device console

# android
adb logcat -s dstrn:V

# desktop
# logs appear in terminal where simulate was run
```