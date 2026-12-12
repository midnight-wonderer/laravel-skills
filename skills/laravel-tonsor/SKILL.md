---
name: laravel-tonsor
description: >-
  Practical guide for writing and debugging Laravel Blade templates, components,
  layouts, forms, directives, stacks, and fragments. Use whenever creating or
  editing `.blade.php` files, Blade component classes, inline/fragment responses,
  or custom Blade directives/echo handlers in a Laravel project.
---

# Laravel Blade (Tonsor)

Use Blade to compose views, components, layouts, and forms cleanly without digging into framework internals.

## Agent Rules (Read First)

1. **Escape by default:** Use `{{ $value }}` for output. Only use `{!! $html !!}` for trusted/sanitized HTML. For inline JS/Alpine data, use `@js($data)` (never raw `json_encode` inside attributes).
2. **Mind component casing & binding:**
   - Constructor params and `@props` use `camelCase` in PHP (`$alertType`) and `kebab-case` in HTML tags (`alert-type="info"`).
   - Pass PHP expressions with `:prop="$var"` or shorthand `:$var`. Escape Alpine/Vue colon attributes with `::attr`.
   - Unmatched attributes land in `$attributes` (`ComponentAttributeBag`).
3. **Never put `@directives` inside `<x-...>` tags:** `<x-alert @env('local') ... @endenv />` will not compile. Pass ternary expressions via `:attr="..."` or apply `@class` / `$attributes->class(...)` inside the template.
4. **Place `@stack` after its `@push` calls:** `@stack('scripts')` renders only what was already pushed before that line executes—put it near `</body>` if body components push to it.
5. **Know which conditionals close with `@endif`:** `@hasSection`, `@sectionMissing`, and `@hasStack` have no `@end...` counterpart—close them with `@endif`.
6. **Prevent RCE & cache-path bugs:** Never interpolate untrusted input into `Blade::render()` or `new RawTemplate()` (pass data via the second arg). Avoid `__DIR__` / `__FILE__` in Blade views (they resolve to `storage/framework/views`).

## Quick Task Router

| Goal | Go-to Pattern / Command | Reference |
| :--- | :--- | :--- |
| Echo data, JS/JSON, comments, `@use` | `{{ }}`, `{!! !!}`, `@js()`, `@verbatim`, `@use(...)` | [directives.md](./references/directives.md) |
| Conditionals, auth/gates, env, session/context | `@if`, `@auth`, `@can`, `@env`, `@session`, `@context` | [directives.md](./references/directives.md) |
| Loops, conditional classes, form state attrs | `@forelse` + `$loop`, `@class`, `@checked`, `@bool` | [directives.md](./references/directives.md) |
| Include subviews or collections | `@include`, `@includeWhen`, `@includeIsolated`, `@each` | [directives.md](./references/directives.md) |
| Build components, props, `$attributes`, slots | `<x-...>`, `@props`, `@aware`, `<x-slot:name>` | [components.md](./references/components.md) |
| Page layouts & asset stacks | `<x-layout>` or `@extends`/`@section`/`@yield`, `@stack`, `@vite` | [layouts-and-forms.md](./references/layouts-and-forms.md) |
| Forms, CSRF, method spoofing, errors | `@csrf`, `@method('PUT')`, `@error('field')`, `old()` | [layouts-and-forms.md](./references/layouts-and-forms.md) |
| Partial responses, inline render, custom Blade | `@fragment`, `Blade::render()`, `@inject`, `Blade::if()` | [advanced.md](./references/advanced.md) |
| Scaffold or clear/cache views (non-interactive) | `php artisan make:component Alert -n` / `view:clear` | [advanced.md](./references/advanced.md) |
