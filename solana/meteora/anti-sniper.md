# Meteora anti-sniper fee

Every Meteora launch starts with an anti-sniper fee: **90%** at launch, stepping down every second to the coin's tier over the first **15 seconds**. Buys and sells pay the same rate. A bot buying right after launch pays most of its buy as a fee.

![Anti-sniper fee](../../assets/anti-sniper.svg)

## The line

```
rate = 90% - (90% - tier) x seconds since launch / 15
```

On a 1.25% coin:

| Second | Rate |
| --- | --- |
| 0 | 90.00% |
| 3 | 72.25% |
| 6 | 54.50% |
| 9 | 36.75% |
| 12 | 19.00% |
| 14 | 7.17% |
| 15 | 1.25% |

## The first buy

The launcher's first buy is bundled with the launch. It skips the anti-sniper fee and pays the tier.

## Where the surplus goes

The pool's fee splits in fixed shares, so the anti-sniper fee splits the same way as the tax: 20% to Meteora, then 70% to the coin and 30% to AIWRLD.

This differs from the EVM contracts, where everything above the tier goes to AIWRLD. See [the EVM anti-sniper fee](../../evm/README.md#the-anti-sniper-fee).

Pump.fun and Raydium LaunchLab launches have no anti-sniper fee.

Next: [Launch types](launch-types.md)
