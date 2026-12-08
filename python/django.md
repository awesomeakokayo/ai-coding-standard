# Django (+ Django REST Framework) — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md) and [`python.md`](python.md).

## Before writing
- Check the Django version (and DRF version, if used). Look at `INSTALLED_APPS`, the settings split (`settings/base.py`, `dev.py`, `prod.py`), the custom user model (`AUTH_USER_MODEL`), and existing apps.
- Find out whether the project uses DRF, Django Ninja, or plain views and templates. Follow what is there.

## Structure and conventions
- Organise **apps by domain** (`orders`, `billing`, `accounts`), not by technical layer.
- Use "fat models / services, thin views". Put non-trivial business logic in model methods, managers/querysets, or a `services.py`/`selectors.py` module if the project uses that pattern. Never put it in templates or serializers' `to_representation` hacks.
- Always reference the user model through `get_user_model()` or `settings.AUTH_USER_MODEL`.
- Read settings from environment variables (for example `django-environ`). Never commit `SECRET_KEY`, and keep `DEBUG=False` in production.

## ORM rules
- Prevent **N+1 queries**: use `select_related` (FK/one-to-one) and `prefetch_related` (M2M/reverse FK). Check this in list views and serializers.
- Use `.only()`/`.values()` when you only need a few fields. Use `.exists()` rather than `len(qs) > 0`. Use `.count()` rather than `len(qs)` when you don't need the objects.
- Use `bulk_create`/`bulk_update` for batches. Use `F()` expressions for atomic increments. Use `transaction.atomic()` for multi-step writes.
- Use `select_for_update()` inside a transaction when you have a read-modify-write race (balances, stock).
- Avoid `raw()`/`extra()`. If you must use raw SQL, use parameters: `cursor.execute(sql, [param])`.
- Add database constraints (`UniqueConstraint`, `CheckConstraint`), indexes and `on_delete` deliberately.
- Every model change gets a migration. **Never edit an applied migration.** Data migrations use `RunPython` with the historical models (`apps.get_model`).

## Views, forms and DRF
- Use forms or serializers for all input validation. Don't read `request.POST[...]` raw into models.
- DRF: use `ModelSerializer` with an explicit `fields` list, **never `fields = "__all__"`** for writable endpoints. Set `read_only_fields` for server-controlled fields.
- DRF: set `permission_classes` on every view. Default to authenticated-only in settings. Scope `get_queryset()` to the requesting user or tenant to prevent IDOR.
- Set a pagination class globally with a maximum page size.
- Use class-based or function-based views consistently with the rest of the codebase.

## Security
- Keep CSRF protection on (don't use `@csrf_exempt` except for verified webhooks).
- Templates auto-escape. Avoid `|safe` and `mark_safe` on user content.
- Use Django's password hashers and auth system. Use `django-axes` or similar rate limiting on login if the project has it.
- Production settings: `SECURE_*` settings, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, and secure cookies.

## Async
- Use async views only when the whole call path is async-safe. ORM calls inside async views need the async ORM API (`aget`, `afilter` iteration) or `sync_to_async`.

## Testing
- Use `pytest-django` or Django `TestCase`. Use factories (`factory_boy`), not giant fixture JSON files.
- Use `assertNumQueries`/`django_assert_num_queries` to lock in query counts for list endpoints.
- Test permissions: anonymous, wrong user, correct user, and staff.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Serializer loops causing N+1 queries | `select_related`/`prefetch_related` in `get_queryset` |
| `fields = "__all__"` | Explicit field list |
| `User` imported directly from `django.contrib.auth.models` in a custom-user project | `get_user_model()` |
| Business logic in views or signals sprawl | Services/model methods. Use signals sparingly |
| Editing old migrations | A new migration |
| `Model.objects.all()` in an API without user scoping | Queryset filtered by `request.user`/tenant |
| Missing `transaction.atomic` on multi-step writes | Wrap them in a transaction |
