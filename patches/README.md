# Patches — status and usage

## Current integration (theme-only)

- **`0012-one-dark-pr-160350-head-4eb7cf16b9.patch`** — the current One Dark Pro
  integration: the full, maintainer-approved diff of
  [NousResearch/hermes-agent#160350](https://github.com/NousResearch/hermes-agent/pull/160350)
  (head `4eb7cf16b9`) against upstream `main` (`ada538d862`). The PR branch
  contains current `main` (verified by ancestry), so the PR lists no conflicts;
  the theme's renderer CSS ships as the theme's `customCSS` (the bundled
  Portal skin's own pattern — no stylesheet file), the redesign surfaces
  follow the One Dark Pro UI palette, the Atom accent is added to the
  redesign's "Make it yours" swatches (`#da6973` swatch, AA-safe deep
  interactive fill), and the Chats area reads by a 2px bottom slot
  (transparent at rest, strong-neutral on hover, salmon on the selected
  agent) with presence on dots. Verified to apply cleanly on a pristine
  `ada538d862` checkout — theme + token suites green there (20 files /
  198 tests), desktop token guard 0 findings.
  This is the patch to use, on an upstream checkout of `ada538d862` or
  newer.

## Superseded sync patches (reference only)

- `0009-one-dark-restore-final.patch` — the integration as of upstream
  `8fc037444731` (pre-redesign). Absorbed into `0011`, then `0012`.
- `0010-one-dark-catalog-preview.patch` — the catalog-preview delta
  (PR head `010431d5ae`). Absorbed into `0011`, then `0012`.
- `0011-one-dark-pr-160350-approved.patch` — the approved state as of
  PR head `d57261d28b` against upstream `90f5ed2c42`. Absorbed into `0012`.

Do **not** apply `0009`/`0010`/`0011` together with `0012`.

## Historical series `0001`–`0008` (reference only)

These reproduce the pre-split contribution from the #159253 era
(`theme/one-dark-sync-rebased` @ `af176f52ca`):

| Patch | Content | Status |
|---|---|---|
| `0001` | One Dark Pro preset + integration + tests | absorbed into `0009` |
| `0002` | terminal output anchoring / full-pane fit | **functional**, excluded from theme scope (ADR 0003) |
| `0003` | scrollback preservation on transport retry | **functional**, excluded |
| `0004` | boot-gap stripping on fresh shells | **functional**, excluded |
| `0005` | terminal rail icon spacing | visual (className-only), absorbed into `0009` |
| `0006` | terminal rail full-height border | visual (className-only), absorbed into `0009` |
| `0007` | CSS zoom unscale in `PersistentTerminal` | **functional**, excluded |
| `0008` | CSS zoom unscale in selection anchor + overlay floor | **functional**, excluded |

Do **not** apply `0001`–`0008` together with `0012`. The functional fixes
(`0002`–`0004`, `0007`, `0008`) are intentionally outside the visual-only theme
scope (see `.ai/adr/0003-visual-only-boundary.md` and the status note in
`.ai/adr/0002-terminal-css-zoom.md`) and are reserved for a separate,
independently validated contribution. They are kept here unmodified as
historical record.
