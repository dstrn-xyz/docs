# native bridge and plugins

- [native bridge and plugins](#native-bridge-and-plugins)
  - [introduction](#introduction)
  - [the dNative facade](#the-dnative-facade)
    - [how method calls resolve](#how-method-calls-resolve)
    - [promises and errors](#promises-and-errors)
    - [the auto registered core plugins](#the-auto-registered-core-plugins)
  - [auth plugin](#auth-plugin)
  - [device plugin](#device-plugin)
  - [storage plugin](#storage-plugin)
  - [crypto plugin](#crypto-plugin)
  - [audio plugin](#audio-plugin)
  - [notifications plugin](#notifications-plugin)
  - [haptics plugin](#haptics-plugin)
  - [creating your own plugins](#creating-your-own-plugins)
    - [the four file convention](#the-four-file-convention)
    - [the javascript reference implementation](#the-javascript-reference-implementation)
    - [scaffolding a plugin](#scaffolding-a-plugin)
    - [writing the javascript source of truth](#writing-the-javascript-source-of-truth)
    - [ios implementation](#ios-implementation)
    - [android implementation](#android-implementation)
    - [desktop implementation](#desktop-implementation)
    - [fallback rules](#fallback-rules)
    - [end to end example a barcode scanner](#end-to-end-example-a-barcode-scanner)
  - [troubleshooting](#troubleshooting)

<a name="introduction"></a>

## introduction

the native bridge gives your javascript code access to device apis on ios, android, and desktop without leaving the web stack. everything is exposed through a single object, `dNative`, that works the same way on every platform.

each capability is a *plugin*. the framework ships seven core plugins and lets you add as many of your own as you need. every plugin follows the same four file convention (one file per language), so a method you write once in javascript has matching implementations for swift, kotlin, and rust that you can fill in or skip.

this document covers both ends of that: the public `dNative.*` surface you call from your application code, and the four file layout you use when you want a capability to run natively on a platform.

<a name="the-dnative-facade"></a>

## the dNative facade

`dNative` is an object automatically attached to the global scope in both the browser and the native webview. each plugin is a property on that object, and each property exposes the plugin's methods directly.

```javascript
// every call is a promise
const pub = await dNative.crypto.generate();
await dNative.storage.set('theme', 'dark');
const id = await dNative.notifications.show('pairing complete', 'tap to open', 'pairing-1');
```

<a name="how-method-calls-resolve"></a>

### how method calls resolve

when you call `dNative.<plugin>.<method>(...)`, the bridge looks at the per plugin method map that the native runtime registered at boot:

- if the method is registered as a native method, the call is forwarded to the native layer (swift on ios, kotlin on android, the tauri command on desktop) and you receive the native result back as a promise.
- if the method is not registered as native, the call runs the javascript reference implementation directly. this happens for plugins that have no native file on that platform (desktop audio, desktop notifications, desktop crypto, desktop device, desktop haptics, for example). there is no fallback for a registered native method: if the native layer fails to respond, the call rejects.

this decision is per method, not per plugin. you can register `audio.play` as native (so it uses avplayer on ios) and leave `audio.load` unregistered (so it uses the html audio element) on the same platform if you want to mix approaches.

<a name="promises-and-errors"></a>

### promises and errors

every method on `dNative.*` returns a promise. rejections carry a clear error message. some boolean methods return `false` on failure (a successful storage write, for example), but that is not universal: malformed input to other boolean methods rejects instead. methods that cannot continue at all (notifications when the api is unavailable) throw.

use a single `await` in an `async` function for the simplest call:

```javascript
const granted = await dNative.notifications.requestPermission();
if (granted !== 'granted') {
  notify('enable notifications to receive pairing events', 5000);
  return;
}
```

<a name="the-auto-registered-core-plugins"></a>

### the auto registered core plugins

the framework registers seven core plugins automatically. each one is documented in full below:

- `auth`: local session id plus a generic key value store
- `device`: platform and model metadata
- `storage`: generic string key value store
- `crypto`: ecdsa p 256 sha 256 keypair, sign, verify, digest
- `audio`: single url playback with media session metadata
- `notifications`: show and cancel local notifications
- `haptics`: tactile feedback and device vibration patterns

<a name="auth-plugin"></a>

## auth plugin

the auth plugin gives every device a stable session id and a small key value store for persisting your own data. the web implementation uses `localStorage`; the ios implementation uses `UserDefaults`; the android implementation uses a dedicated `SharedPreferences` file. on every platform, the session key is namespaced under `dstrn.session.id` and the key value store is namespaced under `dstrn.db.<key>`, so your own keys cannot collide with the session.

#### `dNative.auth.setSession(id)`

stores `id` as the current device session. coerces to a string. returns `true` on success, `false` if the underlying storage throws (for example, in private browsing mode where localStorage writes are blocked).

```javascript
await dNative.auth.setSession(loginResponse.token);
```

#### `dNative.auth.getSession()`

returns the stored session id as a string, or `null` if none was ever stored or if the read threw.

```javascript
const id = await dNative.auth.getSession();
if (!id) redirect('/login');
```

#### `dNative.auth.clearSession()`

removes the stored session. returns `true` on success, `false` on a storage error.

```javascript
await dNative.auth.clearSession();
redirect('/');
```

#### `dNative.auth.db_get(key)`

reads the value stored under `dstrn.db.<key>`. returns the raw string the caller stored, or `null` if the key was never set.

```javascript
const lastDeviceId = await dNative.auth.db_get('last_device_id');
```

#### `dNative.auth.db_set(key, value)`

stores `value` under `dstrn.db.<key>`. `value` is stored as is, so json strings survive a round trip without being unwrapped or re encoded. returns `true` on success, `false` on a storage error.

```javascript
await dNative.auth.db_set('last_device_id', deviceId);
await dNative.auth.db_set('user_blob', JSON.stringify(user));
```

#### auth plugin notes

- `db_set` does not validate the value, so storing a parsed object will round trip as `[object Object]`. always store strings.
- the db namespace is intentionally separate from the storage plugin, which gives you a second independent key value store if you need one.
- on the web, both namespaces live in `localStorage`; clearing site data wipes them both.

<a name="device-plugin"></a>

## device plugin

the device plugin reports the platform and model of the current device. on ios it returns the device's `UIDevice.current.name` and model identifier; on android it returns `Build.MANUFACTURER + Build.MODEL`; on desktop it returns the hostname. on the web, the three methods return `navigator.userAgent`, `navigator.platform`, and the literal string `'web'`.

#### `dNative.device.name()`

returns a human readable device name. on ios, this is the name set in `Settings > General > About > Name` (for example, "jane's iphone"). on android, the manufacturer and model joined (for example, "google pixel 8"). on desktop, the hostname. on the web, the user agent string. always returns a string; falls back to `'unknown'` if the platform is unreachable.

```javascript
const name = await dNative.device.name();
els.deviceBadge.textContent = name;
```

#### `dNative.device.model()`

returns a model identifier without the manufacturer: `'iPhone'` or `'iPad'` on ios, the model name on android, the hostname on desktop. on the web, `navigator.platform`. always returns a string; falls back to `'unknown'`.

```javascript
const model = await dNative.device.model();
```

#### `dNative.device.platform()`

returns one of `'ios'`, `'android'`, `'desktop'`, or `'web'`. this is the simplest way to branch behavior by runtime.

```javascript
const platform = await dNative.device.platform();
if (platform === 'ios' || platform === 'android') {
  // enable native only features
}
```

<a name="storage-plugin"></a>

## storage plugin

a small, generic key value store for user preferences and ui state. on the web it is backed by `localStorage`; on ios by `UserDefaults`; on android by `SharedPreferences`; on desktop by a json file in the platform's application data directory. values are always strings (the plugin coerces non string values to strings on write and returns them unchanged on read).

the storage plugin and the auth db store are independent namespaces; use whichever fits the semantics of what you're storing.

#### `dNative.storage.set(key, value)`

stores `value` under `key`. returns `true` on success, `false` on failure. non string values are coerced via `String(value)`, so numbers, booleans, and json strings all work as long as you read them back consistently.

```javascript
await dNative.storage.set('theme', 'dark');
await dNative.storage.set('fontSize', 16);
await dNative.storage.set('lastSeen', String(Date.now()));
```

#### `dNative.storage.get(key)`

returns the stored string, or `null` if the key was never set. to distinguish a missing key from an empty string, check for `null` explicitly.

```javascript
const theme = await dNative.storage.get('theme');
if (theme === null) {
  // first run
}
```

#### `dNative.storage.remove(key)`

deletes the stored value. returns `true` on the success path, including when the key was already missing. it returns `false` only when the underlying storage throws.

```javascript
await dNative.storage.remove('theme');
```

#### storage plugin notes

- there is no `keys`, `clear`, or `list` method. if you need those, persist them yourself as a json array under a fixed key.
- values larger than roughly five megabytes may fail on some platforms (`localStorage` has a per origin quota). store large blobs via `Storage.disk()` from the web framework instead.
- on ios and android, storage writes are synchronous but the bridge awaits them before resolving, so the promise pattern still works as expected.

<a name="crypto-plugin"></a>

## crypto plugin

the crypto plugin gives every device a stable ecdsa p 256 sha 256 keypair, plus helpers for signing, verifying, and digesting. every platform returns the same keys and signatures byte for byte, so a signature generated on ios verifies on android, the web, and desktop.

the keypair is persisted to a stable alias on every platform: `com.dstrn.crypto.main_key` in the ios keychain, `dstrn_crypto_main_key` in the android keystore, and the same alias in the web's indexeddb. calling `generate()` is idempotent (the first call creates and persists the keypair, and every later call returns the same public key). the private key never leaves the secure store.

#### `dNative.crypto.generate()`

returns the device's public key as a base64 encoded raw uncompressed point (65 bytes, starting with `0x04`) and the algorithm string `'ECDSA-P256-SHA256'`. idempotent: calling `generate()` repeatedly always returns the same public key on the same device.

```javascript
const { publicKey, algorithm } = await dNative.crypto.generate();
console.log(algorithm); // 'ECDSA-P256-SHA256'
```

the returned object is `{ publicKey: string, algorithm: string }`.

#### `dNative.crypto.sign(data)`

signs `data` (base64 string) with the device's private key. returns `{ signature: string, algorithm: string }` where `signature` is a base64 encoded der asn.1 signature. rejects with a clear error if the keypair is unavailable (which should not happen after a successful `generate()`) or if `data` is not a valid base64 string.

```javascript
const payload = btoa(JSON.stringify({ op: 'pair', device: deviceName }));
const { signature } = await dNative.crypto.sign(payload);
```

the same payload and the same publicKey will verify on every platform.

#### `dNative.crypto.verify(data, signature, publicKey)`

verifies that `signature` is a valid signature of `data` under `publicKey`. all three arguments are base64 strings. returns `true` on success and `false` only on signature mismatch. malformed base64 or malformed keys reject instead of returning `false`.

```javascript
const ok = await dNative.crypto.verify(payload, signature, senderPublicKey);
if (!ok) throw new Error('signature mismatch');
```

#### `dNative.crypto.digest(data, algo?)`

hashes `data` (base64 string) with the requested algorithm. `algo` defaults to `'SHA-256'`. also accepts `'SHA-1'` and any algorithm the underlying platform supports (the web and ios accept `'SHA-256'` and `'SHA-1'`; android accepts the same in dashed or undashed form). returns the hash as a base64 string.

```javascript
const hash = await dNative.crypto.digest(btoa('abc'), 'SHA-256');
// hash === 'ungWv48Bz+pBQUDeXa4iI7ADYaOWG3Yr0FSxiyEyvg7gq9B3/L1lqg=='
```

#### `dNative.crypto.export()`

returns `{ publicKey, algorithm }` for the device's current keypair without signing anything. useful when you only need to share your public identity with a peer. behaves identically to `generate()` but is shorter to call.

```javascript
const { publicKey } = await dNative.crypto.export();
```

#### `dNative.crypto.import(publicKey)`

validates a foreign public key and then discards it. `import` stores nothing on any platform (web, ios, and android all only validate the key shape), and `verify` always takes an explicit public key, so the import step is never required before verifying. returns `true` on success.

```javascript
await dNative.crypto.import(peerPublicKey);
const ok = await dNative.crypto.verify(data, signature, peerPublicKey);
```

#### crypto plugin notes

- the public key is 65 raw bytes (0x04 prefix plus x and y coordinates), not a pem or x509 blob. this matches the format used by the ios `SecKeyCreateWithData` and android `ECPublicKeySpec` reconstruction paths, so cross platform verification works without transcoding.
- signatures are der encoded asn.1 (`SHA256withECDSA`), the format every platform produces natively. the byte length varies between roughly 64 and 72 depending on high entropy bits.
- on the web, the keypair is stored in indexeddb at `dstrn_crypto / keys / dstrn_crypto_main_key`. clearing site data wipes the keypair and the device will mint a new one on the next `generate()`. there is no way to migrate the keypair between devices.

<a name="audio-plugin"></a>

## audio plugin

single url audio playback with media session metadata, so the operating system can show title, artist, album, artwork, and playback controls on the lock screen and in the notification shade. a single shared player per page, so calling `load()` swaps the source. there is no queue and no multi url mode (one track at a time).

on ios the plugin uses `AVPlayer` and supports background playback and native now playing controls. on android it uses `MediaPlayer` plus `MediaSessionCompat` for the same effect. on the web and on desktop, the plugin falls back to `HTMLAudioElement` plus `MediaSession`, which is enough for in app playback and lock screen controls but cannot continue playing when the app is suspended.

#### `dNative.audio.load(url)`

loads `url` as the current source. only one url is supported; calling `load()` again replaces the previous track. returns `true` on success, `false` if the url is invalid or the audio element rejected.

```javascript
await dNative.audio.load(episodeUrl);
await dNative.audio.play();
```

#### `dNative.audio.play()`

starts playback of the currently loaded track. returns `true` once a track is loaded, and `false` when nothing has been loaded yet (call `load()` first). if the browser blocks autoplay (no user gesture yet), the underlying promise rejection is swallowed and `true` is returned; you should still test for user gesture by listening to the user event yourself before calling `play()`.

```javascript
button.addEventListener('click', async () => {
  await dNative.audio.play();
});
```

#### `dNative.audio.pause()`

pauses playback without resetting the current position. returns `true` once a track is loaded, and `false` when nothing has been loaded yet.

#### `dNative.audio.resume()`

alias for `play()`, including its return value: `true` once a track is loaded, `false` when nothing has been loaded yet. useful when the api is exposed as play/pause from the system media controls but your own code models it as paused/resumed.

#### `dNative.audio.seek(seconds)`

moves the playhead to `seconds` from the start of the track. accepts a number; fractional values are honored for frame accurate seeking. returns `true` if a track is loaded, `false` if no element exists yet (call `load` first).

```javascript
await dNative.audio.seek(120); // jump to two minutes in
```

#### `dNative.audio.stop()`

pauses playback and rewinds to the start of the track. returns `true` once a track is loaded, and `false` when nothing has been loaded yet.

#### `dNative.audio.setRate(rate, preservePitch?)`

sets playback speed. `rate` is a number (`0.5` for half speed, `2` for double, etc). `preservePitch` defaults to `false`: when `false`, the pitch tracks the rate; when `true`, the pitch is held constant and only the speed changes. returns `true` once a track is loaded, and `false` when nothing has been loaded yet.

```javascript
await dNative.audio.setRate(1.5, true); // 1.5x speed, normal pitch
```

#### `dNative.audio.setMetadata(title, artist, album, duration, artwork)`

publishes metadata to the system media session so the lock screen and notification shade can show what's playing. all arguments are optional except `title`. `duration` is in seconds and must be a number. `artwork` is a url string. returns `true` on success, `false` if the platform has no media session support.

```javascript
await dNative.audio.setMetadata(
  'episode 42: pairing flows',
  'dframework weekly',
  'season 2',
  1820,
  'https://cdn.example.com/art/episode-42.jpg'
);
```

#### audio plugin notes

- the same audio element is reused across calls. there is no per call player object.
- the plugin does not implement range request seeking across separate urls. one url, one source.
- `setRate` accepts any positive number; values outside roughly `[0.25, 4]` may not be honored by all platforms.

<a name="notifications-plugin"></a>

## notifications plugin

local notifications with a stable id per notification so you can update or cancel them after they're shown. on the web and desktop the plugin uses `window.Notification`; on ios it uses `UNUserNotificationCenter`; on android it uses `NotificationManagerCompat` with a runtime permission request on android 13+.

#### `dNative.notifications.requestPermission()`

returns the current permission state as a string: `'granted'`, `'denied'`, or `'prompt'`. if the state is `'prompt'`, the call will also prompt the user (which itself may resolve to `'granted'` or `'denied'`). on platforms without a notification api, returns `'denied'`.

```javascript
const status = await dNative.notifications.requestPermission();
if (status !== 'granted') {
  return notify('enable notifications in settings');
}
```

#### `dNative.notifications.show(title, body?, id?)`

shows a local notification with `title` as the visible title and `body` as the visible body. `id` is optional; if you supply one, you can later `cancel(id)` to dismiss it. if you don't, the plugin generates an id like `'dstrn-0'`, `'dstrn-1'`, etc. and you cannot reliably cancel that specific one later.

returns the actual notification id used (your `id`, or the generated one). throws if the api is unavailable or if the permission has been denied.

```javascript
const id = await dNative.notifications.show(
  'pairing complete',
  'tap to open the dashboard',
  'pairing-success-1'
);
```

#### `dNative.notifications.cancel(id)`

dismisses the notification with the given `id`. returns `true` if the notification was found and dismissed, `false` if no notification with that id is known.

```javascript
await dNative.notifications.cancel('pairing-success-1');
```

#### notifications plugin notes

- on the web, only the `denied` permission state makes `show()` throw `permission denied`. in the `prompt` state (permission not yet decided) `show()` still constructs the notification. native platforms may require granted permission, so request permission first where you need certainty.
- notifications you do not give an explicit `id` to are not tracked for cancellation, by design. if you need to cancel later, always pass an `id`.
- the plugin does not schedule notifications for a future time. if you need that, schedule from your server using push notifications or a job queue.

<a name="haptics-plugin"></a>

## haptics plugin

tactile vibration patterns on mobile devices for interactions, completions, and errors. on ios the plugin uses `UIImpactFeedbackGenerator`, `UINotificationFeedbackGenerator`, and `UISelectionFeedbackGenerator`; on android it uses `VibrationEffect` with fallback to `Vibrator`; on desktop and browser environments without vibration hardware it completes cleanly without throwing.

#### `dNative.haptics.impact(style?)`

triggers a physical collision sensation. `style` accepts `'light'`, `'medium'`, `'heavy'`, `'rigid'`, or `'soft'`. defaults to `'medium'`.

```javascript
await dNative.haptics.impact('light');
```

#### `dNative.haptics.notification(type?)`

triggers feedback for task completion or alerts. `type` accepts `'success'`, `'warning'`, or `'error'`. defaults to `'success'`.

```javascript
await dNative.haptics.notification('error');
```

#### `dNative.haptics.selection()`

triggers a discrete tick designed for selecting items in lists, pickers, or toggles.

```javascript
await dNative.haptics.selection();
```

#### `dNative.haptics.vibrate(duration?)`

vibrates the device for a specified duration in milliseconds. defaults to 40ms.

```javascript
await dNative.haptics.vibrate(100);
```

#### `window.haptic(type, target?)`

the framework bundles a global helper function on `window.haptic` and `window.dUtils.haptic`. it wraps `dNative.haptics` with:

- automatic deduplication within an 80ms window to prevent motor stutter
- priority overrides so critical feedback (`error`, `warning`, `success`, `heavy`, `impact`) immediately interrupts low priority feedback (`selection`, `light`)
- container opt out: checks if `target` or any ancestor contains `[haptic="false"]` and suppresses vibration when present
- duration shorthand: accepts a duration in milliseconds directly as `type` or as second argument with `'vibrate'`

```javascript
// standalone call
window.haptic('selection');

// custom duration
window.haptic(100);
window.haptic('vibrate', 100);

// passing element to respect opt out
window.haptic('error', inputElement);
```

#### component integration

bundled framework components automatically trigger haptics on mobile devices:

- `d-toggle`, `d-checkbox`, `d-radiobutton`, `d-slider`, `d-dropdown`, `d-calendar`, `d-context-menu`, `d-icon-button`: `selection`
- `d-hold-button`: `impact` on completion
- `d-otp`: `selection` on typing and completion
- `d-form` and all `static form = true` components (`d-text-input`, `d-otp`, `d-combobox`, `d-datepicker`, `d-color-picker`, `d-file-input`, `d-image-input`, `d-checkbox`, `d-radiobutton`, `d-slider`, `d-toggle`, `d-key`, `d-questionnaire`): `error` on validation errors, `showError()` calls, or post mount `error` property and `error` attribute updates (initial `error` attributes on mount do not fire haptics)

to disable haptics on an individual component or a whole form, add `haptic="false"`:

```html
<d-toggle haptic="false"></d-toggle>

<d-form haptic="false">
  <d-text-input name="email"></d-text-input>
</d-form>
```

#### haptics plugin notes

- desktop systems and desktop web browsers without vibration motors ignore haptic calls gracefully.
- android requires the `VIBRATE` permission in `AndroidManifest.xml` (bundled in runtime scaffolding).
- on ios, vibrate triggers the system vibration alert (the duration parameter is respected on android and web).

<a name="creating-your-own-plugins"></a>

## creating your own plugins

every plugin is a folder with up to four files, one per language. the framework auto discovers any folder under `native/plugins/<name>/` in your project; there is no manifest, no schema, no registry, and no build wiring for you to edit. if the folder is there at build time, the plugin is shipped. two constraints apply: folder names must match the pattern `^[a-z][a-z0-9]*$` (a leading lowercase letter followed by lowercase letters or digits), and a user plugin cannot shadow a core plugin name, because core plugins win. the dframework base application ships a `battery` example plugin under `native/plugins/battery/` that follows the four file layout.

<a name="the-four-file-convention"></a>

### the four file convention

a plugin named `barcode` lives in `native/plugins/barcode/`:

```
native/plugins/barcode/
├── index.js       # required. javascript reference impl. source of truth for method names.
├── Plugin.swift   # optional. ios native impl. method names must match for the methods it implements.
├── Plugin.kt      # optional. android native impl. method names must match for the methods it implements.
└── Plugin.rs      # optional. desktop native impl. method names must match for the methods it implements.
```

three rules govern this layout:

> [!IMPORTANT]
> `index.js` is mandatory for every plugin. it serves as the reference implementation, the source of truth for method names, and the fallback whenever no native implementation is registered for a method. a registered native method that fails rejects instead of falling back.

- `Plugin.swift`, `Plugin.kt`, `Plugin.rs` are all optional. ship whichever native languages your team can support. missing files mean the plugin falls back to the javascript impl on that platform.
- the generated dispatchers (`Plugins.swift`, `Plugins.kt`, `plugins.rs`) and the bridge polyfill (`bridge.js`) inside `native/runtimes/<platform>` are build output, regenerated on every simulate and build. never edit them. your only plugin sources are the four files under `native/plugins/<name>/` (see [runtime lifecycle](getting-started.md#runtime-lifecycle)).
- method names are matched across languages by string equality for the methods a native file does implement. if `index.js` exports `barcode.scan` and `Plugin.swift` implements it natively, it needs a `case "scan":` branch; `Plugin.kt` must match on `"scan"` and `Plugin.rs` must dispatch on `"scan"` for the same method. methods a native file does not implement stay on the javascript impl. parameter shapes and return shapes are each language's own concern, as long as the values sent across the bridge are json encodable.

<a name="the-javascript-reference-implementation"></a>

### the javascript reference implementation

`index.js` returns an object whose keys are method names and whose values are functions. the function body runs in the browser or webview and has access to all the normal browser globals: `window`, `localStorage`, `navigator`, `fetch`, `crypto.subtle`, `MediaSession`, `Notification`, `Audio`, and so on.

the methods run with the full power of the host environment. treat them like ordinary frontend javascript, just packaged into a plugin so the native side can override them per method per platform.

```javascript
// native/plugins/barcode/index.js
return {
  scan() {
    return { ok: false, error: 'not implemented on this platform' };
  },
};
```

<a name="scaffolding-a-plugin"></a>

### scaffolding a plugin

the cli generates the four files with a working javascript impl and stub native files that you fill in:

```bash
dstrn make:plugin barcode
```

this creates `native/plugins/barcode/` with `index.js`, `Plugin.swift`, `Plugin.kt`, and `Plugin.rs`. after editing the methods you care about, the next `dstrn simulate` or `dstrn build` picks them up automatically.

<a name="writing-the-javascript-source-of-truth"></a>

### writing the javascript source of truth

because the javascript impl is the fallback for any missing native file, design it to work everywhere and treat native impls as performance or capability upgrades on top of it. if a feature genuinely cannot work on the web (camera capture, for example), return a clear error from the javascript impl:

```javascript
return {
  async scan() {
    if (typeof navigator === 'undefined' || !navigator.mediaDevices) {
      throw new Error('barcode: camera unavailable in this environment');
    }
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
    stream.getTracks().forEach((t) => t.stop());
    return { value: 'scanned-value', format: 'qr_code' };
  },
};
```

the plugin then upgrades to native implementations on ios and android while keeping the web behavior intact.

<a name="ios-implementation"></a>

### ios implementation

the framework generates a `Plugins.swift` file in the ios runtime project during build that calls into your per plugin `Plugin.swift`. inside your `Plugin.swift`, follow this shape:

```swift
import Foundation

class BarcodePlugin {
    weak var bridge: Bridge?

    init(bridge: Bridge? = nil) {
        self.bridge = bridge
    }

    func handle(method: String, params: [String: Any], callId: String) {
        switch method {
        case "scan":
            scan(callId: callId)
        default:
            bridge?.reject(callId: callId, error: "barcode: unknown method \(method)")
        }
    }

    private func scan(callId: String) {
        // AVCaptureSession setup, delegate callbacks, etc.
        // call bridge?.resolve(callId: callId, result: [...]) on success
        // or bridge?.reject(callId: callId, error: "...") on failure
    }
}
```

the bridge will register `barcode.scan` as a native method at boot. the call returns whatever you pass to `resolve`.

<a name="android-implementation"></a>

### android implementation

the framework generates a `Plugins.kt` dispatcher that routes each method to your `Plugin.kt`. inside your `Plugin.kt`:

```kotlin
package com.dframework.native

import android.content.Context
import org.json.JSONObject

class BarcodePlugin(private val context: Context, private val bridge: Bridge) {
    fun handle(method: String, args: JSONObject, callId: String) {
        when (method) {
            "scan" -> scan(callId)
            else -> bridge.reject(callId, "barcode: unknown method $method")
        }
    }

    private fun scan(callId: String) {
        // CameraX or ML Kit setup
        // call bridge.resolve(callId, JSONObject().put("value", "...")) on success
        // or bridge.reject(callId, "...") on failure
    }
}
```

<a name="desktop-implementation"></a>

### desktop implementation

the framework generates a `plugins.rs` dispatcher. inside your `Plugin.rs`:

```rust
use serde_json::{json, Value};

pub fn handle(method: &str, params: &Value) -> (bool, Value, Value) {
    match method {
        "scan" => (true, json!({ "ok": false, "error": "no camera in desktop build" }), json!(null)),
        _ => (false, json!(null), json!(format!("barcode: unknown method {}", method))),
    }
}
```

desktop webviews can use most browser apis (`fetch`, `crypto.subtle`, `localStorage`, etc), so a desktop plugin typically exists only when you need tauri specific apis like notifications or filesystem access that the browser does not have. if you don't ship a desktop file, the bridge falls back to the javascript impl automatically.

<a name="fallback-rules"></a>

### fallback rules

deciding which implementation runs is per method per platform:

- if `Plugin.swift` declares a `case "scan":` branch on ios, the bridge registers `barcode.scan` as native and every call from javascript is forwarded over the bridge.
- if you delete that branch (or the entire file), the bridge does not register `barcode.scan` as native on ios, so the javascript impl runs in the webview. this is what "fallback" means in practice: there is no platform code path that fails because a native file is missing.
- if the bridge registers a method as native but the native call rejects, the bridge surfaces the rejection to your promise; it does not silently fall back to javascript. design your native impls to either succeed or reject with a clear message.
- desktop audio, desktop notifications, desktop crypto, desktop device, and desktop haptics all currently fall back to javascript (there is no `Plugin.rs` for those in the core framework). write one only if you need platform specific behavior on desktop.

<a name="end-to-end-example-a-barcode-scanner"></a>

### end to end example a barcode scanner

a complete minimal plugin that scans a barcode and returns its value, with a working web fallback and ios / android native stubs.

```javascript
// native/plugins/barcode/index.js
return {
  async scan() {
    if (typeof navigator === 'undefined' || !navigator.mediaDevices) {
      throw new Error('barcode: camera unavailable');
    }
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
    try {
      return { value: 'placeholder-decoded-value', format: 'qr_code' };
    } finally {
      stream.getTracks().forEach((t) => t.stop());
    }
  },
};
```

```swift
// native/plugins/barcode/Plugin.swift
import AVFoundation

class BarcodePlugin {
    weak var bridge: Bridge?

    init(bridge: Bridge? = nil) {
        self.bridge = bridge
    }

    func handle(method: String, params: [String: Any], callId: String) {
        switch method {
        case "scan": scan(callId: callId)
        default: bridge?.reject(callId: callId, error: "barcode: unknown method \(method)")
        }
    }

    private func scan(callId: String) {
        // AVCaptureMetadataOutput with .qr type, callback writes
        // bridge?.resolve(callId: callId, result: ["value": "...", "format": "qr_code"])
    }
}
```

```kotlin
// native/plugins/barcode/Plugin.kt
package com.dframework.native

import android.content.Context
import org.json.JSONObject

class BarcodePlugin(private val context: Context, private val bridge: Bridge) {
    fun handle(method: String, args: JSONObject, callId: String) {
        when (method) {
            "scan" -> scan(callId)
            else -> bridge.reject(callId, "barcode: unknown method $method")
        }
    }

    private fun scan(callId: String) {
        // CameraX + ML Kit, callback writes
        // bridge.resolve(callId, JSONObject().put("value", "...").put("format", "qr_code"))
    }
}
```

```rust
// native/plugins/barcode/Plugin.rs
use serde_json::{json, Value};

pub fn handle(method: &str, params: &Value) -> (bool, Value, Value) {
    match method {
        "scan" => (false, json!(null), json!("barcode: camera not available on desktop")),
        _ => (false, json!(null), json!(format!("barcode: unknown method {}", method))),
    }
}
```

calling this plugin from your application:

```javascript
try {
  const result = await dNative.barcode.scan();
  console.log(result.value, result.format);
} catch (e) {
  notify('could not scan: ' + e.message);
}
```

on ios and android, the native impl runs. on the web, the javascript impl runs. on desktop, the rust dispatch rejects with a clear error. one call site, four implementations.

<a name="troubleshooting"></a>

## troubleshooting

**the bridge never resolves a call.** check that the method is registered as native on the platform you're testing on, and verify the native runtime and toolchain environment with `dstrn native:doctor --<platform>`.

**a method returns a different value across platforms.** check that the json shape you return is the same on every platform. the bridge passes values through `JSONSerialization` on ios, `JSONObject` on android, and `serde_json` on desktop, so the wire format is the same; any difference is in the source language. compare the resolved value in your debugger.

**a plugin folder is not picked up.** make sure the folder name matches `<name>/` and that `index.js` exists. run `dstrn native:status` to list plugin folders discovered in `native/plugins/`.

**native call times out.** the default timeout is thirty seconds, configurable via `native.timeout` in `config/native.js`. if your impl needs longer (large file uploads, network bound work), raise the timeout or break the work into smaller calls.
