# AIWRLD Contracts

AIWRLD is a multi-chain memecoin launchpad. This repository documents the contracts and configs that AIWRLD launches use: what they do, how fees and graduation work on each venue and chain, and how to check them yourself.

- **Solana:** AIWRLD has no program of its own. Coins launch on Pump.fun, Raydium LaunchLab and Meteora, through those venues' public programs and AIWRLD's configs for them.
- **EVM:** seven AIWRLD contracts are deployed on eight chains. Seven chains are live. Avalanche is coming soon.

**Not audited.** The EVM contracts have not had an outside audit. Read [Trust and safety](#trust-and-safety) before you rely on them.

![AIWRLD launch flow](assets/launch-flow.svg)

## Chains

| Venue or chain | Network | Trades on | Graduates to | Status |
| --- | --- | --- | --- | --- |
| [Pump.fun](solana/pump-fun) | Solana | Pump.fun bonding curve | PumpSwap | Live |
| [Raydium LaunchLab](solana/raydium) | Solana | LaunchLab bonding curve | Raydium CPMM | Live |
| [Meteora](solana/meteora) | Solana | Meteora Dynamic Bonding Curve | Meteora DAMM v2 | Live |
| [Robinhood Chain](evm/robinhood) | 4663 | Uniswap v4 | Same pool | Live |
| [BNB Chain](evm/bnb) | 56 | PancakeSwap Infinity CL | Same pool | Live |
| [HyperEVM](evm/hyperevm) | 999 | Uniswap v4 | Same pool | Live |
| [Base](evm/base) | 8453 | Uniswap v4 | Same pool | Live |
| [Arc](evm/arc) | 5042 | Uniswap v4 | Same pool | Live |
| [Ethereum](evm/ethereum) | 1 | Uniswap v4 | Same pool | Live |
| [Arbitrum One](evm/arbitrum) | 42161 | Uniswap v4 | Same pool | Live |
| [Avalanche C-Chain](evm/avalanche) | 43114 | Uniswap v4 | Same pool | Coming soon |

Start with [`solana/`](solana) for the three Solana venues, or [`evm/`](evm) for the shared EVM design. Each folder has its own README, how-it-works, fees and launch types pages.

![AIWRLD contracts on every chain](assets/evm-contracts.svg)

## Fees

Every buy and sell of an AIWRLD coin pays the coin's fee, in the pair token. The venue's program or the AIWRLD contract charges it, so it's the same wherever the coin trades.

The fee has two parts after any cut the venue keeps: **70% goes to the coin**, where its launch type says, and **30% goes to AIWRLD**. Raydium LaunchLab is the one exception, because Raydium caps a coin's curve fee at 0.5%.

![Where a coin's fee goes](assets/fee-split.svg)

| Venue | Tax | The coin gets on the default 1.25% tier | Details |
| --- | --- | --- | --- |
| Pump.fun | Pump's own fee | 70% of Pump's creator fee | [fees](solana/pump-fun/fees.md) |
| Raydium LaunchLab | 1.25% to 5.75% | 0.50% | [fees](solana/raydium/fees.md) |
| Meteora | 1.25% to 5.75% | 0.70% | [fees](solana/meteora/fees.md) |
| EVM chains | 1.25% to 5.75% | 0.875% | [fees](evm/README.md#fees) |

AIWRLD adds no trading fee on top of the coin's tax.

## Launch types

The launch type decides where the coin's part of the fee goes. It's picked at launch and can't be changed.

| Type | Where the coin's part goes |
| --- | --- |
| Creator | The creator's wallet. The default |
| Wallet | An address picked at launch |
| Team | 2 to 10 wallets, by shares set at launch |
| Holders | The coin's holders, in rounds, in the pair token |
| Diamond Hands | Holders who never sold or moved tokens out |
| Buy back and burn | Buying the coin and burning it |
| Feed a Coin | Buying another coin and burning it |
| Auto Liquidity | Building the coin's pool after graduation |
| Marketing | Promoting the coin. The creator takes none |
| Social | A vault for a named social account, until that person claims |
| Mix | 2 to 5 of the above, in shares set at launch |

A type that isn't switched on shows as unavailable when you launch. How each type runs depends on the venue. On Solana, AIWRLD's bot applies the type from the coin's escrow. On EVM chains the Fee Vault knows the type and holds the money by it. See each venue's `launch-types.md`.

## Bonding curve and graduation

Every coin has a fixed supply of 1,000,000,000. About 80% sells along a bonding curve. When the curve sells out, the coin graduates.

![Bonding curve and graduation](assets/graduation.svg)

| Venue | Sold on the curve | Graduation | Liquidity after |
| --- | --- | --- | --- |
| Pump.fun | 79.31% | Pump moves the coin to PumpSwap | Run by Pump's own program |
| Raydium LaunchLab | 79.31% | 85 SOL raised on a SOL pair. The coin moves to Raydium CPMM | LP locked for good |
| Meteora | 80% | 85 SOL raised on a SOL pair. The coin moves to Meteora DAMM v2 | Locked for good, in two positions |
| EVM chains | 800M from the launch price to the graduation price | A flag flips at the target. No migration | Locked from the first block |

## Official token

| | |
| --- | --- |
| Token | $AIWRLD |
| Network | Solana |
| Mint | [`EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP`](https://solscan.io/token/EWmfdf4YPREJufPnxydUeYQMLiHW7NwX3EFd2xE5nSrP) |
| Standard | Token-2022, 6 decimals |
| Launched on | Pump.fun, graduated to PumpSwap |

This is the only official AIWRLD token. Any other token using the name is not ours.

## Check it yourself

AIWRLD's own contract and config addresses will be published in this repository. Until then, these checks need no address from us:

1. **A coin.** Open its mint on Solscan, or its token address on its chain's explorer. You can see its supply, its holders, its pool and every trade. On EVM chains the token is a minimal clone, and the explorer shows the Token implementation it points at.
2. **The venues.** The Solana venue programs and the EVM DEX contracts listed in each folder belong to Pump.fun, Raydium, Meteora, Uniswap and PancakeSwap. Their addresses are public and open on any explorer.
3. **The official token.** The $AIWRLD mint above opens on Solscan.

Once addresses are published, you will be able to open each AIWRLD contract on its explorer, read its live settings and compare it with these pages. [How to verify](evm/README.md#how-to-verify) lists the steps for the EVM contracts.

| Network | Explorer |
| --- | --- |
| Solana | [solscan.io](https://solscan.io) |
| Robinhood Chain | [explorer.chain.robinhood.com](https://explorer.chain.robinhood.com) |
| BNB Chain | [bscscan.com](https://bscscan.com) |
| HyperEVM | [hyperevmscan.io](https://hyperevmscan.io) |
| Base | [basescan.org](https://basescan.org) |
| Arc | [explorer.arc.io](https://explorer.arc.io) |
| Ethereum | [etherscan.io](https://etherscan.io) |
| Arbitrum One | [arbiscan.io](https://arbiscan.io) |
| Avalanche C-Chain | [snowtrace.io](https://snowtrace.io) |

## Trust and safety

What AIWRLD can't do:

- Mint more of any coin. Supply is fixed at 1,000,000,000.
- Change a coin's tax tier or launch type after launch.
- Pull the liquidity of a graduated Raydium or Meteora coin, or of any EVM coin.

What AIWRLD can do:

- On Solana, control each coin's escrow and apply its launch type with a bot. Only Pump.fun's fee sharing is locked by a program there.
- On EVM chains, the distributor key pays Holders and Pot balances. Nothing on chain checks who those payouts are for. See [Who can do what](evm/README.md#who-can-do-what).
- Change settings for future launches, inside hard caps.

## In this repository

| Path | What it holds |
| --- | --- |
| [`solana/`](solana) | The three Solana venues: how each works, its fees and its launch types |
| [`evm/`](evm) | The shared EVM design, and one folder per chain with its DEX, target, fees and launch types |
| [`assets/`](assets) | The animated diagrams on these pages |

AIWRLD is not affiliated with Pump.fun, Raydium, Meteora, Robinhood, BNB Chain, Hyperliquid, Base, Circle, the Ethereum Foundation, Arbitrum, Avalanche, Uniswap or PancakeSwap.

## License

[MIT](LICENSE).
