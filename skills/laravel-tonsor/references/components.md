# Components & Slots

Prefer **anonymous components** for pure UI/presentation, and **class-based components** when you need constructor DI, non-trivial logic, or methods.

## 1. Creating & Locating Components

- **Anonymous (`resources/views/components/`):**
  - `resources/views/components/alert.blade.php` -> `<x-alert />`
  - Nested: `components/forms/input.blade.php` -> `<x-forms.input />`
  - Index component (directory group): `components/accordion/index.blade.php` (or `components/accordion/accordion.blade.php`) -> `<x-accordion>` with `<x-accordion.item>`
- **Class-based (`app/View/Components/` + view):**
  - `app/View/Components/Alert.php` -> `<x-alert />`
  - Nested: `app/View/Components/Forms/Input.php` -> `<x-forms.input />`
  - Index class: `app/View/Components/Card/Card.php` -> `<x-card>`
- **Scaffolding:**
  - `php artisan make:component forms.input --view -n` (anonymous)
  - `php artisan make:component Alert -n` (class + view; add `--inline` for `RawTemplate` inside `render()`)

## 2. Passing Props & Data

- **Tag syntax:**
  - String literal: `<x-alert type="error" />`
  - PHP expression: `<x-alert :message="$message" />`
  - Shorthand (when attr name matches var): `<x-alert :$message />` (equals `:message="$message"`)
  - Boolean flag: `<x-button disabled />` (equals `:disabled="true"`)
  - Escape Alpine/Vue colon attrs: `<x-button ::class="{ active: open }" />` -> renders `:class="{ active: open }"`
- **Casing rule:** `camelCase` in PHP / `@props`, `kebab-case` in HTML attributes (`public string $alertType` <-> `alert-type="info"`).
- **Anonymous `@props`:** Put at the top of the Blade file to separate data variables from `$attributes`:
  ```blade
  @props(['type' => 'info', 'message'])

  <div {{ $attributes->class(['alert', "alert-$type"]) }}>
      {{ $message }}
  </div>
  ```
- **Class-based component rules:**
  - Constructor DI dependencies come **before** data parameters:
    ```php
    public function __construct(
        public AlertCreator $creator,
        public string $type = 'info',
    ) {}
    ```
  - All public properties and public methods are exposed to the view (`{{ $isSelected($opt) }}`; 0-arg methods can be echoed as `{{ $summary }}` or `{{ $summary() }}`).
  - Hide public members from the view: `protected $except = ['internalHelper'];`
  - Conditionally skip rendering: override `public function shouldRender(): bool`.
  - **Reserved names** (do not use for public props/methods): `data`, `render`, `resolve`, `resolveView`, `shouldRender`, `view`, `withName`, `withAttributes`, `flushCache`, `forgetFactory`, `forgetComponentsResolver`, `resolveComponentsUsing`, `componentName`, `attributes`, `slot`.

## 3. Attribute Bag (`$attributes`)

Any attribute not declared in `__construct` or `@props` lands in `$attributes`:

- **Merge classes & styles cleanly:**
  ```blade
  <button {{ $attributes->class(['btn', 'btn-danger' => $danger])->merge(['type' => 'button']) }}>
      {{ $slot }}
  </button>
  ```
- **Non-class/style defaults overwrite** caller values unless you use `prepends()`:
  ```blade
  <div {{ $attributes->merge(['data-controller' => $attributes->prepends('modal')]) }}>
  ```
- **Filter & inspect:**
  - `only(['id', 'name'])`, `except(['class'])`
  - `whereStartsWith('wire:')`, `whereDoesntStartWith('wire:')`
  - `filter(fn (string $value, string $key) => str_starts_with($key, 'data-'))`
  - `first()`, `get('type', 'button')`, `has('class')`, `has(['id', 'name'])`, `hasAny(['href', ':href'])`
  - `isEmpty()`, `isNotEmpty()`

## 4. Slots & Parent Data (`@aware`)

- **Default & named slots:**
  ```blade
  {{-- Usage --}}
  <x-card>
      <x-slot:title class="font-bold">Heading</x-slot>
      Body content
  </x-card>

  {{-- Component view --}}
  <div {{ $attributes->class(['card']) }}>
      <h2 {{ $title->attributes->class(['text-lg']) }}>{{ $title }}</h2>
      @if ($slot->hasActualContent())
          <div>{{ $slot }}</div>
      @endif
  </div>
  ```
- **Slot naming & checks:**
  - Inline `<x-slot:my-title>` converts to camelCase `$myTitle` inside the component; `<x-slot name="my-title">` keeps `'my-title'`; dynamic `:name="$slotVar"` is also supported.
  - Check content with `$slot->isEmpty()`, `$slot->isNotEmpty()`, or `$slot->hasActualContent()` (ignores HTML comments).
- **Scoped slots (access parent component class from inside slot):**
  - Inside a slot, `$component` refers to the component class instance: `{{ $component->formatAlert($text) }}`.
- **Parent data in nested anonymous components (`@aware`):**
  ```blade
  {{-- In child <x-menu.item> --}}
  @aware(['color' => 'gray'])
  <li class="text-{{ $color }}-800">{{ $slot }}</li>
  ```
  > `@aware` only reads values **explicitly passed as attributes** to an ancestor component—it cannot see an ancestor's default `@props` values.

## 5. Dynamic, Inline & Registered Components

- **Dynamic component (string or `BackedEnum`):**
  ```blade
  <x-dynamic-component :component="$componentName" class="mt-4" />
  ```
- **Inline component view (`render()`):**
  ```php
  public function render(): RawTemplate
  {
      return new RawTemplate(<<<'blade'
          <div {{ $attributes }}>{{ $slot }}</div>
      blade);
  }
  ```
  Or return a `Closure`: `fn (array $data) => new RawTemplate('...')` where `$data` contains `componentName`, `attributes`, and `slot` (treat `$data` as untrusted—never interpolate it into the template string).
- **Register custom paths/namespaces (in `AppServiceProvider::boot()`, only when components live outside default directories):**
  - `Blade::anonymousComponentPath(__DIR__.'/../components', 'dashboard');` -> `<x-dashboard::panel />`
  - `Blade::anonymousComponentNamespace('mail.components', 'mail');`
  - `Blade::component(Alert::class, 'alert');`
  - `Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');` -> `<x-nightshade::calendar />`
