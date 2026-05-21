# FAQ

## How is this different from the [`agent-skills`](https://github.com/itallstartedwithaidea/agent-skills) marketplace?

`agent-skills` is a **self-hosted marketplace catalog** (one repo with many plugin bundles). This repo (`claude-googleadsagent`) is a **single plugin** — the format the Anthropic community-marketplace submission process expects. Some content overlaps (we ported skills from `agent-skills`), but they serve different distribution channels.

## Will Buddy actually mutate my Google Ads account?

Only with explicit confirmation. The system prompt and safety hooks together require Buddy to:

1. Preview every write operation
2. Ask "Do you want me to apply this?" before mutating
3. Pass through the `PreToolUse` GAQL validator
4. Log every tool call via `PostToolUse`

Even with all those gates, treat Buddy like a junior PPC manager — review before you green-light spend-impacting changes.

## Do I need an Anthropic account?

Yes. Claude Code requires an Anthropic account. The plugin itself is free; you pay Anthropic for Claude usage as normal.

## Does this work with Cursor / Codex / Gemini CLI?

This specific plugin (`claude-googleadsagent`) is built for **Claude Code**. The same skills also exist in:

- [`agent-skills`](https://github.com/itallstartedwithaidea/agent-skills) — Cursor + Codex compatible
- [`google-ads-gemini-extension`](https://github.com/itallstartedwithaidea/google-ads-gemini-extension) — Gemini CLI
- [`google-ads-claudecodeskill`](https://github.com/itallstartedwithaidea/google-ads-claudecodeskill) — Claude Code skill (standalone)

## Why two MCP servers? Can I install just one?

Yes. Edit `.mcp.json` after install and remove the server you don't need. Claude Code will only launch what's declared.

## My API calls are slow

The `google-ads` MCP server makes real API calls to Google. For large MCC analysis, expect 5–30 seconds per multi-account report. Caching is on the roadmap (v1.2).

## Can Buddy access my live customer data?

Only the Google Ads accounts your refresh token has access to. Cloudinary is opt-in via separate keys. No data leaves your machine except to Google and Cloudinary directly.

## How do I uninstall?

```shell
/plugin uninstall googleadsagent
/plugin marketplace remove claude-community
```

## How do I report a security issue?

Email `security@ahmeego.com` (or `john@ahmeego.com`). Do **not** open a public GitHub issue. See [SECURITY.md](https://github.com/itallstartedwithaidea/claude-googleadsagent/blob/main/SECURITY.md).

## Is this open source?

No. The plugin is proprietary (see [LICENSE](https://github.com/itallstartedwithaidea/claude-googleadsagent/blob/main/LICENSE)). You can install and use it, audit the code, and report bugs. You can't redistribute, fork, or rebrand it without a license.

For commercial licensing or white-label arrangements: `john@ahmeego.com`.

## What's coming in v1.1?

- 14 additional platform MCP servers from [MiniAgent](https://github.com/itallstartedwithaidea/MiniAgent) (Meta, Microsoft, Amazon, LinkedIn, TikTok, Snap, Pinterest, Reddit, X, Spotify, TradeDesk, Criteo, AdRoll)
- A `claude-googleadsagent oauth` CLI helper at `bin/` to streamline OAuth setup
- Real-time campaign health dashboard via the monitor system

## How can I support the project?

- Star the repo ⭐
- Share it on [r/PPC](https://reddit.com/r/PPC), [r/googleads](https://reddit.com/r/googleads)
- Subscribe to the [Substack](https://itallstartedwithaidea.substack.com)
- [Sponsor on GitHub](https://github.com/sponsors/itallstartedwithaidea)
- Hire Ahmeego for paid media: [ahmeego.com](https://www.ahmeego.com)
