# Flask — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md) and [`python.md`](python.md).

## Structure
- Use the **application factory** pattern (`create_app(config)`) and **Blueprints** per feature. Avoid one giant `app.py` with module-level globals.
- Configure with config classes or environment variables (`app.config.from_prefixed_env()` or a settings object). Never hard-code `SECRET_KEY`.
- Initialize extensions (`db = SQLAlchemy()`, `migrate = Migrate()`, `login_manager`) unbound in `extensions.py`, then call `init_app(app)` in the factory.
- Keep business logic in service modules. Views parse the request, call a service and return a response.

## Rules
- Validate input with a schema library the project uses (marshmallow, Pydantic, WTForms). Don't trust `request.json[...]` directly: it can be `None`, or have missing or mistyped keys.
- Use `request.get_json(silent=False)` and handle a 400. Return consistent JSON errors via `@app.errorhandler`/`@bp.errorhandler`.
- Use Flask-SQLAlchemy/SQLAlchemy sessions correctly: one per request (Flask-SQLAlchemy handles teardown). Commit explicitly, and roll back on error.
- Use Flask-Migrate (Alembic) for schema changes. No `db.create_all()` in production.
- Auth: Flask-Login or a vetted JWT extension. Protect routes with decorators. Check resource ownership in the service.
- Enable CSRF (Flask-WTF `CSRFProtect`) for cookie-session form posts.
- Templates (Jinja2) auto-escape. Avoid `|safe` and `Markup()` on user input.
- Never run `app.run(debug=True)` in production. Use a WSGI server (gunicorn/uwsgi) behind a proxy.
- `g` and `current_app` are request/app-context bound. Don't stash per-request data in module globals (that's a thread-safety bug).

## Testing
- Use `app.test_client()` with a test config (a separate DB, `TESTING=True`). Use pytest fixtures for the app, client and DB.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Single-file app with globals | App factory + blueprints |
| `request.json["x"]` without validation | Schema validation, 400 on bad input |
| `db.create_all()` as the migration strategy | Flask-Migrate/Alembic |
| `debug=True` in prod / `SECRET_KEY = "dev"` | Environment-based config |
| Per-request state in module variables | `g`, or pass it explicitly |
