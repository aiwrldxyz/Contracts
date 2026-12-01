# AIWRLD on EVM chains

Seven AIWRLD contracts run every EVM launch. The same design is deployed on eight chains. This page explains how the seven roles work together. Each chain's folder has its DEX contracts, graduation target and notes. AIWRLD's contract addresses will be published in each chain's folder.

| Chain | Id | Gas and pair | DEX | Status |
| --- | --- | --- | --- | --- |
| [Robinhood Chain](robinhood) | 4663 | ETH | Uniswap v4 | Live |
| [BNB Chain](bnb) | 56 | BNB | PancakeSwap Infinity CL | Live |
| [HyperEVM](hyperevm) | 999 | HYPE | Uniswap v4 | Live |
| [Base](base) | 8453 | ETH | Uniswap v4 | Live |
| [Arc](arc) | 5042 | USDC | Uniswap v4 | Live |
| [Ethereum](ethereum) | 1 | ETH | Uniswap v4 | Live |
| [Arbitrum One](arbitrum) | 42161 | ETH | Uniswap v4 | Live |
| [Avalanche C-Chain](avalanche) | 43114 | AVAX | Uniswap v4 | Coming soon |

**Not audited.** These contracts have not had an outside audit.

![AIWRLD contracts on every chain](../assets/evm-contracts.svg)

## The seven roles

| Role | Job |
| --- | --- |
| Factory | The front door. Anyone can launch through it. It checks the parameters, has the Token Deployer make the token, registers it in the Fee Vault and has the Locker open the pool. It holds the settings for future launches, inside hard caps |
| Token Deployer | Deploys one minimal clone of the Token per launch, at an address that can be predicted before the launch |
| Token (implementation) | The ERC-20 code every coin runs. Each coin is a small clone with its name and terms in its own bytecode. It isn't upgradeable |
| Locker | Opens and seeds each pool, runs the capped first buy, and owns the liquidity forever. It has no function that removes liquidity |
| Hook | Runs on every swap. It takes the tax, applies the anti-sniper fee and any limits, and flips the graduation flag. Only the Locker may create pools or add liquidity, and donations are refused |
| Fee Vault | Books every fee per coin, to the unit, and pays it out only by the coin's launch type |
| Router | A thin swap router the AIWRLD website uses: one swap per call. Pools trade on any route of their DEX, so it's optional |

Each chain has one of each. On Uniswap v4 a Hook's address carries its permission bits, so the Hook is mined separately for each chain.

## A launch

One transaction deploys the token and opens its pool, with the whole supply locked. If any step fails, the whole launch reverts.

![One launch, one transaction](../assets/evm-launch-sequence.svg)

`launch` takes the name, symbol, logo, description, links, tax tier, pair, target, any first-buy amount with a minimum out, the config version the launcher saw, the creator and the options. It reverts if the Factory's settings changed since the launcher saw them.

| Token fact | Value |
| --- | --- |
| Supply | 1,000,000,000 with 18 decimals, less a few units of rounding |
| Name | Up to 64 bytes |
| Symbol | Up to 32 bytes |
| Logo | Up to 512 bytes |
| Description | Up to 1,024 bytes |
| Each link | Up to 256 bytes |

### Options fixed at launch

| Option | Range |
| --- | --- |
| Tax tier | 1.25%, 2.25%, 3.25%, 4.25% or 5.75% |
| Graduation target | Inside the chain's range. See each chain's README |
| Max wallet | 0.5% to 5% of supply, for up to 60 minutes |
| Max buy per transaction | 0.1% to 5% of supply, for up to 60 minutes |
| First-buy lock | Up to 90 days |
| Launch type | See [Launch types](#launch-types) |
| Team | 2 to 10 wallets with shares that add up to 100%, on a Team coin |

## Supply and graduation

The Locker seeds two positions:

| Position | Tokens | Range |
| --- | --- | --- |
| Curve | 800,000,000 | From the launch price to the graduation price |
| Tail | 200,000,000 | From the graduation price upward |

The curve position is shaped like a constant-product bonding curve, so the price rises the same way it would on a curve. The pool's LP fee is 0. The pair token is always the pool's `currency0`, so one set of curve maths serves every pair.

Graduation is a flag on the Hook that flips when the price passes the end of the curve position. It moves no money and opens no new pool. The coin trades in the same pool from the first block to the last, on any route of its DEX.

![Bonding curve and graduation](../assets/graduation.svg)

The first buy runs in the launch, at the launch price. It's capped at 5% of supply, pays the tier, and any unused amount is refunded.

## Fees

### The tax

The Hook charges the coin's tier on the pair-token side of every swap, in all four swap modes, as the same share of the gross amount.

| Swap | When the fee is taken | Fee |
| --- | --- | --- |
| Exact-in buy | Before the swap | The tier of the gross input |
| Exact-out sell | Before the swap | Added on top of the net output |
| Exact-out buy | After the swap | Added on top of what the pool took |
| Exact-in sell | After the swap | The tier of what the pool paid |

![How a swap is taxed](../assets/swap-tax.svg)

The fee isn't paid out mid-swap. It becomes a claim held for the Fee Vault and is booked to the coin.

### The split

```
coin   = fee x (tier x 70%) / rate     rounded down
AIWRLD = fee - coin                    30% of the tier, plus everything above the tier
```

| Tier | Coin | AIWRLD |
| --- | --- | --- |
| 1.25% | 0.875% | 0.375% |
| 2.25% | 1.575% | 0.675% |
| 3.25% | 2.275% | 0.975% |
| 4.25% | 2.975% | 1.275% |
| 5.75% | 4.025% | 1.725% |

The tiers and the 70% are constants in the code. A coin's tier is locked at launch.

### The anti-sniper fee

For 15 seconds after launch the rate starts at 90% and falls by one step each second to the tier. Steps follow the block timestamp.

![Anti-sniper fee](../assets/anti-sniper.svg)

The coin still gets 70% of its tier on these trades, and everything above the tier goes to AIWRLD. So a launcher gains nothing by sniping their own coin. At the top tier, in the window's last second, a self-snipe pays 11.37% and gets 4.025% back. The sniper fee is a compiled constant: the admin can't change it.

### Other costs

| Cost | Amount |
| --- | --- |
| Launch fee | 0 on every chain. Capped in the contract at 0.1 of the native coin |
| DEX protocol fee | 0 today. The DEX's owner can switch one on: up to 0.1% per direction on Uniswap v4, up to 0.4% on PancakeSwap Infinity |
| AIWRLD trading fee | None on top of the tax |

## Launch types

The Fee Vault knows each coin's type and holds its money by it.

| Type | Value | The coin's part goes to |
| --- | --- | --- |
| Creator | 0 | The creator's wallet |
| Team | 1 | 2 to 10 wallets, by shares fixed at launch |
| Marketing | 2 | The marketing wallet |
| Holders | 3 | A pot, paid to holders by the distributor |
| Buyback | 4 | A pot that can only buy the coin and burn it |
| Pot | 5 | A general pot, for types run off chain: Wallet, Diamond Hands, Feed a Coin, Auto Liquidity and Mix |

![How money leaves the Fee Vault](../assets/fee-vault.svg)

A buyback needs a minimum output and a deadline, and it's refused during the anti-sniper window. The Token's own burn lowers total supply by exactly what was bought. A payout from a pot carries a nonce, so a resend can't pay twice.

Each chain's `launch-types.md` lists the types in that chain's pair token.

## Who can do what

| Role | Can | Can't |
| --- | --- | --- |
| Admin | Change future-launch settings within compiled caps, pause new launches, rotate the distributor, the creator manager and the two payout wallets, cancel a takeover | Touch a live token, its tier, its liquidity or its launch type. Change the tiers or the anti-sniper fee |
| Distributor | Pay a Holders or Pot coin's pot, and spend a Buyback coin's pot on a buyback | Touch any other balance, or send a Buyback pot to an address |
| Creator manager | Propose a takeover of a coin's creator role, with notice | Finish one without the notice and the new creator's acceptance |
| Creator | Claim its balance, hand the role to another address | Change the tier, the type or the split |
| Team wallet | Claim its own share | Move its share to another address |
| Anyone | Launch, sweep marketing and AIWRLD balances to their wallets, send excess to AIWRLD | Choose where a sweep pays |

**The main trust point is the distributor key.** It holds every Holders and Pot coin's pot. A stolen key could pay those pots to any address, and could spend Buyback pots at a bad price. Nothing on chain checks who a pot is for. The loss is bounded by the pots.

Swaps never send money to a wallet. A wallet that rejects payment only hurts its own claim.

## The two DEX builds

BNB Chain runs a build for PancakeSwap Infinity. Every other chain runs a build for Uniswap v4. The roles and rules are the same.

| | Uniswap v4 | PancakeSwap Infinity |
| --- | --- | --- |
| Settlement | On the PoolManager | On the Vault |
| Hook permissions | Bits in the Hook's address | A registration bitmap, repeated in the pool key |
| DEX owner's powers | Protocol fee up to 0.1% per direction | Pause swaps and liquidity, protocol fee up to 0.4% per direction |
| Permit2 | Uniswap's | PancakeSwap's |

## Gas

Measured against the DEXs' production code, simulated locally. Real costs vary by chain.

| Action | Uniswap v4 | PancakeSwap Infinity |
| --- | --- | --- |
| Launch, no first buy | 668,919 | 798,599 |
| Launch, with first buy | 862,340 | 1,021,383 |
| Buy, exact in, through the Router | 170,862 | 194,733 |
| Sell, exact in, through the Router | 156,950 | 180,675 |
| Buyback | 199,986 | 223,245 |
| Creator claim | 88,379 | 88,777 |

## Paying from another chain

The AIWRLD website can launch and trade on these chains from a Solana wallet. You pay in SOL, Relay moves the money across, and a wallet the website holds for you signs the EVM side. That wallet can only launch, buy, approve, sell, claim and deposit to Relay. A withdrawal pays only the Solana wallet that signed it.

A multi-chain launch makes a separate coin on each chain it picks. They aren't bridged and can't be swapped for one another.

## How to verify

AIWRLD's contract addresses will be published in each chain's folder. Once they are, you can check every claim on this page with a block explorer:

1. **Open the address** from the chain's README on that chain's explorer.
2. **Read the Factory.** On the Read Contract tab, `config()` shows the target range, default target, launch fee and pause flags.
3. **Check a coin.** A coin's address is a minimal clone of the Token implementation. The Hook's read functions show its current fee, sniper window end, limits end and whether it has graduated.
4. **Check the liquidity.** The pool's positions are owned by the Locker, which has no function that removes them.
5. **Check fees.** The Fee Vault's read functions show each coin's balances by role.

Until then, any AIWRLD coin can already be checked from its own token address: its supply, its pool on the chain's DEX and every trade are public.

Scanners may label a clone as a proxy. The token isn't upgradeable.

## Things to know

- **Tax-free side pools can exist.** Anyone can open a plain pool for a coin without the Hook. Those pools pay no tax.
- **Graduation and volume aren't proof of demand.** A launcher who holds the coin's part gets 70% of the tier back on their own trades, so wash trades are cheap.
- **The DEX's owner** has its own powers, listed in [the two DEX builds](#the-two-dex-builds).
