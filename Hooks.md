# Hooks

Two safety hooks ship with the plugin.

## `PreToolUse`: `validate-gaql`

**Triggers on**: the `google-ads` server's `execute_gaql` tool.

**Checks that the query**:

- Starts with `SELECT`
- Has a `FROM` clause
- Is under 10,000 characters

**If not**: the call is blocked and Claude is told why. Queries that pass still go through Claude Code's normal permission prompt.

## `PostToolUse`: `audit-log`

**Triggers on**: every `google-ads` and `ad-creative` tool call. Other Claude Code tools are not logged.

**Log location**: `~/.claude/logs/googleadsagent.log`

**Log format**: one JSON object per line, with the time, tool, customer ID and, for write tools, whether the change was confirmed. Query text and other arguments are not logged.

```json
{"ts":"2026-05-21T10:42:11.000Z","tool":"mcp__plugin_googleadsagent_google-ads__update_campaign_status","customer":"1234567890","confirmed":false}
```

## Customizing hooks

Hooks live at `hooks/hooks.json` plus the JS scripts that implement them. Test changes with `claude --plugin-dir`, and run `node --test tests/*.test.js`.

The Claude Code hook format is documented at [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks).

## Disabling hooks

To disable the audit logger (e.g., for performance):

```bash
export GOOGLEADSAGENT_DISABLE_AUDIT=1
```

To disable the GAQL validator (not recommended):

```bash
export GOOGLEADSAGENT_DISABLE_GAQL_VALIDATOR=1
```

## Adding more hooks

Edit `hooks/hooks.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__.*google-ads__generic_mutate",
        "hooks": [
          {
            "type": "command",
            "command": "node ${CLAUDE_PLUGIN_ROOT}/hooks/confirm-mutation.js"
          }
        ]
      }
    ]
  }
}
```

The `matcher` is a regex against the full tool name. Tools from this plugin are named `mcp__plugin_googleadsagent_<server>__<tool>`.
