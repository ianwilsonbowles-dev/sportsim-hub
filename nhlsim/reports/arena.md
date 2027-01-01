# NHL arena — walk-forward 2013-14 to 2021-22 (lined games)

Protocol `69e0d6e0a5f28ac4`. Every contender scored on the identical games.

Coverage: a season counts as lined at 90%+ of its played games. Partly lined, scored but not counted as covered: 2022-23 (342 of 1400 games, 24%). Seasons with no closing lines contribute nothing.

| season | played | lined & scored | share |
|---|---:|---:|---:|
| 2013-14 | 1323 | 1322 | 99.9% |
| 2014-15 | 1319 | 1319 | 100.0% |
| 2015-16 | 1321 | 1321 | 100.0% |
| 2016-17 | 1317 | 1317 | 100.0% |
| 2017-18 | 1355 | 1354 | 99.9% |
| 2018-19 | 1358 | 1358 | 100.0% |
| 2019-20 | 1212 | 1211 | 99.9% |
| 2020-21 | 952 | 952 | 100.0% |
| 2021-22 | 1401 | 1401 | 100.0% |
| 2022-23 | 1400 | 342 | 24.4% |
| 2023-24 | 1400 | 0 | 0.0% |
| 2024-25 | 1398 | 0 | 0.0% |
| 2025-26 | 1394 | 0 | 0.0% |

## Goal margin (11897 games)
| contender | rmse | mae | su_acc |
|---|---:|---:|---:|
| xgb_b 🏆 | 2.384 | 1.989 | 59.2% |
| market | 2.384 | 1.988 | 59.3% |
| ridge | 2.392 | 2.001 | 58.8% |
| xgb_a | 2.395 | 2.008 | 58.4% |
| adaboost | 2.401 | 2.024 | 58.2% |
| knn | 2.403 | 2.026 | 58.0% |
| elo | 2.404 | 2.021 | 57.7% |
| lgbm | 2.417 | 2.016 | 57.1% |

## Total goals (11897 games)
| contender | rmse | mae |
|---|---:|---:|
| market 🏆 | 2.234 | 1.794 |
| xgb_b | 2.235 | 1.790 |
| xgb_a | 2.240 | 1.798 |
| ridge | 2.241 | 1.798 |
| adaboost | 2.245 | 1.804 |
| knn | 2.251 | 1.804 |
| lgbm | 2.263 | 1.812 |

## Winner (11897 games)
| contender | brier | log_loss | su_acc |
|---|---:|---:|---:|
| xgb_b 🏆 | 0.2378 | 0.6681 | 59.2% |
| market | 0.2378 | 0.6682 | 59.3% |
| ridge | 0.2390 | 0.6708 | 58.8% |
| logistic | 0.2393 | 0.6714 | 58.6% |
| xgb_a | 0.2393 | 0.6713 | 58.4% |
| knn | 0.2406 | 0.6741 | 58.0% |
| adaboost | 0.2407 | 0.6742 | 58.2% |
| elo | 0.2410 | 0.6747 | 57.7% |
| lgbm | 0.2427 | 0.6785 | 57.1% |

## Goal-model calibration (lined games, pushes out)

P(over) Brier: xgb_a 0.2501 (10916 games) · market 0.2488 (10899 games)

| bin | xgb_a P(over) | actual | n |
|---:|---:|---:|---:|
| 1 | 0.428 | 0.467 | 2184 |
| 2 | 0.461 | 0.497 | 2183 |
| 3 | 0.482 | 0.490 | 2183 |
| 4 | 0.504 | 0.514 | 2183 |
| 5 | 0.551 | 0.532 | 2183 |

Puck line, margin model `empirical_ratio` (walk-forward: ratio for season S from seasons before S; 10562 of 10562 games): Brier 0.2257 · ECE 0.0223 (Poisson on the same games: Brier 0.2265 · ECE 0.0341). Development folds. 5 puck line(s) left out: sign contradicts the moneyline favourite (diag_line_flags).

| bin | xgb_a P(home covers PL) | actual | n |
|---:|---:|---:|---:|
| 1 | 0.275 | 0.306 | 2113 |
| 2 | 0.321 | 0.342 | 2113 |
| 3 | 0.371 | 0.377 | 2112 |
| 4 | 0.556 | 0.545 | 2112 |
| 5 | 0.720 | 0.694 | 2112 |

| bin | Poisson P(home covers PL) | actual | n |
|---:|---:|---:|---:|
| 1 | 0.267 | 0.310 | 2113 |
| 2 | 0.311 | 0.340 | 2113 |
| 3 | 0.358 | 0.378 | 2112 |
| 4 | 0.558 | 0.543 | 2112 |
| 5 | 0.734 | 0.695 | 2112 |

## Starting goalie: train rule x serving condition (11897 games, diagnostic)

History is built with `HIST_STARTER_RULE = "rested_no1"` (the row marked *shipped*); the projection is `rested_no1`. test = which starter the scored rows' goalie features use: `actual` is what a forecast frozen on confirmed starters resembles, `proj` one frozen before the starter is known. Same trainer, same folds, same games as above. Training on `actual` reads who started from each historical game's own box score, as a stand-in for a starter confirmed before puck drop; it is not a claim that every start was known in advance.

xgb_a:

| train | test | margin RMSE | margin MAE | total RMSE | total MAE | Brier | log loss |
|---|---|---:|---:|---:|---:|---:|---:|
| actual | actual | 2.3948 | 2.0087 | 2.2402 | 1.7980 | 0.23932 | 0.67135 |
| actual | proj | 2.3951 | 2.0088 | 2.2405 | 1.7980 | 0.23933 | 0.67137 |
| proj *(shipped)* | actual | 2.3952 | 2.0088 | 2.2400 | 1.7980 | 0.23937 | 0.67146 |
| proj *(shipped)* | proj | 2.3950 | 2.0083 | 2.2405 | 1.7983 | 0.23930 | 0.67131 |

- test=actual, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0005 [-0.0014, +0.0005]; total RMSE +0.0002 [-0.0004, +0.0008]; Brier -0.0001 [-0.0002, +0.0001]; log loss -0.0001 [-0.0004, +0.0002]
- test=proj, train=actual minus train=proj (95% paired bootstrap): margin RMSE +0.0001 [-0.0007, +0.0009]; total RMSE -0.0000 [-0.0006, +0.0006]; Brier +0.0000 [-0.0001, +0.0002]; log loss +0.0001 [-0.0002, +0.0003]

xgb_b:

| train | test | margin RMSE | margin MAE | total RMSE | total MAE | Brier | log loss |
|---|---|---:|---:|---:|---:|---:|---:|
| actual | actual | 2.3837 | 1.9885 | 2.2349 | 1.7902 | 0.23772 | 0.66807 |
| actual | proj | 2.3837 | 1.9886 | 2.2348 | 1.7901 | 0.23773 | 0.66807 |
| proj *(shipped)* | actual | 2.3842 | 1.9891 | 2.2348 | 1.7901 | 0.23779 | 0.66822 |
| proj *(shipped)* | proj | 2.3840 | 1.9889 | 2.2348 | 1.7901 | 0.23776 | 0.66814 |

- test=actual, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0005 [-0.0011, +0.0002]; total RMSE +0.0001 [-0.0002, +0.0004]; Brier -0.0001 [-0.0002, +0.0000]; log loss -0.0001 [-0.0004, +0.0001]
- test=proj, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0002 [-0.0008, +0.0005]; total RMSE +0.0000 [-0.0003, +0.0003]; Brier -0.0000 [-0.0001, +0.0001]; log loss -0.0001 [-0.0003, +0.0002]

Every interval above contains zero: on these folds the training rule makes no measurable difference to accuracy. Development folds; the closing line is still the contender to beat.

> The closing line holds a belt. Model disagreements with the market are a second opinion, not an edge.
