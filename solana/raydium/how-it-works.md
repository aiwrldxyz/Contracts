# How a Raydium LaunchLab launch works

## 1. Launch

The launcher picks a pair and a tax tier. The tier picks one of AIWRLD's five [platform configs](README.md#aiwrlds-platform-configs). The AIWRLD website builds one transaction, and the launcher signs it. It:

1. Creates the coin and its bonding curve on Raydium's LaunchLab program, under that platform config.
2. Sets the coin's creator to the coin's own escrow, so its creator fees land there.
3. Runs the launcher's first buy, if any, capped at 5% of supply.

## 2. The bonding curve

The coin trades on LaunchLab's curve, priced in the pair token. 793,100,000 tokens (79.31%) sell along it. Every trade pays the coin's tier. There is no anti-sniper fee on LaunchLab.

## 3. Graduation

When the curve has raised its target, the coin graduates. On a SOL pair the target is 85 SOL. Other pairs have their own target, sized to about the same value.

Raydium's program moves the coin into a Raydium CPMM pool with the remaining 206,900,000 tokens (20.69%) and what the curve raised. The pool's fee tier comes from the platform config. The LP is locked for good.

![Bonding curve and graduation](../../assets/graduation.svg)

The locked position's Fee Key sits with AIWRLD's bot wallet. It can collect the LP's fees. It can't withdraw the liquidity.

## 4. Creator fees

The coin's creator fee lands in its escrow, on the curve and in the CPMM pool. AIWRLD's bot claims it and applies the coin's launch type. See [Launch types](launch-types.md).

Next: [Fees](fees.md)
