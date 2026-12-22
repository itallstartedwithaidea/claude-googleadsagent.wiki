# Google Ads Agent — Buddy

> The most comprehensive Google Ads + advertising automation plugin for [Claude Code](https://code.claude.com), by [**Ahmeego**](https://www.ahmeego.com).

## Quick links

- [**Installation**](Installation) — get Buddy running in 5 minutes
- [**Authentication**](Authentication) — Google Ads OAuth + Cloudinary setup
- [**Buddy Agent**](Buddy-Agent) — meet the flagship agent
- [**Sub-Agents**](Sub-Agents) — Simba, Nemo, Elsa, Aladdin, Moana, Baymax
- [**MCP Servers**](MCP-Servers) — `googleadsagent-mcp` (PyPI) + `@googleadsagent/ad-creative-mcp` (npm)
- [**Skills**](Skills) — all 77 skills, what they do, when to use them
- [**Commands**](Commands) — the 7 slash commands
- [**Hooks**](Hooks) — PreToolUse + PostToolUse safety + audit
- [**Monitors**](Monitors) — background anomaly watcher
- [**FAQ**](FAQ) — common questions

## One-line install

```shell
/plugin marketplace add anthropics/claude-plugins-community
/plugin install googleadsagent@claude-community
```

(Until the community-marketplace review is complete, use the [self-hosted route](Installation#self-hosted).)

## What's the architecture?

```
You
 ↓
Claude Code (chat)
 ↓
Buddy (default agent)
 ├── handles directly  → uses skills + commands
 └── dispatches        → sub-agents (Simba, Nemo, Elsa, Aladdin, Moana, Baymax)
                          └─ each uses the same MCP servers
                              ├── google-ads (live API)
                              └── ad-creative (Cloudinary)
```

## Who built this

[**John Williams**](https://github.com/itallstartedwithaidea) — Team Lead, Paid Media at Seer Interactive · Founder, [ahmeego.com](https://ahmeego.com) · 15+ years of digital ads, $350M+ in managed spend, Hero Conf 2025/2026 speaker.

This plugin packages production tooling used inside Buddy at [ahmeego.com](https://www.ahmeego.com) — now available to anyone running Claude Code.

## License

Proprietary — © 2026 John Williams / Ahmeego. [LICENSE](https://github.com/itallstartedwithaidea/claude-googleadsagent/blob/main/LICENSE). For commercial licensing: `john@ahmeego.com`.

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. No API keys needed.

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.
