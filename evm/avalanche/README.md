# AIWRLD on Avalanche C-Chain

**Status:** Contracts deployed. Launching from the AIWRLD website is coming soon.

| | |
| --- | --- |
| Chain id | 43114 |
| Gas token | AVAX |
| Pair token | AVAX, the chain's native coin |
| DEX | Uniswap v4 |
| Explorer | [snowtrace.io](https://snowtrace.io) |
| Graduation target | 700 to 2,300 AVAX, default 1,000 |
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

These belong to Uniswap v4, not to AIWRLD. Every AIWRLD pool on Avalanche C-Chain lives in them.

| Contract | Address |
| --- | --- |
| PoolManager | [`0x06380C0e0912312B5150364B9DC4542BA0DbBc85`](https://snowtrace.io/address/0x06380C0e0912312B5150364B9DC4542BA0DbBc85) |
| V4Quoter | [`0xf27e532878B622d6b916F524E8711880107D4eF0`](https://snowtrace.io/address/0xf27e532878B622d6b916F524E8711880107D4eF0) |

## Graduation target

A launch picks its target inside the Factory's range: 700 to 2,300 AVAX, default 1,000. It's the amount of AVAX the curve position raises before the coin graduates. The range applies to future launches, and the admin can move it only inside hard caps. A live coin's target never changes.

## Launch fee

0. The Factory can charge a launch fee in AVAX, capped by the contract at 0.1. It's 0 today.

## Notes for this chain

- **Launching on Avalanche is coming soon.** The contracts are deployed, but the AIWRLD website doesn't launch here yet.
- Until it does, nothing on this page is in use by AIWRLD launches.

## More

- [How a launch works here](how-it-works.md)
- [Fees on this chain](fees.md)
- [Launch types on this chain](launch-types.md)
- [Shared EVM design and how to verify it](../README.md)
- [All chains](../../README.md#chains)
