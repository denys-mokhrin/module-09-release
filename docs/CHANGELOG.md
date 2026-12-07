# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-07

### Added

- Filter notes by tag
- Search notes by words in their title or body, ignoring case
- Export a whole notebook as a JSON string without writing a file

### Fixed

- Tags on a note no longer repeat
- Opening a notes file that does not exist yet now gives an empty notebook instead of failing

## [0.1.0] - 2026-01-15

### Added

- Initial release of the `notes` library
- In-memory notebook with add / get / list / remove / find
- JSON persistence via `storage.save` and `storage.load`
