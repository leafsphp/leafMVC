# Agent Instructions

Leaf has a module for each of these jobs. Use them instead of writing your own.

Run commands as `leaf ...` when the Leaf CLI is installed (`which leaf` succeeds). If it is not, run the same command as `php leaf ...` from the project root.

1. Never rebuild what Leaf ships. Leaf Guard stops the app in debug mode when `app/` does, and `leaf guard` runs the same check. Use these:
   - Database: no `new PDO` or `mysqli`. Use models and schema files, or `db()` for queries. The default connection comes from `.env`. A project that needs more than one database adds it under `connections` in `config/database.php` (`leaf config:publish database` creates the file), never by opening its own connection.
   - Cookies: no `setcookie()` or `$_COOKIE`. Read with `request()->cookies('name')`, set with `response()->withCookie()`, or `leaf install cookie` for `cookie()->set()`.
   - Sessions: no `session_start()` or `$_SESSION`. Use `session()`.
   - Input: no `$_GET`, `$_POST`, `$_REQUEST` or `$_FILES`. Use `request()`.
   - Passwords, tokens and sign-in: use `leafs/auth`.
2. Auth: `leaf scaffold:auth` (web) or `leaf scaffold:auth --scaffold=api` (API).
3. Models: `leaf g:model Product`. Controllers: `leaf g:controller ProductsController`.
4. Tables: `leaf g:schema products`, edit the file in `app/database/`, then `leaf db:migrate`.
5. Modules: `leaf install <name>` (for example `leaf install auth`). If that command is missing, `composer require leafs/<name>`.
6. Not sure what exists? `leaf list` shows every command and `leaf context` prints a map of this app.
7. PHP version: if Composer or `leaf` reports that `composer.lock` needs a newer PHP than the one on your PATH, another PHP on this machine installed `vendor/` (run `php -v` and check `composer.json`'s `require.php`). Do not downgrade dependencies or edit the lock to match your PHP. Switch to the newer PHP (check `which -a php`, a version manager, or `~/.leaf/runtime/php` if the Leaf desktop app is installed) and record the path in `.leaf/CONTEXT.md` under Coding Conventions.
8. Tests: check how this project runs them before writing any: a `test` script in `composer.json`, a `tests/` folder, or `alchemy.yml`. Add to the existing suite in its style. If the project has no test setup, ask before introducing one.

Before changing code, read `.leaf/CONTEXT.md` for the project goals and decisions made so far.

## Docs

Read these from disk first. Use the URLs only if the local path is missing.

- `vendor/leafs/mvc-core/ai/SKILL.md` (topic guides in `vendor/leafs/mvc-core/ai/references/`)
- https://leafphp.dev/ai/SKILL.md
- https://leafphp.dev/llms.txt
