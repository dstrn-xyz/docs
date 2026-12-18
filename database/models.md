# models

- [models](#models)
  - [introduction](#introduction)
  - [defining models](#defining-models)
    - [table names](#table-names)
    - [primary keys](#primary-keys)
    - [attribute casting](#attribute-casting)
    - [inspecting casts](#inspecting-casts)
  - [retrieving models](#retrieving-models)
    - [methods overview](#methods-overview)
    - [magic finders](#magic-finders)
    - [pagination](#pagination)
    - [latest rows](#latest-rows)
    - [cloning queries](#cloning-queries)
  - [inserting and updating](#inserting-and-updating)
    - [mass assignment](#mass-assignment)
    - [mass assignment helpers](#mass-assignment-helpers)
    - [lifecycle hooks](#lifecycle-hooks)
    - [first or create](#first-or-create)
    - [increment and decrement](#increment-and-decrement)
  - [deleting models](#deleting-models)
  - [relationships](#relationships)
    - [one to one](#one-to-one)
    - [one to many](#one-to-many)
    - [belongs to](#belongs-to)
    - [many to many](#many-to-many)
    - [eager loading](#eager-loading)
    - [lazy eager loading](#lazy-eager-loading)
  - [serialization](#serialization)
    - [hiding attributes](#hiding-attributes)
    - [visible attributes](#visible-attributes)
  - [mutations](#mutations)
  - [model factories](#model-factories)

<a name="introduction"></a>

## introduction

dframework includes an active record implementation for interacting with your database. each database table has a corresponding model that is used to interact with that table. models allow you to query for data in your tables, as well as insert new records into the table, using an elegant and fluent interface.

model instances hold their state privately. do not clone them with `structuredClone` or object spread, both silently lose attribute values. serialize with `toJSON()` or read individual attributes instead.

<a name="defining-models"></a>

## defining models

to create a model, simply extend the base `Model` class provided by the framework.

```javascript
import { Model } from 'dframework';

export default class User extends Model {
  // 
}
```

<a name="table-names"></a>

### table names

by default, the framework will use the lowercased, plural name of the class as the table name. for example, the `User` model will assume a `users` table exists. if your table does not follow this convention, you may specify a custom table name by overriding the static `table` property.

```javascript
export default class User extends Model {
  static table = 'system_users';
}
```

<a name="primary-keys"></a>

### primary keys

the framework will automatically determine your table's primary key by inspecting the database schema and caching the result. if you want to override this behavior, you can define a static `primaryKey` property.

```javascript
export default class User extends Model {
  static primaryKey = 'uuid';
  static keyType = 'uuid';
}
```

when `static keyType = 'uuid'` is configured, the model automatically handles uuid primary key generation and resolution during `create()` and `save()`.

to retrieve the primary key value of any model instance regardless of the key column name, call `model.getKey()`.

composite primary keys are automatically supported if they are defined in the schema.

<a name="attribute-casting"></a>

### attribute casting

attribute casting provides automatic conversion between database columns and javascript data types. define a static `casts` object on your model to configure casting for specific columns.

```javascript
export default class User extends Model {
  static casts = {
    metadata: 'json',
    tags: 'array',
    options: 'object',
    is_active: 'boolean',
    login_count: 'int',
    score: 'float',
    joined_at: 'datetime',
    display_name: 'string'
  };
}
```

#### supported cast types

| cast type                       | description                                                                                                                              |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------- |
| `json`, `array`, `object`       | parses stringified json into javascript objects or arrays on hydration and stringifies objects or arrays during `save()` and `create()`. |
| `boolean`, `bool`               | casts values to boolean (`true` or `false`), handling `'1'`, `'0'`, `'true'`, `'false'`, `1`, `0`.                                       |
| `int`, `integer`                | casts values to integer using `parseInt()`.                                                                                              |
| `float`, `double`, `real`       | casts values to floating point numbers using `parseFloat()`.                                                                             |
| `date`, `datetime`, `timestamp` | casts values to `Date` objects on hydration and formats to standard sql timestamp format in utc on save. all database timestamps are standardized to utc across postgresql, mysql, and sqlite. |
| `string`                        | casts values to primitive strings.                                                                                                       |

#### mutating json attributes in place

when attributes are cast to `json`, `array`, or `object`, you can mutate the object directly in memory and persist the changes with `save()`.

```javascript
const user = await User.find(1);

// mutate nested properties directly
user.metadata.theme = 'dark';
user.metadata.notifications = true;

// save persists the stringified json payload to the database
await user.save();
```

subclasses automatically inherit and merge static `casts` from parent model classes up the prototype chain.

#### automatic json casting

models automatically detect and serialize json data without requiring explicit casts. any attribute containing a plain javascript object or array is serialized to a json string during `save()`, `create()`, and query updates. similarly, database strings formatted as json (starting and ending with `{}` or `[]`) are automatically parsed into javascript objects on hydration. to preserve raw json formatted strings as strings without parsing, declare an explicit `'string'` cast.

<a name="inspecting-casts"></a>

#### inspecting casts

to inspect the resolved cast definitions for a model, call `getCasts()` on the model class or instance. this method walks the prototype inheritance chain and merges all parent casts:

```javascript
const casts = User.getCasts();
// casts: { metadata: 'json', tags: 'array', is_active: 'boolean', ... }
```

<a name="retrieving-models"></a>

## retrieving models

models proxy all methods from the fluent query builder, allowing you to chain constraints before fetching the results. the `all` method will retrieve all of the records from the model's table.

```javascript
const users = await User.all();
// users: Array<User>. hydrated model instances. [] when the table is empty.
```

you may use the `find` method to retrieve a specific record by its primary key.

```javascript
const user = await User.find(1);
// user: User | null. null when no row matches the given id.
```

<a name="methods-overview"></a>

### methods overview

every method that runs a query returns a `Promise`. the result column lists what that promise resolves with, including null and empty array semantics.

| method                                                                                 | arguments                                                               | returns                                                                               |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `Model.all(...columns)`                                                                | optional column names to select                                       | `Promise<Model[]>` (hydrated instances, `[]` when no rows)                            |
| `Model.forceCreate(data)`                                                              | column/value object                                                   | `Promise<Model\|null>` (create bypassing mass assignment guards; framework internal callers with developer controlled attributes only) |
| `instance.forceFill(data)`                                                             | column/value object                                                   | `Model` (assigns attributes bypassing mass assignment guards; developer controlled attributes only) |
| `Model.tableName()` / `instance.getKey()`                                              | none                                                                    | resolved table name / primary key value (object for composite keys, null when a part is missing) |
| `Model.usesTimestamps()` / `instance.usesTimestamps()`                                  | none                                                                    | `boolean` whether timestamps are active for the model                                 |
| `Model.query()`                                                                        | none                                                                    | `ModelQueryBuilder` (fresh query builder instance)                                    |
| `Model.find(id)`                                                                       | primary key value, or `{ pk1, pk2 }` for composite keys                 | `Promise<Model\|null>`                                                                |
| `Model.first()`                                                                        | none                                                                    | `Promise<Model\|null>` (first record without filtering; use firstWhere or where().first() for conditions) |
| `Model.firstWhere(col, op?, val?)`                                                     | column name, operator/value, optional value                             | `Promise<Model\|null>`                                                                |
| `Model.latest(count?, column?)`                                                        | `null` or number; optional column name                                  | `null` count: `Promise<Model\|null>`; numeric count: `Promise<Model[]>`               |
| `Model.where(...)`                                                                     | column/operator/value, or object                                        | `ModelQueryBuilder` (chainable, thenable, async iterable)                             |
| `Model.orderBy(...)` / `groupBy(...)` / `limit(...)` / `offset(...)` / `distinct(...)` | chain values                                                            | `ModelQueryBuilder` (chainable)                                                       |
| `Model.with(...relations)`                                                             | dot notation relation names                                             | `ModelQueryBuilder` (chainable)                                                       |
| `Model.paginate(perPage, pageName?)`                                                   | rows per page (default 10), optional page param name                    | `Promise<Paginator>`                                                                  |
| `Model.firstOrCreate(attributes, values?)`                                             | attributes object; optional extra values                                | `Promise<Model>` (existing or created)                                          |
| `Model.updateOrCreate(attributes, values?)`                                            | attributes object; optional extra values                                | `Promise<Model>` (updated or created)                                           |
| `Model.create(data)`                                                                   | column/value object                                                     | `Promise<Model\|null>` (hydrated instance with assigned primary key; null if aborted by lifecycle hook; not reloaded via SELECT) |
| `Model.isFillable(key)`                                                                | attribute name string                                                   | `boolean` (true if attribute is mass assignable)                                      |
| `Model.filterAttributes(data)`                                                         | column/value object                                                     | `object` (shallow copy containing only fillable attributes)                           |
| `Model.getCasts()`                                                                     | none                                                                    | `object` (merged cast definitions resolved across inheritance chain)                  |
| `builder.clone()`                                                                      | none                                                                    | `ModelQueryBuilder` (shallow copy of clause arrays preserving relations and constraints; condition objects stay shared) |
| `instance.save(newData?)`                                                              | optional object to merge before saving                                  | `Promise<boolean>` (true on success, false if aborted by hook)                         |
| `instance.update(data)`                                                                | column/value object                                                     | `Promise<boolean>` (mutates in place and executes UPDATE; false if aborted)            |
| `instance.touch()`                                                                     | none                                                                    | `Promise<boolean>` (updates updated_at timestamp in database; `false` when timestamps are inactive, and no lifecycle hooks fire) |
| `instance.increment(column, amount?, extra?)`                                          | column name, optional amount (default 1), optional extra columns object | `Promise<object>` (mutates instance attribute in place and executes increment UPDATE) |
| `instance.decrement(column, amount?, extra?)`                                          | column name, optional amount (default 1), optional extra columns object | `Promise<object>` (mutates instance attribute in place and executes decrement UPDATE) |
| `instance.delete()`                                                                    | none                                                                    | `Promise<boolean>` (deletes row by primary key; false if aborted by hook)              |
| `instance.hash(field)`                                                                 | attribute name on the instance                                          | `Promise<void>` (mutates the instance in place)                                       |
| `instance.load(...relations)`                                                          | relation names                                                          | `Promise<Model>` (the same instance, with relations populated)                        |
| `instance.toJSON()`                                                                    | none                                                                    | plain object with hidden keys removed and relations serialized                        |
| `Model.getHidden()`                                                                    | none                                                                    | array of all hidden attributes inherited across the prototype chain                   |
| `Model.getVisible()`                                                                   | none                                                                    | array of all visible attributes defined on the model or null                          |

the `where` chainable builder exposes the same constraint, closure grouping, conditional (`when`, `unless`), subquery (`whereExists`, `whereIn`, `selectSub`), single entity lookup (`find`, `first`), and aggregate methods as the fluent query builder (`where`, `whereIn`, `whereNull`, `whereBetween`, `whereColumn`, `whereHashed`, `whereExists`, `when`, `unless`, `selectSub`, `join`, `leftJoin`, `rightJoin`, `crossJoin`, `joinRaw`, `count`, `sum`, `avg`, `min`, `max`, etc.). it is also thenable (`await builder`) and async iterable (`for await (const m of builder)`).

<a name="magic-finders"></a>

### magic finders

the framework provides dynamic magic methods for retrieving records by a specific column. simply append the column name in camel case to the `findBy` prefix.

```javascript
const user = await User.findByEmail('test@example.com');
// user: User | null. resolves via findBy => where({ email }).first()
```

<a name="pagination"></a>

### pagination

to paginate records, use the `paginate` method. it automatically reads the active page query string parameter from the current request context, constructs limit and offset constraints, and returns a `Paginator` instance.

```javascript
const results = await User.where('status', 'active').paginate(15);
// results is a Paginator instance
// directly iterable: for (const user of results) or @foreach(results as user)
// access metadata: results.total, results.currentPage, results.lastPage
// render html: results.links() or @pagination(results)
```

when a `Paginator` is constructed manually with `new Paginator(items, total, ...)`, a total smaller than the items present on the current page (page offset plus item count) is raised to that minimum, so `total`, `lastPage`, and `from`/`to` stay consistent with the page being rendered. pass an explicit `lastPage` option when you need full manual control.

you can also specify a custom page query parameter name as the second argument:

```javascript
const users = await User.paginate(15, 'user_page');
```

to configure the base url, parameter name, or extra query parameters fluently before passing the paginator to views:

```javascript
results.setPath('/search').setPageName('p').appends({ q: 'query' });
```

<a name="latest-rows"></a>

### latest rows

the `latest` method orders rows by a column descending and returns either a single model or an array.

```javascript
const newestPost = await Post.latest();
const recentPosts = await Post.latest(10);
const recentlyPublished = await Post.latest(10, 'published_at');
```

calling `latest()` with no arguments returns the single most recent instance (or null). passing a numeric `count` returns that many model instances as an array. the column defaults to `created_at` but may be overridden with the second argument.

<a name="cloning-queries"></a>

### cloning queries

calling `clone()` on a `ModelQueryBuilder` creates a shallow copy of the query chain: the clause arrays are copied, but the condition objects inside them stay shared with the original, so this is not a deep copy. the cloned instance retains the base table query, active constraint clauses, eager load definitions (`with`), and relationship metadata:

```javascript
const base = User.where('status', 'active').with('profile');

// branch query for admins
const admins = await base.clone().where('role', 'admin').get();

// branch query for editors
const editors = await base.clone().where('role', 'editor').get();
```

<a name="inserting-and-updating"></a>

## inserting and updating

to insert a new record, you can instantiate a new model instance, set attributes on it, and call the `save` method.

```javascript
const user = new User();
user.name = 'tarou';
user.email = 'tarou@example.com';
await user.save();
// returns true (or false if aborted by hook). the instance now carries the assigned primary key
// (if the table has an auto increment column).
```

<a name="mass-assignment"></a>

### mass assignment
dframework provides mass assignment protection via `fillable` and `guarded` static model properties. the base `Model` class defaults to `guarded = ['*']`, so a model that declares neither `fillable` nor `guarded` has every attribute silently dropped from `create()` and `update()` mass assignment. the insert or update then proceeds with the remaining set, which is empty for a bare model, instead of throwing. you may allow assignable attributes by specifying `fillable` as an array of allowed column names (an allowlist), or replace the guard with `guarded` as an array of protected column names (a denylist, or `[]` to guard nothing). a non empty `fillable` wins first: a key listed in `guarded` is still dropped even when it also appears in `fillable`.

creating a new model with a predefined primary key via direct property assignment or constructor and calling `save()` attempts an insert and throws an error on key collision.

```javascript
export default class User extends Model {
  static fillable = ['name', 'email'];
  // or: static guarded = ['is_admin', 'role'];
}
```

when using `create()` or `update()`, only attributes allowed by `fillable` and not protected by `guarded` will be assigned. the exception is `firstOrCreate()` and `updateOrCreate()`: their search attributes are developer controlled match keys, so the create and update paths force fill them bypassing the mass assignment guards. keep those attributes developer-controlled, never raw user input:

```javascript
const user = await User.create({
  name: 'tarou',
  email: 'tarou@example.com',
  is_admin: 1 // not assigned
});
```

<a name="mass-assignment-helpers"></a>

#### mass assignment helpers

you can check whether a specific attribute key is mass assignable or filter arbitrary input data using the `isFillable` and `filterAttributes` static methods:

```javascript
// check if a specific key is fillable
User.isFillable('name'); // true
User.isFillable('is_admin'); // false

// filter input data to only fillable attributes
const payload = { name: 'tarou', email: 'tarou@example.com', is_admin: 1 };
const safeAttributes = User.filterAttributes(payload);
// safeAttributes: { name: 'tarou', email: 'tarou@example.com' }
```

<a name="lifecycle-hooks"></a>

### lifecycle hooks

models support lifecycle hooks executed during record mutations:

- `creating(instance)` / `created(instance)`: fired before and after an insert
- `updating(instance)` / `updated(instance)`: fired before and after an update
- `saving(instance)` / `saved(instance)`: fired before and after both inserts and updates
- `deleting(instance)` / `deleted(instance)`: fired before and after record deletion

hooks can be declared directly as class methods, or registered statically via `Model.creating(fn)`, `Model.created(fn)`, `Model.updating(fn)`, `Model.updated(fn)`, `Model.saving(fn)`, `Model.saved(fn)`, `Model.deleting(fn)`, and `Model.deleted(fn)`.

returning `false` from a before hook (`creating`, `updating`, `saving`, `deleting`) aborts the operation and prevents database writes, causing `save()`, `update()`, or `delete()` to resolve to `false`. on successful completion, these methods resolve to `true`.

writes check their affected row count. `save()` and `update()` throw a diagnostic error when no row matches the primary key, and no `updated` or `saved` hook fires in that case. a zero affected count on an unchanged row that still exists does not throw. `delete()` on a missing row resolves `true` as already deleted success (the instance is marked not persisted) but does not fire the `deleted` hook. instance `increment()` and `decrement()` revert the mutated attribute and throw the same diagnostic error when no row matches, leaving the instance unchanged.

```javascript
export default class User extends Model {
  creating() {
    if (!this.email) return false;
  }

  created() {
    // executed after record is inserted
  }
}

// static registration alternative
User.creating((user) => {
  if (!user.email) return false;
});
```

to update a model, you can either mutate its properties and call `save`, or use the `update` method directly.

```javascript
const user = await User.find(1);
await user.update({ status: 'active' });
// returns true (or false if aborted by hook). the instance attributes are mutated in place
// before the underlying UPDATE executes.
```

if you only need to update the model `updated_at` timestamp without modifying other attributes, use the `touch` method:

```javascript
const user = await User.find(1);
await user.touch();
// updates updated_at to the current time in the database and returns true.
// returns false without writing when timestamps are inactive for the model,
// and fires no lifecycle hooks.
```

<a name="first-or-create"></a>

### first or create

the `firstOrCreate` method will attempt to locate a record using the given column/value pairs. if the model can not be found, a record will be inserted with the attributes from the first argument, along with any optional attributes from the second argument.

```javascript
const user = await User.firstOrCreate(
  { email: 'tarou@example.com' },
  { name: 'tarou' }
);
// user: User. always a hydrated instance; either the matched row
// or the one created by inserting { ...attributes, ...values }.
```

the `updateOrCreate` method is also available. it returns the existing instance with the update applied, or a new instance if none matched.

<a name="increment-and-decrement"></a>

### increment and decrement

to increment or decrement a column on an existing model instance, use the `increment` and `decrement` methods. these methods update the instance attribute in memory and immediately execute an atomic database update statement scoped to the model primary key.

```javascript
const user = await User.find(1);

// increment total_listens by 1 (default)
await user.increment('total_listens');

// increment credits by 10 with extra columns
await user.increment('credits', 10, { updated_at: '2026-09-14' });

// decrement credits by 5
await user.decrement('credits', 5);
```

<a name="deleting-models"></a>

## deleting models

to delete a model, call the `delete` method on a model instance.

```javascript
const user = await User.find(1);
await user.delete();
// returns true (or false if aborted by hook). throws a diagnostic error when the instance
// is missing the primary key value(s) required to scope the delete.
```

<a name="relationships"></a>

## relationships

models can define relationships to other models, allowing you to fluently traverse and query connected data. every relationship method returns a `ModelQueryBuilder` (chainable, thenable, and awaitable).

<a name="one-to-one"></a>

### one to one

a one to one relationship is defined using the `hasOne` method. it requires the related model class and the foreign key name.

```javascript
import Profile from './Profile.js';

export default class User extends Model {
  profile() {
    return this.hasOne(Profile, 'user_id');
  }
}
```

<a name="one-to-many"></a>

### one to many

a one to many relationship is defined using the `hasMany` method.

```javascript
import Post from './Post.js';

export default class User extends Model {
  posts() {
    return this.hasMany(Post, 'user_id');
  }
}
```

<a name="belongs-to"></a>

### belongs to

the inverse of a `hasOne` or `hasMany` relationship is defined using the `belongsTo` method.

```javascript
import User from './User.js';

export default class Post extends Model {
  user() {
    return this.belongsTo(User, 'user_id');
  }
}
```

<a name="many-to-many"></a>

### many to many

a many to many relationship is defined using the `belongsToMany` method. by convention, the framework automatically infers the pivot table name by sorting both model names alphabetically in snake_case (e.g. `role_user`), and derives foreign pivot keys as `${singular}_id` (e.g. `user_id` and `role_id`).

```javascript
import Role from './Role.js';

export default class User extends Model {
  roles() {
    return this.belongsToMany(Role);
  }
}
```

you can optionally pass explicit pivot table and key arguments if your schema uses custom names:

```javascript
return this.belongsToMany(Role, 'user_roles', 'usr_id', 'role_id', 'id', 'id');
```

#### retrieving pivot data and withPivot

when querying or eager loading a `belongsToMany` relationship, pivot table attributes are automatically attached to `model.pivot` on each related instance without polluting the primary model's own attributes.

to load additional columns from the pivot table, chain `withPivot`:

```javascript
export default class User extends Model {
  roles() {
    return this.belongsToMany(Role).withPivot('expires_at', 'level');
  }
}

const user = await User.with('roles').first();
console.log(user.roles[0].pivot.level); // 99
```

#### attaching, detaching, and syncing pivot records

the relationship query builder provides convenient helpers to manage intermediate pivot records:

```javascript
const user = await User.find(1);

// attach a single id with optional pivot attributes
await user.roles().attach(2, { level: 'admin' });

// attach multiple ids
await user.roles().attach([3, 4]);

// attach multiple ids with individual attributes
await user.roles().attach({
  5: { level: 'manager' },
  6: { level: 'viewer' }
});

// detach a single id or multiple ids
await user.roles().detach(2);
await user.roles().detach([3, 4]);

// detach all related records
await user.roles().detach();

// sync associations (detaches missing ids, attaches new ones, updates existing attributes)
const diff = await user.roles().sync({
  1: { level: 'admin' },
  5: { level: 'editor' }
});
// diff: { attached: ['5'], detached: ['6'], updated: ['1'] }
```

once a relationship is defined, you can query it by calling the method, which returns a `ModelQueryBuilder`.

```javascript
const activePosts = await user.posts().where('status', 'active').get();
// activePosts: Array<Post>. empty [] when no posts match.
```

awaiting a `hasMany`/`belongsTo`/`hasOne` relation builder returns the hydrated model(s) directly (array for `hasMany`, single model or null for `hasOne`/`belongsTo`), so you can also write:

```javascript
const profile = await user.profile(); // Profile | null
const posts = await user.posts();      // Array<Post>
```

you can also await the property directly without calling it as a function:

```javascript
const posts = await user.posts;
```

### automatic in memory caching and lazy fetching

the framework automatically caches eager loaded relations and handles lazy loading transparently when awaited:

- if the relation was eager loaded with `with('posts')` or `load('posts')`, `await user.posts` (or `await user.posts()`, or concurrent `Promise.all([user.profile(), user.posts()])`) resolves immediately in memory with zero database queries.
- if the relation was not eager loaded, awaiting the relation executes a single database query on demand.
- if the model has a null foreign or local key (e.g. unassigned relationship), unconstrained relation queries resolve immediately to `null` or `[]` without querying the database.

because relation properties are callable proxies (enabling both in memory collection access and fluent query chaining like `user.posts().where('status', 'active')`), `Array.isArray(user.posts)` will return `false`. you do not need manual `Array.isArray` branches to optimize data access; simply `await user.posts` or `await user.posts()` to get the hydrated collection whether it was preloaded or not.

### relationship property assignment and mutation

relation properties support both getters and setters. you can directly assign eager loaded collections or related models on a model instance:

```javascript
user.posts = [customPostA, customPostB];
user.profile = new Profile({ bio: 'updated bio' });
```

mutating relation properties updates relation state and is preserved across serialization with `user.toJSON()`.

<a name="eager-loading"></a>

### eager loading

when you access a relationship as a property, the framework will read the preloaded relation data. to prevent the n+1 query problem, use the `with` method to eager load relationships when fetching the parent models.

```javascript
const users = await User.with('profile', 'posts').limit(10).get();
// users: Array<User>. each user already has its relations preloaded.

const user = await User.with('profile').find(1);
// user: User | null. loaded with profile relation populated.

for (const user of users) {
  // accessing user.posts does not trigger an additional query
  console.log(user.posts); // Array<Post>
}
```

you can eager load nested relationships using dot notation.

```javascript
const users = await User.with('posts.comments').get();
```

you can also constrain eager loaded relationships by passing a query builder closure to filter or sort the related models. any ordering applied in the closure is strictly preserved. constraints run as one global query across all parents before grouping, so a `limit` inside a constraint closure limits related rows globally, not per parent. a constraint that selects away the grouping (foreign key) column throws a diagnostic error instead of silently returning empty relations:

```javascript
// single relation with query constraint closure
const users = await User.with('posts', (query) => {
  query.where('published', true).orderBy('views', 'desc');
}).get();

// multiple relations with constraints using object syntax
const authors = await Author.with({
  articles: (query) => query.where('status', 'live').orderBy('created_at', 'desc'),
  comments: (query) => query.orderBy('id', 'asc')
}).get();
```

> [!TIP]
> during local development, the debug bar automatically detects repeated queries from missing eager loading and displays an interactive modal with the recommended `with()` syntax for the active callsite.

<a name="lazy-eager-loading"></a>

### lazy eager loading

if you have already retrieved a model instance and need to eager load a relationship after the fact, use the `load` method.

```javascript
const user = await User.find(1);
const sameUser = await user.load('posts', 'profile');
// returns the same instance with the relations populated.
```

<a name="serialization"></a>

## serialization

when you cast a model to a json string or return it from a route, the framework automatically converts it using the `toJSON` method. this method returns a plain object with all attributes and eager loaded relationships, applying the `hidden` list.

<a name="hiding-attributes"></a>

### hiding attributes

you may wish to hide certain attributes, such as passwords or sensitive tokens, from the serialized output. define a static `hidden` array on your model to exclude these attributes.

```javascript
export default class User extends Model {
  static hidden = ['password', 'secret', 'api_key'];
}
```

> [!NOTE]
> by default, the framework automatically hides `password`, `token`, `secret`, `api_key`, and `remember_token` when serializing models with `toJSON()`. subclasses defining additional hidden attributes inherit these defaults automatically. hidden attributes only apply to `toJSON()` serialization (such as api responses) and never restrict direct property access in code (such as reading `user.password` during authentication).

<a name="visible-attributes"></a>

### visible attributes

alternatively, you can define an allowlist of attributes that should be included when serializing the model using the static `visible` property. when `visible` is defined, only the specified attributes, relations, and pivot keys are serialized with `toJSON()`, and `hidden` is ignored.

```javascript
export default class User extends Model {
  static visible = ['id', 'name', 'email', 'posts', 'pivot'];
}
```

<a name="mutations"></a>

## mutations

models dynamically proxy property accesses to their underlying attribute store. you interact with the model instance as if it were a plain javascript object.

if you need to manually encrypt a sensitive field that isn't handled by the query builder's auto hashing configuration, you can use the `hash` method on the model instance.

```javascript
const user = await User.find(1);
user.custom_secret = 'plain-text';
await user.hash('custom_secret');
await user.save();
// hash() mutates the instance in place; save() persists it.
```

<a name="model-factories"></a>

## model factories

models support declarative testing and dummy data generation through model factories. invoke `Model.factory(count?)` to build unsaved instances or persist records with custom states, sequences, and relationships:

```javascript
const user = await User.factory().create();
const users = await User.factory(5).create();
```

for full documentation on creating and configuring factory classes, see the [model factories documentation](seeding.md#model-factories).
