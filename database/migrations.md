# migrations

- [migrations](#migrations)
  - [introduction](#introduction)
  - [generating migrations](#generating-migrations)
  - [creating tables](#creating-tables)
  - [column types](#column-types)
  - [column modifiers](#column-modifiers)
  - [foreign keys](#foreign-keys)
  - [modifying tables](#modifying-tables)
  - [dropping tables](#dropping-tables)
  - [running migrations](#running-migrations)
    - [migration status](#migration-status)
    - [rolling back](#rolling-back)
    - [squashing migrations](#squashing-migrations)
    - [transactional migrations and ddl statements](#transactional-ddl)

<a name="introduction"></a>

## introduction

migrations are like version control for your database, allowing your team to define and share the application's database schema definition. if you have ever had to tell a teammate to manually add a column to their local database schema, you've faced the problem that database migrations solve.

each migration file is an es module (`.js` or `.mjs`, both are picked up from `database/migrations/`) that must export an asynchronous `up` function, and optionally a `down` function. the framework automatically injects a context object containing the `Schema` service, the `table` query builder, the raw `db` connection, and a `query` helper. these properties are also made available globally during the execution of the migration.

<a name="generating-migrations"></a>

## generating migrations

to create a new migration, use the `make:migration` cli command with a migration name:

```bash
dstrn make:migration create_users_table
dstrn make:migration add_role_to_users_table
```

this scaffolds a timestamped migration file in `database/migrations/` containing stubbed `up` and `down` functions. the generator automatically infers the target table name from common naming patterns (such as `create_<table>_table` or `add_<col>_to_<table>_table`), and also accepts a bare table name (for example `users`).

<a name="creating-tables"></a>

## creating tables

to create a new database table, use the `create` method on the `Schema` facade. the `create` method accepts two arguments: the name of the table and a closure which receives a `TableBuilder` object used to define the new table.

```javascript
export async function up({ Schema }) {
  await Schema.create('users', table => {
    table.increments('id');
    table.string('name');
    table.string('email').unique();
    table.timestamps();
  });
}

export async function down({ Schema }) {
  await Schema.dropIfExists('users');
}
```

<a name="column-types"></a>

## column types

the table builder contains a variety of column types that you may use when building your tables.

| type                                            | description                                     |
| ----------------------------------------------- | ----------------------------------------------- |
| `table.id('id');`                               | auto incrementing big integer primary key       |
| `table.increments('id');`                       | auto incrementing integer primary key           |
| `table.bigIncrements('id');`                    | auto incrementing big integer primary key       |
| `table.integer('votes');`                       | integer column                                  |
| `table.bigInteger('views');`                    | big integer column                              |
| `table.float('amount');`                        | float column                                    |
| `table.decimal('balance', '10,2');`             | decimal column with precision                   |
| `table.boolean('confirmed');`                   | tinyint boolean column                          |
| `table.string('name', 100);`                    | varchar column with optional length             |
| `table.text('description');`                    | text column                                     |
| `table.json('options');`                        | json column                                     |
| `table.enum('status', ['active', 'inactive']);` | enum column                                     |
| `table.datetime('created_at');`                 | datetime column                                 |
| `table.date('birthday');`                       | date column                                     |
| `table.time('sunrise');`                        | time column                                     |
| `table.timestamps();`                           | adds created_at and updated_at datetime columns |

column types are translated per driver. `enum` is a native enum only where the driver supports one: on postgres it degrades to `varchar(255)` and on sqlite to `text`, with a check constraint generated from the value list so the database enforces the allowed values on those drivers too. on sqlite, `json` also maps to `text` and `decimal` maps to `real` without precision enforcement, so validate decimal values in application code on sqlite.

<a name="column-modifiers"></a>

## column modifiers

in addition to the column types listed above, there are several column modifiers you may use while adding a column to a database table.

| type                                                   | description                 |
| ------------------------------------------------------ | --------------------------- |
| `table.string('email').nullable();`                    | allows null values          |
| `table.string('title').notNullable();`                 | prevents null values        |
| `table.integer('votes').unsigned();`                   | makes integer unsigned      |
| `table.integer('status').defaultTo(1);`                | sets default value          |
| `table.string('email').unique();`                      | adds unique index           |
| `table.unique('email', 'uniq_email');`                 | adds unique index on column |
| `table.unique(['org_id', 'slug'], 'uniq_org_slug');`   | adds composite unique index |
| `table.string('slug').index();`                        | adds basic index            |
| `table.index(['user_id', 'status'], 'idx_user_stat');` | adds composite named index  |
| `table.integer('id').primary();`                       | explicitly adds primary key |
| `table.string('status').comment('the user status');`   | adds column comment         |

<a name="foreign-keys"></a>

## foreign keys

dframework supports adding foreign key constraints to your tables. you define the local column using the `foreign` method, specify the referenced column and table using the `references` method, and optionally define cascade rules.

```javascript
export async function up({ Schema }) {
  await Schema.create('posts', table => {
    table.increments('id');
    table.integer('user_id').unsigned();
    
    table.foreign('user_id')
         .references('id', 'users')
         .onDelete('cascade')
         .onUpdate('cascade');
  });
}
```

<a name="modifying-tables"></a>

## modifying tables

the `table` method on the `Schema` facade allows you to update existing tables: adding columns, modifying column definitions, renaming columns, dropping columns, and managing indexes or foreign keys.

```javascript
export async function up({ Schema }) {
  await Schema.table('users', table => {
    // add a new column
    table.string('phone').nullable();

    // modify an existing column definition (fluent syntax)
    table.string('email', 150).nullable().modify();

    // modify an existing column definition (direct syntax)
    table.modify('bio', 'TEXT', { nullable: true });

    // rename a column
    table.renameColumn('username', 'handle');

    // drop a single column or multiple columns
    table.dropColumn('temp_token');
    table.dropColumns('old_field_a', 'old_field_b');

    // add indexes
    table.index('phone');
    table.index(['organization_id', 'role'], 'idx_users_org_role');
  });
}

export async function down({ Schema }) {
  await Schema.table('users', table => {
    table.dropForeign('fk_users_org_id');
    table.dropIndex('idx_users_org_role');
    table.renameColumn('handle', 'username');
  });
}
```

you can also rename an existing table using the `rename` method.

```javascript
await Schema.rename('old_table', 'new_table');
```

> [!NOTE]
> while mysql and postgresql support modifying existing column types (`table.modify()`) and altering foreign keys, sqlite does not natively support altering column definitions, adding or dropping foreign keys on existing tables, or altering primary keys. attempting these operations on sqlite throws an immediate diagnostic error with actionable guidance to recreate the table and migrate existing records.

<a name="dropping-tables"></a>

## dropping tables

to drop an existing table, you may use the `drop` or `dropIfExists` methods.

```javascript
await Schema.drop('users');
await Schema.dropIfExists('users');
```

<a name="running-migrations"></a>

## running migrations

to execute pending migrations, run the `migrate` command:

```bash
dstrn migrate
```

the framework runs migrations sequentially in alphabetical order based on the filenames in your migrations directory. a database table named `migrations` is automatically generated to track which migrations have already been executed, organizing them into batches.

when running in production (`APP_ENV=production`), the command requires confirmation before applying changes. pass the `--force` flag to run migrations non interactively in automated deployment pipelines:

```bash
dstrn migrate --force
```

<a name="migration-status"></a>

### migration status

to inspect which migrations have been applied and which are pending, run:

```bash
dstrn migrate:status
```

this outputs a status table listing all migration files along with their applied batch number.

<a name="rolling-back"></a>

### rolling back

if you need to revert the latest database changes, run:

```bash
dstrn migrate:rollback
```

the framework queries the `migrations` table to identify the last batch number and executes the `down` function for those specific files in reverse chronological order.

in production (`APP_ENV=production`), the command requires confirmation before applying rollbacks. pass `--force` to run non interactively in automated pipelines:

```bash
dstrn migrate:rollback --force
```

<a name="squashing-migrations"></a>

### squashing migrations

as an application grows, dozens of historical migrations can slow down fresh database initialization. use `migrate:squash` to condense applied migrations into a single `database/schema/<driver>-schema.sql` snapshot:

```bash
dstrn migrate:squash
dstrn migrate:squash --prune
```

when `--prune` is passed, applied `.js` migration files are deleted after dumping the schema. on a fresh database with no applied migrations, `dstrn migrate` automatically loads `database/schema/<driver>-schema.sql` before running any newer pending migrations. you can also specify an explicit schema snapshot path via `--schema-path=<path>` or configure `database.schema_path` in `config/database.js`:

```bash
dstrn migrate --schema-path=database/schema/custom-schema.sql
```

<a name="transactional-ddl"></a>

### transactional migrations and ddl statements

migrations execute within database transactions to ensure changes roll back if an error occurs. however, mysql implicitly commits ddl statements (such as `create table`, `alter table`, and `drop table`). if a migration contains multiple ddl statements and fails halfway, the statements executed before the failure will remain committed in mysql while the migration entry is not recorded in the `migrations` table. keep migrations focused and inspect your database schema if a ddl migration fails.