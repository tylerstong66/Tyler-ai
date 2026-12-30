# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **559** · Settled: **548** · Pending: **11**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-30T07:54:48.210613+00:00 (UTC).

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
| model | 548 | 75 | 0.4860 | 0.6791 | 57.1% | 0.4775 to 0.4943 | 0.6704 to 0.6874 | 52.8% to 61.4% |
| fixed_elo | 548 | 75 | 0.4855 | 0.6790 | 57.1% | 0.4630 to 0.5081 | 0.6549 to 0.7032 | 52.6% to 61.6% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 548 | 75 | 0.4860 | 0.6791 | 57.1% | 0.4775 to 0.4943 | 0.6704 to 0.6874 | 52.8% to 61.4% |
| fixed_elo | 548 | 75 | 0.4855 | 0.6790 | 57.1% | 0.4630 to 0.5081 | 0.6549 to 0.7032 | 52.6% to 61.6% |
| market | 548 | 75 | 0.4704 | 0.6627 | 59.1% | 0.4540 to 0.4866 | 0.6455 to 0.6794 | 55.2% to 63.1% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 548 | 75 | 0.0006 | -0.0140 to 0.0147 | 0.0001 | -0.0159 to 0.0156 | 0.0 pp | -1.1 pp to 1.1 pp |
| market | 548 | 75 | 0.0156 | 0.0058 to 0.0252 | 0.0164 | 0.0060 to 0.0266 | -2.0 pp | -5.4 pp to 1.4 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 548 | 39.1% | 65.3% | 4.0% | 95.6% |
| fixed_elo | 548 | 22.7% | 86.1% | 11.1% | 50.5% |
| market | 548 | 25.9% | 78.2% | 8.5% | 65.9% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 524 | 52.0% | 51.7% | 47.4% to 56.0% |
| model | 60%–80% | 22 | 61.9% | 77.3% | 56.6% to 89.9% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 42 | 34.2% | 26.2% | 15.3% to 41.1% |
| fixed_elo | 40%–60% | 277 | 51.4% | 50.9% | 45.0% to 56.7% |
| fixed_elo | 60%–80% | 220 | 67.3% | 59.1% | 52.5% to 65.4% |
| fixed_elo | 80%–100% | 9 | 82.8% | 77.8% | 45.3% to 93.7% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 44 | 35.2% | 36.4% | 23.8% to 51.1% |
| market (paired only) | 40%–60% | 361 | 51.1% | 47.4% | 42.3% to 52.5% |
| market (paired only) | 60%–80% | 143 | 65.9% | 71.3% | 63.4% to 78.1% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261230T220547443916Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
