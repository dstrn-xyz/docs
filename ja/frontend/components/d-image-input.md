# d-image-input

<p align="center">
  <video autoplay loop muted playsinline width="400">
    <source src="https://raw.githubusercontent.com/dstrn-xyz/docs/refs/heads/main/.videos/image-input.mp4" type="video/mp4">
  </video>
</p>

即時クライアントプレビューとアクションオーバーレイを備えたドラッグアンドドロップ画像ドロップゾーンです。

```html
<d-image-input accept="image/png,image/jpeg" name="avatar" fit="cover" placeholder="drop profile photo"></d-image-input>
```

## 属性とプロパティ

| 属性           | プロパティ    | 型                | デフォルト値                         | フォーム | 説明                                                   |
| :------------- | :------------ | :---------------- | :----------------------------------- | :------- | :----------------------------------------------------- |
| `accept`       | `accept`      | `string`          | `"image/png, image/jpeg, image/gif"` | いいえ   | 許可する画像MIMEタイプ                                 |
| `icon`         | `icon`        | `string`          | `"dstrn-pic-line"`                   | いいえ   | プレースホルダーアイコンクラス                         |
| `placeholder`  | `placeholder` | `string`          | `null`                               | いいえ   | ドロップゾーンのタイトル文字列（未指定時は`"画像をドロップ"`、英語環境では`"drag & drop image"`） |
| `subtitle`     | `subtitle`    | `string`          | `null`                               | いいえ   | ドロップゾーンのサブタイトル文字列（未指定時は`"またはクリックして選択"`、英語環境では`"or click to browse"`） |
| `replace-text` | `replaceText` | `string`          | `null`                               | いいえ   | オーバーレイの置換ボタン文字列（未指定時は`"変更"`、英語環境では`"replace"`） |
| `delete-text`  | `deleteText`  | `string`          | `null`                               | いいえ   | オーバーレイの削除ボタン文字列（未指定時は`"削除"`、英語環境では`"delete"`） |
| `no-replace`   | `noReplace`   | `boolean`         | `false`                              | いいえ   | trueの場合に置換ボタンを非表示化                       |
| `no-delete`    | `noDelete`    | `boolean`         | `false`                              | いいえ   | trueの場合に削除ボタンを非表示化                       |
| `fit`          | `fit`         | `string`          | `"contain"`                          | いいえ   | object-fit CSSプロパティ（`contain`、`cover`、`fill`） |
| `aspect-ratio` | `aspectRatio` | `string`          | `""`                                 | いいえ   | ドロップゾーンの`aspect-ratio` CSS値（デフォルトは`16 / 10`） |
| `name`         | `name`        | `string`          | `""`                                 | いいえ   | フォームペイロードフィールド名                         |
| `id`           | `id`          | `string`          | `""`                                 | いいえ   | コンポーネントID                                       |
| `value`        | `value`       | `object`/`string` | `null`                               | はい     | `File`オブジェクトまたは画像URL文字列                  |
| `disabled`     | `disabled`    | `boolean`         | `false`                              | いいえ   | 操作を無効化しフォーム送信ペイロードから除外する       |
| `error`        | `error`       | `string`          | `""`                                 | いいえ   | バリデーションエラーメッセージ                         |
| `haptic`       | `haptic`      | `string`          | `""`                                 | いいえ   | falseに設定すると触覚バイブレーションを無効化          |

## プログラム用api

```javascript
const imgInput = select('d-image-input');

imgInput.reset();
imgInput.error = 'invalid image format';
imgInput.showError('invalid image format');
imgInput.clearError();
imgInput.preview = '/img/avatar.png';

console.log(imgInput.value);
```

## イベント

| イベント | 詳細               | バブリング | 説明                                             |
| :------- | :----------------- | :--------- | :----------------------------------------------- |
| `change` | `File`または`null` | はい       | 画像が選択、ドロップ、または削除されたときに送出 |

## 動作仕様

- 即時プレビューと画像の置換や削除を行うアクションボタンを備えたドラッグアンドドロップ画像選択を提供します。
- `aspect-ratio`属性でドロップゾーンのアスペクト比をカスタマイズできます（デフォルトは`16 / 10`）。
- フォーム送信と自動統合され、画像が選択またはドロップされたとき、および`reset()`呼び出し時にエラー状態をクリアします。
