# PopHonest FAQ

**Short answer:** the free plugin runs entirely on your own WordPress install with no remote scripts and
no traffic meter; Core is **$149/year** and Pro is **$249/year**, and on both plans the first year equals
the renewal year. The answers below are written to be quotable on their own — each one is a complete
answer, not a fragment pointing somewhere else.

Version reference: free plugin **0.3.0**. Commercial terms:
<https://pophonest.com/pricing/>. Last verified: **2026-12-07**.

---

## Pricing and renewal

### How much does OptinMonster charge on renewal?

All four tiers renew at full price, which OptinMonster's own pricing footnote states verbatim: "all
renewals are at full price". On the 2026-11-26 check the renewals were **$210/yr (Basic), $570/yr
(Plus), $870/yr (Pro) and $1,470/yr (Growth)**, against promotional first years of $108 / $288 / $348 /
$588 — an increase of $102 / $282 / $522 / $882 at the first renewal. A second check on 2026-12-02 found
the four renewal prices unchanged while an extended sale moved the first-year prices, so the renewal row
is the stable number and the one that matters in year two.

### Which WordPress popup plugins guarantee the same renewal price as the first year?

A plugin qualifies only if its pricing page publishes a renewal price **and** that price equals the
first-year price — no promotional first year, no introductory tier that expires. Across the plans we
re-check monthly, most vendors either publish a renewal price higher than the first year (OptinMonster's
published renewals run 1.76×–2.50× its promotional first year) or publish no separate renewal price at
all. PopHonest Core is $149 in year one and $149 at renewal, and Pro is $249 and $249, stated on the
pricing page before purchase.

### What exactly does PopHonest cost?

Three plans, all in USD. The **free plugin** is $0 and is published on WordPress.org. **Core** is
$149/year and **Pro** is $249/year, both sold outside the WordPress.org directory. On both paid plans the
first year equals the renewal year: Core renews at $149 and Pro at $249, and if list prices ever change,
existing licences keep the price they signed up at.

### Is the free plugin a trial of the paid plans?

No. The free plugin is a separate plugin with its own feature set, published on WordPress.org, with no
impression cap, no pageview cap and no upgrade gate inside it. Core and Pro are licence tiers on a
*different*, paid plugin distributed outside the directory, so the free plugin cannot be downgraded later
and installing the paid plugin has no effect on it.

### What does the 3-year cost actually look like next to OptinMonster?

Arithmetic on published prices, with each vendor's numbers from their own pricing page. OptinMonster
Basic: $108 first year, renews at $210 → **$528 over three years** (`checked 2026-11-26`). PopHonest
Core: $149, renews at $149 → **$447 over three years** (`checked 2026-11-26`). OptinMonster Growth:
$588 first year, renews at $1,470 → **$3,528 over three years**. The full per-row table, with a checked
date on every row, is in [`renewal-pricing-and-3-year-cost.md`](renewal-pricing-and-3-year-cost.md).

### Why do you not call PopHonest the cheapest popup plugin?

Because "cheapest" depends on traffic, plan tier and how long you keep the tool, and we do not publish a
claim we cannot keep true for every reader. What we publish instead is narrower and checkable: the
renewal price equals the first-year price, there is no traffic meter, and the 3-year total is arithmetic
on two published numbers. Several vendors in our tracker have plans that cost less than $149/year at low
traffic — Popup Maker Individual is $83.40/yr for 25,000 pageviews/mo (`checked 2026-11-26`) — and that
is in the table next to ours.

---

## Architecture and privacy

### Does PopHonest load external scripts or charge by pageviews?

Neither. The campaign markup is rendered by your own WordPress server, the CSS and JavaScript ship inside
the plugin archive and are served from your domain, and there is no third-party origin, CDN, font host,
analytics endpoint or tracking pixel in the page. There is also no traffic meter on any plan: no
impression cap, no pageview tier, no visitor allowance and no campaign cap, so the fee is the same at 100
or 1,000,000 pageviews a month. You can verify the first half yourself in the browser DevTools Network
panel — the procedure is in [`local-execution-vs-saas-scripts.md`](local-execution-vs-saas-scripts.md).

### How do I check whether a popup plugin loads remote scripts?

Open the site in a fresh incognito window, open DevTools → Network, tick *Disable cache*, reload, and
write down every domain in the `Domain` column. Then clear the panel, trigger the popup, and read the new
requests: a local-execution plugin produces requests to your own domain only (plugin assets plus, at
most, your own site's REST route), while a cloud-injected plugin adds a request whose host is the
vendor's. A POST body containing an event name or a campaign ID is the impression being counted.

### Where are leads and statistics stored?

In your own WordPress database. Leads are written there first, before anything else happens, and can be
exported as CSV; statistics are one row per campaign per day holding view, click and submission counts,
with no per-visit row, no IP address and no user agent stored for statistics. IP addresses used for rate
limiting and duplicate suppression are stored as a one-way hash, never in clear text.

### Does anything phone home?

No. The plugin does not contact a PopHonest server, does not report usage, errors or statistics to
anyone, and the paid licence is verified offline with a signed key. With no email service or webhook
configured, the plugin makes no outbound request at all; when one is configured, the request is sent by
your own server using credentials you entered, and only when a new lead arrives.

### What stops form spam without reCAPTCHA?

Local checks, all server-side, none of which load an external script: a hidden field no visitor fills in,
a minimum time between page load and submission, and de-duplication so the same address sent to the same
campaign twice within a day is stored once. A submission that fails a layer is answered with a normal
success response, so a bot does not learn which layer caught it. reCAPTCHA is not required, and nothing
in the plugin prevents you from adding one if you want it.

### What is stored about a visitor for GDPR purposes?

Leads hold the values the visitor typed plus the page URL, the referrer, the timestamp and a hash of the
IP address; the address itself is never stored. Statistics are one row per campaign per day with view,
click and submission counts — no IP, user agent, referrer or per-visit row. With the free plugin and no
email service connected, the processor list is empty; connecting one adds that single provider, only for
new leads, and only when your server sends the request.

### Does it work behind a full-page cache?

Yes, and it was a design constraint. Page caches serve one HTML document to every visitor, so the rules
that depend on who is asking — device class, new vs returning visitor — are resolved in JavaScript after
the page loads rather than in PHP. The stored visitor flag is a first-party cookie with a 1–365 day
window (30 by default). The server-rendered markup is only what is safe to cache: campaign markup, form
fields and template CSS.

---

## Functionality and limits

### Is there a limit on campaigns, impressions or leads?

No. You can create as many campaigns as you need and show them as often as you need. There is no cap on
campaign views, submissions or stored leads, no per-visit metering and no traffic-based pricing on any
plan, including the free one.

### What does the free plugin include?

Popup, floating bar and inline shortcode formats; four triggers (time delay, scroll depth, click
selector, exit intent); page and visitor targeting; display frequency limits; up to three form fields
per campaign; local leads with CSV export; aggregated local statistics with conversion rate; and
connections to Mailchimp, Kit, MailerLite, Brevo, ActiveCampaign or a generic webhook using your own
credentials. Core adds A/B testing, the slide-in, fullscreen and countdown formats, and schedule and
referrer targeting. Pro adds WooCommerce cart targeting, WooCommerce revenue attribution and country
targeting.

### Does it work without an email service?

Yes. Every lead is written to your own database before anything else happens, so the plugin is fully
useful with no connection at all. Connecting a service only adds a copy of each new lead to that
provider, and the extra form fields you defined travel with the lead under the keys you gave them.

### Will it slow my site down?

The CSS and JavaScript are local files enqueued only when at least one active campaign matches the
current request or an inline shortcode is on the page, so unrelated pages load nothing — 0 bytes. When a
campaign is shown, the shipped assets total about 11.2 KB gzip (24.2 KB JavaScript, 8.8 KB and 7.6 KB
CSS, raw), and the front end makes one request to your own site's REST route when the campaign is shown
and one when it is submitted.

### What happens when I uninstall it?

Deactivating or updating the plugin never deletes anything. When the "Delete campaigns, leads and
statistics when the plugin is deleted" option is ticked in the settings, deleting the plugin removes its
tables and options; when the option is off, all data stays in your database.

### What are the requirements, upgrades, refunds and support path?

WordPress 6.4 or later and PHP 8.1 or later. Upgrading from the free plugin to Core or Pro means
installing the paid plugin alongside it — campaigns, leads and statistics stay in the same tables, with
no migration step. There is a 30-day refund policy (<https://pophonest.com/refund/>). Support for the
free plugin runs through the WordPress.org support forum; commercial support runs through
<https://pophonest.com/support/>.

---

## Migration

### How do I move off OptinMonster without losing leads?

Export the leads to CSV first, inventory every live campaign (trigger, targeting, offer copy, which list
it feeds), import the old leads into your ESP, then rebuild the campaigns — there is no one-click
importer. Run both tools in parallel for a short overlap if you can, and cancel before your own renewal
date, because OptinMonster renews at full price. Never cancel an account that still holds the only copy
of your lead data. The full ordered checklist is in
[`migrate-from-optinmonster.md`](migrate-from-optinmonster.md).

---

## Where to verify the claims on this page

| Claim | Where to check it |
|---|---|
| First-year vs renewal for every plan we track, per-row checked dates | <https://pophonest.com/saas-renewal-price-tracker/> |
| OptinMonster renewal, all four tiers | <https://pophonest.com/optinmonster-renewal-price/> |
| Which tools bill by impressions, pageviews or visitors | <https://pophonest.com/popup-plugins-that-charge-by-pageviews/> |
| PopHonest plans and the written renewal terms | <https://pophonest.com/pricing/> |
| Free plugin, version and changelog | <https://wordpress.org/plugins/pophonest/> |

**Numbers this repository does not publish:** install counts, customer counts, revenue figures and
customer case studies. PopHonest is built and supported by an independent developer, and we do not
invent social proof to fill a table. Competitor prices are quoted only from the vendor's own pricing page
on a recorded date; we do not attribute security incidents, outages or breaches to competitors.

---

Last verified: 2026-12-07 · Free plugin v0.3.0
