# Tracking Trends with a Dashboard

The `push` command sends analysis snapshots to a central dashboard server for historical tracking and team-wide views.

## Quick version

```bash
conscience push --repo your-org/your-repo --project . --endpoint https://your-dashboard.example.com
```

## Setup

Configure the endpoint once, then `push` uses it automatically:

**Option 1: Environment variable**
```bash
export CONSCIENCE_DASHBOARD_URL=https://your-dashboard.example.com
```

**Option 2: Config file** (`~/.conscience/config.toml`)
```toml
[dashboard]
endpoint = "https://your-dashboard.example.com"
api_key = "your-api-key"
```

**Option 3: CLI flag** (overrides both)
```bash
conscience push --endpoint https://your-dashboard.example.com
```

## What gets pushed

The `push` command runs the same analysis as `examine` and sends the full `EthicalAnalysis` payload (signals, scorecard, reflections) plus session metadata (session count, output tokens, period days) to the dashboard endpoint as JSON.

If an API key is configured, it's sent as a Bearer token in the Authorization header.

## Dashboard server

The [conscience-dashboard](https://github.com/subversivesoftwareorg/conscience-dashboard) project provides a web UI for viewing pushed analyses with:
- Project detail pages with scorecard, signal timeline, and reflection log
- Trend charts for signal counts and token usage over time
- Cross-project comparison views

## Related

- [[Command Reference]] — full `push` flags
- [[Configuration]] — dashboard endpoint and API key
