# lf-standards

Canonical source of truth for the design system shared by `luke.fretwell.github.io` and `govfresh.github.io`.

This repo answers:

> What principles, requirements, and conventions should these sites follow?

It implements no CSS, JS, or components. The implementation lives in [`lf-ui`](https://github.com/lukefretwell/lf-ui). See `../lf-design-system-plan.md` in the local working copy for the full plan and migration checklist this repo is part of.

## Domains

- [`brand/`](brand/) — color, typography, identity
- [`content-design/`](content-design/) — voice, tone, terminology
- [`accessibility/`](accessibility/) — the accessibility baseline these sites hold themselves to

`product-design/` is deliberately omitted — these are content/publishing sites, not transactional products. Add it later only if a real need shows up.

## What does not belong here

- CSS, JavaScript, or component implementation (→ `lf-ui`)
- AI prompts or build/review workflows (→ `lf-skills`, once it exists)
- Full copies of external standards such as WCAG — reference them, don't restate them

## Consumers

- `luke.fretwell.github.io`
- `govfresh.github.io`

Not `southern-unionists`, `emmettfretwell`, or any ScanGov site — out of scope for now (the first two) or a source-only reference that never becomes a consumer (ScanGov).
