# Typography

## Canonical stack

- **Public Sans**: the default body font (`--bs-font-sans-serif`), headings and strong text
- **Roboto Mono**: code, plus secondary and interface text such as navigation, buttons and metadata (`--site-font-secondary`)

## Not part of the shared core

- PT Serif: not vendored through `govfresh-ui`.
- JetBrains Mono: stays a ScanGov-only pick, not adopted here.

## Implementation

Font files are vendored locally in `govfresh-ui/vendor/fonts/` and loaded with local `@font-face` declarations, with no external font requests. Public Sans ships in Regular (400) and Bold (700); Roboto Mono in Regular (400), Medium (500) and Bold (700). No italic files are vendored. See `govfresh-ui/README.md`.
