# Changelog

All notable changes to Clover are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

<!--
How to use:
- While working, add each change under "Unreleased".
- When releasing: rename "Unreleased" to the version and date, bump
  `version:` in budget/pubspec.yaml, commit, then tag (git tag vX.Y.Z).
  The release workflow uses this section as the release notes.
-->

## [Unreleased]

## [0.1.1] - 2026-11-29

### Changed
- The help button on the CSV import screen opens the new "Importing a CSV"
  section of the README instead of the original app's website.

### Removed
- Import from a Google Sheet (it contacted Google and used the original app's
  template). Importing a CSV file is unchanged.
- Leftovers from the original app's store version: the premium page and its
  popups, the store-rating prompt and the "suggest an icon" form (it said
  "feedback shared" but sent nothing; feedback goes to the GitHub issues).
- Unused dependencies (`in_app_purchase`, `in_app_review`, `shimmer`,
  `simple_animations`, `transparent_image`, `animated_fractionally_sized_box`,
  `flutter_launcher_icons`), the unused Android/iOS/Web/Windows project
  folders, the original app's promotional images and 62 MB of demo GIFs from a
  bundled package. The app behaves the same; the repository is smaller.

## [0.1.0] - 2026-11-25

First release of Clover, a new app built on [Cashew](https://github.com/jameskokoska/Cashew)
(5.4.3) by James Kokoska (GPL-3.0).

### Added
- New name, identity and data folder (`~/.local/share/io.github.nergalzin.Clover`).
- Local-only: no Google account, no cloud sync. Local backups (with optional
  encryption and attachments), desktop notifications, tray icon, keyboard
  shortcuts, AppImage and Flatpak packaging.
- Everything else (budgets, transactions, goals, subscriptions, loans,
  graphs, CSV import, themes, translations) comes from Cashew.

[Unreleased]: https://github.com/nergalzin/clover/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/nergalzin/clover/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/nergalzin/clover/releases/tag/v0.1.0
