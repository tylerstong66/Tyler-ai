# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **344** · Settled: **330** · Pending: **14**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-11-29T01:16:19.823754+00:00 (UTC).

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
| model | 330 | 47 | 0.4902 | 0.6833 | 56.1% | 0.4804 to 0.5007 | 0.6734 to 0.6938 | 50.1% to 61.4% |
| fixed_elo | 330 | 47 | 0.4947 | 0.6892 | 55.2% | 0.4672 to 0.5241 | 0.6597 to 0.7201 | 49.1% to 60.8% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 330 | 47 | 0.4902 | 0.6833 | 56.1% | 0.4804 to 0.5007 | 0.6734 to 0.6938 | 50.1% to 61.4% |
| fixed_elo | 330 | 47 | 0.4947 | 0.6892 | 55.2% | 0.4672 to 0.5241 | 0.6597 to 0.7201 | 49.1% to 60.8% |
| market | 330 | 47 | 0.4765 | 0.6689 | 56.7% | 0.4569 to 0.4953 | 0.6486 to 0.6886 | 51.5% to 61.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 330 | 47 | -0.0045 | -0.0232 to 0.0128 | -0.0059 | -0.0261 to 0.0134 | 0.9 pp | -0.3 pp to 2.3 pp |
| market | 330 | 47 | 0.0137 | 0.0030 to 0.0245 | 0.0144 | 0.0030 to 0.0259 | -0.6 pp | -5.6 pp to 4.6 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 330 | 39.1% | 65.3% | 3.8% | 97.0% |
| fixed_elo | 330 | 22.7% | 86.1% | 10.6% | 55.2% |
| market | 330 | 28.2% | 78.2% | 8.0% | 69.4% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 320 | 52.1% | 50.3% | 44.9% to 55.8% |
| model | 60%–80% | 8 | 62.2% | 75.0% | 40.9% to 92.9% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 18 | 33.6% | 22.2% | 9.0% to 45.2% |
| fixed_elo | 40%–60% | 182 | 51.5% | 47.8% | 40.7% to 55.0% |
| fixed_elo | 60%–80% | 127 | 67.1% | 59.1% | 50.4% to 67.2% |
| fixed_elo | 80%–100% | 3 | 84.1% | 66.7% | 20.8% to 93.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 24 | 35.6% | 41.7% | 24.5% to 61.2% |
| market (paired only) | 40%–60% | 229 | 51.2% | 45.9% | 39.5% to 52.3% |
| market (paired only) | 60%–80% | 77 | 65.9% | 68.8% | 57.8% to 78.1% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261129T011619315637Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
