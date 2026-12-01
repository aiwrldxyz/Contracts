# How a launch works on Avalanche C-Chain

> Launching on Avalanche is coming soon. This page describes how it will work, using the contracts already deployed here.

One transaction deploys the token and opens its pool, with the whole supply locked. If any step fails, nothing happens.

![The launch sequence](../../assets/evm-launch-sequence.svg)

## The steps

1. The launcher calls the Factory with the coin's name, symbol, logo, links, tax tier, target, launch type and options. Any first buy is sent as AVAX with the same call.
2. The Token Deployer deploys a clone of the Token at an address it can predict in advance.
3. The Fee Vault records the coin: its creator, launch type, tier and any team.
4. The Locker registers the pool with the Hook, then opens it on Uniswap v4 at the launch price.
5. The Locker seeds two positions and mints exactly what they hold. Nobody else is ever minted any tokens.
6. The first buy, if any, runs at the launch price and pays the tier. It's capped at 5% of supply, and any unused amount is refunded.

## Supply

| Part | Tokens | Range |
| --- | --- | --- |
| Curve position | 800,000,000 | From the launch price to the graduation price |
| Tail position | 200,000,000 | From the graduation price upward |

Total supply is 1,000,000,000 with 18 decimals, less a few units of rounding. The Locker owns both positions and has no function that removes them.

## Trading

The pool trades on any Uniswap v4 route from the first block. The AIWRLD Router is a convenience, not a requirement. The pool's own LP fee is 0, because the Hook takes the tax on every swap. See [Fees](fees.md).

For the first 15 seconds an anti-sniper fee applies: 90% at launch, falling each second to the tier.

## Graduation

The coin graduates when its price passes the end of the curve position, which is when the curve has raised its target: 700 to 2,300 AVAX, default 1,000, picked at launch.

Graduation is a flag on the Hook. It moves no money and opens no new pool. The coin keeps trading in the same pool, with the same tax.

![Graduation](../../assets/graduation.svg)

## Options fixed at launch

| Option | Range |
| --- | --- |
| Max wallet | 0.5% to 5% of supply, for up to 60 minutes |
| Max buy per transaction | 0.1% to 5% of supply, for up to 60 minutes |
| First-buy lock | Up to 90 days |

## Paying from another chain

The AIWRLD website can pay for a launch or a buy here from a Solana wallet. The money crosses through Relay, and a wallet the website holds for you signs the Avalanche C-Chain side. See [Paying from another chain](../README.md#paying-from-another-chain).

Next: [Fees](fees.md)
