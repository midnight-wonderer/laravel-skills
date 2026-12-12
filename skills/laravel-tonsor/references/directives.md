# Directives, Data & Control Flow

## 1. Displaying Data & Escaping

- **Escaped output (default):** `{{ $user->name }}` or `{{ $title ?? 'Default' }}`
- **Raw HTML (trusted only):** `{!! $trustedHtml !!}`
- **Comments (stripped from HTML):** `{{-- Not in rendered output --}}`
- **PHP data in JS / Alpine:**
  - `@js($data)` — safe inside HTML attributes and `<script>` tags:
    ```blade
    <div x-data="{ user: @js($user) }"></div>
    ```
  - `@json($array)` or `@json($array, JSON_PRETTY_PRINT)` — raw JSON inside `<script>` blocks.
- **Skip Blade compilation for JS frameworks (Vue/Mustache):**
  - Single expression: `@{{ name }}` (also `@@if` outputs literal `@if`).
  - Whole block:
    ```blade
    @verbatim
        <div class="container">Hello, {{ name }}.</div>
    @endverbatim
    ```

## 2. Conditionals & Access Control

- **Standard:** `@if` / `@elseif` / `@else` / `@endif`, `@unless($cond)` / `@endunless`, `@isset($var)` / `@endisset`, `@empty($var)` / `@endempty`.
- **Switch:**
  ```blade
  @switch($status)
      @case('paid')
          Paid
          @break
      @default
          Pending
  @endswitch
  ```
- **Auth & Guests (optional guard):**
  ```blade
  @auth('admin') ... @elseauth('web') ... @else ... @endauth
  @guest('admin') ... @elseguest ... @endguest
  ```
- **Authorization Gates / Policies:**
  ```blade
  @can('update', $post) ... @elsecan('view', $post) ... @else ... @endcan
  @cannot('delete', $post) ... @elsecannot ... @endcannot
  @canany(['update', 'delete'], $post) ... @elsecanany ... @endcanany
  ```
- **Environment:**
  - `@env('local') ... @endenv` or `@env(['staging', 'production']) ... @endenv`
  - `@production ... @endproduction`
- **Session & Context (binds `$value` inside block only if key exists):**
  ```blade
  @session('status')
      <div class="alert">{{ $value }}</div>
  @endsession

  @context('trace_id')
      <span>{{ $value }}</span>
  @endcontext
  ```

## 3. Loops & `$loop`

- `@for`, `@foreach`, `@while` work like PHP (`@endfor`, `@endforeach`, `@endwhile`).
- **Handle empty collections cleanly with `@forelse`:**
  ```blade
  @forelse ($users as $user)
      <li>{{ $loop->iteration }}. {{ $user->name }}</li>
  @empty
      <li>No users found.</li>
  @endforelse
  ```
- **Break / continue (supports conditions and depth):**
  - `@continue` / `@break`
  - `@continue($user->isInactive())` / `@break($loop->iteration === 5)`
  - `@continue(2)` / `@break(2)` (outer loop)
- **`$loop` properties (available in `@foreach` and `@forelse`):**
  - `index` (0-based), `iteration` (1-based), `remaining`, `count`
  - `first`, `last`, `even`, `odd`
  - `depth` (nesting level), `parent` (parent `$loop` object)

## 4. Conditional Classes, Styles & ARIA Booleans

- **`@class` & `@style`:** numeric keys always apply; string keys apply when value is truthy.
  ```blade
  <span @class(['p-4', 'font-bold' => $isActive, 'bg-red-500' => $hasError])></span>
  <span @style(['color: red', 'font-weight: bold' => $isActive])></span>
  ```
- **Boolean JS / ARIA string (`true` / `false`):**
  - `<button aria-expanded="@bool($isOpen)">Toggle</button>`
- For form control state attributes (`@checked`, `@selected`, `@disabled`, `@readonly`, `@required`), see [forms.md](./forms.md).

## 5. Subviews & Deduplication

- **Include with parent scope inherited:**
  - `@include('partials.status', ['extra' => 1])`
  - `@includeIf('partials.custom', ['extra' => 1])` (no-op if missing)
  - `@includeWhen($boolean, 'partials.banner', ['msg' => $msg])`
  - `@includeUnless($boolean, 'partials.banner', ['msg' => $msg])`
  - `@includeFirst(['custom.admin', 'admin'], ['user' => $user])`
- **Include WITHOUT parent variables (explicit data only):**
  - `@includeIsolated('partials.card', ['user' => $user])`
- **Collection loop shortcut (inherits NO parent variables):**
  - `@each('partials.job', $jobs, 'job', 'partials.empty')` — exposes `$job` and `$key`. Use `@foreach` + `@include` if you need parent variables.
- **Evaluate once per render cycle (great inside loops):**
  ```blade
  @once
      <script src="/vendor/chart.js"></script>
  @endonce
  ```
  Pass an explicit key if shared across templates: `@once('chart-js') ... @endonce`.

## 6. PHP Blocks, Imports, Service Injection & Translations

- **Inline PHP & unsetting:** `@php($i = 0)`, `@php ... @endphp`, `@unset($temp)`
- **Import classes, functions & constants:**
  ```blade
  @use('App\Models\Flight')
  @use('App\Models\Flight', 'FlightModel')
  @use('App\Models\{Flight, Airport}')
  @use(function App\Helpers\format_currency, 'money')
  @use(const App\Constants\{MAX_ATTEMPTS, DEFAULT_TIMEOUT})
  ```
- **Resolve a container service directly in a view:**
  ```blade
  @inject('metrics', 'App\Services\MetricsService')
  Monthly Revenue: {{ $metrics->monthlyRevenue() }}
  ```
- **Translations:** `@lang('messages.welcome')`, `@choice('messages.apples', $count)`, or `@lang(['name' => $name]) Hello :name @endlang`
- **Quick debugging:** `@dump($var)` / `@dd($var)`
