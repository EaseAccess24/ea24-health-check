# Production health checks

What tells us production is broken, before a customer does (EA24-1224). The full incident runbook
(who looks, after hours, where to look first) is EA24-1227.

## How a check becomes an alert

1. Upptime (this repo, `.upptimerc.yml`) checks every site **every 5 minutes** from GitHub
   Actions. GitHub can start scheduled runs late, so in practice it is every 5–15 minutes.
2. When a status changes, Upptime rewrites `history/<slug>.yml` (with a new `lastUpdated`),
   regenerates `history/summary.json`, and opens or closes a GitHub issue here. `summary.json`
   is also regenerated once a day.
3. Workspace reads the history files every 5 minutes (`/api/cron/health-check`) and posts down
   and back-up messages to Slack (#003-update-logs) and by email. See `docs/OPS_ALERTS.md` in
   `easeaccess24-workspace`.

So an outage reaches Slack 5–20 minutes after it starts.

## What "down" and "degraded" mean

- **Down:** the URL didn't answer with a 2xx or 3xx status (Upptime's defaults), or the request
  failed or timed out. A redirect counts as up.
- **Degraded:** it answered, but slower than the check's `maxResponseTime` (Upptime's default is
  60 s). Workspace alerts on degraded as well as down, so the thresholds are set well above
  normal response times.

## Checks

| Check (slug) | URL | Down means | Degraded after | Owner (role) |
|---|---|---|---|---|
| EaseAccess24 (`ease-access24`) | `https://www.easeaccess24.com/` | Marketing site not serving | 60 s | Marketing site dev |
| EaseAccess24 Staging (`ease-access24-staging`) | `https://staging.easeaccess24.com/sign-in` | Platform staging not serving (not customer-facing) | 60 s | Platform dev |
| Platform (`platform`) | `https://app.easeaccess24.com/sign-in` | Customers can't reach or sign in to the platform (Vercel) | 10 s | Platform dev |
| Crawler API (`crawler-api`) | `https://crawler.easeaccess24.com/health` | Crawler API not running (Vercel) | 10 s | Crawler dev |
| Crawler jobs (`crawler-jobs`) | `https://crawler.easeaccess24.com/health/jobs` | Critical Trigger.dev jobs are failing, or the check itself is misconfigured (see below) | 15 s | Crawler dev |
| Widget script (`widget-script`) | `https://widget.easeaccess24.com/sdk.js` | The script customers embed isn't served, so the widget is gone from every customer site | 10 s | Widget dev |
| WorkBrain (`workbrain`) | `https://automation.easeaccess24.com/healthz` | Meeting recordings, Ask and the Slack bot are down (Hetzner). Slack alerts fail too; email still works | 10 s | WorkBrain dev |

`/health` (crawler) only proves the process answers. `/healthz` (WorkBrain) also checks its
Postgres, Redis, storage (writable, enough free space) and media tools (ffmpeg); any of these
failing answers 500, so WorkBrain can show as down while the Slack bot still posts. Its log says
which check failed.

### Crawler jobs (`/health/jobs`)

The crawler looks at runs of `crawl`, `single-page-scan-batch` and `page-fix` **created** in the
last hour (Trigger.dev filters by creation time, so a run queued earlier that fails now isn't
counted). It counts failures (up to 250) and, only if there are 5 or more, enough completed runs
to tell whether failures are at least half. `single-page-scan` is left out on purpose: it runs the
public website checker, where URLs people type (dead, private, behind bot protection) fail runs.

| Answer | HTTP | Means |
|---|---|---|
| `ok` | 200 | Fewer than 5 failed runs, or fewer than half of finished runs failed |
| `failing` | 503 | 5+ failed runs (`FAILED`, `CRASHED`, `SYSTEM_FAILURE`, `TIMED_OUT`) that are at least half of the finished runs |
| `unknown` | 200 | Trigger.dev didn't answer within 5 s or answered with an error (429, 5xx), or more than 250 runs both failed and completed so the share can't be judged. Each case is logged in Vercel (`[health/jobs]`). Trigger's own outages show on its status page, not as a page to us |
| `misconfigured` | 503 | `TRIGGER_SECRET_KEY` is missing or refused, so the check can't work |

Possible false positive: one customer's site can fail several `crawl` or `page-fix` runs in a quiet
hour. Check which site the failed runs belong to in Trigger.dev before treating it as a platform
outage.

Not detected: runs that never start (a stuck queue or broken worker deploy leaves them `QUEUED`),
which count as neither failed nor completed. The Trigger.dev deployment-failure alert below covers
part of this.

## What the HTTP checks can't see

These are set in each tool's dashboard, not here:

- **Vercel deployment failed** (platform, crawler, Workspace): Vercel → team settings →
  Notifications → "Deployment failed", by email to the developers, or the Vercel Slack app to
  #003-update-logs.
- **Trigger.dev deployment failed / task run failed**: Trigger.dev → project → Alerts → add
  email or Slack alerts for "Deployment failure" and, if wanted, "Task run failure" on
  production.
- **Application errors** (5xx bursts inside a page that still loads, widget errors in
  customers' browsers): not covered yet. The proposal is Sentry (free Developer plan) for
  platform and crawler, with the widget sending sampled client errors only. It needs a decision
  before anything is added.

## Testing a check

To prove the chain end to end, add a temporary site whose URL always fails (for example
`https://app.easeaccess24.com/this-page-does-not-exist`), push to `master`, and wait for the next
Uptime CI run. Within ~20 minutes it should show as down here, as a GitHub issue, in
`history/<slug>.yml`, and in Slack. Then change the same site's URL to one that works (for example
`https://app.easeaccess24.com/sign-in`) and wait for the back-up message in Slack. Only then
remove the site: removing a check that is down leaves its Workspace incident open, because the
incident only closes on an "up" reading.

## Adding or changing a check

Edit `.upptimerc.yml` on `master`. Give new checks an explicit `slug:` and never change it: the
slug is the history file and the Workspace incident key. Remove a check only while it is up (see
above). Setup CI runs on any branch that changes `.upptimerc.yml` and commits live
status (`history/`, `api/`, `graphs/`, `README.md`) to that branch; restore those to `master`'s
version before merging, so a branch's readings never land on `master`. Add the check to the table above with an
owner. A new check that answers non-2xx/3xx from the start will alert on the first run, so add it
only once its URL works in production.
