# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-09

### Added

- Add rebase-open-prs workflow (#90)
- WinCC OA Config Tree Browser (Phase 1 — Read-only) (#104)

### Fixed

- make Makefile cross-platform compatible on Windows (#105)

### Changed

- use org changelog actions, drop local copies (#161)
- align .github with the template (workflows, rulesets, settings) (#162)
- deps-dev(deps-dev): bump brace-expansion from 1.1.18 to 1.1.21 (#160)
- bump js-yaml and markdownlint-cli (#159)
- bump smol-toml and markdownlint-cli (#158)
- bump undici (#157)
- deps-dev(deps-dev): bump fast-uri from 3.1.7 to 3.1.9 (#155)
- bump markdown-it from 14.3.2 to 14.3.3 (#154)
- bump markdown-it from 14.3.0 to 14.3.2 (#152)
- bump undici (#151)
- bump js-yaml from 4.3.1 to 4.3.2 (#150)
- deps-dev(deps-dev): bump baseline-browser-mapping from 2.9.11 to 2.11.21 (#149)
- bump brace-expansion (#146)
- deps-dev(deps-dev): bump fast-uri from 3.1.5 to 3.1.7 (#145)
- bump js-yaml and markdownlint-cli (#144)
- deps-dev(deps-dev): bump fast-uri from 3.1.4 to 3.1.5 (#143)
- bump undici (#142)
- bump actions/labeler from 6 to 7 (#141)
- deps-dev(deps-dev): bump tar from 7.5.13 to 7.5.21 (#140)
- bump linkify-it from 5.0.1 to 5.0.2 (#139)
- deps-dev(deps-dev): bump fast-uri from 3.1.0 to 3.1.4 (#138)
- bump actions/setup-node from 6 to 7 (#137)
- deps-dev(deps-dev): bump the dev-tools group across 1 directory with 4 updates (#136)
- bump actions/checkout from 4 to 7 (#135)
- bump undici (#134)
- bump js-yaml and @textlint/linter-formatter (#131)
- bump markdown-it and markdownlint-cli (#130)
- deps-dev(deps-dev): bump @types/node in the testing group (#127)
- deps-dev(deps-dev): bump esbuild from 0.28.0 to 0.28.1 (#125)
- deps-dev(deps-dev): bump @types/node in the testing group (#123)
- deps-dev(deps-dev): bump the typescript group across 1 directory with 2 updates (#114)
- deps-dev(deps-dev): bump tsx from 4.22.3 to 4.22.4 (#116)
- Add internal datapoint visibility toggle (#110)
- deps-dev(deps-dev): bump tmp from 0.2.5 to 0.2.7 (#111)
- deps-dev(deps-dev): bump tsx from 4.21.0 to 4.22.3 (#107)
- deps-dev(deps-dev): bump the dev-tools group across 1 directory with 2 updates (#108)
- deps-dev(deps-dev): bump the testing group across 1 directory with 2 updates (#109)
- remove template vision (#94)
- deps-dev(deps-dev): bump webpack-cli from 5.1.4 to 7.0.2 (#52)
- deps-dev(deps-dev): bump eslint in the dev-tools group (#88)
- deps-dev(deps-dev): bump @electron/rebuild from 4.0.3 to 4.0.4 (#86)
- deps-dev(deps-dev): bump @types/vscode in the typescript group (#87)
- deps-dev(deps-dev): bump typescript from 5.9.3 to 6.0.3 (#85)
- deps-dev(deps-dev): bump typescript-eslint from 8.59.0 to 8.59.1 (#89)
- fix spelling errors, template text, and broken links (#84)
- deps-dev(deps-dev): bump typescript-eslint from 8.57.2 to 8.59.0 (#82)
- bump better-sqlite3 from 12.6.2 to 12.9.0 (#76)
- deps-dev(deps-dev): bump @vscode/vsce from 3.7.1 to 3.9.1 (#83)
- deps-dev(deps-dev): bump the typescript group across 1 directory with 2 updates (#77)

## [Unreleased]

## [0.2.0] - 2026-04-01

### Added

- Drag & drop support for datapoint and element nodes from tree view (#61)
    - Drag DP/element nodes to VS Code editor to insert full DP name at cursor position
    - Drag to external applications (browser, chat, terminal) via system clipboard
    - Full element path is automatically constructed (e.g., `System1:ExampleDP.Value`)
- "Copy DP Name" context menu command for DP and element nodes
    - Right-click on any DP or element to copy its full name to clipboard
    - Confirmation message shown after successful copy

## [0.1.1] - 2026-03-30

### Added

- Multi-platform VSIX build support (linux-x64 and win32-x64)
- Marketplace icon for better visibility in VS Code extensions marketplace

### Fixed

- Security vulnerabilities in npm dependencies
- CI workflow improvements and branch protection rules

## [0.1.0] - 2026-02-15

### Added

- Unified tree view for browsing DPTs, datapoints, and element hierarchies
- Config editor webview for viewing datapoint element configurations
- Display of current values, address configs, alert handling, archive settings
- Value setting through WinCC OA MCP HTTP server integration
- Auto-detection of WinCC OA projects via multiple methods
- SQLite database integration for reading WinCC OA data
- Support for WinCC OA 3.20+ (requires SQLite cache)
