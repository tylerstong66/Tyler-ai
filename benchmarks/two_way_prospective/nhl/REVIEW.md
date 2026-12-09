# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **413** · Settled: **410** · Pending: **3**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-09T20:59:20.991159+00:00 (UTC).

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
| model | 410 | 57 | 0.4849 | 0.6780 | 57.8% | 0.4752 to 0.4941 | 0.6681 to 0.6872 | 52.5% to 63.0% |
| fixed_elo | 410 | 57 | 0.4810 | 0.6747 | 57.1% | 0.4545 to 0.5061 | 0.6464 to 0.7020 | 51.5% to 62.5% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 410 | 57 | 0.4849 | 0.6780 | 57.8% | 0.4752 to 0.4941 | 0.6681 to 0.6872 | 52.5% to 63.0% |
| fixed_elo | 410 | 57 | 0.4810 | 0.6747 | 57.1% | 0.4545 to 0.5061 | 0.6464 to 0.7020 | 51.5% to 62.5% |
| market | 410 | 57 | 0.4654 | 0.6576 | 59.8% | 0.4457 to 0.4832 | 0.6369 to 0.6761 | 54.9% to 64.6% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 410 | 57 | 0.0039 | -0.0124 to 0.0205 | 0.0033 | -0.0144 to 0.0217 | 0.7 pp | -0.5 pp to 2.0 pp |
| market | 410 | 57 | 0.0195 | 0.0093 to 0.0302 | 0.0204 | 0.0098 to 0.0319 | -2.0 pp | -5.9 pp to 2.4 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 410 | 39.1% | 65.3% | 3.8% | 96.3% |
| fixed_elo | 410 | 22.7% | 86.1% | 10.7% | 54.6% |
| market | 410 | 25.9% | 78.2% | 8.3% | 68.0% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 395 | 51.9% | 50.4% | 45.5% to 55.3% |
| model | 60%–80% | 13 | 62.3% | 76.9% | 49.7% to 91.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 29 | 34.2% | 20.7% | 9.8% to 38.4% |
| fixed_elo | 40%–60% | 224 | 51.5% | 47.8% | 41.3% to 54.3% |
| fixed_elo | 60%–80% | 152 | 67.3% | 61.8% | 53.9% to 69.2% |
| fixed_elo | 80%–100% | 5 | 84.1% | 60.0% | 23.1% to 88.2% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 33 | 35.2% | 36.4% | 22.2% to 53.4% |
| market (paired only) | 40%–60% | 279 | 51.1% | 45.5% | 39.8% to 51.4% |
| market (paired only) | 60%–80% | 98 | 66.1% | 72.4% | 62.9% to 80.3% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261209T205919156193Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
