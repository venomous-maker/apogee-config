# Changelog

Every release of apogee-config, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods and `Format.isLong`.

### Added

- `Env.require("APP_KEY", "DB_URL")` and `Config.require("app.key", "app.url")`: the names
  written out, beside the forms that take an array.

### Fixed

- A `"${NAME}"` placeholder whose value is a whole number past 32 bits (a phone number, a
  timestamp in milliseconds) is a `long`; it became a `double`. A value of `0.50` or `.5` is
  a number; it stayed text.

## 0.2.1 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- README: code examples are coloured on GitHub.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Configuration for [Apogee](https://github.com/venomous-maker) applications: the environment and `.env` files (`Env`), and the application's settings as one tree read by dotted path (`Config`), loaded from JSON files or set in code, with typed sections filled by reflection.
