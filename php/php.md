# PHP — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guide: [Laravel](laravel.md)

## 0. Before writing
- Check the PHP version (`composer.json` `require.php`). Enums need 8.1+, readonly properties 8.1+, readonly classes 8.2+, and typed class constants 8.3+. Check for a framework (Laravel, Symfony, WordPress) and tooling (PHP-CS-Fixer/Pint, PHPStan/Psalm level, PHPUnit/Pest).

## Idioms (PSR-12 / PER, modern PHP)
- Use `declare(strict_types=1);` in new files where the project does. Use **types on everything**: parameter, return and property types, union and nullable types. Don't leave mixed arrays as the API. Use DTO classes or value objects.
- Use constructor property promotion, `readonly` properties for immutable data, **enums** instead of string constants, `match` instead of long `switch` chains, named arguments for clarity, and the nullsafe `?->` operator.
- Use PSR-4 autoloading via Composer. One class per file, namespaces matching folders.
- Use `===` comparisons. Avoid loose comparison bugs (`"abc" == 0` behaviour changed in PHP 8 but stay strict anyway).
- Throw exceptions with specific classes and don't suppress errors with `@`. Use a PSR-3 logger.
- Dates: `DateTimeImmutable` with explicit time zones (or Carbon in Laravel). Money: integer minor units or `brick/money`, never floats.

## Security
- SQL: PDO prepared statements or the ORM/Query Builder with bindings. Never interpolate `$_GET`/`$_POST`.
- Output: escape with `htmlspecialchars($s, ENT_QUOTES, 'UTF-8')`, or rely on the template engine's auto-escaping (Blade `{{ }}`, Twig). Avoid raw output (`{!! !!}`, `|raw`) with user data.
- Passwords: `password_hash()`/`password_verify()` (bcrypt/argon2), never `md5`/`sha1`.
- Randomness: `random_bytes`/`random_int`, not `rand`/`mt_rand` for security.
- Never `unserialize()` untrusted input (use JSON). Never pass `include`/`require` paths from input. Don't use `eval`.
- File uploads: validate MIME type by content and size, store outside the web root, and randomize names.
- CSRF tokens on forms, and secure session cookie flags.

## Testing
- Use PHPUnit or Pest. Run PHPStan/Psalm at the project's level, and don't lower it to pass.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Untyped functions returning arrays of anything | Typed signatures + DTOs |
| String constants for states | Enums |
| `mysqli_query("... $id")` | Prepared statements |
| `md5($password)` | `password_hash` |
| `@` error suppression | Proper error handling |
| `echo $userInput` | Escape / template auto-escape |

## Quality gate
```bash
composer validate && vendor/bin/pint --test && vendor/bin/phpstan analyse && vendor/bin/pest   # or phpunit
```
