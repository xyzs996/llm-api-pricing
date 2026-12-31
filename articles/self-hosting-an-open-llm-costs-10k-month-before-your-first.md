# Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math

![Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/assets/cards/a/self-hosting-an-open-llm-costs-10k-month-before-your-first.png)

*Written with AI assistance. Figures without a traceable source were cut before publishing.*

*The same piece is posted [as a thread on GitHub](https://github.com/xyzs996/llm-api-pricing/discussions/112) — that copy has a reply box under it, and this one does not.*

"Self-host an open-source LLM and you'll stop paying the API tax — a single 8×A100 box pays for itself."

You've seen that line on r/LocalLLaMA, in Medium posts, in the replies under every pricing announcement. It sounds unanswerable, because it's arithmetic: GPU hours on one side, API tokens on the other, whichever number is smaller wins.

The arithmetic is wrong. It prices the box and forgets the people, the power, the monitoring, and the evaluation work that never shows up on a GPU invoice. A lean setup with a single 8×A100 node, one part-time ML engineer, and basic monitoring clears $10,000 a month before it serves its first user. That's the number this article is about. Not because self-hosting is always a bad deal — sometimes it's a very good one — but because the claim as stated skips the line items that decide it.

## Where the Self-Host Claim Actually Holds

Let me state the case properly first, because it has real evidence behind it and I'm not going to knock down a version of it nobody believes.

The strongest form of the argument isn't about monthly bills at all. It's about per-request cost. The per-request number is the one worth comparing with the cloud — the monthly bill is just the per-request cost times your actual request rate. That's the right framing, and it's why the "my bill is $X" comparisons you see on X are mostly noise: two people with identical hardware and different request rates will report numbers an order of magnitude apart.

Computing that per-request figure takes three inputs: power draw in watts, token throughput in tokens per second, and your electricity price in dollars per kWh. That's it. No backlink to a benchmark leaderboard, no vibes about model quality. If you're running an agent workload with heavy prompt caching, you can genuinely push local cost per request well below what a hosted API charges for the same shape of traffic.

And the small-scale case is real, not hypothetical. A 32B INT4 model at 32K context with 4 concurrent requests needs roughly 25 GB of VRAM. Against an $800/month API bill, a $2,400 RTX 5090 breaks even in about 3.2 months.

If that's your workload, the popular claim isn't just defensible — it's conservative.

The quality objection has also weakened. On backend generation tasks, the DB/API design coming out of qwen3.5-35b-a3b lands close to gpt-5.4's, and the logic quality of qwen3.5-27b lands close to claude-sonnet-4.6's. Within the Qwen family, the dense 27B beats every MoE variant, including 397B-A17B.

Cheaper is not automatically worse, and in this specific case cheaper is also smaller.

So if you're a solo developer with a 32B workload and an $800 cloud bill, close this tab and go buy the card. The math works. The problem starts when people scale that result up in their heads and assume it holds at every size.

## Where the Math Breaks

The break isn't gradual. It's a floor, and the floor is people.

That $10k/month figure for a single 8×A100 node plus a part-time ML engineer plus basic monitoring is a *lean* setup. Read that word again. It means there's no luxury configuration to cut back to. You can't halve the engineer and keep the node useful, and you can't drop monitoring once real traffic arrives.

The number isn't a worst case, it's the minimum viable version of the thing.

Now look at the other end of the scale. A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. That's the profile where self-hosting is supposed to be a slam dunk. They've even floated the number: $300k on hardware would recoup quickly *if* it really replaced frontier model use, but they don't know how realistic that is.

The "if" is doing an enormous amount of work in that sentence, and here's why. Their workloads aren't chat. They're writing test benches for FPGAs, QA on human-written DSP algorithms, basic firmware for PCB bring-up, ERP systems. Those are exactly the tasks where a 3-point benchmark gap turns into a week of debugging, and where "close to gpt-5.4 on DB/API design" stops being reassuring.

Then there's the cost nobody puts in the spreadsheet. Self-host an open-source model and the testing burden for safety, hallucinations, and model drift lands squarely on your team — the hidden open source LLM cost is the army of human judges you must enlist to keep the model tethered to reality. That's not a hypothetical risk you can wave off with a better eval script. A fine-tuned Mistral looked great on a static benchmark until a junior engineer noticed it invented client names in 8% of summaries. Eight percent. On summaries.

Static benchmarks don't catch that, because the benchmark doesn't know your clients' names.

If you're budgeting this, the line item you keep forgetting is the reviewer. Not a model, not a script — a person who reads output all day and notices when the names are wrong.

## The Per-Request Formula, With the Cached-Token Correction

Here's the part that makes the whole argument usable rather than just cautionary. The formula for electricity cost per million input tokens is:

**cost per 1M input tokens = watts ÷ tokens-per-second ÷ 1,000,000 × $/kWh**

You don't have to guess your starting numbers. There are three GPU presets — RTX 4070 Ti Super, RTX 5090, and RTX 5090 eco — to start from realistic figures and adjust. Pick the one closest to your card, plug in your electricity rate, and you have a defensible number instead of a forum argument.

The correction that matters most: cached tokens are treated at 1/100 the time of uncached ones. Skip that adjustment and you overestimate cost by roughly an order of magnitude. The realistic scenario the model uses is 60k input / 50k cached / 2k output at 90% uptime — and notice the shape of it. Cached tokens are the overwhelming majority of input.

That's what an agent workload looks like: a big stable prefix, a small changing tail.

If your traffic doesn't look like that — if you're doing one-shot document processing with no shared prefix — the cache correction won't save you, and your real per-request cost will sit much closer to the uncached number. Run the formula both ways before you commit.

Now apply it to the $40–50k/month company. $300k in hardware against that run rate implies a static payback measured in months, not years. That's the optimistic value: zero evaluation cost, zero migration cost, zero quality regression, zero engineer time. Every one of those is nonzero in practice, and the FPGA and DSP work is where they bite first.

And before you conclude the choice is binary, look at what the cheap API tier actually costs now. DeepSeek V3.2 under the OpenClaw framework runs $0.26 per million input tokens and $0.38 per million output — the cheapest option in that comparison, with structured output. For three agents doing email, calendar, and research work, DeepSeek v4 Flash comes to roughly $3–5 a month, against $200–260 for Opus 4.7. That's the middle path the "self-host or die" crowd never mentions, and it's where most solo developers should be looking first.

## What the Break-Even Point Actually Depends On

Four variables decide whether your break-even is 3 months or never. None of them is the GPU price.

Your token mix comes first. The mix determines whether the cache correction helps you or not, and it also determines what it costs you to *measure* things. One benchmark run on a frontier model is about 200–300M tokens, which at GPT 5.5 pricing is $1,000–$1,500 per model. That's why the comparison set for that benchmark is being restricted to OpenRouter endpoints under $0.25/M or models that fit on a 64GB unified-memory laptop. If evaluating a model costs four figures, you can't evaluate many of them, and self-hosting means you're the one paying for every eval.

Speed sets a floor you can't negotiate. At 2–3 tokens per second, scanning and reasoning through a few thousand files can take an hour. Compare that to what a team is used to from enterprise connectors on frontier models, and the productivity gap isn't a rounding error — it's the difference between a tool people use and a tool people route around. For reference, a 30B MoE at 6-bit with expert offload on a 16GB laptop reports 13 tokens per second.

That's the realistic ceiling for laptop-class hardware, and it's already four times the slow case.

Hardware choice moves the denominator, and the high end is less settled than the marketing suggests. A 96GB RTX PRO 6000 Blackwell Max-Q is being considered for long document extraction, vision, and speech with diarization all loaded at once — but whether 96GB of VRAM is enough for multiple multimodal models simultaneously is still an open question, and so is whether 64GB of system RAM is enough next to a 96GB card. If you're sizing a build around a single big card, those two unknowns are worth resolving before you order.

The last variable is the one that bites people who did all the math right: inference provider pricing. Running Qwen 3 Coder through OpenRouter with Alibaba kept as the inference provider can hit $60 per million output tokens. Same model, same weights, wildly different bill depending on routing. If you're comparing self-hosted cost against a hosted price, make sure the hosted price is the one you'd actually pay.

## How to Read the Claim, Then

The question isn't "self-host or API." It's what a request actually costs at your own request rate and token mix, and how much evaluation burden you're willing to take on to capture the difference. Monthly bill equals per-request cost times actual request rate, and you have to measure both yourself. Copying someone else's numbers is how people end up with a $300k purchase order and a model that invents client names.

Until you've computed that break-even, the cheap API tier is the default, not the fallback. DeepSeek V3.2 at $0.26/$0.38 and DeepSeek v4 Flash at $3–5 a month have already filled in the middle ground. Self-hosting starts making sense when your request rate is high enough to amortize that $10k/month floor.

Below that, you're paying for idle capacity and calling it savings.

One rule for reading anything else on this topic: if a "self-hosting saves money" spreadsheet has no line for human evaluation, don't forward it. The 8% fabricated client names are exactly the failure static benchmarks can't see, and they're the reason the cheap-looking column is the expensive one.

*Also readable on [Telegraph](https://telegra.ph/Self-Hosting-an-Open-LLM-Costs-10kMonth-Before-Your-First-User--Heres-the-Real-Math-12-29).*


---

**Read next**

- [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)

[All 94 write-ups](../README.md)

The 31 figures in this piece — each with the sentence it came from — are in [the figures table](../figures.md), alongside 1233 more, as JSON and CSV.

Topics: [Artificial Intelligence](../topics/artificial-intelligence.md) · [Cost Savings](../topics/cost-savings.md) · [LLM](../topics/llm.md) · [AI Model Evaluation](../topics/ai-model-evaluation.md)


---

*Part of [llm-api-pricing](https://github.com/xyzs996/llm-api-pricing) — field notes on AI coding
agents.*

**Did this save you an afternoon?** [A star](https://github.com/xyzs996/llm-api-pricing)
on the repository is the whole ask — it is what puts these in front of the next
person looking; the data is CC BY and does not require starring.

**One thing this piece could not settle:** What's your own electricity rate in dollars per kWh — reply with that one number and we'll see if the 8×A100 floor or the RTX 5090 break-even fits your bill. [The reply box is on the thread copy of this piece](https://github.com/xyzs996/llm-api-pricing/discussions/112).

**Want a figure
that is not in here yet?** Say which metric, which provider, which unit — [in one
line](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=articles%2Fself-hosting-an-open-llm-costs-10k-month-before-your-first.md). One required field, and the page you came from is already filled
in. **Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=articles%2Fself-hosting-an-open-llm-costs-10k-month-before-your-first.md&title=%5Bcorrection%5D+Self-Hosting+an+Open+LLM+Costs+%2410k%2FMonth+Before+Your+First+User+%E2%80%94+Here%27s+the+Real+Math) — that form knows
which write-up you came from too; corrections and counter-data are the point.
