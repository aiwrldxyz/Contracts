# Pump.fun fees

Pump.fun has no AIWRLD tax tiers. Pump sets the fee itself, from its own live config, and can change it. It can depend on the coin's market cap. AIWRLD adds no fee on top.

## The creator fee

Part of Pump's fee is its creator fee. Every AIWRLD launch locks how that part is shared, on chain and for good:

| Share of Pump's creator fee | Goes to |
| --- | --- |
| 70% | The coin's escrow, then its launch type |
| 30% | AIWRLD |

The rest of Pump's fee is Pump's protocol fee, which Pump keeps.

![Where a coin's fee goes](../../assets/fee-split.svg)

## When it pays

- Pump distributes the creator fee only once the coin has earned Pump's minimum. It was about 0.0039 SOL on the coin we tested.
- AIWRLD's bot claims the escrow's balance and applies the launch type. Claims under about 0.001 SOL wait for a later run.
- A coin nobody trades earns nothing.

## Costs at launch

| Cost | When |
| --- | --- |
| Network fees and account rent | Always. A small amount of SOL |
| The first buy | If the launcher makes one |
| About 0.01 SOL added to the coin's escrow | A coin that keeps a pot on a pair other than SOL. It pays for the coin's own transactions |

Next: [Launch types](launch-types.md)
