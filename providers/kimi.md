# Kimi API pricing: what 9 models cost a coding agent

Every Kimi model in the catalog that has been ranked in an agent category, priced three ways — list, cache read, and what the two come to at the token mix an agent actually sends. Recomputed from the source catalog on **2027-01-01**.

**List price is not the bill.** A coding agent re-reads its context every step, so about 95.6% of the tokens it sends are cache reads — and how deep Kimi discounts a cache read decides the bill more than the number printed in the row. That discount is a vendor policy, not a per-model one, and no published rate card puts it next to the other vendors'.

## What Kimi charges per million tokens

9 Kimi models that have been ranked in an agent category of the Design Arena, read from [OpenRouter](https://openrouter.ai/models)'s public catalog on **2027-01-01**. Three prices per row: what the row lists, what a cache read costs, and what the two come to at the token mix a coding agent actually sends.

**Kimi does not have one cache-read rate — it has 8.** Across 9 rows the discount runs from 2.0% to 94.8% of that row's own input price. So a cheaper list price here can still be the dearer call once an agent starts caching, and no single discount figure describes this vendor. Repriced at a coding agent's mix, Kimi's list input price overstates what an agent pays by a median **3.6×** (range 0.8×–14.0×).

2 rows are marked `batch` — the batch entries the catalog lists separately. They are kept apart on purpose: folding them in would read as if a normal call cost half of what it does.

| $ / 1M at agent mix | $ in / 1M | $ cache read / 1M | $ out / 1M | Model | Context | Long-context step | Best agents rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **$0.0214** | $0.30 | $0.006 | $1.20 | [Kimi K3.2 Flash](https://openrouter.ai/moonshotai/kimi-k3.2-flash) | 1M | — | #6 pdf |
| **$0.127** | $0.372 | $0.10 | $5.583 | [Kimi K3.1 Pro](https://openrouter.ai/moonshotai/kimi-k3.1-pro:batch) `batch` | 1M | — | #1 python-pptxslides |
| **$0.1288** | $0.60 | $0.10 | $3.00 | [Kimi K2.5](https://openrouter.ai/moonshotai/kimi-k2.5) | 262K | — | #9 godotgamedev |
| **$0.1789** | $0.30 | $0.15 | $8.00 | [Kimi K3.1 Pro](https://openrouter.ai/moonshotai/kimi-k3.1-pro) | 1M | — | #1 python-pptxslides |
| **$0.1793** | $0.63 | $0.15 | $3.50 | [Kimi K2.7 Code](https://openrouter.ai/moonshotai/kimi-k2.7-code) | 262K | — | #10 htmlslides |
| **$0.1798** | $0.65 | $0.15 | $3.41 | [Kimi K2.6](https://openrouter.ai/moonshotai/kimi-k2.6) | 262K | — | #2 agentichtmlslides |
| **$0.228** | $0.192 | $0.182 | $15.90 | [Kimi K3](https://openrouter.ai/moonshotai/kimi-k3) | 1M | — | #3 htmlslides |
| **$0.3439** | $2.28 | $0.228 | $11.40 | [Kimi K3](https://openrouter.ai/moonshotai/kimi-k3:batch) `batch` | 1M | — | #3 htmlslides |
| **$0.4073** | $2.70 | $0.27 | $13.50 | [Kimi K3.1 Pro (TEE)](https://openrouter.ai/moonshotai/kimi-k3.1-pro:tee) | 1M | — | #1 python-pptxslides |

Cheapest Kimi row an agent can call normally is **Kimi K3.2 Flash** at $0.0214 per million; the dearest is $0.4073, 19× more. Both numbers exclude the `batch` rows above. Both are computed, not quoted — the arithmetic and the weights are in the JSON.


## Kimi against the other vendors, on the same arithmetic

Same catalog, same day, same token mix. The column that decides an agent's bill is not the list price — it is how deep that vendor discounts a cache read, because about 95.6% of what an agent sends is a cache read.

| Vendor | Rows | Cache read, % of its own input | List price overstates the agent bill by | Cheapest non-`batch` row at agent mix |
| --- | --- | --- | --- | --- |
| xiaomi | 1 | 0.8% | 18.4× | $0.0237 |
| DeepSeek | 7 | 1–27.8% | 11.2× | $0.0107 |
| tencent | 3 | 4.3–10% | 10.3× | $0.0033 |
| Gemini | 22 | 5–10% | 8.2× | $0.0769 |
| baidu | 1 | 10% | 6.8× | $0.0415 |
| Claude | 29 | 2.5–10% | 6.6× | $0.0151 |
| OpenAI | 13 | 5–10.4% | 6.5× | $0.2042 |
| Llama | 7 | 5–13.3% | 6.0× | $0.0539 |
| stepfun | 2 | 10–20% | 5.5× | $0.0497 |
| thinkingmachines | 3 | 10–22.5% | 5.3× | $0.0438 |
| reflection | 1 | 15.4% | 5.0× | $0.0517 |
| nvidia | 2 | 13.3–20% | 4.9× | $0.0266 |
| Grok | 8 | 15–25% | 4.2× | $0.2494 |
| Qwen | 4 | 10–20% | 4.2× | $0.05 |
| GLM | 15 | 15–98.8% | 4.1× | $0.0162 |
| MiniMax | 3 | 20% | 4.1× | $0.0731 |
| upstage | 1 | 20% | 4.1× | $0.0365 |
| **Kimi** | 9 | 2–94.8% | 3.6× | $0.0214 |

The spread in that fourth column is the whole point: DeepSeek at 11.2× against Kimi at 3.6×, across 7 and 9 rows. Two rows with the *same* list price, one from each, are not the same price to an agent — and no published rate card puts those two numbers next to each other.


[All models, every vendor, one table](../prices.md) · [Put your own token counts in](https://xyzs996.github.io/llm-cost-calculator/) · [JSON](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json) · [CSV](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv)

## What was written about Kimi while these were measured

17 figures in these field notes come from a sentence that names Kimi. These are quoted from the write-up, dated the day it went out — unlike the table above, they are **not** recomputed, so read each one as of its own date.

- **$3** — “Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50.” (2027-01-01) [→](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md)
- **$3** — “Kimi K3: $3 input and $15 output per million tokens.” (2026-12-25) [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$3** — “Kimi K3 at $3/$15 per million tokens delivers roughly 1/50th the cost of Anthropic's models for near-comparable agent performance — but its output price is also 50 times DeepSeek V4 Flash's.” (2026-12-25) [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$3 per million input tokens** — “While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation.” (2026-12-24) [→](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- **$3** — “A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1.” (2026-12-03) [→](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)
- **$0.87 per million output tokens** — “If you think in dollars, another data point puts DeepSeek V4 at $0.87 per million output tokens, against GLM-5.2 at $4.4 and Kimi K3 at $15, while a third puts V4-Flash at $0.028 per million tokens, which is an order of magnitude off the previous figures.” (2026-11-24) [→](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)
- **$0.87 per million tokens** — “In dollar terms the same source group puts DeepSeek V4 output at $0.87 per million tokens against GLM-5.2 at $4.4 and Kimi K3 at $15, which is the other half of why the cheap tier is where I start.” (2026-11-24) [→](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)
- **$3** — “Another framing: Kimi K3 at $3/$15 per million tokens against Fable 5 at $10/$50, with intelligence index scores of 59.7 and 62.1.” (2026-11-19) [→](../articles/running-deepseek-v4-pro-inside-claude-code-a-cost-and.md)
- **$15** — “Kimi K3 is $15.” (2026-11-19) [→](../articles/running-deepseek-v4-pro-inside-claude-code-a-cost-and.md)
- **$15** — “Kimi K3's $15 output price is expensive by Chinese standards — it only looks cheap next to Fable 5, where it lands under a third.” (2026-11-19) [→](../articles/running-deepseek-v4-pro-inside-claude-code-a-cost-and.md)
- **$3** — “Kimi K3 is often cited as a premium model, yet at $3 input / $15 output per million tokens its API cost is only 30% of Anthropic Fable 5's $10 / $50, while its intelligence index of 59.7 sits within 3 points of Fable 5's 62.1.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$15 per million output tokens** — “Kimi K3 charges $15 per million output tokens.” (2026-11-07) [→](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md)
- **$15 per million output tokens** — “Kimi K3 charges $15 per million output tokens, DeepSeek V4 at $0.87, and GLM-5.2 at $4.40—far below Anthropic Fable 5’s $50.” (2026-11-02) [→](../articles/this-open-source-code-review-tool-beats-claude-with-1-9-the.md)
- **10.00%** — “Kimi K2.6 has nineteen, 10.00% to 50.00%.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **$3,000** — “While we are here: budgeting a billion tokens at Kimi K3's list input predicts $3,000.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **$0.4525** — “Kimi K3 prices at $0.4525 effective.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)
- **60 percent** — “Microsoft's evaluation of Kimi K3 landed on a number that should change how you read a pricing page: about 60 percent of the cost difference between models comes from the thinking depth a task requires, not from the price per token.” (2026-08-05) [→](../articles/ai-model-costs-beyond-per-token-pricing.md)

[All 1292 figures, every kind](../figures.md)

- [AI Model Costs: Beyond Per-Token Pricing](../articles/ai-model-costs-beyond-per-token-pricing.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/20) · [telegra.ph](https://telegra.ph/Beyond-Token-Pricing-How-Indie-Devs-Should-Really-Evaluate-AI-Model-Costs-08-19)
- [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/66) · [telegra.ph](https://telegra.ph/Chinese-Models-Are-Not-2x-Cheaper-Once-Your-Agent-Starts-Caching-08-24)
- [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/104) · [telegra.ph](https://telegra.ph/GPT-56-Sol-Costs-143-per-Run-Fable-5-Costs-905--and-Neither-Clears-50-on-Real-React-Tasks-12-03)
- [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/109) · [telegra.ph](https://telegra.ph/I-Moved-My-Coding-Agent-Off-Claude-to-Chinese-Free-Tiers-Heres-What-the-Pricing-Pages-Dont-Tell-You-12-24)
- [I Ran DeepSeek V4-Pro and GLM-4-Flash in the Same Coding Agent. One Took 24 Minutes and Deployed Without Asking.](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/97) · [telegra.ph](https://telegra.ph/I-Ran-DeepSeek-V4-Pro-and-GLM-4-Flash-in-the-Same-Coding-Agent-One-Took-24-Minutes-and-Deployed-Without-Asking-11-24)
- [Running DeepSeek V4-Pro Inside Claude Code: A Cost-and-Failure Checklist for Cheap Chinese Coding Models](../articles/running-deepseek-v4-pro-inside-claude-code-a-cost-and.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/93) · [telegra.ph](https://telegra.ph/Running-DeepSeek-V4-Pro-Inside-Claude-Code-A-Cost-and-Failure-Checklist-for-Cheap-Chinese-Coding-Models-11-19)
- [The "10x Cheaper" Trap: How to Read AI Coding Costs](../articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/85) · [telegra.ph](https://telegra.ph/The-10x-Cheaper-Trap-How-to-Read-AI-Coding-Costs-11-07)
- [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/110) · [telegra.ph](https://telegra.ph/The-Hidden-Costs-of-Cheap-AI-Tokens-Why-Your-Bill-Might-Be-Higher-Than-You-Think-12-25)
- [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](../articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/114) · [telegra.ph](https://telegra.ph/The-Same-Model-Costs-10x-Less-at-1201-PM--What-Chinese-LLM-Pricing-Pages-Dont-Tell-You-About-Coding-Agent-Bills-01-01)
- [This Open-Source Code Review Tool Beats Claude — With 1/9 the Tokens](../articles/this-open-source-code-review-tool-beats-claude-with-1-9-the.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/86) · [telegra.ph](https://telegra.ph/This-Open-Source-Code-Review-Tool-Beats-Claude--With-19-the-Tokens-11-07)

**A Kimi price that looks wrong?** [Say which row](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=Kimi&title=%5Bcorrection%5D+Kimi) — the form already knows it is about Kimi; you only have to say what the number is now. Every figure here is computed from a published catalog, so a wrong one is a bug, not an opinion.

**Did this answer it?** [A star](https://github.com/xyzs996/llm-api-pricing) on the repository is the whole ask — the data is CC BY and does not require starring.

---

[All write-ups](../README.md)
