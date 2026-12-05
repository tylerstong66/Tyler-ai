# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **388** · Settled: **374** · Pending: **14**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-04T09:40:53.972092+00:00 (UTC).

Brier is the sum over outcomes (range 0–2); lower Brier and log loss are better.
Accuracy uses the highest-probability outcome. Two-way ties at 50% select home; NFL three-way ties in probability use home, away, tie order.

Uncertainty unit: Eastern scheduled game date. CIs require at least 5 blocks.

## First-100-enrolled checkpoint

Status: **preserved**. This is separate from the cumulative 100-settlement flag.
Selected: 100 / 100; settled among selected: 100; pending among selected: 0.
First 100 by recorded_at in UTC, then game_id; never by outcome, price or settlement order.
[Preserved checkpoint review](checkpoints/first_100_enrolled/REVIEW.md). Later games do not change this window.

## All decisive games — conditional two-way scores

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 374 | 52 | 0.4882 | 0.6813 | 56.4% | 0.4785 to 0.4976 | 0.6715 to 0.6908 | 51.0% to 61.4% |
| fixed_elo | 374 | 52 | 0.4896 | 0.6840 | 55.3% | 0.4631 to 0.5158 | 0.6553 to 0.7121 | 49.7% to 60.6% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 374 | 52 | 0.4882 | 0.6813 | 56.4% | 0.4785 to 0.4976 | 0.6715 to 0.6908 | 51.0% to 61.4% |
| fixed_elo | 374 | 52 | 0.4896 | 0.6840 | 55.3% | 0.4631 to 0.5158 | 0.6553 to 0.7121 | 49.7% to 60.6% |
| market | 374 | 52 | 0.4725 | 0.6650 | 58.0% | 0.4531 to 0.4904 | 0.6448 to 0.6838 | 53.2% to 62.9% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 374 | 52 | -0.0014 | -0.0183 to 0.0153 | -0.0027 | -0.0214 to 0.0161 | 1.1 pp | -0.2 pp to 2.4 pp |
| market | 374 | 52 | 0.0157 | 0.0058 to 0.0265 | 0.0163 | 0.0057 to 0.0281 | -1.6 pp | -6.2 pp to 3.1 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 374 | 39.1% | 65.3% | 3.8% | 96.5% |
| fixed_elo | 374 | 22.7% | 86.1% | 10.6% | 55.1% |
| market | 374 | 28.2% | 78.2% | 8.1% | 68.4% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 361 | 52.0% | 49.9% | 44.7% to 55.0% |
| model | 60%–80% | 11 | 62.1% | 72.7% | 43.4% to 90.3% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 23 | 34.2% | 26.1% | 12.5% to 46.5% |
| fixed_elo | 40%–60% | 206 | 51.5% | 45.6% | 39.0% to 52.5% |
| fixed_elo | 60%–80% | 141 | 67.3% | 61.7% | 53.5% to 69.3% |
| fixed_elo | 80%–100% | 4 | 83.7% | 50.0% | 15.0% to 85.0% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 29 | 35.7% | 41.4% | 25.5% to 59.3% |
| market (paired only) | 40%–60% | 256 | 51.1% | 44.5% | 38.6% to 50.7% |
| market (paired only) | 60%–80% | 89 | 66.1% | 70.8% | 60.6% to 79.2% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261205T014740892112Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
