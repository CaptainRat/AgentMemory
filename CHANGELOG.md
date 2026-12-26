# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-26

- Separate coverage, last entry and consolidation. Add domain and topic templates, assistant onboarding and recovery rules.
- 迁移前备份。依目录与别名唯一匹配旧分类链，正式名空白改下划线，保留原称。同步路径、L4二级标题及引用，层间用双冒号。歧义或无权修改时保留原文，登记待办。禁止全局替换短横线。
- Back up first. Map old headings through the catalog, retain aliases and replace spaces in formal names with underscores. Use `::` between levels in timeline headings only. Update affected paths and links together. Defer ambiguous or unauthorized edits. Never replace hyphens globally.
- 合并配置、目录、总览和日志字段，未核实进度留空。Merge template fields without resetting private data. Leave unknown checkpoints unset. Verify links, counts and settings before changing framework_version.

## [0.1.0] - 2026-12-25

### Added

- Four Markdown layers for an overview, domains, topics and per-assistant timelines.
- Configurable recording, localized setup templates and optional scheduling with explicit consent.
- Incremental consolidation with dated references, source coverage and verification status. Repeating a run without changes leaves memory files untouched.

### Upgrade notes

New libraries record the installed VERSION in CONFIG.md. For an unversioned library, compare the existing framework and local customizations before upgrading. Preserve private entries, settings, categories and sync progress. Add framework_version only after the upgrade passes validation. No history rebuild is required.
