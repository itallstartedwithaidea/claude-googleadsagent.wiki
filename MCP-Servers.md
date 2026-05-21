# MCP Servers

This plugin bundles two MCP servers, declared in `.mcp.json` and launched automatically when the plugin is active.

## `google-ads` — Google Ads API

- **Package**: [`googleadsagent-mcp`](https://pypi.org/project/googleadsagent-mcp/) on PyPI
- **Launch**: `uvx --from googleadsagent-mcp googleadsagent-mcp`
- **Source repo**: [`itallstartedwithaidea/google-ads-mcp`](https://github.com/itallstartedwithaidea/google-ads-mcp)
- **Built on**: FastMCP + google-ads Python client

### Capabilities

- Read every entity exposed by the Google Ads API v22
- Compose and execute GAQL queries
- Create/update campaigns, ad groups, keywords, ads, extensions, audiences
- Pause/enable campaigns, ad groups, keywords, ads
- Bulk operations (with safety checks via the `validate-gaql` hook)
- Account hierarchy navigation (MCC → sub-accounts)
- Apply Google's recommendations

### Env vars (required)

| Variable | Purpose |
|---|---|
| `GOOGLE_ADS_DEVELOPER_TOKEN` | Identifies your developer account to Google |
| `GOOGLE_ADS_CLIENT_ID` | OAuth 2.0 Client ID |
| `GOOGLE_ADS_CLIENT_SECRET` | OAuth 2.0 secret |
| `GOOGLE_ADS_REFRESH_TOKEN` | Long-lived OAuth refresh token |
| `GOOGLE_ADS_LOGIN_CUSTOMER_ID` | MCC account ID (no dashes) |
| `GOOGLE_ADS_CUSTOMER_ID` | Optional — default sub-account |

See [Authentication](Authentication) for the full setup walkthrough.

---

## `ad-creative` — Cloudinary-backed creative tools

- **Package**: [`@googleadsagent/ad-creative-mcp`](https://www.npmjs.com/package/@googleadsagent/ad-creative-mcp) on npm
- **Launch**: `npx -y @googleadsagent/ad-creative-mcp`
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

You should see both servers listed with status `connected`. If either shows `failed`, check the env vars and confirm `uvx`/`npx` are on your PATH.

## Inspecting raw tool calls

The `PostToolUse` hook logs every MCP call. Find the log at:

```
~/.claude/plugins/cache/<marketplace>/googleadsagent/<sha>/.audit.log
```

(or wherever `log-tool-call.js` writes — see [Hooks](Hooks))

## Updating the MCP servers

Updates happen automatically when you publish new versions of the underlying packages:

```bash
# Bump on PyPI
cd google-ads-mcp
# ...edit pyproject.toml version...
python -m build && python -m twine upload dist/*

# Bump on npm
cd ad-creative-mcp
npm version patch
npm publish --access public
```

Users get the new server next time `uvx`/`npx` refreshes its cache (which it does on every Claude Code restart). To force-refresh on the client side:

```bash
uvx --refresh --from googleadsagent-mcp googleadsagent-mcp --version
npx -y @googleadsagent/ad-creative-mcp --version
```

## Adding more MCP servers (v1.1 roadmap)

We plan to add the 14 platform MCP servers from [MiniAgent](https://github.com/itallstartedwithaidea/MiniAgent) in v1.1:

- Meta · Microsoft · Amazon · LinkedIn · TikTok · Snap · Pinterest · Reddit · X · Spotify · TradeDesk · Criteo · AdRoll

Track progress in [issue #1](https://github.com/itallstartedwithaidea/claude-googleadsagent/issues).
