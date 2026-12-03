# Runbook: AppDown

**Alert:** `AppDown` (severity: page)
**Fires when:** Prometheus cannot scrape `lab14-app` (`up == 0`) or there is no target at all (`absent(up)`) for 30 s.

## What it means
The application is not running or not reachable. While it fires, `HighErrorRate` and `HighLatencyP95` are inhibited — they are only symptoms.

## Impact
The service is completely unavailable to all users.

## What to check (in this order)
1. Prometheus → Status → Target health: is `lab14-app` DOWN? What error is shown?
   ```promql
   up{job="lab14-app"}
   ```
2. Is the container running?
   ```bash
   docker compose ps lab14-app
   ```
3. Its last logs (crash, traceback, OOM):
   ```bash
   docker compose logs --tail=50 lab14-app
   ```
   ```logql
   {service="lab14-app"}
   ```
4. Does it answer locally?
   ```bash
   curl -s localhost:8000/healthz
   ```

## How to fix
- Container stopped → `docker compose start lab14-app`
- Container crashing → read the logs, roll back the last change, `docker compose up -d --build lab14-app`
- Check: target is UP again, `[RESOLVED] AppDown` in the webhook output.

## Escalate to
Backend on-call developer; if the host/Docker itself is down — the platform / infrastructure team.
