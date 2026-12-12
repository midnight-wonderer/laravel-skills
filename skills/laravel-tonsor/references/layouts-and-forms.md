# Layouts, Forms, Assets & Stacks

## 1. Building Layouts

### Option A: Component Layout (Preferred for New Apps)

1. Define `resources/views/components/layout.blade.php`:
   ```blade
   <!doctype html>
   <html>
   <head>
       <title>{{ $title ?? 'App' }}</title>
       @fonts
       @vite(['resources/css/app.css', 'resources/js/app.js'])
       @stack('styles')
   </head>
   <body>
       <main>{{ $slot }}</main>
       @stack('scripts')
   </body>
   </html>
   ```
2. Apply in a page view:
   ```blade
   <x-layout>
       <x-slot:title>Dashboard</x-slot>
       <h1>Dashboard</h1>
   </x-layout>
   ```

### Option B: Template Inheritance (`@extends` / `@section`)

1. Define `resources/views/layouts/app.blade.php`:
   ```blade
   <html>
   <head><title>App - @yield('title', 'Home')</title></head>
   <body>
       @section('sidebar')
           Default sidebar
       @show

       <main>@yield('content')</main>
   </body>
   </html>
   ```
   > `@section('sidebar') ... @show` defines and immediately yields; `@endsection` only defines.
2. Extend in a child view:
   ```blade
   @extends('layouts.app')

   @section('title', 'Profile')

   @section('sidebar')
       @parent
       <p>Extra sidebar item</p>
   @endsection

   @section('content')
       <p>Body content</p>
   @endsection
   ```
- **Fallback parent:** `@extendsFirst(['layouts.custom', 'layouts.app'])`
- **Conditional sections (close with `@endif`):**
  - `@hasSection('sidebar') ... @endif`
  - `@sectionMissing('sidebar') ... @endif`
- **Section ending variants:** `@endsection` / `@stop` (save), `@overwrite` (replace previous), `@append` (append to previous).

## 2. Forms & Validation Errors

```blade
<form method="POST" action="/posts/{{ $post->id }}">
    @csrf
    @method('PUT')

    <label for="title">Title</label>
    <input
        id="title"
        name="title"
        type="text"
        value="{{ old('title', $post->title) }}"
        @class(['border-red-500' => $errors->has('title')])
    />
    @error('title')
        <p class="text-red-500">{{ $message }}</p>
    @enderror

    <input type="checkbox" name="published" value="1" @checked(old('published', $post->published)) />

    <button type="submit">Save</button>
</form>
```

- **`@csrf`:** Hidden `_token` input.
- **`@method('PUT')`:** Hidden `_method` input for `PUT`, `PATCH`, or `DELETE`.
- **`@error('field')` / `@error('email', 'login')`:** Checks `$errors` (or named bag `'login'`), exposes `$message`, and supports `@else` before `@enderror`.

## 3. Stacks & Assets

- **Render stack:** `@stack('scripts')` (put near `</body>` if components inside `<body>` push to it).
- **Check if non-empty (closes with `@endif`):**
  ```blade
  @hasStack('scripts')
      @stack('scripts')
  @endif
  ```
- **Push / Prepend:**
  ```blade
  @push('scripts')
      <script src="/app.js"></script>
  @endpush

  @prepend('scripts')
      <script src="/first.js"></script>
  @endprepend
  ```
- **Push once (great inside loops/components; pass a key if shared across views):**
  ```blade
  @pushOnce('scripts', 'chart-js')
      <script src="/chart.js"></script>
  @endPushOnce

  @prependOnce('scripts', 'polyfill')
      <script src="/polyfill.js"></script>
  @endPrependOnce
  ```
- **Conditional push:**
  ```blade
  @pushIf($needsCharts, 'scripts')
      <script src="/charts.js"></script>
  @elsePushIf($needsMaps, 'scripts')
      <script src="/maps.js"></script>
  @elsePush('scripts')
      <script src="/basic.js"></script>
  @endPushIf
  ```
- **Vite & Fonts:**
  - `@vite('resources/js/app.js')` or `@vite(['resources/css/app.css', 'resources/js/app.js'])`
  - `@viteReactRefresh` (place before `@vite` when using React Fast Refresh)
  - `@fonts` or `@fonts('sans')` / `@fonts(['sans', 'mono'])` (renders Vite font preload links & CSS)
