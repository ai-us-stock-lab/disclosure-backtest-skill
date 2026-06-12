# Disclosure Backtest / 美股披露回测

`disclosure-backtest` 是一个用于美股研究的 Codex Skill。

它不预测股价，不给买卖建议，也不输出目标价。它只回答一个更具体的问题：

> 公司过去说过的话，后来的官方披露有没有支持？

## 30 秒理解

很多人只看最新财报，但很少回头检查：管理层几季前、几年前说过的增长、订单、capex、margin、AI demand，后来到底有没有被官方披露支持。

这个 Skill 做的事情是：

1. 从历史官方披露里抽出可验证的前瞻性说法。
2. 找后续官方披露里的实际结果。
3. 做成一张证据表。
4. 标记：兑现、部分兑现、未兑现、无法验证、进行中。
5. 同时标记时间状态：按期兑现、仍在窗口内、到期未兑现等。

## Quick Start：5 分钟跑一个最小例子

先不要做三年扫描。第一次使用建议跑一个最小样例。

### 安装/放置位置

如果你只是想看例子，直接阅读本目录即可。

如果你想让 Codex 作为 skill 使用，一般把整个目录放到你的 Codex skills 目录下，例如：

```text
%USERPROFILE%\.codex\skills\disclosure-backtest
```

本项目当前开发目录是：

```text
codex_skills/disclosure-backtest
```

公开发布到 GitHub 后，用户可以下载整个 `disclosure-backtest` 文件夹，再放入自己的 skills 目录。

### 1. 准备两段官方披露

你只需要准备：

- 一段历史披露：公司当时说了什么。
- 一段后续披露：后来实际披露了什么。

可以来自：

- SEC 8-K Exhibit 99.1
- 10-Q / 10-K
- 公司 IR earnings release
- 公司或可靠来源的 earnings call transcript

### 2. 复制这个 prompt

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

### 3. 你应该得到类似结果

| ticker | topic | forward_statement | actual_result | verdict | time_status |
|---|---|---|---|---|---|
| PYPL | FY2023 EPS guidance | FY2023 GAAP EPS expected to be about $3.27; non-GAAP EPS expected to grow about 18% to about $4.87. | FY2023 GAAP EPS was $3.84; non-GAAP EPS was $5.10. | 兑现 | 按期兑现 |

完整迷你样例见：

- `examples/first-run-mini-demo.md`
- `assets/first-run-mini-output.csv`

## 输入材料怎么准备

### 必填输入

| 输入 | 说明 | 示例 |
|---|---|---|
| ticker | 股票代码 | `ORCL`, `PYPL`, `DIS` |
| company | 公司名称 | Oracle Corporation |
| mode | 回测模式 | `single-claim`, `quarter-pair`, `3-year sweep` |
| topic | 验证主题 | RPO, revenue outlook, capex, margin, AI demand |
| historical disclosure | 历史披露文本或来源 | 2023 Q4 earnings release |
| later disclosure | 后续披露文本或来源 | 2024 Q4 earnings release |

### 可选输入

| 输入 | 说明 |
|---|---|
| claim inclusion rule | 什么样的前瞻说法可以纳入表格 |
| claim exclusion rule | 什么样的话术要剔除 |
| source preference | 只用 SEC、只用 IR、是否允许 transcript |
| output format | Markdown 表格、CSV、简化版摘要 |

### 材料可以怎么给

你可以给完整文件，也可以先给片段。第一次使用建议给片段：

```text
历史披露片段：
[粘贴管理层 guidance 或 earnings release 里的相关段落]

后续披露片段：
[粘贴后续实际结果段落]
```

如果你只给链接，Codex 可能需要联网或工具权限才能读取。为了稳定，建议直接粘贴关键段落。

## 三种模式

### 1. Single-claim mode

验证单个管理层说法。

适合第一次使用。

例子：

> PYPL 在 2023 年给出的 FY2023 EPS guidance，2024 年披露的全年结果有没有支持？

### 2. Quarter-pair mode

比较一个历史季度和一个后续季度。

适合做一篇文章里的小案例。

例子：

> 对比 ORCL FY2025 Q4 的 FY2026 云收入展望，和 FY2026 Q3 已披露结果。

### 3. 3-year sweep mode

扫描最近三年官方披露，抽取所有实质性 forward-looking statements，并逐条对照后续披露。

适合深度研究，不建议第一次上手就用。

纳入标准：

- 有明确指标、方向、数字或时间窗口。
- 可以被后续官方披露验证。
- 对业务理解有实质意义。

剔除标准：

- Safe harbor boilerplate。
- 泛泛的乐观表述。
- 没有指标、没有时间窗口、没有可验证对象的营销叙事。
- 股价、估值、市场反应。

## 输出字段

默认输出字段见：

- `assets/disclosure-backtest-template.csv`

核心字段包括：

| 字段 | 含义 |
|---|---|
| `forward_statement` | 公司当时说了什么 |
| `claim_made_period` | 这句话是什么期间说的 |
| `target_period` | 它指向哪个未来期间 |
| `expected_by_date` | 如果有明确时间窗口，预计何时验证 |
| `actual_result` | 后来官方披露了什么 |
| `verdict` | 兑现 / 部分兑现 / 未兑现 / 无法验证 / 进行中 |
| `time_status` | 按期兑现 / 延迟兑现 / 到期未兑现 / 仍在窗口内 / 无明确时间窗口 / 无法验证时间 |
| `counter_explanation` | 为什么这个判断不能说得太满 |
| `compliance_note` | 避免被误读成荐股或收益判断 |

## Verdict 和 Time Status 的区别

| 项目 | 回答的问题 | 示例 |
|---|---|---|
| `verdict` | 后续披露有没有支持这句话？ | 兑现、部分兑现、无法验证 |
| `time_status` | 是否在承诺或暗示的时间窗口内发生？ | 按期兑现、仍在窗口内、到期未兑现 |

一个披露可以是：

- `verdict = 进行中`
- `time_status = 仍在窗口内`

这表示：它还没到该下结论的时候。

## 常见误用

| 误用 | 正确做法 |
|---|---|
| 问“这只股票能买吗？” | 改问“公司过去的某条披露，后续是否被官方数据支持？” |
| 用股价涨跌判断披露对错 | 只用官方披露、财报、电话会或 IR 材料验证 |
| 把 vague claims 写进表格 | 只有带指标、方向、数字或时间窗口的说法才进表 |
| 把 RPO、订单、收入、利润混成一个指标 | 指标口径必须一致，不一致就标记部分验证或无法验证 |
| 忽略 non-GAAP 口径变化 | 如果 methodology 变化，要写进 counter_explanation |
| 以为 skill 会自动联网抓 SEC | 默认不会。请提供文本、文件或明确授权工具读取 |

## 样例文件

| 文件 | 用途 |
|---|---|
| `examples/first-run-mini-demo.md` | 第一次使用的最小样例 |
| `assets/first-run-mini-output.csv` | 最小样例的 CSV 输出 |
| `assets/orcl-3y-sample-output.csv` | ORCL 三年扫描样例 |
| `assets/dis-3y-test-output.csv` | DIS 泛化测试样例 |
| `assets/pypl-counterexample-test-output.csv` | PYPL 反例与边界样例 |
| `references/verdict-rubric.md` | 判断标准 |
| `references/source-hierarchy.md` | 来源优先级 |

## ORCL 三年样例

样例文件：

- `assets/orcl-3y-sample-output.csv`

样例范围：

- Company: Oracle Corporation
- Ticker: ORCL
- Window: FY2024 Q3 至 FY2026 Q3
- Sources: SEC 8-K Exhibit 99.1 / Oracle official earnings releases
- Records: 17 条实质性 forward-looking disclosure backtest

样例结论：

- RPO 和 OCI / Cloud Infrastructure 增长相关披露，后续多数得到官方披露支持。
- FY2025 double-digit revenue growth 这类说法只能算部分兑现，因为 FY2025 total revenue 实际增长为 8% USD / 9% constant currency。
- MultiCloud revenue 增长很强，但不能用收入增长直接证明所有 datacenter 交付都完成。
- FY2026 / FY2027 的 revenue、capex guidance 仍在窗口内，不能当成已经兑现。

## 使用 Prompt 模板

```text
你是 disclosure-backtest / 美股披露回测助理。
不要给买卖建议，不要评价股价。

请对 [ticker] 做 [single-claim / quarter-pair / 3-year sweep] 披露回测。

只使用官方来源：
- SEC 10-K / 10-Q / 8-K / Exhibit 99.1
- 公司 IR earnings release
- earnings call transcript

验证主题：
[写 RPO / revenue outlook / capex / margin / AI demand / backlog 等]

历史披露：
[粘贴历史披露文本或列出文件名]

后续披露：
[粘贴后续披露文本或列出文件名]

请输出：
1. 历史 forward-looking statement
2. 说法来源、日期、期间
3. 对应后续披露
4. verdict
5. time_status
6. counter_explanation
7. compliance_note

禁止：
- 不要给买入、卖出、持有、目标价或收益判断。
- 不要用股价表现判断披露是否兑现。
- 不要把 vague claims 硬判为兑现。
- 不要把 RPO、backlog、订单、收入、利润混为一谈。
```

## 公开内容边界

如果把这个 Skill 用于公开内容、课程、社群分享或研究笔记，建议使用以下表述：

可以说：

- “我用 AI 把公司过去的披露和后来的结果做了对照。”
- “这条披露被后续官方数据支持 / 只能部分验证 / 仍在窗口内。”

不要说：

- “AI 判断这只股票能买。”
- “公司说法兑现，所以股价应该涨。”
- “公司没兑现，所以一定不能投。”

## Roadmap

- 增加更多非 AI 基建公司的样例。
- 增加 sample CSV 自动生成脚本。
- 增加 README 截图和公开内容示例。
- 增加更多 verdict/time_status 的边界案例。
