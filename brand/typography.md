# Typography

## Canonical stack

- **Public Sans** — body/UI text
- **PT Serif** — editorial/long-form content
- **Roboto Mono** — code/monospace

Source: `govfresh.github.io`'s existing font stack, chosen as canonical because it's already shared with `southern-unionists` (a separate site, not a consumer of this system, but supporting evidence this combination works well together) and because Public Sans is also used by `scangov/components` — a mature, already-proven choice rather than a new one.

## What this replaces

- `luke.fretwell.github.io`: currently uses Mona Sans. This is the one visible identity change in the whole migration — confirm before executing (see `../../lf-design-system-plan.md`, Phase 4).

## Not part of the shared core

- JetBrains Mono — stays a ScanGov-only pick, not adopted here.

## Implementation

Font files are vendored locally in `govfresh-ui/vendor/fonts/`, loaded via local `@font-face` declarations — no external font requests. See `govfresh-ui/README.md`.
