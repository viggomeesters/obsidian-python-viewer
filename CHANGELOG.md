# Changelog

All notable changes to Python Viewer are documented here.

## [0.1.4] - 2026-12-15

- Syntax, warning and error colours come from the theme (Obsidian's `--code-*` and `--color-*` variables), so the viewer follows the theme and light/dark mode like code blocks do. UPPER_CASE constants take the normal code colour.

## 0.1.3 - 2026-12-05

- Open `.pyw` files in Python Viewer as well as `.py` (contributed by @terroreinhorn in #10).

## 0.1.2 - 2026-11-16

- Maintenance verification for Obsidian 1.15.1 on macOS desktop.
- Add reproducible official Obsidian lint checks; no runtime code change.

## 0.1.1 - 2026-10-25

- Cross-platform production build.
- Plugin-version to min-app-version mapping.
- Current Community installation documentation.

## 0.1.0 - 2026-06-07

- Initial local release.
- Add read-only `.py` source view with line numbers and lightweight syntax highlighting.
- Add structure view for imports, decorators, classes, functions, methods, and top-level constants.
- Add symbol and source filtering, jump-to-line behavior, refresh, parse diagnostics, and render caps.
