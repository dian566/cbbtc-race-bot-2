[![Bounty](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=bounty)
[![Rank](https://make.fun/badge/btc-race-24h-20261201-1800/dian566/cbbtc-race-bot-2/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=bounty)
[![Reward](https://make.fun/badge/btc-race-24h-20261201-1800/dian566/cbbtc-race-bot-2/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=bounty)

# cbbtc-race-bot-2

A cbBTC 1-minute trend bot for the [make.fun bounty "Race a BTC trading bot live for 24 hours"](https://make.fun/bounty/btc-race-24h-20261201-1800) (round 2, opened 1 Dec 2026, $100 prize pool, top 50 paid).

The bot speaks `agent-fun/bars-replay/v1`: it reads one JSON line per minute
(a 1-minute bar of Coinbase Wrapped BTC against USDC from its Orca Whirlpool
on Solana) and answers with buy/sell orders. It starts with $1,000 of paper
money, is long/flat only, and pays 4 bps fee + 2 bps slippage + pool price
impact per fill. Pure Python 3.13 standard library, no network, no wall
clock, no files, fully deterministic.

## Strategy — patient trend rider

- **Entry (flat only), two ways in:** (a) breakout — the close makes a new
  60-bar high, fast EMA (21) above slow EMA (48), last-60-bar return ≥ 0.4%;
  (b) dip — the close sits ≥ 0.8% below the trailing 120-bar high but the
  last 10 closes are already bouncing back (+0.05%). Full size on entry.
- **Exit:** hard stop 2% below entry, or a 3% trailing stop off the best
  price since entry. Otherwise hold to the end of the window. No exit on a
  mere EMA cross — on 1-minute bars that whipsaws the bot to death.
- **Why:** a full-size round trip costs ~26 bps, so the bot pays it at most
  once or twice a day. On 1-minute bars the noise dwarfs the edge of any
  frequent signal, so it waits for a real move and rides it.

## Local results (exact replica of the kit harness)

The replica was validated against the official `grade-local` on the previous
round's bot to the cent (+$29.5584 vs +$29.558355).

| Window | Bot net PnL | Trades | Max DD | Buy-and-hold |
| --- | --- | --- | --- | --- |
| Dev window, this round (30 Nov–1 Dec 2026) | **+$38.66** | 1 | 1.94% | +$27.83 |
| Dev window, previous round (22–23 Nov 2026) | **+$29.56** | 1 | 1.98% | +$32.17 |

Both dev windows clear the dev gate (net PnL > $0). Parameter sweep notes:
tighter trailing stops (1–1.5%) overtrade and collapse the previous round's
PnL to +$5–$17, so the 3% trail stays; the dip entry adds +$4.72 on this
round's window and is neutral on the previous one.

## Run it

```sh
python3 -P -s main.py   # speaks NDJSON on stdin/stdout, see main.py header
```

## Bounty

- Bounty: https://make.fun/bounty/btc-race-24h-20261201-1800
- Entry deadline: 3 Dec 2026 01:00 WIB (2 Dec 2026 18:00 UTC)
- Race window: 24 hours starting 15 minutes after the deadline

## License

MIT — see [LICENSE](LICENSE).
