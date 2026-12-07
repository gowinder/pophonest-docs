# Local execution vs SaaS scripts

**Short answer:** a self-hosted popup plugin runs in your WordPress install — the markup comes from your
own server and the CSS and JavaScript ship inside the plugin. A hosted popup SaaS injects a script from
the vendor's domain on every page, because the vendor's server has to render the campaign and count the
impression. That one architectural difference explains both the third-party request and the pageview
meter: you cannot bill for traffic you never see, and you cannot see traffic you never receive.

This page covers the difference, how to verify it on any plugin in about two minutes with the browser's
DevTools Network panel, and what metered billing does to a site whose traffic grows.

---

## 1. Two architectures, one page load

| | Local execution (self-hosted plugin) | Cloud-injected script (hosted SaaS) |
|---|---|---|
| Where the campaign HTML comes from | your own WordPress server, rendered in PHP | the vendor's API, fetched by the browser at runtime |
| Where the CSS/JS comes from | inside the plugin archive, served from your domain | the vendor's CDN |
| Network origins contacted by a visitor's browser | your domain only (plus whatever the site already loads) | your domain **and** the vendor's, at minimum one script plus one or more XHR/fetch calls |
| Can the vendor count your impressions? | no — the vendor is not in the request path | yes, by design; it is how the tier is measured |
| Billing unit that follows | none, or a flat fee | impressions, pageviews, visitors or contacts |
| Where leads are stored | your database first | the vendor's database; your ESP gets a copy |
| What happens if the vendor's CDN has a bad day | nothing — no third-party dependency in the page | the popup may fail to render, and the script tag still costs a DNS lookup and a TLS handshake |
| Cookie/consent surface | whatever you configure; no third-party processor is added by the popup | an additional processor, and a cookie the vendor sets to identify the visitor |
| Cost at 10× traffic | unchanged | unchanged only if you are inside the tier; otherwise it moves |

Neither column is dishonest. A hosted service pays for bandwidth and campaign delivery, so metering its
usage is a reasonable model. The point is that **the pricing shape is a consequence of the
architecture**, not a marketing decision layered on top of it — and that consequence is testable.

---

## 2. DevTools Network audit: does this popup plugin load external scripts?

You can run this on any WordPress site, including your own, before and after installing a popup plugin.
It takes about two minutes and needs no extensions.

### 2.1 Establish the baseline

1. Open the site in a **new incognito/private window** (no extensions, no warm cache, no logged-in
   session).
2. Open DevTools → **Network** panel. Tick **Disable cache**.
3. Reload the page and wait for the waterfall to settle. Click the **Doc** filter off, or leave all
   filters clear.
4. In the filter box, type the site's own domain and note the request count — or simpler: **sort by
   `Domain`** and write down every domain you see. This is your baseline list.

### 2.2 Trigger the popup

5. Clear the Network panel (the 🚫 icon), then make the popup appear: wait for the delay, scroll to the
   trigger depth, or move the pointer out of the top of the window for exit intent.
6. Read the new requests. For a **local-execution** plugin you should see:
   - one or more files served from **your own domain** (`/wp-content/plugins/<plugin>/assets/...`), and
   - at most one request to **your own** site's REST route (for example
     `/wp-json/<plugin>/v1/...`).
7. For a **cloud-injected** plugin you will additionally see a request whose **Domain** column is not
   yours — typically a script plus a `fetch`/`xhr` to the vendor's API.

### 2.3 What to look for in the response

8. Click the third-party request and open the **Headers** tab. The `Request URL` host is the vendor.
   If you see query parameters or a POST body carrying a campaign ID, a page URL or an event name, that
   request is the impression being counted.
9. Open the **Payload** (or **Request**) tab for a POST. A body containing something like
   `event=impression` or `campaign_id` is the metering call in the clear.
10. Switch the popup off (deactivate the plugin, or deactivate the single campaign), repeat steps 1–4,
    and diff the domain lists. Whatever disappeared is what the plugin was loading.

### 2.4 Interpreting the result

| What you observe | What it means |
|---|---|
| Only your own domain appears, and only when a campaign is actually shown | Local execution. The vendor is not in the request path, so a traffic meter cannot exist |
| A vendor domain appears on every page, even with no campaign shown | The script is injected site-wide; the vendor is loading its runtime regardless of whether a popup fires |
| A vendor domain appears only when a campaign is shown, with an event payload | Metered impression counting. The bill and the request are the same event |
| No new requests at all when the popup is shown | Fully local, and the campaign is rendered server-side. The smallest possible footprint |

### 2.5 Common false positives

- **The site's own analytics, consent manager or ad stack** will also show third-party domains. Compare
  the before/after lists from step 10 rather than judging from one reload.
- **A font loaded by your theme** is not the popup plugin. Filter by the plugin's path
  (`/wp-content/plugins/`) to separate them.
- **HTTP/2 or HTTP/3 connection reuse** can make a request appear without a new DNS lookup. The
  `Domain` column still shows the host.
- **Service workers and bfcache** can serve a page without hitting the network at all. Use a fresh
  incognito window and Disable cache.

---

## 3. What PopHonest does on the wire

Measured on the 0.3.0 build, gzip over the wire:

| Asset | Raw | Gzip |
|---|---|---|
| `assets/js/pophonest.js` | 24,172 B | 7,135 B |
| `assets/css/pophonest.css` | 8,836 B | 2,451 B |
| `assets/css/templates.css` | 7,601 B | 1,661 B |
| **Total** | 40,609 B | **11,247 B (11.2 KB)** |

- The assets are **enqueued only when an active campaign matches the current request**, or when the page
  contains the `[pophonest_inline]` shortcode. A page with no matching campaign loads **0 bytes** of
  PopHonest assets.
- **External requests from the browser: 0.** No CDN, no font host, no analytics endpoint, no tracking
  pixel. The front end talks to your own site's REST route when a campaign is shown and when it is
  submitted.
- **Outbound requests from your server: 0 by default.** A lead is written to your own database first.
  A request to an email service or webhook only happens when an administrator has entered their own
  credentials and enabled that connection on a campaign, and then it is sent by your server, not by the
  visitor's browser.
- **No telemetry, no licence phone-home.** The paid licence is verified offline with a signed key.

You do not have to take any of that on trust — §2 is the check, and it works on this plugin as well as
on any competitor's.

---

## 4. Metered billing vs unlimited display

The billing unit decides how big a billable number your traffic produces. Three units get used
interchangeably in marketing copy and are not interchangeable.

| Unit | What counts | How it behaves as your site grows |
|---|---|---|
| **Pageviews** | every page load | one returning reader who reads five pages generates five billable pageviews — pageview billing is the harshest on deep reading and internal linking |
| **Unique visitors** | distinct people in the period | the same traffic produces a smaller billable number; a visitor who reads five pages counts once |
| **Impressions** | campaign displays only | partly under the site owner's control through targeting and frequency rules: a popup shown to 10% of visitors costs a tenth of one shown to everyone |

Two vendors quoting "100,000" can be quoting three different quantities, and none of them is 100,000
people. The conversion between pageviews and visitors needs an assumption the vendor never publishes;
Sleeknote publishes its own ratio of **1 visitor ≈ 3 pageviews**, which is the only vendor-published
ratio in the rows we track (`checked 2026-11-26`).

### What an overage does

The failure mode metered billing hides is not the tier price — it is what happens when you cross it.
From OptinMonster's official pricing FAQ (`verified 2026-11-26`), verbatim: campaigns are never switched
off; when a higher tier is available the account is automatically upgraded to it and billed at the higher
tier; past the top published tier, the account is moved to a custom plan and contacted about usage.
Nothing stops working. The invoice changes.

That is the number a first-year price comparison hides. On metered billing the number that matters is
not the tier you bought, it is the tier your traffic pushes you into.

### What unlimited display looks like

On a plan with no meter there is no tier to be pushed into. PopHonest Core is $149/year and Pro is
$249/year with no impression cap, no pageview tier, no visitor allowance and no campaign cap on either —
the same fee at 100 or 1,000,000 pageviews a month. The plugin runs on your server, your hosting bill is
already the traffic bill, and no second meter is added on top of it.

---

## 5. Re-checking this document

| What | Where |
|---|---|
| Which tools bill by impressions, pageviews or visitors | <https://pophonest.com/popup-plugins-that-charge-by-pageviews/> |
| First-year vs renewal, per-row checked dates | <https://pophonest.com/saas-renewal-price-tracker/> |
| Free plugin on WordPress.org | <https://wordpress.org/plugins/pophonest/> |
| PopHonest plans and renewal terms | <https://pophonest.com/pricing/> |

---

Last verified: 2026-12-07 · Free plugin v0.3.0 · Vendor pricing rows carry the checked dates stated
inline
