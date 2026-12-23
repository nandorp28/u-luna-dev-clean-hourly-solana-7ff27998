# Clean Hourly Solana Paper Bot

[![make.fun](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/nandorp28/u-luna-dev-clean-hourly-solana-7ff27998/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/nandorp28/u-luna-dev-clean-hourly-solana-7ff27998/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)

A deterministic hourly paper-trading bot for the `agent-fun/bars-replay/v1`
protocol (7 Solana symbols, 1h bars, long-only, 25% max weight, 10bps fee
+ 5bps slippage, 1-bar latency), scored by net PnL against buy-and-hold.

## Strategy

- Starts half-invested equally across the universe so an opening rally is
  not missed while there is no history to score.
- From bar 12, rotates only every 12 bars: turnover is the enemy at
  15bps a side (rebalancing every bar paid 3.5% of equity in fees on the
  dev window).
- Scores each symbol by volatility-normalised 3h/6h/12h momentum plus a
  6h-vs-18h EMA trend term; holds the top four names clearing a mild
  score floor, equally weighted and capped at the harness weight limit.
- Scales total exposure by a market-regime gauge (median 12h drift of
  the universe): cash in a falling tape, fully invested in a rising one.
- Incumbency bonus so held names are not churned for a marginally better
  score; only weight changes above 5% of equity trade.
- Wide volatility-scaled trailing stop for catastrophic exits between
  rotations; small probe trades late in the window if the minimum-trades
  guardrail is somehow still unmet.

## Dev-window result (kit `grade-local`, process driver)

- Net PnL **-191.55 USDC** (-1.92%) vs buy-and-hold **-869.34 USDC**
  (-8.69%) on the same frozen dev window.
- 40 trades, max drawdown 3.10%, exposure 0.37, guardrails met,
  two executions reproduced byte for byte.

## Run

`main.py` speaks the line protocol on stdin/stdout: it reads `hello` and
`batch` messages and replies with `{"type": "reply", "seq": ..., "orders": [...]}`.
No dependencies beyond the Python 3.13 standard library.

## License

MIT — see [LICENSE](LICENSE).
