# StockTipsArena Call Outcomes Study

> **Data notice:** Data extraction errors are possible. Calls were extracted automatically, and the full dataset has not been hand-verified. Companies, analysts, prices, dates, call types or horizons may be wrong.
>
> **What this covers:** These figures describe only calls recorded by StockTipsArena that met this study's rules. They do not measure all analysts or sources, or predict future results.

Correction, 30 November 2026: the 1 November 2026 version of this study contained errors and is withdrawn. Please do not cite it. Some intraday figures in its text differed from the study's data, and we found no source for them. It described its calls as public, but the query behind it did not check that each analyst was verified and visible on the site. Its method could make results look better than they were, and its comparison with the Nifty was not like for like. We rebuilt the study from a saved dataset with a new date, a new set of calls and a new method, so its results cannot be compared with the earlier version.

## Outcomes by holding period and call type

Snapshot: 30 November 2026, 19:55 IST. The study holds 31,410 calls from 191 advisor records on 1,269 stocks. These include 7,075 active calls and 23,751 scored calls. 20,073 of the scored calls had reached the end of their window. Some closed calls have no scoring result, so active and scored calls do not add up to the total.

**Rows differ in dates, sources and stop-loss use. Do not compare them or treat the differences as effects of holding period.**

| Group | All calls | Active | All scored | Matured, scored | Matured calls issued (IST) | Matured, scored, no stop-loss | Target hit | Stop-loss hit | Neither | Target-hit rate | Mean return | Median return |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Long-Term BUY | 12,827 | 5,818 | 6,952 | 4,907 | 2024-01-01 to 2025-11-30 | 4,907 | 2,640 | 0 | 2,267 | 53.80% | 3.23% | 10.83% |
| Short-Term BUY | 3,134 | 442 | 2,648 | 1,736 | 2026-03-24 to 2026-08-31 | 591 | 616 | 740 | 380 | 35.48% | -0.29% | -2.33% |
| Swing BUY | 10,377 | 490 | 9,582 | 9,151 | 2026-03-23 to 2026-11-16 | 1,198 | 2,685 | 4,445 | 2,021 | 29.34% | -0.14% | -1.40% |
| BTST BUY | 514 | 4 | 504 | 504 | 2026-04-01 to 2026-11-27 | 14 | 84 | 166 | 254 | 16.67% | -0.15% | -0.45% |
| Intraday BUY | 2,643 | 0 | 2,518 | 2,518 | 2026-03-30 to 2026-11-30 | 155 | 390 | 612 | 1,516 | 15.49% | -0.13% | -0.21% |
| Long-Term SELL | 1,016 | 292 | 721 | 479 | 2024-01-12 to 2025-11-27 | 479 | 366 | 0 | 113 | 76.41% | Not published | Not published |
| Short-Term SELL | 99 | 15 | 83 | 51 | 2026-03-27 to 2026-08-27 | 34 | Not published | Not published | Not published | Not published | Not published | Not published |
| Swing SELL | 557 | 14 | 515 | 499 | 2026-03-23 to 2026-11-16 | 135 | 153 | 213 | 133 | 30.66% | Not published | Not published |
| BTST SELL | 38 | 0 | 38 | 38 | 2026-05-29 to 2026-11-18 | 2 | Not published | Not published | Not published | Not published | Not published | Not published |
| Intraday SELL | 205 | 0 | 190 | 190 | 2026-03-27 to 2026-11-27 | 28 | 34 | 45 | 111 | 17.89% | Not published | Not published |

- Rates and returns use only scored calls whose full window had ended by 30 Nov 2026, 19:55 IST. Total, active and all-scored counts also include other calls. The table shows how many matured scored calls had no stop-loss.
- Includes calls from analysts marked verified and visible on the site at the snapshot, not necessarily when issued. About 25% of all calls, including every matured Long-Term call, were added more than 30 days after issue. The horizon is marked as inferred for at least 81% of all calls in the study. Average returns are per call, before trading costs and taxes, not portfolio returns.
- All matured Long-Term BUY calls were backfilled from Trendlyne, came from 24 firms and had no stop-loss. They do not represent other sources.
- All matured Long-Term SELL calls were backfilled from Trendlyne, came from 15 firms and had no stop-loss. They do not represent other sources.
- Values are rounded separately, so columns may not subtract exactly.

## Comparison with the NIFTY 50

Covers only calls with a benchmark: NIFTY 50 from the first available close on or after the issue date to the last available close by the outcome date. This is not matched to entry time. Mean and median must be shown together. These figures do not establish that calls beat the index.

| Group | Calls with a benchmark | Share of matured, scored calls | Mean return of those calls | Mean NIFTY 50 return | Mean difference (points) | Median difference (points) |
|---|---:|---:|---:|---:|---:|---:|
| Long-Term BUY | 4,895 | 99.76% | 3.23% | 2.40% | 0.83 | 6.89 |
| Short-Term BUY | 1,669 | 96.14% | -0.27% | -0.48% | 0.21 | -1.17 |

## Using this data

- If you cite a figure, please link to the study page and include the data notice, what the study covers, the snapshot time, the number of matured, scored calls, how many had no stop-loss, their issue dates and all notes under the table. Give a mean only with its median. For NIFTY 50 comparisons, also include every value in that row and the note above that table. Please don't compare rows or work out new rates from the counts. The study page is [https://stocktipsarena.com/press](https://stocktipsarena.com/press).
- `data/call_outcomes_2026-11-30.csv` has one line per group, with the full caveat text. `data/call_outcomes_2026-11-30.json` has the full results and every caveat.
- The 1 November data files, including the sector and stock files, are withdrawn. Their figures are no longer in the current files, but older commits still contain them. Please do not use them. The rebuild does not cover sectors or individual stocks.
- StockTipsArena collects published stock calls on NSE-listed companies and tracks what happens to them. It is not an investment adviser.
- License: CC BY 4.0.
