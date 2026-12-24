# 1,118 Signups, 28 Paying Customers — and Why 83% of That "Google" Traffic Was Fake Attribution

![1,118 Signups, 28 Paying Customers — and Why 83% of That "Google" Traffic Was Fake Attribution](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/1-118-signups-28-paying-customers-and-why-83-of-that-google.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/108) — that copy has a reply box under it, and this one does not.*

On 20 October 2026, the founder of ReelDrop posted two months of numbers to r/SaaS: 1,118 signups in PostHog, 28 paying customers in Stripe, roughly CA$2,150 collected after refunds and before Stripe fees. In the same post, one channel was clearly the hero — search, with 472 signups and 8 paid conversions, a 1.7% rate, measured on first-touch attribution.

Then the post did what most channel reports never do. It opened Search Console. Of 1,463 clicks that had a query attached, 1,215 were people typing "reeldrop." That's 83%. Every one of those people already knew the product's name before they searched. Whatever put the name in their head, the report booked the credit to Google.

What follows is that hole, the arithmetic behind it, and a check you can run in about an hour before you raise a budget.

## What the Channel Table Looks Like, and What's Wrong With Its Shape

Five rows carry most of the story, all of them on first-touch attribution:

- Search: 472 signups, 8 paid, 1.7%
- ChatGPT: 83 signups, 6 confirmed paid, 1.2%
- X: 42 signups, 3 paid, about 7%
- UGC creators: 107 signups, 0 paid
- Referral program: 17 signups, 0 paid

 The remainder lives in rows the post doesn't name, which is a small lesson on its own: a channel table that only shows the interesting rows is a table nobody can audit.

Look at the shape rather than the totals. The biggest row by signups converts at 1.7%. The smallest row converts at about 7%. The channel that delivered 107 signups — nearly a quarter of X's traffic times two and a half, and more than ChatGPT's — returned zero paying customers. If you were holding that budget, you'd have one instinct: pour more into search, kill the UGC program. That instinct is exactly backwards, and the table is trying to tell you so.

The same pattern shows up outside this one product. A developer who spent about €25 on Meta Ads bought 80 clicks and zero signups, then spent about €30 on Reddit for 40 clicks and zero signups. Cheap traffic, no registrations. Small paid experiments on an early product mostly measure whether your landing page converts strangers, not whether the channel works.

Search can also plainly work. Another developer started Google Ads at $5 a day across India and US campaigns, picked up 7–8 users a day, and reached 20+ paying customers inside 65 days. Later they dialed the ad spend down and let organic content carry growth to 1.6k+ signups and 60k+ visitors. Both results live inside the same word, "search," which is why the word is useless on a report.

Google Ads doesn't reach me.

## How an 83% Brand-Query Share Turns Google Into a Fake Channel

Search Console is the only place in this stack where you can see what a person actually typed. Clicks without an attached query tell you nothing about intent; clicks with one tell you almost everything. That's the entry point for the whole audit.

When 1,215 of 1,463 query-attached clicks are your own product name, the search row is mostly a return path, not a discovery path. Somebody read a post, watched a video, got a DM, remembered the name three days later, typed it into Google, clicked the first result, signed up. First-touch attribution sees one touch it can name and hands it the conversion. The 472 signups and 8 paid customers sitting under "search" are a blend of new discovery and this kind of round trip, and the report has no way to separate them.

The 472 signups don't convince me.

The manual-acquisition case shows how much of the real work happens before the search. Purple Palm AI, an AI SaaS aimed at ecommerce owners, spent €0 on ads, grew through Instagram DMs and forums by hand, and went from a first paying customer in September 2025 to 12 paying customers and 116 total registered users by February 2026. If any of those 116 later typed the brand name into a search box, a first-touch report would file them under Google.

That same founder did make one change that a channel report would never credit: onboarding was rewritten so free users start generating content immediately after signup, and the page performance score moved from 35 to 72 on Google's own metrics, with landing page and dashboard made fully mobile-ready. None of that shows up as a channel — all of it shows up as a better conversion rate on traffic that some other row claims.

The reverse is also true, so don't overcorrect. One developer launched, waited 2.5 months with no paying customer at all, and then got their first $7 from someone who found the product through Google organic search. Search does bring strangers. It just doesn't bring only strangers. I'd call that 2.5-month figure inflated.

The same distortion runs in the other direction, and it's worth checking before you conclude that search is doing the work. ReelDrop's own numbers put 107 signups from UGC creators at zero paid customers and 17 referral signups at zero paid, while X produced 3 paid customers from 42 signups — roughly 7%, an order of magnitude better than either high-volume channel. A report sorted by signups would rank UGC first and X third. A report sorted by revenue would invert it. Whichever column you build the dashboard on decides which channel you keep feeding.

The same trap catches the channels you'd expect to be clean. One founder spent real money securing a Product Hunt editorial feature and hired an agency to push the launch into the day's top five, complete with newsletter placement — and got not a single paying customer out of it. Another ran €25 through Meta Ads for 80 clicks and €30 through Reddit for 40 clicks, and both returned zero signups. The spend is legible, the failure is legible, but neither teaches you anything about where the eventual customers came from, because the answer was somewhere the ad dashboard doesn't look.

One caveat worth keeping straight: Search Console only exposes the subset of clicks that arrive with a query attached — in ReelDrop's case, 1,463 clicks carried a query, and 1,215 of those were people typing the brand name. So that share describes the visible slice, not all Google traffic. It makes the figure directional rather than precise — and still far better than a channel report that flattens both kinds of visitor into a single row.

Search Console misses my traffic.

The working rule is simple. High brand-query share means that row is mostly return traffic; the non-brand long tail is the part that resembles acquisition. If you can't split those two, you're grading a channel on a number that can't move.

## The Check I'd Run Before the Next Budget Increase

Four steps, in order, and none of them costs money.

1. Bucket your query-attached clicks by brand and non-brand, then compute the share. ReelDrop's version: 1,215 brand queries out of 1,463 total, which makes the brand bucket the larger of the two — those are people typing in a name they already heard somewhere else. You only need two columns and a calculator.
2. Re-split the search row of your channel table by the same two buckets. Whatever signups and paid customers survive on the non-brand side are the only part you can defend as acquisition, and therefore the only part worth scaling.
3. Subtract before you add. Channels with heavy signups and zero paid customers go first — UGC creators at 107 signups and 0 paid, the referral program at 17 and 0. Cut them, or find out why they
4. Move the budget to the small channel that already converts, and accept that it stays small. X produced 42 signups and 3 paid customers at roughly 7%, four times the conversion of the search row. It will not fill a dashboard. It does pay for itself. The 42-signup X channel

For a benchmark on what deliberate, unscalable work converts at: one operator ran 20 real conversations a day with potential customers on Reddit, at roughly a 5% conversion rate, which works out to about one productive conversation per day and 30 warm prospects in 30 days — 30 paying customers in six weeks. The way they found those people was to search for posts where the customer describes the problem in their own words — the language of spending three hours a day hunting for leads on Reddit. That phrasing is the customer talking about the problem themselves, which is what you want to type into a search box instead of a keyword tool.

The price of the check is an hour of manual bucketing in Search Console, which is free. The price of skipping it is that you keep making budget calls off a table where the largest row is measuring your own returning visitors.

## My Bet: Brand-Query Share Belongs in the Regular Report

I'll take the bet: any product with a name people can remember will keep having its returning visitors counted as search acquisition, and ReelDrop's brand-query share is not a freak result. The evidence is one product and one query bucket — 1,215 clicks out of 1,463 — so treat it as a strong hint, not a law.

The opposing evidence matters too. That developer who cut ad spend and let organic take over, ending at 1.6k+ signups and 60k+ visitors, is a case of channels feeding each other rather than one channel winning. Which means "find the real channel" is the wrong question. Attribution will never hand you a clean culprit, because there isn't one.

So the action is narrow. Run the brand-query check before each budget increase, and let the share decide how much of that search row you're willing to call acquisition. Where the threshold sits is genuinely unsettled — nobody has published a defensible number for "too much brand" — and one founder's own split, 1,215 brand-name searches out of 1,463 clicks that carried a query, is only a sample you can recompute yourself.

An hour, no spend, one column of percentages. That's the whole cost of not being fooled next quarter.

*Also readable on [Telegraph](https://telegra.ph/1118-Signups-28-Paying-Customers--and-Why-83-of-That-Google-Traffic-Was-Fake-Attribution-12-24).*


---

**Read next**

- [107 Signups, 0 Customers — A Channel-by-Channel Paid-Conversion Teardown](107-signups-0-customers-a-channel-by-channel-paid.md)
- [1,215 of My 1,463 Google Clicks Were Brand Searches — Auditing First-Touch Attribution Before You Cut Another Channel](1-215-of-my-1-463-google-clicks-were-brand-searches.md)
- [Top 5 on Product Hunt, Zero Paying Customers: The Channel Ledger That Decides Your Launch Budget](top-5-on-product-hunt-zero-paying-customers-the-channel.md)

[All 90 write-ups](../README.md)

The 17 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1159 more, as JSON and CSV.

Topics: [Revenue Growth](../topics/revenue-growth.md) · [Startup Strategy](../topics/startup-strategy.md) · [SEO](../topics/seo.md) · [Technology](../topics/technology.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** For your own product, what share of your search clicks are brand-name queries? Reply with that rough percentage — a single number from memory — saying where the answer goes. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/108).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2F1-118-signups-28-paying-customers-and-why-83-of-that-google.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2F1-118-signups-28-paying-customers-and-why-83-of-that-google.md&title=%5Bcorrection%5D+1%2C118+Signups%2C+28+Paying+Customers+%E2%80%94+and+Why+83%25+of+That+%22Google%22+Traffic+Was+Fake+Attribution) — that form knows
which write-up you came from too; corrections and counter-data are the point.
