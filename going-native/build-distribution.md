# build and distribution

- [build and distribution](#build-and-distribution)
  - [introduction](#introduction)
  - [environment setup](#environment-setup)
    - [ios requirements](#ios-requirements)
    - [android requirements](#android-requirements)
    - [desktop requirements](#desktop-requirements)
  - [building applications](#building-applications)
    - [ios builds](#ios-builds)
    - [android builds](#android-builds)
    - [desktop builds](#desktop-builds)
  - [code signing](#code-signing)
    - [ios signing](#ios-signing)
    - [android signing](#android-signing)
  - [distribution](#distribution)
    - [app store submission](#app-store-submission)
    - [google play submission](#google-play-submission)
    - [desktop distribution](#desktop-distribution)
  - [version management](#version-management)

<a name="introduction"></a>

## introduction

production builds compile your application into platform specific binaries ready for distribution. unlike simulation, builds create fully self contained packages that can be installed on physical devices or submitted to app stores.

a build first ensures the project runtime copy exists at `native/runtimes/<platform>` (copied once from the framework runtime templates when missing), injects your `config/native.js` values, `native/static/` site, and `native/plugins/` implementations into that copy in place, and only then compiles it. injection overwrites the files it owns, so direct edits to identity, shell, generated, static copy, or icon output files are lost; edits to the other template files persist and are reconciled with the shipped templates by `dstrn native:update`. see [runtime lifecycle](getting-started.md#runtime-lifecycle) for the full model.

<a name="environment-setup"></a>

## environment setup

install the toolchain for each platform you target. run `dstrn doctor` for the general environment checklist and `dstrn native:doctor --<platform>` for native toolchain checks.

<a name="ios-requirements"></a>

### ios requirements

ios builds require a macos system with the full xcode application installed (available from the mac app store or apple developer portal):

```bash
xcodebuild -version
```

ensure the command line developer tools point to your active xcode installation:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

you need an active apple developer account to sign and distribute ios applications. development builds can be installed directly on devices registered in your account. app store distribution requires enrollment in the apple developer program.

<a name="android-requirements"></a>

### android requirements

android builds work on macos, linux, and windows. install the android sdk and platform tools:

```bash
# verify installation
adb --version
```

you need a java development kit (jdk 17 to jdk 21 are supported). the framework checks `JAVA_HOME` first if it points to a supported jdk, and otherwise detects android studio's bundled jbr runtime, macos `java_home`, or `java` on `PATH`.

signing android releases requires a keystore. generate one using the java keytool:

```bash
keytool -genkey -v -keystore release.keystore -alias myapp -keyalg RSA -keysize 2048 -validity 10000
```

store the keystore file outside your project directory. never commit it to version control.

<a name="desktop-requirements"></a>

### desktop requirements

desktop builds require the rust toolchain and tauri cli:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
cargo install tauri-cli
```

verify the installation:

```bash
cargo tauri --version
```

on linux, desktop builds also require system development libraries (including `build-essential`, `libwebkit2gtk-4.0-dev` or `libwebkit2gtk-4.1-dev`, `libssl-dev`, and `libgtk-3-dev`).

desktop builds produce platform specific installers. on macos, the output is a dmg and app bundle. on windows, you get an msi installer and exe. on linux, the framework generates deb and appimage formats.

<a name="building-applications"></a>

## building applications

<a name="ios-builds"></a>

### ios builds

```bash
dstrn build --ios
```

the build process compiles swift code, injects your configuration and resolved icons (generating all required sizes, or copying an icon composer `.icon` bundle when the resolved ios icon is one), and archives the application. the output appears in [`native/builds/ios/`](getting-started.md#project-structure).

for physical device testing, the build must be signed with a development certificate. xcode handles this automatically if you open the generated archive and select your development team, or set `ios.teamId` in `config/native.js` and the framework writes `DEVELOPMENT_TEAM` into the generated xcode project.

for app store submission, build with a distribution certificate and upload using xcode or the transporter app.

<a name="android-builds"></a>

### android builds

```bash
dstrn build --android
```

this produces an unsigned apk in [`native/builds/android/`](getting-started.md#project-structure). the template ships no signing config, and an unsigned apk cannot be installed: `adb install` rejects it, so configure signing (see [android signing](#android-signing)) before installing on a device or submitting to the play store.

<a name="desktop-builds"></a>

### desktop builds

```bash
dstrn build --desktop
```

the tauri build process compiles rust code and generates installers for your current platform. builds take several minutes on first run as dependencies are compiled.

output location depends on your operating system:
- macos: dmg and app bundle in [`native/builds/desktop/`](getting-started.md#project-structure)
- windows: msi installer and standalone exe
- linux: deb package and appimage

desktop applications do not require code signing for local distribution but should be signed for wider distribution to avoid security warnings.

<a name="code-signing"></a>

## code signing

<a name="ios-signing"></a>

### ios signing

ios requires all applications to be signed. development signing happens automatically when you select a development team in xcode, or when you set `ios.teamId` in `config/native.js` and let the framework inject it. distribution signing requires:

1. apple developer account with active membership
2. distribution certificate installed in keychain
3. provisioning profile for your app identifier

open the generated xcarchive in xcode, select your distribution certificate, and export for app store submission or ad hoc distribution.

<a name="android-signing"></a>

### android signing

the template `build.gradle` has no signing config, so add one and point the release build type at it:

```groovy
android {
    signingConfigs {
        release {
            storeFile file(System.getenv('RELEASE_STORE_FILE') ?: 'release.keystore')
            storePassword System.getenv('RELEASE_STORE_PASSWORD')
            keyAlias System.getenv('RELEASE_KEY_ALIAS')
            keyPassword System.getenv('RELEASE_KEY_PASSWORD')
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

with that in place, `dstrn build --android` produces a signed apk. if you sign manually instead, align before signing, because signing after alignment would invalidate it: `zipalign` first, then `apksigner sign`, then verify:

```bash
zipalign -v 4 app-release-unsigned.apk app-release-aligned.apk
apksigner sign --ks release.keystore --out app-release.apk app-release-aligned.apk
apksigner verify app-release.apk
```

> [!CAUTION]
> store release keystores and passwords securely outside the project repository. losing the keystore makes updating existing google play applications impossible.

<a name="distribution"></a>

## distribution

<a name="app-store-submission"></a>

### app store submission

prepare your app store listing with screenshots, description, and metadata. upload the signed ipa using xcode or apple's transporter application.

the review process typically takes 24 to 48 hours. ensure your configured url points to a production server that apple's reviewers can access.

<a name="google-play-submission"></a>

### google play submission

create a new application in the google play console. upload the signed apk and complete the store listing with screenshots and description.

google play supports staged rollouts. you can release to a percentage of users first and gradually increase availability after monitoring for issues.

<a name="desktop-distribution"></a>

### desktop distribution

desktop applications can be distributed directly to users as downloadable installers. host the files on your website or use a service like github releases.

for wider distribution, consider:
- macos: notarization with apple and distribution via the mac app store
- windows: code signing certificate to avoid smartscreen warnings
- linux: submit to package repositories like snapcraft or flathub

<a name="version-management"></a>

## version management

increment the version number and build number in [`config/native.js`](getting-started.md#application-identity) before each release:

```javascript
export default {
  version: '1.2.0',
  build: 15,
};
```

the version string is user facing and follows semantic versioning.

> [!IMPORTANT]
> the `build` integer must increment with every submission to app stores, even if the user facing `version` string remains unchanged. app stores reject submissions with duplicate build numbers.
