# Production health checks

What tells us production is broken, before a customer does (EA24-1224). The full incident runbook
(who looks, after hours, where to look first) is EA24-1227.

## How a check becomes an alert

1. Upptime (this repo, `.upptimerc.yml`) checks every site **every 5 minutes** from GitHub
   Actions. GitHub can start scheduled runs late, so in practice it is every 5–15 minutes.
2. When a status changes, Upptime rewrites `history/<slug>.yml` and opens or closes a GitHub issue
   here. `history/summary.json` is rewritten about once a day.
3. Workspace reads the history files every 5 minutes (`/api/cron/health-check`) and posts down
   and back-up messages to Slack (#003-update-logs) and by email. See `docs/OPS_ALERTS.md` in
   `easeaccess24-workspace`.

So an outage reaches Slack 5–20 minutes after it starts.

## What "down" and "degraded" mean

- **Down:** the URL didn't answer with a 2xx status (error, timeout or connection failure).
- **Degraded:** it answered 2xx, but slower than the check's `maxResponseTime`.

## Checks

| Check | URL | Down means | Degraded after | Owner (role) |
|---|---|---|---|---|
| EaseAccess24 | `https://www.easeaccess24.com/` | Marketing site not serving | Upptime default | Marketing site dev |
| EaseAccess24 Staging | `https://staging.easeaccess24.com/sign-in` | Platform staging not serving (not customer-facing) | Upptime default | Platform dev |
| Platform | `https://app.easeaccess24.com/sign-in` | Customers can't reach or sign in to the platform (Vercel) | 5 s | Platform dev |
| Crawler API | `https://crawler.easeaccess24.com/health` | Crawler API not running (Vercel) | 5 s | Crawler dev |
| Crawler jobs | `https://crawler.easeaccess24.com/health/jobs` | Critical Trigger.dev jobs (`crawl`, `single-page-scan`, `page-fix`) failing: 3+ failures in the last hour that are at least half of the finished runs | 10 s | Crawler dev |
| Widget script | `https://widget.easeaccess24.com/sdk.js` | The script customers embed isn't served, so the widget is gone from every customer site | 3 s | Widget dev |
| WorkBrain | `https://automation.easeaccess24.com/healthz` | Meeting recordings, Ask and the Slack bot are down (Hetzner). Slack alerts fail too; email still works | 5 s | WorkBrain dev |

`/health` (crawler) and `/healthz` (WorkBrain) only prove the process answers. `/health/jobs`
answers 200 with `"status": "unknown"` when Trigger.dev's own API can't be reached, so Trigger
outages don't page us; they show on Trigger's status page instead.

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
`history/<slug>.yml`, and in Slack. Then remove the site; the back-up message follows.

## Adding or changing a check

Edit `.upptimerc.yml` on `master`. Keep names stable: the name decides the slug, and the slug is
the history file and the Workspace incident key. Add the check to the table above with an owner.
