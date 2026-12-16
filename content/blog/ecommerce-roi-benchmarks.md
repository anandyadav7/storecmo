---
title: "ROI Benchmarks for Ecommerce: Set Targets You Can Afford"
description: "Break-even ROAS, CAC payback and a store's own benchmark ranges come from margin, AOV and order data, each calculated step by step with a worked example."
publishedAt: 2026-12-16
updatedAt: 2026-12-16
category: Ecommerce growth
tags: roi benchmarks, break-even ROAS, cac payback, contribution margin, average order value
seoTitle: "ROI Benchmarks for Ecommerce: Set Targets You Can Afford"
seoDescription: "Ecommerce ROI benchmarks mislead when copied from industry averages; build your own targets from margin, AOV and payback period instead."
---
Set your ROI targets from your own margin, average order value and payback period, not from a published industry average. A benchmark table that does not know your gross margin cannot tell you whether a given return on ad spend makes money or quietly loses it.

That is the whole argument. An outside average is useful for one thing: a rough sanity check on your category. The numbers that should drive a budget decision are arithmetic you can run from your own Shopify reports.

Run that arithmetic in the order below, set the floor and target it produces, and watch the places where your own numbers still get you into trouble.

## What are ecommerce ROI benchmarks, and why do copied averages mislead?

Ecommerce ROI benchmarks measure what a store gets back from its marketing spend: return on ad spend, cost per acquisition, payback period, plus the conversion rate and average order value that feed those numbers. The published kind are averages across panels of other stores, and the panel is the problem.

[DataOrganizer](https://dataorganizer.io/en/ecommerce-benchmarks-build-own-norm/) names five variables that break the comparison before it starts: industry and purchase cycle, basket value, the share of branded traffic, device and source mix, and the report's own methodology. Its example compares two shops: "Shop A," with a €15 accessories basket, and "Shop B," with a €225 furniture basket. Both record a 2.0% conversion rate, but DataOrganizer reads that as a possible basket problem for Shop A and an outstanding result for Shop B, the same number meaning opposite things once basket value differs.

The panel also skews toward big brands. [Smart Insights notes](https://www.smartinsights.com/ecommerce/ecommerce-analytics/ecommerce-conversion-rates/) that Dynamic Yield's conversion data, one of the benchmark sources it reviews, comes from 400+ brands whose largest customers are multichannel retailers like Decathlon and Sephora, so its conversion rates tend to run higher.

There is also a commercial reason these pages exist: our post on [repeat purchase rate benchmarks](/blog/repeat-purchase-rate-benchmarks) found that the two benchmark pages it examined each closed with an offer tied to their own number, Prooflytics inviting a walkthrough of its own repeat purchase tracking and BS&Co offering a free audit against its own benchmark. Treat a published benchmark as a starting sanity check, never a target, and check who was measured before adopting a figure.

## What is contribution margin, and why does it decide your ROAS target?

Start with contribution margin, because every other target derives from it. Contribution margin is the percentage of revenue remaining once you've deducted every cost that rises with each individual sale: product cost, shipping, fulfillment, payment fees, discounts and returns.

[Aspire Ads](https://aspireads.com/blog/break-even-roas-for-ecommerce-build-a-target-from-contribution-margin), a Meta ads management agency, makes the distinction that matters here: a gross product margin alone may miss costs that determine whether an acquired order is economically useful. The [ecommerce profit margin calculator](/tools/ecommerce-profit-margin-calculator) walks the cost lines in one place.

Once you have that percentage, break-even ROAS is one divided by it. Different guides compute that percentage differently: some net out only product cost, others net out returns, shipping and fees too. The figures below use the fuller version, because that is the number that decides what you can actually afford to spend.

[Krolog](https://krolog.com/blog/e-commerce-marketing/good-roas-for-ecommerce-2026/) shows why a shared ROAS target is meaningless with a two-brand comparison: a brand at $100 AOV with a 70% gross margin and a brand at $100 AOV with a 25% gross margin can report the same 4:1 ROAS, and only one of them has much margin left for fulfillment, returns and overhead.

Aspire Ads flags one caveat worth keeping: the 1-divided-by-margin shortcut only holds when the revenue you recorded and the revenue behind your margin figure are the same number, and it ignores any cost outside that model. It is a floor for ad spend, not a business-wide break-even rule.

## How do you calculate the floor your ads have to clear?

Work from average order value down to contribution per order, then divide. The step order below follows the method published by [Push Analytics](https://pushanalytics.com/tools/break-even-roas-calculator): subtract returns from order value first, take product cost on kept sales only, then subtract shipping, fulfillment and fees on every order, because you rarely get those back on a refund.

Take a store with these assumptions: average order value after discounts of $62, product cost at 38% of kept sales, shipping and packaging of $7.50 per order, payment and app fees of 3%, and a return rate of 6%.

1. Kept sales: $62 x (1 - 0.06) = $58.28
2. After product cost: $58.28 x (1 - 0.38) = $36.13
3. After shipping and packaging: $36.13 - $7.50 = $28.63
4. After fees: $28.63 - ($62 x 3%) = $26.77

That leaves a contribution margin of $26.77 / $62 = 43.2%, and a break-even ROAS of $62 / $26.77 = 2.32x.

That 2.32x is the floor. Push Analytics uses AOV before returns in the final division deliberately, because that is the sales figure Meta and Google report. If your AOV is a guess rather than a figure, pull it from your orders first with the [average order value calculator](/tools/average-order-value-calculator), and check the result against the [break-even ROAS calculator](/tools/break-even-roas-calculator).

## What target should sit above the floor?

Add the profit you want to keep per order on top of the floor, then recalculate. Reaching break-even only means a campaign has covered its own cost. Rent, software and the hours spent running the store still have to come from somewhere else.

Continuing the same $62 example: keeping 15% of that order, $9.30, means the most you can spend on ads per order is the $26.77 contribution minus $9.30, or $17.47, putting the target ROAS at $62 / $17.47 = 3.55x. That target, not the floor, is what goes into Google Ads or Meta.

The gap between floor and target widens fast at thin margins. [7SEA Marketing](https://7seamarketing.com/blogs/guides/break-even-roas-calculator) publishes a table showing this: at a 30% contribution margin, break-even sits at 3.33x and a 20% profit target needs 10.00x. At a 50% margin, break-even drops to 2.00x and the same 20% target needs only 3.33x. 7SEA's advice is that brands in the 30% row should fix unit economics before scaling ads.

One more adjustment before you commit the number: platform ROAS is attributed revenue divided by platform spend, which is not the same as the revenue Shopify records. 7SEA Marketing's advice is to compare campaigns against each other on platform ROAS, but judge overall profitability on blended ROAS, total Shopify revenue divided by total ad spend, against the break-even figure.

## How long should it take to earn the acquisition cost back?

Payback period is the benchmark that governs cash. [Revenue Map](https://revenuemap.app/blog/ecommerce-unit-economics) calculates it as CAC divided by (AOV x gross margin % x purchase frequency per month), with targets by segment: under 8 months for consumable DTC, under 12 for durables, under 6 for subscription boxes and commodity ecommerce, and under 9 for marketplace sellers. Above 18 months, it says, puts serious strain on working capital.

Revenue Map frames the companion ratio as LTV:CAC, where 3:1 is the widely cited healthy mark and below 1.5:1 at scale is a structural problem that marketing efficiency alone cannot fix. Run your own numbers through the [CAC to LTV ratio calculator](/tools/cac-ltv-ratio-calculator) to see where you land.

Use margin-adjusted lifetime value, not raw revenue, when you set it against CAC: Revenue Map's formulas run AOV through gross margin for exactly this reason. Sources define CAC and LTV slightly differently, so if you use Revenue Map's targets, calculate with Revenue Map's definitions. Our walkthrough of [customer lifetime value calculation for ecommerce stores](/blog/customer-lifetime-value-calculation-ecommerce) covers the stage-by-stage version.

Get CAC right too. [Superspeed](https://superspeedapp.com/blog/shopify-ltv-and-cac) counts agency or freelancer fees, influencer costs and first-order discounts alongside ad spend. Its example is a store spending $10,000 a month on Meta plus $2,000 on an agency and giving first-order discounts averaging $12 to 400 new customers: ($10,000 + $2,000 + $4,800) / 400 comes to $42 per customer. (Superspeed's page prints $41.50, but its own inputs add up to $42.)

## How do you turn your own store history into a benchmark table?

Build a range for each metric from comparable periods, then read this month against that range instead of a stranger's average. DataOrganizer calls this your own norm: the range of typical values for a metric, derived from your store's own history and adjusted for season and weekday, because no other store shares your exact mix of industry, basket, brand and traffic. The only store with that exact mix is yours, a year ago.

In practice that means a short table: mobile conversion rate, desktop conversion rate, average basket, blended marketing efficiency, and your break-even ROAS as a fixed line. DataOrganizer sets each metric's range from the comparable period a year earlier plus the average of the most recent full periods. The question stops being "is 1.8% good?" and becomes "why is desktop below its own range?"

For the conversion rate and AOV rows, model the lift you're chasing with the [ecommerce conversion and revenue lift calculator](/tools/ecommerce-conversion-rate-calculator) before you set the range.

## When is a published benchmark still worth a look?

As a category sanity check, never as a target.

The useful version is directional. Smart Insights reports that in Dynamic Yield's data over the past twelve months, Food & Beverage saw the highest conversion rates at 4.9% and Home & Furniture the lowest at 1.4%. If you sell furniture and have been measuring yourself against an all-ecommerce average, that spread tells you something real before you rebuild a checkout that was never broken.

[Conversion Studio](https://conversion.studio/blog/ecommerce-benchmarks) treats outside figures as a diagnostic baseline rather than a ceiling, and recommends benchmarking against the top 25% of your industry instead of the average, which it says includes stores with broken checkouts, abandoned sites and mismanaged campaigns.

Our view: the only outside numbers worth building into a decision are the ones built from arithmetic rather than a panel. DataOrganizer's list of these hard thresholds includes break-even ROAS from your own margin, whether your basket's margin can carry its delivery cost, and whether your measurement actually covers your orders. DataOrganizer's own verdict on the rest: published benchmarks "can serve as a curiosity over coffee", while decisions are made on your own norm.

## Where does building your own benchmarks go wrong?

One common failure is treating a stale floor as current. Your break-even ROAS shifts whenever shipping rates, product costs, discount depth or return rates shift. Aspire Ads advises revisiting the model when shipping arrangements, product mix or return behavior change rather than keeping an old target indefinitely; 7SEA Marketing suggests re-running the calculation every quarter and after any price, cost or shipping change.

A second failure is a history too thin to form a range: a store six months old has no comparable period from last year. Until it does, the floor from margin is the only benchmark available, and that's fine. It's the one that decides whether to keep spending.

Third, your own norm resets when you change the store. DataOrganizer's caution is that after a new theme, a pricing change or a new channel, the ranges have to be set again from the date of that change; otherwise a comparison across that line measures the change rather than performance.

Fourth, attribution. Aspire Ads puts it plainly: a platform attributes sales; it does not certify incremental contribution. It recommends asking the media side to report both platform ROAS and completed-order economics, and investigating tracking and order mix when the two disagree, rather than simply changing the bidding target.

And a practical one for a one- or two-person team: keep the benchmark table short enough that someone actually opens it.

## Frequently asked questions

### What are ecommerce ROI benchmarks?

Ecommerce ROI benchmarks are reference figures for what a store earns back on its marketing spend, covering return on ad spend, cost per acquisition, payback period, and the conversion rate and average order value that feed into those figures. Published versions are usually averages pulled across panels of other stores. The version that should actually drive your budget is calculated from your own margin, AOV and repeat purchase behavior.

### What is a good ROAS for ecommerce?

Good is relative to your own break-even point, not a shared number. 7SEA Marketing puts it this way: a 3x ROAS is excellent at an 80% contribution margin but a loss at 30%, and once the profit you want to keep is added, most D2C targets land between 2.5x and 4x. Krolog cites 2026 benchmark sources that put Google Ads ROAS around 3:1 to 6:1, while warning that a single average can hide how different two stores' underlying economics are.

### How do you calculate break-even ROAS?

Divide one by your contribution margin. Work out that margin by starting from average order value, subtracting returns, then product cost on the sales you actually keep, then shipping, fulfillment, and payment and app fees on every order, and dividing what's left by the order value. A $62 order with a 6% return rate, product cost at 38% of kept sales, $7.50 of shipping and packaging and 3% fees leaves a 43.2% contribution margin, putting the break-even ROAS at about 2.32x.

### What is a healthy CAC payback period?

Revenue Map's targets are under 8 months for consumable DTC, under 12 months for durables, and under 6 months for subscription boxes, with anything above 18 months flagged as serious strain on working capital. Calculate payback as CAC divided by (AOV x gross margin % x monthly purchase frequency), and count agency fees and first-order discounts in CAC.

## Next step

Open your last 90 days of orders and calculate one number: contribution per order, after product cost, shipping and packaging, payment and app fees, and returns. Divide average order value by that contribution: that's the break-even ROAS every campaign has to clear. Set your target above it and put a date on when you'll recalculate.

Do that before building any benchmark range from history. The floor is the one number that's true on day one, with no comparable period required.

[StoreCMO is in development.](/product) We are building it to set ad targets from a store's own margin, AOV and payback period rather than a published average.
