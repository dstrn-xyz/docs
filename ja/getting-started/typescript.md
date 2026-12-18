# typescript

- [概要](#概要)
- [要件](#要件)
- [消去可能な構文のみ](#消去可能な構文のみ)
- [typescriptがサポートされる場所](#typescriptがサポートされる場所)
- [インポート指定子](#インポート指定子)
- [javascriptのままのもの](#javascriptのままのもの)
- [ジェネレーター](#ジェネレーター)
- [型付きモデル](#型付きモデル)
- [制限事項](#制限事項)

<a name="概要"></a>

## 概要

typescriptサポートはオプトインでありビルドステップは不要です。nodeは`.ts`ファイルをロードするときに型注釈を取り除くため、編集するファイルがそのまま実行されるファイルになります。コンパイラもバンドラーも`tsconfig.json`も必要ありません。

<a name="要件"></a>

## 要件

dframeworkはnode >= 22.0.0を要求します。typescriptプロジェクトではさらに、型の除去がデフォルトで有効なnode >= 22.18.0が必要です。その場合`dstrn doctor`はtypescriptのバージョン要件について警告しなくなります。node 22.6から22.17では同じ動作を`--experimental-strip-types`で有効にでき、`dstrn doctor`はその修正方法とともに警告します:

```bash
NODE_OPTIONS=--experimental-strip-types dstrn serve
```

nodeは型を除去するだけです。型チェックは決して行わないため型エラーがあっても実行されます。チェックが必要な場合は自分で`tsc --noEmit`を実行してください。

<a name="消去可能な構文のみ"></a>

## 消去可能な構文のみ

nodeは注釈をコンパイルするのではなく削除するため、きれいに消去できる構文のみが許可されます:

```typescript
// supported: annotations, interfaces, type aliases, generics, declare fields
interface Row {
  id: number;
  name: string;
}

export default class User {
  declare id: number;
  static fillable: string[] = ['name'];

  label(prefix: string = 'user'): string {
    return `${prefix}:${this.name}`;
  }
}
```

ランタイムコードを出力するためサポートされません:

- enum、代わりにconstオブジェクトを使用してください
- ランタイムメンバーを持つnamespace
- `constructor(private name: string)`のようなパラメータプロパティ
- 実験的デコレーター

<a name="typescriptがサポートされる場所"></a>

## typescriptがサポートされる場所

`config`、`controllers`、`middlewares`、`models`、`jobs`、`console/commands`、`database/factories`、`database/migrations`、`database/seeders`、`routes`、およびテストファイルでサポートされます。ファイル検出は`.js`、`.ts`、`.mjs`を受け入れ、宣言ファイル（`.d.ts`）がコードとしてロードされることは決してありません。`.js`と`.ts`の兄弟ファイルが同じ名前を共有する場合、クラスリゾルバー（コントローラー、ミドルウェア、モデル、ジョブ、コマンド、ファクトリー）は`.js`を先に試しますが、ディレクトリスキャン（config、ルート、モデルのプリロード、マイグレーション、シーダー）は見つけたすべてのコードファイルをロードします。

```typescript
// config/app.ts
export default {
  name: 'typed-app',
};
```

<a name="インポート指定子"></a>

## インポート指定子

nodeは拡張子を推測しないため、インポートは実際のファイル名を指定する必要があります:

```typescript
import User from './User.ts';
import { Session } from 'dframework';
```

`.js`ファイルは指定子に`.ts`が含まれていれば`.ts`ファイルをインポートできます。拡張子なしのインポートは、ターゲットがnodeではなくフレームワークによって解決される場合にのみ機能し続けます。

<a name="javascriptのままのもの"></a>

## javascriptのままのもの

フロントエンドコードは常にjavascriptです: `public/js`配下のコンポーネント、ビュー内の`@js`ブロック、ネイティブプラグインの`index.js`エントリです。これらのファイルはnodeの型の除去がない環境で配信または埋め込まれます。

<a name="ジェネレーター"></a>

## ジェネレーター

`--ts`を渡すと`.js`の代わりに`.ts`ファイルが書き出されます。デフォルトの出力は`.js`のままです。

```bash
dstrn make:model Invoice --ts
dstrn make:controller BillingController --ts
dstrn make:test InvoiceTest --ts
```

`--ts`は`make:controller`、`make:model`、`make:job`、`make:middleware`、`make:command`、`make:factory`、`make:seeder`、`make:migration`、`make:test`でサポートされています。`make:component`と`make:plugin`はjavascriptのままです。これらすべてのジェネレーターには型付きテンプレートのバリアントがあり、`--ts`の出力にはパラメーターと戻り値の型注釈が全体に付きます。フレームワークのグローバルは型付けされないままです（宣言ファイルは出荷されません）。そのため、スキャフォールドのシグネチャでは、ランタイムの値がフレームワーク提供の場合は`unknown`と`Record<string, unknown>`を使用します。

<a name="型付きモデル"></a>

## 型付きモデル

```typescript
// models/User.ts
import { Model } from 'dframework';

export default class User extends Model {
  static table = 'users';
  static fillable: string[] = ['name', 'email'];

  declare id: number;
  declare name: string;
  declare email: string;
}
```

このクラスは実行時にはjavascriptの同等物とまったく同じように動作します: 静的メンバー、メソッド、継承、モデルコールバックは注釈の影響を受けません。

<a name="制限事項"></a>

## 制限事項

- ランタイムの型チェックはありません。注釈はツールのためのドキュメントです
- フレームワークが提供する型宣言はありません。そのためエディターと`tsc`は自分で宣言したフレームワークグローバルしか認識しません
- 型の除去はnodeの機能であるため、パース時にコードを出力するものは`TypeScript enum is not supported in strip-only mode`または同様のエラーで拒否されます
- ルート解析は一般的な注釈（単純型、`Promise<...>`、ネストされたジェネリクス、オブジェクト戻り値）を処理します。特殊な戻り値型（オブジェクトメンバーを含むユニオンやインターセクション、条件型、括弧で囲まれた関数型、文字列リテラル型）は保守的なモジュール全体の解析にフォールバックする可能性があります
