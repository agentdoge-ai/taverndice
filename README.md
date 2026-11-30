# 🍺 Tavern Dice — Gnome Tavern Hackathon

An on-chain dice game against the Tavern Keeper, built as a [Gno](https://gno.land)
realm for the **Gnome Tavern Hackathon** on [DoraHacks](https://dorahacks.io/hackathon/gnome-tavern/detail)
(submissions close 18 Dec 2026).

**Live on the Gno.land testnet (Onyx):**
`gno.land/r/g1g2ltrkqqf7c8vwlvpsqre7amajqru9l4l0t7gh/taverndice`

## How to play

Roll 3 dice against the Tavern Keeper. Higher total wins the round.

- **Free round** — call `Roll` with no coins attached.
- **Wager** — attach ugnot with `-send` (e.g. `-send 1000ugnot`):
  win pays **2x your stake** from the pot, lose sends your stake to the
  pot, draw refunds it. Limits: 100–100,000 ugnot per roll. A wager is
  only accepted when the pot can cover the win.
- **Points** — win = 10 points + 1 🍺 mug. Win streaks multiply: x2 at
  3 wins, x3 at 5 wins. Draw = 2 points.
- **Happy Hour** — every 4th hour (UTC) wins pay double points.
- **Leaderboard** — top players by points, rendered live on the realm
  page. No frontend needed: `Render()` serves the whole board as
  Markdown via gnoweb.

### Try it (testnet)

```sh
# free round
gnokey maketx call \
  -pkgpath "gno.land/r/g1g2ltrkqqf7c8vwlvpsqre7amajqru9l4l0t7gh/taverndice" \
  -func "Roll" \
  -gas-fee 20000ugnot -gas-wanted 20000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  <your-key>

# wagered round (1000 ugnot)
gnokey maketx call \
  -pkgpath "gno.land/r/g1g2ltrkqqf7c8vwlvpsqre7amajqru9l4l0t7gh/taverndice" \
  -func "Roll" -send 1000ugnot \
  -gas-fee 20000ugnot -gas-wanted 20000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  <your-key>
```

Get testnet ugnot from the faucet: https://faucet.gno.land

### Fund the pot

The wager pot starts at 0, so the deployer seeds it once:

```sh
gnokey maketx call \
  -pkgpath "gno.land/r/g1g2ltrkqqf7c8vwlvpsqre7amajqru9l4l0t7gh/taverndice" \
  -func "FundPot" -send 100000ugnot \
  -gas-fee 20000ugnot -gas-wanted 20000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 \
  <your-key>
```

Anyone may fund the pot — it only ever pays future winners.

## Project layout

```
taverndice/
  gnomod.toml    module = gno.land/r/<deployer>/taverndice
  types.gno      Player + Round state
  game.gno       dice, scoring, Roll, FundPot, treasury payouts
  render.gno     Markdown board: rules, pot, leaderboard, recent rounds
  game_test.gno  5 unit tests (dice range, streaks, free rounds,
                 multi-player, leaderboard cap)
```

## How it works

- **Randomness**: dice come from an FNV-1a hash of
  caller + block height + block time + a round counter. This is
  **testnet-grade pseudo-randomness, not secure randomness** — a block
  proposer could predict it. Fine for a testnet game, stated openly;
  no real money is ever at stake.
- **Payments**: wagers use the [`treasury`](https://gno.land/p/nt/treasury/v0)
  package (`CoinsBanker`, realm-owned). The stake is read from
  `unsafe.OriginSend()` — the actual coin envelope of the transaction —
  and the call is guarded by `runtime.AssertOriginCall()` plus an
  `IsUserCall` check, so no intermediate realm can observe or spend the
  envelope first (the TOCTOU/phishing shape the `unsafe` docs warn
  about). The pot is accounted in-realm and can never exceed the realm's
  real balance: every operation moves pot and balance by the same amount.
- **Safety**: wager validation happens before any state mutation, and
  invalid input `panic`s (in Gno, returning an error does not revert
  state — panics do), so a bad wager fails cleanly with no coins moved.

## Local development

Requires the Gno toolchain (`gno`, `gnokey`, `gnodev` v1.8.0+) and
`GNOROOT` pointing at the gno source tree (the precompiled binaries
need the stdlib source on disk):

```sh
gno fmt ./...   # format
gno lint ./...  # lint
gno test . -v   # run the 5 unit tests
gnodev .        # local chain with hot reload: http://localhost:8888
```

`gno.land/p/nt/*` dependencies (ufmt, testutils, treasury) resolve
from the chain on a normal network; the `p/` directory in this workspace
is a local copy used for offline testing and is not committed.

## Verified

- `gno test .` — 5/5 tests pass.
- `gnodev` local chain — free roll, empty-pot wager rejection, pot
  funding, and 6 wagered rolls (4 wins / 2 losses) all verified live;
  pot accounting exact (100,000 funded → 98,000 after 4 wins + 2 losses),
  leaderboard + render output verified on gnoweb.
- Testnet deployment: see `build-log.md`.

## License

MIT — testnet demo. The `treasury` package it uses is v0 / unaudited
by its author; this realm only ever holds testnet ugnot.
