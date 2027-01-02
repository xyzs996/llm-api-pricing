# What a coding-agent model costs, next to how it ranks

132 models that have been ranked in an agent category of the
Design Arena, with what each one lists per million tokens. Read from
[OpenRouter](https://openrouter.ai/models)'s public catalog on **2027-01-02**.

**List price is not your bill, and here is by how much.** A coding
agent re-reads its context on every step, so about **95.6% of the
tokens it sends are cache reads** — priced at a fraction of the
list input price that every other pricing table sorts by. Repriced
at that mix, the list input price overstates what an agent actually
pays by a median **6.6×** (range 0.8×–18.4× across the
126 rows where it can be computed).

**The ranking barely moves; the bill does.** 7 of
the 10 cheapest by list price are still in the cheapest 10 repriced,
and the spread from cheapest to dearest is 462× repriced against 435× by list price. So list price tells you
*which* model is cheap and lies about *what you will pay* — and the
0.8×–18.4× spread in that multiple is what actually
separates two models whose list prices look identical.

That 95.6% is **one person's measurement of one coding agent** ([8.04B tokens, 2026-05-16](https://gist.github.com/hungson175/91147b729afdf9fd691342359265731b)), not an industry figure — it is simply the only public measurement we could find. 126 of these rows publish a cached-input price, so the weights ship in the JSON: recompute with your own mix. Cache-*write* prices are not in the catalog, so that 2.7% of tokens is folded into the cache-miss share, which understates cost by roughly 0.7%.

**22 of the 132 rows below cost more than the price in their own row, and the trigger is how long your prompt is.** Once a prompt is past the threshold, every token in that request bills at the higher rate — including the tokens before the threshold. It is a cliff, not a tier, so a request one token over the line costs about double a request one token under it. The thresholds in this table are 100k and 200k and 256k and 272k prompt tokens.

The counter-intuitive part is that **the bigger the advertised context window, the smaller the share of it that the advertised price covers.** `anthropic/claude-haiku-5.5:batch` advertises 1 000k of context at $0.05 per million input, but the price steps to $0.25 (5.0×) at 100k — so **90% of that window is billed at the higher number**, not the one in the row. The highest-ranked agent model here, `openai/gpt-6.3-astra:batch` (rank 1 in `androidnative`), carries the same cliff at 272k.

That matters more for agents than for chat: an agent that has read a repository is over the line on most turns, so the higher number is the normal price and the row price is the exception. Both numbers are in `long_input_per_million` and `long_context_from` in the JSON and CSV. Source is the same catalog as every other column — the `pricing.overrides` array, which most published price tables drop.

## Same number, opposite answer

**Where exactly the line falls is not the same for every vendor, and the tables that publish these thresholds print one number for all of them.** Google and xAI both put the step at 200,000 prompt tokens, and they disagree about that token: a prompt of exactly 200,000 bills at the *cheap* rate on Google and at the *expensive* rate on xAI. Same number, opposite answer — the same prompt is under the line at one vendor and over it at the other. The other threshold in this table is a different number entirely, so nothing here carries over to it: OpenAI steps only above 272,000. Each of these was read off the vendor's own page rather than a catalog: [Google](https://ai.google.dev/gemini-api/docs/pricing) puts it in a sentence — “$2.00, prompts <= 200k tokens $4.00, prompts > 200k tokens” (read 2026-08-22); [xAI](https://docs.x.ai/docs/models) puts it in a sentence — “requests whose prompt reaches the listed token threshold” (read 2026-08-22); [OpenAI](https://developers.openai.com/api/docs/models/gpt-5.4) puts it in a sentence — “prompts with >272K input tokens are priced at 2x input and 1.5x output for the full session” (read 2026-08-22), while [the same vendor's own pricing page](https://developers.openai.com/api/docs/pricing) carries both readings at once — “gpt-5.4 (<272K context length)” and “≤272K input tokens” (a row label and the tooltip on the column heading above it, on one page, on opposite sides of that one token, read 2026-08-22).

**One row here was checked against its vendor's own page, and it is wrong in every column and nearly right in the one that matters.** `deepseek/deepseek-v4-pro` is quoted from the catalog at $1.30 in and $0.10 cache-read. Calling `deepseek-v4-pro` direct, per [DeepSeek's pricing page](https://api-docs.deepseek.com/quick_start/pricing/) read 2026-08-23, the input price is **0.5× higher** off-peak and **1.0× higher** at peak — but the cache-read price is **4.5× *lower*** at the vendor off-peak. The two errors point in opposite directions, and because 95.6% of an agent's tokens are cache reads they very nearly cancel: $0.0536 per million at the vendor off-peak against $0.1561 for the catalog row, **34% of each other**. At peak they do not cancel — $0.1073, or 0.7× the catalog row.

So the headline list price on that row is off by a factor of 0.5 and the number an agent actually pays is off by 66% — in opposite directions, off-peak only. The giveaway that these are two different price lists is the ratio: the catalog lists output at exactly 2× input, DeepSeek charges 3×, and a vendor does not change that ratio per reseller. Peak is `01:00-04:00 UTC` and `06:00-10:00 UTC`; from 00:00 on 2026-08-23 Asia/Shanghai — 2026-08-22 16:00 UTC — weekends bill off-peak all day, and that weekend is bounded where the vendor says, not in UTC: it runs from 16:00 UTC Friday to 16:00 UTC Sunday. The English pricing page attaches `UTC` to the hours and leaves the weekday unqualified — *Monday through Friday* — while the Chinese page reads 北京时间周一至周五, the weekday in Beijing time. Both were re-read on 2026-08-23. That is where the eight-hour offset comes from, and why this table follows the Chinese wording. Both peak windows sit clear of the hours those two readings disagree over, so reading the weekday off the UTC clock lands on the right band today and starts lying the day the windows move — we checked rather than assumed, and it is a trap, not a leak. Two numbers a day and two sets a week, which no single scalar in any catalog, this one included, can carry.

**Of the 132 rows in this table, 1 was checked this way.** The other 131 are quoted from the catalog and not re-verified against their vendors; we are not claiming they are wrong, only that we have not looked.

**2 of the 3 models we checked against the vendor's own page are not in this table at all.** DeepSeek sells `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp`; the catalog carries neither. A table that is wrong about a price hands you a number you can argue with — the row above is off by a factor of 0.5 and we caught it by dividing. A table that has never heard of a model hands you a clean empty instead, and code that looks a price up by exact model id turns that empty into a confident $0.00 in the same column as real costs, which is the harder failure to see because nothing looks broken ([one such tool, found this way](https://github.com/JPHutchins/code-review/issues/221)). The vendor prices these two identically today, so a tool that folded the longer name onto the shorter one would happen to be right — that is today's luck, not a rule, and nothing on the vendor's page undertakes to keep it true. Both are in the JSON under `vendor_checked`, flagged `in_catalog: false`, carrying the same peak windows and the same two UTC weekend edges as the row above.

Rows marked `batch` are the batch entries the catalog lists
separately — kept apart on purpose, because folding them in would
read as if a normal call cost half of what it does.

**The rank is the best one that model holds in any *agents* category,
and the category is in the table** so you can check it rather than
take our word for it. A rank without its category is unverifiable.

[JSON](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json) · [CSV](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv) · CC BY 4.0 · re-read daily

| $ / 1M at agent mix | $ in / 1M | $ out / 1M | Model | Context | Best agents rank | Written up |
| --- | --- | --- | --- | --- | --- | --- |
| **$0.0033** | $0.035 | $0.1405 | [Hy4.1 flash](https://openrouter.ai/tencent/hy4.1-flash) | 1M | #22 fullstack |  |
| **$0.0046** | $0.035 | $0.149 | [DeepSeek V4.1 Flash 1017](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017:batch) `batch` | 1M | #14 spreadsheet |  |
| **$0.0074** | $0.05 | $0.20 | [Solar Mini 4](https://openrouter.ai/upstage/solar-mini4) | 524K | #52 pdf |  |
| **$0.0075** | $0.05 | $0.25 | [Claude Haiku 5.5](https://openrouter.ai/anthropic/claude-haiku-5.5:batch) `batch` | 1M | #21 spreadsheet |  |
| **$0.0097** | $0.023 | $0.068 | [GLM 5.3 Flash](https://openrouter.ai/z-ai/glm-5.3-flash:batch) `batch` | 1M | #31 pdf | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.0107** | $0.15 | $0.60 | [DeepSeek V4.1 Flash 1214](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214) | 1M | #5 codetovideo |  |
| **$0.0131** | $0.04 | $0.30 | [DeepSeek V4.1 Flash 1017](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017) | 1M | #14 spreadsheet |  |
| **$0.0137** | $0.21 | $1.10 | [DeepSeek V4.1 Flash 1214 (TEE)](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214:tee) | 1M | #5 codetovideo |  |
| **$0.0151** | $0.10 | $0.50 | [Claude Haiku 5.5](https://openrouter.ai/anthropic/claude-haiku-5.5) | 1M | #21 spreadsheet |  |
| **$0.0162** | $0.08 | $0.50 | [GLM 5.3 Flash (TEE)](https://openrouter.ai/z-ai/glm-5.3-flash:tee) | 1M | #31 pdf |  |
| **$0.0181** | $0.075 | $0.25 | [GLM 5.3 Flash](https://openrouter.ai/z-ai/glm-5.3-flash) | 1M | #31 pdf | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.0214** | $0.30 | $1.20 | [DeepSeek V4.1 Flash 1017 (TEE)](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017:tee) | 1M | #14 spreadsheet |  |
| **$0.0214** | $0.30 | $1.20 | [Kimi K3.2 Flash](https://openrouter.ai/moonshotai/kimi-k3.2-flash) | 1M | #4 mobileapps |  |
| **$0.0237** | $0.435 | $0.87 | [MiMo-V2.6-Pro](https://openrouter.ai/xiaomi/mimo-v2.6-pro) | 1M | #21 webapps | [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html) |
| **$0.0266** | $0.15 | $0.47 | [Nemotron 3.5 Super VL](https://openrouter.ai/nvidia/nemotron-3.5-super-vl) | 1M | #39 codetovideo |  |
| **$0.0365** | $0.15 | $0.60 | [Solar Pro 4](https://openrouter.ai/upstage/solar-pro4) | 524K | #53 webapps |  |
| **$0.0407** | $0.417 | $1.2505 | [Hy4](https://openrouter.ai/tencent/hy4) | 1M | #9 spreadsheet |  |
| **$0.0415** | $0.28 | $1.13 | [ERNIE-5.5-Flash-Preview](https://openrouter.ai/baidu/ernie-5.5-flash-preview) | 1M | #36 pdf |  |
| **$0.0432** | $0.24 | $0.96 | [Muse Glimmer 30B](https://openrouter.ai/meta/muse-glimmer-30b:batch) `batch` | 131K | #41 codetovideo |  |
| **$0.0438** | $0.30 | $1.00 | [Inkling 2 Small (TEE)](https://openrouter.ai/thinkingmachines/inkling-2-small:tee) | 524K | #5 spreadsheet |  |
| **$0.0497** | $0.20 | $1.15 | [Step 3.7 Flash](https://openrouter.ai/stepfun/step-3.7-flash) | 256K | #40 codetovideo |  |
| **$0.05** | $0.325 | $1.95 | [Qwen3.6 Plus](https://openrouter.ai/qwen/qwen3.6-plus) | 1M | #38 codetovideo |  |
| **$0.0517** | $0.26 | $1.00 | [Beam 1.0 501B A23B](https://openrouter.ai/reflection/beam-1.0-501b-a23b) | 1M | #37 spreadsheet |  |
| **$0.0539** | $0.30 | $1.20 | [Muse Glimmer 30B](https://openrouter.ai/meta/muse-glimmer-30b) | 131K | #41 codetovideo |  |
| **$0.0545** | $0.224 | $0.88 | [MiniMax M3](https://openrouter.ai/minimax/minimax-m3:batch) `batch` | 524K | #12 htmlslides | [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](https://spectracodeai.com/articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.html) |
| **$0.0703** | $0.065 | $5.20 | [GLM 5.2](https://openrouter.ai/z-ai/glm-5.2) | 1M | #9 agenticgamedev | [Bypass Codex Rate Limits: The Local Proxy Path to 70% Cost Savings](https://spectracodeai.com/articles/bypass-codex-rate-limits-the-local-proxy-path-to-70-cost.html) |
| **$0.0731** | $0.30 | $1.20 | [MiniMax M3](https://openrouter.ai/minimax/minimax-m3) | 1M | #12 htmlslides | [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](https://spectracodeai.com/articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.html) |
| **$0.0731** | $0.30 | $1.20 | [Nemotron 3 Ultra](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b) | 262K | #25 spreadsheet |  |
| **$0.0734** | $0.28 | $1.249 | [GLM 5.3](https://openrouter.ai/z-ai/glm-5.3:batch) `batch` | 1M | #7 fullstack | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.0769** | $0.50 | $3.00 | [Gemini 3 Flash Preview](https://openrouter.ai/google/gemini-3-flash-preview) | 1M | #8 agenticslides |  |
| **$0.0773** | $0.75 | $3.75 | [Gemini 4 Hydrogen](https://openrouter.ai/google/gemini-4-hydrogen:batch) `batch` | 1M | #9 blender3d |  |
| **$0.0773** | $0.75 | $3.75 | [Gemini Helium](https://openrouter.ai/google/gemini-helium:batch) `batch` | 1M | #3 codetovideo |  |
| **$0.0779** | $0.32 | $1.28 | [Qwen3.7 Plus](https://openrouter.ai/qwen/qwen3.7-plus) | 1M | #6 spreadsheet |  |
| **$0.0808** | $0.0774 | $1.554 | [GLM 5.3](https://openrouter.ai/z-ai/glm-5.3) | 1M | #7 fullstack | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.0888** | $0.60 | $2.40 | [Hy4.1 flash (TEE)](https://openrouter.ai/tencent/hy4.1-flash:tee) | 1M | #22 fullstack |  |
| **$0.0979** | $0.40 | $1.75 | [GLM 4.7](https://openrouter.ai/z-ai/glm-4.7) | 202K | #38 godotgamedev |  |
| **$0.103** | $1.00 | $5.00 | [Claude Sonnet 5.5](https://openrouter.ai/anthropic/claude-sonnet-5.5:batch) `batch` | 1M | #6 androidnative |  |
| **$0.103** | $1.00 | $5.00 | [Claude Sonnet 5.6](https://openrouter.ai/anthropic/claude-sonnet-5.6:batch) `batch` | 1M | #3 godotgamedev |  |
| **$0.103** | $1.00 | $5.00 | [GPT-6.1 Sol](https://openrouter.ai/openai/gpt-6.1-sol:batch) `batch` | 1.1M | #10 blender3d | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.1131** | $0.75 | $3.75 | [Gemini 3.6 Flash](https://openrouter.ai/google/gemini-3.6-flash:batch) `batch` | 1M | #16 agenticgamedev |  |
| **$0.1131** | $0.75 | $3.75 | [Gemini 3.7 Flash](https://openrouter.ai/google/gemini-3.7-flash:batch) `batch` | 1M | #7 agenticgamedev | [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](https://spectracodeai.com/articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.html) |
| **$0.1131** | $0.75 | $3.75 | [Gemini 3.8 Flash](https://openrouter.ai/google/gemini-3.8-flash:batch) `batch` | 1M | #15 godotgamedev |  |
| **$0.1153** | $0.75 | $4.50 | [Gemini 3.5 Flash](https://openrouter.ai/google/gemini-3.5-flash:batch) `batch` | 1M | #2 agenticslides(python-pptx) |  |
| **$0.1218** | $0.50 | $2.00 | [GLM 4.6](https://openrouter.ai/z-ai/glm-4.6) | 202K | #16 godotgamedev |  |
| **$0.127** | $0.372 | $5.583 | [Kimi K3.1 Pro](https://openrouter.ai/moonshotai/kimi-k3.1-pro:batch) `batch` | 1M | #7 spreadsheet |  |
| **$0.1288** | $0.60 | $3.00 | [Kimi K2.5](https://openrouter.ai/moonshotai/kimi-k2.5) | 262K | #9 godotgamedev |  |
| **$0.1396** | $0.875 | $7.00 | [GPT-5.2](https://openrouter.ai/openai/gpt-5.2:batch) `batch` | 400K | #24 godotgamedev |  |
| **$0.1442** | $1.00 | $2.70 | [Step 5](https://openrouter.ai/stepfun/step-5) | 1M | #15 mobileapps | [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html) |
| **$0.1448** | $0.60 | $1.92 | [GLM 5](https://openrouter.ai/z-ai/glm-5) | 204K | #20 htmlslides |  |
| **$0.1508** | $1.00 | $5.00 | [Claude Sonnet 5](https://openrouter.ai/anthropic/claude-sonnet-5:batch) `batch` | 1M | #6 htmlslides | [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](https://spectracodeai.com/articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.html) |
| **$0.1545** | $1.50 | $7.50 | [Gemini 4 Hydrogen](https://openrouter.ai/google/gemini-4-hydrogen) | 1M | #9 blender3d |  |
| **$0.1545** | $1.50 | $7.50 | [Gemini 4 Neon](https://openrouter.ai/google/gemini-4-neon:batch) `batch` | 1M | #1 codeart |  |
| **$0.1545** | $1.50 | $7.50 | [Gemini Helium](https://openrouter.ai/google/gemini-helium) | 1M | #3 codetovideo |  |
| **$0.1561** | $1.30 | $2.60 | [DeepSeek V4 Pro 0423](https://openrouter.ai/deepseek/deepseek-v4-pro) | 1M | #37 godotgamedev |  |
| **$0.1789** | $0.30 | $8.00 | [Kimi K3.1 Pro](https://openrouter.ai/moonshotai/kimi-k3.1-pro) | 1M | #7 spreadsheet |  |
| **$0.1793** | $0.63 | $3.50 | [Kimi K2.7 Code](https://openrouter.ai/moonshotai/kimi-k2.7-code) | 262K | #10 htmlslides |  |
| **$0.1798** | $0.65 | $3.41 | [Kimi K2.6](https://openrouter.ai/moonshotai/kimi-k2.6) | 262K | #2 agentichtmlslides | [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](https://spectracodeai.com/articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.html) |
| **$0.1922** | $1.25 | $7.50 | [GPT-5.4](https://openrouter.ai/openai/gpt-5.4:batch) `batch` | 1.1M | #27 godotgamedev |  |
| **$0.1995** | $1.00 | $2.00 | [Grok 4.3](https://openrouter.ai/x-ai/grok-4.3:batch) `batch` | 1M | #8 pptxslides |  |
| **$0.2042** | $1.25 | $10.00 | [GPT-5.1-Codex](https://openrouter.ai/openai/gpt-5.1-codex) | 400K | #34 mobileapps |  |
| **$0.206** | $2.00 | $10.00 | [Claude Opus 5.5](https://openrouter.ai/anthropic/claude-opus-5.5:batch) `batch` | 1M | #2 androidnative | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.206** | $2.00 | $10.00 | [Claude Opus 5.6](https://openrouter.ai/anthropic/claude-opus-5.6:batch) `batch` | 1M | #1 webapps |  |
| **$0.206** | $2.00 | $10.00 | [Claude Sonnet 5.5](https://openrouter.ai/anthropic/claude-sonnet-5.5) | 1M | #6 androidnative |  |
| **$0.206** | $2.00 | $10.00 | [Claude Sonnet 5.6](https://openrouter.ai/anthropic/claude-sonnet-5.6) | 1M | #3 godotgamedev |  |
| **$0.206** | $2.00 | $10.00 | [Gemini 4 Argon](https://openrouter.ai/google/gemini-4-argon:batch) `batch` | 1M | #1 agenticgamedev |  |
| **$0.206** | $2.00 | $10.00 | [Gemini 4 Carbon](https://openrouter.ai/google/gemini-4-carbon:batch) `batch` | 1M | #1 pdf | [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html) |
| **$0.206** | $2.00 | $10.00 | [GPT-6.1 Sol](https://openrouter.ai/openai/gpt-6.1-sol) | 1.1M | #10 blender3d | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.2067** | $1.25 | $4.25 | [Muse Spark 1.1](https://openrouter.ai/meta/muse-spark-1.1) | 1M | #11 htmlslides | [1.6 Billion Free Tokens Is a Compression Ratio, Not a Strategy](https://spectracodeai.com/articles/1-6-billion-free-tokens-is-a-compression-ratio-not-a.html) |
| **$0.2067** | $1.25 | $4.25 | [Muse Spark 1.2](https://openrouter.ai/meta/muse-spark-1.2) | 1M | #14 agenticgamedev |  |
| **$0.2067** | $1.25 | $4.25 | [Muse Spark 1.3](https://openrouter.ai/meta/muse-spark-1.3) | 1M | #11 androidnative |  |
| **$0.2067** | $1.25 | $4.25 | [Muse Spark Open](https://openrouter.ai/meta/muse-spark-open) | 1M | #37 codetovideo |  |
| **$0.2263** | $1.50 | $7.50 | [Claude Sonnet 4.6](https://openrouter.ai/anthropic/claude-sonnet-4.6:batch) `batch` | 1M | #8 godotgamedev |  |
| **$0.2263** | $1.50 | $7.50 | [Gemini 3.6 Flash](https://openrouter.ai/google/gemini-3.6-flash) | 1M | #16 agenticgamedev |  |
| **$0.2263** | $1.50 | $7.50 | [Gemini 3.7 Flash](https://openrouter.ai/google/gemini-3.7-flash) | 1M | #7 agenticgamedev | [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](https://spectracodeai.com/articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.html) |
| **$0.228** | $0.192 | $15.90 | [Kimi K3](https://openrouter.ai/moonshotai/kimi-k3) | 1M | #3 htmlslides | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.2306** | $1.50 | $9.00 | [Gemini 3.5 Flash](https://openrouter.ai/google/gemini-3.5-flash) | 1M | #2 agenticslides(python-pptx) |  |
| **$0.2489** | $1.65 | $8.25 | [Gemini 3.8 Flash](https://openrouter.ai/google/gemini-3.8-flash) | 1M | #15 godotgamedev |  |
| **$0.2494** | $1.25 | $2.50 | [Grok 4.20](https://openrouter.ai/x-ai/grok-4.20) | 2M | #8 htmlslides |  |
| **$0.2494** | $1.25 | $2.50 | [Grok 4.3](https://openrouter.ai/x-ai/grok-4.3) | 1M | #8 pptxslides |  |
| **$0.2792** | $1.75 | $14.00 | [GPT-5.2](https://openrouter.ai/openai/gpt-5.2) | 400K | #24 godotgamedev |  |
| **$0.2792** | $1.75 | $14.00 | [GPT-5.2-Codex](https://openrouter.ai/openai/gpt-5.2-codex) | 400K | #22 androidnative |  |
| **$0.2792** | $1.75 | $14.00 | [GPT-5.3-Codex](https://openrouter.ai/openai/gpt-5.3-codex) | 400K | #30 godotgamedev |  |
| **$0.29** | $1.20 | $4.00 | [GLM 5V Turbo](https://openrouter.ai/z-ai/glm-5v-turbo) | 202K | #5 agenticslides |  |
| **$0.3017** | $2.00 | $10.00 | [Claude Sonnet 5](https://openrouter.ai/anthropic/claude-sonnet-5) | 1M | #6 htmlslides | [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](https://spectracodeai.com/articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.html) |
| **$0.3075** | $2.00 | $12.00 | [Gemini 3.1 Pro Preview](https://openrouter.ai/google/gemini-3.1-pro-preview) | 1M | #4 agentichtmlslides |  |
| **$0.3091** | $3.00 | $15.00 | [Gemini 4 Neon](https://openrouter.ai/google/gemini-4-neon) | 1M | #1 codeart |  |
| **$0.3164** | $4.00 | $20.00 | [Claude Fable 5.2](https://openrouter.ai/anthropic/claude-fable-5.2:batch) `batch` | 1M | #1 python-pptxslides | [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html) |
| **$0.3184** | $1.40 | $4.40 | [GLM 5.4 (TEE)](https://openrouter.ai/z-ai/glm-5.4:tee) | 262K | #6 godotgamedev |  |
| **$0.3184** | $1.40 | $4.40 | [GLM 5.4](https://openrouter.ai/z-ai/glm-5.4) | 1M | #6 godotgamedev |  |
| **$0.3216** | $1.20 | $5.00 | [Inkling](https://openrouter.ai/thinkingmachines/inkling) | 1M | #41 webapps |  |
| **$0.3439** | $2.28 | $11.40 | [Kimi K3](https://openrouter.ai/moonshotai/kimi-k3:batch) `batch` | 1M | #3 htmlslides | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.355** | $1.475 | $4.425 | [Qwen3.7 Max](https://openrouter.ai/qwen/qwen3.7-max) | 1M | #18 htmlslides | [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](https://spectracodeai.com/articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.html) |
| **$0.3771** | $2.50 | $12.50 | [Claude Opus 4.5](https://openrouter.ai/anthropic/claude-opus-4.5:batch) `batch` | 200K | #31 androidnative |  |
| **$0.3771** | $2.50 | $12.50 | [Claude Opus 4.6](https://openrouter.ai/anthropic/claude-opus-4.6:batch) `batch` | 1M | #11 agenticgamedev | [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](https://spectracodeai.com/articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.html) |
| **$0.3771** | $2.50 | $12.50 | [Claude Opus 4.8](https://openrouter.ai/anthropic/claude-opus-4.8:batch) `batch` | 1M | #1 agenticslides |  |
| **$0.3771** | $2.50 | $12.50 | [Claude Opus 5](https://openrouter.ai/anthropic/claude-opus-5:batch) `batch` | 1M | #2 mobileapps | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.3843** | $2.50 | $15.00 | [GPT-5.4](https://openrouter.ai/openai/gpt-5.4) | 1.1M | #27 godotgamedev |  |
| **$0.3843** | $2.50 | $15.00 | [GPT-5.5](https://openrouter.ai/openai/gpt-5.5:batch) `batch` | 1.1M | #6 agenticslides | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.3857** | $2.00 | $6.00 | [Grok 4.5](https://openrouter.ai/x-ai/grok-4.5) | 500K | #6 agenticgamedev |  |
| **$0.3956** | $5.00 | $25.00 | [Claude Fable 5.1](https://openrouter.ai/anthropic/claude-fable-5.1:batch) `batch` | 1M | #1 htmlslides | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.3957** | $1.95 | $6.20 | [GLM 5.1 (TEE)](https://openrouter.ai/z-ai/glm-5.1:tee) | 202K | #2 agenticslides |  |
| **$0.4073** | $2.70 | $13.50 | [Kimi K3.1 Pro (TEE)](https://openrouter.ai/moonshotai/kimi-k3.1-pro:tee) | 1M | #7 spreadsheet |  |
| **$0.4121** | $4.00 | $20.00 | [Claude Opus 5.5](https://openrouter.ai/anthropic/claude-opus-5.5) | 1M | #2 androidnative | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.4121** | $4.00 | $20.00 | [Claude Opus 5.6](https://openrouter.ai/anthropic/claude-opus-5.6) | 1M | #1 webapps |  |
| **$0.4121** | $4.00 | $20.00 | [Gemini 4 Argon](https://openrouter.ai/google/gemini-4-argon) | 1M | #1 agenticgamedev |  |
| **$0.4121** | $4.00 | $20.00 | [Gemini 4 Carbon](https://openrouter.ai/google/gemini-4-carbon) | 1M | #1 pdf | [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html) |
| **$0.4121** | $4.00 | $20.00 | [Muse Wonder](https://openrouter.ai/meta/muse-wonder) | 1M | #16 htmlslides |  |
| **$0.4121** | $4.00 | $20.00 | [GPT-6.3 Astra](https://openrouter.ai/openai/gpt-6.3-astra:batch) `batch` | 1.1M | #1 androidnative |  |
| **$0.4525** | $3.00 | $15.00 | [Claude Sonnet 4.5](https://openrouter.ai/anthropic/claude-sonnet-4.5) | 1M | #55 webapps | [Shipping a SwiftUI App with AI: Where It Shines and Where It Crashes](https://spectracodeai.com/articles/shipping-a-swiftui-app-with-ai-where-it-shines-and-where-it.html) |
| **$0.4525** | $3.00 | $15.00 | [Claude Sonnet 4.6](https://openrouter.ai/anthropic/claude-sonnet-4.6) | 1M | #8 godotgamedev |  |
| **$0.4616** | $1.60 | $4.80 | [Grok 4.6](https://openrouter.ai/x-ai/grok-4.6:batch) `batch` | 500K | #4 htmlslides |  |
| **$0.4616** | $1.60 | $4.80 | [Grok 4.7](https://openrouter.ai/x-ai/grok-4.7:batch) `batch` | 500K | #2 spreadsheet |  |
| **$0.5203** | $1.80 | $5.75 | [GLM 5.3 (TEE)](https://openrouter.ai/z-ai/glm-5.3:tee) | 1M | #7 fullstack |  |
| **$0.577** | $2.00 | $6.00 | [Grok 4.6](https://openrouter.ai/x-ai/grok-4.6) | 500K | #4 htmlslides |  |
| **$0.577** | $2.00 | $6.00 | [Grok 4.7](https://openrouter.ai/x-ai/grok-4.7) | 500K | #2 spreadsheet |  |
| **$0.6329** | $8.00 | $40.00 | [Claude Fable 5.2](https://openrouter.ai/anthropic/claude-fable-5.2) | 1M | #1 python-pptxslides | [The Same Model Costs 2x More at 10am — Three Pricing Cliffs That Blow Up Your Coding Agent's Bill](https://spectracodeai.com/articles/the-same-model-costs-2x-more-at-10am-three-pricing-cliffs.html) |
| **$0.6331** | $1.19 | $3.74 | [GLM 5.1](https://openrouter.ai/z-ai/glm-5.1) | 204K | #2 agenticslides |  |
| **$0.7542** | $5.00 | $25.00 | [Claude Fable 5](https://openrouter.ai/anthropic/claude-fable-5:batch) `batch` | 1M | #1 agentichtmlslides | [The "10x Cheaper" Trap: How to Read AI Coding Costs](https://spectracodeai.com/articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.html) |
| **$0.7542** | $5.00 | $25.00 | [Claude Opus 4.5](https://openrouter.ai/anthropic/claude-opus-4.5) | 200K | #31 androidnative |  |
| **$0.7542** | $5.00 | $25.00 | [Claude Opus 4.6](https://openrouter.ai/anthropic/claude-opus-4.6) | 1M | #11 agenticgamedev | [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](https://spectracodeai.com/articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.html) |
| **$0.7542** | $5.00 | $25.00 | [Claude Opus 4.8](https://openrouter.ai/anthropic/claude-opus-4.8) | 1M | #1 agenticslides |  |
| **$0.7542** | $5.00 | $25.00 | [Claude Opus 5](https://openrouter.ai/anthropic/claude-opus-5) | 1M | #2 mobileapps | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.7687** | $5.00 | $30.00 | [GPT-5.5](https://openrouter.ai/openai/gpt-5.5) | 1.1M | #6 agenticslides | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.7911** | $10.00 | $50.00 | [Claude Fable 5.1](https://openrouter.ai/anthropic/claude-fable-5.1) | 1M | #1 htmlslides | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://spectracodeai.com/articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.html) |
| **$0.8242** | $8.00 | $40.00 | [GPT-6.3 Astra](https://openrouter.ai/openai/gpt-6.3-astra) | 1.1M | #1 androidnative |  |
| **$1.5084** | $10.00 | $50.00 | [Claude Fable 5](https://openrouter.ai/anthropic/claude-fable-5) | 1M | #1 agentichtmlslides | [The "10x Cheaper" Trap: How to Read AI Coding Costs](https://spectracodeai.com/articles/the-10x-cheaper-trap-how-to-read-ai-coding-costs.html) |
| — | $0.05 | $0.15 | [DeepSeek V4.1 Flash 1214](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214:batch) `batch` | 1M | #5 codetovideo |  |
| — | $0.25 | $1.50 | [Gemini 3 Flash Preview](https://openrouter.ai/google/gemini-3-flash-preview:batch) `batch` | 1M | #8 agenticslides |  |
| — | $1.00 | $6.00 | [Gemini 3.1 Pro Preview](https://openrouter.ai/google/gemini-3.1-pro-preview:batch) `batch` | 1M | #4 agentichtmlslides |  |
| — | $0.60 | $1.80 | [MiniMax M2.7](https://openrouter.ai/minimax/minimax-m2.7) | 196K | #19 spreadsheet | [Same Model, 230x the Price: How Provider Routing Quietly Inflates Your Coding Agent Bill](https://spectracodeai.com/articles/same-model-230x-the-price-how-provider-routing-quietly.html) |
| — | $0.23 | $0.92 | [Qwen3.7 Plus](https://openrouter.ai/qwen/qwen3.7-plus:batch) `batch` | 262K | #6 spreadsheet |  |
| — | $0.19 | $1.50 | [Inkling 2 Small](https://openrouter.ai/thinkingmachines/inkling-2-small) | 1M | #5 spreadsheet |  |

**38 of these 132 have a write-up behind them.**
The empty cells are not an oversight — they are the models nobody
here has written about yet, which is also the honest answer to which
one to write about next.

## One vendor at a time

The table above sorts by price, so a vendor's rows are scattered through it. These pages cut it the other way — one vendor per page, with the thing that decides an agent's bill and is not in any row: **how deep that vendor discounts a cache read**, which is a vendor-wide policy rather than a per-model number.

[Claude](providers/claude.md) · [Gemini](providers/gemini.md) · [GLM](providers/glm.md) · [OpenAI](providers/openai.md) · [Kimi](providers/kimi.md) · [DeepSeek](providers/deepseek.md)

## Put your own numbers in

Everything above is a rate card, read on one date. The three things that actually decide your bill — which side of a vendor's clock the call lands on, whether the prompt crosses a long-context threshold, and what share of your tokens are cache reads — depend on your usage, and no price column can carry them.

[The same table, as a calculator](https://xyzs996.github.io/llm-cost-calculator/) — one page, nothing to install, no account. It reads the JSON linked above, so it is never a day behind this table: it resolves the clock for the moment you are asking, applies the cliff to the request you describe instead of quoting the row, and lets you replace the cache-read share assumed above with the one your own logs say.

---

**Did this answer it?** [A star](https://github.com/xyzs996/llm-api-pricing) on the repository is the whole ask — it is what puts these in front of the next person looking; the data is CC BY and does not require starring.

**Does your own number disagree?** [This same table has a reply box](https://github.com/xyzs996/llm-api-pricing/discussions/42) — one line answers it. No template, no title, nothing to organise first.

**Want a figure that is not here yet?** [Say which metric, which provider, which unit](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=prices.md) — one required field, and the page you came from is already filled in.

**Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=prices.md) — corrections and counter-data are the point.

*Prices are quoted from OpenRouter's public catalog, which is the
source of every number in this table; the ranks are Design Arena's.
Neither is our measurement, and both move — the date above is when
this copy was last read, not when you are reading it.*

<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "Dataset", "name": "Coding-agent model prices, next to their agent-arena rank", "description": "List price per million tokens for 132 models that have been ranked in an agent category of the Design Arena, with the context window, the best rank each one holds and the category it holds it in. Read from OpenRouter's public model catalog on 2027-01-02.", "url": "https://spectracodeai.com/prices.html", "license": "https://creativecommons.org/licenses/by/4.0/", "isAccessibleForFree": true, "creator": {"@type": "Person", "name": "xyzs996", "url": "https://github.com/xyzs996"}, "keywords": ["LLM pricing", "AI coding agents", "token costs", "model comparison", "cost per million tokens"], "variableMeasured": ["input price per million tokens", "output price per million tokens", "context window", "agent arena rank"], "distribution": [{"@type": "DataDownload", "encodingFormat": "application/json", "contentUrl": "https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json"}, {"@type": "DataDownload", "encodingFormat": "text/csv", "contentUrl": "https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv"}], "isBasedOn": "https://openrouter.ai/models", "dateModified": "2027-01-02"}
</script>
