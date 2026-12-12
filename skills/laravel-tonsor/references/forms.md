# Forms & Validation

## 1. Form Scaffolding, CSRF & Method Spoofing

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

    <button type="submit">Save</button>
</form>
```

- **`@csrf`:** Emits hidden `_token` input required for `POST`, `PUT`, `PATCH`, `DELETE` forms.
- **`@method('PUT')`:** Emits hidden `_method` input (`PUT`, `PATCH`, or `DELETE`) inside a `method="POST"` form.
- **`old('field', $default)`:** Preserves submitted input after validation redirects.

## 2. Validation Errors (`@error`)

- **Default error bag:**
  ```blade
  @error('email')
      <span class="error">{{ $message }}</span>
  @else
      <span class="hint">We won't share your email.</span>
  @enderror
  ```
- **Named error bag (multiple forms on one page):**
  ```blade
  @error('email', 'login')
      <span class="error">{{ $message }}</span>
  @enderror
  ```

## 3. Form Control State Directives

Each directive outputs the HTML attribute name only when the condition is truthy:

- **Checkbox / radio:**
  ```blade
  <input type="checkbox" name="active" value="1" @checked(old('active', $user->active)) />
  ```
- **Select option:**
  ```blade
  @foreach ($roles as $role)
      <option value="{{ $role }}" @selected(old('role', $user->role) === $role)>
          {{ $role }}
      </option>
  @endforeach
  ```
- **Disabled / readonly / required:**
  ```blade
  <button type="submit" @disabled($errors->isNotEmpty())>Submit</button>
  <input type="text" name="email" @readonly($user->isLocked()) @required(! $isDraft) />
  ```
