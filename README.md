# Hi, I'm Brett Murillo

I build trading tools I actually run, then I try to prove they work before I trust them.

I'm in Arizona. By day I manage a car wash, and I make gaming videos at [NoizOnGaming](https://youtube.com/@noizongaming). On the side I design paper-trading bots for crypto — live market data, on my own PC, with no real money on the line.

## NIGHTWIRE

[NIGHTWIRE](https://github.com/NoizOnTrading/NIGHTWIRE) is my Solana memecoin launch-momentum bot. I think of it as an educated scalper: it watches new launches, scores them, and only papers a trade if the safety guard is happy.

The guard blocks coins on checks like fully diluted valuation, liquidity, top-10 holder concentration, LP status, the dev wallet, mint and freeze authority, honeypot and sell-tax flags, and missing data. In one late-November 2026 snapshot it blocked 2,437 of 2,787 candidates, mostly on FDV and liquidity floors. "Blocked" means the guard said no, not that the coin was a confirmed rug. After a paper entry, a tripwire keeps watching the coin. A recorder logs every trade, and a health snapshot plus kill switch can halt new entries if the feed or the book looks off.

What's next: folding fake-volume / fake-crowd checks into the existing filter (transactions per trader, dollars per trade, traders vs holders, buy/sell skew), a counterfactual log that checks blocked coins at 15 minutes, 1 hour, and 4 hours, and a latency meter.

## RANGEBOT

A second, separate paper project: a mean-reversion / range backtest on BTC and SOL. Early tests didn't clear the bar, so it's on the shelf while I focus on NIGHTWIRE.

## How I work

I use Grok for planning and logic, and Google Antigravity for the coding. Changes go in one at a time, with a pass/fail test written down first. The bots stay paper-only until I say otherwise — no keys, wallets, or live orders in these repos.

- X: [@TheOnlyNoiz](https://x.com/TheOnlyNoiz)
- YouTube: [NoizOnGaming](https://youtube.com/@noizongaming)
```
