# Changelog

## Unreleased

- Warn when accepting a proposal will replace an edit, and let reviewers restore the previous draft after reloading.

## 0.1.1 — 18 November 2026

- Fixed filtered queue advancement, skipped-page handling and overlapping navigation.
- Added fading, dismissible routine notices while keeping save/load failures visible.
- Repeated relevant audit badges inside original heading and search previews.
- Updated recreation instructions and added portable browser-logic regression tests.

## 0.1.0 — 27 October 2026

First portable public version of Lakeside Digital's visual SEO copy review workflow.

- Reuses the refined branded before/after layout, nearby editors, explicit decisions, all-page navigation and scroll-preserving rendering.
- Prepared XLSX/CSV input, configurable branding and fictional sample data.
- Local atomic saves, revision checks, backup/restore and reviewed CSV export.
- Standard-library Python server; no AI services or runtime dependencies.
- Public setup and recreation briefs.

The client-specific source-workbook exporter is not bundled. This version exports a separate reviewed CSV and preserves exact draft strings in JSON backups.
