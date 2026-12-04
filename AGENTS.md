# Agent Instructions

Leaf has a module for each of these jobs. Use them instead of writing your own.

Run commands as `leaf ...` when the Leaf CLI is installed (`which leaf` succeeds). If it is not, run the same command as `php leaf ...` from the project root.

1. Never write raw PDO or your own password/token/session code. Use Leaf models, schema files and `leafs/auth`.
2. Auth: `leaf scaffold:auth` (web) or `leaf scaffold:auth --scaffold=api` (API).
3. Models: `leaf g:model Product`. Controllers: `leaf g:controller ProductsController`.
4. Tables: `leaf g:schema products`, edit the file in `app/database/`, then `leaf db:migrate`.
5. Modules: `leaf install <name>` (for example `leaf install auth`). If that command is missing, `composer require leafs/<name>`.
6. Not sure what exists? `leaf list` shows every command and `leaf context` prints a map of this app.

Before changing code, read `.leaf/CONTEXT.md` for the project goals and decisions made so far.

## Docs

Read these from disk first. Use the URLs only if the local path is missing.

- `vendor/leafs/mvc-core/ai/SKILL.md` (topic guides in `vendor/leafs/mvc-core/ai/references/`)
- https://leafphp.dev/ai/SKILL.md
- https://leafphp.dev/llms.txt
