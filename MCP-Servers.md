# MCP Servers

This plugin bundles two MCP servers, declared in `.mcp.json` and launched automatically when the plugin is active.

## `google-ads` — Google Ads API

- **Package**: [`googleadsagent-mcp`](https://pypi.org/project/googleadsagent-mcp/) on PyPI
- **Launch**: `uvx --from googleadsagent-mcp googleadsagent-mcp`
- **Source repo**: [`itallstartedwithaidea/google-ads-mcp`](https://github.com/itallstartedwithaidea/google-ads-mcp)
- **Built on**: FastMCP + google-ads Python client

### Capabilities

- Read anything the Google Ads API exposes through GAQL
- Compose and execute GAQL queries
- Create campaigns (paused) and ad groups, add keywords and negative keywords
- Change budgets, bids, bidding strategy and campaign or ad group status
- Every change previews first and needs `confirm=True` to run
- Account hierarchy navigation (MCC → sub-accounts)
- Read Google's recommendations

### Credentials

Read from `~/google-ads.yaml`. See [Authentication](Authentication) for the full setup walkthrough.

---

## `ad-creative` — Cloudinary-backed creative tools

- **Package**: [`@googleadsagent/ad-creative-mcp`](https://www.npmjs.com/package/@googleadsagent/ad-creative-mcp) on npm
- **Launch**: `node ${CLAUDE_PLUGIN_ROOT}/servers/ad-creative-mcp/server.mjs` (bundled with the plugin)
- **Source repo**: [`itallstartedwithaidea/ad-creative-mcp`](https://github.com/itallstartedwithaidea/ad-creative-mcp)

### Capabilities

- Creative asset validation across 50+ ad platform specs
- Image resize to standard IAB sizes (300×250, 728×90, etc.)
- Video aspect ratio conversion (16:9 → 9:16, 1:1)
- Brand kit generator
- Cloudinary URL transformations
- File-size optimization

### Env vars (required)

| Variable | Purpose |
|---|---|
| `CLOUDINARY_CLOUD_NAME` | Your Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

Free Cloudinary tier is enough for testing. Sign up at [cloudinary.com](https://cloudinary.com).

---

## Verifying MCP servers are alive

```shell
# Inside Claude Code
/mcp
```

You should see both servers listed with status `connected`. If either shows `failed`, check the env vars and confirm `uvx` and `node` are on your PATH.

## Inspecting raw tool calls

The `PostToolUse` hook logs every MCP call. Find the log at:

```
~/.claude/logs/googleadsagent.log
```

See [Hooks](Hooks).

## Updating the MCP servers

- `google-ads`: `uvx` keeps a cached copy. To get the newest release, run `uv cache clean googleadsagent-mcp` and restart Claude Code.
- `ad-creative`: updates with the plugin.

## Adding more MCP servers (v1.1 roadmap)

We plan to add the 14 platform MCP servers from [MiniAgent](https://github.com/itallstartedwithaidea/MiniAgent) in v1.1:

- Meta · Microsoft · Amazon · LinkedIn · TikTok · Snap · Pinterest · Reddit · X · Spotify · TradeDesk · Criteo · AdRoll

