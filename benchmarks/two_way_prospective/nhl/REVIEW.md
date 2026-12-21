# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **503** · Settled: **497** · Pending: **6**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-21T08:55:05.592399+00:00 (UTC).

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
| model | 497 | 69 | 0.4852 | 0.6782 | 57.9% | 0.4766 to 0.4938 | 0.6696 to 0.6870 | 53.4% to 62.4% |
| fixed_elo | 497 | 69 | 0.4834 | 0.6769 | 57.3% | 0.4607 to 0.5070 | 0.6527 to 0.7021 | 52.6% to 61.9% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 497 | 69 | 0.4852 | 0.6782 | 57.9% | 0.4766 to 0.4938 | 0.6696 to 0.6870 | 53.4% to 62.4% |
| fixed_elo | 497 | 69 | 0.4834 | 0.6769 | 57.3% | 0.4607 to 0.5070 | 0.6527 to 0.7021 | 52.6% to 61.9% |
| market | 497 | 69 | 0.4661 | 0.6583 | 59.8% | 0.4503 to 0.4831 | 0.6415 to 0.6759 | 55.4% to 63.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 497 | 69 | 0.0018 | -0.0133 to 0.0163 | 0.0014 | -0.0154 to 0.0173 | 0.6 pp | -0.4 pp to 1.6 pp |
| market | 497 | 69 | 0.0191 | 0.0096 to 0.0278 | 0.0200 | 0.0097 to 0.0294 | -1.8 pp | -5.3 pp to 1.9 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 497 | 39.1% | 65.3% | 4.0% | 95.6% |
| fixed_elo | 497 | 22.7% | 86.1% | 11.2% | 50.7% |
| market | 497 | 25.9% | 78.2% | 8.5% | 66.2% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 475 | 52.0% | 50.7% | 46.3% to 55.2% |
| model | 60%–80% | 20 | 61.9% | 75.0% | 53.1% to 88.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 36 | 34.3% | 22.2% | 11.7% to 38.1% |
| fixed_elo | 40%–60% | 252 | 51.4% | 49.2% | 43.1% to 55.3% |
| fixed_elo | 60%–80% | 201 | 67.3% | 59.2% | 52.3% to 65.8% |
| fixed_elo | 80%–100% | 8 | 83.0% | 75.0% | 40.9% to 92.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 38 | 35.1% | 34.2% | 21.2% to 50.1% |
| market (paired only) | 40%–60% | 329 | 51.1% | 45.6% | 40.3% to 51.0% |
| market (paired only) | 60%–80% | 130 | 66.0% | 72.3% | 64.1% to 79.3% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261221T185747720373Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
