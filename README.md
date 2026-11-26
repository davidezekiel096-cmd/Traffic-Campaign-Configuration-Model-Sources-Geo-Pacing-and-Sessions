# Traffic Campaign Configuration Model: Sources, Geo, Pacing and Sessions

A reference model for describing, validating and reviewing paid website traffic test campaigns as structured configuration. Parameter ranges follow [Serplify's website traffic product](https://serplify.io/buy-website-traffic/), which offers traffic as a testing and visibility tool.

Scope: readiness testing. Out of scope: audience growth, ranking manipulation and any reporting of test sessions as reach.

---

## Configuration Schema

| Field | Type | Allowed values / range |
|---|---|---|
| `purpose` | enum | `analytics_check`, `event_check`, `performance_check`, `baseline` |
| `total_visits` | int | > 0 |
| `daily_cap` | int | > 0, <= total_visits |
| `schedule` | enum | `even_24h`, `front_load_mornings`, `pause_weekends` |
| `sources` | map | `google`, `bing`, `facebook`, `x`, `reddit`, `pinterest`, `linkedin`, `youtube`, `referral_blogs_forums` |
| `geo.countries` | map | 190+ ISO country codes, weights sum to 1 |
| `geo.us_states` | list | Optional |
| `geo.cities` | list | Optional (confirm scope with provider) |
| `devices` | map | `mobile`, `desktop`, `tablet`, weights sum to 1 |
| `session_duration_s` | int | 0 to 240+ |
| `pages_per_visit` | int | >= 1 |
| `annotate` | bool | Must be `true` |

---

## Example Configuration

```yaml
campaign:
  purpose: analytics_check
  total_visits: 3000
  daily_cap: 750
  schedule: even_24h
  sources:
    google: 0.45
    bing: 0.05
    linkedin: 0.25
    reddit: 0.10
    referral_blogs_forums: 0.15
  geo:
    countries: {US: 0.7, CA: 0.3}
    us_states: [TX, FL]
  devices: {mobile: 0.4, desktop: 0.55, tablet: 0.05}
  session_duration_s: 120
  pages_per_visit: 3
  annotate: true
```

---

## Validation Rules

```python
VALID_PURPOSES = {"analytics_check","event_check","performance_check","baseline"}

def validate(c, expected_daily_real_visits):
    errors = []
    if c["purpose"] not in VALID_PURPOSES:
        errors.append("purpose must be a testing purpose")
    if abs(sum(c["sources"].values()) - 1) > 0.01:
        errors.append("source weights must sum to 1")
    if abs(sum(c["geo"]["countries"].values()) - 1) > 0.01:
        errors.append("country weights must sum to 1")
    if abs(sum(c["devices"].values()) - 1) > 0.01:
        errors.append("device weights must sum to 1")
    if c["daily_cap"] > max(100, 3 * expected_daily_real_visits):
        errors.append("daily cap not proportional to real audience")
    if not c["annotate"]:
        errors.append("test must be annotated in analytics")
    return errors
```

The proportionality rule reflects Serplify's own recommendation to keep volume proportional to a site's real audience size.

---

## Cost Function

```python
PRICE_PER_VISIT = 0.002   # USD, $2 per 1,000 visits, delivered visits only

def estimated_cost(c, free_balance=1.00):
    gross = c["total_visits"] * PRICE_PER_VISIT
    return max(0.0, gross - free_balance)

# 3,000 visits -> $6.00 gross; $5.00 after the $1 free balance
```

| Visits | Gross | After $1 free balance |
|---|---|---|
| 500 | $1.00 | $0.00 |
| 3,000 | $6.00 | $5.00 |
| 10,000 | $20.00 | $19.00 |

Billing applies only to delivered visits, never impressions.

---

## Delivery Timeline

```
t = 0         campaign launched
t < ~5 min    first sessions (typical)
day 1..N      sessions delivered per schedule, capped by daily_cap
end           total_visits reached or campaign stopped
```

| Schedule | Behavior |
|---|---|
| `even_24h` | Spread evenly across the day |
| `front_load_mornings` | Weighted toward mornings |
| `pause_weekends` | No delivery Saturday and Sunday |

---

## Session Model

| Property | Serplify description |
|---|---|
| Client | Real Chrome browsers |
| Network | Residential IPs, varied |
| Behavior | Human session patterns; scrolls and moves between pages |
| Duration | Configurable, 0s to 4m+ |
| Depth | Configurable pages per visit |
| Analytics | Designed to register in GA-style reports with matching referrers and geo |
| Sample metrics | 2m 18s median session, 3.1 pages, 46% bounce (illustrative only) |

---

## Review Model

```python
def review(config, analytics, logs):
    return {
        "sessions_present": analytics.sessions(config.window) > 0,
        "source_mix_ok":    close(analytics.source_mix(), config.sources),
        "geo_ok":           close(analytics.country_mix(), config.geo.countries),
        "device_ok":        close(analytics.device_mix(), config.devices),
        "duration_ok":      near(analytics.median_duration(), config.session_duration_s),
        "events_ok":        analytics.events_per_action() == 1,
        "errors_ok":        logs.new_error_rate() < THRESHOLD,
    }
```

---

## Troubleshooting Matrix

| Review failure | Likely cause | Fix |
|---|---|---|
| `sessions_present = False` | Tag missing, blocked or consent-gated | Check tag placement and consent configuration |
| `source_mix_ok = False` | Redirects stripping referrers | Review redirect chain and referrer policy |
| `geo_ok = False` | Property filters or IP settings | Review analytics property configuration |
| `device_ok = False` | Responsive layout or tag issue on one device class | Test tags per device type |
| `duration_ok = False` | Single-page site or early session timeout | Review session timeout and page structure |
| `events_ok = False` | Duplicate or missing triggers | Audit tag manager triggers |
| `errors_ok = False` | Server limits | Profile, cache and re-test |

---

## Versioning Test Configs

```
tests/
  2026-12-01_analytics_check.yaml
  2026-12-01_analytics_check.review.json
  2026-12-08_rerun_after_fix.yaml
  2026-12-08_rerun_after_fix.review.json
```

Keeping each configuration and its review together makes it easy to explain later why a given date range was excluded from baselines.

---

## Guardrails

| Guardrail | Reason |
|---|---|
| Testing purposes only | Test sessions do not convert or rank |
| Proportional volume | Keeps reports interpretable |
| Daily cap required | Prevents spikes |
| Annotation required | Separates test data from audience data |
| No ad-supported pages | Avoids invalid ad activity |
| No third-party reach claims | Test sessions are not an audience |

---

## Provider Statements Relevant to the Model

| Statement | Source |
|---|---|
| Testing and visibility tool | Serplify traffic page |
| Doesn't promise conversions or rankings | Serplify traffic page |
| Only delivered visits billed | Serplify traffic page |
| Most campaigns start within five minutes | Serplify FAQ |
| Same-day human support | Serplify traffic page |

---

## Notes for Teams That Buy Web Traffic

- Store each config file alongside its analytics annotation.
- Treat the config as the source of truth when interpreting results.
- Re-run a short test after fixing any failed checks.
- For how to buy website traffic step by step, see the companion launch-testing workflow.

---

## After Validation

Passing the review means the site is ready. Getting real web traffic still depends on SEO, content, social, email and targeted advertising. To get website traffic that grows a project, those channels take over from here.

Reference: [Serplify website traffic](https://serplify.io/buy-website-traffic/).
