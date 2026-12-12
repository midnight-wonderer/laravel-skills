# Fragments, Inline Rendering & Extending Blade

## 1. Blade Fragments (Turbo / htmx Partial Responses)

Wrap reusable template sections in `@fragment` / `@endfragment`:

```blade
@fragment('user-list')
    <ul>
        @foreach ($users as $user)
            <li>{{ $user->name }}</li>
        @endforeach
    </ul>
@endfragment
```

Return only the needed fragment(s) from a controller:

```php
return view('dashboard', ['users' => $users])->fragment('user-list');

// Conditional (returns full view if false)
return view('dashboard', ['users' => $users])
    ->fragmentIf($request->hasHeader('HX-Request'), 'user-list');

// Multiple concatenated fragments (or null for all fragments)
return view('dashboard', ['users' => $users])
    ->fragments(['user-list', 'comment-list']);

return view('dashboard', ['users' => $users])
    ->fragmentsIf($request->hasHeader('HX-Request'), ['user-list', 'comment-list']);
```

## 2. Inline Blade & Component Rendering

```php
use Illuminate\Support\Facades\Blade;

$html = Blade::render(
    'Hello, {{ $name }}',
    ['name' => $name],
    deleteCachedView: true,
);

$componentHtml = Blade::renderComponent(new Alert('error', 'Failed'));
```

> Never concatenate untrusted user input into the template string passed to `Blade::render()`—it compiles and executes as PHP. Pass untrusted values in the `$data` array and render them with `{{ }}`.

## 3. Service Injection

Resolve a container binding directly in a template:

```blade
@inject('metrics', 'App\Services\MetricsService')

<div>Monthly Revenue: {{ $metrics->monthlyRevenue() }}</div>
```

## 4. Extending Blade (`AppServiceProvider::boot()`)

After adding or changing custom directives, run `php artisan view:clear` so cached views recompile.

- **Custom directive:**
  ```php
  use Illuminate\Support\Facades\Blade;

  Blade::directive('datetime', function (string $expression) {
      return "<?php echo ({$expression})->format('m/d/Y H:i'); ?>";
  });
  ```
  (Use `Blade::bindDirective(...)` if the closure needs `$this` bound to `BladeCompiler`.)

- **Custom echo handler (`{{ $object }}`):**
  ```php
  Blade::stringable(function (Money $money) {
      return $money->formatTo('en_GB');
  });
  ```

- **Custom conditional directive (`Blade::if`):**
  ```php
  Blade::if('disk', function (string $value) {
      return config('filesystems.default') === $value;
  });
  ```
  Automatically registers `@disk('local')`, `@elsedisk('s3')`, `@unlessdisk('local')`, `@else`, and `@enddisk`.

## 5. Artisan View Commands (Non-Interactive)

- `php artisan make:view pages.about -n`
- `php artisan make:component Alert -n` (`--view` for anonymous, `--inline` for `RawTemplate`)
- `php artisan view:cache -n` (precompile all views)
- `php artisan view:clear -n` (clear compiled views in `storage/framework/views`)
