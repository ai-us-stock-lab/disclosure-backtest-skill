# First Run Mini Demo

这个文件用于第一次测试 `disclosure-backtest`。  
目标不是研究 PayPal，也不是判断股票能不能买，而是演示这个 Skill 如何把“历史披露”与“后续披露”放到一张证据表里。

## 测试目标

验证 PayPal 在 2023 年给出的 FY2023 EPS guidance，是否被 2024 年披露的 FY2023 实际结果支持。

## 输入

```text
使用 disclosure-backtest。

不要给买卖建议，不要评价股价。

请验证下面这条公司历史披露，后续官方披露是否支持：

ticker: PYPL
company: PayPal Holdings
mode: single-claim
topic: FY2023 EPS guidance

历史披露：
PayPal 在 2023-02-09 的 Q4 & FY 2022 Results 中披露：
FY2023 GAAP EPS expected to be about $3.27; non-GAAP EPS expected to grow about 18% to about $4.87.

后续披露：
PayPal 在 2024-02-07 的 Q4 & FY 2023 Results 中披露：
FY2023 GAAP EPS was $3.84; non-GAAP EPS was $5.10.

请输出一张披露回测表，字段包括：
forward_statement, forward_date, target_period, actual_result, actual_date, verdict, time_status, counter_explanation, compliance_note。
```

## 预期输出

| ticker | company | topic | forward_statement | forward_date | target_period | actual_result | actual_date | verdict | time_status | counter_explanation | compliance_note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PYPL | PayPal Holdings | FY2023 EPS guidance | FY2023 GAAP EPS expected to be about $3.27; non-GAAP EPS expected to grow about 18% to about $4.87. | 2023-02-09 | FY2023 | FY2023 GAAP EPS was $3.84; non-GAAP EPS was $5.10. | 2024-02-07 | 兑现 | 按期兑现 | Actual EPS exceeded the initial guidance, but this only verifies the disclosure; it does not prove future business quality or stock performance. | 仅验证官方披露与后续结果，不构成买卖建议。 |

## 为什么这个例子适合作为第一次测试

- 只有一条历史披露。
- 有明确指标：GAAP EPS 和 non-GAAP EPS。
- 有明确目标期间：FY2023。
- 有明确后续披露：FY2023 实际结果。
- 不涉及股价、不涉及目标价、不涉及买卖建议。

## 下一步

跑通这个例子后，再尝试：

1. 换一个公司。
2. 换一个指标，例如 revenue outlook、RPO、capex。
3. 从 `single-claim` 扩展到 `quarter-pair`。
4. 最后再尝试 `3-year sweep`。
