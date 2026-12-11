# Background Monitors

Monitors are background processes Claude Code starts automatically when the plugin is active. They run for the lifetime of the Claude Code session and emit notifications when something interesting happens.

## `google-ads-anomaly-watch`

**Polls every**: 15 minutes (configurable via `GOOGLEADSAGENT_MONITOR_INTERVAL_MS`)

**Reads from**: the Google Ads API, read-only, with the same credentials as the `google-ads` server

**Needs**: `GOOGLE_ADS_CUSTOMER_ID`, the account to watch. Without it the monitor stays off.

**Compares**: yesterday with the seven days before it

**Surfaces**:

- CPA spike > 20% vs the prior 7 days
- CTR drop > 15% vs the prior 7 days
- Zero-conversion spend over 50 in the account's currency yesterday
- Budget-limited campaigns with > 80% impression share lost to budget
- Disapproved ads (any)

Each problem is reported once per day per session as a Claude Code notification. The monitor says nothing when it finds nothing. The thresholds are in `RULES` at the top of the script.

## Choosing the account

```bash
export GOOGLE_ADS_CUSTOMER_ID=1234567890   # a client account, not a manager account
```

## Disabling

```bash
export GOOGLEADSAGENT_DISABLE_MONITOR=1
```

## Configuring the poll interval

```bash
export GOOGLEADSAGENT_MONITOR_INTERVAL_MS=300000   # 5 min
```

## Custom monitors

Drop another entry into `monitors/monitors.json`:

```json
[
  {
    "name": "budget-alert",
    "command": "node ${CLAUDE_PLUGIN_ROOT}/monitors/budget-alert.js",
    "description": "Alerts when MTD spend > 80% of monthly budget"
  }
]
```

Each stdout line your script emits becomes a notification.

## Implementation source

The default anomaly watcher follows the same idea as [`google_ads_anomoly_detection_script`](https://github.com/itallstartedwithaidea/google_ads_anomoly_detection_script).

Source: [`monitors/anomaly-watch.js`](https://github.com/itallstartedwithaidea/claude-googleadsagent/blob/main/monitors/anomaly-watch.js)
