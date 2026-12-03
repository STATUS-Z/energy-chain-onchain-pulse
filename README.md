# Energy & Chain On-Chain Pulse

**Live:** [dune.com/za_chain/energy-chain-on-chain-pulse](https://dune.com/za_chain/energy-chain-on-chain-pulse) · Dashboard ID `217228`

Tokenized energy DEX volume, chain gas / activity, and large-wallet flows on one Health Index. Updated daily.

> Collapse the Dune sidebar. Dark mode recommended.

## What this answers in 5 seconds

> Is the energy + chain pulse Weak, Soft, Strong, or Hot — and which chain / token is driving it?

## How to read

| Zone | What you look at |
|------|------------------|
| **Crown** | Health Index counter + line |
| **Scoreboard** | Energy volume · Gas fees · Whale net 7d · Busiest chain |
| **Story \| Context** | Chain tx/gas · Top energy bars · Efficiency scatter |
| **Story** | Whale buy/sell/net (≥ $25k) |
| **Vault** | Glossary + daily pivot |

**Bands:** Weak 0–24 · Soft 25–49 · Strong 50–74 · Hot 75–100

**Formula**

```text
energy_score   = PERCENT_RANK(daily energy DEX volume USD)
activity_score = PERCENT_RANK(daily active senders)
fee_ease_score = 1 - PERCENT_RANK(daily avg gas gwei)
composite      = 0.40*energy + 0.30*activity + 0.30*fee_ease
health_index   = ROUND(100 * PERCENT_RANK(composite))
```

Colors live in the Dune chart UI only. SQL stays number-only. See [`docs/color-palette.md`](docs/color-palette.md).

## Repo map

| Path | Role |
|------|------|
| [`sql/`](sql/) | Live-synced DuneSQL |
| [`docs/`](docs/) | Architecture, sources, health-index, widget map |
| [`LICENSE`](LICENSE) | MIT |

## Queries (live)

| Query ID | Zone |
|----------|------|
| [8157021](https://dune.com/queries/8157021) | Health Index current |
| [8157001](https://dune.com/queries/8157001) | Health Index timeline |
| [8157003](https://dune.com/queries/8157003) | Scoreboard |
| [8157004](https://dune.com/queries/8157004) | Chain efficiency |
| [8157005](https://dune.com/queries/8157005) | Top energy tokens |
| [8157011](https://dune.com/queries/8157011) | Whale flows |
| [8157012](https://dune.com/queries/8157012) | Vault pivot |

Params: `date_range` (7d/30d/90d/All), `blockchain` (ethereum/optimism/arbitrum/all).

## Data spine

- Energy / commodities: `dex.trades` curated symbol registry
- Chain gas / tx: `gas.fees`
- Whale flows: same DEX universe, `amount_usd >= 25000`
- Distillates / residuals: no reliable on-chain coverage yet (documented in [`docs/sources-found-missing.md`](docs/sources-found-missing.md))

