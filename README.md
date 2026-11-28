# govfresh-standards

Canonical source of truth for GovFresh's design system, shared by `govfresh.github.io`, `schemaGov` and `luke.fretwell.github.io`.

This repo answers:

> What principles, requirements, and conventions should these sites follow?

It implements no CSS, JS, or components. The implementation lives in [`govfresh-ui`](https://github.com/govfresh/govfresh-ui).

## Domains

- [`brand/`](brand/) — color, typography, identity
- [`content-design/`](content-design/) — voice, tone, terminology
- [`accessibility/`](accessibility/) — the accessibility baseline these sites hold themselves to

`product-design/` is deliberately omitted — these are content/publishing sites, not transactional products. Add it later only if a real need shows up.

## What does not belong here

- CSS, JavaScript, or component implementation (→ `govfresh-ui`)
- AI prompts or build/review workflows (→ `govfresh-skills`, once it exists)
- Full copies of external standards such as WCAG — reference them, don't restate them

## Consumers

- `govfresh.github.io`
- `schemaGov`
- `luke.fretwell.github.io`

Not `southern-unionists`, `emmettfretwell`, or any ScanGov site — out of scope for now (the first two) or a source-only reference that never becomes a consumer (ScanGov).

## License

[CC0 1.0 Universal](LICENSE): public domain dedication. Use, adapt or copy these standards without asking or attributing, though attribution is welcome.
