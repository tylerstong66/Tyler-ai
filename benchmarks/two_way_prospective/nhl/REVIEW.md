# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **445** · Settled: **434** · Pending: **11**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-13T02:54:54.370506+00:00 (UTC).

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
| model | 434 | 61 | 0.4837 | 0.6767 | 58.5% | 0.4743 to 0.4929 | 0.6673 to 0.6860 | 53.7% to 63.4% |
| fixed_elo | 434 | 61 | 0.4782 | 0.6715 | 57.8% | 0.4529 to 0.5038 | 0.6444 to 0.6985 | 52.5% to 63.1% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 434 | 61 | 0.4837 | 0.6767 | 58.5% | 0.4743 to 0.4929 | 0.6673 to 0.6860 | 53.7% to 63.4% |
| fixed_elo | 434 | 61 | 0.4782 | 0.6715 | 57.8% | 0.4529 to 0.5038 | 0.6444 to 0.6985 | 52.5% to 63.1% |
| market | 434 | 61 | 0.4631 | 0.6551 | 60.1% | 0.4446 to 0.4812 | 0.6357 to 0.6741 | 55.4% to 64.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 434 | 61 | 0.0055 | -0.0104 to 0.0216 | 0.0052 | -0.0125 to 0.0230 | 0.7 pp | -0.5 pp to 1.9 pp |
| market | 434 | 61 | 0.0206 | 0.0106 to 0.0309 | 0.0216 | 0.0109 to 0.0327 | -1.6 pp | -5.7 pp to 2.8 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 434 | 39.1% | 65.3% | 3.8% | 95.9% |
| fixed_elo | 434 | 22.7% | 86.1% | 10.7% | 53.9% |
| market | 434 | 25.9% | 78.2% | 8.3% | 67.3% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 416 | 51.9% | 50.2% | 45.5% to 55.0% |
| model | 60%–80% | 16 | 62.1% | 81.2% | 57.0% to 93.4% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 30 | 34.2% | 20.0% | 9.5% to 37.3% |
| fixed_elo | 40%–60% | 234 | 51.5% | 47.9% | 41.5% to 54.2% |
| fixed_elo | 60%–80% | 163 | 67.1% | 61.3% | 53.7% to 68.5% |
| fixed_elo | 80%–100% | 7 | 83.1% | 71.4% | 35.9% to 91.8% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 35 | 35.1% | 34.3% | 20.8% to 50.8% |
| market (paired only) | 40%–60% | 292 | 51.1% | 45.2% | 39.6% to 50.9% |
| market (paired only) | 60%–80% | 107 | 66.0% | 73.8% | 64.8% to 81.2% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261213T025452971728Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
