# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **497** · Settled: **483** · Pending: **14**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-20T00:58:14.650037+00:00 (UTC).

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
| model | 483 | 68 | 0.4852 | 0.6782 | 58.0% | 0.4761 to 0.4940 | 0.6691 to 0.6871 | 53.4% to 62.6% |
| fixed_elo | 483 | 68 | 0.4832 | 0.6768 | 57.3% | 0.4585 to 0.5070 | 0.6505 to 0.7026 | 52.7% to 62.3% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 483 | 68 | 0.4852 | 0.6782 | 58.0% | 0.4761 to 0.4940 | 0.6691 to 0.6871 | 53.4% to 62.6% |
| fixed_elo | 483 | 68 | 0.4832 | 0.6768 | 57.3% | 0.4585 to 0.5070 | 0.6505 to 0.7026 | 52.7% to 62.3% |
| market | 483 | 68 | 0.4658 | 0.6579 | 59.8% | 0.4484 to 0.4827 | 0.6397 to 0.6755 | 55.5% to 64.1% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 483 | 68 | 0.0020 | -0.0132 to 0.0177 | 0.0015 | -0.0152 to 0.0187 | 0.6 pp | -0.4 pp to 1.7 pp |
| market | 483 | 68 | 0.0195 | 0.0102 to 0.0288 | 0.0203 | 0.0104 to 0.0303 | -1.9 pp | -5.4 pp to 1.8 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 483 | 39.1% | 65.3% | 4.0% | 95.4% |
| fixed_elo | 483 | 22.7% | 86.1% | 11.1% | 51.3% |
| market | 483 | 25.9% | 78.2% | 8.5% | 65.4% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 461 | 52.0% | 50.8% | 46.2% to 55.3% |
| model | 60%–80% | 20 | 61.9% | 75.0% | 53.1% to 88.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 34 | 34.2% | 23.5% | 12.4% to 40.0% |
| fixed_elo | 40%–60% | 248 | 51.4% | 48.8% | 42.6% to 55.0% |
| fixed_elo | 60%–80% | 193 | 67.3% | 59.6% | 52.5% to 66.3% |
| fixed_elo | 80%–100% | 8 | 83.0% | 75.0% | 40.9% to 92.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 38 | 35.1% | 34.2% | 21.2% to 50.1% |
| market (paired only) | 40%–60% | 316 | 51.2% | 45.6% | 40.2% to 51.1% |
| market (paired only) | 60%–80% | 129 | 66.0% | 72.1% | 63.8% to 79.1% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261220T005813644596Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [{"game_id": "2026020577", "reason": "Exact official/ESPN matchup and kickoff match required"}].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
