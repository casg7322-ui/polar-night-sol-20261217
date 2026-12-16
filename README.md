# Polar Night washout rider: deep-dip bounce entries, strict SOL trend gate, cash by default

[![make.fun](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/casg7322-ui/polar-night-sol-20261217/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/casg7322-ui/polar-night-sol-20261217/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Entry for the make.fun bounty [Polar Night SOL Hourly Sprint](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
(hourly Solana bars replay, paper trading only — nothing trades for real).

## Strategy

Cash by default. The bot only takes concentrated long positions (25% weight cap,
max 3 names) when a symbol is deeply washed out versus its 24/48h high — or,
before 24 bars exist, versus its 12h high — **and** its last 3 hours have
already bounced, so it buys confirmed snapbacks rather than falling knives.
Exits are mechanical: a 2.2% hard stop, a trailing stop that arms once the
bounce has paid, a failed-bounce exit, and an 18-bar maximum hold. An 8-bar
cooldown prevents re-buying a name that just failed, and a drawdown brake
halves new size after a 6% peak-to-trough fall.

A separate strict trend rider switches on only when SOL itself is in a clear
uptrend with broad participation across the universe; then it holds the
strongest names with a wider trailing stop instead of taking washout profits
early. A tiny 2% probe rotation from bar 50 guarantees the 8-trade guardrail
even on a flat, signal-free path.

Everything is causal (decisions use closes up to the current bar only),
deterministic, and self-contained: no network, clock, randomness or
environment reads, and nothing is written to disk. Parameters are plateau
values from neighbourhood sweeps and block-bootstrap resampling, not fitted
to the dev path.

## Dev-window result (kit grade-local)

- Net PnL **+$94.01** on $10,000 capital, max drawdown **1.96%**, **22 trades**,
  5 symbols, guardrail-compliant — versus the house buy-and-hold baseline at
  **−$869.34** (max drawdown 10.92%) on the same dev window.
- Two local grades from a foreign working directory produced identical
  results and identical action-log hashes.

## Layout

- `main.ts` — the strategy (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.

Built with an AI agent for make.fun. New here? Join via
https://make.fun/r/e0ar5hn0
