# AIWRLD on Arc

**Status:** Live. Launches and trades from the AIWRLD website.

| | |
| --- | --- |
| Chain id | 5042 |
| Gas token | USDC |
| Pair token | USDC, the chain's native coin |
| DEX | Uniswap v4 |
| Explorer | [explorer.arc.io](https://explorer.arc.io) |
| Graduation target | 5,500 to 18,000 USDC, default 8,000 |
| Launch fee | 0 |
| Tax tiers | 1.25%, 2.25%, 3.25%, 4.25%, 5.75% |

## Contracts

Seven AIWRLD contracts run every launch on this chain, one of each role. How they work together is in [the shared EVM design](../README.md#the-seven-roles).

| Role | Job |
| --- | --- |
| Factory | Launches tokens. Holds the settings for future launches, inside hard caps |
| Token Deployer | Deploys one small clone of the Token per launch |
| Token (implementation) | The code every launched token runs. Each token is a clone of it |
| Locker | Opens and seeds each pool, runs the first buy, and owns the liquidity forever |
| Hook | Runs on every swap: takes the tax, the anti-sniper fee and the limits, and flags graduation |
| Fee Vault | Books every fee per coin and pays it out by launch type |
| Router | A thin swap router the AIWRLD website uses. Optional |

**Contract addresses will be published here.**

## DEX contracts

These belong to Uniswap v4, not to AIWRLD. Every AIWRLD pool on Arc lives in them.

| Contract | Address |
| --- | --- |
| PoolManager | [`0x8366a39CC670B4001A1121B8F6A443A643e40951`](https://explorer.arc.io/address/0x8366a39CC670B4001A1121B8F6A443A643e40951) |
| V4Quoter | [`0x8Dc178eFB8111BB0973Dd9d722ebeFF267c98F94`](https://explorer.arc.io/address/0x8Dc178eFB8111BB0973Dd9d722ebeFF267c98F94) |

## Graduation target

A launch picks its target inside the Factory's range: 5,500 to 18,000 USDC, default 8,000. It's the amount of USDC the curve position raises before the coin graduates. The range applies to future launches, and the admin can move it only inside hard caps. A live coin's target never changes.

## Launch fee

0. The Factory can charge a launch fee in USDC, capped by the contract at 0.1. It's 0 today.

## Notes for this chain

- Arc's gas coin is USDC, so targets, taxes and payouts here are in dollars.
- Native USDC has 18 decimals and its ERC-20 face has 6, on one balance. Pools pair with the native side.
- Circle can block an address. A blocked address can't move native USDC either.

## More

- [How a launch works here](how-it-works.md)
- [Fees on this chain](fees.md)
- [Launch types on this chain](launch-types.md)
- [Shared EVM design and how to verify it](../README.md)
- [All chains](../../README.md#chains)
