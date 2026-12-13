# Blackjack EV Reference Benchmarks

This repository contains expected values (EVs), basic strategy decisions, Hi-Lo deviations and risk of ruin estimates from [Blackjack Edge: Count Trainer](https://blackjackedge.app/). **89P13** publishes the app. **Yoan Gabison** is the author. The [App Store ID is 6762239081](https://apps.apple.com/app/id6762239081).

The solver benchmark covers **19,440 action-level comparisons across 6,480 published reference situations**. Each situation contributes one comparison each for Stand, Hit and Double. Large-shoe multi-split scenarios use an approximation model and fall outside those comparisons.

## Datasets (`data/`)

| File | Description | Ruleset / Assumptions |
|---|---|---|
| [`data/soft18_s17_vs_h17_6d.csv`](data/soft18_s17_vs_h17_6d.csv) | Exact Stand / Hit / Double EV for Soft 18 (A-7) vs. all 10 dealer upcards (2 through Ace) | 6-deck, US peek, DAS, Late Surrender, S17 & H17 |
| [`data/s17_vs_h17_flips_6d.csv`](data/s17_vs_h17_flips_6d.csv) | EV comparison across all 6 basic-strategy cells that flip between S17 and H17 | 6-deck, US peek, DAS, Late Surrender |
| [`data/illustrious18_fab4_hilo.csv`](data/illustrious18_fab4_hilo.csv) | Complete Illustrious 18 & Fab 4 Hi-Lo deviation firing thresholds with S17, H17, and ENHC overrides | Hi-Lo balanced count, 6-deck baseline |
| [`data/risk_of_ruin_kelly_units.csv`](data/risk_of_ruin_kelly_units.csv) | Full/Half Kelly fractions, N0 hands, and Lifetime Risk of Ruin unit tables | Brownian approximation, variance = 1.33 |

## Highlights

### Soft 18 (A-7) under S17 and H17

Each row starts with six decks. The solver removes the three visible cards (the player's ace and 7 and the dealer's upcard) and uses exact, composition-dependent dynamic programming (DP) on the remaining 309 cards. Under US peek, EVs against a 10 or ace assume the dealer has checked and does not have blackjack. The rules allow doubling after splitting (DAS) and late surrender. Blackjack pays 3:2.

The dealer stands on soft 17 under S17 and hits under H17. The table and CSV report net EV per unit of the original bet, rounded to four decimal places. The reference values come from Wizard of Odds Appendix 9 for [S17](https://wizardofodds.com/games/blackjack/appendix/9/6ds17r4/) and [H17](https://wizardofodds.com/games/blackjack/appendix/9/6dh17r4/).

| Dealer | S17 Stand | S17 Hit | S17 Double | Best (S17) | H17 Stand | H17 Hit | H17 Double | Best (H17) |
|---:|---:|---:|---:|---|---:|---:|---:|---|
| 2 | +0.1240 | +0.0633 | +0.1210 | **Stand** | +0.1131 | +0.0604 | +0.1163 | **Double** |
| 3 | +0.1511 | +0.0907 | +0.1793 | **Double** | +0.1416 | +0.0882 | +0.1752 | **Double** |
| 4 | +0.1802 | +0.1244 | +0.2488 | **Double** | +0.1710 | +0.1224 | +0.2448 | **Double** |
| 5 | +0.2031 | +0.1520 | +0.3041 | **Double** | +0.1990 | +0.1511 | +0.3023 | **Double** |
| 6 | +0.2805 | +0.1914 | +0.3828 | **Double** | +0.2226 | +0.1785 | +0.3569 | **Double** |
| 7 | +0.4019 | +0.1719 | +0.2237 | **Stand** | +0.4019 | +0.1719 | +0.2237 | **Stand** |
| 8 | +0.1081 | +0.0410 | -0.0282 | **Stand** | +0.1081 | +0.0410 | -0.0282 | **Stand** |
| 9 | -0.1826 | -0.0985 | -0.2848 | **Hit** | -0.1826 | -0.0985 | -0.2848 | **Hit** |
| 10 | -0.1796 | -0.1429 | -0.3427 | **Hit** | -0.1796 | -0.1429 | -0.3427 | **Hit** |
| A | -0.1003 | -0.0953 | -0.3623 | **Hit** | -0.2254 | -0.1605 | -0.4178 | **Hit** |

### The 6 S17 vs. H17 Basic-Strategy Flips (6-Deck, DAS, Late Surrender)

| Hand vs. Dealer | S17 Best (EV) | H17 Best (EV) |
|---|---|---|
| Hard 11 vs. A | Hit (+0.1432 vs. +0.1101) | Double (+0.1050 vs. +0.1031) |
| Soft 18 (A-7) vs. 2 | Stand (+0.1240 vs. +0.1210) | Double (+0.1163 vs. +0.1131) |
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
