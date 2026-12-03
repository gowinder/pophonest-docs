# PopHonest FAQ

Answers for site owners evaluating the free plugin. Version reference: free plugin **0.3.0**
(Last verified: 2026-12-03). Commercial terms are on <https://pophonest.com/pricing/>.

---

## 1. Is the free plugin actually complete, or is something gated?

Complete. The WordPress.org build writes leads, renders popups, floating bars and inline forms, stores
its own statistics, exports CSV and connects to an email service or webhook. No feature is disabled,
time-limited or locked behind an upgrade. PopHonest Core and Pro are **separate plugins distributed
outside WordPress.org**; installing or not installing them has no effect on the free plugin's
behaviour.

## 2. Does it work with full-page caching (WP Rocket, LiteSpeed Cache, Cloudflare APO)?

Yes, and this was a design constraint rather than an afterthought. Page caches serve one HTML document
to every visitor, so any rule that depends on "who is asking" has to be evaluated in the browser.

- Cached HTML is identical for every visitor. Device class (mobile / tablet / desktop) and the
  new-vs-returning-visitor decision are resolved in `pophonest.js` after the page loads, not in PHP.
- The visitor state lives in `localStorage → first-party cookie → in-memory`, in that order, so a
  browser with storage disabled still gets a working session-scoped experience.
- The server-rendered markup is only what is safe to cache: campaign markup, form fields, template CSS.
- Because no third-party host is contacted, a page cache never has to be invalidated for a script that
  changed remotely.

Designed to work with full-page caches such as WP Rocket, LiteSpeed Cache and Cloudflare APO without per-device cache splits. If you run a cache that strips inline `<script>` from cached pages, note that `pophonest.js` is enqueued as a normal footer script, not inline.

## 3. GDPR: what is stored, and is any third party contacted?

**No third-party request is made by the browser.** The only network calls are to your own site's REST
routes (`/wp-json/pophonest/v1/...`).

What is stored:

| Data | Where | Form |
|---|---|---|
| Campaign settings | your DB, `campaigns` table | plain rows |
| Leads | your DB, `leads` table | the values typed, page URL, referrer, timestamp, `ip_hash` |
| Statistics | your DB, `stats` table | one row per campaign per day: views / submits / clicks |
| Visitor IP | **never stored in clear** | `wp_hash()` of the address, used for rate limiting and dedupe |

- **No PII in the stats table.** It has no IP, user agent, URL, referrer or session column. It is a
  counter table: `campaign_id`, `stat_date`, `views`, `submits`, `clicks`.
- **Consent is enforced server-side.** When a campaign has the consent checkbox enabled, the REST
  endpoint rejects a submission that does not carry `consent: true`, and stores the consent timestamp
  and label with the lead.
- **Single-lead deletion.** The Leads screen deletes a lead row on request; nothing is kept elsewhere.
- **Uninstall is opt-in.** Deactivating or updating never deletes data. Deleting the plugin removes
  tables and options only if the "Delete campaigns, leads and statistics when the plugin is deleted"
  setting is on.
- **No telemetry.** The plugin does not phone home, does not report errors or usage, and does not call
  `pophonest.com` for licences (Pro validates offline).

If your DPA requires a processor list: with the free plugin and no connected email service, the list is
empty. Connecting Mailchimp / Kit / MailerLite / Brevo / ActiveCampaign or a webhook adds that one
provider, only for new leads, and only when the request is sent by your server.

## 4. What stops form spam without reCAPTCHA?

Four local layers, all server-side, none of which loads an external script:

1. **Honeypot.** A field named `ph_website` is rendered but hidden from humans. If it arrives
   non-empty, the request is silently answered with a success response and nothing is written.
2. **Minimum fill time.** A submission that claims to have been completed in under **1200 ms** is
   treated as a bot and silently discarded (filterable: `pophonest_min_submit_ms`).
3. **Rate limiting.** Fixed-window counters in transients, keyed by a hash of the client address:
   60 views/min, 30 clicks/min, 10 leads per 10 minutes per IP bucket. All filterable.
4. **De-duplication.** The same email address submitting to the same campaign inside a **24-hour**
   window is accepted but not stored twice (`pophonest_lead_dedup_window`).

"Silently" matters: bots get a normal success payload, so they do not learn which layer caught them and
do not retry with a different strategy. If you want reCAPTCHA anyway, nothing in the plugin prevents
you from adding it in front — but it is not required for the spam levels most sites see.

## 5. Renewal pricing: what exactly is locked?

| Plan | Price | Renewal |
|---|---|---|
| Core | $149 / year | $149 / year |
| Pro | $249 / year | $249 / year |

The first year is **not** a promotional price. There is no introductory discount that later jumps, no
"contact us for renewal", and no per-pageview true-up. Both plans are sold as an annual licence for an
unlimited number of campaigns, views and leads.

The written commitment and the current price list are published at
<https://pophonest.com/pricing/>. If the published renewal row and an invoice ever disagree, the
published row is the one we honour.

**Offline validation.** Pro verifies its licence signature locally with an embedded public key. It does
not call a licence server to check in, so a network outage, a firewall, or a shut-down licence server
cannot disable your popups. The honest trade-off: we cannot remotely revoke a licence, and we do not
claim to.

## 6. Upgrades, refunds, support

- **Free → Core / Pro.** Install the paid plugin alongside the free one; campaigns, leads and stats
  stay in the same tables. No migration step.
- **Refunds.** 30 days, no interview required — <https://pophonest.com/refund/>.
- **Support.** Free plugin: the WordPress.org support forum. Commercial: support@pophonest.com
  (see also <https://pophonest.com/support/>).
- **Requirements.** WordPress 6.4+, PHP 8.1+.

## 7. Does it slow the site down?

Only on pages where a campaign actually matches. `should_load_assets()` enqueues nothing unless an
active campaign targets the current request or the page contains `[pophonest_inline]`. When it does
load, the total gzipped payload is 11.2 KB (7.1 KB JS + 2.4 KB core CSS + 1.7 KB templates CSS), with
no external requests and no jQuery dependency. See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the byte
table and the enqueue conditions.

---

Last verified: 2026-12-03 · Free plugin v0.3.0
