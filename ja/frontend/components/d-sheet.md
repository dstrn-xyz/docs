# d-sheet

ドラッグ可能なハンドル、固定されたハンドルラッパー、スクロール本文を備えたボトムシートオーバーレイです。

```html
<d-sheet id="filters-sheet" persistent>
  <div class="flex-column g-1">
    <h3>filters</h3>
    <p class="text-content-l">narrow results by category.</p>
    <button class="btn fs-08" onclick="this.closest('d-sheet').close()">apply</button>
  </div>
</d-sheet>
```

## 属性とプロパティ

| 属性         | プロパティ   | 型        | デフォルト値 | フォーム | 説明                                             |
| :----------- | :----------- | :-------- | :----------- | :------- | :----------------------------------------------- |
| `opened`     | `opened`     | `boolean` | `false`      | いいえ   | シートが現在表示されているかどうか               |
| `persistent` | `persistent` | `boolean` | `false`      | いいえ   | バックドロップクリックまたはハンドルのドラッグで閉じた際に要素をDOM内に残すかどうか |

## プログラム用api

```javascript
const sheetEl = select('d-sheet');

// シートを開く
sheetEl.open();

// シートを閉じる（終了アニメーションを実行）
sheetEl.close();

// 開閉状態を切り替える
sheetEl.toggle();

// 閉じて終了トランジションを待ち、DOMから要素を削除
await sheetEl.destroy();
```

- `fillPanel(title, panel, header)`: このインスタンスのシート本文に表示中のパネルノードを移動し、シートが閉じたときに元のプレースホルダーを復元します。
- `fillActions(options)`: このインスタンス内にヘッダーとボタンリストを構築します。オプションは`dSheet.actions`と同じです。

## 静的ヘルパー

```javascript
// 表示中のパネルノードをシート本文へ移動
dSheet.panel('now playing', panelNode);

// 任意のメディアヘッダーとボタンアクションを備えたシートを構築
dSheet.actions({
  coverUrl: '/covers/track.jpg',
  title: 'track title',
  subtitle: 'artist name',
  actions: [
    { icon: 'trash', label: 'remove', danger: true, onClick: () => {} }
  ]
});

// 現在の静的シートを閉じる
dSheet.close();
```

- `dSheet.panel(title, panel, header)`: 現在の静的シートを開くか再利用し、指定されたパネルノードを本文へ移動します。シートが閉じると元のプレースホルダーを復元します。
- `dSheet.actions(options)`: 任意のカバー画像、タイトル、サブタイトルのヘッダーと、`actions`から構築した`d-button`リストを備えた静的シートを開きます。各アクションは`{ icon, label, danger, onClick }`です。
- `dSheet.close()`: 現在の静的シートを閉じます。静的シートは閉じる処理の完了後にDOMから自身を削除します。

## イベント

| イベント | 詳細 | バブリング | 説明                         |
| :------- | :--- | :--------- | :--------------------------- |
| `open`   | なし | はい       | シートが開いたときに送出     |
| `close`  | なし | はい       | シートが閉じたときに送出     |

## sheet ユーティリティ

```javascript
const el = sheet('<p class="p-2">hello</p>', (sheetEl) => {
  sheetEl.addEventListener('open', () => {});
});
```

- `sheet(content, setupFn)`: html、テキスト、またはノードを本文として受け取り、`d-sheet`をbodyに追加し、要素を引数に`setupFn`を実行します。次のフレームでシートを開き、`close`イベント後に要素を破棄します。要素を返します。

## 動作仕様とスタイリング境界

- ビューポート下部にオーバーレイを表示します。バックドロップがフェードインする間、パネルは下から上へスライドします。
- パネルは`85dvh`を上限としたフレックスの縦積みコンテナーです（`var(--d-sheet-max-height)`で上書き可能）。
- ハンドルのラッパーはパネル上部に固定され、本文は専用のラッパー内でスクロールします。
- ハンドルを下へドラッグし、距離のしきい値を超えるか十分な速度で離すとシートが閉じます。上方向へのドラッグには抵抗がかかり、キャンセルされたドラッグは閉じずに元の位置へ戻ります。
- `persistent`が省略されている（または`false`の）場合、バックドロップをクリックするかドラッグで終了すると要素が閉じられ破棄され（`destroy()`）、DOMから削除されます。
- `persistent`が指定されている（`<d-sheet persistent>`）場合、バックドロップをクリックするかドラッグで終了すると要素をDOMから削除せずにシートを閉じ（`close()`）、再度開くことができます。
- 本文のスクロールコンテナーは下端に`env(safe-area-inset-bottom)`のパディングを持ち、アクションがデバイスのホームインジケーターにかかりません。
- `<d-sheet>`は記述されたマークアップに存在しない場合、`.d-sheet-backdrop`、`.d-sheet-panel`、`.d-sheet-handle`を内包する`.d-sheet-handle-wrap`、および`.d-sheet-content`を生成します。記述された子要素は`.d-sheet-content`へ移動します。記述された`.d-sheet-panel`は再利用され、不足している要素はその内部に生成されます。
- シートの外観をカスタマイズまたは再スタイルするにはCSSで`d-sheet .d-sheet-panel`または`d-sheet .d-sheet-content`を対象にします。
