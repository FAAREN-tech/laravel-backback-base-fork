# Repository Guidelines

This repository contains the Backpack Base package that bootstraps admin authentication, UI assets, and service bindings for Laravel apps. Use these guidelines to keep contributions consistent.

## Project Structure & Module Organization

Core service wiring lives in `src/BaseServiceProvider.php`, while application scaffolding follows Laravel conventions inside `src/app` (controllers, middleware, notifications). Package configuration sits under `src/config`, reusable helpers in `src/helpers.php`, and publishable assets—Blade views, languages, and error pages—under `src/resources`. Admin routes are split between `src/routes/backpack/base.php` (core) and `custom.php` (extension points). Tests target the same PSR-4 namespace from `tests`, and `phpunit.xml` already points to the correct bootstrap.

## Build, Test, and Development Commands

Run `composer install` once to pull PHP dependencies. Execute `composer test` (alias for `vendor/bin/phpunit`) for the unit suite defined in `tests`. Lint before pushing with `vendor/bin/phpcs --standard=PSR2 src tests`. If you need to preview the published assets, point a demo Laravel app at this package and run `php artisan serve` there; the package itself has no standalone server.

## Coding Style & Naming Conventions

Follow PSR-2/PSR-12 formatting: four-space indentation, braces on the next line for classes and methods, and one class per file. Namespaces mirror directory structure (`Backpack\Base\...`). Controllers, middleware, and notifications should be suffixed accordingly (e.g., `AdminMiddleware`). Translation keys use dot notation under `src/resources/lang`. Keep helper names descriptive yet concise, and prefer Guard clauses over deeply nested conditionals.

## Testing Guidelines

Add or update PHPUnit cases under `tests`, mirroring the namespace of the class under test. Name methods with the `test*` prefix or use `@test` annotations. Run `composer test -- --filter ClassName` for focused checks and consider `vendor/bin/phpunit --coverage-text` to validate branch coverage when touching authentication logic. Avoid relying on the network; mock services inside the test case.

## Commit & Pull Request Guidelines

History favors short, imperative commit subjects (`fix install after generator update`, `add japanese translations`). Keep bodies for context, referencing issues via `Fixes #123`. Each PR should summarize behavior changes, list testing evidence (`composer test` output), and include screenshots when updating views in `src/resources`. Ensure config or translation additions mention publish steps so reviewers can verify downstream effects.

## Security & Configuration Tips

Never commit `.env` data or generated artifacts from host Laravel apps. When editing `src/config/backpack/base.php`, document new keys in the README and mark them as publishable so consuming apps can override them. Validate any new middleware or guards against `Backpack\Base\BaseServiceProvider` to ensure credentials are never logged or echoed.
