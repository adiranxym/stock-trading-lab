# Phase 1: A-Share Market Data Source Validation

- Status: preliminary validation completed; conditionally suitable for a local prototype; production selection not completed.
- Research date: 2026-12-14 (Asia/Shanghai).
- Project: Stock Trading Lab, personal A-share swing-trading research system.
- Original work area: local Codex project directory.

## Goal and scope

Evaluate market-data sources available in the existing Mac environment without additional installation. Checks focused on Shanghai/Shenzhen symbol mapping, daily OHLCV, volume units, adjustment support, suspension fields, free-use conditions, and connectivity. Samples were Shanghai 600519 and Shenzhen 000001.

This phase was data-source validation only. No application code was created, no software was installed, and no system configuration was changed. Missing data and unexecuted comparisons are marked unverified.

## Execution environment

- Python: CPython 3.12.7, based on the prior environment audit.
- Locally importable: pytdx, akshare 1.19.1, and baostock (module-reported version string 00.9.40).
- A local tdx-pro skill and its market-data script were available.
- Ordinary sandbox network requests failed; a retry outside the sandbox succeeded for BaoStock. Network behavior differed by execution environment and the root cause was not established.

## BaoStock observed result

Using the installed BaoStock Python API, login() and query_history_k_data_plus() were called for daily data from 2026-12-01 through 2026-12-14, with adjustment flag 3 (unadjusted). Login and query initially succeeded.

| Security | Returned code | Rows | Returned date range | 2026-12-01 OHLC | 2026-12-11 OHLC | 2026-12-11 volume / amount |
|---|---|---:|---|---|---|---|
| Kweichow Moutai | sh.600519 | 9 | 2026-12-01 to 2026-12-11 | 1464.33 / 1486.43 / 1450.10 / 1481.06 | 1538.68 / 1550.00 / 1510.60 / 1542.00 | 4,968,462 shares / RMB 7,631,113,357.70 |
| Ping An Bank | sz.000001 | 9 | 2026-12-01 to 2026-12-11 | 12.16 / 12.25 / 12.06 / 12.16 | 12.10 / 12.13 / 12.00 / 12.10 | 175,003,913 shares / RMB 2,112,116,385.00 |

Returned fields included date, code, OHLC, preclose, volume, amount, adjustflag, turn, tradestatus, pctChg, and isST. The latest returned date was December 11. The request was made before the December 14 session close, so this result alone does not establish a closing-data delay. Official documentation states that daily data is updated at approximately 17:30 on trading days.

## Other candidate sources

| Source | Test in the observed environment | Result |
|---|---|---|
| tdx-pro / pytdx | Requested 8 daily bars for both samples; connection failed in ordinary and outside-sandbox retries | Unavailable in this test; not proof of permanent service unavailability |
| AkShare / Eastmoney historical API | AkShare request for Shanghai and Shenzhen samples failed in sandbox; remote connection was closed outside sandbox | No comparison data returned |
| BaoStock | Login and daily queries initially succeeded for both samples | Only source that returned sample data in the initial test |

## Field and rule observations

- Symbol mapping passed for the two samples: 600519 → sh.600519; 000001 → sz.000001.
- Daily OHLCV sample retrieval passed; each security returned nine records with non-empty price, volume, and amount fields.
- Official volume unit is shares. Do not treat the value as lots; conversion to lots must explicitly apply 100 shares per lot.
- Official amount unit is RMB yuan. Preserve it separately from volume.
- API documents adjustflag 3 as unadjusted, 2 as forward-adjusted, and 1 as backward-adjusted. Only unadjusted data was tested. Numerical differences across adjustment flags were not checked. The provider notes its adjusted percentage-change algorithm may differ from other vendors.
- tradestatus=0 indicates suspension. Documentation says suspended daily bars use previous close for OHLC and zero volume/amount. No actual suspended sample was tested.
- No direct upper/lower price-limit fields were returned. These require separate date-aware rules by security type, ST status, listing stage, and applicable regulation.
- T+1 and fees are not fields in this quote response; model separately in any future trading-rules or backtest module.
- Intraday data was not validated. The current research focus is swing trading and daily bars.

## Free-use conditions and limitations

BaoStock's official help describes the platform as free and open source without registration, and documents daily/weekly/monthly coverage from 1990-12-19 to present, with daily updates around 17:30 on trading days. This research did not verify commercial-use rights, redistribution rights, service-level commitments, or cloud availability. Free access does not imply a production service commitment.

References:
- BaoStock help: https://www.baostock.com/helpDocsHome
- BaoStock historical K-line API: https://www.baostock.com/mainContent?file=stockKData.md
- BaoStock PyPI project: https://pypi.org/project/baostock/

## Conclusion

**Recommendation: BaoStock is conditionally suitable as a local-prototype daily research input; do not select it as the sole production data source yet.**

The two Shanghai/Shenzhen samples were retrieved without installing additional dependencies. Returned fields cover basic OHLCV, amount, trading status, ST flag, and percentage change. Documentation describes adjustment options, units, and update timing.

However, only one source returned data in the initial test. Independent same-date/same-adjustment comparison was not completed. Long-range continuity, adjustment differences, actual suspension behavior, price-limit rules, service stability, and redistribution terms remain unverified.

## Unverified items and follow-up acceptance

1. Check a longer historical range for duplicate dates, missing sessions, invalid OHLC relationships, nulls, and abnormal volume.
2. For at least one corporate-action interval, query forward-adjusted, backward-adjusted, and unadjusted data and verify adjustment direction and factor conventions.
3. Find an actual suspended-security sample and verify trading status, OHLC, volume, and amount.
4. Compare a second accessible provider for identical security, dates, and adjustment convention; record differences rather than silently overwriting one source.
5. Define date-versioned rules for price limits, T+1, fees, ST status, and listing rules, and validate against historical examples.
6. Review current BaoStock terms and cloud access conditions before choosing a primary market-data adapter.

## Phase acceptance status

- [x] Inspect project environment and existing data dependencies.
- [x] Retrieve real daily samples for Shanghai and Shenzhen securities.
- [x] Review official BaoStock field, adjustment, and update documentation.
- [ ] Complete independent provider comparison.
- [ ] Complete long-range, adjustment-difference, and suspension-sample quality checks.
- [ ] Confirm production source and usage terms.

The initial requirement—verify at least one low-cost candidate can return data and document its limitations—was met. Overall production-source selection remains incomplete.

## Follow-up record — 2026-12-14

A subsequent BaoStock login attempt returned error 10002007 (network receive error); no fresh quote data was retrieved. No adjustment comparison, long-range quality statistics, or suspension-sample test was completed in that attempt.

No same-date/same-convention data was obtained from AkShare or TDX. Independent source comparison remains incomplete.

The official knowledge base was rechecked for volume units (shares), amount units (RMB yuan), suspension status, and adjustment flags. These are documentation findings, not substitutes for empirical suspension and adjustment tests. Commercial use, redistribution rights, and service-level commitments were not confirmed.

## Public webpage cross-check — 2026-12-14

Public web summaries for December 11 showed OHLC values matching the earlier BaoStock sample for both securities. Volume and amount were rounded or unit-converted, and one Ping An Bank result was inconsistent without enough information to establish its date or data convention.

These pages are useful for manual discovery and rough checks, but they are not a validated stable API and do not provide raw responses, full unit metadata, or historical revision policy.

## TDX and connectivity follow-up — 2026-12-14

The local tdx-pro skill's scripts/kline.py was invoked for both samples with daily period and eight bars. Both calls failed with a connection error.

AkShare tests against Eastmoney, Sina, and Tencent endpoints failed due to connection or DNS errors. Xueqiu connectivity checks also reported DNS failure and would require an authenticated session/Cookie; no user session was used. Tushare Pro documentation lists an A-share daily interface, but no token was configured and no request was tested. Its points/frequency requirements and volume/amount units would need to be recorded before integration.

Direct requests to Yahoo Finance and Sina also failed at domain resolution in the tested execution environment. These failures indicate the environment could not resolve or reach the endpoints; they do not establish that the upstream services themselves are unavailable.

## Current status

Phase 1 is **not complete as a production-source selection exercise**. BaoStock remains a conditional local-prototype candidate only. This research is retained for a future historical OHLCV capability and does not block screenshot-only v0.1.
