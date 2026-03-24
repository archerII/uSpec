# uSpec — Codex Agent Instructions

uSpec is an AIKit that generates design system documentation specs directly in Figma. Skills extract component data via the Figma Console MCP and render structured annotations (tables, markers, timelines) into Figma using `figma_execute`.

## First-time setup

Run `$firstrun` before using any other skill. This syncs all skills to `.agents/skills/` and writes your Figma template keys to `uspecs.config.json`.

## MCP Configuration

Figma Console MCP is configured in `.codex/config.toml`. Set your `FIGMA_ACCESS_TOKEN` environment variable before use. Requires Figma Desktop with the Desktop Bridge plugin running.

## Skills

Skills are in `.agents/skills/` (synced from `.cursor/skills/` via `firstrun`). Codex matches them by description — mention trigger keywords in your prompt or invoke explicitly with `$skill-name`.

| Skill | Trigger keywords | Purpose |
|-------|-----------------|---------|
| `$firstrun` | firstrun, first run, setup, setup library, configure templates | First-time environment setup and template library configuration |
| `$create-anatomy` | anatomy, component anatomy, create anatomy | Numbered markers and attribute table |
| `$create-property` | property, properties, create property | Variant axes and boolean toggle exhibits |
| `$create-voice` | voice, voiceover, screen reader, talkback, aria | Screen reader spec generation |
| `$create-color` | color, color annotation, tokens | Color annotation generation |
| `$create-api` | api, props, properties, component api | API overview generation |
| `$create-structure` | structure, structure spec, dimensions, spacing, density, sizing | Structure spec generation |
| `$create-changelog` | create changelog, new changelog, start changelog | Create new changelog with first entry |
| `$update-changelog` | update changelog, add to changelog, changelog entry, log this change | Add entries to existing changelog |
| `$convert-changelog` | convert changelog, import changelog, migrate changelog | Convert existing Figma changelog to JSON format |
| `$create-motion` | motion, motion spec, animation spec, timeline | Motion specification from AE export data |

## Architecture

Each skill follows this pattern:
1. Read template key from `uspecs.config.json`
2. Gather component context via MCP tools (`figma_get_file_data`, `figma_get_variables`, etc.)
3. Import and detach the Figma template via `figma_execute` (`figma.importComponentByKeyAsync`)
4. Fill header, clone sections, build tables, place markers — all via `figma_execute`
5. Validate with `figma_take_screenshot`

## Reference files

| File | Purpose |
|------|---------|
| `implementation.md` | Architecture reference — system design, MCP tools, template pattern |
| `uspecs.config.json` | Runtime config — template keys and font family (written by `firstrun`) |
| `anatomy/agent-anatomy-instruction.md` | Anatomy spec — element classification, note writing, validation |
| `api/agent-api-instruction.md` | API spec — property identification, sub-components, config examples |
| `color/agent-color-instruction.md` | Color spec — token extraction, strategy selection, validation |
| `screen-reader/agent-screenreader-instruction.md` | Screen reader spec — focus order, merge analysis, platform sections |
| `structure/agent-structure-instruction.md` | Structure spec — dimensional extraction, hierarchy detection |
| `motion/agent-motion-instruction.md` | Motion spec — pre-computed segment schema, timeline rendering |
| `changelog/agent-changelog-instruction.md` | Changelog — writing style, JSON schema, validation |
