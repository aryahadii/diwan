# Diwan

Diwan is a small marketplace for agentic team plugins and skills.

Current plugin:

- `product-discovery`: product discovery workflows and supporting PM skills.

## Claude Cowork

1. Open `Customize`.
2. Go to `Plugins`.
3. Select `Add marketplace`.
4. Enter `aryahadii/diwan` or `https://github.com/aryahadii/diwan`.
5. Install `Product Discovery`.

After installing, use the plugin's skills and commands from Cowork. The high-level workflows are:

- `discover`
- `brainstorm`
- `triage-requests`
- `interview`
- `setup-metrics`

## Claude Code

Add the marketplace:

```bash
claude plugin marketplace add aryahadii/diwan
```

Install the plugin:

```bash
claude plugin install product-discovery@diwan
```

Reload plugins in an active Claude Code session:

```text
/reload-plugins
```

Use the namespaced commands:

```text
/product-discovery:discover
/product-discovery:brainstorm ideas new AI assistant for product teams
/product-discovery:triage-requests
/product-discovery:interview prep onboarding research
/product-discovery:setup-metrics activation flow
```

For local testing from this checkout:

```bash
claude --plugin-dir ./plugins/product-discovery
```

## Codex

Diwan also keeps the Codex marketplace manifest at `.agents/plugins/marketplace.json`.

From this checkout:

```bash
codex plugin marketplace add .
```

## Repository Layout

```text
.agents/plugins/marketplace.json
.claude-plugin/marketplace.json
plugins/product-discovery/
  .codex-plugin/plugin.json
  .claude-plugin/plugin.json
  commands/
  skills/
```

## Validation

```bash
python3 -m json.tool .agents/plugins/marketplace.json
python3 -m json.tool .claude-plugin/marketplace.json
python3 -m json.tool plugins/product-discovery/.codex-plugin/plugin.json
python3 -m json.tool plugins/product-discovery/.claude-plugin/plugin.json
claude plugin validate .
claude plugin validate ./plugins/product-discovery
```
