# How a Meteora launch works

## 1. Launch

The launcher picks a pair and a tax tier. On the 1.25% tier with a shared pair, the launch uses that pair's [shared config](README.md#the-20-shared-configs). Otherwise it first makes the coin its own config, for about 0.006 SOL.

The AIWRLD website builds the launch, and the launcher signs it. It:

1. Creates the coin and its pool on Meteora's DBC program, under that config.
2. Sets the coin's creator to the coin's own escrow, so its share of fees lands there.
3. Runs the launcher's first buy, if any, at the tier. It's capped at 5% of supply.

## 2. The anti-sniper window

For the first 15 seconds every trade pays an anti-sniper fee: 90% at launch, stepping down each second to the tier. The launcher's first buy, inside the launch, skips it. See [Anti-sniper fee](anti-sniper.md).

## 3. The bonding curve

The coin trades on the DBC curve, priced in the pair token. 80% of the supply sells along it. Every trade pays the coin's tier.

## 4. Graduation

When the curve has raised its target, the coin graduates. On a SOL pair the target is 85 SOL. A shared config's target is fixed in its pair token, so its dollar value drifts as prices move.

Meteora's program moves the coin into a DAMM v2 pool with the rest of the supply and what the curve raised. The pool keeps the coin's rate, capped at 10% by Meteora. That fee goes to the LP, not to creator fees.

![Bonding curve and graduation](../../assets/graduation.svg)

The liquidity sits in two locked positions: half the coin's escrow's, half AIWRLD's. Both are locked for good and keep earning the pool's fees.

## 5. Creator fees

The coin's share lands in its escrow. AIWRLD's bot claims it and applies the coin's launch type. See [Launch types](launch-types.md).

Next: [Fees](fees.md)
