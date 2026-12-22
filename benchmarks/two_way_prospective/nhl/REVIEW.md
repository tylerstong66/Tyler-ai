# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **514** · Settled: **502** · Pending: **12**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-22T08:54:48.265545+00:00 (UTC).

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
| model | 502 | 70 | 0.4860 | 0.6790 | 57.6% | 0.4770 to 0.4947 | 0.6700 to 0.6879 | 53.1% to 62.2% |
| fixed_elo | 502 | 70 | 0.4855 | 0.6791 | 57.0% | 0.4619 to 0.5096 | 0.6535 to 0.7050 | 52.3% to 61.8% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 502 | 70 | 0.4860 | 0.6790 | 57.6% | 0.4770 to 0.4947 | 0.6700 to 0.6879 | 53.1% to 62.2% |
| fixed_elo | 502 | 70 | 0.4855 | 0.6791 | 57.0% | 0.4619 to 0.5096 | 0.6535 to 0.7050 | 52.3% to 61.8% |
| market | 502 | 70 | 0.4682 | 0.6604 | 59.6% | 0.4510 to 0.4850 | 0.6425 to 0.6782 | 55.3% to 63.6% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 502 | 70 | 0.0005 | -0.0148 to 0.0154 | -0.0001 | -0.0170 to 0.0161 | 0.6 pp | -0.4 pp to 1.6 pp |
| market | 502 | 70 | 0.0178 | 0.0084 to 0.0272 | 0.0186 | 0.0085 to 0.0286 | -2.0 pp | -5.4 pp to 1.5 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 502 | 39.1% | 65.3% | 4.0% | 95.6% |
| fixed_elo | 502 | 22.7% | 86.1% | 11.2% | 50.6% |
| market | 502 | 25.9% | 78.2% | 8.5% | 66.1% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 480 | 52.0% | 50.6% | 46.2% to 55.1% |
| model | 60%–80% | 20 | 61.9% | 75.0% | 53.1% to 88.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 39 | 34.2% | 25.6% | 14.6% to 41.1% |
| fixed_elo | 40%–60% | 254 | 51.4% | 48.8% | 42.7% to 54.9% |
| fixed_elo | 60%–80% | 201 | 67.3% | 59.2% | 52.3% to 65.8% |
| fixed_elo | 80%–100% | 8 | 83.0% | 75.0% | 40.9% to 92.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 39 | 35.0% | 35.9% | 22.7% to 51.6% |
| market (paired only) | 40%–60% | 332 | 51.1% | 45.5% | 40.2% to 50.9% |
| market (paired only) | 60%–80% | 131 | 66.0% | 71.8% | 63.5% to 78.8% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261222T164636673012Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
