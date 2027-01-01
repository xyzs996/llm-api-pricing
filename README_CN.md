# AI 编程工具到底花多少钱:1292 行数,每行带原句和日期

[English](./README.md) · **中文** · [Español](./README_ES.md) · [日本語](./README_JA.md) · [한국어](./README_KO.md) · [Tiếng Việt](./README_VI.md) · [Français](./README_FR.md) · [Deutsch](./README_DE.md) · [Русский](./README_RU.md) · [Bahasa Indonesia](./README_ID.md)

[![figures](https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fxyzs996%2Fllm-api-pricing%40main%2Fdata%2Fbadges%2Ffigures.json)](https://github.com/xyzs996/llm-api-pricing/blob/main/figures.md) [![writeups](https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fxyzs996%2Fllm-api-pricing%40main%2Fdata%2Fbadges%2Fwriteups.json)](https://spectracodeai.com/) [![updated](https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fxyzs996%2Fllm-api-pricing%40main%2Fdata%2Fbadges%2Fupdated.json)](https://github.com/xyzs996/llm-api-pricing/releases) [![license](https://img.shields.io/badge/data-CC%20BY%204.0-blue)](https://github.com/xyzs996/llm-api-pricing/blob/main/LICENSE)

这是一份公开数表。95 篇实测笔记里出现过的每一个数 —— 价格、百分比、倍数、token 数、耗时 —— 都抽成一行,**每行都附上它原来所在的那句话和发布日期**。

## 跑 agent 的模型,今天多少钱

131 个在 Design Arena 的 agents 各档里排过名的模型,每百万 token 的**挂牌价**——不是账单:缓存命中、batch、不同接入方各有各的价。取自 OpenRouter 的公开目录,最后核到 2027-01-01。最便宜的三个:

| $ in / 1M | $ out / 1M | Model | Best agents rank |
| --- | --- | --- | --- |
| $0.023 | $0.068 | GLM 5.3 Flash `batch` | #31 pdf |
| $0.035 | $0.1405 | Hy4.1 flash | #24 fullstack |
| $0.035 | $0.149 | DeepSeek V4.1 Flash 1017 `batch` | #14 spreadsheet |

[全部 131 个](prices.md) · [JSON](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json) · [CSV](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv)

**同一个数,相反的答案。** Google 和 xAI 都在 200,000 个输入 token 上跳贵价档 —— 而**正好** 200,000 这一发,Google 按便宜的收,xAI 按贵的收。别处的价目表印一个门槛数就没了下文。哪家算在哪一边、引的是厂商自己那页上的原话、附核对日期:[same number, opposite answer](prices.md#same-number-opposite-answer)(英文)。

**上面那张是挂牌价,没有一张账单跟它对得上。** 差额在缓存命中、重试、和你要付两遍钱重发的上下文里 —— 这些目录表一样都看不见。有一篇专门去追这段差额:[钱到底花在哪儿了](https://github.com/xyzs996/llm-api-pricing/discussions/37)。它结尾问的正是这张表答不上来的那个问题:**上个月你付了多少,其中有多少是你不情愿重发一遍的上下文?** 那一页有回复框,这一页没有。

## 先看数

下面几行是**英文原文照抄**,没有翻译:一个数离开它原来那句话就没法核对 —— `$1.43` 可能是每百万 token、每月、也可能是每个席位。

| Figure | The sentence it came from | Write-up |
| --- | --- | --- |
| `$0.761` | On 2026-10-31, a Chinese benchmark roundup published something you almost never see in English-language model comparisons: a per-successful-task cost column sitting right next to the score column, and in that column GPT-6.1 Sol came in at $0.761 per successful task on LiveBench 2.0. | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md) |
| `$0.01` | The pricing detail is what makes it repeatable rather than lucky: users bring their own API keys and pay Anthropic or OpenAI directly at something like $0.01 per post, while the founder charges a $5–10 monthly platform fee. | [We Hit Product Hunt Top 5 and Got Zero Paying Customers. Reddit and LinkedIn Got Us Ten.](articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers.md) |
| `$40,000` | A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. | [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md) |
| `$10k` | And if you already have an audience, none of this applies to you — 55k followers and a 6k email list got one founder 10 paying customers in two weeks and $10k ARR in six months, with no cold outreach at all. | [20 Reddit Conversations a Day, 30 Paying Customers in 6 Weeks — Why Manual Beats Every Channel](articles/20-reddit-conversations-a-day-30-paying-customers-in-6.md) |
| `$1,000` | One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. | [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md) |
| `$3` | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. | [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md) |
| `$2,150` | On 20 October 2026, the founder of ReelDrop posted two months of numbers to r/SaaS: 1,118 signups in PostHog, 28 paying customers in Stripe, roughly CA$2,150 collected after refunds and before Stripe fees. | [1,118 Signups, 28 Paying Customers — and Why 83% of That "Google" Traffic Was Fake Attribution](articles/1-118-signups-28-paying-customers-and-why-83-of-that-google.md) |
| `$4,500` | One AI micro-SaaS built 90% of its traffic from raw native content on TikTok and Instagram Reels — messy voice notes versus the cleaned-up output — and reached roughly 6,000 users and $4,500 MRR before selling at a low-to-mid five-figure price. | [1,215 of My 1,463 Google Clicks Were Brand Searches — Auditing First-Touch Attribution Before You Cut Another Channel](articles/1-215-of-my-1-463-google-clicks-were-brand-searches.md) |
| `$5` | One founder started Google Ads at $5 per day across India and US campaigns, saw 7-8 users per day arrive, and converted that into more than 20 paying customers over 65 days. | [Top 5 on Product Hunt, Zero Paying Customers: The Channel Ledger That Decides Your Launch Budget](articles/top-5-on-product-hunt-zero-paying-customers-the-channel.md) |
| `$1` | Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. | [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md) |
| `$9` | A product charging $9/month picked up its second and third customers from a subreddit post while still "pretty primitive." Another landed its first two paying users on a Pro tier at $3.99/month or $24.99/year, with only the household organizer needing a subscription. | [We Hit Product Hunt Top 5 and Got Zero Paying Customers. A Reddit Post Got Us Five.](articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers-a.md) |
| `$60` | "Just pick a cheap model and move on." That's the standard advice for anyone building a coding agent on a budget, and it sounds reasonable until you look at what you actually paid, because on OpenRouter, selecting Alibaba as the inference provider for Qwen 3 Coder can push output cost to $60 per million tokens — for the same model that costs a fraction of that elsewhere. | [Same Model, 230x the Price: How Provider Routing Quietly Inflates Your Coding Agent Bill](articles/same-model-230x-the-price-how-provider-routing-quietly.md) |

[全部 1292 行](figures.md)

```
curl -s https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.json
curl -s https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.csv
```

字段里的 `published` 是那篇笔记发出去的日子,**不是这个价钱当时还作数的日子**。价格一直在变,每一行都得按它自己的日期读。

## 正文

正文是**英文**,在这儿:https://spectracodeai.com/ —— 带数表、题目页和厂商页。只想要数的话,上面两条 `curl` 就够了,不用读正文。

## 说一句

- **收藏这个仓库**,数表更新会跟着走。数据是 CC BY 的,收不收藏都随便拿,这儿不拿数据换 star。收藏改变的是**下一个找这些数的人**能不能找到 —— GitHub 的搜索排序和「相关仓库」推荐都把 star 数算进去。
- **数不对?** 哪个价钱变了、你自己跑出来是另一个数 —— 提个issue。这个仓库就是干这个的。 ([issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml))
- **想要的数这儿没有?** 说清楚要哪个指标、哪家、什么单位,一行就够 —— 表单只有一格必填,收到就收成新行。 ([form](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml))

---

CC BY 4.0:随便复制、转载、再加工、拿去卖。唯一的条件是说一声出处,挂个链接回 https://spectracodeai.com/ 就行。
