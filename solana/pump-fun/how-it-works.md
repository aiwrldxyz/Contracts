# How a Pump.fun launch works

## 1. Launch

The AIWRLD website builds one transaction, and the launcher signs it. It:

1. Creates the coin on Pump.fun's program, with its name, symbol, logo and links.
2. Sets up the coin's creator fee sharing: 70% to the coin's escrow and 30% to AIWRLD. The sharing config's admin is revoked in the same step, so nobody can change the shares afterwards.
3. Runs the launcher's first buy, if any, capped at 5% of supply.

A shared address lookup table keeps all of this inside one transaction.

## 2. The bonding curve

The coin trades on Pump's bonding curve. Buyers pay in the pair token and the price rises as tokens sell. 79.31% of the supply sells along the curve. There is no anti-sniper fee on Pump.fun.

## 3. Graduation

When the curve sells out, the coin graduates. Pump's own program moves it into a PumpSwap pool, together with the rest of the supply and what the curve raised. AIWRLD plays no part in the migration and holds no LP for it.

![Bonding curve and graduation](../../assets/graduation.svg)

## 4. Creator fees

Pump charges a fee on every trade, on the curve and on PumpSwap. Part of it is Pump's creator fee. Pump distributes that part to the sharing config's shareholders:

| Shareholder | Share of Pump's creator fee |
| --- | --- |
| The coin's escrow | 70% |
| AIWRLD | 30% |

Pump won't distribute a coin's creator fee until the coin has earned a minimum, which Pump sets and can change. It was about 0.0039 SOL on the coin we tested. A low-volume coin can wait a long time for its first payout.

## 5. The launch type

AIWRLD's bot claims what reaches the coin's escrow and applies the coin's launch type. See [Launch types](launch-types.md).

Next: [Fees](fees.md)
