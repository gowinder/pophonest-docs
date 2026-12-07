# Migrating from OptinMonster

**Short answer:** the campaigns are easy to rebuild — the leads are the part you cannot recreate, so
they move first. Export the leads, inventory the campaigns, import the old leads into your ESP, rebuild
one campaign and test it end to end, rebuild the rest, then cancel **before** your own renewal date.
Never cancel an account that still holds the only copy of your lead data.

This page is the order of operations. It deliberately stops short of describing another vendor's export
UI from memory — that screen is theirs and it changes.

---

## 1. The order, and why it is that order

| Step | Action | Why it comes here |
|---|---|---|
| 1 | **Export the leads to CSV** from your OptinMonster account | This is the only data you cannot recreate. Do it while the account is still active, and open the file to confirm it has the rows you expect |
| 2 | **Inventory every live campaign** — trigger, targeting rules, offer copy, which list it feeds | Nobody remembers the fifth campaign. Screenshots are enough |
| 3 | **Import the old leads into your ESP** | Keeps the subscriber history with the list instead of leaving it in a spreadsheet |
| 4 | **Install the free plugin and connect the same ESP** with your own API key | Mailchimp, Kit, MailerLite, Brevo, ActiveCampaign or a generic webhook |
| 5 | **Rebuild one campaign, publish it, test it** | Exit intent on desktop, swipe on mobile, submit a real address, confirm the lead appears both locally and in the ESP |
| 6 | **Rebuild the rest** | There is no one-click importer. Budget an afternoon for a handful of campaigns |
| 7 | **Run both tools for a short overlap if you can**, then compare leads for a week | The least expensive way to catch a targeting rule you forgot |
| 8 | **Cancel before your own renewal date** | The renewal is charged at full price, so the decision has to be made before the date, not after the invoice |

Steps 1–3 are the ones people skip. A cancelled account with the only copy of a lead list in it is the
one mistake in this list that cannot be undone.

---

## 2. What the CSV will contain

Whatever fields your forms collected — typically the email address, plus name, page URL and a timestamp.
Keep the raw export: it is the only copy that preserves the original column names, and column names are
what make a later re-import readable.

When you import into your ESP, check the mapping before you commit it. A name column mapped into a
custom field is fine; an email column mapped into a tag is not.

---

## 3. What to write down in the inventory

For each live campaign, one row is enough:

| Field | Example |
|---|---|
| Campaign name | "Exit-intent coupon, blog posts" |
| Format | popup / floating bar / inline |
| Trigger | exit intent (desktop), 45 s delay (mobile) |
| Targeting | `/blog/*` only, logged-out visitors, first-time visitors |
| Offer copy | the headline and the button label, verbatim |
| Destination list | which ESP list or tag it feeds |
| Frequency | once per session, hidden 30 days after dismissal |

Rebuilding from that table is mechanical. Rebuilding from memory is not.

---

## 4. Where the new leads live

In your own WordPress database, exportable as CSV from the Leads screen, with statistics aggregated per
campaign per day. Nothing is copied to a PopHonest server, and the plugin makes no outbound request at
all until you configure an email service or webhook yourself.

---

## 5. What it costs when you land

| Plan | Price | What it adds |
|---|---|---|
| Free plugin | $0 | Popups, bars, inline forms, exit intent, basic targeting, ESP sync, local leads, local statistics |
| Core | **$149 / year** | A/B testing, slide-in / fullscreen / countdown formats, schedule and referrer targeting |
| Pro | **$249 / year** | WooCommerce cart targeting, WooCommerce revenue attribution, country targeting |

On both paid plans **the first year equals the renewal** — the number you migrate at is the number you
keep paying. Core renews at $149 and Pro at $249; if list prices ever change, existing licences keep the
price they signed up at.

For comparison, OptinMonster's published renewals were $210 / $570 / $870 / $1,470 per year across its
four tiers on the 2026-11-26 check, against promotional first years of $108 / $288 / $348 / $588. Those
are OptinMonster's numbers from its own pricing page, quoted so you can do the arithmetic on your own
tier.

---

## 6. Before you cancel

- Confirm the CSV opens and has the expected row count.
- Confirm the old leads are in the ESP, not only in the spreadsheet.
- Confirm at least one new campaign has produced a real lead that landed both locally and in the ESP.
- Find your own renewal date in your account. Renewal terms are OptinMonster's, not ours — read them
  there.

---

## 7. Related

| What | Where |
|---|---|
| OptinMonster renewal price, all four tiers | <https://pophonest.com/optinmonster-renewal-price/> |
| Full migration checklist with the renewal arithmetic | <https://pophonest.com/migrate-from-optinmonster/> |
| First-year vs renewal across every plan we track | <https://pophonest.com/saas-renewal-price-tracker/> |
| Free plugin on WordPress.org | <https://wordpress.org/plugins/pophonest/> |
| Install walkthrough | <https://pophonest.com/how-to-install-pophonest/> |

---

Last verified: 2026-12-07 · OptinMonster prices as checked 2026-11-26 · Free plugin v0.3.0
