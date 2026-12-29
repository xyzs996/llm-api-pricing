# LLM

7 of the 93 write-ups here are tagged LLM. Every figure quoted below is in the [figures table](../figures.md) with the sentence it came from.

## The figures

- **$40,000** — A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. [→](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- **$0.26** — DeepSeek V3.2 under the OpenClaw framework runs $0.26 per million input tokens and $0.38 per million output — the cheapest option in that comparison, with structured output. [→](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)
- **$1,000** — One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$0.06** — Models in the low tier price at $0.06–$0.20 per million tokens, and DeepSeek's V4 series adds peak-hour pricing on top of that, which means that if your agent runs during business hours, you're paying the peak rate for most of your traffic. [→](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)
- **$3** — A developer running three agents for daily work — email, calendar, research — reported a real cost of roughly $3–5 per month on DeepSeek V4 Flash, against $200–260 per month for the same workload on Opus 4.7. [→](../articles/deepseek-s-peak-hour-price-is-double-how-to-schedule-your.md)
- **$3** — At $3–5, the savings are a few dollars, and the engineering — scheduler changes, retry handling, a queue, monitoring for jobs that did not fire — costs more than it returns. [→](../articles/deepseek-s-peak-hour-price-is-double-how-to-schedule-your.md)
- **$0.87** — If you think in dollars, another data point puts DeepSeek V4 at $0.87 per million output tokens, against GLM-5.2 at $4.4 and Kimi K3 at $15, while a third puts V4-Flash at $0.028 per million tokens, which is an order of magnitude off the previous figures. [→](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)
- **$0.87** — In dollar terms the same source group puts DeepSeek V4 output at $0.87 per million tokens against GLM-5.2 at $4.4 and Kimi K3 at $15, which is the other half of why the cheap tier is where I start. [→](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)

[All figures, 1253 rows](../figures.md)

## The write-ups

### [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](../articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md)

"Self-host an open-source LLM and you'll stop paying the API tax — a single 8×A100 box pays for itself."

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/112) · [telegra.ph](https://telegra.ph/Self-Hosting-an-Open-LLM-Costs-10kMonth-Before-Your-First-User--Heres-the-Real-Math-12-29)

### [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](../articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md)

If you're picking a model for a coding agent and your selection process is "sort by price per million tokens, take the cheapest," this article is for you, whereas if you're running a single chat co…

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/110) · [telegra.ph](https://telegra.ph/The-Hidden-Costs-of-Cheap-AI-Tokens-Why-Your-Bill-Might-Be-Higher-Than-You-Think-12-25)

### [DeepSeek's Peak-Hour Price Is Double — How to Schedule Your Batch Agent Jobs Around It](../articles/deepseek-s-peak-hour-price-is-double-how-to-schedule-your.md)

This one is for independent developers running batch coding agent jobs and paying per token.

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/99) · [telegra.ph](https://telegra.ph/DeepSeeks-Peak-Hour-Price-Is-Double--How-to-Schedule-Your-Batch-Agent-Jobs-Around-It-11-27)

### [I Ran DeepSeek V4-Pro and GLM-4-Flash in the Same Coding Agent. One Took 24 Minutes and Deployed Without Asking.](../articles/i-ran-deepseek-v4-pro-and-glm-4-flash-in-the-same-coding.md)

DeepSeek V4-Pro took 24 minutes to build a recruiting site inside Claude Code, then skipped the skill constraint that said it must confirm the deployment domain with the user, because it picked `ca…

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/97) · [telegra.ph](https://telegra.ph/I-Ran-DeepSeek-V4-Pro-and-GLM-4-Flash-in-the-Same-Coding-Agent-One-Took-24-Minutes-and-Deployed-Without-Asking-11-24)

### [The Cheap Model Is 50x Cheaper Until It Gets Banned: Real Per-Token Costs vs. What Actually Breaks](../articles/the-cheap-model-is-50x-cheaper-until-it-gets-banned-real.md)

DeepSeek V3.2 costs $0.26 per million input tokens and $0.38 per million output tokens.

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/95) · [telegra.ph](https://telegra.ph/The-Cheap-Model-Is-50x-Cheaper-Until-It-Gets-Banned-Real-Per-Token-Costs-vs-What-Actually-Breaks-11-20)

### [This Open-Source Code Review Tool Beats Claude — With 1/9 the Tokens](../articles/this-open-source-code-review-tool-beats-claude-with-1-9-the.md)

On July 24, 2026, Alibaba open-sourced Open Code Review, a hybrid code review tool that outperformed Claude Code in a benchmark across 200 real pull requests pulled from 50 active open-source repos…

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/86) · [telegra.ph](https://telegra.ph/This-Open-Source-Code-Review-Tool-Beats-Claude--With-19-the-Tokens-11-07)

### [Chinese Models Are Not 2x Cheaper Once Your Agent Starts Caching](../articles/chinese-models-are-not-2x-cheaper-once-your-agent-starts.md)

Line up 40 models by the price on the card and the Chinese ones look like a rout: the median lists at $0.81 per million input tokens against $2.00 for the American ones, a gap of 2.47x.

[reply box](https://github.com/xyzs996/llm-api-pricing/discussions/66) · [telegra.ph](https://telegra.ph/Chinese-Models-Are-Not-2x-Cheaper-Once-Your-Agent-Starts-Caching-08-24)

---

[All 93 write-ups](../README.md)

---

**Did this answer it?** [A star](https://github.com/xyzs996/llm-api-pricing) on the repository is the whole ask — it is what puts these in front of the next person looking; the data is CC BY and does not require starring.

**Want a figure that is not here yet?** [Say which metric, which provider, which unit](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml&came_from=topics%2Fllm.md) — one required field, and the page you came from is already filled in.

**Got a better number?** [Open an issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml&where=topics%2Fllm.md) — corrections and counter-data are the point.
