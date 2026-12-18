# d-form

CSRFトークンの自動注入、クライアント側バリデーション、インラインフィールドエラーレンダリング、レスポンスルーティングを備えたAjaxフォームコンテナーです。

```html
<d-form action="/register" method="POST" rules='{"email": "required|email"}' class="flex-column g-1">
  <input type="email" name="email" placeholder="email address">
  <input type="password" name="password" placeholder="password">
  <button type="submit" class="btn">register</button>
</d-form>
```

<a name="属性とプロパティ（d-form）"></a>

## 属性とプロパティ（d-form）

| 属性           | プロパティ    | 型        | デフォルト値 | フォーム | 説明                                                            |
| :------------- | :------------ | :-------- | :----------- | :------- | :-------------------------------------------------------------- |
| `action`       | `action`      | `string`  | `""`         | いいえ   | 送信先URL                                                       |
| `method`       | `method`      | `string`  | `"POST"`     | いいえ   | HTTPリクエストメソッド（`GET`、`POST`、`PUT`、`DELETE`）        |
| `rules`        | `rules`       | `string`  | `""`         | いいえ   | クライアント側バリデーションルールのJSON文字列（JSでのオブジェクト代入時は自動シリアライズ） |
| `target`       | `target`      | `string`  | `""`         | いいえ   | サーバーがHTMLを返した際に差し替える要素のカンマ区切りCSSセレクター（省略時は`dSPA.targets`から解決） |
| `navigate`     | `navigate`    | `boolean` | `false`      | いいえ   | ブラウザー履歴を更新しHTML返却時にSPAルーターを使用             |
| `force-reload` | `forceReload` | `string`  | `null`       | いいえ   | リロード条件（`""`、`"true"`、`"all"`、`"success"`、`"error"`、`"false"`） |
| `callback`     | `callback`    | `string`  | `""`         | いいえ   | レスポンス成功後に実行されるグローバルwindow関数の名前          |
| `haptic`       | `haptic`      | `string`  | `""`         | いいえ   | falseに設定すると触覚バイブレーションを無効化                   |

すべての属性は`dComponent`のプロパティとして双方向に反映され、`action`や`method`の変更は内部の`<form>`要素へ自動的に同期されます。

<a name="プログラム用api（d-form）"></a>

## プログラム用api（d-form）

```javascript
const form = select('d-form');

form.submit();

const formData = form.serialize();

form.showErrors({ email: ['invalid address'] }, true);
form.clearErrors();
form.setDisabled(true);
```

<a name="イベント（d-form）"></a>

## イベント（d-form）

| イベント     | 詳細                   | バブリング | 説明                                                   |
| :----------- | :--------------------- | :--------- | :----------------------------------------------------- |
| `d-submit`   | なし                   | はい       | キャンセル可能、送信開始前に送出                       |
| `d-success`  | `object`または`string` | はい       | リクエスト成功時に送出                                 |
| `d-error`    | `object`または`string` | はい       | リクエスト失敗時またはバリデーションエラー発生時に送出 |
| `d-response` | `object`または`string` | はい       | すべての完了したレスポンスに対して送出                 |

<a name="動作仕様（d-form）"></a>

## 動作仕様（d-form）

- 接続時にキャプチャフェーズでsubmitインターセプトを即座にバインドし、マウント時（または初回アニメーションフレーム完了前に送信ボタンがクリック・確定された場合は`mountSync()`で同期実行）に内部の`<form>`要素をラップまたは注入することでサーバーレンダリングされた子要素を保持します。
- `X-Requested-With: dSPAHttpRequest`および`X-CSRF-TOKEN`ヘッダーを自動注入します。
- リクエストの重複を防ぐため送信処理中は有効な入力、ボタン、トップレベルのフォーム関連・インタラクティブカスタムコントロール（`<d-hold-button>`、`<d-icon-button>`、`<d-calendar>`、`<d-menubar>`、`<d-navmenu>`など）を無効化し（送信前から無効だった項目は保持し複合コントロール内部の要素には干渉しません）、送信中に要素が破棄された場合も無効状態を復元します。
- クライアント側ルールが定義されている場合それを評価します（バリデーション失敗時は送信を中止しインラインフィールドエラーを注入します）。
- `static form = true`のカスタムコンポーネントまたは`showError()`を実装したコントロールへエラーを委譲し（`<d-radiobutton>`グループでは全項目をエラー表示・シェイクし最後の項目に`.error-message`を配置）、モバイル環境で触覚エラーフィードバックをトリガーします。また`clearErrors()`は追跡中エラー、フォームコントロール、`.input-wrapper.error`、名前付き`[error]`要素、直下の`.error-message`のみを対象にクリアします。
- ファイルアップロードの場合は`multipart/form-data`を送信します（標準フィールドの場合は`application/x-www-form-urlencoded`を送信します）。

<a name="レスポンスライフサイクル"></a>

## レスポンスライフサイクル

| コントローラーの戻り値             | ステータス / タイプ                         | デフォルトの動作（force-reloadなし）                                                                                                             | force-reload指定時の動作                                                                                              |
| :--------------------------------- | :------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| `return json({ data })`            | `200` (`application/json`)                  | ペイロードを解析し`d-success`と`d-response`を送出、`callback`が定義されている場合は実行、リロードなしでフォームコントロールを再度有効化        | `force-reload`、`all`、または`success`が設定されている場合はページをリロード（`error`指定時は無視）                   |
| `return json({ redirect })`        | `200` (`application/json`)                  | リロードなしで`dSPA.navigate(redirect)`を通じて遷移（`force: true`または`X-Redirect-Force`が設定されている場合は完全なページリダイレクトを実行） | SPAルーター経由で遷移（`force: true`の場合はハードリダイレクト）                                                      |
| `return json().withErrors(errors)` | `422` (`application/json`)                  | カスタムフォームコンポーネントへは`showError()`を委譲しネイティブ入力欄には`.error`と`.error-message`（または上部に`.error-banner`）を付与、`d-error`と`d-response`を送出し、フォームコントロールを再度有効化 | `force-reload`、`all`、または`error`が設定されている場合はページをリロード（`success`指定時はインラインエラーを保持） |
| `validate()` 失敗                  | `422` (`application/json`)                  | フィールドバリデーションエラーをインラインでレンダリング、`d-error`と`d-response`を送出し、フォーム状態を維持したままコントロールを再度有効化       | `force-reload`、`all`、または`error`が設定されている場合はページをリロード（`success`指定時はインラインエラーを保持） |
| `return abort(status, message)`    | `4xx`または`5xx` (`application/json`)       | フォーム上部に`.error-banner`を表示、`d-error`と`d-response`を送出、フォーム入力を再度有効化                                                     | `force-reload`、`all`、または`error`が設定されている場合はページをリロード（`success`指定時はバナーを表示）           |
| `return render(view, data)`        | `200` (`text/html`)                         | 返却されたマークアップを対象セレクター（明示的な`target`属性、または`dSPA.targets`、既定は`#spa-container`、`main`、`body`から解決）に差し替え、スクリプトを実行、`d-success`を送出（`navigate`設定時はURLを更新） | `force-reload`、`all`、または`success`が設定されている場合はページをリロード（`error`指定時は差し替えを実行）         |
| 予期しないサーバーエラー           | `500` (`text/html`)                       | `dSPA.onServerError`（設定時）を呼び出します。そうでない場合は常に`document.write`で完全な500エラーページをレンダリングし`force-reload`は無視されます | `document.write`で500エラーページを表示します（htmlの500ではforce-reloadは尊重されません）                                 |
| 予期しないサーバーエラー           | `500` (`application/json`)                | ペイロードに`errors`、`error`、`message`のいずれかがある場合は`showErrors()`でそのエラーを表示します。それらのフィールドがない場合はバナーなしで`d-error`を送出します | `all`または`error`設定時にページをリロードします（それ以外はエラー処理）                                                       |
| 予期しない404エラー                | `404` (`text/html`または`application/json`) | HTMLの場合は返却されたHTMLマークアップを対象に差し替え（JSONの場合はエラーバナーを表示）し`d-error`を送出                                         | `all`または`error`が設定されている場合はページをリロード（`success`指定時はビューを保持）                             |
