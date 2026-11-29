# NFL setup backtest

**Thesis verdict:** 1 of 11 setup types clear the live gate (n_clv >= 100 with mean CLV above zero AND above the 95th percentile of the shuffled null's draw means, or n >= 100 with ATS > 53% and the bootstrap CI above 50%).

Types that almost never confirm (under 2% of their backtest firings): rest_edge.

CLV here is **opening CLV** (close minus open, signed toward the setup's side): the ceiling of what a Friday bettor gets. Backtest rows are **graded vs open** (ATS against the open when one exists, else the close). `clv_null` is the mean CLV of the same games with sides assigned at random -- it is ~0 for any data and decides nothing; `null p95` is the 95th percentile of those draw means and is the bar the gate actually uses. Rows with `verdict = weak` should trail `confirmed`; if they don't, the verdict rule is not earning its keep. `no data` counts games where the setup's source does not exist for that season; they are not firings and sit outside `n` and `confirmed %`.

| setup | verdict | n | no data | n_clv | confirmed % | ATS W-L-P | ATS % | CI lo | CI hi | CLV mean | CLV median | CLV null | null p95 | CLV t | beat close % | live |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| body_clock | confirmed | 204 | 0 | 148 | 87.2% | 95-104-5 | 47.7% | 41.2% | 54.3% | 0.11 | 0.00 | -0.01 | 0.24 | 0.8 | 45% | no |
| body_clock | weak | 30 | 0 | 21 | 87.2% | 14-16-0 | 46.7% | 30.0% | 66.7% | -0.21 | 0.00 | -0.01 | 0.40 | -0.8 | 33% | no |
| coverage_exploit | confirmed | 189 | 544 | 170 | 35.1% | 100-85-4 | 54.1% | 47.0% | 61.1% | -0.08 | -0.00 | 0.00 | 0.28 | -0.5 | 39% | no |
| coverage_exploit | killed | 349 | 544 | 300 | 35.1% | 167-173-9 | 49.1% | 44.1% | 54.1% | -0.00 | -0.00 | -0.00 | 0.19 | -0.0 | 36% | no |
| explosive_vs_soft_shell | confirmed | 130 | 0 | 19 | 28.0% | 68-58-4 | 54.0% | 45.2% | 61.9% | -0.89 | -1.00 | -0.01 | 0.79 | -2.0 | 26% | no |
| explosive_vs_soft_shell | killed | 335 | 0 | 71 | 28.0% | 178-153-4 | 53.8% | 48.6% | 59.2% | -0.03 | 0.00 | -0.00 | 0.23 | -0.2 | 38% | no |
| injury_cluster | confirmed | 93 | 0 | 87 | 11.8% | 45-48-0 | 48.4% | 38.7% | 58.1% | 1.20 | 0.50 | -0.02 | 0.52 | 4.1 | 53% | no |
| injury_cluster | weak | 698 | 0 | 629 | 11.8% | 366-311-21 | 54.1% | 50.2% | 57.9% | 0.64 | 0.50 | -0.00 | 0.13 | 8.4 | 53% | no |
| overreaction | confirmed | 580 | 4 | 528 | 97.5% | 283-293-4 | 49.1% | 45.1% | 53.3% | -0.34 | -0.00 | -0.00 | 0.15 | -3.9 | 27% | no |
| overreaction | killed | 15 | 4 | 14 | 97.5% | 9-6-0 | 60.0% | 33.3% | 86.7% | 0.54 | 0.25 | 0.01 | 0.75 | 1.1 | 50% | no |
| play_action_edge | confirmed | 25 | 1552 | 22 | 12.6% | 16-9-0 | 64.0% | 44.0% | 80.1% | 0.59 | 0.00 | 0.02 | 0.68 | 1.5 | 45% | no |
| play_action_edge | killed | 152 | 1552 | 125 | 12.6% | 76-69-7 | 52.4% | 44.1% | 60.0% | 0.01 | 0.00 | -0.00 | 0.20 | 0.1 | 35% | no |
| play_action_edge | weak | 22 | 1552 | 18 | 12.6% | 11-10-1 | 52.4% | 33.3% | 76.2% | 0.53 | -0.00 | 0.01 | 0.69 | 1.2 | 39% | no |
| pressure_mismatch | confirmed | 33 | 0 | 33 | 7.0% | 15-17-1 | 46.9% | 31.2% | 65.6% | -0.14 | 0.00 | 0.01 | 0.74 | -0.3 | 42% | no |
| pressure_mismatch | killed | 416 | 0 | 372 | 7.0% | 203-200-13 | 50.4% | 45.9% | 55.3% | 0.15 | 0.00 | -0.00 | 0.19 | 1.3 | 38% | no |
| pressure_mismatch | weak | 24 | 0 | 23 | 7.0% | 9-15-0 | 37.5% | 20.8% | 54.2% | -0.17 | 0.00 | 0.01 | 0.70 | -0.4 | 39% | no |
| proe_pace_clash | confirmed | 106 | 0 | 13 | 22.4% | 49-56-1 | 46.7% | 38.1% | 56.2% | 0.31 | 0.00 | 0.02 | 0.62 | 0.8 | 38% | no |
| proe_pace_clash | killed | 367 | 0 | 62 | 22.4% | 189-176-2 | 51.8% | 47.1% | 57.0% | 0.15 | 0.00 | 0.02 | 0.33 | 0.9 | 37% | no |
| qb_change | confirmed | 308 | 0 | 284 | 59.5% | 158-144-6 | 52.3% | 46.7% | 57.9% | 0.40 | 0.00 | 0.00 | 0.21 | 3.0 | 41% | yes |
| qb_change | killed | 210 | 0 | 185 | 59.5% | 102-103-5 | 49.8% | 43.4% | 56.6% | 0.08 | -0.00 | 0.00 | 0.24 | 0.6 | 42% | no |
| rest_edge | confirmed | 1 | 0 | 1 | 0.2% | 1-0-0 | 100.0% | 100.0% | 100.0% | 2.00 | 2.00 | 0.15 | 2.00 | — | 100% | no |
| rest_edge | weak | 579 | 0 | 520 | 0.2% | 290-279-10 | 51.0% | 46.9% | 55.4% | 0.25 | 0.00 | -0.00 | 0.13 | 3.1 | 44% | no |
| run_funnel | confirmed | 70 | 0 | 63 | 44.3% | 36-33-1 | 52.2% | 40.6% | 65.2% | -0.02 | 0.00 | -0.00 | 0.56 | -0.0 | 43% | no |
| run_funnel | killed | 83 | 0 | 70 | 44.3% | 37-43-3 | 46.2% | 36.2% | 57.5% | -0.21 | -0.00 | 0.00 | 0.24 | -1.4 | 29% | no |
| run_funnel | weak | 5 | 0 | 5 | 44.3% | 2-3-0 | 40.0% | 0.0% | 80.0% | 0.40 | -0.00 | -0.00 | 0.80 | 0.8 | 40% | no |

Any confirmed setup fired: n=1313 games, ATS 654-639-20, CLV mean -0.03 vs null -0.00.

## Confirmed rows by season

| setup | season | n | ATS % | CLV mean |
|---|---|---|---|---|
| body_clock | 2016 | 21 | 61.9% | 0.17 |
| body_clock | 2017 | 21 | 66.7% | -0.31 |
| body_clock | 2018 | 13 | 61.5% | 0.12 |
| body_clock | 2019 | 22 | 28.6% | -0.12 |
| body_clock | 2020 | 22 | 40.9% | -0.15 |
| body_clock | 2021 | 18 | 27.8% | -0.91 |
| body_clock | 2022 | 13 | 66.7% | 0.83 |
| body_clock | 2023 | 25 | 44.0% | 0.50 |
| body_clock | 2024 | 24 | 40.9% | 0.38 |
| body_clock | 2025 | 25 | 50.0% | 0.65 |
| coverage_exploit | 2018 | 23 | 45.5% | 1.10 |
| coverage_exploit | 2019 | 40 | 53.8% | -0.33 |
| coverage_exploit | 2020 | 19 | 57.9% | 0.81 |
| coverage_exploit | 2021 | 40 | 55.0% | -0.93 |
| coverage_exploit | 2022 | 33 | 58.1% | -0.20 |
| coverage_exploit | 2023 | 34 | 52.9% | 0.08 |
| explosive_vs_soft_shell | 2016 | 16 | 56.2% | — |
| explosive_vs_soft_shell | 2017 | 10 | 40.0% | — |
| explosive_vs_soft_shell | 2018 | 9 | 75.0% | — |
| explosive_vs_soft_shell | 2019 | 13 | 69.2% | — |
| explosive_vs_soft_shell | 2020 | 18 | 56.2% | — |
| explosive_vs_soft_shell | 2021 | 20 | 40.0% | — |
| explosive_vs_soft_shell | 2022 | 10 | 50.0% | — |
| explosive_vs_soft_shell | 2023 | 13 | 58.3% | — |
| explosive_vs_soft_shell | 2024 | 11 | 63.6% | -0.55 |
| explosive_vs_soft_shell | 2025 | 10 | 40.0% | -1.28 |
| injury_cluster | 2016 | 9 | 44.4% | 0.89 |
| injury_cluster | 2017 | 4 | 75.0% | -1.25 |
| injury_cluster | 2018 | 6 | 50.0% | 0.92 |
| injury_cluster | 2019 | 8 | 12.5% | 1.00 |
| injury_cluster | 2020 | 6 | 83.3% | 2.00 |
| injury_cluster | 2021 | 12 | 66.7% | 0.95 |
| injury_cluster | 2022 | 16 | 37.5% | 2.43 |
| injury_cluster | 2023 | 11 | 45.5% | 2.10 |
| injury_cluster | 2024 | 13 | 46.2% | 0.54 |
| injury_cluster | 2025 | 8 | 50.0% | 0.64 |
| overreaction | 2016 | 41 | 46.3% | -0.34 |
| overreaction | 2017 | 65 | 46.2% | -0.32 |
| overreaction | 2018 | 51 | 51.0% | -0.38 |
| overreaction | 2019 | 59 | 43.9% | -0.68 |
| overreaction | 2020 | 49 | 40.8% | -0.18 |
| overreaction | 2021 | 72 | 57.7% | -0.12 |
| overreaction | 2022 | 52 | 46.2% | 0.22 |
| overreaction | 2023 | 64 | 56.2% | -0.93 |
| overreaction | 2024 | 59 | 52.5% | -0.21 |
| overreaction | 2025 | 68 | 46.3% | -0.40 |
| play_action_edge | 2022 | 2 | 0.0% | 0.25 |
| play_action_edge | 2023 | 8 | 75.0% | 0.94 |
| play_action_edge | 2024 | 10 | 60.0% | 0.75 |
| play_action_edge | 2025 | 5 | 80.0% | -0.25 |
| pressure_mismatch | 2017 | 3 | 66.7% | -2.50 |
| pressure_mismatch | 2018 | 2 | 50.0% | 0.75 |
| pressure_mismatch | 2019 | 5 | 20.0% | -0.10 |
| pressure_mismatch | 2020 | 5 | 40.0% | -0.80 |
| pressure_mismatch | 2022 | 6 | 66.7% | 0.58 |
| pressure_mismatch | 2023 | 7 | 50.0% | 0.50 |
| pressure_mismatch | 2024 | 3 | 33.3% | -1.00 |
| pressure_mismatch | 2025 | 2 | 50.0% | 1.00 |
| proe_pace_clash | 2016 | 8 | 87.5% | — |
| proe_pace_clash | 2017 | 15 | 33.3% | — |
| proe_pace_clash | 2018 | 14 | 50.0% | — |
| proe_pace_clash | 2019 | 9 | 66.7% | — |
| proe_pace_clash | 2020 | 6 | 33.3% | — |
| proe_pace_clash | 2021 | 15 | 26.7% | — |
| proe_pace_clash | 2022 | 17 | 37.5% | — |
| proe_pace_clash | 2023 | 6 | 66.7% | — |
| proe_pace_clash | 2024 | 8 | 50.0% | 0.43 |
| proe_pace_clash | 2025 | 8 | 50.0% | 0.17 |
| qb_change | 2016 | 25 | 62.5% | 0.20 |
| qb_change | 2017 | 30 | 53.6% | -0.22 |
| qb_change | 2018 | 20 | 40.0% | 0.55 |
| qb_change | 2019 | 24 | 50.0% | 0.10 |
| qb_change | 2020 | 34 | 48.5% | 0.91 |
| qb_change | 2021 | 37 | 54.1% | 0.40 |
| qb_change | 2022 | 42 | 41.5% | 0.74 |
| qb_change | 2023 | 33 | 51.5% | 0.79 |
| qb_change | 2024 | 28 | 74.1% | 0.24 |
| qb_change | 2025 | 35 | 51.4% | 0.08 |
| rest_edge | 2020 | 1 | 100.0% | 2.00 |
| run_funnel | 2016 | 5 | 50.0% | 0.75 |
| run_funnel | 2017 | 3 | 66.7% | -1.50 |
| run_funnel | 2018 | 8 | 75.0% | 0.79 |
| run_funnel | 2019 | 9 | 66.7% | 0.28 |
| run_funnel | 2020 | 6 | 33.3% | -0.20 |
| run_funnel | 2021 | 12 | 50.0% | -0.96 |
| run_funnel | 2022 | 5 | 20.0% | 0.60 |
| run_funnel | 2023 | 8 | 75.0% | 0.64 |
| run_funnel | 2024 | 8 | 37.5% | -0.21 |
| run_funnel | 2025 | 6 | 33.3% | -0.67 |

## Live rows (this season, graded vs line at fire)

| setup | verdict | n | ATS W-L-P | CLV mean |
|---|---|---|---|---|
| any_confirmed | confirmed | 6 | 0-0-0 | — |
| body_clock | confirmed | 2 | 0-0-0 | — |
| explosive_vs_soft_shell | confirmed | 1 | 0-0-0 | — |
| explosive_vs_soft_shell | killed | 4 | 0-0-0 | — |
| injury_cluster | confirmed | 1 | 0-0-0 | — |
| injury_cluster | weak | 2 | 0-0-0 | — |
| overreaction | killed | 7 | 0-0-0 | — |
| play_action_edge | killed | 5 | 0-0-0 | — |
| pressure_mismatch | killed | 2 | 0-0-0 | — |
| proe_pace_clash | killed | 5 | 0-0-0 | — |
| qb_change | confirmed | 4 | 0-0-0 | — |
| qb_change | killed | 2 | 0-0-0 | — |
| rest_edge | weak | 6 | 0-0-0 | — |
| run_funnel | killed | 1 | 0-0-0 | — |
