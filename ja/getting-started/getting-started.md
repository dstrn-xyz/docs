# スタートガイド

- [dframeworkの紹介](#dframeworkの紹介)

  - [なぜdframeworkなのか？](#なぜdframeworkなのか？)

- [要件](#要件)

- [アプリケーションの作成](#アプリケーションの作成)

  - [フレームワークのインストール](#フレームワークのインストール)
  - [プロジェクトの初期化](#プロジェクトの初期化)
  - [ランタイムの起動](#ランタイムの起動)

- [最初の1時間](#最初の1時間)

- [最初のページ](#最初のページ)

- [最初のモデル](#最初のモデル)

- [30秒で分かる設定](#30秒で分かる設定)

- [次のステップ](#次のステップ)

<a name="dframeworkの紹介"></a>

## dframeworkの紹介

dframeworkは妥協のないアプリケーション開発アプローチを具現化したフレームワークです。柔軟性よりもアーキテクチャの一貫性を優先し、リクエストライフサイクルを完全に制御します。競合するパラダイムや交換可能な層は存在しません。フレームワークそのものがアプリケーションです。

<a name="なぜdframeworkなのか？"></a>

### なぜdframeworkなのか？

現代の開発は断片化したツール、多層の抽象化、交換可能なアーキテクチャへの依存を強めています。これが設定疲れやアーキテクチャの不整合を生み出しています。dframeworkは厳格で統合された環境を強制することで、正反対のアプローチをとります。

このトレードオフは明示的であり、採用前に知っておく価値があります。

- ルーティング、レンダリング、コンポーネント、スタイリング、アセット、状態管理、コンパイル、トランスポート、ネイティブランタイムは一つのシステムです。webスタックの部分的な採用モードもサードパーティのプラグインマーケットプレイスもありません。
- ディレクトリ構造、ライフサイクル動作、規約は強制されます。フレームワークが方向転換したとき、互換性レイヤーに運ばれるのではなくアプリケーションは前方へ移行します。
- その代わりに、新規プロジェクトにはアーキテクチャの決定事項が残らず、フレームワークはリクエストライフサイクル全体を一つのランタイムとして最適化できます。

<a name="要件"></a>

## 要件

dframeworkにはnode >= 22が必要です。

開始する前に知っておくべきバージョンの詳細が二つあります。

- 組み込みのsqliteドライバーにはnode >= 22.5が必要です（`node:sqlite`を使用します）。サポート対象バージョンの一部ではこのモジュールに`--experimental-sqlite`フラグが必要ですが、`dstrn` cliは自ら生成する子プロセス（`serve`ワーカー、`simulate`、`test`）にのみ自動で追加します。インプロセスのコマンド（`migrate`、`tinker`、`queue:work`、本番`serve`）は該当バージョンでは`NODE_OPTIONS=--experimental-sqlite`かnode >= 22.13が必要です。それ以前のnodeではsqliteはまったく利用できません。
- ネイティブトランスポートアドオンはnode 22、23、24、25、26向けにmacos、linux、windows x64でプリビルトされています。対象外のnodeバージョンやプラットフォームでは、フレームワークは起動時に警告を出して自動的にnode httpトランスポートへフォールバックします。動作は止まりませんが、ベンチマークのネイティブ性能特性はフォールバック時には適用されません。

<a name="アプリケーションの作成"></a>

## アプリケーションの作成

<a name="フレームワークのインストール"></a>

### フレームワークのインストール

npm経由でフレームワークパッケージをグローバルにインストールします。これによりアプリケーションの初期化や管理に必要な`dstrn`コマンドラインツールが提供されます。`advisor`、`dispatch`、`drop`、`logs:clear`、`migrate:squash`、`queue:status`、`schedule:list`、`native:status`、`make:plugin`、`make:test`を含む完全なコマンドリファレンスは[CLIドキュメント](../other/cli.md)にあります。

```bash
npm install -g @dstrn/framework
```

<a name="プロジェクトの初期化"></a>

### プロジェクトの初期化

新しいアプリケーションを生成し、移動します。

```bash
dstrn init myapp
cd myapp
```

initはベースプロジェクトをスキャフォールドし、`.env.example`を`.env`へコピーし、`APP_KEY`を自動生成します。スキャフォールドのデフォルトはsqlite（`DB_DRIVER=sqlite`、データベースファイルは`database/database.sqlite`）であるため、外部サービスなしでプロジェクトが最初から最後まで動作します。mysqlとpostgresは`DB_DRIVER`の変更で利用可能であり、詳細は[設定ドキュメント](./configuration.md)および[データベースドキュメント](../database/database.md) を参照してください。

<a name="ランタイムの起動"></a>

### ランタイムの起動

アプリケーションサーバーを起動します。

```bash
dstrn serve
```

ターミナルに表示されるurlを開きます。スキャフォールドはルート（`/`）でホームページを提供します。urlが応答しない場合はまずターミナル出力を確認してください。起動時にフレームワークはトランスポートの選択（ネイティブまたはhttpフォールバック）と設定エラーをログに記録します。

<a name="最初の1時間"></a>

## 最初の1時間

アプリケーションコードを書く前に、新しいプロジェクトで環境チェックを一度実行します。

```bash
dstrn doctor
```

チェックごとに1行を出力し、失敗にはそれを修正する正確なコマンドが付きます。

- nodeバージョン。statusはインストール済みフレームワークパッケージのengines範囲とnodeリリースを比較します。バージョンが指摘された場合はサポート対象のリリースをインストールします（例: `nvm install 22`）。
- sqliteフラグ。組み込みsqliteドライバーが`--experimental-sqlite`を必要とするのはnode 22.5から22.12、23.0から23.3のみで、それ以降の22系・23系のマイナーでは不要です。`dstrn` cliは自ら生成する子プロセスにこれを追加しますが、インプロセスのコマンド（`migrate`、`migrate:status`、`migrate:rollback`、`migrate:squash`、`seed`、`drop`、`advisor`、`tinker`、`queue:work`、本番`serve`など）では環境変数から必要です: `NODE_OPTIONS=--experimental-sqlite dstrn migrate`。
- `APP_KEY`。initが生成します。欠けている場合は`dstrn key:generate`を実行します。
- ネイティブアドオン。プリビルトのトランスポートアドオンはインストール済みパッケージ内の`dfws/dfws_<platform>_<arch>_<abi>.node`にあります。欠けている場合フレームワークはnode httpトランスポートへフォールバックし、起動時に警告を出しますが、`app.transport`が明示的に`native`の場合は起動に失敗します。再インストールしてダウンロードを再実行します: プロジェクト内のローカルコピーは`npm install`、グローバルcliは`npm install -g @dstrn/framework`。
- テンプレートキャッシュ。initは`~/.dframework/templates/v<version>/`（`DFRAMEWORK_CACHE_DIR`が設定されていればその配下）のキャッシュからベースプロジェクトをコピーします。マーカーや`package.json`が欠けたキャッシュは自動的に再取得されます。フレームワークパッケージの再インストールで再取得されるのはマーカーや`package.json`が欠けている場合のみです。マーカーが残ったまま壊れたキャッシュでは、そのディレクトリを削除して新しいディレクトリで`dstrn init <name>`を実行します（initは空でないディレクトリを拒否します）。

doctorは起動時に使われるトランスポート（ネイティブアドオンまたはhttpフォールバック）も報告します。対象はインストールと環境のみです。`dstrn architecture`はアプリケーションのアーキテクチャを、`dstrn native:doctor`はプラットフォームのツールチェーンを確認します。チェックリストが正常でも問題が残る場合はこれらを実行してください。

<a name="最初のページ"></a>

## 最初のページ

次に独自のページを追加します。この例はスキャフォールドには存在しません。urlに現れた名前に挨拶する`/hello/:name`の挨拶ページです。以下の各ブロックは完全なファイル（または追記する完全な1行）なので、そのままコピーして動作します。

1. `routes/web.js`にこの行を追加します。ルートは、どの受信urlにどのコントローラーメソッドが応答するかを定めます。`:name`は1つのurlセグメントをパラメータとして取り込むため、この行は`/hello/anything`にマッチします。

```javascript
Route.get('/hello/:name', 'GreetingController@hello');
```

2. `controllers/GreetingController.js`を次の内容で作成します。コントローラーはプレーンなクラスです。フレームワークがそれを作成し、ルートに名指しされたメソッドを呼び出します。メソッドはリクエストを`req`として受け取り、取り込まれたセグメントはデコードされた状態で`req.params.name`から取得できます。`render(view, data)`はそのデータをビューに渡してレンダリングし、レスポンスを*返します*。コントローラーがレスポンスオブジェクトに直接書くことは決してありません。

```javascript
export default class GreetingController {
  hello(req) {
    return render('greeting', { name: req.params.name });
  }
}
```

3. `views/greeting.d`を次の内容で作成します。`.d`ファイルがhtmlテンプレートです。`@extends`で共有レイアウトを引き継ぎ、`@section('content')`がレイアウトの`@yield('content')`に埋め込む部分を提供し、`{{ name }}`が値をhtmlエスケープして表示するため、urlの文字列がページにマークアップを注入することは決してありません。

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

4. 起動時に表示されたurlで`/hello/world`を開きます。「hello world」という見出しが表示されるはずです。urlの名前を変更すると挨拶も変わります。取り込まれたセグメントがurl→ルートパラメータ→コントローラー→ビューデータ→エスケープされた出力という順に流れるためです。localモードではサーバーが新しいファイルや編集を再起動なしで取り込みます。

これがすべてのページの型です。ルート、コントローラー、ビューです。パラメータ、制約、グループ、名前付きルートを含むルーティングの詳細は[ルーティングドキュメント](../fundamentals/routing.md) に、コントローラーの規約は[コントローラードキュメント](../fundamentals/controllers.md) に、ビュー構文全体は[ビュードキュメント](../fundamentals/views.md) にあります。

<a name="最初のモデル"></a>

## 最初のモデル

次に実テーブルの投稿を一覧表示します。モデルはコードからクエリするアクティブレコードのクラスであり、マイグレーションはそのテーブルを作成するファイルです。以下のすべてのファイルはこれから自分で作成します。スキャフォールドにはまだ何も存在しません。

1. マイグレーションとモデルを生成します。ジェネレーターはスタブファイルを用意するため、ボイラープレートを打つ代わりに編集するだけで済みます。`make:migration`は`database/migrations/`にタイムスタンプ付きファイルを作成し、`make:model`は`models/Post.js`を作成します。

```bash
dstrn make:migration create_posts_table
dstrn make:model Post
```

2. 生成されたマイグレーションファイル（`database/migrations/<timestamp>_create_posts_table.js`）の内容を次のもので置き換えます。`up()`はマイグレーション実行時にテーブルを作成し、`down()`はロールバック時にそれを取り除きます。`Schema`ビルダーが各カラムを記述します。自動増分の`id`、必須の`title`、null許可の`body`、そして`created_at`/`updated_at`のタイムスタンプです。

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

3. `models/Post.js`の内容を次のもので置き換えます。クラスはモデルが対応するテーブルを示し、`guarded`はマスアサインメントで設定してはいけないカラムを列挙します。

パッケージのエントリポイントにデフォルトエクスポートはなく、インポートは名前付きのみです（例: `import { Model } from 'dframework'`）。

```javascript
import { Model } from 'dframework';

export default class Post extends Model {
  static table = 'posts';
  static guarded = ['id'];
}
```

4. マイグレーションを実行します。保留中の`up()`が実行されテーブルが作成されます。sqliteデフォルトのスキャフォールドでは`database/database.sqlite`がディレクトリも含めて自動作成され、データベースサーバーは不要です。

```bash
dstrn migrate
```

5. 投稿を表示します。まず`/posts`に応答する次のルートを`routes/web.js`に追加します。

```javascript
Route.get('/posts', 'PostsController@index');
```

次に`controllers/PostsController.js`を次の内容で作成します。`Post.query()`はモデル上のクエリを開始し、`orderBy('created_at', 'desc')`は新しい順に並べ替え、`get()`が実行して行を`Post`インスタンスとして返します。

```javascript
import Post from '../models/Post.js';

export default class PostsController {
  async index() {
    const posts = await Post.query().orderBy('created_at', 'desc').get();
    return render('posts', { posts });
  }
}
```

そして`views/posts.d`を次の内容で作成します。`@forelse`は投稿をループし、投稿がない場合は`@empty`の分岐を表示します。これはマイグレーション直後の状態です。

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

6. 起動時に表示されたurlで`/posts`を開きます。「posts」という見出しと「no posts yet」の行が表示されるはずです。ページは実テーブルに対して有効です。行を追加すると（[モデルのドキュメント](../database/models.md)参照）そのタイトルがこの画面に新しい順に現れます。

マイグレーション、クエリビルダー、リレーションシップ、ファクトリー、シーダーは[データベースドキュメント](../database/database.md) でカバーされ、[マイグレーション](../database/migrations.md)と[モデル](../database/models.md) から始まります。

<a name="30秒で分かる設定"></a>

## 30秒で分かる設定

基本を出荷するために設定を触る必要はほとんどありません。

- `.env`には環境値が入り、起動時に解析されます。initがすでに`.env.example`から作成し`APP_KEY`を生成しています。新しいキーが必要なときはいつでも`dstrn key:generate`を実行してください。
- `config/*.js`ファイルは`Env.value()`でそれらの値を読み取り、唯一の設定面です。localモードではホットリロードで変更が適用されます。
- 空の環境値は空文字列であり、未設定ではありません。いくつかのオプションは空を自動動作として扱います（たとえば`SESSION_SECURE`は空の場合local以外でセキュアクッキーを有効にします）。どの値が該当するかは[設定ページ](./configuration.md) に記載されています。
- `APP_DEBUG=true`とlocalまたはテスト環境によりデバッグバーと詳細なエラーが有効になります。本番環境ではどちらもオフにしてください。

すべてのconfigファイルの完全なリファレンスは[設定ページ](./configuration.md) にあります。

<a name="次のステップ"></a>

## 次のステップ

- [プロジェクト構成](./project-structure.md): スキャフォールドの各ディレクトリの役割
- [ルーティング](../fundamentals/routing.md)と[コントローラー](../fundamentals/controllers.md): リクエスト処理全体
- [リクエスト](../fundamentals/requests.md)と[レスポンス](../fundamentals/responses.md): 入力、検証ヘルパー、クッキー、リダイレクト
- [ビュー](../fundamentals/views.md): テンプレート、コンポーネント、アセット
- [データベース](../database/database.md): マイグレーション、モデル、クエリビルダー、ストレージ
- [フロントエンドSPAルーター](../frontend/spa-router.md): クライアントナビゲーション、リアクティビティ、コンポーネント、デザインシステム
- [ジョブとキュー](../asynchronous/jobs-and-queues.md)と[WebSocket](../asynchronous/websockets.md): バックグラウンド処理とリアルタイム
- [セキュリティ](../security/security.md): セッション、認証、CSRF、レートリミット、shield
- [ネイティブアプリ](../going-native/getting-started.md): 同じコードベースからのios、android、desktopビルド
- [typescriptプロジェクト](./typescript.md): コントローラー、モデル、ミドルウェア、ジョブなどでのオプショナルなtypescript
