# d-link

クリックをインターセプトし非同期でコンテンツを取得してページ全体の再読み込みなしでDOMの差し替えを行うクライアント側ナビゲーションリンクコンポーネントおよびディレクティブです。

```html
<d-link href="/dashboard" class="nav-link">dashboard</d-link>

<a d-link href="/settings" target="#settings-panel" mode="inner">settings</a>
```

<a name="属性とプロパティ（d-link）"></a>

## 属性とプロパティ（d-link）

| 属性              | プロパティ       | 型        | デフォルト値 | フォーム | 説明                                                                      |
| :---------------- | :--------------- | :-------- | :----------- | :------- | :------------------------------------------------------------------------ |
| `href`            | `href`           | `string`  | `""`         | いいえ   | 遷移先URL                                                                 |
| `target`          | `target`         | `string`  | `""`         | いいえ   | 現在のページで差し替える要素のカンマ区切りCSSセレクター                   |
| `src`             | `src`            | `string`  | `""`         | いいえ   | 取得先ページから抽出する要素のカンマ区切りCSSセレクター                   |
| `mode`            | `mode`           | `string`  | `""`         | いいえ   | コンテンツ差し替えモード（`"inner"`、`"outer"`、`"append"`、`"prepend"`、省略時は`"inner"`） |
| `preserve-scroll` | `preserveScroll` | `boolean` | `false`      | いいえ   | 遷移後もウィンドウのスクロール位置を維持                                  |
| `d-full-reload`   | `fullReload`     | `boolean` | `false`      | いいえ   | クライアント側ルーターをバイパスし標準のブラウザーリロードを実行          |
| `d-nav-url`       | なし             | `string`  | `""`         | いいえ   | アクティブ状態判定で比較するルートプレフィックスまたはURL（省略時は`href`） |
| `d-nav-active`    | なし             | `string`  | `""`         | いいえ   | ルート一致時にトグルされるスペース区切りのCSSクラス                       |
| `d-nav-exact`     | なし             | `boolean` | `false`      | いいえ   | プレフィックス一致ではなく完全一致を必須化                                |

<a name="プログラム用api（d-link）"></a>

## プログラム用api（d-link）

```javascript
// d-link要素から直接ナビゲーションを実行
const link = select('d-link');
link.navigate();

// dSPAを使用してプログラムからナビゲーションを実行
await dSPA.navigate('/dashboard', {
  targets: ['#content'],
  mode: 'inner',
  preserveScroll: true
});
```

<a name="動作仕様（d-link）"></a>

## 動作仕様（d-link）

- `<d-link>`要素および`<a d-link>`アンカーに対する同一オリジンのクリックイベントをインターセプトし、ページ全体の再読み込みなしで非同期DOM差し替えを実行します。
- 安全でない擬似プロトコル（`javascript`、`data`、`vbscript`）は無視します。安全でないhrefは決して遷移せず`href`セッターは安全でない値を除去します。修飾キーの挙動はケースごとに異なります。shiftキーまたはaltキーのみのクリックは`<d-link>`要素では単に終了して遷移しません（controlキーまたはmetaキーと組み合わせた場合は下記のcontrol/meta側の分岐が優先されます）（`<a d-link>`アンカーではハンドラーがデフォルトを防止せずに戻るためネイティブの新しいウィンドウの挙動が引き続き実行されます）。`<d-link>`要素でのcontrolキーまたはmetaキークリックは`window.open`で新しいタブにhrefを開きます。`<a d-link>`アンカーではネイティブアンカーの挙動に委ねます。`<a d-link>`では`_blank`、ハッシュリンク、`mailto`/`tel`、クロスオリジンURLもスキップされてネイティブアンカー遷移が実行され、`_blank`の`<d-link>`は代わりに`window.open`で開かれます。
- ネットワークフェッチが失敗した場合はブラウザーの完全なナビゲーションにフォールバックします。
