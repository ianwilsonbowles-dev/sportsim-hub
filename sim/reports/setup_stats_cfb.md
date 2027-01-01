# CFB setup backtest

**Thesis verdict:** 2 of 9 setup types clear the live gate (n_clv >= 100 with mean CLV above zero AND above the 95th percentile of the shuffled null's draw means, or at least 100 decided bets with ATS > 53% and the bootstrap CI above 50%).

Types that almost never confirm (under 2% of their backtest firings): rest_edge.

CLV here is **opening CLV** (close minus open, signed toward the setup's side): the ceiling of what a Friday bettor gets. Backtest rows are **graded vs open**. Games without openers receive no ATS or CLV grade. `clv_null` is the mean CLV of the same games with sides assigned at random -- it is ~0 for any data and decides nothing; `null p95` is the 95th percentile of those draw means and is the bar the gate actually uses. Rows with `verdict = weak` should trail `confirmed`; if they don't, the verdict rule is not earning its keep. `no data` counts games where the setup's source does not exist for that season; they are not firings and sit outside `n` and `confirmed %`.

| setup | verdict | n | no data | n_clv | confirmed % | ATS W-L-P | ATS % | CI lo | CI hi | CLV mean | CLV median | CLV null | null p95 | CLV t | beat close % | live |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| altitude | confirmed | 228 | 0 | 105 | 100.0% | 51-48-6 | 51.5% | 41.4% | 62.6% | -0.39 | 0.00 | 0.01 | 0.44 | -1.5 | 33% | no |
| explosive_vs_soft_shell | confirmed | 309 | 0 | 272 | 21.4% | 126-145-1 | 46.5% | 40.6% | 52.0% | -0.04 | 0.00 | 0.00 | 0.30 | -0.2 | 44% | no |
| explosive_vs_soft_shell | killed | 1132 | 0 | 1009 | 21.4% | 491-511-7 | 49.0% | 46.0% | 52.2% | -0.15 | 0.00 | -0.00 | 0.13 | -1.8 | 43% | no |
| fcs_garbage | confirmed | 147 | 0 | 147 | 24.9% | 76-69-2 | 52.4% | 44.8% | 60.7% | -0.67 | -0.50 | 0.01 | 0.35 | -3.4 | 33% | no |
| fcs_garbage | weak | 444 | 0 | 444 | 24.9% | 230-207-7 | 52.6% | 47.8% | 57.2% | -0.25 | -0.12 | 0.00 | 0.23 | -1.7 | 36% | no |
| overreaction | confirmed | 1698 | 697 | 855 | 74.0% | 415-432-8 | 49.0% | 45.7% | 52.4% | -0.48 | -0.25 | -0.00 | 0.13 | -6.2 | 36% | no |
| overreaction | killed | 597 | 697 | 302 | 74.0% | 133-161-8 | 45.2% | 39.8% | 50.7% | -0.85 | -0.50 | 0.00 | 0.26 | -5.6 | 32% | no |
| proe_pace_clash | confirmed | 390 | 0 | 351 | 23.4% | 179-168-4 | 51.6% | 46.4% | 56.8% | 0.13 | 0.00 | -0.00 | 0.23 | 0.9 | 48% | no |
| proe_pace_clash | killed | 1279 | 0 | 1128 | 23.4% | 533-588-7 | 47.5% | 44.7% | 50.6% | 0.10 | -0.00 | -0.00 | 0.11 | 1.4 | 47% | no |
| rest_edge | confirmed | 19 | 0 | 11 | 1.1% | 3-8-0 | 27.3% | 0.0% | 54.5% | 0.64 | 0.50 | 0.00 | 0.73 | 1.4 | 55% | no |
| rest_edge | weak | 1679 | 0 | 890 | 1.1% | 448-434-8 | 50.8% | 47.4% | 54.0% | 0.34 | 0.50 | -0.00 | 0.12 | 4.7 | 52% | no |
| returning_production_gap | confirmed | 466 | 0 | 252 | 48.6% | 132-117-3 | 53.0% | 47.0% | 59.4% | 0.63 | 0.50 | 0.00 | 0.35 | 3.0 | 54% | yes |
| returning_production_gap | weak | 492 | 0 | 253 | 48.6% | 129-120-4 | 51.8% | 45.8% | 58.2% | 0.46 | 0.50 | 0.00 | 0.23 | 3.2 | 55% | no |
| talent_vs_results | confirmed | 947 | 831 | 454 | 30.6% | 228-217-9 | 51.2% | 46.5% | 55.5% | 0.23 | -0.00 | -0.00 | 0.18 | 2.1 | 48% | yes |
| talent_vs_results | killed | 1757 | 831 | 980 | 30.6% | 465-498-17 | 48.3% | 45.3% | 51.6% | -0.03 | -0.00 | -0.00 | 0.11 | -0.4 | 46% | no |
| talent_vs_results | weak | 386 | 831 | 183 | 30.6% | 99-84-0 | 54.1% | 47.5% | 61.2% | 0.31 | 0.50 | 0.01 | 0.33 | 1.6 | 53% | no |
| tempo_mismatch | confirmed | 757 | 0 | 652 | 52.1% | 314-332-6 | 48.6% | 44.9% | 52.6% | -0.04 | 0.00 | -0.00 | 0.15 | -0.4 | 44% | no |
| tempo_mismatch | weak | 697 | 0 | 607 | 52.1% | 304-294-9 | 50.8% | 46.7% | 54.7% | -0.24 | -0.25 | -0.00 | 0.17 | -2.3 | 40% | no |

Any confirmed setup fired: n=4180 games, ATS 1246-1258-32, CLV mean -0.06 vs null 0.00.

## Confirmed rows by season

| setup | season | n | ATS % | CLV mean |
|---|---|---|---|---|
| altitude | 2014 | 20 | 37.5% | -1.16 |
| altitude | 2015 | 20 | 50.0% | -0.19 |
| altitude | 2016 | 24 | 62.5% | -0.20 |
| altitude | 2017 | 21 | 33.3% | -0.94 |
| altitude | 2018 | 17 | 33.3% | -0.17 |
| altitude | 2019 | 17 | 40.0% | 0.00 |
| altitude | 2020 | 14 | — | — |
| altitude | 2021 | 19 | 50.0% | 0.00 |
| altitude | 2022 | 17 | 50.0% | 0.00 |
| altitude | 2023 | 18 | 55.6% | -1.99 |
| altitude | 2024 | 24 | 55.6% | 0.48 |
| altitude | 2025 | 17 | 66.7% | 0.42 |
| explosive_vs_soft_shell | 2014 | 29 | 55.2% | -0.24 |
| explosive_vs_soft_shell | 2015 | 24 | 45.8% | -0.64 |
| explosive_vs_soft_shell | 2016 | 29 | 64.3% | -1.25 |
| explosive_vs_soft_shell | 2017 | 35 | 41.2% | -0.59 |
| explosive_vs_soft_shell | 2018 | 25 | 54.2% | 0.85 |
| explosive_vs_soft_shell | 2019 | 16 | 31.2% | 0.08 |
| explosive_vs_soft_shell | 2020 | 18 | — | — |
| explosive_vs_soft_shell | 2021 | 27 | 38.5% | 0.77 |
| explosive_vs_soft_shell | 2022 | 21 | 50.0% | 0.89 |
| explosive_vs_soft_shell | 2023 | 29 | 48.3% | -0.34 |
| explosive_vs_soft_shell | 2024 | 21 | 47.4% | 0.47 |
| explosive_vs_soft_shell | 2025 | 35 | 27.3% | 0.26 |
| fcs_garbage | 2014 | 20 | 47.4% | -1.06 |
| fcs_garbage | 2015 | 13 | 75.0% | -0.19 |
| fcs_garbage | 2016 | 11 | 72.7% | -1.50 |
| fcs_garbage | 2017 | 10 | 50.0% | -0.90 |
| fcs_garbage | 2018 | 18 | 33.3% | -1.28 |
| fcs_garbage | 2019 | 11 | 45.5% | -0.59 |
| fcs_garbage | 2021 | 1 | 100.0% | 0.00 |
| fcs_garbage | 2022 | 2 | 50.0% | 0.75 |
| fcs_garbage | 2023 | 19 | 57.9% | -0.72 |
| fcs_garbage | 2024 | 18 | 33.3% | 0.17 |
| fcs_garbage | 2025 | 24 | 62.5% | -0.43 |
| overreaction | 2014 | 154 | 35.3% | -0.77 |
| overreaction | 2015 | 148 | 41.6% | -0.35 |
| overreaction | 2016 | 74 | 41.0% | -0.76 |
| overreaction | 2017 | 154 | 56.0% | -0.17 |
| overreaction | 2018 | 156 | 50.0% | -0.64 |
| overreaction | 2019 | 156 | 50.0% | -0.83 |
| overreaction | 2020 | 116 | — | — |
| overreaction | 2021 | 162 | 46.7% | 0.18 |
| overreaction | 2022 | 151 | 57.1% | 0.50 |
| overreaction | 2023 | 170 | 49.1% | -0.58 |
| overreaction | 2024 | 127 | 50.0% | -0.46 |
| overreaction | 2025 | 130 | 56.2% | -0.31 |
| proe_pace_clash | 2014 | 31 | 48.3% | -0.23 |
| proe_pace_clash | 2015 | 46 | 45.5% | -0.04 |
| proe_pace_clash | 2016 | 28 | 42.3% | -0.34 |
| proe_pace_clash | 2017 | 29 | 40.7% | 0.28 |
| proe_pace_clash | 2018 | 21 | 40.0% | 1.02 |
| proe_pace_clash | 2019 | 39 | 64.1% | -0.31 |
| proe_pace_clash | 2020 | 25 | — | — |
| proe_pace_clash | 2021 | 26 | 42.3% | 1.24 |
| proe_pace_clash | 2022 | 35 | 55.9% | -0.10 |
| proe_pace_clash | 2023 | 33 | 43.8% | 0.52 |
| proe_pace_clash | 2024 | 41 | 63.2% | 0.30 |
| proe_pace_clash | 2025 | 36 | 68.8% | -0.29 |
| rest_edge | 2015 | 1 | — | — |
| rest_edge | 2017 | 2 | 0.0% | 0.50 |
| rest_edge | 2019 | 2 | 50.0% | 2.00 |
| rest_edge | 2020 | 4 | — | — |
| rest_edge | 2022 | 1 | — | — |
| rest_edge | 2023 | 1 | — | — |
| rest_edge | 2024 | 5 | 20.0% | 0.80 |
| rest_edge | 2025 | 3 | 33.3% | -0.50 |
| returning_production_gap | 2014 | 42 | 60.0% | 2.36 |
| returning_production_gap | 2015 | 35 | 66.7% | 0.31 |
| returning_production_gap | 2016 | 29 | 53.8% | 0.92 |
| returning_production_gap | 2017 | 35 | 78.6% | 1.07 |
| returning_production_gap | 2018 | 43 | 42.9% | 0.79 |
| returning_production_gap | 2019 | 45 | 52.4% | 1.48 |
| returning_production_gap | 2020 | 12 | — | — |
| returning_production_gap | 2021 | 34 | 66.7% | 0.00 |
| returning_production_gap | 2022 | 48 | 16.7% | 0.83 |
| returning_production_gap | 2023 | 58 | 56.0% | 0.15 |
| returning_production_gap | 2024 | 43 | 53.7% | -0.07 |
| returning_production_gap | 2025 | 42 | 40.5% | 0.52 |
| talent_vs_results | 2016 | 84 | 62.5% | 0.20 |
| talent_vs_results | 2017 | 100 | 51.1% | 0.43 |
| talent_vs_results | 2018 | 99 | 41.7% | -0.04 |
| talent_vs_results | 2019 | 94 | 54.5% | 0.53 |
| talent_vs_results | 2020 | 93 | — | — |
| talent_vs_results | 2021 | 92 | 66.7% | -0.17 |
| talent_vs_results | 2022 | 95 | 80.0% | -0.10 |
| talent_vs_results | 2023 | 87 | 51.5% | -0.30 |
| talent_vs_results | 2024 | 97 | 50.0% | 0.53 |
| talent_vs_results | 2025 | 106 | 48.6% | 0.29 |
| tempo_mismatch | 2014 | 86 | 51.3% | 0.01 |
| tempo_mismatch | 2015 | 57 | 38.2% | -1.22 |
| tempo_mismatch | 2016 | 87 | 51.8% | 0.06 |
| tempo_mismatch | 2017 | 81 | 54.1% | 0.27 |
| tempo_mismatch | 2018 | 71 | 52.3% | 0.05 |
| tempo_mismatch | 2019 | 49 | 38.3% | 0.37 |
| tempo_mismatch | 2020 | 54 | — | — |
| tempo_mismatch | 2021 | 59 | 39.7% | -0.15 |
| tempo_mismatch | 2022 | 48 | 51.2% | 0.22 |
| tempo_mismatch | 2023 | 52 | 48.9% | 0.10 |
| tempo_mismatch | 2024 | 65 | 49.1% | -0.01 |
| tempo_mismatch | 2025 | 48 | 55.8% | -0.22 |

## Live rows (this season, graded vs line at fire)

| setup | verdict | n | ATS W-L-P | CLV mean |
|---|---|---|---|---|
| altitude | confirmed | 22 | 17-3-0 | 0.57 |
| any_confirmed | confirmed | 344 | 175-137-6 | 0.10 |
| explosive_vs_soft_shell | confirmed | 27 | 13-12-1 | 0.20 |
| explosive_vs_soft_shell | killed | 82 | 35-33-0 | 0.09 |
| fcs_garbage | confirmed | 11 | 6-5-0 | 0.20 |
| fcs_garbage | weak | 43 | 26-17-0 | 0.37 |
| lookahead | confirmed | 71 | 41-30-0 | 0.13 |
| lookahead | weak | 2 | 0-1-1 | 1.88 |
| overreaction | confirmed | 149 | 78-62-4 | -0.08 |
| overreaction | killed | 27 | 9-16-0 | -0.16 |
| proe_pace_clash | confirmed | 33 | 16-16-0 | 0.23 |
| proe_pace_clash | killed | 100 | 42-48-1 | 0.20 |
| rest_edge | confirmed | 4 | 2-2-0 | -0.12 |
| rest_edge | weak | 111 | 52-41-4 | -0.11 |
| returning_production_gap | confirmed | 38 | 12-11-0 | -0.52 |
| returning_production_gap | weak | 18 | 3-7-0 | 0.03 |
| talent_vs_results | confirmed | 34 | 12-15-1 | 0.58 |
| talent_vs_results | killed | 155 | 72-76-7 | -0.12 |
| talent_vs_results | weak | 38 | 11-14-1 | -0.42 |
| tempo_mismatch | confirmed | 49 | 19-20-0 | -0.01 |
| tempo_mismatch | weak | 47 | 18-18-0 | 0.33 |
