# Claude API pricing: what 29 models cost a coding agent

Every Claude model in the catalog that has been ranked in an agent category, priced three ways — list, cache read, and what the two come to at the token mix an agent actually sends. Recomputed from the source catalog on **2027-01-02**.

**List price is not the bill.** A coding agent re-reads its context every step, so about 95.6% of the tokens it sends are cache reads — and how deep Claude discounts a cache read decides the bill more than the number printed in the row. That discount is a vendor policy, not a per-model one, and no published rate card puts it next to the other vendors'.

## What Claude charges per million tokens

29 Claude models that have been ranked in an agent category of the Design Arena, read from [OpenRouter](https://openrouter.ai/models)'s public catalog on **2027-01-02**. Three prices per row: what the row lists, what a cache read costs, and what the two come to at the token mix a coding agent actually sends.

**Claude does not have one cache-read rate — it has 3.** Across 29 rows the discount runs from 2.5% to 10.0% of that row's own input price (2.5%, 5%, 10%). So a cheaper list price here can still be the dearer call once an agent starts caching, and no single discount figure describes this vendor. Repriced at a coding agent's mix, Claude's list input price overstates what an agent pays by a median **6.6×** (range 6.6×–12.6×).

**2 of these 29 rows cost more than the price in their own row once the prompt is long enough.** The threshold reprices *every* token in the request, including the ones under it, so one token over the line roughly doubles the call. The thresholds are in the table.

14 rows are marked `batch` — the batch entries the catalog lists separately. They are kept apart on purpose: folding them in would read as if a normal call cost half of what it does.

| $ / 1M at agent mix | $ in / 1M | $ cache read / 1M | $ out / 1M | Model | Context | Long-context step | Best agents rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **$0.0075** | $0.05 | $0.005 | $0.25 | [Claude Haiku 5.5](https://openrouter.ai/anthropic/claude-haiku-5.5:batch) `batch` | 1M | $0.25 past 100k | #21 spreadsheet |
| **$0.0151** | $0.10 | $0.01 | $0.50 | [Claude Haiku 5.5](https://openrouter.ai/anthropic/claude-haiku-5.5) | 1M | $0.50 past 100k | #21 spreadsheet |
| **$0.103** | $1.00 | $0.05 | $5.00 | [Claude Sonnet 5.5](https://openrouter.ai/anthropic/claude-sonnet-5.5:batch) `batch` | 1M | — | #6 androidnative |
| **$0.103** | $1.00 | $0.05 | $5.00 | [Claude Sonnet 5.6](https://openrouter.ai/anthropic/claude-sonnet-5.6:batch) `batch` | 1M | — | #3 godotgamedev |
| **$0.1508** | $1.00 | $0.10 | $5.00 | [Claude Sonnet 5](https://openrouter.ai/anthropic/claude-sonnet-5:batch) `batch` | 1M | — | #6 htmlslides |
| **$0.206** | $2.00 | $0.10 | $10.00 | [Claude Opus 5.5](https://openrouter.ai/anthropic/claude-opus-5.5:batch) `batch` | 1M | — | #2 androidnative |
| **$0.206** | $2.00 | $0.10 | $10.00 | [Claude Opus 5.6](https://openrouter.ai/anthropic/claude-opus-5.6:batch) `batch` | 1M | — | #1 webapps |
| **$0.206** | $2.00 | $0.10 | $10.00 | [Claude Sonnet 5.5](https://openrouter.ai/anthropic/claude-sonnet-5.5) | 1M | — | #6 androidnative |
| **$0.206** | $2.00 | $0.10 | $10.00 | [Claude Sonnet 5.6](https://openrouter.ai/anthropic/claude-sonnet-5.6) | 1M | — | #3 godotgamedev |
| **$0.2263** | $1.50 | $0.15 | $7.50 | [Claude Sonnet 4.6](https://openrouter.ai/anthropic/claude-sonnet-4.6:batch) `batch` | 1M | — | #8 godotgamedev |
| **$0.3017** | $2.00 | $0.20 | $10.00 | [Claude Sonnet 5](https://openrouter.ai/anthropic/claude-sonnet-5) | 1M | — | #6 htmlslides |
| **$0.3164** | $4.00 | $0.10 | $20.00 | [Claude Fable 5.2](https://openrouter.ai/anthropic/claude-fable-5.2:batch) `batch` | 1M | — | #1 python-pptxslides |
| **$0.3771** | $2.50 | $0.25 | $12.50 | [Claude Opus 4.5](https://openrouter.ai/anthropic/claude-opus-4.5:batch) `batch` | 200K | — | #31 androidnative |
| **$0.3771** | $2.50 | $0.25 | $12.50 | [Claude Opus 4.6](https://openrouter.ai/anthropic/claude-opus-4.6:batch) `batch` | 1M | — | #11 agenticgamedev |
| **$0.3771** | $2.50 | $0.25 | $12.50 | [Claude Opus 4.8](https://openrouter.ai/anthropic/claude-opus-4.8:batch) `batch` | 1M | — | #1 agenticslides |
| **$0.3771** | $2.50 | $0.25 | $12.50 | [Claude Opus 5](https://openrouter.ai/anthropic/claude-opus-5:batch) `batch` | 1M | — | #2 mobileapps |
| **$0.3956** | $5.00 | $0.125 | $25.00 | [Claude Fable 5.1](https://openrouter.ai/anthropic/claude-fable-5.1:batch) `batch` | 1M | — | #1 htmlslides |
| **$0.4121** | $4.00 | $0.20 | $20.00 | [Claude Opus 5.5](https://openrouter.ai/anthropic/claude-opus-5.5) | 1M | — | #2 androidnative |
| **$0.4121** | $4.00 | $0.20 | $20.00 | [Claude Opus 5.6](https://openrouter.ai/anthropic/claude-opus-5.6) | 1M | — | #1 webapps |
| **$0.4525** | $3.00 | $0.30 | $15.00 | [Claude Sonnet 4.5](https://openrouter.ai/anthropic/claude-sonnet-4.5) | 1M | — | #55 webapps |
| **$0.4525** | $3.00 | $0.30 | $15.00 | [Claude Sonnet 4.6](https://openrouter.ai/anthropic/claude-sonnet-4.6) | 1M | — | #8 godotgamedev |
| **$0.6329** | $8.00 | $0.20 | $40.00 | [Claude Fable 5.2](https://openrouter.ai/anthropic/claude-fable-5.2) | 1M | — | #1 python-pptxslides |
| **$0.7542** | $5.00 | $0.50 | $25.00 | [Claude Fable 5](https://openrouter.ai/anthropic/claude-fable-5:batch) `batch` | 1M | — | #1 agentichtmlslides |
| **$0.7542** | $5.00 | $0.50 | $25.00 | [Claude Opus 4.5](https://openrouter.ai/anthropic/claude-opus-4.5) | 200K | — | #31 androidnative |
| **$0.7542** | $5.00 | $0.50 | $25.00 | [Claude Opus 4.6](https://openrouter.ai/anthropic/claude-opus-4.6) | 1M | — | #11 agenticgamedev |
| **$0.7542** | $5.00 | $0.50 | $25.00 | [Claude Opus 4.8](https://openrouter.ai/anthropic/claude-opus-4.8) | 1M | — | #1 agenticslides |
| **$0.7542** | $5.00 | $0.50 | $25.00 | [Claude Opus 5](https://openrouter.ai/anthropic/claude-opus-5) | 1M | — | #2 mobileapps |
| **$0.7911** | $10.00 | $0.25 | $50.00 | [Claude Fable 5.1](https://openrouter.ai/anthropic/claude-fable-5.1) | 1M | — | #1 htmlslides |
| **$1.5084** | $10.00 | $1.00 | $50.00 | [Claude Fable 5](https://openrouter.ai/anthropic/claude-fable-5) | 1M | — | #1 agentichtmlslides |

Cheapest Claude row an agent can call normally is **Claude Haiku 5.5** at $0.0151 per million; the dearest is $1.5084, 100× more. Both numbers exclude the `batch` rows above. Both are computed, not quoted — the arithmetic and the weights are in the JSON.


## Claude against the other vendors, on the same arithmetic

Same catalog, same day, same token mix. The column that decides an agent's bill is not the list price — it is how deep that vendor discounts a cache read, because about 95.6% of what an agent sends is a cache read.

| Vendor | Rows | Cache read, % of its own input | List price overstates the agent bill by | Cheapest non-`batch` row at agent mix |
| --- | --- | --- | --- | --- |
| xiaomi | 1 | 0.8% | 18.4× | $0.0237 |
| DeepSeek | 7 | 1–27.8% | 11.2× | $0.0107 |
| tencent | 3 | 4.3–10% | 10.3× | $0.0033 |
| Gemini | 22 | 5–10% | 8.2× | $0.0769 |
| baidu | 1 | 10% | 6.8× | $0.0415 |
| **Claude** | 29 | 2.5–10% | 6.6× | $0.0151 |
| OpenAI | 13 | 5–10.4% | 6.5× | $0.2042 |
| Llama | 7 | 5–13.3% | 6.0× | $0.0539 |
| stepfun | 2 | 10–20% | 5.5× | $0.0497 |
| upstage | 2 | 10–20% | 5.4× | $0.0074 |
| thinkingmachines | 3 | 10–22.5% | 5.3× | $0.0438 |
| reflection | 1 | 15.4% | 5.0× | $0.0517 |
| nvidia | 2 | 13.3–20% | 4.9× | $0.0266 |
| Grok | 8 | 15–25% | 4.2× | $0.2494 |
| Qwen | 4 | 10–20% | 4.2× | $0.05 |
| MiniMax | 3 | 20% | 4.1× | $0.0731 |
| GLM | 15 | 15–98.8% | 4.1× | $0.0162 |
| Kimi | 9 | 2–94.8% | 3.6× | $0.0214 |

The spread in that fourth column is the whole point: DeepSeek at 11.2× against Kimi at 3.6×, across 7 and 9 rows. Two rows with the *same* list price, one from each, are not the same price to an agent — and no published rate card puts those two numbers next to each other.


[All models, every vendor, one table](../prices.md) · [Put your own token counts in](https://xyzs996.github.io/llm-cost-calculator/) · [JSON](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json) · [CSV](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv)

## What was written about Claude while these were measured

59 figures in these field notes come from a sentence that names Claude. These are quoted from the write-up, dated the day it went out — unlike the table above, they are **not** recomputed, so read each one as of its own date.

- **644 seconds** — “Claude Opus 5.5 at max reasoning hit 644 seconds to first token in a peak-hour measurement.” (2027-01-01) [→](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md)
- **33.2%** — “GPT-6 Sol at xhigh reasoning scored 33.2% on AutomationBench against Claude Opus 5 at max reasoning's 26.9%, at 9% of Opus 5's per-task cost.” (2027-01-01) [→](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md)
- **$6.904** — “Claude Fable 5.1 came in at $6.904.” (2027-01-01) [→](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md)
- **$3** — “Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50.” (2027-01-01) [→](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md)
- **$0.01** — “The pricing detail is what makes it repeatable rather than lucky: users bring their own API keys and pay Anthropic or OpenAI directly at something like $0.01 per post, while the founder charges a $5–10 monthly platform fee.” (2026-12-31) [→](../articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers.md)
- **$40,000 per month** — “A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI.” (2026-12-29) [→](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- **$3** — “Kimi K3 at $3/$15 per million tokens delivers roughly 1/50th the cost of Anthropic's models for near-comparable agent performance — but its output price is also 50 times DeepSeek V4 Flash's.” (2026-12-25) [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$25.46** — “Attackers using DeepSeek V4 Pro and Claude Opus 4.6 through OpenRouter kept their own cost records: 101 completed vulnerability scans averaged $25.46 in model cost, with the cheapest single scan at $3.13.” (2026-12-25) [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$10** — “Against Anthropic's $10/$50, K3's API cost runs about 30% of Fable 5's, with an intelligence index of 59.7 versus 62.1 — a 3-point gap.” (2026-12-25) [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **10 million tokens** — “Around the same time, LongCat was handing new users 10 million tokens for completing verification, with an API that speaks both OpenAI and Claude formats, so it drops straight into Claude Code, OpenClaw, or Qoder.” (2026-12-24) [→](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- **1%** — “When the free balance runs out, the number that decides whether an agent can run all day is the paid output rate, and DeepSeek's V4 Flash prices output at 2 yuan per million tokens, roughly 1% of Claude Opus, which is why it has become the default for high-frequency agent calls.” (2026-12-24) [→](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- **$3 per million input tokens** — “While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation.” (2026-12-24) [→](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- **33.2%** — “On AutomationBench's cross-application workflow test, GPT-6 Sol (xhigh reasoning) scored 33.2% against Claude Opus 5's 26.9% — and cost 9% as much per task.” (2026-12-03) [→](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)
- **24 minutes** — “DeepSeek V4-Pro took 24 minutes to build a recruiting site inside Claude Code, then skipped the skill constraint that said it must confirm the deployment domain with the user, because it picked on its own and shipped it without ever asking.” (2026-11-24) [→](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)
- **10 million tokens** — “LongCat gives 10 million tokens to new users who complete verification, with an API compatible with both OpenAI and Claude, so it drops into Claude Code, OpenClaw, and Qoder.” (2026-11-24) [→](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)
- **644 seconds** — “And peak hours cost more than money, because first-token latency gets worse too — Claude Opus 5.5 hit 644 seconds at peak in deep-reasoning mode, against 1.1 seconds for DeepSeek V4.1 Flash and 0.9 seconds for Step 5 Preview.” (2026-11-23) [→](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md)
- **33.2%** — “GPT-6 Sol scores 33.2% on AutomationBench, beating Claude Opus 5's 26.9%, at 9% of Opus 5's per-task cost.” (2026-11-23) [→](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md)
- **10,000,000 tokens** — “LongCat gives new verified users 10,000,000 tokens, with an API compatible with OpenAI and Claude so it drops into Claude Code, OpenClaw, Qoder and similar agents.” (2026-11-23) [→](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md)
- **$462.60** — “On a writing task where Claude Fable 5.2 and Gemini 4 Carbon both scored 99/100, the monthly API bills came to $462.60 and $116.10 — roughly a 4x gap.” (2026-11-23) [→](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md)
- **644-second** — “Claude Opus 5.5 hit a 644-second time-to-first-token at peak in its deep-reasoning tier.” (2026-11-13) [→](../articles/the-listed-price-is-a-lie-what-deepseek-s-peak-off-peak.md)
- **1%** — “DeepSeek V4 Flash's output price of 2 yuan per million tokens is roughly 1% of Claude Opus.” (2026-11-13) [→](../articles/the-listed-price-is-a-lie-what-deepseek-s-peak-off-peak.md)
- **4-year** — “For solo devs with coding experience, this compression of timeline scales even further for focused tools: a 4-year veteran developer used OpenCode (powered by Claude Sonnet 4.5) and 7 custom sub-agents to launch a code snippet sharing tool called CodeClip entirely from zero to production in approximately 4 hours, skipping weeks of setup, scaffolding, and initial feature drafting that would have been standard pre-AI.” (2026-11-11) [→](../articles/shipping-a-swiftui-app-with-ai-where-it-shines-and-where-it.md)
- **3 months** — “A Flutter developer who had been using Cursor for 3 months considered switching to Claude Code after a subscription policy change, but hesitated because they could not confirm whether Claude Code would handle Flutter code as effectively as their current tool — the risk of hitting a similar ceiling in an unfamiliar framework was enough to keep them from switching.” (2026-11-11) [→](../articles/shipping-a-swiftui-app-with-ai-where-it-shines-and-where-it.md)
- **1%** — “| 2026-09-01 | V4 Flash | output 2 yuan per million, "about 1% of Claude Opus" |” (2026-11-10) [→](../articles/what-deepseek-v4-1-flash-really-costs-per-month-a-five-step.md)
- **33.2%** — “In the AutomationBench cross-application workflow test, GPT-6 Sol at xhigh reasoning outperformed Claude Opus 5 at max, scoring 33.2% vs. 26.9%, while costing only 9% of what Opus 5 cost per task.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **1.1 seconds** — “DeepSeek V4.1 Flash starts answering in 1.1 seconds and GLM-5.3 in 1.9 seconds, while Claude Opus 5.5 at its max reasoning setting took as long as 644 seconds during peak hours.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$40,000 per month** — “One Reddit poster said their company spends $40,000–$50,000 a month on Codex and Claude across very large codebases.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$3** — “Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$3 per month** — “One Reddit user estimated that three agents handling email, calendar and research would cost about $3–$5 a month on DeepSeek V4 Flash, against roughly $200–$260 on Claude Opus 4.7, with only a small quality gap.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$15** — “Yet the same $15 is less than one-third of Claude Fable 5's output price, so where K3 sits on the cost-quality curve depends on which group you compare it with.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$0.761** — “For example, on LiveBench 2.0, GPT-6.1 Sol costs $0.761 per successful task, roughly nine times cheaper than Claude Fable 5.1's $6.904, while trailing it by only 1.6 points.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$0.68** — “GLM-5.3 completes an intelligent task at an average cost of $0.68, well below the $2.75 Claude Fable 5 needs for a comparable workload.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$15 per million output tokens** — “Kimi K3 charges $15 per million output tokens, DeepSeek V4 at $0.87, and GLM-5.2 at $4.40—far below Anthropic Fable 5’s $50.” (2026-11-02) [→](../articles/this-open-source-code-review-tool-beats-claude-with-1-9-the.md)
- **4 hours** — “One developer pulled this off using Claude Opus 5, a fully automated multi-agent system, and a cycle that ran every 4 hours.” (2026-10-02) [→](../articles/how-a-multi-agent-ai-system-made-7-600-in-7-days-for-under.md)
- **90%** — “Higher accuracy than Claude Code — and a 90% drop in token usage.” (2026-10-01) [→](../articles/how-alibaba-s-open-code-review-slashed-ai-code-review-costs.md)
- **80%** — “The Claude Code team itself found that 80% of system prompts degrade performance.” (2026-10-01) [→](../articles/how-alibaba-s-open-code-review-slashed-ai-code-review-costs.md)
- **5-hour** — “The "5-hour limit" on AI coding agents like Claude Code is the primary bottleneck for independent developers, forcing mid-flow halts just as you hit a rhythm.” (2026-09-25) [→](../articles/stop-hitting-the-5-hour-limit-routing-your-ide-s-ai.md)
- **3 days** — “One Claude Code user built an Android app for reading community content in spare moments by chatting and building in the same loop, and shipped 16 iterations in 3 days.” (2026-09-25) [→](../articles/stop-hitting-the-5-hour-limit-routing-your-ide-s-ai.md)
- **80%** — “Claude Code's 80% prompt reduction achieved identical performance metrics, proving that excessive constraints don't improve outcomes.” (2026-09-17) [→](../articles/the-hidden-costs-of-over-prompting-in-ai-coding-lessons.md)
- **80%** — “Over-constraining prompts can hinder AI reasoning; for example, Claude Code’s team reduced their system prompt word count by 80% without any performance decline.” (2026-09-17) [→](../articles/the-hidden-costs-of-over-prompting-in-ai-coding-lessons.md)
- **400 tokens** — “For example, Anthropic’s frontend-design (approximately 400 tokens) uses a two-pass method for aesthetic guidance and has been installed over a million times.” (2026-09-15) [→](../articles/claude-code-can-model-a-flange-but-not-a-freeform-surface-a.md)
- **20%** — “Qwen's cache read is 20% of its input where Anthropic's is 10%, and at 96% cache reads that ratio is the invoice.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **20%** — “So this is Alibaba's own policy against Anthropic's own policy, 20% against 10%, with no reseller standing in between adding a markup I would have mistaken for a vendor decision.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **10.00%** — “Claude Sonnet 5 is resold through nine storefronts including AWS Bedrock, Azure and Google, and all nine bill a cache read at exactly 10.00% of their own input price.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **10.00%** — “Claude Sonnet 5 has nine, and all nine bill 10.00%.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **10%** — “Anthropic, Google and OpenAI each charge 10% of input for a cache read — flat, every model, and stable across sellers too.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **$355.00** — “Run the billion tokens through: Qwen3.7 Max bills $355.00, Claude Sonnet 5 bills $301.68.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **$2.00** — “Claude Sonnet 5 lists at $2.00.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **80%** — “For instance, Claude Code's efficient programming capabilities, achieved by removing 80% of system prompts, which show these tools' potential, allow independent developers to automate document processing, data analysis, and other tasks, thus benefiting businesses by improving efficiency.” (2026-08-22) [→](../articles/claude-code-and-codex-for-office-automation.md)
- **80%** — “When the Claude Code team decided to slash 80% of their system prompts, most developers expected the model to lose its edge in complex engineering tasks.” (2026-08-20) [→](../articles/why-stripping-80-of-system-prompts-actually-improved-claude.md)
- **$1.25 per million** — “Meta priced Muse Spark 1.1 at $1.25 per million input and $4.25 per million output, roughly 75% and 83% below Anthropic's Opus, and the tradeoff is visible in the benchmarks, since it leads on MCP Atlas and JobBench while trailing on SWE-Bench Pro and DeepSWE 1.1.” (2026-08-19) [→](../articles/1-6-billion-free-tokens-is-a-compression-ratio-not-a.md)
- **400 tokens** — “Anthropic's SKILL.md file is 400 tokens of aesthetic guidance and a two-pass working method, and it has been installed over 1.08 million times — a return on 400 tokens that argues taste-shaping is worth more than tool-building, at least in front-end generation.” (2026-08-10) [→](../articles/the-token-cost-war-why-price-per-million-tokens-now-decides.md)
- **$19 billion** — “Anthropic's $19 billion data center lease locks in five to eight years of compute, which reframes the competition as a contest over power and floor space rather than architecture.” (2026-08-10) [→](../articles/the-token-cost-war-why-price-per-million-tokens-now-decides.md)
- **$1.25 per million input tokens** — “Meta's Muse Spark 1.1 agent model API is priced at $1.25 per million input tokens and $4.25 per million output tokens — roughly 75% and 83% below Anthropic Opus on input and output respectively — and the target is explicit: become the cheap entry point for agent workflows and pull developers into the ecosystem.” (2026-08-10) [→](../articles/the-token-cost-war-why-price-per-million-tokens-now-decides.md)
- **80%** — “Claude Code's team discovered that removing 80% of system prompts actually improved programming performance, revealing how excessive model constraints can hinder rather than help AI effectiveness.” (2026-08-07) [→](../articles/how-chinese-ai-agent-tools-leverage-1-6-billion-free-tokens.md)
- **400-token** — “Anthropic's 400-token SKILL.md file, through its "two-pass workflow" and specific aesthetic guidance, has achieved over 1 million installations, proving that aesthetic direction is more useful than mere tool innovation.” (2026-08-07) [→](../articles/how-chinese-ai-agent-tools-leverage-1-6-billion-free-tokens.md)
- **400 tokens** — “Anthropic's SKILL.md file runs about 400 tokens, uses a two-pass approach with specific aesthetic guidance, and has passed 1.08 million installations.” (2026-08-05) [→](../articles/ai-model-costs-beyond-per-token-pricing.md)
- **$19 billion** — “Anthropic signed a data center lease reported at $19 billion, which is the kind of commitment that only makes sense if compute, not model architecture, is the constraint that decides who is still standing in five years.” (2026-08-05) [→](../articles/ai-model-costs-beyond-per-token-pricing.md)
- **$19 billion** — “Anthropic is not signing a $19 billion lease in order to cut prices in the next 12 months.” (2026-08-05) [→](../articles/ai-model-costs-beyond-per-token-pricing.md)

[All 1302 figures, every kind](../figures.md)

- [1.6 Billion Free Tokens Is a Compression Ratio, Not a Strategy](../articles/1-6-billion-free-tokens-is-a-compression-ratio-not-a.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/12) · [telegra.ph](https://telegra.ph/16-Billion-Free-Tokens-Is-a-Compression-Ratio-Not-a-Strategy-08-19)
- [AI Model Costs: Beyond Per-Token Pricing](../articles/ai-model-costs-beyond-per-token-pricing.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/20) · [telegra.ph](https://telegra.ph/Beyond-Token-Pricing-How-Indie-Devs-Should-Really-Evaluate-AI-Model-Costs-08-19)
- [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/66) · [telegra.ph](https://telegra.ph/Chinese-Models-Are-Not-2x-Cheaper-Once-Your-Agent-Starts-Caching-08-24)
- [Claude Code Can Model a Flange but Not a Freeform Surface: A Six-Step Handoff Checklist for Non-Code Agent Output](../articles/claude-code-can-model-a-flange-but-not-a-freeform-surface-a.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/72) · [telegra.ph](https://telegra.ph/Claude-Code-Can-Model-a-Flange-but-Not-a-Freeform-Surface-A-Six-Step-Handoff-Checklist-for-Non-Code-Agent-Output-09-15)
- [Claude Code and Codex for Office Automation](../articles/claude-code-and-codex-for-office-automation.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/59) · [telegra.ph](https://telegra.ph/Office-Automation-with-Claude-Code-and-Codex-08-23)
- [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/104) · [telegra.ph](https://telegra.ph/GPT-56-Sol-Costs-143-per-Run-Fable-5-Costs-905--and-Neither-Clears-50-on-Real-React-Tasks-12-03)
- [How Alibaba’s Open Code Review Slashed AI Code Review Costs by 90% — And What It Means for Independent Developers](../articles/how-alibaba-s-open-code-review-slashed-ai-code-review-costs.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/82) · [telegra.ph](https://telegra.ph/How-Alibabas-Open-Code-Review-Slashed-AI-Code-Review-Costs-by-90--And-What-It-Means-for-Independent-Developers-10-01)
- [How Chinese AI Agent Tools Leverage 1.6 Billion Free Tokens](../articles/how-chinese-ai-agent-tools-leverage-1-6-billion-free-tokens.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/10) · [telegra.ph](https://telegra.ph/How-Chinese-AI-Agent-Tools-Leverage-16-Billion-Free-Tokens-08-19)
- [How a Multi-Agent AI System Made $7,600 in 7 Days for Under $100 in API Costs](../articles/how-a-multi-agent-ai-system-made-7-600-in-7-days-for-under.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/83) · [telegra.ph](https://telegra.ph/How-a-Multi-Agent-AI-System-Made-7600-in-7-Days-for-Under-100-in-API-Costs-10-02)
- [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/109) · [telegra.ph](https://telegra.ph/I-Moved-My-Coding-Agent-Off-Claude-to-Chinese-Free-Tiers-Heres-What-the-Pricing-Pages-Dont-Tell-You-12-24)
- [I Ran DeepSeek V4-Pro and GLM-4-Flash in the Same Coding Agent. One Took 24 Minutes and Deployed Without Asking.](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/97) · [telegra.ph](https://telegra.ph/I-Ran-DeepSeek-V4-Pro-and-GLM-4-Flash-in-the-Same-Coding-Agent-One-Took-24-Minutes-and-Deployed-Without-Asking-11-24)
- [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/112) · [telegra.ph](https://telegra.ph/Self-Hosting-an-Open-LLM-Costs-10kMonth-Before-Your-First-User--Heres-the-Real-Math-12-29)
- [Shipping a SwiftUI App with AI: Where It Shines and Where It Crashes](../articles/shipping-a-swiftui-app-with-ai-where-it-shines-and-where-it.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/88) · [telegra.ph](https://telegra.ph/Shipping-a-SwiftUI-App-with-AI-Where-It-Shines-and-Where-It-Crashes-11-11)
- [Stop Hitting the 5-Hour Limit: Routing Your IDE’s AI Requests to Local Models](../articles/stop-hitting-the-5-hour-limit-routing-your-ide-s-ai.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/76) · [telegra.ph](https://telegra.ph/Stop-Hitting-the-5-Hour-Limit-Routing-Your-IDEs-AI-Requests-to-Local-Models-09-25)
- [The "10x Cheaper" Trap: How to Read AI Coding Costs](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/85) · [telegra.ph](https://telegra.ph/The-10x-Cheaper-Trap-How-to-Read-AI-Coding-Costs-11-07)
- [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/110) · [telegra.ph](https://telegra.ph/The-Hidden-Costs-of-Cheap-AI-Tokens-Why-Your-Bill-Might-Be-Higher-Than-You-Think-12-25)
- [The Hidden Costs of Over-Prompting in AI Coding: Lessons from Claude Code's Optimization](../articles/the-hidden-costs-of-over-prompting-in-ai-coding-lessons.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/74) · [telegra.ph](https://telegra.ph/The-Hidden-Costs-of-Over-Prompting-in-AI-Coding-Lessons-from-Claude-Codes-Optimization-09-17)
- [The Listed Price Is a Lie: What DeepSeek's Peak/Off-Peak Pricing, Rate-Limit Windows, and "Permanent" Credits Actually Cost Per Task](../articles/the-listed-price-is-a-lie-what-deepseek-s-peak-off-peak.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/89) · [telegra.ph](https://telegra.ph/The-Listed-Price-Is-a-Lie-What-DeepSeeks-PeakOff-Peak-Pricing-Rate-Limit-Windows-and-Permanent-Credits-Actually-Cost-Per-Task-11-13)
- [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/114) · [telegra.ph](https://telegra.ph/The-Same-Model-Costs-10x-Less-at-1201-PM--What-Chinese-LLM-Pricing-Pages-Dont-Tell-You-About-Coding-Agent-Bills-01-01)
- [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/96) · [telegra.ph](https://telegra.ph/The-Same-Model-Costs-2x-More-at-10am--Three-Pricing-Cliffs-That-Blow-Up-Your-Coding-Agents-Bill-11-23)
- [The Token Cost War: Why Price per Million Tokens Now Decides the AI Market](../articles/the-token-cost-war-why-price-per-million-tokens-now-decides.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/51) · [telegra.ph](https://telegra.ph/The-Token-Cost-War-Why-Price-per-Million-Tokens-Now-Decides-the-AI-Market-08-23)
- [This Open-Source Code Review Tool Beats Claude — With 1/9 the Tokens](../articles/this-open-source-code-review-tool-beats-claude-with-1-9-the.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/86) · [telegra.ph](https://telegra.ph/This-Open-Source-Code-Review-Tool-Beats-Claude--With-19-the-Tokens-11-07)
- [We Hit Product Hunt Top 5 and Got Zero Paying Customers. Reddit and LinkedIn Got Us Ten.](../articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/113) · [telegra.ph](https://telegra.ph/We-Hit-Product-Hunt-Top-5-and-Got-Zero-Paying-Customers-Reddit-and-LinkedIn-Got-Us-Ten-12-31)
- [What DeepSeek V4.1 Flash Really Costs Per Month: A Five-Step Checklist](../articles/what-deepseek-v4-1-flash-really-costs-per-month-a-five-step.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/87) · [telegra.ph](https://telegra.ph/What-DeepSeek-V41-Flash-Really-Costs-Per-Month-A-Five-Step-Checklist-11-10)
- [Why Stripping 80% of System Prompts Actually Improved Claude Code's Performance](../articles/why-stripping-80-of-system-prompts-actually-improved-claude.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/40) · [telegra.ph](https://telegra.ph/Why-Stripping-80-of-System-Prompts-Actually-Improved-Claude-Codes-Performance-08-21)

**A Claude price that looks wrong?** [Say which row](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=Claude&title=%5Bcorrection%5D+Claude) — the form already knows it is about Claude; you only have to say what the number is now. Every figure here is computed from a published catalog, so a wrong one is a bug, not an opinion.

**Did this answer it?** [A star](https://github.com/xyzs996/llm-api-pricing) on the repository is the whole ask — the data is CC BY and does not require starring.

---

[All write-ups](../README.md)
