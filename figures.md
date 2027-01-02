# Every figure we published, with the sentence it came from

1302 figures pulled out of 95 write-ups in
[llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — prices, percentages, multiples, token counts and durations, each
with the full sentence it appeared in and a link to the piece.

**Why the sentence is in the table.** A number on its own is not
checkable. `$1.43` could be per million tokens, per month, or per
seat. The sentence is quoted verbatim from the published piece, not
summarised, so you can judge it without taking our word for it.

**What `unit` means.** Prices are the one kind whose unit does not
live inside the figure — `60%` and `18 months` carry their own, `$20`
does not. Where the sentence states the unit right after the amount
(`$20/month`, `$0.19 per million tokens`) we lift those words out
verbatim into `unit`. A sentence that states the unit once and then
puts a second amount up against it (`$1.43 per run against $9.05`)
states it for both, so both rows carry it. We never infer one: if the
sentence does not say it, the field is empty. Empty means the piece
did not state a unit, not that we failed to record it.

**Machine-readable.**

```
curl -s https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.json
curl -s https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.csv
```

Fields: `value`, `kind` (`price` / `percent` / `multiple` / `tokens` / `duration`), `unit`, `context`, `article`, `published`, `url` (the copy on this site — no reply box), `medium` (published there first, empty if it never was), `thread` (same piece as a GitHub discussion, with a reply box).

**What `published` means.** It is the day the write-up carrying that
sentence went out — not the day the price or the percentage was in
force. We do not know the latter: the piece states a figure, it does
not date it. Model prices move fast, so read every row as of its own
date, and treat a two-month-old price as a lead rather than a quote.

**What `medium` means.** Some of these write-ups were published on
Medium first; for those rows this column holds the original, and the
headings below link to it. An empty cell means that piece was never
on Medium, not that we failed to look.

Served over jsDelivr, which caches `@main` for up to 12 hours —
the table is rebuilt at most once a day, so that is close enough.
Uncached origin: `https://spectracodeai.com/data/figures.json`.

**Want a figure that is not in here yet?** Say which metric,
which provider, which unit [in one line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=figures.md) —
one required field, and requests get turned into rows.

**Found one that is wrong or stale?** That is the point —
[open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new).

If this table saved you an afternoon,
[a star](https://github.com/xyzs996/llm-api-pricing) helps the next person
find it — the rows are CC BY and do not require one.

## [The Cost-Effective Guide to Using Open Code Review for AI Programming Tools](https://markyanai.medium.com/the-cost-effective-guide-to-using-open-code-review-for-ai-programming-tools-d144b9bb5b46)

Published 2026-08-10. Originally published on Medium; [the copy here](https://spectracodeai.com/articles/the-cost-effective-guide-to-using-open-code-review-for-ai.html) carries the same sentences.

| Figure | Kind | In context |
| --- | --- | --- |
| `95%` | percent | That 95% export-issue figure gets quoted everywhere. |
| `60%` | percent | It integrates with GitHub Actions and CircleCI, and its structured review comments cut false positives by 60% — which is the number I'd actually optimize for, because a review tool that cries wolf gets muted inside a week, and a muted tool reviews nothing at all while still showing green on every dashboard I own. |

## [How Chinese AI Agent Tools Leverage 1.6 Billion Free Tokens](https://markyanai.medium.com/how-chinese-ai-agent-tools-leverage-1-6-billion-free-tokens-69b483c4eb6a)

Published 2026-08-07. Originally published on Medium; [the copy here](https://spectracodeai.com/articles/how-chinese-ai-agent-tools-leverage-1-6-billion-free-tokens.html) carries the same sentences.

| Figure | Kind | In context |
| --- | --- | --- |
| `10,000 tokens` | tokens | This strategy revolves around using tools like OmniRoute, which aggregates 237 providers, compressing 10,000 tokens to 1080 through RTK+Caveman technology. |
| `$0.19` per million tokens | price | Chinese AI models provide a cost-effective alternative to their American counterparts, with input costs as low as $0.19 per million tokens, compared to OpenAI's $5-12. |
| `$5` per million tokens | price | Chinese AI models provide a cost-effective alternative to their American counterparts, with input costs as low as $0.19 per million tokens, compared to OpenAI's $5-12. |
| `$1` per million tokens | price | They are priced at $1 per million tokens, with a gross profit margin of 10% - 20%. |
| `10%` | percent | They are priced at $1 per million tokens, with a gross profit margin of 10% - 20%. |
| `20%` | percent | They are priced at $1 per million tokens, with a gross profit margin of 10% - 20%. |
| `10%` | percent | In contrast, top-tier American models only have a gross profit margin of 10% - 25% of that of these Chinese models, yet they still manage to maintain a positive gross profit. |
| `25%` | percent | In contrast, top-tier American models only have a gross profit margin of 10% - 25% of that of these Chinese models, yet they still manage to maintain a positive gross profit. |
| `$0.06` per million tokens | price | It offers a price range of $0.06-0.2 per million tokens, targeting global small and medium-sized enterprises and individual users. |
| `60%` | percent | An impressive 60% - 70% of its revenue comes from overseas, and the peak-time pricing mechanism boosts revenue further. |
| `70%` | percent | An impressive 60% - 70% of its revenue comes from overseas, and the peak-time pricing mechanism boosts revenue further. |
| `400-token` | tokens | Anthropic's 400-token SKILL.md file, through its "two-pass workflow" and specific aesthetic guidance, has achieved over 1 million installations, proving that aesthetic direction is more useful than mere tool innovation. |
| `80%` | percent | Claude Code's team discovered that removing 80% of system prompts actually improved programming performance, revealing how excessive model constraints can hinder rather than help AI effectiveness. |
| `20%` | percent | ChatGPT Work's user profile is projected to shift from 20% non-programmers to 60% within 12 months, showing its growing appeal across different professional backgrounds. |
| `60%` | percent | ChatGPT Work's user profile is projected to shift from 20% non-programmers to 60% within 12 months, showing its growing appeal across different professional backgrounds. |
| `12 months` | duration | ChatGPT Work's user profile is projected to shift from 20% non-programmers to 60% within 12 months, showing its growing appeal across different professional backgrounds. |
| `35%` | percent | The GNM Head tool, with its 636 adjustable parameters, enables real-time expression and posture control via MediaPipe, resulting in a 35% increase in user retention. |
| `5 minutes` | duration | The combination of WorkBuddy and BrowserAct allows developers to generate competitor price lists in just 5 minutes, proving useful for individual sellers and product selectors. |
| `35%` | percent | The ATOM camera system, tracking 34 key points and analyzing joint angles, provides more specific fitness feedback than existing applications, leading to a 35% increase in user retention. |

## [20 Reddit Conversations a Day: The Cold-Start Math That Stops Being a Story](https://spectracodeai.com/articles/20-reddit-conversations-a-day-the-cold-start-math-that.html)

Published 2027-01-02.

| Figure | Kind | In context |
| --- | --- | --- |
| `5%` | percent | On February 27, 2026, a developer posted a retrospective on Reddit with three figures in it: 20 conversations a day, six weeks, 30 paying customers, roughly 5% conversion. |
| `5%` | percent | The arithmetic was his own, written out in the post — "Even with a 5% conversion rate, that's 1 new conversation per day that leads somewhere. |
| `30 days` | duration | In 30 days? |
| `3 hours` | duration | Not "lead generation tool." He typed the sentence a person had written about their own morning: "I'm spending 3 hours a day looking for leads on Reddit." That is a buyer describing their day in their own words, and it is findable. |
| `5%` | percent | The 5% arithmetic produces 30 warm prospects over 30 days. |
| `30 days` | duration | The 5% arithmetic produces 30 warm prospects over 30 days. |
| `87.5%` | percent | Eight times he did it, seven times the recipient asked where the data came from — 87.5%. |
| `$5` per day | price | Another developer started with a $5 per day Google Ads budget split across India and US campaigns, saw 7-8 users per day early on, and ended up with more than 20 paying customers in 65 days. |
| `65 days` | duration | Another developer started with a $5 per day Google Ads budget split across India and US campaigns, saw 7-8 users per day early on, and ended up with more than 20 paying customers in 65 days. |
| `$5` per day | price | Twenty conversations a day, a $5 daily budget, a directory submission, a referral ask — all of these are counts you can hit on a bad day. |

## [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html)

Published 2027-01-01.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.761` | price | On 2026-10-31, a Chinese benchmark roundup published something you almost never see in English-language model comparisons: a per-successful-task cost column sitting right next to the score column, and in that column GPT-6.1 Sol came in at $0.761 per successful task on LiveBench 2.0. |
| `$6.904` | price | Claude Fable 5.1 came in at $6.904. |
| `9x` | multiple | That is roughly 9x cheaper, and the score gap was 1.6 points. |
| `$0.181` | price | The same table had DeepSeek V4.1 Flash scoring 96.0 on coding at $0.181 per successful task, against Fable 5.1's 97.7 — a 1.7-point gap at about 1/38 the per-task cost. |
| `$3` | price | Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50. |
| `$15` per million tokens | price | Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50. |
| `$10` per million tokens | price | Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50. |
| `$50` | price | Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50. |
| `33.2%` | percent | GPT-6 Sol at xhigh reasoning scored 33.2% on AutomationBench against Claude Opus 5 at max reasoning's 26.9%, at 9% of Opus 5's per-task cost. |
| `26.9%` | percent | GPT-6 Sol at xhigh reasoning scored 33.2% on AutomationBench against Claude Opus 5 at max reasoning's 26.9%, at 9% of Opus 5's per-task cost. |
| `9%` | percent | GPT-6 Sol at xhigh reasoning scored 33.2% on AutomationBench against Claude Opus 5 at max reasoning's 26.9%, at 9% of Opus 5's per-task cost. |
| `2x` | multiple | DeepSeek prices peak hours at 2x off-peak. |
| `$3` per month | price | The clock is worth pulling, but it is not the reason to switch, while a developer running three agents for email, calendar, and research estimated DeepSeek V4 Flash at roughly $3–5 per month, against $200–260 for Opus 4.7, with what they described as a small quality gap. |
| `$200` | price | The clock is worth pulling, but it is not the reason to switch, while a developer running three agents for email, calendar, and research estimated DeepSeek V4 Flash at roughly $3–5 per month, against $200–260 for Opus 4.7, with what they described as a small quality gap. |
| `$0.10` per million tokens | price | GPT-6.1 Sol lists cached input at $0.10 per million tokens against $2 standard input — a steep gap on the cached line. |
| `$2` per million tokens | price | GPT-6.1 Sol lists cached input at $0.10 per million tokens against $2 standard input — a steep gap on the cached line. |
| `272,000 tokens` | tokens | The GPT-6 series reprices the entire request once input crosses 272,000 tokens. |
| `50%` | percent | Input and cache rates double, output rises 50%. |
| `100K-token` | tokens | GLM 5.3 Flash uses a uniform token price and is argued to be the better pick above 100K-token prompts precisely because it avoids a long-context premium. |
| `50K tokens` | tokens | So the right pick depends on your prompt-length distribution, not on a single headline price, because if most of your agent calls sit under 50K tokens, you are paying for a cliff you will never reach, which means the headline price you are comparing is largely irrelevant to the workload you actually run. |
| `300M tokens` | tokens | The same cost arithmetic shows up in benchmark budgets: a single frontier-model run consumes roughly 200–300M tokens, or $1,000–$1,500 per model at GPT-5.5 pricing. |
| `$1,000` | price | The same cost arithmetic shows up in benchmark budgets: a single frontier-model run consumes roughly 200–300M tokens, or $1,000–$1,500 per model at GPT-5.5 pricing. |
| `$1,500` | price | The same cost arithmetic shows up in benchmark budgets: a single frontier-model run consumes roughly 200–300M tokens, or $1,000–$1,500 per model at GPT-5.5 pricing. |
| `$0.25` per million tokens | price | That is why one comparison set was cut to endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `644 seconds` | duration | Claude Opus 5.5 at max reasoning hit 644 seconds to first token in a peak-hour measurement. |
| `644 seconds` | duration | For a long-running coding agent, 644 seconds to first token is not a UX annoyance. |
| `$0.181` | price | Worth noting that the same roundup that produced the $0.181 per-task DeepSeek figure also produced these latency numbers, so cost and speed can be read off one table. |
| `6x` | multiple | That means benchmark rankings can move 6x without any pricing change. |

## [We Hit Product Hunt Top 5 and Got Zero Paying Customers. Reddit and LinkedIn Got Us Ten.](https://spectracodeai.com/articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers.html)

Published 2026-12-31.

| Figure | Kind | In context |
| --- | --- | --- |
| `24 hours` | duration | Another product finished at #4 and had five paying customers inside 24 hours. |
| `8 months` | duration | Purple Palm AI, aimed at ecommerce owners, spent €0 on ads and used Instagram DMs and forums; over 8 months it went from the first paying customer to 12 paying customers, with 116 registered users in total. |
| `$10k` | price | Ten paying customers in the first two weeks, and $10k ARR six months later. |
| `48 hours` | duration | One founder launched an AI agent social platform by posting the build itself and had the first 2 paying customers within 48 hours. |
| `$0.01` | price | The pricing detail is what makes it repeatable rather than lucky: users bring their own API keys and pay Anthropic or OpenAI directly at something like $0.01 per post, while the founder charges a $5–10 monthly platform fee. |
| `$5` per month | price | The pricing detail is what makes it repeatable rather than lucky: users bring their own API keys and pay Anthropic or OpenAI directly at something like $0.01 per post, while the founder charges a $5–10 monthly platform fee. |
| `10 month` | duration | The pricing detail is what makes it repeatable rather than lucky: users bring their own API keys and pay Anthropic or OpenAI directly at something like $0.01 per post, while the founder charges a $5–10 monthly platform fee. |
| `5%` | percent | The aggressive setting of the same method, twenty conversations a day, was pitched by another founder at a 5% conversion rate and thirty warm prospects in thirty days, with the 5% flagged in the original post as an estimate rather than a measurement. |
| `60%` | percent | A non-technical solo founder built a B2B productivity tool for LinkedIn content creators in three weeks, launched with 60% of the planned features, and had 23 paying customers in the first five days. |
| `2.5 months` | duration | A second founder waited 2.5 months for a first |
| `24 hours` | duration | Pre-launch audience, then #4: five paying customers in 24 hours. |

## [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](https://spectracodeai.com/articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.html)

Published 2026-12-29.

| Figure | Kind | In context |
| --- | --- | --- |
| `$10,000` per month | price | A lean setup with a single 8×A100 node, one part-time ML engineer, and basic monitoring clears $10,000 a month before it serves its first user. |
| `$800` per month | price | Against an $800/month API bill, a $2,400 RTX 5090 breaks even in about 3.2 months. |
| `$2,400` | price | Against an $800/month API bill, a $2,400 RTX 5090 breaks even in about 3.2 months. |
| `3.2 months` | duration | Against an $800/month API bill, a $2,400 RTX 5090 breaks even in about 3.2 months. |
| `$800` | price | So if you're a solo developer with a 32B workload and an $800 cloud bill, close this tab and go buy the card. |
| `$10k` per month | price | That $10k/month figure for a single 8×A100 node plus a part-time ML engineer plus basic monitoring is a lean setup. |
| `$40,000` per month | price | A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. |
| `$50,000` per month | price | A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. |
| `$300k` | price | They've even floated the number: $300k on hardware would recoup quickly if it really replaced frontier model use, but they don't know how realistic that is. |
| `8%` | percent | A fine-tuned Mistral looked great on a static benchmark until a junior engineer noticed it invented client names in 8% of summaries. |
| `90%` | percent | The realistic scenario the model uses is 60k input / 50k cached / 2k output at 90% uptime — and notice the shape of it. |
| `$40` | price | Now apply it to the $40–50k/month company. |
| `$300k` | price | $300k in hardware against that run rate implies a static payback measured in months, not years. |
| `$0.26` per million input tokens | price | DeepSeek V3.2 under the OpenClaw framework runs $0.26 per million input tokens and $0.38 per million output — the cheapest option in that comparison, with structured output. |
| `$0.38` per million | price | DeepSeek V3.2 under the OpenClaw framework runs $0.26 per million input tokens and $0.38 per million output — the cheapest option in that comparison, with structured output. |
| `$3` per month | price | For three agents doing email, calendar, and research work, DeepSeek v4 Flash comes to roughly $3–5 a month, against $200–260 for Opus 4.7. |
| `$200` | price | For three agents doing email, calendar, and research work, DeepSeek v4 Flash comes to roughly $3–5 a month, against $200–260 for Opus 4.7. |
| `3 months` | duration | Four variables decide whether your break-even is 3 months or never. |
| `300M tokens` | tokens | One benchmark run on a frontier model is about 200–300M tokens, which at GPT 5.5 pricing is $1,000–$1,500 per model. |
| `$1,000` | price | One benchmark run on a frontier model is about 200–300M tokens, which at GPT 5.5 pricing is $1,000–$1,500 per model. |
| `$1,500` | price | One benchmark run on a frontier model is about 200–300M tokens, which at GPT 5.5 pricing is $1,000–$1,500 per model. |
| `$0.25` | price | That's why the comparison set for that benchmark is being restricted to OpenRouter endpoints under $0.25/M or models that fit on a 64GB unified-memory laptop. |
| `3 tokens` | tokens | At 2–3 tokens per second, scanning and reasoning through a few thousand files can take an hour. |
| `13 tokens` | tokens | For reference, a 30B MoE at 6-bit with expert offload on a 16GB laptop reports 13 tokens per second. |
| `$60` per million output tokens | price | Running Qwen 3 Coder through OpenRouter with Alibaba kept as the inference provider can hit $60 per million output tokens. |
| `$300k` | price | Copying someone else's numbers is how people end up with a $300k purchase order and a model that invents client names. |
| `$0.26` | price | DeepSeek V3.2 at $0.26/$0.38 and DeepSeek v4 Flash at $3–5 a month have already filled in the middle ground. |
| `$0.38` | price | DeepSeek V3.2 at $0.26/$0.38 and DeepSeek v4 Flash at $3–5 a month have already filled in the middle ground. |
| `$3` per month | price | DeepSeek V3.2 at $0.26/$0.38 and DeepSeek v4 Flash at $3–5 a month have already filled in the middle ground. |
| `$10k` per month | price | Self-hosting starts making sense when your request rate is high enough to amortize that $10k/month floor. |
| `8%` | percent | The 8% fabricated client names are exactly the failure static benchmarks can't see, and they're the reason the cheap-looking column is the expensive one. |

## [20 Reddit Conversations a Day, 30 Paying Customers in 6 Weeks — Why Manual Beats Every Channel](https://spectracodeai.com/articles/20-reddit-conversations-a-day-30-paying-customers-in-6.html)

Published 2026-12-26.

| Figure | Kind | In context |
| --- | --- | --- |
| `$2,150` | price | ReelDrop had been live for two months: 1,118 signups, 28 paying customers, roughly CA$2,150 collected after refunds and before Stripe fees. |
| `5%` | percent | The manual playbook is almost embarrassingly simple on paper: twenty real conversations a day on Reddit, and at a 5% conversion rate that's one new conversation per day that leads somewhere. |
| `1.7%` | percent | Search brought 472 signups and 8 paid customers, a 1.7% conversion. |
| `1.2%` | percent | ChatGPT brought 83 signups and 6 confirmed paid, 1.2%. |
| `7%` | percent | Forty-two signups producing three paid customers at roughly 7% is four times the conversion rate of search. |
| `$10k` | price | Beta pricing got them 10 paying customers in the first two weeks, and six months in they crossed $10k ARR. |
| `$2,150` | price | Against 1,118 total signups producing 28 paid customers and about CA$2,150. |
| `60%` | percent | Compare that to a B2B productivity micro-SaaS for LinkedIn content creators, built by a solo non-technical founder in three weeks, launched with 60% of the planned features. |
| `47%` | percent | Twenty-three paying customers in the first five days, and 47% of them came from a single Reddit comment. |
| `$5` per day | price | I'm not going to tell you ads never work — there's a developer who started at a $5/day Google Ads budget, got 7–8 users a day early on, and reached 20-plus paying customers in 65 days. |
| `65 days` | duration | I'm not going to tell you ads never work — there's a developer who started at a $5/day Google Ads budget, got 7–8 users a day early on, and reached 20-plus paying customers in 65 days. |
| `5%` | percent | Twenty conversations a day, 5% conversion, one qualified lead per day, thirty in a month. |
| `3 hours` | duration | Find posts where people describe the problem in their own words — someone writing "I'm spending 3 hours a day looking for leads on Reddit" is your customer talking, in the exact language you should be using. |
| `87.5%` | percent | 87.5% conversion, from being useful first. |
| `5%` | percent | The 5% figure is a founder's self-report, not audited data. |
| `$10k` | price | And if you already have an audience, none of this applies to you — 55k followers and a 6k email list got one founder 10 paying customers in two weeks and $10k ARR in six months, with no cold outreach at all. |

## [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](https://spectracodeai.com/articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.html)

Published 2026-12-25.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.06` per million tokens | price | Models in the low tier price at $0.06–$0.20 per million tokens, and DeepSeek's V4 series adds peak-hour pricing on top of that, which means that if your agent runs during business hours, you're paying the peak rate for most of your traffic. |
| `$0.20` per million tokens | price | Models in the low tier price at $0.06–$0.20 per million tokens, and DeepSeek's V4 series adds peak-hour pricing on top of that, which means that if your agent runs during business hours, you're paying the peak rate for most of your traffic. |
| `60%` | percent | I don't think a wholesale swap is the point here; the point is that a 60% sticker gap can vanish once a chattier model burns through more tokens per task. |
| `$0.06` per million tokens | price | Low-end models from MiniMax sit at $0.06–$0.20 per million tokens, with 60–70% of revenue coming from overseas markets — meaning the price is set for a global customer base, not a domestic subsidy. |
| `$0.20` per million tokens | price | Low-end models from MiniMax sit at $0.06–$0.20 per million tokens, with 60–70% of revenue coming from overseas markets — meaning the price is set for a global customer base, not a domestic subsidy. |
| `70%` | percent | Low-end models from MiniMax sit at $0.06–$0.20 per million tokens, with 60–70% of revenue coming from overseas markets — meaning the price is set for a global customer base, not a domestic subsidy. |
| `$1` per million tokens | price | The high end tells a different story: GLM-5.2 and Qwen3.7 Max sit around $1 per million tokens, roughly five times the low tier, on inference gross margins of just 10–20%. |
| `20%` | percent | The high end tells a different story: GLM-5.2 and Qwen3.7 Max sit around $1 per million tokens, roughly five times the low tier, on inference gross margins of just 10–20%. |
| `60%` | percent | Cheap token pricing does not mean cheaper task completion: if a model thinks more and produces longer output chains, a 60% price gap can be eaten by consumption volume, and the real bill only shows up once the task is actually finished. |
| `$0.06` | price | DeepSeek V4 Pro: $0.06 input, $0.20 output, plus $0.06 for thinking tokens. |
| `$0.20` | price | DeepSeek V4 Pro: $0.06 input, $0.20 output, plus $0.06 for thinking tokens. |
| `$3` | price | Kimi K3: $3 input and $15 output per million tokens. |
| `$15` | price | Kimi K3: $3 input and $15 output per million tokens. |
| `$10` | price | Against Anthropic's $10/$50, K3's API cost runs about 30% of Fable 5's, with an intelligence index of 59.7 versus 62.1 — a 3-point gap. |
| `$50,` | price | Against Anthropic's $10/$50, K3's API cost runs about 30% of Fable 5's, with an intelligence index of 59.7 versus 62.1 — a 3-point gap. |
| `30%` | percent | Against Anthropic's $10/$50, K3's API cost runs about 30% of Fable 5's, with an intelligence index of 59.7 versus 62.1 — a 3-point gap. |
| `$25.46` | price | Attackers using DeepSeek V4 Pro and Claude Opus 4.6 through OpenRouter kept their own cost records: 101 completed vulnerability scans averaged $25.46 in model cost, with the cheapest single scan at $3.13. |
| `$3.13` | price | Attackers using DeepSeek V4 Pro and Claude Opus 4.6 through OpenRouter kept their own cost records: 101 completed vulnerability scans averaged $25.46 in model cost, with the cheapest single scan at $3.13. |
| `2x` | multiple | If you benchmarked on a Saturday and deployed on a Tuesday, your projections are off by up to 2x on the dominant cost line. |
| `$60` per million tokens | price | On OpenRouter, selecting Alibaba as the inference provider for Qwen 3 Coder can push output cost to as much as $60 per million tokens. |
| `$0.26` per million input tokens | price | The cheap end of that comparison is concrete: DeepSeek V3.2 on OpenClaw bills $0.26 per million input tokens and $0.38 per million output, the lowest in the set, and it handles structured output. |
| `$0.38` per million | price | The cheap end of that comparison is concrete: DeepSeek V3.2 on OpenClaw bills $0.26 per million input tokens and $0.38 per million output, the lowest in the set, and it handles structured output. |
| `$0.38` | price | DeepSeek's $0.38 doesn't reach me. |
| `300M tokens` | tokens | One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `$1,000` | price | One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `$1,500` | price | One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `$0.25` per million tokens | price | One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `90%` | percent | Price cached tokens at 1/100 the time of uncached ones and a window of 60k input, 50k cached, 2k output at 90% uptime lands nowhere near the flat per-token multiply. |
| `$3` | price | Kimi K3 at $3/$15 per million tokens delivers roughly 1/50th the cost of Anthropic's models for near-comparable agent performance — but its output price is also 50 times DeepSeek V4 Flash's. |
| `$15` per million tokens | price | Kimi K3 at $3/$15 per million tokens delivers roughly 1/50th the cost of Anthropic's models for near-comparable agent performance — but its output price is also 50 times DeepSeek V4 Flash's. |

## [1,118 Signups, 28 Paying Customers — and Why 83% of That "Google" Traffic Was Fake Attribution](https://spectracodeai.com/articles/1-118-signups-28-paying-customers-and-why-83-of-that-google.html)

Published 2026-12-24.

| Figure | Kind | In context |
| --- | --- | --- |
| `$2,150` | price | On 20 October 2026, the founder of ReelDrop posted two months of numbers to r/SaaS: 1,118 signups in PostHog, 28 paying customers in Stripe, roughly CA$2,150 collected after refunds and before Stripe fees. |
| `1.7%` | percent | In the same post, one channel was clearly the hero — search, with 472 signups and 8 paid conversions, a 1.7% rate, measured on first-touch attribution. |
| `83%` | percent | Of 1,463 clicks that had a query attached, 1,215 were people typing "reeldrop." That's 83%. |
| `1.7%` | percent | Search: 472 signups, 8 paid, 1.7% |
| `1.2%` | percent | ChatGPT: 83 signups, 6 confirmed paid, 1.2% |
| `7%` | percent | X: 42 signups, 3 paid, about 7% |
| `1.7%` | percent | The biggest row by signups converts at 1.7%. |
| `7%` | percent | The smallest row converts at about 7%. |
| `$5` per day | price | Another developer started Google Ads at $5 a day across India and US campaigns, picked up 7–8 users a day, and reached 20+ paying customers inside 65 days. |
| `65 days` | duration | Another developer started Google Ads at $5 a day across India and US campaigns, picked up 7–8 users a day, and reached 20+ paying customers inside 65 days. |
| `2.5 months` | duration | One developer launched, waited 2.5 months with no paying customer at all, and then got their first $7 from someone who found the product through Google organic search. |
| `$7` | price | One developer launched, waited 2.5 months with no paying customer at all, and then got their first $7 from someone who found the product through Google organic search. |
| `2.5-month` | duration | I'd call that 2.5-month figure inflated. |
| `7%` | percent | ReelDrop's own numbers put 107 signups from UGC creators at zero paid customers and 17 referral signups at zero paid, while X produced 3 paid customers from 42 signups — roughly 7%, an order of magnitude better than either high-volume channel. |
| `7%` | percent | X produced 42 signups and 3 paid customers at roughly 7%, four times the conversion of the search row. |
| `5%` | percent | For a benchmark on what deliberate, unscalable work converts at: one operator ran 20 real conversations a day with potential customers on Reddit, at roughly a 5% conversion rate, which works out to about one productive conversation per day and 30 warm prospects in 30 days — 30 paying customers in six weeks. |
| `30 days` | duration | For a benchmark on what deliberate, unscalable work converts at: one operator ran 20 real conversations a day with potential customers on Reddit, at roughly a 5% conversion rate, which works out to about one productive conversation per day and 30 warm prospects in 30 days — 30 paying customers in six weeks. |

## [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](https://spectracodeai.com/articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.html)

Published 2026-12-24.

| Figure | Kind | In context |
| --- | --- | --- |
| `10 million tokens` | tokens | Around the same time, LongCat was handing new users 10 million tokens for completing verification, with an API that speaks both OpenAI and Claude formats, so it drops straight into Claude Code, OpenClaw, or Qoder. |
| `20 million tokens` | tokens | New accounts also get 20 million tokens that don't expire, while one description of the platform puts it as "permanently free, no token limit," which is the phrasing that matters if you're leaving an agent running all day. |
| `20 million tokens` | tokens | SiliconFlow gives new users 20 million tokens and makes everything under 9B parameters permanently free, but the useful part isn't the gift, it's the aggregation—one key, many models, instead of registering on five platforms to compare them, which is what actually saves you from that hassle. |
| `30 days` | duration | DeepSeek gives away tens of millions of tokens at registration, and its V4 input price sits at 0.27 yuan per million tokens, but the catch — which is buried in the corner of the pricing page rather than the headline — is that those tokens expire in 30 days. |
| `500,000 tokens` | tokens | ByteDance's Doubao gives 500,000 tokens after real-name verification, plus a collaboration rewards program that adds 2–5 million tokens per day. |
| `5 million tokens` | tokens | ByteDance's Doubao gives 500,000 tokens after real-name verification, plus a collaboration rewards program that adds 2–5 million tokens per day. |
| `1%` | percent | When the free balance runs out, the number that decides whether an agent can run all day is the paid output rate, and DeepSeek's V4 Flash prices output at 2 yuan per million tokens, roughly 1% of Claude Opus, which is why it has become the default for high-frequency agent calls. |
| `$3` per million input tokens | price | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. |
| `$15` per million | price | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. |
| `$10` per million | price | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. |
| `$50` | price | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. |
| `30%` | percent | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. |
| `20 million tokens` | tokens | Note also that this quota is counted in calls, not tokens — 2,000 calls a day is a completely different budget shape from 20 million tokens. |
| `500,000 tokens` | tokens | Doubao's 500,000 tokens sit behind the same gate: complete real-name verification first. |
| `5 million token` | tokens | Only then does the daily 2–5 million token rewards program unlock. |
| `10 million tokens` | tokens | LongCat's 10 million tokens require new users to complete verification too. |
| `30 days` | duration | DeepSeek's registration gift of tens of millions of tokens is valid for 30 days. |
| `1M-token` | tokens | LongCat-2.0 has a native 1M-token context window and is positioned for repo-level code modification and multi-step agent tool calls. |
| `10 million tokens` | tokens | How many rounds 10 million tokens buys you depends entirely on that window size, and the pricing page won't do the division for you. |
| `10 million tokens` | tokens | 10 million tokens looks inflated to me. |
| `$3` per month | price | DeepSeek v4 Flash running three agents for email, calendar, and research costs roughly $3–5 per month. |
| `$200` | price | Opus 4.7 on the same workload runs about $200–260. |
| `30 days` | duration | For an agent running continuously, permanent free with no token limit and 30 concurrent requests beats a large gift that expires in 30 days. |

## [1,215 of My 1,463 Google Clicks Were Brand Searches — Auditing First-Touch Attribution Before You Cut Another Channel](https://spectracodeai.com/articles/1-215-of-my-1-463-google-clicks-were-brand-searches.html)

Published 2026-12-17.

| Figure | Kind | In context |
| --- | --- | --- |
| `$2,150` | price | Stripe showed 28 paying customers and about CA$2,150 collected after refunds, before Stripe fees. |
| `2.5%` | percent | Put those two numbers side by side and you get a signup-to-paid rate of roughly 2.5%. |
| `1.7%` | percent | Search brought 472 signups and 8 paid customers, a 1.7% conversion. |
| `1.2%` | percent | ChatGPT brought 83 signups and 6 confirmed paid, 1.2%. |
| `$2,150` | price | The CA$2,150 is post-refund and pre-Stripe-fee, which means the money that actually landed is somewhat lower. |
| `83%` | percent | For ReelDrop that came out to 1,215 over 1,463, or about 83%. |
| `$5` per day | price | One developer started at a $5 per day budget split across India and US campaigns, pulling 7–8 users per day early on, and reached 20-plus paying customers within 65 days. |
| `65 days` | duration | One developer started at a $5 per day budget split across India and US campaigns, pulling 7–8 users per day early on, and reached 20-plus paying customers within 65 days. |
| `65-day` | duration | The 65-day timeline is worth noting too — 20-plus paid customers over 65 days is roughly two a week, not a spike. |
| `65 days` | duration | The 65-day timeline is worth noting too — 20-plus paid customers over 65 days is roughly two a week, not a spike. |
| `90%` | percent | One AI micro-SaaS built 90% of its traffic from raw native content on TikTok and Instagram Reels — messy voice notes versus the cleaned-up output — and reached roughly 6,000 users and $4,500 MRR before selling at a low-to-mid five-figure price. |
| `$4,500` | price | One AI micro-SaaS built 90% of its traffic from raw native content on TikTok and Instagram Reels — messy voice notes versus the cleaned-up output — and reached roughly 6,000 users and $4,500 MRR before selling at a low-to-mid five-figure price. |
| `7%` | percent | X, at 42 signups and 3 paid for roughly 7%, is the highest output-per-signup channel in the entire report and should not be touched just because the absolute number is small. |
| `$2,150` | price | ReelDrop's 28 paid customers and CA$2,150 are already banked. |

## [Top 5 on Product Hunt, Zero Paying Customers: The Channel Ledger That Decides Your Launch Budget](https://spectracodeai.com/articles/top-5-on-product-hunt-zero-paying-customers-the-channel.html)

Published 2026-12-15.

| Figure | Kind | In context |
| --- | --- | --- |
| `24 hours` | duration | Product Hunt is still the only place where a product can be put in front of tens of thousands of makers inside 24 hours, and getting onto that front page has a workable path rather than being pure luck. |
| `24 hours` | duration | He finished at #4 for the day, and within 24 hours he had five paying customers. |
| `24 hours` | duration | The same playbook shows up elsewhere with the channel swapped: a founder who built daily in public on X and posted to r/SaaS and r/indiehackers on the same rhythm hit #4 on Product Hunt and had five paying customers within 24 hours, while another got about half of his first ten paying customers from a LinkedIn short video that friends with larger followings reshared, and the other half from a Reddit post that drew roughly 70 upvotes and more than 10,000 views. |
| `24 hours` | duration | Listing a SaaS on directories like CodeHype and Find AI Credits brought one founder around 9 paying customers without any upvote campaign, and kept producing long-tail signups afterward — the directory listing keeps working on its own schedule instead of for 24 hours. |
| `$5` per day | price | One founder started Google Ads at $5 per day across India and US campaigns, saw 7-8 users per day arrive, and converted that into more than 20 paying customers over 65 days. |
| `65 days` | duration | One founder started Google Ads at $5 per day across India and US campaigns, saw 7-8 users per day arrive, and converted that into more than 20 paying customers over 65 days. |
| `5%` | percent | Twenty real conversations a day on Reddit, held for six weeks at roughly a 5% conversion rate, produced 30 paying customers. |
| `3 hours` | duration | What makes those conversations land is the search string: look for the sentence a buyer writes about their own day, the one where they spend 3 hours a day hunting leads, rather than the category name of your product. |

## [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](https://spectracodeai.com/articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.html)

Published 2026-12-03.

| Figure | Kind | In context |
| --- | --- | --- |
| `$1.43` per run | price | GPT 5.6 Sol: $1.43 per run, 43.1% Pass@1. |
| `43.1%` | percent | GPT 5.6 Sol: $1.43 per run, 43.1% Pass@1. |
| `$9.05` per run | price | Fable 5: $9.05 per run, 41.2% Pass@1. |
| `41.2%` | percent | Fable 5: $9.05 per run, 41.2% Pass@1. |
| `60%` | percent | The advice worth following here is to stop pricing tokens and start pricing completed acceptable tasks — because a cheap sticker price and a long reasoning chain can eat most of a 60% headline gap. |
| `$9.05` | price | Fable 5 at $9.05 and 41.2% works out to about $21.97. |
| `41.2%` | percent | Fable 5 at $9.05 and 41.2% works out to about $21.97. |
| `$21.97` | price | Fable 5 at $9.05 and 41.2% works out to about $21.97. |
| `$1` per million tokens | price | Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. |
| `5x` | multiple | Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. |
| `20%` | percent | Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. |
| `25%` | percent | US frontier models run 10–25% of that price band and still hold positive margin. |
| `$3` | price | A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1. |
| `$15` | price | A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1. |
| `$10` | price | A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1. |
| `$50` | price | A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1. |
| `30%` | percent | A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1. |
| `50x` | multiple | K3's output price is 100 yuan per million tokens, 50x DeepSeek V4 Flash. |
| `$0.028` per million tokens | price | DeepSeek V4 Flash runs $0.028 per million tokens, and those are not the same product, but they're both on your shortlist if you're trying to ship a React feature on a budget, and no leaderboard ranks them against each other, which means you have to weigh the two on your own terms rather than by any published comparison. |
| `33.2%` | percent | On AutomationBench's cross-application workflow test, GPT-6 Sol (xhigh reasoning) scored 33.2% against Claude Opus 5's 26.9% — and cost 9% as much per task. |
| `26.9%` | percent | On AutomationBench's cross-application workflow test, GPT-6 Sol (xhigh reasoning) scored 33.2% against Claude Opus 5's 26.9% — and cost 9% as much per task. |
| `9%` | percent | On AutomationBench's cross-application workflow test, GPT-6 Sol (xhigh reasoning) scored 33.2% against Claude Opus 5's 26.9% — and cost 9% as much per task. |
| `9%` | percent | The 9% cost figure seems off to me. |
| `$2` per million input tokens | price | GPT-6.1 Sol bills $2 per million input tokens and $10 per million output; GPT-6 Astra bills $10 and $50. |
| `$10` per million | price | GPT-6.1 Sol bills $2 per million input tokens and $10 per million output; GPT-6 Astra bills $10 and $50. |
| `$50` | price | GPT-6.1 Sol bills $2 per million input tokens and $10 per million output; GPT-6 Astra bills $10 and $50. |
| `5x` | multiple | That's a 5x spread on the same vendor's menu, and it says nothing about which one finishes your task in fewer attempts. |
| `65.3%` | percent | 65.3% of Write React tasks passed React Doctor but failed the behavior tests. |
| `60.8%` | percent | 60.8% of Fix React tasks passed the functional tests but failed React Doctor. |
| `77.5%` | percent | One is "looks fine, logic is wrong." The other is "behaves correctly, quality is unacceptable." React Doctor's own statistic: 77.5% of introduced code carries bugs or security issues. |
| `77.5%` | percent | The 77.5% figure wins me over. |
| `60%` | percent | A 60% price gap sounds decisive until the cheap model thinks longer, emits longer chains, and needs more rounds — at which point consumption eats most of the difference. |
| `300M tokens` | tokens | One shopping-mall run is roughly 200–300M tokens, or $1,000–$1,500 per model at GPT 5.5 pricing, which is why the next comparison set is limited to OpenRouter endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `$1,000` | price | One shopping-mall run is roughly 200–300M tokens, or $1,000–$1,500 per model at GPT 5.5 pricing, which is why the next comparison set is limited to OpenRouter endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `$1,500` | price | One shopping-mall run is roughly 200–300M tokens, or $1,000–$1,500 per model at GPT 5.5 pricing, which is why the next comparison set is limited to OpenRouter endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `$0.25` per million tokens | price | One shopping-mall run is roughly 200–300M tokens, or $1,000–$1,500 per model at GPT 5.5 pricing, which is why the next comparison set is limited to OpenRouter endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. |
| `60 seconds` | duration | Local runs don't escape the ledger either: a cold-loaded Gemma model failed after about 60 seconds under OpenClaw's default idleTimeout, and setting agents.defaults.llm.idleTimeoutSeconds to 300 fixed it. |
| `$0.06` per million tokens | price | The low end — MiniMax M3 at $0.06–0.2 per million tokens — buys you attempts. |
| `70%` | percent | 60–70% of MiniMax's revenue comes from overseas, which tells you the strategy is volume, not margin. |
| `2x` | multiple | And watch the clock: DeepSeek introduced peak/off-peak pricing for the V4 series in mid-July, with peak rates at 2x off-peak. |
| `$9.05` per run | price | But Fable 5's $9.05 per run at 41.2% is hard to defend on its own numbers. |
| `41.2%` | percent | But Fable 5's $9.05 per run at 41.2% is hard to defend on its own numbers. |
| `41.2%` | percent | You're paying for fewer reworks, not for cheap runs, and at 41.2% the reworks are still the majority of your attempts. |
| `41.2%` | percent | The 41.2% doesn't convince me. |
| `41.2%` | percent | "More expensive means more reliable" is simply false on this task set, and anyone selling you Fable 5 on quality grounds owes you a number better than 41.2%. |
| `43.1%` | percent | First, 43.1% means more than half your runs fail. |
| `$1.43` per task | price | If your team plans capacity at $1.43 a task, you're off by more than half. |
| `77.5%` | percent | With 77.5% of introduced code carrying bugs or security issues, and 60.8% of Fix tasks passing functional tests while failing React Doctor, you need both checks in your pipeline. |
| `60.8%` | percent | With 77.5% of introduced code carrying bugs or security issues, and 60.8% of Fix tasks passing functional tests while failing React Doctor, you need both checks in your pipeline. |
| `2x` | multiple | And if you're running DeepSeek series during peak windows at 2x, redo the math with the real clock in it. |
| `43.1%` | percent | Until someone checks the original leaderboard, treat 43.1% / 41.2% and $1.43 / $9.05 as claims to verify, not as first-hand data. |
| `41.2%` | percent | Until someone checks the original leaderboard, treat 43.1% / 41.2% and $1.43 / $9.05 as claims to verify, not as first-hand data. |
| `$1.43` | price | Until someone checks the original leaderboard, treat 43.1% / 41.2% and $1.43 / $9.05 as claims to verify, not as first-hand data. |
| `$9.05` | price | Until someone checks the original leaderboard, treat 43.1% / 41.2% and $1.43 / $9.05 as claims to verify, not as first-hand data. |

## [We Hit Product Hunt Top 5 and Got Zero Paying Customers. A Reddit Post Got Us Five.](https://spectracodeai.com/articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers-a.html)

Published 2026-12-01.

| Figure | Kind | In context |
| --- | --- | --- |
| `24 hours` | duration | The launch landed at #4 and produced five paying customers within 24 hours. |
| `$7` per month | price | Product priced at $7/month, and none of those ten had churned three months later. |
| `5%` | percent | Worth noting the ceiling on that approach: twenty conversations a day for six weeks, at roughly a 5% conversion rate, works out to about 30 paying customers. |
| `$7` per month | price | The number that reframes everything in this case is $7/month. |
| `$9` per month | price | A product charging $9/month picked up its second and third customers from a subreddit post while still "pretty primitive." Another landed its first two paying users on a Pro tier at $3.99/month or $24.99/year, with only the household organizer needing a subscription. |
| `$3.99` per month | price | A product charging $9/month picked up its second and third customers from a subreddit post while still "pretty primitive." Another landed its first two paying users on a Pro tier at $3.99/month or $24.99/year, with only the household organizer needing a subscription. |
| `$24.99` per year | price | A product charging $9/month picked up its second and third customers from a subreddit post while still "pretty primitive." Another landed its first two paying users on a Pro tier at $3.99/month or $24.99/year, with only the household organizer needing a subscription. |
| `3.5%` | percent | An App Store product recorded 88 real-device install events, 96 app openers, 57 paywall opens, and two paying customers — about 3.5% from paywall to payment. |
| `$7` per month | price | If your customer is worth $7 a month, you need a very large top of funnel before any paid acquisition makes sense. |
| `$10` per month | price | If your customer pays under $10/month, put the launch budget into daily community time. |
| `$7` per month | price | The math doesn't leave you a choice — a handful of customers at $7 a month is a rounding error against any agency retainer, so the only budget that survives is your own hours. |
| `$3.99` | price | Every conversion in this material comes from communities, directories, or organic search, and the prices cluster between $3.99 and $9/month. |
| `$9` per month | price | Every conversion in this material comes from communities, directories, or organic search, and the prices cluster between $3.99 and $9/month. |

## [Same Model, 230x the Price: How Provider Routing Quietly Inflates Your Coding Agent Bill](https://spectracodeai.com/articles/same-model-230x-the-price-how-provider-routing-quietly.html)

Published 2026-12-01.

| Figure | Kind | In context |
| --- | --- | --- |
| `$60` per million tokens | price | "Just pick a cheap model and move on." That's the standard advice for anyone building a coding agent on a budget, and it sounds reasonable until you look at what you actually paid, because on OpenRouter, selecting Alibaba as the inference provider for Qwen 3 Coder can push output cost to $60 per million tokens — for the same model that costs a fraction of that elsewhere. |
| `$0.26` per million input tokens | price | In one OpenClaw test framework, DeepSeek V3.2 came in at $0.26 per million input tokens and $0.38 output, with a 163K context — the cheapest option in the comparison, and the one flagged for structured output. |
| `$0.38` | price | In one OpenClaw test framework, DeepSeek V3.2 came in at $0.26 per million input tokens and $0.38 output, with a 163K context — the cheapest option in the comparison, and the one flagged for structured output. |
| `$0.30` | price | MiniMax M2.7 sat at $0.30 in and $1.20 out with a 204.8K context, aimed at coding, reasoning, multi-turn dialogue, and agent workflows, while Qwen3.5 Plus stretched to a 1M context with input between $0.12 and $0.57 and output between $0.69 and $3.44, which makes the two models differ sharply in both context window and pricing structure across the comparison. |
| `$1.20` | price | MiniMax M2.7 sat at $0.30 in and $1.20 out with a 204.8K context, aimed at coding, reasoning, multi-turn dialogue, and agent workflows, while Qwen3.5 Plus stretched to a 1M context with input between $0.12 and $0.57 and output between $0.69 and $3.44, which makes the two models differ sharply in both context window and pricing structure across the comparison. |
| `$0.12` | price | MiniMax M2.7 sat at $0.30 in and $1.20 out with a 204.8K context, aimed at coding, reasoning, multi-turn dialogue, and agent workflows, while Qwen3.5 Plus stretched to a 1M context with input between $0.12 and $0.57 and output between $0.69 and $3.44, which makes the two models differ sharply in both context window and pricing structure across the comparison. |
| `$0.57` | price | MiniMax M2.7 sat at $0.30 in and $1.20 out with a 204.8K context, aimed at coding, reasoning, multi-turn dialogue, and agent workflows, while Qwen3.5 Plus stretched to a 1M context with input between $0.12 and $0.57 and output between $0.69 and $3.44, which makes the two models differ sharply in both context window and pricing structure across the comparison. |
| `$0.69` | price | MiniMax M2.7 sat at $0.30 in and $1.20 out with a 204.8K context, aimed at coding, reasoning, multi-turn dialogue, and agent workflows, while Qwen3.5 Plus stretched to a 1M context with input between $0.12 and $0.57 and output between $0.69 and $3.44, which makes the two models differ sharply in both context window and pricing structure across the comparison. |
| `$3.44` | price | MiniMax M2.7 sat at $0.30 in and $1.20 out with a 204.8K context, aimed at coding, reasoning, multi-turn dialogue, and agent workflows, while Qwen3.5 Plus stretched to a 1M context with input between $0.12 and $0.57 and output between $0.69 and $3.44, which makes the two models differ sharply in both context window and pricing structure across the comparison. |
| `$60` per million tokens | price | The concrete fix circulating in July 2025 was blunt: go into OpenRouter and remove Alibaba as an inference provider for Qwen 3 Coder, because output could hit $60 per million tokens. |
| `$60` | price | A second record from the same period repeats the warning almost word for word — same model, same provider, same $60 output ceiling. |
| `100K tokens` | tokens | GLM 5.3 Flash uses flat token pricing, which means it avoids the long-context premium that kicks in on Haiku — so above 100K tokens of input, the cost advantage flips to GLM. |
| `$0.69` per million tokens | price | Within a single model you can see the same instability: Qwen3.5 Plus's output price ranges from $0.69 to $3.44 per million tokens, a fivefold spread inside one name. |
| `$3.44` per million tokens | price | Within a single model you can see the same instability: Qwen3.5 Plus's output price ranges from $0.69 to $3.44 per million tokens, a fivefold spread inside one name. |
| `$5.00` per million input tokens | price | Opus 4.7 is listed at $5.00 per million input tokens, but a 35% tokenizer increase pushes the effective rate to about $6.75. |
| `35%` | percent | Opus 4.7 is listed at $5.00 per million input tokens, but a 35% tokenizer increase pushes the effective rate to about $6.75. |
| `$6.75` | price | Opus 4.7 is listed at $5.00 per million input tokens, but a 35% tokenizer increase pushes the effective rate to about $6.75. |
| `35%` | percent | That extra 35% doesn't appear as a line item. |
| `$3` per month | price | One user's estimate for three agents doing email, calendar, and research work: DeepSeek v4 Flash at roughly $3–5 per month, against Opus 4.7 at roughly $200–260 per month. |
| `$200` per month | price | One user's estimate for three agents doing email, calendar, and research work: DeepSeek v4 Flash at roughly $3–5 per month, against Opus 4.7 at roughly $200–260 per month. |
| `$5.00` | price | The same report also notes that Opus 4.7's effective input price rose from $5.00 to about $6.75 per million tokens once a 35% tokenizer increase is factored in, which pushes the expensive side of that comparison even further out. |
| `$6.75` per million tokens | price | The same report also notes that Opus 4.7's effective input price rose from $5.00 to about $6.75 per million tokens once a 35% tokenizer increase is factored in, which pushes the expensive side of that comparison even further out. |
| `35%` | percent | The same report also notes that Opus 4.7's effective input price rose from $5.00 to about $6.75 per million tokens once a 35% tokenizer increase is factored in, which pushes the expensive side of that comparison even further out. |
| `$60` per million | price | On an aggregator, one model has multiple endpoints at different prices, and the output side is where the damage shows up — that $60 per million figure is an output price, not an input one. |
| `100K tokens` | tokens | Flat versus tiered pricing flips the winner above 100K tokens. |
| `$5.00` | price | Opus 4.7's $5.00 to $6.75 jump is the whole lesson in one line: a 35% tokenizer increase is a 35% price increase that never appears on the price sheet. |
| `$6.75` | price | Opus 4.7's $5.00 to $6.75 jump is the whole lesson in one line: a 35% tokenizer increase is a 35% price increase that never appears on the price sheet. |
| `35%` | percent | Opus 4.7's $5.00 to $6.75 jump is the whole lesson in one line: a 35% tokenizer increase is a 35% price increase that never appears on the price sheet. |
| `$60` per million output tokens | price | The same Qwen 3 Coder can cost $60 per million output tokens or far less depending on which provider you land on — and that spread reflects routing, not capability. |
| `35%` | percent | What direct connection does not fix is the tokenizer: Opus 4.7's 35% inflation exists whether you go through an aggregator or straight to the source. |
| `$3` per month | price | Cost-sensitive high-frequency agents point you at the measured monthly bill, where DeepSeek v4 Flash reportedly lands around $3–5 a month for a three-agent setup. |
| `$60` | price | And if you're on an aggregator, check your provider list before you check your model list — because the $60 output line is sitting there waiting for anyone who doesn't. |

## [107 Signups, 0 Customers — A Channel-by-Channel Paid-Conversion Teardown](https://spectracodeai.com/articles/107-signups-0-customers-a-channel-by-channel-paid.html)

Published 2026-11-29.

| Figure | Kind | In context |
| --- | --- | --- |
| `$2,150` | price | The method below is a straight read of one product's numbers: ReelDrop, two months after launch, 1,118 signups in PostHog against 28 paying customers in Stripe, roughly CA$2,150 collected after refunds and before Stripe fees. |
| `2.5%` | percent | The uncomfortable part is not the 2.5% overall conversion. |
| `1.7%` | percent | Take signups from PostHog, take payments from Stripe, attribute both on first touch, and put them in one two-column table per channel, which for ReelDrop looks like this: search brought 472 signups and 8 paid customers, about 1.7%. |
| `1.2%` | percent | ChatGPT brought 83 signups and 6 confirmed paid, about 1.2%. |
| `7%` | percent | X brought 42 signups and 3 paid, roughly 7%. |
| `5%` | percent | Search for those posts, then reply where it counts: one developer started 20 real conversations a day and landed 30 paying customers in six weeks, roughly a 5% conversion rate. |
| `5%` | percent | Twenty conversations a day at a 5% conversion rate is one conversation per day that leads somewhere. |
| `5%` | percent | You can argue with the 5%, but at least you're arguing with a number instead of a feeling. |
| `5 hours` | duration | One product got its first sale exactly 5 hours after the paywall went up, then $90 across 3 sales in the next 3 days. |
| `$90` | price | One product got its first sale exactly 5 hours after the paywall went up, then $90 across 3 sales in the next 3 days. |
| `3 days` | duration | One product got its first sale exactly 5 hours after the paywall went up, then $90 across 3 sales in the next 3 days. |
| `30 days` | duration | The groundwork was 30 days of posting the tool in action on Reddit and daily progress posts in the X Build In Public community, which produced 5,000 visitors and 367 users. |
| `60%` | percent | One product launched with 60% of its planned features and had 23 paying customers in the first 5 days, 47% of them from a single Reddit comment. |
| `5 days` | duration | One product launched with 60% of its planned features and had 23 paying customers in the first 5 days, 47% of them from a single Reddit comment. |
| `47%` | percent | One product launched with 60% of its planned features and had 23 paying customers in the first 5 days, 47% of them from a single Reddit comment. |
| `5-hours` | duration | The 5-hours-to-first-sale story above assumed a paywall already existed. |

## [Your Channel Report Is Lying — 107 Signups, 0 Paying Customers](https://spectracodeai.com/articles/your-channel-report-is-lying-107-signups-0-paying-customers.html)

Published 2026-11-28.

| Figure | Kind | In context |
| --- | --- | --- |
| `$2,150` | price | ReelDrop's first two months produced 1,118 signups and 28 paying customers, about CA$2,150 collected after refunds and before Stripe fees. |
| `2.5%` | percent | That works out to roughly 2.5% signup-to-paid overall, which sounds like a mediocre but unremarkable early SaaS number. |
| `1.7%` | percent | ReelDrop's first-touch attribution puts search at 8 paid customers from 472 signups, a 1.7% conversion rate. |
| `1.2%` | percent | ChatGPT accounts for 6 confirmed paid customers from 83 signups, 1.2%. |
| `7%` | percent | X's "7%" is 3 out of 42 — shift one or two customers either way and the rate moves by several points. |
| `83%` | percent | That's about 83%. |
| `1.7%` | percent | This is why "search has the most signups" and "search has a 1.7% conversion rate" can both be true at once without meaning what they appear to mean. |
| `1.7%` | percent | ReelDrop's aligned numbers are search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `1.2%` | percent | ReelDrop's aligned numbers are search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `7%` | percent | ReelDrop's aligned numbers are search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `0%` | percent | ReelDrop's aligned numbers are search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `$5` per day | price | For contrast, consider a developer who ran Google Ads at $5/day, initially picking up 7–8 users per day, and reached 20-plus paying customers in 65 days. |
| `65 days` | duration | For contrast, consider a developer who ran Google Ads at $5/day, initially picking up 7–8 users per day, and reached 20-plus paying customers in 65 days. |
| `90%` | percent | One AI micro-SaaS pulled 90% of its organic traffic from TikTok and Instagram Reels — raw, native content, before-and-after clips of a messy voice note versus the cleaned-up text. |
| `$4,500` | price | The payoff was real: about 6,000 users, $4,500 MRR, eventually sold for a low-to-mid five-figure sum. |
| `90%` | percent | But "90% of traffic" is a revenue-side statistic with no hours column attached. |
| `$2,150` | price | The CA$2,150 is revenue, not profit, and the gap between those two words is where most channel reports quietly die. |
| `1.7%` | percent | ReelDrop's joined output is the template: search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `1.2%` | percent | ReelDrop's joined output is the template: search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `7%` | percent | ReelDrop's joined output is the template: search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |
| `0%` | percent | ReelDrop's joined output is the template: search 1.7%, ChatGPT 1.2%, X about 7%, UGC and referral 0%. |

## [DeepSeek's Peak-Hour Price Is Double — How to Schedule Your Batch Agent Jobs Around It](https://spectracodeai.com/articles/deepseek-s-peak-hour-price-is-double-how-to-schedule-your.html)

Published 2026-11-27.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.181` | price | In one set of coding evaluations, DeepSeek V4.1 Flash scored 96.0 with a cost of $0.181 per successful task, against Mistral Large 4 at 95.4 and Fable 5.1 at 97.7. |
| `$3` per month | price | A developer running three agents for daily work — email, calendar, research — reported a real cost of roughly $3–5 per month on DeepSeek V4 Flash, against $200–260 per month for the same workload on Opus 4.7. |
| `$200` per month | price | A developer running three agents for daily work — email, calendar, research — reported a real cost of roughly $3–5 per month on DeepSeek V4 Flash, against $200–260 per month for the same workload on Opus 4.7. |
| `$3` | price | At $3–5, the savings are a few dollars, and the engineering — scheduler changes, retry handling, a queue, monitoring for jobs that did not fire — costs more than it returns. |

## [The DeepSeek Quota Math Nobody Publishes: $10/Month, Peak-Hour Doubling, or a 3-Million-Yuan Server](https://spectracodeai.com/articles/the-deepseek-quota-math-nobody-publishes-10-month-peak-hour.html)

Published 2026-11-26.

| Figure | Kind | In context |
| --- | --- | --- |
| `$60` | price | On September 25, 2026, OpenCode announced that the $60 of DeepSeek V4.1 Flash credit bundled with its $10 monthly plan was no longer a limited-time promotion. |
| `$10` per month | price | On September 25, 2026, OpenCode announced that the $60 of DeepSeek V4.1 Flash credit bundled with its $10 monthly plan was no longer a limited-time promotion. |
| `1M token` | tokens | The same week, DeepSeek's own API changelog listed a 1M token context window and pointed at DeepSWE and NL2Repo results for coding-agent work. |
| `$10` | price | While you have seen the benchmark charts if you read English-language coverage of DeepSeek, you have not seen anyone put the three ways to actually pay for this model — the $10 subscription, the peak/off-peak API, and self-hosting — into one cost table. |
| `6x` | multiple | That is a 6x return on paper, and the announcement is specific about how it got there: the plan originally carried $30 a month, and Phase 2 doubled it to $60 while dropping the time limit. |
| `$30` per month | price | That is a 6x return on paper, and the announcement is specific about how it got there: the plan originally carried $30 a month, and Phase 2 doubled it to $60 while dropping the time limit. |
| `$60` | price | That is a 6x return on paper, and the announcement is specific about how it got there: the plan originally carried $30 a month, and Phase 2 doubled it to $60 while dropping the time limit. |
| `$60` | price | The $60 applies to DeepSeek V4.1 Flash as a model, not as a general-purpose wallet you can spend across whatever OpenCode hosts, and because this credit does not follow you there if your agent workflow leans on a second model for a specific step, it stays tied to that one model rather than extending to any other model your workflow might call on. |
| `5 hours` | duration | OpenCode manages limits across three separate windows — 5 hours, weekly, and monthly. |
| `5-hour` | duration | Hit the 5-hour ceiling and requests stop, even with most of the $60 still sitting there. |
| `$60` | price | Hit the 5-hour ceiling and requests stop, even with most of the $60 still sitting there. |
| `5-hour` | duration | For a coding agent, that 5-hour window is the wall you meet first. |
| `5-hour` | duration | The 5-hour number is the one that interrupts you at 2pm on a Tuesday. |
| `5-hour` | duration | The 5-hour wall doesn't convince me. |
| `$10` | price | How many days a $10 plan survives under heavy agent use varies enormously with how many tokens your tasks burn per round, and I do not have a measured figure for that. |
| `$60` | price | Here is my read, and it is a read rather than a measurement — namely that $60 of credit is enough for an independent developer running a few hours a day at medium task granularity, whereas if you leave an agent running batches all day, the 5-hour window will reach you before the credit does. |
| `5-hour` | duration | Here is my read, and it is a read rather than a measurement — namely that $60 of credit is enough for an independent developer running a few hours a day at medium task granularity, whereas if you leave an agent running batches all day, the 5-hour window will reach you before the credit does. |
| `5-hour` | duration | The subscription is throttled by a 5-hour window — and by weekly and monthly tiers behind it, so a monthly allowance is not the same thing as unlimited calls in any given window. |
| `$10` per month | price | Subscription: $10/month, $60 of credit that never expires, three-tier throttling at 5 hours, weekly, and monthly. |
| `$60` | price | Subscription: $10/month, $60 of credit that never expires, three-tier throttling at 5 hours, weekly, and monthly. |
| `5 hours` | duration | Subscription: $10/month, $60 of credit that never expires, three-tier throttling at 5 hours, weekly, and monthly. |
| `5-hour` | duration | At that volume the gap between subscription and API is noise; what actually decides it is whether you need burst capacity outside a 5-hour window, and whether your usage is interactive or batch. |
| `$10` | price | My bet: most independent developers land on a hybrid — off-peak API for batch work, plus the $10 subscription to cover interactive sessions — and pure self-hosting does not enter the individual developer's option set in 2026. |
| `5-hour` | duration | If OpenCode widens the 5-hour window, or DeepSeek drops the peak/off-peak doubling, the hybrid combination gets recalculated. |

## [I Ran DeepSeek V4-Pro and GLM-4-Flash in the Same Coding Agent. One Took 24 Minutes and Deployed Without Asking.](https://spectracodeai.com/articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.html)

Published 2026-11-24.

| Figure | Kind | In context |
| --- | --- | --- |
| `24 minutes` | duration | DeepSeek V4-Pro took 24 minutes to build a recruiting site inside Claude Code, then skipped the skill constraint that said it must confirm the deployment domain with the user, because it picked on its own and shipped it without ever asking. |
| `$0.87` per million output tokens | price | If you think in dollars, another data point puts DeepSeek V4 at $0.87 per million output tokens, against GLM-5.2 at $4.4 and Kimi K3 at $15, while a third puts V4-Flash at $0.028 per million tokens, which is an order of magnitude off the previous figures. |
| `$4.4` per million output tokens | price | If you think in dollars, another data point puts DeepSeek V4 at $0.87 per million output tokens, against GLM-5.2 at $4.4 and Kimi K3 at $15, while a third puts V4-Flash at $0.028 per million tokens, which is an order of magnitude off the previous figures. |
| `$15,` | price | If you think in dollars, another data point puts DeepSeek V4 at $0.87 per million output tokens, against GLM-5.2 at $4.4 and Kimi K3 at $15, while a third puts V4-Flash at $0.028 per million tokens, which is an order of magnitude off the previous figures. |
| `$0.028` per million tokens | price | If you think in dollars, another data point puts DeepSeek V4 at $0.87 per million output tokens, against GLM-5.2 at $4.4 and Kimi K3 at $15, while a third puts V4-Flash at $0.028 per million tokens, which is an order of magnitude off the previous figures. |
| `10x` | multiple | I am flagging it rather than picking one, because picking one silently is how people end up with a budget spreadsheet that is wrong by 10x. |
| `20 million tokens` | tokens | Zhipu gives 20 million tokens on registration. |
| `30 days` | duration | DeepSeek gives ten million, but they expire in 30 days. |
| `24 minutes` | duration | The recruiting-site run took roughly 24 minutes, and the source describes the speed as very slow. |
| `24 minutes` | duration | The mistake is to read 24 minutes as a single-response latency figure. |
| `24 minutes` | duration | 24 minutes doesn't convince me. |
| `24 minutes` | duration | If your agent makes thirty tool calls to finish a task and each round trip is slower, you are not waiting 24 minutes once. |
| `8%` | percent | A fine-tuned Mistral model looked great on a static benchmark until a junior engineer noticed it had invented client names in 8% of its summaries. |
| `10 million tokens` | tokens | LongCat gives 10 million tokens to new users who complete verification, with an API compatible with both OpenAI and Claude, so it drops into Claude Code, OpenClaw, and Qoder. |
| `24-minute` | duration | Meanwhile the 24-minute run and the unauthorized deploy to both happened on Pro, on a task that needed a human in the loop. |
| `$0.87` per million tokens | price | In dollar terms the same source group puts DeepSeek V4 output at $0.87 per million tokens against GLM-5.2 at $4.4 and Kimi K3 at $15, which is the other half of why the cheap tier is where I start. |
| `$4.4` per million tokens | price | In dollar terms the same source group puts DeepSeek V4 output at $0.87 per million tokens against GLM-5.2 at $4.4 and Kimi K3 at $15, which is the other half of why the cheap tier is where I start. |
| `$15,` | price | In dollar terms the same source group puts DeepSeek V4 output at $0.87 per million tokens against GLM-5.2 at $4.4 and Kimi K3 at $15, which is the other half of why the cheap tier is where I start. |
| `30 days` | duration | The one-time allowances are for trying before you pay, not for standing up a permanent base: Zhipu's 20 million, DeepSeek's ten million that expires in 30 days, Doubao's 500,000 plus 2 to 5 million daily. |

## [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html)

Published 2026-11-23.

| Figure | Kind | In context |
| --- | --- | --- |
| `272,000 tokens` | tokens | While DeepSeek V4.1-Flash lists 3 yuan per million input tokens and 9 yuan output in off-peak hours — and doubles during the weekday daytime peak — GPT-6 series reprices the entire request once input crosses 272,000 tokens, so going from 270K to 300K can more than double the cost, which means the two models' headline rates diverge sharply depending on when and how much you send. |
| `50 million tokens` | tokens | LongCat sells 50 million tokens for 9.9 yuan, but the package has an expiry date and the service throttles at peak. |
| `$0.26` per million input tokens | price | DeepSeek V3.2 under the OpenClaw framework comes in at $0.26 per million input tokens and $0.38 output, the lowest-cost model in that particular comparison, while MiniMax M2.7 sits at $0.30 input and $1.20 output with a 204.8K context window, built for coding and agent workflows. |
| `$0.38` | price | DeepSeek V3.2 under the OpenClaw framework comes in at $0.26 per million input tokens and $0.38 output, the lowest-cost model in that particular comparison, while MiniMax M2.7 sits at $0.30 input and $1.20 output with a 204.8K context window, built for coding and agent workflows. |
| `$0.30` | price | DeepSeek V3.2 under the OpenClaw framework comes in at $0.26 per million input tokens and $0.38 output, the lowest-cost model in that particular comparison, while MiniMax M2.7 sits at $0.30 input and $1.20 output with a 204.8K context window, built for coding and agent workflows. |
| `$1.20` | price | DeepSeek V3.2 under the OpenClaw framework comes in at $0.26 per million input tokens and $0.38 output, the lowest-cost model in that particular comparison, while MiniMax M2.7 sits at $0.30 input and $1.20 output with a 204.8K context window, built for coding and agent workflows. |
| `$3` per month | price | Those numbers aren't marketing, because they show up in real monthly bills, where one developer running three agents for email, calendar, and research put DeepSeek V4 Flash at roughly $3–5 per month against Opus 4.7 at $200–260 — with what they described as a small quality gap. |
| `$200` | price | Those numbers aren't marketing, because they show up in real monthly bills, where one developer running three agents for email, calendar, and research put DeepSeek V4 Flash at roughly $3–5 per month against Opus 4.7 at $200–260 — with what they described as a small quality gap. |
| `2x` | multiple | DeepSeek's own documentation is blunt about this: the idle-period price is half the peak price, with weekday peaks at 9:00–12:00 and 14:00–18:00 billed at 2x the published table, while weekends all day, plus weekday 12:00–14:00 and after 18:00, are off-peak. |
| `6x` | multiple | Meanwhile the same test batch showed V4.1 Flash generating SVG code 6x faster than V4 Flash Vision-Exp and doing long-context retrieval more than 5x faster, yet faster is not the same as cheaper, and a new version number is not the same as a new price structure, because speed gains alone do not guarantee that the underlying cost of running the model has actually gone down for anyone paying the published rates. |
| `5x` | multiple | Meanwhile the same test batch showed V4.1 Flash generating SVG code 6x faster than V4 Flash Vision-Exp and doing long-context retrieval more than 5x faster, yet faster is not the same as cheaper, and a new version number is not the same as a new price structure, because speed gains alone do not guarantee that the underlying cost of running the model has actually gone down for anyone paying the published rates. |
| `644 seconds` | duration | And peak hours cost more than money, because first-token latency gets worse too — Claude Opus 5.5 hit 644 seconds at peak in deep-reasoning mode, against 1.1 seconds for DeepSeek V4.1 Flash and 0.9 seconds for Step 5 Preview. |
| `1.1 seconds` | duration | And peak hours cost more than money, because first-token latency gets worse too — Claude Opus 5.5 hit 644 seconds at peak in deep-reasoning mode, against 1.1 seconds for DeepSeek V4.1 Flash and 0.9 seconds for Step 5 Preview. |
| `0.9 seconds` | duration | And peak hours cost more than money, because first-token latency gets worse too — Claude Opus 5.5 hit 644 seconds at peak in deep-reasoning mode, against 1.1 seconds for DeepSeek V4.1 Flash and 0.9 seconds for Step 5 Preview. |
| `272,000 tokens` | tokens | On GPT-6 series, once input passes 272,000 tokens, the entire request is repriced: input and cache rates double, output rises 50%. |
| `50%` | percent | On GPT-6 series, once input passes 272,000 tokens, the entire request is repriced: input and cache rates double, output rises 50%. |
| `1M token` | tokens | LongCat-2.0 natively supports a 1M token window and is positioned for repo-scale code edits and multi-step agent tool calls. |
| `1M token` | tokens | DeepSeek V4.1 Flash's API changelog lists a 1M token context window and tests it on coding-agent tasks like DeepSWE and NL2Repo. |
| `50 million tokens` | tokens | LongCat's 9.9 yuan gets you 50 million tokens, but both gifted and purchased packs carry expiry dates you're told to watch. |
| `10,000,000 tokens` | tokens | LongCat gives new verified users 10,000,000 tokens, with an API compatible with OpenAI and Claude so it drops into Claude Code, OpenClaw, Qoder and similar agents. |
| `20 million tokens` | tokens | Compare GLM-4-Flash: new users get 20 million tokens, permanently valid, 128K context, 30 concurrent. |
| `10,000,000 tokens` | tokens | The 10,000,000 tokens don't reach me. |
| `2x` | multiple | Concretely: DeepSeek must be labeled "off-peak price + 2x at peak," while Xiaomi's mimo-v2.6-pro at 3 yuan input and 6 yuan output is a flat rate. |
| `$0.181` | price | DeepSeek V4.1 Flash scores 96.0 on coding at $0.181 per successful task. |
| `33.2%` | percent | GPT-6 Sol scores 33.2% on AutomationBench, beating Claude Opus 5's 26.9%, at 9% of Opus 5's per-task cost. |
| `26.9%` | percent | GPT-6 Sol scores 33.2% on AutomationBench, beating Claude Opus 5's 26.9%, at 9% of Opus 5's per-task cost. |
| `9%` | percent | GPT-6 Sol scores 33.2% on AutomationBench, beating Claude Opus 5's 26.9%, at 9% of Opus 5's per-task cost. |
| `$462.60` | price | On a writing task where Claude Fable 5.2 and Gemini 4 Carbon both scored 99/100, the monthly API bills came to $462.60 and $116.10 — roughly a 4x gap. |
| `$116.10` | price | On a writing task where Claude Fable 5.2 and Gemini 4 Carbon both scored 99/100, the monthly API bills came to $462.60 and $116.10 — roughly a 4x gap. |
| `4x` | multiple | On a writing task where Claude Fable 5.2 and Gemini 4 Carbon both scored 99/100, the monthly API bills came to $462.60 and $116.10 — roughly a 4x gap. |

## [The Cheap Model Is 50x Cheaper Until It Gets Banned: Real Per-Token Costs vs. What Actually Breaks](https://spectracodeai.com/articles/the-cheap-model-is-50x-cheaper-until-it-gets-banned-real.html)

Published 2026-11-20.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.26` per million input tokens | price | DeepSeek V3.2 costs $0.26 per million input tokens and $0.38 per million output tokens. |
| `$0.38` per million output tokens | price | DeepSeek V3.2 costs $0.26 per million input tokens and $0.38 per million output tokens. |
| `$5.00` per million | price | Opus 4.7 lists at $5.00 per million input — except that's not what you pay, because a 35% tokenizer increase pushes the effective input price to roughly $6.75 per million. |
| `35%` | percent | Opus 4.7 lists at $5.00 per million input — except that's not what you pay, because a 35% tokenizer increase pushes the effective input price to roughly $6.75 per million. |
| `$6.75` per million | price | Opus 4.7 lists at $5.00 per million input — except that's not what you pay, because a 35% tokenizer increase pushes the effective input price to roughly $6.75 per million. |
| `50x` | multiple | Same task, same agent loop, and one side of that comparison is about 50x cheaper than the other. |
| `$3` | price | One user running three agents for email, calendar, and research put their monthly bill at $3–5 on DeepSeek V4 Flash against $200–260 on Opus 4.7, and described the quality gap as small rather than night-and-day. |
| `$200` | price | One user running three agents for email, calendar, and research put their monthly bill at $3–5 on DeepSeek V4 Flash against $200–260 on Opus 4.7, and described the quality gap as small rather than night-and-day. |
| `$5.00` per million tokens | price | Opus 4.7's input price is $5.00 per million tokens. |
| `35%` | percent | But the same prompt gets cut into more tokens than it used to — a 35% increase — so the effective input cost lands around $6.75 per million. |
| `$6.75` per million | price | But the same prompt gets cut into more tokens than it used to — a 35% increase — so the effective input cost lands around $6.75 per million. |
| `$60` per million tokens | price | If you call Qwen 3 Coder through OpenRouter and leave Alibaba selected as the inference provider, output can run up to $60 per million tokens. |
| `$0.12` per million | price | Qwen3.5 Plus runs $0.12–0.57 per million input and $0.69–3.44 per million output, with context up to 1M tokens. |
| `$0.69` per million | price | Qwen3.5 Plus runs $0.12–0.57 per million input and $0.69–3.44 per million output, with context up to 1M tokens. |
| `1M tokens` | tokens | Qwen3.5 Plus runs $0.12–0.57 per million input and $0.69–3.44 per million output, with context up to 1M tokens. |
| `$0.30` | price | Compare MiniMax M2.7 at $0.30 in and $1.20 out with 204.8K context, where the output spread is compressed and the pricing is easier to reason about for multi-turn agent work. |
| `$1.20` | price | Compare MiniMax M2.7 at $0.30 in and $1.20 out with 204.8K context, where the output spread is compressed and the pricing is easier to reason about for multi-turn agent work. |
| `50x` | multiple | Here's where the 50x gap gets spent. |
| `14.753-second` | duration | An agent running tool calls through the OpenAI API in Lumina hit a 14.753-second rate limit after one call, or at most two. |
| `10x` | multiple | The consequence isn't just waiting: agentic tasks ran 10x slower, required repeated "continue" prompts, and each continue burned context and usage while requiring a human to sit there and press it. |
| `$0.26` | price | For high-frequency, short-turn, structured-output agent calls, DeepSeek V3.2 at $0.26 in and $0.38 out with 163K context is the right default. |
| `$0.38` | price | For high-frequency, short-turn, structured-output agent calls, DeepSeek V3.2 at $0.26 in and $0.38 out with 163K context is the right default. |
| `$3` | price | And with a monthly gap of $3–5 against $200–260, you have an enormous retry budget before the cheap route stops being cheaper. |
| `$200` | price | And with a monthly gap of $3–5 against $200–260, you have an enormous retry budget before the cheap route stops being cheaper. |
| `14.753-second` | duration | A single call can hit a 14.753-second rate limit. |
| `35%` | percent | The tokenizer adds 35% to your effective input price, and in the comparison we have, the higher spend didn't buy better output. |

## [Your Channel Report Is Lying — 1,215 of 1,463 Branded Search Clicks Came From Somewhere Else](https://spectracodeai.com/articles/your-channel-report-is-lying-1-215-of-1-463-branded-search.html)

Published 2026-11-19.

| Figure | Kind | In context |
| --- | --- | --- |
| `$2,150` | price | ReelDrop launched two months ago and collected 1,118 signups, 28 paying customers, and about CA$2,150 after refunds and before Stripe fees. |
| `1.7%` | percent | Search brought 472 signups and 8 paid customers, a 1.7% conversion. |
| `1.2%` | percent | ChatGPT brought 83 signups and 6 paid, 1.2%. |
| `7%` | percent | X brought 42 signups and 3 paid, roughly 7%. |
| `$2,150` | price | The 28 paying customers and the roughly CA$2,150 are measured after refunds and before Stripe fees. |
| `$2,150` | price | If you read CA$2,150 as net deposits, you are already ahead of the bank. |
| `1.2%` | percent | Eighty-three signups and 6 paid is 1.2%, below search's 1.7%. |
| `1.7%` | percent | Eighty-three signups and 6 paid is 1.2%, below search's 1.7%. |
| `1.7%` | percent | The gap between 1.7% and 7% rests on 3 paid customers out of 42 signups. |
| `7%` | percent | The gap between 1.7% and 7% rests on 3 paid customers out of 42 signups. |
| `1.7%` | percent | This is exactly why the search channel can carry 472 signups and still convert at only 1.7%. |
| `2.5 months` | duration | One developer launched a SaaS and waited 2.5 months for the first paying customer, a $7 sale, and reported that the customer found the product through Google organic search. |
| `$7` | price | One developer launched a SaaS and waited 2.5 months for the first paying customer, a $7 sale, and reported that the customer found the product through Google organic search. |
| `$6` per month | price | A second product got its first customer through a friend's Shopify store at about $6/month billed annually, $72 for the year. |
| `$72` | price | A second product got its first customer through a friend's Shopify store at about $6/month billed annually, $72 for the year. |
| `$9` per month | price | Customers two and three came from posting on a subreddit, with the product still primitive, at $9/month. |
| `100%` | percent | A 100% conversion rate on a sample of two. |
| `$90` | price | The paywall went up and the first sale landed five hours later; three days brought 3 sales and $90. |

## [Running DeepSeek V4-Pro Inside Claude Code: A Cost-and-Failure Checklist for Cheap Chinese Coding Models](https://spectracodeai.com/articles/running-deepseek-v4-pro-inside-claude-code-a-cost-and.html)

Published 2026-11-19.

| Figure | Kind | In context |
| --- | --- | --- |
| `24 minutes` | duration | It finished in about 24 minutes. |
| `60%` | percent | V4-Pro runs 12 yuan in and 24 yuan out per million tokens; V4-Flash runs 1 yuan in and 2 yuan out, roughly 60% cheaper than the overseas models. |
| `60%` | percent | If a model thinks longer and produces longer output chains, that 60% sticker gap gets eaten by consumption. |
| `60%` | percent | If your cheap model needs three attempts where the expensive one needs one, you did not save 60% — you may have paid more. |
| `$0.87` per million tokens | price | DeepSeek V4 outputs at roughly $0.87 per million tokens. |
| `$4.4` | price | Zhipu's GLM-5.2 is $4.4. |
| `$15` | price | Kimi K3 is $15. |
| `$0.028` per million token | price | V4-Flash also has a $0.028 per million token figure floating around, which suits tight-budget batch work. |
| `30 days` | duration | And the ten-million-token signup credit is valid for only 30 days. |
| `20 million tokens` | tokens | Zhipu's signup offer is 20 million tokens, and GLM-4-Flash is 20 million tokens permanently free with a 128K context and 30 concurrent connections. |
| `1M tokens` | tokens | LongCat-2.0 natively supports 1M tokens, was trained and served entirely on domestic compute clusters, and is positioned for repo-level code changes and multi-step agent tool calls. |
| `21 minutes` | duration | Narrow tasks with a clear scoring rule can also go to the cheap side, which is illustrated by the fact that MiniMax M2.5 scored 28 out of 30 on a bug-hunt task, 3.5 points above GLM-5, and finished in 21 minutes — half of GLM-5's time. |
| `23 minutes` | duration | That test ran open models through Kilo CLI in a TypeScript project, letting them work autonomously for up to 23 minutes without human intervention. |
| `24-minute` | duration | In the 24-minute recruiting-site case, the model did not honor the skill constraint that said confirm the domain before deploying. |
| `24-minute` | duration | The core failure in the 24-minute run was not that it was slow. |
| `24 minutes` | duration | The record looks like this: task type, complex recruiting-site build; elapsed time, about 24 minutes; failure action, deployed to a self-selected domain without confirmation. |
| `24-minute` | duration | One 24-minute run tells you it finished. |
| `60%` | percent | Without a rerun count, you cannot tell whether the 60% price advantage got eaten by the number of rounds. |
| `13 tokens` | tokens | There is a measured hardware floor: a 30-billion-parameter MoE model at 6-bit quantization with experts offloaded to system memory runs on a 16GB laptop, takes about 18GB on disk, and generates at 13 tokens per second. |
| `100%` | percent | It is assuming prompt and skill-constraint portability is 100%. |
| `24-minute` | duration | In the 24-minute case, what got saved was money, and what got spent was a deploy to an unapproved domain. |
| `$3` | price | Another framing: Kimi K3 at $3/$15 per million tokens against Fable 5 at $10/$50, with intelligence index scores of 59.7 and 62.1. |
| `$15` per million tokens | price | Another framing: Kimi K3 at $3/$15 per million tokens against Fable 5 at $10/$50, with intelligence index scores of 59.7 and 62.1. |
| `$10` per million tokens | price | Another framing: Kimi K3 at $3/$15 per million tokens against Fable 5 at $10/$50, with intelligence index scores of 59.7 and 62.1. |
| `$50,` | price | Another framing: Kimi K3 at $3/$15 per million tokens against Fable 5 at $10/$50, with intelligence index scores of 59.7 and 62.1. |
| `60%` | percent | Extrapolating "60% cheaper" to all Chinese models as a blanket conclusion — that's the failure mode. |
| `$15` | price | Kimi K3's $15 output price is expensive by Chinese standards — it only looks cheap next to Fable 5, where it lands under a third. |
| `24-minute` | duration | The basis for that judgment is the confirmation step that got skipped in the 24-minute run. |
| `60%` | percent | Then decide whether the 60% price gap is worth rerouting for. |

## [Your LLM Bill Is 2x the Sticker Price: Peak-Hour Pricing and the 272K Token Cliff](https://spectracodeai.com/articles/your-llm-bill-is-2x-the-sticker-price-peak-hour-pricing-and.html)

Published 2026-11-17.

| Figure | Kind | In context |
| --- | --- | --- |
| `272,000 tokens` | tokens | In the same sheets, the GPT-6 series carries a second trap: once input crosses 272,000 tokens, the entire request is repriced, input and cache rates double, output goes up 50%. |
| `50%` | percent | In the same sheets, the GPT-6 series carries a second trap: once input crosses 272,000 tokens, the entire request is repriced, input and cache rates double, output goes up 50%. |
| `2x` | multiple | Stack those two mechanisms and a budget built on sticker price can miss by 2x by month end. |
| `2x` | multiple | Stack's 2x feels overstated to me. |
| `272,000 tokens` | tokens | Cross 272,000 tokens and the whole request is repriced: input and cache rates double, output rises 50%. |
| `50%` | percent | Cross 272,000 tokens and the whole request is repriced: input and cache rates double, output rises 50%. |
| `5x` | multiple | Take Qwen3.5 Plus: input runs 0.12–0.57 USD per million tokens and output 0.69–3.44 USD per million tokens, a spread of nearly 5x on both sides of the same model, alongside a 1M-token context window aimed at ultra-long text and multimodal agents. |
| `1M-token` | tokens | Take Qwen3.5 Plus: input runs 0.12–0.57 USD per million tokens and output 0.69–3.44 USD per million tokens, a spread of nearly 5x on both sides of the same model, alongside a 1M-token context window aimed at ultra-long text and multimodal agents. |
| `20x` | multiple | Notice that caching, not the headline rate, is what separates a cheap workload from an expensive one — the cached-input figure is 20x and 50x below the uncached input figure respectively, so any estimate that ignores cache hit rate will be wrong by an order of magnitude before it ever reaches the peak/off-peak question. |
| `50x` | multiple | Notice that caching, not the headline rate, is what separates a cheap workload from an expensive one — the cached-input figure is 20x and 50x below the uncached input figure respectively, so any estimate that ignores cache hit rate will be wrong by an order of magnitude before it ever reaches the peak/off-peak question. |
| `2x` | multiple | The result is that the same model reads as an off-peak price in an English blog post and as a 2x line item on a Chinese bill. |
| `$0.181` | price | DeepSeek V4.1 Flash scores 96.0 on coding and comes in at $0.181 per successful task. |
| `$462.60` | price | One estimate has two models both scoring 99/100 on writing tasks with monthly API bills of $462.60 and $116.10 — roughly a 4x gap on similar list prices. |
| `$116.10` | price | One estimate has two models both scoring 99/100 on writing tasks with monthly API bills of $462.60 and $116.10 — roughly a 4x gap on similar list prices. |
| `4x` | multiple | One estimate has two models both scoring 99/100 on writing tasks with monthly API bills of $462.60 and $116.10 — roughly a 4x gap on similar list prices. |
| `100K tokens` | tokens | GLM 5.3 Flash uses a flat token price for inputs above 100K tokens, which avoids the long-context cost jump that Haiku carries. |
| `$0.181` | price | Sources are already presenting $0.181 per successful task next to a coding score of 96.0, side by side, which is the shape the conversation is heading toward. |
| `272,000 tokens` | tokens | The one thing you can do today without switching models: schedule non-realtime batch work past 18:00, onto weekends, or into the 12:00–14:00 window, and cap client-side input below 272,000 tokens. |

## [The Sticker Price Said 9x Cheaper. My Bill at Peak Hour Didn't Move.](https://spectracodeai.com/articles/the-sticker-price-said-9x-cheaper-my-bill-at-peak-hour-didn.html)

Published 2026-11-16.

| Figure | Kind | In context |
| --- | --- | --- |
| `9x` | multiple | On paper that is roughly a 9x gap on input, and if you picked your coding agent off a price table you already know which column you circled. |
| `9x` | multiple | Then you run the agent on a Tuesday afternoon and the invoice does not behave like a 9x gap. |
| `2x` | multiple | If your agent runs while you are awake and working, you are on the 2x column — DeepSeek's peak pricing doubles the listed rate for weekday mornings and afternoons — so the real comparison against Qwen3.8-Flash is far wider on input than the headline suggests, and that is before cache hits, which I will get to. |
| `6x` | multiple | The same beta run reported SVG code generation about 6x faster than V4 Flash Vision-Exp and long-context retrieval more than 5x faster. |
| `5x` | multiple | The same beta run reported SVG code generation about 6x faster than V4 Flash Vision-Exp and long-context retrieval more than 5x faster. |
| `272,000 tokens` | tokens | On the GPT-6 series, once input crosses 272,000 tokens the whole request is repriced: input and cache rates double, output rises 50%. |
| `50%` | percent | On the GPT-6 series, once input crosses 272,000 tokens the whole request is repriced: input and cache rates double, output rises 50%. |
| `300,000 tokens` | tokens | Going from 270,000 to 300,000 tokens of input can more than double the cost of that call. |
| `100K tokens` | tokens | If your workload lives above 100K tokens, flat pricing is worth more than a low headline rate. |
| `60%` | percent | A model that thinks longer and writes longer chains can eat most of a 60% sticker-price advantage through sheer volume. |
| `$0.181` | price | DeepSeek V4.1-Flash scores 96.0 on coding and costs $0.181 per successful task — close to Fable 5.1's 97.7 and ahead of Mistral Large 4's 95.4, at a fraction of the per-task cost. |
| `$0.181` | price | That $0.181 is the number to compare, not the 3/9 yuan. |
| `644 seconds` | duration | First-token latency in that same comparison: Step 5 Preview 0.9s, DeepSeek V4.1 Flash 1.1s, GLM-5.3 1.9s, and Opus 5.5 at max reasoning strength a staggering 644 seconds. |
| `644 seconds` | duration | 644 seconds doesn't reach me. |
| `$3` per month | price | For scale on what a real month looks like: three agents doing email, calendar, and research ran about $3–5 per month on DeepSeek V4 Flash against $200–260 on Opus 4.7, with what the user described as a small quality gap. |
| `$200` | price | For scale on what a real month looks like: three agents doing email, calendar, and research ran about $3–5 per month on DeepSeek V4 Flash against $200–260 on Opus 4.7, with what the user described as a small quality gap. |
| `$0.181` | price | For a coding agent that runs as your daily driver, the pick is DeepSeek V4.1-Flash — and the reason is the $0.181 per successful task and the 96.0 coding score, not the 3/9 yuan on the price table. |
| `100K tokens` | tokens | If your prompts routinely exceed 100K tokens, take GLM 5.3 Flash for the flat pricing and skip the long-context cliff entirely. |

## [The Hidden Cost of AI Automation: Turning Human Instincts into Rules](https://spectracodeai.com/articles/the-hidden-cost-of-ai-automation-turning-human-instincts.html)

Published 2026-11-14.

| Figure | Kind | In context |
| --- | --- | --- |
| `1 hour` | duration | Non-coders have automated bid monitoring, reducing work from 1 hour to 15 minutes using AI agents, but only after codifying those intuitive judgments. |
| `15 minutes` | duration | Non-coders have automated bid monitoring, reducing work from 1 hour to 15 minutes using AI agents, but only after codifying those intuitive judgments. |
| `60 minutes` | duration | For example, in bid monitoring, the agent doesn’t just need to scrape data—it needs to know which bids matter, which is why a non-coder was able to reduce their daily monitoring from 60 minutes to 15 after defining clear criteria for what constituted a bid worth tracking and then letting the agent filter based on those. |
| `90 minutes` | duration | Similarly, a CLI tool called quickStart cuts 30–90 minutes of pre-development back-and-forth by converting rough ideas into SPEC.md files through interactive interviews, proving that explicit rules save more time than clever algorithms. |
| `60%` | percent | A delivery driver recruitment team built a stable automation workflow by breaking down daily tasks into verifiable steps and iterating 28 times, achieving a 60% efficiency boost in repetitive operations. |
| `215 minutes` | duration | Another creator turned a manual public account workflow into an automated pipeline by standardizing inputs and outputs, cutting human effort from 115–215 minutes to just 11 minutes of machine runtime plus 10–20 minutes of review. |
| `11 minutes` | duration | Another creator turned a manual public account workflow into an automated pipeline by standardizing inputs and outputs, cutting human effort from 115–215 minutes to just 11 minutes of machine runtime plus 10–20 minutes of review. |
| `20 minutes` | duration | Another creator turned a manual public account workflow into an automated pipeline by standardizing inputs and outputs, cutting human effort from 115–215 minutes to just 11 minutes of machine runtime plus 10–20 minutes of review. |
| `90%` | percent | This 80–90% reduction came from codifying rules for material sorting, AI taste checks, cover generation, HTML formatting, and publishing. |
| `60%` | percent | For rider recruitment, this meant focusing on repetitive actions like resume browsing and initial outreach, which is where the team, using Codex, developed a tool that iterated 28 times before it was able to achieve a 60% efficiency increase in public domain recruitment tasks — the same repetitive work of resume browsing and initial outreach that had been the focus from the start. |
| `60 minutes` | duration | This allowed an AI agent to compress the workflow from 60 minutes to 15 minutes without sacrificing accuracy. |
| `15 minutes` | duration | This allowed an AI agent to compress the workflow from 60 minutes to 15 minutes without sacrificing accuracy. |
| `60-minute` | duration | The 60-minute claim misses for me. |
| `70%` | percent | For content creation workflows like WeChat articles, 70% of the work was repetitive labor—organizing materials, generating thumbnails, or formatting. |
| `215 minutes` | duration | Manual time dropped from 115–215 minutes to ~11 minutes (machine) + 10–20 minutes (human review) by applying these questions to each step. |
| `11 minutes` | duration | Manual time dropped from 115–215 minutes to ~11 minutes (machine) + 10–20 minutes (human review) by applying these questions to each step. |
| `20 minutes` | duration | Manual time dropped from 115–215 minutes to ~11 minutes (machine) + 10–20 minutes (human review) by applying these questions to each step. |
| `3 hours` | duration | A zero-experience developer slashed mini-program development from a week to just 3 hours by feeding AI tools like Codex or WorkBuddy with 5 checkpoint flowcharts and a clear requirement doc. |
| `60%` | percent | Each iteration should focus on a single closed loop, such as "send 10 messages/hour." Efficiency gains (60%) come from incremental improvements, not breakthroughs. |
| `215 minutes` | duration | The initial manual process (115–215 minutes) was reduced to ~30 minutes total (machine + human). |
| `30 minutes` | duration | The initial manual process (115–215 minutes) was reduced to ~30 minutes total (machine + human). |

## [The Listed Price Is a Lie: What DeepSeek's Peak/Off-Peak Pricing, Rate-Limit Windows, and "Permanent" Credits Actually Cost Per Task](https://spectracodeai.com/articles/the-listed-price-is-a-lie-what-deepseek-s-peak-off-peak.html)

Published 2026-11-13.

| Figure | Kind | In context |
| --- | --- | --- |
| `1%` | percent | DeepSeek V4 Flash's output price of 2 yuan per million tokens is roughly 1% of Claude Opus. |
| `$2` | price | GPT-6.1 Sol charges $2 input and $10 output per million tokens; GPT-6 Astra charges $10 and $50. |
| `$10` | price | GPT-6.1 Sol charges $2 input and $10 output per million tokens; GPT-6 Astra charges $10 and $50. |
| `$50` | price | GPT-6.1 Sol charges $2 input and $10 output per million tokens; GPT-6 Astra charges $10 and $50. |
| `2x` | multiple | This is not a one-off scraping error, because the same pricing rule appears identically in market tables dated 2026-10-03, 2026-10-06, and 2026-10-12: off-peak is half of peak, and weekday 9:00–12:00 and 14:00–18:00 are 2x the table price. |
| `$3` | price | For an agent doing email, calendar, and research, one developer's monthly bill came to roughly $3–5 on V4 Flash against $200–260 on Opus 4.7. |
| `$200` | price | For an agent doing email, calendar, and research, one developer's monthly bill came to roughly $3–5 on V4 Flash against $200–260 on Opus 4.7. |
| `5-hour` | duration | OpenCode splits limits across 5-hour, weekly, and monthly windows, and manages them separately, while the monthly credit for a given model is retained permanently — which is not the same as unlimited requests in every window, because retention of that credit does not mean that requests are unlimited in every window. |
| `5-hour` | duration | Hit the 5-hour ceiling mid-batch and you have three options: wait, split the batch, or rerun. |
| `$10` per month | price | OpenCode Go users pay $10/month and receive $60 of DeepSeek V4.1 Flash usage credit that never expires — up from the original $30/month allotment, upgraded in Phase 2 to $60 and kept long-term. |
| `$60` | price | OpenCode Go users pay $10/month and receive $60 of DeepSeek V4.1 Flash usage credit that never expires — up from the original $30/month allotment, upgraded in Phase 2 to $60 and kept long-term. |
| `$30` per month | price | OpenCode Go users pay $10/month and receive $60 of DeepSeek V4.1 Flash usage credit that never expires — up from the original $30/month allotment, upgraded in Phase 2 to $60 and kept long-term. |
| `$60` | price | You can hold $60 of credit forever and still be unable to spend it in a single 5-hour window. |
| `5-hour` | duration | You can hold $60 of credit forever and still be unable to spend it in a single 5-hour window. |
| `$60` | price | $60 won't buy me speed. |
| `$20` | price | Financial Datasets sells a $20 one-time credit pack, with Build at $200/month and Scale at $2,000/month. |
| `$200` per month | price | Financial Datasets sells a $20 one-time credit pack, with Build at $200/month and Scale at $2,000/month. |
| `$2,000` per month | price | Financial Datasets sells a $20 one-time credit pack, with Build at $200/month and Scale at $2,000/month. |
| `$17` per month | price | Refero's Pro subscription is $17/month or $120/year, with commercial documents at $0.001 per request and a $2,000 minimum commitment. |
| `$120` per year | price | Refero's Pro subscription is $17/month or $120/year, with commercial documents at $0.001 per request and a $2,000 minimum commitment. |
| `$0.001` per request | price | Refero's Pro subscription is $17/month or $120/year, with commercial documents at $0.001 per request and a $2,000 minimum commitment. |
| `$2,000` | price | Refero's Pro subscription is $17/month or $120/year, with commercial documents at $0.001 per request and a $2,000 minimum commitment. |
| `644-second` | duration | Claude Opus 5.5 hit a 644-second time-to-first-token at peak in its deep-reasoning tier. |
| `100K tokens` | tokens | GLM 5.3 Flash uses flat per-token pricing above 100K tokens, avoiding the long-context premium that Haiku applies. |
| `1M-token` | tokens | DeepSeek V4.1 Flash, meanwhile, supports a 1M-token context window, with official tests covering coding-agent tasks like NL2Repo and Cybergym. |
| `2x` | multiple | A 1M window means a single request can carry an enormous input — and the 2x peak multiplier scales that input right along with it. |
| `2x` | multiple | On DeepSeek's published schedule, idle-time prices are half the peak rate: weekdays 9:00–12:00 and 14:00–18:00 bill at 2x the table price, while weekends and the 12:00–14:00 and post-18:00 weekday windows sit at the base rate. |
| `00 week` | duration | On DeepSeek's published schedule, idle-time prices are half the peak rate: weekdays 9:00–12:00 and 14:00–18:00 bill at 2x the table price, while weekends and the 12:00–14:00 and post-18:00 weekday windows sit at the base rate. |
| `2x` | multiple | DeepSeek's 2x window doesn't reach me. |
| `$60` | price | That is the practical reading of the $60: it is a runway, not a price floor. |
| `2x` | multiple | Keep interactive, must-run-now work in the peak window and budget it at 2x. |

## [Shipping a SwiftUI App with AI: Where It Shines and Where It Crashes](https://spectracodeai.com/articles/shipping-a-swiftui-app-with-ai-where-it-shines-and-where-it.html)

Published 2026-11-11.

| Figure | Kind | In context |
| --- | --- | --- |
| `4 hours` | duration | In one documented case, a developer spent roughly 4 hours of total human time over 5 days — reviewing, pivoting, and debugging — while an AI agent built the SaaS product, with API token costs for the entire build coming in at $80–120. |
| `5 days` | duration | In one documented case, a developer spent roughly 4 hours of total human time over 5 days — reviewing, pivoting, and debugging — while an AI agent built the SaaS product, with API token costs for the entire build coming in at $80–120. |
| `$80` | price | In one documented case, a developer spent roughly 4 hours of total human time over 5 days — reviewing, pivoting, and debugging — while an AI agent built the SaaS product, with API token costs for the entire build coming in at $80–120. |
| `4-year` | duration | For solo devs with coding experience, this compression of timeline scales even further for focused tools: a 4-year veteran developer used OpenCode (powered by Claude Sonnet 4.5) and 7 custom sub-agents to launch a code snippet sharing tool called CodeClip entirely from zero to production in approximately 4 hours, skipping weeks of setup, scaffolding, and initial feature drafting that would have been standard pre-AI. |
| `4 hours` | duration | For solo devs with coding experience, this compression of timeline scales even further for focused tools: a 4-year veteran developer used OpenCode (powered by Claude Sonnet 4.5) and 7 custom sub-agents to launch a code snippet sharing tool called CodeClip entirely from zero to production in approximately 4 hours, skipping weeks of setup, scaffolding, and initial feature drafting that would have been standard pre-AI. |
| `3 months` | duration | A Flutter developer who had been using Cursor for 3 months considered switching to Claude Code after a subscription policy change, but hesitated because they could not confirm whether Claude Code would handle Flutter code as effectively as their current tool — the risk of hitting a similar ceiling in an unfamiliar framework was enough to keep them from switching. |
| `11 weeks` | duration | A solo developer with no game development experience spent 11 weeks building a 2D platform game with AI assistance and ran into total architectural collapse along with what they described as "infinite demonic bugs." When the domain has no abundant training examples for the agent to lean on, the developer absorbs the debugging cost personally. |
| `90 minutes` | duration | This approach saves 30 to 90 minutes of upfront explanation time before an AI agent starts writing useful code. |

## [What DeepSeek V4.1 Flash Really Costs Per Month: A Five-Step Checklist](https://spectracodeai.com/articles/what-deepseek-v4-1-flash-really-costs-per-month-a-five-step.html)

Published 2026-11-10.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.028` per million tokens | price | \| 2026-08-07 \| V4 Flash \| $0.028 per million tokens (direction not stated) \| |
| `$0.87` per million tokens | price | \| 2026-08-13 \| V4 \| output $0.87 per million tokens \| |
| `1%` | percent | \| 2026-09-01 \| V4 Flash \| output 2 yuan per million, "about 1% of Claude Opus" \| |
| `2x` | multiple | Comparison tables make this worse, because they quote the off-peak price, not the one you pay at 10 a.m. Three tables (10-03, 10-12, 10-06) carry the same footnote: the DeepSeek price shown is the idle price, covering weekends all day plus weekdays 12:00-14:00 and after 18:00, and peak is 2x the table value. |
| `$3` per month | price | A Reddit poster on 2026-04-28 guessed about $3-5 a month for three agents doing email, calendar and research on V4 Flash, against $200-260 for Opus 4.7. |
| `$200` | price | A Reddit poster on 2026-04-28 guessed about $3-5 a month for three agents doing email, calendar and research on V4 Flash, against $200-260 for Opus 4.7. |
| `2x` | multiple | A July article says DeepSeek announced peak/off-peak pricing for the V4 series from mid-July, with peak at 2x off-peak, so the April number could not have included it. |
| `2x` | multiple | The 2x multiplier comes from the official wording the tables quote, so don't guess a different one, and don't assume anything in between without checking the published schedule. |
| `$10` per month | price | OpenCode Go costs $10 a month and buys a $60 usage quota for V4.1 Flash, and that quota is now permanent. |
| `$60` | price | OpenCode Go costs $10 a month and buys a $60 usage quota for V4.1 Flash, and that quota is now permanent. |
| `$30` per month | price | It started as $30 a month, was raised to $60 in "Phase 2", and was kept long-term. |
| `$60` | price | It started as $30 a month, was raised to $60 in "Phase 2", and was kept long-term. |
| `$60` | price | To turn $60 into tokens you need the per-token rate OpenCode charges, and the sources here don't give it. |
| `5 hours` | duration | The docs manage limits per 5 hours, per week and per month, separately. |
| `5-hour` | duration | The failure mode is a batch job that burns through the 5-hour window halfway through a run, then sits idle until the window resets. |
| `1M-token` | tokens | The API changelog lists a 1M-token context window, and the coding-agent tests it names are DeepSWE and NL2Repo. |
| `1M-token` | tokens | Here's the derived arithmetic: one full 1M-token prompt with no cache hit, at 3 yuan per million, is 3 yuan of input. |
| `6x` | multiple | Speed makes that practical: a developer measured SVG generation about 6x faster and long-context retrieval more than 5x faster than V4 Flash Vision-Exp, same task end to end. |
| `5x` | multiple | Speed makes that practical: a developer measured SVG generation about 6x faster and long-context retrieval more than 5x faster than V4 Flash Vision-Exp, same task end to end. |
| `$0.181` | price | A 2026-10-31 article lists V4.1 Flash at 96.0 on coding, $0.181 per successful task, and 1.1 s first-token latency. |
| `$3` per month | price | The Reddit forecast was $3-5 a month for three light agents, and GLM-4-Flash's 20M free tokens don't expire, while DeepSeek's sign-up grant of 10M tokens (2026-05-02 article) was valid for only 30 days. |
| `10M tokens` | tokens | The Reddit forecast was $3-5 a month for three light agents, and GLM-4-Flash's 20M free tokens don't expire, while DeepSeek's sign-up grant of 10M tokens (2026-05-02 article) was valid for only 30 days. |
| `30 days` | duration | The Reddit forecast was $3-5 a month for three light agents, and GLM-4-Flash's 20M free tokens don't expire, while DeepSeek's sign-up grant of 10M tokens (2026-05-02 article) was valid for only 30 days. |

## [The "10x Cheaper" Trap: How to Read AI Coding Costs](https://spectracodeai.com/articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.html)

Published 2026-11-07.

| Figure | Kind | In context |
| --- | --- | --- |
| `10x` | multiple | The "10x cheaper" claim in AI model benchmarks is rarely a measure of your actual bill; it is often a product of the specific "harness" used to measure it. |
| `$0.761` | price | For example, on LiveBench 2.0, GPT-6.1 Sol costs $0.761 per successful task, roughly nine times cheaper than Claude Fable 5.1's $6.904, while trailing it by only 1.6 points. |
| `$6.904` | price | For example, on LiveBench 2.0, GPT-6.1 Sol costs $0.761 per successful task, roughly nine times cheaper than Claude Fable 5.1's $6.904, while trailing it by only 1.6 points. |
| `$0.181` | price | In the same vein, DeepSeek V4.1 Flash completes a successful task for just $0.181 and scores 96.0 on coding against Fable 5.1's 97.7. |
| `1.1 seconds` | duration | DeepSeek V4.1 Flash starts answering in 1.1 seconds and GLM-5.3 in 1.9 seconds, while Claude Opus 5.5 at its max reasoning setting took as long as 644 seconds during peak hours. |
| `1.9 seconds` | duration | DeepSeek V4.1 Flash starts answering in 1.1 seconds and GLM-5.3 in 1.9 seconds, while Claude Opus 5.5 at its max reasoning setting took as long as 644 seconds during peak hours. |
| `644 seconds` | duration | DeepSeek V4.1 Flash starts answering in 1.1 seconds and GLM-5.3 in 1.9 seconds, while Claude Opus 5.5 at its max reasoning setting took as long as 644 seconds during peak hours. |
| `33.2%` | percent | In the AutomationBench cross-application workflow test, GPT-6 Sol at xhigh reasoning outperformed Claude Opus 5 at max, scoring 33.2% vs. 26.9%, while costing only 9% of what Opus 5 cost per task. |
| `26.9%` | percent | In the AutomationBench cross-application workflow test, GPT-6 Sol at xhigh reasoning outperformed Claude Opus 5 at max, scoring 33.2% vs. 26.9%, while costing only 9% of what Opus 5 cost per task. |
| `9%` | percent | In the AutomationBench cross-application workflow test, GPT-6 Sol at xhigh reasoning outperformed Claude Opus 5 at max, scoring 33.2% vs. 26.9%, while costing only 9% of what Opus 5 cost per task. |
| `272,000 tokens` | tokens | The GPT-6 family has a steep pricing cliff: once input exceeds 272,000 tokens, the whole request is re-priced, with input and cache rates doubling and output rising 50%, so going from 270,000 to 300,000 input tokens can more than double the bill. |
| `50%` | percent | The GPT-6 family has a steep pricing cliff: once input exceeds 272,000 tokens, the whole request is re-priced, with input and cache rates doubling and output rising 50%, so going from 270,000 to 300,000 input tokens can more than double the bill. |
| `$3` | price | Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1. |
| `$15` | price | Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1. |
| `30%` | percent | Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1. |
| `$10` | price | Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1. |
| `$50,` | price | Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1. |
| `$0.028` per million tokens | price | For budget-constrained projects, DeepSeek V4 Flash offers an extreme efficiency tier at $0.028 per million tokens. |
| `$0.68` | price | GLM-5.3 completes an intelligent task at an average cost of $0.68, well below the $2.75 Claude Fable 5 needs for a comparable workload. |
| `$2.75` | price | GLM-5.3 completes an intelligent task at an average cost of $0.68, well below the $2.75 Claude Fable 5 needs for a comparable workload. |
| `$20` | price | Financial Datasets offers a $20 one-time credit package, a $200 per month Build tier and a $2000 per month Scale tier. |
| `$200` per month | price | Financial Datasets offers a $20 one-time credit package, a $200 per month Build tier and a $2000 per month Scale tier. |
| `$2000` per month | price | Financial Datasets offers a $20 one-time credit package, a $200 per month Build tier and a $2000 per month Scale tier. |
| `$17` per month | price | Refero, a Model Context Protocol service for design references, charges $17 per month or $120 per year for Pro, while its commercial terms list $0.001 per request with a $2000 minimum commitment. |
| `$120` per year | price | Refero, a Model Context Protocol service for design references, charges $17 per month or $120 per year for Pro, while its commercial terms list $0.001 per request with a $2000 minimum commitment. |
| `$0.001` per request | price | Refero, a Model Context Protocol service for design references, charges $17 per month or $120 per year for Pro, while its commercial terms list $0.001 per request with a $2000 minimum commitment. |
| `$2000` | price | Refero, a Model Context Protocol service for design references, charges $17 per month or $120 per year for Pro, while its commercial terms list $0.001 per request with a $2000 minimum commitment. |
| `$0.68` | price | The $0.68 claim fails me. |
| `$15` per million output tokens | price | Kimi K3 charges $15 per million output tokens. |
| `$0.87` | price | That's expensive next to its Chinese peers, since DeepSeek V4 charges $0.87 and GLM-5.2 charges $4.40. |
| `$4.40` | price | That's expensive next to its Chinese peers, since DeepSeek V4 charges $0.87 and GLM-5.2 charges $4.40. |
| `$15` | price | Yet the same $15 is less than one-third of Claude Fable 5's output price, so where K3 sits on the cost-quality curve depends on which group you compare it with. |
| `644 seconds` | duration | If you're running an agentic loop, a model that takes 644 seconds to produce its first token is effectively unusable, however cheap the tokens are. |
| `$3` per month | price | One Reddit user estimated that three agents handling email, calendar and research would cost about $3–$5 a month on DeepSeek V4 Flash, against roughly $200–$260 on Claude Opus 4.7, with only a small quality gap. |
| `$5` per month | price | One Reddit user estimated that three agents handling email, calendar and research would cost about $3–$5 a month on DeepSeek V4 Flash, against roughly $200–$260 on Claude Opus 4.7, with only a small quality gap. |
| `$200` per month | price | One Reddit user estimated that three agents handling email, calendar and research would cost about $3–$5 a month on DeepSeek V4 Flash, against roughly $200–$260 on Claude Opus 4.7, with only a small quality gap. |
| `$260` | price | One Reddit user estimated that three agents handling email, calendar and research would cost about $3–$5 a month on DeepSeek V4 Flash, against roughly $200–$260 on Claude Opus 4.7, with only a small quality gap. |
| `$10` per month | price | OpenCode Go subscribers pay $10 a month and get a $60 DeepSeek V4.1 Flash credit that no longer expires. |
| `$60` | price | OpenCode Go subscribers pay $10 a month and get a $60 DeepSeek V4.1 Flash credit that no longer expires. |
| `$30` per month | price | The plan started as a $30 monthly credit, and the Phase 2 upgrade doubled it to $60 and made it permanent. |
| `$60` | price | The plan started as a $30 monthly credit, and the Phase 2 upgrade doubled it to $60 and made it permanent. |
| `272,000 tokens` | tokens | On the GPT-6 series, once input passes 272,000 tokens the whole request is repriced: input and cached-input rates double and output rates rise by 50%. |
| `50%` | percent | On the GPT-6 series, once input passes 272,000 tokens the whole request is repriced: input and cached-input rates double and output rates rise by 50%. |
| `$2` per million input tokens | price | GPT-6.1 Sol charges $2 per million input tokens, $0.10 for cached input and $10 for output. |
| `$0.10` | price | GPT-6.1 Sol charges $2 per million input tokens, $0.10 for cached input and $10 for output. |
| `$10` | price | GPT-6.1 Sol charges $2 per million input tokens, $0.10 for cached input and $10 for output. |
| `$10,` | price | GPT-6 Astra charges $10, $1 and $50, five times Sol's input and output rates and ten times its cached-input rate. |
| `$1` | price | GPT-6 Astra charges $10, $1 and $50, five times Sol's input and output rates and ten times its cached-input rate. |
| `$50,` | price | GPT-6 Astra charges $10, $1 and $50, five times Sol's input and output rates and ten times its cached-input rate. |
| `$40,000` per month | price | One Reddit poster said their company spends $40,000–$50,000 a month on Codex and Claude across very large codebases. |
| `$50,000` per month | price | One Reddit poster said their company spends $40,000–$50,000 a month on Codex and Claude across very large codebases. |
| `300 million tokens` | tokens | A single full "shopping-mall" backend-generation benchmark uses about 200–300 million tokens, which comes to roughly $1,000–$1,500 per model at GPT 5.5 prices. |
| `$1,000` | price | A single full "shopping-mall" backend-generation benchmark uses about 200–300 million tokens, which comes to roughly $1,000–$1,500 per model at GPT 5.5 prices. |
| `$1,500` | price | A single full "shopping-mall" backend-generation benchmark uses about 200–300 million tokens, which comes to roughly $1,000–$1,500 per model at GPT 5.5 prices. |
| `8x` | multiple | Running a model like DeepSeek-V4.1-Flash locally requires massive hardware investment—often 8x H200s or 16x PPUs—which can exceed $3 million in infrastructure costs. |
| `16x` | multiple | Running a model like DeepSeek-V4.1-Flash locally requires massive hardware investment—often 8x H200s or 16x PPUs—which can exceed $3 million in infrastructure costs. |
| `$3 million` | price | Running a model like DeepSeek-V4.1-Flash locally requires massive hardware investment—often 8x H200s or 16x PPUs—which can exceed $3 million in infrastructure costs. |

## [This Open-Source Code Review Tool Beats Claude — With 1/9 the Tokens](https://spectracodeai.com/articles/this-open-source-code-review-tool-beats-claude-with-1-9-the.html)

Published 2026-11-02.

| Figure | Kind | In context |
| --- | --- | --- |
| `36.6 billion tokens` | tokens | I don't think chasing raw token volume scales—some projects burned through 36.6 billion tokens, rebuilt twice, still ended up brittle. |
| `$15` per million output tokens | price | Kimi K3 charges $15 per million output tokens, DeepSeek V4 at $0.87, and GLM-5.2 at $4.40—far below Anthropic Fable 5’s $50. |
| `$0.87` | price | Kimi K3 charges $15 per million output tokens, DeepSeek V4 at $0.87, and GLM-5.2 at $4.40—far below Anthropic Fable 5’s $50. |
| `$4.40` | price | Kimi K3 charges $15 per million output tokens, DeepSeek V4 at $0.87, and GLM-5.2 at $4.40—far below Anthropic Fable 5’s $50. |
| `$50` | price | Kimi K3 charges $15 per million output tokens, DeepSeek V4 at $0.87, and GLM-5.2 at $4.40—far below Anthropic Fable 5’s $50. |

## [How a One-Feature Tool Hit $16K MRR by Automating Pinterest Posts](https://spectracodeai.com/articles/how-a-one-feature-tool-hit-16k-mrr-by-automating-pinterest.html)

Published 2026-10-11.

| Figure | Kind | In context |
| --- | --- | --- |
| `$16,000` | price | $16,000 in monthly recurring revenue. |
| `15%` | percent | Churn sits between 10–15%, which for a single-feature SaaS is strong evidence of product-market fit. |
| `72 days` | duration | And the first paying customer arrived 72 days after launch—found entirely through organic search, converted via a free trial, paying $25/month. |
| `$25` per month | price | And the first paying customer arrived 72 days after launch—found entirely through organic search, converted via a free trial, paying $25/month. |
| `$25` per month | price | Starter: $25/month (50 pins) |
| `50%` | percent | SEO accounts for 50% of BlogToPin’s traffic. |
| `90%` | percent | He followed the 90/10 rule: 90% of his posts provided genuine insights, 10% included subtle references to his tool. |
| `10%` | percent | He followed the 90/10 rule: 90% of his posts provided genuine insights, 10% included subtle references to his tool. |
| `$25` per month | price | They searched for “auto post blog to Pinterest,” landed on a comparison page ranking BlogToPin against five alternatives, tried the free tier for three days, and upgraded to the $25/month plan. |
| `$12,000` | price | By March 2025, MRR reached $12,000. |
| `$12,000` | price | My bet's on $12,000. |
| `$1,000` | price | But this only works because there’s still demand for Pinterest as a traffic source—especially in niches like home decor, DIY, and personal finance—where one content site, Home Office Setup Guide, earned $1,000 in AdSense in 30 days using only Pinterest and YouTube to drive 5,000 visits, which shows that even with limited channels, targeted traffic from platforms like Pinterest can be monetized effectively when aligned with high-engagement niches that attract consistent user interest and advertiser support. |
| `30 days` | duration | But this only works because there’s still demand for Pinterest as a traffic source—especially in niches like home decor, DIY, and personal finance—where one content site, Home Office Setup Guide, earned $1,000 in AdSense in 30 days using only Pinterest and YouTube to drive 5,000 visits, which shows that even with limited channels, targeted traffic from platforms like Pinterest can be monetized effectively when aligned with high-engagement niches that attract consistent user interest and advertiser support. |
| `$25K` per month | price | It now earns $25K/month after 19 years of operation—98% of traffic from SEO and word of mouth. |
| `19 years` | duration | It now earns $25K/month after 19 years of operation—98% of traffic from SEO and word of mouth. |
| `98%` | percent | It now earns $25K/month after 19 years of operation—98% of traffic from SEO and word of mouth. |
| `12 months` | duration | It took 12 months of consistent publishing and community engagement. |
| `12 months` | duration | If you’re willing to wait 6–12 months for SEO to compound. |

## [How a Multi-Agent AI System Made $7,600 in 7 Days for Under $100 in API Costs](https://spectracodeai.com/articles/how-a-multi-agent-ai-system-made-7-600-in-7-days-for-under.html)

Published 2026-10-02.

| Figure | Kind | In context |
| --- | --- | --- |
| `$7,600` | price | An AI crypto trading bot reportedly made $7,600 in a week.” That line gets clicks. |
| `$100` | price | The real story isn’t the profit — it’s the cost: under $100 in API fees. |
| `4 hours` | duration | One developer pulled this off using Claude Opus 5, a fully automated multi-agent system, and a cycle that ran every 4 hours. |
| `$7,600` | price | The net gain was around 55,000 RMB (~$7,600), sustained for 7 days. |
| `7 days` | duration | The net gain was around 55,000 RMB (~$7,600), sustained for 7 days. |
| `4 hours` | duration | It re-ran its strategy calibration every 4 hours, pulling fresh on-chain metrics and social sentiment. |
| `7 days` | duration | And yes, a human reviewed the output on 3 of the 7 days — not to pick trades, but to adjust limits and stop-loss thresholds. |
| `20%` | percent | Similarly, treating AI as a tool rather than a results engine often leads to poor user retention, which was evident in one case where a SaaS-style AI product saw only 20% month-on-month renewal until it shifted focus from selling access to delivering guaranteed outcomes for high-revenue clients, a transition that ultimately revealed how value perception changes when success is contractually assured rather than left to user interpretation. |
| `60%` | percent | After repositioning its offering around results, renewal rates climbed to over 60%. |
| `4 hours` | duration | Every 4 hours: |
| `60%` | percent | The five core functions — model aggregation, interface routing, data handling, billing, and access control — cut dev ops time by about 60%. |
| `7 days` | duration | They’re why it lasted 7 days — not 7 hours. |
| `7 hours` | duration | They’re why it lasted 7 days — not 7 hours. |

## [How Alibaba’s Open Code Review Slashed AI Code Review Costs by 90% — And What It Means for Independent Developers](https://spectracodeai.com/articles/how-alibaba-s-open-code-review-slashed-ai-code-review-costs.html)

Published 2026-10-01.

| Figure | Kind | In context |
| --- | --- | --- |
| `90%` | percent | Higher accuracy than Claude Code — and a 90% drop in token usage. |
| `50K tokens` | tokens | In one test case, a PR with a large diff would have required over 50K tokens if full context were passed. |
| `$5` per month | price | The tool runs on a $5/month VPS using Docker. |
| `80%` | percent | The Claude Code team itself found that 80% of system prompts degrade performance. |

## [Bypass Codex Rate Limits: The Local Proxy Path to 70% Cost Savings](https://spectracodeai.com/articles/bypass-codex-rate-limits-the-local-proxy-path-to-70-cost.html)

Published 2026-09-30.

| Figure | Kind | In context |
| --- | --- | --- |
| `5-hour` | duration | If you're hitting the 5-hour Codex limit like clockwork every day, stop counting minutes. |
| `$0.028` per million tokens | price | One developer swapped their default backend for DeepSeek V4 Flash and saw API costs drop to just $0.028 per million tokens. |
| `70%` | percent | That’s a 70% cut, not counting the hours saved from not restarting mid-sprint. |
| `5-hour` | duration | And once you break free from that 5-hour timer, the real question becomes: why would you ever go back? |
| `5-hour` | duration | That 5-hour usage cap doesn’t just pause your work—it shatters it. |
| `5-hour` | duration | I'd call the 5-hour reset extreme. |
| `$2,000` per month | price | You’re not a team with a $2,000/month AI budget. |
| `5-hour` | duration | Unlike , it preserves conversation context across model switches and bypasses the 5-hour cap entirely. |
| `$0.028` per million input tokens | price | For example, DeepSeek is known for high cost efficiency at $0.028 per million input tokens. |
| `90%` | percent | The real power shows up in daily use: you can send complex logic to GLM, which performs at about 90% of GPT-level quality, while offloading routine tasks to cheaper models like DeepSeek V4 Flash. |
| `5-hour` | duration | Developers are already using this setup to avoid the 5-hour wall, maintain context, and reduce dependency on a single provider. |
| `$0.028` per million tokens | price | With DeepSeek V4 Flash priced at just $0.028 per million tokens, developers can assign lightweight tasks like boilerplate generation or syntax checking to this model, reserving higher-cost models for nuanced logic or debugging. |
| `$0.028` per million tokens | price | Take DeepSeek V4 Flash: it costs just $0.028 per million tokens. |
| `$1` per million tokens | price | Even at the high end, models like GLM 5.2 and DeepSeek V4 Pro hover around $1 per million tokens. |
| `5x` | multiple | Compare that to US-based top-tier models, which often charge 3–5x more for similar performance, and the math gets ugly fast. |
| `70%` | percent | Headline: 70% Cheaper AI Coding: How I Bypassed Codex’s 5-Hour Limit |
| `5-Hour` | duration | Headline: 70% Cheaper AI Coding: How I Bypassed Codex’s 5-Hour Limit |
| `5-hour` | duration | Subtitle: A local proxy setup that cuts costs, keeps context, and never hits the 5-hour wall |
| `5-Hour` | duration | Headline: Hitting the Codex 5-Hour Wall? |
| `70%` | percent | Subtitle: How switching to DeepSeek and GLM saved me 70% and gave me back control |
| `$0.028` | price | Headline: Codex vs. OpenCodex: One Costs $0.028/M Token. |
| `5 Hours` | duration | The Other Resets Every 5 Hours. |

## [Your AI Didn't Misread Your Code by Accident. You Handed It the Wrong Context.](https://spectracodeai.com/articles/your-ai-didn-t-misread-your-code-by-accident-you-handed-it.html)

Published 2026-09-25.

| Figure | Kind | In context |
| --- | --- | --- |
| `1,000 tokens` | tokens | Its original system prompt and tool descriptions came to under 1,000 tokens. |
| `40%` | percent | 40% of review tasks needed manual backfill, costing about 15 extra minutes each time. |
| `15 minutes` | duration | I'd argue that silence is the real cost here, more than the 15 minutes. |

## [Stop Hitting the 5-Hour Limit: Routing Your IDE’s AI Requests to Local Models](https://spectracodeai.com/articles/stop-hitting-the-5-hour-limit-routing-your-ide-s-ai.html)

Published 2026-09-25.

| Figure | Kind | In context |
| --- | --- | --- |
| `5-hour` | duration | The "5-hour limit" on AI coding agents like Claude Code is the primary bottleneck for independent developers, forcing mid-flow halts just as you hit a rhythm. |
| `3 days` | duration | One Claude Code user built an Android app for reading community content in spare moments by chatting and building in the same loop, and shipped 16 iterations in 3 days. |
| `20%` | percent | OpenAI is positioning ChatGPT Work as a productivity platform for business teams, and the share of its users who don't code is projected to grow from 20% to 60% within 12 months. |
| `60%` | percent | OpenAI is positioning ChatGPT Work as a productivity platform for business teams, and the share of its users who don't code is projected to grow from 20% to 60% within 12 months. |
| `12 months` | duration | OpenAI is positioning ChatGPT Work as a productivity platform for business teams, and the share of its users who don't code is projected to grow from 20% to 60% within 12 months. |
| `90%` | percent | GLM provides an experience benchmarked at 90% of GPT capabilities for daily tasks, while DeepSeek offers a highly competitive pay-as-you-go pricing structure. |
| `$1.43` | price | The price spread is wide even among the Western flagships, which becomes obvious on ReactBench, where one run with GPT 5.6 Sol costs about $1.43 while one run with Fable 5 costs $9.05, which means that a single Fable 5 run comes to a bit more than six times as much as the GPT 5.6 Sol run does. |
| `$9.05` | price | The price spread is wide even among the Western flagships, which becomes obvious on ReactBench, where one run with GPT 5.6 Sol costs about $1.43 while one run with Fable 5 costs $9.05, which means that a single Fable 5 run comes to a bit more than six times as much as the GPT 5.6 Sol run does. |

## [Four Circuit Breakers Every Unattended AI Pipeline Needs (Learned the Expensive Way)](https://spectracodeai.com/articles/four-circuit-breakers-every-unattended-ai-pipeline-needs.html)

Published 2026-09-24.

| Figure | Kind | In context |
| --- | --- | --- |
| `55.1%` | percent | Comparative workflow metrics show that automated intake pipelines achieved a 55.1% success conversion, translating to 158 successful conversions out of 287 total users, with a median processing time of 13.88 minutes. |
| `13.88 minutes` | duration | Comparative workflow metrics show that automated intake pipelines achieved a 55.1% success conversion, translating to 158 successful conversions out of 287 total users, with a median processing time of 13.88 minutes. |
| `9.1%` | percent | This performance is contrasted against a 9.1% conversion rate, or 10 out of 110 users, and a 164.84-minute median time via legacy proxy paths. |
| `164.84-minute` | duration | This performance is contrasted against a 9.1% conversion rate, or 10 out of 110 users, and a 164.84-minute median time via legacy proxy paths. |
| `20%` | percent | I’d argue that building these decoupling layers is the only way to survive the shift toward platforms like ChatGPT Work, where non-programming users are expected to jump from 20% to 60% of the total user base within a year. |
| `60%` | percent | I’d argue that building these decoupling layers is the only way to survive the shift toward platforms like ChatGPT Work, where non-programming users are expected to jump from 20% to 60% of the total user base within a year. |

## [Stop Building Custom AI Agents: How to Earn $63K/Month with Micro-Automation](https://spectracodeai.com/articles/stop-building-custom-ai-agents-how-to-earn-63k-month-with.html)

Published 2026-09-21.

| Figure | Kind | In context |
| --- | --- | --- |
| `$63,000` per month | price | Jordan, an independent developer, now earns $63,000 a month from Resellbot, a tool that handles the daily sharing Poshmark sellers used to do by hand. |
| `$63,000` | price | What started as a 30-line JavaScript script has grown into a tool that now generates a monthly income of $63,000. |
| `$170,000` | price | In contrast to one-off projects, micro-automation tools excel at addressing single, high-frequency pain points A former Alibaba P8, after facing three months of unsuccessful job applications, pivoted to building AI software that has five core features—including scheduled automation and skill packages—to generate $170,000 in monthly revenue The data from these 27 successful cases reveals that the most effective tools prioritize "scheduled automation," which can reduce manual task time from several hours each day to zero minutes. |
| `$29` | price | For instance, if you intend to build a contract comparison tool, start by manually assisting three to ten legal assistants at a rate of $29 per document to validate the demand before writing a single line of production code. |
| `$9.90` | price | Once the process is verified, you can target the pricing "sweet spot" for utility-based Micro-SaaS, which typically falls between $9.90 and $49.00 per month. |
| `$49.00` per month | price | Once the process is verified, you can target the pricing "sweet spot" for utility-based Micro-SaaS, which typically falls between $9.90 and $49.00 per month. |
| `$33,000` | price | This tool specifically targets the need for static websites to have a lightweight form backend, and it has managed to capture an impressive $33,000 in monthly revenue. |
| `$9.9` | price | When it comes to tool-based micro-Saas in North America, the pricing sweet spot typically falls between $9.9 and $49 per month. |
| `$49` per month | price | When it comes to tool-based micro-Saas in North America, the pricing sweet spot typically falls between $9.9 and $49 per month. |
| `1 hour` | duration | For example, those without coding skills can use AI Agents to automate the monitoring of tender announcements As highlighted in, they can reduce the daily manual check time from 1 hour to just 15–50 minutes. |
| `50 minutes` | duration | For example, those without coding skills can use AI Agents to automate the monitoring of tender announcements As highlighted in, they can reduce the daily manual check time from 1 hour to just 15–50 minutes. |
| `78%` | percent | Through screening from 6 sources, they can retain 14 genuine announcements while cutting down noise by 78%. |

## [I built a WeChat Official Account writing Agent that cuts work time by 80% — here’s the workflow filter and tool combo I used](https://spectracodeai.com/articles/i-built-a-wechat-official-account-writing-agent-that-cuts.html)

Published 2026-09-21.

| Figure | Kind | In context |
| --- | --- | --- |
| `11 minutes` | duration | My WeChat Official Account writing Agent now finishes its run in about 11 minutes of machine time. |
| `215 minutes` | duration | The same job used to take me 115 to 215 minutes by hand. |
| `20 minutes` | duration | I still review every piece at the end, which adds 10 to 20 minutes. |
| `90 percent` | percent | Even with that review counted, my working time drops by 80 to 90 percent. |
| `90%` | percent | I built a WeChat Official Account writing Agent that drastically slashes work time by 80-90%. |
| `215 minutes` | duration | Originally, the manual process demanded 115–215 minutes, but now the machine runs for just ~11 minutes, with an additional 10–20 minutes for human final review. |
| `11 minutes` | duration | Originally, the manual process demanded 115–215 minutes, but now the machine runs for just ~11 minutes, with an additional 10–20 minutes for human final review. |
| `20 minutes` | duration | Originally, the manual process demanded 115–215 minutes, but now the machine runs for just ~11 minutes, with an additional 10–20 minutes for human final review. |
| `11 minutes` | duration | The machine runs for about 11 minutes, and human review takes 10–20 minutes, leading to a total time reduction of ~80%–90%. |
| `20 minutes` | duration | The machine runs for about 11 minutes, and human review takes 10–20 minutes, leading to a total time reduction of ~80%–90%. |
| `80%` | percent | The machine runs for about 11 minutes, and human review takes 10–20 minutes, leading to a total time reduction of ~80%–90%. |
| `90%` | percent | The machine runs for about 11 minutes, and human review takes 10–20 minutes, leading to a total time reduction of ~80%–90%. |

## [The Hidden Costs of Over-Prompting in AI Coding: Lessons from Claude Code's Optimization](https://spectracodeai.com/articles/the-hidden-costs-of-over-prompting-in-ai-coding-lessons.html)

Published 2026-09-17.

| Figure | Kind | In context |
| --- | --- | --- |
| `80%` | percent | Claude Code's 80% prompt reduction achieved identical performance metrics, proving that excessive constraints don't improve outcomes. |
| `400-token` | tokens | The 400-token SKILL.md files show that precise parameter definitions outperform extensive examples, proving that "good enough" constraints are more effective. |
| `54%` | percent | Through its internal multi-agent system, Sol achieves 54% higher token efficiency on agentic coding tasks compared to peer models, showing how strategic design choices can transform from a development challenge into a cost-saving advantage. |
| `9 token` | tokens | Open Code Review's 1/9 token efficiency compared to general agents shows that minimal but well-structured prompts can achieve superior results. |
| `80%` | percent | Over-constraining prompts can hinder AI reasoning; for example, Claude Code’s team reduced their system prompt word count by 80% without any performance decline. |

## [63 Billion Tokens in One Month, Spent Writing Google Ads for Amazon Sellers](https://spectracodeai.com/articles/63-billion-tokens-in-one-month-spent-writing-google-ads-for.html)

Published 2026-09-16.

| Figure | Kind | In context |
| --- | --- | --- |
| `55.7 billion tokens` | tokens | July: 55.7 billion tokens, seventh on that month's 30-day leaderboard, almost all of it through CodeX. |
| `30-day` | duration | July: 55.7 billion tokens, seventh on that month's 30-day leaderboard, almost all of it through CodeX. |
| `20 percent` | percent | He writes Google Ads copy for Amazon merchants, and when someone clicks his ad and buys, he collects 5 to 20 percent. |
| `20 percent` | percent | He picks Amazon products, generates the ad copy, runs the ads on Google, and a buyer who clicks through and purchases pays him a commission somewhere between 5 and 20 percent depending on the category. |
| `$10` | price | An AI image generation tool used Google Ads to boost its monthly paying subscribers from approximately 80 to over 500, maintaining a customer acquisition cost of around $10 per paying user. |
| `$215` | price | This strategy proved effective, as the early paying cohort generated a total revenue of $215 each over an eleven-month period. |
| `$10` | price | The $10 leaves your account this week. |
| `$215` | price | The $215 arrives over eleven months, which means the thing you actually need isn't a good ratio, it's enough cash to carry ten months of gap while the ratio resolves. |
| `$62.50` | price | It does about 80,000 visits a month and around ¥5,000 a month in affiliate revenue, an effective RPM of $62.50 — five to ten times what most content sites earn per thousand reads. |
| `1.8%` | percent | A game strategy site called MistriaFans, measured through August 23, had 778 clicks against 42,400 impressions, a 1.8% clickthrough rate and an average position of 8.9. |
| `$1.37` | price | Its ad network recorded 1,082 impressions and $1.37 in revenue over roughly ten days, an average CPM of $1.266. |
| `$1.266` | price | Its ad network recorded 1,082 impressions and $1.37 in revenue over roughly ten days, an average CPM of $1.266. |
| `20-day` | duration | That site is one of ten built inside a 20-day automated run whose first payout was $7.25. |
| `$7.25` | price | That site is one of ten built inside a 20-day automated run whose first payout was $7.25. |
| `80%` | percent | A local proxy called OpenCodex redirects Codex requests to Chinese models such as DeepSeek and Zhipu GLM, which sidesteps the five-hour quota window and reportedly cuts cost by more than 80% — 10 yuan of DeepSeek credit lasting several days, with measured latency in the 100–200ms range and model switching that doesn't break conversation context. |
| `$10` per month | price | For calibration on what that market bears: indie developers report paying $10 to $50 a month for SEO data, a tenth to a quarter of a Semrush seat. |
| `$50` per month | price | For calibration on what that market bears: indie developers report paying $10 to $50 a month for SEO data, a tenth to a quarter of a Semrush seat. |
| `30 week` | duration | The image-tool operator waited for 30 weekly purchases before he'd even let the ad platform change what it optimized for. |

## [Building High-Income Single-Page Tool Sites via SEO](https://spectracodeai.com/articles/building-high-income-single-page-tool-sites-via-seo.html)

Published 2026-09-15.

| Figure | Kind | In context |
| --- | --- | --- |
| `19 years` | duration | It has run for 19 years on zero promotion budget and now brings in $25,000 a month. |
| `$25,000` per month | price | It has run for 19 years on zero promotion budget and now brings in $25,000 a month. |
| `98%` | percent | Google results and people telling each other account for 98% of its visitors. |
| `60 days` | duration | Traffic beyond Google comes from niche subreddits under a 90/10 rule, with 30 to 60 days of plain help before any link goes up. |
| `19 years` | duration | This case conversion tool has been operating for 19 years without any promotion, yet it rakes in a monthly income of $25,000. |
| `$25,000` | price | This case conversion tool has been operating for 19 years without any promotion, yet it rakes in a monthly income of $25,000. |
| `98%` | percent | A staggering 98% of its traffic comes from Google search and word-of-mouth referrals. |
| `$63,000,` | price | Consider Jordan, who noticed his partner spending hours manually sharing items on Poshmark, and by developing a simple 30-line JavaScript automation script to solve this pain point, he created Resellbot, which eventually scaled to a monthly revenue of $63,000, while this progression highlights how identifying such tedious manual tasks can serve as a potent foundation for building highly profitable and scalable software solutions. |
| `90%` | percent | Successful developers often adhere to the 90/10 rule on Reddit, spending 90% of their time providing genuine value and 10% on promotion. |
| `10%` | percent | Successful developers often adhere to the 90/10 rule on Reddit, spending 90% of their time providing genuine value and 10% on promotion. |
| `60 days` | duration | By establishing credibility within niche subreddits over 30 to 60 days, they create an environment where their tool's link is naturally welcomed rather than flagged as spam. |
| `$1 million` | price | For instance, the insight highlights that a $1 million annual revenue target for a solo company can be broken down into a daily goal of $2777. |
| `$2777` | price | For instance, the insight highlights that a $1 million annual revenue target for a solo company can be broken down into a daily goal of $2777. |
| `$150` | price | This could be achieved by selling 18 products at $150 each per day, or through other strategic methods. |
| `80,000 month` | duration | This site achieves 80,000 monthly visits and generates a monthly income of ¥5,000. |
| `2,000,000 month` | duration | For instance, cpstest.org achieved massive scale by targeting the simple 'click speed test' intent, amassing over 2,000,000 monthly visits with an average stay of 2 minutes and 31 seconds per session. |
| `2 minutes` | duration | For instance, cpstest.org achieved massive scale by targeting the simple 'click speed test' intent, amassing over 2,000,000 monthly visits with an average stay of 2 minutes and 31 seconds per session. |
| `31 seconds` | duration | For instance, cpstest.org achieved massive scale by targeting the simple 'click speed test' intent, amassing over 2,000,000 monthly visits with an average stay of 2 minutes and 31 seconds per session. |
| `19 years` | duration | Jason Gillyon’s ConvertCase.net, which provides a simple utility for title and sentence casing, has run for 19 years with zero promotional budget, relying entirely on the 98% of its traffic that flows from organic search and word-of-mouth. |
| `98%` | percent | Jason Gillyon’s ConvertCase.net, which provides a simple utility for title and sentence casing, has run for 19 years with zero promotional budget, relying entirely on the 98% of its traffic that flows from organic search and word-of-mouth. |
| `$16,000` | price | It generates a monthly income of $16,000 and has over 400 paid subscribers. |
| `50%` | percent | His SEO efforts, a major driver contributing around 50% of his traffic, are honed in on SEO-optimized content and strategic marketing; this approach ensures a steady flow of users and a successful monetization model, which is key to his growth strategy, as seen with BlogToPin, Nic Polotnianko's Pinterest automation tool. |

## [Claude Code Can Model a Flange but Not a Freeform Surface: A Six-Step Handoff Checklist for Non-Code Agent Output](https://spectracodeai.com/articles/claude-code-can-model-a-flange-but-not-a-freeform-surface-a.html)

Published 2026-09-15.

| Figure | Kind | In context |
| --- | --- | --- |
| `215 minutes` | duration | In one agent-based writing workflow, manual work dropped from a range of 115–215 minutes down to 11 minutes of machine run time, plus 10–20 minutes of human review. |
| `11 minutes` | duration | In one agent-based writing workflow, manual work dropped from a range of 115–215 minutes down to 11 minutes of machine run time, plus 10–20 minutes of human review. |
| `20 minutes` | duration | In one agent-based writing workflow, manual work dropped from a range of 115–215 minutes down to 11 minutes of machine run time, plus 10–20 minutes of human review. |
| `$1.43` | price | One GPT-5.6 Sol run might cost $1.43, while other models could cost upwards of $9.00 for the same task. |
| `$9.00` | price | One GPT-5.6 Sol run might cost $1.43, while other models could cost upwards of $9.00 for the same task. |
| `$0.028` per million tokens | price | DeepSeek V4 Flash costs $0.028 per million tokens and is fast. |
| `400 tokens` | tokens | For example, Anthropic’s frontend-design (approximately 400 tokens) uses a two-pass method for aesthetic guidance and has been installed over a million times. |

## [How to Turn the Workflows You Won't Document Into Agent Skills](https://spectracodeai.com/articles/how-to-turn-the-workflows-you-won-t-document-into-agent.html)

Published 2026-09-14.

| Figure | Kind | In context |
| --- | --- | --- |
| `215 minutes` | duration | A one-person WeChat publication went from 115–215 minutes of manual work per article to about 11 minutes of machine time plus 10–20 minutes of human input and final review. |
| `11 minutes` | duration | A one-person WeChat publication went from 115–215 minutes of manual work per article to about 11 minutes of machine time plus 10–20 minutes of human input and final review. |
| `20 minutes` | duration | A one-person WeChat publication went from 115–215 minutes of manual work per article to about 11 minutes of machine time plus 10–20 minutes of human input and final review. |
| `70%` | percent | In that WeChat publication, 70% of the solo workflow was repetitive: organizing source material, checking drafts for AI-sounding prose, making covers, converting to HTML layout and publishing. |
| `60%` | percent | The tool has been through 28 iterations, and repetitive work on public recruiting platforms got 60% more efficient. |
| `40%` | percent | About 40% of review tasks still needed manual filling in, which added about 15 minutes of extra work. |
| `15 minutes` | duration | About 40% of review tasks still needed manual filling in, which added about 15 minutes of extra work. |
| `1,000 tokens` | tokens | Its original system prompt and tool descriptions add up to fewer than 1,000 tokens. |
| `5-hour` | duration | In one case, GPT-6 Astra running a small tool directly in Codex used up a 5-hour quota in 2 minutes 41 seconds. |
| `2 minutes 41 seconds` | duration | In one case, GPT-6 Astra running a small tool directly in Codex used up a 5-hour quota in 2 minutes 41 seconds. |
| `70%` | percent | The 70% You Keep Redoing: Turning Undocumented Chores Into Agent Skills |
| `215 Minutes` | duration | From 215 Minutes to About 30: What Reusable Agent Skills Actually Take |

## [The AI Automation Ceiling: Why 60% Efficiency Doesn't Equal 20% Conversion](https://spectracodeai.com/articles/the-ai-automation-ceiling-why-60-efficiency-doesn-t-equal.html)

Published 2026-09-05.

| Figure | Kind | In context |
| --- | --- | --- |
| `60%` | percent | "AI automation can boost efficiency by 60% but fails to deliver 20% conversion improvements". |
| `20%` | percent | "AI automation can boost efficiency by 60% but fails to deliver 20% conversion improvements". |
| `60%` | percent | The recruitment automation tool hit a 60% efficiency gain after 28 rounds of iteration, but I’d argue that figure glosses over the real cost: dynamic page elements like shifting button positions and pop-ups demanded extra layers for state recognition and result verification. |
| `99.96%` | percent | The client service system crushed repetitive work with 99.96% coverage, yet virtual product workflows still bog down when AI can’t replace business judgment or smooth delivery. |
| `60%` | percent | For instance, the recruitment automation tool saw a 60% efficiency boost by precisely defining task boundaries and adding verification steps. |

## [Automating Short Video Marketing with AI: A Low-Cost Growth Strategy for Developers](https://spectracodeai.com/articles/automating-short-video-marketing-with-ai-a-low-cost-growth.html)

Published 2026-08-24.

| Figure | Kind | In context |
| --- | --- | --- |
| `$63,000` per month | price | Jordan earns $63,000 a month with just 30 lines of JavaScript for his Micro-SaaS, Resellbot, which automates Poshmark sharing. |
| `$63,000` per month | price | Jordan's success with Resellbot, a Micro-SaaS that automates Poshmark sharing, is a notable example: he earns $63,000 a month with just 30 lines of JavaScript. |
| `$500` | price | After generating content, they can rent these websites to local businesses for monthly subscriptions, earning $500-$3,000 per website per month. |
| `$3,000` | price | After generating content, they can rent these websites to local businesses for monthly subscriptions, earning $500-$3,000 per website per month. |
| `5 minutes` | duration | They let developers generate competitor price tables in 5 minutes and create selection opportunity reports in 7 minutes. |
| `7 minutes` | duration | They let developers generate competitor price tables in 5 minutes and create selection opportunity reports in 7 minutes. |
| `60 seconds` | duration | Short video marketing stands out as one of the most cost-effective ways to acquire users, especially for products that can be shown in 60 seconds or less, like SaaS tools or software apps. |
| `95%` | percent | These channels are zero-budget, with 95% of users coming from organic content. |
| `60-second` | duration | Case Study: Rapid User Acquisition — A developer used short video channels to promote their product, focusing on showing its key features and benefits within a 60-second timeframe. |
| `60-second` | duration | I once bet on 60-second validation, but now I’m skeptical about whether this approach works for every product. |

## [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](https://spectracodeai.com/articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.html)

Published 2026-08-24.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.81` per million input tokens | price | Line up 40 models by the price on the card and the Chinese ones look like a rout: the median lists at $0.81 per million input tokens against $2.00 for the American ones, a gap of 2.47x. |
| `$2.00` per million input tokens | price | Line up 40 models by the price on the card and the Chinese ones look like a rout: the median lists at $0.81 per million input tokens against $2.00 for the American ones, a gap of 2.47x. |
| `2.47x` | multiple | Line up 40 models by the price on the card and the Chinese ones look like a rout: the median lists at $0.81 per million input tokens against $2.00 for the American ones, a gap of 2.47x. |
| `1.51x` | multiple | Reprice the same 40 at the token mix a coding agent actually produces and the gap falls to 1.51x. |
| `8.04 billion tokens` | tokens | The mix in this table was measured over 8.04 billion tokens of one person's coding agent on 2026-05-16, and published openly: 95.64% cache reads, 4.07% cache misses, 0.29% output. |
| `95.64%` | percent | The mix in this table was measured over 8.04 billion tokens of one person's coding agent on 2026-05-16, and published openly: 95.64% cache reads, 4.07% cache misses, 0.29% output. |
| `4.07%` | percent | The mix in this table was measured over 8.04 billion tokens of one person's coding agent on 2026-05-16, and published openly: 95.64% cache reads, 4.07% cache misses, 0.29% output. |
| `0.29%` | percent | The mix in this table was measured over 8.04 billion tokens of one person's coding agent on 2026-05-16, and published openly: 95.64% cache reads, 4.07% cache misses, 0.29% output. |
| `$25` | price | Output — the scariest sticker, $25 or $50 per million — is under a third of one percent of the volume. |
| `$50` per million | price | Output — the scariest sticker, $25 or $50 per million — is under a third of one percent of the volume. |
| `$0.2015` | price | Reprice at that mix and the medians land at $0.2015 against $0.3046. |
| `$0.3046` | price | Reprice at that mix and the medians land at $0.2015 against $0.3046. |
| `1.51x` | multiple | A gap of 1.51x. |
| `10%` | percent | Anthropic, Google and OpenAI each charge 10% of input for a cache read — flat, every model, and stable across sellers too. |
| `10.00%` | percent | Claude Sonnet 5 is resold through nine storefronts including AWS Bedrock, Azure and Google, and all nine bill a cache read at exactly 10.00% of their own input price. |
| `10.00%` | percent | Now the other side. z-ai's GLM-5.1 is served by seventeen hosts, cache read ratios running 10.00% to 50.42%. |
| `50.42%` | percent | Now the other side. z-ai's GLM-5.1 is served by seventeen hosts, cache read ratios running 10.00% to 50.42%. |
| `10.00%` | percent | Kimi K2.6 has nineteen, 10.00% to 50.00%. |
| `50.00%` | percent | Kimi K2.6 has nineteen, 10.00% to 50.00%. |
| `3.33%` | percent | DeepSeek V4 Pro has seventeen, 3.33% to 20.00%. |
| `20.00%` | percent | DeepSeek V4 Pro has seventeen, 3.33% to 20.00%. |
| `20%` | percent | So "z-ai charges 20%" is a sentence that cannot be true, because z-ai is not the one charging. |
| `3.33%` | percent | DeepSeek publishes 0.022 per million for a cache hit against 0.66 cache miss — a ratio of 3.33%. |
| `8.33%` | percent | The row in my table said 8.33%, because the host my table recorded was StreamLake, not DeepSeek. |
| `$0.0429` | price | Cheapest: GMICloud at $0.0429. |
| `$0.3923` | price | Dearest: Venice at $0.3923. |
| `9.1x` | multiple | That is 9.1x, for byte-identical weights. |
| `$0.5262` | price | On input StreamLake wins by a third of one percent — $0.5262 against GMICloud's $0.5280. |
| `$0.5280` | price | On input StreamLake wins by a third of one percent — $0.5262 against GMICloud's $0.5280. |
| `54.7%` | percent | On the bill you actually get, StreamLake costs 54.7% more, because its cache read is 8.33% where GMICloud's is 3.33%. |
| `8.33%` | percent | On the bill you actually get, StreamLake costs 54.7% more, because its cache read is 8.33% where GMICloud's is 3.33%. |
| `3.33%` | percent | On the bill you actually get, StreamLake costs 54.7% more, because its cache read is 8.33% where GMICloud's is 3.33%. |
| `45.2%` | percent | GLM-5.1 does the same: sort by input and you take GMICloud, and pay 45.2% over Chutes. |
| `$1.475` per million | price | Qwen3.7 Max lists at $1.475 per million input. |
| `$2.00` | price | Claude Sonnet 5 lists at $2.00. |
| `26%` | percent | On the pricing page Qwen is 26% cheaper and the decision looks made. |
| `$355.00` | price | Run the billion tokens through: Qwen3.7 Max bills $355.00, Claude Sonnet 5 bills $301.68. |
| `$301.68` | price | Run the billion tokens through: Qwen3.7 Max bills $355.00, Claude Sonnet 5 bills $301.68. |
| `18%` | percent | The cheaper-looking model costs 18% more. |
| `20%` | percent | Qwen's cache read is 20% of its input where Anthropic's is 10%, and at 96% cache reads that ratio is the invoice. |
| `10%` | percent | Qwen's cache read is 20% of its input where Anthropic's is 10%, and at 96% cache reads that ratio is the invoice. |
| `96%` | percent | Qwen's cache read is 20% of its input where Anthropic's is 10%, and at 96% cache reads that ratio is the invoice. |
| `10.00%` | percent | Claude Sonnet 5 has nine, and all nine bill 10.00%. |
| `20%` | percent | So this is Alibaba's own policy against Anthropic's own policy, 20% against 10%, with no reseller standing in between adding a markup I would have mistaken for a vendor decision. |
| `10%` | percent | So this is Alibaba's own policy against Anthropic's own policy, 20% against 10%, with no reseller standing in between adding a markup I would have mistaken for a vendor decision. |
| `$3,000` | price | While we are here: budgeting a billion tokens at Kimi K3's list input predicts $3,000. |
| `$452.52` | price | The real figure is $452.52, an overestimate of 6.6x. |
| `6.6x` | multiple | The real figure is $452.52, an overestimate of 6.6x. |
| `$50` per million | price | A model at $50 per million output looks four times worse than one at $12.50. |
| `$12.50` | price | A model at $50 per million output looks four times worse than one at $12.50. |
| `0.29%` | percent | At 0.29% of volume that gap contributes almost nothing, while a cache read at 10% against 20% moves the same bill by a third. |
| `10%` | percent | At 0.29% of volume that gap contributes almost nothing, while a cache read at 10% against 20% moves the same bill by a third. |
| `20%` | percent | At 0.29% of volume that gap contributes almost nothing, while a cache read at 10% against 20% moves the same bill by a third. |
| `$0.0566` | price | Gemini 3.7 Flash is the cheapest of the 40 at $0.0566 effective, and DeepSeek V4 Pro sits right next to it — a fact that turned out to be the loose thread in this whole piece. |
| `$0.0664` | price | The $0.0664 figure is StreamLake's to four decimals, and the day before it belonged to someone else. |
| `$0.0429` | price | At GMICloud it is $0.0429, comfortably the cheapest of the forty; at Venice it is $0.3923, mid-table. |
| `$0.3923` | price | At GMICloud it is $0.0429, comfortably the cheapest of the forty; at Venice it is $0.3923, mid-table. |
| `$0.4525` | price | Kimi K3 prices at $0.4525 effective. |
| `1.58x` | multiple | Across the 18 batch rows the list gap is 1.58x and the effective gap is 0.98x, meaning the Chinese rows come out marginally more expensive. |
| `0.98x` | multiple | Across the 18 batch rows the list gap is 1.58x and the effective gap is 0.98x, meaning the Chinese rows come out marginally more expensive. |
| `200,000 tokens` | tokens | Twelve models also carry a second, higher price band past a context threshold, mostly at 200,000 tokens and 272,000 for GPT-5.4. |
| `300,000-token` | tokens | An agent routinely running a 300,000-token context is paying a different table than this one. |
| `80%` | percent | Push it down toward 80%, which short sessions and cold starts and a pile of new files will do, and the vendors with cheap cache reads lose their edge; the comparison drifts back toward the card price, and back toward the Chinese side. |
| `98%` | percent | Push it past 98%, which long runs on a stable repo will do, and the flat-ten vendors stretch further ahead. |

## [Never Use a Model Where Code Can Decide](https://spectracodeai.com/articles/never-use-a-model-where-code-can-decide.html)

Published 2026-08-23.

| Figure | Kind | In context |
| --- | --- | --- |
| `30%` | percent | Agency Agents goes wider still, with 232 structured expert persona files, each carrying an identity, a workflow, delivery criteria and success metrics, compatible with 14 mainstream tools, and claiming an output-quality improvement of over 30%. |
| `30%` | percent | I do not believe the 30%. |
| `1,000 tokens` | tokens | One counterweight runs against all of this, and it comes from a coding agent built on an open base called Pi with only four tools, namely read, write, edit and bash, whose initial system prompt and tool descriptions together came to under 1,000 tokens. |

## [The $22K-a-Month AI Tool That Never Bought a Single Ad](https://spectracodeai.com/articles/the-22k-a-month-ai-tool-that-never-bought-a-single-ad.html)

Published 2026-08-23.

| Figure | Kind | In context |
| --- | --- | --- |
| `$22,000` per month | price | StoryShort hit $22,000 a month in its first three months. |
| `$500,000` | price | Cumulative revenue was close to $500,000 by the time the product went up for sale. |
| `$63,000` per month | price | That script became Resellbot, which runs at $63,000 a month. |
| `95%` | percent | Across four independent cases, roughly 95% of users arrived through content rather than paid placement, and the operators who sustained it did so on a fixed publishing cadence with a repeatable hook rather than on inspiration. |
| `$83,333` per month | price | A million dollars a year is $83,333 a month, or $2,777 a day. |
| `$2,777` per day | price | A million dollars a year is $83,333 a month, or $2,777 a day. |
| `$150` | price | On a $150 product that is 18 sales a day, and at a 2.5% landing-page conversion rate, 18 sales needs 720 visitors a day. |
| `2.5%` | percent | On a $150 product that is 18 sales a day, and at a 2.5% landing-page conversion rate, 18 sales needs 720 visitors a day. |
| `$22,000` per month | price | The organic channel that produced $22,000 a month is running at roughly half the traffic a million-dollar year would need, and it took three months to get there. |
| `$1.2 million` | price | StoryShort was listed at $1.2 million, about 4.4 times annual revenue, at a point when its most recent thirty days were running 11% below the thirty before them. |
| `11%` | percent | StoryShort was listed at $1.2 million, about 4.4 times annual revenue, at a point when its most recent thirty days were running 11% below the thirty before them. |

## [Stop Using AI as a Chatbot: How to Build an Indie Workstation with Skills and Automation](https://spectracodeai.com/articles/stop-using-ai-as-a-chatbot-how-to-build-an-indie.html)

Published 2026-08-23.

| Figure | Kind | In context |
| --- | --- | --- |
| `$24,000` | price | One watched competitor prices, one produced ad creative, one answered customer mail, and together they pulled 170,000 yuan a month out of them, somewhere near $24,000. |
| `90%` | percent | I would not defend the 90% too hard — nobody audited it, and it reads like a number someone rounded up on stage. |
| `30%` | percent | The Agency Agents project keeps 232 structured expert persona files, each one pinning down an identity, a workflow, a delivery standard and a definition of success; the project claims over 30% better output across the 14 AI tools it supports. |
| `30%` | percent | I have no idea how they measured that 30%, and I suspect nobody outside the project does either. |
| `1000 tokens` | tokens | Under 1000 tokens of system prompt is not a ceiling, though — it is a starting position, and a deliberate one. |
| `90 minutes` | duration | The results people report from this are unglamorous and large: a security team that froze its vulnerability-scanning routine into a package watched its bug bounty income triple, and a daily-report routine standardised the same way dropped from 90 minutes to 8. |
| `5 minutes` | duration | WorkBuddy and BrowserAct put numbers on the same shift for e-commerce sellers: a competitor pricing table in 5 minutes, a product opportunity report in 7. |

## [How to Turn Your Obsidian Vault Into an Autonomous AI Research Agent](https://spectracodeai.com/articles/how-to-turn-your-obsidian-vault-into-an-autonomous-ai.html)

Published 2026-08-23.

| Figure | Kind | In context |
| --- | --- | --- |
| `20%` | percent | Automation of this shape has cut task delivery down to 20% of the manual effort in workflows like WorkBuddy. |
| `5 minutes` | duration | Pair WorkBuddy with BrowserAct and a complex pricing table takes 5 minutes, a product opportunity report 7. |

## [The Hidden Costs of AI Coding Tools: What English Developers Don't Know](https://spectracodeai.com/articles/the-hidden-costs-of-ai-coding-tools-what-english-developers.html)

Published 2026-08-23.

| Figure | Kind | In context |
| --- | --- | --- |
| `10,000 token` | tokens | One project crashed when it hit an undocumented 10,000 token limit in one coding session. |
| `20%` | percent | Developers should build buffer time into their workflows when using Chinese AI coding tools, which is illustrated by the fact that one developer added 20% extra time to their coding sessions when using these tools because of the higher frequency of stability issues. |
| `30%` | percent | Those who have already made the switch to Chinese tools have seen productivity increases of up to 30%. |

## [Stop Doing Manual DevOps: How I Use /loop and /hook to Automate My Daily Indie Hacker Tasks](https://spectracodeai.com/articles/stop-doing-manual-devops-how-i-use-loop-and-hook-to.html)

Published 2026-08-22.

| Figure | Kind | In context |
| --- | --- | --- |
| `1000 tokens` | tokens | Its initial system prompt and tool description total under 1000 tokens. |
| `1000-token` | tokens | Still, I'd say the Pi base framework's 1000-token limit seems overstated. |

## [Why Vanity Metrics Kill AI Startups: 700 Customers and 60,000 RMB From One Niche Account](https://spectracodeai.com/articles/why-vanity-metrics-kill-ai-startups-700-customers-and-60.html)

Published 2026-08-22.

| Figure | Kind | In context |
| --- | --- | --- |
| `$1,000,000` | price | Breaking a $1,000,000 annual revenue goal into a daily intake of $2,777 — eighteen standardized units at $150 a day — is the same discipline applied with a bigger numerator, and it works for the same reason: it converts an ambition into a countable daily event. |
| `$2,777` | price | Breaking a $1,000,000 annual revenue goal into a daily intake of $2,777 — eighteen standardized units at $150 a day — is the same discipline applied with a bigger numerator, and it works for the same reason: it converts an ambition into a countable daily event. |
| `$150` per day | price | Breaking a $1,000,000 annual revenue goal into a daily intake of $2,777 — eighteen standardized units at $150 a day — is the same discipline applied with a bigger numerator, and it works for the same reason: it converts an ambition into a countable daily event. |
| `9.1%` | percent | An automated intake system handled 287 users, and 158 of them actually made it into the group — the entry rate went from 9.1% to 55.1%, and the median time from adding a contact to landing in the group dropped from 164.84 minutes to 13.88 minutes. |
| `55.1%` | percent | An automated intake system handled 287 users, and 158 of them actually made it into the group — the entry rate went from 9.1% to 55.1%, and the median time from adding a contact to landing in the group dropped from 164.84 minutes to 13.88 minutes. |
| `164.84 minutes` | duration | An automated intake system handled 287 users, and 158 of them actually made it into the group — the entry rate went from 9.1% to 55.1%, and the median time from adding a contact to landing in the group dropped from 164.84 minutes to 13.88 minutes. |
| `13.88 minutes` | duration | An automated intake system handled 287 users, and 158 of them actually made it into the group — the entry rate went from 9.1% to 55.1%, and the median time from adding a contact to landing in the group dropped from 164.84 minutes to 13.88 minutes. |
| `83.1%` | percent | Unmanaged groups held 83.1% of the total group inventory and contributed 2.3% of new incoming traffic; the managed ones recorded 170 new entries against 4 from everything else combined. |
| `2.3%` | percent | Unmanaged groups held 83.1% of the total group inventory and contributed 2.3% of new incoming traffic; the managed ones recorded 170 new entries against 4 from everything else combined. |
| `3 months` | duration | Running a closed loop across a content platform, visual assets, and a private community, a vertical sub-account booked over 700 customer conversions and 60,000 RMB in gross merchandise volume within 3 months. |
| `3 hours` | duration | A modular production pipeline built on Feishu, Obsidian and scripted automation cut document management from hours to minutes, and a single trigger word now generates the draft, the illustrated body and the promotional copy in one pass, replacing the 2 to 3 hours of daily manual compilation that used to sit in front of every publish. |
| `3 months` | duration | Small and verified beats big and vague, and the comparison case makes the point better than I can: StoryShort, an AI short-video tool, matched in 3 months the cumulative revenue that the B2B tool useArtemis took 2 years to accumulate — around $22,000 in monthly Stripe-verified revenue against nearly $500,000 cumulative. |
| `2 years` | duration | Small and verified beats big and vague, and the comparison case makes the point better than I can: StoryShort, an AI short-video tool, matched in 3 months the cumulative revenue that the B2B tool useArtemis took 2 years to accumulate — around $22,000 in monthly Stripe-verified revenue against nearly $500,000 cumulative. |
| `$22,000` | price | Small and verified beats big and vague, and the comparison case makes the point better than I can: StoryShort, an AI short-video tool, matched in 3 months the cumulative revenue that the B2B tool useArtemis took 2 years to accumulate — around $22,000 in monthly Stripe-verified revenue against nearly $500,000 cumulative. |
| `$500,000` | price | Small and verified beats big and vague, and the comparison case makes the point better than I can: StoryShort, an AI short-video tool, matched in 3 months the cumulative revenue that the B2B tool useArtemis took 2 years to accumulate — around $22,000 in monthly Stripe-verified revenue against nearly $500,000 cumulative. |

## [Claude Code and Codex for Office Automation](https://spectracodeai.com/articles/claude-code-and-codex-for-office-automation.html)

Published 2026-08-22.

| Figure | Kind | In context |
| --- | --- | --- |
| `80%` | percent | For instance, Claude Code's efficient programming capabilities, achieved by removing 80% of system prompts, which show these tools' potential, allow independent developers to automate document processing, data analysis, and other tasks, thus benefiting businesses by improving efficiency. |

## [Best Practices for AI Agent Skill Management](https://spectracodeai.com/articles/best-practices-for-ai-agent-skill-management.html)

Published 2026-08-21.

| Figure | Kind | In context |
| --- | --- | --- |
| `90%` | percent | 90% of developers still rely on manual prompt writing, while top performers use Skill Package to automate 80% of repetitive tasks, saving hours weekly. |
| `80%` | percent | 90% of developers still rely on manual prompt writing, while top performers use Skill Package to automate 80% of repetitive tasks, saving hours weekly. |
| `90 minutes` | duration | A developer reduced daily report creation from 90 minutes to 8 minutes by using Skill-MCP to automate data aggregation and formatting. |
| `8 minutes` | duration | A developer reduced daily report creation from 90 minutes to 8 minutes by using Skill-MCP to automate data aggregation and formatting. |
| `5 minutes` | duration | Tools like WorkBuddy + BrowserAct can expedite competitor analysis by extracting data to generate price tables in just 5 minutes and opportunity reports in 7 minutes. |
| `7 minutes` | duration | Tools like WorkBuddy + BrowserAct can expedite competitor analysis by extracting data to generate price tables in just 5 minutes and opportunity reports in 7 minutes. |
| `90 minutes` | duration | For example, developers using Skill-MCP reduced daily report generation time from 90 minutes to 8 minutes. |
| `8 minutes` | duration | For example, developers using Skill-MCP reduced daily report generation time from 90 minutes to 8 minutes. |
| `17-day` | duration | Transitioning from personal to enterprise account involves a 17-day process that includes subject migration, category completion, and dual-end true device payment verification, while the critical sequence—subject conversion, category supplementation, payment channel integration, and device verification—each step requiring specific audit procedures and material preparation, necessitates careful coordination to ensure compliance and operational continuity during the transition period, and For iOS platforms, separate verification is necessary due to distinct payment channels. |
| `90%` | percent | 90% of beginners fixate on tools (e.g., Pi's 4 default tools: read/write/edit/bash) instead of defining clear task boundaries. |
| `3x` | multiple | Example: A security team's bug bounty process improved 3x by adding context to Skill package, not just using new tools. |

## [Debunking the Myth of Overnight Success in Micro-SaaS](https://spectracodeai.com/articles/debunking-the-myth-of-overnight-success-in-micro-saas.html)

Published 2026-08-21.

| Figure | Kind | In context |
| --- | --- | --- |
| `$400` per month | price | A six-hour Chrome extension pays $400 a month. |
| `10%` | percent | Roughly 10% of them pay $3 a month for the premium tier. |
| `$3` per month | price | Roughly 10% of them pay $3 a month for the premium tier. |
| `$3` | price | The $3 tier adds multi-word replacement, regex matching, and per-site rules. |
| `$29` | price | Before writing a contract-comparison tool, one builder handled three to ten comparisons by hand at $29 a document, and only turned the routine into software once the same people kept coming back and paying for it. |
| `$9.90` | price | The sweet spot for a tool-shaped micro-SaaS in North America sits somewhere between $9.90 and $49 a month, but that range is a result rather than an opening decision. |
| `$49` per month | price | The sweet spot for a tool-shaped micro-SaaS in North America sits somewhere between $9.90 and $49 a month, but that range is a result rather than an opening decision. |
| `$19` | price | You do not set $19 and wait for buyers. |
| `$19` | price | You find buyers, and $19 turns out to be what they will pay. |
| `48 hours` | duration | Someone posted screenshots of the steps for setting up an AI tool on a personal account, watched the comments fill up with people who wanted the same setup and could not follow the official instructions, priced a walkthrough at 9.9 RMB to see whether the interest survived contact with a payment screen, and took two orders inside 48 hours. |
| `$44,000` | price | Then it sold a subscription around quitting, and reached $44,000 in monthly revenue without ever being a general health app. |
| `$125K` | price | It embedded a boring feature, the survey, into the one moment when an e-commerce buyer is honest, and got to $125K MRR. |
| `$55k` | price | James Dunn paired GPS trackers with a team that physically goes out and recovers stolen bikes, which is precisely the unpleasant part nobody wants to copy, and the thing runs at $55k MRR. |
| `$500` per month | price | Generating local SEO content at volume gets a small site ranking sooner, and sites like that rent to local businesses for $500 to $3,000 a month each. |
| `$3,000` per month | price | Generating local SEO content at volume gets a small site ranking sooner, and sites like that rent to local businesses for $500 to $3,000 a month each. |
| `$3` | price | Those six hours sat on top of a decision to keep every rule client-side, which is what made a $3 subscription at a 10% conversion rate profitable instead of merely busy. |
| `10%` | percent | Those six hours sat on top of a decision to keep every rule client-side, which is what made a $3 subscription at a 10% conversion rate profitable instead of merely busy. |
| `$400` | price | Zero servers meant all $400 stayed. |

## [The Two Best AI Code Reviewers Score the Same. One Costs $1.43 a Run, the Other $9.05.](https://spectracodeai.com/articles/the-two-best-ai-code-reviewers-score-the-same-one-costs-1.html)

Published 2026-08-21.

| Figure | Kind | In context |
| --- | --- | --- |
| `43.1%` | percent | On ReactBench, GPT 5.6 Sol and Fable 5 posted Pass@1 scores of 43.1% and 41.2%. |
| `41.2%` | percent | On ReactBench, GPT 5.6 Sol and Fable 5 posted Pass@1 scores of 43.1% and 41.2%. |
| `$1.43` | price | A single run costs about $1.43 on the first and $9.05 on the second. |
| `$9.05` | price | A single run costs about $1.43 on the first and $9.05 on the second. |
| `43.1%` | percent | Any workflow you build on top of that has to assume a human reads the output, because a tool at 43.1% is a filter, not an approver. |
| `43.1%` | percent | A 43.1% filter is useful in front of a reviewer and useless in place of one. |
| `$1.43` | price | $1.43 against $9.05, per run, on the same benchmark. |
| `$9.05` | price | $1.43 against $9.05, per run, on the same benchmark. |
| `43%` | percent | It compounds in the direction people least expect, too — the cheaper model is the one you can afford to run twice on the same diff, and running a 43% filter twice catches more than running it once. |
| `54%` | percent | Sol operates in an ultra-mode with internal multi-agents, which improves task completion accuracy and token efficiency; in agentic coding tasks it is 54% more token-efficient than comparable models. |
| `$1.43` | price | The $1.43 and the $9.05 are both frontier models doing a job they were not specifically built for. |
| `$9.05` | price | The $1.43 and the $9.05 are both frontier models doing a job they were not specifically built for. |
| `43.1%` | percent | Those are the two things a 43.1% score is telling you the model cannot do. |
| `9 token` | tokens | Run a specialised reviewer rather than a general agent where one exists for your stack — the 1/9 token figure is the largest single number in this whole comparison, and it is the one people skip. |
| `43.1%` | percent | At 43.1%, that is what it is. |

## [Stop Reading SimilarWeb Like a Traffic Dashboard — Read It Like a Feasibility Test](https://spectracodeai.com/articles/stop-reading-similarweb-like-a-traffic-dashboard-read-it.html)

Published 2026-08-20.

| Figure | Kind | In context |
| --- | --- | --- |
| `$30` per day | price | With a budget as low as $30 per day, developers have reached an effective lead cost of $3 to $4. |
| `$3` | price | With a budget as low as $30 per day, developers have reached an effective lead cost of $3 to $4. |
| `$4` | price | With a budget as low as $30 per day, developers have reached an effective lead cost of $3 to $4. |
| `5 minutes` | duration | WorkBuddy combined with BrowserAct can produce a competitive price table in 5 minutes and an opportunity report in 7, which is roughly the difference between checking a hypothesis during a coffee break and scheduling an afternoon for it. |
| `5-minute` | duration | I remain a little skeptical of how well those reports hold up on messy niches, but for a first pass on pricing structure the speed is hard to argue with, and a 5-minute price table you can throw away costs you nothing when the niche turns out to be wrong. |

## [How Indie Developers Are Building AI-Powered "Digital Landlords" and Renting Them Out for Monthly Cash Flow](https://spectracodeai.com/articles/how-indie-developers-are-building-ai-powered-digital.html)

Published 2026-08-20.

| Figure | Kind | In context |
| --- | --- | --- |
| `$500` | price | Independent developers are using AI to mass-produce local SEO content and build vertical service sites, packaging them into "digital properties" and renting them to local businesses for monthly rent between $500 and $3,000. |
| `$3,000` | price | Independent developers are using AI to mass-produce local SEO content and build vertical service sites, packaging them into "digital properties" and renting them to local businesses for monthly rent between $500 and $3,000. |
| `$1,000,000` | price | Divide $1,000,000 by 12 months and you get $83,333 a month, which breaks down to $2,777 a day. |
| `12 months` | duration | Divide $1,000,000 by 12 months and you get $83,333 a month, which breaks down to $2,777 a day. |
| `$83,333` per month | price | Divide $1,000,000 by 12 months and you get $83,333 a month, which breaks down to $2,777 a day. |
| `$2,777` per day | price | Divide $1,000,000 by 12 months and you get $83,333 a month, which breaks down to $2,777 a day. |
| `$150` | price | You can reach that daily number by selling 18 copies of a $150 product, or by scaling higher-ticket services across a handful of properties. |
| `2.5%` | percent | At a standard 2.5% landing page conversion rate, you need roughly 720 unique visitors every single day just to move those 18 orders at $150 each. |
| `$150` | price | At a standard 2.5% landing page conversion rate, you need roughly 720 unique visitors every single day just to move those 18 orders at $150 each. |
| `$10,000` | price | Convincing a single commercial roofing contractor that your site can send $10,000 worth of monthly leads for a $1,000 monthly rental fee is an infinitely cleaner conversation. |
| `$1,000` per month | price | Convincing a single commercial roofing contractor that your site can send $10,000 worth of monthly leads for a $1,000 monthly rental fee is an infinitely cleaner conversation. |
| `2.5%` | percent | Instead of chasing a 2.5% consumer conversion rate across unpredictable social channels, you sell a single $1,000 to $5,000 service package directly to one business owner — no massive ad campaigns, no hundreds of low-tier support tickets. |
| `$1,000` | price | Instead of chasing a 2.5% consumer conversion rate across unpredictable social channels, you sell a single $1,000 to $5,000 service package directly to one business owner — no massive ad campaigns, no hundreds of low-tier support tickets. |
| `$5,000` | price | Instead of chasing a 2.5% consumer conversion rate across unpredictable social channels, you sell a single $1,000 to $5,000 service package directly to one business owner — no massive ad campaigns, no hundreds of low-tier support tickets. |

## [Why Stripping 80% of System Prompts Actually Improved Claude Code's Performance](https://spectracodeai.com/articles/why-stripping-80-of-system-prompts-actually-improved-claude.html)

Published 2026-08-20.

| Figure | Kind | In context |
| --- | --- | --- |
| `80%` | percent | When the Claude Code team decided to slash 80% of their system prompts, most developers expected the model to lose its edge in complex engineering tasks. |
| `80%` | percent | Stripping away that redundant 80% removes the cognitive drag holding the model back, freeing native reasoning capacity and cutting the token burn. |

## [Stop Chatting With AI: How I Use /loop and /hook to Automate My Indie Dev Workflow](https://spectracodeai.com/articles/stop-chatting-with-ai-how-i-use-loop-and-hook-to-automate.html)

Published 2026-08-19.

| Figure | Kind | In context |
| --- | --- | --- |
| `40-second` | duration | When an independent developer uses Agency Agents to set up a 40-second response cycle for e-commerce listings, they are building a feedback loop that reads market conditions and adjusts, which is what separates a timed automation from a script on a timer. |
| `40-second` | duration | The 40-second number I cannot check. |

## [Boosting AI Bot Conversion: A Deep Dive into Funnel Data](https://spectracodeai.com/articles/boosting-ai-bot-conversion-a-deep-dive-into-funnel-data.html)

Published 2026-08-19.

| Figure | Kind | In context |
| --- | --- | --- |
| `9.1%` | percent | One reported case moved entry-group conversion from 9.1% to 55.1% by rebuilding an automated onboarding flow around what the funnel data actually showed, rather than around what the team assumed users were doing. |
| `55.1%` | percent | One reported case moved entry-group conversion from 9.1% to 55.1% by rebuilding an automated onboarding flow around what the funnel data actually showed, rather than around what the team assumed users were doing. |
| `83.1%` | percent | Analyzing user behavior at each stage revealed the critical drop-off points, and the number that reframed the problem was this one: 83.1% of unmanaged groups contributed only 2.3% of new group entries. |
| `2.3%` | percent | Analyzing user behavior at each stage revealed the critical drop-off points, and the number that reframed the problem was this one: 83.1% of unmanaged groups contributed only 2.3% of new group entries. |
| `2.3%` | percent | The 2.3% is the weakest number in the set, and I'd treat it as directional rather than precise. |
| `48 hours` | duration | Setting the course price at 9.9 yuan tested one specific proposition, that people would pay for a simpler installation path, and produced 2 sales within 48 hours, for total revenue of 19.8 yuan. |
| `55.1%` | percent | The reported enterprise case reached 55.1% from 9.1% through exactly that loop: analyze the behaviour, change one stage, measure again. |
| `9.1%` | percent | The reported enterprise case reached 55.1% from 9.1% through exactly that loop: analyze the behaviour, change one stage, measure again. |

## [1.6 Billion Free Tokens Is a Compression Ratio, Not a Strategy](https://spectracodeai.com/articles/1-6-billion-free-tokens-is-a-compression-ratio-not-a.html)

Published 2026-08-19.

| Figure | Kind | In context |
| --- | --- | --- |
| `10,000 tokens` | tokens | OmniRoute aggregates 237 providers and advertises roughly 1.6 billion free tokens a month, and that figure is arithmetic rather than a promotion, because the RTK+Caveman layer compresses 10,000 tokens down to 1,080, and a free quota multiplied by about 10 is exactly what a ratio like that buys you. |
| `54%` | percent | Sol is the heavy one, with a claimed 54% better token efficiency than models at the same level and an Ultra mode that runs 4 sub-agents in parallel. |
| `95%` | percent | Luna answers fastest, hits 95% accuracy on basic question answering, and costs the least per batch. |
| `$1.43` per run | price | One front-end benchmark put GPT-5.6 Sol at $1.43 per run against $9.05 for Fable 5. |
| `$9.05` per run | price | One front-end benchmark put GPT-5.6 Sol at $1.43 per run against $9.05 for Fable 5. |
| `6x` | multiple | A 6x spread on a single evaluation is the kind of gap that should decide your default long before a free quota does. |
| `2 hours 41 minutes 35 seconds` | duration | Sol's Ultra mode took 2 hours 41 minutes 35 seconds to build one detailed 3D scene, running its sub-agents in parallel the whole time, and a run of that length is not something a fallback can politely interrupt halfway through. |
| `24 hours` | duration | Sales staff using ChatGPT Work reportedly turned a CRM export into a technical proposal in 24 hours, work that had previously taken weeks, with something on the order of 70% of the time removed. |
| `70%` | percent | Sales staff using ChatGPT Work reportedly turned a CRM export into a technical proposal in 24 hours, work that had previously taken weeks, with something on the order of 70% of the time removed. |
| `20%` | percent | One projection has non-coding users going from 20% of that product's base to 60% within 12 months. |
| `60%` | percent | One projection has non-coding users going from 20% of that product's base to 60% within 12 months. |
| `12 months` | duration | One projection has non-coding users going from 20% of that product's base to 60% within 12 months. |
| `$1` per million tokens | price | Top-tier Chinese models such as GLM5.2 and DeepSeek V4 Pro sit near $1 per million tokens at inference gross margins of 10% to 20%. |
| `10%` | percent | Top-tier Chinese models such as GLM5.2 and DeepSeek V4 Pro sit near $1 per million tokens at inference gross margins of 10% to 20%. |
| `20%` | percent | Top-tier Chinese models such as GLM5.2 and DeepSeek V4 Pro sit near $1 per million tokens at inference gross margins of 10% to 20%. |
| `$0.06` per million | price | At the low end, MiniMax M3 runs $0.06 to $0.2 per million and draws 60% to 70% of its revenue from outside its home market. |
| `$0.2` per million | price | At the low end, MiniMax M3 runs $0.06 to $0.2 per million and draws 60% to 70% of its revenue from outside its home market. |
| `60%` | percent | At the low end, MiniMax M3 runs $0.06 to $0.2 per million and draws 60% to 70% of its revenue from outside its home market. |
| `70%` | percent | At the low end, MiniMax M3 runs $0.06 to $0.2 per million and draws 60% to 70% of its revenue from outside its home market. |
| `$0.06` per million | price | A spread from $0.06 to $1 per million is more than 16x, and peak pricing adds another factor of 2 on top, which means the decision of which tier to route to on a Tuesday afternoon moves your bill further than any free quota can. |
| `$1` per million | price | A spread from $0.06 to $1 per million is more than 16x, and peak pricing adds another factor of 2 on top, which means the decision of which tier to route to on a Tuesday afternoon moves your bill further than any free quota can. |
| `16x` | multiple | A spread from $0.06 to $1 per million is more than 16x, and peak pricing adds another factor of 2 on top, which means the decision of which tier to route to on a Tuesday afternoon moves your bill further than any free quota can. |
| `$1.25` per million | price | Meta priced Muse Spark 1.1 at $1.25 per million input and $4.25 per million output, roughly 75% and 83% below Anthropic's Opus, and the tradeoff is visible in the benchmarks, since it leads on MCP Atlas and JobBench while trailing on SWE-Bench Pro and DeepSWE 1.1. |
| `$4.25` per million | price | Meta priced Muse Spark 1.1 at $1.25 per million input and $4.25 per million output, roughly 75% and 83% below Anthropic's Opus, and the tradeoff is visible in the benchmarks, since it leads on MCP Atlas and JobBench while trailing on SWE-Bench Pro and DeepSWE 1.1. |
| `75%` | percent | Meta priced Muse Spark 1.1 at $1.25 per million input and $4.25 per million output, roughly 75% and 83% below Anthropic's Opus, and the tradeoff is visible in the benchmarks, since it leads on MCP Atlas and JobBench while trailing on SWE-Bench Pro and DeepSWE 1.1. |
| `83%` | percent | Meta priced Muse Spark 1.1 at $1.25 per million input and $4.25 per million output, roughly 75% and 83% below Anthropic's Opus, and the tradeoff is visible in the benchmarks, since it leads on MCP Atlas and JobBench while trailing on SWE-Bench Pro and DeepSWE 1.1. |
| `9x` | multiple | Nothing in a routing layer gets you a 9x reduction. |

## [From AI Demo to Product: Loop Engineering for Indie Devs](https://spectracodeai.com/articles/from-ai-demo-to-product-loop-engineering-for-indie-devs.html)

Published 2026-08-18.

| Figure | Kind | In context |
| --- | --- | --- |
| `5 minutes` | duration | WorkBuddy + BrowserAct combination delivers competitor price lists in 5 minutes and product opportunity reports in 7 minutes. |
| `7 minutes` | duration | WorkBuddy + BrowserAct combination delivers competitor price lists in 5 minutes and product opportunity reports in 7 minutes. |
| `40 seconds` | duration | By using an AI agent to automate responses, negotiation, and price adjustment, the average response time can be reduced to within 40 seconds. |
| `7 days` | duration | API keys rotate every 7 days via /hook-triggered management. |
| `30 Days` | duration | 30 Days: Task Identification — Use SimilarWeb to validate demand for automation, then identify 3 to 5 repeatable tasks such as blog drafts or data scraping. |

## [The 5 AI Features That Separated 27 Profitable Solopreneurs From the Rest](https://spectracodeai.com/articles/the-5-ai-features-that-separated-27-profitable-solopreneurs.html)

Published 2026-08-18.

| Figure | Kind | In context |
| --- | --- | --- |
| `2 hours` | duration | An administrative staff member cut sales data reporting from 2 hours to 5 minutes with an automated daily data pull. |
| `5 minutes` | duration | An administrative staff member cut sales data reporting from 2 hours to 5 minutes with an automated daily data pull. |
| `2 hours` | duration | 2 hours down to 5 minutes is the headline, and it is not the interesting part. |
| `5 minutes` | duration | 2 hours down to 5 minutes is the headline, and it is not the interesting part. |
| `3 hours` | duration | Newsletter creation dropped from 3 hours to 15 minutes once research, writing, and distribution were packaged together, which is the same 12-to-1 compression the reporting case showed and probably not a coincidence, since both were sequences of small handoffs rather than single hard problems. |
| `15 minutes` | duration | Newsletter creation dropped from 3 hours to 15 minutes once research, writing, and distribution were packaged together, which is the same 12-to-1 compression the reporting case showed and probably not a coincidence, since both were sequences of small handoffs rather than single hard problems. |
| `87 percent` | percent | MCP connectors reduced manual data handling time by 87 percent in the cases that used them. |
| `4 hours` | duration | Analysts cut Power BI debugging from 4 hours to 5 minutes using built-in modeling skills that generated correct DAX formulas, and customer service response times fell from 1 hour to 3 minutes once agents could read and update CRM records directly. |
| `5 minutes` | duration | Analysts cut Power BI debugging from 4 hours to 5 minutes using built-in modeling skills that generated correct DAX formulas, and customer service response times fell from 1 hour to 3 minutes once agents could read and update CRM records directly. |
| `1 hour` | duration | Analysts cut Power BI debugging from 4 hours to 5 minutes using built-in modeling skills that generated correct DAX formulas, and customer service response times fell from 1 hour to 3 minutes once agents could read and update CRM records directly. |
| `3 minutes` | duration | Analysts cut Power BI debugging from 4 hours to 5 minutes using built-in modeling skills that generated correct DAX formulas, and customer service response times fell from 1 hour to 3 minutes once agents could read and update CRM records directly. |
| `87 percent` | percent | The 87 percent figure and those two cases are measuring the same thing from different angles, which is time spent moving data by hand between a system that knows the answer and a system that needs it. |
| `3 weeks` | duration | Average time from concept to full production deployment was about 2 to 3 weeks. |
| `3 weeks` | duration | If your work is mostly one-off, the components that make repetition cheap are solving a problem you do not have, and those 2 to 3 weeks are better spent elsewhere. |

## [Token Optimization for Indie Developers' AI API Bills](https://spectracodeai.com/articles/token-optimization-for-indie-developers-ai-api-bills.html)

Published 2026-08-18.

| Figure | Kind | In context |
| --- | --- | --- |
| `10 minutes` | duration | 10 minutes of consolidation on a calm afternoon converts that outage into a 1-line change. |
| `10,000 tokens` | tokens | Long coding sessions push entire directory trees into the prompt on every iteration, so gateways have started applying compression algorithms such as RTK and Caveman, which OmniRoute reports can shrink 10,000 tokens to 1,080. |
| `10,000-token` | tokens | Compression numbers are measured on the payloads that compress best, and a 10,000-token blob of repeated boilerplate is not the same as 10,000 tokens of dense, unique source. |
| `10,000 tokens` | tokens | Compression numbers are measured on the payloads that compress best, and a 10,000-token blob of repeated boilerplate is not the same as 10,000 tokens of dense, unique source. |
| `9x` | multiple | Open Code Review reports roughly 9x lower token consumption than general-purpose agents while holding accuracy, which suggests that a specialized agent aimed at one job often beats a heavy generalist on the only axis an indie developer can afford to optimize. |
| `3,000 tokens` | tokens | It comes from a system prompt of 3,000 tokens replayed on every one of 40 turns in an agent loop, or from a file-tree dump the editor attaches whether or not the current question touches those files. |

## [Why Pi's 1000-Token Agent Engine Needs a Sandbox Before You Touch It](https://spectracodeai.com/articles/why-pi-s-1000-token-agent-engine-needs-a-sandbox-before-you.html)

Published 2026-08-17.

| Figure | Kind | In context |
| --- | --- | --- |
| `1,000 tokens` | tokens | Pi's system prompt and its 4 tool descriptions come to under 1,000 tokens, which is the whole reason to like it. |
| `1,000 tokens` | tokens | Under 1,000 tokens for the prompt and all 4 tool descriptions is roughly the length of this section, and every token you save there is a token available for the actual problem. |
| `1,000 tokens` | tokens | The fourth is not a tool so much as an escape hatch to the entire operating system, and it is doing the work that 20 tools would do in a larger framework, which is exactly why the total comes in under 1,000 tokens. |
| `1,000 tokens` | tokens | That is arguably the correct decision for Pi, since guided discovery is exactly the kind of thing that costs tokens in the system prompt, and the whole premise here is that the prompt stays under 1,000 tokens. |

## [How to Build a Micro-SaaS Without Spending a Dime on Ads](https://spectracodeai.com/articles/how-to-build-a-micro-saas-without-spending-a-dime-on-ads.html)

Published 2026-08-17.

| Figure | Kind | In context |
| --- | --- | --- |
| `$10,000` | price | Sam Shore handed roughly two-thirds of Typeshare's equity to two people with established audiences, Dickie and Cole, and monthly revenue moved from $10,000 to $15,000 inside 30 days. |
| `$15,000` | price | Sam Shore handed roughly two-thirds of Typeshare's equity to two people with established audiences, Dickie and Cole, and monthly revenue moved from $10,000 to $15,000 inside 30 days. |
| `30 days` | duration | Sam Shore handed roughly two-thirds of Typeshare's equity to two people with established audiences, Dickie and Cole, and monthly revenue moved from $10,000 to $15,000 inside 30 days. |

## [When AI Customer Service Backfired: Klarna’s Case and the Four-Stage Path to Enterprise AI Adoption](https://spectracodeai.com/articles/when-ai-customer-service-backfired-klarna-s-case-and-the.html)

Published 2026-08-16.

| Figure | Kind | In context |
| --- | --- | --- |
| `$4 million` per year | price | Klarna reported $4 million a year in savings and a 99.96 percent conversation engagement rate, the kind of pair of numbers that ends an internal debate before it starts. |
| `99.96 percent` | percent | Klarna reported $4 million a year in savings and a 99.96 percent conversation engagement rate, the kind of pair of numbers that ends an internal debate before it starts. |
| `$4 million` | price | Klarna ran that sequence backwards, and the $4 million showed up on the books months before the CSAT number showed up to argue with it. |
| `$4 million` | price | The company reported $4 million in annual savings after the switch, which is the number that frees up budget for everything else on the roadmap. |
| `99.96%` | percent | The AI held a 99.96% conversation engagement rate, level with what the human agents had been delivering, and that consistency is what customer retention runs on. |
| `68%` | percent | Six months after Klarna’s rollout, customer satisfaction scores fell to 68%. |
| `10%` | percent | In 10% of cases it misclassified a complaint as a simple issue and left a customer waiting on a resolution that was never coming, and another 18% of the cases that did get escalated were mishandled after the handoff. |
| `18%` | percent | In 10% of cases it misclassified a complaint as a simple issue and left a customer waiting on a resolution that was never coming, and another 18% of the cases that did get escalated were mishandled after the handoff. |
| `99.96%` | percent | The 99.96% engagement rate says it could hold up the interaction volume; the 18% conversion rate says the emotional read was missing. |
| `18%` | percent | The 99.96% engagement rate says it could hold up the interaction volume; the 18% conversion rate says the emotional read was missing. |
| `10%` | percent | Complaints about "cold responses" rose 10%, which is the number that told them a transactional bot was not going to carry a long-term relationship. |
| `68%` | percent | A CSAT of 68% is what that looks like from the outside: the queries still get answered, and the people asking them stop believing the answers. |
| `10%` | percent | The 10% misclassified as simple and the 18% mishandled after escalation are both routing errors with a paper trail. |
| `18%` | percent | The 10% misclassified as simple and the 18% mishandled after escalation are both routing errors with a paper trail. |
| `22%` | percent | Klarna’s hybrid model steered customers to human agents automatically when the AI detected emotional distress or a policy exception, and that, paired with clear handoff protocols, lifted first-contact resolution by 22%. |
| `10%` | percent | Klarna’s AI now handles the simple issues and a human agent audits 10% of escalated cases weekly, which holds quality while cutting costs by 60%. |
| `60%` | percent | Klarna’s AI now handles the simple issues and a human agent audits 10% of escalated cases weekly, which holds quality while cutting costs by 60%. |
| `60%` | percent | What the ladder bought Klarna was the 60% cost reduction without the service collapse, and the reason it held is that each rung was allowed to fail cheaply before the next one got built. |
| `10%` | percent | One A/B test cuts against the intuition here: the blunter, more pressuring script was the one that lifted lead conversion from 10% to 18%, not the gentler one. |
| `18%` | percent | One A/B test cuts against the intuition here: the blunter, more pressuring script was the one that lifted lead conversion from 10% to 18%, not the gentler one. |
| `$4 million` | price | This is one company, one quarter, and Klarna had reasons to publish both the $4 million and the retraction that have nothing to do with what works for a team of one. |
| `10%` | percent | Klarna's 10% and 18% are exactly those two counters, and they are the only numbers in this story that would have predicted the rehiring before it happened. |
| `18%` | percent | Klarna's 10% and 18% are exactly those two counters, and they are the only numbers in this story that would have predicted the rehiring before it happened. |

## [MonkeyCode: The Open-Source AI Coding Platform With 900 Million Free Tokens](https://spectracodeai.com/articles/monkeycode-the-open-source-ai-coding-platform-with-900.html)

Published 2026-08-16.

| Figure | Kind | In context |
| --- | --- | --- |
| `900 million tokens` | tokens | MonkeyCode's free tier includes 900 million tokens, deploys to your own network with 1 command, and ships as open source you can read. |
| `900 million tokens` | tokens | The free allocation is what people notice, since 900 million tokens is well beyond what most competing tools give away and beyond what a solo developer exhausts in normal work. |
| `900 million tokens` | tokens | Which means the honest answer to "how long does 900 million tokens last" is that it depends on your repository rather than on your discipline. |
| `80 percent` | percent | Track consumption from the first week rather than from the first warning at 80 percent. |

## [Charge Per Conversation, Not Per Seat: The Billing Model Behind AI Support](https://spectracodeai.com/articles/charge-per-conversation-not-per-seat-the-billing-model.html)

Published 2026-08-15.

| Figure | Kind | In context |
| --- | --- | --- |
| `3 months` | duration | A former Alibaba P8 engineer, laid off and 3 months into an unsuccessful job search, ended up running three separate AI instances — one tracking competitor pricing, one generating ad creative, one handling customer service — and reports about 170,000 yuan a month. |

## [When the AI Picks for the Customer, You Become a Supplier](https://spectracodeai.com/articles/when-the-ai-picks-for-the-customer-you-become-a-supplier.html)

Published 2026-08-15.

| Figure | Kind | In context |
| --- | --- | --- |
| `15 minutes` | duration | "Order hot or iced coffee for pickup within 15 minutes, 7 a.m. to 8 p.m., at 3 locations in this district, with member pricing applied at checkout" matches a request, and it also happens to tell the assistant that member pricing exists, which is how a brand agent like the one Luckin Coffee and KFC connected to keeps its loyalty economics visible instead of getting flattened into a generic listing. |

## [A 30-Line Script, 200 Users, and a Niche Nobody Wanted](https://spectracodeai.com/articles/a-30-line-script-200-users-and-a-niche-nobody-wanted.html)

Published 2026-08-15.

| Figure | Kind | In context |
| --- | --- | --- |
| `$500` | price | Using AI tools to batch generate local SEO content reduces development costs for independent developers, accelerating website ranking on Google, after which the optimized site can be rented to local businesses for monthly revenue ranging from $500 to $3,000. |
| `$3,000` | price | Using AI tools to batch generate local SEO content reduces development costs for independent developers, accelerating website ranking on Google, after which the optimized site can be rented to local businesses for monthly revenue ranging from $500 to $3,000. |
| `5 minutes` | duration | WorkBuddy and BrowserAct combination allows sellers to generate a competitive pricing report in just 5 minutes. |
| `$10,000` | price | Sam Shore's experience with Typeshare, which shows how sharing equity with KOLs can accelerate growth, is a prime example; by granting three-fifths of his company's stock to two influential figures, he achieved a remarkable increase in monthly revenue, jumping from $10,000 to $15,000 in only 30 days. |
| `$15,000` | price | Sam Shore's experience with Typeshare, which shows how sharing equity with KOLs can accelerate growth, is a prime example; by granting three-fifths of his company's stock to two influential figures, he achieved a remarkable increase in monthly revenue, jumping from $10,000 to $15,000 in only 30 days. |
| `30 days` | duration | Sam Shore's experience with Typeshare, which shows how sharing equity with KOLs can accelerate growth, is a prime example; by granting three-fifths of his company's stock to two influential figures, he achieved a remarkable increase in monthly revenue, jumping from $10,000 to $15,000 in only 30 days. |
| `$150` | price | The math only works if you sell 18 products at $150 each, every day. |
| `$150` per product | price | Resellbot's pricing model at $150 per product aligns with industry benchmarks for automation tools, ensuring competitiveness in the Micro-SaaS market. |
| `$6.3K` per month | price | The $6.3K/month revenue shows that even with modest pricing, the tool captures meaningful demand in the Poshmark automation niche. |
| `18 months` | duration | Resellbot took 18 months to reach profitability. |
| `18-month` | duration | Sustainable growth in Micro-SaaS often requires patience and persistence, as seen with Resellbot's 18-month journey to profitability. |

## [AI Took Over My Coding. What Broke Was How I Learn.](https://spectracodeai.com/articles/ai-took-over-my-coding-what-broke-was-how-i-learn.html)

Published 2026-08-13.

| Figure | Kind | In context |
| --- | --- | --- |
| `$40 million` per year | price | Klarna replaced roughly 700 support agents with an AI assistant in early 2024, claimed about $40 million a year, and a bit over a year later the same CEO said they had overshot and started hiring back. |

## [AI Side Hustle: Stop Selling Hours, Start Selling Plans](https://spectracodeai.com/articles/ai-side-hustle-stop-selling-hours-start-selling-plans.html)

Published 2026-08-13.

| Figure | Kind | In context |
| --- | --- | --- |
| `20%` | percent | The efficiency target one operator set for themselves is specific and aggressive: compress delivery time to 20% of what it was. |
| `5 minutes` | duration | Pairing WorkBuddy with BrowserAct gets a competitor pricing table in roughly 5 minutes and a product-opportunity report in about 7; a free WorkBuddy account carries 100 credits a day against roughly 10 credits per complex task, which leaves room for around 10 research runs daily before money enters the conversation at all. |

## [Sell It Before You Build It: How Indie Devs Validate AI Products](https://spectracodeai.com/articles/sell-it-before-you-build-it-how-indie-devs-validate-ai.html)

Published 2026-08-12.

| Figure | Kind | In context |
| --- | --- | --- |
| `5 minutes` | duration | Pairing WorkBuddy with BrowserAct produces a competitive pricing table in about 5 minutes and a product opportunity report in about 7, which is the difference between researching a niche and researching twelve. |
| `$30` per day | price | A small Meta budget of $30 a day, run against Instagram content, produced qualified leads at $3 to $4 each in one reported test. |
| `$3` | price | A small Meta budget of $30 a day, run against Instagram content, produced qualified leads at $3 to $4 each in one reported test. |
| `$4` | price | A small Meta budget of $30 a day, run against Instagram content, produced qualified leads at $3 to $4 each in one reported test. |

## [58 Million Plays Started With One Account, Not Four](https://spectracodeai.com/articles/58-million-plays-started-with-one-account-not-four.html)

Published 2026-08-12.

| Figure | Kind | In context |
| --- | --- | --- |
| `95%` | percent | Across the 4 zero-budget cases in the source material, roughly 95% of users arrived through content rather than paid acquisition. |
| `15%` | percent | One published pipeline reports moving completion rates from a typical 15% to 20% band up past 60%, using competitor teardowns to set the target, a distilled voice to keep the output consistent, a de-AI pass on the fingerprints, and a quality gate that blocks anything below the bar from going out at all. |
| `20%` | percent | One published pipeline reports moving completion rates from a typical 15% to 20% band up past 60%, using competitor teardowns to set the target, a distilled voice to keep the output consistent, a de-AI pass on the fingerprints, and a quality gate that blocks anything below the bar from going out at all. |
| `60%` | percent | One published pipeline reports moving completion rates from a typical 15% to 20% band up past 60%, using competitor teardowns to set the target, a distilled voice to keep the output consistent, a de-AI pass on the fingerprints, and a quality gate that blocks anything below the bar from going out at all. |
| `3 months` | duration | StoryShort matched, in 3 months, the revenue that an established B2B tool took 2 years to build, with Stripe records showing about $22,000 a month and cumulative revenue approaching $500,000. |
| `2 years` | duration | StoryShort matched, in 3 months, the revenue that an established B2B tool took 2 years to build, with Stripe records showing about $22,000 a month and cumulative revenue approaching $500,000. |
| `$22,000` per month | price | StoryShort matched, in 3 months, the revenue that an established B2B tool took 2 years to build, with Stripe records showing about $22,000 a month and cumulative revenue approaching $500,000. |
| `$500,000` | price | StoryShort matched, in 3 months, the revenue that an established B2B tool took 2 years to build, with Stripe records showing about $22,000 a month and cumulative revenue approaching $500,000. |
| `$1.2 million` | price | It was later listed for sale at $1.2 million on a 4.4 times annual revenue multiple, after a 30-day stretch where revenue came in 11% below the previous 30 days. |
| `30-day` | duration | It was later listed for sale at $1.2 million on a 4.4 times annual revenue multiple, after a 30-day stretch where revenue came in 11% below the previous 30 days. |
| `11%` | percent | It was later listed for sale at $1.2 million on a 4.4 times annual revenue multiple, after a 30-day stretch where revenue came in 11% below the previous 30 days. |
| `30 days` | duration | It was later listed for sale at $1.2 million on a 4.4 times annual revenue multiple, after a 30-day stretch where revenue came in 11% below the previous 30 days. |
| `$63,000` per month | price | Jordan's Resellbot started as 30 lines of JavaScript written because his partner was manually reposting listings every day, and it now runs at roughly $63,000 a month, which probably says more about picking a visible problem than about any distribution tactic. |

## [Choosing the Right AI Model for Coding: Cost vs. Efficiency](https://spectracodeai.com/articles/choosing-the-right-ai-model-for-coding-cost-vs-efficiency.html)

Published 2026-08-12.

| Figure | Kind | In context |
| --- | --- | --- |
| `$9.05` per run | price | Fable 5, the cheapest option at $9.05 per run, delivers only 41.2% accuracy in React projects. |
| `41.2%` | percent | Fable 5, the cheapest option at $9.05 per run, delivers only 41.2% accuracy in React projects. |
| `$1.43` per run | price | In contrast, GPT-5.6 Sol, at $1.43 per run, achieves 43.1% accuracy in the same tests, suggesting that while cheaper models may save money upfront, they often result in longer, more costly development processes. |
| `43.1%` | percent | In contrast, GPT-5.6 Sol, at $1.43 per run, achieves 43.1% accuracy in the same tests, suggesting that while cheaper models may save money upfront, they often result in longer, more costly development processes. |
| `$9.05` per run | price | The most affordable AI model option, Fable 5, costs just $9.05 per run, but delivers only 41.2% accuracy in React projects. |
| `41.2%` | percent | The most affordable AI model option, Fable 5, costs just $9.05 per run, but delivers only 41.2% accuracy in React projects. |
| `$1.43` per run | price | For instance, GPT-5.6 Sol, while more expensive at $1.43 per run, shows superior performance with a 43.1% accuracy rate in the same ReactBench tests, which shows that cheaper models may save money upfront but can lead to longer development cycles due to frequent errors and rework. |
| `43.1%` | percent | For instance, GPT-5.6 Sol, while more expensive at $1.43 per run, shows superior performance with a 43.1% accuracy rate in the same ReactBench tests, which shows that cheaper models may save money upfront but can lead to longer development cycles due to frequent errors and rework. |
| `65.3%` | percent | A study found that 65.3% of AI-generated code passed functional tests but still introduced bugs that React Doctor caught, highlighting how even high-end models may not guarantee flawless results. |
| `2x` | multiple | Low-cost models like Fable 5 introduce bugs that cost 2x more in rework time. |
| `77.5%` | percent | The 77.5% failure rate in React projects means you'll spend more time fixing errors than actually coding. |
| `54%` | percent | 54% higher token efficiency for complex tasks |
| `54%` | percent | The 54% token efficiency gain means developers can complete more complex tasks with the same budget. |
| `$3` per million input tokens | price | The $3 per million input tokens price point means developers should carefully evaluate whether the premium model's capabilities justify the increased costs for their specific use cases. |
| `43.1%` | percent | ReactBench tests showed that GPT 5.6 Sol and Fable 5 had Pass@1 scores of only 43.1% and 41.2% respectively, indicating problems in real-world React projects. |
| `41.2%` | percent | ReactBench tests showed that GPT 5.6 Sol and Fable 5 had Pass@1 scores of only 43.1% and 41.2% respectively, indicating problems in real-world React projects. |
| `20%` | percent | For instance, the user profile of ChatGPT Work is expected to shift from 20% non-programming users to 60% in 12 months. |
| `60%` | percent | For instance, the user profile of ChatGPT Work is expected to shift from 20% non-programming users to 60% in 12 months. |
| `12 months` | duration | For instance, the user profile of ChatGPT Work is expected to shift from 20% non-programming users to 60% in 12 months. |

## [Your Agent Writes Code Faster Than Anyone Can Review It](https://spectracodeai.com/articles/your-agent-writes-code-faster-than-anyone-can-review-it.html)

Published 2026-08-11.

| Figure | Kind | In context |
| --- | --- | --- |
| `30%` | percent | Agency Agents takes that to its logical end with 232 structured expert-persona files that work across 14 mainstream AI tools and a claimed output-quality improvement above 30%. |

## [Why Your Indie App Needs Short-Form Video Marketing (And How to Get Started)](https://spectracodeai.com/articles/why-your-indie-app-needs-short-form-video-marketing-and-how.html)

Published 2026-08-11.

| Figure | Kind | In context |
| --- | --- | --- |
| `60 seconds` | duration | The videos run about 60 seconds. |
| `95 percent` | percent | The developer posts 3 to 5 a week across several platforms, mostly product demos and short tutorials, and 95 percent of the users arrive through that organic content rather than through anything paid. |
| `95 percent` | percent | The 95 percent is the number worth being suspicious of, and the 12 hours a week behind it is the number worth doing arithmetic on. |
| `12 hours` | duration | The 95 percent is the number worth being suspicious of, and the 12 hours a week behind it is the number worth doing arithmetic on. |
| `60-second` | duration | Here is what a 60-second demo has to contain to be worth posting, why the weekly time budget is tighter than it looks, and where the organic numbers stop being believable. |
| `60 seconds` | duration | The videos are around 60 seconds, the format is product demonstrations and concise tutorials, and the cadence is 3 to 5 a week across YouTube and TikTok. |
| `95 percent` | percent | A 95 percent organic share is not implausible for a product with no ad budget, because when the denominator contains no paid traffic at all, organic wins by default. |
| `95 percent` | percent | A product with 200 users and a product with 200,000 can both report 95 percent organic, and the strategy that produced the first one is not evidence for anything. |
| `2 hours` | duration | Editing takes about 2 hours per 60-second video, including AI-assisted effects and transitions. |
| `60-second` | duration | Editing takes about 2 hours per 60-second video, including AI-assisted effects and transitions. |
| `12 hours` | duration | The overall commitment is roughly 12 hours a week on video creation and platform management, and AI tools cut the scripting and editing time by about 30 percent. |
| `30 percent` | percent | The overall commitment is roughly 12 hours a week on video creation and platform management, and AI tools cut the scripting and editing time by about 30 percent. |
| `2 hours` | duration | Four videos a week at 2 hours each is 8 hours of editing before anyone has written a script, answered a comment, or looked at an analytics dashboard, which leaves about 4 hours for everything else in a 12-hour budget. |
| `8 hours` | duration | Four videos a week at 2 hours each is 8 hours of editing before anyone has written a script, answered a comment, or looked at an analytics dashboard, which leaves about 4 hours for everything else in a 12-hour budget. |
| `4 hours` | duration | Four videos a week at 2 hours each is 8 hours of editing before anyone has written a script, answered a comment, or looked at an analytics dashboard, which leaves about 4 hours for everything else in a 12-hour budget. |
| `12-hour` | duration | Four videos a week at 2 hours each is 8 hours of editing before anyone has written a script, answered a comment, or looked at an analytics dashboard, which leaves about 4 hours for everything else in a 12-hour budget. |
| `30 percent` | percent | It is a part-time job attached to the product, and the 30 percent that AI tools give back is the difference between it being sustainable and it quietly stopping in week six. |
| `60 percent` | percent | Roughly 60 percent of the video content gets reused across platforms, cutting production time by about 40 percent, and the reused clips hold engagement rates comparable to the originals. |
| `40 percent` | percent | Roughly 60 percent of the video content gets reused across platforms, cutting production time by about 40 percent, and the reused clips hold engagement rates comparable to the originals. |
| `40 percent` | percent | If repurposed content performed noticeably worse, the 40 percent saving would be an illusion, since you would need more posts to get the same result. |
| `3.5 hours` | duration | An independent developer automated an entire publishing workflow using two AI skills, shiwen and ai-wechat-publisher, going from topic selection to a finished draft in under 3.5 hours. |
| `3.5 hours` | duration | Under 3.5 hours is a believable number precisely because it is unremarkable. |
| `5 minutes` | duration | WorkBuddy and BrowserAct together generate a complete competitor price list in about 5 minutes and a product opportunity report in about 7, which replaces the browser-tab afternoon that most solo developers either do badly or skip entirely. |
| `60 seconds` | duration | They do not decide what to build, which product to compare yourself against, or whether the demo you just recorded is worth a stranger's 60 seconds. |
| `$1 million` | price | The revenue arithmetic behind a $1 million annual target is simple enough to do on a napkin. |
| `$150` | price | Selling 18 units of a $150 product every day gets you there, and 18 daily sales at a 2.5 percent landing-page conversion rate requires roughly 720 visitors a day. |
| `2.5 percent` | percent | Selling 18 units of a $150 product every day gets you there, and 18 daily sales at a 2.5 percent landing-page conversion rate requires roughly 720 visitors a day. |
| `20 percent` | percent | AI tooling produced about a 20 percent increase in content output with no corresponding increase in monetization. |
| `20 percent` | percent | If the demo does not land, making 20 percent more of it produces 20 percent more of nothing, and the founder is now busier while measuring the same revenue. |
| `20 percent` | percent | I may be reading too much into a single case, but a 20 percent lift that moves no money at all looks less like a slow start and more like a signal that the bottleneck sits somewhere the tooling never touched, probably in what the first two seconds of the video promise. |
| `8 hours` | duration | Around 8 hours went into learning them, and their output quality varies enough to need manual adjustment that nobody accounts for in the original estimate. |
| `12-hour` | duration | The real cost of the 12-hour weekly commitment is not the 12 hours. |
| `12 hours` | duration | The real cost of the 12-hour weekly commitment is not the 12 hours. |
| `60-second` | duration | Formal production training is not required for a 60-second screen recording of software doing something useful, and AI tools cover most of the gap that skill would have filled. |
| `60 percent` | percent | A structured gate that lifted article read rates to 60 percent did so by reducing algorithmic demotion, which is a reminder that platforms are not just distributing your content, they are grading it, and the grade compounds. |
| `12 hours` | duration | Skip this approach if you cannot commit 12 hours a week for several months, or if your product does not demonstrate visually. |
| `60-second` | duration | A tool whose value only appears after a week of use has no 60-second version, and no amount of editing skill invents one. |

## [Your AI Coding Bill Scales With Your Repo, Not Your Output](https://spectracodeai.com/articles/your-ai-coding-bill-scales-with-your-repo-not-your-output.html)

Published 2026-08-11.

| Figure | Kind | In context |
| --- | --- | --- |
| `9x` | multiple | Alibaba's Open Code Review was benchmarked against general-purpose agents on 200 real pull requests drawn from 50 open-source repositories across 10 languages, and it scored higher on accuracy and F1 while consuming roughly one-ninth the tokens, a 9x gap on identical work. |

## [The Klarna Lesson: Why AI Implementation Needs a Staircase, Not a Leap](https://spectracodeai.com/articles/the-klarna-lesson-why-ai-implementation-needs-a-staircase.html)

Published 2026-08-10.

| Figure | Kind | In context |
| --- | --- | --- |
| `$40 million` | price | Klarna's AI customer service experiment, which replaced 700 human agents, initially saved $40 million in a year, but the quality of service suffered so badly that they had to rehire humans, leading the CEO to admit they "went too far" with automation after 12 months. |
| `12 months` | duration | Klarna's AI customer service experiment, which replaced 700 human agents, initially saved $40 million in a year, but the quality of service suffered so badly that they had to rehire humans, leading the CEO to admit they "went too far" with automation after 12 months. |
| `12 months` | duration | Quality degradation typically appears 6-12 months after full automation—long after the press releases have been sent. |

## [AI Local Websites Don’t Rent for $3K/Month—Until You Do This](https://spectracodeai.com/articles/ai-local-websites-don-t-rent-for-3k-month-until-you-do-this.html)

Published 2026-08-10.

| Figure | Kind | In context |
| --- | --- | --- |
| `$500` per month | price | You can build AI-generated local business websites, rent them to plumbers or dentists for $500–$3,000 a month, and scale to passive income. |
| `$3,000` per month | price | You can build AI-generated local business websites, rent them to plumbers or dentists for $500–$3,000 a month, and scale to passive income. |
| `90%` | percent | The claim leaves out the gap: 90% of beginners quit during the first 90–180 days because traffic never arrives and the invoices never land. |
| `180 days` | duration | The claim leaves out the gap: 90% of beginners quit during the first 90–180 days because traffic never arrives and the invoices never land. |
| `$3,000` | price | High-ticket services in low-competition cities often sit at the $3,000 end for websites that actually deliver customers. |
| `$22,000` per month | price | Their Stripe records show $22,000 a month, proving that patience with organic strategies pays off. |
| `7 minutes` | duration | Similarly, WorkBuddy and BrowserAct can automate competitor price tracking and generate product opportunity reports in under 7 minutes — something to put in front of a skeptical client while the sandbox clock runs. |
| `90%` | percent | This approach has been validated by knowledge-based monetization experts, who emphasize that 90% of AI-generated articles fail due to low completion rates, but those using personality distillation and anti-AI fingerprinting techniques achieve 60%+ completion rates. |
| `60%` | percent | This approach has been validated by knowledge-based monetization experts, who emphasize that 90% of AI-generated articles fail due to low completion rates, but those using personality distillation and anti-AI fingerprinting techniques achieve 60%+ completion rates. |
| `$500` per month | price | The fastest documented case landed the first $500/month client at 12 weeks. |
| `12 weeks` | duration | The fastest documented case landed the first $500/month client at 12 weeks. |
| `$500` | price | If more than five paid ads appear above the organic results, the cost per lead will outstrip your $500–$3,000 margin. |
| `$3,000` | price | If more than five paid ads appear above the organic results, the cost per lead will outstrip your $500–$3,000 margin. |
| `$0` | price | Outreach: $0 if you send the emails yourself; a monthly fee once you automate with Lemlist |
| `2 hours` | duration | - Month 4+: 2 hours/week for maintenance |

## [The Token Cost War: Why Price per Million Tokens Now Decides the AI Market](https://spectracodeai.com/articles/the-token-cost-war-why-price-per-million-tokens-now-decides.html)

Published 2026-08-10.

| Figure | Kind | In context |
| --- | --- | --- |
| `$0.19` per million tokens | price | The competition among model vendors used to be argued in benchmark scores, and it is now being argued in cost per million tokens — Indian enterprises are adopting Chinese models at input prices as low as $0.19 per million tokens against $5 to $12 for comparable American offerings, which is not a discount so much as a different category of product. |
| `$5` per million tokens | price | The competition among model vendors used to be argued in benchmark scores, and it is now being argued in cost per million tokens — Indian enterprises are adopting Chinese models at input prices as low as $0.19 per million tokens against $5 to $12 for comparable American offerings, which is not a discount so much as a different category of product. |
| `$12` | price | The competition among model vendors used to be argued in benchmark scores, and it is now being argued in cost per million tokens — Indian enterprises are adopting Chinese models at input prices as low as $0.19 per million tokens against $5 to $12 for comparable American offerings, which is not a discount so much as a different category of product. |
| `$19 billion` | price | Anthropic's $19 billion data center lease locks in five to eight years of compute, which reframes the competition as a contest over power and floor space rather than architecture. |
| `$1.25` per million input tokens | price | Meta's Muse Spark 1.1 agent model API is priced at $1.25 per million input tokens and $4.25 per million output tokens — roughly 75% and 83% below Anthropic Opus on input and output respectively — and the target is explicit: become the cheap entry point for agent workflows and pull developers into the ecosystem. |
| `$4.25` per million output tokens | price | Meta's Muse Spark 1.1 agent model API is priced at $1.25 per million input tokens and $4.25 per million output tokens — roughly 75% and 83% below Anthropic Opus on input and output respectively — and the target is explicit: become the cheap entry point for agent workflows and pull developers into the ecosystem. |
| `75%` | percent | Meta's Muse Spark 1.1 agent model API is priced at $1.25 per million input tokens and $4.25 per million output tokens — roughly 75% and 83% below Anthropic Opus on input and output respectively — and the target is explicit: become the cheap entry point for agent workflows and pull developers into the ecosystem. |
| `83%` | percent | Meta's Muse Spark 1.1 agent model API is priced at $1.25 per million input tokens and $4.25 per million output tokens — roughly 75% and 83% below Anthropic Opus on input and output respectively — and the target is explicit: become the cheap entry point for agent workflows and pull developers into the ecosystem. |
| `80%` | percent | Aggressive pricing at the agent tier is a different move from aggressive pricing at the chat tier, because agent workloads consume tokens in volumes where an 80% cut changes what is economically possible rather than just what is comfortable. |
| `$1.43` | price | On ReactBench, one run of GPT-5.6 Sol costs about $1.43 while Fable 5 costs $9.05 for the same work — a gap that no per-token price list would have predicted, because the expensive model is not six times more expensive per token, it is six times less efficient at finishing the job. |
| `$9.05` | price | On ReactBench, one run of GPT-5.6 Sol costs about $1.43 while Fable 5 costs $9.05 for the same work — a gap that no per-token price list would have predicted, because the expensive model is not six times more expensive per token, it is six times less efficient at finishing the job. |
| `10,000 tokens` | tokens | OmniRoute pools 237 providers into around 1.6 billion free tokens a month and applies RTK plus Caveman compression to squeeze 10,000 tokens down to 1,080, which effectively multiplies whatever free allowance you have by ten. |
| `400 tokens` | tokens | Anthropic's SKILL.md file is 400 tokens of aesthetic guidance and a two-pass working method, and it has been installed over 1.08 million times — a return on 400 tokens that argues taste-shaping is worth more than tool-building, at least in front-end generation. |
| `$13 billion` | price | Deloitte figures suggest an enterprise with $13 billion in annual revenue may put as much as $700 million into AI, while Jellyfish research finds high token consumption badly out of balance with productivity gains. |
| `$700 million` | price | Deloitte figures suggest an enterprise with $13 billion in annual revenue may put as much as $700 million into AI, while Jellyfish research finds high token consumption badly out of balance with productivity gains. |

## [AI Agent Loop Engineering: Karpathy's Method for 5x Productivity Gains](https://spectracodeai.com/articles/ai-agent-loop-engineering-karpathy-s-method-for-5x.html)

Published 2026-08-09.

| Figure | Kind | In context |
| --- | --- | --- |
| `5x` | multiple | A developer in China’s AI community achieved 5x productivity gains using loop engineering, reducing MVP development time from four prompt tuning sessions to a single command installation. |
| `74%` | percent | This method automates repetitive tasks and integrates complex workflows, as seen in Marvy 2.0’s 74% optimization efficiency improvement. |
| `5x` | multiple | Last week, a developer in the Chinese AI community shared groundbreaking results using "loop engineering" to boost AI agent efficiency by 5x. |
| `40 seconds` | duration | One implementation reduced average response times from hours to 40 seconds and increased transaction volumes by 50%, showing the tangible business benefits of loop engineering. |
| `50%` | percent | One implementation reduced average response times from hours to 40 seconds and increased transaction volumes by 50%, showing the tangible business benefits of loop engineering. |
| `74%` | percent | By consolidating market insight, media strategy, creative generation, smart deployment, and data analysis into a unified system, it achieved a 74% improvement in optimization efficiency and reduced manual labor by 89%. |
| `89%` | percent | By consolidating market insight, media strategy, creative generation, smart deployment, and data analysis into a unified system, it achieved a 74% improvement in optimization efficiency and reduced manual labor by 89%. |
| `89%` | percent | I don’t buy the 89% claim. |
| `8 hours` | duration | This system reduced manual processing time from 8 hours to minutes while improving content organization quality. |
| `20%` | percent | The retention rate improved from 20% to 35%, with natural search traffic accounting for 48% and user sessions making up 88% of the total. |
| `35%` | percent | The retention rate improved from 20% to 35%, with natural search traffic accounting for 48% and user sessions making up 88% of the total. |
| `48%` | percent | The retention rate improved from 20% to 35%, with natural search traffic accounting for 48% and user sessions making up 88% of the total. |
| `88%` | percent | The retention rate improved from 20% to 35%, with natural search traffic accounting for 48% and user sessions making up 88% of the total. |

## [Klarna Replaced 700 Support Agents With AI. Then It Started Hiring Again.](https://spectracodeai.com/articles/klarna-replaced-700-support-agents-with-ai-then-it-started.html)

Published 2026-08-08.

| Figure | Kind | In context |
| --- | --- | --- |
| `$40 million` per year | price | In early 2024 the European payments company Klarna put an AI customer-service assistant in place of roughly 700 human agents and said the move was worth about $40 million a year in additional profit. |
| `74%` | percent | Feishu Shennuo's Marvy 2.0 puts 5 agents — market insight, media strategy, creative, delivery and analytics — into a single AgentOS, and a Chinese consumer-electronics brand entering the Nigerian market reported overall optimization efficiency up 74% with manual hours down 89%. |
| `89%` | percent | Feishu Shennuo's Marvy 2.0 puts 5 agents — market insight, media strategy, creative, delivery and analytics — into a single AgentOS, and a Chinese consumer-electronics brand entering the Nigerian market reported overall optimization efficiency up 74% with manual hours down 89%. |
| `30%` | percent | Agency Agents ships 232 structured expert-persona files covering identity, workflow, delivery standards and success metrics, reports output quality gains above 30%, and works across 14 mainstream AI tools; the practical difference is that a setup which used to mean hand-tuning 4 separate prompts now installs with 1 command. |
| `5 minutes` | duration | WorkBuddy paired with BrowserAct produces a competitor pricing table in about 5 minutes and a product-opportunity report in about 7, and a free WorkBuddy account carries 100 credits a day against roughly 10 credits per complex task, so the first 10 experiments cost attention rather than money. |
| `1%` | percent | One more piece of evidence that operators underweight the fragility of what they build on: a developer's Stripe account was frozen for a dispute rate above 1%, and 1,500-plus paying subscriptions stopped with it. |
| `$40 million` | price | Klarna's $40 million was probably accurate on the day it was published. |

## [The First Line of Defense in AI Programming: Environment Variable Management](https://spectracodeai.com/articles/the-first-line-of-defense-in-ai-programming-environment.html)

Published 2026-08-08.

| Figure | Kind | In context |
| --- | --- | --- |
| `10 minutes` | duration | The mechanics are unglamorous and take about 10 minutes on a project that does not exist yet. |
| `6 hours` | duration | 10 lines of validation buys back an hour of debugging the first time it fires, and probably 5 or 6 hours across a year on a project with 3 or 4 deployment environments, which is a return most refactors cannot match. |
| `30-second` | duration | The gap opens when someone pastes a key into a chat window to debug why a call is failing, which is a 30-second decision that puts a live credential into a log you do not control and cannot delete. |
| `10 minutes` | duration | Setting this up takes 10 minutes on a new project and rather longer on an existing one, which is why people put it off. |

## [AI Programming Tool Selection Strategy: From Rapid Prototyping to Long-term Collaboration](https://spectracodeai.com/articles/ai-programming-tool-selection-strategy-from-rapid.html)

Published 2026-08-07.

| Figure | Kind | In context |
| --- | --- | --- |
| `70%` | percent | Meanwhile ChatGPT Work saves non-technical staff up to 70% of their time on cross-application tasks, and those same people would get nothing out of an IDE. |
| `70%` | percent | They need the 70% time saving, and they need it without a repository. |
| `70%` | percent | The 70% figure is real for the finance analyst pulling numbers across four applications, and it is close to meaningless for the person maintaining a service, because their bottleneck was never the typing. |

## [How Chinese Developers Are Using Codex Record & Replay to Streamline Repetitive Workflows](https://spectracodeai.com/articles/how-chinese-developers-are-using-codex-record-replay-to.html)

Published 2026-08-05.

| Figure | Kind | In context |
| --- | --- | --- |
| `80 percent` | percent | The claimed reduction in manual effort is 80 percent, and the feature is explicitly not built for enterprise-scale workflows. |
| `4 hours` | duration | He used OpenAI Codex's Record & Replay to automate monthly report generation, taking it from 4 hours to a few minutes. |
| `80%` | percent | The skill automates the workflow, reducing manual effort by 80%, and adapts to different document formats and storage options. |
| `4-hours` | duration | The 4-hours-to-minutes report passes that test. |
| `80 percent` | percent | Most of what feels repetitive in a week does not, which is why the 80 percent figure describes a narrow slice of the work rather than 80 percent of anyone's day. |
| `80 percent` | percent | The 80 percent figure should probably travel too, with the caveat that it applies to the recorded slice and not the day. |

## [AI Model Costs: Beyond Per-Token Pricing](https://spectracodeai.com/articles/ai-model-costs-beyond-per-token-pricing.html)

Published 2026-08-05.

| Figure | Kind | In context |
| --- | --- | --- |
| `60 percent` | percent | Microsoft's evaluation of Kimi K3 landed on a number that should change how you read a pricing page: about 60 percent of the cost difference between models comes from the thinking depth a task requires, not from the price per token. |
| `$1` per million | price | Here is what thinking depth costs in practice, why project context rather than generated code drives most of the bill, and what the $1-per-million tier tells you about where this market is heading. |
| `60 percent` | percent | Microsoft's testing puts that effect at roughly 60 percent of the observed cost spread, which makes it the dominant term and the unit price the correction. |
| `60 percent` | percent | A 60 percent price advantage measured on an isolated function can disappear entirely in a real repository, because the cheap model reads the same context the expensive one does and then needs another round to get it right. |
| `400 tokens` | tokens | Anthropic's SKILL.md file runs about 400 tokens, uses a two-pass approach with specific aesthetic guidance, and has passed 1.08 million installations. |
| `400-token` | tokens | A 400-token file at that install count is worth staring at for a moment, because it says the effective intervention was guidance rather than tooling, and it cost almost nothing per call to apply. |
| `$1` per million tokens | price | DeepSeek V4 Pro and GLM5.2 charge roughly $1 per million tokens and reportedly run at a 10 to 20 percent margin. |
| `20 percent` | percent | DeepSeek V4 Pro and GLM5.2 charge roughly $1 per million tokens and reportedly run at a 10 to 20 percent margin. |
| `900 million tokens` | tokens | MonkeyCode's free tier includes 900 million tokens, which is more than most competing coding tools offer and more than a solo developer working normally will exhaust. |
| `$19 billion` | price | Anthropic signed a data center lease reported at $19 billion, which is the kind of commitment that only makes sense if compute, not model architecture, is the constraint that decides who is still standing in five years. |
| `$1` | price | My reading, and I could be wrong about the timing, is that the $1 tier holds while that build-out is being financed and that the pressure surfaces later as capacity limits rather than as price rises. |
| `$19 billion` | price | Anthropic is not signing a $19 billion lease in order to cut prices in the next 12 months. |
| `12 months` | duration | Anthropic is not signing a $19 billion lease in order to cut prices in the next 12 months. |

## [One Person, 8 AI Agents, 3,000 Baseball Caps in Two Months](https://spectracodeai.com/articles/one-person-8-ai-agents-3-000-baseball-caps-in-two-months.html)

Published 2026-08-05.

| Figure | Kind | In context |
| --- | --- | --- |
| `2 months` | duration | Zhang Qianchao runs a custom baseball cap export business on Alibaba.com with 8 AI agents and no employees, and in 2 months he shipped 3,000 caps to buyers across Europe, the Americas and South America at roughly the throughput of a 9-person team. |
| `3 minutes` | duration | The numbers underneath that headline are the interesting part: 3 minutes for a deep market research pass, 1,800 designs produced in a month, 12 minutes from a customer request to a rendering, and orders signed on the spot while the buyer was still in the conversation. |
| `12 minutes` | duration | The numbers underneath that headline are the interesting part: 3 minutes for a deep market research pass, 1,800 designs produced in a month, 12 minutes from a customer request to a rendering, and orders signed on the spot while the buyer was still in the conversation. |
| `12 minutes` | duration | Compressing product selection and design into a single day removes most of that gap, and compressing the rendering itself to 12 minutes removes it entirely, because the buyer is still on the call when the picture arrives. |
| `3-minute` | duration | The 3-minute research pass produces a document; knowing which parts of it are wrong is a separate skill that came from years of doing the job manually. |
| `1%` | percent | The version of this I have seen bite hardest is on the payments side, where one developer's Stripe account was frozen for a dispute rate above 1% and 1,500-plus paying subscriptions stopped at once. |
| `3 minutes` | duration | If you do not, 8 agents will get you to the wrong answer in 3 minutes instead of an afternoon, and the invoice arrives either way. |

## [Why Your AI Agent Goes Off the Rails: Give It Boring Work First](https://spectracodeai.com/articles/why-your-ai-agent-goes-off-the-rails-give-it-boring-work.html)

Published 2026-08-05.

| Figure | Kind | In context |
| --- | --- | --- |
| `300 million tokens` | tokens | One developer logged token consumption across the first three days of an agent-driven project in July 2026 and got a curve that says almost everything I think is worth saying about this technology: 300 million tokens on day one, about 200 million on day two, about 100 million on day three. |
| `72 hours` | duration | Nothing about the models changed in those 72 hours. |
| `3 weeks` | duration | Version your skills like software. treats AI skills as packages with rollback and permission control, which is the difference between a team that can undo a bad change and a team whose output quality quietly degrades because somebody edited a prompt in place 3 weeks ago. |

<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "Dataset", "name": "Every figure published in AI Coding Field Notes", "description": "1302 figures pulled out of 95 write-ups on running AI coding agents in production (prices, percentages, multiples, token counts and durations). Each row carries the full sentence the figure appeared in, quoted verbatim from the published piece, plus a link to that piece. Prices also carry the unit they were quoted in (per million tokens, per month, per run) wherever the sentence states one.", "url": "https://spectracodeai.com/figures.html", "license": "https://creativecommons.org/licenses/by/4.0/", "isAccessibleForFree": true, "creator": {"@type": "Person", "name": "xyzs996", "url": "https://github.com/xyzs996"}, "keywords": ["AI coding agents", "LLM pricing", "developer tools", "token costs", "AI coding assistants"], "variableMeasured": ["prices", "percentages", "multiples", "token counts", "durations"], "distribution": [{"@type": "DataDownload", "encodingFormat": "application/json", "contentUrl": "https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.json"}, {"@type": "DataDownload", "encodingFormat": "text/csv", "contentUrl": "https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.csv"}], "isBasedOn": "https://github.com/xyzs996/llm-api-pricing", "temporalCoverage": "2026-08-05/2027-01-02", "dateModified": "2027-01-02"}
</script>
