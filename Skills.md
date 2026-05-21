# Skills

77 production skills across 10 categories. Skills are model-invoked by default — Claude reads each skill's `description` and picks the right one for the task.

To force-invoke a skill: `/googleadsagent:<skill-name>`

## Google Ads (16)

The core of the plugin. Each represents a battle-tested PPC workflow.

| Skill | What it does |
|---|---|
| `google-ads-audit` | Comprehensive account audit across 10 key performance areas |
| `google-ads-analysis` | Multi-dimensional performance analysis |
| `google-ads-write` | Safe write operations with the CEP protocol |
| `google-ads-math` | PPC calculations (ROAS, CPA, impression share, win rate) |
| `google-ads-mcp` | MCP server configuration helper |
| `keyword-research` | Expand keyword lists with high-intent variants |
| `ad-copy-generation` | RSA headline + description generation with character limits |
| `budget-optimization` | Reallocate budget across campaigns based on marginal CPA |
| `pmax-optimization` | Performance Max-specific tuning |
| `shopping-ads` | Shopping campaign structure + product group management |
| `audience-targeting` | First-party + in-market + custom-intent audiences |
| `conversion-tracking` | Conversion action setup, GA4 import, enhanced conversions |
| `quality-score-optimization` | Quality Score diagnostics + remediation |
| `remarketing-strategy` | Audience list segmentation + RLSA |
| `competitor-analysis` | Auction insights interpretation |
| `landing-page-audit` | Landing page experience for QS + CRO |

## AI Agent Engineering (10)

Production patterns for building reliable agents.

| Skill | What it does |
|---|---|
| `knowledge-base-injection` | RAG patterns for agent context |
| `entity-memory-management` | Long-lived entity state across sessions |
| `multi-model-routing` | Picking the right model for the task |
| `proactive-intelligence` | Agents that surface insights before being asked |
| `mcp-server-creation` | Building MCP servers (FastMCP, JSON-RPC) |
| `parallel-agent-orchestration` | Fan-out/fan-in patterns |
| `memory-persistence` | Durable agent memory across restarts |
| `continuous-learning` | Online learning from session feedback |
| `token-optimization` | Reducing context cost without losing capability |
| `long-horizon-workflows` | Multi-day agent tasks with checkpoints |

## Claude Mythos (10)

Claude-specific craft.

| Skill | What it does |
|---|---|
| `prompt-architecture` | System prompt + few-shot design |
| `context-engineering` | What goes in context, when, why |
| `anthropic-tool-mastery` | Tool use, structured output, prefill |
| `cognitive-scaffolding` | Chain-of-thought scaffolds |
| `verification-loops` | Self-checking + self-correcting agents |
| `self-healing-agents` | Recovering from tool failures |
| `adversarial-resilience` | Defenses against prompt injection |
| `agent-instinct-system` | Intuition layers for routine tasks |
| `session-archaeology` | Replay + debug agent sessions |
| `multi-harness-portability` | Same skill works in Claude Code, Cursor, Gemini CLI |

## Software Dev (8)

| Skill | What it does |
|---|---|
| `code-review` | Bugs, security, performance, readability |
| `test-driven-development` | TDD discipline with Claude |
| `systematic-debugging` | Root-cause-first debugging |
| `git-worktrees` | Parallel branches without context switching |
| `brainstorming` | Idea expansion + ranking |
| `subagent-driven-development` | Use subagents to parallelize work |
| `writing-plans` | Plan-mode-style implementation plans |
| `executing-plans` | Driving plans to completion |

## Security (4)

| Skill | What it does |
|---|---|
| `agent-security-scanning` | Scan agent configs for risky patterns |
| `codeql-semgrep` | Static analysis pipelines |
| `sandbox-hardening` | Restricting what code execution can do |
| `secret-protection` | Token/secret scanning + rotation |

## Infrastructure (6)

| Skill | What it does |
|---|---|
| `cloudflare-workers` | Edge compute patterns |
| `ci-cd-pipelines` | GitHub Actions + GitLab CI |
| `edge-rendering` | SSR + ISR at the edge |
| `observability` | Logs, metrics, traces |
| `service-discovery` | Service mesh + DNS-based discovery |
| `configuration-management` | 12-factor + secret management |

## Productivity (6)

| Skill | What it does |
|---|---|
| `workflow-orchestration` | Multi-step task automation |
| `batch-processing` | Parallel work over large datasets |
| `knowledge-base-rag` | RAG against your own docs |
| `ai-chat-studio` | Multi-model chat orchestration |
| `low-code-generation` | Scaffolding apps quickly |
| `assistant-presets` | Saved agent configurations |

## Web Frontend (6)

| Skill | What it does |
|---|---|
| `react-best-practices` | Modern React patterns |
| `react-native-guidelines` | RN-specific patterns |
| `view-transitions` | View Transitions API |
| `edge-deployment` | Frontend + edge runtime patterns |
| `composition-patterns` | Component composition over inheritance |
| `web-design-guidelines` | Accessibility + design systems |

## Scientific Research (8)

| Skill | What it does |
|---|---|
| `data-analysis` | EDA + statistical inference |
| `machine-learning` | Train, evaluate, deploy models |
| `bioinformatics` | Sequence analysis, BLAST, variant calling |
| `cheminformatics` | RDKit, molecular descriptors |
| `geospatial-analysis` | GIS, raster + vector workflows |
| `research-methodology` | Experimental design, power analysis |
| `scientific-writing` | LaTeX, citations, figure prep |
| `database-lookup` | UniProt, GenBank, PDB, PubChem queries |

## Media Creative (3)

| Skill | What it does |
|---|---|
| `web-asset-generation` | Logos, favicons, social previews |
| `programmatic-video` | FFmpeg pipelines |
| `ml-model-integration` | Stable Diffusion, Suno, ElevenLabs integration |

## How to add your own skills

Skills are just directories with a `SKILL.md`. Create one at:

```
skills/my-custom-skill/SKILL.md
```

With frontmatter:

```yaml
---
description: One-line description Claude uses to decide when to invoke
---

The body becomes the prompt Claude follows when the skill is invoked.
```

Reload with `/reload-plugins`. Run with `/googleadsagent:my-custom-skill`.
