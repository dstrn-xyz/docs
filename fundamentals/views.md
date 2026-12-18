# views

- [views](#views)
  - [introduction](#introduction)
  - [creating views](#creating-views)
  - [displaying data](#displaying-data)
  - [control structures](#control-structures)
  - [layouts and includes](#layouts-and-includes)
  - [javascript execution](#javascript-execution)
  - [localization](#localization)
    - [japanese furigana (ruby) support](#japanese-furigana-ruby-support)
  - [pagination](#pagination)
    - [custom pagination html](#custom-pagination-html)
  - [automatic form handling](#automatic-form-handling)
  - [view compilation](#view-compilation)

<a name="introduction"></a>

## introduction

dframework ships with a custom view engine. it uses a string to function evaluation model that compiles your templates into raw javascript functions. this means you can write standard javascript directly inside your templates while utilizing convenient directives for common tasks.

<a name="creating-views"></a>

## creating views

views are stored in the `views` directory and must use the `.d` file extension. they are referenced using dot notation. a file at `views/app/home/index.d` is referenced as `app.home.index`.

```html
<!-- views/greetings/hello.d -->
<html>
    <body>
        <h1>hello, {{ name }}!</h1>
    </body>
</html>
```

you return views from your controllers using the `render()` helper.

```javascript
export default class GreetingController {
  hello() {
    return render('greetings.hello', { name: 'world' });
  }
}
```

> [!IMPORTANT]
> dangerous javascript globals such as `process`, `require`, and `global` cannot be passed into view data. the engine strictly validates the view context and throws an error if tampering is detected.

<a name="displaying-data"></a>

## displaying data

you display data passed to your views by wrapping the variable in double curly braces. the view engine automatically escapes the output to prevent xss attacks.

```html
hello, {{ user.name }}.
the current timestamp is {{ Date.now() }}.
```

if you need to render unescaped html, use the `{!! !!}` syntax.

```html
{!! user.bio_html !!}
```

you can convert objects to json strings using the `@json` directive. `@json` also supports awaiting asynchronous expressions.

```html
<script>
    const userState = @json(user);
    const remoteData = @json(await fetchStats());
</script>
```

<a name="control-structures"></a>

## control structures

the view engine provides shortcuts for common javascript control structures.

**if statements**

```html
@if (user.isAdmin)
    <button>admin panel</button>
@elseif (user.isModerator)
    <button>mod panel</button>
@else
    <span>standard user</span>
@endif
```

**loops**

```html
@foreach (users as user)
    <li>{{ user.name }}</li>
@endforeach

@for (let i = 0; i < 10; i++)
    <span>{{ i }}</span>
@endfor
```

inside `@foreach` and `@forelse` loops, the loop variables `$index` (zero based index), `$first` (boolean true on first iteration), and `$last` (boolean true on final iteration) are automatically available.

the `@forelse` directive is a convenient way to loop over arrays with a fallback if the array is empty.

```html
@forelse (tracks as track)
    <li>{{ track.title }}</li>
@empty
    <li>no tracks found.</li>
@endforelse
```

<a name="layouts-and-includes"></a>

## layouts and includes

you can define a master layout and extend it from child views. use `@yield` to mark where content should be injected, and `@section` in the child view to provide that content.

```html
<!-- views/layouts/app.d -->
<html>
    <head>
        <title>app</title>
    </head>
    <body>
        <nav>...</nav>
        <main>
            @yield('content')
        </main>
    </body>
</html>
```

```html
<!-- views/home.d -->
@extends('layouts.app')

@section('content')
    <h1>welcome home</h1>
@endsection
```

nested sections are resolved up to a maximum recursion depth (defaults to 30, configurable via `view.maxYieldDepth` in configuration).

you can include partials using the `@include` directive. in local development, referencing a missing partial throws an actionable `DiagnosticError` with view suggestions to help catch typos quickly; in production, missing partials resolve to an empty string.

```html
@include('components.header')
```

<a name="javascript-execution"></a>

## javascript execution

since the view engine compiles directly to javascript functions, you can execute arbitrary server side code directly inside your templates. use the `@js()` directive for a single line of javascript, or the `@js ... @endjs` block for multiple lines.

```html
@js(const maxLimit = 50;)

@js
    let sortedUsers = users.sort((a, b) => b.score - a.score);
    sortedUsers = sortedUsers.slice(0, maxLimit);
@endjs

@foreach (sortedUsers as user)
    <li>{{ user.name }}</li>
@endforeach
```

<a name="localization"></a>

## localization

you can translate strings using the `@t()` directive. the framework automatically resolves the current locale from the request context and fetches the corresponding translation string. `@t()` resolves through `t()`: it renders without awaiting unless its arguments contain `await` or a nested `t()` call, in which case it compiles to `await t()` and the compiled view is marked async.

```html
<h1>@t('home.welcome_message')</h1>
<p>@t('home.unread_count', { count: 5 })</p>
```

<a name="japanese-furigana-ruby-support"></a>

### japanese furigana (ruby) support

dframework provides built in support for japanese furigana (ruby text) annotations using the `@ruby()` directive. you can pass two arguments (kanji and reading) or a single string with `漢字[かんじ]` notation. asynchronous expressions with `await` are supported.

```html
<h1>@ruby("漢字", "かんじ")</h1>
<p>@ruby("日本[にほん]語")</p>
<p>@ruby(await fetchWord())</p>
```

<a name="pagination"></a>

## pagination

the view engine integrates with the framework `Paginator` class returned by model `.paginate()` methods. paginators are directly iterable in `@foreach` loops and provide automatic or custom html pagination controls.

```html
@foreach (users as user)
    <div>{{ user.name }}</div>
@endforeach

<!-- renders standard pagination controls (standalone directive) -->
@pagination(users)
```

alternatively, you can render links directly using unescaped output:

```html
{!! users.links() !!}
```

existing url query parameters (like search terms or filter keys) are automatically preserved on all generated links.

by default, links render as standard anchors for full page navigation. to enable spa transitions, pass `true` as the second argument:

```html
<!-- enables spa navigation -->
@pagination(users, true)
```

to update a specific container instead of a full page transition, pass a css selector as the third argument:

```html
<!-- updates the #user-list container via spa -->
@pagination(users, true, '#user-list')
```

### custom pagination html

if you provide content inside the `@pagination` block, the engine skips default html generation and renders your custom markup.

inside the block, the engine automatically exposes seven variables that you can use to build your custom controls:

- `prev`: previous page url (or `null`)
- `next`: next page url (or `null`)
- `current`: current page number
- `last`: total page count
- `total`: total item count
- `perPage`: items per page
- `paginator`: the paginator instance

```html
@pagination(users)
    <div class="custom-pagination">
        <p>page {{ current }} of {{ last }} ({{ total }} users)</p>
        
        @if (prev)
            <a href="{{ prev }}" class="btn">previous</a>
        @endif
        
        @if (next)
            <a href="{{ next }}" class="btn">next</a>
        @endif
    </div>
@endpagination
```

when there is more than one page (`last > 1`) the block renders normally, or the default paginator controls render if the block body is empty. when there is only one page the block output is discarded, but expressions inside the block body still execute while the page renders. keep side effects out of `@pagination` block bodies for that reason: the output is skipped, the evaluation is not.

<a name="automatic-form-handling"></a>

## automatic form handling

when you create an html `<form>` with a mutating method (e.g. `POST`, `PUT`), the view engine automatically injects a hidden `_csrf` input field and the current csrf token value. you do not need to manually output csrf tokens in your forms.

additionally, the engine injects a `<meta name="csrf-token">` tag into the document's `<head>`, allowing your ajax requests to pick up the token.

<a name="view-compilation"></a>

## view compilation

in the `local` environment, the framework uses a custom jit compiler and provides detailed error traces mapped directly to your original `.d` files.

in the `production` environment, views are ahead of time compiled into highly optimized `.dc` (.d compiled) files. the framework verifies the cryptographic integrity of these `.dc` files on startup to ensure your templates have not been tampered with.

compiled views are retained in an LRU cache capped at `app.maxCompiledCacheSize` entries (default `500`). rendering a cached view touches it back to most recently used, so hot views stay resident under churn. see [configuration > performance tuning keys](../getting-started/configuration.md#config-tuning) for details.