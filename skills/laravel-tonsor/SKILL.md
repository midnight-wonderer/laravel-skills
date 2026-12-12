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
7. **Match existing project setup:** Inspect existing layouts and views first—don't introduce `@vite`, `AppServiceProvider` registrations, or custom directives unless the project already uses them or the user asks.

## Quick Task Router

| Goal | Go-to Pattern / Command | Reference |
| :--- | :--- | :--- |
| Echo data, JS/JSON, `@use`, `@inject` | `{{ }}`, `{!! !!}`, `@js()`, `@verbatim`, `@use(...)`, `@inject` | [directives.md](./references/directives.md) |
| Conditionals, auth/gates, env, session/context | `@if`, `@auth`, `@can`, `@env`, `@session`, `@context` | [directives.md](./references/directives.md) |
| Loops, conditional classes, ARIA booleans | `@forelse` + `$loop`, `@class`, `@style`, `@bool` | [directives.md](./references/directives.md) |
| Include subviews or collections | `@include`, `@includeWhen`, `@includeIsolated`, `@each`, `@once` | [directives.md](./references/directives.md) |
| Build components, props, `$attributes`, slots | `<x-...>`, `@props`, `@aware`, `<x-slot:name>` | [components.md](./references/components.md) |
| Page layouts & asset stacks | `<x-layout>` or `@extends`/`@section`/`@yield`, `@stack` | [layouts-and-stacks.md](./references/layouts-and-stacks.md) |
| Forms, CSRF, method spoofing, errors, states | `@csrf`, `@method('PUT')`, `@error`, `@checked`, `@selected` | [forms.md](./references/forms.md) |
| Partial responses, inline render, custom Blade | `@fragment`, `Blade::render()`, `Blade::directive()`, `Blade::if()` | [advanced.md](./references/advanced.md) |
| Scaffold or cache/clear views (non-interactive) | `php artisan make:view pages.about -n` / `make:component Alert -n` / `view:cache -n` / `view:clear -n` | — |
