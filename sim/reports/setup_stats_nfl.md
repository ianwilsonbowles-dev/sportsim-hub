# NFL setup backtest

**Thesis verdict:** 0 of 9 setup types clear the live gate (n_clv >= 100 with mean CLV above zero AND above the 95th percentile of the shuffled null's draw means, or at least 100 decided bets with ATS > 53% and the bootstrap CI above 50%).

Types that almost never confirm (under 2% of their backtest firings): injury_cluster, rest_edge.

CLV here is **opening CLV** (close minus open, signed toward the setup's side): the ceiling of what a Friday bettor gets. Backtest rows are **graded vs open**. Games without openers receive no ATS or CLV grade. `clv_null` is the mean CLV of the same games with sides assigned at random -- it is ~0 for any data and decides nothing; `null p95` is the 95th percentile of those draw means and is the bar the gate actually uses. Rows with `verdict = weak` should trail `confirmed`; if they don't, the verdict rule is not earning its keep. `no data` counts games where the setup's source does not exist for that season; they are not firings and sit outside `n` and `confirmed %`.

| setup | verdict | n | no data | n_clv | confirmed % | ATS W-L-P | ATS % | CI lo | CI hi | CLV mean | CLV median | CLV null | null p95 | CLV t | beat close % | live |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| body_clock | confirmed | 204 | 0 | 204 | 87.2% | 92-104-8 | 46.9% | 39.8% | 53.6% | 0.01 | 0.00 | 0.00 | 0.19 | 0.1 | 40% | no |
| body_clock | weak | 30 | 0 | 30 | 87.2% | 13-17-0 | 43.3% | 26.7% | 60.1% | -0.35 | 0.00 | -0.01 | 0.42 | -1.4 | 33% | no |
| coverage_exploit | confirmed | 155 | 816 | 155 | 35.1% | 83-69-3 | 54.6% | 46.7% | 62.5% | -0.15 | -0.00 | 0.00 | 0.29 | -0.9 | 38% | no |
| coverage_exploit | killed | 287 | 816 | 287 | 35.1% | 140-139-8 | 50.2% | 44.4% | 55.9% | -0.01 | -0.00 | 0.00 | 0.19 | -0.1 | 34% | no |
| explosive_vs_soft_shell | confirmed | 130 | 0 | 20 | 28.0% | 10-10-0 | 50.0% | 30.0% | 70.0% | -0.72 | -0.75 | -0.02 | 0.72 | -1.6 | 30% | no |
| explosive_vs_soft_shell | killed | 334 | 0 | 76 | 28.0% | 43-31-2 | 58.1% | 47.3% | 68.9% | -0.05 | 0.00 | -0.01 | 0.23 | -0.3 | 38% | no |
| injury_cluster | weak | 724 | 0 | 724 | 0.0% | 358-349-17 | 50.6% | 46.7% | 54.2% | 0.18 | -0.00 | 0.00 | 0.11 | 2.6 | 41% | no |
| overreaction | confirmed | 576 | 8 | 576 | 98.0% | 281-290-5 | 49.2% | 45.4% | 53.4% | -0.37 | 0.00 | 0.00 | 0.14 | -4.4 | 27% | no |
| overreaction | killed | 12 | 8 | 12 | 98.0% | 7-4-1 | 63.6% | 36.4% | 90.9% | 0.04 | -0.00 | -0.00 | 0.54 | 0.1 | 42% | no |
| play_action_edge | confirmed | 25 | 1552 | 25 | 12.3% | 15-10-0 | 60.0% | 40.0% | 80.0% | 0.40 | 0.00 | -0.00 | 0.68 | 1.0 | 44% | no |
| play_action_edge | killed | 156 | 1552 | 156 | 12.3% | 81-68-7 | 54.4% | 46.3% | 62.4% | -0.06 | 0.00 | -0.00 | 0.22 | -0.4 | 33% | no |
| play_action_edge | weak | 22 | 1552 | 22 | 12.3% | 11-10-1 | 52.4% | 28.6% | 76.2% | 0.45 | -0.00 | 0.01 | 0.55 | 1.3 | 36% | no |
| pressure_mismatch | confirmed | 30 | 0 | 30 | 6.4% | 14-15-1 | 48.3% | 31.0% | 65.5% | 0.05 | -0.00 | 0.01 | 0.82 | 0.1 | 43% | no |
| pressure_mismatch | killed | 418 | 0 | 418 | 6.4% | 205-201-12 | 50.5% | 45.6% | 55.2% | 0.12 | -0.00 | 0.00 | 0.19 | 1.0 | 38% | no |
| pressure_mismatch | weak | 24 | 0 | 24 | 6.4% | 9-15-0 | 37.5% | 16.7% | 58.3% | -0.19 | 0.00 | -0.01 | 0.60 | -0.5 | 38% | no |
| proe_pace_clash | confirmed | 106 | 0 | 15 | 22.4% | 8-7-0 | 53.3% | 26.7% | 80.0% | 0.07 | 0.00 | -0.00 | 0.67 | 0.2 | 33% | no |
| proe_pace_clash | killed | 367 | 0 | 70 | 22.4% | 32-37-1 | 46.4% | 33.3% | 58.0% | 0.11 | 0.00 | -0.01 | 0.26 | 0.7 | 36% | no |
| rest_edge | confirmed | 1 | 0 | 1 | 0.2% | 1-0-0 | 100.0% | 100.0% | 100.0% | 2.00 | 2.00 | 0.15 | 2.00 | — | 100% | no |
| rest_edge | weak | 579 | 0 | 579 | 0.2% | 290-278-11 | 51.1% | 46.8% | 54.9% | 0.27 | 0.00 | 0.00 | 0.13 | 3.6 | 44% | no |
| run_funnel | confirmed | 70 | 0 | 70 | 44.3% | 36-33-1 | 52.2% | 40.6% | 65.2% | -0.01 | -0.00 | -0.00 | 0.52 | -0.0 | 43% | no |
| run_funnel | killed | 83 | 0 | 83 | 44.3% | 37-43-3 | 46.2% | 33.8% | 56.2% | -0.16 | -0.00 | -0.00 | 0.25 | -1.0 | 30% | no |
| run_funnel | weak | 5 | 0 | 5 | 44.3% | 2-3-0 | 40.0% | 0.0% | 80.0% | 0.40 | -0.00 | -0.00 | 0.80 | 0.8 | 40% | no |

Any confirmed setup fired: n=1089 games, ATS 465-458-15, CLV mean -0.21 vs null 0.00.

## Confirmed rows by season

| setup | season | n | ATS % | CLV mean |
|---|---|---|---|---|
| body_clock | 2016 | 21 | 60.0% | 0.07 |
| body_clock | 2017 | 21 | 66.7% | -0.36 |
| body_clock | 2018 | 13 | 61.5% | 0.12 |
| body_clock | 2019 | 22 | 28.6% | -0.07 |
| body_clock | 2020 | 22 | 38.1% | -0.25 |
| body_clock | 2021 | 18 | 22.2% | -1.03 |
| body_clock | 2022 | 13 | 66.7% | 0.50 |
| body_clock | 2023 | 25 | 45.8% | 0.46 |
| body_clock | 2024 | 24 | 40.9% | 0.15 |
| body_clock | 2025 | 25 | 50.0% | 0.44 |
| coverage_exploit | 2018 | 23 | 47.8% | 1.04 |
| coverage_exploit | 2019 | 40 | 53.8% | -0.38 |
| coverage_exploit | 2020 | 19 | 57.9% | 0.50 |
| coverage_exploit | 2021 | 40 | 55.0% | -0.81 |
| coverage_exploit | 2022 | 33 | 58.1% | -0.30 |
| explosive_vs_soft_shell | 2016 | 16 | — | — |
| explosive_vs_soft_shell | 2017 | 10 | — | — |
| explosive_vs_soft_shell | 2018 | 9 | — | — |
| explosive_vs_soft_shell | 2019 | 13 | — | — |
| explosive_vs_soft_shell | 2020 | 18 | — | — |
| explosive_vs_soft_shell | 2021 | 20 | — | — |
| explosive_vs_soft_shell | 2022 | 10 | — | — |
| explosive_vs_soft_shell | 2023 | 13 | — | — |
| explosive_vs_soft_shell | 2024 | 11 | 60.0% | -0.55 |
| explosive_vs_soft_shell | 2025 | 10 | 40.0% | -0.90 |
| overreaction | 2016 | 41 | 46.3% | -0.49 |
| overreaction | 2017 | 63 | 44.4% | -0.54 |
| overreaction | 2018 | 50 | 52.0% | -0.31 |
| overreaction | 2019 | 59 | 44.8% | -0.73 |
| overreaction | 2020 | 49 | 40.8% | -0.14 |
| overreaction | 2021 | 72 | 57.7% | -0.09 |
| overreaction | 2022 | 51 | 46.0% | 0.19 |
| overreaction | 2023 | 64 | 55.6% | -0.94 |
| overreaction | 2024 | 59 | 52.5% | -0.24 |
| overreaction | 2025 | 68 | 47.8% | -0.33 |
| play_action_edge | 2022 | 2 | 0.0% | 0.25 |
| play_action_edge | 2023 | 8 | 75.0% | 0.94 |
| play_action_edge | 2024 | 10 | 50.0% | 0.10 |
| play_action_edge | 2025 | 5 | 80.0% | 0.20 |
| pressure_mismatch | 2017 | 3 | 66.7% | -2.50 |
| pressure_mismatch | 2018 | 2 | 50.0% | 0.75 |
| pressure_mismatch | 2019 | 4 | 25.0% | 0.00 |
| pressure_mismatch | 2020 | 4 | 50.0% | -1.25 |
| pressure_mismatch | 2022 | 6 | 66.7% | 0.58 |
| pressure_mismatch | 2023 | 6 | 40.0% | 1.67 |
| pressure_mismatch | 2024 | 3 | 33.3% | -1.00 |
| pressure_mismatch | 2025 | 2 | 50.0% | 1.00 |
| proe_pace_clash | 2016 | 8 | — | — |
| proe_pace_clash | 2017 | 15 | — | — |
| proe_pace_clash | 2018 | 14 | — | — |
| proe_pace_clash | 2019 | 9 | — | — |
| proe_pace_clash | 2020 | 6 | — | — |
| proe_pace_clash | 2021 | 15 | — | — |
| proe_pace_clash | 2022 | 17 | — | — |
| proe_pace_clash | 2023 | 6 | — | — |
| proe_pace_clash | 2024 | 8 | 57.1% | 0.43 |
| proe_pace_clash | 2025 | 8 | 50.0% | -0.25 |
| rest_edge | 2020 | 1 | 100.0% | 2.00 |
| run_funnel | 2016 | 5 | 50.0% | 0.70 |
| run_funnel | 2017 | 3 | 66.7% | 0.17 |
| run_funnel | 2018 | 8 | 75.0% | 0.44 |
| run_funnel | 2019 | 9 | 66.7% | 0.28 |
| run_funnel | 2020 | 6 | 33.3% | -0.42 |
| run_funnel | 2021 | 12 | 50.0% | -0.96 |
| run_funnel | 2022 | 5 | 20.0% | 0.60 |
| run_funnel | 2023 | 8 | 75.0% | 0.56 |
| run_funnel | 2024 | 8 | 37.5% | 0.00 |
| run_funnel | 2025 | 6 | 33.3% | -0.67 |

## Live rows (this season, graded vs line at fire)

| setup | verdict | n | ATS W-L-P | CLV mean |
|---|---|---|---|---|
| any_confirmed | confirmed | 96 | 45-42-1 | 0.05 |
| body_clock | confirmed | 14 | 8-4-0 | -0.62 |
| body_clock | weak | 1 | 0-1-0 | -0.50 |
| explosive_vs_soft_shell | confirmed | 6 | 1-4-0 | -1.20 |
| explosive_vs_soft_shell | killed | 40 | 24-13-1 | 0.16 |
| injury_cluster | confirmed | 5 | 3-2-0 | 0.30 |
| injury_cluster | weak | 43 | 24-19-0 | -0.06 |
| overreaction | confirmed | 51 | 25-23-0 | 0.21 |
| overreaction | killed | 3 | 2-1-0 | 0.00 |
| play_action_edge | confirmed | 1 | 0-1-0 | 0.50 |
| play_action_edge | killed | 41 | 23-13-3 | 0.13 |
| pressure_mismatch | confirmed | 3 | 1-1-0 | -0.25 |
| pressure_mismatch | killed | 36 | 21-14-0 | 0.36 |
| pressure_mismatch | weak | 1 | 0-1-0 | 0.00 |
| proe_pace_clash | confirmed | 3 | 0-3-0 | -0.83 |
| proe_pace_clash | killed | 37 | 22-13-0 | -0.14 |
| qb_change | confirmed | 22 | 10-10-1 | 0.10 |
| qb_change | killed | 23 | 10-11-0 | -0.19 |
| rest_edge | weak | 67 | 33-32-0 | 0.30 |
| run_funnel | confirmed | 9 | 6-2-0 | 0.88 |
| run_funnel | killed | 9 | 1-8-0 | -0.61 |
