# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **399** · Settled: **391** · Pending: **8**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-07T00:14:02.962410+00:00 (UTC).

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
| model | 391 | 55 | 0.4859 | 0.6789 | 57.5% | 0.4754 to 0.4958 | 0.6684 to 0.6889 | 52.0% to 62.9% |
| fixed_elo | 391 | 55 | 0.4837 | 0.6776 | 56.8% | 0.4549 to 0.5109 | 0.6468 to 0.7068 | 50.9% to 62.4% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 391 | 55 | 0.4859 | 0.6789 | 57.5% | 0.4754 to 0.4958 | 0.6684 to 0.6889 | 52.0% to 62.9% |
| fixed_elo | 391 | 55 | 0.4837 | 0.6776 | 56.8% | 0.4549 to 0.5109 | 0.6468 to 0.7068 | 50.9% to 62.4% |
| market | 391 | 55 | 0.4676 | 0.6599 | 59.3% | 0.4467 to 0.4865 | 0.6381 to 0.6799 | 54.1% to 64.6% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 391 | 55 | 0.0021 | -0.0153 to 0.0203 | 0.0013 | -0.0177 to 0.0213 | 0.8 pp | -0.5 pp to 2.1 pp |
| market | 391 | 55 | 0.0182 | 0.0077 to 0.0293 | 0.0191 | 0.0078 to 0.0309 | -1.8 pp | -6.2 pp to 2.7 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 391 | 39.1% | 65.3% | 3.8% | 96.4% |
| fixed_elo | 391 | 22.7% | 86.1% | 10.7% | 54.5% |
| market | 391 | 25.9% | 78.2% | 8.2% | 67.8% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 377 | 51.9% | 50.1% | 45.1% to 55.2% |
| model | 60%–80% | 12 | 62.3% | 75.0% | 46.8% to 91.1% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 26 | 34.0% | 23.1% | 11.0% to 42.1% |
| fixed_elo | 40%–60% | 213 | 51.5% | 46.5% | 39.9% to 53.2% |
| fixed_elo | 60%–80% | 147 | 67.2% | 61.9% | 53.8% to 69.4% |
| fixed_elo | 80%–100% | 5 | 84.1% | 60.0% | 23.1% to 88.2% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 31 | 35.3% | 38.7% | 23.7% to 56.2% |
| market (paired only) | 40%–60% | 265 | 51.1% | 44.9% | 39.0% to 50.9% |
| market (paired only) | 60%–80% | 95 | 66.1% | 71.6% | 61.8% to 79.7% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261207T001400853783Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
