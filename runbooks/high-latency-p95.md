# Runbook: HighLatencyP95

**Alert:** `HighLatencyP95` (severity: ticket)
**Fires when:** the p95 request latency of `lab14-app` is above 0.5 s for 1 minute.

## What it means
5 % of requests are slower than 0.5 s. Not an outage, but users feel it.

## What to check
1. Grafana → "Duration — p50 / p95" and "p95 by route": which route is slow?
   ```promql
   histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))
   ```
2. Slow requests in Loki:
   ```logql
   {service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"
   ```
3. Recent change? (`chaos changed` lines, new version)

## How to fix
Roll back the change (in this lab: `curl -s -X POST "localhost:8000/chaos?slow_ms=0"`), check the database / dependencies.

## Escalate to
Backend developer during working hours (ticket, not a page).
