# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

* * *

## [Unreleased]

### Added

- Documented that MatchBox runs this driver natively, with the same settings and defaults, in a new `MatchBox` readme section.

### 🐛 Fixed

- The default port was `5430`, a typo. PostgreSQL listens on `5432`, so a datasource with no `port` could not connect.

## [1.2.0] - 2025-11-26

### Added

- Updated all GitHub workflows to use latest actions and setup versions.
- Bump org.postgresql:postgresql from 42.7.7 to 42.7.8
- Updated docs

## [1.1.0] - 2025-06-24

### Updated

- Bumps org.postgresql:postgresql from 42.7.3 to 42.7.7.

## [1.0.0] - 2024-06-13

- First iteration of this module

[unreleased]: https://github.com/ortus-boxlang/bx-postgresql/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/ortus-boxlang/bx-postgresql/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ortus-boxlang/bx-postgresql/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/ortus-boxlang/bx-postgresql/compare/03e1e2f61b5cf74eabab228802d8f214835b5ca1...v1.0.0
