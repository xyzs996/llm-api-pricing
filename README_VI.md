# Tác nhân lập trình AI thực sự tốn bao nhiêu: 1292 con số, mỗi con số kèm câu gốc và ngày

[English](./README.md) · [中文](./README_CN.md) · [Español](./README_ES.md) · [日本語](./README_JA.md) · [한국어](./README_KO.md) · **Tiếng Việt** · [Français](./README_FR.md) · [Deutsch](./README_DE.md) · [Русский](./README_RU.md) · [Bahasa Indonesia](./README_ID.md)

[![figures](https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fxyzs996%2Fllm-api-pricing%40main%2Fdata%2Fbadges%2Ffigures.json)](https://github.com/xyzs996/llm-api-pricing/blob/main/figures.md) [![writeups](https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fxyzs996%2Fllm-api-pricing%40main%2Fdata%2Fbadges%2Fwriteups.json)](https://spectracodeai.com/) [![updated](https://img.shields.io/endpoint?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fxyzs996%2Fllm-api-pricing%40main%2Fdata%2Fbadges%2Fupdated.json)](https://github.com/xyzs996/llm-api-pricing/releases) [![license](https://img.shields.io/badge/data-CC%20BY%204.0-blue)](https://github.com/xyzs996/llm-api-pricing/blob/main/LICENSE)

Một bộ dữ liệu mở. Mọi con số xuất hiện trong 95 ghi chép thực đo — giá, phần trăm, bội số, số token, thời lượng — đều được tách thành một dòng, **kèm nguyên câu chứa nó và ngày công bố**.

## Hôm nay chạy agent tốn bao nhiêu

131 mô hình được xếp hạng trong một hạng mục *agents* của Design Arena, kèm **giá niêm yết** cho mỗi triệu token — không phải hóa đơn của bạn: cache, batch và từng nhà cung cấp tính khác nhau. Lấy từ danh mục công khai của OpenRouter, đọc lần cuối ngày 2027-01-01. Ba mô hình rẻ nhất:

| $ in / 1M | $ out / 1M | Model | Best agents rank |
| --- | --- | --- | --- |
| $0.023 | $0.068 | GLM 5.3 Flash `batch` | #31 pdf |
| $0.035 | $0.1405 | Hy4.1 flash | #24 fullstack |
| $0.035 | $0.149 | DeepSeek V4.1 Flash 1017 `batch` | #14 spreadsheet |

[Toàn bộ 131 mô hình](prices.md) · [JSON](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.json) · [CSV](https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/prices.csv)

**Cùng một con số, hai câu trả lời trái ngược.** Google và xAI đều chuyển sang mức giá cao ở 200,000 token đầu vào, nhưng một prompt đúng bằng 200,000 lại được tính giá rẻ ở Google và giá đắt ở xAI. Các bảng giá khác chỉ in con số rồi dừng ở đó. Bên nào tính theo cách nào, trích nguyên văn từ trang của chính nhà cung cấp kèm ngày kiểm tra: [same number, opposite answer](prices.md#same-number-opposite-answer) (tiếng Anh).

**Bảng trên là giá niêm yết. Không hóa đơn nào khớp với nó.** Thứ làm con số dịch chuyển là cache hit, lần thử lại, và phần ngữ cảnh bạn trả tiền để gửi đi hai lần — không catalog nào cho thấy những thứ đó. Có một bài đi tìm đúng khoảng chênh ấy: [tiền token thực sự chảy đi đâu](https://github.com/xyzs996/llm-api-pricing/discussions/37). Bài kết lại bằng câu hỏi duy nhất mà bảng này không trả lời được — **tháng trước bạn trả bao nhiêu, và bao nhiêu trong đó là ngữ cảnh bạn tiếc khi phải gửi lại?** Trang đó có ô trả lời; trang này thì không.

## Xem số trước

Những dòng dưới đây là **nguyên văn tiếng Anh**, không dịch: tách khỏi câu gốc thì con số không kiểm chứng được — `$1.43` có thể là mỗi triệu token, mỗi tháng, hoặc mỗi chỗ ngồi.

| Figure | The sentence it came from | Write-up |
| --- | --- | --- |
| `$0.761` | On 2026-10-31, a Chinese benchmark roundup published something you almost never see in English-language model comparisons: a per-successful-task cost column sitting right next to the score column, and in that column GPT-6.1 Sol came in at $0.761 per successful task on LiveBench 2.0. | [The Same Model Costs 10x Less at 12:01 PM — What Chinese LLM Pricing Pages Don't Tell You About Coding-Agent Bills](articles/the-same-model-costs-10x-less-at-12-01-pm-what-chinese-llm.md) |
| `$0.01` | The pricing detail is what makes it repeatable rather than lucky: users bring their own API keys and pay Anthropic or OpenAI directly at something like $0.01 per post, while the founder charges a $5–10 monthly platform fee. | [We Hit Product Hunt Top 5 and Got Zero Paying Customers. Reddit and LinkedIn Got Us Ten.](articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers.md) |
| `$40,000` | A company routinely using Codex and Claude on very large codebases reports spending $40,000 to $50,000 a month, and the costs are rising as usage grows — even though they're getting positive ROI. | [Self-Hosting an Open LLM Costs $10k/Month Before Your First User — Here's the Real Math](articles/self-hosting-an-open-llm-costs-10k-month-before-your-first.md) |
| `$10k` | And if you already have an audience, none of this applies to you — 55k followers and a 6k email list got one founder 10 paying customers in two weeks and $10k ARR in six months, with no cold outreach at all. | [20 Reddit Conversations a Day, 30 Paying Customers in 6 Weeks — Why Manual Beats Every Channel](articles/20-reddit-conversations-a-day-30-paying-customers-in-6.md) |
| `$1,000` | One backend generation benchmark run is roughly 200–300M tokens, about $1,000–$1,500 per model at GPT-5.5 pricing, which is why the practical filter becomes endpoints under $0.25 per million tokens or models that fit on a 64GB unified-memory laptop. | [The Hidden Costs of Cheap AI Tokens: Why Your Bill Might Be Higher Than You Think](articles/the-hidden-costs-of-cheap-ai-tokens-why-your-bill-might-be.md) |
| `$3` | While Kimi K3 sits higher at $3 per million input tokens and $15 per million output, against $10/$50 for Anthropic's Fable 5, or 30% of the cost, with an intelligence index of 59.7 against 62.1, that three-point gap is what the discount buys for translation, Q&A and code generation. | [I Moved My Coding Agent Off Claude to Chinese Free Tiers. Here's What the Pricing Pages Don't Tell You](articles/i-moved-my-coding-agent-off-claude-to-chinese-free-tiers.md) |
| `$2,150` | On 20 October 2026, the founder of ReelDrop posted two months of numbers to r/SaaS: 1,118 signups in PostHog, 28 paying customers in Stripe, roughly CA$2,150 collected after refunds and before Stripe fees. | [1,118 Signups, 28 Paying Customers — and Why 83% of That "Google" Traffic Was Fake Attribution](articles/1-118-signups-28-paying-customers-and-why-83-of-that-google.md) |
| `$4,500` | One AI micro-SaaS built 90% of its traffic from raw native content on TikTok and Instagram Reels — messy voice notes versus the cleaned-up output — and reached roughly 6,000 users and $4,500 MRR before selling at a low-to-mid five-figure price. | [1,215 of My 1,463 Google Clicks Were Brand Searches — Auditing First-Touch Attribution Before You Cut Another Channel](articles/1-215-of-my-1-463-google-clicks-were-brand-searches.md) |
| `$5` | One founder started Google Ads at $5 per day across India and US campaigns, saw 7-8 users per day arrive, and converted that into more than 20 paying customers over 65 days. | [Top 5 on Product Hunt, Zero Paying Customers: The Channel Ledger That Decides Your Launch Budget](articles/top-5-on-product-hunt-zero-paying-customers-the-channel.md) |
| `$1` | Because per-million-token pricing is the least informative number in the entire market, the high-end tier — GLM5.2, Qwen3.7 Max and friends — sits around $1 per million tokens, roughly 5x the low-end tier, with inference gross margins of 10–20%, which is the kind of figure that tells you far less than it seems to about what you actually get for the money you spend. | [GPT 5.6 Sol Costs $1.43 per Run, Fable 5 Costs $9.05 — and Neither Clears 50% on Real React Tasks](articles/gpt-5-6-sol-costs-1-43-per-run-fable-5-costs-9-05-and.md) |
| `$9` | A product charging $9/month picked up its second and third customers from a subreddit post while still "pretty primitive." Another landed its first two paying users on a Pro tier at $3.99/month or $24.99/year, with only the household organizer needing a subscription. | [We Hit Product Hunt Top 5 and Got Zero Paying Customers. A Reddit Post Got Us Five.](articles/we-hit-product-hunt-top-5-and-got-zero-paying-customers-a.md) |
| `$60` | "Just pick a cheap model and move on." That's the standard advice for anyone building a coding agent on a budget, and it sounds reasonable until you look at what you actually paid, because on OpenRouter, selecting Alibaba as the inference provider for Qwen 3 Coder can push output cost to $60 per million tokens — for the same model that costs a fraction of that elsewhere. | [Same Model, 230x the Price: How Provider Routing Quietly Inflates Your Coding Agent Bill](articles/same-model-230x-the-price-how-provider-routing-quietly.md) |

[Toàn bộ 1292 dòng](figures.md)

```
curl -s https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.json
curl -s https://cdn.jsdelivr.net/gh/xyzs996/llm-api-pricing@main/data/figures.csv
```

Trường `published` là ngày bài đó được đăng, **không phải ngày mức giá đó còn hiệu lực**. Giá thay đổi liên tục, hãy đọc mỗi dòng theo đúng ngày của nó.

## Bài viết

Bài viết bằng **tiếng Anh**, ở đây: https://spectracodeai.com/ — có bảng số, trang theo chủ đề và trang theo nhà cung cấp. Nếu chỉ cần số, hai dòng `curl` bên trên là đủ.

## Nói một câu

- **Gắn sao cho kho này** để theo dõi cập nhật. Dữ liệu là CC BY: có sao hay không cũng không đổi điều bạn được làm với nó. Cái nó đổi là **người tiếp theo tìm những con số này** có tìm ra hay không: GitHub tính số sao khi xếp kết quả tìm kiếm và khi gợi ý các kho tương tự.
- **Số sai?** Nếu một mức giá đã đổi, hoặc bạn tự đo ra số khác — hãy mở một issue. Kho này sinh ra để làm việc đó. ([issue](https://github.com/xyzs996/llm-api-pricing/issues/new?template=correction.yml))
- **Thiếu con số bạn cần?** Nói rõ chỉ số nào, nhà cung cấp nào, đơn vị gì — chỉ một dòng. Biểu mẫu chỉ có một ô bắt buộc, và yêu cầu sẽ được đưa thành dòng mới. ([form](https://github.com/xyzs996/llm-api-pricing/issues/new?template=figure.yml))

---

CC BY 4.0: sao chép, đăng lại, chỉnh sửa, bán lại đều được. Một điều kiện: ghi nguồn, một liên kết về https://spectracodeai.com/ là đủ.
