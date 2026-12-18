# Audit of Trading Desk V1
18 December 2026 WIB • Research only • V1 unchanged

Read all 276 lines of [the original](../../RE_TRADING_DESK_MASTER_PROMPT_V1.md). It was found locally under the name AI_TRADING_DESK_MASTER_PROMPT_V1.md, not RE_…, and uploaded with the requested repository filename. Its 32,165 bytes are unchanged: SHA-256 b90f9561295bf5feab91453a709e6a14b231131903eff37a7b98736fde67072a and Git blob 4b0d9d65a18e5d6128352f5b900cccf0000c7df7 match the original. The repo was empty before this upload. This audit does not authorize or embody V2.

## Keep what is already sound
The three deterministic boundaries, no model in the order path, immutable reproducibility, one-shot chronological 70:30 evaluation, protected stops, single-use risk authorization, independent reproduction, fail-closed live disablement and genuine forward-paper observation are existing requirements, not missing proposals. Preserve the 30 actual calendar-day paper minimum after qualified paper entry; a replay cannot replace it. “No qualified strategy” is an acceptable outcome.

| Priority | V1 section | Recommendation, not applied |
|---|---|---|
| P0 | First exchange, §§3–5 | Require exact venue, native pair, mode, data date range and gap policy; explicitly approve retention/usage rights. Manifest tracks source, retrieval time, units, version, SHA-256 and gap counts. Public endpoint is not permission to redistribute or permanently archive. |
| P0 | §§5–6 | Prohibit the demo 10 bp/side fixture for qualification. Document IDR rounding, exact side-specific fees, seller tax, bourse, fee denomination, mark-to-market and venue fee-schedule vintage. Add a worked, reconciled buy/partial-fill/sell golden ledger. Quote pages disagree; do not assume one is binding. |
| P0 | §§5–7 | Define separate bar-only exploratory vs quote/event executable evidence. Missing historical spread/depth is not “zero”; missing, stale or crossed quotes block or leave exposure unresolved, never invent a fill. IDR cash/passive benchmarks include comparable costs. |
| P0 | §§6,8 | Add operator-owned absolute drawdown and capital/exposure ceilings separate from the current 1.5× rule, hard monthly/per-run budgets and spending aborts. Approvals bind hashes, mode and policy revision, expire, revoke and never enable a live adapter. |
| P1 | §§2,5 | WAITING_FOR_NEW_DATA is used but absent from defined states. Separate strategy lifecycle, engine health/halt and execution order states. Specify authorization and deterministic reason codes per transition. |
| P1 | §5 | Four years × 30% is ~14.4 months. A monthly long/flat rule cannot deliver 100 final-test round trips in that window. Keep V1’s 100, HAC t >3 and DSR >.95; mark sparse evidence INCONCLUSIVE, not “trade more.” A separately approved study could preregister a different standard or wait for new unseen data. |
| P1 | §§3–5 | Time-fence human/AI research as well as code; record publicly known future events, cutoff and holdout access. Label seen regimes retrospective. Maintain every candidate and rejection; missing trial dispersion means DSR undefined, not invented. |
| P1 | §§4,6 | The proposed long/cash comparison without an approved protective stop is exploratory only. Any eligible card must specify stop, gap behavior, position caps and sized/rounded quantities. |
| P1 | §§5,7 | Independence means a separate implementation/reviewer from raw events to cash. Six same-model opinions and two executions of the same code are not independent replication. Require first mismatch and numeric tolerances. |
| P2 | §§1,3,5,7,8 | Start one venue/local replay. Defer always-on VPS, nightly/Sunday LLM scans, multi-market feeds, Pine and Rust parity until justified. Deferred V1 gates remain visibly unfulfilled, not waived. Funding, liquidations and issuer calls can be NOT APPLICABLE for spot. |

**Outstanding owner inputs before a separately authorized build:** dataset/retention rights, virtual balance and accounting currency, signed-off absolute loss and exposure ceilings, one preregistered hypothesis and budget. No real credentials. Use [Bailey & López de Prado](https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf), [TradingView’s broker-emulator assumptions](https://www.tradingview.com/pine-script-docs/concepts/strategies/) and [Alpaca’s paper limitations](https://docs.alpaca.markets/us/docs/paper-trading) to write limitations/tests, not as evidence of local fills.

Six actual specialist sessions were requested and returned findings using GPT-6.2 Astra with Ultra. The lead session’s model/effort was not independently configurable or verifiable here; the lead is not counted as a seventh matching-model session.
