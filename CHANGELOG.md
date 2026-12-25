# Changelog

## [Unreleased]

## [0.1.0] - 2026-12-25

### Added

- Four Markdown layers for an overview, domains, topics and per-assistant timelines.
- Configurable recording, localized setup templates and optional scheduling with explicit consent.
- Incremental consolidation with dated references, source coverage and verification status. Repeating a run without changes leaves memory files untouched.

### Upgrade notes

New libraries record the installed VERSION in CONFIG.md. For an unversioned library, compare the existing framework and local customizations before upgrading. Preserve private entries, settings, categories and sync progress. Add framework_version only after the upgrade passes validation. No history rebuild is required.