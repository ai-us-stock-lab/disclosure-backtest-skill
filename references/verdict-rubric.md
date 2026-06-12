# Verdict Rubric

## 兑现

Use only when:

- The later disclosure uses the same metric or a directly comparable metric.
- The time period matches the original claim.
- The reported result satisfies or exceeds the original claim.
- The source is official or primary.

Example: management said FY2026 RPO would grow more than 100%, and later official disclosures show FY2026 Q1 and Q3 RPO growth above 100%.

## 部分兑现

Use when:

- Direction is supported, but the full period is not complete.
- A related metric supports the claim, but the exact metric is unavailable.
- The claim contains multiple parts and only some are verifiable.
- The later disclosure supports demand but not delivery, margin, or cash conversion.

## 未兑现

Use when:

- The same metric and period are available.
- The result clearly falls below the stated claim.
- There is no plausible period or definition mismatch explaining the gap.

Avoid this verdict when the period has not ended.

## 无法验证

Use when:

- The original statement is vague.
- The company changed metric definitions.
- The later disclosure does not provide the required metric.
- The statement uses a long or unclear time window.
- The claim depends on customer identity, delivery detail, or capacity data that was not disclosed.

## 进行中

Use when:

- The claim has a clear metric and period.
- The comparison period is not yet complete.
- Interim results are available but cannot support a final verdict.

## Time Status

### 按期兑现

Use when:

- The original disclosure gave a clear target period or expected-by date.
- The later official disclosure supports the claim within that period.

Example: a company says in 2023 that FY2024 revenue should reach a target, and the FY2024 10-K or Q4 earnings release supports that target.

### 延迟兑现

Use when:

- The original target was not supported within the expected period.
- A later official disclosure supports the claim after the original period.
- The delay should be visible in `actual_verification_period`.

### 到期未兑现

Use when:

- The target period has ended.
- The same metric or a directly comparable metric is available.
- The official result does not support the original claim.

### 仍在窗口内

Use when:

- The target period has not ended.
- Interim disclosures exist but are not enough for a final time verdict.

### 无明确时间窗口

Use when:

- The original claim does not state a target period.
- It says "over time", "in coming years", "long term", or similar vague language.

### 无法验证时间

Use when:

- The metric may be verifiable, but the timing cannot be verified because the company changed disclosure cadence, stopped reporting the metric, or gave no comparable period.

## Confidence

- High: same metric, same period, primary source.
- Medium: related metric or interim period.
- Low: indirect evidence, incomplete sources, or fuzzy language.
