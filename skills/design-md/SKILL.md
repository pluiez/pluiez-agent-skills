---
name: design-md
description: Create, extract, update, validate, or export DESIGN.md files using Google's official specification and CLI.
---

# DESIGN.md

Use the [official specification](https://github.com/google-labs-code/design.md) as the source of truth. Default to the project root. Do not modify application code unless requested.

## Workflow

1. **Read the specification.** Run `designmd spec --rules` using the command below and read the full output before authoring or editing. Consult official docs and examples if needed. Do not invent schema fields.
2. **Perform the requested task.**
   - **Create:** derive design direction from product goals, audience, and user preferences. Clarify consequential unknowns or state assumptions.
   - **Extract:** inspect existing styles, tokens, components, and references. Document observed patterns without silently redesigning them.
   - **Update:** preserve unrelated design decisions and reconcile affected tokens and prose.
   - **Validate:** report findings; edit only when repair is authorized.
   - **Export:** validate first, then use the official exporter. Check supported formats with CLI help.

   Keep tokens and prose consistent. Prefer semantic tokens, actionable guidance, accessibility, and relevant sections over exhaustive or generic content.
3. **Validate.** Run `designmd lint` on the actual target path. Inspect the exit status and findings. For authorized edits, fix errors and actionable warnings, then rerun. Explain unresolved findings. If the CLI is unavailable, consult the official spec and report validation as incomplete. Lint success does not guarantee visual quality or implementation conformance.
4. **Deliver.** Report changed or exported paths, material assumptions, lint results, and blockers.

## Common Commands

```sh
npx -y --package @google/design.md designmd spec --rules
npx -y --package @google/design.md designmd lint --format json DESIGN.md
npx -y --package @google/design.md designmd export --help
```

For export, replace `<format>` with a supported format and `DESIGN.md` with the actual target path:

```sh
npx -y --package @google/design.md designmd export --format '<format>' DESIGN.md
```
