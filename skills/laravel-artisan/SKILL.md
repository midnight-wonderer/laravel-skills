---
name: laravel-artisan
description: >-
  Practical guide for running Laravel `php artisan` commands safely and non-interactively.
  Use when working in a Laravel codebase to inspect app state, scaffold files,
  run migrations or tests, manage queues/schedules, or clear/build caches.
---

# Laravel Artisan

Use `php artisan` to inspect live app state and run framework tasks.

## Agent Rules (Read First)

1. **Stay non-interactive:** Pass `-n --no-ansi` (`--no-interaction`) and supply required arguments/flags. Missing args on commands like `make:*`, `db:table`, `schedule:test`, or `vendor:publish` can prompt and hang without `-n`.
2. **Never hang on daemons or REPLs:**
   - Use `tinker --execute="..."`, never bare `tinker`.
   - Use `queue:work --once` or `--stop-when-empty`, never bare `queue:work` or `queue:listen`.
   - Avoid `serve`, `dev`, `pail`, `db`, and `schedule:work` in foreground tool calls.
3. **Inspect with `--json` first:** One Artisan query (`about`, `route:list`, `model:show`, `db:table`, `config:show`) beats reading a dozen config, route, and migration files.
4. **Respect production & dry-run guards:** In `production`, mutating DB commands (`migrate`, `migrate:fresh`, `db:seed`, `db:wipe`) cancel under `-n` unless `--force` is passed. Preview SQL/pruning first with `--pretend`.
5. **Discover, don't guess:** Run `php artisan <command> --help` for exact flags, or `php artisan list --format=json` to see custom/package commands in the current app.

## Quick Task Router

| Goal | Go-to Command |
| :--- | :--- |
| Check PHP/Laravel/env/cache status | `php artisan about --json` |
| List routes (filtered) | `php artisan route:list --json --path=api --except-vendor` |
| Inspect Eloquent model schema & relations | `php artisan model:show "App\Models\User" --json` |
| Inspect DB tables & columns | `php artisan db:show --json` / `php artisan db:table users --json` |
| Read merged runtime config | `php artisan config:show database.default` |
| Run quick PHP snippet against app | `php artisan tinker --execute="echo json_encode(...);"` |
| Scaffold model + migration + controller + etc. | `php artisan make:model Post -mcrs --api` |
| Check / preview / run migrations | `migrate:status` -> `migrate --pretend` -> `migrate` |
| Run tests (filtered, non-TTY) | `php artisan test --without-tty --filter=MyTest` |
| Process queued jobs once & exit | `php artisan queue:work --stop-when-empty` |
| Inspect / test scheduled tasks | `schedule:list --json` / `schedule:test --name="..."` |
| Clear stale framework caches | `php artisan optimize:clear` |

For detailed flags, testing/queue quirks, and verification steps, read [tasks.md](./references/tasks.md).
