# Laravel — AI Coding Guide

> Load with [`php.md`](php.md).

## Version traps
- Check the Laravel version. Laravel 11+ has a slimmed skeleton (`bootstrap/app.php` configures middleware, exceptions and routing; no `Kernel.php` by default) and model `casts()` as a method. Don't paste Laravel 8/9 structure into an 11/12 app.

## Structure
- Controllers stay thin: validate (Form Requests), authorize (Policies), call an Action or Service class, and return an API Resource or view.
- Use **Form Requests** for validation + `authorize()`. Use **Policies/Gates** for authorization (`$this->authorize('update', $order)` / `can` middleware).
- Use **API Resources** to shape JSON responses. Never return models with hidden fields leaked (use `$hidden` as a safety net, not the plan).
- Use Actions or Services for business logic, Jobs for slow work (queues), and Events/Listeners for decoupled side effects (used sparingly).
- Read config via `config()` with values from `.env` **only inside config files**. Never call `env()` outside `config/` (it breaks when config is cached).

## Eloquent rules
- Prevent N+1 queries with `with()`/`load()`. Enable `Model::preventLazyLoading()` in non-production.
- Mass assignment: define `$fillable` (or guarded) deliberately. Never use `Model::create($request->all())`. Use `$request->validated()`.
- Use `DB::transaction()` for multi-step writes, and `lockForUpdate()` for balance and stock updates.
- Use `chunk()`/`lazy()`/`cursor()` for large datasets, not `all()`.
- Raw queries: `DB::select('... where id = ?', [$id])`, and `whereRaw` only with bindings.
- Migrations for every schema change, with foreign keys, indexes and `down()` methods. Never edit migrations that have run in production.
- Use casts for dates, enums (`AsEnum`/enum casts), JSON and encrypted attributes.

## Security
- CSRF middleware on web routes. Use `{{ }}` escaping in Blade, and `{!! !!}` only for trusted, sanitized HTML.
- Authentication: Sanctum or Passport, or the starter kits (Breeze/Jetstream/Fortify). Don't build custom auth. Rate limit login and API routes (`RateLimiter`).
- File uploads: `$request->file()->store()` with validation rules (`mimes`, `max`).
- Payments (Paystack, Flutterwave, Stripe): verify webhook signatures, make handlers idempotent, and verify transactions server-side before fulfilling.

## Testing
- Use Pest or PHPUnit feature tests with `RefreshDatabase`, model factories, `actingAs()`, and assertions on status, JSON structure and database state (`assertDatabaseHas`). Use HTTP fakes (`Http::fake()`), `Queue::fake()` and `Mail::fake()`.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Validation in controllers with `$request->input` | Form Requests + `validated()` |
| `Model::create($request->all())` | `create($request->validated())` + `$fillable` |
| `env('KEY')` in app code | `config('service.key')` |
| Lazy-loading relations in loops | `with()` eager loading |
| Returning models directly | API Resources |
| Long work inside requests | Queued Jobs |
| Role checks with `if ($user->role == 'admin')` everywhere | Policies/Gates |
