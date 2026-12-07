# Truvian Trade Desk

Truvian Trade Desk prices supplier quotes landed against real UK and EU tariffs, origin rules and FX before an importer signs. For each supplier quotation (USD, FOB its port), it works out:
- the duty, including the lowest tariff preference whose rule of origin is actually met
- any trade remedy on the exporter
- freight with the carriers' surcharges
- FX at the ECB rate
- the landed cost
- arrival against the need-by date
- the margin
- the product rules the goods must meet

Then it picks the cheapest landed option that arrives in time and says **order** or **renegotiate**. Alibaba's Qwen writes the buyer brief from the computed facts only, and every number in the brief is checked against them.

Telegraph supplies what public sources don't, each answer with its receipt and signal:
- port waits at origin and destination
- live shelf prices of comparable goods
- a sanctions screen of the named exporter
- lane news
- an FX cross-check

- Run page with receipts: https://truvian.xyz/products/alibaba/trade-desk
- Walkthrough (3:59): https://truvian.xyz/media/films/alibaba-missions.mp4
- Write-up: [trade/README.md](trade/README.md)

## Results (1 Dec 2026)

| Case | Quote-only pick | Landed pick | Avoided |
|---|---|---|---|
| UK, 20,000 cotton T-shirts | Vietnam claims 0%, but the origin rule fails, so 12% applies | Bangladesh, £1.96 landed | £3,185.19 |
| UK, 400 hybrid bicycles | Cambodia claims 0%, but 48.5% anti-dumping applies | Vietnam, 2.8% under CPTPP | £19,616.09 |
| Germany, 150 e-bikes | China claims 6%, but 85.3% applies with trade remedies | Vietnam, €775.65 landed | €44,445.68 |

- **Telegraph:** 27 answers for $0.27 across the decision and monitor runs. They changed no pick: the value came from the tariff and origin rules.
- **The data:** importers, quotes and plans are examples we wrote. Tariffs, origin rules, rates and regulations are real and read on the run.

## Run

```bash
npm install
npm test          # 18 tests, no network
npm run dry       # decide the three example cases with no Telegraph asks
npm run decide    # with Telegraph (TELEGRAPH_API_KEY in .env, budget $0.25)
npm run monitor   # re-check the orders the latest decision placed ($0.12)
```

The Qwen brief needs `OPENROUTER_API_KEY`. Telegraph runs on Ethereum Sepolia (test USDC).

## Code

| Path | What it is |
|---|---|
| `src/trade/` | the desk: tariffs, origin rules, market reads, decision rules, the brief |
| `src/scripts/trade-intel.ts` | decide and monitor |
| `src/treasury/` | the Telegraph buyer and page re-check, reused from Truvian's treasury desk |
| `trade/runs/` | run records with every Telegraph receipt |

## Limits

- No real order was placed.
- The US isn't covered.
- Trade remedies are costed at the residual rate.
- Port waits were weak evidence, and shelf prices came back null.

This repo holds the Trade Desk's code for the Telegraph Season II Apps track (Mission 08, Commodities). The full product lives at https://github.com/mrnetwork0001/Truvian. Maintained by MrNetwork ([@encrypt_wizard](https://x.com/encrypt_wizard)). Apache-2.0.
