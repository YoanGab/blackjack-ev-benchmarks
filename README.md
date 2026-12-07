# Blackjack EV Reference Benchmarks

Verified combinatorial blackjack expected-value (EV), basic-strategy, deviation, and bankroll Risk of Ruin reference datasets exported from the **[Blackjack Edge: Count Trainer](https://blackjackedge.app/)** solver (developed by Yoan Gabison, [Apple App Store ID 6762239081](https://apps.apple.com/app/id6762239081), free interactive browser demo at [play.blackjackedge.app](https://play.blackjackedge.app/)).

Every EV value is computed on a 6-deck US-peek, Double After Split (DAS), Late Surrender baseline (3:2 blackjack payout) and cross-validated against 19,440 published probability reference cells.

## Datasets (`data/`)

| File | Description | Ruleset / Assumptions |
|---|---|---|
| [`data/soft18_s17_vs_h17_6d.csv`](data/soft18_s17_vs_h17_6d.csv) | Exact Stand / Hit / Double EV for Soft 18 (A-7) vs. all 10 dealer upcards (2 through Ace) | 6-deck, US peek, DAS, Late Surrender, S17 & H17 |
| [`data/s17_vs_h17_flips_6d.csv`](data/s17_vs_h17_flips_6d.csv) | Exact EV comparison across all 6 basic-strategy cells that flip between S17 and H17 | 6-deck, US peek, DAS, Late Surrender |
| [`data/illustrious18_fab4_hilo.csv`](data/illustrious18_fab4_hilo.csv) | Complete Illustrious 18 & Fab 4 Hi-Lo deviation firing thresholds with S17, H17, and ENHC overrides | Hi-Lo balanced count, 6-deck baseline |
| [`data/risk_of_ruin_kelly_units.csv`](data/risk_of_ruin_kelly_units.csv) | Full/Half Kelly fractions, N0 hands, and Lifetime Risk of Ruin unit tables | Brownian approximation, variance = 1.33 |

## Highlights

### Soft 18 (A-7): S17 vs. H17 Exact EV (6-Deck, DAS, Late Surrender)

| Dealer | S17 Stand | S17 Hit | S17 Double | Best (S17) | H17 Stand | H17 Hit | H17 Double | Best (H17) |
|---:|---:|---:|---:|---|---:|---:|---:|---|
| 2 | +0.1207 | +0.0623 | +0.1185 | **Stand** | +0.1094 | +0.0594 | +0.1137 | **Double** |
| 3 | +0.1475 | +0.0900 | +0.1773 | **Double** | +0.1376 | +0.0875 | +0.1731 | **Double** |
| 4 | +0.1768 | +0.1198 | +0.2396 | **Double** | +0.1673 | +0.1178 | +0.2355 | **Double** |
| 5 | +0.2029 | +0.1509 | +0.3018 | **Double** | +0.1985 | +0.1499 | +0.2999 | **Double** |
| 6 | +0.2833 | +0.1904 | +0.3808 | **Double** | +0.2232 | +0.1772 | +0.3545 | **Double** |
| 7 | +0.4002 | +0.1710 | +0.2200 | **Stand** | +0.4002 | +0.1710 | +0.2200 | **Stand** |
| 8 | +0.1052 | +0.0392 | -0.0322 | **Stand** | +0.1052 | +0.0392 | -0.0322 | **Stand** |
| 9 | -0.1835 | -0.1009 | -0.2893 | **Hit** | -0.1835 | -0.1009 | -0.2893 | **Hit** |
| 10 | -0.1760 | -0.1424 | -0.3439 | **Hit** | -0.1760 | -0.1424 | -0.3439 | **Hit** |
| A | -0.1006 | -0.0930 | -0.3621 | **Hit** | -0.2252 | -0.1576 | -0.4165 | **Hit** |

### The 6 Exact S17 vs. H17 Basic-Strategy Flips (6-Deck, DAS, Late Surrender)

| Hand vs. Dealer | S17 Best (EV) | H17 Best (EV) |
|---|---|---|
| Hard 11 vs. A | Hit (+0.1432 vs. +0.1101) | Double (+0.1050 vs. +0.1031) |
| Soft 18 (A-7) vs. 2 | Stand (+0.1207 vs. +0.1185) | Double (+0.1137 vs. +0.1094) |
| Soft 19 (A-8) vs. 6 | Stand (+0.4959 vs. +0.4790) | Double (+0.4604 vs. +0.4528) |
| Hard 15 vs. A | Hit (-0.4800 vs. -0.5000) | Surrender (-0.5000 vs. -0.5067) |
| Hard 17 vs. A | Stand (-0.4779 vs. -0.5000) | Surrender (-0.5000 vs. -0.5146) |
| Pair 8-8 vs. A | Split (-0.3650 vs. -0.5000) | Surrender (-0.5000 vs. -0.5146) |

## Try Live Remaining-Shoe EV

- **Free browser trainer**: [play.blackjackedge.app](https://play.blackjackedge.app/) (no download, no sign-up)
- **iOS app (iPhone & iPad)**: [Blackjack Edge: Count Trainer](https://apps.apple.com/app/id6762239081) (Apple App Store ID `6762239081`, Free tier $0 with zero ads; optional Pro Lifetime $49.99 or Pro Annual $29.99/yr with 7-day trial for eligible new subscribers; iOS and Web only)
- **Full educational guides (EN & FR)**:
  - [Blackjack Basic Strategy & Soft 18 EV](https://blackjackedge.app/guides/blackjack-basic-strategy)
  - [Illustrious 18 & Fab 4 Deviations](https://blackjackedge.app/guides/illustrious-18-deviations)
  - [S17 vs. H17 Exact Strategy Flips](https://blackjackedge.app/guides/s17-vs-h17-blackjack)
  - [True Count Conversion](https://blackjackedge.app/guides/true-count-conversion)
  - [Bankroll, Kelly Criterion & Risk of Ruin](https://blackjackedge.app/guides/blackjack-bankroll-risk-of-ruin)

## License

MIT License. Educational math reference only; not gambling advice.
