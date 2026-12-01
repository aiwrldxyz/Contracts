# AIWRLD on Solana

AIWRLD has no program of its own on Solana. Coins launch on three venues, through their public programs and AIWRLD's configs for them. The program addresses below belong to the venues.

![AIWRLD on Solana](../assets/solana-venues.svg)

| Venue | Folder | Sold on the curve | Tax | Anti-sniper fee | Graduates to |
| --- | --- | --- | --- | --- | --- |
| Pump.fun | [`pump-fun/`](pump-fun) | 79.31% | Pump's own fee | No | PumpSwap |
| Raydium LaunchLab | [`raydium/`](raydium) | 79.31% | 1.25% to 5.75% | No | Raydium CPMM, LP locked |
| Meteora | [`meteora/`](meteora) | 80% | 1.25% to 5.75% | Yes, 15 seconds | Meteora DAMM v2, locked |

## Programs

These belong to the venues, not to AIWRLD.

| Venue | Program |
| --- | --- |
| Pump.fun | [`6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P`](https://solscan.io/account/6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P) |
| PumpSwap | [`pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA`](https://solscan.io/account/pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA) |
| Raydium LaunchLab | [`LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj`](https://solscan.io/account/LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj) |
| Raydium CPMM | [`CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C`](https://solscan.io/account/CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C) |
| Meteora DBC | [`dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN`](https://solscan.io/account/dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN) |
| Meteora DAMM v2 | [`cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG`](https://solscan.io/account/cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG) |

## AIWRLD's configs

| Venue | What AIWRLD sets up |
| --- | --- |
| Pump.fun | Nothing standing. Each launch locks its own creator fee sharing |
| Raydium LaunchLab | Five platform configs, one per tax tier |
| Meteora | 20 shared configs on the 1.25% tier, one per pair. Other pairs and tiers get their own config at launch |
| All three | One address lookup table that launches share, so a launch and its first buy fit in one transaction. It holds addresses only and can't move funds |

The addresses of these configs will be published here.

## Supply

Every coin has 1,000,000,000 tokens with 6 decimals. Nobody can mint more, the launcher and AIWRLD included.

## The coin's escrow

On every venue, the coin's part of the fee lands in the coin's own escrow, which AIWRLD controls. AIWRLD's bot claims fees and acts on them by the coin's launch type: it pays wallets, pays holders, buys and burns, or adds liquidity. Claims under about 0.001 SOL wait for a later run.

## What's enforced where

| Venue | Locked by a program | Applied by AIWRLD's bot |
| --- | --- | --- |
| Pump.fun | The 70 / 30 sharing of Pump's creator fee, with the sharing config's admin revoked | The launch type, from the escrow |
| Raydium LaunchLab | The tier's rates, in its platform config | The launch type, from the escrow |
| Meteora | The rate and the 70 / 30 split, in the config | The launch type, from the escrow |

The launch type on Solana is stored with the coin, not on chain. That is a trust assumption, unlike the EVM contracts, where the type and the split are in the code.

## What AIWRLD can't do on Solana

- Mint more of a coin.
- Change a coin's tax or launch type after launch.
- Pull the liquidity of a graduated Raydium or Meteora coin. A Pump.fun coin's pool is run by Pump's own program.

## Pairs

| Venue | Pairs |
| --- | --- |
| Pump.fun | SOL, or what Pump lists |
| Raydium LaunchLab | SOL, stablecoins such as USD1, USDC and USDT, tokenized stocks, listed tokens |
| Meteora | 20 shared pairs, or a token you search for |

The curve prices and trades in the pair token, and fees are paid in it.

> Tokenized stocks are not for US persons. If you are in, resident in or a citizen of the United States, don't launch, trade or receive payouts in them.

Back to [all chains](../README.md#chains).
