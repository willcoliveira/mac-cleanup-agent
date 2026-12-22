# Changelog

## [Unreleased]

### Changed

- Requirements now say macOS 15 or later, the oldest release CI can test since GitHub
  retired its macOS 14 runners; macOS 14 should still work but is no longer tested.
- The macOS-only check moved from the `"os"` field in package.json to the CLI, which now
  exits with an error on any other system. The field also stopped npm, and so Dependabot,
  from installing the project's dependencies on Linux.

## [1.0.0] - 2026-10-18

First release.

### Added

- CLI: `doctor`, `scan`, `report`, `approvals`, `clean`, `empty`, `results`, `audit`,
  `organize`, `security`, `inspect`, `propose`, `unlock`, `rules`, `cost`, `runs`.
- 39 built-in rules for developers, QA engineers, PMs and creators, plus user rules and
  overrides in `~/.config/mac-cleanup-agent/rules.yaml`.
- Trash-first cleanup through NSFileManager with per-item identity checks, and an
  `empty` that deletes only the run's own Trash entries.
- Reports: terminal, Markdown, self-contained HTML, JSON summary, and a redacted
  shareable artifact.
- Claude Code plugin: `/mac-cleanup-agent:cleanup` (quick and deep modes), `:scan`,
  `:organize`, `:security`; four tiered sub-agents; PreToolUse guards.
- Docs site on GitHub Pages.

### Security

- Protected data, root refusal, Full Disk Access gate, approvals pinned to the scan
  hash, human-only gates for `empty` and `unlock`, hook guards verified under
  `bypassPermissions` and inside sub-agents.
