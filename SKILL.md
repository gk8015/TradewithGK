---
name: tradewithgk
description: Apply a user-provided Trading Hub 3.0 course and handbook to mechanical SMC structure mapping, IDM, BOS, CHoCH, POI, OB, FVG, IFC, flip and sweep entries, chart review, Pine Script and MT5 research, replay validation and backtest audits. Use when asked about these course-specific rules, a Trading Hub setup, visualizer, or trading-model test; do not silently blend generic SMC or ICT methods.
---

# TradewithGK

Use the course-derived rules as a research specification, not a promise of profits or an investment recommendation. Read [course-notes.md](references/course-notes.md) for a public-safe rule index TH-R01–TH-R21, proposed fixtures T01–T18, source pointers and unresolved details; ask users for authorized private course material when detailed example verification is needed. Read [research-workflow.md](references/research-workflow.md) for implementation and testing tasks.

## Source and evidence rules

- Prefer the 2023 handbook (PDF pp. 6–35) and the supplied video examples. Treat older video-only uncertainties as superseded only when the book explicitly resolves them. Video frames were sampled, narration not transcribed; Part 5 is missing. Do not pretend to have watched/heard or tested unavailable material.
- Classify statements as source rule, diagram-based interpretation, user-selected assumption, or experiment. Give page/lesson citations from the notes. Do not expand unverified labels (SCOB likely single-candle order block, not explicitly expanded); do not equate course order flow with volume delta or SMT with cross-market divergence.
- No internet trading methods, generic SMC filters, or old 112-model library unless requested separately. Look up platform documentation as needed, separate from trading evidence.
- Do not claim "high probability" as measured, institutional intent, actual fills, win rate, best combination, or guaranteed revenue without data. Never fabricate price histories or results.
- If an ambiguity changes program decisions, state it and expose a named parameter or request clarification; don't silently invent the course rule.

## Core rules to keep invariant

1. A valid pullback takes the opposite boundary of the relevant extreme candle; inside ranges and colour changes alone do not qualify. Wick is sufficient for pullback. Use a developing extreme and reference candle, not arbitrary fixed pivot length.
2. Confirm major swings through the relevant first valid pullback/IDM being taken; track its transfer when a new extreme develops. Distinguish external and internal states.
3. Normal BOS requires a close through confirmed major structural reference; wick-only is a sweep. After a wick through the old level, shown examples require a subsequent close beyond the transferred swept extreme. A local entry CHoCH can use a wick in the explicit LTF/POI context (pp. 27, 29), not external BOS.
4. Strict OB requires liquidity-taking AND a proper imbalance. If the sweep-origin candle lacks an imbalance the diagram may transfer to the later gap-origin candle; preserve provenance. Do not conflate an ordinary OB with a single-candle POI entry or a trap.
5. Preserve original and refined POI zones, fresh/partial/fully mitigated and invalidation states. Do not retrospectively select a zone. Course price-based order flow is the preceding opposite move, with one fresh use in the illustrated model, not exchange flow data.
6. IFC refers to significant swing or session liquidity-taking with reaction; colour alone is irrelevant. Context matters; not every wick is IFC. SMT means smart money trap.
7. Entry CHoCH and flip both have with-IDM and without-separate-IDM variants. The latter still require a qualifying prior liquidity sweep. A flip needs reaction, failure of opposing zone, new zone, then qualified liquidity/entry path.
8. Single-candle mitigation follows LTF POI context; prior candle high/low taken, qualifying close, then next candle open in explicit examples. Apply the mirrored rules; another variant uses single-candle block mitigation. End prior scaling regime after a major structural break until a new setup.
9. Track major and minor direction separately. Ping Pong permits a qualified correction against external structure, usually a shorter objective; it is a policy, not a universal reversal trigger.
10. Prior-day liquidity: freeze prior completed D1 high/low; M15 CHoCH confirmation. Source examples M15/M1 and H1/M5; the p.25 chart headings conflict with the prose, so flag that. Session times/timezone are unresolved; no automatic reversal on sweep.
11. Use 1:2 RR as an optional controlled baseline, not the book's universal exit. Separate actual course-like structural management and alternative RR tests. Costs, slippage, exact stop/invalidation, instrument-specific conventions and total risk remain explicit assumptions.

## Workflow

- Chart question: identify symbol/feed and timeframe, map major and internal confirmed vs provisional structure; annotate liquidity references, POI provenance and event chronology. Use visible evidence only; no unobserved price series. Give possible valid/invalid/pending paths with reasons.
- Code request: first build a lightweight drawing-only structure diagnostic; require synthetic positive/negative fixtures before strategy code. If code is requested immediately, run available checks and state unverified rules. Preserve supplied source where asked, avoid repaint/lookahead, no false guarantee of Pine/MT5 compilation. Use smaller standalone scripts and bounded historical state rather than 112 simulated strategies.
- Entry question: name unique trigger and setup, long/short, timeframe pair, external and internal direction, liquidity event, POI and confirmation, entry timing, stop/target assumptions, invalidation, rejection reason.
- Backtest: first audit data/date coverage, feed, resolution and costs; never label synthetic exercises backtests. Use chronological splits and compare models with predeclared fees/entry/exit. Output annual coverage, counts, wins/losses, net R, PF, expectancy, equity drawdown, overlapping exposure and costs; no ranking without adequate real data.
- Bot audit: reconcile chart candidates → setup → confirmation → submitted → filled → expired/rejected → exit. Compare accepted and missed cases bar-by-bar. Report precise blocker reasons, not only filter settings.
- When teaching, use original simplified diagrams, mirrored examples, captions and counterexamples rather than copying course artwork. Report evidence level and remaining open requirements.
