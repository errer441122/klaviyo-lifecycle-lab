# Results

> **Snapshot: 29 to 31 August 2026.** All three flows were entered by a real
> event and delivered an email to the one subscriber on the list. Nothing here
> has been updated since, so the rows marked *pending* show what was still
> queued on 31 August.

## Setup

| | |
| --- | --- |
| Store | Shopify development store, 8 products (specialty coffee), 3 seeded draft orders (#1001–#1003) + 1 subscriber order (#1004) |
| Store currency | USD — the development store uses a United States market, so prices appear as `$` in screenshots |
| ESP | Klaviyo, free plan, connected to the store since 2026-08-27 |
| Sending domain | `send.negozio-online.org` — **Active**, NS delegation live, DKIM published, DMARC `p=none` |
| List | *Newsletter (double opt-in)* (`WZDGDT`), double opt-in on, unsubscribe global |
| Segment | *At risk (lifecycle_stage)* (`TFJaA4`), 1 profile after the 31 August sync against a pinned reference date (see *Sync*) |
| List size | 1 consenting profile, confirmed through double opt-in |
| Period observed | 2026-08-29 15:46 UTC to 2026-08-31 |

### Seeded orders

The three initial seed orders (#1001–#1003) were created as draft orders marked paid on 28 August 2026. Shopify cannot backdate an order from the admin, so on their creation date only `New` and `Repeat` can be produced — `At risk`, `Dormant` and `Churned` need either real elapsed time (91+ days) or the `--as-of` flag. Addresses are `example.com` (RFC 2606), so the order-confirmation emails Shopify sent could not reach a real inbox.

| Order | Customer | Items | Total | Resulting stage |
| --- | --- | --- | --- | --- |
| #1001 | Marco Bianchi | Etiopia Yirgacheffe 250g, Set degustazione 4x100g | 36.50 | `New` (1 order) |
| #1002 | Giulia Rossi | Capsule compostabili x50, Miscela Espresso Bar 1kg | 44.50 | `Repeat` (2 orders) |
| #1003 | Giulia Rossi | Brasile Cerrado 1kg | 32.00 | ↑ same customer |

Neither seeded customer has marketing consent: the admin checkbox was left unticked
on purpose, because consent belongs to the double opt-in form, not to a box
ticked by whoever creates the record. On the initial dry-run with only #1001–#1003,
the sync suppressed both customers as `unknown` (**0 eligible, 2 suppressed**).
Once the consenting test subscriber placed order #1004 on 30 August, the sync
shifted to **1 eligible, 2 suppressed** (documented in *Sync* below).

## Read this before the numbers

The list is tiny and self-recruited. At this size:

- **Rates are not benchmarks.** 2 opens out of 6 is not "a 33 % open rate", it
  is two opens. Counts are reported below, rates are not.
- **There is no control group.** Nothing here supports a causal claim about
  what the flows caused.
- **The audience is not representative.** They are people who agreed to receive
  test emails, which is the least representative audience possible.

What this project demonstrates is that the mechanism works end to end: a real
event fires, a real segment updates, a real email arrives, and the consent
gate holds. It does not demonstrate performance, and any reading of it as
performance is a misreading.

## Sync

Summary of the 31 August sync run (written locally to `reports/sync_report.json`, gitignored):

| | Count |
| --- | --- |
| Customers in orders export | 3 |
| Eligible after consent gate | 1 |
| Suppressed — `opted_out` | 0 |
| Suppressed — `unknown` | 2 |

The two suppressed customers were created in the Shopify admin with the
marketing checkbox left unticked, so the gate holds them back and they never
reach the ESP — which is the whole point of the gate, and the cheapest proof
that it works. The one eligible customer is the subscriber: consent from the
double opt-in form on 29 August, and a real order (#1004) on 30 August.

**The reference date is the only thing that changes the answer.** Same three
customers, same consent file, same unmodified rules:

| `--as-of` | Stage assigned |
| --- | --- |
| 30 Aug 2026 (actual run date) | `New` — 1 order, 0 days ago |
| `2026-12-15` (pinned test date) | `At risk` — 107 days ago, inside the 91–180 band |

`At risk` requires 91+ days since the last order, so during the August snapshot
the win-back flow could not otherwise be exercised on natural elapsed time before
late November / December. Pinning the reference date is the same device any cohort
analysis uses, and it is disclosed here rather than quietly baked in: nothing about
the order was altered, only the date recency was measured from.

**It ran, and the whole chain held.** 31 August:

```
12:55:00  sync --as-of 2026-12-15 --live  ->  lifecycle_stage = "At risk"
13:07:37  segment "At risk (lifecycle_stage)"  ->  1 profile
13:11:49  3.1 "E passato un po. Il tuo caffe ti aspetta"  delivered  flow WiNBzn
13:15:27  3.1 opened
```

Roughly twelve minutes from a property written by a Python script to a segment
membership, four more to a delivery, and four more to an open. This is the bridge the whole
repo is built around: the lifecycle model lives in code, not in the ESP, and
the ESP reads its output as an ordinary profile property.

Two things worth noticing in those timings. The segment re-indexed in about
twelve minutes, not the hour this project had budgeted for after watching it
on 28 August — the delay is variable and should not be treated as a constant.
And the `Opened Email` event indexed *before* its own `Received Email`, which
had still not appeared minutes later: Klaviyo's event feed is not ordered by
causality, so a report that assumes it is will occasionally read as an email
opened before it was sent.

## Flow activity

| Flow | Entered | Delivered | Opened | Clicked | Orders | Unsub | Complaints |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Welcome — 1.1 | 1 | 1 | 2 | 0 | 0 | 0 | 0 |
| Welcome — 1.2 | queued as of 31 Aug (Day 3) | | | | | | |
| Abandoned cart — 2.1 | 1 | **0 — skipped, Smart Sending** | | | | | |
| Abandoned cart — 2.2 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| Abandoned cart — 2.3 | queued as of 31 Aug (1 Sep — expected filtered by order #1004) | | | | | | |
| Win-back — 3.1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| Win-back — 3.2 | queued as of 31 Aug (+7d) | | | | | | |

Three deliveries to one subscriber, zero clicks, zero orders from an email,
zero unsubscribes, zero complaints. Opens are counted because they were pixel-fired
on a real client; at this size they say nothing about performance and are not
offered as if they did. That is a mechanism working, not a measurement — see
the section above.

```
15:41:33  Subscribed to List -> Email List                  (Shopify webhook, wrong list)
15:44:4x  subscribe_page_view  x3
15:46:31  Subscribed to List -> Newsletter (double opt-in)   (confirmation clicked)
15:47:18  Received Email -> "Benvenuto in Torrefazione Nord" (flow SQbmHb)
```

**47 seconds** from the confirmation click to delivery, and five minutes
between landing on the consent page and confirming. That gap is the double
opt-in doing its job: the profile existed and had marketing consent from
15:41, and still received nothing until it confirmed for *this* list.

**The abandoned-cart flow was entered by a real cart.**

```
16:45:52  Checkout Started   Colombia Huila 250g, $11.00, Source Name: web
          $extra.checkout_url -> .../checkouts/ac/hWNGDmdA.../recover?key=...
```

`Source Name: web` is the part that matters: the event came from Shopify's
checkout webhook on the storefront, not from anything constructed in the
admin.

**2.1 was never sent; 2.2 was.** The profile entered the flow, waited the four
hours, and the first send was skipped — see *Smart Sending ate the cart email*
below. It stayed in the flow, waited the next twenty, and the second email
went out:

```
30 Aug 16:47:58  Received Email  "Ti e rimasto un dubbio?"   flow RptvzW
30 Aug 16:49:44  Opened Email    "Ti e rimasto un dubbio?"
```

24h02m06s after `Checkout Started`, against a designed 4h + 20h. Two minutes
of queue latency across a day-long chain, and the profile opened it inside two
minutes of delivery.

**The exit condition has still not been observed suppressing a send**, and one
cart cannot show both. The condition is re-evaluated before every send, so any
`Placed Order` in those four hours removes the profile and 2.1 never goes out
— which would demonstrate suppression at the cost of demonstrating the send.
This run demonstrates the send. Reviewing the exit condition's design is fair;
reading it as verified behaviour is not.

**Win-back 3.1 was triggered and delivered on 31 August using `--as-of 2026-12-15`**
(full timeline in *Sync* above), because during the August snapshot order #1004 was
only one day old and natural-time entry into `At risk` requires 91+ elapsed days.
`--as-of` verified the segment-entry and delivery chain immediately; natural elapsed-time
re-verification (without `--as-of`) becomes possible once 91+ calendar days have passed
since 30 August 2026.

## Authentication

| Check | Result |
| --- | --- |
| SPF | served by Klaviyo inside the delegated `send.` zone — dynamic routing, so it never appears in Cloudflare |
| DKIM | `s1._domainkey.send.negozio-online.org` -> `s1.domainkey.u161779.wl030.sendgrid.net`, resolving |
| DMARC (`p=`) | `v=DMARC1; p=none;`, resolving, no `rua=` yet |
| `List-Unsubscribe` one-click | **open** — needs the raw headers of the delivered email, not the dashboard |

Verified with `nslookup` against `8.8.8.8`, not against the ESP's own status
column. The reason for that rule is the first incident below.

## What broke

### A green checkmark that was someone else's wildcard

The sending-domain setup was run against `mionegozio.com` and failed
verification four times in a row. Klaviyo's dashboard was not helpful about
why: it reported five records as *Action required* and one — the `_dmarc` TXT —
as **Verified**, which made it look like a partially-working configuration that
just needed more propagation time.

It was not. Checking the domain directly instead of trusting the dashboard:

```
$ nslookup -type=TXT mionegozio.com
mionegozio.com          text = "v=spf1 -all"

$ nslookup -type=TXT _dmarc.mionegozio.com
_dmarc.mionegozio.com   text = "v=spf1 -all"      # identical
```

Two different names returning the same value is a **wildcard TXT**. And RDAP
explained who was serving it:

```
registration : 2021-09-13
registrar    : GoDaddy.com, LLC
nameservers  : NS1.AFTERNIC.COM, NS2.AFTERNIC.COM
```

The domain had been registered years earlier by someone else and parked on
Afternic, a resale marketplace, whose parking zone answers every TXT query with
`v=spf1 -all`. Klaviyo asked for `_dmarc`, the wildcard answered, and the check
went green. Nothing had been configured.

**What it cost:** four verification attempts and a false belief that the setup
was half-done and needed patience.

**What changed as a result:** authentication is now verified against
`nslookup` and raw message headers, never against the vendor's own status
column — a dashboard can only tell you that *an* answer came back, not that the
answer was yours. The `_dmarc` value is also a tell in hindsight: a real DMARC
record starts `v=DMARC1`, not `v=spf1`, so the value in the "verified" row was
never a valid DMARC policy in the first place.

**Resolved:** the real domain was `negozio-online.org`, already on Cloudflare
with correct records. Klaviyo had been pointed at the wrong one because it
prefills the domain field from account settings.

### Verified is not Active, and nothing says so

With the DNS correct, `send.negozio-online.org` sat in Klaviyo reading
*"created but has not started verification yet"* for a day. Verification had to
be started by hand. Then, once **Verified**, it still had to be **Activated** —
a second, separate action.

**What it cost:** nothing, because it was caught before the first send. Had it
not been, every email would have gone out on Klaviyo's shared sending domain
while the dashboard showed a verified branded domain, and no send report would
have mentioned it.

**What changed as a result:** "domain configured" is not a state worth
recording. The states that matter are Verified *and* Active, and both are now
in [`../docs/deliverability.md`](../docs/deliverability.md).

### Consent arrived on a list that nothing reads

The first attempt to subscribe produced a subscriber, and the welcome flow
still did not fire. The profile was real, consenting, and on the wrong list:

```
consent            SUBSCRIBED
method             SHOPIFY / Customer Webhook
list               Email List          <- Klaviyo integration default
consent_timestamp  15:30:36.655
webhook event      15:30:36.569
```

86 milliseconds between the webhook and the consent record: no confirmation
link was clicked, because none was sent. The subscription had gone through
Shopify's own newsletter field, Shopify created a customer with
`accepts_marketing`, and the Klaviyo integration wrote that straight into its
default list — bypassing the flyout entirely. The destination list is itself
marked double opt-in, and it made no difference.

**What it cost:** a subscriber who looked correct in every summary view and
triggered nothing.

**What changed as a result:** double opt-in on a list protects the path that
goes through the form. It does not protect the list. Any integration with
write access can put a `SUBSCRIBED` profile on it without a confirmation, so
the list a flow reads has to be one that only the form writes to. Worth saying
plainly in an interview: the setting was on, correctly, and it still did not do
what its name suggests.

### A form that was live, correct, and never rendered

The flyout was Live, published, submitting to the right list, with no URL,
location, device or UTM restrictions and a permissive display rule (exit
intent **or** 5 seconds **or** 30% scroll, `all conditions` off). The Klaviyo
app embed was on in the theme, onsite tracking was enabled, and
`klaviyo.js?company_id=VgsrdN` served the `signup_forms` bundles.

**Submits: 0. Viewed form: 0.** Not "shown and ignored" — never rendered.

The unblock was Klaviyo's hosted consent page, which needs no storefront, no
theme embed and no store password, and honours the same double opt-in. That is
what produced the subscriber above.

**Still open:** why the flyout does not render. The two candidates are the
theme-editor preview, where onsite scripts do not run, and Shopify's password
page, which app embeds are not executed on.

### Copy that promised what the store could not deliver

Two claims survived every read-through because they are well written:

- *"Spedizione in 48 ore in tutta Italia"* — the store publishes no shipping
  rate carrying a delivery estimate. The promise existed only in the email.
- *"Valido 14 giorni"* on the win-back code — a win-back flow runs
  continuously and each profile enters on a different day, so one static code
  cannot carry a per-recipient 14-day window.

The second is the more interesting error: it is not a typo, it is a claim that
is incoherent with the mechanism sending it.

**What changed as a result:** `STORE_FACTS` in
[`../src/build_templates.py`](../src/build_templates.py) records what the
storefront actually backs, and a test fails if any duration in the copy is not
in it. `TORNA15` was created in Shopify so the offer is real, and the copy now
states the terms the discount has.

### Smart Sending ate the cart email, and only one screen says so

The most useful thing that happened in this project, and it took a real send
to find.

```
17:47 (Rome)  Received Email   "Benvenuto in Torrefazione Nord"
18:45         Checkout Started  Colombia Huila 250g, Source Name: web
22:45         2.1 due  ->  Delivered 0 · Skipped 1
              Recipient activity -> Skipped -> "Skipped: Smart Sending (1)"
```

Four hours and fifty-nine minutes separated the welcome email from the cart
email. Klaviyo's Smart Sending suppresses a send to anyone who has already
received an email inside a rolling window, and the cart email was dropped.
Smart Sending is on by default and was left on, deliberately, on all seven
messages.

**The next email in the same flow proves the mechanism rather than asserting
it.** Same profile, same flow, same Smart Sending setting — only the elapsed
time changed:

| Send | Time since the previous email | Outcome |
| --- | --- | --- |
| 2.1 | 4h 58m 34s | skipped |
| 2.2 | 25h 00m 40s | delivered |

That brackets the window between roughly 5 and 25 hours, which is consistent
with the 16-hour default and — more to the point — was measured here rather
than read off a help page.

**This is not a bug. It is the feature working, and costing a conversion.** On
a large list the two flows rarely collide, because a subscriber who joined
this morning is not usually abandoning a cart this afternoon. On a list of one
— and on any list of early, enthusiastic subscribers — that is exactly the
sequence, and the cart email is the one that loses.

**What it cost to find:** nothing in the API says it happened. No
`Received Email`, and no `Skipped Send` event either — the `Skipped Send`
metric exists in the account and returned zero events. The event stream simply
goes quiet. The one place the skip is visible is the message's
*Recipient activity -> Skipped*, which names the reason.

**What changed as a result:** the trade-off is now a decision instead of a
default. Three options, and the reason for the choice matters more than the
choice: shorten the Smart Sending window; turn Smart Sending off for 2.1 only,
on the argument that a cart email is closer to transactional than to
promotional; or leave it and accept that a same-day subscriber loses the first
cart touch and gets 2.2 instead. This project leaves it on and reports the
skip, because a portfolio that silences an inconvenient safeguard is worth
less than one that explains it.

### The exit-condition test was confounded, and that is the finding

Completing draft #D4 into order #1004 was supposed to settle the last open
claim: the cart flow's filter is `Placed Order = 0 since flow start`,
re-evaluated before every send, so an order should stop the next email.

```
30 Aug 19:49:24  Checkout Started   (re-entry into the cart flow)
30 Aug 19:49:43  Placed Order       #1004, $12.50
30 Aug 23:49     2.1 due            nothing sent
```

Nothing was sent, which is the right outcome. **It does not prove the exit
condition, because a second mechanism could have produced the same silence.**
The previous email, 2.2, had been delivered at 16:47 — seven hours and one
minute earlier, inside the Smart Sending window measured above. Either
mechanism alone would have blocked the send. One observation, two sufficient
causes, no way to tell them apart.

Klaviyo's own screens do not settle it either. The flow canvas reports
**Skipped 2** for 2.1 over the last 30 days; the same message's *Recipient
activity*, set to **All time**, reports **Skipped (1)** and returns no rows in
the drill-down that names the reason. An all-time count cannot be smaller than
a 30-day count, so one of the two is wrong or lagging, and the screen that
would have named the cause is the one that failed to load.

**The experiment that would settle it,** written down because naming it is
worth more than a confident wrong answer: start a cart when the last email to
that profile is more than 25 hours old, then place an order inside the
four-hour delay. With Smart Sending out of range, a non-send has exactly one
possible cause. It was not run here because every send resets that clock and
the win-back was already queued.

**What changed as a result:** nothing in the repo claims the exit condition
has been observed. It is built, it is inspectable, and the one test run
against it could not distinguish it from a neighbouring safeguard. That is a
smaller claim than "verified" and it is the one the evidence supports.

### An abandoned cart cannot be manufactured from the Shopify admin

The obvious way to trigger the cart flow without touching a storefront is a
draft order in the admin, and it looked supported: earlier `Checkout Started`
events in this account carried `Source Name: shopify_draft_order`.

A draft order was created and left unpaid. **No event, five minutes later.**
Going back to those earlier events explains why — `Checkout Started` at
13:56:18 and `Placed Order` at 13:56:37, nineteen seconds apart. The draft
order emits `Checkout Started` when it is *completed*, and completing it also
emits `Placed Order`. So the admin can produce a purchase, and it can produce
a checkout, but it cannot produce a checkout that was abandoned: the two
events are welded together.

**Confirmed first-hand later.** Draft order #D4 was eventually completed to
produce a real `Placed Order`, and the pair arrived exactly as predicted:

```
30 Aug 19:49:24  Checkout Started   Etiopia Yirgacheffe 250g, $12.50
30 Aug 19:49:43  Placed Order       Etiopia Yirgacheffe 250g, $12.50
```

Nineteen seconds. The inference from the 28 August events was right.

**What changed as a result:** the cart flow was entered from the storefront
instead, which is the only path that produces the event this flow is designed
around. Worth knowing before building a QA routine on draft orders.

### The cart CTA was checked before the send, not after

`{{ event.extra.checkout_url }}` is the button in all three cart emails, and a
Klaviyo event stores that payload under `$extra`, not `extra`. Reading the
live event back confirmed the key exists and holds a real Shopify recovery URL
before the four-hour delay elapsed. A dead CTA in the one cart email this
project actually sends would have been discovered by clicking it — which is
the expensive way.

### The disclosure was in the write-up and not on the profile

The first win-back push wrote `lifecycle_computed_at = "2026-12-15"` — the
pinned reference date, under a property name that says when the model ran.
Anyone opening that profile in Klaviyo would read it as a computation made in
December. The pinned date was disclosed honestly in this file and misrepresented
on the record that people actually look at.

Now two properties, because they answer different questions:

```
lifecycle_computed_at = "2026-08-31"   when the script ran
lifecycle_as_of       = "2026-12-15"   what the recency was measured from
```

A test in [`../tests/test_sync_klaviyo.py`](../tests/test_sync_klaviyo.py)
fails if they are ever collapsed back into one. A disclosure that lives only in
the write-up is not a disclosure.

### Smaller ones, without the write-up

- Setting the account sender does not propagate to flow messages that already
  exist. Three of seven still read **"Azienda"** as the from-name.
- A flow's status and its messages' statuses are separate. A Live flow whose
  messages are Draft sends nothing and looks fine.
- Klaviyo serves a flow message's template on `GET /api/templates/{id}` and
  answers `404` to `PATCH` on the same id; `PATCH /api/flow-messages/{id}` is
  `405`. Content goes in by hand. `--verify` exists because of this.
- A flow is not retroactive. Subscribing before activating produces a
  subscriber and no email, which reads exactly like a broken flow.
- The Italian copy in `src/build_templates.py` had been typed without accents
  ("Ti e rimasto un dubbio?", "caffe", "perche"), while
  [`docs/email-copy.md`](../docs/email-copy.md) had them. Fixed in the repo on
  30 November 2026. The emails already sent, the subjects quoted in this log
  and the templates still in Klaviyo keep the old text until the seven HTML
  templates and four subjects are pasted again; `--verify` reports that drift.

## What I would do next

**First, decide the Smart Sending trade-off** — it is the only finding here
that changed an outcome rather than a document. Measure how often welcome and
cart windows actually overlap before choosing, because on a real list the
answer is probably "rarely", and the fix costs a safeguard.

**Then close the consent leak.** The Shopify integration can write
`SUBSCRIBED` profiles into a list without a confirmation. Either point the
integration at a list no flow reads, or stop syncing marketing consent from
Shopify entirely and let the form be the only writer. This is a correctness
fix, not an optimisation, and it comes before any test.

**Then, the 4h first-touch delay.** It is the one decision in
[`../docs/flows.md`](../docs/flows.md) with the weakest justification: 4 hours
was chosen to catch the same browsing session, and 1 hour is just as defensible.
It is also the cheapest to test, since it changes one number and needs no new
content.

The honest part is the arithmetic. Detecting a 2-point difference in recovery
rate at a plausible baseline needs on the order of a few thousand carts per
arm. This store will never produce that. So the correct thing to do here is
**not** to run the test and report a winner — it is to state the delay as a
documented choice with its reasoning, and note the sample size at which it
would become answerable. A portfolio project that reports a significant result
from twelve sends is telling you something about the author, not the delay.

## Cost

| | |
| --- | --- |
| Shopify development store | €0 |
| ESP free plan | €0 |
| Domain | `negozio-online.org`, Cloudflare — ~€10/year |
| **Total** | **~€10/year** |
