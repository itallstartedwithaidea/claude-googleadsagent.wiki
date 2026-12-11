# Slash Commands

Seven slash commands. Invoke them as `/googleadsagent:<command>`.

## `/analyze`

Open-ended Google Ads analysis. Pass a free-form prompt as the argument.

```shell
/googleadsagent:analyze My MCC last 30 days — flag campaigns with budget loss > 30% impression share
```

## `/audit`

Comprehensive account audit. Pass account name/ID + scope.

```shell
/googleadsagent:audit Account 1234567890, last 30 days, focus on PMax
```

## `/optimize`

Generate + (optionally) apply optimization recommendations.

```shell
/googleadsagent:optimize Show me the top 10 high-ROI changes for my MCC, preview only.
```

## `/status`

Check the Google Ads connection and list the accounts it can reach.

```shell
/googleadsagent:status
```

## `/login`

Check the connection and, if it isn't set up, walk through creating `~/google-ads.yaml`. See [Authentication](Authentication).

```shell
/googleadsagent:login
```

## `/logout`

Explain how to remove your credentials and revoke access at Google. The plugin keeps no session of its own.

```shell
/googleadsagent:logout
```

## `/switch`

Choose the account for this conversation, by ID or name.

```shell
/googleadsagent:switch 9876543210
```

## How commands work under the hood

Each command is a Markdown file under `commands/` with YAML frontmatter + a prompt body. `$ARGUMENTS` is replaced with whatever the user typed after the command name.

Example — [`commands/audit.md`](https://github.com/itallstartedwithaidea/claude-googleadsagent/blob/main/commands/audit.md):

```markdown
---
description: Google Ads account audit
---

You are a senior Google Ads strategist. Audit the account specified in <user_request>.

<user_request>
$ARGUMENTS
</user_request>

Follow Buddy's CEP and Filter-First Architecture. Output:
1. Account health score (A–F)
2. Top 5 issues by impact
3. Top 5 opportunities
4. Recommended next actions
```

## Adding your own commands

Drop a Markdown file in `commands/`:

```yaml
---
description: My custom command
---

The prompt body. Use $ARGUMENTS for user input.
```

Reload with `/reload-plugins`. Run with `/googleadsagent:my-command`.
