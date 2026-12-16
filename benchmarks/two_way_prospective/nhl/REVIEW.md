# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **462** · Settled: **449** · Pending: **13**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-16T01:12:41.398629+00:00 (UTC).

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
| model | 449 | 63 | 0.4849 | 0.6780 | 58.1% | 0.4755 to 0.4940 | 0.6684 to 0.6871 | 53.3% to 62.9% |
| fixed_elo | 449 | 63 | 0.4818 | 0.6754 | 57.5% | 0.4561 to 0.5067 | 0.6482 to 0.7016 | 52.2% to 62.8% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 449 | 63 | 0.4849 | 0.6780 | 58.1% | 0.4755 to 0.4940 | 0.6684 to 0.6871 | 53.3% to 62.9% |
| fixed_elo | 449 | 63 | 0.4818 | 0.6754 | 57.5% | 0.4561 to 0.5067 | 0.6482 to 0.7016 | 52.2% to 62.8% |
| market | 449 | 63 | 0.4643 | 0.6563 | 59.9% | 0.4464 to 0.4823 | 0.6376 to 0.6749 | 55.6% to 64.6% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 449 | 63 | 0.0031 | -0.0128 to 0.0194 | 0.0026 | -0.0146 to 0.0204 | 0.7 pp | -0.5 pp to 1.9 pp |
| market | 449 | 63 | 0.0207 | 0.0108 to 0.0305 | 0.0217 | 0.0112 to 0.0323 | -1.8 pp | -5.6 pp to 2.4 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 449 | 39.1% | 65.3% | 3.9% | 95.8% |
| fixed_elo | 449 | 22.7% | 86.1% | 10.8% | 53.5% |
| market | 449 | 25.9% | 78.2% | 8.4% | 67.0% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 430 | 51.9% | 50.2% | 45.5% to 54.9% |
| model | 60%–80% | 17 | 62.0% | 76.5% | 52.7% to 90.4% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 32 | 34.3% | 21.9% | 11.0% to 38.8% |
| fixed_elo | 40%–60% | 240 | 51.4% | 47.9% | 41.7% to 54.2% |
| fixed_elo | 60%–80% | 170 | 67.2% | 60.6% | 53.1% to 67.6% |
| fixed_elo | 80%–100% | 7 | 83.1% | 71.4% | 35.9% to 91.8% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 36 | 35.2% | 33.3% | 20.2% to 49.7% |
| market (paired only) | 40%–60% | 301 | 51.1% | 45.2% | 39.7% to 50.8% |
| market (paired only) | 60%–80% | 112 | 66.1% | 73.2% | 64.3% to 80.5% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261216T011239297561Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
