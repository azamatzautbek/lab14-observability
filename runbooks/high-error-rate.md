# Runbook: HighErrorRate

**Alert:** `HighErrorRate` (severity: page)
**Fires when:** more than 2 % of requests to `lab14-app` return 5xx for 1 minute, and traffic is above 0.5 req/s.

## What it means
Users are getting server errors (mostly `503 database timeout` on `/api/orders`).

## Impact
Part of the orders requests fail. Users see errors; orders may not load.

## What to check (in this order)
1. Grafana → dashboard **lab14 — RED** → panel "Errors — 5xx ratio": how high, since when?
2. Prometheus — which route and status:
   ```promql
   sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
   ```
3. Loki — the error lines and their message:
   ```logql
   {service="lab14-app"} | json | status >= 500
   sum by (status) (count_over_time({service="lab14-app"} | json [5m]))
   ```
4. Take one `request_id` from an error line and follow it:
   ```logql
   {service="lab14-app"} |= "<request_id>"
   ```
5. Was there a recent change (new version, config, chaos switch)?
   ```bash
   docker compose logs lab14-app | grep "chaos changed"
   curl -s localhost:8000/version
   ```

## How to fix
- If caused by a config/release change → roll it back
  (in this lab: `curl -s -X POST "localhost:8000/chaos?error_rate=0"`).
- If the database is slow/unavailable → check the database, restart the app: `docker compose restart lab14-app`.
- Wait for `[RESOLVED] HighErrorRate` in the webhook output.

## Escalate to
Backend on-call developer; if the database is the cause — the DBA / platform team.
