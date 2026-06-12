# ORCL Demo

This demo is a sample for `disclosure-backtest`. It is not an Oracle investment view.

## Demo Setup

- ticker: ORCL
- company: Oracle Corporation
- historical window: FY25 Q4 and FY26 Q1
- comparison window: FY26 Q3
- topics: RPO, OCI/cloud revenue, capex

## Source Set

- Oracle FY25 Q4 8-K Exhibit 99.1, 2025-06-11: https://www.sec.gov/Archives/edgar/data/1341439/000095017025084831/orcl-ex99_1.htm
- Oracle FY26 Q1 8-K Exhibit 99.1, 2025-09-09: https://www.sec.gov/Archives/edgar/data/1341439/000119312525199175/orcl-ex99_1.htm
- Oracle FY26 Q3 8-K Exhibit 99.1, 2026-03-10: https://www.sec.gov/Archives/edgar/data/1341439/000119312526100148/orcl-ex99_1.htm
- Oracle FY26 Q3 Form 10-Q, filed 2026-03-11: https://www.sec.gov/Archives/edgar/data/1341439/000119312526101045/orcl-20260228.htm
- Oracle FY25 Form 10-K, filed 2025-06-18: https://www.sec.gov/Archives/edgar/data/1341439/000095017025087926/orcl-20250531.htm

## Demo Rows

| ticker | company | topic | forward_statement | forward_source_type | forward_source_title | forward_date | claim_made_period | target_period | expected_by_date | promised_metric_or_claim | actual_result | actual_source_type | actual_source_title | actual_date | actual_verification_period | verdict | time_status | evidence_link_or_reference | counter_explanation | confidence | compliance_note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ORCL | Oracle | RPO | FY26 RPO likely grow more than 100%. | 8-K Exhibit 99.1 | FY25 Q4 Results | 2025-06-11 | FY25 Q4 | FY2026 | FY2026 | RPO growth >100% | FY26 Q1 RPO $455B, up 359%; FY26 Q3 RPO $553B, up 325%. | 8-K Exhibit 99.1 | FY26 Q1 / Q3 Results | 2025-09-09; 2026-03-10 | FY26 Q1 / FY26 Q3 | 阶段性兑现 | 仍在窗口内 | SEC Exhibit 99.1 | RPO is not current revenue or profit; it may be recognized over multiple years. | High | Only verifies disclosure support; not investment advice. |
| ORCL | Oracle | OCI revenue | FY26 OCI revenue expected to grow 77% to $18B. | 8-K Exhibit 99.1 | FY26 Q1 Results | 2025-09-09 | FY26 Q1 | FY2026 | FY2026 | OCI revenue $18B | FY26 first 9 months OCI revenue $12.314B; Q3 OCI revenue $4.9B, up 84%. | 10-Q; 8-K Exhibit 99.1 | FY26 Q3 10-Q / Results | 2026-03-10; 2026-03-11 | FY26 first 9 months | 部分兑现 | 仍在窗口内 | SEC 10-Q; SEC Exhibit 99.1 | Full FY2026 was not complete at the comparison date. | Medium-High | Do not say the full-year target was already achieved. |
| ORCL | Oracle | capex | FY26 capex expected to be $50B. | 8-K Exhibit 99.1 | FY26 Q3 Results | 2026-03-10 | FY26 Q3 | FY2026 | FY2026 | capex $50B | FY26 first 9 months capital expenditures $39.170B. | 10-Q | FY26 Q3 10-Q | 2026-03-11 | FY26 first 9 months | 进行中 | 仍在窗口内 | SEC 10-Q | Capex is a capacity/cost-side metric, not revenue proof. | Medium | Do not write capex as inherently bullish or bearish. |
| ORCL | Oracle | datacenter / multicloud | Deliver 37 additional datacenters to three hyperscaler partners; MultiCloud revenue will grow substantially every quarter for several years. | 8-K Exhibit 99.1 | FY26 Q1 Results | 2025-09-09 | FY26 Q1 | several years | No precise date | 37 datacenters; MultiCloud revenue growth | FY26 Q3 disclosed Multicloud Database revenue up 531%, but did not itemize completion of the 37 datacenters. | 8-K Exhibit 99.1 | FY26 Q3 Results | 2026-03-10 | FY26 Q3 | 部分兑现 / 无法完整验证 | 无明确时间窗口 | SEC Exhibit 99.1 | Revenue growth supports the direction, but does not verify each datacenter delivery. | Medium | Must downgrade the wording; do not claim all datacenters were delivered. |

## Demo Takeaway

The useful output is not "Oracle is good" or "Oracle is bad".

The useful output is:

- Which management claims have later official support.
- Which claims are still in progress.
- Which claims cannot be fully verified.
- Which claims are still inside their original time window.
- Which claims have no precise time window and therefore cannot receive a clean time verdict.
- Which metrics should not be mixed together.
