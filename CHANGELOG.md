# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 2.1.0 - 2026-12-25

### Features

- Support PHP 8.6, and need PHP 8.2 or later, since 8.1 gets no more security fixes ([`b0d42f3`](https://github.com/internetdata/sdk-php-geocoder/commit/b0d42f3acac3ae5eda1ded2d8e8d288cf746d78d))

## 2.0.0 - 2026-11-29

### Breaking changes

- A capped answer throws QuotaExceeded ([`2b52ac8`](https://github.com/internetdata/sdk-php-geocoder/commit/2b52ac83ded7c32a3a62d994456ebef39c0bf779))

### Fixes

- README: a free key's first lookups each day, and a capped lookup's exception ([`f81ba36`](https://github.com/internetdata/sdk-php-geocoder/commit/f81ba361ce05e5da4872767d5e1a3387f9860e46))

## 1.0.1 - 2026-11-24

### Fixes

- README: set it up in Laravel through Geocoder for Laravel ([`58d5281`](https://github.com/internetdata/sdk-php-geocoder/commit/58d52810ec8121b79b20e41c26b9c2d167a8d2e3))

## 1.0.0 - 2026-11-23

### Features

- InternetData provider for Geocoder PHP ([`f70728b`](https://github.com/internetdata/sdk-php-geocoder/commit/f70728b68caf8c63cd5e63d39fdd82f4ae2fc731))
- Require no HTTP client: the provider takes yours ([`3fc3195`](https://github.com/internetdata/sdk-php-geocoder/commit/3fc3195409bd11a4d080e4ce6d722437834b4c95))
