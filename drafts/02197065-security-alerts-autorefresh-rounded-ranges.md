---
title: Security Alerts auto-refresh stalls for Today and rounded ranges
summary: On Security > Alerts, the auto-refresh countdown runs but no alerts query is sent when the time range is Today, This week, This month or This year. Fixed in Kibana 9.5.8.
template: SUPPORT_KNOWN-ISSUE
category: known_issue
products: Elastic Security, Kibana
versions: 9.5
fixed_versions: 9.5.8
platforms: Elastic Cloud Hosted, Self-managed
---

### Issue Description

On **Security > Alerts**, auto-refresh is enabled (date picker > **Refresh every**, for example 10 seconds). The countdown ticks down and restarts as expected, but no search request is sent. The alerts table, summary charts and the "Updated X seconds ago" label stay stale until the user clicks **Refresh** or reloads the page. Manual **Refresh** works.

The behavior depends on the selected time range:

- Affected: quick ranges whose start and end are the same rounded expression (for example `now/d` to `now/d` for **Today**, or `now/w` to `now/w` for **This week**): **Today**, **This week**, **This month** and **This year**.
- Not affected: ranges that end at `now`, such as **Last 15 minutes**, **Last 24 hours** and **This week until now**. These refresh on every tick.

**Today** is the default range on the Alerts page, so most users who leave the page open with auto-refresh on will hit this.

#### How to confirm

1. Open **Security > Alerts**, set auto-refresh to 10 seconds, open the browser DevTools Network tab and filter on `privateRuleRegistryAlertsSearchStrategy`.
2. With **Last 15 minutes**, a request is sent on every tick and the `@timestamp` range in the request moves forward by about 10 seconds each time (`gte` and `lte` both advance).
3. With **Today**, no request is sent on any tick. Clicking **Refresh** sends one, and its `gte` and `lte` are the fixed start and end of the day.

### Environment

- Elastic Security (Kibana), Security > Alerts page.
- Reproduced on Kibana 9.5.6 on Elastic Cloud Hosted and reported on self-managed Kibana 9.5.6 (Ubuntu 24.04, apt install). The reporter saw it in Chromium, Chrome, Edge and Firefox.
- The reporter saw no console errors.

### Cause

This is a Kibana bug in the Security Solution search bar. On each auto-refresh tick, the search bar's refresh handler only writes the selected time range back to the page state. For a rounded range such as **Today** (`now/d` to `now/d`), the start and end resolve to the same values on every tick, so the state does not change and the alerts query is never re-run. The countdown keeps ticking regardless, which makes the page look as if it is refreshing. The manual **Refresh** button goes through a different code path, which is why it still works.

The same shared search bar is used on other Security pages, so the same behavior can occur wherever one of these ranges is selected on a page that uses it.

This is not the dashboard embeddable issue described in [Auto-refresh does not refresh Alerts UI or Observability Dashboards](https://support.elastic.co/knowledge/44c2d603), which affects the Alerts table embedded in a dashboard and was fixed in 9.5.0.

### Workaround

Use a time range that ends at `now`, so the range moves on every tick:

- Use **Last 24 hours** instead of **Today**.
- Use **This week until now** instead of **This week**.
- If you need exactly "today so far", use a custom range of `now/d` to `now`.

Note that **Last 24 hours** is a rolling window and does not match calendar-day boundaries. Alternatively, click **Refresh** manually.

### Resolution

Fixed in Kibana by [elastic/kibana#309359](https://github.com/elastic/kibana/pull/309359) ("Refetch queries on auto-refresh for rounded time ranges"), merged on 2026-12-04. The refresh handler now compares the resolved range with the one already in state and re-runs the queries when they are the same. Ranges that move are unchanged.

The pull request is backported to the 9.5 branch and is labeled for **9.5.8**. At the time of writing, 9.5.8 has not been released. Upgrade to 9.5.8 or later once it is available. The pull request is also labeled for 9.4.11, 9.6.1 and 9.7.0, and has backport pull requests to 9.4, 9.6 and 8.19.

### References

{elastic-private-context}
Internal Links (GitHub/SDH/Case number):
- Support case: 02197065
- SDH: https://github.com/elastic/sdh-security-team/issues/1904 (Engineering confirmed the cause and the fix in 9.5.8)
- Related case with the same symptom on 9.5.5, closed without a root cause: 02170414
- Different bug, same family (dashboard embeddable): https://github.com/elastic/sdh-kibana/issues/6254
- The customer did not confirm the fix or the workaround before the case was resolved. Affected versions other than 9.5.6 were not tested, and the version that introduced the regression is unknown.
{/elastic-private-context}

- Kibana issue: [elastic/kibana#306624](https://github.com/elastic/kibana/issues/306624)
- Fix: [elastic/kibana#309359](https://github.com/elastic/kibana/pull/309359)
- Backport to 9.5: [elastic/kibana#309449](https://github.com/elastic/kibana/pull/309449)
- Related KB: [Auto-refresh does not refresh Alerts UI or Observability Dashboards](https://support.elastic.co/knowledge/44c2d603)
