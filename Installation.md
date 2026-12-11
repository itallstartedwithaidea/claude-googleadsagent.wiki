# Installation

Three install routes, in order of preference.

## 1. Via Anthropic's community marketplace (once approved)

```shell
/plugin marketplace add anthropics/claude-plugins-community
/plugin install googleadsagent@claude-community
/reload-plugins
```

Buddy becomes the default agent automatically thanks to `settings.json`.

## 2. Self-hosted (available immediately)

```shell
/plugin marketplace add itallstartedwithaidea/claude-googleadsagent
/plugin install googleadsagent@claude-googleadsagent
/reload-plugins
```

## 3. Local development

```bash
git clone https://github.com/itallstartedwithaidea/claude-googleadsagent
claude --plugin-dir ./claude-googleadsagent
```

`--plugin-dir` lets you run the plugin without installing it through a marketplace — useful for testing changes or auditing the code.

## Requirements

- Claude Code 2.x or later
- Python 3.10+ (the `google-ads` MCP server runs via `uvx`; install [`uv`](https://docs.astral.sh/uv/) if you don't have it)
- Node.js 18+ (for the bundled `ad-creative` server, the hooks and the monitor)

Install `uv` if needed:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Verifying the install

After install:

```shell
/plugin list                      # shows googleadsagent in the list
/agents                           # shows buddy + 6 sub-agents
/help                             # shows the 7 slash commands under /googleadsagent:
```

If you don't see Buddy as the default agent, check that `settings.json` was applied:

```shell
/agents
# expected output includes: "buddy (active)"
```

## Authentication

The plugin needs Google Ads credentials in `~/google-ads.yaml` (and optionally Cloudinary keys). See [Authentication](Authentication).

## Updating

Updates are automatic — Claude Code re-pulls the plugin's cache on a schedule. To force an update:

```shell
/plugin marketplace update claude-community     # or claude-googleadsagent
/plugin update googleadsagent
/reload-plugins
```

## Uninstalling

```shell
/plugin uninstall googleadsagent
```
