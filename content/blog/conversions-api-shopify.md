---
title: "Conversions API for Shopify: Data Your Ads Can Trust"
description: "Sending Meta purchase data from Shopify runs through three different routes, each with its own cost and coverage tradeoffs. The piece lays out the reconciliation checks that confirm the numbers are trustworthy enough to act on."
publishedAt: 2026-12-29
updatedAt: 2026-12-29
category: Ecommerce marketing
tags: Conversions API, Meta pixel setup, Event match quality, Shopify ad tracking
seoTitle: "Conversions API for Shopify: Data Your Ads Can Trust"
seoDescription: "Conversions API Shopify setup: compare native channel, gateway and custom routes, then verify match quality before trusting the data for ad decisions."
---
Setting up the Conversions API on Shopify is now mostly a verification job, not an installation job. Since November 11, 2026, [Shopify's data sharing documentation](https://help.shopify.com/en/manual/promoting-marketing/analyze-marketing/meta-data-sharing) says that connecting a Meta pixel to the Facebook and Instagram by Meta channel turns on both the browser pixel and the Conversions API, with no data-sharing level to pick, unless an older installation has a saved Standard or turned-off setting. The real decision for a lean team is whether the events reaching Meta are trustworthy enough to move ad budget against.

That work is not building anything new. It is keeping exactly one system sending purchases to Meta, sending the customer details that drive match quality, and reconciling Meta's purchase count against Shopify orders.

## What changed in Shopify's Meta Conversions API setup on November 11, 2026?

From that date, Shopify says the Standard, Enhanced and Maximum data-sharing options are no longer available in the channel. On a new installation, or an existing one without a saved Standard or turned-off setting, connecting a Meta pixel runs two things together: the browser pixel, which a browser-based ad blocker can stop, and the Conversions API, which sends events between Shopify and Facebook servers and shares customers' names, locations, email addresses and phone numbers to match users on Facebook's network.

The Conversions API is a server-side connection: your store's platform sends marketing data directly to Meta's servers instead of depending on code running in the shopper's browser.

Two checks follow for any store that set this up before November 11, 2026:

- **Older installs.** A Standard setting, or data sharing switched off, saved before that date still applies, and Conversions API events are not sent. Shopify says connecting or reconnecting a dataset does not override or reset it; the fix is to remove the channel, reinstall it, complete setup and connect your dataset again, which can affect Facebook Shop, Instagram Shopping and your product catalog. To see where you stand, open your dataset in Meta Events Manager, select an event and check whether server activity is recorded.
- **Converted pixels.** [Shopify's Meta pixel page](https://help.shopify.com/en/manual/promoting-marketing/analyze-marketing/meta-pixel) says a Meta pixel added on the old Online Store > Preferences page was converted into a custom pixel under Customer events. Connect your pixel through the channel, then disconnect or delete that converted custom pixel, since running both can produce duplicate or incorrect data.

The channel itself is, in [Shopify's own words](https://help.shopify.com/en/manual/online-sales-channels/social-commerce/facebook-instagram-by-meta), "free to use with all Shopify plans, subject to store eligibility"; no plan upgrade is involved.

## Which setup path should a lean team choose: channel, gateway, or custom server events?

Start with the native channel. [ULTRO](https://ultro.co.jp/en/notes/shopify-meta-capi-3routes/), a Tokyo Shopify Partner agency, compares the three routes this way:

| Route | What triggers the server send | Event IDs for deduplication | Cost and effort |
| --- | --- | --- | --- |
| Facebook and Instagram by Meta channel | The purchase event passing between Shopify and Meta servers | Matched by the app | Free; a settings check |
| Conversions API Gateway | The Meta pixel running in the shopper's browser | Added automatically by the Gateway | Cloud usage, or a hosting provider's fee; deploy it in the cloud and set up a domain, with almost no development |
| Your own setup: server-side GTM or Shopify order webhooks | Browser events, or an incoming order | You match them | Hosting plus development and ongoing maintenance |

The Gateway is the odd one out on Shopify. ULTRO notes that it relays requests the browser pixel has already made, so it cannot send a purchase where the pixel never ran, and that neither Meta nor Shopify documents how to use it with a Shopify store. For a lean team, that adds a cloud bill without adding coverage, in our view.

Only a build triggered by Shopify order webhooks can send a purchase regardless of what happened in the browser. That matters because, as ULTRO cites from Shopify's developer documentation, the checkout's completed-purchase event fires on the thank-you page and does not fire if that page never loads, which is what happens when a buyer pays through an off-site gateway and never returns. ULTRO expects browser-triggered methods to miss those purchases in the same way, and notes that Shopify's help does not state whether the native channel includes them, so check Meta's count against your own orders.

## How does Meta deduplicate pixel and server events, and what breaks it?

Every route sends the same purchase from both the browser and the server and relies on Meta to merge them. ULTRO, citing Meta's developer documentation, sets out the conditions: the pixel's event ID matches the Conversions API's event ID, the event names match, and both reach the same dataset within 48 hours. If that breaks, ULTRO warns, purchases nearly double and your cost per acquisition looks half of what it is.

So keep exactly one system sending purchases to Meta. The usual second senders are pixel code left in the theme, the custom pixel Shopify converted from Preferences, and a third-party tracking app running alongside the channel. Separate systems do not share event IDs, so the same sale gets counted twice.

## Which customer parameters actually improve Event Match Quality?

Event Match Quality is Meta's score, from 0 to 10, for how well your server events match to Meta accounts. ULTRO's summary of Meta's help says it applies to web events sent through the Conversions API, is calculated from the quality of the customer information you send and the share of events matched, and uses the last 48 hours of data.

ULTRO's reading of Meta's help ranks the customer parameters like this:

- **High:** email and click ID.
- **Medium:** Facebook Login ID, date of birth, country, phone, external ID and browser ID.
- **Low:** lead ID, first name, last name, city and zip code.

On the native channel, ULTRO says the order's name, address, email and phone are sent, so Purchase usually scores fairly high without intervention. If you build your own sender, normalize emails before hashing (lowercased and trimmed), hash emails and phone numbers, leave fbp, fbc, the client user agent and the IP address unhashed, and capture fbc at checkout.

Meta's help publishes no target score. ULTRO notes that the "6 or higher" or "8 or higher" targets some tracking app vendors quote are not official.

## How do you test the events before you trust them?

Place one test order with Meta's Test events tool open in Events Manager, and run the same visit through the Shopify Pixel Helper. [Ecom-store's Meta pixel setup guide](https://shopify.ecom-store.pro/blog/shopify-meta-pixel-conversions-api/) notes that website activity is only recorded while the Test events page stays open, and that Meta says data may take 30 minutes or more to appear after setup.

A passing test, by that guide's checklist, looks like this:

- The pixel sends the page view event back to Meta.
- The events you triggered show up in Test events, ending with the purchase.
- Test events shows the duplicate copy of an event as deduplicated, so one order means one purchase.
- Only one pixel ID is active on the storefront.

## How do you reconcile Meta's purchases against your Shopify orders?

Compare Meta's Purchase count in Events Manager against your Shopify order count for the same period, with test orders excluded and both set to the same time zone. ULTRO's rule for reading it: the two will not match exactly, but a count well above your orders points to double counting, and well below points to missing purchases. If the gap widens on days with more off-site payments, the channel is not filling in purchases where the pixel never ran.

Check server coverage too. Ecom-store reports that Meta says to aim for an event coverage ratio of 75%, meaning the share of pixel events also received through the Conversions API.

Compare values with care. Shopify says events that track an order value use the checkout total, including duties, taxes and discounts, while Shopify's net sales reports exclude taxes and shipping, so Meta's values can come out higher.

For the windows and figures to pull on the Google side, see [Google Ads conversion tracking on Shopify](/blog/google-ads-conversion-tracking-shopify).

## Does the Conversions API fix Google Ads and GA4 tracking too?

No. The Conversions API only talks to Meta; it sends nothing to GA4.

Google Ads conversion tracking runs through a different connection, the Google & YouTube app on Shopify, with its own duplicate-tag check; our guide to Google Ads conversion tracking on Shopify covers that setup and its reconciliation steps.

Even with both platforms configured correctly, expect some gap. [Google Ads help](https://support.google.com/google-ads/answer/6270625) says discrepancies against third-party analytics such as Shopify are often up to 20%, because the [attribution models differ](/blog/first-click-vs-last-click-attribution), and that reporting can lag by 24 to 48 hours.

## When is the data good enough to change ad decisions?

Treat the setup as reliable once events are deduplicating correctly, Purchase is arriving from both the browser and the server, and the gap against your Shopify orders is one you can explain. ULTRO suggests running that comparison after two to four weeks. Until then, judge campaigns on Shopify's own orders and revenue, not on Ads Manager's numbers.

Watch for one trap after switching the Conversions API on. ULTRO points out that a falling cost per acquisition in Ads Manager does not mean sales went up; part of it is simply that more purchases are now being tracked. Compare the period before and after against your own order and revenue numbers. Ads Manager, ads reporting and Events Manager also count differently, so compare like with like rather than mixing their figures.

If the real problem turns out to be too few purchases for Meta to learn from, that is a budget-structure question, covered in [CBO vs ABO on a small Meta ads budget](/blog/cbo-vs-abo).

## Which failure modes should a lean team watch for?

Four are worth planning around.

**Consent.** ULTRO is blunt that sending from a server does not make it acceptable to send purchases from shoppers who declined in your cookie banner. Store the consent state with the order and keep declined orders out.

**The pixel's data access setting.** Each pixel has one in Settings > Customer events. Ecom-store notes that Optimized is Shopify's default for app pixels and Always on is what Meta recommends. ULTRO lists this setting among the first things to check when Meta shows fewer purchases than Shopify.

**Older installs left pixel-only.** A Standard setting saved before November 11, 2026 keeps the Conversions API off, and Shopify notes that Events Manager does not display the old Standard, Enhanced or Maximum label. The only way to see it is to check an event's details for server activity.

**Build cost you cannot carry.** ULTRO's developer checklist for a custom sender shows the constraints: event_time can be at most 7 days old or the whole request fails; web events require action_source, event_source_url and client_user_agent; and an app reading emails or phone numbers from orders needs Shopify's protected customer data approval. That is maintenance, every month, for a team that may not have a spare hour.

## Frequently asked questions

### What is the Conversions API on Shopify?

The Conversions API on Shopify is the server-side half of Meta tracking: it sends events between Shopify's and Facebook's servers, running alongside the Meta pixel in the shopper's browser. Shopify says a browser-based ad blocker can prevent the pixel from sharing data, while data sent from server to server cannot be blocked that way, which is the practical reason to want the server-side copy running. On a new installation, connecting a pixel through the Facebook and Instagram by Meta channel turns it on automatically; there is no separate switch to find.

### Can you still choose Standard, Enhanced or Maximum data sharing?

No. Shopify removed the Standard, Enhanced and Maximum choice from the channel on November 11, 2026. A Standard setting, or data sharing turned off, saved before that date still applies, and reconnecting a dataset does not override it. To start sending server events from such an install, Shopify says to remove the channel, reinstall it, complete setup and connect your dataset.

### Does Shopify deduplicate Meta pixel and Conversions API events?

Shopify's own help pages do not say how the Facebook and Instagram by Meta channel deduplicates pixel and server events. ULTRO's comparison lists the event IDs as matched by the app, and Meta merges the two copies when the event ID and event name match within 48 hours. Confirm it yourself: Meta's Test events tool shows which events were deduplicated.

### Do you need a developer to set up the Conversions API on Shopify?

Not for the native route. The Facebook and Instagram by Meta channel is free on all Shopify plans, subject to store eligibility, and turning it on is a settings change, not a development task. Cost and development only enter the picture if you run a Conversions API Gateway or build your own server-side sender.

## Next step

Open Meta Events Manager, select your dataset, pick one event, and check whether server activity is recorded for it. If nothing shows, your install is likely still on an older Standard or turned-off setting; reconnecting the dataset will not reset it, so reinstalling the channel is the fix. If server activity is recorded, run the test order described above, then compare Meta's Purchase count with your Shopify orders after two to four weeks and put that comparison on a monthly reminder so drift gets caught early.

[StoreCMO is in development.](/product) We are building it to decide whether Meta's Conversions API data is trustworthy enough to act on.
