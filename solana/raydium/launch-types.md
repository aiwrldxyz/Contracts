# Launch types on Raydium LaunchLab

Every launch type runs on Raydium LaunchLab. The type is picked at launch, stored with the coin and can't be changed. Raydium's program pays the coin's creator fee to the coin's escrow. AIWRLD's bot then applies the type.

| Type | What happens to the coin's creator fees |
| --- | --- |
| Creator | Paid to the creator's wallet, in the pair token. Nothing to claim |
| Wallet | Paid to an address picked at launch |
| Team | Paid to 2 to 10 wallets by their shares. Nothing to claim |
| Holders | Paid every 10 minutes to wallets holding at least 10,000 tokens, in proportion, in the pair token |
| Diamond Hands | Like Holders, but a wallet that sells or moves tokens out stops earning for good |
| Buy back and burn | Buys the coin and burns it on each claim |
| Feed a Coin | Buys another coin, picked at launch, and burns it |
| Auto Liquidity | Builds up in a wallet of the coin's own. After graduation it goes into the CPMM pool and the LP is burned in the same transaction |
| Marketing | Pays for promotions, step by step. The creator takes none |
| Social | Waits in a vault for a named social account, until that person claims |
| Mix | 2 to 5 of the above, in shares set at launch |

## Pairs and payouts

Payouts are in the pair token. Pair the coin with a tokenized stock and pick Holders, and holders are paid in that stock.

> Tokenized stocks are not for US persons. If you are in, resident in or a citizen of the United States, don't launch, trade or receive payouts in them.

## Limits

- **Holders:** a round pays once its pot is worth about $1. Wallets holding more than 40,000,000 tokens, the pools and AIWRLD's own wallets are left out.
- **Buy back and burn:** the escrow needs about 0.006 SOL to start. Each buy is limited by price impact (2% by default) and size (5 SOL by default).
- **Auto Liquidity:** a coin still on its curve 30 days after launch buys itself and burns until it graduates.
- **Mix:** each slice is at least 1%, and a Team slice holds up to 5 wallets.

A type that isn't switched on shows as unavailable when you launch.

Back to [Raydium LaunchLab](README.md).
