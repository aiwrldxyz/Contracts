# Launch types on Avalanche C-Chain

The launch type decides where the coin's part of the tax goes. It's picked at launch, stored in the Fee Vault and can't be changed. Payouts are in AVAX.

> Launching on Avalanche is coming soon. The types below are what the deployed contracts support.

## Types the contract runs itself

| Type | Value | The coin's part goes to | Paid by |
| --- | --- | --- | --- |
| Creator | 0 | The creator's wallet | The creator claims it |
| Team | 1 | 2 to 10 wallets, by shares fixed at launch | Each wallet claims its own share |
| Marketing | 2 | The marketing wallet | Anyone can sweep it there |
| Holders | 3 | A pot paid to holders in rounds | The distributor pays out the pot |
| Buyback | 4 | A pot that can only buy the coin and burn it | The distributor runs the buy, the Token burns it |
| Pot | 5 | A general pot, for the types below | The distributor |

![How money leaves the Fee Vault](../../assets/fee-vault.svg)

## Types that use the Pot

The AIWRLD website also offers these. On chain they use type 5, and AIWRLD's ops bot applies them from the pot:

| Type | What happens |
| --- | --- |
| Wallet | Paid to an address picked at launch |
| Diamond Hands | Like Holders, but only for wallets that never sold or moved tokens out |
| Feed a Coin | Buys another coin and burns it |
| Auto Liquidity | Only the Locker can add liquidity on Avalanche C-Chain, so this type buys the coin and burns it |
| Mix | 2 to 5 of the types, in shares set at launch. A Mix can't hold both Holders and Diamond Hands |

## Buyback details

A buyback pays the coin's tier like any trade, and it's refused during the anti-sniper window. It needs a minimum output and a deadline. The Token's own burn lowers total supply by exactly what was bought.

## Trust

Creator, Team and Marketing balances can only go to the addresses set in the Fee Vault. Holders, Buyback and Pot balances are paid by the distributor key. Nothing on chain checks who a Holders or Pot payout is for, so a stolen distributor key could pay those pots to any address. See [Who can do what](../README.md#who-can-do-what).

More on each type: [Launch types](../../README.md#launch-types).
