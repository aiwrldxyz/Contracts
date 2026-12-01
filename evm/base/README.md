# AIWRLD on Base

**Status:** Live. Launches and trades from the AIWRLD website.

| | |
| --- | --- |
| Chain id | 8453 |
| Gas token | ETH |
| Pair token | ETH, the chain's native coin |
| DEX | Uniswap v4 |
| Explorer | [basescan.org](https://basescan.org) |
| Graduation target | 2.5 to 8 ETH, default 3.5 |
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

These belong to Uniswap v4, not to AIWRLD. Every AIWRLD pool on Base lives in them.

| Contract | Address |
| --- | --- |
| PoolManager | [`0x498581fF718922c3f8e6A244956aF099B2652b2b`](https://basescan.org/address/0x498581fF718922c3f8e6A244956aF099B2652b2b) |
| V4Quoter | [`0x0d5e0F971ED27FBfF6c2837bf31316121532048D`](https://basescan.org/address/0x0d5e0F971ED27FBfF6c2837bf31316121532048D) |

## Graduation target

A launch picks its target inside the Factory's range: 2.5 to 8 ETH, default 3.5. It's the amount of ETH the curve position raises before the coin graduates. The range applies to future launches, and the admin can move it only inside hard caps. A live coin's target never changes.

## Launch fee

0. The Factory can charge a launch fee in ETH, capped by the contract at 0.1. It's 0 today.

## Notes for this chain

- Base is a rollup. A transaction pays for L1 data on top of L2 gas.

## More

- [How a launch works here](how-it-works.md)
- [Fees on this chain](fees.md)
- [Launch types on this chain](launch-types.md)
- [Shared EVM design and how to verify it](../README.md)
- [All chains](../../README.md#chains)
