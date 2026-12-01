# Meteora through AIWRLD

AIWRLD launches coins on Meteora's Dynamic Bonding Curve (DBC) with Meteora's own program. AIWRLD's part is its DBC configs. A config holds one pair token and one rate, so each pair on the default 1.25% tier has a shared config. Any other pair or rate makes the coin its own config at launch.

![Meteora through AIWRLD](../../assets/meteora.svg)

| | |
| --- | --- |
| Program | [`dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN`](https://solscan.io/account/dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN) |
| Pool after graduation | Meteora DAMM v2, [`cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG`](https://solscan.io/account/cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG) |
| Supply | 1,000,000,000, 6 decimals |
| Sold on the curve | 80% |
| Graduation target | 85 SOL on a SOL pair. See the table for the other shared pairs |
| Pairs | 20 shared pairs, or a token you search for |
| Tax tiers | 1.25%, 2.25%, 3.25%, 4.25%, 5.75% |
| Anti-sniper fee | 90%, stepping down each second for 15 seconds. See [Anti-sniper fee](anti-sniper.md) |
| Liquidity after graduation | Locked for good, in two positions |

## What every config has

- 1,000,000,000 tokens with 6 decimals, and fees collected in the pair token.
- Meteora's 20% of the pool fee, then 70% to the coin and 30% to AIWRLD.
- The anti-sniper fee: 90% at launch, down to the tier over 15 seconds.
- A first buy bundled with the launch, at the tier.
- Migration to a DAMM v2 pool, with its fee capped at 10% and the LP locked.

Configs can't be changed once made.

## The 20 shared configs

All on the 1.25% tier. "Raise" is the graduation target in whole pair tokens. On volatile pairs it drifts from its dollar value as prices move.

| Pair | Raise |
| --- | --- |
| SOL | 85 |
| USDC | 8,000 |
| USDT | 8,000 |
| USD1 | 8,000 |
| ANSEM | 165,300 |
| BOME | 13,190,000 |
| TRX | 23,790 |
| cbBTC | 0.1063 |
| ZEC | 6.613 |
| Fartcoin | 69,410 |
| ETH | 3.675 |
| BP | 8,788 |
| $WIF | 47,140 |
| TRUMP | 5,275 |
| MET | 29,210 |
| CARDS | 30,430 |
| PENGU | 1,130,000 |
| STONK | 61,320 |
| USELESS | 61,500 |
| HYPE | 89.78 |

The config addresses will be published here.

A token not in this list, or a tier above 1.25%, makes the coin its own config at launch for about 0.006 SOL. Tokenized stocks and tokens with extra Token-2022 extensions can't launch on Meteora yet. They can on [Raydium LaunchLab](../raydium).

## Pages

- [How it works](how-it-works.md)
- [Fees](fees.md)
- [Anti-sniper fee](anti-sniper.md)
- [Launch types](launch-types.md)

Back to [Solana](../README.md).
