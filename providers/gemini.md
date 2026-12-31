# Gemini API pricing: what 22 models cost a coding agent

Every Gemini model in the catalog that has been ranked in an agent category, priced three ways — list, cache read, and what the two come to at the token mix an agent actually sends. Recomputed from the source catalog on **2026-12-31**.

**List price is not the bill.** A coding agent re-reads its context every step, so about 95.6% of the tokens it sends are cache reads — and how deep Gemini discounts a cache read decides the bill more than the number printed in the row. That discount is a vendor policy, not a per-model one, and no published rate card puts it next to the other vendors'.

## What Gemini charges per million tokens

22 Gemini models that have been ranked in an agent category of the Design Arena, read from [OpenRouter](https://openrouter.ai/models)'s public catalog on **2026-12-31**. Three prices per row: what the row lists, what a cache read costs, and what the two come to at the token mix a coding agent actually sends.

**Gemini does not have one cache-read rate — it has 2.** Across 20 rows the discount runs from 5.0% to 10.0% of that row's own input price (5%, 10%). So a cheaper list price here can still be the dearer call once an agent starts caching, and no single discount figure describes this vendor. Repriced at a coding agent's mix, Gemini's list input price overstates what an agent pays by a median **8.2×** (range 6.5×–9.7×).

⚠ **2 of these 22 rows publish no cache-read price at all** (`Gemini 3 Flash Preview`, `Gemini 3.1 Pro Preview`), so the agent-mix column is empty for them. That is not a zero and not a discount — it is a number the catalog does not carry, and filling it in with the list input price would make those rows look five to six times dearer than they are.

**2 of these 22 rows cost more than the price in their own row once the prompt is long enough.** The threshold reprices *every* token in the request, including the ones under it, so one token over the line roughly doubles the call. The thresholds are in the table.

11 rows are marked `batch` — the batch entries the catalog lists separately. They are kept apart on purpose: folding them in would read as if a normal call cost half of what it does.

| $ / 1M at agent mix | $ in / 1M | $ cache read / 1M | $ out / 1M | Model | Context | Long-context step | Best agents rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **$0.0566** | $0.375 | $0.0375 | $1.875 | [Gemini 3.6 Flash](https://openrouter.ai/google/gemini-3.6-flash:batch) `batch` | 1M | — | #16 agenticgamedev |
| **$0.0566** | $0.375 | $0.0375 | $1.875 | [Gemini 3.7 Flash](https://openrouter.ai/google/gemini-3.7-flash:batch) `batch` | 1M | — | #7 agenticgamedev |
| **$0.0566** | $0.375 | $0.0375 | $1.875 | [Gemini 3.8 Flash](https://openrouter.ai/google/gemini-3.8-flash:batch) `batch` | 1M | — | #15 godotgamedev |
| **$0.0769** | $0.50 | $0.05 | $3.00 | [Gemini 3 Flash Preview](https://openrouter.ai/google/gemini-3-flash-preview) | 1M | — | #8 agenticslides |
| **$0.0773** | $0.75 | $0.0375 | $3.75 | [Gemini 4 Hydrogen](https://openrouter.ai/google/gemini-4-hydrogen:batch) `batch` | 1M | — | #8 blender3d |
| **$0.0773** | $0.75 | $0.0375 | $3.75 | [Gemini Helium](https://openrouter.ai/google/gemini-helium:batch) `batch` | 1M | — | #2 webapps |
| **$0.1131** | $0.75 | $0.075 | $3.75 | [Gemini 3.6 Flash](https://openrouter.ai/google/gemini-3.6-flash) | 1M | — | #16 agenticgamedev |
| **$0.1131** | $0.75 | $0.075 | $3.75 | [Gemini 3.7 Flash](https://openrouter.ai/google/gemini-3.7-flash) | 1M | — | #7 agenticgamedev |
| **$0.1153** | $0.75 | $0.075 | $4.50 | [Gemini 3.5 Flash](https://openrouter.ai/google/gemini-3.5-flash:batch) `batch` | 1M | — | #2 agenticslides(python-pptx) |
| **$0.1244** | $0.825 | $0.0825 | $4.125 | [Gemini 3.8 Flash](https://openrouter.ai/google/gemini-3.8-flash) | 1M | — | #15 godotgamedev |
| **$0.1545** | $1.50 | $0.075 | $7.50 | [Gemini 4 Hydrogen](https://openrouter.ai/google/gemini-4-hydrogen) | 1M | — | #8 blender3d |
| **$0.1545** | $1.50 | $0.075 | $7.50 | [Gemini 4 Neon](https://openrouter.ai/google/gemini-4-neon:batch) `batch` | 1M | — | #1 codeart |
| **$0.1545** | $1.50 | $0.075 | $7.50 | [Gemini Helium](https://openrouter.ai/google/gemini-helium) | 1M | — | #2 webapps |
| **$0.206** | $2.00 | $0.10 | $10.00 | [Gemini 4 Argon](https://openrouter.ai/google/gemini-4-argon:batch) `batch` | 1M | — | #1 agenticgamedev |
| **$0.206** | $2.00 | $0.10 | $10.00 | [Gemini 4 Carbon](https://openrouter.ai/google/gemini-4-carbon:batch) `batch` | 1M | — | #1 pdf |
| **$0.2306** | $1.50 | $0.15 | $9.00 | [Gemini 3.5 Flash](https://openrouter.ai/google/gemini-3.5-flash) | 1M | — | #2 agenticslides(python-pptx) |
| **$0.3075** | $2.00 | $0.20 | $12.00 | [Gemini 3.1 Pro Preview](https://openrouter.ai/google/gemini-3.1-pro-preview) | 1M | $4.00 past 200k | #4 agentichtmlslides |
| **$0.3091** | $3.00 | $0.15 | $15.00 | [Gemini 4 Neon](https://openrouter.ai/google/gemini-4-neon) | 1M | — | #1 codeart |
| **$0.4121** | $4.00 | $0.20 | $20.00 | [Gemini 4 Argon](https://openrouter.ai/google/gemini-4-argon) | 1M | — | #1 agenticgamedev |
| **$0.4121** | $4.00 | $0.20 | $20.00 | [Gemini 4 Carbon](https://openrouter.ai/google/gemini-4-carbon) | 1M | — | #1 pdf |
| — | $0.25 | — | $1.50 | [Gemini 3 Flash Preview](https://openrouter.ai/google/gemini-3-flash-preview:batch) `batch` | 1M | — | #8 agenticslides |
| — | $1.00 | — | $6.00 | [Gemini 3.1 Pro Preview](https://openrouter.ai/google/gemini-3.1-pro-preview:batch) `batch` | 1M | $2.00 past 200k | #4 agentichtmlslides |

Cheapest Gemini row an agent can call normally is **Gemini 3 Flash Preview** at $0.0769 per million; the dearest is $0.4121, 5× more. Both numbers exclude the `batch` rows above. Both are computed, not quoted — the arithmetic and the weights are in the JSON.


## Gemini against the other vendors, on the same arithmetic

Same catalog, same day, same token mix. The column that decides an agent's bill is not the list price — it is how deep that vendor discounts a cache read, because about 95.6% of what an agent sends is a cache read.

| Vendor | Rows | Cache read, % of its own input | List price overstates the agent bill by | Cheapest non-`batch` row at agent mix |
| --- | --- | --- | --- | --- |
| xiaomi | 1 | 0.8% | 18.4× | $0.0237 |
| DeepSeek | 7 | 1–27.8% | 11.2× | $0.0107 |
| tencent | 3 | 4.3–10% | 10.3× | $0.0033 |
| **Gemini** | 22 | 5–10% | 8.2× | $0.0769 |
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
| GLM | 14 | 15–98.8% | 4.1× | $0.0162 |
| MiniMax | 3 | 20% | 4.1× | $0.0731 |
| upstage | 1 | 20% | 4.1× | $0.0365 |
| Kimi | 8 | 10–94.8% | 3.6× | $0.1288 |

The spread in that fourth column is the whole point: DeepSeek at 11.2× against Kimi at 3.6×, across 7 and 8 rows. Two rows with the *same* list price, one from each, are not the same price to an agent — and no published rate card puts those two numbers next to each other.


[All models, every vendor, one table](../prices.md) · [Put your own token counts in](https://xyzs996.github.io/llm-cost-calculator/) · [JSON](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json) · [CSV](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv)

## What was written about Gemini while these were measured

2 figures in these field notes come from a sentence that names Gemini. These are quoted from the write-up, dated the day it went out — unlike the table above, they are **not** recomputed, so read each one as of its own date.

- **$462.60** — “On a writing task where Claude Fable 5.2 and Gemini 4 Carbon both scored 99/100, the monthly API bills came to $462.60 and $116.10 — roughly a 4x gap.” (2026-11-23) [→](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md)
- **$0.0566** — “Gemini 3.7 Flash is the cheapest of the 40 at $0.0566 effective, and DeepSeek V4 Pro sits right next to it — a fact that turned out to be the loose thread in this whole piece.” (2026-08-24) [→](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)

[All 1264 figures, every kind](../figures.md)

- [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/66) · [telegra.ph](https://telegra.ph/Chinese-Models-Are-Not-2x-Cheaper-Once-Your-Agent-Starts-Caching-08-24)
- [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](../articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.md) · [reply box](https://github.com/xyzs996/llm-api-pricing/discussions/96) · [telegra.ph](https://telegra.ph/The-Same-Model-Costs-2x-More-at-10am--Three-Pricing-Cliffs-That-Blow-Up-Your-Coding-Agents-Bill-11-23)

**A Gemini price that looks wrong?** [Say which row](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=Gemini&title=%5Bcorrection%5D+Gemini) — the form already knows it is about Gemini; you only have to say what the number is now. Every figure here is computed from a published catalog, so a wrong one is a bug, not an opinion.

**Did this answer it?** [A star](https://github.com/xyzs996/llm-api-pricing) on the repository is the whole ask — the data is CC BY and does not require starring.

---

[All write-ups](../README.md)
