# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **428** · Settled: **421** · Pending: **7**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-11T03:28:47.575632+00:00 (UTC).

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
| model | 421 | 59 | 0.4841 | 0.6772 | 58.0% | 0.4746 to 0.4936 | 0.6676 to 0.6867 | 53.0% to 62.8% |
| fixed_elo | 421 | 59 | 0.4793 | 0.6728 | 57.2% | 0.4535 to 0.5052 | 0.6452 to 0.7006 | 51.8% to 62.5% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 421 | 59 | 0.4841 | 0.6772 | 58.0% | 0.4746 to 0.4936 | 0.6676 to 0.6867 | 53.0% to 62.8% |
| fixed_elo | 421 | 59 | 0.4793 | 0.6728 | 57.2% | 0.4535 to 0.5052 | 0.6452 to 0.7006 | 51.8% to 62.5% |
| market | 421 | 59 | 0.4651 | 0.6572 | 59.9% | 0.4462 to 0.4837 | 0.6378 to 0.6765 | 55.2% to 64.7% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 421 | 59 | 0.0048 | -0.0117 to 0.0212 | 0.0044 | -0.0138 to 0.0226 | 0.7 pp | -0.5 pp to 2.0 pp |
| market | 421 | 59 | 0.0191 | 0.0089 to 0.0294 | 0.0200 | 0.0092 to 0.0310 | -1.9 pp | -6.0 pp to 2.3 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 421 | 39.1% | 65.3% | 3.8% | 96.0% |
| fixed_elo | 421 | 22.7% | 86.1% | 10.8% | 53.9% |
| market | 421 | 25.9% | 78.2% | 8.3% | 67.5% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 404 | 51.9% | 50.5% | 45.6% to 55.3% |
| model | 60%–80% | 15 | 62.1% | 80.0% | 54.8% to 93.0% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 29 | 34.2% | 20.7% | 9.8% to 38.4% |
| fixed_elo | 40%–60% | 227 | 51.5% | 48.0% | 41.6% to 54.5% |
| fixed_elo | 60%–80% | 159 | 67.2% | 61.6% | 53.9% to 68.8% |
| fixed_elo | 80%–100% | 6 | 83.5% | 66.7% | 30.0% to 90.3% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 33 | 35.2% | 36.4% | 22.2% to 53.4% |
| market (paired only) | 40%–60% | 284 | 51.1% | 45.4% | 39.7% to 51.2% |
| market (paired only) | 60%–80% | 104 | 66.0% | 73.1% | 63.8% to 80.7% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261211T032845015744Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
