# Changelog

All notable changes to `laravel-pwa` will be documented in this file.

## 3.1.1 - 2026-12-28

- Setting `PWA_UPDATE_INTERVAL` in `.env` no longer breaks pages that use `@pwaSw`. `null` in the config now turns the update checks off, as documented.

**Upgrading:** run `composer update foxws/laravel-pwa`. A published `config/pwa.php` doesn't need changes.

### What's Changed

* Read PWA_UPDATE_INTERVAL from the env file as a number by @francoism90 in https://github.com/foxws/laravel-pwa/pull/31

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/3.1.0...3.1.1

## 3.1.0 - 2026-12-24

- The service worker now keeps at most 500 files in its cache and removes the oldest first. Change the limit with `pwa.max_cache_entries` or `PWA_MAX_CACHE_ENTRIES`; `0` turns it off.

**Upgrading:** run `php artisan pwa:generate` to get the new service worker.

### What's Changed

* Harden the workflows and merge dependency updates by hand by @francoism90 in https://github.com/foxws/laravel-pwa/pull/26
* Limit the size of the service worker cache by @francoism90 in https://github.com/foxws/laravel-pwa/pull/30
* build(deps): bump shivammathur/setup-php from 2.40.0 to 2.41.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/29
* build(deps): bump stefanzweifel/git-auto-commit-action from 7.2.1 to 7.3.1 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/28
* build(deps): bump stefanzweifel/changelog-updater-action from 1.13.3 to 1.13.4 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/27

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/3.0.0...3.1.0

## 3.0.0 - 2026-11-19

This release requires PHP 8.5 or newer and Laravel 13. PHP 8.4 and Laravel 12 are no longer supported, and PHP 8.6 is now tested in CI. Stay on the previous major version if you still run PHP 8.4 or Laravel 12.

### What's Changed

* Drop PHP 8.4 and add PHP 8.6 by @francoism90 in https://github.com/foxws/laravel-pwa/pull/25

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.7.1...3.0.0

## 2.7.1 - 2026-11-12

### What's Changed

* Read PWA_IGNORE_PATHS as a comma-separated list and encode the paths as JavaScript strings by @francoism90 in https://github.com/foxws/laravel-pwa/pull/24

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.7.0...2.7.1

## 2.7.0 - 2026-11-12

### What's Changed

* Fix service worker bugs and disable the PWA by default in local by @francoism90 in https://github.com/foxws/laravel-pwa/pull/23

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.6.0...2.7.0

## 2.6.0 - 2026-10-14

### What's Changed

* Add Laravel Boost skill and tip by @francoism90 in https://github.com/foxws/laravel-pwa/pull/22

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.5.3...2.6.0

## 2.5.3 - 2026-10-02

### What's Changed

* docs: add the foxws.nl homepage group, a hero lead and a clearer introduction by @francoism90 in https://github.com/foxws/laravel-pwa/pull/20
* Raise PHPStan to level 8, and fail on manifest JSON errors by @francoism90 in https://github.com/foxws/laravel-pwa/pull/21

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.5.2...2.5.3

## 2.5.2 - 2026-09-16

### What's Changed

* build(deps): bump react from 19.2.8 to 19.3.0 in /website by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/18
* docs: switch front matter to laravel-docs format, simplify prose by @francoism90 in https://github.com/foxws/laravel-pwa/pull/19

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.5.1...2.5.2

## 2.5.1 - 2026-09-07

### What's Changed

* Add Docusaurus documentation site by @francoism90 in https://github.com/foxws/laravel-pwa/pull/11
* build(deps): bump actions/checkout from 4 to 7 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/16
* build(deps): bump actions/upload-pages-artifact from 3 to 5 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/15
* build(deps): bump actions/setup-node from 4 to 7 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/14
* build(deps): bump pnpm/action-setup from 4 to 6 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/13
* build(deps): bump actions/deploy-pages from 4 to 5 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/12
* Fix/livewire navigate sw bypass by @francoism90 in https://github.com/foxws/laravel-pwa/pull/17

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.5.0...2.5.1

## 2.5.0 - 2026-08-07

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.4.0...2.5.0

## 2.4.0 - 2026-08-03

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.3.0...2.4.0

## 2.3.0 - 2026-07-27

### What's Changed

* Refactor to use Pwa facade methods for better encapsulation by @francoism90 in https://github.com/foxws/laravel-pwa/pull/10

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.2.0...2.3.0

## 2.2.0 - 2026-07-06

### What's Changed

* build(deps): bump dependabot/fetch-metadata from 3.0.0 to 3.1.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/7
* Add update interval by @francoism90 in https://github.com/foxws/laravel-pwa/pull/9
* build(deps): bump actions/checkout from 6 to 7 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/8

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.1.0...2.2.0

## 2.1.0 - 2026-04-09

### What's Changed

* feat: add enabled option to disable PWA and unregister service worker by @francoism90 in https://github.com/foxws/laravel-pwa/pull/6
* build(deps): bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/5

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/2.0.0...2.1.0

## 2.0.0 - 2026-03-18

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.9.0...2.0.0

## 1.9.0 - 2026-03-17

### What's Changed

* build(deps): bump ramsey/composer-install from 3 to 4 by @dependabot\[bot\] in https://github.com/foxws/laravel-pwa/pull/4

### New Contributors

* @dependabot\[bot\] made their first contribution in https://github.com/foxws/laravel-pwa/pull/4

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.8...1.9.0

## 1.0.8 - 2026-03-07

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.7...1.0.8

## 1.0.7 - 2026-03-04

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.6...1.0.7

## 1.0.6 - 2026-03-04

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.5...1.0.6

## 1.0.5 - 2026-03-04

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.4...1.0.5

## 1.0.4 - 2026-03-04

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.3...1.0.4

## 1.0.3 - 2026-03-03

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.2...1.0.3

## 1.0.2 - 2026-03-03

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.1...1.0.2

## 1.0.1 - 2026-03-03

### What's Changed

* feat: cache key by @francoism90 in https://github.com/foxws/laravel-pwa/pull/3

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/1.0.0...1.0.1

## 1.0.0 - 2026-03-03

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/0.0.3...1.0.0

## 0.0.3 - 2026-03-03

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/0.0.2...0.0.3

## 0.0.2 - 2026-03-03

### What's Changed

* feat: add support for configurable PWA icons by @francoism90 in https://github.com/foxws/laravel-pwa/pull/2

**Full Changelog**: https://github.com/foxws/laravel-pwa/compare/0.0.1...0.0.2

## 0.0.1 - 2026-03-03

### What's Changed

* feat: prepare release by @francoism90 in https://github.com/foxws/laravel-pwa/pull/1

### New Contributors

* @francoism90 made their first contribution in https://github.com/foxws/laravel-pwa/pull/1

**Full Changelog**: https://github.com/foxws/laravel-pwa/commits/0.0.1
