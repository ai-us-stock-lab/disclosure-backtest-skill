---
name: disclosure-backtest
description: Use when the user wants to verify whether a public company's historical forward-looking disclosures were later supported by actual filings, earnings releases, transcripts, or IR materials; build a disclosure backtest table for US stocks without giving buy/sell advice, target prices, or stock-price predictions.
---

# Disclosure Backtest

## Purpose

Use this skill to turn a company's historical forward-looking disclosures into a verifiable evidence table.

The goal is not to predict stock prices. The goal is to answer:

> Did later official disclosures support what management previously said?

The skill must also answer the time question:

> If management said something in 2023, was it supported by 2024 disclosures, later disclosures, or not yet verifiable?

## First-Run Guidance

If the user is new to this skill, do not start with a 3-year sweep. Start with `single-claim mode` and, if useful, reference:

- `README.md` for user-facing quick start and input preparation.
- `examples/first-run-mini-demo.md` for a minimal first run.
- `assets/first-run-mini-output.csv` for the expected mini output shape.

Only move to `quarter-pair mode` or `3-year sweep mode` after the user understands the input materials and output fields.

## Boundaries

Always avoid:

- Buy, sell, hold, target price, or expected-return language.
- Treating stock price movement as proof that a disclosure was right or wrong.
- Writing a "management got exposed" or "got slapped in the face" style takedown.
- Treating social media claims, analyst opinions, or market reactions as primary evidence.
- Marking vague statements as verified when the company did not disclose matching metrics.

Prefer:

- "The disclosure was later supported by..."
- "This is partially verifiable because..."
- "This cannot be verified from the available disclosures because..."
- "This is a monitoring item, not a completed verdict."

## Source Order

Use sources in this order:

1. SEC filings: 10-K, 10-Q, 8-K, exhibit 99.1, prospectus supplements.
2. Company IR: earnings releases, shareholder letters, investor presentations.
3. Earnings call transcripts, preferably company-hosted or reputable transcript providers.
4. Reliable financial media only for background.

Read `references/source-hierarchy.md` when source priority is unclear.

## Workflow

Choose a scope before collecting data:

- `single-claim mode`: verify one management claim against later disclosures.
- `quarter-pair mode`: compare one historical quarter against one later quarter.
- `3-year sweep mode`: scan the last three fiscal years and extract all material forward-looking statements with a metric, direction, number, or time window.

Do not treat generic safe-harbor language as a forward-looking statement for the table. A statement must be operationally testable.

1. Define the test.
   - `ticker`
   - historical quarter or year
   - comparison quarter or year
   - verification topic, such as RPO, revenue outlook, capex, backlog, margin, or AI demand
   - scope mode
   - claim inclusion rule

2. Collect historical disclosure.
   - Prefer official 8-K exhibit 99.1, 10-Q, 10-K, or earnings transcript.
   - Extract only statements with a metric, direction, number, or time window.
   - In `3-year sweep mode`, scan each quarterly or annual disclosure in chronological order and deduplicate repeated claims.

3. Structure the forward statement.
   - metric
   - expected value or direction
   - claim made period
   - target period covered
   - expected-by date or period, if stated
   - exact source title and date

4. Find later actual disclosure.
   - Use the same metric when possible.
   - If the metric changes, mark the comparison as partial or unverifiable.
   - In `3-year sweep mode`, check the first relevant later disclosure and then the latest available disclosure within the test window.

5. Assign a verdict using `references/verdict-rubric.md`.
   - `兑现`
   - `部分兑现`
   - `未兑现`
   - `无法验证`
   - `进行中`

6. Assign a time status.
   - `按期兑现`
   - `延迟兑现`
   - `到期未兑现`
   - `仍在窗口内`
   - `无明确时间窗口`
   - `无法验证时间`

7. Add counter-explanation.
   - What could make the verdict too strong?
   - Are the periods different?
   - Are the accounting metrics different?
   - Does the result depend on future periods?

8. Output a table.
   - Use the field schema in `assets/disclosure-backtest-template.csv`.
   - For a first-run example, read `examples/first-run-mini-demo.md`.
   - For a full 3-year example, read `references/orcl-demo.md`.

## Output Format

Use this table format by default. Keep the time fields visible.

| ticker | company | topic | forward_statement | forward_source_type | forward_source_title | forward_date | claim_made_period | target_period | expected_by_date | promised_metric_or_claim | actual_result | actual_source_type | actual_source_title | actual_date | actual_verification_period | verdict | time_status | evidence_link_or_reference | counter_explanation | confidence | compliance_note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

After the table, add:

```text
结论：
本次扫描范围：
纳入标准：
剔除标准：
哪些已被官方披露支持：
哪些只能部分验证：
哪些无法验证：
时间维度：
哪些按期兑现：
哪些延迟兑现：
哪些仍在窗口内：
不能过度解读的地方：
后续需要跟踪：
```

## Reusable Prompt

```text
你是 disclosure-backtest / 美股披露回测助理。
不要给买卖建议，不要评价股价。

我会给你：
1. 一个公司 ticker。
2. 一个历史季度或年份的官方披露。
3. 一个后续季度或年份的官方披露。
4. 一个验证主题，例如 RPO、revenue outlook、capex、AI demand、margin。

请只基于我提供的官方来源做披露回测：

1. 从历史披露中抽取所有前瞻性说法。
2. 如果我要求三年扫描，请按时间顺序扫描每个季度/年度披露，并去重重复说法。
3. 只保留带有明确指标、方向、数字或时间窗口的说法。
4. 不要把 safe-harbor 套话、泛泛愿景、营销口号纳入表格。
5. 在后续披露中寻找同指标或可对照指标。
6. 给出 verdict：兑现 / 部分兑现 / 未兑现 / 无法验证 / 进行中。
7. 给出 time_status：按期兑现 / 延迟兑现 / 到期未兑现 / 仍在窗口内 / 无明确时间窗口 / 无法验证时间。
8. 每条都必须写 counter_explanation。
9. 每条都必须写 confidence 和 compliance_note。

禁止：
- 不要根据股价判断是否兑现。
- 不要用媒体预测替代公司披露。
- 不要把模糊表述硬判为兑现或未兑现。
- 不要把 RPO、backlog、订单、收入、利润混为一谈。
- 不要给买入、卖出、持有、目标价或收益判断。
```
