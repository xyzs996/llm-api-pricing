# The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills

![The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/114) — that copy has a reply box under it, and this one does not.*

On 2026-10-31, a Chinese benchmark roundup published something you almost never see in English-language model comparisons: a per-successful-task cost column sitting right next to the score column, and in that column GPT-6.1 Sol came in at $0.761 per successful task on LiveBench 2.0. Claude Fable 5.1 came in at $6.904. That is roughly 9x cheaper, and the score gap was 1.6 points.

The same table had DeepSeek V4.1 Flash scoring 96.0 on coding at $0.181 per successful task, against Fable 5.1's 97.7 — a 1.7-point gap at about 1/38 the per-task cost.

If you have been picking models off a per-million-token table, none of those numbers are on it. That is the problem this article is about, because the list price you compare and the bill you pay rank models in different orders, and the gap between them is where coding-agent budgets go to die.

## What the per-million-token table actually hides

Start with the cleanest case. Under a unified harness on Terminal-Bench 2.1, GLM-5.2 scored 95 and Claude Opus 4.7 scored 96 — a 1-point gap — while GLM-5.2 cost 1/5 per task.

Same pattern on raw list price. Kimi K3 is priced at $3/$15 per million tokens against Anthropic Fable 5's $10/$50.

And on cross-app workflow automation, the divergence gets wider. GPT-6 Sol at xhigh reasoning scored 33.2% on AutomationBench against Claude Opus 5 at max reasoning's 26.9%, at 9% of Opus 5's per-task cost.

Three different benchmarks, three different harnesses, same direction: the model that wins on list price and the model that wins on per-task cost are frequently not the same model, which is why, if you are running a coding agent that fires hundreds of calls a day, the second column is the one that shows up on your invoice. I'd question that Three-benchmark claim.

Here is the part that should make you suspicious of any single number, including the ones above, because a cheaper list price can still lose on per-task cost when the model needs more retries or more tokens to finish the job. The per-task figures already bake in that penalty; the list price does not.

And every figure in this article has a shelf life. The LiveBench 2.0 numbers come from a 2026-10-31 roundup. The Terminal-Bench 2.1 numbers come from a 2026-09-24 piece. The AutomationBench numbers come from 2026-10-08. Three dates, three harnesses — they are not directly comparable to each other, and all of them will drift with the next release.

So treat the ranking as a snapshot, not a law. The method — hold the benchmark fixed, compare cost per success — is what survives the next model drop.

## The peak/off-peak clock: DeepSeek's 2x window

Now the lever almost nobody in English-language coverage pulls.

DeepSeek prices peak hours at 2x off-peak. Peak is defined as weekday 9:00–12:00 and 14:00–18:00. Weekends, plus weekday 12:00–14:00 and everything after 18:00, are half price.

The official wording is that the off-peak price is half the peak price, which means that the price tables that get passed around — the ones quoting the off-peak number — are quoting the discount rate, even though the tables themselves never say so and readers keep treating the off-peak number as if it were the ordinary price. Launch a batch job at 09:30 and you pay double what the table says.

Off-peak pricing doesn't reach me.

Concretely: DeepSeek V4.1-Flash, released 2026-09-10, is listed at off-peak input ¥3 / output ¥9 per million tokens, with weekday daytime peak doubled.

And there is already a developer report that the actual paid cost did not drop the way the release notes implied — peak-hour output still lands at ¥9 per million tokens.

This is the single easiest lever to pull and the easiest to forget. A batch job launched at 09:30 costs twice the same job launched at 12:30.

What makes it worth trusting as policy rather than a one-off promo: the same peak definition shows up across three separate Chinese pricing roundups dated 2026-10-03, 2026-10-06, and 2026-10-12.

If you are scheduling agent runs, this is a cron change, not an architecture change. Move the nightly backfill to 12:01 and the same tokens cost half.

The clock is worth pulling, but it is not the reason to switch, while a developer running three agents for email, calendar, and research estimated DeepSeek V4 Flash at roughly $3–5 per month, against $200–260 for Opus 4.7, with what they described as a small quality gap. Doubling the cheap side still leaves it cheap; the base price is doing the real work.

## KV cache: the 1/10 line item nobody budgets for

The 2026 batch of Chinese models all strengthened KV cache compression, and on a cache hit the real cost can fall to 1/10 of list price.

That matters most for exactly the workload this article is about. In RAG and agent loops, the same long system prompt and retrieved context get resent every turn. A coding agent is a cache-hit machine by design — or it should be.

The hardware side moved too. DeepSeek V4.1-Flash cut KV cache HBM occupancy to one quarter of the previous generation and SSD occupancy to one eighth.

And the discount is not a Chinese-model quirk. GPT-6.1 Sol lists cached input at $0.10 per million tokens against $2 standard input — a steep gap on the cached line.

So the question that decides whether the 1/10 discount is real or theoretical is your cache hit rate, which is a number that is not on any pricing page and which, because it is the one you should measure first, is precisely the figure you need to determine before you can tell whether that discount ever actually reaches your bill.

## The cliff at 272K tokens

One more pricing structure that turns a slightly-too-long context into a doubled invoice.

The GPT-6 series reprices the entire request once input crosses 272,000 tokens. Input and cache rates double, output rises 50%. Pushing input from just under that threshold past 300K can more than double the bill.

The detail that matters is that the repricing applies to the whole request, not just the excess. This is not a marginal rate on tokens past the line. It is a retroactive reclassification of everything you sent.

Contrast that with flat-pricing models. GLM 5.3 Flash uses a uniform token price and is argued to be the better pick above 100K-token prompts precisely because it avoids a long-context premium.

But the same comparison flips for short, frequent calls: Claude Haiku 5.5 has the lower official short-context input price and visibly faster generation.

So the right pick depends on your prompt-length distribution, not on a single headline price, because if most of your agent calls sit under 50K tokens, you are paying for a cliff you will never reach, which means the headline price you are comparing is largely irrelevant to the workload you actually run. If your context routinely runs long, a flat price is worth more than a lower one.

The same cost arithmetic shows up in benchmark budgets: a single frontier-model run consumes roughly 200–300M tokens, or $1,000–$1,500 per model at GPT-5.5 pricing. That is why one comparison set was cut to endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop.

## Latency is a cost line too

Claude Opus 5.5 at max reasoning hit 644 seconds to first token in a peak-hour measurement. Step 5 Preview came in at 0.9s, DeepSeek V4.1 Flash at 1.1s, GLM-5.3 at 1.9s.

For a long-running coding agent, 644 seconds to first token is not a UX annoyance. It is wall-clock time you pay for in a different currency — your own attention, and whatever the agent could have finished in those ten minutes.

Worth noting that the same roundup that produced the $0.181 per-task DeepSeek figure also produced these latency numbers, so cost and speed can be read off one table.

Local deployment changes the arithmetic entirely, and not in the direction the "just run it locally" crowd implies. The best open-weights model on a single server scores 52.6 — 10 points below the top closed models. The best single-GPU open model scores 40, a 23-point gap. My money's on 52.6 holding.

That gap is the price of zero marginal token cost. Whether it is worth paying depends entirely on your volume, and that is a calculation you have to run with your own numbers — nobody's benchmark table can do it for you.

## Where I'd put my money

My bet: within the next two release cycles, per-successful-task cost becomes the headline metric on English comparison sites, and the per-million-token table gets demoted to a footnote.

The evidence that it is already happening on the Chinese side is that a single 2026-10-31 roundup reports score and per-task cost side by side for every model, not list price.

Counter-signal, to keep myself honest: GLM-5.3's jump on Terminal-Bench 3.0 from 4.6 to 28.3 came from post-training on the same base model as 5.2 — no parameter increase at all.

That means benchmark rankings can move 6x without any pricing change. Which is exactly why a static comparison table is the wrong tool, and a table you rebuild yourself is the right one.

The practical instruction: build the table yourself, with your own peak/off-peak mix and your own cache hit rate, and re-run it every time a model ships. The list price is the least interesting number in the stack.

*Also readable on [Telegraph](https://telegra.ph/The-Same-Model-Costs-10x-Less-at-1201-PM--What-Chinese-LLM-Pricing-Pages-Dont-Tell-You-About-Coding-Agent-Bills-01-01).*


---

**Read next**

- [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)

[All 96 write-ups](../README.md)

The 28 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1274 more, as JSON and CSV.

Topics: [Artificial Intelligence](../topics/artificial-intelligence.md) · [Development Tools](../topics/development-tools.md) · [AI Model Evaluation](../topics/ai-model-evaluation.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** What's your own coding agent's cache hit rate — reply with one word (high, low, or unknown) saying where your bill actually lands. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/114).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2Fthe-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2Fthe-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md&title=%5Bcorrection%5D+The+Same+Model+Costs+10x+Less+at+12%3A01+PM+%E2%80%94+What+Chinese+LLM+Pricing+Pages+Don%27t+Tell+You+About+Coding-Agent+Bills) — that form knows
which write-up you came from too; corrections and counter-data are the point.
