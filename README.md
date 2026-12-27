# Solana 1H Bar Paper Sprint (Dec 27) — Regime Hybrid Bot

[![make.fun](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Fawulana/u-bryanphan-solana-1h-bar-paper-4f6b32c7-entry/rank.svg)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Fawulana/u-bryanphan-solana-1h-bar-paper-4f6b32c7-entry/reward.svg)](https://make.fun/c/u-bryanphan-solana-1h-bar-paper-4f6b32c7)

A deterministic, offline, standard-library-only Python bot for the
`agent-fun/bars-replay/v1` hourly-bar protocol (`main.py`, single file).

## Strategy

Offline backtests on the kit dev window showed momentum rotation alone
loses to buy-and-hold in a falling/choppy window, while pure dip-buying
sits in cash and loses to buy-and-hold in a rising window. This bot
switches between the two by regime:

- **Opening core:** on the first tradable batch, buy an equal-weight core
  worth 28% of cash across the universe, so it participates immediately
  instead of waiting for history to build.
- **Regime check every 12 bars:** the equal-weight basket index versus
  its EMA(32) decides up vs down.
- **Up regime:** hold the top 4 symbols by trailing 12-bar return (held
  names get a 1% score bonus to reduce churn) at 25% of equity each.
  Rotations sell first and buy on the next batch, since sell proceeds do
  not fund same-reply buys.
- **Down regime:** exit core/trend holdings and mean-revert: buy a symbol
  (max 4 concurrent, 25% of equity each) when its close is at least 3%
  below its EMA(24); exit on recovery to the EMA, +3% take-profit, −4%
  stop, or after 24 bars. Otherwise hold cash.
- **Robustness:** fill reconciliation rolls back bookkeeping for rejected
  orders; a bar-48 check places small top-up buys if fewer than 8 trades
  have filled (the contest minimum); every order carries a
  `max_slippage_bps` bound (500 buys / 800 sells) and respects the 25%
  weight cap and available cash.

## Dev-window check (own simulator, next-open fills, fees/slippage/impact)

- Dev window (136 bars): about **+$122** on $10,000 vs buy-and-hold about
  **−$869**; 43 trades, max drawdown about 3.9%.
- Rolling 72h sub-windows: median excess over buy-and-hold about +$317.
- Sign-mirrored dev window (up-regime stress): about **+$598** vs
  buy-and-hold about +$872, keeping most of the upside while the
  down-regime rules protect the falling case.
