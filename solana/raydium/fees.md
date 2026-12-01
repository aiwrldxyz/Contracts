# Raydium LaunchLab fees

Every trade on the curve pays the coin's tier, in the pair token. Raydium's program charges it, so it's the same wherever the coin trades.

## On the curve

Raydium caps a coin's creator fee at **0.5%** on the curve, so the usual 70 / 30 split can't apply here. The coin gets 0.5% of each trade on every tier. Raydium takes its 0.25% protocol fee, and AIWRLD's platform gets the rest of the tier.

| Tier | Raydium | AIWRLD | Coin | Coin's share after Raydium |
| --- | --- | --- | --- | --- |
| 1.25% | 0.25% | 0.50% | 0.50% | 50% |
| 2.25% | 0.25% | 1.50% | 0.50% | 25% |
| 3.25% | 0.25% | 2.50% | 0.50% | 16.7% |
| 4.25% | 0.25% | 3.50% | 0.50% | 12.5% |
| 5.75% | 0.25% | 5.00% | 0.50% | 9.1% |

Higher tiers add only to AIWRLD's share. These rates are set in AIWRLD's platform configs on chain.

![Where a coin's fee goes](../../assets/fee-split.svg)

## After graduation

The Raydium CPMM pool charges its own fee:

| Launch tier | Pool fee | To the LP | To the coin |
| --- | --- | --- | --- |
| 1.25% | 1.25% | 0.75% | 0.50% |
| All others | 1.50% | 0.70% | 0.80% |

## Costs at launch

| Cost | When |
| --- | --- |
| Network fees and account rent | Always. A small amount of SOL |
| The first buy | If the launcher makes one |
| About 0.01 SOL added to the coin's escrow | A coin that keeps a pot on a pair other than SOL. It pays for the coin's own transactions |

AIWRLD adds no trading fee on top of the tier.

Next: [Launch types](launch-types.md)
