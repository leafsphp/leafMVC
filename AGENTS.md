# Agent Instructions

Leaf has a module for each of these jobs. Use them instead of writing your own. Run every command as `php leaf ...` from the project root (a global `leaf` is optional, use it only if `which leaf` succeeds).

1. Never write raw PDO or your own password/token/session code. Use Leaf models, schema files and `leafs/auth`.
2. Auth: `php leaf scaffold:auth` (web) or `php leaf scaffold:auth --scaffold=api` (API).
3. Models: `php leaf g:model Product`. Controllers: `php leaf g:controller ProductsController`.
4. Tables: `php leaf g:schema products`, edit the file in `app/database/`, then `php leaf db:migrate`.
5. Modules: `php leaf install <name>` (for example `php leaf install auth`). If that command is missing, `composer require leafs/<name>`.
6. Not sure what exists? `php leaf list` shows every command and `php leaf context` prints a map of this app.

Before changing code, read `.leaf/CONTEXT.md` for the project goals and decisions made so far.

## Docs

Read these from disk first. Use the URLs only if the local path is missing.

- `vendor/leafs/mvc-core/ai/SKILL.md` (topic guides in `vendor/leafs/mvc-core/ai/references/`)
- https://leafphp.dev/ai/SKILL.md
- https://leafphp.dev/llms.txt
