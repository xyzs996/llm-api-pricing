# AI Model Evaluation

5 of the 93 write-ups here are tagged AI Model Evaluation. Every figure quoted below is in the [figures table](../figures.md) with the sentence it came from.

## The figures

- **$40,000** — A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. [→](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- **$0.26** — DeepSeek V3.2 under the OpenClaw framework runs $0.26 per million input tokens and $0.38 per million output — the cheapest option in that comparison, with structured output. [→](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- **$1,000** — One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$0.06** — Models in the low tier price at $0.06–$0.20 per million tokens, and DeepSeek's V4 series adds peak-hour pricing on top of that, which means that if your agent runs during business hours, you're paying the peak rate for most of your traffic. [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$3** — While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. [→](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- **$3** — DeepSeek v4 Flash running three agents for email, calendar, and research costs roughly $3–5 per month. [→](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)
- **$1** — Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. [→](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)
- **$0.028** — DeepSeek V4 Flash runs $0.028 per million tokens, and those are not the same product, but they're both on your shortlist if you're trying to ship a React feature on a budget, and no leaderboard ranks them against each other, which means you have to weigh the two on your own terms rather than by any published comparison. [→](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)

[All figures, 1253 rows](../figures.md)

## The write-ups

### [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)

"Self-host an open-source LLM and you'll stop paying the API tax — a single 8×A100 box pays for itself."

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/112) · [telegra.ph](https://telegra.ph/Self-Hosting-an-Open-LLM-Costs-10kMonth-Before-Your-First-User--Heres-the-Real-Math-12-29)

### [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)

If you're picking a model for a coding agent and your selection process is "sort by price per million tokens, take the cheapest," this article is for you, whereas if you're running a single chat co…

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/110) · [telegra.ph](https://telegra.ph/The-Hidden-Costs-of-Cheap-AI-Tokens-Why-Your-Bill-Might-Be-Higher-Than-You-Think-12-25)

### [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](../articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md)

On September 8, 2026, DeepSeek opened a test API for V4.1 Flash.

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/109) · [telegra.ph](https://telegra.ph/I-Moved-My-Coding-Agent-Off-Claude-to-Chinese-Free-Tiers-Heres-What-the-Pricing-Pages-Dont-Tell-You-12-24)

### [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](../articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md)

Same batch of ReactBench tasks.

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/104) · [telegra.ph](https://telegra.ph/GPT-56-Sol-Costs-143-per-Run-Fable-5-Costs-905--and-Neither-Clears-50-on-Real-React-Tasks-12-03)

### [Same Model, 230x the Price: How Provider Routing Quietly Inflates Your Coding Agent Bill](../articles/same-model-230x-the-price-how-provider-routing-quietly.md)

"Just pick a cheap model and move on." That's the standard advice for anyone building a coding agent on a budget, and it sounds reasonable until you look at what you actually paid, because on OpenR…

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/102) · [telegra.ph](https://telegra.ph/Same-Model-230x-the-Price-How-Provider-Routing-Quietly-Inflates-Your-Coding-Agent-Bill-12-01)

---

[All 93 write-ups](../README.md)

---

**Did this answer it?** [A star](https://github.com/xyzs996/llm-api-pricing) on the repository is the whole ask — it is what puts these in front of the next person looking; the data is CC BY and does not require starring.

**Want a figure that is not here yet?** [Say which metric, which provider, which unit](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=topics%2Fai-model-evaluation.md) — one required field, and the page you came from is already filled in.

**Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=topics%2Fai-model-evaluation.md) — corrections and counter-data are the point.
