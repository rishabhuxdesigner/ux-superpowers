# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased] — 0.2.0

### Added
- `/ux-copy` command and `ux-copy` skill — reviews and rewrites microcopy (buttons, labels, errors, empty states, confirmations) in code, matches the product's existing voice, and edits i18n message files when present.
- `examples/messy-signup` — a deliberately messy page to try every command on.
- Issue templates for bug reports and skill requests / roadmap votes.
- This changelog.

## [0.1.0] — 2026-12-12

### Added
- `/polish` — fixes spacing, typography, color, alignment and interaction states without changing behavior.
- `/a11y` — WCAG 2.2 AA audit with severity, success-criterion references and code fixes.
- `/tokens` — extracts hard-coded values into a two-tier token system (DTCG JSON, CSS variables, SCSS, Tailwind) with optional migration.
- `/ux-review` — Nielsen heuristic review with severity-ranked findings, top 3 fixes and quick wins.
- Plugin marketplace manifest for one-line install.

[Unreleased]: https://github.com/rishabhuxdesigner/ux-superpowers/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/rishabhuxdesigner/ux-superpowers/releases/tag/v0.1.0
