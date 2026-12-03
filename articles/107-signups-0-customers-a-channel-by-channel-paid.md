# 107 Signups, 0 Customers — A Channel-by-Channel Paid-Conversion Teardown

![107 Signups, 0 Customers — A Channel-by-Channel Paid-Conversion Teardown](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/107-signups-0-customers-a-channel-by-channel-paid.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/101) — that copy has a reply box under it, and this one does not.*

While this is for indie developers who already have a pile of signups and cannot say which channel actually produced a paying customer, if you have not launched yet, or your goal is follower count, this won't help you — go build the paywall first. The method below is a straight read of one product's numbers: ReelDrop, two months after launch, 1,118 signups in PostHog against 28 paying customers in Stripe, roughly CA$2,150 collected after refunds and before Stripe fees. The uncomfortable part is not the 2.5% overall conversion. It's that the channel with 107 signups produced zero paying customers, while a channel with 42 signups produced three.

What follows is five steps, in the order I'd run them, each with the way it usually goes wrong.

## Pull signups and payments into one table, keyed on the same channel

Most channel dashboards sort by signups, because signups are the number that arrives first and the number that moves. That sort is the bug. It systematically pushes your hours and your budget toward the channels that don't pay.

The fix is mechanical. Take signups from PostHog, take payments from Stripe, attribute both on first touch, and put them in one two-column table per channel, which for ReelDrop looks like this: search brought 472 signups and 8 paid customers, about 1.7%. ChatGPT brought 83 signups and 6 confirmed paid, about 1.2%. X brought 42 signups and 3 paid, roughly 7%. Then the two channels nobody would have guessed: UGC creators, 107 signups, 0 paid. Referral program, 17 signups, 0 paid. Those two together are a pile of signups and not one dollar. The lesson isn't that those channels are worthless — it's that signup volume and revenue are two different numbers, and only the second one pays rent. A channel can look like traction on a dashboard and be pure cost in the bank account.

If you build that table and stop there, you'll make a confident wrong decision. Attribution lies, and it lies in a specific direction. Of the 1,463 Search Console clicks on ReelDrop that had a query attached, 1,215 were people typing the brand name "reeldrop." Those are not search-discovered users. Those are not search-discovered users, because they heard about the product somewhere else, then came back and searched for it by name, and the last-touch credit went to Google, which means your best-performing channel in the table may just be the one where people go to type in a name they learned elsewhere.

This is the step where I think most people quietly fail, and it isn't a data problem. The query is easy. The hard part is that you have already spent weeks on one channel, and when the table says it produced zero paid customers, you will find a reason the table is wrong.

## Search for the sentence your buyer writes, not the category your product belongs to

Nobody searches for your product category. They search for the sentence that describes their Tuesday. On Reddit, that means looking for posts where someone describes that exact problem in their own words — the person spending three hours a day hunting for leads is your customer, and they have already told you what they'd pay to stop doing it. Search for those posts, then reply where it counts: one developer started 20 real conversations a day and landed 30 paying customers in six weeks, roughly a 5% conversion rate.

The operating loop is small. Find 50 people already discussing the problem. Reply to them. DM only the ones who seem serious. Give them something useful by hand first, and only then show the product.

The reply itself is where the whole thing turns. Don't pitch. Don't drop a link. Just help. When you are consistently the most helpful person in a thread, people click your profile on their own. That sounds soft until you watch what happens when you break it: the moment a comment reads like a pitch, the people who would have given you feedback disappear too, and feedback is the thing you actually needed from them.

The failure mode here is treating this as a volume game. Someone sends 500+ DMs, most get ignored, a small percentage reply, and a few try the product. Low reply rate is expected and fine. What kills it is the pitch inside the DM, because then even the small percentage that would have replied has a reason not to.

If you take one thing from this step: the wording is not the hard part. Sitting on your hands and not selling is the hard part. I'd bet most people fail this step within the first twenty messages, not the first two hundred.

## Run twenty conversations a day as a capacity number, not a vibe

Manual outreach is estimable. Twenty conversations a day at a 5% conversion rate is one conversation per day that leads somewhere. Thirty days is thirty warm prospects. Six weeks of that is 30 paying customers. You can argue with the 5%, but at least you're arguing with a number instead of a feeling.

The compounding version of the same motion: participate in one relevant subreddit conversation a day for three weeks straight, and you get to 10–15 real user replies per day, which is where the first 10 paying customers came from. There's a semi-automated variant too — automate the first touch with GPT-4, take over the follow-up by hand, first 10 customers in about two weeks.

Now the honest limitation. Manual conversation does not scale. One developer's first three paying customers all came from DMs and conversations he started himself, and that path doesn't automate. That's exactly why it works as a first-customers tactic and fails as a long-term channel. It's a bridge, not a road.

The week it breaks is week two. Replies haven't accumulated yet, the daily number feels like shouting into a well, and the temptation to go back to ads is strongest right before the curve bends. If you can't commit to the full six weeks, don't start — a partial run teaches you nothing and costs you the same hours.

## Cut the high-signup, zero-payment channels and move the hours to conversations

A channel earns its place on paid customers, not signups. UGC creators: 107 signups, 0 paid. Referral program: 17 signups, 0 paid. X: 42 signups, 3 paid. The two zero-payment channels have roughly three times X's signup volume and none of its revenue.

The decision rule I'd use: compute paid divided by signups per channel, then multiply by the hours per week it takes to keep that channel alive. What you're buying with the cut is not immediate revenue. It's hours, returned to the one action that has already been verified to produce paying customers.

The failure mode is psychological, and it's stronger than the arithmetic. 107 signups feels like momentum. Zero dollars feels like a rounding error. The signup number will convince you that you're close, and you'll add budget instead of cutting.

Where I'm genuinely unsure is timing. If signups just started climbing on a channel, cutting it in week two may be premature — some channels have a long lag between registration and the moment a user's problem becomes urgent enough to pay for. I don't have a clean rule for that lag, and I'd rather say so than invent one.

## If you run a public event, count attention and relationships — not conversions

A giveaway can produce real reach. One post in a giveaway subreddit offering 50 lifetime licenses and 500 three-month licenses pulled 20k+ views. But read where the views came from: hours spent replying to people, fixing bugs, answering questions. Not the prizes.

And the conversions came from somewhere stranger. A user messaged to say the developer had done something wrong with the lifetime terms. The developer sent a lifetime access link anyway. A few days later that user posted the app in a Facebook LTD group, and that single post brought the first 5 paying customers.

The failure mode is putting a giveaway in the same ROI spreadsheet as your channels. Its output is attention and relationships, and those convert indirectly, late, and through people you can't predict. That's structurally the same trap as ReelDrop's UGC channel — big volume, zero direct payment. This one is the most deceptive of the five steps, because the event metrics look great and cutting it feels like turning down free reach.

## Put the paywall up before the product is finished

The moment there's a payment link, first revenue is measured in hours. One product got its first sale exactly 5 hours after the paywall went up, then $90 across 3 sales in the next 3 days. The groundwork was 30 days of posting the tool in action on Reddit and daily progress posts in the X Build In Public community, which produced 5,000 visitors and 367 users.

Don't wait for feature completeness. One product launched with 60% of its planned features and had 23 paying customers in the first 5 days, 47% of them from a single Reddit comment. "Not done yet" is a reason to delay the paywall, and it's usually the wrong one.

The first thing to do after the first sale is not a growth tactic. Send the early adopters an email — "Thank you for being an early adopter!" — and ask for feedback. What comes back turns into feature requests you can actually build.

The failure mode here is pricing too politely. A first sale at a price that doesn't sting tells you almost nothing about willingness to pay, and you'll be back to guessing.

## When not to run any of this

Three cases where I'd skip the whole teardown.

If there's no payment link, there's nothing to attribute. The 5-hours-to-first-sale story above assumed a paywall already existed. Build that first, then come back to the table.

If your category gets distribution from platform search rather than conversation, the twenty-conversations-a-day model doesn't transfer. One product was indexed on Google less than a week after launch and had its first customers from that, on the way to roughly 170 paying users and 600 free users.

For that product, the channel table matters far more than the DM queue.

And if you're not willing to personally reply to posts, fix bugs, and answer questions, don't start. The 20k+ views were bought with hours of one-by-one replies. The time cost is the method. There's no version of this where you skip it and keep the result — the developers whose first customers came from DMs and conversations they started themselves are the clearest evidence of that.

The people I'd actively talk out of this are the ones looking for a way to get paying customers without showing up. That path exists, but it runs through paid ads and platform indexing, and it's a different article.

*Also readable on [Telegraph](https://telegra.ph/107-Signups-0-Customers--A-Channel-by-Channel-Paid-Conversion-Teardown-11-29).*


---

**Read next**

- [Your Channel Report Is Lying — 107 Signups, 0 Paying Customers](your-channel-report-is-lying-107-signups-0-paying-customers.md)
- [Your Channel Report Is Lying — 1,215 of 1,463 Branded Search Clicks Came From Somewhere Else](your-channel-report-is-lying-1-215-of-1-463-branded-search.md)
- [The Hidden Cost of AI Automation: Turning Human Instincts into Rules](the-hidden-cost-of-ai-automation-turning-human-instincts.md)

[All 85 write-ups](../README.md)

The 16 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1098 more, as JSON and CSV.

Topics: [SaaS Business](../topics/saas-business.md) · [Revenue Growth](../topics/revenue-growth.md) · [Startup Strategy](../topics/startup-strategy.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** For your own product, how many paying customers has your highest-signup channel produced — reply with that one number in the replies. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/101).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2F107-signups-0-customers-a-channel-by-channel-paid.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2F107-signups-0-customers-a-channel-by-channel-paid.md&title=%5Bcorrection%5D+107+Signups%2C+0+Customers+%E2%80%94+A+Channel-by-Channel+Paid-Conversion+Teardown) — that form knows
which write-up you came from too; corrections and counter-data are the point.
