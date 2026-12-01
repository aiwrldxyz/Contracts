# AIWRLD on BNB Chain

**Status:** Live. Launches and trades from the AIWRLD website.

| | |
| --- | --- |
| Chain id | 56 |
| Gas token | BNB |
| Pair token | BNB, the chain's native coin |
| DEX | PancakeSwap Infinity CL |
| Explorer | [bscscan.com](https://bscscan.com) |
| Graduation target | 8 to 30 BNB, default 11 |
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

These belong to PancakeSwap Infinity, not to AIWRLD. Every AIWRLD pool on BNB Chain lives in them.

| Contract | Address |
| --- | --- |
| CLPoolManager | [`0xa0FfB9c1CE1Fe56963B0321B32E7A0302114058b`](https://bscscan.com/address/0xa0FfB9c1CE1Fe56963B0321B32E7A0302114058b) |
| Vault (settlement) | [`0x238a358808379702088667322f80aC48bAd5e6c4`](https://bscscan.com/address/0x238a358808379702088667322f80aC48bAd5e6c4) |
| CLQuoter | [`0xd0737C9762912dD34c3271197E362Aa736Df0926`](https://bscscan.com/address/0xd0737C9762912dD34c3271197E362Aa736Df0926) |

## Graduation target

A launch picks its target inside the Factory's range: 8 to 30 BNB, default 11. It's the amount of BNB the curve position raises before the coin graduates. The range applies to future launches, and the admin can move it only inside hard caps. A live coin's target never changes.

## Launch fee

0. The Factory can charge a launch fee in BNB, capped by the contract at 0.1. It's 0 today.

## Notes for this chain

- BNB Chain runs the PancakeSwap Infinity build of the contracts. The other chains run the Uniswap v4 build. See [the two builds](../README.md#the-two-dex-builds).
- PancakeSwap's owner can pause swaps and liquidity on Infinity, and can switch on a protocol fee of up to 0.4% per direction.
- Infinity settles on its Vault, not on the pool manager. The Hook's permissions are a registration bitmap, repeated in each pool key.

## More

- [How a launch works here](how-it-works.md)
- [Fees on this chain](fees.md)
- [Launch types on this chain](launch-types.md)
- [Shared EVM design and how to verify it](../README.md)
- [All chains](../../README.md#chains)
