# NHL arena — walk-forward 2013-14 to 2021-22 (lined games)

Protocol `604d4a34521666e8`. Every contender scored on the identical games.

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
| xgb_b 🏆 | 2.384 | 1.988 | 59.3% |
| market | 2.384 | 1.988 | 59.3% |
| ridge | 2.391 | 2.000 | 58.7% |
| xgb_a | 2.395 | 2.009 | 58.3% |
| adaboost | 2.402 | 2.023 | 58.0% |
| knn | 2.403 | 2.027 | 57.9% |
| elo | 2.406 | 2.006 | 57.7% |
| lgbm | 2.414 | 2.014 | 57.8% |

## Total goals (11897 games)
| contender | rmse | mae |
|---|---:|---:|
| market 🏆 | 2.234 | 1.794 |
| xgb_b | 2.235 | 1.790 |
| xgb_a | 2.240 | 1.798 |
| ridge | 2.241 | 1.798 |
| adaboost | 2.246 | 1.805 |
| knn | 2.252 | 1.804 |
| lgbm | 2.264 | 1.812 |

## Winner (11897 games)
| contender | brier | log_loss | su_acc |
|---|---:|---:|---:|
| xgb_b 🏆 | 0.2377 | 0.6680 | 59.3% |
| market | 0.2378 | 0.6682 | 59.3% |
| ridge | 0.2389 | 0.6706 | 58.7% |
| logistic | 0.2392 | 0.6712 | 58.9% |
| xgb_a | 0.2393 | 0.6713 | 58.3% |
| adaboost | 0.2407 | 0.6743 | 58.0% |
| knn | 0.2408 | 0.6745 | 57.9% |
| elo | 0.2410 | 0.6747 | 57.7% |
| lgbm | 0.2422 | 0.6775 | 57.8% |

## Goal-model calibration (lined games, pushes out)

P(over) Brier: xgb_a 0.2501 · market 0.2488

| bin | xgb_a P(over) | actual | n |
|---:|---:|---:|---:|
| 1 | 0.428 | 0.465 | 2184 |
| 2 | 0.460 | 0.504 | 2183 |
| 3 | 0.481 | 0.492 | 2183 |
| 4 | 0.504 | 0.497 | 2183 |
| 5 | 0.551 | 0.541 | 2183 |

Puck line, margin model `empirical_ratio` (walk-forward: ratio for season S from seasons before S; 10562 of 10562 games): Brier 0.2257 · ECE 0.0224 (Poisson on the same games: Brier 0.2265 · ECE 0.0351). Development folds. 5 puck line(s) left out: sign contradicts the moneyline favourite (diag_line_flags).

| bin | xgb_a P(home covers PL) | actual | n |
|---:|---:|---:|---:|
| 1 | 0.275 | 0.309 | 2113 |
| 2 | 0.321 | 0.332 | 2113 |
| 3 | 0.370 | 0.385 | 2112 |
| 4 | 0.556 | 0.543 | 2112 |
| 5 | 0.720 | 0.697 | 2112 |

| bin | Poisson P(home covers PL) | actual | n |
|---:|---:|---:|---:|
| 1 | 0.267 | 0.305 | 2113 |
| 2 | 0.311 | 0.335 | 2113 |
| 3 | 0.357 | 0.385 | 2112 |
| 4 | 0.558 | 0.544 | 2112 |
| 5 | 0.734 | 0.696 | 2112 |

## Starting goalie: train rule x serving condition (11897 games, diagnostic)

History is built with `HIST_STARTER_RULE = "actual"` (the row marked *shipped*); the projection is `rested_no1`. test = which starter the scored rows' goalie features use: `actual` is what a forecast frozen on confirmed starters resembles, `proj` one frozen before the starter is known. Same trainer, same folds, same games as above. Training on `actual` reads who started from each historical game's own box score, as a stand-in for a starter confirmed before puck drop; it is not a claim that every start was known in advance.

xgb_a:

| train | test | margin RMSE | margin MAE | total RMSE | total MAE | Brier | log loss |
|---|---|---:|---:|---:|---:|---:|---:|
| actual *(shipped)* | actual | 2.3948 | 2.0086 | 2.2400 | 1.7978 | 0.23931 | 0.67132 |
| actual *(shipped)* | proj | 2.3952 | 2.0087 | 2.2404 | 1.7979 | 0.23932 | 0.67134 |
| proj | actual | 2.3957 | 2.0092 | 2.2396 | 1.7975 | 0.23943 | 0.67158 |
| proj | proj | 2.3956 | 2.0088 | 2.2400 | 1.7978 | 0.23937 | 0.67146 |

- test=actual, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0009 [-0.0018, +0.0001]; total RMSE +0.0004 [-0.0003, +0.0012]; Brier -0.0001 [-0.0003, +0.0000]; log loss -0.0003 [-0.0006, +0.0000]
- test=proj, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0004 [-0.0011, +0.0004]; total RMSE +0.0003 [-0.0003, +0.0011]; Brier -0.0001 [-0.0002, +0.0001]; log loss -0.0001 [-0.0004, +0.0001]

xgb_b:

| train | test | margin RMSE | margin MAE | total RMSE | total MAE | Brier | log loss |
|---|---|---:|---:|---:|---:|---:|---:|
| actual *(shipped)* | actual | 2.3837 | 1.9885 | 2.2350 | 1.7902 | 0.23771 | 0.66805 |
| actual *(shipped)* | proj | 2.3837 | 1.9885 | 2.2351 | 1.7902 | 0.23771 | 0.66804 |
| proj | actual | 2.3839 | 1.9887 | 2.2349 | 1.7903 | 0.23774 | 0.66810 |
| proj | proj | 2.3838 | 1.9887 | 2.2349 | 1.7903 | 0.23772 | 0.66806 |

- test=actual, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0002 [-0.0006, +0.0002]; total RMSE +0.0001 [-0.0004, +0.0006]; Brier -0.0000 [-0.0001, +0.0000]; log loss -0.0001 [-0.0002, +0.0001]
- test=proj, train=actual minus train=proj (95% paired bootstrap): margin RMSE -0.0001 [-0.0004, +0.0002]; total RMSE +0.0002 [-0.0003, +0.0007]; Brier -0.0000 [-0.0001, +0.0000]; log loss -0.0000 [-0.0001, +0.0001]

Every interval above contains zero: on these folds the training rule makes no measurable difference to accuracy. Development folds; the closing line is still the contender to beat.

> The closing line holds a belt. Model disagreements with the market are a second opinion, not an edge.
