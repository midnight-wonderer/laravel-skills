# Artisan Tasks Reference

All commands assume `php artisan ... -n --no-ansi` unless noted.

## 1. Inspecting & Debugging State

- **App overview:** `php artisan about --json` (`--only=environment`, `cache`, `drivers`, etc.)
- **Routes:** `php artisan route:list --json`
  - Filter with `--method=POST`, `--path=api`, `--except-path=...`, `--name=users.`, `--middleware=auth`, `--except-vendor`.
- **Models:** `php artisan model:show "App\Models\Order" --json`
  - Shows table, attributes, types, casts, relations, observers, and policies.
- **Database & tables:**
  - `php artisan db:show --json` (avoid `--counts` / `--views` on huge DBs; they can be slow).
  - `php artisan db:table users --json` (always pass the table name to avoid an interactive prompt).
- **Config, events & channels:**
  - `php artisan config:show app.timezone` (shows resolved runtime config, including `.env` and cached config).
  - `php artisan event:list --json` (`--event=OrderCreated`), `php artisan channel:list`, `php artisan env`, `php artisan dev:list --json`.
- **One-off PHP evaluation:**
  - `php artisan tinker --execute="dump(App\Models\User::count());"`
  - Sets raw output, catches exceptions (exits `1` on error, `0` on success), and exits immediately.

## 2. Scaffolding Code & Config

- **Model combos (`make:model <Name>`):**
  - `-m` migration, `-c` controller, `-r` resource controller, `--api` API resource, `-R` form requests, `-f` factory, `-s` seeder, `--policy`, `--test` / `--pest` / `--phpunit`.
  - `-a` (`--all`) generates migration, seeder, factory, policy, resource controller, and form requests.
  - `--pivot` / `--morph-pivot` for custom intermediate models.
- **Controllers (`make:controller <Name>`):**
  - `-i` (`--invokable`), `-r` (`--resource`), `--api`, `-m <Model>`, `-R` (`--requests`), `-s` (`--singleton`, add `--creatable`), `-p <Parent>` (nested resource).
- **Migrations (`make:migration <name>`):**
  - Pass `--create=<table>` or `--table=<table>` explicitly when the name doesn't follow `create_foo_table` / `add_x_to_foo_table`.
- **Modern PHP / Laravel generators:**
  - `make:class <Name>` (`-i` invokable), `make:enum <Name>` (`-s` string / `-i` int backed), `make:interface`, `make:trait`, `make:scope`, `make:job-middleware`, `make:config <name>`.
  - Standard types: `make:request`, `make:resource` (`-c` collection, `-j` json-api), `make:job` (`--sync`, `--batched`), `make:event`, `make:listener` (`-e <Event>`, `--queued`), `make:mail` (`-m` markdown), `make:notification` (`-m`), `make:middleware`, `make:policy` (`-m <Model>`), `make:observer` (`-m <Model>`), `make:factory` (`-m <Model>`), `make:seeder`, `make:rule` (`-i` implicit), `make:cast` (`--inbound`), `make:exception` (`--render --report`), `make:command` (`--command=app:foo`), `make:test` (`-u` unit, `--pest`, `--phpunit`).
- **Overwriting existing files:** Most `make:*` commands accept `--force` (`-f` on most, `--force` only on `make:model` and `make:controller` since `-f` is `--factory` on `make:model`). `make:migration`, `make:factory`, `make:seeder`, and `make:middleware` do not have `--force`.
- **Publishing & feature setup:**
  - `config:publish <name>` (or `--all`) — publishes Laravel's internal config files.
  - `vendor:publish --provider="..."` or `--tag="..."` — always pass `--provider`, `--tag`, or `--all` so it doesn't prompt.
  - `install:api --without-migration-prompt` (`--passport` for Passport instead of Sanctum).
  - `install:broadcasting --pretend` (`--without-node` to skip npm/node setup).

## 3. Database, Migrations & Seeders

- **Safe migration flow:**
  1. `php artisan migrate:status` (see pending vs ran; `--pending` shows only pending).
  2. `php artisan migrate --pretend` (print SQL without executing).
  3. `php artisan migrate` (add `--step` to isolate each migration in its own batch; `--isolated` to guard concurrent runs).
  4. Re-run `php artisan migrate:status` to confirm.
- **Rollbacks:**
  - `php artisan migrate:rollback --pretend --step=1` -> drop `--pretend` to run (`--batch=<N>` targets a specific batch).
  - `php artisan migrate:reset --pretend` rolls back all migrations.
- **Fresh local rebuild:**
  - `php artisan migrate:fresh --seed` (`--drop-views --drop-types` if needed). Prefer `migrate:fresh` over `migrate:refresh` when older migrations lack `down()` methods.
- **Seeding, wiping & maintenance:**
  - `php artisan db:seed --class=DatabaseSeeder`
  - `php artisan db:wipe` (destructive: drops all tables; add `--drop-views --drop-types`).
  - `php artisan schema:dump --prune` (`--without-migration-data` omits migrations table rows).
  - `php artisan model:prune --pretend` (`--model="App\Models\..."`).

## 4. Testing, Dev & Maintenance

- **Running tests (`php artisan test`):**
  - **Flag order gotcha:** `test` slices `$_SERVER['argv']` at index `3` when `--without-tty` is passed (`2` otherwise), forwarding remaining args to Pest/PHPUnit. Put `--without-tty` **first**, right after `test`:
    - `php artisan test --without-tty --filter=OrderTest`
    - `php artisan test --without-tty tests/Feature/OrderTest.php`
  - Useful Artisan `test` options: `-p` (`--parallel`), `--compact`, `--profile`, `--recreate-databases`, `--without-cache`, `--coverage --min=80`.
- **Maintenance mode:**
  - `php artisan down --secret="bypass-token" --retry=60` (requests to `/bypass-token` set a bypass cookie).
  - `php artisan up`
- **Dev & service reloads:**
  - `php artisan reload` sends reload signals to running Laravel services (`--except=...`).
  - `serve`, `dev` (`--inline` / `--json`), and `pail` are long-running; only start them as background processes.

## 5. Queues & Scheduler

- **Bounded queue processing (agent-safe):**
  - `php artisan queue:work --once` (1 job) or `--stop-when-empty` (drain queue and exit; `--stop-when-empty-for=5` waits 5s idle).
  - Useful flags: `--queue=high,default`, `--tries=3`, `--timeout=60`, `--json`.
- **Inspecting & retrying failures:**
  - `php artisan queue:failed --json`
  - `php artisan queue:retry all` (or `<id>`, or `--range=1-5`), `queue:retry-batch <id>`
  - `php artisan queue:forget <id>`, `queue:flush --hours=48`
  - `php artisan queue:monitor default --max=100 --json`
- **Worker & queue control:**
  - `queue:restart` (graceful restart signal after current job), `queue:pause <queue>` / `queue:resume <queue>` (`--all`).
  - `queue:clear --force` deletes all queued jobs on a queue — destructive.
- **Scheduler:**
  - `php artisan schedule:list --json` (`--next` shows next due dates).
  - `php artisan schedule:test --name="app:sync"` (always pass `--name` to avoid interactive selection).
  - `php artisan schedule:run`, `schedule:pause` / `schedule:resume`, `schedule:clear-cache`.

## 6. Caches, Optimization & Secrets

- **Clear everything (local dev / after config or route changes):**
  - `php artisan optimize:clear` (`-e` / `--except` skips specific items).
- **Warm caches (deploy/prod — note `config:cache` makes `env()` return `null` outside config files):**
  - `php artisan optimize` (runs `config:cache`, `route:cache`, `view:cache`, `event:cache`).
- **Targeted clearers:**
  - `config:clear`, `route:clear`, `view:clear`, `event:clear`, `cache:clear` (`--tags=...`, `--locks`), `auth:clear-resets`, `clear-compiled`.
- **Storage, keys & encrypted `.env`:**
  - `php artisan storage:link` (`--relative`), `storage:unlink`.
  - `php artisan key:generate` (`--show` prints key without editing `.env`).
  - `php artisan env:encrypt` / `php artisan env:decrypt`.
