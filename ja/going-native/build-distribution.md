# ビルドと配信

- [ビルドと配信](#ビルドと配信)
  - [はじめに](#はじめに)
  - [環境のセットアップ](#環境のセットアップ)
    - [ios要件](#ios要件)
    - [android要件](#android要件)
    - [desktop要件](#desktop要件)
  - [アプリケーションのビルド](#アプリケーションのビルド)
    - [iosビルド](#iosビルド)
    - [androidビルド](#androidビルド)
    - [desktopビルド](#desktopビルド)
  - [コード署名](#コード署名)
    - [ios署名](#ios署名)
    - [android署名](#android署名)
  - [配信](#配信)
    - [app storeへの提出](#app-storeへの提出)
    - [google playへの提出](#google-playへの提出)
    - [desktop配信](#desktop配信)
  - [バージョン管理](#バージョン管理)

<a name="はじめに"></a>

## はじめに

本番ビルドはアプリケーションを配信可能なプラットフォーム固有のバイナリにコンパイルします。シミュレーションとは異なりビルドでは実機デバイスにインストールしたりアプリストアに提出したりできる完全に自己完結したパッケージが作成されます。

ビルドではまずプロジェクトランタイムコピーの存在が確認されます（`native/runtimes/<platform>`。不足している場合にのみフレームワークのランタイムテンプレートから一度コピーされます）。次に`config/native.js`の値、`native/static/`サイト、`native/plugins/`実装がそのコピーにその場で注入されてからコンパイルされます。注入は所有するファイルを上書きするため、アイデンティティ、シェル、生成物、静的コピー、アイコン出力への直接編集は失われます。他のテンプレートファイルへの編集は保持され`dstrn native:update`で出荷時のテンプレートと照合されます。詳細は[ランタイムのライフサイクル](getting-started.md#ランタイムのライフサイクル)を参照してください。

<a name="環境のセットアップ"></a>

## 環境のセットアップ

対象とする各プラットフォームのツールチェーンをインストールしてください。一般的な環境チェックリストには`dstrn doctor`、ネイティブツールチェーンの確認には`dstrn native:doctor --<platform>`を実行してください。

<a name="ios要件"></a>

### ios要件

iosビルドには完全なxcodeアプリケーション（mac app storeまたはapple developerポータルから入手可能）がインストールされたmacosシステムが必要です:

```bash
xcodebuild -version
```

コマンドライン開発者ツールがアクティブなxcodeインストールを指していることを確認します:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

iosアプリケーションに署名して配信するにはアクティブなapple developerアカウントが必要です。開発ビルドはアカウントに登録されたデバイスに直接インストールできます。app storeへの配信にはapple developer programへの登録が必要です。

<a name="android要件"></a>

### android要件

androidビルドはmacos、linux、windowsで動作します。android sdkとプラットフォームツールをインストールします:

```bash
# インストールを確認
adb --version
```

java開発キット（jdk 17からjdk 21に対応）が必要です。フレームワークは環境変数`JAVA_HOME`が対応バージョンのjdkを指している場合はそれを優先し、それ以外の場合はandroid studioのバンドルjbrランタイム、macosの`java_home`、または`PATH`上の`java`を自動検出します。

androidリリースの署名にはキーストアが必要です。java keytoolを使用して生成します:

```bash
keytool -genkey -v -keystore release.keystore -alias myapp -keyalg RSA -keysize 2048 -validity 10000
```

キーストアファイルはプロジェクトディレクトリの外に保管してください。バージョン管理には絶対にコミットしないでください。

<a name="desktop要件"></a>

### desktop要件

desktopビルドにはrustツールチェーンとtauri cliが必要です:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
cargo install tauri-cli
```

インストールを確認します:

```bash
cargo tauri --version
```

linuxでは、desktopビルドにシステム開発ライブラリ（`build-essential`、`libwebkit2gtk-4.0-dev`または`libwebkit2gtk-4.1-dev`、`libssl-dev`、`libgtk-3-dev`など）も必要です。

desktopビルドはプラットフォーム固有のインストーラーを生成します。macosではdmgとappバンドルが出力されます。windowsではmsiインストーラーとexeが出力されます。linuxではdebおよびappimage形式が生成されます。

<a name="アプリケーションのビルド"></a>

## アプリケーションのビルド

<a name="iosビルド"></a>

### iosビルド

```bash
dstrn build --ios
```

ビルドプロセスはswiftコードをコンパイルし、設定と解決済みアイコンを注入し（必要なすべてのサイズを生成するか、解決されたiosアイコンがicon composerの`.icon`バンドルの場合はそれをコピーします）、アプリケーションをアーカイブします。出力は[`native/builds/ios/`](getting-started.md#プロジェクト構成)に保存されます。

実機デバイスでのテストではビルドに開発証明書で署名する必要があります。生成されたアーカイブを開いて開発チームを選択するとxcodeがこれを自動的に処理します。または`config/native.js`で`ios.teamId`を設定するとフレームワークが生成されたxcodeプロジェクトに`DEVELOPMENT_TEAM`を書き込みます。

app storeへの提出には配信証明書でビルドしxcodeまたはtransporterアプリを使用してアップロードします。

<a name="androidビルド"></a>

### androidビルド

```bash
dstrn build --android
```

これにより[`native/builds/android/`](getting-started.md#プロジェクト構成)に未署名のapkが生成されます。テンプレートには署名設定がないため未署名のapkはインストールできません。`adb install`でも拒否されます。デバイスへのインストールやplay storeへの提出の前に署名を設定してください（[android署名](#android署名)を参照してください）。

<a name="desktopビルド"></a>

### desktopビルド

```bash
dstrn build --desktop
```

tauriのビルドプロセスはrustコードをコンパイルし現在のプラットフォーム向けのインストーラーを生成します。依存関係がコンパイルされるため初回実行時には数分かかります。

出力先はオペレーティングシステムによって異なります:
- macos: [`native/builds/desktop/`](getting-started.md#プロジェクト構成)内のdmgおよびappバンドル
- windows: msiインストーラーおよびスタンドアロンexe
- linux: debパッケージおよびappimage

デスクトップアプリケーションはローカル配信のためにコード署名を必要としませんがセキュリティ警告を避けるために広範な配信時には署名することをお勧めします。

<a name="コード署名"></a>

## コード署名

<a name="ios署名"></a>

### ios署名

iosではすべてのアプリケーションに署名が必要です。xcodeで開発チームを選択した場合、または`config/native.js`で`ios.teamId`を設定してフレームワークに注入させた場合、開発署名が自動的に行われます。配信署名には以下が必要です:

1. 有効なメンバーシップを持つapple developerアカウント
2. キーチェーンにインストールされた配信証明書
3. アプリ識別子に対応するプロビジョニングプロファイル

生成されたxcarchiveをxcodeで開き配信証明書を選択してapp storeへの提出用またはアドホック配信用にエクスポートします。

<a name="android署名"></a>

### android署名

テンプレートの`build.gradle`には署名設定がないため、追加してリリースビルドタイプをそれに向けてください:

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

これにより`dstrn build --android`で署名済みapkが生成されます。代わりに手動で署名する場合は署名後にアライメントを無効にしないよう先に整列してください。順序は`zipalign`が先で`apksigner sign`が後です:

```bash
zipalign -v 4 app-release-unsigned.apk app-release-aligned.apk
apksigner sign --ks release.keystore --out app-release.apk app-release-aligned.apk
apksigner verify app-release.apk
```

> [!CAUTION]
> リリース用キーストアとパスワードはプロジェクトリポジトリの外部に安全に保管してください。キーストアを紛失すると既存のgoogle playアプリケーションを更新できなくなります。

<a name="配信"></a>

## 配信

<a name="app-storeへの提出"></a>

### app storeへの提出

スクリーンショット、説明、メタデータを準備してapp storeの掲載情報を設定します。xcodeまたはappleのtransporterアプリケーションを使用して署名済みipaをアップロードします。

審査プロセスには通常24から48時間かかります。設定したurlがappleの審査担当者がアクセスできる本番サーバーを指していることを確認してください。

<a name="google-playへの提出"></a>

### google playへの提出

google play consoleで新しいアプリケーションを作成します。署名済みapkをアップロードしスクリーンショットと説明を入力してストア掲載情報を完成させます。

google playは段階的ロールアウトをサポートしています。最初にユーザーの一部にリリースし問題を監視した後に徐々に公開範囲を広げることができます。

<a name="desktop配信"></a>

### desktop配信

デスクトップアプリケーションはダウンロード可能なインストーラーとしてユーザーに直接配信できます。Webサイトでファイルをホストするかgithub releasesなどのサービスを使用します。

より広範な配信を行う場合は以下を検討してください:
- macos: appleによる公証およびmac app store経由の配信
- windows: smartscreen警告を回避するためのコード署名証明書
- linux: snapcraftやflathubなどのパッケージリポジトリへの提出

<a name="バージョン管理"></a>

## バージョン管理

各リリース前に[`config/native.js`](getting-started.md#アプリケーション識別子)のバージョン番号とビルド番号をインクリメントします:

```javascript
export default {
  version: '1.2.0',
  build: 15,
};
```

version文字列はユーザー向けでありセマンティックバージョニングに従います。

> [!IMPORTANT]
> ユーザー向けの`version`文字列が変更されていない場合でもapp storeへの提出ごとに`build`整数をインクリメントする必要があります。重複したビルド番号を持つ提出はapp storeによって拒否されます。