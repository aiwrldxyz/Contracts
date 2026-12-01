# Fees on Robinhood Chain

Every buy and sell of an AIWRLD coin on Robinhood Chain pays the coin's tax, in ETH. The Hook charges it on the ETH side of the swap, the same way whichever route the trade comes from. The tier is picked at launch and is locked.

![Where the tax goes](../../assets/fee-split.svg)

## The split

The contract splits each fee: 70% of the tier to the coin, and the rest to AIWRLD. The split is a constant in the code.

| Tier | Coin (70%) | AIWRLD (30%) |
| --- | --- | --- |
| 1.25% | 0.875% | 0.375% |
| 2.25% | 1.575% | 0.675% |
| 3.25% | 2.275% | 0.975% |
| 4.25% | 2.975% | 1.275% |
| 5.75% | 4.025% | 1.725% |

The coin's part goes where its [launch type](launch-types.md) says. The same tier applies before and after graduation.

## Anti-sniper fee

For 15 seconds after launch the rate starts at 90% and falls in a straight line, one step per second, to the tier:

```
rate = 90% - (90% - tier) x seconds since launch / 15
```

The coin still gets 70% of its tier on these trades. Everything above the tier goes to AIWRLD, so a launcher gains nothing by sniping their own coin. The launcher's first buy, made inside the launch, pays the tier.

On Robinhood Chain the sequencer sets the block timestamps that the steps use.

![The anti-sniper fee](../../assets/anti-sniper.svg)

## Costs outside the tax

| Cost | Amount |
| --- | --- |
| Launch fee | 0. Capped in the contract at 0.1 ETH |
| Gas | Paid in ETH |
| DEX protocol fee | 0 today. Uniswap's owner can switch one on, up to 0.1% per direction. It's a cut of the pool, separate from the tax |
| AIWRLD trading fee | None on top of the coin's tax |

Robinhood Chain is a rollup, so gas includes a charge for L1 data.

Next: [Launch types](launch-types.md)
