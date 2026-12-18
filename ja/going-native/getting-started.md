# ネイティブアプリケーション

- [ネイティブアプリケーション](#ネイティブアプリケーション)
  - [はじめに](#はじめに)
  - [サポート対象プラットフォーム](#サポート対象プラットフォーム)
  - [設定](#設定)
    - [基本セットアップ](#基本セットアップ)
    - [アプリケーション識別子](#アプリケーション識別子)
    - [url設定](#url設定)
    - [静的フォールバック](#静的フォールバック)
  - [開発ワークフロー](#開発ワークフロー)
    - [シミュレーション](#シミュレーション)
    - [ビルド](#ビルド)
  - [ランタイムのライフサイクル](#ランタイムのライフサイクル)
    - [ランタイムコピーと注入](#ランタイムコピーと注入)
    - [情報源](#情報源)
  - [プロジェクト構成](#プロジェクト構成)

<a name="はじめに"></a>

## はじめに

dframeworkを使用するとWebアプリケーションをios、android、desktopプラットフォーム向けのネイティブアプリとしてパッケージ化できます。ネイティブレイヤーは軽量なwebviewラッパーでありアプリケーションロジックを完全にWebベースに保ちながらjavascriptブリッジを通じてデバイスapiへのアクセスを提供します。

個別のコードベースや複雑なビルド設定を必要とするハイブリッドフレームワークとは異なりdframeworkは単一の信頼できる情報源を維持します。ルート、コントローラー、モデル、ビューはWeb環境とネイティブ環境でまったく同じように動作します。

<a name="サポート対象プラットフォーム"></a>

## サポート対象プラットフォーム

フレームワークは3つのプラットフォーム向けにネイティブランタイムを提供します:

- **ios**（wkwebviewを使用したネイティブswiftアプリケーション）
- **android**（android webviewを使用したネイティブkotlinアプリケーション）
- **desktop**（tauriを使用したクロスプラットフォームアプリケーション（rust + webview））

各ランタイムには自動ネットワーク適応、javascriptポリフィル、統一されたブリッジapiが含まれています。カスタムネイティブプラグインが必要な場合を除きアプリケーションにプラットフォーム固有のコードは必要ありません。

<a name="設定"></a>

## 設定

<a name="基本セットアップ"></a>

### 基本セットアップ

ネイティブ設定はプロジェクトルートの[`config/native.js`](../getting-started/configuration.md#config-native)に配置されます。フレームワークは設定を適切なデフォルト値とマージします。

```javascript
export default {
  name: 'myapp',
  identifier: 'com.example.myapp',
  version: '1.0.0',
  build: 1,
};
```

`name`フィールドを省略した場合フレームワークはフォールバックとして[`Config('app.name')`](../getting-started/configuration.md#app-config)を使用します。

フレームワークがあなたの値の下にマージするデフォルトを持つ完全な`config/native.js`リファレンスは次のとおりです。

| キー | デフォルト | 説明 |
| --- | --- | --- |
| `name` | `null`（`app.name`にフォールバック） | ホーム画面とウィンドウタイトルの表示名 |
| `index` | `null`（`app.url`から構築されるurl） | ネイティブコンテナーに読み込まれる初期ウェブページ |
| `ios.index` | `null`（`index`にフォールバック） | ios向けの初期ウェブページのオーバーライド |
| `android.index` | `null`（`index`にフォールバック） | android向けの初期ウェブページのオーバーライド |
| `desktop.index` | `null`（`index`にフォールバック） | desktop向けの初期ウェブページのオーバーライド |
| `identifier` | `'com.dframework.app'` | AppleおよびAndroidパッケージのバンドル識別子 |
| `version` | `'1.0.0'` | ユーザー向けアプリケーションversion文字列 |
| `build` | `1` | インクリメンタルビルド番号 / android version code |
| `fallback` | `'native/static/index.html'` | デフォルトに定義されていますが読み取られることはありません。`native/static/`サイトはディレクトリが存在するとコピーされ、リモートurlが空または到達不可能な場合にロードされます |
| `allowedOrigins` | 解決されたターゲットurlのオリジン | ブリッジ許可リストに追加される追加オリジン |
| `timeout` | `30000` | ネイティブレイヤーの応答タイムアウト（ミリ秒） |
| `icon.source` | `'native/assets/icon.png'` | グローバルなソースアイコン画像パス |
| `ios.icon.source` | `null`（`icon.source`にフォールバック） | iosアイコンのソース。icon composerの`.icon`バンドルも受け付けます |
| `android.icon.source` | `null`（`icon.source`にフォールバック） | androidアイコンのソース。ラスター画像のみ |
| `desktop.icon.source` | `null`（`icon.source`にフォールバック） | desktopアイコンのソース。ラスター画像のみ |
| `icon.background` | `'#ffffff'` | アダプティブアイコンの背景色 |
| `icon.padding` | `0` | アイコンのインセットパディング比率 |
| `splash.enabled` | `true` | ネイティブ起動用スプラッシュを有効にします（iosオーバーレイ、android起動時ウィンドウ背景） |
| `splash.background` | `'#0a0a0a'` | スプラッシュ背景色。`theme.background`が未設定の場合の起動背景色のフォールバック |
| `splash.icon` | `'native/assets/icon.png'` | iosスプラッシュオーバーレイのアイコン |
| `splash.iconSize` | `0.3` | iosスプラッシュアイコンの画面境界に対するスケール |
| `splash.fadeOut` | `300` | iosスプラッシュオーバーレイの退場トランジション時間（ms） |
| `theme.statusBar` | `'light'` | ネイティブステータスバーアイコンの外観 |
| `theme.primary` | `'#d3ac5f'` | ブランドのメインアクセント色 |
| `theme.background` | `'#0a0a0a'` | WebViewとウィンドウコンテナーの背景色。`splash.enabled`がfalseの場合でもios、android、desktopの起動背景色として使用されます |
| `theme.navigationBar` | `'#0a0a0a'` | Androidボトムシステムナビゲーションバーの色 |
| `theme.safeArea` | `true` | WebViewコンテンツがデバイスのセーフエリアを尊重します |
| `ios.orientation` | `'all'` | iosで許可される画面方向 |
| `ios.statusBarHidden` | `false` | iosステータスバーを隠します |
| `ios.teamId` | `null` | iosプロジェクトに書き込まれるapple開発チームid（実機署名用） |
| `android.orientation` | `'unspecified'` | androidで許可される画面方向 |
| `android.minSdk` | `24` | サポートされる最小android sdkバージョン |
| `android.targetSdk` | `34` | ターゲットandroid sdkバージョン |
| `android.permissions` | `['INTERNET']` | androidマニフェストに宣言される権限 |
| `desktop.width` | `1280` | デスクトップアプリケーションウィンドウのデフォルト幅 |
| `desktop.height` | `720` | デスクトップアプリケーションウィンドウのデフォルト高さ |
| `desktop.resizable` | `true` | デスクトップウィンドウのリサイズを許可します |
| `desktop.minWidth` | `800` | デスクトップウィンドウの最小許可幅 |
| `desktop.minHeight` | `600` | デスクトップウィンドウの最小許可高さ |
| `desktop.titleBarStyle` | `'default'` | デスクトップウィンドウのタイトルバーの外観 |

アイコンのソースはプラットフォームごとに解決されます。`ios.icon.source`、`android.icon.source`、`desktop.icon.source`が設定されていればそれを使用し、次にグローバルの`icon.source`、次に`native/assets/icon.png`、最後にフレームワークのデフォルトアイコンを使用します。iosはicon composerの`.icon`バンドル（名前が`.icon`で終わり有効な`icon.json`を含むディレクトリ）も受け付けます。バンドルはiosのソースフォルダに`AppIcon.icon`としてそのまま配置され、xcodeプロジェクトのリソースに登録されてアプリアイコンとして名前付けられます。さらに古いxcodeとiosのバージョン向けに、フォールバックとなるラスター画像から従来のアプリアイコンセットも生成します。不正なバンドルは警告とともにサイズ生成のみにフォールバックします。androidとdesktopにはラスター画像が必要です。`dstrn native:status`を実行するとプラットフォームごとに設定されたアイコンのソースと状態が表示されます。

<a name="アプリケーション識別子"></a>

### アプリケーション識別子

> [!IMPORTANT]
> `config/native.js`の`identifier`はリバースドメイン表記（例: `com.example.myapp`）に従う必要があります。この値は配信後に新しいアプリ掲載情報を公開することなく変更することはできません。

```javascript
export default {
  identifier: 'com.example.myapp',
  version: '2.1.0',
  build: 42,
};
```

`version`文字列はユーザー向けです。`build`番号はリリースごとにインクリメントする必要がありアプリストアでバージョンを区別するために使用されます。

<a name="url設定"></a>

### url設定

デフォルトではネイティブアプリは[`Config('app.url')`](../getting-started/configuration.md#app-config)からコンテンツをロードし、urlに明示的なポートがなくポートがスキームのデフォルト（httpsの`443`、httpの`80`）でない場合は[`Config('app.port')`](../getting-started/configuration.md#app-config)が付与されます。`index`フィールドを設定することでこの動作をオーバーライドできます。

```javascript
export default {
  index: 'https://myapp.com',
  android: { index: 'https://myapp.com/m' },
};
```

`ios.index`、`android.index`、`desktop.index`は1つのプラットフォームでグローバルな`index`をオーバーライドします。値はプラットフォームのキー、次に`index`、次に`app.url`と`app.port`から構築されたurlの順に解決されます。

プラットフォームにもグローバルの`index`にも値がない場合フレームワークはプライマリアプリケーション設定からurlを構築します。これによりapi urlを変更すると手動で同期することなくネイティブビルドが自動的に更新されます。

シミュレーション中フレームワークは環境変数を介して開発サーバーのurlを注入するため本番設定に関係なくlocalhostに対してテストできます。

<a name="静的フォールバック"></a>

### 静的フォールバック

リモートurlにアクセスできない場合のフォールバックとして静的htmlサイトをネイティブアプリケーション内にバンドルできます。これによりオフライン機能を有効にしたりリトライロジックを備えたエラーページを提供したりできます。

```javascript
export default {
  index: 'https://api.myapp.com',
};
```

バンドルされた`native/static/`サイトはディレクトリが存在すると自動的にネイティブバンドルにコピーされます。これを有効にする設定キーはありません。

静的サイトはバンドルされたdframework cssおよびjavascriptランタイムに完全にアクセスできます。フォールバックページで`/css/dstrn.css`と`/js/dstrn.js`を参照すると、参照時にフレームワークがコピーするバンドル済みアセット（フレームワークのフォントを含む）を使用できます。静的ファイルは[`native/static/`](../getting-started/project-structure.md#native-static)ディレクトリに配置してください。フレームワークはビルド中にこのディレクトリをネイティブバンドルにコピーします。編集するのはこのディレクトリのみです。`native/runtimes/`内のプラットフォームごとのコピーはシミュレーションとビルドのたびに上書きされます（[情報源](#情報源)を参照してください）。

最小限のフォールバックページではリロードボタン付きのネットワークエラーを表示できます:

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

ネイティブランタイムはプライマリurlが失敗したときに自動的にフォールバックのロードを試みます。`index`をnullにしてもアプリはオフラインになりません。nullの場合は`app.url`から構築されたurlにフォールバックし、iosではそのリモートurlを先にロードして静的サイトはurlが空または失敗した場合にのみ使用されます。完全なオフラインアプリケーションを構築するには`index`を到達不可能なurlに向け、完全な静的実装を提供してください。すべてのロードがバンドルされたサイトにフォールバックします。

<a name="開発ワークフロー"></a>

## 開発ワークフロー

<a name="シミュレーション"></a>

### シミュレーション

開発中にネイティブ環境でアプリケーションをテストするには`simulate`コマンドを使用します。サーバーがまだ実行されていない場合フレームワークは自動的にサーバーを起動します。

```bash
dstrn simulate --ios
dstrn simulate --android
dstrn simulate --desktop
dstrn simulate --ios --device="iphone 15"
```

iosとandroidでは`--device=<name|udid|serial>`を渡すことで特定のシミュレーター、エミュレーター、接続された実機を対象にできます。省略した場合、複数のターゲットが利用可能な対話的ターミナルでは選択を求められます。iosはまずシミュレーターを最適な1台に集約するため、シミュレーターが複数あるだけでは表示されません。非対話実行では決定的なデフォルトが維持されます。最適なシミュレーターまたは最初の利用可能なandroidターゲットを使用し、シミュレーターがない場合は唯一の利用可能なios実機にフォールバックします。

ターゲットデバイスまたはシミュレーターはローカル開発サーバーに接続します。ブラウザと同様にリフレッシュ後にアプリケーションコードの変更が即座に反映されます。

`r`キーを押してネイティブアプリをリフレッシュします。`q`キーを押して終了します。

<a name="ビルド"></a>

### ビルド

`build`コマンドは配信用の本番バイナリをコンパイルします。ビルドはプラットフォームごとに整理され[`native/builds/`](../getting-started/project-structure.md#native-builds)に出力されます。

```bash
dstrn build --ios
dstrn build --android
dstrn build --desktop
```

本番ビルドでは設定された`index` urlが使用されます。明示的な値を設定していない場合フレームワークは[`config/app.js`](../getting-started/configuration.md#app-config)の本番apiエンドポイントを使用します。

ビルドにはプラットフォーム固有のツールチェーンが必要です。環境セットアップの手順については[ビルドと配信のドキュメント](build-distribution.md)を参照してください。

<a name="ランタイムのライフサイクル"></a>

## ランタイムのライフサイクル

<a name="ランタイムコピーと注入"></a>

### ランタイムコピーと注入

ネイティビルドには3つの異なる場所が関係します。これらを混同することが最も一般的なネイティブの間違いです:

1. **フレームワークランタイムテンプレート**はフレームワークパッケージ内の`runtimes/<platform>`に同梱されます（`node_modules/@dstrn/framework/runtimes/`またはフレームワークリポジトリ）。ios、android、desktopのマスターシェルプロジェクトです。ユーザープロジェクトから編集することはありません。
2. **プロジェクトランタイムコピー**はプロジェクトの`native/runtimes/<platform>`に配置されます。コピーが存在しない場合にのみフレームワークがマスターテンプレートをここにコピーします。コピーは`dstrn init`時またはそのプラットフォームの初回の`simulate`もしくは`build`時に作成されます。既存のコピーが上書きコピーされることはありません。ただし既存コピー内のフレームワーク所有ファイルの一部（androidのgradleおよびwrapperバージョン、不足しているiosのentitlementsファイル）はsimulateとbuildのたびにその場で更新されます。これは唯一のユーザーコピーです。テンプレートファイルは直接編集でき編集はシミュレーションとビルドをまたいで保持されますが、注入が所有するファイルは再生成されます。`native/runtimes/<platform>/.dframework-runtime.json`のマニフェストがテンプレートファイルのハッシュを記録し決して手で編集してはいけません。デフォルトのプロジェクトgitignoreはこのディレクトリをバージョン管理から除外するため、コピーを削除する前に重要なローカル編集を別の場所に保管してください。
3. **ビルド出力**はコンパイル後に`native/builds/<platform>`に配置されます。これも生成物です。

`simulate`と`build`のたびにフレームワークはプロジェクト設定をプロジェクトランタイムコピーにその場で注入してからコンパイルします。注入は所有するファイルを上書きします。これにはアプリアイデンティティ（名前、識別子、バージョン、ビルド番号、向き、android権限）、テーマカラー、スプラッシュ設定、ターゲットurlと許可オリジン、解決されたプラットフォームごとのアイコンから生成されるすべてのアイコンサイズ、`native/static/`サイト全体の各プラットフォーム静的ディレクトリへのコピー（アセットパスが書き換えられ参照時にはコンパイル済みの`dstrn.css`と`dstrn.js`が同梱されます）、`native/plugins/`から生成されるブリッジポリフィルとプラグインディスパッチャ、`Info.plist`、`project.pbxproj`、`AndroidManifest.xml`、`build.gradle`、`strings.xml`、`themes.xml`、`colors.xml`、`tauri.conf.json`、`ViewController.swift`、`MainActivity.kt`に挿入されるアイデンティティまたはシェルの値が含まれます。それらのファイルへの直接編集は上書きされますが、他のテンプレートファイルへの編集は保持されます。

> [!IMPORTANT]
> `native/runtimes/`内の注入が所有するファイルを決して編集しないでください。これにはアイデンティティファイル（`Info.plist`、`project.pbxproj`、`AndroidManifest.xml`、`build.gradle`、`strings.xml`、`themes.xml`、`tauri.conf.json`）、`ViewController.swift`と`MainActivity.kt`に注入されたシェル値、プラットフォームごとの静的コピー（iosのソースフォルダ内の`static/index.html`、androidの`assets/static/index.html`、desktopの`dist/`）、生成されたアイコン出力、生成ファイル（`bridge.js`、`Plugins.swift`、`Plugins.kt`、`plugins.rs`）が含まれます。注入は次の`simulate`または`build`でそれらを上書きするため編集は無意味です。コピー内の他のすべてのファイルは直接編集できるテンプレートファイルです。編集は保持され`dstrn native:update`が上流テンプレートの変更と照合します。`native/runtimes/<platform>/.dframework-runtime.json`を決して手で編集しないでください。照合に使用するテンプレートハッシュが記録されています。

ランタイムシェル自体への変更は、上記の注入所有ファイルを除き、`native/runtimes/<platform>/`内の対応するテンプレートファイルを直接編集して行います（例: アプリ名で名付けられたiosのソースフォルダ内の`AppDelegate.swift`）。直接編集は`simulate`と`build`をまたいで保持されます。`native/runtimes/<platform>/.dframework-runtime.json`のマニフェストがテンプレートのハッシュを記録し決して手で編集してはいけません。`dstrn native:update`は出荷時のテンプレートとの三者間照合を行います: 触れていないファイルは出荷時のバージョンに更新され、変更したファイルは保持され上流も変更されている場合は競合として報告され（終了コード1）、手動でマージできます。新しい上流ファイルはコピーされ（同じパスに異なる内容のファイルが既に存在する場合は競合）、触れていない上流削除ファイルは削除され（変更したファイルが上流で削除された場合は削除されず競合として報告されます）、削除したファイルは黙って復元されず報告されます。削除された`native/patches/`オーバーレイから移行する場合: 各パッチファイルを対応するランタイムパスに一度コピーしてから`native/patches/`を削除してください。それらのファイルは以後直接編集として扱われますが、これは除外されないテンプレートファイルにのみ有効で、注入所有ファイルを対象にしたパッチはもはや注入に優先しません。

<a name="情報源"></a>

### 情報源

| 変更内容 | 編集するファイル | 編集しないファイル |
| -------- | ---------------- | ------------------ |
| アプリ名、識別子、バージョン、ビルド番号、向き、権限、テーマ、スプラッシュ、ターゲットurl | `config/native.js` | `Info.plist`、`build.gradle`、`AndroidManifest.xml`、`strings.xml`、`themes.xml`、`tauri.conf.json` |
| アプリアイコン | `config/native.js`のアイコンブロックまたは`native/assets/icon.png` | ランタイムコピー内の生成アイコンサイズ |
| オフライン用または静的フォールバックページ | `native/static/index.html`（全プラットフォーム共通の1つのコピー） | `native/runtimes/`内のプラットフォームごとの`static/index.html` |
| 新しいネイティブ機能 | `native/plugins/<name>/`の4ファイル規約 | ランタイムコピー内の生成`Plugins.*`ディスパッチャ |
| ランタイムシェルやwebviewのカスタマイズ | `native/runtimes/<platform>/`内の対応するテンプレートファイル（直接編集、シミュレーションとビルドをまたいで保持） | 注入所有ファイル（アイデンティティ、生成物、静的コピー、アイコン出力） |
| ネイティブシェルやwebviewの動作そのもの | フレームワークパッケージ内のフレームワークランタイムテンプレート。`dstrn native:update`で取り込みます | プロジェクト内`native/runtimes/`の注入所有ファイル |

<a name="プロジェクト構成"></a>

## プロジェクト構成

ネイティブアセットと設定はプロジェクトルートの`native`ディレクトリに配置されます:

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

フレームワークはランタイムテンプレートを不足時に一度だけ`native/runtimes/`にコピーしコンパイル中に`builds`ディレクトリを生成します。`native/builds/`は生成物で、デフォルトのプロジェクトgitignoreは両方のディレクトリをバージョン管理から除外します。ランタイムコピーには再生成される注入所有ファイルと直接編集したテンプレートファイルが共存します。テンプレートファイルは自由に編集し`dstrn native:update`で照合してください（[ランタイムのライフサイクル](#ランタイムのライフサイクル)を参照してください）。

ラスターアイコンは1024x1024ピクセル以上にしてください。フレームワークはビルドプロセス中に各プラットフォームに必要なすべてのサイズと形式を自動的に生成します。iosでは代わりにicon composerの`.icon`バンドルを使用できます（[設定](#設定)を参照してください）。