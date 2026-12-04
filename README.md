# Energy & Chain On-Chain Pulse

**Live:** [dune.com/za_chain/energy-chain-on-chain-pulse](https://dune.com/za_chain/energy-chain-on-chain-pulse) · Dashboard ID `217228`

A daily Health Index for tokenized energy trading and chain activity. It asks one question: is the energy + chain pulse Weak, Soft, Strong, or Hot right now — and what is driving it?

## How to read

| Zone | What you look at |
|------|------------------|
| **Crown** | Health Index counter + line |
| **Scoreboard** | Energy volume · Gas fees · Whale net 7d · Busiest chain |
| **Story \| Context** | Chain tx/gas · Top energy bars · Efficiency scatter |
| **Story** | Whale buy/sell/net (≥ $25k) |
| **Vault** | Glossary + daily pivot |

**Bands:** Weak 0–24 · Soft 25–49 · Strong 50–74 · Hot 75–100

**Weights:** Energy 40% · Activity 30% · Fee ease 30%

## Formula

Each day is ranked inside the selected window, then blended:

```text
energy_score   = PERCENT_RANK(daily energy DEX volume USD)
activity_score = PERCENT_RANK(daily active senders)
fee_ease_score = 1 - PERCENT_RANK(daily avg gas gwei)
composite      = 0.40*energy + 0.30*activity + 0.30*fee_ease
health_index   = ROUND(100 * PERCENT_RANK(composite))
```

Whale flows (≥ $25k) show on the Scoreboard and Story panels. They sit beside the score — they are not in the weights.

## Caveats

- Energy / commodities come from `dex.trades` with a curated symbol registry.
- Chain gas and activity come from `gas.fees`.
- Distillates (gasoline, diesel, jet) and residuals (bunker, asphalt) still lack reliable on-chain coverage. See [`docs/sources-found-missing.md`](docs/sources-found-missing.md).

## Repo map

| Path | Role |
|------|------|
| [`sql/`](sql/) | Live-synced DuneSQL |
| [`docs/`](docs/) | Architecture, sources, health-index, widget map |
| [`LICENSE`](LICENSE) | MIT |

## Queries

| Query ID | Zone |
|----------|------|
| [8157021](https://dune.com/queries/8157021) | Health Index current |
| [8157001](https://dune.com/queries/8157001) | Health Index timeline |
| [8157003](https://dune.com/queries/8157003) | Scoreboard |
| [8157004](https://dune.com/queries/8157004) | Chain efficiency |
| [8157005](https://dune.com/queries/8157005) | Top energy tokens |
| [8157011](https://dune.com/queries/8157011) | Whale flows |
| [8157012](https://dune.com/queries/8157012) | Vault pivot |

Params: `date_range` (7d / 30d / 90d / All), `blockchain` (ethereum / optimism / arbitrum / all).

## Live platform status

The dashboard on Dune still runs. After the projects shipped, this account lost write access on Dune (plan / terms change), so later methodology cleanups in this repo could not be pushed back into the live queries or text widgets. Treat [`sql/`](sql/) and this README as the source of truth when they disagree with the live editor copy.
