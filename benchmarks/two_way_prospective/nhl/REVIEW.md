# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **483** · Settled: **472** · Pending: **11**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-18T06:35:59.673652+00:00 (UTC).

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
| model | 472 | 66 | 0.4858 | 0.6788 | 57.6% | 0.4760 to 0.4946 | 0.6689 to 0.6877 | 52.9% to 62.5% |
| fixed_elo | 472 | 66 | 0.4850 | 0.6786 | 57.0% | 0.4590 to 0.5091 | 0.6508 to 0.7045 | 52.0% to 62.0% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 472 | 66 | 0.4858 | 0.6788 | 57.6% | 0.4760 to 0.4946 | 0.6689 to 0.6877 | 52.9% to 62.5% |
| fixed_elo | 472 | 66 | 0.4850 | 0.6786 | 57.0% | 0.4590 to 0.5091 | 0.6508 to 0.7045 | 52.0% to 62.0% |
| market | 472 | 66 | 0.4658 | 0.6579 | 59.5% | 0.4489 to 0.4833 | 0.6402 to 0.6760 | 55.1% to 63.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 472 | 66 | 0.0008 | -0.0148 to 0.0171 | 0.0002 | -0.0168 to 0.0183 | 0.6 pp | -0.4 pp to 1.7 pp |
| market | 472 | 66 | 0.0199 | 0.0101 to 0.0290 | 0.0209 | 0.0106 to 0.0307 | -1.9 pp | -5.7 pp to 1.8 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 472 | 39.1% | 65.3% | 3.9% | 95.3% |
| fixed_elo | 472 | 22.7% | 86.1% | 11.0% | 51.9% |
| market | 472 | 25.9% | 78.2% | 8.5% | 66.1% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 450 | 51.9% | 50.4% | 45.8% to 55.0% |
| model | 60%–80% | 20 | 61.9% | 75.0% | 53.1% to 88.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 34 | 34.2% | 23.5% | 12.4% to 40.0% |
| fixed_elo | 40%–60% | 245 | 51.4% | 49.0% | 42.8% to 55.2% |
| fixed_elo | 60%–80% | 185 | 67.3% | 58.9% | 51.7% to 65.8% |
| fixed_elo | 80%–100% | 8 | 83.0% | 75.0% | 40.9% to 92.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 38 | 35.1% | 34.2% | 21.2% to 50.1% |
| market (paired only) | 40%–60% | 312 | 51.2% | 45.5% | 40.1% to 51.1% |
| market (paired only) | 60%–80% | 122 | 66.0% | 72.1% | 63.6% to 79.3% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261218T185457605364Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
