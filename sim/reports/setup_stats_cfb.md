# CFB setup backtest

**Thesis verdict:** 2 of 10 setup types clear the live gate (n_clv >= 100 with mean CLV above zero AND above the 95th percentile of the shuffled null's draw means, or n >= 100 with ATS > 53% and the bootstrap CI above 50%).

Types that almost never confirm (under 2% of their backtest firings): rest_edge.

CLV here is **opening CLV** (close minus open, signed toward the setup's side): the ceiling of what a Friday bettor gets. Backtest rows are **graded vs open** (ATS against the open when one exists, else the close). `clv_null` is the mean CLV of the same games with sides assigned at random -- it is ~0 for any data and decides nothing; `null p95` is the 95th percentile of those draw means and is the bar the gate actually uses. Rows with `verdict = weak` should trail `confirmed`; if they don't, the verdict rule is not earning its keep. `no data` counts games where the setup's source does not exist for that season; they are not firings and sit outside `n` and `confirmed %`.

| setup | verdict | n | no data | n_clv | confirmed % | ATS W-L-P | ATS % | CI lo | CI hi | CLV mean | CLV median | CLV null | null p95 | CLV t | beat close % | live |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| altitude | confirmed | 283 | 0 | 241 | 100.0% | 148-125-9 | 54.2% | 48.7% | 59.7% | 0.28 | 0.00 | -0.01 | 0.29 | 1.6 | 47% | no |
| explosive_vs_soft_shell | confirmed | 309 | 0 | 272 | 21.4% | 141-156-2 | 47.5% | 42.1% | 53.2% | -0.04 | 0.00 | -0.00 | 0.30 | -0.2 | 44% | no |
| explosive_vs_soft_shell | killed | 1132 | 0 | 1011 | 21.4% | 541-559-7 | 49.2% | 46.0% | 52.3% | -0.16 | 0.00 | 0.00 | 0.14 | -1.9 | 43% | no |
| fcs_garbage | confirmed | 293 | 0 | 245 | 23.9% | 142-145-5 | 49.5% | 43.9% | 55.4% | -0.77 | -0.50 | 0.01 | 0.28 | -5.0 | 30% | no |
| fcs_garbage | weak | 935 | 0 | 761 | 23.9% | 478-439-15 | 52.1% | 48.7% | 55.4% | -0.21 | -0.00 | 0.00 | 0.17 | -2.1 | 36% | no |
| lookahead | confirmed | 1246 | 0 | 1103 | 95.7% | 610-613-21 | 49.9% | 46.9% | 52.7% | -0.21 | -0.00 | 0.00 | 0.12 | -3.0 | 40% | no |
| lookahead | weak | 56 | 0 | 53 | 95.7% | 24-31-1 | 43.6% | 30.9% | 56.4% | -0.45 | -0.50 | 0.00 | 0.73 | -1.1 | 32% | no |
| overreaction | confirmed | 1664 | 707 | 1519 | 73.9% | 822-798-21 | 50.7% | 48.1% | 53.2% | -0.45 | -0.25 | 0.00 | 0.11 | -7.1 | 37% | no |
| overreaction | killed | 587 | 707 | 521 | 73.9% | 253-308-15 | 45.1% | 40.8% | 49.2% | -0.72 | -0.50 | -0.00 | 0.18 | -6.8 | 34% | no |
| proe_pace_clash | confirmed | 390 | 0 | 351 | 23.4% | 195-183-4 | 51.6% | 46.8% | 56.6% | 0.13 | 0.00 | 0.01 | 0.23 | 0.9 | 48% | no |
| proe_pace_clash | killed | 1278 | 0 | 1129 | 23.4% | 585-645-8 | 47.6% | 44.5% | 50.6% | 0.10 | -0.00 | -0.00 | 0.12 | 1.4 | 47% | no |
| rest_edge | confirmed | 19 | 0 | 12 | 1.1% | 7-9-1 | 43.8% | 18.8% | 68.8% | 0.62 | 0.50 | 0.01 | 0.71 | 1.5 | 58% | no |
| rest_edge | weak | 1679 | 0 | 1443 | 1.1% | 829-805-21 | 50.7% | 48.4% | 53.1% | 0.37 | 0.50 | -0.00 | 0.10 | 6.4 | 52% | no |
| returning_production_gap | confirmed | 439 | 0 | 417 | 49.4% | 227-197-8 | 53.5% | 48.8% | 58.5% | 0.61 | 0.50 | 0.00 | 0.26 | 4.2 | 54% | yes |
| returning_production_gap | weak | 450 | 0 | 430 | 49.4% | 248-189-8 | 56.8% | 52.4% | 61.3% | 0.41 | 0.50 | 0.00 | 0.18 | 3.6 | 53% | no |
| talent_vs_results | confirmed | 1011 | 831 | 846 | 30.9% | 508-462-20 | 52.4% | 49.0% | 55.5% | 0.22 | -0.00 | 0.00 | 0.14 | 2.6 | 47% | yes |
| talent_vs_results | killed | 1834 | 831 | 1677 | 30.9% | 877-892-27 | 49.6% | 47.2% | 52.0% | -0.14 | -0.00 | 0.00 | 0.09 | -2.4 | 42% | no |
| talent_vs_results | weak | 426 | 831 | 350 | 30.9% | 226-187-4 | 54.7% | 49.9% | 59.6% | 0.22 | 0.00 | -0.00 | 0.22 | 1.6 | 50% | no |
| tempo_mismatch | confirmed | 757 | 0 | 653 | 52.1% | 351-371-9 | 48.6% | 44.7% | 52.4% | -0.04 | 0.00 | -0.00 | 0.17 | -0.4 | 44% | no |
| tempo_mismatch | weak | 697 | 0 | 610 | 52.1% | 338-327-9 | 50.8% | 46.9% | 54.4% | -0.24 | -0.25 | 0.00 | 0.17 | -2.3 | 40% | no |

Any confirmed setup fired: n=4954 games, ATS 2436-2355-80, CLV mean -0.08 vs null -0.00.

## Confirmed rows by season

| setup | season | n | ATS % | CLV mean |
|---|---|---|---|---|
| altitude | 2014 | 23 | 52.2% | 0.46 |
| altitude | 2015 | 28 | 46.4% | 0.31 |
| altitude | 2016 | 26 | 65.2% | 1.79 |
| altitude | 2017 | 24 | 52.2% | 0.45 |
| altitude | 2018 | 22 | 45.5% | 0.95 |
| altitude | 2019 | 21 | 55.0% | 0.34 |
| altitude | 2020 | 18 | 66.7% | — |
| altitude | 2021 | 21 | 57.1% | -0.04 |
| altitude | 2022 | 26 | 38.5% | -0.48 |
| altitude | 2023 | 21 | 52.4% | -1.92 |
| altitude | 2024 | 28 | 58.3% | 0.38 |
| altitude | 2025 | 25 | 66.7% | 0.68 |
| explosive_vs_soft_shell | 2014 | 29 | 55.2% | -0.24 |
| explosive_vs_soft_shell | 2015 | 24 | 45.8% | -0.64 |
| explosive_vs_soft_shell | 2016 | 29 | 64.3% | -1.25 |
| explosive_vs_soft_shell | 2017 | 35 | 41.2% | -0.59 |
| explosive_vs_soft_shell | 2018 | 25 | 52.0% | 0.85 |
| explosive_vs_soft_shell | 2019 | 16 | 31.2% | 0.08 |
| explosive_vs_soft_shell | 2020 | 18 | 54.5% | — |
| explosive_vs_soft_shell | 2021 | 27 | 40.7% | 0.77 |
| explosive_vs_soft_shell | 2022 | 21 | 50.0% | 0.89 |
| explosive_vs_soft_shell | 2023 | 29 | 48.3% | -0.34 |
| explosive_vs_soft_shell | 2024 | 21 | 52.4% | 0.47 |
| explosive_vs_soft_shell | 2025 | 35 | 36.4% | 0.26 |
| fcs_garbage | 2014 | 27 | 52.0% | -0.98 |
| fcs_garbage | 2015 | 24 | 59.1% | -1.33 |
| fcs_garbage | 2016 | 26 | 53.8% | -1.20 |
| fcs_garbage | 2017 | 22 | 40.9% | -1.32 |
| fcs_garbage | 2018 | 35 | 41.2% | -0.58 |
| fcs_garbage | 2019 | 28 | 40.7% | -0.87 |
| fcs_garbage | 2020 | 19 | 47.4% | — |
| fcs_garbage | 2021 | 20 | 55.0% | -0.44 |
| fcs_garbage | 2022 | 24 | 41.7% | -0.59 |
| fcs_garbage | 2023 | 23 | 65.2% | -0.72 |
| fcs_garbage | 2024 | 18 | 33.3% | 0.17 |
| fcs_garbage | 2025 | 27 | 63.0% | -0.43 |
| lookahead | 2014 | 107 | 52.8% | 0.10 |
| lookahead | 2015 | 101 | 53.1% | 0.19 |
| lookahead | 2016 | 105 | 57.1% | -0.59 |
| lookahead | 2017 | 109 | 52.9% | -0.35 |
| lookahead | 2018 | 115 | 45.9% | -0.45 |
| lookahead | 2019 | 111 | 45.9% | -0.47 |
| lookahead | 2020 | 71 | 54.3% | — |
| lookahead | 2021 | 102 | 40.6% | -0.15 |
| lookahead | 2022 | 102 | 48.5% | -0.18 |
| lookahead | 2023 | 122 | 54.5% | -0.13 |
| lookahead | 2024 | 102 | 50.5% | 0.06 |
| lookahead | 2025 | 99 | 42.9% | -0.23 |
| overreaction | 2014 | 150 | 41.5% | -0.79 |
| overreaction | 2015 | 149 | 50.7% | -0.23 |
| overreaction | 2016 | 75 | 50.7% | -0.64 |
| overreaction | 2017 | 151 | 52.7% | -0.41 |
| overreaction | 2018 | 154 | 53.3% | -0.26 |
| overreaction | 2019 | 156 | 51.6% | -0.55 |
| overreaction | 2020 | 89 | 48.6% | — |
| overreaction | 2021 | 162 | 47.2% | -0.50 |
| overreaction | 2022 | 151 | 55.8% | -0.26 |
| overreaction | 2023 | 170 | 50.0% | -0.58 |
| overreaction | 2024 | 127 | 50.0% | -0.45 |
| overreaction | 2025 | 130 | 56.6% | -0.31 |
| proe_pace_clash | 2014 | 31 | 48.3% | -0.23 |
| proe_pace_clash | 2015 | 46 | 45.5% | -0.04 |
| proe_pace_clash | 2016 | 28 | 42.3% | -0.34 |
| proe_pace_clash | 2017 | 29 | 41.4% | 0.28 |
| proe_pace_clash | 2018 | 21 | 40.0% | 1.02 |
| proe_pace_clash | 2019 | 39 | 64.1% | -0.31 |
| proe_pace_clash | 2020 | 25 | 54.5% | — |
| proe_pace_clash | 2021 | 26 | 42.3% | 1.24 |
| proe_pace_clash | 2022 | 35 | 54.3% | -0.10 |
| proe_pace_clash | 2023 | 33 | 45.5% | 0.52 |
| proe_pace_clash | 2024 | 41 | 62.5% | 0.30 |
| proe_pace_clash | 2025 | 36 | 65.7% | -0.29 |
| rest_edge | 2015 | 1 | — | — |
| rest_edge | 2017 | 2 | 0.0% | 0.50 |
| rest_edge | 2019 | 2 | 50.0% | 2.00 |
| rest_edge | 2020 | 4 | 66.7% | — |
| rest_edge | 2022 | 1 | 100.0% | — |
| rest_edge | 2023 | 1 | 100.0% | — |
| rest_edge | 2024 | 5 | 20.0% | 0.80 |
| rest_edge | 2025 | 3 | 33.3% | -0.50 |
| returning_production_gap | 2014 | 40 | 55.0% | 1.22 |
| returning_production_gap | 2015 | 32 | 71.0% | 0.47 |
| returning_production_gap | 2016 | 26 | 50.0% | 0.56 |
| returning_production_gap | 2017 | 31 | 63.3% | 1.09 |
| returning_production_gap | 2018 | 35 | 59.4% | 0.26 |
| returning_production_gap | 2019 | 41 | 56.1% | 1.35 |
| returning_production_gap | 2020 | 12 | 50.0% | — |
| returning_production_gap | 2021 | 33 | 45.5% | 0.30 |
| returning_production_gap | 2022 | 46 | 48.8% | 1.14 |
| returning_production_gap | 2023 | 58 | 52.6% | 0.09 |
| returning_production_gap | 2024 | 43 | 53.7% | -0.07 |
| returning_production_gap | 2025 | 42 | 40.5% | 0.52 |
| talent_vs_results | 2015 | 94 | 51.1% | 0.21 |
| talent_vs_results | 2016 | 79 | 65.3% | 0.46 |
| talent_vs_results | 2017 | 99 | 48.9% | 0.33 |
| talent_vs_results | 2018 | 92 | 50.6% | 0.23 |
| talent_vs_results | 2019 | 88 | 50.0% | 0.43 |
| talent_vs_results | 2020 | 93 | 58.5% | — |
| talent_vs_results | 2021 | 99 | 51.5% | -0.09 |
| talent_vs_results | 2022 | 91 | 48.9% | 0.19 |
| talent_vs_results | 2023 | 83 | 48.8% | -0.22 |
| talent_vs_results | 2024 | 100 | 53.7% | 0.46 |
| talent_vs_results | 2025 | 93 | 51.1% | 0.26 |
| tempo_mismatch | 2014 | 86 | 51.3% | 0.01 |
| tempo_mismatch | 2015 | 57 | 38.2% | -1.22 |
| tempo_mismatch | 2016 | 87 | 52.3% | 0.06 |
| tempo_mismatch | 2017 | 81 | 53.8% | 0.27 |
| tempo_mismatch | 2018 | 71 | 51.5% | 0.01 |
| tempo_mismatch | 2019 | 49 | 38.8% | 0.37 |
| tempo_mismatch | 2020 | 54 | 46.5% | — |
| tempo_mismatch | 2021 | 59 | 39.0% | -0.15 |
| tempo_mismatch | 2022 | 48 | 52.2% | 0.22 |
| tempo_mismatch | 2023 | 52 | 49.0% | 0.10 |
| tempo_mismatch | 2024 | 65 | 51.6% | -0.01 |
| tempo_mismatch | 2025 | 48 | 53.2% | -0.22 |

## Live rows (this season, graded vs line at fire)

| setup | verdict | n | ATS W-L-P | CLV mean |
|---|---|---|---|---|
| altitude | confirmed | 2 | 0-0-0 | — |
| any_confirmed | confirmed | 82 | 10-15-0 | 0.29 |
| explosive_vs_soft_shell | confirmed | 4 | 0-1-0 | -1.25 |
| explosive_vs_soft_shell | killed | 24 | 3-1-0 | 0.38 |
| fcs_garbage | confirmed | 4 | 1-0-0 | 0.00 |
| fcs_garbage | weak | 17 | 5-6-0 | 0.82 |
| lookahead | confirmed | 12 | 3-5-0 | 0.91 |
| overreaction | confirmed | 9 | 3-0-0 | 0.92 |
| overreaction | killed | 16 | 4-3-0 | -0.50 |
| proe_pace_clash | confirmed | 10 | 1-4-0 | 0.35 |
| proe_pace_clash | killed | 18 | 1-3-0 | 0.25 |
| rest_edge | weak | 21 | 3-3-0 | 0.54 |
| returning_production_gap | confirmed | 38 | 7-5-0 | -0.40 |
| returning_production_gap | weak | 18 | 2-2-0 | 0.25 |
| talent_vs_results | confirmed | 22 | 3-5-0 | 0.12 |
| talent_vs_results | weak | 17 | 3-3-0 | 0.12 |
| tempo_mismatch | confirmed | 20 | 1-1-0 | 0.38 |
| tempo_mismatch | weak | 24 | 3-3-0 | -0.17 |
