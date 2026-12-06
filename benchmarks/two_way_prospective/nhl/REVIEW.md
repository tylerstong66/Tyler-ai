# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **396** · Settled: **383** · Pending: **13**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-06T01:01:24.002016+00:00 (UTC).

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
| model | 383 | 54 | 0.4876 | 0.6807 | 56.9% | 0.4776 to 0.4968 | 0.6705 to 0.6900 | 51.8% to 62.1% |
| fixed_elo | 383 | 54 | 0.4880 | 0.6824 | 55.9% | 0.4612 to 0.5140 | 0.6534 to 0.7095 | 50.7% to 61.2% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 383 | 54 | 0.4876 | 0.6807 | 56.9% | 0.4776 to 0.4968 | 0.6705 to 0.6900 | 51.8% to 62.1% |
| fixed_elo | 383 | 54 | 0.4880 | 0.6824 | 55.9% | 0.4612 to 0.5140 | 0.6534 to 0.7095 | 50.7% to 61.2% |
| market | 383 | 54 | 0.4707 | 0.6631 | 58.5% | 0.4513 to 0.4885 | 0.6428 to 0.6817 | 53.6% to 63.4% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 383 | 54 | -0.0004 | -0.0173 to 0.0165 | -0.0016 | -0.0201 to 0.0172 | 1.0 pp | 0.0 pp to 2.4 pp |
| market | 383 | 54 | 0.0169 | 0.0069 to 0.0275 | 0.0176 | 0.0070 to 0.0288 | -1.6 pp | -5.9 pp to 2.9 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 383 | 39.1% | 65.3% | 3.8% | 96.6% |
| fixed_elo | 383 | 22.7% | 86.1% | 10.6% | 54.6% |
| market | 383 | 28.2% | 78.2% | 8.2% | 67.9% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 370 | 52.0% | 49.7% | 44.7% to 54.8% |
| model | 60%–80% | 11 | 62.1% | 72.7% | 43.4% to 90.3% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 25 | 34.3% | 24.0% | 11.5% to 43.4% |
| fixed_elo | 40%–60% | 209 | 51.5% | 45.9% | 39.3% to 52.7% |
| fixed_elo | 60%–80% | 145 | 67.2% | 61.4% | 53.3% to 68.9% |
| fixed_elo | 80%–100% | 4 | 83.7% | 50.0% | 15.0% to 85.0% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 30 | 35.7% | 40.0% | 24.6% to 57.7% |
| market (paired only) | 40%–60% | 260 | 51.1% | 44.2% | 38.3% to 50.3% |
| market (paired only) | 60%–80% | 93 | 66.0% | 71.0% | 61.1% to 79.2% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261206T010122876486Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
