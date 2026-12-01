# Meteora fees

Every trade on the curve pays the coin's tier, in the pair token. Meteora's program charges it and splits it in fixed shares, so it's the same wherever the coin trades.

## On the curve

Meteora keeps 20% of the pool fee. The rest splits 70% to the coin and 30% to AIWRLD, on every tier.

| Tier | Meteora | AIWRLD | Coin | Config |
| --- | --- | --- | --- | --- |
| 1.25% | 0.25% | 0.30% | 0.70% | Shared on 20 pairs |
| 2.25% | 0.45% | 0.54% | 1.26% | Own config, about 0.006 SOL |
| 3.25% | 0.65% | 0.78% | 1.82% | Own config, about 0.006 SOL |
| 4.25% | 0.85% | 1.02% | 2.38% | Own config, about 0.006 SOL |
| 5.75% | 1.15% | 1.38% | 3.22% | Own config, about 0.006 SOL |

![Where a coin's fee goes](../../assets/fee-split.svg)

## The anti-sniper fee

The anti-sniper fee splits the same way as the tax, because the pool's shares are fixed. See [Anti-sniper fee](anti-sniper.md).

## After graduation

The coin trades in a DAMM v2 pool that keeps the coin's rate, capped at 10% by Meteora. That fee goes to the two locked LP positions, half the coin's escrow's and half AIWRLD's. It doesn't count as creator fees.

## Global tax

Built and off for now. A Meteora launch on a SOL pair could add a Token-2022 transfer fee of 0.5%, 1%, 2%, 3% or 5%, locked at launch. It would apply to every transfer of the coin, wallet to wallet included, and doesn't work with Auto Liquidity. Meteora is the only venue that can have one.

## Costs at launch

| Cost | When |
| --- | --- |
| Network fees and account rent | Always. A small amount of SOL |
| About 0.006 SOL for the coin's own config | A pair without a shared config, or a tier above 1.25% |
| The first buy | If the launcher makes one |
| About 0.01 SOL added to the coin's escrow | A coin that keeps a pot on a pair other than SOL. It pays for the coin's own transactions |

AIWRLD adds no trading fee on top of the tier.

Next: [Anti-sniper fee](anti-sniper.md)
