# design-dev-bridge

Claude Code skills for working across the Figma ⇄ code boundary. Built by [a design engineer](https://github.com/hirokimu) for daily use in real client and product work — shared as it evolves, not as a finished product.

For design engineers, engineers implementing from designs, and designers who now touch code.

**日本語版 → [README.ja.md](./README.ja.md)**

## Skills

### `figma-to-code`
**Pain:** Implementing from a screenshot gets you "visually close" — guessed tokens, missing variants, hand-drawn SVG icons that only resemble the design system's.
**Does:** Reads the Figma file itself — component structure, variants, variables/styles, Auto Layout — and maps it onto the codebase's existing tokens, components, and conventions. Implements each component's full variant/property set, not just what appears in the design. Asks permission before touching anything outside the frontend, with a reversible mock-data fallback. Verification checks icon identity and typography tokenization — a matching screenshot is not the finish line.

### `code-to-figma`
**Pain:** Production outgrows the Figma file. Redrawing screens by hand produces raw frames that ignore the component library — and design keeps iterating on stale artboards.
**Does:** Reconstructs implemented components and screens in Figma, reusing the existing library (components, variables, styles) instead of drawing primitives — with a hard componentization gate before any hand-built frame. Handles split library/screen files with an explicit publish handoff, and maps CSS's effective vertical spacing (gap + margins) onto Auto Layout's single-gap model correctly. Verifies spacing by measurement, not by eye.

### `handoff-to-code`
**Pain:** Handoff bundles (Claude Design exports, Figma Make output) are deliberately self-contained — inline SVGs, literal CSS, ad-hoc markup. Paste them in and the codebase grows a parallel implementation that looks right and belongs to nothing.
**Does:** Treats the bundle as a draft and reconciles it onto the project's design system: inline SVGs → the icon library, literal CSS → tokens and utility classes, raw markup → real components. The prototype — not the generated code — is the source of truth for appearance. Verifies with measured computed-style diffs against the prototype, plus a reconciliation audit for leftovers.

### `write-design-system-doc`
**Pain:** The design system exists only in code. No normative reference, so AI output drifts off-brand and hand-written docs rot immediately.
**Does:** Extracts tokens (color, typography, spacing, radius, shadows, motion, breakpoints, icons) and component norms from the codebase into a single `DESIGN.md` — machine-readable frontmatter + normative prose. Keeps no HTML/CSS copies (references `source` paths), so drift stays detectable. `--audit` mode checks the implementation against the doc and reports deviations with `file:line`. Fully local — no third-party MCP/SaaS in the path.

## Requirements

- `figma-to-code` and `code-to-figma` require the Figma MCP server; `code-to-figma` delegates Figma assembly to Figma's official skills (`figma-use`, `figma-generate-design`, etc.). Code Connect is used only if present — never required.
- `handoff-to-code` and `write-design-system-doc` work with Claude Code's standard file access alone.

## Install

```
/plugin marketplace add hirokimu/design-dev-bridge
/plugin install design-dev-bridge@kimura-skills
```

Skills also work standalone: copy a skill folder into `~/.claude/skills/` (global) or `.claude/skills/` (per-project).

## Principles

- **Dogfooded.** Used in real work; rough edges get fixed when they cut me.
- **Local-first.** Codebase reading uses Claude Code's standard file access only.
- **Your system is the schema.** Adapts to the project's token vocabulary — no forced Material/Tailwind role names.
- **Evolving.** Breaking changes possible while the workflow itself is still being worked out.

Issues welcome, in English or Japanese.

## License

Apache-2.0 — see [LICENSE](./LICENSE) and [NOTICE](./NOTICE).
`write-design-system-doc` is derived from Google's [stitch-skills](https://github.com/google-labs-code/stitch-skills).
