# The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think

![The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/110) — that copy has a reply box under it, and this one does not.*

If you're picking a model for a coding agent and your selection process is "sort by price per million tokens, take the cheapest," this article is for you, whereas if you're running a single chat completion a few times a day, it mostly isn't — the differences I'm describing here wash out at low volume.

For everyone else—for whom the number on the pricing page is not the number on your invoice—I'm going to walk through why, give you a formula to compute the gap yourself, and list the four traps I'd check before committing to a model. I'll also tell you which step I think is easiest to get wrong, because it isn't the arithmetic.

Here's the short version. Models in the low tier price at $0.06–$0.20 per million tokens, and DeepSeek's V4 series adds peak-hour pricing on top of that, which means that if your agent runs during business hours, you're paying the peak rate for most of your traffic.

## Why the Sticker Price Doesn't Tell You the Cost

Token pricing tells you one thing: what a provider charges per unit of text. It says nothing about how many units your task actually consumes. For agent workloads, those numbers pull apart. I don't think the sticker price tells you much until you know the burn rate.

The clearest public signal of this comes from Microsoft, which is evaluating Kimi K3 for some Copilot functionality but has not replaced OpenAI or Anthropic wholesale, and the framing matters because the evaluation is about optimizing gross margin, not about a capability breakthrough. A company that size doesn't run a partial evaluation for headline reasons. It runs one because the cost structure is worth testing. I don't think a wholesale swap is the point here; the point is that a 60% sticker gap can vanish once a chattier model burns through more tokens per task.

And the cost structure is genuinely strange right now. Low-end models from MiniMax sit at $0.06–$0.20 per million tokens, with 60–70% of revenue coming from overseas markets — meaning the price is set for a global customer base, not a domestic subsidy. The high end tells a different story: GLM-5.2 and Qwen3.7 Max sit around $1 per million tokens, roughly five times the low tier, on inference gross margins of just 10–20%. I don't think that five-fold gap survives contact with real workloads. Price per token is a number you can compare across vendors; the bill at the end of a finished task is not.

Then there's the timing layer. DeepSeek's V4 series introduced peak and off-peak pricing in mid-July, with peak rates at twice the off-peak rate. Peak hours are 9:00–12:00 and 14:00–18:00 on weekdays. Read that window again. It's the working day. If your agent serves developers in Europe or North America and you're routing to a Chinese provider, or if you're just running batch jobs on a business-hours schedule, much of your traffic lands in the doubled bracket. I don't think most teams plan around that second layer until it shows up on the bill.

So the sticker price is a floor, not an estimate. What you want is a number that survives contact with your actual workload.

## The Formula: Cost Per Acceptable Task

The metric worth optimizing is the total cost of completing one acceptable task, not the token list price. Cheap token pricing does not mean cheaper task completion: if a model thinks more and produces longer output chains, a 60% price gap can be eaten by consumption volume, and the real bill only shows up once the task is actually finished.

The formula:

```
Cost per task = (input tokens × input price)
 + (output tokens × output price)
 + (thinking tokens × model price)
```

Thinking tokens are the term people forget. They're billed, they don't appear in the response, and on reasoning-heavy models they can dominate. OpenAI has acknowledged that open models like K3 approach frontier closed-model capability, but that high token consumption means total cost isn't necessarily lower. That's a competitor conceding a capability point while contesting the economics — which is exactly the shape of argument you should trust more, not less.

Thinking costs don't touch me.

Now plug in real numbers. DeepSeek V4 Pro: $0.06 input, $0.20 output, plus $0.06 for thinking tokens. Kimi K3: $3 input and $15 output per million tokens. Against Anthropic's $10/$50, K3's API cost runs about 30% of Fable 5's, with an intelligence index of 59.7 versus 62.1 — a 3-point gap.

Kimi's pricing doesn't convince me.

The interesting part is what happens when you stop comparing per-token and start comparing per-task. FireworksAI ran 1,030 real agent tasks and found Kimi K3 performing close to Claude Fable 5 at roughly 1/50th the cost. That's a different claim from "cheaper tokens." It's a claim about the denominator.

The other end of the scale is just as instructive. Attackers using DeepSeek V4 Pro and Claude Opus 4.6 through OpenRouter kept their own cost records: 101 completed vulnerability scans averaged $25.46 in model cost, with the cheapest single scan at $3.13. A "cheap" model and an expensive one, same task class, and the per-task spread is what actually shows up in the ledger.

## Four Traps That Inflate the Bill

**Peak pricing you didn't model.** This is the one I'd bet on as the most common cause of a surprise invoice. DeepSeek's peak rate is double the off-peak rate, and the peak window is 9:00–12:00 and 14:00–18:00 on weekdays — effectively the entire working day. If you benchmarked on a Saturday and deployed on a Tuesday, your projections are off by up to 2x on the dominant cost line.

Budget on peak rates and treat off-peak as the discount, not the reverse.

**Assuming cheap tokens mean cheap tasks.** OpenAI's point about K3 stands on its own: capability close to frontier, consumption high enough that total cost may not be lower. A model that reasons longer per task can erase a large per-token advantage. You can't see this from the pricing page. You can only see it by counting tokens on your own workload.

OpenAI's token math convinces me.

**Forgetting thinking tokens entirely.** They're in the formula and they're on the bill. If your cost model has two terms instead of three, it's wrong, and it's wrong in the direction that makes reasoning models look better than they are.

**Letting the provider layer pick your price.** This one is specific to routers. On OpenRouter, selecting Alibaba as the inference provider for Qwen 3 Coder can push output cost to as much as $60 per million tokens. Same model name, different provider, and the output price is orders of magnitude away from what you thought you were buying. Check the provider, not just the model string.

The cheap end of that comparison is concrete: DeepSeek V3.2 on OpenClaw bills $0.26 per million input tokens and $0.38 per million output, the lowest in the set, and it handles structured output. A per-token spreadsheet rewards that number; a per-task spreadsheet rewards whatever the model consumes to finish, and the two rankings can diverge once thinking tokens are counted.

DeepSeek's $0.38 doesn't reach me.

Measuring this on your own workload is not cheap either. One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop.

Caching is the term that moves the bill the other way, and leaving it out of the model is its own kind of error. Price cached tokens at 1/100 the time of uncached ones and a window of 60k input, 50k cached, 2k output at 90% uptime lands nowhere near the flat per-token multiply.

## When the Cheap Model Is the Wrong Choice

There are cases where you should skip the low-price tier regardless of the arithmetic.

If the pricing structure is unpredictable, walk away. Peak/off-peak is manageable because the windows are published. Provider-dependent pricing on a router is manageable if you pin the provider. What isn't manageable is a price you can't reconstruct after the fact from your own logs.

If the cost-to-performance ratio is bad, the low price is a distraction. Kimi K3 at $3/$15 per million tokens delivers roughly 1/50th the cost of Anthropic's models for near-comparable agent performance — but its output price is also 50 times DeepSeek V4 Flash's. Whether that's a bargain or a trap depends entirely on your task mix, and no pricing page will tell you which. I don't think a low sticker price settles that question.

And if a model's token accounting is opaque, don't build a cost model on it. You need per-request input, output, and thinking counts you can reconcile against the invoice. Otherwise every projection is a guess wearing a decimal point.

One more consideration has nothing to do with cost: open models lower the barrier to use, but they don't automatically clear the trust barrier, particularly in banking, healthcare, and government work. I think that gap matters more than the sticker price in those sectors. If you're there, the cheapest acceptable task may be the one your compliance team will actually sign off on — a constraint the formula can't see.

The practical move is unglamorous. Take your three most common agent tasks, run each on two models, log input, output, and thinking tokens per task, multiply by the peak-hour price, then divide by the number of tasks that produced output you'd actually ship. Compare that number, not the per-million rate. An afternoon is enough to change which model you pick — or confirm you were right, which is worth knowing too. I'd argue the Divide step is the one people skip, because it forces you to admit how often the cheap model's answer doesn't ship.

I'd argue the cheap tier is the right default for high-volume, low-stakes work, and a frontier model earns its price when a wrong answer costs more than the tokens. That line won't sit in the same place for every workload. I could be wrong about yours. The formula is how you find out.

*Also readable on [Telegraph](https://telegra.ph/The-Hidden-Costs-of-Cheap-AI-Tokens-Why-Your-Bill-Might-Be-Higher-Than-You-Think-12-25).*


---

**Read next**

- [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)

[All 96 write-ups](../README.md)

The 30 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1272 more, as JSON and CSV.

Topics: [Artificial Intelligence](../topics/artificial-intelligence.md) · [Cost Savings](../topics/cost-savings.md) · [LLM](../topics/llm.md) · [AI Model Evaluation](../topics/ai-model-evaluation.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** What's your own cost-per-acceptable-task figure for the model you currently run — reply with that single dollar number below, from memory, no lookup. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/110).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2Fthe-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2Fthe-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md&title=%5Bcorrection%5D+The+Hidden+Costs+of+Cheap+AI+Tokens%3A+Why+Your+Bill+Might+Be+Higher+Than+You+Think) — that form knows
which write-up you came from too; corrections and counter-data are the point.
