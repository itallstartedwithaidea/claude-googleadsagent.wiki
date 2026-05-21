# Hooks

Two safety hooks ship with the plugin.

## `PreToolUse` — `validate-gaql`

**Triggers on**: any tool call matching `run_gaql`.

**Runs**: `node ${CLAUDE_PLUGIN_ROOT}/hooks/validate-gaql.js`

**Purpose**: Validates GAQL queries before execution to prevent write operations from sneaking through read-only contexts. GAQL is read-only by design, but `UPDATE`/`DELETE` patterns can appear if Buddy mis-routes a request. This hook catches them.

**What it checks**:

- Query starts with `SELECT` (no `UPDATE`/`DELETE`/`INSERT`)
- No nested write operations
- Query length is reasonable (< 10KB)
- Required `FROM` clause present
- `WHERE` filters reference allowed fields

**On failure**: The tool call is blocked with an error message explaining why.

## `PostToolUse` — `audit-log`

**Triggers on**: all tool calls (`matcher: ".*"`).

**Runs**: `node ${CLAUDE_PLUGIN_ROOT}/hooks/log-tool-call.js`

**Purpose**: Logs every tool call to a local audit trail. Useful for:

- Reviewing what Buddy did across a session
- Debugging unexpected behavior
- Compliance (proof of what the agent touched)

**Log location**: `~/.claude/plugins/cache/<marketplace>/googleadsagent/<sha>/.audit.log`

**Log format**: JSON Lines (one event per line):

```json
{"ts":"2026-05-21T10:42:11Z","tool":"google-ads.run_gaql","args":{...},"result_summary":"122 rows returned"}
```

## Customizing hooks

Hooks live at `hooks/hooks.json` plus the JS scripts that implement them. Edit and re-install via `--plugin-dir` to test changes.

The Claude Code hook format is documented at [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks). Key points:

- Hooks receive tool input/output as JSON on stdin
- Exit code 0 allows the tool call; non-zero blocks it
- stdout is surfaced to Claude as additional context
- stderr is logged but not surfaced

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
        "matcher": "google-ads.mutate.*",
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

The `matcher` is a regex against the tool name. Use `".*"` to match all tools.
