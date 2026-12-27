# Development workflow

## Toolchain
- PHP 8.4 CLI with Laravel-required extensions.
- Composer 2.
- Node.js 22+ and npm.
- Docker Desktop with Docker Compose.
- Git.
- PostgreSQL and Redis through Docker Compose.

Use the same PHP version in local development and CI. Laravel 13 requires PHP 8.3 or higher; PHP 8.4 is the project baseline. Do not use an older XAMPP PHP binary as the project runtime.

## Bootstrap application
This repository records the architecture before generating framework internals. Generate the Laravel app from the official Laravel 13 React starter kit rather than hand-copying framework files.

1. Install PHP 8.4, Composer, Node 22, Docker Desktop, and the Laravel installer.
2. Create the Laravel 13 application in a temporary sibling directory using the official Laravel installer.
3. Select the React starter kit, TypeScript, PostgreSQL, and Pest. Do not enable teams for the first-party single-seller release.
4. Copy generated application files into this repository while preserving the existing .git directory and docs directory.
5. Add the released Filament 5 PHP Panel Builder with Composer and install the admin panel. Use classic PHP/Livewire Panel Builder, not the experimental Inertia implementation.
6. Configure PostgreSQL and Redis through local environment variables. Keep .env local and untracked.
7. Move business code into the module boundaries described in architecture/modules.md as features are implemented.
8. Commit composer.lock and package-lock.json so dependency versions are reproducible.

Official Laravel starter guide: https://laravel.com/php/docs/13.x/starter-kits
Official Filament 5 install guide: https://filamentphp.com/docs/5.x/introduction/installation

## Local sync
The main branch is the repository source of truth. Before starting a local session:

    git pull --ff-only origin main

Do not force-push or rewrite shared history. Use focused conventional commits: feat, fix, refactor, test, docs, chore, security.

## Quality gates
Every feature must pass relevant unit/feature tests, Laravel Pint, static analysis (PHPStan/Larastan after baseline), frontend lint and type checking, production asset build, and authorization tests. Review migration rollback safety. Do not claim completion until checks have actually run. Never commit secrets, env files, customer data, private binaries, or local database files.
