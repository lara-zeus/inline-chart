# Changelog

All notable changes to `Inline Chart` will be documented in this file

## 3.1.1 - 2026-12-09

### What's Changed

* Bump stefanzweifel/changelog-updater-action from 1.12.0 to 1.13.3 by @dependabot[bot] in https://github.com/lara-zeus/inline-chart/pull/44

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/3.1.0...3.1.1

## 3.0.0 - 2026-03-10

### What's Changed

* support filament 5

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/2.0.4...3.0.0

## 2.0.4 - 2025-10-17

### What's Changed

* Bump actions/checkout from 4 to 5 by @dependabot[bot] in https://github.com/lara-zeus/inline-chart/pull/25
* Bump stefanzweifel/git-auto-commit-action from 6 to 7 by @dependabot[bot] in https://github.com/lara-zeus/inline-chart/pull/24

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/2.0.3...2.0.4

## 2.0.3 - 2025-10-17

### What's Changed

* Fix styles by @atmonshi in https://github.com/lara-zeus/inline-chart/pull/23

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/2.0.1...2.0.3

## 2.0.1 - 2025-07-31

### What's Changed

* Bump dependabot/fetch-metadata from 2.3.0 to 2.4.0 by @dependabot[bot] in https://github.com/lara-zeus/inline-chart/pull/14
* Bump aglipanci/laravel-pint-action from 2.5 to 2.6 by @dependabot[bot] in https://github.com/lara-zeus/inline-chart/pull/18
* Update InlineChartWidget.php by @broqit in https://github.com/lara-zeus/inline-chart/pull/19
* Bump stefanzweifel/git-auto-commit-action from 5 to 6 by @dependabot[bot] in https://github.com/lara-zeus/inline-chart/pull/17

### New Contributors

* @broqit made their first contribution in https://github.com/lara-zeus/inline-chart/pull/19

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/2.0.0...2.0.1

## 1.1.2 - 2025-03-03

### What's Changed

* Bump dependabot/fetch-metadata from 2.2.0 to 2.3.0 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/9
* Bump aglipanci/laravel-pint-action from 2.4 to 2.5 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/10
* Update inline-chart.blade.php by @atmonshi in https://github.com/lara-zeus/inline-chart/pull/11

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/1.1.1...1.1.2

## 1.1.1 - 2024-09-19

### What's Changed

* Bump ramsey/composer-install from 2 to 3 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/4
* Bump dependabot/fetch-metadata from 1.6.0 to 2.0.0 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/5
* Bump aglipanci/laravel-pint-action from 2.3.1 to 2.4 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/6
* Bump dependabot/fetch-metadata from 2.0.0 to 2.1.0 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/7
* Bump dependabot/fetch-metadata from 2.1.0 to 2.2.0 by @dependabot in https://github.com/lara-zeus/inline-chart/pull/8

### New Contributors

* @dependabot made their first contribution in https://github.com/lara-zeus/inline-chart/pull/4

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/1.1.0...1.1.1

## 1.1.0 - 2024-02-07

### What's Changed

* fix chart width and height by @atmonshi in https://github.com/lara-zeus/inline-chart/pull/3

changing the maxWidth and maxHeight:

the usage will be:

```php
\LaraZeus\InlineChart\Tables\Columns\InlineChart::make('last activities')
    ->chart(MiniChart::class)
    ->maxWidth(350)// int, default 200
    ->maxHeight(90)// int, default 50
    ->description('description')
    ->toggleable(),








```
**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/1.0.2...1.1.0

## 1.0.2 - 2024-02-06

### What's Changed

* fix firefox bug by @atmonshi in https://github.com/lara-zeus/inline-chart/pull/2

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/1.0.1...1.0.2

## 1.0.1 - 2024-01-31

### What's Changed

* fix reactive column and UI by @atmonshi in https://github.com/lara-zeus/inline-chart/pull/1

### New Contributors

* @atmonshi made their first contribution in https://github.com/lara-zeus/inline-chart/pull/1

**Full Changelog**: https://github.com/lara-zeus/inline-chart/compare/1.0.0...1.0.1

## 1.0.0 - 2024-01-19

### What's Changed

- initial release
