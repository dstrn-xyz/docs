# d-file-input

<p align="center">
  <video autoplay loop muted playsinline width="400">
    <source src="https://raw.githubusercontent.com/dstrn-xyz/docs/refs/heads/main/.videos/file-input.mp4" type="video/mp4">
  </video>
</p>

ファイルリスト表示、バイトサイズ計算、コンパクトバーモードを備えたドラッグアンドドロップファイルアップロードコンテナーです。

```html
<d-file-input accept=".pdf,.zip,.csv" name="documents" multiple compact></d-file-input>
```

## 属性とプロパティ

| 属性          | プロパティ    | 型               | デフォルト値           | フォーム | 説明                                           |
| :------------ | :------------ | :--------------- | :--------------------- | :------- | :--------------------------------------------- |
| `accept`      | `accept`      | `string`         | `"*/*"`                | いいえ   | 許可するMIMEタイプまたはファイル拡張子         |
| `icon`        | `icon`        | `string`         | `"dstrn-folder-line"`  | いいえ   | ドロップゾーンに表示されるアイコンクラス       |
| `placeholder` | `placeholder` | `string`         | `null`                 | いいえ   | プライマリドロップゾーンタイトル（未指定時は`"ファイルをドロップ"`、英語環境では`"drag & drop file"`） |
| `subtitle`    | `subtitle`    | `string`         | `null`                 | いいえ   | セカンダリヘルパーサブタイトル（未指定時は`"またはクリックして選択"`、英語環境では`"or click to browse"`） |
| `compact`     | `compact`     | `boolean`        | `true`                 | いいえ   | trueの場合にスリムな水平バーとしてレンダリング |
| `multiple`    | `multiple`    | `boolean`        | `false`                | いいえ   | 複数ファイルの選択およびドロップを許可         |
| `name`        | `name`        | `string`         | `""`                   | いいえ   | フォームペイロードフィールド名                 |
| `id`          | `id`          | `string`         | `""`                   | いいえ   | コンポーネントID                               |
| `value`       | `value`       | `object`/`array` | `null`                 | はい     | `File`、`File[]`、またはURL文字列ペイロード        |
| `disabled`    | `disabled`    | `boolean`        | `false`                | いいえ   | 操作を無効化しフォーム送信ペイロードから除外する   |
| `error`       | `error`       | `string`         | `""`                   | いいえ   | バリデーションエラーメッセージ                     |
| `haptic`      | `haptic`      | `string`         | `""`                   | いいえ   | falseに設定すると触覚バイブレーションを無効化 |

## プログラム用api

```javascript
const fileInput = select('d-file-input');

fileInput.reset();
fileInput.error = 'file upload failed';
fileInput.showError('file upload failed');
fileInput.clearError();

console.log(fileInput.value);
```

## イベント

| イベント | 詳細                           | バブリング | 説明                                                 |
| :------- | :----------------------------- | :--------- | :--------------------------------------------------- |
| `change` | `File`、`File[]`、または`null` | はい       | ファイルが選択、ドロップ、または削除されたときに送出 |

## 動作仕様

- ファイルリスト表示、フォーマットされたファイルサイズ（Bytes、KB、MB、GB）、削除ボタンを備えたドラッグアンドドロップファイルアップロードを提供します。
- ファイルが選択、ドロップ、または削除されたとき、および`reset()`呼び出し時にエラー状態を自動的にクリアします。
- 標準フォーム送信と統合されます。
