# I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You

![I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/109) — that copy has a reply box under it, and this one does not.*

On September 8, 2026, DeepSeek opened a test API for V4.1 Flash. Twenty concurrent requests per account, and the model name carried its own expiry: the window closed on September 10. Two days. Around the same time, LongCat was handing new users 10 million tokens for completing verification, with an API that speaks both OpenAI and Claude formats, so it drops straight into Claude Code, OpenClaw, or Qoder.

The English-language writing on Chinese free tiers is almost entirely lists. Sign up, get X tokens, repeat. What nobody writes about is what happens after you paste that key into an agent. The pricing page says free. The agent finds the three walls the pricing page doesn't mention.

## What the Free Tiers Actually Hand You

Start with the numbers, because they're real and some of them are genuinely good.

Zhipu's GLM-4-Flash is the standout: permanently free, no token limit, 128K context, 30 concurrent requests, OpenAI-compatible. New accounts also get 20 million tokens that don't expire, while one description of the platform puts it as "permanently free, no token limit," which is the phrasing that matters if you're leaving an agent running all day.

SiliconFlow gives new users 20 million tokens and makes everything under 9B parameters permanently free, but the useful part isn't the gift, it's the aggregation—one key, many models, instead of registering on five platforms to compare them, which is what actually saves you from that hassle.

DeepSeek gives away tens of millions of tokens at registration, and its V4 input price sits at 0.27 yuan per million tokens, but the catch — which is buried in the corner of the pricing page rather than the headline — is that those tokens expire in 30 days.

Then there's InternLM (Shusheng), which offers a generous monthly allowance of free tokens, rate-limited to 30 requests per minute, and supports both OpenAI and Anthropic formats. It recommends intern-s2, a 397B-parameter model with 256K context, and its own documentation says it's suited to running agents and small Claude Code projects.

ByteDance's Doubao gives 500,000 tokens after real-name verification, plus a collaboration rewards program that adds 2–5 million tokens per day. Note the shape of that: daily grants, not a lump sum.

If you're reading those numbers and thinking the free tier problem is solved, that's exactly the trap. The token count is the least interesting field on the page.

When the free balance runs out, the number that decides whether an agent can run all day is the paid output rate, and DeepSeek's V4 Flash prices output at 2 yuan per million tokens, roughly 1% of Claude Opus, which is why it has become the default for high-frequency agent calls. I buy the DeepSeek pricing point.

While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. I'd take Kimi at 15.

## Wall One: Concurrency Is the Number That Kills Your Agent

Some Chinese token plans limit concurrent agent connections. The failure mode isn't a single request failing — it's three or four agents running at once and hitting the ceiling together. That limit doesn't appear on the pricing table. It lives in the plan terms.

The specific numbers vary enough that you have to check per platform. GLM-4-Flash allows 30 concurrent requests. DeepSeek's V4.1 Flash test gave each account 20, and that test ended September 10 anyway. InternLM's limit is 30 requests per minute, which is a different unit entirely — a rate, not a concurrency count. You can't convert one to the other, and treating them as equivalent will mislead you about which platform can actually hold your workload.

The 30-per-minute rate doesn't affect me.

There's a second layer on top: peak-hour throttling. LongCat says outright that it has a lot of users and recommends off-peak usage to avoid rate limiting during busy periods. The 9.9 yuan, 50-million-token resource pack is subject to the same throttling.

And the price story is messier than the marketing. DeepSeek describes V4.1 Flash as cheaper, but what developers actually pay didn't drop — peak-hour output still runs 9 yuan per million tokens. The three peak tiers are 0.1, 3, and 9 yuan. The test pricing matched deepseek-v4-flash exactly. "Cheaper" here refers to speed, not to your bill.

If you're running a single interactive agent, 20 or 30 concurrent requests is plenty. If you're fanning out subagents across a repo, it isn't, and you'll find out at the worst possible moment.

## Wall Two: Verification Is a Door, Not a Click

This is the one that costs you an evening rather than a request.

ModelScope offers 2,000 free API calls per day. But the Access Token has to be bound to an Alibaba Cloud account, and that account has to pass real-name verification before API-Inference works at all. The blocker isn't registration. It's the layer above it. Note also that this quota is counted in calls, not tokens — 2,000 calls a day is a completely different budget shape from 20 million tokens.

Doubao's 500,000 tokens sit behind the same gate: complete real-name verification first. Only then does the daily 2–5 million token rewards program unlock.

LongCat's 10 million tokens require new users to complete verification too. Verification and quota are bound together, not optional.

Now the contrast that no English list article shows you: Zhipu, SiliconFlow, and DeepSeek's quota descriptions contain no real-name precondition at all. Same phrase — "free tokens" — but on one platform you register and start calling, and on another you're doing KYC before your first request. If you're evaluating three platforms on a Saturday and one of them needs identity documents, that's the difference between shipping something and not.

SiliconFlow wins Saturday for me.

## Wall Three: Expiry Dates Outlast the Tokens

DeepSeek's registration gift of tens of millions of tokens is valid for 30 days. Zhipu's 20 million is permanent. Those two facts sit in the same comparison table and almost never get read side by side.

The DeepSeek V4.1 Flash test API is the extreme case: automatic shutdown on September 10, a two-day window, with the expiry encoded in the model name itself so no separate announcement was needed.

LongCat warns explicitly that both gifted and purchased resource packs have expiry dates, and to watch for them. The 9.9 yuan 50-million-token pack expires like everything else. It isn't just the free stuff.

Here's where the token math gets uncomfortable. LongCat-2.0 has a native 1M-token context window and is positioned for repo-level code modification and multi-step agent tool calls. A repo-level task with a 1M window eats a large chunk of quota per call. How many rounds 10 million tokens buys you depends entirely on that window size, and the pricing page won't do the division for you.

10 million tokens looks inflated to me.

The other side of the ledger is worth knowing before you rage-quit a free tier. DeepSeek v4 Flash running three agents for email, calendar, and research costs roughly $3–5 per month. Opus 4.7 on the same workload runs about $200–260. So the fallback after your free tokens run out isn't expensive. The real cost of the free tier is the hassle — the evenings spent on verification flows and throttling, not the invoice at the end.

## So Which One Do You Actually Point Your Agent At

Three bets, all checkable against the numbers above.

For an agent running continuously, permanent free with no token limit and 30 concurrent requests beats a large gift that expires in 30 days. GLM-4-Flash wins on the fields that matter — expiry and concurrency — not on gift size.

If you need Anthropic-format access so Claude Code can talk to it directly, InternLM (a monthly free token allowance generous enough to run small agent projects, rate-limited to 30 Both say explicitly that they support Anthropic format or Claude Code. Shushu's weakness is model capability: it may not match DeepSeek, GLM, or Qwen, so it fits low-demand scenarios such as WorkBuddy or OpenClaw rather than hard ones.

And free tiers are for validating a pipeline, not for production dependency. Policy moves fast — the source material for all of this dates from April to September 2026, and inside those two months it records a test window closing after two days and a resource pack carrying an expiry date. There's also a record of Zhipu banning agent users on its GLM-5.1 coding plans, which shows terms can tighten without warning.

GLM-5.1 terms don't touch me.

## What to Check Before You Paste the Key

Rank the hidden costs by how often they'll actually bite you: expiry first, verification second, concurrency third. Expiry is a hard stop, verification is one-time friction, concurrency is continuous but only if you fan out.

Read three fields before you read the token count: expiry date, concurrency or rate ceiling, and whether real-name verification is required. Shusheng puts the 30 requests/minute right next to the quota; LongCat puts the expiry in the plan description. Both are in the minority for stating limits plainly.

The 30 ceiling doesn't convince me.

And re-verify every number in this piece before you act on it. All of it comes from Chinese-language tutorials dated April through September 2026, and platform policy changes whenever it wants. The pricing page is the beginning of the due diligence, not the end of it.

*Also readable on [Telegraph](https://telegra.ph/I-Moved-My-Coding-Agent-Off-Claude-to-Chinese-Free-Tiers-Heres-What-the-Pricing-Pages-Dont-Tell-You-12-24).*


---

**Read next**

- [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md)
- [Stop Hitting the 5-Hour Limit: Routing Your IDE’s AI Requests to Local Models](stop-hitting-the-5-hour-limit-routing-your-ide-s-ai.md)
- [MonkeyCode: The Open-Source AI Coding Platform With 900 Million Free Tokens](monkeycode-the-open-source-ai-coding-platform-with-900.md)

[All 96 write-ups](../README.md)

The 23 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1279 more, as JSON and CSV.

Topics: [Artificial Intelligence](../topics/artificial-intelligence.md) · [Development Tools](../topics/development-tools.md) · [AI Costs](../topics/ai-costs.md) · [AI Model Evaluation](../topics/ai-model-evaluation.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** For the Chinese free tier you personally tried, reply with one word — did real-name verification block your first API call, yes or no? [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/109).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2Fi-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2Fi-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md&title=%5Bcorrection%5D+I+Moved+My+Coding+Agent+Off+Claude+to+Chinese+Free+Tiers.+Here%27s+What+the+Pricing+Pages+Don%27t+Tell+You) — that form knows
which write-up you came from too; corrections and counter-data are the point.
