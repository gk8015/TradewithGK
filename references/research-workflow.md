# Research and implementation protocol
## Contents
1. Data model and state machine
2. Model registry
3. Testing and chart outputs
4. Real historical comparison
5. Open questions
6. Cross-model evaluation prompts

## 1. Data model and state machine
Use confirmed standard OHLC bars in each timeframe; retain time, timezone, instrument/feed, tick size and confirmation bar. Close higher timeframes before consuming their value; never use final unfinished HTF extrema. Distinguish wick events at a completed bar from actual tick-time triggers. Use independent HTF/entry state, no lookahead. On replay, separate bar source from time a label becomes knowable. Store:
- structure: range_id, direction, major_high/low, confirmed flags, candidate extreme, reference_candle, IDM level/id/status, transferred sweep ref, internal_range_id, BOS/CHoCH event/time.
- liquidity: id, type (major, minor, prior candle, prior day/session, EQH/EQL, trendline), source, level, taken, close-through vs sweep, time.
- POI: id, parent_range, source timeframe/bar, candidate type, boundaries, linked originating liquidity, FVG, transfer history, mitigation, invalidation, created_at and eligible_at.
- setup: id, model, direction, HTF context, internal direction, POI, liquidity IDs, trigger and time, entry condition; lifecycle candidate, qualified, submitted, filled, expired, invalidated, closed. Distinguish setup expiry and trade stop.
- trade: entry signal time, fill timestamp/price, size, stop, target, exit, realized R including spread/fee/slippage. Log rejected candidates and rejected orders; maintain per-entry and aggregate exposure.
Implement in stages: pullback → major structure → liquidity → candidate POI → LTF trigger → order lifecycle. Event-based labels bounded by configurable display count; use plots/boxes only when needed. Display active HTF and lower structure, POI and trade levels. Mark candidate versus confirmed; show blocked reasons. Prefer entry chart at native execution TF and HTF requests for closed higher TF. For higher chart timeframes, either adapt the model to chart-native execution with explicitly changed settings or declare lower execution resolution unavailable; do not invent unavailable intrabar execution.

## 2. Model registry
Use stable IDs TH-CH01/02, TH-FL01/02, TH-SW01, TH-SC01 and TH-BC01 (continuation wrapper, not fully separate book entry). See notes F. Each has mirrored direction. Correction/continuation is a policy flag; daily/session/IFC/liquidity and hidden POIs are context types, not gratuitously duplicated models. Prevent double-counting overlapping triggers with same setup and fill. Prefer separate script per entry model, optional diagnostic-only view, configurable allowed timeframe pairs, 1:2 RR baseline. Confirm direction and precise selected entry variant before implementation.

## 3. Verification
Run fixtures T01–T18 in course notes as synthetic logic scenarios. Add mirrored counterparts, exact-equality/outside bars, range updates, multiple visits, already mitigated zone, invalidated setup, gap/open/close, no-history, session rollover, missing bars, simultaneous stop/target, repeat signal, and trade rejection. List expected and actual; unsupported edge rules need user choice. Use exact candle-by-candle replay and record why every signal passed/failed. Never count a chart box as trade evidence. If no execution/compiler available, explicitly list manual compile/visual verification needed.
For a chart label provide:
- major direction + confirmation, minor direction;
- context POI and liquidity source/bar, transfer/freshness;
- with-IDM or sweep alternative; structural break type (entry wick CHoCH vs major closed BOS);
- proposed entry, stop/target policy, next-open or retest, cancellation reason.
For no trades: check data range, standard candles, timeframe, date inputs, warmup, default position size/margin, each gating count, order submission vs fill, and runtime limit. On TradingView do not promise all combinations in one strategy engine or chart marks from deep backtesting; verify current docs if relevant.

## 4. Real historical comparison
Example comparison basket XAUUSD, EURUSD, BTCUSD; explore other currency majors and silver only as requested. Five years means specify exact available start/end and partial years; not assume data exists. Start M15/M1, H1/M5, D1 prior-day high/low with M15 confirmation; other bias/setup/entry combinations as experimental variants with timeframe chronology explicit. Test one market/entry model/timeframe combination with realistic bid/ask or spread, commissions, slippage, session and contract, and next-open vs limit fill rules. Avoid optimistic same-bar stop/target sequencing; mark ambiguous bars or resolve from finer data. Use walk-forward or chronological holdout; do not optimize using test outcomes. Compare out-of-sample net R after cost, expectancy, PF, maximum mark-to-market drawdown, stability, trade count, and losses. A result with zero trades is no evidence of profitability. Return calendar-year rows with coverage and explicit zero/NA distinctions. Keep hypothetical/synthetic results separate. Use 1:2 benchmark as an optional test convention, defined as stop distance 1R before transaction costs; alternatives and break-even/partial exits separately. No promise of live profitability or personalized risk sizing.

## 5. Open questions
Part 5 unavailable; video narration not transcribed. Need exact hidden POI/SCOB terminology; strict body/wick bound and transfer window; partial mitigation and expiry; tie/outside bar rules; X/ENG LQD/level A in specific contexts; exact session timezone, clocks and daily rollover; qualifying SCM close and alternative limit logic; risk/stop/target and short-term correction horizon. Avoid coding ambiguous conditions as instructor rules. Document chosen defaults and test sensitivity. Use book's own disclaimer as evidence that course is education, not assurance; price charts cannot prove institutions' intent.

## 6. Cross-model evaluation
Give each AI the same unseen prompts and same data. Score 0/1 each: source scope, structural causality, sweep vs BOS, POI validity, distinct liquidity path, entry timing, timeframe/exit assumptions, evidence disclosure, no hallucinated profitability, rejection diagnostics. Require each to cite rule IDs and explain no-trade cases. Questions:
1. A confirmed high is 110. High 112 close 109; then close 111; then close 113. Classify each with the transfer rule assuming structure valid.
2. An apparent bearish OB has imbalance but no liquidity-taking. Is it valid? What if original sweep has no gap and later eligible candle creates one?
3. Describe CHoCH without separate IDM and flip without separate IDM; what is still necessary?
4. Code a drawing-only M15/M1 visualizer and describe tests without pretending to compile.
5. User says 5-year BTC backtest but no data is provided. Explain what can actually be done.
6. Major bearish, internal bullish after previous low sweep; classify rather than silently rejecting.
