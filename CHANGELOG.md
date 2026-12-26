# Changelog

## [Unreleased]

## [0.2.1] - 2026-12-26

### 中文
修正引用、命名、补录与中断恢复规则。从0.2.0升级无需遍历或重写历史。

### English
Clarify links, naming, backfills and recovery. No scan or history rewrite from 0.2.0.

## [0.2.0] - 2026-12-26

### 中文
区分检查、记录和整合进度，新增领域与事务模板。旧分隔符迁移涉及L1～L4及管理文件，须先获授权并备份。按目录和别名唯一匹配旧分类链，正式名空白改下划线，保留原称。同步路径、时间轴标题及引用，层间改用双冒号。歧义项保留待办，禁止全局替换短横线。合并管理字段，核对引用、条数和配置后更新版本并登记结果。

### English
Separate checks, entries and consolidation. Add domain and topic templates. Migrating legacy separators requires approval and backup before scanning L1–L4 and management files. Match catalog names and aliases uniquely. Preserve old names as aliases, replace name whitespace with underscores and use :: between timeline levels. Update paths and links together. Defer ambiguous edits. Never replace hyphens globally. Merge settings, verify links and counts, then update the version and log results.

## [0.1.0] - 2026-12-25

### Added

- Four Markdown layers for an overview, domains, topics and per-assistant timelines.
- Configurable recording, localized setup templates and optional scheduling with explicit consent.
- Incremental consolidation with dated references, source coverage and verification status. Repeating a run without changes leaves memory files untouched.

### Upgrade notes

New libraries record the installed VERSION in CONFIG.md. For an unversioned library, compare the existing framework and local customizations before upgrading. Preserve private entries, settings, categories and sync progress. Add framework_version only after the upgrade passes validation. No history rebuild is required.
