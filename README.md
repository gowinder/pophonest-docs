# PopHonest — public documentation

PopHonest is a WordPress popup, floating bar and inline opt-in plugin whose runtime lives entirely on
your own server. This repository holds **public documentation only**: architecture notes, pricing and
renewal checks, and answers to the questions that come up before installing.

- Free plugin source code: distributed by WordPress.org through the official plugin directory
  (<https://wordpress.org/plugins/pophonest/>) and SVN (<https://plugins.svn.wordpress.org/pophonest/>).
- Paid extras: sold and distributed on <https://pophonest.com/>, outside WordPress.org.
- Nothing in this repository is part of the plugin build, and no plugin code is mirrored here.

## Core principles

1. **Local-only.** Campaigns, leads and statistics are stored in your own WordPress database. The
   plugin does not contact a PopHonest server, does not load a script, style, font or image from
   `pophonest.com`, and reports no usage data, error or statistic to anyone.
2. **Zero remote scripts.** The CSS and JavaScript ship inside the plugin archive. There are no
   third-party CDN calls, no jQuery dependency, no remote fonts, and no tracking pixel.
3. **No pageview billing.** There is no impression cap, no pageview tier, no visitor allowance and no
   overage warning on any PopHonest plan.
4. **Same renewal price, in writing.** Core is $149/year and Pro is $249/year — first year and renewal
   identical. The pricing page states the renewal row before you buy.

## Official links

| What | Where |
|---|---|
| WordPress.org free plugin | <https://wordpress.org/plugins/pophonest/> |
| Installation & setup walkthrough | <https://pophonest.com/how-to-install-pophonest/> |
| Free plugin overview | <https://pophonest.com/free-wordpress-popup-plugin/> |
| Pricing & written renewal guarantee | <https://pophonest.com/pricing/> |
| Exit-intent tutorial | <https://pophonest.com/exit-intent-popup-wordpress/> |
| Migrate from OptinMonster | <https://pophonest.com/migrate-from-optinmonster/> |

## Local stats and no pageview billing — side by side

Prices below are the published list prices each vendor shows on its own pricing page, captured on the
date in the header. They are quoted per plan so the comparison is not ambiguous. *Checked 2026-11-26.*

| Tool | Plan compared | Price | What the plan is metered on | Renewal |
|---|---|---|---|---|
| PopHonest | Free (WordPress.org) | $0 | Nothing — no cap on campaigns, views or leads | — |
| PopHonest | Core | $149 / year | Nothing — unlimited | $149 / year |
| PopHonest | Pro | $249 / year | Nothing — unlimited | $249 / year |
| OptinMonster | Basic (2,500 impressions/mo) | $108 first year | Impressions | $210 / year |
| OptinMonster | Growth (100,000 impressions/mo) | $588 first year | Impressions | $1,470 / year |
| OptiMonk | Entry (20,000 pageviews/mo) | $19 / mo billed annually ($228/yr) | Pageviews + AI credits | same tier, re-quoted each term |
| OptiMonk | Mid (100,000 pageviews/mo) | $828 / year | Pageviews + AI credits | same tier, re-quoted each term |
| Poptin | Basic (10,000 unique visitors/mo) | $25 / mo billed annually ($240/yr) | Unique visitors | same tier |
| Poptin | Pro (50,000 unique visitors/mo) | $59 / mo billed annually ($564/yr) | Unique visitors | same tier |
| Popup Maker | Individual (25,000 pageviews/mo) | $83.40 / year | Pageviews | not published as a separate renewal price |
| Popup Maker | Professional (100,000 pageviews/mo) | $179.40 / year | Pageviews | not published as a separate renewal price |
| Popupsmart | 50,000 pageviews/mo | $390 / year | Pageviews | same tier |
| Popupsmart | 100,000 pageviews/mo | $690 / year | Pageviews | same tier |
| ConvertBox | Single purchase | $495 one-time | 250,000 views/mo across 10 sites | none — one-time |
| Thrive Leads | Included in Thrive Suite only | $240 first year | Site count, not traffic | $599 / year |

Where each figure is documented and kept up to date on our side:

- OptinMonster, head to head: <https://pophonest.com/alternatives/optinmonster/>
- Popup Maker: <https://pophonest.com/alternatives/popup-maker/>
- OptiMonk: <https://pophonest.com/alternatives/optimonk/>
- Poptin: <https://pophonest.com/alternatives/poptin/>
- The full list of tools that bill by pageviews or impressions:
  <https://pophonest.com/popup-plugins-that-charge-by-pageviews/>
- Renewal-price tracker across vendors: <https://pophonest.com/saas-renewal-price-tracker/>

We quote vendors' own numbers rather than estimates. If a vendor changes a price and this table has not
caught up yet, the vendor's pricing page wins — open an issue and it gets corrected.

## Front-end footprint and architecture

Measured on the 0.3.0 build, gzip over the wire:

| Asset | Raw | Gzip |
|---|---|---|
| `assets/js/pophonest.js` | 24,172 B | **7,135 B** |
| `assets/css/pophonest.css` | 8,836 B | **2,451 B** |
| `assets/css/templates.css` | 7,601 B | **1,661 B** |
| **Total** | 40,609 B | **11,247 B (11.2 KB)** |

Files are enqueued only when an active campaign matches the current request, or when the page contains
the `[pophonest_inline]` shortcode. A page with no matching campaign loads **0 bytes** of PopHonest
assets. On the wire there are **0 external requests** — no CDN, no font host, no analytics endpoint.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the database schema, the daily-aggregate upsert, the
page-cache-safe client-side rule deferral, and the local anti-spam stack.

## What this repository is and is not

- **Is:** public, human-readable documentation; pricing and renewal checks; architecture notes; FAQ.
- **Is not:** the plugin source, a mirror of the plugin SVN, the paid add-on, or a support channel.
  Support for the free plugin runs through the WordPress.org support forum; commercial support runs
  through <https://pophonest.com/support/>.

## Licence

The text in this repository is licensed CC BY 4.0 — see [`LICENSE`](LICENSE). That licence covers this
documentation only. The free plugin is GPLv2 or later and is distributed by WordPress.org.

---

Last verified: 2026-12-03 · Free plugin v0.3.0
