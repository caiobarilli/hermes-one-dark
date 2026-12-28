# Patches — status and usage

## Current integration (theme-only)

- **`0017-one-dark-pr-160350-head-b1671c8b.patch`** — the current One Dark Pro
  integration: the full, maintainer-approved diff of
  [NousResearch/hermes-agent#160350](https://github.com/NousResearch/hermes-agent/pull/160350)
  (head `b1671c8b`) against upstream `main` (`d6e2cedb83a`). The PR branch
  contains current `main` (merged; 4 conflicts resolved in `raw.css`,
  `message-parts.tsx`, `context.tsx`, and `context.test.tsx`, preserving both
  One Dark Pro and upstream changes). The theme's renderer CSS
  ships as the theme's `customCSS` (the bundled Portal skin's own pattern —
  no stylesheet file), the redesign surfaces follow the One Dark Pro UI
  palette, the Atom accent is added to the redesign's "Make it yours"
  swatches (`#da6973` swatch, AA-safe deep interactive fill) and sits right
  after red in the swatch order (splash colour radios follow) as "salmon" —
  the semantic rename of the shipped "atom" id, whose persisted picks read
  as salmon and whose historical metric events keep `color_atom` while new
  ones emit `color_salmon` — the
  "Thinking" label rides the HyperX Sun letter wave over upstream's shimmer
  alongside upstream's `<ThinkingSnippet>`,
  the theme's `theme_pick` colour is published to the shared metrics schema
  and Python mirror, and the Chats area reads by a 2px bottom slot
  (transparent at rest, strong-neutral on hover, salmon on the selected
  agent) with presence on dots. Verified on the PR branch (`b1671c8b`):
  `pnpm run typecheck` pass, `src/themes/` + `portal-accent.test.ts` Vitest
  pass (21 files / 211 tests), `pnpm run build` pass, `oxlint` 0 errors
  (0 warnings in One Dark / resolved files).
  This is the patch to use, on an upstream checkout of `d6e2cedb83a` or
  newer.

## Superseded sync patches (reference only)

- `0009-one-dark-restore-final.patch` — the integration as of upstream
  `8fc037444731` (pre-redesign). Absorbed into `0011`, then `0012`.
- `0010-one-dark-catalog-preview.patch` — the catalog-preview delta
  (PR head `010431d5ae`). Absorbed into `0011`, then `0012`.
- `0011-one-dark-pr-160350-approved.patch` — the approved state as of
  PR head `d57261d28b` against upstream `90f5ed2c42`. Absorbed into `0012`.
- `0012-one-dark-pr-160350-head-4eb7cf16b9.patch` — the integration as of
  PR head `4eb7cf16b9` against upstream `ada538d862`. Absorbed into `0013`.
- `0013-one-dark-pr-160350-head-908bd93b22.patch` — the integration as of
  PR head `908bd93b22` (Atom swatch after red). Absorbed into `0014`.
- `0014-one-dark-pr-160350-head-8d70e75a14.patch` — the integration as of
  PR head `8d70e75a14` (the Atom accent renamed to salmon). Absorbed into `0015`.
- `0015-one-dark-pr-160350-head-c694f32c.patch` — the integration as of
  PR head `c694f32c` (merge upstream `1322ac277`). Absorbed into `0016`.
- `0016-one-dark-pr-160350-head-57b7a79a.patch` — the integration as of
  PR head `57b7a79a` (merge upstream `d7787f4f`). Absorbed into `0017`.

Do **not** apply `0009`/`0010`/`0011`/`0012`/`0013`/`0014`/`0015`/`0016` together with `0017`.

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

Do **not** apply `0001`–`0008` together with `0017`. The functional fixes
(`0002`–`0004`, `0007`, `0008`) are intentionally outside the visual-only theme
scope (see `.ai/adr/0003-visual-only-boundary.md` and the status note in
`.ai/adr/0002-terminal-css-zoom.md`) and are reserved for a separate,
independently validated contribution. They are kept here unmodified as
historical record.
