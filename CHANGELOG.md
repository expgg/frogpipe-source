# Changelog

All notable changes to FrogPipe are documented here.

## v2.5.0 — Production Engine

### Added
- Executive Summary cover tab with 0–100 SEO health score and grade
- Competitors Analysis matrix with Moz DA/PA/Spam Score benchmarking
- Batch / lead-gen mode (`--file`) with consolidated results table
- `--sync-folder` mode: rebuild Excel + Google Sheets from an existing audit folder without re-crawling
- Public view link sharing for generated Google Sheets
- Pre-flight recon and disk-space guard with orphaned crawl-cache sweep
- Color Circle Theory design system across Excel and Sheets reports
- Cyberpunk Rich terminal UI with live crawl telemetry and KPI cards

### Fixed
- Excel `IllegalCharacterError` sanitization for crawl data
- Comma-formatted SpiderProgress URL parsing
- Memory caps and edge cases from the full codebase audit
- Flyweight style cache, 120s sync timeout, and `atexit` cleanup for enterprise stability
