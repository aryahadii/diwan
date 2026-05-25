## Project

Diwan is a Codex Marketplace for agentic team plugins and skills.

The current shape is intentionally minimal.

## Repository Shape

- `.agents/plugins/marketplace.json`: local Diwan marketplace manifest.
- `plugins/<plugin>/.codex-plugin/plugin.json`: plugin metadata.
- `plugins/product-discovery/`: the active product discovery plugin in this repo.

Use the `plugin-creator` skill when scaffolding plugins.

## Working Rules

- Do not over-spec roles before real use shows the need.
- For new or changed plugins, update the marketplace manifest and validate JSON.
