# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **533** · Settled: **524** · Pending: **9**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-27T07:15:38.365584+00:00 (UTC).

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
| model | 524 | 72 | 0.4853 | 0.6784 | 57.8% | 0.4763 to 0.4937 | 0.6692 to 0.6868 | 53.5% to 62.2% |
| fixed_elo | 524 | 72 | 0.4837 | 0.6772 | 57.4% | 0.4603 to 0.5064 | 0.6517 to 0.7012 | 52.9% to 62.1% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 524 | 72 | 0.4853 | 0.6784 | 57.8% | 0.4763 to 0.4937 | 0.6692 to 0.6868 | 53.5% to 62.2% |
| fixed_elo | 524 | 72 | 0.4837 | 0.6772 | 57.4% | 0.4603 to 0.5064 | 0.6517 to 0.7012 | 52.9% to 62.1% |
| market | 524 | 72 | 0.4700 | 0.6622 | 59.4% | 0.4536 to 0.4860 | 0.6450 to 0.6792 | 55.5% to 63.4% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 524 | 72 | 0.0016 | -0.0131 to 0.0161 | 0.0012 | -0.0150 to 0.0175 | 0.4 pp | -0.7 pp to 1.5 pp |
| market | 524 | 72 | 0.0154 | 0.0057 to 0.0247 | 0.0162 | 0.0060 to 0.0260 | -1.5 pp | -5.0 pp to 2.2 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 524 | 39.1% | 65.3% | 4.0% | 95.6% |
| fixed_elo | 524 | 22.7% | 86.1% | 11.2% | 50.6% |
| market | 524 | 25.9% | 78.2% | 8.5% | 66.0% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 501 | 52.0% | 51.5% | 47.1% to 55.8% |
| model | 60%–80% | 21 | 61.9% | 76.2% | 54.9% to 89.4% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 40 | 34.3% | 27.5% | 16.1% to 42.8% |
| fixed_elo | 40%–60% | 265 | 51.5% | 49.8% | 43.8% to 55.8% |
| fixed_elo | 60%–80% | 210 | 67.3% | 59.5% | 52.8% to 65.9% |
| fixed_elo | 80%–100% | 9 | 82.8% | 77.8% | 45.3% to 93.7% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 39 | 35.0% | 35.9% | 22.7% to 51.6% |
| market (paired only) | 40%–60% | 346 | 51.0% | 46.8% | 41.6% to 52.1% |
| market (paired only) | 60%–80% | 139 | 66.0% | 71.2% | 63.2% to 78.1% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261227T204006837161Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
