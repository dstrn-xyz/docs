# 設定

- [はじめに](#はじめに)
- [環境ファイル](#環境ファイル)
- [設定ファイル](#設定ファイル)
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
- [設定値へのアクセス](#設定値へのアクセス)
- [環境変数へのアクセス](#環境変数へのアクセス)
- [設定のホットリロード](#設定のホットリロード)
- [設定のバリデーション](#設定のバリデーション)

<a name="はじめに"></a>

## はじめに

すべてのアプリケーション設定はプロジェクトルートの`.env`ファイルと`config`ディレクトリの2か所に存在します。`.env`ファイルにはシークレットやデータベース認証情報などの環境固有の値を保持します。`config`ディレクトリには環境変数を読み込んでアプリケーション全体へ型変換された値を公開する構造化されたJavaScriptファイルを配置します。フレームワークは起動時に両方を自動的にロードします。

<a name="環境ファイル"></a>

## 環境ファイル

`.env`ファイルはプロジェクトのルートに配置され生の環境変数の割り当てを保持します。提供されている`.env.example`を`.env`にコピーして値を設定します。`.env`ファイルはバージョン管理にコミットしません。

知っておくべき解析ルールは次のとおりです。

- クオートされていない値は`true`/`false`をブール値に、`null`をnullに、通常の整数を数値に変換します。そのため数字のみのパスワードはクオートしない限り数値で届きます。
- 空の値は空文字列であり、未設定変数ではありません。ほとんどのオプションは空を自動動作として文書化していますが、真に不在でなければならない値は空白ではなく省略してください。
- シングルクオート値はリテラルです。ダブルクオート値は`\n`、`\r`、`\t`エスケープを解釈します。
- クオートされていない値の後のインラインコメント（`KEY=value # note`）は除去されます。
- `export KEY=value`行はサポートされておらず無視されます。
- 数値に変換されるのは安全な整数のみです。安全な整数範囲外の数字文字列は文字列のまま保持され、小数値は変換されません。
- クオートされた値は、閉じクオートが行末にある場合かコメントが続く場合にのみクオートが外れます。値の途中のクオートはリテラルとして保持されます。
- 読み込まれるファイルはホストプロセスの`APP_ENV`変数から決定的に選ばれます。ホストが`APP_ENV=testing`を設定している場合のみ`.env.testing`が読み込まれ`.env`は完全に無視され、それ以外のホスト値では`.env`のみが読み込まれます。`.env`内でのみ`APP_ENV=testing`を設定してもファイルは切り替わりません。ファイルは読み込まれる前に選ばれなければならないためです。アプリのブート、cliカーネル、ジョブワーカー、テストランナーはすべてこの同じ規則を使用します。
- ホスト環境にすでに存在する変数は`.env`ファイルより優先されます。両方が同じキーを定義している場合、ファイルの値は無視されます。

nodeバージョンのサポートも設定の一部です。エンジンはnode >= 22を要求し、sqliteドライバーはnode >= 22.5を要求します。`node:sqlite`はサポート対象バージョンの一部でフラグ（`--experimental-sqlite`）が必要ですが、該当バージョンでは`dstrn` cliが生成する子プロセスにのみそのフラグを自動で追加します。インプロセスで動作するコマンドは該当バージョンでは`NODE_OPTIONS=--experimental-sqlite`が必要です。ネイティブトランスポートのプリビルドはnode 22、23、24、25、26向けに提供されます。対象外のバージョンでは起動時に警告を出してnode httpトランスポートへフォールバックし、失敗はしません。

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

フレームワークは起動時にこのファイルを解析します。引用符のない整数文字列（`8250`や`-5`など）は安全な整数にキャストされます。引用符のない`true`、`false`、`null`の値は真偽値およびnullプリミティブにキャストされます。引用符で囲まれた値（単一引用符または二重引用符で囲まれた値）は厳密に文字列として保持され、数値のみのパスワード、ハッシュ、トークン、または先頭にゼロを含む文字列が型変換されるのを防ぎます。これらの値は設定ファイル全体で`Env.value()`を介して即座に利用可能です。

> [!IMPORTANT]
> `local`環境でアプリケーションの実行中に`.env`ファイルを変更した場合、フレームワークは新しい値を反映するためにサーバー全体を再起動します。

<a name="設定ファイル"></a>
<a name="config-files"></a>

## 設定ファイル

`config`ディレクトリ内の各ファイルはデフォルトのプレーンオブジェクトをエクスポートし、`Env.value()`を使用して環境変数から値を取得します。ファイル名はアプリケーション全体でドット記法ルックアップに使用される設定名前空間になります。

<a name="config-app"></a>

### config/app.js

メインの設定ファイルであり、アプリケーションのコアランタイム動作を定義します。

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `name` | `APP_NAME` | 文字列 | `'dframework'` | アプリケーション名。`native.name`が未設定の場合のnative表示名フォールバックとして使用されます |
| `env` | `APP_ENV` | `'production' \| 'local'` | `'production'` | ランタイム環境モード |
| `debug` | `APP_DEBUG` | 真偽値（`true \| false`） | `false` | localまたはテストモードで詳細なエラー診断トレースを有効化 |
| `url` | `APP_URL` | 文字列（有効なURL） | `'http://localhost'` | リンク、リダイレクト、CLIバナー用のベースURL |
| `host` | `APP_HOST` | 文字列 | `null`（例: `'0.0.0.0'`、`'127.0.0.1'`、`null`） | HTTPサーバーがバインドするホストアドレス（nullは全インターフェースにバインド） |
| `port` | `APP_PORT` | 整数（1から65535） | `8250` | HTTPサーバーのTCPポート番号 |
| `locale` | `APP_LOCALE` | 文字列（ISO言語コード 例: `'en'`、`'ja'`） | `'en'` | ビューローカライゼーションのデフォルト言語 |
| `basePath` | `APP_BASE_PATH` | 文字列（ディレクトリパス）\| null | `process.cwd()` | コントローラー、ジョブ、ミドルウェアのカスタムルートディレクトリ |
| `langPath` | `APP_LANG_PATH` | 文字列（ディレクトリパス）\| null | `null`（ベースパス配下の`lang`を解決） | ローカライゼーション辞書を含むカスタムディレクトリ |
| `key` | `APP_KEY` | 文字列（最小長なし、本番環境では空でないこと） | なし（本番環境では必須） | セッション署名およびハッシュ化に使用されるアプリケーションシークレット。`dstrn key:generate`は64文字の16進キーを生成します |
| `hashFields` | `HASH_FIELDS` | 文字列配列（環境変数内ではカンマ区切り） | `['password']` | データベース操作中に自動的にハッシュ化されるリクエストパラメータ |
| `maxBodySize` | `MAX_BODY_SIZE` | 整数（メガバイト） | `1` | 受信リクエストペイロードボディの最大サイズ（MB単位） |
| `maxUploadSize` | `MAX_UPLOAD_SIZE` | 整数（メガバイト） | `50` | マルチパートファイルアップロードペイロードの最大サイズ（MB単位） |
| `trustProxy` | `TRUST_PROXY` | 真偽値（`true \| false`） | `false` | x-forwarded-forおよびx-forwarded-protoプロキシヘッダーを信頼 |
| `transport` | `APP_TRANSPORT` | `null \| 'http' \| 'native'` | `null` | HTTPサーバートランスポートエンジン（nullはネイティブdfwsを自動検出し利用できない場合は警告付きでnode-httpへフォールバック。`'http'`はnode httpを強制。`'native'`は厳格モードでアドオンを利用できない場合に起動時エラーとなります） |
| `shield` | `SHIELD_ENABLED` | 真偽値（`true \| false`） | `false` | 対ボットProof of Workチャレンジ保護を有効化 |
| `shield_difficulty` | `SHIELD_DIFFICULTY` | 整数（正の整数） | `4` | Proof of Workパズルの先頭16進ゼロ難易度 |
| `shield_threshold` | `SHIELD_THRESHOLD` | 整数（0から100） | `70` | Proof of Work合格スコア |
| `maxCompiledCacheSize` | `MAX_COMPILED_CACHE_SIZE` | 整数（正の整数） | `500` | メモリにキャッシュされるコンパイル済みビュー関数の最大数 |
| `maxTemplateSourceCacheSize` | `MAX_TEMPLATE_SOURCE_CACHE_SIZE` | 整数（正の整数） | `500` | メモリにキャッシュされる生のテンプレートファイルの最大数 |
| `staticFileCache.maxFiles` | `STATIC_FILE_CACHE_MAX_FILES` | 整数（正の整数） | `100` | メモリに保持される静的公開アセットの最大数 |
| `staticFileCache.maxSize` | `STATIC_FILE_CACHE_MAX_SIZE` | 整数（バイト） | `1048576`（1 MB） | 静的キャッシュの対象となる個別の最大ファイルサイズ |
| `staticFileCache.maxTotalBytes` | `STATIC_FILE_CACHE_MAX_TOTAL_BYTES` | 整数（バイト） | `33554432`（32 MB） | 静的ファイルメモリキャッシュの総割り当て上限 |
| `css.optimize` | `OPTIMIZE_CSS` | 真偽値（`true \| false`） | `true` | 本番ビルド時にCSSのパージと最小化を有効化 |
| `css.safelist` | なし | 文字列配列 | `[]` | パージによる削除から保護されるCSSクラス名 |
| `queue.maxWorkers` | `QUEUE_MAX_WORKERS` | 整数（正の整数） | `4` | バックグラウンドキューワーカープロセスの最大同時実行数 |
| `queue.timeout` | `QUEUE_TIMEOUT` | 整数（ミリ秒） | `60000` | キューに入れられたジョブが強制終了されるまでの実行タイムアウト |
| `queue.bootstrapTimeout` | `QUEUE_BOOTSTRAP_TIMEOUT` | 整数（ミリ秒） | `30000` | 新規キューワーカーの起動完了までのタイムアウト（超過時は強制終了） |
| `queue.shutdownTimeout` | `QUEUE_SHUTDOWN_TIMEOUT` | 整数（ミリ秒） | `30000` | キューワーカーのグレースフルシャットダウン待機タイムアウト |

<a name="config-tls"></a>

### config/tls.js

tlsは専用ファイルで設定し、`tls`名前空間から読み込まれます。フレームワークは`app`名前空間の`tls`キーを読みません。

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `tls.cert` | `TLS_CERT` | 文字列（ファイルパス）\| null | `null` | TLS SSL証明書ファイルへのパス。未設定の場合でも`storage/certs`の証明書探索によりTLSが有効になります |
| `tls.key` | `TLS_KEY` | 文字列（ファイルパス）\| null | `null` | TLS秘密鍵ファイルへのパス |
| `tls.ca` | `TLS_CA` | 文字列（ファイルパス）\| null | `null` | 中間認証局バンドルファイルへのパス |
| `tls.redirect` | `TLS_REDIRECT` | 真偽値（`true \| false`） | `true` | 平文HTTPトラフィックをHTTPSへ自動リダイレクト |

<a name="config-auth"></a>

### config/auth.js

認証設定ではフレームワークが認証済みユーザーを解決するために使用するモデルとガードを登録します。

#### 単一モデル認証

アプリケーション全体で単一のモデルが認証を処理する標準的な構成の場合:

```javascript
// config/auth.js
export default {
  model: 'User',
};
```

#### マルチガード認証

アプリケーションで複数のユーザーエンティティ（一般ユーザーと管理者など）を使用する場合は明示的なガードを設定します:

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

#### HTTP Basic認証

保護されたルートでBasic認証ヘッダーを有効にするには、`basic`キーの下に認証情報を定義します:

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `model` | なし | 文字列（`models/`配下のモデルクラス名） | `'User'` | 単一ガード認証で使用されるプライマリモデルクラス |
| `default` | なし | 文字列（ガード名） | `'web'` | 認証済みユーザーを解決する際に使用されるデフォルトガード |
| `guards` | なし | ガード定義オブジェクト | `{ web: { model: 'User', sessionKey: 'userId' } }` | ガード名とモデルおよびセッションキーのマッピング |
| `guards.<name>.model` | なし | 文字列（`models/`配下のモデルクラス名） | `'User'` | このガードで解決されるモデルクラス |
| `guards.<name>.sessionKey` | なし | 文字列（セッションキー名） | `'userId'`（web/defaultの場合）または`<name>Id` | 認証済みユーザーIDを格納するセッションキー |
| `basic.username` | なし | 文字列 | なし | HTTP Basic認証に必要なユーザー名 |
| `basic.password` | なし | 文字列 | なし | HTTP Basic認証に必要なパスワード |
| `basic.realm` | なし | 文字列 | `'Restricted'` | 401 www-authenticateヘッダーで返されるレルムプロンプト文字列 |

<a name="config-database"></a>

### config/database.js

データベース設定では方言ドライバー、接続認証情報、プール制限を定義します:

テンプレートは環境変数が未設定の場合mysqlの値にフォールバックします。スキャフォールドされた`.env.example`は`DB_DRIVER=sqlite`（ファイルは`database/database.sqlite`）を設定するため、新しいプロジェクトはデータベースサーバーなしで動作します。`pgsql`に切り替える場合は、テンプレートのフォールバックはmysql向けのままなので`DB_PORT`、`DB_USER`、`DB_NAME`を明示的に設定してください:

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `driver` | `DB_DRIVER` | `'mysql' \| 'pgsql' \| 'sqlite'` | `'mysql'` | データベースエンジンの方言ドライバー |
| `host` | `DB_HOST` | 文字列（ホスト名またはIP） | `'localhost'` | データベースサーバーホストアドレス（SQLiteでは未使用） |
| `port` | `DB_PORT` | 整数（1から65535） | `3306` | データベースサーバーポート番号 |
| `user` | `DB_USER` | 文字列 | `'root'` | データベースユーザーアカウント |
| `pass` | `DB_PASS` | 文字列 | `''` | データベースユーザーパスワード |
| `name` | `DB_NAME` | 文字列 | `'dframework'` | データベース名またはSQLiteデータベースファイルパス。`:memory:`でない相対SQLite名はプロジェクトのベースパスに対して解決されます。そのため`DB_NAME=database/database.sqlite`とするとファイルはプロジェクトルートの`database/database.sqlite`に配置されます |

| `connectionLimit` | `DB_CONNECTION_LIMIT` | 整数（正の整数） | `10` | プール内の最大同時データベース接続数 |
| `maxIdle` | `DB_MAX_IDLE` | 整数（正の整数） | `5` | プール内に保持される最大アイドル接続数 |
| `idleTimeout` | `DB_IDLE_TIMEOUT` | 整数（ミリ秒） | `60000` | アイドル接続を切断するまでの時間 |

データベースレイヤーは設定されている場合に`queryCache.maxEntries`（`DB_QUERY_CACHE_MAX_ENTRIES`、デフォルト`200`）と`queryCache.maxRows`（`DB_QUERY_CACHE_MAX_ROWS`、デフォルト`1000`）も読み込みます。テンプレートはこれらを設定しないためデフォルト値が適用されます。
| `queryCache.maxRows` | `DB_QUERY_CACHE_MAX_ROWS` | 整数（正の整数） | `1000` | LRUクエリキャッシュの対象となる結果あたりの最大行数 |

永続的なSQLiteファイルが必要な場合は`DB_NAME`を明示的に設定してください。

<a name="config-session"></a>

### config/session.js

セッション設定ではユーザーセッションのドライバー、クッキー名、有効期間、クッキーパラメータを定義します:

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `driver` | `SESSION_DRIVER` | `'memory' \| 'database' \| 'stealth'` | `'memory'` | セッションストレージ機構のバックエンド |
| `cookie` | `SESSION_COOKIE` | 文字列（有効なクッキー名） | `'sid'` | クライアントに送信されるセッションIDクッキー名 |
| `lifetime` | `SESSION_LIFETIME` | 整数（分単位） | `120` | 有効期限までのセッション有効期間（分単位） |
| `domain` | `SESSION_DOMAIN` | 文字列 \| null | `null` | セッションクッキーのドメインスコープ |
| `path` | `SESSION_PATH` | 文字列 | `'/'` | セッションクッキーのパススコープ |
| `same_site` | `SESSION_SAME_SITE` | `'Lax' \| 'Strict' \| 'None'` | `'Lax'` | SameSiteクッキーポリシー |
| `http_only` | `SESSION_HTTP_ONLY` | 真偽値（`true \| false`） | `true` | JavaScriptによるセッションクッキーへのアクセスを防止 |
| `secure` | `SESSION_SECURE` | 真偽値 \| null（`true \| false \| null`） | `null` | セッションクッキーにHTTPSを要求します（nullはlocal以外のすべての環境でテスト環境を含めて`true`を意味しプロトコルの検出は行いません） |
| `maxSessions` | `SESSION_MAX_SESSIONS` | 整数（正の整数） | `10000` | メモリドライバーによって保持される最大アクティブセッション数 |

<a name="config-storage"></a>

### config/storage.js

ストレージ設定ではStorageファサードを通じて利用可能なディスクを定義します:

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `default` | なし | 文字列（ディスク名） | `'public'` | disk()で省略された場合に使用されるデフォルトストレージディスク名 |
| `disks` | なし | ディスク定義オブジェクト | `{ local, public, secure }` | ディスク名と設定オブジェクトのマッピング |
| `disks.<name>.root` | `STORAGE_ROOT`、`STORAGE_PUBLIC`など | 文字列（ディレクトリパス） | なし（各ディスクで必須） | ディスクルートのローカルファイルシステムディレクトリパス |
| `disks.<name>.encryptionKey` | `APP_KEY`またはカスタムシークレット | 文字列（最小長なし、空でない任意の文字列）\| null | `null` | AES 256 GCM自動暗号化および復号化用のキー。設定されたキーはsha256でハッシュ化されます |

<a name="config-socket"></a>

### config/socket.js

ソケット設定ではリアルタイムWebSocketの動作と接続制限を制御します:

```javascript
// config/socket.js
import { Env } from 'dframework';

export default {
  maxPayload: Env.value('SOCKET_MAX_PAYLOAD', 1),
};
```

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `maxPayload` | `SOCKET_MAX_PAYLOAD` | 整数（メガバイト） | `1` | WebSocketフレームの最大ペイロードサイズ（整数メガバイト単位。小数は切り捨てられます。たとえば`1.5`は`1`になります） |

<a name="config-native"></a>

### config/native.js

ネイティブ設定ではアプリケーションをネイティブモバイルおよびデスクトップターゲット向けにビルドするためのすべての項目を定義します。このファイルは`config/app.js`に加えてCLIカーネルによってロードされます。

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

| キー | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- |
| `name` | 文字列 \| null | `null`（`app.name`へフォールバック） | ホーム画面の表示名およびアプリケーションウィンドウタイトル |
| `index` | 文字列（URLパス）\| null | `null` | ネイティブコンテナによって読み込まれる初期Webルート |
| `ios.index` | 文字列（URLパス）\| null | `null`（`index`へフォールバック） | ios向けの初期Webルートのオーバーライド |
| `android.index` | 文字列（URLパス）\| null | `null`（`index`へフォールバック） | android向けの初期Webルートのオーバーライド |
| `desktop.index` | 文字列（URLパス）\| null | `null`（`index`へフォールバック） | desktop向けの初期Webルートのオーバーライド |
| `fallback` | 文字列（ファイルパス） | `'native/static/index.html'` | デフォルトに定義されていますが読み取られることはありません。`native/static/`サイトはディレクトリが存在するとコピーされ、バンドルされたフォールバックはリモートurlが空または到達不可能な場合にロードされます |
| `identifier` | 文字列（逆ドメイン形式） | `'com.dframework.app'` | AppleおよびAndroidパッケージ用の一意なバンドル識別子 |
| `version` | 文字列（セマンティックバージョン） | `'1.0.0'` | ユーザー向けアプリケーションバージョン文字列 |
| `build` | 整数（正の整数） | `1` | インクリメンタルビルド番号（Androidバージョンコード） |
| `icon.source` | 文字列（ファイルパス） | `'native/assets/icon.png'` | ソースアイコン画像パス（1024x1024 PNG） |
| `icon.background` | 文字列（16進カラーコード） | `'#ffffff'` | Android向けアダプティブアイコンの背景色 |
| `icon.padding` | 数値（0から1の小数） | `0` | アイコンのインセットパディング比率 |
| `splash.enabled` | 真偽値（`true \| false`） | `true` | ネイティブ起動スプラッシュを有効化（iosオーバーレイ、android起動時ウィンドウ背景） |
| `splash.background` | 文字列（16進カラーコード） | `'#0a0a0a'` | スプラッシュ背景色。`theme.background`未設定時は起動背景色としてフォールバック |
| `splash.icon` | 文字列（ファイルパス） | `'native/assets/icon.png'` | iosスプラッシュオーバーレイの中央アイコン画像パス |
| `splash.iconSize` | 数値（0から1の小数） | `0.3` | iosスプラッシュアイコンの画面領域に対する縮尺比 |
| `splash.fadeOut` | 整数（ミリ秒） | `300` | iosスプラッシュ画面消去時のトランジション時間（ミリ秒） |
| `theme.statusBar` | `'light' \| 'dark'` | `'light'` | ネイティブステータスバーアイコンの外観 |
| `theme.primary` | 文字列（16進カラーコード） | `'#d3ac5f'` | プライマリブランドアクセントカラー |
| `theme.background` | 文字列（16進カラーコード） | `'#0a0a0a'` | WebViewおよびウィンドウコンテナの背景色。`splash.enabled`がfalseの場合でもios、android、desktopの起動背景色として使用 |
| `theme.navigationBar` | 文字列（16進カラーコード） | `'#0a0a0a'` | Android下部システムナビゲーションバーの色 |
| `theme.safeArea` | 真偽値（`true \| false`） | `true` | WebViewコンテンツがデバイスのセーフエリアインセットを尊重 |
| `ios.orientation` | `'all' \| 'portrait' \| 'landscape'` | `'all'` | iOSで許可されるデバイス画面の向き |
| `ios.statusBarHidden` | 真偽値（`true \| false`） | `false` | iOSステータスバーを非表示にする |
| `android.orientation` | `'unspecified' \| 'portrait' \| 'landscape'` | `'unspecified'` | Androidで許可される画面の向き |
| `android.minSdk` | 整数（SDK APIレベル） | `24` | サポートされる最小Android SDKバージョン |
| `android.targetSdk` | 整数（SDK APIレベル） | `34` | ターゲットAndroid SDKバージョン |
| `android.permissions` | 文字列配列 | `['INTERNET']` | Androidマニフェストで宣言されるパーミッション |
| `desktop.width` | 整数（ピクセル） | `1280` | デスクトップアプリケーションのデフォルトウィンドウ幅 |
| `desktop.height` | 整数（ピクセル） | `720` | デスクトップアプリケーションのデフォルトウィンドウ高さ |
| `desktop.minWidth` | 整数（ピクセル）\| undefined | `800` | 許可される最小デスクトップウィンドウ幅 |
| `desktop.minHeight` | 整数（ピクセル）\| undefined | `600` | 許可される最小デスクトップウィンドウ高さ |
| `desktop.resizable` | 真偽値（`true \| false`） | `true` | ユーザーによるデスクトップウィンドウのリサイズを許可 |
| `desktop.titleBarStyle` | `'default' \| 'hidden'` | `'default'` | デスクトップウィンドウのタイトルバー外観 |

<a name="config-view"></a>

### config/view.js

dframeworkはビューエンジンの設定用として任意の`config/view.js`設定ファイルをサポートしています。

```javascript
// config/view.js
import { Env } from 'dframework';

export default {
  maxYieldDepth: Env.value('VIEW_MAX_YIELD_DEPTH', 30),
};
```

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `maxYieldDepth` | `VIEW_MAX_YIELD_DEPTH` | 整数（正の整数） | `30` | ネストされた`@yield`セクション解決の最大再帰深度 |

<a name="config-tracking"></a>

### config/tracking.js

トラッキング設定はリクエストテレメトリモードおよびエクスポートシンクを制御します:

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `mode` | `TRACKING_MODE` | `'off' \| 'errors' \| 'all'` | `'off'` | グローバルリクエストテレメトリキャプチャモード |
| `sinks.file.enabled` | `TRACKING_FILE_ENABLED` | 真偽値（`true \| false`） | `false` | ndjsonファイルエクスポートシンクの有効化 |
| `sinks.file.path` | `TRACKING_FILE_PATH` | 文字列（ファイルパス） | `'storage/framework/tracking/requests.ndjson'` | ndjsonテレメトリログファイルのパス |
| `sinks.otlp.enabled` | `TRACKING_OTLP_ENABLED` | 真偽値（`true \| false`） | `false` | opentelemetry otlpトレースエクスポートシンクの有効化 |
| `sinks.otlp.endpoint` | `OTEL_EXPORTER_OTLP_ENDPOINT` | 文字列（url） | `'http://localhost:4318/v1/traces'` | otlpコレクターhttpエンドポイントurl |
| `sinks.otlp.serviceName` | `OTEL_SERVICE_NAME` | 文字列 | `'dframework-app'` | otlpスパンに付与されるサービス名属性 |

<a name="config-queue"></a>

### config/queue.js

キュー設定はバックグラウンドワーカードライバー、並行処理数、およびタイムアウトを制御します。`config/queue.js`（`queue.*`）と`config/app.js`の別名`app.queue`の両方が同じキーを設定している場合`config/queue.js`が優先されます:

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

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `driver` | `QUEUE_DRIVER` | `'sync' \| 'memory' \| 'database'` | `'memory'` | キュー処理ドライバー |
| `maxWorkers` | `QUEUE_MAX_WORKERS` | 整数 | `4` | 最大並行ワーカースレッド数（`0`はキューを一時停止します） |
| `timeout` | `QUEUE_TIMEOUT` | 整数（ミリ秒） | `60000` | ジョブごとの実行タイムアウト |
| `bootstrapTimeout` | `QUEUE_BOOTSTRAP_TIMEOUT` | 整数（ミリ秒） | `30000` | ワーカースレッド起動タイムアウト |
| `shutdownTimeout` | `QUEUE_SHUTDOWN_TIMEOUT` | 整数（ミリ秒） | `30000` | グレースフルシャットダウンタイムアウト |
| `pollInterval` | `QUEUE_POLL_INTERVAL` | 整数（ミリ秒） | `1000` | データベースキューのポーリング間隔 |
| `retryAfter` | `QUEUE_RETRY_AFTER` | 整数（ミリ秒） | `90000` | 停止した予約ジョブの再確保タイムアウト |

<a name="config-mail"></a>

### config/mail.js

メール設定は配信トランスポートと送信者情報を管理します:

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

以下の値は上記のスニペットのサンプル設定のデフォルト値でありフレームワークのフォールバックではありません。コードで`from.address`とSMTP暗号化が未設定の場合のフレームワークのフォールバックは`no-reply@localhost`と暗号化`null`（ポート`465`でのみ`ssl`）です。

| キー | 環境変数 | 許容値 | デフォルト値 | 説明 |
| --- | --- | --- | --- | --- |
| `default` | `MAIL_MAILER` | 文字列 | `'log'` | デフォルトのメールトランスポート |
| `mailers` | | オブジェクト | | 設定済みのトランスポート定義 |
| `from.address` | `MAIL_FROM_ADDRESS` | 文字列 | `'hello@example.com'`（サンプル。フレームワークのフォールバックは`no-reply@localhost`） | デフォルトの送信元メールアドレス |
| `from.name` | `MAIL_FROM_NAME` | 文字列 | `'dframework'` | デフォルトの送信元表示名 |

<a name="設定値へのアクセス"></a>

## 設定値へのアクセス

dframeworkはあらゆるコンテキストで利用可能なグローバルな`Config`ファサードを提供します。最初のセグメントが設定ファイル名、残りがそのファイル内のキーパスとなるドット記法を使用して値を取得します。

```javascript
const env = Config.get('app.env');
const dbName = Config.get('database.name');
const authModel = Config.get('auth.model', 'User');

if (Config.has('database.host')) {
  // configuration key is defined
}
```

`Config.get`の第2引数はキーが存在しない場合に返される任意のフォールバック値です。フォールバックが指定されておらずキーが見つからない場合、メソッドは`null`を返します。設定キーが定義されているかどうかを確認するには`Config.has`を使用します。

<a name="環境変数へのアクセス"></a>

## 環境変数へのアクセス

設定ファイル内では`Env.value()`を使用して解析された`.env`ファイルから値を読み取ります。設定システムを経由せずに生の環境変数の値が必要な場所であればどこでも使用できます。

```javascript
import { Env } from 'dframework';

const port = Env.value('APP_PORT', 8250);
const dbHost = Env.value('DB_HOST', 'localhost');
```

<a name="設定のホットリロード"></a>

## 設定のホットリロード

`local`環境ではフレームワークはファイル変更を検知するために`config`ディレクトリ全体を監視します。設定ファイルまたは`.env`を保存すると、ウォッチャーが変更を検知してサーバープロセスを再起動するため更新された設定値が即座に反映されます。

<a name="設定のバリデーション"></a>

## 設定のバリデーション

dframeworkはアプリケーションの起動時に必要な設定値を検証します。デフォルトでは有効な環境識別子、本番環境のアプリケーションキー、サポートされているデータベースドライバーとホスト、セッションドライバー、キュードライバー、およびメール設定を検証します。必要な設定が不足または無効な場合、詳細な`DiagnosticError`とともにブートストラップが即座に停止します。
