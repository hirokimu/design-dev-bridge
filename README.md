# design-dev-bridge

Claude Code skills for designer-developers who work in both directions between **Figma and code** — plus a skill for capturing a project's design system as a normative document.

Four skills, one plugin:

| Skill | What it does | Requires |
|-------|--------------|----------|
| **figma-to-code** | Implement a Figma design as front-end code, mapping the file's components, variants, and tokens onto your codebase's conventions (design → code). | Figma MCP |
| **code-to-figma** | Turn existing code — a component, page, or screen — into a Figma design, reusing the design system's existing components/variables instead of drawing raw frames (code → design). | Figma MCP |
| **handoff-to-code** | Integrate a design **handoff bundle** (a Claude Design export, Figma Make output, or generated code + CSS + assets) into an existing codebase, reconciling it onto the project's real components and tokens rather than pasting it as-is. | — |
| **write-design-system-doc** | Extract a project's design system from its implementation into a single normative `DESIGN.md` that keeps AI-generated screens on-brand, and audit the implementation against it. Runs **fully local** — no third-party plugin/MCP/SaaS. | — |

## Install

```
/plugin marketplace add hirokimu/design-dev-bridge
/plugin install design-dev-bridge@kimura-skills
```

> The `owner/repo` shorthand works for GitHub repositories.

Once installed, the skills are invoked as `/design-dev-bridge:figma-to-code`, etc., or auto-triggered by Claude when a task matches.

### Alternative: use a single skill without installing the plugin

Copy any skill directory into your personal or project skills folder:

```
# personal (all projects)
cp -R skills/figma-to-code ~/.claude/skills/

# project (shared with a repo)
cp -R skills/figma-to-code /path/to/project/.claude/skills/
```

Standalone skills are invoked as `/figma-to-code` (no namespace prefix).

## Notes

- **figma-to-code** and **code-to-figma** depend on the official Figma MCP server being connected.
- **write-design-system-doc** is deliberately local-only: it never sends your code to any third-party service.
- Each skill ships with `evals/evals.json` documenting its intended trigger cases.

## Attribution

The **write-design-system-doc** skill is a modified derivative of Google's
DESIGN.md format and the [`stitch-skills`](https://github.com/google-labs-code/stitch-skills)
project (the `extract-design-md` skill), which are licensed under the Apache
License 2.0. It has been substantially rewritten by this project's author.

This project is **not affiliated with, endorsed by, or an official product of
Google**. "Google" and "Stitch" are trademarks of Google LLC, used here only to
identify the upstream source. See [`NOTICE`](./NOTICE) for details.

## License

[Apache License 2.0](./LICENSE). See [`NOTICE`](./NOTICE) for attribution.
