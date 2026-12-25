# 1,215 of My 1,463 Google Clicks Were Brand Searches — Auditing First-Touch Attribution Before You Cut Another Channel

![1,215 of My 1,463 Google Clicks Were Brand Searches — Auditing First-Touch Attribution Before You Cut Another Channel](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/1-215-of-my-1-463-google-clicks-were-brand-searches.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/107) — that copy has a reply box under it, and this one does not.*

ReelDrop had been live for two months. PostHog showed 1,118 signups. Stripe showed 28 paying customers and about CA$2,150 collected after refunds, before Stripe fees. Put those two numbers side by side and you get a signup-to-paid rate of roughly 2.5%.

That is the number most of us would build a channel plan on. It is also the number that turned out to be nearly useless, because of one line in Search Console: of the 1,463 clicks that arrived with a query attached, 1,215 were people typing the brand name "reeldrop."

Read that again. Eighty-three percent of the clicks credited to Google were people who already knew the product existed. They heard about it somewhere else, came back later, searched the name, and signed up. First-touch attribution handed the credit to Google anyway.

This is not a story about a broken analytics tool. PostHog and Stripe both did what they were asked to do. It is a story about a model — first touch — that is structurally guaranteed to mis-assign credit on any product where people hear about you first and search for you second. Which is most products. If you are about to cut a channel because its paid count looks thin in a first-touch report, the audit below is the thing to run first.

## What the Channel Report Actually Says

Here is ReelDrop's report as first-touch attribution renders it.

Search brought 472 signups and 8 paid customers, a 1.7% conversion. ChatGPT brought 83 signups and 6 confirmed paid, 1.2%.

Look at the spread. X converts at roughly four times the rate of search on a signup basis, and its absolute paid count — 3 — is only five behind search's 8, on less than a tenth of the signups. ChatGPT produced 6 paid customers from 83 signups. Per signup, both of those channels are doing far more work than the one with the biggest top-of-funnel number.

Now the channels with the biggest signup counts and no revenue at all. UGC creators: 107 signups, 0 paid. Referral program: 17 signups, 0 paid. That 107 is two and a half times X's signup volume, and the paid comparison is 0 to 3.

If your dashboard sorts by signups — and most do, because signups are the metric that populates fastest — UGC creators look like your second-best channel and X looks like a rounding error. Sort by paid customers and the ranking inverts.

One accounting note before you go comparing these to your own numbers. The signup counts come from PostHog and the paid counts and revenue come from Stripe. Those are two different systems with two different definitions of a user, so dividing one by the other gives you a directionally useful ratio, not a true conversion rate. The CA$2,150 is post-refund and pre-Stripe-fee, which means the money that actually landed is somewhat lower.

## Pulling the Brand-Query Share Out of Search Console

The audit itself takes about twenty minutes and costs nothing.

Open Search Console, go to the Performance report, and filter to clicks that have a query attached. Then go through the query list and tag each one by whether it contains your brand name. The ratio you want is brand-tagged clicks over total query-attached clicks.

For ReelDrop that came out to 1,215 over 1,463, or about 83%. That is the real size of the new-audience traffic Google sent — not 1,463, and certainly not 472 signups' worth of discovery.

Why this ratio falsifies first-touch is straightforward once you see it. A person sees your product on X or hears it on a podcast. They do not buy that day. A week later they type your name into Google, click the result, and sign up. First-touch attribution looks at the record, sees Google as the earliest touchpoint it captured, and credits Google. But Search Console's query field preserves the evidence of what they actually typed — your brand name — and that evidence says they arrived already sold.

The higher your brand-query share, the more of your search-attributed revenue is really a receipt for someone else's marketing. The lower it is, the more you can trust search attribution as-is. A product with a low brand share and a product with a high brand share can have identical channel reports and completely different underlying realities.

The same reverse-check applies to any channel, not just search. When a channel shows heavy signups and near-zero paid, you have two very different hypotheses to separate. Either the channel's audience was never going to pay, or the channel did the persuading and your landing page failed to close. UGC creators at 107 signups and 0 paid could be either. The brand-query data will not settle it for you, but it tells you which one to investigate first, and the two conclusions lead to opposite actions — cut the channel, or fix the page it points at.

Two practical costs. Search Console data lags two to three days, so this is not a live dashboard. And the brand tagging is manual judgment: misspellings, capitalization variants, and queries with words appended after the brand name all have to be counted as brand. Miss the variants and your brand share comes out artificially low, which is the error that flatters search rather than indicting it.

## Three Acquisition Paths That Worked, and Where Each One's Attribution Breaks

The audit is only worth running if you have channels to audit. Here are three paths other builders have documented, each with the attribution trap baked into it.

Paid ads first, organic later. One developer started at a $5 per day budget split across India and US campaigns, pulling 7–8 users per day early on, and reached 20-plus paying customers within 65 days. Then they gradually reduced ad spend and let organic take over, ending at 1.6k+ signups and 60k+ visitors. The trap: every signup that arrives after the ads taper off gets credited to organic search or direct, even though a chunk of those people first saw the product during the paid period. The 65-day timeline is worth noting too — 20-plus paid customers over 65 days is roughly two a week, not a spike.

Manual outreach, zero ad spend. Purple Palm AI sells to e-commerce owners and got its first paying customer in September 2025 through Instagram DMs and forums, reaching 12 paying customers and 116 total registered users by February 2026 on €0 of ad spend. That signup-to-paid ratio is a useful early signal, and manual DM attribution is the cleanest data you will ever have, because you personally sent every message and know exactly which conversation converted. It also does not scale, and the same builder later optimized onboarding so free users generate content immediately after signup and moved Google page performance from 35 to 72, which is the work that has to happen once manual stops being enough.

Organic social as the whole engine. One AI micro-SaaS built 90% of its traffic from raw native content on TikTok and Instagram Reels — messy voice notes versus the cleaned-up output — and reached roughly 6,000 users and $4,500 MRR before selling at a low-to-mid five-figure price. The builder's own read on paid ads was blunt: organic social was exhausting, but it was what actually moved the needle when paid ads were failing. This path has the worst attribution problem of the three, because TikTok and Reels traffic mostly arrives without UTM parameters. It lands as direct or as a brand search, and both of those get filed under "not social."

The common thread: none of these three treated signup count as the goal. That is the same lesson in ReelDrop's data, where the largest-signup channel produced zero revenue. And the failure cases point the same direction — one founder fought the product onto Product Hunt's top five of the day and into the newsletter and got zero paying customers, while a small paid test of €25 on Meta Ads for 80 clicks and €30 on Reddit for 40 clicks produced zero signups on both.

## What to Cut, What to Keep, and What the Audit Cannot Tell You

The cutoff rule is not to cut every channel with low signups. It is to cut channels with low paid customers and a high brand-query share — because that combination means the channel's signups were going to arrive from somewhere else anyway, so removing it costs you nothing in revenue.

Run ReelDrop against that rule. UGC creators at 107 signups and 0 paid and the referral program at 17 and 0 are the first things to investigate, not the first things to delete. X, at 42 signups and 3 paid for roughly 7%, is the highest output-per-signup channel in the entire report and should not be touched just because the absolute number is small.

Three costs to be honest about before you restructure a budget on this.

The brand-query share can falsify search's attribution but it cannot tell you which channel actually planted the seed. To answer that you need another data source, such as a "how did you hear about us" field on the signup form.

The audit is also a snapshot, not a permanent truth. ReelDrop was two months old when its brand-name share was measured, and a brand-new product name produces exactly this kind of lopsided brand share — people searching a word that only exists because you coined it. As the name drifts toward generic usage, the ratio falls, and the conclusion you drew in month two will not hold in month eight.

Rerun it quarterly.

And the one that matters most: fixing attribution does not change a single number in the revenue column. ReelDrop's 28 paid customers and CA$2,150 are already banked. All the audit changes is where the next dollar of spend goes. Which is why it belongs in the same category as cutting a subscription you forgot about, not in the same category as a growth tactic.

The question worth sitting with is not whether your report is wrong — it almost certainly is, in the same direction. It is whether you would rather trust the dashboard that made you feel good about signups, or the Stripe number that tells you what people actually paid for.

Those two rarely agree, and only one of them pays rent.

*Also readable on [Telegraph](https://telegra.ph/1215-of-My-1463-Google-Clicks-Were-Brand-Searches--Auditing-First-Touch-Attribution-Before-You-Cut-Another-Channel-12-17).*


---

**Read next**

- [Top 5 on Product Hunt, Zero Paying Customers: The Channel Ledger That Decides Your Launch Budget](top-5-on-product-hunt-zero-paying-customers-the-channel.md)
- [Your Channel Report Is Lying — 1,215 of 1,463 Branded Search Clicks Came From Somewhere Else](your-channel-report-is-lying-1-215-of-1-463-branded-search.md)
- [We Hit Product Hunt Top 5 and Got Zero Paying Customers. A Reddit Post Got Us Five.](we-hit-product-hunt-top-5-and-got-zero-paying-customers-a.md)

[All 91 write-ups](../README.md)

The 14 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1192 more, as JSON and CSV.

Topics: [SaaS Business](../topics/saas-business.md) · [Startup Strategy](../topics/startup-strategy.md) · [Micro SaaS](../topics/micro-saas.md) · [Digital Marketing](../topics/digital-marketing.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** What share of your own Search Console clicks carry your brand name? Reply with that percentage — reply in one number, from memory, no lookup needed. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/107).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2F1-215-of-my-1-463-google-clicks-were-brand-searches.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2F1-215-of-my-1-463-google-clicks-were-brand-searches.md&title=%5Bcorrection%5D+1%2C215+of+My+1%2C463+Google+Clicks+Were+Brand+Searches+%E2%80%94+Auditing+First-Touch+Attribution+Before+You+Cut+Another+Channel) — that form knows
which write-up you came from too; corrections and counter-data are the point.
