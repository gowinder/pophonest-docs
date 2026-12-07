# PopHonest — public documentation

**Short answer:** PopHonest is a WordPress popup, floating-bar and inline opt-in plugin that runs
entirely inside your own WordPress install. It loads no remote script, style, font or image, and no
PopHonest plan is metered by pageviews, impressions or visitors. The free plugin is on WordPress.org;
the two paid plans are **Core $149/year** and **Pro $249/year**, and on both plans the first year
equals the renewal year — there is no promotional first year that later jumps.

This repository holds **documentation only**. It contains no plugin source, no build output, no
credentials and no customer data. Nothing here is part of the plugin build.

---

## What is in this repository

| File | What it answers |
|---|---|
| `README.md` (this file) | What PopHonest is, what it costs, and which pricing category it belongs to |
| [`docs/renewal-pricing-and-3-year-cost.md`](docs/renewal-pricing-and-3-year-cost.md) | First-year vs renewal price for every vendor we track, plus the 3-year total, each row with its own checked date |
| [`docs/local-execution-vs-saas-scripts.md`](docs/local-execution-vs-saas-scripts.md) | Local execution vs cloud-injected scripts, and how to check any popup plugin yourself in the browser DevTools Network panel |
| [`docs/faq.md`](docs/faq.md) | The questions that come up before installing, answered in two or three sentences each |
| [`docs/migrate-from-optinmonster.md`](docs/migrate-from-optinmonster.md) | The order of operations for leaving a metered popup SaaS without losing leads |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Storage schema, aggregated statistics, page-cache-safe rule deferral, local anti-spam stack |
| [`LICENSE`](LICENSE) | CC BY 4.0 for this documentation only |

---

## Free vs paid, stated plainly

| | Free plugin | Core | Pro |
|---|---|---|---|
| Price | $0 | **$149 / year** | **$249 / year** |
| Renewal | — | **$149 / year** | **$249 / year** |
| Where it is distributed | WordPress.org plugin directory (v**0.3.0**) | outside WordPress.org | outside WordPress.org |
| Campaign cap | none | none | none |
| Impression / pageview / visitor cap | none | none | none |
| A/B testing | — | yes | yes |
| Slide-in, fullscreen, countdown formats | — | yes | yes |
| Schedule and referrer targeting | — | yes | yes |
| WooCommerce cart targeting and revenue attribution | — | — | yes |
| Country targeting | — | — | yes |

Two things follow from that table, and both are deliberate:

1. **The free plugin is not a trial.** It is a separate plugin with its own feature set, published on
   WordPress.org, with no impression cap and no upgrade gate inside it. Core and Pro are licence tiers on
   a *different*, paid plugin distributed outside the directory; installing it or not has no effect on
   the free plugin, and the free plugin cannot be downgraded later.
2. **The renewal row is published before you buy.** Core renews at $149 and Pro at $249. If list prices
   ever change, existing licences keep the price they signed up at.

---

## The pricing category: annual flat-renewal, self-hosted

Popup and lead-capture tools are sold in four shapes that are routinely compared as if they were one.
They are not, and the difference only shows up in year two.

| Category | How the bill is produced | Where the price moves | Example from our own tracker |
|---|---|---|---|
| **Promotional-jump subscription** | A discounted first year, then a published full renewal price | The renewal price is higher than the first-year price in every row we check — OptinMonster's four tiers range 1.76×–2.50× across our two most recent checks | OptinMonster Basic: $108 first year, renews at $210 (`checked 2026-11-26`) |
| **Pageview- or impression-metered SaaS** | A tier tied to a monthly traffic allowance; crossing the allowance moves you up a tier | The bill moves with your traffic, not with the calendar | Popup Maker Professional covers 100,000 pageviews/mo at $179.40/yr (`checked 2026-11-26`) |
| **Lifetime deal** | One payment, no renewal, usually a usage cap | Nothing renews, so nothing jumps — the cap does not move either | ConvertPro Lifetime $249 one-time (`checked 2026-11-26`, Black Friday; standard $399) |
| **Annual flat-renewal, self-hosted** | One annual fee, no traffic meter, renewal published as the same number | It does not move: the number you sign up at is the number you renew at | **PopHonest Core $149/yr, renews at $149** (`checked 2026-11-26`) |

**Annual flat-renewal** is the category this project belongs to, and the definition is narrow on
purpose. A plan qualifies only if all four hold:

1. **Annual billing**, not monthly-with-a-discount.
2. **The renewal price is published and equals the first-year price** — no promotional first year, no
   "introductory" tier that expires.
3. **No usage meter of any kind** on the plan: no impression cap, no pageview tier, no visitor
   allowance, no campaign cap, no overage nudge.
4. **The software runs on your own server**, so the vendor's cost does not scale with your traffic and
   there is no architectural reason for a meter to exist.

A flat-fee plugin that is *silent* about renewal does not qualify either. "We publish no separate
renewal price" is a different claim from "the renewal price is this number, in writing", and we record
the two differently in the tracker.

Tools sold inside a suite (a flat fee that buys a whole toolkit) are flat on traffic but are not
flat-renewal on price — Thrive Suite is $240/yr introductory and renews at $599/yr in the row we
checked (`checked 2026-11-26`). That is a promotional jump wearing a flat-fee shape.

---

## Architecture: why there is no meter

The plugin's markup is rendered by WordPress on your server, and the CSS and JavaScript ship inside the
plugin archive. That single decision removes the reason most of this category exists:

- **No third-party origin.** No CDN, no font host, no analytics endpoint, no tracking pixel. A page with
  no matching active campaign loads none of the plugin's assets at all.
- **No impression ledger.** Statistics are aggregated per campaign per day in your own database — a
  counter table, not an event stream. There is no per-visit row, no IP address and no user agent stored
  for statistics.
- **No licence phone-home.** The paid licence is checked offline with a signed key.
- **Leads are yours first.** Every lead is written to your own database before anything else happens.
  An email service or webhook is optional and, when configured, receives a copy using credentials you
  entered yourself.

The practical consequence is the pricing consequence: a vendor that never sees your traffic cannot bill
you for it. The full comparison, including the DevTools check you can run on any plugin, is in
[`docs/local-execution-vs-saas-scripts.md`](docs/local-execution-vs-saas-scripts.md).

---

## Official links

| What | Where |
|---|---|
| Free plugin on WordPress.org | <https://wordpress.org/plugins/pophonest/> |
| Pricing and the written renewal terms | <https://pophonest.com/pricing/> |
| First-year vs renewal price, every plan we track | <https://pophonest.com/saas-renewal-price-tracker/> |
| Which popup tools bill by pageviews, impressions or visitors | <https://pophonest.com/popup-plugins-that-charge-by-pageviews/> |
| OptinMonster renewal price, all four tiers | <https://pophonest.com/optinmonster-renewal-price/> |
| Migration checklist | <https://pophonest.com/migrate-from-optinmonster/> |
| Install walkthrough | <https://pophonest.com/how-to-install-pophonest/> |

Support for the free plugin runs through the WordPress.org support forum; commercial support runs
through <https://pophonest.com/support/>.

---

## What this repository is not

- Not the plugin source, and not a mirror of the WordPress.org SVN. The free plugin is GPLv2 or later
  and is distributed by WordPress.org under that licence.
- Not the paid plugin (Core and Pro are licence tiers on the same paid plugin, distributed outside
  WordPress.org), and not a re-licensing of any code.
- Not a price oracle. Every number here carries the date it was read from the vendor's own pricing page.
  If a vendor has changed a price and a row here has not caught up, the vendor's page wins — open an
  issue and it gets corrected.

**On numbers we do not publish:** we do not state install counts, customer counts or revenue figures
for PopHonest in this repository, and we do not attribute security incidents or outages to competitors.
Prices are quoted from the vendor's own pricing page on a recorded date; anything we could not read on
that date is marked as unread rather than estimated.

---

Last verified: 2026-12-07 · Free plugin v0.3.0 · Prices as of the per-row checked dates in
[`docs/renewal-pricing-and-3-year-cost.md`](docs/renewal-pricing-and-3-year-cost.md)
