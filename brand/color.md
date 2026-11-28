# Color

## Canonical accent (`--bs-primary` / `--bs-link-color`)

| Mode | Hex |
| --- | --- |
| Light | `#0050d8` |
| Dark | `#4a90e2` |

Source: `luke.fretwell.github.io`'s existing scheme, chosen over `govfresh.github.io`'s current colors because it was a deliberate, already-tuned choice for both light and dark mode, not a Bootstrap default left unmodified.

## What this replaces

- `govfresh.github.io`: `#0d6efd` in light mode (unmodified Bootstrap default — never a deliberate brand choice) and `#70e17b` (green) in dark mode. Both are replaced during `govfresh.github.io`'s migration to `govfresh-ui`.
- ScanGov's `#4FB8F0` was considered and rejected — `govfresh-ui` and `scangov/components` are unrelated brands and should stay visually distinct.

## Implementation

Applied as Bootstrap 5.3 CSS custom-property overrides in `govfresh-ui/theme/gf-theme.css`, keyed off `[data-bs-theme]`, not a separate token system — see `govfresh-ui/README.md`.
