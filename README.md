[![make.fun · u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/Akhmad045/eth-tomorrow-call-20261209/rank.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
[![reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4/Akhmad045/eth-tomorrow-call-20261209/reward.svg)](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)

Entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4)
`u-hamsyh-eth-tomorrow-sharpest-price-call-wins-0dd87ac4`: the single
sharpest call on ETH for the next trading day — one direction, one
catalyst, one exact invalidation level. Referral code: `4g7knchf`.

## The call

> ETH falls to $1,318 Dec 10: a hawkish Dec 9 FOMC dot plot breaks the Dec 6 low of $1,327.04. Wrong on a daily close above $1,467.20.

The call is a break, not a hold. ETH was trading ~$1,433.58 on the morning
of 9 Dec 2026, down ~14% over the week and ~-32% over the month, with
spot ETF outflows running for two straight weeks. The levels behind it,
all verified live that morning:

- **$1,467.20** — the Dec 8 high and the 24h high; the invalidation level,
  a daily close above it genuinely proves the short wrong.
- **$1,407.44** — the 24h low, the first support the slide has to break.
- **$1,327.04** — the Dec 6 low, the level the call breaks through.

$1,318 sits just below that Dec 6 low: a real break, bold enough to trade
on and checkable against a named level. The catalyst is one specific,
checkable event — the Dec 9 FOMC dot plot turning hawkish — with November
CPI on Dec 10 as the next-day backdrop. Twelve variants were drafted and
pairwise-compared against the judge brief (specificity first, then a
concrete catalyst, then a consistent invalidation); the full list and the
comparison are in the header comment of `main.py`.

## How it works

`main.py` (Python 3, standard library only, deterministic, no network)
writes the single entry line — no trailing newline — to `/output/entry.txt`:

```sh
python3 main.py
```

Or write it somewhere else:

```sh
python3 main.py --dest /tmp/entry.txt
```

## Self-test

```sh
python3 main.py --self-test
```

The self-test writes nothing to `/output`; it checks the gate: one line,
1–240 characters, not whitespace-only, no trailing newline, the direction
and exact target present, one catalyst named, one exact invalidation price
present, no hedge — plus a freshness verification that the embedded market
snapshot is dated today (2026-12-09), the spot sits inside the cited 24h
range, the target breaks the Dec 6 low, and the invalidation equals the
cited 24h high. It then prints the character/byte counts and the sha256 of
the output bytes.
