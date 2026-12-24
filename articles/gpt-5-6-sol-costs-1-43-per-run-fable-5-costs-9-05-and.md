# GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks

![GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/104) — that copy has a reply box under it, and this one does not.*

Same batch of ReactBench tasks. GPT 5.6 Sol: $1.43 per run, 43.1% Pass@1. Fable 5: $9.05 per run, 41.2% Pass@1. Neither one clears half.

That's the whole comparison in two lines, and it's the comparison almost nobody runs. Leaderboards give you a pass rate. Pricing pages give you a per-token number, but neither that number nor the pass rate a leaderboard hands you tells you what it costs to get one task you'd actually accept, which is the only number that shows up on your invoice at the end of the month. The advice worth following here is to stop pricing tokens and start pricing *completed acceptable tasks* — because a cheap sticker price and a long reasoning chain can eat most of a 60% headline gap.

One line on provenance before the math: these figures come from a Chinese-language write-up of the ReactBench leaderboard, not from me running anything, and, because I have not personally re-pulled the original page, you should treat the numbers below as a worked example of the method rather than gospel until someone does. I'd call those ReactBench figures provisional.

## Do the Division Nobody Puts on the Leaderboard

Here's the arithmetic. Fable 5 at $9.05 and 41.2% works out to about $21.97.

The sticker gap between them is stark. The acceptable-task gap is just as wide. The division is mine, not ReactBench's — the leaderboard publishes per-run cost and Pass@1 separately, and I'm the one putting one over the other.

Why bother? Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. US frontier models run 10–25% of that price band and still hold positive margin. None of that tells you how many attempts you'll burn before one lands.

A useful cross-check: Kimi K3's API pricing is $3 in / $15 out per million tokens against Fable 5's $10 / $50 — about 30% of the cost — with an intelligence index of 59.7 versus 62.1. Three points apart. If you're choosing on capability alone, that's a rounding error. If you're choosing on cost per finished task, it's the whole decision.

And the token price itself moves under you. K3's output price is 100 yuan per million tokens, 50x DeepSeek V4 Flash. DeepSeek V4 Flash runs $0.028 per million tokens, and those are not the same product, but they're both on your shortlist if you're trying to ship a React feature on a budget, and no leaderboard ranks them against each other, which means you have to weigh the two on your own terms rather than by any published comparison.

The DeepSeek price doesn't reach me.

The same trap shows up in agent workflows, where the per-task price and the per-task score diverge even more sharply than in ReactBench. On AutomationBench's cross-application workflow test, GPT-6 Sol (xhigh reasoning) scored 33.2% against Claude Opus 5's 26.9% — and cost 9% as much per task. Read that again as a division problem: six points of accuracy, a tenth of the spend. If you're building a workflow agent and paying per task, the "weaker" model is not the weaker model.

The 9% cost figure seems off to me.

What makes this hard to internalize is that most published pricing compares the wrong unit. GPT-6.1 Sol bills $2 per million input tokens and $10 per million output; GPT-6 Astra bills $10 and $50. That's a 5x spread on the same vendor's menu, and it says nothing about which one finishes your task in fewer attempts. The only number that survives contact with a real backlog is total spend divided by tasks you'd actually ship — and for that you need your own pass rate, not the leaderboard's.

## The Hidden Cost Isn't on the Invoice

The pass rate is the wrong denominator for a second reason: a "pass" doesn't mean the code is good.

ReactBench's failure breakdown is the interesting part. 65.3% of Write React tasks passed React Doctor but failed the behavior tests. 60.8% of Fix React tasks passed the functional tests but failed React Doctor. Two opposite failure directions. One is "looks fine, logic is wrong." The other is "behaves correctly, quality is unacceptable." React Doctor's own statistic: 77.5% of introduced code carries bugs or security issues.

The 77.5% figure wins me over.

So your real cost per acceptable task is the division result times a rework coefficient you have to estimate yourself. The benchmark's own conclusion is that surface-level behavior tests cannot fully guarantee code quality, and that refactoring old components is where new problems get introduced most easily.

This is where cheap models get dangerous. A 60% price gap sounds decisive until the cheap model thinks longer, emits longer chains, and needs more rounds — at which point consumption eats most of the difference. OpenAI has made the same point about K3 specifically: capability close to the frontier, but high token consumption means total cost isn't necessarily low.

If you're running a coding agent against a React codebase, the number to watch isn't the per-token rate. It's how many turns the agent takes before the diff is something you'd merge.

That measurement has a price of its own. One shopping-mall run is roughly 200–300M tokens, or $1,000–$1,500 per model at GPT 5.5 pricing, which is why the next comparison set is limited to OpenRouter endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. Local runs don't escape the ledger either: a cold-loaded Gemma model failed after about 60 seconds under OpenClaw's default idleTimeout, and setting agents.defaults.llm.idleTimeoutSeconds to 300 fixed it.

## Who Wins in Which Band

Three price bands, three different things you're buying.

The low end — MiniMax M3 at $0.06–0.2 per million tokens — buys you attempts. 60–70% of MiniMax's revenue comes from overseas, which tells you the strategy is volume, not margin. The same budget gets you dozens of exploratory runs. What it doesn't buy is a guarantee that any single run is good. And watch the clock: DeepSeek introduced peak/off-peak pricing for the V4 series in mid-July, with peak rates at 2x off-peak. The specific windows are weekday 9:00–12:00 and 14:00–18:00, with everything else — including all weekend — at half price. Your bill for the identical workload can double depending on when your CI runs.

The middle band is where it gets interesting. FireworksAI tested Kimi K3 on 1,030 real agent tasks and found performance close to Claude Fable 5 at roughly 1/50 the cost. That's a third-party evaluation with a stated task count, which is more than most claims in this space offer. The caveat is the one above: high token consumption, so the 1/50 doesn't survive contact with a verbose agent loop intact.

The 1,030 tasks don't reach me.

The high end — GPT 5.6 Sol and Fable 5 — buys the ceiling on single-attempt success. But Fable 5's $9.05 per run at 41.2% is hard to defend on its own numbers. You're paying for fewer reworks, not for cheap runs, and at 41.2% the reworks are still the majority of your attempts.

The 41.2% doesn't convince me.

The procurement side confirms the logic. Microsoft is evaluating Kimi K3 for some Copilot functionality rather than replacing OpenAI or Anthropic wholesale — optimizing at the margin, not swapping the stack. Models are turning into shelf goods you bid out, and switching costs keep falling.

## The Verdict: GPT 5.6 Sol, With Conditions

Between these two, take GPT 5.6 Sol. Not because it clears the bar — it doesn't — but because the cost gap between the two models cannot be explained by a pass-rate difference of a couple of points. "More expensive means more reliable" is simply false on this task set, and anyone selling you Fable 5 on quality grounds owes you a number better than 41.2%.

Now the costs you're accepting.

First, 43.1% means more than half your runs fail. Budget at roughly double the single-run price, not the sticker price. If your team plans capacity at $1.43 a task, you're off by more than half.

Second, the passes aren't clean. With 77.5% of introduced code carrying bugs or security issues, and 60.8% of Fix tasks passing functional tests while failing React Doctor, you need both checks in your pipeline. Behavior tests alone let the second failure class straight through.

Where I'd change my mind: if your workload is mostly refactoring old components, where rework cost dwarfs the API bill, the cheap-per-task model stops being the cheap option. And if you're running DeepSeek series during peak windows at 2x, redo the math with the real clock in it.

## What These Numbers Can and Can't Support

ReactBench is a single benchmark. The write-up doesn't give sample size or the task distribution, so everything above applies to "real React projects" as a category and nothing broader.

The model names and figures reached me through a Chinese-language secondary write-up. Until someone checks the original leaderboard, treat 43.1% / 41.2% and $1.43 / $9.05 as claims to verify, not as first-hand data.

The practical move is the one the source itself recommends: front-end developers should evaluate models on cost and stability rather than overall leaderboard position, running a small evaluation against their own task set and team environment.

Run twenty of your own tickets through both. Divide by what you'd actually merge. That number will beat anything I can hand you here.

*Also readable on [Telegraph](https://telegra.ph/GPT-56-Sol-Costs-143-per-Run-Fable-5-Costs-905--and-Neither-Clears-50-on-Real-React-Tasks-12-03).*


---

**Read next**

- [Same Model, 230x the Price: How Provider Routing Quietly Inflates Your Coding Agent Bill](same-model-230x-the-price-how-provider-routing-quietly.md)
- [DeepSeek's Peak-Hour Price Is Double — How to Schedule Your Batch Agent Jobs Around It](deepseek-s-peak-hour-price-is-double-how-to-schedule-your.md)
- [Your Channel Report Is Lying — 1,215 of 1,463 Branded Search Clicks Came From Somewhere Else](your-channel-report-is-lying-1-215-of-1-463-branded-search.md)

[All 90 write-ups](../README.md)

The 54 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1122 more, as JSON and CSV.

Topics: [AI](../topics/ai.md) · [Cost Savings](../topics/cost-savings.md) · [Developer Productivity](../topics/developer-productivity.md) · [AI Model Evaluation](../topics/ai-model-evaluation.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** What's your own rework coefficient — the share of ReactBench-style passes you'd actually merge? Reply with one word (a percentage) in the reply, from memory of your last project. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/104).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2Fgpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2Fgpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md&title=%5Bcorrection%5D+GPT+5.6+Sol+Costs+%241.43+per+Run%2C+Fable+5+Costs+%249.05+%E2%80%94+and+Neither+Clears+50%25+on+Real+React+Tasks) — that form knows
which write-up you came from too; corrections and counter-data are the point.
