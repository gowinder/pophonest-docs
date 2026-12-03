# PopHonest architecture notes

For WordPress developers who want to know what the plugin actually does before installing it. Every
claim below maps to code in the free plugin (WordPress.org, v0.3.0). *(Last verified: 2026-12-03.)*

---

## 1. Storage: three tables, no option bloat

The plugin creates three tables with `dbDelta()` on activation, not a pile of `wp_options` rows:

| Table | Columns | Purpose |
|---|---|---|
| `{prefix}pophonest_campaigns` | `id`, `name`, `type`, `status`, `template`, `settings` (longtext), `created_at`, `updated_at` | one row per popup / bar / inline form; all trigger, targeting and form-field config lives in the single `settings` JSON blob |
| `{prefix}pophonest_leads` | `id`, `campaign_id`, `email`, `name`, `fields` (longtext), `page_url`, `referrer`, `ip_hash`, `created_at`, plus `sync_*` columns | one row per captured lead |
| `{prefix}pophonest_stats` | `id`, `campaign_id`, `stat_date`, `views`, `submits`, `clicks` | **one row per campaign per day**, no per-visit rows |

Two design decisions matter here:

- Campaign configuration is one JSON blob rather than a normalised option-per-field set, so a campaign
  is a single row read/write and `wp_options` never accumulates autoloaded keys.
- The leads table keeps `ip_hash` (a `wp_hash()` of the address), never the address itself, and does
  not store the user agent.

### Schema upgrades without downtime

`dbDelta()` only adds what is missing, so bumping the DB version is enough to give an existing install a
new column. 0.3.0 uses exactly that to add `clicks` to the stats table: the stored `pophonest_db_version`
option is compared against the code constant, and when they differ `install_schema()` runs and the new
version is written back. Existing rows keep their values and the new column defaults to `0` — no
migration script, no table lock, no re-import.

## 2. Aggregated statistics: one upsert per event, one row per day

The stats table has `UNIQUE KEY campaign_date (campaign_id, stat_date)`. Every view, click and submit is
a single statement:

```sql
INSERT INTO {prefix}pophonest_stats (campaign_id, stat_date, views, submits, clicks)
VALUES (%d, %s, %d, %d, %d)
ON DUPLICATE KEY UPDATE views = views + %d;   -- or submits / clicks
```

Why this shape:

- **Constant row count.** 100 campaigns × 365 days is ~36,500 rows per year regardless of traffic. A
  log-per-view design instead grows with pageviews, which is what turns "lightweight analytics" into a
  200 MB table on a real site.
- **No write amplification on read-heavy pages.** Each event is one statement against one indexed row.
- **Reporting is a SUM.** Daily totals, per-campaign totals and rates (`submits/views`, `clicks/views`)
  are `SELECT ... SUM()` over a date range, which stays fast for years.
- **No PII in this table.** No IP, no URL, no referrer, no session, no user agent. Deleting every lead
  leaves the counters intact, and a stats row cannot identify a person.

The trade-off, stated plainly: you cannot answer "which URL converted best yesterday" from the stats
table alone. That question is answered from the leads table, which does store `page_url` per lead. We
chose small-and-anonymous over queryable-per-visit, because the second option is how popup SaaS
justifies billing you per pageview in the first place.

## 3. Conditional enqueue and client-side rule deferral

### 3.1 Nothing loads unless a campaign can match

`should_load_assets()` returns true only when either

1. at least one active campaign matches the current request (after server-side targeting), or
2. the post content contains the `[pophonest_inline]` shortcode.

Otherwise the three assets are never enqueued. That is what makes the "0 bytes on unrelated pages"
claim checkable rather than marketing: a page with no campaign has no PopHonest request in the network
panel at all. A shortcode that appears outside the main content (widget, block template) is caught by a
fallback enqueue pass so the inline form still renders.

Actual payload, gzip:

| Asset | Raw | Gzip |
|---|---|---|
| `pophonest.js` | 24,172 B | 7,135 B |
| `pophonest.css` | 8,836 B | 2,451 B |
| `templates.css` | 7,601 B | 1,661 B |
| total | 40,609 B | **11,247 B** |

The script is enqueued in the footer with **no dependencies** — not even jQuery.

### 3.2 Page caches: defer device and visitor rules to the browser

A full-page cache serves one HTML document to every visitor. Any rule of the form "show this only to
mobile visitors" or "hide this from returning visitors" would therefore be wrong for most of them if it
were decided in PHP.

The plugin splits targeting into two groups:

- **Server-side, cache-safe:** campaign status, page/post targeting, schedule windows, and the
  shortcode placement. These produce identical output for every visitor of a given URL, so caching them
  is correct.
- **Deferred to the client:** viewport class (`<768px` mobile, `<1024px` tablet, else desktop) and the
  new-vs-returning flag. These are evaluated in `pophonest.js` after load.

The visitor flag is a first-party cookie (`pophonest_seen`) set on first display, with a configurable
lifetime. Its state is read at the top of the script, before anything writes to it, so the "is this a
returning visitor" answer is not corrupted by the current page view.

Storage falls back in three steps: **`localStorage` → first-party cookie → in-memory**. The in-memory
tier means private browsing or a storage-blocking extension degrades to "the frequency cap applies only
within this page view" instead of throwing and breaking the popup.

Consequence: one cached HTML document is correct for every visitor, and a cache purge is never needed
because a popup's device rule changed. The cost is a client-side evaluation pass of a few hundred bytes
of work — cheaper than a cache miss.

## 4. Local anti-spam, four layers, zero external requests

`class-pophonest-rest.php` guards the lead endpoint in this order:

| Layer | Implementation | Behaviour |
|---|---|---|
| 1. Honeypot | hidden field `ph_website` | non-empty → success payload, nothing stored |
| 2. Minimum fill time | `elapsed_ms` measured from display, threshold `pophonest_min_submit_ms` = **1200 ms** | below threshold → success payload, nothing stored |
| 3. Rate limit | fixed-window transients keyed by `wp_hash()` of the client IP: 60 views/min, 30 clicks/min, 10 leads/10 min | over limit → rejected |
| 4. De-duplication | same email + same campaign inside `pophonest_lead_dedup_window` = **24 h** | accepted but not stored twice |

Plus a consent gate: when a campaign enables the consent checkbox, the endpoint rejects a submission
without `consent: true`, and the lead row records the consent timestamp and label text.

Layers 1 and 2 return a **normal success response**. Bots get no signal about which layer caught them,
so they do not retry with a patched payload. This replaces reCAPTCHA for the traffic profile most sites
actually see, without adding a third-party script or an outbound request.

### `REMOTE_ADDR` vs `X-Forwarded-For` — the trade-off

The IP used for hashing and rate-limit keys is `$_SERVER['REMOTE_ADDR']`, deliberately, and the header
is not trusted. Consequences:

- Correct when PHP sees the real client address (typical shared hosting, or a host that rewrites
  `REMOTE_ADDR` itself).
- Behind a CDN or reverse proxy that leaves `REMOTE_ADDR` as the edge node, **all visitors share one
  rate-limit bucket**. That is stricter than intended: a busy site can hit the per-IP lead limit
  globally. The practical fix is a small filter, or configuring the proxy to pass the client address
  through properly.
- It is never *less* safe: trusting a client-supplied header would let a spammer rotate a fake IP per
  request and bypass both the rate limit and the dedupe hash.

Deduplication is unaffected, because it keys on email + campaign, not on the address.

## 5. What the plugin does not do

- No remote script, style, font, image, beacon or analytics call — from the plugin or from the browser.
- No licence check-in for Pro (offline signature validation with an embedded public key; we cannot
  remotely revoke a licence and we say so).
- No per-pageview metering of any kind: no impression counter, no visitor allowance, no overage logic.
  There is no code path that could enforce one, which is why flat renewal pricing is structurally
  possible rather than a promotional promise.
- No data leaves the site unless an administrator has connected an email service or webhook for a
  campaign, and then only on new submissions, sent from your server, not the visitor's browser.

## 6. File map (free plugin)

```
pophonest.php                         bootstrap, constants, DB version
includes/class-pophonest-activator.php  dbDelta schema, version gate, defaults
includes/class-pophonest-stats.php      per-day upsert, aggregation, rate math
includes/class-pophonest-leads.php      lead CRUD, ip_hash, dedupe, CSV export
includes/class-pophonest-rest.php       REST routes, honeypot, timing, rate limit, consent
includes/frontend/class-pophonest-frontend.php  conditional enqueue, markup, defer_client_rules
includes/class-pophonest-targeting.php  server-side, cache-safe matching
assets/js/pophonest.js                  triggers, device class, visitor flag, submit
assets/css/pophonest.css                core UI
assets/css/templates.css                per-template styles
```

---

Last verified: 2026-12-03 · Free plugin v0.3.0
