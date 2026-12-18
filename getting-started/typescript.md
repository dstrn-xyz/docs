# typescript

- [overview](#overview)
- [requirements](#requirements)
- [erasable syntax only](#erasable-syntax-only)
- [where typescript is supported](#where-typescript-is-supported)
- [import specifiers](#import-specifiers)
- [what stays javascript](#what-stays-javascript)
- [generators](#generators)
- [a typed model](#a-typed-model)
- [limitations](#limitations)

<a name="overview"></a>

## overview

typescript support is opt in and requires no build step. node strips type annotations when it loads a `.ts` file, so the same file you edit is the file that runs. there is no compiler, no bundler and no `tsconfig.json` requirement.

<a name="requirements"></a>

## requirements

dframework requires node >= 22.0.0. typescript projects additionally need node >= 22.18.0, where type stripping is enabled by default and `dstrn doctor` stops warning about the typescript floor. on node 22.6 up to 22.17 the same behavior is available behind `--experimental-strip-types`, and `dstrn doctor` warns with that fix:

```bash
NODE_OPTIONS=--experimental-strip-types dstrn serve
```

node only strips types. it never type checks, so a type error still runs. run `tsc --noEmit` yourself if you want checking.

<a name="erasable-syntax-only"></a>

## erasable syntax only

node removes annotations instead of compiling them, so only syntax that erases cleanly is allowed:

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

not supported because they emit runtime code:

- enums, use a const object instead
- namespaces with runtime members
- parameter properties such as `constructor(private name: string)`
- experimental decorators

<a name="where-typescript-is-supported"></a>

## where typescript is supported

`config`, `controllers`, `middlewares`, `models`, `jobs`, `console/commands`, `database/factories`, `database/migrations`, `database/seeders`, `routes`, and test files. file discovery accepts `.js`, `.ts` and `.mjs`, and declaration files (`.d.ts`) are never loaded as code. when a `.js` and `.ts` sibling share a name, class resolvers (controllers, middlewares, models, jobs, commands, factories) try `.js` first, while directory scans (config, routes, models preload, migrations, seeders) load every code file they find.

```typescript
// config/app.ts
export default {
  name: 'typed-app',
};
```

<a name="import-specifiers"></a>

## import specifiers

node does not guess extensions, so imports must name the real file:

```typescript
import User from './User.ts';
import { Session } from 'dframework';
```

a `.js` file may import a `.ts` file as long as the specifier includes `.ts`. extensionless imports keep working only where the target is resolved by the framework, not by node.

<a name="what-stays-javascript"></a>

## what stays javascript

frontend code is always javascript: components under `public/js`, `@js` blocks in views, and the `index.js` entry of native plugins. these files are served or embedded in environments without node's type stripping.

<a name="generators"></a>

## generators

pass `--ts` to write a `.ts` file instead of `.js`. the default output stays `.js`.

```bash
dstrn make:model Invoice --ts
dstrn make:controller BillingController --ts
dstrn make:test InvoiceTest --ts
```

`--ts` is supported by `make:controller`, `make:model`, `make:job`, `make:middleware`, `make:command`, `make:factory`, `make:seeder`, `make:migration` and `make:test`. `make:component` and `make:plugin` stay javascript. every one of these generators has a typed template variant, so `--ts` output carries type annotations on parameters and return types throughout. framework globals stay untyped (there are no shipped type declarations), so scaffold signatures use `unknown` and `Record<string, unknown>` where the runtime value is framework provided.

<a name="a-typed-model"></a>

## a typed model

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

the class behaves exactly like its javascript equivalent at runtime: statics, methods, inheritance and model callbacks are unaffected by the annotations.

<a name="limitations"></a>

## limitations

- no runtime type checking; annotations are documentation for tools
- no framework provided type declarations, so editor and `tsc` only know framework globals you declare yourself
- type stripping is a node feature, so anything that emits code at parse time is rejected with `TypeScript enum is not supported in strip-only mode` or a similar error
- route analysis handles common annotations (simple types, `Promise<...>`, nested generics, object returns); exotic return types (unions or intersections with object members, conditional types, parenthesized function types, string literal types) may fall back to conservative whole module analysis
