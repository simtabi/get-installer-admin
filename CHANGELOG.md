# Changelog

All notable changes to this project will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Laravel 12 bootstrap landed** (`edfc845`, `059a60d`):
  `composer create-project laravel/laravel . "^12"` ran; the
  framework skeleton, PHPUnit, Vite, and Tailwind asset pipeline
  are committed. `composer.json` carries Simtabi metadata
  (`name`, `authors`, `support`). `config.platform.php = "8.2.0"`
  pins lockfile resolution so the maintainer's PHP 8.5 local and
  CI's PHP 8.3 / 8.4 runners generate compatible lockfiles.
  `package-lock.json` committed so `npm ci` works in CI.
- Initial repo scaffolding: README + LICENSE + CHANGELOG +
  CONTRIBUTING + SECURITY + CODE_OF_CONDUCT + `.editorconfig` +
  `.gitignore` (Laravel-aware) per Simtabi conventions.
- `.github/workflows/ci.yml` matrix for PHP 8.3 + 8.4 on Linux +
  macOS, with Node 22 for asset builds. Bootstrap precheck makes
  CI a no-op when `composer.json` / `package.json` are absent.
- `.github/dependabot.yml` weekly on Monday 06:00 America/New_York
  for composer + npm + github-actions.
- `.github/ISSUE_TEMPLATE/{bug_report,feature_request,config}.yml`
  + `PULL_REQUEST_TEMPLATE.md`.
- `docs/architecture.md` (multi-tenant data model, OAuth flow,
  background workers, signed-URL handoff),
  `docs/api/v1.yaml` (OpenAPI 3.1 skeleton for `/tenants/me`,
  `/registries`, `/audit`), `docs/decisions.md` (ADR index).
- `INITIALIZE.md` documents the `composer create-project laravel/laravel`
  bootstrap + Passport + Inertia + React + tenancy steps in order.

### Changed

- **Commit `af7c35b` has the wrong subject.** It reads "Advance the action-gh-release pin to v3.0.5 (#60)", but it changes only `package.json` and `package-lock.json` (the grouped npm minor and patch updates); no workflow file is touched. The subject was taken from pull request #60's title when the squash merged. `main`'s history is not rewritten, so this entry is the correction.
- **Upgraded to Laravel 13** (`laravel/framework` v12.74.0 to v13.46.0). The
  PHP floor moves to `^8.3`, Laravel 13's own floor, and
  `config.platform.php` to `8.3.0`; the CI matrix already runs 8.3 and 8.4,
  so it is unchanged. The upgrade also clears 11 security advisories that
  `composer audit` reported against v12.74.0 (9 medium in
  `laravel/framework`, fixed in v12.77.0/v13.46.0 — X-Forwarded-Prefix URL
  injection, Vite asset-tag HTML injection, an `enforceSameOrigin()` open
  redirect, and six `distinct`-rule bypass and DoS advisories) and 2 low in
  `guzzlehttp/guzzle`, which moves to 8.7.0. `composer audit` now reports
  none. No application code needed changing: every breaking change in the
  13.x upgrade guide was checked against this tree and none applies —
  `PreventRequestForgery` (no `VerifyCsrfToken` reference), cache
  `serializable_classes`, `upsert()` with an empty `uniqueBy`, nested
  `withoutGlobalScope` (present only in a `TenantScope` docblock),
  `MustVerifyEmail` (commented out in `User`), `JobAttempted`, `QueueBusy`,
  manager `extend` callbacks, Bootstrap 3 pagination view names, and
  `Js::from`. The hyphenated `CACHE_PREFIX`, `REDIS_PREFIX` and
  `SESSION_COOKIE` defaults were already in this form, and
  `config/session.php` carries no `serialization` key, so the framework's
  own `'php'` fallback still governs and no session is invalidated.
  `phpunit/phpunit` stays on `^11.5.50`: framework 13.46.0 declares
  `^11.5.50 || ^12.5.8 || ^13.0.3`, so 11 is supported, and the upgrade
  guide's `^12.0` is the skeleton's preference rather than a requirement.

### Not yet

- Passport (OAuth) install — INITIALIZE.md step 2.
- Inertia + React + Tailwind asset pipeline — step 3.
- Multi-tenant data model + migrations — step 4.
- OpenAPI validator wired + controllers conforming to v1.yaml — step 5.
- Pest swap from PHPUnit — step 6.
- The first real `/api/v1/*` controller.

When Passport + the first migration land, that becomes the `[0.1.0]`
cut.

[Unreleased]: https://github.com/simtabi/get-installer-admin/commits/HEAD
