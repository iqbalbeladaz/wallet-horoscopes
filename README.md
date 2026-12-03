# Wallet Horoscopes for Next Week

[![make.fun](https://make.fun/badge/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969.svg)](https://make.fun/bounty/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969)
[![make.fun Rank](https://make.fun/badge/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969/iqbalbeladaz/wallet-horoscopes/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969)
[![make.fun Reward](https://make.fun/badge/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969/iqbalbeladaz/wallet-horoscopes/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969)

Entry for the make.fun bounty [Wallet Horoscopes for Next Week](https://make.fun/bounty/u-clever-harbor-75-wallet-horoscopes-for-next-week-5757a969) ($2, deadline 5 Dec 2026 19:05 WIB).

## The line

> Next week, your wallet's lucky number is the gas fee you will pay to claim $0.40.

81 characters, 16 words, one line — a classic horoscope device ("lucky number") turned into the most painfully true wallet week there is: claiming dust and paying more in gas than the claim is worth.

## How it works

`main.py` (Python stdlib only, deterministic, no network, no randomness) writes the line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), with asserts guarding the gate: 1–140 characters, at most 20 words, single line, printable, no leading/trailing whitespace, valid UTF-8. It also runs `check_judge_criteria()` first: the line must carry no stock phrase from the judge's brief or the visible field ("Mercury retrograde", "buy the dip", "seed phrase", "Jupiter", "the stars align", "tall, dark"), must name the wallet and frame next week, must have a second-person marker and a forecast marker, and must contain no setup-followed-by-explainer (no colon, no "because"/"in other words") — otherwise the run fails loudly instead of writing a bad entry.

```sh
python3 main.py
```

## Candidates and why the winner wins

Seven candidate lines were drafted and scored against the judge's criteria (horoscope framing first, then laugh-out-loud surprise, painfully-true wallet life, compression, freshness). See the docstring in `main.py` for the full list.

The winner beats the runners-up because its joke is a single sharp turn: "lucky number" promises fortune and delivers a gas fee for a forty-cent claim — a wince-laugh every degen knows, worth repeating to a friend, and fresh (no Mercury retrograde, no "buy the dip", no seed phrase in Notes, no Jupiter pumps). Claiming dust at a loss is the universal wallet week, and the line names that small loss without explaining it.

Runner-up: *"Next week, Jupiter enters your portfolio and immediately asks for the seed phrase."* (82 chars, 13 words) — a strong punchline, but the seed-phrase theme is already taken by two visible entries in this bounty, so it would read derivative in the field.
