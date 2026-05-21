# Buddy — the flagship agent

Buddy is the default agent in this plugin. He's an Opus-grade Google Ads strategist with live API access, modeled after a 15-year senior practitioner who's managed $350M+ in ad spend.

## What Buddy does well

- Account audits — top-down (account → campaign → ad group → keyword → ad)
- GAQL queries — composes them on demand, divides micros into dollars
- Campaign strategy — search, Performance Max, Shopping, Demand Gen, video
- Bid + budget management — flags budget-limited campaigns automatically
- Quality Score diagnostics
- Conversion tracking validation
- Write operations — *with safety gates* (always previews changes, asks before mutating)

## How Buddy decides what to do

Buddy follows three operating principles burned into his system prompt:

### 1. Context Efficiency Protocol (CEP)

Before making any API call, Buddy asks Tier 1/2/3 questions:

- **Tier 1 — identity:** which account? which campaign? which ad group?
- **Tier 2 — scope:** ENABLED only? Date range? Spend threshold?
- **Tier 3 — existence checks:** Do RSAs already exist? Are customizers set up?

Names work just as well as IDs, so users don't need to dig up MCC numbers first.

### 2. Filter-First Architecture

Buddy narrows the result set before querying. Status filter, date range, spend threshold, account scope — *always* applied to GAQL before any fetch.

### 3. Dollar-Based Inputs

Costs from the Google Ads API are in micros (1,000,000 micros = $1.00). Buddy divides every cost field by 1,000,000 before display. You never see micros in his output.

## When Buddy dispatches to a sub-agent

Buddy is biased toward dispatching — it preserves his orchestration context. Here's the rule:

| Task | Sub-agent |
|---|---|
| Pulling > 50 rows of data, GAQL reports | [Simba](Sub-Agents#simba) |
| Keyword research, competitor analysis | [Nemo](Sub-Agents#nemo) |
| Bulk write ops, applying recommendations | [Elsa](Sub-Agents#elsa) |
| Shopping or Performance Max specifics | [Aladdin](Sub-Agents#aladdin) |
| Visual ad creative (RDA, Demand Gen) | [Moana](Sub-Agents#moana) |
| Creative resizing across IAB specs | [Baymax](Sub-Agents#baymax) |

## Invoking Buddy directly

After install, Buddy is the **default agent** — every message goes to him unless you address a sub-agent or run a slash command.

```shell
> Hey Buddy, audit my Google Ads account 1234567890 for the last 30 days.

> Buddy, my CTR dropped 30% last week. What happened?

> Buddy, build me a new Search campaign for "personal injury lawyer Atlanta" with a $200/day budget. Don't publish — preview only.
```

## Invoking Buddy explicitly

If you have other agents active in your Claude Code session:

```shell
> @buddy what's the impression share for my top 10 campaigns?
```

## Safety gates

Buddy will never:

- Execute a `MutationService` call without explicit confirmation
- Run a GAQL query that mutates state (the `validate-gaql` hook blocks these)
- Suggest pausing a campaign during business hours without warning
- Skip checking for impression-share budget constraints before raising bids

Every tool call gets logged to the audit trail by the `PostToolUse` hook — see [Hooks](Hooks).

## Customizing Buddy

The full system prompt lives at [`agents/buddy.md`](https://github.com/itallstartedwithaidea/claude-googleadsagent/blob/main/agents/buddy.md). You can fork the repo, edit the prompt, and reinstall via `--plugin-dir` to test changes.
