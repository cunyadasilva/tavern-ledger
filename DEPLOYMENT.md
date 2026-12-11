# Deployment

## Onyx testnet

| Field | Value |
|---|---|
| Chain | `onyx-1` |
| RPC | `https://rpc.onyx.testnets.gno.land:443` |
| Package | `gno.land/r/g1wxnp6neaun6ttxxw39jnsxdl3ygrlg4m5y3gyz/tavernledger` |
| Live page | https://latest.testnets.gno.land/r/g1wxnp6neaun6ttxxw39jnsxdl3ygrlg4m5y3gyz/tavernledger |
| Deploy height | `1780111` |
| Deploy tx | `5PnNDz/KhSWzxDbW0MzXF8iyRSr3mrVMtKgtgSK3354=` |

## Live interaction proof

| Action | Height | Tx hash |
|---|---:|---|
| `Enter("Ironclaw", "Opening the tavern ledger")` | `1780126` | `yi6bN8GqCYOGsYkuzJsWGZpvVyN2/KUEthGWaNAI2qg=` |
| `Tip("Ironclaw", "First round is on me", 1 GNOT)` | `1780129` | `sXZVOL5h9raXy/jHESRX7pBxXVP5ywK03mbtqKkbEE4=` |

Rendered state after the two calls:

```text
Visits: 2
Total tips: 1.000000 GNOT
Top patron: g1wxnp6neaun6ttxxw39jnsxdl3ygrlg4m5y3gyz (1.000000 GNOT)
```

## Verification

```bash
gnokey query vm/qrender \
  -data "gno.land/r/g1wxnp6neaun6ttxxw39jnsxdl3ygrlg4m5y3gyz/tavernledger:" \
  -remote https://rpc.onyx.testnets.gno.land:443
```

The package is also reachable through the testnet gnoweb:

```text
https://latest.testnets.gno.land/r/g1wxnp6neaun6ttxxw39jnsxdl3ygrlg4m5y3gyz/tavernledger
```
