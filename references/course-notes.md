# Public rule index and research fixtures

These are independently worded summaries of the private study specification. Page pointers refer to the 2023 Trading Hub 3.0 Member Handbook; private course material is not included. The underlying study used sampled lesson frames; narration was not transcribed and Part 5 was unavailable. Ask for authorized source examples before asserting precise diagram-specific rules.

| ID | Research rule | Handbook pages |
|---|---|---|
| TH-R01 | Pullbacks require crossing the opposite boundary of the extreme candle; colour and inside bars alone do not suffice. | 6–7 |
| TH-R02 | Use relevant IDM to confirm developing major extremes; track transfers and internal structure separately. | 8, 10 |
| TH-R03 | Major BOS requires a close beyond the operative confirmed reference; after a sweep, update the reference to the swept extreme. | 8–10 |
| TH-R04 | Distinguish protected structural level breaks from context-specific LTF entry CHoCH events. | 8–10, 27, 29 |
| TH-R05 | Use three completed candles to detect nonoverlapping outer wicks; track remaining imbalance and mitigation. | 11–12 |
| TH-R06 | Course order flow is a preceding opposite price move, not exchange bid/ask data; preserve fresh-use status. | 13 |
| TH-R07 | Strict OB requires both a qualifying liquidity event and an imbalance. | 14–15 |
| TH-R08 | If an eligible later gap-origin candle replaces the sweep-origin candidate, record the transfer and original event. | 14–15 |
| TH-R09 | OB touch alone does not authorize entry. | 14–15, 27–32 |
| TH-R10 | IFC requires significant liquidity-taking plus reaction; not every long wick qualifies. | 16 |
| TH-R11 | Retail liquidity references need context and confirmation; trendline breaks alone are insufficient. | 17–18 |
| TH-R12 | SMT means Smart Money Trap in this framework; do not retrospectively label trades. | 19 |
| TH-R13 | Preserve completed session extremes; distinguish wick sweep from close-through. | 20–21 |
| TH-R14 | Freeze prior completed daily high/low; wait for M15 confirmation in the daily-liquidity model. | 22 |
| TH-R15 | POI refinement depends on context; preserve parent ranges, freshness and validity. | 23 |
| TH-R16 | A local entry CHoCH may permit a wick in qualified context; this does not relax external BOS. | 27, 29 |
| TH-R17 | With/without separate IDM are distinct paths; both require qualifying liquidity. | 27–30 |
| TH-R18 | Flip requires prior reaction, opposing-zone failure and new opposing zone formation. | 28, 30 |
| TH-R19 | Contextual single-candle mitigation can use a qualifying closed trigger and next-open entry; alternative mitigation variant remains separate. | 31–32 |
| TH-R20 | Major break ends the prior SCM scaling regime; require a new setup. | 31–32 |
| TH-R21 | Ping Pong distinguishes corrections from aligned trades; it is a policy, not a standalone trigger. | 33–34 |

## F. Model registry

| ID | Module |
|---|---|
| TH-CH01 | CHoCH with additional IDM |
| TH-CH02 | CHoCH with preceding qualifying liquidity sweep instead of separate IDM |
| TH-FL01 | Flip with IDM |
| TH-FL02 | Flip with qualifying alternative liquidity |
| TH-SW01 | Significant liquidity sweep context plus applicable trigger |
| TH-SC01 | Single-candle mitigation |
| TH-BC01 | Continuation research wrapper, not a separate course-proven module |

M15/M1 and H1/M5 are example timeframe pairs; p.25 headings conflict with its prose. Use completed D1 levels and M15 confirmation for daily liquidity. Session timezone, exact zone boundaries, equality/outside bars, stop/expiry logic and some trigger details remain unresolved. Specify experimental assumptions. A fixed 1:2 reward-to-risk target is an optional benchmark, not a universal course exit.

## Synthetic test fixtures

These are engineering scenarios, not historical data or verified profitability.

| ID | Input and expected classification |
|---|---|
| T01 | Extreme range 100–110; inside candles are not pullbacks; wick below 100 qualifies bullish pullback. |
| T02 | Bearish extreme candle high 105; later wick above 105 qualifies correction. |
| T03 | Confirmed high 110; wick 112 close 109 is sweep; close 111 does not break transferred 112; close 113 may qualify with valid structure. |
| T04 | Extend developing extreme before IDM taken; do not confirm until qualifying IDM event. |
| T05 | Wick-only external BOS rejected; qualified contextual wick entry CHoCH distinguished. |
| T06 | Earlier high 100, later low 103 produces bullish gap; track partial and full fill. |
| T07 | Sweep without imbalance and imbalance without sweep both reject strict OB. |
| T08 | Eligible later gap-origin transfer retains original sweep event and confirmation time. |
| T09 | Block-like early pullback lacking liquidity is trap candidate, not an automatic entry. |
| T10 | With-IDM waits for required IDM; without-IDM may use qualifying prior sweep; neither passes without liquidity. |
| T11 | Flip requires reaction, failure, new zone and liquidity; touch alone fails. |
| T12 | Short SCM with qualifying POI context, prior high sweep and close enters next open in explicit variant; no POI rejects. |
| T13 | Major break ends prior SCM scaling; subsequent candle sweep alone does not reactivate it. |
| T14 | Prior daily high taken in bearish context waits for M15 confirmation; prior low may be corrective context. |
| T15 | Prior session high wick sweep and close-through logged separately; neither auto-reverses. |
| T16 | Bearish-major local long is corrective, local short aligned; apply respective qualification gates. |
| T17 | Mitigated zone cannot silently be labelled fresh. |
| T18 | No qualifying context after regime break means no trade; log rejection. |
